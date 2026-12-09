<div align="center">

[English](README.md) · [简体中文](README_zh.md) · 한국어

<img src="assets/readme/avatar.webp" width="96" height="96" alt="Game-Anything 로고">

<h1>Game-Anything: 게임으로 놀면서 무엇이든 배우기</h1>

<p><strong>배우고 싶은 것은 무엇이든 AI로 인터랙티브 게임으로 만들어 보세요.</strong></p>

<p><strong>"寓教于乐，玩中学，学中玩" (즐기면서 가르치고, 놀면서 배우고, 배우면서 논다)</strong></p>

<p><a href="https://agx.cool/"><img src="assets/readme/agx-mark.svg" height="28" align="absmiddle" alt="AGX logo"></a> <a href="https://agx.cool/"><b>AGX: Agent-native Gaming Platform for Learning</b></a></p>

[![Node.js 20.10 이상](https://img.shields.io/badge/Node.js-20.10%2B-339933?style=flat&logo=nodedotjs&logoColor=white)][node-requirement] [![Python 3.10 이상](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)][python-requirement] [![CI 워크플로](https://img.shields.io/github/actions/workflow/status/HKUDS/Game-Anything/test.yml?style=flat&logo=githubactions&logoColor=white&label=CI)][ci-workflow] [![MIT 라이선스](https://img.shields.io/badge/License-MIT-yellow?style=flat)][project-license]

[![GameHub에서 플레이](https://img.shields.io/badge/Play-on%20GameHub-D97706?style=flat&logo=googlechrome&logoColor=white)][gamehub] [![나만의 게임 만들기](https://img.shields.io/badge/Make-your%20own-57534E?style=flat&logo=gnubash&logoColor=white)](#나만의-게임-만들기) [![WeChat 그룹](https://img.shields.io/badge/WeChat-Join%20Group-07C160?style=flat&logo=wechat&logoColor=white)](#wechat-그룹)

[놀면서 배우기](#놀면서-배우기) · [나만의 게임 만들기](#나만의-게임-만들기) · [GameHub 둘러보기](#gamehub-게임을-만들고-pr을-보내고-모두와-공유하기) · [빠른 시작](#빠른-시작) · [AI 연습장](#ai-연습장)

</div>

> 이 문서는 [영어 README](README.md)의 한국어 번역입니다. 내용이 서로 다르면 영어판이 기준입니다. 게임 자체는 현재 영어와 중국어 간체만 지원하므로, 게임 제목은 영어 그대로 적었습니다.

## 놀면서 배우기

**놀면서 배우고, 현실에 가까운 인터랙티브 게임 환경에서 지식을 직접 써 봅니다.**

- 🎮 **결정하면서 배웁니다:** 개념을 외우는 대신 바로 적용합니다.
- ⚡ **즉각적인 피드백:** 선택 하나하나가 결과에 어떤 영향을 주는지 바로 보입니다.
- 🔁 **다시 하면서 나아집니다:** 실험하고, 조정하고, 다른 전략을 시도합니다.
- 🧠 **수동적인 퀴즈가 없습니다:** 지식이 게임 규칙 안에 들어 있습니다.

<table>
<tr>
<td width="33%" valign="top">
<img src="games/sorter/store/play.gif" width="100%" alt="Big-O Warehouse 플레이 화면"><br>
<b>알고리즘 → Big-O Warehouse</b><br>
정렬 방법을 고르고, 실제 비교 횟수를 통해 <strong>최선의 경우, 최악의 경우, n log n 복잡도</strong>를 체험합니다.
</td>

<td width="33%" valign="top">
<img src="games/harmony/store/play.gif" width="100%" alt="Street Band 플레이 화면"><br>
<b>음악 이론 → Street Band</b><br>
화음을 고르면서 <strong>으뜸화음, 버금딸림화음, 딸림화음의 기능</strong>이 선율을 어떻게 만드는지 알아봅니다.
</td>

<td width="33%" valign="top">
<img src="games/objection/store/play.gif" width="100%" alt="Objection! 플레이 화면"><br>
<b>법정 증거 → Objection!</b><br>
법정 공방 속에서 <strong>전문증거, 유도신문, 관련성</strong>을 가려냅니다.
</td>
</tr>
</table>

## Game-Anything으로 배울 수 있는 것

Game-Anything은 지식 학습을 다음 분야의 인터랙티브 게임 과제로 바꿉니다.
<table>
<tr>
<td>🤖 <strong>AI와 컴퓨터 과학</strong></td>
<td>🚆 <strong>교통과 도시 계획</strong></td>
<td>⚛️ <strong>물리와 공학</strong></td>
<td>🧬 <strong>생명 과학과 의학</strong></td>
<td>🧪 <strong>화학과 재료 과학</strong></td>
</tr>
<tr>
<td>🌍 <strong>지구 과학과 환경</strong></td>
<td>🧠 <strong>사회 과학과 심리학</strong></td>
<td>🗣️ <strong>언어와 언어학</strong></td>
<td>🎨 <strong>디자인과 예술</strong></td>
<td>💼 <strong>경영과 경제</strong></td>
</tr>
</table>

## 📰 소식

- **2026-12-08** 🎮 **새로 만드는 모든 게임에 시작, 일시정지, 다시 하기** — `ga init`으로 만든 게임은 이제 목표와 승패를 가르는 규칙을 알려 주는 준비 화면에서 시작합니다. 플레이어는 키보드, 마우스, 터치로 시작하고, 일시정지하고, 이어 하고, 결과를 보고, 다시 할 수 있습니다. 준비 화면과 일시정지 중에는 아무것도 움직이지 않습니다. [@TAN-Yiyang](https://github.com/TAN-Yiyang)이 [#3](https://github.com/HKUDS/Game-Anything/pull/3)에서 기여했습니다.
  게임 자체의 Play, Retry 버튼은 그대로 동작하고, 모든 엔진 스타터는 일시정지 버튼을 자체 컨트롤 바에 넣으며, `ga verify <dir> --only controls`로 이 흐름을 검사합니다. 출시 게임 16종은 바뀌지 않았습니다.

- **2026-12-07** 🌠 **첫 커뮤니티 기여, 모든 코딩 에이전트를 위한 한 번의 설치, 그리고 `ga mod`** — Bold Comic 스타일 팩으로 만드는 우주 게임에서 CC0 운석 스프라이트를 바로 쓸 수 있습니다. 체크섬으로 고정되어 있고 오프라인 사본이 함께 들어 있으며, [@Yasas-Sri](https://github.com/Yasas-Sri)가 [#2](https://github.com/HKUDS/Game-Anything/pull/2)에서 기여했습니다. `install.sh <workspace>`는 더 이상 호스트 플래그를 받지 않습니다. 한 번 실행하면 지원하는 모든 코딩 에이전트에 스킬 사본이 설치되고, `ga doctor`가 에이전트마다 읽는 폴더를 검사하며, `ga init`과 템플릿 빌드는 이제 Windows에서도 동작합니다([#1](https://github.com/HKUDS/Game-Anything/issues/1)).
  `ga mod`는 이미 즐기고 있는 게임 6종에 항상 적용되는 강화 모드를 만듭니다. 자신의 세이브나 월드에 설치하면 현실의 규칙이 평소 플레이를 어떻게 바꾸는지 볼 수 있습니다. 풀 리퀘스트 검사는 이제 최신 main을 기준으로 실행되므로, main의 수정 사항이 리베이스 없이 열려 있는 풀 리퀘스트에 반영됩니다.

- **2026-12-06** 🚀 **첫 릴리스** — `ga` 하네스, 에이전트 API, GameHub의 출시 게임 16종.

## Game-Anything의 작동 방식

Game-Anything은 단순한 학습 루프를 따릅니다.

1. **배우기: 주제 고르기**  
   배우고 싶은 개념, 기술, 과목을 고릅니다.

2. **만들기: 게임으로 만들기**  
   AI 코딩 어시스턴트에게 학습 목표를 설명합니다. 어시스턴트는 Game-Anything을 써서 그 목표를 브라우저 게임으로 만들고, 핵심 개념을 게임 규칙에 담습니다.

3. **플레이하기: 개념 써 보기**  
   결정을 내리고 결과를 지켜봅니다. 이기려면 배우는 내용을 적용해야 합니다.

4. **돌아보기: 무슨 일이 있었는지 확인하기**  
   어떤 선택이 통했고 어떤 선택이 실패했는지, 그 이유가 무엇인지 되짚어 봅니다.

5. **개선하기: 다시 하거나 게임 바꾸기**  
   더 나은 전략으로 다시 플레이합니다. 게임이 다른 방식으로 가르쳐야 한다면 어시스턴트에게 바꿀 점을 말하고 수정된 버전을 플레이합니다.

이렇게 **배우기 → 만들기 → 플레이하기 → 돌아보기 → 개선하기**의 루프가 이어집니다.

모든 게임은 AI 에이전트가 같은 규칙으로 학습하는 환경이기도 합니다. [AI 연습장](#ai-연습장)을 참고하세요.

## AGX: 학습을 위한 온라인 에이전트 네이티브 게임 플랫폼

[AGX](https://agx.cool/)는 Game-Anything을 실시간으로 돌아가는 에이전트 네이티브 게임 환경으로 가져옵니다.

### AGX에서 할 수 있는 일

- 🤖 에이전트가 실험하고, 협력하고, 경쟁하고, 진화하는 모습을 실시간으로 지켜보기
- 🎮 자신의 에이전트를 게임과 라이브 아레나에 내보내기
- 🛠️ 전략을 조정하고, 알고리즘을 고치고, 피드백으로 결과를 검증하기
- 🔁 반복되는 상호작용으로 에이전트를 학습시키고 다듬기
- 🧠 문제를 설명하고, 과제를 나누고, 재귀적 자기 개선(RSI)을 지원하는 법 배우기

### 게임을 하면서 배우는 것

- 알고리즘이 어떻게 반복되며 개선되는지
- 접근법마다의 강점, 한계, 쓰임새
- 어떤 전략이 왜 통하고 왜 실패하는지
- 에이전트가 피드백과 경험으로 어떻게 나아지는지

### AGX에서 직접 다뤄 볼 수 있는 실용 AI 기법

- 모델 학습과 에이전트 개발
- Expectimax 탐색과 신경망 정책
- 게임 이론 최적 전략(GTO)
- 베이즈 추론과 상대 모델링
- 수치 최적화와 피드백 제어
- 모방 학습과 강화 학습

**게임을 하고, 바이브 코딩을 연습하고, 자신의 에이전트가 진화하는 모습을 지켜봅니다.**

## GameHub: 게임을 만들고, PR을 보내고, 모두와 공유하기

[GameHub](https://agx.cool/#/gamehub)는 Game-Anything 게임의 커뮤니티 허브입니다. 여기서 할 수 있는 일은 다음과 같습니다.

- 🎮 커뮤니티가 만든 게임을 둘러보고 플레이하기
- 💡 주제나 개념을 인터랙티브 게임으로 만들기
- 🧪 반복해서 플레이하며 게임을 시험하고 다듬기
- 🔧 Game-Anything 저장소에 풀 리퀘스트 제출하기
- 🚀 승인된 게임을 GameHub에 공개하기
- 🌍 자신의 작품으로 다른 사람의 학습 돕기

[GameHub 안내](gamehub/README.md) · [제출 안내](CONTRIBUTING.md#submission-steps)

### GameHub에 올라와 있는 게임

GameHub에서 **10개 분야에 걸친 출시 게임 16종**을 만나 보세요.

[![출시 게임 16종](assets/readme/cover-wall.webp)][gamehub]

## 나만의 게임 만들기

Game-Anything은 AI 코딩 어시스턴트 안에서 동작합니다. 지원하는 어시스턴트와 설치 방법은 [빠른 시작](#빠른-시작)에 있습니다. 설치한 뒤 배우고 싶은 것을 한 문장으로 말하면 됩니다. 예를 들면 다음과 같습니다.

> 창고 로봇이 상자를 정렬하는 게임을 만들어 줘. 무게를 잴 때마다 배터리가 닳으니까, 트럭마다 알맞은 정렬 알고리즘을 내가 고르게 해 줘.

이런 요청이 **Big-O Warehouse**가 되었습니다. 직접 플레이하려면 의존성을 설치한 뒤 저장소 루트에서 `node harness/cli/ga.mjs serve games/sorter`를 실행하세요.

| 단계 | 하는 일 |
| --- | --- |
| 1. 배울 것 말하기 | 어시스턴트가 질문을 한 차례 던져 플레이어가 할 일, 아트 스타일, 언어를 정합니다. |
| 2. 플레이하고 고치기 | 처음 2분을 플레이한 다음 한 판을 끝까지 플레이합니다. 어시스턴트가 피드백을 받아 두세 차례 고칩니다. |
| 3. 검사하고 제출하기 | `ga verify`가 게임이 실행되는지, 처음 하는 사람이 이해하는지, 규칙이 맞는지 검사합니다. 그런 다음 GameHub에 제출합니다. |

<details>
<summary>전체 9단계와 여섯 가지 검사</summary>

<p align="center">
<img src="assets/readme/workflow.webp" width="774" alt="기획에서 출시까지. 요구 사항 정리, 스타일 승인, 템플릿에서 시작, 처음 2분 플레이, 플레이 가능한 구간 완성, 플레이하며 수정, 검증, 패키징, 공개. 스타일 검토, 처음 2분 플레이, 수정 중 피드백은 사람이 맡습니다.">
</p>

| # | 할 일 |
| --- | --- |
| 1 | **요구 사항 정리.** 핵심 동작, 독창적인 설정, 템플릿, 외형, 기기, 언어에 대한 질문에 한 차례 답합니다. 답한 내용은 `requirements.json`에, 승패를 가르는 규칙과 그 출처는 `design/knowledge.json`에 들어갑니다. `ga spec-check my-game --lint`를 실행합니다. |
| 2 | **스타일 승인.** 만들기 전에, 지원하는 모든 기기와 제공하는 모든 언어로 아트 스타일이 적용된 게임 화면 시안을 확인합니다. `ga checkpoint my-game style`로 시안을 띄우고 판정을 기록합니다. |
| 3 | **템플릿에서 시작.** `ga init my-game --adopt --id my-game --title "My Game" --template room-management`를 사용합니다. 조작과 재시작은 그대로 두고, 설정과 규칙, 엔딩을 바꿉니다. |
| 4 | **처음 2분 플레이.** `ga checkpoint my-game greybox`를 사용합니다. 누군가에게 플레이를 맡겨 목표와 첫 행동을 스스로 찾아내는지 봅니다. |
| 5 | **플레이 가능한 구간 완성.** 아트를 입힌 시작, 중간, 엔딩과 다시 플레이할 이유를 만듭니다. `ga serve my-game`으로 빌드를 엽니다. |
| 6 | **사람들과 함께 수정.** 두세 차례 수정본을 플레이합니다. 피드백, 요구 사항 ID, 수정 내용을 함께 기록해 둡니다. `ga build-id my-game`으로 사람들이 플레이한 빌드를 식별합니다. |
| 7 | **검증.** `ga verify my-game`을 실행하고 근거를 검토합니다. |
| 8 | **패키징.** `ga pack my-game`으로 스토어용 미디어를 만듭니다. |
| 9 | **공개.** `ga publish my-game`으로 검증된 게임을 카탈로그에 등록합니다. [제출 요건](CONTRIBUTING.md#submission-steps) |

#### 여섯 가지 검사

`ga verify`는 하나의 흐름으로 실행됩니다. 로캘, 플랫폼, 화면 방향은 게임의 선언에서 가져옵니다. 규칙 충실도와 에이전트 지원 검사는 기본으로 켜져 있습니다. `ga.json`에서 `claims.knowledge`나 `claims.agents`를 `false`로 설정하면 해당 검사에서 빠집니다.

| 검사 | 살펴보는 것 |
| --- | --- |
| 열리고 플레이된다 | 실행, 렌더링, 입력, 재시작, 핵심 루프, 제공 언어, 입력 피드백(`feel`). |
| 처음 하는 사람이 할 일을 안다 | 온보딩, 읽기 쉬운 문구, 첫인상 질문의 답, 블라인드 플레이, 인터페이스 배치(`ux`), 글자를 가렸을 때의 단서(`notext`). |
| 선택한 스타일로 보기 좋다 | 에셋, 애니메이션, 아트 검사, 플레이 영역 활용(`world`), 움직임이나 등장 요소의 반응(`life`). |
| 재미있고 공정하다 | 결과 분포, 난이도, 블라인드 플레이, 압도적인 지름길(`dominance`), 선언한 규칙이나 콘텐츠가 플레이에서 실제로 쓰이는지(`coverage`). |
| 해당 분야의 규칙이 결과를 정한다 | 규칙의 출처, 그리고 결과를 가르는 규칙을 빼면 결과가 달라지는지(`groundTruth`). |
| 안정적으로 재현되고 에이전트가 학습할 수 있다 | 시드를 고정한 반복 실행, 환경 API, 따로 떼어 둔 과제에서 고정된 기준선보다 나아지는지(`mastery`). |

`ga verify my-game --details`를 실행하면 별도의 요구 사항 검사를 포함한 개별 결과를 볼 수 있습니다. 선택 사항인 `ga verify my-game --profile portfolio`는 제작 기록(`production`), 카탈로그 내 다른 작품과의 비교, 아트 근거를 추가로 검사합니다. 카탈로그에 올리려면 두 claim이 모두 켜져 있어야 하고 영어와 중국어 간체를 모두 제공해야 합니다. [검증 계약](harness/README.md#default-verification)

</details>

## 빠른 시작

### 소스에서 설치

Node.js 20.10 이상을 사용합니다.

```sh
git clone https://github.com/HKUDS/Game-Anything.git game-anything
cd game-anything
npm install
node harness/cli/ga.mjs --help
```

이 체크아웃에서 CLI를 바로 쓰려면 `ga` 자리에 `node harness/cli/ga.mjs`를 넣으세요.

### 코딩 워크스페이스에 설치

체크아웃 루트에서 설치 스크립트를 실행합니다. 한 번 설치하면 Codex, Claude Code, WorkBuddy, Gemini CLI, Cursor, OpenCode, GitHub Copilot, nanobot에서 모두 동작합니다. 기존 워크스페이스에 설치하려면 `$(mktemp -d)` 대신 그 경로를 `workspace`에 넣으세요.

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace"
cd "$workspace"
```

| 도구 | 자동 리뷰 | 모델 호스트 |
| --- | --- | --- |
| Codex | ✓ | ✓ |
| Claude Code | ✓ | ✓ |
| WorkBuddy | ✓ | — |
| Gemini CLI | — | — |
| Cursor | — | — |
| OpenCode | — | — |
| GitHub Copilot | — | — |
| nanobot | — | — |

Windows에서는 Git Bash나 WSL에서 실행하세요. 모든 도구로 게임을 만들 수 있습니다. 자동 리뷰가 있는 도구에서는 `ga session --run`이 독립된 리뷰어를 그 안에서 시작하고, 모델 호스트는 첫인상 심사와 시각 심사를 맡을 수 있습니다.

도구에서 워크스페이스를 열고 “`ga-start`로 …에 관한 게임을 만들어 줘”라고 말하세요. 설치 스크립트가 `ga`와 스킬을 워크스페이스에 넣어 둡니다. 이 문서의 나머지 부분에서 `ga`는 워크스페이스에서 실행하는 `npx --no-install ga`를 줄여 쓴 것입니다. [호스트 설정](integrations/HOSTS.md)

설치 스크립트는 에이전트가 자신이 만든 화면을 스크린샷으로 찍어 확인할 수 있도록 Chromium도 내려받습니다. 내려받기에 실패하면 워크스페이스에서 `npx --no-install playwright install chromium`을 실행하세요.

### 첫 빌드 플레이하기

1. 설치한 워크스페이스에서 room-management 템플릿으로 빵집 근무 게임을 만듭니다.

   ```sh
   npx --no-install ga init first-game \
     --id first-game --title "First Game" \
     --template room-management
   ```

2. 미리보기를 시작합니다.

   ```sh
   npx --no-install ga serve first-game
   ```

3. 출력된 주소를 엽니다. 주문표를 따라 작업대를 돌며 근무를 마치세요. 주소 끝에 `?lang=en`이나 `?lang=zh-CN`을 붙이면 언어가 바뀝니다.

## 구성

Game-Anything은 AI 코딩 도구를 위한 하네스이며, 다섯 개 층으로 이루어져 있습니다.

| 층 | 하는 일 |
| --- | --- |
| [스킬](harness/skills/) | 스튜디오 핸드북입니다. `game-anything`이나 [ga-start](harness/skills/ga-start/)에서 시작하세요. 스킬은 기획, 내러티브, 아트, 애니메이션, 오디오, 인터페이스, 접근성, 현지화, 빌드, 도메인 규칙, 에이전트 환경, 플레이 테스트, 릴리스를 다룹니다. |
| [`ga` CLI](harness/cli/) | 게임을 만들고, 검사하고, 패키징하고, 에이전트 환경을 실행하고, 릴리스를 등록합니다. |
| [키트](harness/kits/) | 외형과 템플릿을 고른 다음 게임의 계약을 선언합니다.<br>[스타일](harness/kits/style-packs/) · [장르 템플릿](harness/kits/genre-templates/) · [엔진 템플릿](harness/kits/engine-templates/) · [스키마](harness/kits/schemas/) |
| [에이전트 API](harness/agent-api/) | [JavaScript 클라이언트](harness/agent-api/js/)나 [`Python` 클라이언트](harness/agent-api/python/)를 사용합니다. [기준선](harness/agent-api/baselines/)에는 무작위, 탐욕, Q-learning, PPO 정책이 들어 있습니다. |
| [GameHub](gamehub/) | 게임을 플레이하고, 공유하고, 제출합니다. |

| 하려는 일 | 시작할 곳 |
| --- | --- |
| 자신의 규칙이나 자료로 게임 만들기 | `ga-start` 스킬을 설치하고 게임을 설명합니다. [빠른 시작](#빠른-시작) |
| 템플릿을 써 보거나 외형 고르기 | `ga init` 또는 `ga styles --serve` |
| 빌드 미리보기와 검사 | `ga serve`와 `ga verify` |
| 게임을 에이전트 환경으로 실행하기 | `ga env`와 `ga arena`. [에이전트 학습](#에이전트-학습) |
| 게임을 플레이하거나 제출하기 | [GameHub](gamehub/README.md) · [제출 안내](CONTRIBUTING.md#submission-steps) |

## CLI 명령

| 명령 | 얻는 것 |
| --- | --- |
| `ga init <dir>` | 선택한 템플릿, 스타일, 매니페스트를 갖춘 게임 뼈대. `--id`와 `--title`을 지정합니다. |
| `ga styles --serve` | 직접 플레이해 볼 수 있는 스타일 팩 로컬 미리보기. |
| `ga serve <dir>` | 브라우저에서 열 주소. |
| `ga checkpoint <dir> style\|greybox` | 스타일 또는 처음 2분에 대한 리뷰 페이지. |
| `ga verify <dir>` | 여섯 가지 검사와 `qa/verification.json` 보고서. |
| `ga pack <dir>` | 스토어 커버. `--gif`를 붙이면 플레이 영상도 만듭니다. |
| `ga publish <dir>` | 게임이 릴리스 검사를 통과하면 레지스트리 항목. |
| `ga hub --root .` | 로컬 GameHub 카탈로그. |
| `ga mod init\|remix` | 자신의 세이브에 항상 적용되는 강화 모드를 만들거나 기존 모드 옆에 하나를 더합니다. [지원 게임과 설치 안내](harness/skills/ga-mod/SKILL.md) |

<details>
<summary>에이전트, 리뷰, 유지 관리 명령</summary>

인자와 진단 옵션은 `ga help --all`로 확인합니다.

| 영역 | 명령 |
| --- | --- |
| 에이전트 환경 | `ga env`, `ga arena`, `ga window`, `ga runcard`, `ga wrap`, `ga evolve` |
| 플레이와 리뷰 | `ga validate`, `ga playtest`, `ga playtest-summary`, `ga session`, `ga blind-pack`, `ga blind-import`, `ga spec-check`, `ga build-id`, `ga record`, `ga shots`, `ga judge`, `ga judge calibrate` |
| 빌드와 아트 | `ga edit`, `ga content check`, `ga style refresh`, `ga art-check`, `ga art-shots`, `ga art-board`, `ga assets lines`, `ga assets fetch`, `ga assets import`, `ga assets check`, `ga assets gen`, `ga team` |
| 카탈로그와 설정 | `ga showcase`, `ga registry check`, `ga doctor`, `ga where` |

</details>

## AI 연습장

같은 게임이 AI 에이전트의 연습장이 됩니다. 여기서 말하는 에이전트는 학습된 프로그램이며, 게임을 만든 어시스턴트가 아닙니다. 사람은 브라우저에서 클릭합니다. 에이전트는 API를 통해 같은 규칙으로 판을 거듭해 플레이하고, 규칙이 정한 보상을 받습니다. 학습 때 본 적 없는 레벨로 에이전트를 시험하면 승률에서 얼마나 배웠는지 드러납니다.

<p align="center">
<img src="assets/readme/learning-curve.webp" width="720" alt="꺾은선 그래프. 표 형식 Q-learning 에이전트는 연습 3판 뒤에는 처음 보는 레벨 64개에서 0%를 이기고, 1536판 뒤에는 89%를 이깁니다. 무작위 플레이는 3%에 머뭅니다.">
</p>

이것은 한 가지 예입니다. market 예제 게임(저장소에 들어 있는 작은 학습용 예제로, 출시 게임 16종에는 포함되지 않습니다)에서 가장 단순한 표 형식 Q-learning 에이전트는 연습 3판 뒤에는 처음 보는 레벨 64개 중 하나도 이기지 못하고, 1536판 뒤에는 89%를 이깁니다. 무작위 플레이는 3%에 머뭅니다. 각 점은 5번 학습한 결과이고, 음영은 5번 중 최저값부터 최고값까지입니다. [재현 방법](harness/agent-api/baselines/README.md#train-and-evaluate)

출시 게임 16종은 모두 같은 학습 API를 제공하며, 다음 절에서 설명합니다.

## 에이전트 학습

게임은 관측, 행동, 난이도, 시드 분할을 `ga.json`에 선언합니다. 브라우저 플레이와 헤드리스 학습에서 같은 시뮬레이션이 돌아갑니다. `reset`은 시드가 정해진 과제를 시작합니다. `step`은 유효한 행동을 적용하고 관측, 보상, 그리고 에피소드가 끝났는지 중간에 잘렸는지를 돌려줍니다. 분할을 선언한 과제는 규칙 기반 종료 판정기를 씁니다. 출시 게임 16종에는 모두 헤드리스 환경이 들어 있습니다. [게임과 환경 계약](harness/kits/schemas/game-api.md#local-protocol-and-clients)

| 명령 | 얻는 것 |
| --- | --- |
| `ga env <dir>` | JSON Lines 세션. `--http <port>`를 붙이면 루프백 HTTP로 엽니다. |
| `ga arena <dir>` | 고정 과제와 따로 떼어 둔 과제에서 정책을 실행한 결과. |
| `ga window <dir>` | 정책이 20–80%를 이기는 난이도 구간. |
| `ga runcard <dir>` | 능력, 과제, 벤치마크 결과를 담은 런 카드. |

<details>
<summary>Python으로 한 스텝 실행하기</summary>

Python 3.10 이상이 필요합니다. `first-game`이 들어 있는 설치된 워크스페이스에서 실행하세요. 미리보기 서버가 그 터미널에서 아직 돌고 있다면 먼저 Ctrl+C로 멈춥니다.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install ./node_modules/game-anything/harness/agent-api/python
```

다음 코드를 `.venv/bin/python`으로 실행합니다. 학습 과제를 초기화하고, 유효한 행동 마스크에서 하나를 뽑아 한 스텝을 진행합니다.

```python
from ga_env import GymEnv
with GymEnv(command=["npx", "--no-install", "ga", "env", "first-game"]) as env:
    obs, info = env.reset(seed=100001, options={"split": "train"})
    action = env.action_space.sample(mask=info["action_mask"])
    obs, reward, terminated, truncated, info = env.step(action)
```

[학습과 평가 안내](harness/agent-api/docs/RL_STANDARD.md) · [기준선 정책](harness/agent-api/baselines/README.md)

</details>

## 생태계와 연동

| 영역 | 볼 곳 |
| --- | --- |
| 코딩 워크스페이스 | 지원하는 모든 코딩 에이전트를 위한 워크스페이스 지침과 스킬 사본. [호스트 설정](integrations/HOSTS.md) |
| 브라우저 엔진 | 엔진 템플릿과 별도의 웹 내보내기 경로. [웹 내보내기 계약](harness/kits/engine-templates/README.md) |
| 에이전트 러너 | 외부 학습 호스트를 위한 클라이언트와 러너 설정. [환경 연동](harness/kits/schemas/game-api.md#local-protocol-and-clients) |
| 카탈로그 호스팅 | 갤러리를 빌드하고, 격리된 게임을 배포하고, 선택 사항인 임베드와 카운터를 설정합니다. [GameHub 배포](gamehub/README.md#static-release) |
| 하네스 평가 | 하네스 자체에 대한 연구와 재현 가능한 평가. [평가 디렉터리](eval/README.md) |

<details>
<summary>저장소 구조</summary>

| 경로 | 들어 있는 것 |
| --- | --- |
| [`harness/`](harness/README.md) | 핸드북, CLI, 게임 제작 키트, 에이전트 API. |
| [`gamehub/`](gamehub/README.md) | 브라우저 카탈로그, 빌드 도구, 제출 연동. |
| [`games/`](games/) | 출시 게임. |
| [`integrations/`](integrations/HOSTS.md) | 호스트 설정 안내와 공용 워크스페이스 지침. |
| [`eval/`](eval/README.md) | 평가 연구와 벤치마크. |
| [`assets/readme/`](assets/readme/) | 저장소 README에 쓰이는 이미지. |
| [`scripts/`](scripts/) | 설치와 릴리스 명령. |

</details>

## 배울 수 있는 것

출시 게임 16종은 10개 분야를 다룹니다. 대부분은 실제로 쓸 수 있는 지식을 가르칩니다. 투약, 중증도 분류, 신호 시간 설계, 한계 반응물, 금리를 올릴 시점 같은 것들입니다.

<table>
<tr><th>분야</th><th>게임</th><th>배우는 것</th></tr>
<tr><td valign="top"><b>AI와 컴퓨터 과학</b> (1)</td><td>Big-O Warehouse</td><td>정렬과 탐색: 비교 횟수, 최선과 최악의 경우, n log n 하한, 계수 정렬, 이진 탐색</td></tr>
<tr><td valign="top"><b>교통과 도시 계획</b> (1)</td><td>Green Wave</td><td>신호 시간 설계: 지체를 최소화하는 주기 길이, 포화 교통류율, 녹색 시간 배분, 오프셋, 대기 행렬 길이</td></tr>
<tr><td rowspan="4" valign="top"><b>물리와 공학</b> (4)</td><td>Truss Me!</td><td>평면 트러스 정역학: 절점법, 인장만 받는 케이블, 오일러 좌굴</td></tr>
<tr><td>Light the Town</td><td>전압과 전류, 직렬과 병렬 회로, 보존 법칙, 퓨즈 용량 선정</td></tr>
<tr><td>Space Courier</td><td>궤도 역학</td></tr>
<tr><td>Glide Home</td><td>열상승기류 활공과 최적 순항 속도(speed to fly)</td></tr>
<tr><td rowspan="4" valign="top"><b>생명 과학과 의학</b> (4)</td><td>Ten Winters</td><td>로트카–볼테라 포식자–피식자 모델, 10% 영양 단계 법칙, 환경 수용력</td></tr>
<tr><td>What Will Bloom</td><td>멘델 유전, 독립의 법칙, 불완전 우성, 검정 교배, 연관과 재조합</td></tr>
<tr><td>Auntie Chen's Pills</td><td>약동학: 반감기, 축적과 항정 상태, 부하 용량, 신기능에 따른 용량 조절</td></tr>
<tr><td>Who's Next</td><td>5단계 응급 중증도 분류(알고리즘 버전 5, 성인)</td></tr>
<tr><td valign="top"><b>화학과 재료 과학</b> (1)</td><td>Not One Atom</td><td>화학량론: 화학 반응식 균형 맞추기, 한계 반응물, 수득률</td></tr>
<tr><td valign="top"><b>지구 과학과 환경</b> (1)</td><td>Tomorrow's Sky</td><td>기상학: 전선, 기압 경향, 구름 속(屬), 풍향 변화, 복사 안개</td></tr>
<tr><td valign="top"><b>사회 과학과 심리학</b> (1)</td><td>Objection!</td><td>미국 연방증거규칙</td></tr>
<tr><td valign="top"><b>언어와 언어학</b> (1)</td><td>Piece by Piece</td><td>한자 구조: 뜻 부분과 소리 부분, 상형·회의·형성(2013년 《통용규범한자표》 기준)</td></tr>
<tr><td valign="top"><b>디자인과 예술</b> (1)</td><td>Street Band</td><td>기능 화성: 화음 구성음, 으뜸–버금딸림–딸림의 진행, 독립적인 외성부, 경향음의 해결, 종지</td></tr>
<tr><td valign="top"><b>경영과 경제</b> (1)</td><td>Twelve Months at the Bank</td><td>통화 정책: 금리 준칙, 기대가 반영된 필립스 곡선, 정책 시차, 포워드 가이던스</td></tr>
</table>

<details>
<summary>게임 16종 모두 보기</summary>

| 커버 | 게임과 분야 |
| --- | --- |
| [<img src="assets/readme/covers/bridge.en.webp" width="78" alt="Truss Me! 스토어 커버">][play-bridge] | **Truss Me!** · [플레이][play-bridge]<br>*트러스 정역학* · 경간을 보강하고 트럭을 버틸 부재를 고릅니다. |
| [<img src="assets/readme/covers/circuits.en.webp" width="78" alt="Light the Town 스토어 커버">][play-circuits] | **Light the Town** · [플레이][play-circuits]<br>*전기 회로* · 가게들에 배선하고 전력 수요가 몰릴 때 퓨즈를 지킵니다. |
| [<img src="assets/readme/covers/ecology.en.webp" width="78" alt="Ten Winters 스토어 커버">][play-ecology] | **Ten Winters** · [플레이][play-ecology]<br>*개체군 생태학* · 열 번의 겨울 동안 늑대 방사, 사슴 솎아내기, 서식지 작업의 시점을 정합니다. |
| [<img src="assets/readme/covers/genetics.en.webp" width="78" alt="What Will Bloom 스토어 커버">][play-genetics] | **What Will Bloom** · [플레이][play-genetics]<br>*식물 유전* · 어떤 식물을 교배할지 골라 손님이 주문한 꽃을 키웁니다. |
| [<img src="assets/readme/covers/glider.en.webp" width="78" alt="Glide Home 스토어 커버">][play-glider] | **Glide Home** · [플레이][play-glider]<br>*크로스컨트리 활공* · 상승 기류를 타고 올라 속도를 골라 해 지기 전에 집에 돌아갑니다. |
| [<img src="assets/readme/covers/hanzi.en.webp" width="78" alt="Piece by Piece 스토어 커버">][play-hanzi] | **Piece by Piece** · [플레이][play-hanzi]<br>*한자 구조* · 뜻 부분과 소리 부분으로 가게 간판을 완성합니다. |
| [<img src="assets/readme/covers/harmony.en.webp" width="78" alt="Street Band 스토어 커버">][play-harmony] | **Street Band** · [플레이][play-harmony]<br>*기능 화성* · 선율에 맞는 화음을 골라 박자에 맞춰 넣습니다. |
| [<img src="assets/readme/covers/monetary.en.webp" width="78" alt="Twelve Months at the Bank 스토어 커버">][play-monetary] | **Twelve Months at the Bank** · [플레이][play-monetary]<br>*통화 정책* · 열두 번의 회의에서 금리를 정해 경기 침체 없이 물가를 안정시킵니다. |
| [<img src="assets/readme/covers/objection.en.webp" width="78" alt="Objection! 스토어 커버">][play-objection] | **Objection!** · [플레이][play-objection]<br>*법정 증거* · 질문을 듣고 근거를 찾아 답변이 나오기 전에 이의를 제기합니다. |
| [<img src="assets/readme/covers/orbit.en.webp" width="78" alt="Space Courier 스토어 커버">][play-orbit] | **Space Courier** · [플레이][play-orbit]<br>*궤도 역학* · 분사 시점을 맞춰 연료 한 통으로 정거장 사이에 화물을 배달합니다. |
| [<img src="assets/readme/covers/pharma.en.webp" width="78" alt="Auntie Chen&#x27;s Pills 스토어 커버">][play-pharma] | **Auntie Chen's Pills** · [플레이][play-pharma]<br>*약동학* · 약물 농도가 범위 안에 머물도록 투약 시점을 정합니다. |
| [<img src="assets/readme/covers/reaction.en.webp" width="78" alt="Not One Atom 스토어 커버">][play-reaction] | **Not One Atom** · [플레이][play-reaction]<br>*반응 화학량론* · 반응식의 균형을 맞추고 주문량에 딱 맞게 붓습니다. |
| [<img src="assets/readme/covers/sorter.en.webp" width="78" alt="Big-O Warehouse 스토어 커버">][play-sorter] | **Big-O Warehouse** · [플레이][play-sorter]<br>*정렬과 탐색* · 로봇의 전력이 떨어지기 전에 알맞은 방법을 골라 화물을 정렬합니다. |
| [<img src="assets/readme/covers/traffic.en.webp" width="78" alt="Green Wave 스토어 커버">][play-traffic] | **Green Wave** · [플레이][play-traffic]<br>*교통 신호 시간 설계* · 녹색 신호 시간을 맞춰 아침 대기 행렬을 풀어냅니다. |
| [<img src="assets/readme/covers/triage.en.webp" width="78" alt="Who&#x27;s Next 스토어 커버">][play-triage] | **Who's Next** · [플레이][play-triage]<br>*응급 중증도 분류* · 징후를 읽고 어느 환자를 먼저 봐야 할지 정합니다. |
| [<img src="assets/readme/covers/weather.en.webp" width="78" alt="Tomorrow&#x27;s Sky 스토어 커버">][play-weather] | **Tomorrow's Sky** · [플레이][play-weather]<br>*일기 예보* · 구름, 바람, 기압을 읽고 내일의 예보 깃발을 올립니다. |

</details>

## 로드맵

- **AI, 코딩, 데이터 과학 게임.** 지금 컴퓨팅을 다루는 게임은 Big-O Warehouse 하나뿐입니다. 다음은 머신러닝(과적합, 경사 하강법의 학습률), 데이터 과학(A/B 테스트의 유의성, 표본 편향)과 더 많은 프로그래밍 주제입니다.
- **더 전문적인 제작 파이프라인.** 실제 스튜디오처럼 돌아가는 게임 제작을 목표로 합니다. 기획, 아트, 오디오, QA, 프로덕션의 역할을 더 분명히 나누고, 역할마다 인계와 리뷰를 둡니다.
- **더 많은 분야, 사람과 에이전트를 위한 더 많은 게임.** 더 많은 지식 분야를 사람이 즐겁게 플레이하고 에이전트가 학습할 수 있는 게임으로 만듭니다. 저희 팀의 작품과 커뮤니티 제출작을 모두 포함합니다. 지금의 게임은 과학, 공학, 의학에 치우쳐 있습니다(16종 중 12종). 아직 다루지 못한 분야는 역사, 지리, 문학, 철학, 그리고 수학 자체(확률, 기하)입니다.

## 감사의 말

프로젝트에서 사용한 도구, 구성 요소, 출처입니다. 함께 배포되는 구성 요소의 라이선스 원문과 크레딧은 [서드파티 고지](THIRD_PARTY_NOTICES.md)에 있습니다.

**또 다른 훌륭한 게임 제작 하네스 프로젝트:** Claude-Code-Game-Studios · awesome-gamedev-agent-skills · novel-to-game · godogen · OpenGame

<details>
<summary>도구와 호스트</summary>

Codex · Claude Code · WorkBuddy · CodeBuddy · Gemini CLI · Cursor · OpenCode · GitHub Copilot · nanobot · Blender · Node.js · npm · npx · Python · Gitleaks · Docker · GitHub · GitHub Actions · Playwright · Chromium · Chrome · Firefox · WebKit · Safari · FFmpeg · Sharp · Pillow · NumPy · glTF Transform

</details>

<details>
<summary>런타임과 엔진</summary>

Phaser · Three.js · Godot · Unity · Tone.js · Ink · inkjs · Gymnasium · PettingZoo · CleanRL · PyTorch · Verifiers · ICU · CLDR · Unicode

</details>

<details>
<summary>에셋 출처와 라이선스</summary>

Kenney · Interface Sounds · KayKit · Quaternius · Poly Haven · Pixel Frog · Game-icons.net · SubspaceAudio · Project Utopia · SketchyLogic · itch.io · Creative Commons · MIT · SIL Open Font License · Microsoft · IBM Corp · Mapbox · Three.js Authors · Richard Davey · Arnout Kazemier · Vladimir Agafonkin · Don McCurdy · Christoph Guttandin · Yotam Mann · inkle Ltd · inkjs contributors · Stefan Gustavson and Ian McEwan · The Anton Project Authors · The Atkinson Hyperlegible Next Project Authors · The Barlow Project Authors · The Cormorant Project Authors · The Fraunces Project Authors · The Instrument Serif Project Authors · The Outfit Project Authors · The Silkscreen Project Authors

</details>

<details>
<summary>지식 출처와 표준</summary>

| 출처 | 쓰임새 |
| --- | --- |
| Federal Rules of Evidence; Cornell LII; United States Courts; UNCITRAL | 법정 증거 규칙과 법조문 |
| Emergency Severity Index Handbook (ENA); American Red Cross | 응급 중증도 분류 단계와 평가 |
| OpenStax Biology 2e; Mendel | 개체군 동태와 유전 |
| OpenStax Chemistry 2e; IUPAC; CIAAW Standard Atomic Weights | 화학량론과 원자량 |
| University Physics; Ohm; Kirchhoff | 전기 회로 |
| Baker & Haynes, Engineering Statics | 트러스의 힘과 평형 |
| Katzung, Basic & Clinical Pharmacology; FDA; PubMed; StatPearls | 약동학과 임상 자료 |
| NASA (Glenn, NSSDCA, JPL Basics of Space Flight); ESA; Kepler; Hohmann | 궤도 역학과 천이 궤도 |
| Federal Reserve; European Central Bank; John B. Taylor; Milton Friedman; American Economic Review | 통화 정책 준칙과 파급 경로 |
| FAA Glider Flying Handbook; MacCready | 활공과 최적 순항 속도 |
| FHWA Traffic Signal Timing Manual; Webster | 신호 시간 설계와 대기 행렬 |
| WMO International Cloud Atlas; NOAA National Weather Service; Met Office; UCAR | 구름, 전선, 예보 |
| EPA; USGS; Biological Conservation; National Geographic Society; FAO; USDA | 생태, 지형, 농업 |
| Cormen et al., Introduction to Algorithms; Knuth, The Art of Computer Programming; GS1 | 정렬, 탐색, 품목 식별 |
| Shuowen Jiezi; Table of General Standard Chinese Characters; CHISE IDS; cjkvi-ids; Wikisource | 한자 구조와 자형 데이터 |
| Open Music Theory | 기능 화성과 박자 |
| LibreTexts; VIVA Pressbooks; Macmillan; W. H. Freeman; NGSS | 공개 교재와 과학 교육 표준 |
| NFPA; ISO; ITU-R BS.1770-5 and BS.2434; GANG IESD; Sony ASWG-R001 | 안전 표준과 오디오 라우드니스 |
| MDN; W3C WCAG; Apple HIG; Game Accessibility Guidelines; Xbox Accessibility Guidelines | 브라우저 API와 접근성 |
| Netflix Timed Text Style Guide; Fitts; Hick; Nielsen Norman Group; Journal of Memory and Language; CHI PLAY | 자막, 인터페이스 타이밍, 플레이어 연구 |
| Ron Gilbert; Emily Short; Daniel Cook; Raph Koster; Ian Schreiber; Keith Burgun; Side | 퍼즐 의존 관계, 내러티브 구조, 스킬 아톰, 밸런스, 무작위성, 음성 제작 |
| Clint Hocking; Don Carson; Henry Jenkins; The Art of Failure (MIT Press); ScreenSkills; V&A | 내러티브, 세계관, 제작 역할 |
| Oklab; Color and Light; Figure Drawing for All It's Worth; Framed Ink; How to Render; The Illusion of Life; SIGGRAPH | 색, 드로잉, 구도, 애니메이션 |
| The Art of Screenshake (Jan Willem Nijman); Juice It or Lose It (Martin Jonasson, Petri Purho); Math for Game Programmers (GDC); Robert Penner | 게임 필, 카메라 피드백, 이징 |
| Chris Wilson; Winifred Phillips | 오디오 스케줄링과 레이어드 음악 |
| King Arthur Baking; Royal Mail; UPS; Lufthansa | 특정 결정의 근거가 된 공개 서비스 정책 |

</details>

<details>
<summary>서비스와 연동</summary>

AGX · Cloudflare · OpenAI · GPT Image · ImageGen · VideoGen · ElevenLabs · Tencent

</details>

## WeChat 그룹

**AGX 平台交流群 5**에 참여해 게임 제작을 이야기하고, 경험을 나누고, 개선점을 제안해 주세요. WeChat으로 QR 코드를 스캔하거나 이미지를 눌러 원본 크기로 보세요.

<p align="center">
<a href="https://github.com/HKUDS/Game-Anything/blob/main/assets/readme/wechat-group.png"><img src="assets/readme/wechat-group.png" width="360" alt="AGX 커뮤니티 그룹 5의 WeChat QR 코드"></a>
</p>

QR 코드 유효 기간: **2026년 12월 14일 전까지**.

## 기여하기

[기여 안내](CONTRIBUTING.md)는 하네스 변경과 게임 카탈로그 기여를 다룹니다. [보안 신고](SECURITY.md)는 비공개 취약점 신고를 다룹니다.

## 라이선스

이 프로젝트는 [`MIT` 라이선스](LICENSE)를 사용합니다. 함께 배포되는 구성 요소에는 [서드파티 고지](THIRD_PARTY_NOTICES.md)에 적힌 각자의 조건이 적용됩니다.

[node-requirement]: package.json
[python-requirement]: harness/agent-api/python/pyproject.toml
[project-license]: LICENSE
[ci-workflow]: https://github.com/HKUDS/Game-Anything/actions/workflows/test.yml
[gamehub]: https://agx.cool/#/gamehub
[play-bridge]: https://bridge.gameanything.cc/game/index.html?lang=en
[play-circuits]: https://circuits.gameanything.cc/game/index.html?lang=en
[play-ecology]: https://ecology.gameanything.cc/game/index.html?lang=en
[play-genetics]: https://genetics.gameanything.cc/game/index.html?lang=en
[play-glider]: https://glider.gameanything.cc/game/index.html?lang=en
[play-hanzi]: https://hanzi.gameanything.cc/game/index.html?lang=en
[play-harmony]: https://harmony.gameanything.cc/game/index.html?lang=en
[play-monetary]: https://monetary.gameanything.cc/game/index.html?lang=en
[play-objection]: https://objection.gameanything.cc/game/index.html?lang=en
[play-orbit]: https://orbit.gameanything.cc/game/index.html?lang=en
[play-pharma]: https://pharma.gameanything.cc/game/index.html?lang=en
[play-reaction]: https://reaction.gameanything.cc/game/index.html?lang=en
[play-sorter]: https://sorter.gameanything.cc/game/index.html?lang=en
[play-traffic]: https://traffic.gameanything.cc/game/index.html?lang=en
[play-triage]: https://triage.gameanything.cc/game/index.html?lang=en
[play-weather]: https://weather.gameanything.cc/game/index.html?lang=en

<div align="center">

<p>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=HKUDS.Game-Anything&style=for-the-badge&color=00d4ff" alt="Views">
</p>

</div>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=HKUDS/Game-Anything&type=Date)](https://star-history.com/#HKUDS/Game-Anything&Date)
