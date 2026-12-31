<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="ATS, Agent Token Status. 코딩 에이전트의 남은 한도를 macOS 메뉴바에서 바로 확인하세요.">
</p>

<p align="center">
  <a href="https://github.com/Studio-Ham/ATS-Releases/releases/latest"><img src="./assets/readme/download.svg" width="280" alt="macOS용 ATS 다운로드"></a>
</p>

<p align="center">
  무료 · macOS 13 이상 · Apple Silicon<br>
  <a href="https://github.com/Studio-Ham/ATS-Releases/releases"><img src="https://img.shields.io/github/downloads/Studio-Ham/ATS-Releases/ATS.dmg?displayAssetName=false&amp;label=%EB%88%84%EC%A0%81%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C&amp;labelColor=436456&amp;color=013B24" alt="ATS.dmg 누적 다운로드 수"></a>
</p>

**ATS는 Codex, Claude Code, Antigravity의 남은 한도와 초기화 시각을 메뉴바에 보여 줍니다.** 터미널이나 웹 페이지를 열지 않아도 지금 얼마나 더 쓸 수 있는지 알 수 있습니다.

*ATS shows your remaining Codex, Claude Code and Antigravity limits in the macOS menu bar.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/showcase-dark.png">
  <img src="./assets/readme/showcase-light.png" width="100%" alt="메뉴바의 Codex, Claude Code, Antigravity 항목과 각 항목을 눌렀을 때 열리는 한도 창. 5시간 한도와 주간 한도의 남은 비율과 초기화 시각이 보입니다.">
</picture>

## 설치

1. [최신 버전](https://github.com/Studio-Ham/ATS-Releases/releases/latest)에서 `.dmg` 파일을 받습니다.
2. 파일을 열고 **ATS**를 **응용 프로그램** 폴더로 옮깁니다.
3. ATS를 실행하고 메뉴바에 생긴 아이콘을 눌러 계정을 연결합니다.

## 계정 연결

쓰는 서비스만 연결하면 됩니다. 나머지는 설정에서 숨길 수 있습니다.

| 서비스 | 먼저 필요한 것 |
| --- | --- |
| **Codex** | 없음. ChatGPT 계정으로 바로 로그인 |
| **Claude Code** | [Claude Code](https://code.claude.com/docs/en/setup) 설치 |
| **Antigravity** | [Antigravity CLI](https://antigravity.google/docs/getting-started/?tab=cli) 1.5.28 이상 설치 |

<details>
<summary>설치했는데 ATS가 찾지 못한다면</summary>

<br>

ATS는 아래 위치에 설치된 도구만 사용합니다. 다른 방법으로 설치했다면 공식 설치 방법으로 다시 설치해 주세요.

- Claude Code: `~/.local/bin/claude`
- Antigravity CLI: `~/.local/bin/agy`

</details>

## 할 수 있는 일

- **원하는 만큼만 표시:** 5시간, 주간, 둘 다, 아이콘만 중에서 고릅니다.
- **자동 새로고침:** 1분, 5분, 15분마다 한도를 다시 확인합니다.
- **작업 중 표시:** 에이전트가 일하는 동안 아이콘이 움직입니다. Codex와 Claude Code는 설정의 **대화 감지**에서 폴더 읽기를 허용해야 합니다.
- **자동 실행:** Mac에 로그인하면 ATS가 함께 켜집니다.
- **업데이트 알림:** 새 버전이 나오면 앱에서 알려 줍니다.

## 메뉴바 숫자 읽기

숫자는 **남은 비율**입니다. `5H 72%`는 5시간 한도가 72% 남았다는 뜻입니다.

| 표시 | 뜻 |
| --- | --- |
| `5H` / `W` | 5시간 한도 / 주간 한도 |
| `0%` | 한도를 모두 사용함 |
| `—` | 아직 확인하지 못했거나 해당 한도가 없음 |
| `38%?` | 일부 모델의 한도를 확인하지 못함 |

Antigravity는 모델 그룹마다 한도가 다릅니다. 메뉴바에는 가장 적게 남은 그룹이 표시됩니다.

## 개인정보와 문의

ATS는 자체 계정 서버를 운영하지 않습니다. 로그인과 한도 조회는 각 서비스의 명령줄 도구가 처리합니다. 자세한 내용은 [개인정보 처리방침](PRIVACY.md)에 있습니다.

문제가 생기면 앱의 **더 보기 > 문제 보고…** 또는 [Issues](https://github.com/Studio-Ham/ATS-Releases/issues)에 남겨 주세요. Issues는 누구나 볼 수 있으니 개인정보는 빼고 적어 주세요.

<sub>ATS는 비공식 앱입니다. OpenAI, Anthropic, Google과 제휴하거나 이들이 제작한 제품이 아닙니다.</sub>
