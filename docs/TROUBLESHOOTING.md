\# VISTRA 無線 AI 聽損智慧帽

\## Raspberry Pi 系統啟動與故障排除紀錄



\*\*系統平台：\*\* Raspberry Pi 4B  

\*\*作業系統：\*\* Raspberry Pi OS（Debian 12 Bookworm）  

\*\*音訊設備：\*\* ReSpeaker 4 Mic Array（UAC1.0）  

\*\*整合功能：\*\* Whisper／Vosk、YAMNet、DoA、OLED、LED  

\*\*程式目錄：\*\* `/home/alichi/YAMNet`



\---



\## 一、SSH 遠端連線



\### 1. 開啟 Windows CMD



按下 `Win + R`，輸入 `cmd`，開啟命令提示字元。



\### 2. 連線至 Raspberry Pi



```bash

ssh alichi@raspberrypi.local

```



輸入密碼後，成功連線會顯示：



```text

alichi@raspberrypi:\~ $

```



\### 3. 進入專題資料夾



```bash

cd /home/alichi/YAMNet

```



\*\*注意：\*\* 若出現 `Connection timed out`，先確認樹莓派已開機，且電腦與樹莓派位於可互通的網路。



\---



\## 二、Whisper 與 Vosk 主程式啟動



\### 1. Whisper 整合版本



```bash

cd /home/alichi/YAMNet

python3 whispercpp\_yamnet\_doa\_oled\_FINAL\_STABLE\_0919\_OK.py

```



\### 2. Vosk 整合版本



```bash

cd /home/alichi/YAMNet

python3 vosk\_yamnet\_doa\_oled.py

```



\### 3. 正常初始化訊息



Whisper：



```text

\[OK] OLED

\[OK] Whisper

\[OK] YAMNet

```



Vosk：



```text

\[Vosk] 模型載入完成

\[OK] OLED

\[OK] Vosk

\[OK] YAMNet

```



注意：上述訊息僅代表對應模組完成初始化檢查，仍需確認麥克風能正常錄音、字幕能顯示，以及 DoA 與 LED 功能是否正常。



\### 4. 停止程式



於正在執行程式的終端機按下：



`Ctrl + C`



\*\*Whisper 與 Vosk 不可同時執行\*\*，避免共用的麥克風及 GPIO 資源發生衝突。



\---



\## 三、GPIO 腳位衝突排除



\### 1. 常見錯誤



```text

lgpio.error: 'GPIO not allocated'

```



\### 2. 已確認原因



智慧帽四顆 LED 與啟動按鈕的 GPIO 配置存在衝突。



| 裝置 | GPIO 腳位 |

|---|---|

| 左前方 LED | GPIO17 |

| 右前方 LED | GPIO27 |

| 左後方 LED | GPIO22 |

| 右後方 LED | GPIO23 |

| 啟動按鈕 | GPIO23 |



`button\_start.py` 與智慧帽整合程式皆使用 GPIO23，因此無法同時控制此腳位。



\### 3. 檢查 GPIO23 狀態



```bash

gpioinfo gpiochip0 | grep GPIO23

```



若出現：



```text

"GPIO23" "lg" input active-high \[used pull-up]

```



代表 GPIO23 正被其他程序使用。



\### 4. 檢查按鈕程式



```bash

pgrep -af button\_start.py

```



確認有按鈕程式執行後，可暫時停止：



```bash

pkill -f '^python3 /home/alichi/button\_start.py$'

```



再次確認：



```bash

gpioinfo gpiochip0 | grep GPIO23

```



若顯示 `unused`，代表 GPIO23 已釋放。



\### 5. 長期改善方式



建議將按鈕改至未使用的 GPIO，例如 GPIO24，並同步修改實際接線及 `button\_start.py`：



```python

BUTTON = 24

```



修改前須確認 GPIO24 未連接其他設備。



\*\*注意：\*\* 暫時停止按鈕程式僅是測試措施，重新開機後若按鈕程式會自動啟動，仍可能再次占用 GPIO23。



\---



\## 四、ReSpeaker 麥克風錯誤排除



\### 1. 常見錯誤



```text

\[FAIL] Microphone: \[Errno -9998] Invalid number of channels

```



或：



```text

\[FAIL] Microphone: \[Errno -9999] Unanticipated host error

```



可能原因包含音訊裝置索引錯誤、USB 錄音介面異常、其他程式占用或 USB 連線問題。



\### 2. 確認 USB 裝置



```bash

lsusb

```



預期找到：



```text

ID 2886:0018 Seeed Technology Co., Ltd.

ReSpeaker 4 Mic Array (UAC1.0)

```



\### 3. 確認 ALSA 錄音設備



```bash

arecord -l

```



正常辨識時，曾顯示：



```text

card 3: ArrayUAC10

device 0: USB Audio

```



若只顯示：



```text

\*\*\*\* List of CAPTURE Hardware Devices \*\*\*\*

```



代表目前沒有列出可用的 ALSA 錄音裝置。



\### 4. 確認 PyAudio 裝置索引



```bash

python3 - <<'PY'

import pyaudio



p = pyaudio.PyAudio()



for i in range(p.get\_device\_count()):

&#x20;   d = p.get\_device\_info\_by\_index(i)



&#x20;   if "ReSpeaker" in d\["name"]:

&#x20;       print("Index:", i)

&#x20;       print("Channels:", d\["maxInputChannels"])

&#x20;       print("Rate:", d\["defaultSampleRate"])



p.terminate()

PY

```



先前確認結果：



```text

Index: 1

Channels: 6

Rate: 16000.0

```



目前整合程式使用：



```python

SR = 16000

CHANNELS = 6

INPUT\_DEVICE\_INDEX = 1

```



注意：PyAudio Index 不等於 ALSA Card 編號，重新開機或插拔 USB 後可能發生變動，必須重新確認。



\### 5. 測試六通道錄音



確認 ALSA 卡號後執行，以下以 Card 3 為例：



```bash

arecord -D hw:3,0 -f S16\_LE -r 16000 -c 6 -d 3 /tmp/test.wav

```



若錄音三秒後正常返回終端機，且沒有錯誤訊息，代表此測試成功。



若出現：



```text

Unable to install hw params

```



代表 ALSA 無法完成錄音參數設定，應繼續檢查 USB 裝置及驅動，不應直接修改語音辨識模型。



\---



\## 五、USB 音訊介面異常排除



\### 1. 已發生的錯誤



```text

usb\_set\_interface failed (-32)

```



此錯誤代表 Linux 嘗試切換或啟用 USB 裝置介面時失敗。



\### 2. 查看核心錯誤紀錄



```bash

sudo dmesg | tail -n 40

```



檢查有無 `usb\_set\_interface failed`、USB 斷線、重置或音訊驅動錯誤。



\### 3. 查看 USB 拓樸



```bash

lsusb -t

```



確認 ReSpeaker 是否出現：



```text

Driver=snd-usb-audio

```



\### 4. 查看供電狀態



```bash

vcgencmd get\_throttled

```



先前測試結果：



```text

throttled=0x0

```



表示當時沒有回報欠壓或降頻狀態，但仍不能完全排除 USB 裝置局部供電或連線問題。



\### 5. 建議排除方式



1\. 確認沒有其他程式使用麥克風。

2\. 確認 ReSpeaker USB 線材及接頭正常。

3\. 測試不同 USB 接口或線材。

4\. 減少不必要的 USB 外接裝置。

5\. 重新執行 ALSA 六通道錄音測試。

6\. 必要時以其他電腦測試 ReSpeaker。

7\. 若問題仍存在，再評估驅動、核心相容性或韌體。



\*\*注意：\*\* 目前尚未確認 USB 異常的唯一根本原因，不建議直接重刷韌體或重新安裝系統。



\---



\## 六、重新開機與恢復操作



當 USB 音訊裝置狀態異常，且已保存重要工作時，可以重新啟動樹莓派：



```bash

sudo reboot

```



重新開機後，再從 Windows 連線：



```bash

ssh alichi@raspberrypi.local

```



接著確認：



```bash

arecord -l

```



並執行六通道錄音測試。



若錄音成功，再確認 GPIO23 是否未被占用，最後啟動 Whisper 或 Vosk 整合程式。



注意：重新開機可能暫時恢復 USB 裝置，但不代表已經徹底修復造成異常的原因。



\---



\## 七、程式檔名或路徑錯誤排除



\### 1. 常見錯誤



```text

python3: can't open file

No such file or directory

```



\### 2. 檢查目前資料夾



```bash

pwd

```



\### 3. 列出程式檔案



```bash

ls -lh \*.py

```



\### 4. 確認主程式位置



```bash

find /home/alichi/YAMNet -maxdepth 1 -name "\*.py"

```



\### 5. 檢查按鈕啟動程式的呼叫路徑



```bash

grep -nE 'python3|YAMNet|\\.py' /home/alichi/button\_start.py

```



若組員曾修改檔名，須確認啟動腳本或按鈕程式沒有繼續呼叫舊檔名。



\---



\## 八、建議的標準 Debug 順序



| 順序 | 檢查項目 | 指令 |

|---|---|---|

| 1 | SSH 連線 | `ssh alichi@raspberrypi.local` |

| 2 | 專題目錄 | `cd /home/alichi/YAMNet` |

| 3 | 背景程式 | `pgrep -af 'button\_start.py\\|vosk\_yamnet\\|whispercpp\_yamnet'` |

| 4 | GPIO23 | `gpioinfo gpiochip0 \\| grep GPIO23` |

| 5 | USB 裝置 | `lsusb` |

| 6 | ALSA 裝置 | `arecord -l` |

| 7 | PyAudio Index | 執行第四節的 Python 檢查程式 |

| 8 | 六通道錄音 | 執行第四節的 `arecord` 測試 |

| 9 | USB 錯誤 | `sudo dmesg \\| tail -n 40` |

| 10 | 啟動整合程式 | 選擇 Whisper 或 Vosk 版本 |



建議依照此順序由底層硬體檢查到應用程式，不要一開始就修改 AI 模型或重灌系統。



\---



\## 九、系統維護與改善建議



為降低競賽展示及日常開發時發生啟動失敗的機率，建議後續完成以下改善：



1\. \*\*GPIO 腳位重新分配：\*\* 永久解決啟動按鈕與方向 LED 共用 GPIO23 的衝突。

2\. \*\*麥克風動態索引：\*\* 啟動時自動尋找 ReSpeaker，避免寫死 PyAudio Index。

3\. \*\*固定啟動腳本：\*\* 統一主程式入口，減少檔名變更造成的路徑錯誤。

4\. \*\*啟動前硬體檢查：\*\* 確認 GPIO、USB 及音訊串流可用後再啟動模型。

5\. \*\*錯誤日誌紀錄：\*\* 保存錯誤訊息與發生時間，方便追蹤反覆性故障。

6\. \*\*保留穩定版本：\*\* Whisper 與 Vosk 分別保留可正常執行的備份，修改前先建立新版本。



\---



\## 十、目前測試結論



截至 2026 年 10 月 22 日：



\- Whisper 整合版本已重新確認可正常啟動。

\- Vosk 中文模型成功載入，但完整音訊辨識流程仍需進一步確認。

\- 已找到 GPIO23 被啟動按鈕與右後方 LED 共用的問題。

\- ReSpeaker USB 音訊裝置曾反覆發生 `-9998`、`-9999` 與 `usb\_set\_interface failed (-32)`。

\- 重新開機後曾恢復 ALSA 裝置辨識，但六通道錄音穩定性尚未完全確認。

\- 後續應優先修正 GPIO 衝突與建立標準啟動流程，再進行 Whisper 與 Vosk 的辨識效能比較。



\*\*紀錄目的：\*\* 建立 VISTRA 智慧帽之標準啟動、故障診斷與系統維護流程，提高軟硬體整合的可靠性及競賽展示穩定度。



