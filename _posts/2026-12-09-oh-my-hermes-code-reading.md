---
layout: post
title: "oh-my-hermes 를 코드로 읽어 봤다 — README 가 약속한 것과 코드가 실제로 막는 것"
date: 2026-12-09 18:50:49 +0900
categories: [AI, Agent]
tags: [oh-my-hermes, hermes-agent, dag-ulw, multi-agent, orchestration, verification]
---

[oh-my-hermes](https://github.com/rlaope/oh-my-hermes)(이하 OMH)는 Nous Research 의 [Hermes Agent](https://github.com/NousResearch/hermes-agent) 위에 얹는 오케스트레이션 레이어다. README 첫 줄은 "그냥 `dag-ulw` 라고 치면 된다"이다. 이 글은 README 소개를 옮기지 않는다. 저장소를 클론해서 **README 가 약속한 기능이 코드 어디에 있는지, 어디까지 실제로 강제되는지**를 따라가 본다.

읽은 시점은 `main` 의 [`ae20766`](https://github.com/rlaope/oh-my-hermes/commit/ae20766)(2026-12-09 17:38 KST, PR #3504 머지)이다. 아래 코드 링크는 전부 이 커밋에 고정했다. 이 프로젝트는 하루에도 PR 이 여러 개 머지되기 때문에, 며칠 뒤에는 세부가 달라져 있을 수 있다.

> **출처 등급.** ① 저장소 코드와 GitHub API 로 내가 직접 확인한 것은 사실로 적는다. ② README 와 문서에만 있는 주장은 "프로젝트 주장"이라고 표시한다. ③ OMH 와 다른 도구를 비교한 중립적 제3자 벤치마크는 **찾지 못했다**. 이 프로젝트 자신도 아직 측정 결과를 공개하지 않았다고 적고 있다(뒤에서 다룬다).

## 1. 무엇인가 — 한 줄 정의와 규모

README 의 정의는 이렇다. OMH 는 "Hermes Agent 를 위한 operating layer"이다. 사용자는 계속 Hermes 와 대화하고, OMH 는 각 작업 lane 에 자기 스킬과 자기 모델을 가진 동료를 병렬로 붙인다. 그리고 "Hermes 를 패치하거나 대체하지 않는다"고 한다. README 는 자신이 Nous Research 와 관계없는 **비공식 독립 레이어**라고 밝힌다. ultrawork 라는 개념은 [OmO(oh-my-openagent)](https://github.com/code-yeongyu/oh-my-openagent)에서 가져왔다고 출처도 적어 두었다.

2026-12-09 기준 규모는 아래와 같다. 저장소 메타데이터는 GitHub API 로, 줄 수는 클론에서 `wc -l` 로 쟀다.

| 항목 | 값 |
| --- | --- |
| 생성 / 최근 push | 2026-06-03 / 2026-12-09 |
| 스타 · 포크 · 열린 이슈 | 6,553 · 538 · 52 |
| 라이선스 | MIT. 단, 로고와 마스코트는 MIT 적용 대상에서 빠진다 |
| 최신 릴리스 | `v5.0.4`(2026-12-07). 데스크톱 앱은 `omher-v1.2.8` |
| `src/` 파이썬 | 약 67만 줄 |
| `tests/` 파이썬 | 1,409개 파일, 약 63만 줄 |
| `skills/` 항목 | 158개 |

생긴 지 반년 만에 v5 이고, PR 번호가 3,500 을 넘었다. 테스트 코드 양이 본체와 거의 같다는 점이 눈에 띈다. README 는 AI 에이전트 두 개(Friren, Kami)가 협업자로 개발에 참여한다고 적고 있다. 이 속도와 분량은 그 사실과 같이 읽어야 한다.

설치는 `curl … | sh` 뒤에 `omh setup` 을 실행하는 방식이다. 그 밖에 Homebrew, npm, Bun 설치와 Hermes 자체 스킬 탭(`hermes skills tap add rlaope/oh-my-hermes`) 경로가 있다. 에이전트에게 붙여넣는 설치 프롬프트도 하나 들어 있다. 이 프롬프트는 **`main` 을 먼저 커밋 SHA 하나로 고정한 뒤 그 SHA 의 `INSTALL_FOR_AGENTS.md` 만 따르라**고 지시한다. 에이전트가 원격 문서를 읽고 그대로 실행하는 공급망 위험을 의식한 설계다.

## 2. 설계 철학 — "사람에게는 명령어 세 개"

[`docs/DIRECTION.md`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/docs/DIRECTION.md)가 이 프로젝트를 이해하는 데 가장 좋은 문서다. 사람이 쓰는 셸 명령은 일부러 세 개로 줄였다.

- `omh setup`: Hermes 에 연결하고 설정을 고친다.
- `omh update`: 패키지와 관리 스킬을 갱신한다.
- `omh doctor`: 상태를 점검하고 다음에 할 수리 작업을 알려 준다.

나머지(`omh coding`, `omh memory`, `omh loop`, `omh harness` …)는 **에이전트와 자동화가 부르는 결정론적 제어면**이라고 못박아 두었다. 사람은 Hermes 에 자연어로 말하면 된다. 문서에는 "OMH 가 아닌 것"도 명시돼 있다. Hermes 코어 패치가 아니고, LLM 라우터나 네트워크 서비스가 아니고, 숨은 코딩 런타임이 아니다. 그리고 **"핸드오프를 준비만 한 일을 Hermes 가 실행했다고 주장하는 것"**이 아니다.

마지막 항목이 이 프로젝트 전체를 관통한다.

## 3. "끝났다"를 두 축으로 쪼갠다 — `evidence/labels.py`

README 의 "Evidence before done" 섹션은 상태를 `Plan · not run`, `Code · reported done`, `Test · verified` 처럼 보여 준다고 말한다. 이 표기는 [`src/evidence/labels.py`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/evidence/labels.py)에 실제로 정의돼 있다. 주석에 적힌 설계 이유가 흥미롭다.

- **두 축을 분리한다.** 하나는 단계(Phase: `Route`·`Plan`·`Code`·`Setup`·`Test`·`Review`·`Ship`), 다른 하나는 확신도(Confidence: `not run`·`running`·`partly seen`·`reported done`·`seen`·`failed`·`verified`·`blocked`·`cancelled`)다. 기존 wire 값 `prepared_not_observed` 는 "어느 단계인가"와 "OMH 가 무엇을 아는가"를 한 토큰에 섞어 버려서 읽을 수가 없었다는 것이다.
- **단계 라벨은 전부 명사다.** "Coding" 은 훑어보면 *지금 누가 코딩 중* 으로 읽히지만 "Code" 는 그렇지 않다.
- **`reported done` 은 주장한 쪽을 라벨 안에 넣는다.** executor 가 스스로 끝났다고 보고한 것과 게이트가 확인한 것이 같은 모양으로 렌더되지 않게 하려는 것이다. 산문 표기는 "the executor reported it done; the result was not checked" 이다.
- **`not run` 은 부정어를 앞 세 글자에 둔다.** 어떤 너비로 잘라도 부정이 살아남게 하기 위해서다.
- **`ready` 는 라벨로 쓰지 않는다.** OMH 자신의 가드가 `ready` 를 `complete`·`passed`·`merged` 와 같은 "관측 주장"으로 분류하고 근거 없는 payload 를 거부하기 때문이다.

나는 [모델 성능보다 문제 접근 방식과 검증 전략]({% post_url 2026-12-07-problem-framing-and-verification-over-model-performance %})에서 "에이전트가 끝났다고 말하는 것과 검증된 것은 다르다"고 썼다. OMH 는 이 구분을 **UI 어휘 수준에서 강제**한다. 그게 이 프로젝트에서 가장 설득력 있는 부분이다.

## 4. `/dag-ulw` — 그래프를 받아 주기 전에 거부하는 것들

README 는 "목표를 작은 노드의 그래프로 바꾸고, 준비된 노드는 병렬로 돌리며, 동시에 도는 노드는 쓰기 범위를 공유하지 않는다"고 말한다. 코드는 두 층으로 이를 구현한다.

**① 정의 시점의 정적 거부.** [`dag_core.py`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/plugin_bundle/omh/dag_core.py)는 표준 라이브러리만 쓰는 209줄짜리 순수 모듈이다. 위상 정렬로 계층을 나누는 `layer_of`, 임계 경로를 구하는 `critical_path`, 병목을 찾는 `bottlenecks` 를 제공한다. [`dag_run.py` 의 `_require_graph`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/plugin_bundle/omh/dag_run.py#L1003-L1053)가 이를 써서 다음 그래프를 **실행 전에 거부**한다.

- 중복 노드 id, 존재하지 않는 의존, 자기 의존, 순환
- **두 노드의 `write_scope` 가 겹치는데 둘 사이에 직접 의존 간선(edge)이 없는 경우**(`write_scope_overlap`)

겹침 판정은 문자열 비교가 아니라 경로 비교다. `./src/x.py` 는 `src/x.py` 와 같은 경로로 보고, `src/` 는 `src/x.py` 를 포함하며, `src/*.py` 는 `src/x.py` 와 매치된다. 반면 `src/a` 와 `src/ab` 는 만나지 않는다. 대소문자를 접고 `\` 를 `/` 로 바꾼다. `app/[slug]/page.tsx` 의 대괄호는 문자 클래스가 아니라 글자 그대로 읽는다. Next.js 라우트 파일 이름에서 실제로 문제가 되는 지점을 짚은 것이다. 거부 메시지는 "둘 중 하나가 다른 쪽에 의존하게 하거나 범위를 쪼개라"는 수리 방법까지 알려 준다.

**② 실행 시점의 쓰기 가드.** 정적 검사만으로는 부족하다는 것을 프로젝트 스스로 인정한다. [`dag_scope_guard.py`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/plugin_bundle/omh/dag_scope_guard.py) 첫 docstring 의 요지는 이렇다. `define` 이 겹침을 거부하는 것이 "scope 가 한 일의 전부"였고, 자식이 실제로 돈 뒤에는 무엇을 썼는지 아무도 보지 않았다. `src/api.py` 만 맡은 자식이 형제의 `src/ui.py` 까지 고쳐도 verify 노드가 뒤늦게 발견하거나, 아예 발견하지 못했다.

그래서 지금은 Hermes 의 `pre_tool_call` 훅에서 dag 노드에 묶인 세션의 `write_file`·`patch` 호출을 가로챈다. 대상 경로가 그 노드의 `write_scope` 밖이면 막는다. `read_only` 로 정의된 review·verify 노드는 자기 핸드오프 보고서를 제외한 모든 쓰기가 막힌다.

**그러나 같은 docstring 이 한계도 적어 두었다.** 셸 명령은 판정하지 않는다. read-only 노드도 마찬가지다. 조회에 실패하면 통과시키고 경고를 한 번 남긴다. 워크스페이스 밖 경로도 통과한다. 즉 자식이 `write_file` 대신 터미널에서 `sed -i` 나 `echo >` 로 파일을 고치면 이 가드에 걸리지 않는다. README 의 "never share a write scope" 는 **파일 쓰기 도구 경로에 한해서** 강제되는 약속이다. 셸 경로는 결국 verify 노드와 사후 리뷰에 맡겨진다. 이 한계를 코드 주석에 정직하게 적어 둔 점은 높이 산다. 다만 README 만 읽은 사용자는 이 단서를 알 방법이 없다.

## 5. 모델 라우팅 · 메모리 · TUI — 주장의 범위

아래는 README 와 문서에 적힌 **프로젝트 주장**이다. 동작을 직접 실행해 확인하지는 않았다.

- **카테고리별 모델 체인.** lane 마다 `ultrabrain`·`deep`·`visual-engineering`·`quick` 같은 카테고리가 붙고, 카테고리가 모델 체인과 reasoning effort 를 정한다. 프로바이더가 모델을 거부하면 조용히 낮은 모델로 내려가지 않고 체인의 다음 모델로 넘어간다고 한다. 아무 일도 하지 않은 자식은 초록이 아니라 `failed` 로 표시된다고 한다.
- **비용 표기.** 단가를 매길 수 없는 실행은 `$0` 이 아니라 `unknown` 으로 표시한다고 한다. 벤치마크 README 도 "누락된 토큰·비용 텔레메트리는 `null` 로 둔다. 추정하지 않는다"고 적고 있다.
- **장기 메모리.** 후보마다 기록하거나 거부하거나 보류한 이유를 글로 남기고, Hermes 자체 메모리 파일은 직접 수정하지 않는다고 한다. 문서([`docs/MEMORY.md`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/docs/MEMORY.md))는 3,000줄이 넘는다.
- **OMH TUI.** 맨 `omh` 를 실행하면 Hermes 게이트웨이 위에 OMH 자체 TUI 가 뜬다. 모델 호출·도구 실행·승인 결정은 Hermes 가 소유하고, TUI 는 사용자 입력만 중계한다고 `DIRECTION.md` 가 경계를 정해 두었다.
- **스킬 100여 개.** `omh-*` 전문 스킬(프론트엔드·백엔드·Rust·보안 리뷰 …)이 있고, 라우터가 필요한 것을 실행 중에 불러온다. 워크플로 스킬은 `ulw-` 접두어가 붙은 10개(`ulw-interview`·`ulw-plan`·`ulw-work`·`dag-ulw`·`ulw-loop`·`ulw-qa`·`ulw-perf` …)다.

## 6. 효과는 측정됐나 — 프로젝트 스스로 "아직"이라고 말한다

"Hermes 단독"과 "Hermes + OMH"를 비교하는 제품 A/B 레인이 [`benchmarks/product-ab/v1/README.md`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/benchmarks/product-ab/v1/README.md)에 있다. 그 문서의 결론은 이렇다. **측정 실행 결과는 아직 하나도 공개되지 않았다.** 코퍼스와 오프라인 파일럿만 준비돼 있다. 모델 패밀리별 프롬프트 보정 벤치마크([`benchmarks/live-model-tools/v1`](https://github.com/rlaope/oh-my-hermes/blob/ae20766/benchmarks/live-model-tools/v1/README.md))도 기본값은 `fake` 오프라인 하네스다. 실제 유료 호출은 `--allow-paid-live` 플래그를 명시해야만 돈다.

그러니 지금 시점에 "OMH 를 쓰면 Hermes 가 X% 더 잘한다"는 말은 **어디에도 근거가 없다**. 프로젝트 자신도 그렇게 말하지 않는다. README 의 "you're a graph engineering master" 같은 문구는 마케팅이고, 성능 근거는 아니다. 중립적인 제3자 비교도 찾지 못했다. 6,553 스타는 관심의 척도이지 효과의 척도가 아니다.

## 7. 정리 — 누가 써 볼 만한가

| 관점 | 판단 |
| --- | --- |
| 이미 Hermes Agent 를 쓰고 있고 병렬 lane·모델 혼합이 필요하다 | 써 볼 만하다. Hermes 를 패치하지 않는 플러그인·스킬 구조라 되돌리기 쉽다(`omh uninstall --all`) |
| 에이전트의 "다 했어요"를 믿기 어려워서 고민 중이다 | 써 볼 가치가 가장 큰 지점이다. 확신도 축과 `reported done` 라벨이 코드에 박혀 있다 |
| 병렬 lane 이 파일을 절대 덮어쓰지 않는다는 보장이 필요하다 | 조건부다. 도구 경로의 쓰기만 막히고 셸 쓰기는 안 막힌다. verify 노드와 CI 를 별도로 둬야 한다 |
| 성능 향상 수치를 보고 도입하려 한다 | 아직은 불가능하다. 공개된 측정이 없다 |
| 업데이트 속도 | 하루 여러 릴리스다. 운영 환경에서는 버전을 고정하라 |

예전에 [Hermes Agent 완전 가이드]({% post_url 2026-07-23-hermes-agent-complete-guide %})를 쓸 때 Hermes 는 "혼자 자라는 에이전트"였다. OMH 는 그 위에 **"무엇을 끝났다고 부를 것인가"**라는 계약 층을 얹는다. 코드를 읽고 나서 남는 인상은 화려한 TUI 보다 `labels.py` 와 `dag_scope_guard.py` 의 주석들이다. 둘 다 자기 한계를 먼저 적는다. 에이전트 도구에 기대할 덕목이 바로 그것이다.

---

## References

1. rlaope, *oh-my-hermes* (MIT), GitHub. <https://github.com/rlaope/oh-my-hermes>. 본문은 커밋 `ae20766` 기준.
   - [README.md](https://github.com/rlaope/oh-my-hermes/blob/ae20766/README.md)
   - [docs/DIRECTION.md](https://github.com/rlaope/oh-my-hermes/blob/ae20766/docs/DIRECTION.md)
   - [src/evidence/labels.py](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/evidence/labels.py)
   - [src/plugin_bundle/omh/dag_core.py](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/plugin_bundle/omh/dag_core.py)
   - [src/plugin_bundle/omh/dag_run.py](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/plugin_bundle/omh/dag_run.py#L1003-L1053) (`_require_graph`)
   - [src/plugin_bundle/omh/dag_scope_guard.py](https://github.com/rlaope/oh-my-hermes/blob/ae20766/src/plugin_bundle/omh/dag_scope_guard.py)
   - [benchmarks/product-ab/v1/README.md](https://github.com/rlaope/oh-my-hermes/blob/ae20766/benchmarks/product-ab/v1/README.md)
   - [benchmarks/live-model-tools/v1/README.md](https://github.com/rlaope/oh-my-hermes/blob/ae20766/benchmarks/live-model-tools/v1/README.md)
2. Nous Research, *Hermes Agent*, GitHub. <https://github.com/NousResearch/hermes-agent>. OMH 가 올라타는 호스트 에이전트.
3. code-yeongyu, *oh-my-openagent (OmO)*, GitHub. <https://github.com/code-yeongyu/oh-my-openagent>. ultrawork 개념의 원출처(OMH README 표기).
4. GitHub REST API `repos/rlaope/oh-my-hermes`, `releases`. 2026-12-09 조회. 스타·포크·이슈·릴리스 수치의 출처.
