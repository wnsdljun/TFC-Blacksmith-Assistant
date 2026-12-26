<p align="center"><img src="assets/forge.png" width="100" alt="TFC Blacksmith Assistant"></p>
<h1 align="center">TFC Blacksmith Assistant</h1>
<p align="center">Read the anvil, find the shortest forging sequence, and automate each strike.<br>
모루 화면에서 현재 진행도를 읽고 최단 단조 순서를 계산해 자동으로 작업합니다.</p>
<p align="center"><strong>Windows x64 · TerraFirmaCraft 1.20.x · v0.9.0</strong></p>

## Download · 다운로드

**Pick one EXE.** Both editions have the same features and share your settings. If you're unsure, choose **Portable**.

**둘 중 하나만 받으세요.** 기능과 설정은 동일합니다. .NET 설치 여부를 모르면 **Portable**을 추천합니다.

| Windows x64 | Size · 크기 | Which one should I choose? · 선택 기준 |
|:---|---:|:---|
| **[⬇ Portable](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.0/TFCForge-v0.9.0-win-x64-Portable.exe)** | 65.45 MB | Includes the runtime. Download and run.<br>런타임 포함 · 설치 없이 바로 실행 |
| **[⬇ Lite](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.0/TFCForge-v0.9.0-win-x64-Lite.exe)** | 0.78 MB | Requires [.NET 10 Desktop Runtime **x64**](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) for Windows.<br>해당 런타임이 이미 설치되어 있다면 더 작은 Lite를 선택하세요. |

[All releases · 전체 버전](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases)　 ·　 [Changelog · 변경 기록](CHANGELOG.md)　 ·　 [Report a bug · 오류 제보](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)

## Quick start · 시작하기

Open the anvil and select a recipe. You can start partway through a job.<br>
모루에서 레시피를 선택하세요. 이미 작업 중이어도 현재 위치부터 계산합니다.

| Mode · 기능 | How to use · 사용법 |
|---|---|
| **From clipboard**<br>수동 인식 | Press **Win + Shift + S** and capture the whole anvil panel, including both markers. No window selection needed.<br>두 커서가 보이도록 모루 전체를 캡처한 뒤 수동 인식을 누르세요. |
| **Auto detect**<br>자동 인식 | Select the game window to read it once and preview the steps.<br>게임 창을 선택하고 자동 인식을 누르면 클릭 없이 순서만 확인합니다. |
| **Auto forge**<br>자동 작업 | Select a Java game window. The app reads the recipe and clicks the buttons for you.<br>Java 게임 창에서 모루를 판독한 뒤 실제로 버튼을 클릭합니다. |

> [!IMPORTANT]
> **To stop, press a key or move the mouse at least 5% of the screen width.** Check the result in game after the final click. Use automation only where server rules permit it.
>
> **키를 누르거나 마우스를 화면 가로폭의 5% 이상 움직이면 중단됩니다.** 마지막 클릭 후 게임에서 결과를 확인하세요. 자동화가 허용된 서버에서만 사용하세요.

### Shortcut · 단축키

Hold **Auto forge** for one second. Green means the shortcut is enabled. With the game focused, press **A + S + D** together and release all three. Blue means forging is in progress. Click the green button to disable the shortcut. Use the timer button to change the shortcut or timing.

**자동 작업**을 1초간 길게 누르면 녹색으로 바뀝니다. 게임 창에서 **A + S + D**를 함께 눌렀다 모두 떼면 작업이 시작됩니다. 파란색은 작업 중입니다. 녹색 버튼을 클릭하면 단축키가 꺼집니다. 옆의 타이머 버튼에서 단축키와 대기시간을 바꿀 수 있습니다.

<details>
<summary>Calculator and settings · 단조 계산기와 설정</summary>

Try **Forge calculator → Example 56 → Calculate** without opening the game. Enter the current and target values (0–150), up to three rules and recent actions, newest first. Enter the total number of strikes already used to estimate quality. The lower marker is your current value, the upper marker is the target.

게임 없이 **단조 계산기 → 예시 56 → 계산하기**로 연습할 수 있습니다. 아래 커서는 현재값, 위 커서는 목표값입니다. 레시피 조건은 최대 3개까지 입력하고 최근 작업은 최신순으로 넣으세요. 예상 품질을 보려면 이미 진행한 누적 횟수도 입력하세요.

The folder icon opens `%LOCALAPPDATA%\TFCForge`. Both editions store preferences in `settings.json`. Resetting settings restores automatic language selection, 50% volume, default timings and the disabled A+S+D shortcut. Custom translations remain in place.

폴더 아이콘으로 설정 폴더를 열 수 있습니다. 설정 초기화 시 언어 자동 선택, 음량 50%, 기본 대기시간과 A+S+D로 돌아가며 단축키는 꺼집니다. 외부 번역 파일은 유지됩니다.

</details>

### Compatibility · 호환성

Tested with **TerraFirma: Rebirth 2**. Recognition supports **TFC only** and expects the default anvil layout or a close match. Keep the game visible, clear tooltips and check both markers and recipe rules before automating.

**TerraFirma: Rebirth 2**에서 개발했습니다. **TFC 기본 모루와 배치가 같거나 비슷한 화면만 지원합니다.** 다른 모드나 리소스팩, GUI 배율에서는 오인식할 수 있습니다. 창을 가리는 요소와 툴팁을 치우고 자동 인식으로 먼저 확인하세요.

## Languages · 언어

The globe menu follows Windows by default. **한국어 · English · 日本語** work offline. **简体中文 · 繁體中文 · Русский** download from GitHub on first use and are cached locally. If unavailable, the app falls back to English.

지구본 메뉴의 기본값은 Windows 표시 언어입니다. 한국어·영어·일본어는 내장되어 있습니다. 중국어 간체·번체와 러시아어는 처음 사용할 때 내려받아 저장합니다. 다운로드에 실패하면 영어로 표시됩니다.

<details>
<summary>Offline setup and custom translations · 오프라인 설치와 외부 번역</summary>

Save [简体中文](Languages/zh-Hans.json), [繁體中文](Languages/zh-Hant.json) or [Русский](Languages/ru.json) as raw JSON in `%LOCALAPPDATA%\TFCForge\Languages`. Reopen the globe menu. To add a language, copy [TranslationTemplate.json](TranslationTemplate.json) as a UTF-8 file such as `fr.json`. Keep the keys and placeholders such as `{count}` unchanged.

오프라인에서는 위 JSON 원본을 설정 폴더의 Languages에 저장한 뒤 지구본 메뉴를 다시 여세요. 번역을 추가하려면 양식을 언어 코드에 맞게 복사하고 키와 중괄호 안의 변수는 그대로 유지하세요.

</details>

## Support · 오류 제보

[Search existing issues · 기존 제보 검색](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues)　 ·　 **[New bug report · 오류 제보하기](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)**

Include the app version, edition, steps to reproduce and any error message. For recognition problems, include the GUI scale and an original-size anvil screenshot. Reports are public. Remove personal information before sharing screenshots or log excerpts.

앱 버전, Portable/Lite 구분, 재현 순서와 오류 문구를 알려주세요. 인식 문제라면 GUI 배율과 모루 원본 크기 캡처가 도움이 됩니다. 폴더 아이콘으로 **Logs**를 열어 오류 시점의 기록만 첨부해도 됩니다. **제보는 공개되므로 개인정보와 채팅 내용은 가려 주세요.**
