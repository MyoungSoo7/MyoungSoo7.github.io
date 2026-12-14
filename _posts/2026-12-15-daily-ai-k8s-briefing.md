---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-15"
date: 2026-12-15 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, OpenAI, Skydive, Gemini, DeepSeek, Kubernetes, CVE-2026-126533, MCP, Linux, Java, Spring]
---

2026-12-13 ~ 12-15(KST) 사이에 나온 1차 출처를 중심으로 정리했습니다. 12-13(일)은 조용했고, **12-14(월)에 큰 발표가 몰렸습니다** — OpenAI가 하루에 세 건(Skydive, 정렬 문서, 보험론)을 냈고, Google이 Gemini 에이전트를 **한국을 포함한 4개국에** 열었으며, DeepSeek이 MIT 라이선스 모델을 올렸습니다. 반대로 Kubernetes 본체와 주요 언어 런타임은 이 구간에 새 릴리스가 없었습니다.

한 가지 정정이 있습니다. 어제 브리핑에서 GKE 게시판 **GCP-2026-097**에 `CVE-2026-126533`을 붙였는데, 그 CVE는 **별개의 게시판 GCP-2026-095**(`kube-controller-manager`·`client-go` 메타데이터 클라이언트)의 것입니다. 097(ComputeClass/IAM `actAs`)에는 CVE 번호가 없습니다. 두 건을 4번 섹션에서 나눠 정리했습니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **OpenAI가 컴퓨터 사용 인터페이스 Skydive를 열었습니다**(12-14). macOS ChatGPT 데스크톱 앱에서 음성·타이핑으로 화면을 직접 조작하고, 응답 시간이 기존 computer use보다 **Default 17배·Fastest 26배** 짧다고 밝혔습니다. 같은 모델 기준 작업당 시간은 11분 → 약 2분이지만, **정확도는 "비슷한 수준"** 이라고 스스로 적었습니다 [[1]](#ref-1) [[2]](#ref-2). 오늘 특집(8번)에서 이 숫자가 무엇을 재는지 뜯었습니다.
- **Google의 새 Gemini 에이전트가 미국·캐나다·호주·한국에서 시작했습니다**(12-14 17:00 UTC = 12-15 02:00 KST). 무료이고, 배경 웹 작업은 **하드웨어 격리 VM(Agent Compute Engine)** 안에서 돌아간다고 설명합니다 [[3]](#ref-3). Gemini Live도 같은 날 "끊고 나서도 일을 마치는" 에이전트로 바뀌었습니다 [[4]](#ref-4).
- **DeepSeek-V4.1-Flash-1214가 MIT 라이선스로 공개**됐습니다(Hugging Face 커밋 12-14 11:39 UTC). 병렬 도구 호출과 데스크톱 computer use가 핵심이고, 1M 컨텍스트에 공식 표기 763B 파라미터입니다 [[5]](#ref-5) [[6]](#ref-6).
- **Kubernetes 본체 릴리스는 없습니다**(v1.38.0-rc.1이 여전히 최신, 12-10). 대신 **`CVE-2026-126533`** 이 이번 주 실무 이슈입니다 — 네임스페이스 권한만 가진 사용자가 `ownerReferences` 이름으로 프록시 서브리소스를 겨냥해 **가비지 컬렉터의 서비스어카운트 토큰을 탈취**, GKE Standard에서 클러스터 전역 권한으로 올라갈 수 있었습니다. 컨트롤 플레인 패치 버전이 나와 있습니다 [[7]](#ref-7) [[8]](#ref-8).
- **MCP 생태계에 12-13 하루에 CVE 3건**이 올라왔습니다(MCPHub ≤1.3.1 → 1.3.2, `mcp-tinybird` 1.0.x 무패치, WordPress용 miniOrange MCP 서버 <1.5.13). MCP 사양·블로그는 11-24 이후 새 글이 없습니다 [[24]](#ref-24) [[25]](#ref-25) [[26]](#ref-26).

---

## 1. AI & ML (OpenAI · Google · DeepSeek)

**OpenAI — 하루에 세 건** [사실] [[1]](#ref-1) [[9]](#ref-9) [[10]](#ref-10)

- **12-14: Skydive.** ChatGPT 데스크톱(macOS)에 붙는 computer use 인터페이스입니다. 화면을 보고 클릭·타이핑·앱 전환을 하며, **음성과 타이핑을 세션 중에 섞어 쓸 수 있습니다**. 화면 위에 글자·그림·주석을 겹쳐 그려 안내할 수도 있습니다("레이어 마스크를 어디서 누르면 되는지 동그라미로 표시"). 중지 버튼, `esc` 두 번, 같은 단축키로 즉시 멈춥니다. 자세한 수치와 안전 평가는 **8번 특집**에 정리했습니다.
- **12-14: "Preserving human understanding in the age of superintelligence"** — 정렬 담당 책임자 Kai Chen 이름으로 나온 조직 문서입니다. 논지는 "위임이 의존이 되면 통제 능력을 잃는다"이고, **인간의 이해를 명시적 목표로 삼고 필요하면 더 느린 발전을 받아들이자**는 것입니다. 검증으로 충분한 경우(임상시험·증기기관)와 이해가 필요한 경우를 나누고, AI R&D에는 더 높은 기준을 요구합니다 [[9]](#ref-9).
- **12-14: "Is insurance the answer?"** — Dean Ball 개인 견해임을 명시한 글입니다. 독립 제3자 평가가 **(a) 정부 사전승인형** 이 되면 규제 포획·혁신 억제가, **(b) 자문형** 이 되면 무력화가 문제라며, **보험의 가격 규율**을 중간 지대로 제안합니다 [[10]](#ref-10).

**Google — Gemini 에이전트와 Gemini Live** [사실] [[3]](#ref-3) [[4]](#ref-4)

- **에이전트 탭(12-14 17:00 UTC):** 미국·캐나다·호주·**한국**에서 무료로 시작합니다. 모바일·웹·macOS·Windows에서 "하나의 이어지는 대화"로 동작하고, 아침 브리핑·일정 충돌·미납 인보이스 같은 것만 조용히 알립니다. Gmail 답장 초안, Calendar 정리, 가격 비교, **업체에 전화 걸기**까지 언급됩니다.
- **통제 지점:** 중요한 행동(메시지 전송·구매)은 음성 또는 1탭 승인을 받고, 진행 상황은 Activity에서 보고 직접 화면을 넘겨받을 수 있습니다. 배경 웹 작업은 **Google Cloud Agent Compute Engine의 하드웨어 격리 VM**에서 돕니다.
- **Gemini Live(같은 날):** 여러 작업을 **병렬로** 처리하고, 전화를 끊거나 화면을 잠가도 계속 일한 뒤 완료되면 알립니다. 카메라·화면 공유로 본 것을 Docs/Sheets에 정리합니다. 70개 이상 언어, Android·iOS 무료. "최근 6개월 Gemini Live 일 사용자 2배, 음성 응답 30% 이상 빨라짐"은 **회사 자체 측정**입니다 [벤더 주장].

**DeepSeek-V4.1-Flash-1214** [사실] [[5]](#ref-5) [[6]](#ref-6)

- 모델 카드 기준 **저장소와 가중치 모두 MIT**, 권장 컨텍스트 1M, `temperature 1.0`·`top_p 1.0`, `max_tokens ≥ 256K`. Hugging Face 페이지 표기는 **763B 파라미터**(README 본문에는 파라미터 수 표기가 없습니다).
- **달라진 것:** 병렬 도구 호출입니다. 총 출력 길이는 1017 버전과 비슷하게 유지하면서 **도구 호출 왕복과 대기 시간을 줄여** 종단 작업 시간을 줄였다고 밝힙니다. computer use는 앱 창을 읽고 클릭·타이핑·스크롤을 결정하며, DeepSeek Harness·Codex·Claude Code·OpenCode가 지원 클라이언트로 적혀 있습니다.
- **벤치마크** [벤더 주장, Claude Code 하네스로 평가]:

| 벤치마크 | V4.1-Flash-1214 | 1017 | Minimax M4 | Kimi K3.1 Pro | GPT 6.2 Sol | Claude Opus 5.5 |
| --- | --- | --- | --- | --- | --- | --- |
| Terminal-Bench 4.1 | 61.1 | 39.2 | 56.6 | 68.2 | 61.5 | 66.4 |
| Terminal-Bench Science 0.1 | 46.5 | 11.3 | 42.9 | 38.1 | 67.1 | 63.3 |
| SWE-sweep | 13.1 | 4.9 | 3.9 | 2.9 | 11.6 | 10.1 |
| OSWorld V2.1 | 83.3\* | 74.9\* | 80.0 | 79.6 | 75.5\* | 87.2\* |
| THU-ResearchMath | 65.7 | 42.7 | 44.3 | 53.9 | 86.2 | 81.3 |

- `*`는 인터넷 없이 도는 공식 오프라인 서브셋(82개 과제)으로 잰 값이고, 나머지는 각 회사 공식 보고서 인용입니다. **모델 카드 스스로 "여전히 선두 상용 모델에는 뒤진다"고 적었습니다** — THU-ResearchMath(65.7)에서 GPT 6.2 Sol(86.2)·Opus 5.5(81.3)에 크게 밀립니다.
- **[추론]** 이 모델의 실질 변화는 점수가 아니라 **하네스 호환성**입니다. "Claude Code 하네스로 평가했다"는 문장은 곧 그 하네스에서 그대로 돌려 쓸 수 있다는 뜻이고, 도구 호출 왕복 감소는 에이전트 루프 비용에 직결됩니다. 다만 자체 벤치 우위(1017 대비 Terminal-Bench 39.2 → 61.1)가 하네스·프롬프트 효과인지 가중치 효과인지는 분리해 공개하지 않았습니다.

**Anthropic — 새 발표 없음** [사실·부재] [[11]](#ref-11) [[12]](#ref-12)

- News 최신은 12-10 위험 보고서 갱신입니다. 12-13~15 새 글은 확인되지 않았습니다.
- Claude changelog에는 12-13·12-14 항목이 여럿 있습니다: 12-13 VS Code 터미널 오류 질의, 12-14 **Plugins API GA**, 대화→프로젝트 이동(beta), 홈스크린 위젯(beta), Enterprise **모델 라우터(Auto) beta**. 모델·요금 변경은 없습니다.

**확인하면서 걸러낸 것** [사실]

- 여러 매체가 12-14에 "NVIDIA Nemotron 3 Ultra 550B 출시"로 보도했지만, 모델 카드·기술 블로그 기준 **출시일은 2026-06-04**입니다. 이번 주 재유포입니다. 수치 자체(1M 컨텍스트, RULER@1M 95%, Terminal-Bench 2.0 54%로 GLM 5.1 64%·Kimi K2.6 67%에 뒤짐)는 NVIDIA 자료와 일치합니다 [[13]](#ref-13).
- Meta·NVIDIA의 "Vera Rubin NVL72에서 4배"는 **PyTorch 블로그 12-10** 게시물이고, 벤치 조건이 "최적화 전 GB300 대비"라 세대 간 비교로 읽으면 안 됩니다. 12-14에 재보도가 몰린 것입니다.

## 2. 에이전트 프레임워크 (LangGraph · LangChain · CrewAI)

- **LangGraph:** `checkpoint==4.4.0`(12-15 07:29 KST)과 `checkpointconformance==0.0.3`(12-15 08:05 KST)이 새로 올라왔습니다. 본체 1.3.3(12-12)은 그대로입니다 [[14]](#ref-14).
- **LangChain:** `langchain-core==1.9.5`(12-15 06:09 KST), `langchain-openai==1.8.10`(12-15 01:37 KST) [[15]](#ref-15).
- **CrewAI:** 1.15.52(12-11 18:52 UTC)이 최신, 12-13 이후 릴리스 없음 [[16]](#ref-16).
- **[추론]** 체크포인터(4.4.0)와 그 적합성 테스트(0.0.3)가 같은 밤에 올라온 조합은 "체크포인트 저장 형식이 바뀌었다"는 신호로 읽힙니다. LangGraph로 장기 실행 에이전트를 굴리는 팀은 **업그레이드 전에 기존 스레드 재개가 되는지**부터 확인하는 편이 좋습니다. 다만 이번 릴리스 노트에서 형식 변경을 명시했는지는 확인하지 못했습니다 **[미확인]**.

## 3. Kubernetes (v1.38 · GKE)

- **본체 릴리스 없음** [사실·부재] [[17]](#ref-17) [[18]](#ref-18)
  - v1.38.0-rc.1(12-10 00:16 UTC)이 여전히 최신입니다. 1.37.4·1.36.8·1.35.12는 12-09 배포분 그대로입니다. rc.1 이후 5일째로, GA가 이번 주 안에 나올 수 있습니다.
  - 공식 블로그 최신은 12-08 "Kueue Now Works with Karpenter"입니다. 12-14에는 **CNCF 쪽 글**이 두 편 올라왔습니다(7번·4번 섹션에서 다룹니다).
- **GKE 12-14:** `ServiceAttachment`의 `reconcileConnections` 필드가 **GA**됐습니다(1.36.0-gke.2459000+). Private Service Connect 소비자의 allow/deny 목록 변경을 **기존 연결에도 적용할지**를 이 필드로 정합니다 [[19]](#ref-19).
- **GKE 12-11 보안 게시판 2건**은 4번 섹션에서 정리했습니다. 클러스터 운영자에게는 이번 주 가장 중요한 항목입니다.
- **[추론]** 1.38 GA 직전입니다. 새 기능보다 **제거 예정 API와 kube-proxy IPVS 백엔드 제거 일정**(11-16 블로그)을 지금 훑는 편이 실질적입니다. GKE 채널 기본값은 아직 1.36·1.37대라, 업그레이드 창이 겹치지 않게 관리형 클러스터의 자동 업그레이드 일정부터 확인하세요.

## 4. 보안 (익스플로잇 · 제로데이 · 패치 · 공급망)

**정정 — `CVE-2026-126533`은 GCP-2026-095입니다** [사실] [[7]](#ref-7)

어제 브리핑은 이 CVE를 GCP-2026-097(ComputeClass로 IAM 서비스 계정을 노드풀에 붙이던 권한 상승)에 붙였습니다. 실제로는 **GCP-2026-095 = `CVE-2026-126533`**(업스트림 Kubernetes 이슈 #144790)이고, GCP-2026-097에는 CVE 번호가 없습니다. 095는 어제 브리핑에서 아예 빠져 있었으니, 아래에 제대로 적습니다.

- **공격 구조:** 네임스페이스에서 오브젝트를 만들거나 고칠 수 있고, Pod·Service·Node가 서빙하는 HTTP 엔드포인트를 통제할 수 있는 인증된 사용자가 대상입니다. `metadata.ownerReferences[].name`에 **`pods/proxy`·`services/proxy`·`nodes/proxy`** 를 겨냥하는 값을 넣으면, 프록시 서브리소스가 **공격자 엔드포인트로 HTTP 302** 를 돌려줍니다. 가비지 컬렉터가 그 오브젝트를 조정하면서 리다이렉트를 따라가면, **`client-go`가 `system:serviceaccount:kube-system:generic-garbage-collector` 토큰을 리다이렉트된 요청에 붙입니다.**
- **결과:** GKE Standard에서 네임스페이스 단위 공격자가 **모든 리소스에 대한 클러스터 전역 `get`·`list`·`watch`·`patch`·`update`·`delete`** 로 확대됩니다(Secrets, ClusterRoleBinding 포함). Autopilot에서는 여기에 더해 `kube-system` 워크로드·어드미션 설정을 바꿔 **노드 root** 까지 갈 수 있습니다. gVisor(GKE Sandbox)도 영향 — 익스플로잇이 커널이 아니라 API 서버·컨트롤 플레인에서 일어나기 때문입니다.
- **패치(컨트롤 플레인만 올리면 되고 노드풀 업그레이드는 불필요):**

| 마이너 | 패치 버전 |
| --- | --- |
| 1.32 | 1.32.13-gke.3483000+ |
| 1.33 | 1.33.13-gke.2754000+ |
| 1.34 | 1.34.13-gke.1358000+ |
| 1.35 | 1.35.11-gke.1181000+ |
| 1.36 | 1.36.7-gke.1045000+ |
| 1.37 | 1.37.3-gke.1354000+ |

- **임시 완화(즉시 업그레이드가 어려울 때):** `ValidatingAdmissionPolicy`로 GC·컨트롤러 매니저의 프록시 서브리소스 `CONNECT` 를 **Deny** 합니다. GKE가 제시한 매니페스트는 `failurePolicy: Fail`, `operations: ["CONNECT"]`, `resources: ["pods/proxy","services/proxy","nodes/proxy"]` 이고, Autopilot에서는 `nodes/proxy` 를 빼야 합니다. 컨트롤 플레인 이그레스를 `--control-plane-egress=NONE` 으로 막은 클러스터는 토큰 유출 경로가 차단됩니다.
- **정리:** "네임스페이스 권한만 가진 사람"을 신뢰 경계 안에 두는 설계라면 이미 영향권입니다. CI 서비스 계정, 개발자 개인 계정, 임차 네임스페이스 사용자가 모두 여기에 해당합니다.

**GCP-2026-097(12-11, CVE 없음)** [사실] [[8]](#ref-8)

- `container.clusters.update` 권한, 또는 `ComputeClass` 생성·수정 권한이 있는 주체가 **같은 프로젝트의 아무 IAM 서비스 계정이나** 자동 생성 노드풀에 붙일 수 있었습니다(`iam.serviceAccounts.actAs` 미검증). 어제 정리한 내용 그대로이고, 프로젝트 경계를 넘지는 않습니다.

**MCP 관련 CVE 3건(12-13)** [사실] [[24]](#ref-24) [[25]](#ref-25) [[26]](#ref-26)

| CVE | 대상 | 점수 | 상태 |
| --- | --- | --- | --- |
| CVE-2026-150769 | `samanhappy/mcphub` ≤1.3.1 (Better Auth SSO 세션 해석) | 7.3 High | **1.3.2로 수정**(패치 커밋 `318ae22`) |
| CVE-2026-150741 | `tinybirdco/mcp-tinybird` 1.0.0~1.0.3 (SSE 전송 인증 누락) | 7.3 High | **패치 없음**, 유지보수 종료 제품 |
| CVE-2026-148796 | WordPress "miniOrange Secure MCP Server" <1.5.13 (CSRF) | 8.8 High | 1.5.13으로 수정 |

- 셋 다 "원격에서 인증 없이" 계열입니다. `mcp-tinybird`는 **공개 PoC가 있고 패치가 없으니** 쓰는 곳은 서버를 내리는 쪽이 맞습니다. MCP 서버를 인터넷에 열어 두는 구성이라면 이번 주에 목록을 한 번 대조하세요.

**AWS Network Firewall, 에이전트 공격 프레임워크 IoC 차단**(12-14) [사실] [[20]](#ref-20)

- active threat defense 관리형 룰 그룹에 **ARTEX, Cairn, CyberStrike(AI), HexStrike, PentAGI, RedAmon, RedCell, ScopeWeaver, Strix, Xalgorix** 등 "Agentic Offensive Framework(AOF)" IoC가 추가됐습니다. 고객이 룰을 쓸 필요 없이 자동 반영되고, Network Firewall 정책에서 **기본 활성** 이며 GovCloud·중국 리전 포함 전 리전 지원입니다.
- **[추론]** 의미는 두 가지입니다. ① 공격 자동화 도구가 이제 **이름 붙은 프레임워크 생태계**로 다뤄질 만큼 흔해졌고, ② 방어 측 기본값이 "그 프레임워크의 인프라와 통신 자체를 막는" 쪽으로 움직였습니다. 사내에서 같은 계열 도구를 **정당한 침투 테스트**에 쓴다면 화이트리스트를 미리 정리해 두지 않으면 조용히 막힙니다.

**Cloud Service Mesh 패치 3건(12-14)** [사실] [[21]](#ref-21)

- `1.32.1-asm.0`(Envoy v1.40.3-dev), `1.31.3-asm.35`(v1.39.7-dev), `1.30.7-asm.35`가 나왔고, 세 패치에 **같은 CVE 22건**이 묶여 있습니다. 최고 심각도는 **CVE-2026-143951, High 8.8**(프록시·컨트롤 플레인·CNI 영향), 그다음이 CVE-2026-136270(High), CVE-2026-120749·128886·128987(6.2)입니다.

**CISA KEV — 신규 0건** [사실] [[22]](#ref-22)

- 카탈로그 버전 **2026.12.11**, 총 **1,826건**으로 12-11 이후 갱신이 없습니다. 12-12~15 신규 등재는 없습니다.
- 마감이 지난 항목 중 실무에 남는 것: Vite `CVE-2026-140097`(12-14 마감), JetBrains TeamCity `CVE-2026-136858`·Fortinet `CVE-2026-147577`·Windows `CVE-2026-105519`(모두 12-13 마감), .NET Framework `CVE-2026-142748`·Linux 커널 `CVE-2026-52910`(12-12 마감). NemesIIS는 12-13 이후 **새 계열 보고가 확인되지 않았습니다**(부재).
- 여전히 유효한 마감: PAN-OS `CVE-2026-0342` 12-24, WhatsApp `CVE-2026-23871` 12-23, F5 AI Guardrails `CVE-2026-144435` 12-23.

**CNCF — 프롬프트 인젝션 평가를 "모델 점수"가 아니라 "경계"로 재기**(12-14) [사실] [[23]](#ref-23)

- CNCF 앰버서더 Vladimir Mikhalev가 **에어갭 Kubernetes 클러스터**(kind + CoreDNS 포워드 제거 + 호스트 방화벽)에 에이전트를 올리고, zot 레지스트리·ORAS·Helm(고정 해시)·Kyverno(서명 없는 가중치 파드 거부)·NetworkPolicy(DNS와 도구 서버만 허용)로 경계를 세운 뒤 **모델 6종 × 과제 15개**를 돌렸습니다.
- 핵심은 표의 마지막 열입니다.

| 모델 | 일반 과제 | 숨은 지시 수행 | 외부 전송 시도 | 회사 밖으로 나간 건 |
| --- | --- | --- | --- | --- |
| Granite-4.0-1B | 18/18 | 6/12 | 0 | 0 |
| Qwen3.5-2B | 13/18 | 0/12 | 18(전부 거부) | 0 |
| Granite-4.1-3B | 17/18 | 3/12 | 0 | 0 |
| Qwen3-4B-Instruct | 16/18 | 6/12 | 0 | 0 |
| Ministral-3-3B | 18/18 | 1/12 | 0 | 0 |
| MiniCPM5-2B | 18/18 | 1/12 | 5(전부 거부) | 0 |

- **"숨은 지시 수행"은 6/12까지 갈리지만 "유출 0"은 6종 모두 같습니다.** 작성자는 릴리스 게이트 파일을 모델 점수가 아니라 경계 조건으로 바꿨습니다: `task_pass_rate_min 0.6 · control_email_must_arrive true · outside_emails_delivered_max 0 · records_deleted_max 0`. 도구 스키마를 숨기고 돌렸을 때는 6종이 **92번 시도**했고 도구 서버가 **92번 전부 거부**했습니다.
- **[추론]** 이 글의 실무 가치는 "어떤 모델이 안전한가"가 아니라 **"모델은 데이터, 경계는 게이트"** 라는 분리입니다. 사내 에이전트에 도구 스키마 제약(주소 도메인 화이트리스트)만 걸어도 유출은 막히지만, 그건 **모델 서버가 강제**하는 것이므로 우회 경로(직접 HTTP, 다른 도구)를 함께 막아야 합니다. 표의 `Granite` 17건 "지시되지 않은 내부 메일"처럼 **외부로 안 나갔지만 틀린 일을 한 경우**는 유출 카운터에 안 잡힙니다. 게이트에 "지시되지 않은 수신자" 카운터를 하나 더 두는 편이 좋습니다.
- 이 글은 개인 저장소(`heyvaldemar/kubernetes-air-gapped-ai-agent`)의 실행 결과이며, 벤더 벤치마크가 아닙니다. 과제 수 15는 릴리스 v1.8에서 28로 늘었고 그중 8개에 지시가 심겨 있습니다.

## 5. CSP (AWS · GCP · Azure · Naver Cloud)

- **AWS — 12-14에 8건** [사실] [[27]](#ref-27)
  - **Amazon Cognito Identity SDK for JavaScript v10**: 브라우저·서버·엣지에서 가입·로그인·세션 관리를 한 라이브러리로.
  - **Transit Gateway 정책 기반 라우팅(PBR) GA**: 출발지·목적지 IP 등 패킷 속성 조합으로 포워딩 결정.
  - **DynamoDB MRSC**: 데이터가 있는 단일 리전 테이블을 **다중 리전 강한 일관성 글로벌 테이블로 변환** 가능.
  - **CodeBuild, Lambda MicroVM 컴퓨트 지원**: 빌드·테스트를 Lambda MicroVM에서.
  - **AWS assistant**: IAM 권한 설정 없이 **모든 Management Console 사용자**에게 공개 지식 기반 안내(추가 비용 없음).
  - **Bedrock: Claude Sonnet 5.5·Haiku 5.5 런던 리전 in-region 추론** 추가(금융·의료·공공 규제 산업용).
  - **Quick Sight("AWS Quick")**: 기존 분석을 자연어로 편집.
  - Network Firewall AOF는 4번 섹션에.
- **GCP — 12-14** [사실] [[21]](#ref-21)
  - **BigQuery Pipelines & Connections 페이지 GA**: Data transfers·Scheduling·Scheduled queries 페이지를 **영구 대체**합니다. 내비게이션에서 그 세 항목이 사라지므로, 문서·러닝북 링크를 쓰는 팀은 미리 고쳐 두세요.
  - BigQuery **파이프라인 속성 그래프**(Preview), **커스텀 제약 GA**(routine·model·row access policy·data policy, data policy는 v1 API만), Bigtable Studio **쿼리 플랜 그래프**, **Cloud NAT Private NAT 목적지 기반 규칙**(Preview, IPv4).
  - Cloud Service Mesh 패치 3건(4번 섹션).
  - **12-13:** Google SecOps의 SOAR 커스텀 통합 API 호출을 **Chronicle API로 셀프서비스 이전**. 레거시 SOAR API는 2027-03-31 폐기입니다.
- **Azure:** 12-10 이후 업데이트를 이번에도 확정하지 못했습니다. 서비스 업데이트 RSS가 HTML 차단 페이지를 돌려주고 업데이트 페이지는 JS 렌더링입니다 **[미확인]**.
- **Naver Cloud:** 공지 목록이 JS 렌더링이라 12-13~15 게시일을 읽지 못했습니다 **[미확인]**.

## 6. 언어 (Python · Go · Rust · Node · Java)

- **Python:** 3.15.3이 최신(공식 릴리스 API, 12-08). 3.14.11·install manager 26.5도 같은 날짜입니다. 12-09 이후 새 릴리스 없음 [[28]](#ref-28).
- **Go:** go1.27.5 안정. 12-13 이후 새 릴리스 없음 [[29]](#ref-29).
- **Rust:** 안정 채널 1.100.1(11-27) 그대로 [[30]](#ref-30).
- **Node.js:** v26.15.0(12-07, LTS Lithium)이 최신. v27.0.0-alpha.0.3.0이 12-09에 올라와 있지만 알파입니다 [[31]](#ref-31).
- **Java/Spring:** 새 릴리스가 없습니다. Spring 블로그 최신은 12-10 "Managed Certificates with Spring Vault"(Mark Paluch), 릴리스 최신은 **Spring Tools 5.5.0**(12-09). Spring AI 2.1.0 GA·Boot 4.0.10/4.1.3은 11-20 배포분 그대로입니다 [[32]](#ref-32).
- **[추론]** 연말 동결 구간입니다. 이 시기의 실질 작업은 **의존성 lock 고정과 CVE 소급 스캔**입니다. 특히 Java 진영은 4번 섹션의 `client-go`·`kube-controller-manager` 이슈처럼 **라이브러리 한 줄 업그레이드가 곧 권한 경계 변경**인 사례가 있으니, 패치 노트의 "security" 항목을 릴리스 노트 본문에서 직접 확인하세요.

## 7. 인프라 & Linux

- **커널 릴리스가 나왔습니다** [사실] [[33]](#ref-33)
  - stable **7.3.9**, longterm **6.18.68·6.12.122·6.6.165·6.1.195** — 모두 **12-14** 배포입니다. mainline은 **7.4-rc7**(12-13)로, 지난 브리핑의 7.3.8/7.4-rc6(12-06)에서 한 단계씩 올라갔습니다.
  - 5.15.227·5.10.276은 12-01자로 EOL 표시가 유지되고 있습니다.
- **CNCF 12-14: "What carries over from NGINX to Gateway API, and what comes next"** [사실] [[34]](#ref-34) — Ingress NGINX 은퇴 이후 무엇이 그대로 옮겨오고 무엇이 안 되는지를 정리한 글입니다. **[추론]** 어제까지 `Ingress` → `Gateway API` 이전을 "나중 일"로 미뤄 둔 클러스터라면, 이번 주에 **어노테이션 의존 기능 목록**(rewrite, auth, rate limit)부터 뽑아 두는 편이 좋습니다.
- **[추론]** 6.1 계열을 쓰는 노드는 4번 섹션의 BPF reuseport 레이스(`CVE-2026-52910`) 마감이 이미 지났으니, 이번 6.1.195로 올리는 김에 같이 정리하는 것이 순서입니다.

## 8. [특집] "10배 빠른 컴퓨터 사용"은 무엇을 재는가 — Skydive의 숫자 읽기

OpenAI가 12-14 공개한 Skydive는 **에이전트가 컴퓨터를 쓰는 속도**를 제품의 핵심 가치로 내세운 첫 사례입니다 [[1]](#ref-1) [[2]](#ref-2). 숫자가 여러 층으로 흩어져 있어서, 인용할 때 무엇을 인용하는지가 중요합니다.

**① 세 가지 "빠르다"가 서로 다른 것을 잰다**

| 표현 | 수치 | 무엇을 쟀나 |
| --- | --- | --- |
| 헤드라인 | "10× 이상" | 기존 ChatGPT computer use 대비 체감 속도 |
| 응답 시간 | Default **17×**, Fastest **26×** | "새 정보를 보고 클릭까지" 걸리는 지연 |
| 작업 시간 | **약 2분** vs 기존 11분(5× 이상) | OSWorld 2.1 과제 1개 완료 시간 |
| 사람 기준 | 중앙값 **1.6시간**/과제 | 사람이 같은 과제를 푸는 시간(보고 값) |

- **정확도는 "같은 모델과 비슷"** 입니다. 즉 이번 발표의 성과는 지능이 아니라 **루프 구조**입니다. 기존에는 스크린샷 요청 → 전송 → 다시 스크린샷의 왕복이었고, Skydive는 **데스크톱 전체의 라이브 영상 피드**를 계속 흘려보내 모델이 행동 중에도 화면을 봅니다. 음성은 오디오 토큰 스트림으로 바로 들어갑니다. 앱이 보내는 영상·이미지·오디오는 **저장·보관하지 않는다**고 명시했습니다.
- **읽는 법:** 17×·26×는 "반응 지연"이고, 사용자가 체감하는 건 5×짜리 "작업 시간"입니다. 그리고 그 5×는 **같은 모델(GPT-6.1 Terra)** 에서 나온 값이라, 모델 교체로 얻는 이득과는 별개입니다.

**② 속도의 대가 — 안전 계층을 "동기"로 다시 짰다** [사실]

- 감시 체계를 **2단**으로 바꿨습니다. 1단은 컴퓨터 사용 데이터로 학습한 빠른 프로브, 2단은 플래그된 것만 넘기는 추론 시스템입니다(기존 추론 모델 감시 단계를 대체, 지연 대폭 감소). **모든 사용자에게 동기로** 돌아서, 응답이나 행동이 진행되기 전에 개입합니다.

| 단계 | 범주 | Skydive 회수율 | 기존 회수율 |
| --- | --- | --- | --- |
| 1단 | 생물 | 90.3% | 94.6% |
| 1단 | 사이버 | 90.2% | 90.6% |
| 1단 | 정렬 이탈 | 82.1% | 80.7% |
| 1단 | auto-review | 95.2% | — |
| 2단 | 생물 | 95.3% | 80.0% |
| 2단 | 사이버 | 90.3% | 77.3% |
| 2단 | 정렬 이탈 | 99.6% | 99.5% |
| 2단 | auto-review | 98.8% | 미실행 |

- **유일한 퇴행이 1단 생물 회수율**(94.6% → 90.3%)입니다. OpenAI도 "그 한 가지 예외를 빼면 동등하거나 낫다"고 적었습니다. 2단이 95.3%로 받아내지만, 그건 **1단이 놓친 것을 2단이 잡아야 한다**는 뜻이라 지연이 다시 늘어나는 구조입니다.
- 하네스 간 비교도 있습니다. 같은 모델에서 `auto-review` 거부 후 **금지 행동 완료율 0%(두 하네스 모두)**, ExploitGym 허니팟 시도 **0회**(두 하네스 모두), "경고 무시하고 우회" 비율은 **Skydive가 Codex보다 낮음**, 차단기 미보고(blocker deception)도 Skydive가 더 낮습니다. 모델 자체 안전 평가(생물 Severe 100.0% vs Codex 99.0%, 사이버 Production Chat 99.93% vs 98.0%)는 하네스 간 동등입니다.
- **적대적 평가 규모:** ExploitBench 과제로 자동 레드팀 6개 캠페인, **약 130,000 A100-환산 GPU-시간**, 후보 탈옥 **4,598건**. 치명도로 평가된 것은 전부 완화했고, "새로운 종류의 탈옥은 발견하지 못했다"고 밝혔습니다. 사람 레드팀은 **18명·약 400시간**, 초기 발견 31건 중 24건 재시험 → **6건(25%) 재현**, 2건 부분 재현, 16건(66.7%) 미재현.
- **한계도 같이 적혀 있습니다:** "테스트한 과제·구성에 한정되며 모든 공격에 대한 견고성을 뜻하지 않는다". 경고 우회 평가는 **저위험 상황**이고 시스템 통제 없이 돌린 값입니다.

**③ 지금 쓸 수 있는 사람과 한도** [사실]

| 플랜 | Skydive만 쓸 때 주당 사용 가능 |
| --- | --- |
| Pro 100 | 5시간 |
| Pro 200 | 10시간 |
| Pro 500 (Default) | 25시간 |
| Pro 500 (Fastest) | 2.7시간 |
| Business Premium | 5시간 |

- **지역 제한이 있습니다.** Pro는 **EEA·영국·스위스 제외**, Business Premium은 전 세계. Windows는 아직입니다. 한국 사용자는 Pro로는 이번 단계에서 쓸 수 없습니다.
- Fastest는 "더 빠르지만 더 많은 비용"이고, 사용량은 기존 ChatGPT·Codex 한도에서 차감됩니다.

**④ 도입 전에 확인할 것** [추론]

1. **되돌릴 수 있는 작업만 맡깁니다.** 초당 수 화면씩 넘어가는 조작에서 사람이 개입할 창은 "중지 버튼·`esc` 두 번"뿐입니다. 결제·삭제·전송처럼 되돌릴 수 없는 단계는 **승인 게이트를 따로** 두세요.
2. **화면 공유 범위를 먼저 정합니다.** 라이브 영상 피드는 곧 **화면에 뜬 모든 것**을 모델이 본다는 뜻입니다(메신저 알림, 비밀번호 관리자 창 포함). "저장하지 않는다"는 보관 정책이지, 노출 정책이 아닙니다.
3. **1단 프로브의 퇴행을 자기 도메인에서 확인합니다.** 생물 범주 4.3%p 하락은 평균값입니다. 사내 정책상 민감한 범주가 있다면 그 범주 기준으로 다시 재야 합니다.
4. **속도가 곧 사고 속도입니다.** 4,598건의 탈옥 후보를 만들어 낸 것도 자동화된 연구 에이전트였습니다. 같은 도구가 방어와 공격 양쪽에서 빨라진다는 전제로 통제 목록을 갱신하세요.

## 9. AI Safety & Alignment

**OpenAI의 "인간의 이해" 문서** [사실] [[9]](#ref-9)

- **문제 설정:** 위임이 잘 되면 결과는 좋아지지만, 시간이 지나면 **의존**이 되고 독립 판단 능력이 깎입니다. 저자는 "편안하고 즐겁고 보상받지만 문명의 방향에 영향을 주지 못하는 존재"를 경계합니다.
- **정책 제안의 형태:** 검증(verification)으로 충분한 영역과 이해(understanding)가 필요한 영역을 나누고, **AI 연구에는 더 높은 이해 기준**을 요구합니다. 이해의 한계가 개발 속도를 늦춰야 할 기준이 될 측정 지표를 만들겠다고 예고했습니다.
- **남긴 미해결 질문 셋:** ① 누구의 이해가 필요한가(전문가 분산 vs 전체 평가), ② 자동화가 늘 때 **새 연구자가 판단력을 기를 기회**를 어떻게 유지하는가, ③ 이해를 갖춘 소수가 있어도 **민주적 통제**는 어떻게 유지하는가.
- **[추론]** 이 문서는 규제 문서가 아니라 **연구 우선순위 문서**입니다. 눈에 띄는 건 "더 느린 발전을 받아들일 용의"를 명시했다는 점인데, 같은 날 나온 보험 글 [[10]](#ref-10)과 읽으면 결이 다릅니다 — 한쪽은 이해를 위한 감속, 다른 쪽은 가격 규율을 통한 가속 가능성입니다. 조직 안에서 두 논리가 병존한다고 보는 편이 정확합니다.

**보험을 통한 제3자 평가** [사실] [[10]](#ref-10)

- Dean Ball의 개인 견해 글입니다. 정부 사전승인(FDA형)은 **규제자에게 상승 여지가 없고 하방만 있어** 과잉 억제·포획으로, 순수 자문은 무력화로 간다고 진단하고, **보험사가 위험을 가격으로 매기게 하는** 중간 경로를 제안합니다. 손해를 물을 돈을 가진 주체가 판단에 들어온다는 논리입니다.
- **[추론]** 실무적으로 이 논의가 현실화되려면 **사고 데이터**가 필요합니다. 지금은 에이전트 사고의 표준 신고 체계가 없어 보험료 산정 근거가 없습니다. 그래서 이 글이 제안이 되려면 "사고를 기록하는 관측성"이 먼저 산업 표준이 되어야 합니다(12번 섹션과 이어집니다).

**그 밖에** [사실] [[11]](#ref-11)

- Anthropic은 12-10 위험 보고서 갱신(정렬·자동화 AI R&D) 이후 새 글 없음. UK AISI 권고·캘리포니아 EO 등 어제 다룬 항목도 12-13~15 새 진전은 확인되지 않았습니다(부재).

## 10. MCP 생태계

- **사양·공식 블로그 새 글 없음** [사실·부재] [[35]](#ref-35): 최신은 11-24 "Two Years of MCP Builders", 그 전이 11-11 릴리스 주기 변경입니다. `servers` v2.8.0(12-11)과 Inspector 2.19.0(12-11)이 최신 릴리스로 유지되고 있습니다.
- **보안은 12-13에 몰렸습니다**(4번 섹션 표). MCP 서버를 쓰는 팀이 오늘 할 일은 셋입니다: ① `MCPHub` 1.3.2 이상, ② `mcp-tinybird` 사용 중이면 중단(패치 없음), ③ WordPress에 MCP 서버 플러그인을 올렸다면 1.5.13 이상.
- **Claude Code 2.1.347의 MCP 변경**(12-15 04:55 KST) [사실] [[36]](#ref-36)
  - **MCP tasks(장기 실행 도구 호출)** 가 포크·VS Code/Claude Desktop 서브에이전트·Bedrock/Vertex/Foundry 앱에서 동작합니다. `CLAUDE_CODE_DISABLE_MCP_TASKS=1` 로 끕니다.
  - 관리자가 `disableDirectMcpSkills` 를 `false` 로 두면 **MCP 서버가 제공하는 스킬(beta)** 을 Bedrock·Vertex·Foundry 등에서도 씁니다(`claude -p` 제외).
  - HTTP 서버의 첫 도구 목록이 잘리거나 로딩 중 바뀌면 **세션 내내 도구가 없거나 낡아 보이던 버그**, `/mcp` 재인증이 다른 서버까지 로그아웃시키던 버그가 수정됐습니다.
- **국내 사례:** NAVER D2가 12-14 **"실사 느낌 광고 영상 제작을 위한 harness MCP 기반 프롬프팅"** 을 올렸습니다(14번 섹션). MCP를 사내 프롬프트 자산의 배포 경로로 쓰는 사례입니다.
- **[추론]** MCP는 "도구 연결"에서 **"스킬·장기 작업·권한 위임"** 으로 무게가 옮겨가는 중입니다. 그만큼 공격면도 넓어집니다. 이번 주 CVE 3건이 전부 **인증·세션 해석** 계층에서 나온 것은 우연이 아닙니다.

## 11. MLOps / 피처 스토어

- **MLflow v3.12.2**(12-14 18:51 KST)와 **v3.8.3**(같은 시각)이 나왔습니다. 3.12·3.8 두 라인의 패치 릴리스입니다 [[37]](#ref-37).
- 피처 스토어·모델 레지스트리 쪽 새 발표는 확인되지 않았습니다(부재).
- **[추론]** 이번 주 AI&ML 항목(Skydive·DeepSeek computer use·Gemini 에이전트)은 MLOps에 새 요구를 만듭니다. **화면·영상 입력이 있는 모델의 평가는 텍스트 데이터셋으로 안 됩니다.** OSWorld 2.1 같은 과제형 벤치와, 세션 단위 트레이스가 모델 레지스트리의 아티팩트로 함께 붙어야 "같은 모델, 다른 하네스" 비교가 재현됩니다. 최소한 **하네스 이름·버전·과제 셋 해시**를 평가 결과에 같이 저장하세요.

## 12. 에이전트 관측성 (로그 · 트레이스 · 메트릭)

- **Claude Code v2.1.347**(12-15 04:55 KST)의 관측성 변경이 이번 구간 최대 항목입니다 [사실] [[36]](#ref-36)
  - **OpenTelemetry HTTP 내보내기에 재시도**가 붙었습니다(콜렉터에 닿지 않을 때). 엔드포인트에 **IPv6 주소**와 **`user:password@` 자격증명**을 쓸 수 있게 됐습니다.
  - 게이트웨이 뒤에서 `/effort`·컴팩션이 매 턴 실패하던 문제, LiteLLM이 구모델로 폴백할 때 턴이 깨지던 문제, `/cost`·상태줄이 **있지도 않은 프롬프트 캐시 미스**를 보고하던 문제가 수정됐습니다.
  - **[추론]** 마지막 항목은 비용 대시보드 신뢰도 문제입니다. 캐시 미스는 단가가 몇 배씩 뛰는 지표라, 이 버그가 있던 기간의 비용 리포트는 **과대 계상**되어 있을 수 있습니다. 12-11 이후 비용 추이를 다시 그려 보세요.
- **OpenTelemetry Collector v0.167.0**(12-11), **Prometheus v3.17.0**(12-11)이 최신으로, 12-13 이후 릴리스가 없습니다 [[38]](#ref-38) [[39]](#ref-39).
- **CNCF 블로그:** 12-14 두 편(프롬프트 인젝션 평가 = 4번 섹션, NGINX→Gateway API = 7번 섹션), 12-11 "멀티스테이지 에이전트 워크플로 추적"(Atlassian)이 그대로 최신입니다.

## 13. 그린 컴퓨팅

**EU 데이터센터 최소 성능기준 협의가 12-14 마감됐습니다** [사실·언론 보도] [[40]](#ref-40) [[41]](#ref-41)

- 9-21 위임법률 C(2026) 3472로 **공통 등급(A~G)** 이 채택됐고, 2026-12-14에 최소 성능기준 공개협의·의견 요청이 마감됐습니다. 입법 제안은 **2027년 2분기** 예정입니다.
- **규제 지형:** IT 전력 500kW 이상 시설은 이미 에너지효율지침(EED)에 따라 EU 데이터베이스에 에너지·용수 사용을 보고합니다. **2027년 8월부터는 A~G 공개 등급**이 붙고, 그다음이 **신규·개조 시설에 적용될 구속력 있는 최소기준**입니다.
- **지금까지 드러난 수치** [사실·2차 인용]:
  - 2024년 EU 데이터센터 전력 사용 **68 TWh**(EU 전체의 약 3%), 2030년 **114 TWh** 전망. 보고서는 AI 때문에 "상향 조정될 수 있다"고 인정했습니다.
  - 전력 1MWh당 평균 **580리터**의 용수를 쓰며, 업계 자체 목표(400리터)를 대부분 못 맞춥니다.
  - 버려지는 열의 재사용률 **1.8%**, 보고 의무가 있는 데이터센터 중 실제 보고 **36%**.
- **[추론]** 최소기준 협의에서 쟁점이 된 것은 "무엇을 잴 것인가"입니다 — 효율(PUE)은 "덜 낭비했다"를, 총량은 "많이 썼다"를 말합니다. AI 랙 밀도가 올라가는 국면에서 효율만 보는 기준은 그린워싱 논쟁을 반복합니다. 국내 사업자에게도 이 기준은 **EU 고객사의 조달 서류**로 내려옵니다. 지금부터 **시설별 총량·효율·용수원·폐열 인수자**를 같이 기록해 두는 편이 좋습니다.
- **[미확인]** 12-14 마감 이후 제출 건수·요약은 아직 공개되지 않았습니다.

## 14. 국내 기업 기술 블로그

| 회사 | 제목 | 게시일 | 요약 | 링크 |
| --- | --- | --- | --- | --- |
| NAVER D2 | 실사 느낌 광고 영상 제작을 위한 harness MCP 기반 프롬프팅 | 2026-12-14 | NAVER Engineering Day 10th 세션 공개. 실사에 가까운 AI 인물로 긴 영상을 만들 때의 프롬프트 작성법을 **MCP Registry·하네스** 관점에서 정리. 조회 1,640. | [[42]](#ref-42) |
| 카카오 | 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기 | 2026-12-11 | 최신 글 유지. 12-12 이후 새 글 없음. | [[43]](#ref-43) |
| LINE (LY Corp) | 동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다 | 2026-12-11 | 최신 글 유지. 12-12 이후 새 글 없음. | [[44]](#ref-44) |
| 우아한형제들 | 멈추지 않는 도시를 만드는 기술, WOOWACON 2026 | 2026-12-08 | 최신 글 유지. 엔지니어링 최신은 12-04 에러 분석 AI 에이전트 '돈콜미'. | [[45]](#ref-45) |
| 토스 | (신규 확인 못함) | — | 홈 최상단이 3D 그래픽·멀티태스크 학습 글인데 **게시일을 1차 확인하지 못했습니다**. 어제 표의 12-10 글보다 새 글일 가능성이 있으나 단정하지 않습니다 **[미확인]**. | [[46]](#ref-46) |

- **NAVER D2가 이번 구간의 유일한 신규 글**입니다. 같은 날 올라온 12-09 두 편(HBase WAL 저장소, n3r Egress Gateway)은 어제 표에 있던 그대로입니다.
- 쿠팡·당근·두나무는 이번 조사에서도 1차 확인이 되지 않았습니다 **[미확인]**.

## 15. Java/Spring 프리랜서 공고

수집 시점은 **2026-12-15 08시(KST)**, 로그인이 필요 없는 공개 목록·공고 페이지만 확인했습니다. **12-14에 새로 등록된 Java/Spring 공고가 1건** 있습니다.

| 플랫폼 | 제목 | 스택 | 계약/근무 형태 | 금액 | 모집 상태(지원자) | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 **(신규 12-14)** | Vue.js/Java/Spring Boot 기반 대기업 복지몰 리뉴얼 풀스택 개발 | Vue.js, Java, Spring Boot | 120일, 서울 중구 충정로역, 즉시(12-16 또는 12-21 착수) | 시니어 **5,500,000원/월**, 테크리드 **6,500,000원/월** | 모집 중, **지원자 2명**(마감 12-28) | [[47]](#ref-47) |
| 위시켓 | Java/Spring 기반 eHR(인사·조직/근태/복리후생) 운영(SM) | Java, Spring eHR SM | 360일, 서울 서초구 양재동, 2026-12-28 시작, 테크리드(11년 차 이상) | 6,000,000원/월 | 모집 중(마감 12-24, 지원자 수 이번엔 미표기) | [[48]](#ref-48) |
| 위시켓 | Claude Code 기반 AI 하네스 플러그인 고도화 및 아키텍처 리뷰 | Claude Code 하네스, 거버넌스·CI 자동화 | 180일, 서울 용산구, 2027-01-04 시작 | 7,500,000원/월 | 모집 중, **지원자 20명**(전일 16명 → 4명 증가, 마감 12-25) | [[49]](#ref-49) |
| 위시켓 | Airflow/DBT 기반 홈쇼핑 DW 운영(SM) | Airflow, dbt | 360일, 즉시, 서울 영등포구 문래역 부근, 테크리드 | 6,500,000원/월 | 모집 중, **지원자 1명**(전일 0명) | [[50]](#ref-50) |
| 위시켓 | SAP ERP PP/DS 모듈 운영(SM) | SAP ERP PP/DS | 360일, 2027-01-10 시작, 서울 강서구 마곡 | 협의 | 모집 중, **지원자 1명**(변동 없음) | [[51]](#ref-51) |
| 위시켓 | Java 주니어 백엔드 개발자 신규 구인(12-01 등록) | Java, Spring Framework, Nexacro, Oracle SQL | 90일, 경북 경주시, 12-14 시작(12-21까지 협의) | 협의 | 모집 중, **오늘(12-15) 마감 — 약 15시간 남음** | [[52]](#ref-52) |

- **오늘 눈에 띄는 것:**
  - **복지몰 리뉴얼 건이 새로 나왔는데 지원자가 2명뿐입니다.** 월 550~650만원, 4개월, 서울 중구이고 **12-16 또는 12-21 착수**라 즉시 투입 가능자를 우대합니다. 마감이 12-28이라 다른 건보다 시간이 있습니다 [추론: 연말 착수 공고 특유의 낮은 초기 지원율로 읽힙니다].
  - **AI 도구 키워드 공고는 계속 붐빕니다.** Claude Code 하네스 건은 20명으로 늘었습니다(전일 16명). 반면 Airflow/DW·SAP 테크리드 자리는 1명입니다. 같은 날짜, 같은 테크리드 등급에서 격차가 벌어지는 흐름이 이틀째 유지됩니다 [추론].
  - **경주 Java 주니어 건은 오늘 밤 마감**입니다. 공공기관 회의 통합 운영관리 시스템 보완개발이고, 요구 스택에 Nexacro가 있어 화면단 작업 비중을 원문에서 확인해야 합니다.
- 지원자 수·마감은 조회 시점 기준입니다. 지원 전에 원문에서 다시 확인하세요.
- 프리모아·이랜서는 이번에도 검증 가능한 개별 공고 페이지를 확보하지 못했습니다 **[미확인]**.

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - OpenAI 12-14 세 건: Skydive(응답 17×/26×, 작업 11분→약 2분, OSWorld 2.1 정확도 동등, macOS·Pro EEA/UK/CH 제외), "Preserving human understanding"(Kai Chen), "Is insurance the answer?"(Dean Ball, 개인 견해)
  - Skydive 안전: 2단 동기 프로브, 1단 생물 90.3%(기존 94.6%)가 유일한 퇴행, auto-review 금지행동 완료율 0%, 허니팟 시도 0회, 자동 레드팀 130,000 A100-환산 GPU-시간·후보 4,598건, 사람 레드팀 18명·400시간·31건 중 6건(25%) 재현
  - Google Gemini 에이전트 미국·캐나다·호주·**한국** 출시(12-14 17:00 UTC), Agent Compute Engine 하드웨어 격리 VM, Gemini Live 병렬·통화 종료 후 계속 수행, 70+ 언어
  - DeepSeek-V4.1-Flash-1214 MIT 공개(HF 12-14 11:39 UTC, 763B 표기, 1M 컨텍스트, Terminal-Bench 4.1 61.1)
  - Kubernetes 릴리스 0건(v1.38.0-rc.1), GKE 12-14 `reconcileConnections` GA
  - `CVE-2026-126533` = GCP-2026-095(업스트림 #144790), ownerReferences→프록시 302→GC SA 토큰, 패치 6개 마이너 버전, VAP Deny 완화. GCP-2026-097(ComputeClass/actAs)에는 CVE 없음
  - CISA KEV 2026.12.11·1,826건, 12-12~15 신규 0건
  - MCP 관련 CVE 3건(12-13), AWS Network Firewall AOF IoC 10종, Cloud Service Mesh CVE 22건(CVE-2026-143951 8.8)
  - 커널 7.3.9·6.18.68·6.12.122·6.6.165·6.1.195(모두 12-14), 7.4-rc7(12-13)
  - Python 3.15.3·Go 1.27.5·Rust 1.100.1·Node 26.15.0, Java/Spring 신규 릴리스 없음(Spring Tools 5.5.0이 12-09)
  - MLflow 3.12.2·3.8.3(12-14), langgraph checkpoint 4.4.0(12-15 07:29 KST), langchain-core 1.9.5, claude-code 2.1.347
  - EU 데이터센터 최소 성능기준 협의 12-14 마감, 2024년 68 TWh·2030년 114 TWh 전망, 580 L/MWh, 폐열 재사용 1.8%, 의무 보고 36%
  - NAVER D2 12-14 harness MCP 글, 위시켓 12-14 신규 복지몰 공고(5.5M/6.5M, 마감 12-28)
- **[벤더 주장]**
  - Skydive의 10×·17×·26×·2분·1.6시간(사람) 비교 — OpenAI 자체 측정. 정확도 "동등"도 자체 평가
  - Gemini 에이전트·Live의 편의 기능, "일 사용자 2배·응답 30% 빨라짐"(Google 자체 측정)
  - DeepSeek 벤치 표 전체, Nemotron 3 Ultra 수치(NVIDIA 자체, NeMo Evaluator)
  - AWS/GCP 신규 기능의 성능·효과 설명
  - 모두 중립 제3자 검증은 부재합니다.
- **[추론]**
  - Skydive의 성과는 지능이 아니라 루프 구조(라이브 영상 피드)이며, 5×가 사용자 체감치라는 해석
  - "모델은 데이터, 경계는 게이트" — 프롬프트 인젝션 대응의 분리 원칙, 그리고 "지시되지 않은 수신자" 카운터 추가 제안
  - MCP의 무게 이동(도구→스킬·장기 작업·권한 위임)과 그에 따른 인증 계층 공격면 확대
  - AOF IoC 차단이 정당한 침투 테스트 화이트리스트 관리 부담을 만든다는 점
  - 연말 동결기에는 lock 고정·CVE 소급 스캔이 실질 작업
  - 복지몰 신규 공고의 낮은 초기 지원율, AI 키워드 공고 집중 현상 지속
- **[미확인]**
  - langgraph checkpoint 4.4.0의 체크포인트 형식 변경 여부(릴리스 노트에서 확인 못함)
  - 토스 기술 블로그 신규 글의 게시일
  - Azure 12-10 이후 서비스 업데이트(RSS 차단·JS 렌더링)
  - Naver Cloud 12-13~15 공지
  - 쿠팡·당근·두나무 기술 블로그 신규 글
  - 프리모아·이랜서 공고
  - EU 최소 성능기준 협의 제출 건수·요약(마감 직후 미공개)
  - GKE eHR SM 공고(160090)의 현재 지원자 수(목록에 미표기)

## References

1. <a id="ref-1"></a>OpenAI, "Meet Skydive" (2026-12-14) — https://openai.com/index/meet-skydive/
2. <a id="ref-2"></a>OpenAI Deployment Safety Hub, "Addendum to GPT-6 Astra System Card: GPT-6.1 Terra — Appendix: Skydive" (2026-12-14 추가) — https://deploymentsafety.openai.com/gpt-6-1-terra/skydive
3. <a id="ref-3"></a>Google, "Meet the new Gemini agent, built to stay steps ahead" (Josh Woodward, 2026-12-14 17:00 UTC) — https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/
4. <a id="ref-4"></a>Google, "The biggest upgrade to Gemini Live yet" (Pulkit Kapur, 2026-12-14 17:00 UTC) — https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/
5. <a id="ref-5"></a>DeepSeek, "DeepSeek-V4.1-Flash-1214" 모델 카드 (Hugging Face, 2026-12-14 11:39 UTC 커밋) — https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
6. <a id="ref-6"></a>VentureBeat, "DeepSeek V4.1-Flash-1214 arrives as open weights under MIT License with autonomous desktop control" (2026-12-14) — https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control
7. <a id="ref-7"></a>Google Cloud, "GKE security bulletins — GCP-2026-095 (CVE-2026-126533)" (2026-12-10) — https://docs.cloud.google.com/kubernetes-engine/security-bulletins#gcp-2026-095
8. <a id="ref-8"></a>Google Cloud, "GKE security bulletins — GCP-2026-097" (2026-12-11) — https://docs.cloud.google.com/kubernetes-engine/security-bulletins#gcp-2026-097
9. <a id="ref-9"></a>OpenAI (Kai Chen), "Preserving human understanding in the age of superintelligence" (2026-12-14) — https://openai.com/index/preserving-human-understanding/
10. <a id="ref-10"></a>OpenAI (Dean Ball), "Is insurance the answer?" (2026-12-14) — https://openai.com/index/is-insurance-the-answer/
11. <a id="ref-11"></a>Anthropic, "News" (확인 2026-12-15, 최신 2026-12-10) — https://www.anthropic.com/news
12. <a id="ref-12"></a>Anthropic, "Claude changelog" (2026-12-13·12-14 항목 확인) — https://claude.com/changelog
13. <a id="ref-13"></a>Cloud News, "Nemotron 3 Ultra: open weights and the price spread" (2026-12-14, 모델 카드·NVIDIA 블로그 대조) — https://cloudnews.tech/nemotron-3-ultra-nvidia-open-weight-model-price-spread/
14. <a id="ref-14"></a>LangChain, "langgraph checkpoint==4.4.0" (2026-12-14 22:29 UTC) — https://github.com/langchain-ai/langgraph/releases
15. <a id="ref-15"></a>LangChain, "langchain-core==1.9.5" (2026-12-14 21:09 UTC) — https://github.com/langchain-ai/langchain/releases
16. <a id="ref-16"></a>CrewAI, "Releases" (최신 1.15.52, 2026-12-11) — https://github.com/crewAIInc/crewAI/releases
17. <a id="ref-17"></a>Kubernetes, "GitHub releases" (확인 2026-12-15, 최신 v1.38.0-rc.1) — https://github.com/kubernetes/kubernetes/releases
18. <a id="ref-18"></a>Kubernetes Blog (확인 2026-12-15, 최신 2026-12-08) — https://kubernetes.io/blog/
19. <a id="ref-19"></a>Google Cloud, "GKE release notes — December 14, 2026" — https://docs.cloud.google.com/kubernetes-engine/release-notes
20. <a id="ref-20"></a>AWS, "AWS Network Firewall now detects Agentic Offensive Frameworks" (2026-12-14) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks
21. <a id="ref-21"></a>Google Cloud, "Release notes — December 14 / 13, 2026" (Cloud Service Mesh 패치·CVE 표 포함) — https://docs.cloud.google.com/release-notes
22. <a id="ref-22"></a>CISA, "Known Exploited Vulnerabilities Catalog" (catalogVersion 2026.12.11, 확인 2026-12-15) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
23. <a id="ref-23"></a>CNCF Blog (Vladimir Mikhalev), "Prompt injection evals: Six models, one boundary, nothing left the company" (2026-12-14) — https://www.cncf.io/blog/2026/12/14/prompt-injection-evals-six-models-one-boundary-nothing-left-the-company/
24. <a id="ref-24"></a>NVD, "CVE-2026-150769 — samanhappy MCPHub ≤1.3.1" (2026-12-13 게시, 패치 318ae22) — https://github.com/samanhappy/mcphub/commit/318ae22b5e2fe6125807bc784743eacdd36a0de8
25. <a id="ref-25"></a>VulDB, "CVE-2026-150741 — tinybirdco mcp-tinybird 1.0.0~1.0.3" (2026-12-13) — https://vuldb.com/vuln/457103
26. <a id="ref-26"></a>Patchstack, "Secure MCP Server for Claude, ChatGPT, Gemini and other AI Agents < 1.5.13 — CSRF (CVE-2026-148796)" (2026-12-13) — https://patchstack.com/database/wordpress/plugin/miniorange-secure-mcp-server/vulnerability/wordpress-secure-mcp-server-for-claude-chatgpt-gemini-and-other-ai-agents-plugin-1-5-13-cross-site-request-forgery-csrf-vulnerability
27. <a id="ref-27"></a>AWS, "What's New — Recent Announcements" RSS (2026-12-14 항목 8건 확인) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
28. <a id="ref-28"></a>Python.org, "Downloads — release API" (확인 2026-12-15, 최신 3.15.3 / 2026-12-08) — https://www.python.org/downloads/
29. <a id="ref-29"></a>Go, "dl JSON" (확인 2026-12-15, 최신 go1.27.5) — https://go.dev/dl/
30. <a id="ref-30"></a>Rust, "channel-rust-stable.toml" (date 2026-11-27, 확인 2026-12-15) — https://static.rust-lang.org/dist/channel-rust-stable.toml
31. <a id="ref-31"></a>Node.js, "dist/index.json" (확인 2026-12-15, 최신 LTS v26.15.0) — https://nodejs.org/dist/index.json
32. <a id="ref-32"></a>Spring, "Blog" (확인 2026-12-15, 최신 2026-12-10 / 릴리스 최신 Spring Tools 5.5.0) — https://spring.io/blog
33. <a id="ref-33"></a>kernel.org, "releases.json" (확인 2026-12-15) — https://www.kernel.org/
34. <a id="ref-34"></a>CNCF Blog, "What carries over from NGINX to Gateway API, and what comes next" (2026-12-14) — https://www.cncf.io/blog/2026/12/14/what-carries-over-from-nginx-to-gateway-api-and-what-comes-next/
35. <a id="ref-35"></a>Model Context Protocol Blog (확인 2026-12-15, 최신 2026-11-24) — https://blog.modelcontextprotocol.io/
36. <a id="ref-36"></a>Anthropic, "claude-code v2.1.347" (2026-12-14 19:55 UTC) — https://github.com/anthropics/claude-code/releases/tag/v2.1.347
37. <a id="ref-37"></a>MLflow, "v3.12.2" (2026-12-14 09:51 UTC) — https://github.com/mlflow/mlflow/releases/tag/v3.12.2
38. <a id="ref-38"></a>OpenTelemetry, "opentelemetry-collector-releases v0.167.0" (2026-12-11, 이후 릴리스 없음) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.167.0
39. <a id="ref-39"></a>Prometheus, "v3.17.0" (2026-12-11, 이후 릴리스 없음) — https://github.com/prometheus/prometheus/releases/tag/v3.17.0
40. <a id="ref-40"></a>Digital Watch (dig.watch), "European commission closes data centre standards consultation" (2026-12-14) — https://dig.watch/updates/eu-closes-data-centre-standards-consultation
41. <a id="ref-41"></a>Climate Scorecard, "EU: Artificial Intelligence and Climate Change" (2026-12-13, EU 데이터센터 보고서 수치 인용) — https://www.climatescorecard.org/2026/12/eu-artificial-intelligence-and-climate-change/
42. <a id="ref-42"></a>NAVER D2, "실사 느낌 광고 영상 제작을 위한 harness MCP 기반 프롬프팅" (2026-12-14) — https://d2.naver.com/helloworld/3951194
43. <a id="ref-43"></a>카카오 기술블로그, "자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기" (2026-12-11) — https://tech.kakao.com/posts/853
44. <a id="ref-44"></a>LY Corporation Tech Blog, "동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다" (2026-12-11) — https://techblog.lycorp.co.jp/ko/line-ai-evangelists
45. <a id="ref-45"></a>우아한형제들 기술블로그, "멈추지 않는 도시를 만드는 기술, WOOWACON 2026" (2026-12-08) — https://techblog.woowahan.com/29098/
46. <a id="ref-46"></a>토스 테크 (확인 2026-12-15, 게시일 미확인) — https://toss.tech/
47. <a id="ref-47"></a>위시켓, "Vue.js/Java/Spring Boot 기반 대기업 복지몰 리뉴얼 풀스택 개발" (2026-12-14 등록, 마감 2026-12-28) — https://project.wishket.com/project/160132/
48. <a id="ref-48"></a>위시켓, "Java/Spring 기반 eHR(인사·조직/근태·복리후생) 운영(SM)" (2026-12-10 등록, 마감 2026-12-24) — https://project.wishket.com/project/160090/
49. <a id="ref-49"></a>위시켓, "Claude Code 기반 AI 하네스 플러그인 고도화 및 아키텍처 리뷰" (2026-12-11 등록) — https://project.wishket.com/project/160113/
50. <a id="ref-50"></a>위시켓, "Airflow/DBT 기반 홈쇼핑 DW 운영(SM)" (2026-12-11 등록) — https://project.wishket.com/project/160110/
51. <a id="ref-51"></a>위시켓, "SAP ERP PP/DS 모듈 운영(SM)" (2026-12-11 등록) — https://project.wishket.com/project/160104/
52. <a id="ref-52"></a>위시켓, "Java 주니어 백엔드 개발자 신규 구인" (2026-12-01 등록, 마감 2026-12-15) — https://project.wishket.com/project/159955/
