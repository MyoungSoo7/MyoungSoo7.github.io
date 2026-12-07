---
layout: post
title: "CodeGraph — 에이전트가 grep 대신 '미리 만든 코드 그래프'에 묻게 하는 도구"
date: 2026-12-07 20:38:20 +0900
categories: [AI, 개발도구]
tags: [CodeGraph, MCP, ClaudeCode, 코드인텔리전스, tree-sitter, 컨텍스트엔지니어링]
---

[CodeGraph](https://github.com/colbymchenry/codegraph) 는 코딩 에이전트가 코드베이스를 이해하는 방식을 바꾸려는 오픈소스 도구다. 저장소 소개는 이렇다.

> Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, … — fewer tokens, fewer tool calls, 100% local

MIT 라이선스, TypeScript + Rust 커널이고, 이 글을 쓰는 2026-12-07 기준 최신 릴리스는 [v1.6.7](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.7)(2026-11-30) 이다. 이 글은 README 와 저장소 문서만 근거로 **무엇을 풀려는 도구인지, 어떻게 동작하는지, 벤치마크를 어떻게 읽어야 하는지** 를 정리한다. 직접 돌려 본 측정은 없다. 아래 성능 수치는 전부 **개발자가 공개한 벤치마크(벤더 주장)** 이며, 방법론이 공개돼 있어 재현은 가능하지만 중립 제3자의 재현 결과는 찾지 못했다.

## 1. 풀려는 문제 — 에이전트는 매번 지도를 새로 그린다

Claude Code 같은 에이전트에게 "요청이 DB 까지 어떻게 가나?" 를 물으면, 에이전트는 보통 이렇게 일한다.

1. `grep`·`glob` 으로 후보 파일을 찾는다.
2. 파일을 하나씩 `Read` 한다.
3. 호출 경로와 의존 관계를 머릿속(컨텍스트)에서 손으로 다시 잇는다.

README 의 표현을 빌리면 "구조를 느린 방법으로 발견" 한다. 진짜 일을 시작하기도 전에 도구 호출과 왕복이 수십 번 쌓인다. 그리고 다음 세션이 되면 같은 탐색을 처음부터 다시 한다.

CodeGraph 의 답은 **구조는 미리 계산해 두고, 에이전트는 질문만 하게 하자** 다. 코드베이스의 모든 심볼·호출 관계·의존성을 그래프로 인덱싱해 두고, 에이전트에게는 MCP 도구 하나로 "관련 소스 + 그 사이 호출 경로 + 변경 영향 범위" 를 한 번에 돌려준다.

## 2. 동작 구조

README 의 How It Works 를 정리하면 네 단계다.

| 단계 | 하는 일 |
| --- | --- |
| **추출** | Rust 커널이 [tree-sitter](https://tree-sitter.github.io/) 문법으로 소스를 파싱해 노드(함수·클래스·메서드)와 엣지(호출·import·상속·구현)를 뽑는다 |
| **저장** | 로컬 SQLite 파일 `.codegraph/codegraph.db` 에 저장. 이름 검색은 SQLite [FTS5](https://www.sqlite.org/fts5.html) 전문 검색 |
| **해석** | 함수 호출 → 정의, import → 소스 파일, 상속, 프레임워크별 패턴(라우팅 등)을 연결 |
| **자동 동기화** | OS 파일 이벤트(FSEvents·inotify·ReadDirectoryChangesW)로 변경을 감시, 2초 debounce 후 바뀐 파일만 증분 반영 |

### 도구는 일부러 하나만 노출한다

MCP 서버로 붙으면 에이전트에게 보이는 도구는 **`codegraph_explore` 하나** 다. 내부에는 `callers`·`callees`·`impact`·`search` 등이 있지만 기본으로 숨겨 둔다. README 는 이유를 이렇게 적었다.

> one strong tool steers agents better than a menu of narrower ones — fewer mis-picks, and it saves context every session

도구가 여럿이면 에이전트가 잘못 고르고, 도구 설명 자체가 매 세션 컨텍스트를 먹는다는 것이다. 필요하면 `CODEGRAPH_MCP_TOOLS=explore,node,search,callers` 처럼 환경변수로 다시 열 수 있다.

### 인덱스가 낡았을 때의 안전장치

"미리 만든 인덱스" 의 약점은 코드가 바뀐 직후다. 에이전트가 방금 고친 파일을 옛 그래프로 답하면 조용한 오답이 된다. README 는 이걸 세 겹으로 막는다고 설명한다.

1. **파일 감시 + debounce 동기화** — 편집이 몰리면 한 번으로 합친다.
2. **파일별 stale 배너** — debounce 대기 중인 파일이 응답에 포함되면 `⚠️` 배너로 그 파일 이름을 알리고 "직접 Read 하라" 고 안내한다.
3. **접속 시 따라잡기** — MCP 서버가 다시 붙을 때 (크기, 수정시각) + 내용 해시로 작업 트리와 대조한다. 터미널에서 `git pull` 한 변경도 다음 세션 첫 질문 전에 반영된다.

단, README 스스로 밝힌 예외가 있다. 큰 TypeScript·Vue 저장소에서 합성되는 콜백·이벤트 엣지는 재계산 주기(`CODEGRAPH_SYNTH_MIN_INTERVAL_MS`)만큼 늦을 수 있고, **그 지연은 도구 출력에 표시되지 않는다.**

## 3. 설치

```bash
# 1) CLI 설치 (Node 불필요, 런타임 번들)
curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh
#    또는: npm i -g @colbymchenry/codegraph

# 2) 쓰는 에이전트들에 MCP 서버 연결 (새 터미널에서)
codegraph install

# 3) 프로젝트마다 인덱스 생성
cd your-project
codegraph init
```

`codegraph install` 은 Claude Code, Cursor, Codex CLI, Gemini CLI, Kiro, GitHub Copilot, Hermes Agent 등 설치된 에이전트를 찾아 MCP 설정을 넣는다. 인덱싱은 하지 않는다 — 그건 프로젝트별 `codegraph init` 이 따로 한다. 이후 동기화는 자동이다.

`curl … | sh` 가 꺼림칙하다면 npm 경로를 쓰거나, 아래 "검증된 릴리스" 절의 서명 검증을 거치면 된다.

## 4. 벤치마크 — 숫자와 함께 읽어야 할 것

### 공개된 결과 (벤더 측정)

README 의 벤치마크는 7개 오픈소스 저장소(7개 언어)에 대해, 헤드리스 Claude Code 에 아키텍처 질문 하나를 **CodeGraph 있음/없음** 으로 각 4회씩 묻고 중앙값을 비교했다. 2026-08-05 재측정, 모델은 Claude Opus 4.8 이다.

| 저장소 | 도구 호출 (있음 vs 없음) | 시간 | 토큰 | 비용 |
| --- | --- | --- | --- | --- |
| VS Code (TS, ~11k 파일) | 2 vs 28 | 58s vs 2m10s | 77% ↓ | 71% ↓ |
| Excalidraw (TS) | 2 vs 43 | 45s vs 2m42s | 84% ↓ | 78% ↓ |
| Django (Python) | 3 vs 14 | 54s vs 1m23s | 41% ↓ | 13% ↓ |
| Tokio (Rust) | 3 vs 29 | 1m3s vs 2m43s | 65% ↓ | 64% ↓ |
| OkHttp (Java) | 1 vs 6 | 33s vs 58s | 54% ↓ | 21% ↓ |
| Gin (Go) | 1 vs 7 | 28s vs 46s | 52% ↓ | 거의 같음 |
| Alamofire (Swift) | 4 vs 33 | 54s vs 2m22s | 59% ↓ | 57% ↓ |

README 가 요약한 평균은 **도구 호출 88% ↓, 53% 빠름, 토큰 62% ↓, 비용 44% ↓** 이고, CodeGraph 가 있을 때는 7개 저장소 모두에서 파일을 한 번도 열지 않았다.

### 이 벤치마크에서 좋은 점

- **대조군 오염을 막았다고 명시한다.** CodeGraph CLI 가 `PATH` 에 있으면 "없음" 쪽 에이전트도 Bash 로 CLI 를 불러 버린다. 저자는 차단 없이 돌렸을 때 **28회 중 26회** 가 그랬다고 적고, 이번 측정은 `PreToolUse` 훅으로 양쪽 모두 CLI 를 막아 오염 0/28 이라고 밝혔다. 또 **"이전에 공개한 수치는 이 차단 없이 만든 것"** 이라고 스스로 고지했다. 자기 벤치마크의 약점을 먼저 적는 경우는 드물다.
- **방법론이 구체적이다.** `claude -p --strict-mcp-config`, 저장소별 질문 원문, 비용은 `total_cost_usd`, 토큰 집계 방식까지 적혀 있어 재현할 수 있다.
- **이득이 들쭉날쭉한 이유를 설명한다.** 비용 절감은 저장소 크기가 아니라 **질문이 얼마나 많은 탐색을 요구하느냐** 를 따른다. 파일 읽기 에이전트가 28~43번 도구를 불러야 했던 질문은 57~78% 절감, 7번이면 되던 Gin 은 거의 같다.

### 그래도 주의할 점

- **벤더 측정이다.** 중립 제3자의 재현 결과는 찾지 못했다.
- **질문 유형이 한쪽이다.** 7개 모두 "X 는 어떻게 동작하나" 같은 **구조 탐색형** 질문이다. 이 도구가 가장 잘하는 종류다. 버그 수정, 한 파일 안의 리팩터링처럼 탐색이 적은 작업에서의 효과는 이 표가 말해 주지 않는다. Gin 결과가 그 방향을 암시한다.
- **질문 하나, 저장소당 4회.** 표본이 작다. 중앙값이라 극단값에는 강하지만 분산 정보는 없다.

### README 가 스스로 밝힌 비용 — 컨텍스트 점유

이 부분이 가장 인상적이다. README 는 위 수치가 **처리량** (답 하나에 든 토큰·도구·비용)일 뿐이고, **세션이 끝난 뒤 컨텍스트 창에 남아 있는 양** 은 오히려 **늘어난다** 고 적었다.

> CodeGraph's responses leave about **80% more retrieval context resident** at the end of a session than a file-reading agent's do — on VS Code, 67k tokens against 18k.

이유도 같은 메커니즘이다. CodeGraph 는 질문에 답하는 **조밀한 원문 덩어리 하나** 를 돌려주고 그게 창에 그대로 남는다. grep-and-read 에이전트는 작은 결과를 여럿 거치며 앞의 것이 밀려난다. 그래서 "처리한 토큰은 적고, 남아 있는 토큰은 많다" 가 동시에 참이다. README 의 권고는 "작은 컨텍스트 창으로 긴 세션을 돌린다면 이걸 예산에 넣어라" 다. 세부 측정은 [residual-context-occupancy.md](https://github.com/colbymchenry/codegraph/blob/main/docs/benchmarks/residual-context-occupancy.md) 에 있다.

긴 세션을 자주 돌리는 사람이라면 "토큰 62% 절감" 보다 이 한 줄이 더 중요할 수 있다.

## 5. 커버리지 — 정적 분석의 천장

임팩트 분석은 의존 그래프가 얼마나 완전한지에 달려 있다. README 는 언어별로 "다른 파일이 의존하는 것으로 해석된 소스 파일의 비율" 을 실제 저장소에서 쟀다고 공개한다. 대부분 85~100% 다.

Java·Spring 을 주로 쓰는 입장에서 눈여겨볼 줄은 프레임워크 라우팅 쪽이다.

| 프레임워크 | 라우팅 커버리지 |
| --- | --- |
| Express · Flask · Axum | 100% |
| FastAPI | 98% |
| NestJS | 96.8% |
| **Spring** | **83.3%** |
| ASP.NET | 83.9% |
| Django | 74.1% |

README 는 Spring·ASP.NET·Django 처럼 **관례·리플렉션·DI 컨테이너에 기대는 프레임워크** 가 "정직한 정적 분석의 천장" 에 걸린다고 설명한다. 예를 들어 Spring 에서 인터페이스 하나에 구현체가 여럿이고 어느 빈이 주입될지가 런타임 설정으로 정해지면, 정적 그래프는 그 연결을 확정할 수 없다. 이런 코드베이스에서는 CodeGraph 의 "blast radius" 가 실제보다 좁게 나올 수 있다는 뜻이다. 그래프 답을 최종 판단으로 쓰기보다, 탐색의 출발점으로 쓰는 게 안전하다.

## 6. "100% 로컬" 과 텔레메트리

슬로건은 "100% local" 이고 README 도 "코드가 기기를 떠나지 않는다, API 키 없음, SQLite 만" 이라고 적는다. 인덱스와 질의는 실제로 로컬이다.

다만 **사용 통계 텔레메트리는 있다**. [TELEMETRY.md](https://github.com/colbymchenry/codegraph/blob/main/TELEMETRY.md) 에 따르면:

- 수집 대상은 어떤 도구·명령이 쓰였는지, 어떤 언어가 인덱싱됐는지 같은 **익명 사용 통계** 다. 코드·경로·파일/심볼 이름·질의·IP 는 수집하지 않는다고 명시한다.
- 로컬에서 일별 합계로 묶은 뒤 `telemetry.getcodegraph.com` 으로 보낸다. 수집 엔드포인트 코드도 저장소에 공개돼 있다.
- 대화형 설치(`codegraph install`)는 **기본값이 켜짐인 토글** 을 보여 주고 묻는다. 설치기를 거치지 않고 `npx` 로 바로 `init` 하면 그 질문을 못 볼 수 있다.

끄는 방법은 세 가지다.

```bash
codegraph telemetry off       # 또는 CODEGRAPH_TELEMETRY=0, DO_NOT_TRACK=1
codegraph serve --mcp --no-telemetry   # MCP 서버 항목 하나만 끌 때
```

회사 코드에 붙일 거라면 "코드는 안 나간다" 와 "아무것도 안 나간다" 는 다른 말이라는 점만 기억하면 된다.

## 7. 공급망 — 서명된 릴리스

에이전트에 붙는 도구는 사실상 개발자 권한으로 돈다. 그래서 배포 경로가 중요하다. README 의 "Verified releases" 절에 따르면:

- npm 패키지는 [trusted publishing](https://docs.npmjs.com/trusted-publishers)(OIDC, 장기 토큰 없음)과 [provenance](https://docs.npmjs.com/generating-provenance-statements) 로 게시된다. `npm audit signatures` 로 확인할 수 있다.
- GitHub 릴리스 번들과 `SHA256SUMS` 는 [build attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations)(SLSA v1.0 Build Level 2, [SLSA 명세](https://slsa.dev/spec/v1.0/levels))을 달고 나온다.

```bash
gh attestation verify codegraph-darwin-arm64.tar.gz -R colbymchenry/codegraph
```

단, **2026년 7월 이전 릴리스에는 이 증명이 없다** 고 README 가 밝힌다. 옛 버전을 고정해 쓰고 있다면 해당하지 않는다.

## 정리

CodeGraph 가 바꾸는 건 **"에이전트가 코드 구조를 매번 새로 발견하던 일" 을 "미리 계산해 둔 그래프에 묻는 일" 로** 옮긴 것이다. 구조 탐색형 질문에서 도구 호출과 비용이 크게 준다는 게 개발자 측정의 요지이고, 방법론과 대조군 오염 차단까지 공개해 둔 점은 신뢰를 높인다.

대신 새로 생기는 비용도 README 가 스스로 적어 두었다.

- 세션 끝에 컨텍스트에 **남는 양은 오히려 80% 늘어난다.**
- 관례·DI 기반 프레임워크(Spring 83.3%)에서는 그래프가 **정적 분석의 천장** 에 걸린다.
- 큰 TS·Vue 저장소의 합성 엣지는 **표시 없이** 늦을 수 있다.
- "100% local" 이지만 **기본값이 켜진 사용 통계 텔레메트리** 가 있다.

탐색 비중이 큰 대형 저장소, 짧고 잦은 질문 위주의 작업이라면 써 볼 가치가 크다. 긴 세션·작은 컨텍스트 창·Spring 중심 코드베이스라면 위 네 가지를 먼저 따져 보는 게 좋다.

## References

1. colbymchenry. *CodeGraph* — README (How It Works, MCP Tools, Benchmark Results, Measured cross-file coverage, Verified releases). [GitHub](https://github.com/colbymchenry/codegraph) — 벤치마크·커버리지 수치는 개발자 측정(벤더 주장), 방법론 공개로 재현 가능, 중립 제3자 재현은 확인되지 않음.
2. colbymchenry. *CodeGraph v1.6.7* (2026-11-30). [GitHub Releases](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.7)
3. colbymchenry. *TELEMETRY.md*. [GitHub](https://github.com/colbymchenry/codegraph/blob/main/TELEMETRY.md)
4. colbymchenry. *Residual context occupancy benchmark*. [GitHub](https://github.com/colbymchenry/codegraph/blob/main/docs/benchmarks/residual-context-occupancy.md)
5. tree-sitter. *Tree-sitter — an incremental parsing system*. [tree-sitter.github.io](https://tree-sitter.github.io/)
6. SQLite. *FTS5 Extension*. [sqlite.org](https://www.sqlite.org/fts5.html)
7. npm Docs. *Trusted publishing* · *Generating provenance statements*. [docs.npmjs.com](https://docs.npmjs.com/trusted-publishers) · [docs.npmjs.com](https://docs.npmjs.com/generating-provenance-statements)
8. GitHub Docs. *Using artifact attestations*. [docs.github.com](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations)
9. OpenSSF. *SLSA v1.0 — Security levels*. [slsa.dev](https://slsa.dev/spec/v1.0/levels)
