<p align="center"><img src="../assets/forge.png" width="100" alt="TFC Blacksmith Assistant"></p>

| [English](../README.md) | [한국어](README.ko.md) | **✓ 日本語** | [简体中文](README.zh-Hans.md) | [繁體中文](README.zh-Hant.md) | [Русский](README.ru.md) |
|:---:|:---:|:---:|:---:|:---:|:---:|

<h1 align="center">TFC Blacksmith Assistant</h1>
<p align="center">現在のゲージから最短の鍛造手順を計算し、各操作を自動化します。</p>
<p align="center"><strong>Windows x64 · TerraFirmaCraft 1.20.x · v0.9.2</strong></p>

## ダウンロード

機能と設定は共通です。迷ったら Portable を選んでください。

| Windows x64 | サイズ | 版の選び方 |
|:---|---:|:---|
| **[⬇ Portable](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Portable.exe)** | 65.47 MB | ランタイム同梱。インストール不要です。 |
| **[⬇ Lite](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Lite.exe)** | 0.80 MB | 次のランタイムの x64 版が必要です。 [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) |

[リリース](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases) · [変更履歴](../CHANGELOG.md) · [不具合を報告](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)

## 使い方

金床を開き、レシピを選択します。作業の途中からでも計算できます。

- **手動認識** · **Win + Shift + S** でボタン、条件、両方のマーカーを含む金床全体を撮影します。ウィンドウの選択は不要です。
- **自動認識** · ゲームのウィンドウを選択すると、クリックせずに手順を確認できます。下が現在値、上が目標値です。
- **自動鍛造** · Java 版のウィンドウで金床を読み取り、ボタンをクリックします。最後にゲーム内で結果を確認してください。

> [!IMPORTANT]
> キーを押すか、マウスを画面幅の 5% 以上動かすと停止します。自動化が許可された環境でのみ使ってください。

### ショートカット

**自動鍛造**を1秒間長押しすると緑色になります。ゲーム内で **A + S + D** を同時に押し、すべて離すと開始します。青は作業中です。緑のボタンをクリックすると無効になります。タイマーでキーと待ち時間を変更できます。

### 鍛造計算機

ゲームを開かずに **例 56 → 計算** を試せます。現在値と目標値（0～150）、最大3つの条件、直近の操作を新しい順に入力します。品質の予測には操作済み回数も入力してください。

### 互換性

**TerraFirma: Rebirth 2** で検証しました。TFC 標準の金床または類似の配置のみ対応します。リソースパック、GUI スケール、ツールチップで誤認識する場合があります。自動化の前に読み取り結果を確認してください。

### 言語

地球アイコンの初期設定は Windows の表示言語です。韓国語、英語、日本語は内蔵です。**↓ ダウンロード** を選ぶとすぐに適用され、オフラインでも使えます。失敗したら再度選択してください。自動選択で翻訳がない場合は英語になります。

言語一覧を24時間ごとに確認します。**更新** 後は60秒待ってください。インストール済みの公式翻訳に変更があった場合のみ更新し、手動で編集したファイルは保持します。

<details>
<summary>オフライン設定</summary>

下記のフォルダーに JSON 原本を保存します。新しい言語はテンプレートを UTF-8（例 `fr.json`）で保存し、キーと `{count}` などの変数を維持してください。地球メニューを開き直してください。

`%LOCALAPPDATA%\TFCForge\Languages`

[简体中文](../Languages/zh-Hans.json) · [繁體中文](../Languages/zh-Hant.json) · [Русский](../Languages/ru.json) · [翻訳テンプレート](../TranslationTemplate.json)

</details>

## 不具合を報告

[既存の報告](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues) · **[不具合を報告](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)**

バージョン、種類、再現手順、エラーを記載してください。認識の問題には GUI スケールと原寸の金床画像も役立ちます。フォルダーアイコンから **Logs** を開けます。報告は公開されるため個人情報は隠してください。
