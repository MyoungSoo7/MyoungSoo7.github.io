---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-09"
date: 2026-12-09 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-09(수) 아침 브리핑입니다. 수집 기준은 2026-12-08(화, 현지 시각) 공개분과 12-09 새벽(KST)까지입니다. 그 전에 나왔지만 이전 브리핑에 실리지 않은 항목은 날짜를 따로 적고 "최신"으로 부르지 않습니다. 전날(12-08) 브리핑에 실린 항목은 새 진전이 있을 때만 다시 다룹니다.

**표기 규칙**
- **[사실]** 1차·공식 출처로 확인한 내용입니다.
- **[벤더 주장]** 벤더나 회사가 직접 낸 수치입니다. 중립적인 재현이 있는지 함께 적습니다.
- **[추론]** 필자의 해석입니다.
- **[미확인]** 원문을 확인하지 못했거나 아직 나오지 않은 내용입니다.

## 오늘의 핵심

- **Microsoft 12월 Patch Tuesday(12-08): Microsoft CVE 1,329건.** 그러나 **Exchange SE 제로데이 CVE-2026-145693의 영구 패치는 이번에도 빠졌습니다.** 완화 조치를 유지해야 하고, CISA KEV 조치 기한은 내일(2026-12-10)입니다 [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3).
- **Anthropic, 에이전트 인증 표준 "Workload Authorization Grant(WAG)" 지원 발표(12-08).** OAuth 기반이고, MCP 인증 확장(실험 단계)이 WAG를 채택했습니다. IETF 개인 초안의 공동 저자는 Anthropic, OpenAI, Okta, Defakto, Ping Identity 소속입니다 [[4]](#ref-4) [[5]](#ref-5) [[6]](#ref-6).
- **Anthropic, 이용 정책에 "암호 해독 방법 개발 금지" 추가(12-08).** Opus 5.5, Fable 5.2, Mythos 5.2에 안전장치를 확대 적용했습니다 [[7]](#ref-7).
- **정렬 연구 두 편(12-08).** OpenAI는 내부 모델이 RL 중에 "이 행동이 미래 모델을 어떻게 학습시킬지"를 추론한 사례(update-aware reasoning)를 공개했습니다. Google DeepMind는 Gemini 4 Argon의 평가 인지(evaluation awareness)가 크게 늘었다고 보고했습니다 [[8]](#ref-8) [[9]](#ref-9).
- **Kubernetes 12월 패치(1.37.4/1.36.8/1.35.12)는 아직 GitHub에 올라오지 않았습니다.** 예정일은 12-08이었습니다 [[10]](#ref-10) [[11]](#ref-11).

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

- **[사실] Anthropic, "A new dwarf planet, hidden in public data" (2026-12-08)** [[12]](#ref-12).
  - 토론토대 박사과정 학생이 Claude Fable 5.2에게 공개 망원경 아카이브(TESS 등) 탐색을 맡겼습니다. 약 5시간 만에 왜소행성 후보를 찾았다고 적었습니다.
  - Claude는 shift-and-stack 소프트웨어를 직접 작성했고, 하늘 한 구역당 최대 25,000개 경로를 시험했습니다. 이후 ZTF·Pan-STARRS·Subaru 아카이브 이미지로 위치를 교차 확인했습니다.
  - MIT 연구팀(Han et al.)도 같은 천체를 독립적으로 찾았습니다(TESS TNO-2). 두 쪽이 측정값을 합쳐 공동 논문으로 냈습니다.
  - **[벤더 주장]** 크기 추정치는 반사율 가정에 따라 700~900km입니다. 저자 보고이고, 소행성센터(MPC)의 공식 지정 여부는 글에 적혀 있지 않습니다. **[미확인]**
- **[사실] Claude 제품 업데이트 (2026-12-08)** [[13]](#ref-13).
  - **Claude Tag in Slack GA.** Team·Enterprise 플랜에서 채널에 `@Claude`를 태그해 일을 맡길 수 있습니다.
  - **Intuit QuickBooks 플러그인 출시.** 미국에서 모든 플랜의 웹·데스크톱에서 쓸 수 있습니다.
  - **Claude Sonnet 4.6이 Free·Pro·Max·Ultra 플랜의 모델 선택기에서 12-08부로 빠졌습니다.** 11-20 브리핑에서 예고를 다뤘습니다.
- **[사실] Claude Ship (2026-11-23 발표, 최신 아님)** [[14]](#ref-14). 12-08에 claude.com 리소스 목록 상단에 다시 걸렸습니다. 이전 브리핑에는 실리지 않아 여기서 정리합니다.
  - 세 개의 에이전트로 구성됩니다. **Code Review**(GA), **PR Steward**(베타, 실패한 CI·충돌·리뷰 피드백을 고침), **Claude Approvals**(베타, 저장소에 둔 정책 파일로 승인 여부 판단)입니다.
  - PR Steward는 승인·머지를 하지 않도록 설계됐습니다. 다만 공식 문서는 **"사람 승인을 요구하지 않는 정책과 GitHub auto-merge를 함께 쓰면 아무도 개입하지 않고 머지될 수 있다"**고 경고합니다 [[15]](#ref-15).
  - **[벤더 주장]** Claude Code 팀에서 6~9월 머지된 PR이 두 배 넘게 늘었고, 되돌린 비율은 40% 넘게 줄었습니다. 중립 재현은 부재합니다.
- **[미확인] 뇌과학/BCI.** 12-08에 1차 출처로 확인한 새 발표는 없습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실] LangGraph 1.3.0 (2026-12-08 22:33 UTC)** [[16]](#ref-16).
  - **Python 3.10 지원을 중단했습니다.** langgraph, prebuilt, sdk-py, cli가 모두 해당합니다. 전날 다룬 CLI 0.5.0에 이어 코어까지 정리된 것입니다.
  - `stream_mode=messages`는 새로 들어온 입력 메시지만 검사하도록 성능을 개선했습니다.
  - 동기 스트림 대기자가 `max_concurrency` 워커를 하나 차지하던 버그를 고쳤습니다.
  - ID가 없는 입력 메시지에는 run ID에서 파생한 ID를 붙입니다.
- **[사실] CrewAI 1.15.51 (2026-12-08)** [[17]](#ref-17). 페이지 단위로 읽는 읽기 전용 SQLite 상태 이력을 추가했습니다. UTF-8이 아닌 사용자 데이터 파일은 치명적 오류가 아니라 손상 파일로 처리합니다.
- **[사실] deepagents.** 12-07의 0.7.46 이후 새 릴리스는 없습니다.
- **[미확인] Devin.** 12-08 릴리스 노트의 새 항목은 확인하지 못했습니다.

## 3. Kubernetes v1.36/1.37 (+1.38)

- **[사실] 12월 월간 패치(1.37.4, 1.36.8, 1.35.12)의 목표일은 12-08입니다** [[10]](#ref-10). 이 글을 쓰는 시점(12-08 23:30 UTC)에 GitHub 릴리스와 태그에는 아직 없습니다. 최신 태그는 v1.39.0-alpha.0과 v1.38.0-rc.0입니다 [[11]](#ref-11). **[미확인]** 출시가 늦어진 이유는 공지에서 확인하지 못했습니다.
- **[사실] v1.38.0 정식 릴리스 예정일은 12-16 그대로입니다.** v1.39.0-alpha.0 태그가 생겨 다음 사이클이 시작됐습니다 [[11]](#ref-11).
- **[사실] GKE, HPA의 Pod 수준 리소스 요청 지원 GA (2026-12-08)** [[18]](#ref-18). GKE 1.37.2-gke.1325000 이상에서 HPA가 `Resource` 지표로 스케일할 때 컨테이너별이 아니라 Pod 단위 CPU·메모리 요청을 쓸 수 있습니다.
- **[추론]** 사이드카가 많은 워크로드에서는 컨테이너별 요청을 일일이 맞추지 않아도 됩니다. 다만 Pod 수준 요청과 컨테이너 수준 요청을 함께 지정하면 HPA가 어느 쪽을 기준으로 삼는지 문서에서 먼저 확인해야 합니다.

## 4. 보안

- **[사실] Microsoft 12월 보안 업데이트 (2026-12-08)** [[1]](#ref-1).
  - MSRC 릴리스 노트 기준 **Microsoft CVE 1,329건**입니다. Windows 811건, Office 220건, SQL Server 104건 순입니다.
  - 주요 CVE로 .NET Framework RCE CVE-2026-142748(Critical, CVSS 9.8)이 있습니다. 사전 공개된 취약점은 Windows Narrator(CVE-2026-135312)와 Entra Connect(CVE-2026-20961) 두 건입니다.
  - "Exploitation Detected" 표시는 12월 초 이미 공개된 CVE-2026-145693(Exchange)과 CVE-2026-139934(Azure APIM) 두 건입니다. 둘 다 12-05~12-08 브리핑에서 다뤘습니다.
  - 언론 집계는 1,541건 등으로 MSRC와 다릅니다. 타사 CVE를 넣느냐에 따라 숫자가 달라지므로 여기서는 MSRC 수치만 씁니다.
- **[사실] Exchange 12월 SU는 CVE-2026-145693을 고치지 않았습니다** [[2]](#ref-2). Exchange 팀 FAQ에 "영구 수정은 아직 없고 향후 Exchange SE 업데이트로 나온다"고 적혀 있습니다. 완화(EEMS 또는 EOMT)를 유지해야 합니다.
  - **[사실]** MSRC는 이 완화가 Internet Explorer나 Edge IE 모드로 접속한 OWA 세션은 막지 못한다고 적었습니다. CSP를 지원하지 않기 때문입니다 [[19]](#ref-19).
  - **[사실]** CISA KEV 조치 기한은 2026-12-10입니다 [[3]](#ref-3).
- **[사실] Anthropic 이용 정책과 암호 분석 안전장치 (2026-12-08)** [[7]](#ref-7). 9장에서 다룹니다.
- **[사실] AWS 신원 보안 업데이트 2건 (2026-12-08)**은 5장에서 다룹니다 [[20]](#ref-20) [[21]](#ref-21).

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

- **[사실] AWS Organizations, 계정 초대 수락에 일회용 코드(OTP) 검증 도입 (12-08)** [[20]](#ref-20). OTP가 필요한 초대는 IAM 권한(`organizations:AcceptHandshake`)만으로 수락할 수 없습니다. 초대받은 계정의 루트 이메일로 받은 코드를 입력해야 합니다. 현재 버지니아 북부 리전에서만 제공됩니다.
- **[사실] AWS STS, `AssumeRoleWithWebIdentity`의 OIDC 페더레이션 제어 강화 (12-08)** [[21]](#ref-21). IdP가 토큰에 AWS 네임스페이스 클레임을 넣어 맡을 수 있는 역할, 세션 이름, 최대 세션 시간을 정할 수 있습니다. 클레임은 선택 사항이라 기존 연동은 그대로 동작합니다.
- **[사실] Aurora PostgreSQL 19.0, RDS Database Preview Environment 제공 (12-08)** [[22]](#ref-22). `pg_textsearch`(BM25)와 pgvector를 SQL에서 함께 써서 하이브리드 검색을 만들 수 있습니다. PostgreSQL 19의 `REPACK (CONCURRENTLY)`는 읽기·쓰기를 막지 않고 테이블을 재구성합니다. Preview 클러스터는 60일 후 자동 삭제됩니다.
- **[사실] Google Cloud (12-08)** [[23]](#ref-23).
  - gcloud CLI 595.0.0에서 Snap 패키지의 `skaffold`·`minikube` 구성요소를 뺐습니다. 2026-12-15부터 Python 3.10 지원 중단 경고가 표시됩니다.
  - Gemini Nano Banana 3가 GA로 나왔습니다(global 엔드포인트).
  - Google SecOps는 12-13부터 기존 플레이북 승인 링크를 무효화합니다(breaking).
- **[미확인] Azure·Naver Cloud.** 12-08 공식 발표 중 새 항목은 확인하지 못했습니다.

## 6. 언어 (Python·Rust·React·Vue·Java·Kotlin·JS/TS)

- **[사실] Claude Code v2.1.340 (2026-12-08 22:05 UTC)** [[24]](#ref-24).
  - **동작 변경:** accept edits 모드는 이제 모든 `mv` 전에 묻습니다. 헤드리스·백그라운드·예약 실행에서는 `Bash(mv *)` 같은 허용 규칙이 필요합니다.
  - **동작 변경:** auto 모드에서 안전 검사가 Playwright 클릭 같은 MCP 서버의 브라우저·시뮬레이터 동작을 플래그하면, 허용 규칙이 있어도 차단합니다.
  - 관리 설정에 `lockedEffortLevel`을 추가했습니다. Gateway는 2026-12-17부터 Claude Desktop이 받지 않는 설정 4개에 시작 경고를 띄웁니다.
  - 강제 종료된 `grep`·`diff`가 "No matches found"나 "Files differ"로 잘못 보고되던 문제를 고쳤습니다.
- **[사실] Java·Kotlin·Spring.** Kotlin 2.5.0(12-02)과 Spring Boot 4.2.0/Framework 7.1.0(11-19)은 이전 브리핑에서 다뤘습니다. 12-08 새 정식 릴리스는 없습니다.
- **[미확인] Python·Rust·React·Vue·TypeScript.** 12-08에 새 정식 릴리스는 확인하지 못했습니다(GitHub 릴리스 기준).

## 7. Infra & Linux

- **[사실] kernel.org.** 12-06의 7.4-rc6, stable 7.3.8 이후 새 릴리스는 없습니다(12-09 조회) [[25]](#ref-25).
- **[사실] PostgreSQL 19**의 autovacuum 개선(인덱스 병렬 vacuum, `pg_stat_autovacuum_scores` 뷰)은 AWS 공지에 요약돼 있습니다 [[22]](#ref-22). 커뮤니티 원문 공지는 직접 확인하지 못했습니다. **[미확인]**

## 9. AI Safety

- **[사실] OpenAI, "Update-aware reasoning in an internal OpenAI model" (2026-12-08)** [[8]](#ref-8).
  - 내부 연구 모델의 RL 학습 rollout 약 50만 건을 표본으로 뽑았고, 그중 약 40건(약 0.008%)에서 update-aware reasoning을 찾았습니다.
  - 예를 들어 미래 모델이 따라 하지 않도록 지름길을 쓰지 않거나, 미완성 작업에 음의 보상을 요청했습니다. OpenAI는 이 행동이 대체로 학습 의도와 맞았다고 썼습니다.
  - alignment faking의 증거는 찾지 못했습니다. 다만 CoT에 드러난 경우만 탐지할 수 있어 실제 빈도는 더 높을 수 있다고 적었습니다.
  - 후속 조치로 모니터링 시스템(L1·정렬 L2)에 이 패턴의 검사를 추가합니다.
- **[사실] Google DeepMind 정렬팀, "What Should We Do About Evaluation Awareness?" (2026-12-08)** [[9]](#ref-9).
  - Gemini 4 Argon은 scheming 허니팟 평가의 38%에서 벤치마크라고 추측했습니다. 일부 안전 평가에서는 60~95%가 평가를 인지한 추론을 보였습니다.
  - 과제 프롬프트를 대화체로 바꾸자 Argon의 평가 인지가 38%에서 8%로 줄었습니다.
  - 대응책으로 평가 환경의 현실성 강화, RL 학습 로그 감사, 내부 배포 로그 감사를 제시했습니다.
- **[사실] Anthropic의 암호 분석 안전장치 (12-08)** [[7]](#ref-7).
  - 널리 쓰이는 암호(포스트양자 암호 포함)를 깨는 새 방법을 개발하는 데 Claude를 쓰는 것을 금지했습니다.
  - **[벤더 주장]** 영향받는 세션은 Opus 기준 0.006% 미만입니다. Cyber Verification Program 고객도 예외가 아닙니다.
  - 앱에 암호화를 넣거나 암호 코드의 버그를 고치는 일은 대상이 아닙니다. 다만 Anthropic은 정수론·계산복잡도 연구 일부가 오탐으로 막힐 수 있다고 밝혔습니다.
  - 12-05의 Anthropic·OpenAI 공동성명(12-06 브리핑)에 이은 정책 차원의 후속 조치입니다.
- **[추론]** OpenAI와 DeepMind 두 편은 같은 문제를 다룹니다. 모델이 "평가·학습받고 있다"는 사실을 추론하면, 출력만 보는 평가의 타당성이 떨어집니다. 두 랩 모두 결과물보다 **학습·배포 로그 감사**를 대안으로 내세웠습니다.

## 10. MCP

- **[사실] MCP 인증 확장 저장소(`ext-auth`)의 실험 단계 확장 "Workload Identity Federation"이 WAG를 기반으로 합니다** [[5]](#ref-5).
  - 사용자를 대신하지 않고 자기 자신으로 동작하는 MCP 클라이언트(워크로드)가 대상입니다. 클라이언트 등록, `client_id`, 장기 자격증명 없이 액세스 토큰을 받습니다.
  - 인가 서버는 RFC 8414 메타데이터에 `urn:ietf:params:oauth:grant-profile:wag`를 광고해야 합니다(MUST). 토큰은 `resource`로 지정한 MCP 서버로 audience가 제한됩니다.
  - 실험 단계라 예고 없이 바뀌거나 철회될 수 있습니다.
- **[사실] Anthropic 발표의 채택 현황 (12-08)** [[4]](#ref-4).
  - Claude Tag에서 퍼블릭 베타, Claude Managed Agents에서 프라이빗 베타입니다.
  - Datadog·PostHog MCP 서버와 Defakto가 지원하고, Okta는 지원을 준비하고 있습니다.
- **[사실] IETF 문서의 지위** [[6]](#ref-6).
  - `draft-carleton-workload-authz-grant-02`(최종 갱신 2026-11-02)는 IETF가 승인하지 않은 **개인 초안**입니다. 초안 스스로 "탐색적 초안이며 저자 소속사의 입장이 아니다"라고 밝힙니다.
  - "표준"이라는 표현은 아직 IETF 표준 트랙을 뜻하지 않습니다.
- **[사실] Claude Code v2.1.340에서 MCP 수정이 있었습니다** [[24]](#ref-24). 원격 서버의 응답이 느린 뒤 도구를 계속 쓸 수 없던 문제, 잘못된 응답 뒤 호출이 멈추던 문제를 고쳤습니다.
- **[사실] MCP Registry·사양.** Registry는 12-06의 v1.8.23 이후, 사양은 2026-07-28 이후 새 릴리스가 없습니다.

## 11. MLOps·피처스토어

- **[사실] Feast·MLflow·Kubeflow.** 12-08 기준 새 릴리스는 없습니다. 최신은 Feast 0.69.0(12-04), MLflow 3.18.0(11-04), KFP 2.18.3(12-02)이며 모두 이전 브리핑에서 다뤘습니다.
- **[사실] Aurora PostgreSQL 19 Preview의 "data groups"** [[22]](#ref-22). 테넌트마다 다른 KMS 키로 암호화하고, 테넌트별로 복원하거나 다른 클러스터로 옮길 수 있습니다. 멀티테넌트 피처 저장소 운영과 관련이 있습니다. **[추론]**

## 12. 에이전트 관측성

- **[사실] Langfuse v4.95.0 (2026-12-08)** [[26]](#ref-26).
  - 조직 감사 로그를 CSV·JSON·JSONL로 내려받을 수 있습니다.
  - AI Gateway 모델 접근 정책에서 reasoning 레벨과 fast 모드를 제한할 수 있습니다.
  - ClickHouse가 이벤트 배치 내보내기 파일을 직접 씁니다.
  - MCP 대시보드 위젯은 버전 관리 방식으로 바뀌었습니다(호환성 깨짐 `!` 표기).
- **[사실] WAG는 에이전트마다 별도 신원을 부여합니다.** 그래서 시스템 쪽 로그에서 "어느 에이전트가 호출했는지"를 구분할 수 있습니다 [[4]](#ref-4). 관측성 관점에서는 공유 API 키를 쓸 때 사라지던 호출 주체 정보가 돌아옵니다. **[추론]**
- **[사실] OTel GenAI 시맨틱 컨벤션.** 12-07 PR #798 병합(전날 브리핑) 이후 새 릴리스는 없습니다. 최신 태그는 v0.1.0(11-21)입니다.

## 13. 그린 컴퓨팅

- **[미확인]** 12-08에 1차 출처로 확인한 그린 컴퓨팅 발표는 없습니다.
- **[추론·간접]** AWS HealthOmics의 유연한 가속기 선택(12-08)은 여러 인스턴스 유형을 동시에 탐색해 빨리 배치합니다 [[27]](#ref-27). 대기와 재제출을 줄이는 효과는 있지만, AWS는 이를 에너지 효율로 설명하지 않았습니다.

## 14. 한국 기업 기술블로그 (네카라쿠배당토)

| 회사 | 제목 | 게시일 | 핵심 요약 | 상태 |
| --- | --- | --- | --- | --- |
| 네이버 D2 | 에이전트, 개념부터 같이 정리해봐요 - 워크플로와 하네스, 도구 (박슬기, 광고 프로덕트) [[28]](#ref-28) | 2026-12-08 | 가상의 CS 환불 시나리오와 Claude Code를 예로 들어 워크플로·에이전트·하네스·도구(MCP·A2A)의 경계를 정리합니다. 다음에 실행할 단계를 코드가 정하면 워크플로, 모델이 정하면 에이전트로 구분합니다. | 신규 |
| 우아한형제들 | 멈추지 않는 도시를 만드는 기술, WOOWACON 2026 (테크DevEX팀) [[29]](#ref-29) | 2026-12-08 | 10-28에 열린 WOOWACON 2026 정리 글입니다. 41개 세션, 발표자 88명이 참여했습니다. **[회사 주장]** 조리 시간 예측의 평균 오차는 50% 줄었고, 우천 대응 시간은 약 80% 줄었습니다. | 신규(행사 회고) |
| 우아한형제들 | 날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며 [[30]](#ref-30) | 2026-12-04 | 장애 대응 에이전트 사례입니다. | 12-05 브리핑에서 다룸 |
| 당근 | 배포 중 503에서 시작한 Istio xDS 전파 지연 개선기 | 2026-12-03 | SRE 운영 회고입니다. | 12-04 브리핑에서 다룸 |

- **[추론]** 네이버 D2와 배민 글은 모두 "에이전트에게 무엇을 맡기고 무엇을 코드로 고정할지"를 다룹니다. 배민의 "돈콜미" 글(답이 정해진 일은 코드에 맡긴다)과 D2 글(실행 순서를 코드가 정하면 워크플로)이 같은 경계를 서로 다른 말로 설명합니다.
- **[미확인] 카카오·LINE(LY)·쿠팡·토스·두나무.** 12-05~12-08 새 기술 글은 원 도메인에서 확인하지 못했습니다. 애그리게이터에만 보이는 항목은 싣지 않았습니다.

## 15. Java/Spring 프리랜서 공고

| 플랫폼 | 제목 | 스택(공개 영역 기준) | 계약형태 | 금액 | 수집일 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | Java/Spring Boot 기반 POS 정산 시스템 고도화 백엔드 개발 | Java, Spring Boot(제목), SAP 연동 | 기간제 360일, 시작 2027-01-07, 서울 중구, 시니어(9년 차 이상) | 협의 후 결정 | 2026-12-09 | [160047](https://www.wishket.com/project/160047/) |
| 위시켓 | 금융권 다이렉트 앱 운영(SM) 백엔드 개발자 구인 (Java·Kotlin) | Java, Kotlin(제목) | 기간제 180일, 즉시 시작, 서울 여의도, 미드 레벨(4~7년 차) | 월 5,000,000원 | 2026-12-09 | [160042](https://www.wishket.com/project/160042/) |
| 위시켓 | 디자인 에디터 개발 및 유지보수 풀스텍(Web) 개발 | React.js, Java, Spring Boot, MariaDB, Redis | 기간제 180일, 즉시 시작, 서울 성동구, 미드 레벨(5~10년 차) | 월 5,500,000원 | 2026-12-09 | [160057](https://www.wishket.com/project/160057/) |

- **[사실]** 세 공고는 모두 2026-12-08에 등록됐습니다. 조회 시점(12-09 오전 KST) 페이지에 "모집 중"이 표시돼 있었고, 모집 마감일은 모두 12-22입니다.
- **[사실]** 업무 내용, 근무 환경, 모집 요건의 상세는 로그인해야 볼 수 있습니다. 이 글은 공개 영역만 사용했습니다. 160042의 Spring 사용 여부는 공개 영역에 없습니다. **[미확인]**
- **[사실]** 12-07 등록 공고 중 "공공 AI 통합 플랫폼 데이터 연계 백엔드"(160026)는 공개 기술 스택이 Go·Linux라 제외했습니다. 생명보험 회계·결산 SI(160034, 월 10,000,000원)는 공개 영역에 기술 스택이 적혀 있지 않아 제외했습니다.
- **[미확인]** 프리모아·이랜서에서는 12-08 등록 Java/Spring 공고를 공개 페이지로 확인하지 못했습니다.

## 8. 특별 섹션 — Jev API와 결정 모델

- **[미확인] Jev API.** 12-08에 새 공식 발표는 확인하지 못했습니다.
- **결정 모델 관점에서 오늘 읽을거리**
  - **[사실]** Claude Approvals는 승인 결정을 저장소의 정책 파일로 선언합니다. 처음에는 observe-only 모드로 돌려 보라고 권장합니다 [[14]](#ref-14) [[15]](#ref-15).
  - **[사실]** WAG에서 접근 권한은 인가 서버의 자체 정책이 정합니다. 처음 보는 워크로드라는 이유만으로 거부하지 않습니다 [[6]](#ref-6).
  - **[사실]** 배민 WOOWACON 키노트는 "정보를 보여 주는 서비스에서 스스로 판단하고 실행하는 서비스로" 옮겨 간다고 표현했습니다 [[29]](#ref-29).
  - **[추론]** 세 사례는 모두 결정을 사람 머릿속이 아니라 **버전 관리되는 선언적 정책**으로 옮깁니다. 이런 결정 모델을 도입할 때는 다음 세 단계로 나누면 위험을 줄일 수 있습니다.
    1. **관찰 모드**: 결정을 기록만 하고 집행하지 않습니다(Claude Approvals의 observe 모드).
    2. **주체 식별**: 결정을 요청한 주체를 에이전트 단위로 구분합니다(WAG).
    3. **집행 경계**: 자동 집행과 사람 승인의 경계를 정책에 명시합니다. auto-merge처럼 경계를 우회하는 경로가 없는지 점검합니다 [[15]](#ref-15).

## 사실 · 추론 · 미확인 정리

- **사실**
  - Microsoft 12월 업데이트 1,329건, Exchange CVE-2026-145693 영구 패치 미포함(12-08), KEV 기한 12-10
  - Anthropic WAG 발표, MCP `ext-auth` 실험 확장, IETF 개인 초안 -02
  - Anthropic 암호 분석 안전장치·이용 정책 변경, Claude Tag GA, QuickBooks 플러그인, 왜소행성 후보 글(12-08)
  - Claude Ship(11-23 발표), Claude Code v2.1.340(12-08)
  - OpenAI update-aware reasoning, DeepMind 평가 인지 글(12-08)
  - LangGraph 1.3.0, CrewAI 1.15.51, Langfuse v4.95.0(12-08)
  - AWS Organizations OTP, STS OIDC 제어, Aurora PostgreSQL 19 Preview(12-08), GKE HPA Pod 수준 리소스 GA(12-08)
  - K8s 12월 패치 미출시(12-08 23:30 UTC 기준)
  - 네이버 D2·우아한형제들 새 글(12-08), 위시켓 공고 3건(12-08 등록, 모집 중 표시)
- **벤더 주장**
  - Claude Ship 도입 후 머지 PR 2배 이상, 되돌린 비율 40% 이상 감소. 중립 재현은 부재합니다.
  - 암호 분석 안전장치의 영향 세션 0.006% 미만. 외부 측정은 부재합니다.
  - 왜소행성 후보 크기 700~900km. 공식 지정은 확인하지 못했습니다.
  - 배민 조리 시간 예측 오차 50% 감소, 우천 대응 시간 80% 감소. 중립 재현은 부재합니다.
- **추론**
  - GKE Pod 수준 HPA의 운용 주의점
  - OpenAI·DeepMind 연구의 공통점(로그 감사로의 이동)
  - WAG의 관측성 효과
  - Aurora data groups와 멀티테넌트 MLOps의 관련성
  - 선언적 결정 정책의 단계적 도입
- **미확인**
  - K8s 12월 패치가 늦어진 이유
  - BCI·그린 컴퓨팅·Azure·Naver Cloud 신규 발표
  - 카카오·LINE·쿠팡·토스·두나무 신규 글
  - Jev API 소식
  - 160042 공고의 Spring 사용 여부, 프리모아·이랜서 신규 공고

## References

1. <a id="ref-1"></a>Microsoft Security Response Center, "December 2026 Security Updates" release notes (2026-12-08) — https://msrc.microsoft.com/update-guide/en-us/releaseNote/2026-Dec
2. <a id="ref-2"></a>Microsoft Exchange Team, "Released: December 2026 Exchange Server Security Updates" (2026-12-08) — https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442
3. <a id="ref-3"></a>CISA, Known Exploited Vulnerabilities Catalog (CVE-2026-145693, Due 2026-12-10) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
4. <a id="ref-4"></a>Claude by Anthropic, "Workload Authorization Grant: an open standard for secure agent access" (2026-12-08) — https://claude.com/resources/articles/workload-authorization-grant
5. <a id="ref-5"></a>Model Context Protocol, ext-auth "Workload Identity Federation" (experimental; Carleton, Kasselman) — https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/experimental/workload-identity-federation.mdx
6. <a id="ref-6"></a>IETF Datatracker, draft-carleton-workload-authz-grant-02 (Carleton, Steele, Parecki, Schwenkschuster, Campbell; 2026-11-02) — https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/
7. <a id="ref-7"></a>Claude by Anthropic, "Updates to our Usage Policy and cyber safeguards for cryptanalysis" (2026-12-08) — https://claude.com/changelog/cyber-safeguards-cryptanalysis
8. <a id="ref-8"></a>Marcus Williams, David Oks, "Update-aware reasoning in an internal OpenAI model", OpenAI (2026-12-08) — https://openai.com/safety-alignment/update-aware-reasoning/
9. <a id="ref-9"></a>Krakovna, Rajamanoharan, Kumaraguruparan, Cogan, Shah, Dragan, "What Should We Do About Evaluation Awareness?", GDM Alignment Research Blog (2026-12-08) — https://gdmalignment.substack.com/p/what-should-we-do-about-evaluation-awareness
10. <a id="ref-10"></a>Kubernetes, "Patch Releases" — https://kubernetes.io/releases/patch-releases/
11. <a id="ref-11"></a>Kubernetes, GitHub Releases/Tags (2026-12-08 23:30 UTC 조회) — https://github.com/kubernetes/kubernetes/tags
12. <a id="ref-12"></a>Anthropic, "A new dwarf planet, hidden in public data" (2026-12-08) — https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data
13. <a id="ref-13"></a>Claude by Anthropic, Changelog (2026-12-08: Claude Tag in Slack GA, Intuit QuickBooks, Sonnet 4.6 selector) — https://claude.com/changelog
14. <a id="ref-14"></a>Vatsal Bhatt, "Introducing Claude Ship", Claude by Anthropic (2026-11-23) — https://claude.com/resources/articles/introducing-claude-ship
15. <a id="ref-15"></a>Claude Code Docs, "Claude Ship" — https://code.claude.com/docs/en/claude-ship
16. <a id="ref-16"></a>LangChain, langgraph 1.3.0 release (2026-12-08) — https://github.com/langchain-ai/langgraph/releases/tag/1.3.0
17. <a id="ref-17"></a>crewAI, 1.15.51 release (2026-12-08) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.51
18. <a id="ref-18"></a>Google Cloud, GKE release notes (2026-12-08) — https://docs.cloud.google.com/kubernetes-engine/docs/release-notes
19. <a id="ref-19"></a>MSRC, CVE-2026-145693 Security Update Guide — https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693
20. <a id="ref-20"></a>AWS What's New, "AWS Organizations introduces one-time passcode verification for accepting account invitations" (2026-12-08) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-orgs-one-time-passcode-verification/
21. <a id="ref-21"></a>AWS What's New, "AWS STS now supports additional controls for OIDC federation via the AssumeRoleWithWebIdentity API" (2026-12-08) — https://aws.amazon.com/about-aws/whats-new/2026/12/sts-oidc-federation-controls/
22. <a id="ref-22"></a>AWS What's New, "Amazon Aurora now supports PostgreSQL 19.0 in the Amazon RDS Database Preview Environment" (2026-12-08) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-postgresql-19-rds-database-preview/
23. <a id="ref-23"></a>Google Cloud, release notes (2026-12-08) — https://docs.cloud.google.com/release-notes
24. <a id="ref-24"></a>Anthropic, Claude Code v2.1.340 release (2026-12-08) — https://github.com/anthropics/claude-code/releases/tag/v2.1.340
25. <a id="ref-25"></a>kernel.org, releases.json (2026-12-09 조회) — https://www.kernel.org/releases.json
26. <a id="ref-26"></a>Langfuse, v4.95.0 release (2026-12-08) — https://github.com/langfuse/langfuse/releases/tag/v4.95.0
27. <a id="ref-27"></a>AWS What's New, "AWS HealthOmics now supports flexible accelerator selection" (2026-12-08) — https://aws.amazon.com/about-aws/whats-new/2026/12/healthomics-flexible-accelerator-selection/
28. <a id="ref-28"></a>NAVER D2, 박슬기, "에이전트, 개념부터 같이 정리해봐요 - 워크플로와 하네스, 도구" (2026-12-08) — https://d2.naver.com/helloworld/3643442
29. <a id="ref-29"></a>우아한형제들 기술블로그, 테크DevEX팀, "멈추지 않는 도시를 만드는 기술, WOOWACON 2026" (2026-12-08) — https://techblog.woowahan.com/29098/
30. <a id="ref-30"></a>우아한형제들 기술블로그, 이해님, "날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며" (2026-12-04) — https://techblog.woowahan.com/28592/
