# 魚塭監控系統 — 細節筆記

現場用的燈號、接線、端點在 [README](../README.md)。

水溫監測 + 心跳告警。感測器節點在魚塭採集資料寫入 Firebase RTDB，
看門狗節點在家裡監控心跳，失聯時透過 Discord 持續告警直到確認。

## 架構

```
[魚塭] sensor-node ──RS485──> QX-DT01P 水溫探頭
         │
         └──WiFi──> Firebase RTDB
                        ▲
[家裡]  watchdog ───────┘  讀取心跳、判斷失聯
         │
         ├──> Discord (發送告警 + 輪詢 ✅ 確認)
         │
         └──UART──> air-dialer (Air724UG) ──4G VoLTE──> 撥電話響鈴
                    第 1 則通知後 1 分鐘仍沒人按 ✅ 就撥;不上網、只打電話
```

看門狗刻意放在**不同地點**：若與感測器共用電源和網路，魚塭斷電時兩者一起失效，
告警永遠不會發出。

## 專案目錄

| 目錄 | 裝置 | 角色 |
|---|---|---|
| `sensor-node/` | ESP32-S3 (焊有 RS485 模組) | 讀水溫、上傳 RTDB |
| `watchdog/` | ESP32-S3 (裸板) | 監控所有節點、Discord 告警 |
| `air-dialer/` | Air724UG 4G 模組 (Lua) | 撥電話告警(由 watchdog 下指令) |

`air-dialer/` 只撥電話、不上網;撥號規則都在 watchdog。要改它得接 USB 用 Luatools 燒。

接線見 [README](../README.md)。

## RTDB 結構

```
devices/pond-site/
    meta/    { name, scope:"site", model, fw, interval:60,
               sensors:["temp","humid"], bootAt }
    latest/  { ts, temp, humid }          # 每分鐘覆寫，watchdog 的心跳來源
devices/watchdog/
    meta/    { name, role:"watchdog", interval:60, staleMultiple:5, bootAt }
    latest/  { ts, checks, alerting }     # 自身心跳，供未來的 C 節點監控
history/pond-site/2026-08/
    <unix_ts>: { temp, humid }            # 每 5 分鐘一筆，按月分片
alerts/pond-site/
    { active, acked, ackedAt, firedAt, clearedAt, lastSeen, reason, by }
                                          # 只有最近一次，每次覆寫
outages/A01/
    <start>: { start, end, dur, active,              # 共用
               cause, detail, reset, rssi, fw,       # 心跳板自己寫
               heap, maxBlock, bssid, rtdbIp, stage, # h12 起：第一次失敗當下
               tcpMs, tlsErr, fails, rejoins, fixedBy,
               detectedAt, reason }                  # watchdog 寫
                                          # 每次停跳一筆，不覆寫，給統計用
blips/A01/
    <start>: { 同上，但沒有 active / watchdog 欄位 }  # h12 起：連續失敗 ≥2 次、
                                          # 但不到 5 分鐘的短斷線
```

每次停跳一筆。key 和 `start` 都是停跳前最後一次成功的心跳（unix 秒，也就是
當時的 `latest.ts`），所以心跳板和 watchdog 寫的是同一筆、欄位合併：

- **watchdog**：超過 `interval × 5` 判定失聯時開一筆 `active:true`；恢復時
  改 `active:false`。只有心跳板還沒寫 `end` 時才補 `end`/`dur`。
- **心跳板**：恢復後第一次心跳成功時上傳 `end`、`dur`（秒）、`cause`、
  `detail`。停跳期間記在 NVS，斷電重開也不會遺失；不受 watchdog 是否在線影響。
  門檻和 watchdog 告警相同：停超過 `interval × 5`（5 分鐘）才記——魚塭電源有
  固定時間重開，更短的停跳不進統計。

`cause`：

| 值 | 意思 | `detail` |
|---|---|---|
| `power` | 斷電（POWERON） | |
| `brownout` | 電壓不穩 | |
| `crash` | 當機重開 | |
| `reboot` | 自己重開（更新等） | |
| `wifi` | 板子有電，WiFi 斷了 | 斷線原因，例如「收不到基地台訊號 (200)」 |
| `internet` | WiFi 在，DNS 查不到（魚塭對外網路斷） | |
| `cloud` | 網路在，RTDB 拒絕或逾時 | h12 起：斷在哪一步，例如「TCP 沒回應 (PUT -1)」；之前是 HTTP 錯誤 |

`reset` 是停跳期間第一次重開機的原因；`rssi` 是停跳前最後的訊號強度。

h12 起，板子沒重開、跑著跑著送不出去時，多記這些（用來分辨是板子自己還是網路）：

| 欄位 | 意思 |
|---|---|
| `heap` / `maxBlock` | 第一次失敗時的可用記憶體 / 最大連續區塊；TLS 交握要一大塊，開機久了可能碎掉 |
| `bssid` | 連的是哪一台基地台（`20260501` 有兩台同名） |
| `rtdbIp` | h13 起：當時 Firebase 網址解析到的 IP。Firebase 對所有人都是同一個 anycast 位址（12-20 是 `35.186.236.207`），不一樣就是 DNS 快取或路由器 DNS 出錯 |
| `stage` | `cloud` 時斷在哪：`tcp` 連 TCP 都不通、`tls` TCP 通但交握失敗、`http` 連上但請求失敗 |
| `tcpMs` | 自己再試一次純 TCP 花多久：幾毫秒就失敗＝板子沒 socket 或被拒；約 5000＝封包沒回應 |
| `tlsErr` | mbedtls 錯誤碼；`-0x0001` 是連線失敗或 15 秒交握上限用完 |
| `fails` / `rejoins` | 連續失敗幾次 / 中途重連 WiFi 幾次 |
| `fixedBy` | `rejoin`：重連後立刻重送就成功——問題在板子到路由器那段 |

**連續失敗 3 次、WiFi 還連著時，板子會主動斷開重連 WiFi**，拿到新位址後立刻重送，
之後每再失敗 3 次重來一次。有效的話整段斷線約 3 分鐘，在 watchdog 5 分鐘門檻內，
不會發通知也不會撥電話——所以這類事件只會出現在 `blips/`，不在 `outages/`。

網站：次數 = 子節點數；`active:true` 表示還沒恢復（已停 = 現在 − start）；
沒有 `cause` 的是 watchdog 單方面的紀錄（板子還沒回來，或不是心跳板，
例如 pond-site）。每筆的 `dur` 都超過 300 秒。

限制：板子在 watchdog 停機期間恢復，watchdog 開的那筆仍會停在
`active:true`，但若是心跳板，它自己會把 `active` 改成 `false`。

裝置 ID 綁定**監測目標**而非硬體（`pond-site` 而非 `esp32-a`），
換板子時歷史資料保持連續。

`meta.interval` 是 watchdog 的門檻來源 —— 改變感測器上傳頻率，
watchdog 自動跟隨，不需重燒。

## 新板子驗收

**不要相信板子上的絲印，也不要按型號推定設定。** 兩片板子都印
ESP32-S3-N16R8，eFuse 也確認確實有 8MB PSRAM，但 watchdog 那片的 PSRAM
在 Arduino 2.0.17 下就是初始化不了（`opi` / `qio` 兩種模式皆然），
而錯誤的宣告只會表現成「OTA 壞掉」，其他一切正常。

驗收步驟：

```bash
# 1. 硬體事實(eFuse,出廠燒死,最權威)
esptool  --chip esp32s3 --port COMx flash_id     # 看 Features 那行
espefuse --chip esp32s3 --port COMx summary      # PSRAM_CAP / PSRAM_VENDOR / FLASH_TYPE

# 2. Arduino 層是否真的用得到(燒 board-check,看 LED)
cd board-check && pio run -t upload --upload-port COMx
#   綠 = PSRAM 可用    黃 = 讀不到 PSRAM,勿宣告    紅 = 數值異常
```

兩者都要看：eFuse 說「硬體有」，board-check 說「軟體用得到嗎」——
**只有後者為真才可以宣告 `BOARD_HAS_PSRAM`。**

這個專案的韌體約用 60KB，內建 320KB heap 已足夠，不需要 PSRAM。

## 硬體參數

**QX-DT01P RS485 水溫探頭**（無手冊，參數由暴力掃描取得）

| 項目 | 值 |
|---|---|
| 通訊 | 9600 8N1, Modbus RTU, 站號 1 |
| 溫度 | 功能碼 0x03, 寄存器 0x0000, 值 ×10 |
| 濕度 | 寄存器 0x0001, 值 ×10（魚塭用不到，`PUBLISH_HUMIDITY` 可關閉） |
| 供電 | 12V |

**接線**（隔離式 TTL↔RS485 模組，正午物聯）

```
模組 VCC1 → ESP32 3V3        模組 A+ → 探頭白線
模組 GND1 → ESP32 GND        模組 B- → 探頭黃線
模組 Tx   → ESP32 GPIO17     模組 VCC2 → 12V+
模組 Rx   → ESP32 GPIO18     模組 GND2 → 12V-
```

模組為光耦隔離，**GND1 與 GND2 不可互接**。

注意腳位角色與模組絲印相反：GPIO17 是 ESP32 的 RX、GPIO18 是 TX。

板載 RGB 是 WS2812,要用 `neopixelWrite`,`digitalWrite` 無效。燈號意義見 [README](../README.md)。

## 遠端更新（板子自己更新，無需接線）

板子在南部、開發在北部，所以更新是**板子主動拉取**，不是電腦推送：

```
改好韌體 → 上傳到 GitHub Releases → 把 RTDB 的版本號調高
                                        ↓
            板子每 5 分鐘讀一次版本號,發現變新就自己下載、重開
```

**家人完全不用碰板子**,只要有電和 WiFi。

### 每片板子各自獨立

一個 repo、一份 code、但**每片板子讀自己的 RTDB 節點、抓自己的 binary**：

```
/firmware/pond-site/  { version, url }   → 抓 pond-site.bin   (A)
/firmware/watchdog/   { version, url }   → 抓 watchdog.bin    (B)
/firmware/watchdog-2/ { version, url }   → 抓 watchdog.bin    (C,未來)
```

韌體讀的是 `/firmware/<DEVICE_ID>.json`,所以 **DEVICE_ID 決定它抓哪一份**。
因此：

- 更新 A 不會動到 B —— 可以先在一片上驗證再推另一片
- C 之後和 B 共用同一份 binary,但版本各自控制
- 新增節點只需在 RTDB 加一個 key,不必改任何程式

Release tag 用 `<device>-v<code>`（例如 `watchdog-v5`、`pond-site-v3`）,
一眼看出是哪片板子的。

### 發布指令

```bash
tools/release.sh watchdog  "說明"     # 建置 → 發布 → 驗證可下載 → 更新 RTDB
tools/release.sh pond-site "說明"
```

版本號從 `FW_VERSION_CODE` 讀取,所以改程式時只要把那個數字加一即可,
不會和 release 不一致。腳本會**先確認 binary 真的下載得到才更新 RTDB**,
避免板子輪詢到 404 而把好版本標記成壞的。

輪詢節奏：**開機後約 1 分鐘第一次,之後每 30 分鐘。**
所以請家人重新插電也是一種促使更新的方法。
同網路時可用 `GET /fwcheck` 立即觸發。

### 為什麼安全（回滾機制）

遠端更新最怕推了壞韌體導致板子連不上網,從此無法再更新 —— 那就真的要寄回來。
所以：

1. 新韌體開機後**必須完成一次完整週期**（讀感測器/檢查 + 成功上傳）才會呼叫
   `otaMarkRunningFirmwareGood()`
2. 沒呼叫就重開 → **ESP32 自動退回舊韌體**（硬體層級,程式 crash 也有效）
3. 回滾過的版本號被記為 `bad` 並跳過,避免無限重試迴圈

### 發布新版的步驟

```bash
# 1. 改程式,並把 FW_VERSION_CODE 加一
# 2. 建置
cd watchdog && pio run -e esp32-s3-devkitc-1
# 3. 發布
gh release create fw-vN --title "Firmware vN" --notes "..."    .pio/build/esp32-s3-devkitc-1/firmware.bin
# 4. 指向它
curl -X PUT "$RTDB/firmware/watchdog.json" -H 'Content-Type: application/json'   -d '{"version":N,"url":"https://github.com/senaoSam/pond-monitor/releases/download/fw-vN/firmware.bin"}'
```

⚠️ **韌體 binary 含 WiFi 密碼與 Discord token,而 releases 是公開的。**
這是刻意的決定（自用、非商用）。若要改善,把憑證移到 RTDB 讀取即可。

## 燒錄

平常用 OTA，不需碰板子：

```
pio run -e ota -t upload          # sensor-node / watchdog 各自目錄下
```

首次燒錄或 OTA 失敗時走 USB。**這兩片板子的 CH343 沒有自動 reset 電路**，
必須手動進入下載模式：按住 BOOT → 按一下 RST → 放開 BOOT。
（進入下載模式後 COM 埠號會改變 —— 原生 USB 的 PID 從 4001 變 1001，要重查。）

```
pio run -e esp32-s3-devkitc-1 -t upload --upload-port COMx
```

### OTA 疑難排解

**`Could Not Activate The Firmware`**（傳輸 100% 完成但拒絕啟用）
→ **檢查狀態頁的 `psram:` 是否為 0。** 若是 0 卻宣告了 `-DBOARD_HAS_PSRAM`，
就是這個原因：PSRAM 初始化失敗的情況下宣告它會破壞 OTA，
而 **USB 燒錄和程式運行都完全正常**，所以極難歸因。移除
`board_build.psram_type` 和 `-DBOARD_HAS_PSRAM` 即可。

實測記錄（watchdog 那片）：

| 設定 | `getPsramSize()` | OTA |
|---|---|---|
| `psram_type=opi` + `BOARD_HAS_PSRAM` | 0 | ❌ |
| `psram_type=qio` + `BOARD_HAS_PSRAM` | 0 | ❌ |
| 兩者都不宣告 | — | ✅ 雙向皆可 |

已排除、不必再試：分區表設定、`maximum_size` 覆寫、完整 `erase_flash`
重燒、映像格式、寫入方向、檢查迴圈阻塞。

**`Error Uploading`**（傳輸中途失敗）
→ 裝置忙於阻塞式 TLS 請求。兩份韌體都已加入 `otaInProgress` 暫停機制，
若仍發生，先呼叫 `/check` 或 `/now` 再立即上傳，搶在週期空檔。

失敗時舊韌體完好無損（雙分區 app0/app1），不會變磚。

## 告警行為

1. 節點超過 `interval × 5`（預設 5 分鐘）未上傳 → 寫入 `alerts/<id>`
2. Discord 發送訊息並 @所有者，bot 預先加上 ✅
3. 撥電話前每 5 分鐘重發，直到所有者點 ✅(w67 起電話 1 分鐘就來,實際上只有第 1 則)
4. **第 1 則通知後 1 分鐘(失聯判定後 1 分鐘,約斷電後 6~7 分鐘;w67 起)仍沒人點 ✅ → 撥電話**,
   同時發第 2 則。w61~w66 是第 2 則通知/5 分鐘,w61 前是第 3 則/10 分鐘。
   代價:斷 7~10 分鐘的短暫上傳失敗(多半是網路、不是停電)現在也會響,w67 前 30 天的
   113 次斷線中有 24 次屬於這種
   (一輪 = 該輪的號碼依序各響 25 秒,兩支之間隔 5 秒;輪次照 `callNumbers` 循環;**每 3 分鐘再撥一輪、沒有上限,只有 ✅ 或
   節點恢復才停**——有人接起來也不算,接通即掛。每撥一支前先查 ✅,按了就不再撥剩下的、
   正在響的也掛掉。同時有幾則告警都只撥一輪。w56 前是每 10 分鐘、最多 3 輪)
   **電話開始後,Discord 改成跟著每輪電話各發一則**(w57 起),不再走每 5 分鐘;
   這次告警**最近 3 則**訊息按 ✅ 都有效,按到剛被新訊息蓋過的那則也算
5. 確認後靜音 1 小時(電話也停)，**然後恢復通知** —— 已確認但未修復的魚塭不該永久靜音
6. 節點恢復上傳 → 自動清除告警，保留 `firedAt` 以供追溯
7. 在 Wang3697（開發用網路）上首次出現的板子不發「首次上線」，到魚塭才發
8. **時間線從節點最後一次心跳 + 5 分鐘起算**,不是從 watchdog 發現的時刻(b53 起)。
   watchdog 自己停機時節點斷了,醒來若已超過 6 分鐘 → 立刻發 Discord + 立刻撥電話
9. **watchdog 重開不會重來**(b53 起):每批告警的進度(第幾則、撥了幾次、是否已確認、
   Discord 訊息 id)存在 `alerts/<id>/state`,開機讀回接續。停機期間已恢復的節點,
   醒來後補發「恢復」並清除告警

### 告警開關（`alertControl/`，給網站寫）

```
alertControl/
  groups/<群組id>: { members: {A01:true, A02:true}, enabled: false,
                     until: 1792000000, note: "換馬達" }
  nodes/<板子id>:  { enabled: true, until: ..., note: ... }
  callNumbers:     [["09aa","09bb"], ["09aa","09bb"], ["09cc"]]   撥號輪次,循環
```

- `callNumbers`（w56 起;分輪 w61 起）：每個內層清單是一輪,每 3 分鐘撥下一輪,最後一輪後
  回到第一輪。上例 = aa bb → aa bb → cc → aa bb …(第三支只在前兩支連續兩輪都沒確認時才撥)。
  單層 `["09aa","09bb"]` = 只有一輪、每次都撥這兩支。改了最多 1 分鐘生效,Discord
  會發一則「📞 撥號名單：…」確認。讀到的名單存進 NVS,重開機讀不到 DB 也照撥;
  從沒讀到過就用 `secrets.h` 的 `CALL_NUMBERS`。格式不對（非 6–15 位數字）的號碼
  略過;整份都不能用 → 沿用舊名單並在 Discord 警告一次。**要停電話用 `enabled`,不是清空名單。**
  每輪最多 6 支、最多 6 輪。

- `enabled:false` = 關告警：不發 Discord、不打電話、不發「恢復」訊息。
  **斷線照樣偵測，`alerts/` 與 `outages/` 照記**，統計不會有缺口。
- `until`（unix 秒）到了這筆就失效，回到預設（開）；不寫 = 永久。
  過期的 entry watchdog 不會刪，網站自行清理或顯示「已過期」。
- 優先順序：`nodes/<id>` > 所屬群組 > 預設開。一片板子只屬於一個群組
  （網站防呆）；萬一兩個群組設定衝突，**開** 優先。
- `members` 用 `{A01:true}`；陣列 `["A01","A02"]` 也接受。
- 群組的 `name`（池子）會放在 Discord 失聯／恢復訊息的板子編號前面：
  「文安1池(文安) A01 失聯」（w60 起）。沒綁群組的板子只顯示編號。
- watchdog 每次檢查（每分鐘）重讀，**最多 1 分鐘生效**。告警中被關 →
  立刻停（排隊中的電話也取消）；被打開時仍斷線 → 立刻當新告警發。
- 讀取失敗時沿用上一次讀到的設定；watchdog 開機後第一次讀到之前，全部開。
- 被關的板子斷線時，watchdog 的紅燈與 `latest.alerting` 不算它。

## 已知限制

- **搬到魚塭後無法讀取狀態頁**（不同網路）。診斷靠 LED 顏色與 RTDB 資料是否
  更新。**韌體更新不受影響** —— 板子自己拉取,見「遠端更新」。
- **espota（推送式 OTA）在兩片板子上目前都失敗**,原因未查明：傳輸到 100%
  後拒絕啟用。已被拉取式 OTA 取代,故不影響使用;首次燒錄仍需 USB。
- **供電品質會影響 WiFi**。曾遇到細線造成電壓降，ESP32 在 WiFi 啟動時電流
  拉高即連線失敗（LED 持續藍閃）。部署請用品質良好的線與充電器。
- **sensor-node 的原生 USB 孔（左）無法傳輸資料**，推測焊接時影響到
  GPIO19/20（S3 原生 USB 固定使用該對腳位）。燒錄請用 CH343 孔（右）。
  **後續焊接請避開 GPIO19/20。**
- 通知狀態僅存於 RAM，重開機後會重新發送一次告警（偏安全方向）。

## 待辦

- [ ] C 節點：燒同一份 watchdog 韌體、改 `DEVICE_ID` 即可，B/C 自動互相監控
- [ ] 前端圖表：讀 `history/pond-site/<YYYY-MM>`，`orderByKey` 取時間範圍
- [ ] 溶氧、pH 等各池感測器：可掛在同一條 RS485 匯流排（改站號即可），
      或依地理位置分組多片 ESP32
- [ ] RTDB 規則目前為完全開放（`.read/.write: true`）。Spark 方案下最壞情況
      是服務中斷而非計費，**但若升級 Blaze 必須先收緊**
