<p align="center"><img src="../assets/forge.png" width="100" alt="TFC Blacksmith Assistant"></p>

| [English](../README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-Hans.md) | **✓ 繁體中文** | [Русский](README.ru.md) |
|:---:|:---:|:---:|:---:|:---:|:---:|

<h1 align="center">TFC Blacksmith Assistant</h1>
<p align="center">從目前刻度計算最短鍛造步驟，並自動執行每次操作。</p>
<p align="center"><strong>Windows x64 · TerraFirmaCraft 1.20.x · v0.9.2</strong></p>

## 下載

兩個版本的功能與設定相同。不確定時請選 Portable。

| Windows x64 | 大小 | 如何選擇 |
|:---|---:|:---|
| **[⬇ Portable](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Portable.exe)** | 65.47 MB | 已包含執行階段，無須安裝。 |
| **[⬇ Lite](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Lite.exe)** | 0.80 MB | 需要下列執行階段的 x64 版本 [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) |

[所有版本](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases) · [更新紀錄](../CHANGELOG.md) · [回報錯誤](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)

## 快速入門

開啟鐵砧並選取配方。也能從鍛造途中繼續計算。

- **手動辨識** · 按 **Win + Shift + S** 擷取完整鐵砧畫面，包含操作按鈕、配方條件和兩個指標。無須選取視窗。
- **自動辨識** · 選取遊戲視窗即可預覽步驟，不會點擊遊戲按鈕。下方指標是目前值，上方指標是目標值。
- **自動鍛造** · 在 Java 版遊戲視窗辨識鐵砧後自動點擊按鈕。最後一次點擊後請在遊戲中確認結果。

> [!IMPORTANT]
> 按任意鍵或移動滑鼠達螢幕寬度的 5% 即可停止。請只在允許自動操作的環境使用。

### 快捷鍵

長按**自動鍛造**一秒，按鈕變綠後即可在遊戲中同時按下 **A + S + D**，全部放開後開始。藍色表示正在鍛造。點擊綠色按鈕可停用快捷鍵。點擊計時器可調整快捷鍵和等待時間。

### 鍛造計算機

無須啟動遊戲即可嘗試 **範例 56 → 計算**。輸入目前值和目標值（0–150）、最多三項條件與最近的操作，最新的排在前面。若要估算品質，請輸入已操作次數。

### 相容性

使用 **TerraFirma: Rebirth 2** 測試。僅支援 TFC 預設鐵砧配置或類似配置。資源包、介面縮放與工具提示可能影響辨識。自動操作前請先核對讀數。

### 語言

地球圖示選單預設使用 Windows 顯示語言。內建韓文、英文與日文。選取標有 **↓ 下載** 的語言即可安裝並切換，之後可離線使用。若失敗請重新選取。自動模式找不到翻譯時使用英文。

每 24 小時檢查一次語言清單。按下 **重新整理** 後需等待 60 秒。只更新已安裝且有變動的官方翻譯，保留手動修改的檔案。

<details>
<summary>離線安裝</summary>

將 JSON 原始檔儲存至以下資料夾。新增語言時請將範本另存為 UTF-8 檔案，例如 `fr.json`，保留鍵名與 `{count}` 等變數。重新開啟語言選單即可。

`%LOCALAPPDATA%\TFCForge\Languages`

[简体中文](../Languages/zh-Hans.json) · [繁體中文](../Languages/zh-Hant.json) · [Русский](../Languages/ru.json) · [翻譯範本](../TranslationTemplate.json)

</details>

## 回報錯誤

[搜尋問題](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues) · **[回報錯誤](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)**

請提供版本號、版本類型、重現步驟及錯誤訊息。辨識問題請附上介面縮放比例與原始大小的鐵砧截圖。點擊資料夾圖示可找到 **Logs**。回報內容公開可見，請先隱藏個人資訊。
