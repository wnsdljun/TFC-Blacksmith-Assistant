<p align="center"><img src="../assets/forge.png" width="100" alt="TFC Blacksmith Assistant"></p>

| [English](../README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | **✓ 简体中文** | [繁體中文](README.zh-Hant.md) | [Русский](README.ru.md) |
|:---:|:---:|:---:|:---:|:---:|:---:|

<h1 align="center">TFC Blacksmith Assistant</h1>
<p align="center">从当前刻度计算最短锻造步骤，并自动完成每次操作。</p>
<p align="center"><strong>Windows x64 · TerraFirmaCraft 1.20.x · v0.9.2</strong></p>

## 下载

两个版本的功能和设置相同。不确定时请选择 Portable。

| Windows x64 | 大小 | 如何选择 |
|:---|---:|:---|
| **[⬇ Portable](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Portable.exe)** | 65.47 MB | 包含运行时，无需安装。 |
| **[⬇ Lite](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Lite.exe)** | 0.80 MB | 需要以下运行时的 x64 版本 [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) |

[全部版本](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases) · [更新记录](../CHANGELOG.md) · [报告错误](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)

## 快速入门

打开铁砧并选择配方。也可以从锻造途中继续计算。

- **手动识别** · 按 **Win + Shift + S** 截取完整铁砧界面，包括按钮、配方要求和两个指针。无需选择窗口。
- **自动识别** · 选择游戏窗口即可预览步骤，不会点击游戏按钮。下方指针是当前值，上方指针是目标值。
- **自动锻造** · 在 Java 版游戏窗口中识别铁砧后自动点击按钮。最后一次点击后请在游戏中确认结果。

> [!IMPORTANT]
> 按任意键或移动鼠标达到屏幕宽度的 5% 即可停止。请仅在允许自动操作的环境中使用。

### 快捷键

长按**自动锻造**一秒，按钮变绿后即可在游戏中同时按下 **A + S + D**，全部松开后开始。蓝色表示正在锻造。点击绿色按钮可禁用快捷键。点击计时器可调整快捷键和等待时间。

### 锻造计算器

无需启动游戏即可尝试 **示例 56 → 计算**。输入当前值和目标值（0–150）、最多三项要求以及最近的操作，最新的放在前面。要估算品质，请输入已操作次数。

### 兼容性

基于 **TerraFirma: Rebirth 2** 测试。仅支持 TFC 默认铁砧布局或相似布局。资源包、界面缩放和悬浮提示可能影响识别。自动操作前请核对读数。

### 语言

地球图标菜单默认使用 Windows 显示语言。内置韩语、英语和日语。选择标有 **↓ 下载** 的语言即可安装并切换，随后可离线使用。失败时请重新选择。自动模式找不到翻译时使用英语。

每 24 小时检查一次语言列表。点击 **刷新** 后需等待 60 秒。仅更新已安装且有变化的官方翻译，保留手动修改的文件。

<details>
<summary>离线安装</summary>

将 JSON 原文件保存到以下目录。添加语言时请将模板另存为 UTF-8 文件，例如 `fr.json`，保留键名和 `{count}` 等变量。重新打开语言菜单即可。

`%LOCALAPPDATA%\TFCForge\Languages`

[简体中文](../Languages/zh-Hans.json) · [繁體中文](../Languages/zh-Hant.json) · [Русский](../Languages/ru.json) · [翻译模板](../TranslationTemplate.json)

</details>

## 报告错误

[搜索问题](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues) · **[报告错误](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)**

请提供版本号、版本类型、复现步骤和错误信息。识别问题请附上界面缩放比例及原始大小的铁砧截图。点击文件夹图标可找到 **Logs**。报告公开可见，请先隐藏个人信息。
