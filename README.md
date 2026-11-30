# esp01s-homekit-4ch-momentary

Pre-compiled 1MB HomeKit-compatible 4-channel momentary (inching) DIY firmware binary for **ESP-01S (ESP8266EX)** — ideal for converting traditional garage door or rolling shutter remotes into smart controllers without touching high-voltage wiring.

專為 **ESP-01S (ESP8266EX)** 編譯的 DIY 4 路點動（寸動／瞬動）韌體備份檔，相容於 Apple HomeKit 生態。無需改動傳統捲門主機的高壓線路，只需搭配 4 路繼電器模組與備用遙控器，即可無痛接入蘋果「家庭」App，支援「嘿 Siri」語音控制與返家自動觸發！

---

## 📱 首次配對與維護說明 (Setup & Reset)

1. **啟動與配網：** 將燒錄完成的 ESP-01S 插回 4 路繼電器底板上電。使用手機搜尋並連上裝置發出的設定用 Wi-Fi 熱點（熱點密碼：**`15201314`**），依網頁提示輸入家中 **2.4GHz Wi-Fi** 帳號與密碼。
2. **加入 Apple 家庭 App：** 連網完成後，打開 iPhone / iPad 的 **「家庭 (Home)」App** → 點擊右上角 **`+`** → **加入配件**，可直接掃描下方配對 QR Code，或點擊 **「更多選項...」** 選擇對應配件並手動輸入 8 位數 HomeKit 配對碼：**`15201314`**（`152-01-314`）即可完成綁定。

<p align="center">
  <img src="./homekit-qrcode.jpg" width="220" alt="HomeKit 配對 QR Code (152-01-314)">
</p>

3. **恢復出廠 / 重新配網：** 若需更換 Wi-Fi 環境或重新配對，可透過**本地網頁後台**點擊重置，或**長按實體重置按鈕（Reset）約 10 秒**清除設定並重新進入熱點配網模式（密碼同樣為 `15201314`）。

---

## ⚠️ 免責聲明 (Disclaimer)

- 本專案為個人 DIY 智慧家庭改裝與開源韌體實驗分享，**非 Apple 官方或授權認證產品**，僅供技術交流與非商業學習測試使用。
- 進行任何硬體拆裝、焊接或刷寫韌體前請務必斷電並確認接線極性正確；因刷機或改裝操作不當所造成的設備損壞或安全風險，請由使用者自行評估與承擔。

---

## ✨ 應用特色與設計亮點 (Features & Highlights)

- **相容 Apple 家庭 App：** 免額外架設 Homebridge 或 Home Assistant 橋接器，刷入韌體並連網後即可直接加入 iPhone / iPad「家庭」App。
- **內建本地網頁管理後台：** 支援透過區網瀏覽器進入設定頁面，可自由微調點動觸發時間（預設 `250 ms`），並提供一鍵重置 HomeKit 配對或全機恢復出廠功能。
- **安全免改高壓主機：** 透過繼電器模擬實體按鍵觸發（點動模式），直接並聯控制原廠／副廠遙控器發射訊號，施工安全又穩定。
- **完整 4 路獨立點動控制：** 預設對應捲門遙控器常見四鍵功能（**上、下、停、鎖**），亦可自由應用於電子鎖、鐵捲門或電腦開機鍵改裝。
- **相容實體按鍵與狀態重置：** 支援外接實體按鈕並聯操作（沒帶手機也能一鍵按壓），並支援長按重置腳位進入配網熱點模式，方便日後維護。

---

## 📦 韌體檔案資訊 (Firmware Info)

- **檔案名稱 (File):** `esp01s-homekit-4ch-inching.bin`
- **適用晶片 (Chip):** ESP8266EX (ESP-01 / ESP-01S)
- **Flash 容量 (Flash Size):** 1MB (`0x100000`)
- **燒錄起始位址 (Flash Address):** `0x0`（全區完整映像檔，單檔直接寫入即可）
- **配網熱點密碼 (AP Password):** `15201314`
- **HomeKit 配對碼 (Setup Code):** `152-01-314` (`15201314`)

---

## 🖥️ 家庭 App 操作與網頁後台 (HomeKit & Web UI)

刷入韌體並連網後，除了可直接於 iPhone「家庭」App 控制 4 路點動開關外，亦可透過裝置的本地網頁後台調整點動觸發時間（預設 `250 ms`）或執行重置：

<p align="center">
  <img src="./webui-homekit-demo.jpg" width="600" alt="Apple 家庭 App 與 4 路點動開關管理後台">
</p>

---

## 🔌 硬體接線與腳位參考 (Wiring & Pinout)

### 1. 繼電器模組與遙控器按鍵並聯（COM / NO / NC）

- **COM（Common・共用端）：** 開關的公共端。
- **NO（Normally Open・常開端）：** 繼電器未通電吸合時，與 `COM` 是「斷開」的；觸發點動吸合時才導通。
- **NC（Normally Closed・常閉端）：** 繼電器未通電吸合時，與 `COM` 是「導通」的。

<p align="center">
  <img src="./Gemini_Generated_Image_8fptjf8fptjf8fpt.jpeg" width="420" alt="繼電器模組與遙控器按鍵接線圖">
</p>

### 2. ESP-01S 腳位定義與重置按鈕（GND + GPIO2）

- 外接重置按鈕建議接在 **`GND` 與 `GPIO2`**（長按約 10 秒可清除設定並重新進入熱點配網模式）。

<p align="center">
  <img src="./Gemini_Generated_Image_s3it00s3it00s3it.jpeg" width="420" alt="ESP-01S 腳位與重置按鈕接線圖">
</p>

---

## ⚡ 燒錄方式 (How to Flash)

### 方法一：使用 ESPHome Web 網頁版燒錄（最簡單，免安裝程式）

推薦搭配 **CP2102 晶片款 ESP-01/01S 專用 USB 固件燒錄下載器**（內建自動下載電路，**免焊線、免短接 `GPIO0`、免按按鍵**即可自動進入燒錄模式）：

<p align="center">
  <img src="./programmer.jpg" width="350" alt="ESP-01S 專用自動下載燒錄器">
</p>

1. **下載韌體檔：** 點擊本儲存庫中的 `esp01s-homekit-4ch-inching.bin` 並下載至電腦。
2. **正確插上模組：** 將 ESP-01S 模組垂直插入專用燒錄器的黃色 2×4 排針座（**注意方向：ESP-01S 的晶片與天線面需朝向 USB 插頭內側**，切勿插反以免燒毀），接著將燒錄器插入電腦 USB 埠。
3. **開啟網頁燒錄工具：** 使用 **Google Chrome** 或 **Microsoft Edge** 瀏覽器前往 [ESPHome Web (https://web.esphome.io/)](https://web.esphome.io/)。
4. **連線並燒錄：**
   - 點擊網頁上的 **CONNECT**，在跳出的視窗中選擇對應的序列埠（如 `CP2102 USB to UART Bridge Controller`）並點擊連線。
   - 連線後點擊 **INSTALL** → 選擇剛下載的 `esp01s-homekit-4ch-inching.bin`（若工具要求輸入位址，請確認起始位址為 `0x0`），點擊 **INSTALL** 開始寫入。
   - 等待進度條跑完 100% 並顯示完成提示，即可拔下 ESP-01S 模組。

### 方法二：使用 `esptool` 終端機指令燒錄（進階備用）

同樣將 ESP-01S 插上**專用自動下載燒錄器**並連接電腦 USB 埠（**免手動短接 `GPIO0` 腳位**，燒錄器會自動觸發進入下載模式）。

執行指令前，請先查詢你電腦上的實際序列埠名稱，並替換指令中的序列埠參數：
- **macOS 系統：** 打開終端機執行 `ls /dev/cu.*`，找到類似 `/dev/cu.usbserial-52D20239821` 或 `/dev/cu.SLAB_USBtoUART` 的名稱，將下方指令的 `/dev/cu.usbserial-XXXX` 替換掉即可。
- **Windows 系統：** 打開「裝置管理員」→ 展開「連接埠 (COM 和 LPT)」，查看 CP2102 對應的編號（例如 `COM3`），將下方指令的 `/dev/cu.usbserial-XXXX` 整個替換為 `COM3`。

確認埠號後，在終端機切換至 `.bin` 檔所在資料夾並執行以下指令：

```bash
esptool --port /dev/cu.usbserial-XXXX --baud 115200 write-flash 0x0 esp01s-homekit-4ch-inching.bin
