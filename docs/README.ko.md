<p align="center"><img src="../assets/forge.png" width="100" alt="TFC Blacksmith Assistant"></p>

| [English](../README.md) | **✓ 한국어** | [日本語](README.ja.md) | [简体中文](README.zh-Hans.md) | [繁體中文](README.zh-Hant.md) | [Русский](README.ru.md) |
|:---:|:---:|:---:|:---:|:---:|:---:|

<h1 align="center">TFC Blacksmith Assistant</h1>
<p align="center">현재 게이지에서 가장 짧은 단조 순서를 찾고 망치질을 자동으로 진행합니다.</p>
<p align="center"><strong>Windows x64 · TerraFirmaCraft 1.20.x · v0.9.2</strong></p>

## 다운로드

두 버전의 기능과 설정은 같습니다. 잘 모르겠다면 Portable을 받으세요.

| Windows x64 | 용량 | 버전 선택 |
|:---|---:|:---|
| **[⬇ Portable](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Portable.exe)** | 65.47 MB | 런타임 포함. 설치 없이 바로 실행합니다. |
| **[⬇ Lite](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases/download/v0.9.2/TFCForge-v0.9.2-win-x64-Lite.exe)** | 0.80 MB | 다음 런타임의 x64 버전이 필요합니다. [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) |

[전체 버전](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/releases) · [변경 기록](../CHANGELOG.md) · [오류 제보하기](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)

## 시작하기

모루를 열고 레시피를 선택하세요. 이미 진행 중인 작업도 이어서 계산할 수 있습니다.

- **수동 인식** · **Win + Shift + S**로 작업 버튼, 레시피 조건과 두 커서가 모두 보이게 모루 전체를 캡처하세요. 창을 선택할 필요는 없습니다.
- **자동 인식** · 마인크래프트 창을 선택하면 클릭 없이 작업 순서를 확인할 수 있습니다. 아래 커서는 현재값, 위 커서는 목표값입니다.
- **자동 작업** · Java 게임 창에서 모루를 읽은 뒤 실제로 버튼을 클릭합니다. 마지막 클릭 후 게임에서 결과를 확인하세요.

> [!IMPORTANT]
> 키를 누르거나 마우스를 화면 가로폭의 5% 이상 움직이면 중단됩니다. 자동화가 허용된 환경에서만 사용하세요.

### 단축키

**자동 작업**을 1초간 길게 누르면 녹색으로 바뀝니다. 게임 창에서 **A + S + D**를 함께 눌렀다 모두 떼면 시작합니다. 파란색은 작업 중입니다. 녹색 버튼을 클릭하면 단축키가 꺼집니다. 타이머에서 단축키와 대기시간을 바꿀 수 있습니다.

### 단조 계산기

게임 없이 **예시 56 → 계산하기**로 연습하세요. 현재값과 목표값(0~150), 최대 3개 조건과 최근 작업을 최신순으로 입력합니다. 예상 품질을 보려면 누적 작업 횟수도 입력하세요.

### 호환성

**TerraFirma: Rebirth 2**에서 개발했습니다. TFC 기본 모루와 배치가 같거나 비슷한 화면만 지원합니다. 리소스팩, GUI 배율, 툴팁에 따라 오인식할 수 있으므로 자동 작업 전에 판독값을 확인하세요.

### 언어

지구본 메뉴의 기본값은 Windows 표시 언어입니다. 한국어·영어·일본어는 내장되어 있습니다. **↓ 다운로드**가 표시된 언어를 누르면 설치 후 바로 적용되며 오프라인에서도 쓸 수 있습니다. 실패하면 같은 언어를 다시 선택하세요. 자동 모드에서 번역을 찾지 못하면 영어로 표시됩니다.

언어 목록은 24시간마다 확인합니다. **새로 고침**을 누르면 즉시 확인하며 다음 요청까지 60초간 기다립니다. 설치된 공식 번역 중 변경된 파일만 업데이트하며 직접 수정한 파일은 유지합니다.

<details>
<summary>오프라인 설치</summary>

아래 설정 폴더에 JSON 원본을 저장하세요. 새 언어를 추가하려면 양식을 UTF-8 파일(예: `fr.json`)로 복사하고 키와 `{count}` 같은 변수는 그대로 유지하세요. 지구본 메뉴를 다시 열면 목록이 갱신됩니다.

`%LOCALAPPDATA%\TFCForge\Languages`

[简体中文](../Languages/zh-Hans.json) · [繁體中文](../Languages/zh-Hant.json) · [Русский](../Languages/ru.json) · [번역 양식](../TranslationTemplate.json)

</details>

## 오류 제보하기

[기존 제보 검색](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues) · **[오류 제보하기](https://github.com/wnsdljun/TFC-Blacksmith-Assistant/issues/new?template=bug_report.yml)**

버전, Portable/Lite 구분, 재현 순서와 오류 문구를 알려주세요. 인식 문제라면 GUI 배율과 원본 크기의 모루 캡처가 도움이 됩니다. 폴더 아이콘으로 **Logs**를 열 수 있습니다. 제보는 공개되므로 개인정보와 채팅은 가려 주세요.
