---
layout: post
title: "'프롬프트 17개' 가 아니라 '마크다운 파일 17개' — AI 콘텐츠 엔진 글 정리와 검증"
date: 2026-12-04 21:05:53 +0900
categories: [AI, 자동화]
tags: [콘텐츠자동화, 프롬프트, 컨텍스트엔지니어링, ClaudeProjects, 스킬그래프]
---

텔레그램 AI 채널에 이런 요약이 돌았다. *"17가지 AI 프롬프트 템플릿을 활용한 자동화 콘텐츠 엔진 구축 방법이 공개됐다. 하나의 에이전트와 17개의 상호 연결된 프롬프트 템플릿으로, 아이디어 하나를 플랫폼별 게시물 여러 개로 바꾼다."*

출처는 X 사용자 Ronin(@DeRonin_)이 2026-04-10 에 올린 X 아티클 **"How To Build Own Content Engine? (FULL COURSE)"** 다 ([원문](https://x.com/DeRonin_/status/2042604279077237170)). 원문을 직접 읽어 보면 요약과 결이 조금 다르다. 17개는 **프롬프트 템플릿이 아니라 마크다운 파일** 이고, 핵심은 "좋은 프롬프트" 가 아니라 **에이전트에게 매번 같은 맥락을 주는 폴더 구조** 다.

이 글은 ① 원문이 실제로 말하는 구조를 정리하고, ② 그 구조가 왜 작동하는지(또는 어디서 과장인지)를 Anthropic 공식 문서에 비춰 본다.

> 원문은 개인 크리에이터의 경험담이다. 비용 절감액이나 "훅이 성과의 80%" 같은 수치는 **저자 주장** 이며 검증 근거가 제시되지 않았다. 아래에서도 그렇게 표시한다.

## 1. 원문이 푸는 문제

저자의 진단은 한 줄이다. AI에게 콘텐츠를 시키면 밋밋한 이유는 AI가 아니라 **맥락이 0** 이기 때문이라는 것.

> You're basically hiring a genius with amnesia every single time you start a new chat

새 채팅을 열 때마다 브랜드·독자·말투·플랫폼 규칙을 모르는 천재를 새로 고용하는 셈이고, 그래서 결과물을 사람이 20분씩 고치고, 그걸 플랫폼 수만큼 반복한다. 저자는 이 상태를 "시스템이 아니라 단계가 더 많은 잡일" 이라고 부른다.

해법으로 내놓은 것이 **스킬 그래프(skill graph)** 다. 거창한 이름이지만 실체는 단순하다.

- 마크다운 파일 여러 개가 든 폴더
- 각 파일이 지식 한 조각("노드")
- 파일끼리 `[[brand-voice]]`, `[[hooks]]` 같은 위키링크로 서로를 가리킴
- 에이전트에게 주제를 주면, 입구 파일부터 읽고 링크를 따라 관련 파일을 읽은 뒤에 글을 씀

## 2. 17개 파일, 4개 폴더

원문의 구조를 그대로 옮기면 이렇다. 입구 파일 하나와 폴더 네 개다.

| 위치 | 파일 | 역할 |
| --- | --- | --- |
| 루트 | `index.md` | **입구이자 지휘소.** 에이전트가 맨 먼저 읽는 브리핑 |
| `platforms/` | `x.md` `linkedin.md` `instagram.md` `tiktok.md` `youtube.md` `threads.md` `facebook.md` `newsletter.md` | 플랫폼별 형식·글자수·게시 빈도·문체 규칙 (8개) |
| `voice/` | `brand-voice.md` | 모든 플랫폼에 공통인 "나는 누구인가" — 원문 표현으로 DNA |
| `voice/` | `platform-tone.md` | 같은 DNA 를 플랫폼 문화에 맞게 바꾸는 다리 |
| `engine/` | `hooks.md` | 첫 줄(훅) 패턴 모음 |
| `engine/` | `repurpose.md` | 아이디어 1개 → 플랫폼별 게시물로 바꾸는 절차 |
| `engine/` | `scheduling.md` | 게시 일정 |
| `engine/` | `content-types.md` | 형식 목록 |
| `audience/` | `builders.md` `casual.md` | 독자 세그먼트 두 개. 같은 주제를 누구에게 맞출지 |

1 + 8 + 2 + 4 + 2 = 17개다. 텔레그램 요약의 "17가지 프롬프트 템플릿" 은 이 17개 파일을 말한다.

### 원문이 강조한 세 가지

**① `index.md` 는 목차가 아니라 브리핑이다.** 저자가 "가장 흔한 실수" 로 꼽은 부분이다. 파일 목록만 나열하지 말고, 내가 누구이고 이 시스템이 무엇을 하며 어떤 순서로 실행하는지를 적으라고 한다. 링크에도 맥락을 붙인다. `[[x]] — Twitter` 가 아니라 `[[x]] — 짧은 글, 훅 중심, 280자, 소문자 캐주얼, 주 5회 이상` 처럼. 그래야 에이전트가 **모든 파일을 열지 않고도** 판단할 수 있고, 원문 표현대로 "토큰도 아낀다".

**② "재포장이 아니라 재사고".** 저자가 "대부분이 여기서 망친다" 고 한 부분이다. 같은 글을 길이만 줄여 플랫폼마다 붙이는 게 아니라, 플랫폼마다 **다른 각도** 로 다시 생각하게 한다. 원문의 예시(주제: "AI로 계정 10개 운영하기")를 줄이면 이렇다.

| 플랫폼 | 각도 |
| --- | --- |
| X | 역발상 스레드. "콘텐츠 팀은 필요 없다, 마크다운 30개면 된다" |
| LinkedIn | 개인 서사, 전문적 어조, 장문 |
| Instagram | 캐러셀 7~8장, 1장에 강한 주장 |
| TikTok | 45초 화면 녹화 대본 |
| YouTube | SEO 제목 + 8분짜리 구조화 개요 |
| Newsletter | 장문 심층 |
| Threads | 대화체 핫테이크 |
| Facebook | 커뮤니티 질문형 |

**③ 처음부터 다 채우지 않는다.** 결론부의 순서는 이렇다.

1. 폴더와 빈 파일 17개를 만든다.
2. `index.md` 와 `brand-voice.md` 를 **먼저** 채운다. 이 둘이 나머지를 정한다.
3. 플랫폼 파일은 활동 중인 **3개만** 먼저.
4. `hooks.md` 와 `repurpose.md` 를 채운다. 이 둘이 "엔진" 이다.
5. AI 도구에 올리고 주제를 줘 본다.
6. 결과를 보고 파일을 고친다.
7. 매주 반복한다. 잘된 훅은 `hooks.md` 에 추가하고, 어색한 어조는 `platform-tone.md` 에서 고친다.

### 돌리는 방법 세 가지

| 방법 | 방식 | 원문 평가 |
| --- | --- | --- |
| Claude Projects | 17개 파일을 프로젝트 지식으로 올림 | 저자 추천 |
| 붙여넣기 | `index.md`·`brand-voice.md`·해당 플랫폼 파일을 채팅에 붙여넣음 | 가장 간단, 도구 무관 |
| Cursor / Claude Code | 로컬 폴더를 에이전트가 직접 읽고, **파일을 고치기도 함** | 가장 강력. 시스템이 스스로 진화 |

## 3. 왜 작동하나 — 공식 문서로 보면

원문은 경험담이지만, 구조 자체는 Anthropic 이 공식적으로 설명하는 원칙들과 맞닿아 있다.

### "맥락이 0 이라서" 는 컨텍스트 엔지니어링의 문제 정의 그대로다

Anthropic 엔지니어링 블로그의 [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) 는 에이전트 품질을 "프롬프트 문구" 보다 **모델이 보는 맥락 전체를 어떻게 구성하느냐** 의 문제로 다룬다. 원문의 "기억상실 천재" 비유가 가리키는 게 정확히 이것이다.

같은 글은 맥락을 많이 넣을수록 좋다는 생각에도 제동을 건다. 컨텍스트 창의 토큰이 늘수록 모델이 그 안의 정보를 정확히 떠올리는 능력이 떨어지는 **context rot** 이 관찰된다는 것이다. 그래서 필요한 시점에 필요한 것만 가져오는 **"just in time"** 전략과, 에이전트가 탐색하며 맥락을 점진적으로 발견하는 **progressive disclosure** 를 권한다.

원문의 `index.md` 설계 — 링크마다 한 줄 요약을 달아 "모든 파일을 열지 않고도 판단" 하게 하는 것 — 가 바로 이 원리다. 입구에서 전체 지도를 보여 주고, 실제 내용은 필요할 때 읽게 한다.

### Claude 의 스킬·메모리 기능도 같은 모양이다

- **Agent Skills** 는 파일 시스템 기반 구조로 progressive disclosure 를 구현한다. 정보를 처음부터 다 싣지 않고 필요할 때 단계적으로 불러온다 ([Agent Skills 개요](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)).
- **Claude Code 의 `CLAUDE.md`** 는 `@path/to/import` 문법으로 다른 파일을 끌어온다 ([Claude Code 메모리 문서](https://docs.claude.com/en/docs/claude-code/memory)).

원문의 "위키링크로 연결된 마크다운 폴더" 는 이것들의 손으로 만든 버전이라고 보면 된다. 필자도 이 블로그를 운영하는 봇에 비슷한 구조를 쓴다. 규칙 파일 하나가 입구가 되고, 기억 파일들이 `[[이름]]` 링크로 서로를 가리키며, 색인 파일에는 파일마다 한 줄 요약이 달려 있다. 매 세션 같은 맥락에서 출발한다는 효과는 실제로 크다.

## 4. 원문을 그대로 믿으면 안 되는 지점

### ① "Claude 가 위키링크를 따라간다" 는 도구마다 다르다

원문은 Claude Projects 에 올리면 Claude 가 `index.md` 를 읽고 링크를 따라간다고 설명한다. 하지만 Projects 는 위키링크를 해석하는 기능이 아니다. 공식 도움말에 따르면 프로젝트 지식이 컨텍스트 창 한도에 가까워지면 Claude 는 **자동으로 RAG 모드** 로 바뀌어, 지식을 통째로 싣지 않고 관련 부분을 검색해 가져온다 ([RAG for Projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)).

17개 파일 정도면 전부 컨텍스트에 들어가므로 "링크를 따라간다" 기보다 **처음부터 다 보고 있다** 에 가깝다. 파일이 많아져 RAG 로 넘어가면 어떤 파일이 실제로 읽혔는지는 검색에 달려 있다. `[[hooks]]` 라는 글자가 그 파일을 확실히 불러온다는 보장은 없다. 링크를 실제 파일 읽기로 바꿔 주는 건 원문의 세 번째 방법(Cursor·Claude Code처럼 파일 시스템을 직접 읽는 에이전트)뿐이다.

Obsidian 은 위키링크와 그래프 뷰를 기본 지원하지만 ([Obsidian Links](https://help.obsidian.md/links), [Graph view](https://help.obsidian.md/plugins/graph)), 이건 **사람이 보기 위한** 도구다. 원문도 "에이전트는 Obsidian 을 신경 쓰지 않는다" 고 인정한다.

### ② 수치는 전부 저자 주장이고, 서로 어긋난다

| 원문 표현 | 위치 |
| --- | --- |
| 월 $8~12k 에이전시 비용이 필요 없다 | 도입부 |
| 콘텐츠 제작비 월 $5K 를 대체했다 | 스킬 그래프 설명 |
| 월 $8,000 쓰던 걸 $0 으로 (LinkedIn 예시 문구) | 출력 예시 |
| 훅이 성과의 **80%** 를 결정 | `hooks.md` 절 |
| 맞는 훅이 성공의 **70%** 를 결정 | 같은 절, 몇 줄 아래 |

같은 글 안에서 절감액이 세 가지로, 훅의 비중이 두 가지로 나온다. 측정값이 아니라 수사로 읽는 게 맞다. 이 수치들의 근거는 원문에 없다.

### ③ "수동 작성 0" 과 "검토 후 게시" 는 같은 말이 아니다

원문은 "글을 한 줄도 직접 쓰지 않는다" 고 하면서, 사용법 4~5단계에서는 **"검토하고, 예약하고, 게시한다"** 고 적었다. 결론부도 "첫 버전은 완벽하지 않고, 결과를 보고 파일을 고쳐라" 다. 즉 사람의 일이 사라진 게 아니라 **쓰기에서 검토·파일 다듬기로 옮겨 간** 것이다. 이 차이를 놓치면 검토 없이 자동 게시하는 쪽으로 가기 쉽다.

### ④ 글 마지막이 참여 유도형이다

원문은 "좋아요 2,000개를 넘기면 비디오 가이드와 Research Engine 을 공개하겠다" 로 끝난다. 저자 소개도 "AI 회사의 바이럴을 설계하는" 사람이다. 이 글 자체가 저자가 말하는 콘텐츠 엔진의 산출물일 가능성을 염두에 두고 읽는 게 좋다.

## 정리

원문에서 가져갈 것은 "17개" 라는 숫자도, "프롬프트 템플릿" 이라는 말도 아니다.

- **AI가 밋밋한 이유는 매번 맥락이 0 이라서** 이고, 해법은 맥락을 파일로 고정해 매번 같은 출발점을 주는 것이다.
- **입구 파일은 목차가 아니라 브리핑** 이어야 하고, 링크마다 한 줄 요약을 달면 전부 열지 않고도 판단할 수 있다. Anthropic 이 말하는 progressive disclosure 와 같은 원리다.
- **재포장이 아니라 재사고.** 플랫폼별로 각도를 바꾸라는 지시가 `repurpose.md` 에 명시돼 있어야 한다.
- **작게 시작해서 매주 고친다.** 결국 사람이 하는 일은 글쓰기에서 파일 다듬기로 옮겨 간다.

과장된 수치를 걷어내도 남는 설계는 충분히 쓸 만하다. 다만 "링크를 따라 읽는다" 는 실제 동작을 확인하려면, 원문의 세 번째 방법처럼 파일을 직접 읽는 에이전트로 돌려 보는 게 확실하다.

## References

1. Ronin (@DeRonin_). *How To Build Own Content Engine? (FULL COURSE)*. X Article, 2026-04-10. [x.com](https://x.com/DeRonin_/status/2042604279077237170) — 본문의 구조·인용·수치의 출처. 수치는 저자 주장이며 검증 근거 미제시.
2. Anthropic. *Effective context engineering for AI agents*. Anthropic Engineering. [anthropic.com](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
3. Anthropic. *Agent Skills — Overview*. Claude Docs. [docs.claude.com](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
4. Anthropic. *Manage Claude's memory (CLAUDE.md, @ imports)*. Claude Code Docs. [docs.claude.com](https://docs.claude.com/en/docs/claude-code/memory)
5. Anthropic. *What are projects?* Claude Help Center. [support.claude.com](https://support.claude.com/en/articles/9517075-what-are-projects)
6. Anthropic. *Retrieval Augmented Generation (RAG) for Projects*. Claude Help Center. [support.claude.com](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
7. Obsidian Help. *Internal links* · *Graph view*. [help.obsidian.md/links](https://help.obsidian.md/links) · [help.obsidian.md/plugins/graph](https://help.obsidian.md/plugins/graph)
