<p align="center"><img src="assets/forge.png" width="100" alt="TFC Blacksmith Assistant"></p>

| **✓ English** | [한국어](docs/README.ko.md) | [日本語](docs/README.ja.md) | [简体中文](docs/README.zh-Hans.md) | [繁體中文](docs/README.zh-Hant.md) | [Русский](docs/README.ru.md) |
|:---:|:---:|:---:|:---:|:---:|:---:|

<h1 align="center">TFC Blacksmith Assistant</h1>
<p align="center">Find the shortest forging sequence from your current gauge and automate each strike.</p>
<p align="center"><strong>Windows x64 · TerraFirmaCraft 1.20.x · v0.9.2</strong></p>

## Download

Both editions share features and settings. If unsure, pick Portable.

| Windows x64 | Size | Choose one edition |
|:---|---:|:---|
| **[⬇ Portable](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Portable.exe)** | 65.47 MB | Includes the runtime. Download and run. |
| **[⬇ Lite](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Lite.exe)** | 0.80 MB | Requires the x64 version of [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) |

[Releases](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)

<a name="quick-start--시작하기"></a>

## Quick start

Open the anvil and choose a recipe. You can start midway through a job.

- **From clipboard** · Capture the entire anvil with **Win + Shift + S**, including the buttons, recipe rules and both markers. No window selection needed.
- **Auto detect** · Select the Minecraft window to read it once without clicking. The lower marker is the current value, the upper one is the target.
- **Auto forge** · Select a Java game window. After recognition the app clicks the buttons for you. Check the result in game after the last click.

> [!IMPORTANT]
> Stop by pressing a key or moving the mouse at least 5% of the screen width. Use automation only where allowed.

### Shortcut

Hold **Auto forge** for one second to enable the shortcut. Green means ready. With the game focused, press **A + S + D** together and release all three. Blue means forging. Click the green button to disable. Use the timer button to change the shortcut or timing.

### Forge calculator

Try **Example 56 → Calculate** without opening the game. Enter the current and target values (0–150), up to three rules and recent actions, newest first. Enter the total strikes already used to estimate quality.

### Compatibility

Tested with **TerraFirma: Rebirth 2**. Only TFC anvils with the default or a similar layout are supported. Resource packs, GUI scale and tooltips can affect recognition. Check the readings before automating.

### Languages

The globe menu follows Windows by default. Korean, English and Japanese are built in. Select a language marked **↓ Download** to install and apply it. Installed translations work offline. If a download fails, select the language again. Automatic mode falls back to English.

The language catalog refreshes every 24 hours. **Refresh** checks it now and then waits 60 seconds. Only changed, installed official translations are updated. Custom files are preserved.

<details>
<summary>Offline setup</summary>

Save a raw JSON file in the settings folder shown below. To add a language, copy the template as UTF-8, e.g. `fr.json`, preserving keys and placeholders such as `{count}`. Reopen the globe menu.

`%LOCALAPPDATA%\TFCForge\Languages`

[简体中文](Languages/zh-Hans.json) · [繁體中文](Languages/zh-Hant.json) · [Русский](Languages/ru.json) · [Translation template](TranslationTemplate.json)

</details>

## Report a bug

[Search issues](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues) · **[Report a bug](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)**

Include the version, edition, steps to reproduce and error message. For detection issues include the GUI scale and original-size anvil screenshot. The folder icon opens settings and **Logs**. Reports are public. Remove private details first.
