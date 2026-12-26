<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <b>繁體中文</b> &nbsp;·&nbsp; <a href="../guides/en.md">English</a> &nbsp;·&nbsp; <a href="../guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="../guides/fr.md">Français</a> &nbsp;·&nbsp; <a href="../guides/es.md">Español</a></p>

<img width="100%" alt="PaneTide · 拖曳視窗，放開就分割畫面" src="../media/zh-Hant/cover.png">

<p align="center"><a href="https://panetide.pages.dev/zh-tw/">官網與分割畫面教學</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip"><strong>↓ 下載 Mac 通用版</strong></a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/tag/v0.3.0">v0.3.0</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases">所有版本</a> &nbsp; · &nbsp; <a href="#license">購買與啟用</a></p>

**PaneTide 是常駐 Mac 選單列的視窗管理工具。** 拖曳視窗標題列時，常用佈局會出現在螢幕邊緣。將指標移到圖示上預覽，放開就能定位。也能直接用鍵盤操作。

**macOS 13 或更新版本 · Apple 晶片與 Intel · 免費試用 7 天 · 人民幣 6 元買斷一部 Mac**

## 左側閱讀，右側做筆記

![文件佔用左側三分之二，按住 Shift 將筆記放進右側三分之一。](../media/zh-Hant/split.gif)

先將第一個視窗拖到左側 ⅔ 的圖示上放開。拖曳第二個視窗時，按住 **Shift** 指向同一格，預覽就會切換到剩下的右側 ⅓。想復原就按 **⌃⌥Z**。

## 安排自己的工作空間

- **16 種預設佈局。** 對半分、三欄、四角、置中或填滿。點星號就能將佈局加入拖曳面板。
- **臨時格線。** 拖曳框選範圍，直接套用或儲存。最多 24 欄、24 列，也能調整邊界和間距。
- **多部顯示器。** 為不同螢幕指定常用佈局，將視窗移往上個或下個螢幕，也能找回移到畫面外的視窗。
- **復原與還原。** 每次執行最多保留 50 筆操作，可還原視窗原始位置和大小。支援輸出及輸入佈局與快速鍵。
- **七種語言。** 預設跟隨系統。前往「一般 → 介面語言」或點左下角的地球圖示即可切換。

<p align="center"><a href="../media/zh-Hant/layout.png"><img width="63%" alt="我的佈局" src="../media/zh-Hant/layout.png"></a> &nbsp; <a href="../media/zh-Hant/menu.png"><img width="33%" alt="選單列" src="../media/zh-Hant/menu.png"></a></p>

[我的佈局](../media/zh-Hant/layout.png)  ·  [選單列](../media/zh-Hant/menu.png)  ·  [編輯佈局](../media/zh-Hant/editor.png)  ·  [臨時格線](../media/zh-Hant/quick.png)  ·  [深色模式](../media/zh-Hant/dark.png)

## 常用快速鍵

- **⌃⌥ ←  /  ⌃⌥ →**　左半部 / 右半部
- **⌃⌥ ↑  /  ⌃⌥ ↓**　填滿 / 置中
- **⌃⌥ Return**　搜尋佈局，用方向鍵選取，按 Return 確認
- **⌃⌥ G**　開啟臨時格線
- **⌃⌥ Z**　復原上次排列

## 下載與安裝

| 下載檔案 | 用途 |
| --- | --- |
| [**PaneTide-0.3.0-Universal.zip**](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip) | 2.08 MiB · 兩種晶片都使用此檔案 |
| [SHA256SUMS.txt](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/SHA256SUMS.txt) | 可選，用來核對檔案是否完整 |

GitHub 自動產生的 **Source code** 壓縮檔只包含文件及示範素材。請下載表格中的第一個 ZIP 安裝 App。

> [!IMPORTANT]
> 0.3.0 採用本機臨時簽署，尚未經 Apple 公證。macOS 可能阻止首次開啟。請確認來源及檔案校驗結果，參閱 Apple 的安全說明再決定是否開啟。若系統回報惡意軟體或檔案損毀，請停止安裝。 [Apple Support](https://support.apple.com/zh-tw/102445)

1. 解壓縮後，將 **PaneTide.app** 移到「應用程式」。更新時先結束舊版，再於原位置取代。
2. 依提示前往「系統設定 → 隱私權與安全性」允許控制視窗。Ventura 的項目為「輔助使用」。排列視窗不需錄製螢幕的權限。
3. 先在「我的佈局」拖曳練習視窗，或將一般視窗分割排列。從選單列圖示可重新開啟設定。

<details>
<summary>如何核對 SHA-256？</summary>

將上方兩個檔案以原檔名放到「下載項目」，在終端機執行以下兩行，結果應顯示 `OK`。若不符，請停止安裝。

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt
```

</details>

<a id="license"></a>

## 購買與啟用

首次允許控制視窗後開始試用 7 天。不需綁卡，期滿不扣款。期滿後暫停排窗，保留所有佈局與快速鍵。

1. 開啟 **PaneTide → 購買與啟用**。按「寫郵件」，或「複製購買資訊」後將全文寄到 App 內顯示的信箱。
2. 郵件含這部 Mac 的專用裝置碼。依回信指示支付**人民幣 6 元**，賣家核對款項後會寄回啟用碼。
3. 貼上完整啟用碼，按「啟用」。每份授權限一部 Mac，可永久使用並離線運作。

## 常見問題

**已開啟權限卻仍提示要授權？** 先重開 App。若仍無效，在「一般」按「顯示 App」，結束後只移除 PaneTide 舊的權限項目，按「+」選回同一份 App 再開啟。

**要重裝、找回啟用碼或換機？** 同一部 Mac 的裝置碼未變時可沿用原碼。已啟用的 App 可複製啟用碼。遺失、更換主機板或換機時，請從「購買與啟用」提供原訂單或購買郵件以申請補發。

**部分視窗無法依預覽排列？** 請先離開全螢幕。對話框、大小固定的視窗或有最小尺寸限制的 App 可能無法完整縮放。

**隱私權。** 佈局、授權及復原記錄保存在本機。購買郵件由你自行寄出，不含原始硬體識別碼。擷取單一視窗需另給權限。在公開討論區請勿張貼裝置碼、啟用碼、訂單或信箱。

---

<p align="center"><a href="https://github.com/yh3434/PaneTide/releases">所有版本</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/issues">回報問題</a></p>
