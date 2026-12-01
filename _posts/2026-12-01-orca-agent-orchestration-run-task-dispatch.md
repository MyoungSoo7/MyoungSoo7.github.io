---
layout: post
title: "Orca 오케스트레이션 해부 — Run·Task·Dispatch 로 코딩 에이전트를 부리는 법"
date: 2026-12-01 17:50:13 +0900
categories: [AI, Agent]
tags: [orca, multi-agent, orchestration, claude-code, codex, git-worktree, agent-ide]
---

코딩 에이전트를 하나 돌리는 건 이제 일도 아니다. 어려운 건 **여럿을 동시에 돌릴 때**다. 같은 폴더에서 두 에이전트가 같은 파일을 고치면 서로의 작업을 덮어쓴다. 누가 끝났는지, 누가 막혀서 질문을 기다리는지 알 길도 없다.

[Orca](https://orca.dev/)는 이 문제를 겨냥한 오픈소스(MIT) 데스크톱 앱이다. 만든 곳은 Stably AI(법인명 Lovecast Inc.)다. 이 글은 Orca 기능 가운데 **오케스트레이션 계층**만 공식 문서 기준으로 뜯어본다. 이 계층은 코디네이터 에이전트가 워커 에이전트를 띄우고, 추적하고, 회수하는 구조다.

> **근거 범위:** 이 글은 Orca 공식 문서와 GitHub 저장소만 근거로 썼다. 직접 설치해서 돌려 보지 않았다. 성능·안정성을 비교한 중립 제3자 벤치마크도 찾지 못했다.

## 1. Orca 가 뭔가 — 한 줄 정의

공식 문서의 정의는 이렇다. Orca 는 *"여러 AI 코딩 에이전트를 나란히 돌리는 데스크톱 IDE"*이고, *"모든 작업이 자기 git worktree·에이전트 터미널·브라우저 탭을 갖는다"* ([What is Orca?](https://orca.dev/docs)).

문서가 직접 밝히는 "Orca 가 **아닌** 것"이 이 제품의 위치를 잘 보여 준다.

- **모델이 아니다.** 이미 쓰는 Claude Code·Codex·OpenCode 구독을 그대로 가져온다(BYO).
- **git 대체재가 아니다.** 모든 worktree 는 진짜 `git worktree` 다. `cd` 로 들어가서 맨 git 을 써도 된다.
- **호스팅 VPS 가 아니다.** 기본은 내 데스크톱에서 돈다. 원격도 내가 통제하는 SSH 호스트·자체 서버·클라우드 VM 이다.

GitHub API 로 2026-12-01 에 조회한 [stablyai/orca](https://github.com/stablyai/orca) 수치는 다음과 같다.

| 항목 | 값 |
| --- | --- |
| 별 | 약 14.8만 |
| 저장소 생성일 | 2026-03-17 |
| 최신 릴리스 | v1.4.284 (2026-11-30) |
| 열린 이슈 | 1만 건 이상 |

릴리스 번호가 9월 초 v1.4.198 에서 11월 말 v1.4.284 로 올라갔다. 석 달 사이에 패치 버전이 80번 넘게 오른 셈이니 출시 주기가 매우 공격적이다. 9월 스냅샷을 소스·문서로 검토한 [XP812 리뷰](https://www.xp812.cn/orca-v1-4-198-agent-orchestration-review/)도 같은 결론을 냈다. 일회용 저장소로 통제된 평가부터 하라는 것이다.

## 2. 왜 worktree 인가 — 오케스트레이션의 전제

오케스트레이션을 이해하려면 먼저 격리 단위를 봐야 한다. `git worktree add` 는 같은 저장소에 **두 번째 작업 디렉터리**를 만든다. 이 디렉터리는 자기 브랜치·인덱스·HEAD 를 따로 갖고, 객체 저장소(`.git/objects`)는 원본과 공유한다 ([git-worktree 공식 문서](https://git-scm.com/docs/git-worktree)).

그래서 에이전트 다섯이 서로의 파일을 밟지 않고 동시에 일할 수 있다. 변경은 브랜치로 남아 나중에 리뷰·머지된다. Orca 의 오케스트레이션은 전부 이 전제 위에 서 있다. 워커 하나 = worktree 하나(또는 기존 worktree 재사용)다.

## 3. 오케스트레이션 코어 모델 — 다섯 개의 명사

공식 [Orchestration 문서](https://orca.dev/docs/cli/orchestration)는 이 계층을 *"Orca 의 구조화된 멀티에이전트 레이어"*라고 부른다. 구성 요소는 다섯 개다.

| 개념 | 정의 (문서 기준) | 핵심 성질 |
| --- | --- | --- |
| **Run** | 영속 네임스페이스 + 코디네이터 받은편지함 | 워커를 **스케줄하거나 배치하지 않는다** |
| **Task** | spec·의존성·상태를 가진 작업 단위 | `pending → ready → dispatched → completed / failed / blocked` |
| **Dispatch** | 한 Task 를 한 터미널에서 **한 번 시도**한 것 | `worker_done`·heartbeat 의 **생명주기 권한**을 가짐 |
| **Message** | 받은편지함 메일 | `status`, `dispatch`, `worker_done`, `escalation`, `question`, `heartbeat` … |
| **Decision gate** | 코디네이터가 소유한 질문 | 해결될 때까지 해당 Task 를 막음 |

가장 중요한 설계 결정은 **Task 와 Dispatch 를 분리한 것**이다. Task 는 "해야 할 일"이고 Dispatch 는 "그 일을 이번에 누가, 어느 터미널에서 시도하는가"다. 재시도를 하면 Dispatch 만 새로 생기고 Task 는 그대로 남는다.

그래서 문서는 완료 메시지에 `taskId` 와 `dispatchId` 를 **둘 다** 넣으라고 요구한다. 이유도 명시돼 있다. *"오래된 재시도가 엉뚱한 dispatch 를 완료 처리하지 못하게"* 하려는 것이다. 분산 시스템의 fencing token 과 같은 발상이다. 늦게 도착한 옛 시도의 응답을 현재 시도의 응답으로 오인하지 않게 막는다.

## 4. 권장 루프 — 코디네이터가 실제로 치는 명령

문서가 *"Preferred supervised loop"* 로 제시하는 흐름은 네 단계다. (명령은 문서 원문, 주석은 필자.)

```bash
# 1) Run 생성 — 네임스페이스와 받은편지함
orca orchestration run-create --objective "Split checkout QA and summarize blockers" --json

# 2) Task 생성 — 작업 명세
orca orchestration task-create --spec "Audit billing settings for mobile layout" \
  --task-title "Billing audit" --json

# 3) 워커 기동 — 새 자식 worktree 에 Codex 를 띄움
orca orchestration worker-start --task <taskId> --worktree new-child \
  --name billing-audit --agent codex --setup run --json

# 4) 완료·질문·에스컬레이션을 기다림 (전달 단위로 처리 후 ack)
orca orchestration check --wait --types worker_done,escalation,question \
  --timeout-ms 900000 --json
```

몇 가지 세부가 눈에 띈다.

- **워커별 모델·effort 지정.** `--model` 과 `--effort` 로 워커마다 다른 모델을 고를 수 있다. 문서가 밝힌 지원 에이전트는 Claude·Codex·Muse·Cursor·Antigravity·OpenCode 다. `--effort` 는 `--model` 없이는 못 쓴다. 오버라이드는 그 기동에만 적용되고, 기동 영수증(start receipt)의 `launch.requested` / `launch.effective` 에 기록된다. *요청한 것*과 *실제 적용된 것*을 따로 남기는 설계다.
- **중첩 깊이.** 워커가 다시 helper 워커를 띄울 수 있다. 상한은 설정의 *Nested worker depth* 이고 기본값은 4 다. 워커를 멈추면 그 helper 도 같이 멈춘다.
- **heartbeat.** 기본 5분 간격이고 1–60분 사이로 바꾸거나 끌 수 있다. 바꾼 값은 *새로 dispatch 되는 워커*에만 적용된다.
- **대기 중 생존 신호.** `check --wait` 는 stdout 을 최종 결과용으로 남겨 둔다. 대기 중에는 stderr 로 15초마다 작은 JSON heartbeat 를 찍는다. 파이프라인에 물리기 좋게 출력 채널을 나눈 것이다.

## 5. 워커 계약 — "정확히 한 번"

dispatch 된 워커는 프리앰블(preamble)을 받는다. 문서가 밝힌 계약은 이렇다.

1. `worker_done` 을 **정확히 한 번** 보낸다. **실패해도** 보내고, `--outcome succeeded|failed` 는 필수다.
2. `--body` 에 짧은 요약을 넣는다. 무엇을 했고, 무엇을 찾았고, 무엇이 남았는지.
3. task ID 와 dispatch ID 를 둘 다 넣는다.
4. 오래 걸리는 작업이면 브리프가 요청하는 대로 heartbeat 를 보낸다.
5. 막히는 질문은 로컬 TUI 프롬프트로 띄우지 말고 `orca orchestration ask` 로 코디네이터에게 묻는다.

```bash
orca orchestration send --type worker_done \
  --subject "Completed mobile audit" \
  --body "Fixed footer overlap; no follow-ups." \
  --task-id <taskId> --dispatch-id <dispatchId> \
  --outcome succeeded --files-modified "src/app/settings/Billing.tsx" --json
```

5번이 실무적으로 가장 중요하다. 에이전트 CLI 는 권한 확인이나 선택지를 **자기 터미널 안**에서 묻는다. 사람이 그 탭을 안 보고 있으면 워커는 영원히 멈춰 있다. Orca 는 그 질문을 코디네이터 받은편지함으로 끌어올린다. `--json` 을 주면 단일 JSON 객체가 나와서 `jq -r .answer` 로 바로 받을 수 있다.

## 6. Decision gate — 사람이나 코디네이터가 판정할 지점

`ask` 는 워커가 코디네이터에게 묻는 것이다. **gate** 는 반대로 코디네이터가 Task DAG 의 특정 Task 를 막아 두는 장치다.

```bash
orca orchestration gate-create --task <taskId> \
  --question "Merge the shared button change into the task branch?" \
  --options '["yes","no"]' --json

orca orchestration gate-resolve --id <gateId> --resolution "yes" --json
```

공유 컴포넌트를 건드릴지, 브랜치를 합칠지처럼 되돌리기 어려운 결정을 명시적인 상태로 만든다. 판단이 대화 속에 묻히지 않고 기록으로 남는다.

## 7. 회수와 복구 — "터미널을 열어 두지 마라"

문서는 정리 규칙을 꽤 단호하게 적는다.

- 완료된 워커 터미널을 출력 재확인용으로 열어 두지 말 것. `worker-release` 로 출력을 보관하고 그 터미널만 닫는다. 이후에는 `worker-read` 로 읽는다.
- release 가 `release_pending`·`release_unknown` 을 돌려주면 `terminal close` 로 뭉개지 말 것. 영수증이 알려 주는 복구 절차를 따른다.
- 재시도는 명시적이다. `--retry-of <dispatchId>` 를 줘도 이전 시도의 `--on` 이나 worktree 설정을 **물려받지 않는다**.
- `reset --all` 은 런타임 전역 상태를 지운다. 다른 코디네이터가 돌고 있으면 쓰지 말라고 문서가 경고한다.

받은편지함은 FIFO 이고, `--ack` 하기 전까지는 같은 전달(Delivery)이 다시 나온다(replay). 메시지 큐의 at-least-once 소비와 같은 모델이다. 처리 도중 코디네이터가 죽어도 메시지를 잃지 않는다. 대신 처리는 멱등하게 짜야 한다.

## 8. 아직 실험 기능이다 — 그대로 적는다

여기서 분명히 해 둘 점이 있다. 오케스트레이션은 **실험(Experimental) 기능**이다.

- *Settings → Experimental* 에서 켜야 한다. 그런데 문서는 동시에 *"실험적 Orchestration 패널과 그 스위치는 일시적으로 사용할 수 없다"*고 적는다. 지금은 사실상 **CLI 로만** 쓸 수 있다.
- `orca orchestration run`·`run-stop`·`coordinator-start`·`coordinator-stop` 같은 **옛 명령은 은퇴했다.** 실행하면 아무 효과 없이 복구 안내 문구만 돌려준다. 블로그나 영상의 예전 튜토리얼은 그대로 따라 하면 안 된다.
- 문서 스스로 *"명령 플래그는 앱과 함께 진화한다"*고 하면서, 설치 후 `orca skills get orchestration --full` 로 최신 가이드를 받으라고 한다.

## 9. 보안 — 기본값을 먼저 확인할 것

오케스트레이션과 직접 맞닿은 기본값 두 가지가 있다.

**권한.** Orca 의 기본 채팅 권한은 *Full access* 이고, 그 모드에서는 에이전트가 명령 실행·파일 수정 전에 묻지 않는다 ([Bot security](https://orca.dev/docs/bots/security)). 문서는 다른 사람이 요청할 수 있거나 외부 메일·이슈를 읽는 봇이라면 *Ask for approval* 로 바꾸라고 권한다. 또 Orca 가 강제하는 것과 봇에게 **지시만 하는 것**을 구분해 적어 둔다. "외부 텍스트를 명령이 아닌 정보로 취급하라" 같은 규칙은 후자다. 문서는 이 규칙들에 대해 *"어떤 설정도 보장이 아니다"*라고 명시한다. 프롬프트 인젝션을 모델 규칙만으로 막을 수 없다는 점을 벤더가 직접 인정한 셈이다.

워커 격리에 대해서는 이렇게 적는다. 봇이 코드 작업을 넘기면 워커는 *내 체크아웃이 아니라 새 git worktree* 에서 돌고, 변경은 브랜치와 PR 로 들어온다.

**텔레메트리.** 패키지 빌드는 기본으로 PostHog Cloud 미국 엔드포인트에 사용 지표를 보낸다 ([Privacy & Telemetry](https://orca.dev/docs/telemetry)). 문서에 따르면 파일 내용·프롬프트·에이전트 응답·터미널 출력은 빼도록 설계됐다. 다만 설치·세션 식별자가 붙으므로 **익명이 아니라 가명(pseudonymous)**이라고 문서가 직접 정정해 둔다. 끄는 방법은 *Settings → Privacy*, `DO_NOT_TRACK=1`, `ORCA_TELEMETRY_DISABLED=1` 셋 중 하나다. 이미 보낸 이벤트는 지워지지 않는다.

## 10. 정리 — 이 설계에서 가져갈 것

Orca 를 쓰든 안 쓰든, 이 오케스트레이션 문서는 **멀티에이전트 감독 프로토콜의 좋은 참고 사양**이다. 뽑아낼 원칙은 다섯 가지다.

1. **격리는 파일시스템 수준에서.** 프롬프트로 "서로 건드리지 마"라고 하지 말고 worktree 로 물리적으로 떼어 놓는다.
2. **작업과 시도를 분리하라.** Task / Dispatch 분리와 이중 ID 는 재시도 경합을 구조적으로 막는다.
3. **완료 보고는 실패해도 정확히 한 번.** 침묵을 실패로 해석하게 두지 말고 실패를 명시적인 결과값으로 만든다.
4. **질문은 위로 올려라.** 워커의 로컬 프롬프트는 감독자에게 보이지 않는 교착 지점이다.
5. **요청값과 적용값을 따로 기록하라.** `launch.requested` / `launch.effective` 는 "모델을 지정했는데 실제로는 다른 게 돌았다" 같은 사고를 바로 드러낸다.

반대로 아직 풀리지 않은 것도 분명하다. GUI 패널은 중단됐고, 명령 체계는 계속 바뀌고, 기본 권한은 Full access 다. 오케스트레이션의 신뢰성이나 처리량을 측정한 중립 제3자 자료는 찾지 못했다. 팀 단위로 도입하기 전에 일회용 저장소에서 CLI 로 루프를 직접 돌려 보는 것이 순서다.

---

## References

**1차·공식**

- Stably AI, *What is Orca?* — <https://orca.dev/docs>
- Stably AI, *Orchestration (CLI)* — <https://orca.dev/docs/cli/orchestration>
- Stably AI, *Bot security* — <https://orca.dev/docs/bots/security>
- Stably AI, *Privacy & Telemetry* — <https://orca.dev/docs/telemetry>
- stablyai/orca GitHub 저장소 (MIT) — <https://github.com/stablyai/orca> (별·릴리스 수치는 2026-12-01 GitHub API 조회값)
- Git 공식 문서, *git-worktree* — <https://git-scm.com/docs/git-worktree>

**제3자 검토 (모두 문서·소스 기반, 직접 실행 테스트 아님)**

- Xiang Peng, *Orca agent control plane review* (v1.4.198, 2026-09-09) — <https://www.xp812.cn/orca-v1-4-198-agent-orchestration-review/>
- Hans Kuepper, *Orca Review* (PromptQuorum, 2026-11-19) — <https://www.promptquorum.com/power-local-llm/orca-review>
