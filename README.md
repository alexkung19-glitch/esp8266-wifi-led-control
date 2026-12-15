# ESP8266 Wi-Fi 與 LED 控制

大學時期（2024 年）ESP8266 / ESP32 IoT 課程作業的一部分，依主題自總覽 repo 拆分整理。從 LED 呼吸燈、Wi-Fi 網路掃描，到用網頁開關 LED 的基礎練習，是後續感測器與雲端作業的起點。

> 所有 Wi-Fi 帳密、LINE Notify token、Google Apps Script ID 都已移除並改為佔位符，使用前請換成自己的設定，**不要把真實密碼或 token commit 進版控**。
> 總覽與完整學習路徑見 [esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)。

## 包含的 sketch

| 作業 | 功能 | 主要函式庫 | 備註 |
|---|---|---|---|
| [20240301](sketches/20240301/20240301.ino) | LED 呼吸燈（analogWrite） | — | LED 接 D1；無 Wi-Fi |
| [WIFIScan](sketches/WIFIScan/WIFIScan.ino) | Wi-Fi 網路掃描（SSID/頻道/RSSI/加密） | ESP8266WiFi（核心） |  |
| [sketch_mar08a](sketches/sketch_mar08a/sketch_mar08a.ino) | Wi-Fi 網頁控制內建 LED | ESP8266WiFi（核心） | LED_BUILTIN |
| [test](sketches/test/test.ino) | Wi-Fi 網頁控制 3 顆 LED | ESP8266WiFi（核心） | LED 腳位 14/16/6；GPIO6 為 flash 腳位，實作需留意 |
| [8266WiFILED_2](sketches/8266WiFILED_2/8266WiFILED_2.ino) | Wi-Fi 網頁控制 2 顆 LED | ESP8266WiFi（核心） | LED 腳位 5/16 |

## 使用方式

1. 安裝 Arduino IDE，並在「開發板管理員」安裝 ESP8266 開發板套件，選擇對應開發板（例如 NodeMCU / Wemos D1 mini）。
2. 依索引表安裝需要的函式庫（第三方函式庫未隨附，請從 Arduino 函式庫管理員或官方 GitHub 取得）。
3. 打開 sketch，把佔位符換成自己的設定：
   - `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD`：Wi-Fi 名稱與密碼
   - `YOUR_LINE_NOTIFY_TOKEN`：LINE Notify token（見下方終止服務提醒）
   - `YOUR_GOOGLE_APPS_SCRIPT_ID`：Google Apps Script 部署 ID（Sheets 上傳用）
4. 依各 sketch 註解與索引備註接線（腳位以程式碼常數為準），上傳後開 Serial Monitor（多數為 115200）看 IP 與讀值。

## 安全與服務提醒

- 不要把真實 Wi-Fi 密碼、token、Apps Script ID 寫死後公開上傳；本 repo 已全數改為佔位符。
## 相關 repo

- 總覽：[esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)（全部 20 支作業索引與學習路徑）
