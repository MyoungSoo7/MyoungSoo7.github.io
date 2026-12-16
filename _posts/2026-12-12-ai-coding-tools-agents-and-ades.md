---
layout: post
title: "Claude Code·Codex에 정착한 다음에도 계속 만지는 도구들 — Antigravity, Grok Build, Orca, Oh-My-Hermes, hide, 그리고 ADE"
date: 2026-12-12 19:40:00 +0900
categories: [AI, Tools]
tags: [claude-code, codex, antigravity, grok-build, orca, oh-my-hermes, hermes-agent, hide, ADE, 코딩에이전트, 하네스]
---

> 개발은 Claude Code와 Codex에 나름 정착을 했고 나머지 모델 툴들은 찔끔씩만 써왔는데, 요즘은 다시 떠오르는 Antigravity에 Grok Build를 다시 만지고 있다. 그리고 Orca를 메인으로 작업하지만, Oh-My-Hermes와 새로 쓰기 시작한 Hide도 넘나들면서 개발과 실험을 계속 한다. 그 와중에 내 마음에 쏙 드는 ADE를 만들고 싶다는 충동을 못 이겨서 t-bot 개발도 시작했다. 플러그인, 하네스는 뭐 셀 수 없이 설치하고 지우고, 끝도 없다.

**출처.** SNS에서 본 다른 개발자의 글을 옮겼다. 원작자를 찾지 못해 이름은 적지 못했다. 원작자께서 연락 주시면 이름을 넣거나 바로 내리겠다. 아래 도구 정리와 해설은 필자가 덧붙인 것이다.

(원문의 "Angigravity"는 Antigravity의 오타로 보고 고쳐 옮겼다.)

짧은 문단인데 이름이 여덟 개 나온다. 2026년 말 AI 코딩 도구를 쓰는 사람의 하루가 딱 이렇다. 이 글은 문단에 나온 도구를 **공식 페이지 기준으로** 하나씩 정리하고, 왜 이렇게 여러 개를 오가게 되는지 생각을 덧붙인다.

> **근거 범위:** 각 도구의 공식 문서·발표·GitHub README만 근거로 썼다(2026-12-12 확인). 직접 설치해 비교하지는 않았다. 가격·플랜은 자주 바뀌니 쓰기 전에 공식 페이지를 다시 보는 게 좋다.

---

## 먼저 한 장으로 보기

| 도구 | 만든 곳 | 층위 | 한 줄 |
|---|---|---|---|
| Claude Code | Anthropic | 에이전트 | 터미널·IDE·데스크톱·웹에서 도는 코딩 에이전트 |
| Codex | OpenAI | 에이전트 | CLI·데스크톱 앱·IDE 확장·클라우드로 나뉜 코딩 에이전트 |
| Antigravity | Google | 에이전트 + ADE | 에이전트 중심 개발 플랫폼. 2.0에서 데스크톱 앱·CLI·SDK |
| Grok Build | xAI | 에이전트 | 터미널에서 도는 xAI의 첫 코딩 에이전트(얼리 베타) |
| Orca | Stably AI | ADE | 여러 에이전트를 git worktree별로 나란히 돌리는 데스크톱 앱 |
| Oh-My-Hermes | 커뮤니티(비공식) | 하네스 | Nous Research Hermes Agent 위에 얹는 운영 계층 |
| hide | hide | ADE | "The ADE for humans". 여러 머신의 에이전트를 지휘 |
| t-bot | — | — | 공개된 정보를 찾지 못했다 |

표를 보면 이름들이 세 층으로 갈린다. **코드를 직접 고치는 에이전트**, 여러 에이전트를 한 화면에서 부리는 **ADE**, 그리고 에이전트의 동작을 바꾸는 **플러그인·하네스**다. 문단의 흐름도 정확히 이 순서다.

---

## 1. 에이전트 층 — Claude Code, Codex, Antigravity, Grok Build

### Claude Code

Anthropic 문서의 정의는 "코드베이스를 읽고, 파일을 고치고, 명령을 실행하고, 개발 도구와 연결되는 에이전트형 코딩 도구"다. 터미널 CLI가 기본이고 VS Code·JetBrains 확장, 데스크톱 앱, 웹(claude.ai/code)에서도 같은 엔진이 돈다. `CLAUDE.md`(저장소에 `AGENTS.md`가 있으면 그것도 읽는다), 스킬, 훅, MCP, 서브에이전트로 동작을 바꿀 수 있다. 문단에서 말하는 "플러그인, 하네스"를 붙이는 자리가 바로 여기다.

### Codex

OpenAI는 Codex를 여러 표면으로 나눠 제공한다. 터미널의 Codex CLI("터미널에서 코드를 살펴보고, 고치고, 실행한다"), 데스크톱 앱, IDE 확장, 병렬 작업을 클라우드에서 돌리는 Codex Cloud다. Codex CLI는 2025년 4월 오픈소스로 처음 나왔다([openai/codex](https://github.com/openai/codex)). `codex exec`로 스크립트와 CI에서도 부를 수 있다.

### Antigravity

구글이 2025년 11월 Gemini 3와 함께 공개한 "에이전트형 개발 플랫폼"이다. 발표 글은 에이전트가 "사이드바의 챗봇에 머물러선 안 된다"고 했다. 처음엔 macOS·Windows·Linux용 데스크톱 IDE로, 개인 사용자는 퍼블릭 프리뷰 기간 무료였다.

"다시 떠오르는"이라는 표현에는 이유가 있다. 2026년 5월 19일 Google I/O에서 **Antigravity 2.0**이 나왔다. 여러 에이전트를 동시에 돌리고 서브에이전트 워크플로를 짜는 데스크톱 앱, 새 CLI, 그리고 커스텀 에이전트를 만드는 SDK가 붙었다. 구글은 Gemini CLI 사용자에게 새 CLI로 옮기라고 안내했다(TechCrunch). IDE에서 출발해 에이전트와 ADE를 함께 가진 플랫폼이 된 셈이다. 설정 화면 해설은 [예전 글](/2026/09/27/antigravity-general-settings-explained/)에 있다.

### Grok Build

xAI의 첫 코딩 에이전트로, 2026년 5월 얼리 베타로 나왔다. xAI 발표는 "터미널에서 바로 도는 새 코딩 에이전트"라고 소개한다. 눈에 띄는 기능은 이렇다.

- **플랜 모드:** 계획을 먼저 보여 주고, 승인·코멘트·수정한 뒤에 실행한다. 바뀐 내용은 diff로 보여 준다.
- **기존 설정 재사용:** `AGENTS.md`, 플러그인, 훅, 스킬, MCP 서버를 그대로 읽는다.
- **서브에이전트:** 큰 작업을 병렬 서브에이전트로 쪼개고, 원하면 각자 git worktree에서 돌린다.
- **헤드리스 모드(`-p`)**와 **ACP(Agent Client Protocol)** 지원.

SuperGrok·X Premium+ 구독자에게 열려 있다. 두 번째 항목이 중요하다. 다른 에이전트용으로 만들어 둔 `AGENTS.md`·스킬·MCP를 그대로 가져갈 수 있으니, "다시 만져 보는" 비용이 낮다.

---

## 2. ADE 층 — Orca, hide, 그리고 ADE라는 말

### ADE가 뭔가

ADE는 Agentic Development Environment의 줄임말이다. Warp의 설명이 깔끔하다. ADE는 "AI 코딩 에이전트를 덧붙인 기능이 아니라 일급 참여자로 삼아 만든" 터미널·IDE·CLI다. AI가 넣은 IDE는 주로 사람이 받아들이거나 버릴 제안을 내놓는다. ADE에서는 에이전트가 여러 단계 작업을 계획하고 명령을 실행하고 파일을 고치며, 사람은 감독한다.

내 식으로 줄이면 이렇다. **IDE는 코드를 편집하는 곳이고, ADE는 에이전트들의 일을 지휘하는 곳이다.** 에이전트가 하나일 때는 터미널이면 충분하다. 셋, 넷을 동시에 돌리기 시작하면 누가 어느 브랜치에서 무엇을 하는지, 누가 질문을 기다리는지 보는 화면이 필요해진다. 그게 ADE다.

### Orca

[Orca](https://orca.dev/)는 Stably AI가 만든 MIT 라이선스 데스크톱 앱이다. 여러 코딩 에이전트를 나란히 돌리되 **작업마다 자기 git worktree**를 준다. 에이전트를 채팅 UI로도, 날 CLI 터미널로도 돌릴 수 있고, diff·브라우저·터미널이 한 앱에 있다. 코디네이터 에이전트가 워커 에이전트에게 일을 나눠 주는 오케스트레이션도 있다. Claude Code, Codex, Grok, Antigravity를 포함해 "어떤 CLI 에이전트든" 붙는다고 README가 밝힌다. 오케스트레이션 구조는 [예전 글](/2026/12/01/orca-agent-orchestration-run-task-dispatch/)에서 자세히 뜯어봤다.

### hide

문단의 "Hide"는 [hide](https://withhide.dev/)로 보인다. 같은 문단에 나온 도구들과 지원 목록이 겹치고, 스스로를 ADE라고 부르기 때문이다. 다만 이름이 흔해서 단정하지는 않는다.

hide는 스스로를 **"The ADE for humans"**라고 소개한다. 목표를 말하면 Conductor가 PR 단위로 계획을 세우고, 고른 머신에서 PR마다 에이전트를 띄우고, 사람의 결정이 필요할 때만 묻는다. 모든 에이전트를 프로젝트·작업·PR별로 한눈에 보는 화면이 있고, 기다리는 질문과 승인을 맨 위로 올린다.

- **지원 에이전트:** Claude Code, Codex, Antigravity, Grok, Pi, omp. 각자 원래 로그인을 쓴다.
- **플랫폼:** macOS·Windows·Linux, 그리고 iPhone·Android 앱.
- **가격·라이선스:** 개인 Free 플랜이 있고, 소스는 FSL("fair source")로 공개돼 있다.

Orca가 "한 머신에서 여러 worktree"에 가깝다면, hide는 "여러 머신의 에이전트를 PR 단위로 지휘"하는 쪽에 무게를 둔다.

---

## 3. 하네스 층 — Oh-My-Hermes, 그리고 끝없는 플러그인

### Hermes Agent와 Oh-My-Hermes

Hermes Agent는 Nous Research가 MIT로 공개한 에이전트다. PyPI 설명은 "경험에서 스킬을 만들고, 쓰면서 고쳐 나가는 자기 개선형 AI 에이전트"다.

[oh-my-hermes](https://github.com/rlaope/oh-my-hermes)(OMH)는 그 위에 얹는 **비공식 운영 계층**이다. README가 먼저 못 박는 점은 Hermes를 고치거나 바꾸지 않는다는 것이다. 사용자는 계속 Hermes와 대화하고, OMH는 각자 레인에서 병렬로 일하는 "동료"를 붙인다.

- **레인별 모델:** 레인마다 `ultrabrain`·`deep`·`quick` 같은 작업 범주를 달고, 범주가 모델 체인과 추론 강도를 정한다. 공급자가 모델을 거절하면 체인의 다음 모델로 넘어간다.
- **`/dag-ulw` 그래프 실행:** 목표를 작은 노드의 그래프로 쪼개 준비된 노드부터 병렬로 돌리고, 별도 노드가 목표 달성을 검사한다.
- **필요할 때 부르는 스킬:** `omh-*` 전문 스킬이 100개 넘게 있고 라우터가 골라 쓴다.
- **근거 기반 상태 표시:** "Plan · not run", "Test · verified"처럼 단계와 확신도를 같이 보여 준다.

이름이 oh-my-zsh를 떠올리게 하는 것도 우연이 아닐 것이다. 원본 도구는 그대로 두고 그 위에 설정·스킬·워크플로를 겹겹이 얹는 방식이다. 같은 이름의 다른 저장소도 있어서, 여기서는 README가 가장 자세한 rlaope/oh-my-hermes를 기준으로 했다.

### "플러그인, 하네스는 셀 수 없이 설치하고 지우고"

문단의 마지막 문장이 사실 가장 공감 가는 대목이다. 지금 에이전트들은 모두 같은 확장 지점을 연다. `AGENTS.md`/`CLAUDE.md` 같은 지침 파일, 스킬, 훅, MCP 서버, 서브에이전트다. Grok Build가 출시하자마자 남의 `AGENTS.md`와 MCP 설정을 그대로 읽겠다고 한 것도 이 흐름이다.

확장 지점이 같으니 플러그인을 바꿔 끼우는 비용이 낮고, 그래서 더 자주 갈아 끼우게 된다. 다만 하네스를 설치하는 일은 남이 짠 지침과 스크립트를 에이전트에게 쥐여 주는 일이기도 하다. 전역 설정 폴더를 덮어쓰거나 권한 확인을 끄라고 안내하는 설치 스크립트도 흔하다. 하나를 깔기 전에 무엇을 어디에 복사하는지 한 번은 읽어 보는 습관이 필요하다.

---

## 4. t-bot — 결국 내 ADE를 만들고 싶어진다

t-bot이라는 이름으로는 공개된 정보를 찾지 못했다. 다만 이 흐름 자체는 자연스럽다. 에이전트는 몇 개로 수렴했고, 그 에이전트들을 부리는 ADE는 Antigravity, Orca, hide처럼 저마다 철학이 다르다. worktree 단위냐 PR 단위냐, 한 머신이냐 여러 머신이냐, 언제 사람에게 묻느냐가 다 다르다. 이 차이가 곧 "일하는 방식"이라서, 쓰다 보면 남의 ADE에 내 방식을 맞추기보다 내 방식에 맞는 ADE를 만들고 싶어진다.

## 정리

- **에이전트 층**(Claude Code, Codex, Grok Build, Antigravity CLI)은 기능이 비슷해지고 있다. 플랜 모드, 서브에이전트, worktree, 헤드리스 모드, `AGENTS.md`·스킬·MCP 지원은 이제 기본이다.
- 차이는 **ADE 층**(Orca, hide, Antigravity 데스크톱)에서 벌어진다. 여러 에이전트를 어떤 단위로 나누고, 사람에게 언제 묻는지가 제품마다 다르다.
- **하네스 층**(Oh-My-Hermes, 각종 스킬·플러그인)은 가장 빨리 바뀌고, 가장 많이 설치하고 지우는 곳이다. 설치 전에 무엇을 덮어쓰는지 확인하자.
- 그러니 도구를 여러 개 넘나드는 건 산만함이라기보다, 아직 정답이 없는 ADE 층을 탐색하는 과정에 가깝다.

## References

1. Anthropic, "Claude Code overview". <https://code.claude.com/docs/en/overview>
2. OpenAI, "Codex CLI" 문서. <https://developers.openai.com/codex/cli/>
3. OpenAI, Codex CLI 저장소. <https://github.com/openai/codex>
4. TechCrunch, "OpenAI debuts Codex CLI, an open source coding tool for terminals", 2025-04-16. <https://techcrunch.com/2025/04/16/openai-debuts-codex-cli-an-open-source-coding-tool-for-terminals>
5. Google Developers Blog, "Build with Google Antigravity, our new agentic development platform", 2025-11-20. <https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/>
6. TechCrunch, "Google launches Antigravity 2.0 with an updated desktop app and CLI tool", 2026-05-19. <https://techcrunch.com/2026/05/19/google-launches-antigravity-2-0-with-an-updated-desktop-app-and-cli-tool/>
7. xAI, "Grok Build" 발표. <https://grok.com/news/grok-build-cli>
8. Stably AI, Orca 저장소. <https://github.com/stablyai/orca>
9. hide 공식 사이트. <https://withhide.dev/>
10. Nous Research, Hermes Agent (PyPI). <https://pypi.org/project/hermes-agent>
11. rlaope, oh-my-hermes README. <https://github.com/rlaope/oh-my-hermes>
12. Warp, "What Is an Agentic Development Environment (ADE)?", 2026-08-31. <https://www.warp.dev/articles/what-is-an-agentic-development-environment>
