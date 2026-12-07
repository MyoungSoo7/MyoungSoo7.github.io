---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-08"
date: 2026-12-08 08:30:01 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-08(화) 아침 브리핑입니다. 수집 기준은 2026-12-07(월, 현지 시각) 공개분과 12-08 새벽(KST)까지입니다. 12-04~12-06에 나왔지만 전날까지 실리지 않은 항목은 날짜를 따로 적고 "최신"으로 부르지 않습니다. 전날(12-07) 브리핑에 실린 항목은 새 진전이 있을 때만 다시 다룹니다.

**표기 규칙**
- **[사실]** 1차·공식 출처로 확인한 내용입니다.
- **[벤더 주장]** 벤더나 회사가 직접 낸 수치입니다. 중립적인 재현이 있는지 함께 적습니다.
- **[추론]** 필자의 해석입니다.
- **[미확인]** 원문을 확인하지 못했거나 아직 나오지 않은 내용입니다.

## 오늘의 핵심

- **Exchange Server SE의 OWA 제로데이 CVE-2026-145693, 실제 악용 중.** 12-06에 Microsoft가 공개했고, 12-07에 CISA가 KEV에 올렸습니다. 연방기관 조치 기한은 12-10입니다. 아직 영구 패치는 없고 완화 조치만 있습니다 [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3).
- **Anthropic, 사회과학자 대상 Claude Code 무작위 대조 실험(RCT) 결과(12-07).** 사용과 유료 전환은 늘었습니다. 하지만 6개월 동안 논문 제출 수와 품질 점수는 대조군과 차이가 없었습니다 [[4]](#ref-4).
- **Claude Code v2.1.339(12-07).** auto 모드의 내장 안전 검사가 종료된다는 경고가 추가됐습니다. 모든 플랫폼 바이너리가 AOT 컴파일로 바뀌었습니다 [[6]](#ref-6).
- **Kubernetes 1.37.4/1.36.8/1.35.12 패치는 오늘(12-08, 미국 시각) 예정입니다.** 이 글을 쓰는 시점에는 아직 나오지 않았습니다 [[9]](#ref-9).
- **OTel GenAI 시맨틱 컨벤션 PR #798 병합(12-07).** 전날 브리핑에서 "미병합"으로 적었던 PR입니다 [[20]](#ref-20).

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

- **[사실] Anthropic, "Can coding agents accelerate social science?" (2026-12-07)** [[4]](#ref-4).
  - 저자는 Thomas Lyttelton, Maxim Massenkoff, Nathan Wilmers입니다. MIT 연구 프로젝트로 시작해 Anthropic이 계정과 토큰을 제공했습니다. 결과 지표와 모델 사양은 사전 등록했습니다.
  - 설계: 자격을 갖춘 응답자는 1,208명이었습니다. 이미 코딩 에이전트를 쓰던 248명은 무작위 배정에서 빼고 추적만 했습니다. 나머지 960명 중 400명에게 Claude Max 2개월(Claude Code 포함)을 주고, 560명은 대조군으로 두었습니다.
  - 결과(저자 보고):
    - 실험 영향을 받지 않은 집단의 정기 사용률은 2026년 3월 20%에서 10월 40%로 올랐습니다.
    - 처치군은 AI를 데이터 정제(34% 대 25%), 분석(42% 대 35%), 강건성 점검(39% 대 28%)에 더 많이 썼습니다.
    - 무료 기간이 끝난 뒤 처치군의 31%가 Claude Max를 유료로 결제했습니다. 대조군은 14%였습니다.
    - 처치군은 실증 연구 프로젝트를 14% 더 많이 시작했습니다. 그러나 6개월 뒤 제출·공개한 논문 수는 늘지 않았고, 자동 LLM 채점기의 품질 점수도 대조군과 비슷했습니다.
  - **[사실]** 저자들은 이 무효 결과(null result)의 이유를 이렇게 봅니다. 참가자들이 코딩 에이전트를 좁은 범위의 작업에만 썼고, 연구의 병목은 코딩보다 데이터 확보와 글쓰기였다는 것입니다.
  - **[추론]** 자기 제품을 다룬 연구에서 "생산성 효과 없음"을 그대로 발표한 점이 눈에 띕니다. 다만 표본이 미국·캐나다 연구자이고, 모집할 때 Claude 계정 제공을 알렸습니다. 그래서 사용률 수치가 전체 모집단보다 높을 수 있다고 저자들도 적었습니다. 중립 재현은 아직 없습니다.
- **[사실] Claude 블로그, "How Anthropic's engineers turn ideas into AI agents" (2026-12-07)** [[5]](#ref-5). Anthropic의 FDE(현장 배치 엔지니어)가 기업 고객과 에이전트 하나를 사용 사례 접수, 설계, 평가(evals), 승인을 거쳐 프로덕션에 올리는 절차를 정리한 글입니다.
- **[사실] 카카오, KAIST 공동 논문 NeurIPS 2026 채택(보도자료 12-07)** [[23]](#ref-23). 논문 제목은 "Mixture-Trained Merging for Unified Multi-Objective Models"입니다. 수학·코딩·지시 이행 능력을 한 모델에 균형 있게 통합하는 연구이고, 12-08 포스터 세션에서 발표합니다.
- **[미확인] 뇌과학/BCI.** 12-07에 1차 출처로 확인한 새 발표는 없습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실] deepagents 0.7.46 (2026-12-07 00:37 UTC)** [[7]](#ref-7).
  - 서브에이전트에서 메인 스택 미들웨어를 제외하는 처리를 고쳤습니다. 공유 미들웨어 제외 목록은 한 번만 검증합니다.
  - 중복된 `read_file` 페이지네이션 안내를 지웠습니다.
  - 최소 의존성이 올라갔습니다: `langchain-anthropic>=1.9.0`, `langchain-core>=1.9.1`.
- **[사실] deepagents-code 0.2.17·0.2.18 (12-07)** [[7]](#ref-7).
  - 0.2.17: 시작할 때 MCP 서버 탐색을 기다리지 않고, 서버마다 한 번만 탐색합니다. 프로젝트 `.env`가 LangSmith 프로파일 파일을 고르지 못하게 막았습니다.
  - 0.2.18: 모델 제공사가 응답을 거부하면 빈 응답으로 턴을 끝내지 않고 거부 내용을 보여 줍니다.
- **[사실] LangGraph CLI 0.5.0 (12-07)** [[8]](#ref-8). **Python 3.10 지원을 중단했습니다.** 로컬 Python 패키지에서 나던 Hadolint 경고도 피하도록 고쳤습니다.
  - **[추론]** CI 이미지가 3.10이면 `langgraph-cli`를 0.4.x로 고정하거나 런타임을 올려야 합니다. Feast도 11월 0.68.0에서 3.10을 뗐습니다 [[27]](#ref-27). Python 3.10 지원 종료(2026-10)에 맞춘 정리 흐름으로 보입니다.
- **[미확인] CrewAI·Devin.** 12-07 기준 CrewAI 새 릴리스는 없습니다(최신은 12-04의 1.15.50). Devin 릴리스 노트에 12-05 이후 새 항목은 확인하지 못했습니다.

## 3. Kubernetes v1.36/1.37 (+1.38)

- **[사실] 12월 월간 패치 목표일은 12-08입니다.** 1.37.4, 1.36.8, 1.35.12가 예정돼 있습니다 [[9]](#ref-9). GitHub 릴리스 목록에는 아직 1.37.3/1.36.7(11-25)이 최신입니다 [[10]](#ref-10).
  - **[사실]** 1.35는 2026-12-28에 유지보수 모드로 들어가고, EOL은 2027-02-28입니다 [[9]](#ref-9).
  - **[추론]** 1.35 클러스터는 이번 1.35.12를 받으면서 1.36 이상으로 올라갈 계획도 함께 세워 둘 시점입니다.
- **[사실] v1.38.0-rc.0 (2026-12-04, 최신 아님)** [[11]](#ref-11). Go 1.27.4로 빌드됐습니다. 정식 릴리스 예정일은 12-16 그대로입니다. 이전 브리핑에는 실리지 않았습니다.
- **[사실] GKE 노드 리소스 예약 기본값 개선 (GCP 릴리스 노트 12-02~12-04, 최신 아님)** [[14]](#ref-14).
  - 1.36.6-gke.1146000 이상, 1.37.2-gke.1325000 이상 노드는 Pod 밀도를 고려해 예약량을 계산합니다.
  - **[벤더 주장]** 워크로드에 쓸 수 있는 메모리가 10~15% 늘어납니다. 중립 재현은 부재합니다.

## 4. 보안

- **[사실] Microsoft Exchange Server SE, CVE-2026-145693 (OWA XSS/스푸핑), 실제 악용** [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3).
  - Microsoft Exchange 팀이 12-06에 공개했고 12-07에 갱신했습니다. 조작된 메일을 OWA에서 열고 특정 상호작용 조건이 맞으면, 사용자 브라우저 컨텍스트에서 임의의 JavaScript가 실행됩니다. Microsoft는 "악용이 탐지됐다"고 적었습니다.
  - 영향 범위: Exchange Server SE의 모든 업데이트 수준입니다. Exchange Online은 영향이 없습니다. 2016·2019는 지원이 끝나 "영구 취약"으로 보라고 했습니다.
  - 완화: 5월의 CVE-2026-42897 완화와 **완전히 같은** 조치를 다시 켭니다. 그 완화를 유지해 온 서버는 이미 보호됩니다.
    - 방법 1: Exchange Emergency Mitigation(EM) 서비스가 자동으로 적용합니다. 단, 2026년 6월 이후 빌드여야 합니다.
    - 방법 2: 오프라인·폐쇄망은 EOMT 스크립트(`.\EOMT.ps1 -CVE "CVE-2026-145693"`)를 씁니다.
  - 알려진 부작용: OWA 달력 인쇄가 안 됩니다. 인라인 이미지가 깨질 수 있습니다. `OWACalendar.Proxy` 헬스셋이 unhealthy로 바뀔 수 있습니다. 게시된 달력이 500을 낼 수 있습니다.
  - IE 또는 Edge IE 모드로 OWA에 접속하면 완화가 듣지 않습니다. CSP를 지원하지 않기 때문입니다.
  - CISA는 12-07에 KEV에 올렸습니다. 연방기관 기한은 12-10이고, BOD 26-04에 따른 포렌식 분류(triage)도 요구합니다 [[2]](#ref-2). 캐나다 CCCS도 같은 날 AV26-1236을 냈습니다 [[3]](#ref-3).
  - **[추론]** 영구 패치가 없으니, 모니터링 경보를 끄기보다 "완화 적용 확인 → 헬스셋 경보 예외 처리" 순서로 가는 편이 안전합니다. Exchange Health Checker 보고서의 EEMS 섹션으로 적용 여부를 확인할 수 있습니다 [[1]](#ref-1).
- **[사실] Google SecOps 릴리스 노트 (12-07)** [[13]](#ref-13).
  - Azure Event Hub 피드가 Microsoft Entra ID(서비스 주체) 인증을 지원합니다(GA).
  - 강화된 Cases 화면에서 수동 추가 엔티티(URL·CVE 등)를 형식 검증하고 정규화합니다(퍼블릭 프리뷰, 12-07~12-10 단계적 배포).
- **[사실] Azure API Management CVE-2026-139934의 KEV 기한(12-07)이 지났습니다.** 이 취약점은 12-05 브리핑에서 다뤘습니다. 새 진전은 없습니다.

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

- **[사실] AWS, 새 Amazon Bedrock 콘솔 (12-07)** [[15]](#ref-15).
  - `bedrock-runtime` 엔드포인트에 맞춰 다시 만들었습니다. 모델 카탈로그, Workbench 비교, API 연결, 사용량 대시보드를 한 흐름으로 묶었습니다.
  - Anthropic·OpenAI 호환 API와 Converse/InvokeModel API로 연결할 수 있습니다. 모든 상용 리전에 제공됩니다.
- **[사실] AWS, Bedrock Web Search를 `bedrock-runtime`의 OpenAI GPT 모델에도 제공 (12-07)** [[16]](#ref-16). 서버 측 내장 도구로 AWS 안에서 검색합니다. US·Global 교차 리전 추론 프로파일로 GA입니다.
- **[사실] Google Cloud 블로그, "How to build CI/CD pipelines for BigQuery data agents" (12-07)** [[17]](#ref-17).
  - 노코드 BigQuery 데이터 에이전트 설정을 JSON으로 Git에 넣고, Cloud Build로 DEV→STG→PRD로 승격한 뒤 Agent Registry에 A2A 카드로 등록하는 청사진입니다.
  - 실무 함정: Conversational Analytics A2A 엔드포인트는 `preferredTransport`를 `"HTTP_JSON"`으로 돌려줍니다. A2A SDK와 ADK는 `"HTTP+JSON"`을 기대하므로 등록 전에 값을 바꿔야 합니다.
- **[미확인] Azure·Naver Cloud.** 12-07 공식 발표 중 새 항목은 확인하지 못했습니다.

## 6. 언어 (Python·Rust·React·Vue·Java·Kotlin·JS/TS)

- **[사실] Astral ty 1.3.0 (12-07)** [[18]](#ref-18).
  - **호환성 깨짐:** Django 모델 추론이 `django-stubs`를 씁니다. 환경에 `django-types`가 있다면 `django-stubs` 6.1.3 이상으로 바꿔야 합니다.
  - 미완성 코드 검사 중 충돌, pytest 픽스처 정의 이동(`environment.root`가 프로젝트 루트를 뺄 때), union 바운드 타입 변수의 거짓 `no-matching-overload`를 고쳤습니다.
- **[사실] Claude Code v2.1.339 (12-07)** [[6]](#ref-6).
  - Bedrock·Vertex·Foundry의 `/model`에 Haiku 5.5가 추가됐습니다.
  - 대화가 처음과 다른 계정·조직으로 이어지려 하면 터미널에서 먼저 묻습니다.
  - **auto 모드의 내장 안전 검사가 종료된다는 경고**가 추가됐습니다. 대상은 Anthropic에 직접 또는 게이트웨이로 연결하면서 서버 측 대체 검사를 받지 않는 세션입니다. 도구 입력을 수정하는 훅이 어떻게 달라지는지에 대한 경고도 함께 나옵니다.
  - 모든 플랫폼 바이너리를 AOT(사전) 컴파일로 바꿨습니다. Linux/macOS에서는 스택 한도가 최소 540KB여야 합니다. Linux에서는 `vm.overcommit_memory=2`나 낮은 `ulimit -d`에서 시작하지 못할 수 있습니다.
  - Remote Control은 기본으로 켜기 전에 터미널에서 묻습니다. `disableRemoteControl`의 해석 방식도 바뀌었습니다.
  - CRLF와 LF가 섞인 파일에서 Edit가 모든 줄 끝을 바꾸던 문제, 작업이 막 저장된 worktree가 지워지던 문제를 고쳤습니다.
  - **[추론]** 무인·헤드리스로 돌리는 환경이라면 두 가지를 먼저 점검해야 합니다. 리소스 한도(overcommit·ulimit)와, 도구 입력을 바꾸는 PreToolUse 훅입니다.
- **[사실] TypeScript 7.1 RC (2026-12-04, 최신 아님)** [[19]](#ref-19). 이전 브리핑에는 실리지 않았습니다. 정식 릴리스 일정은 확인하지 못했습니다.
- **[미확인] Java·Kotlin·React·Vue·Rust.** 12-07에 새 정식 릴리스는 확인하지 못했습니다.

## 7. Infra & Linux

- **[사실] Linux 7.4-rc6 (2026-12-06)** [[12]](#ref-12). 메인라인 릴리스 후보입니다. 전날 브리핑은 같은 날 나온 stable 5종만 다뤘습니다.
- **[사실] stable 7.3.8 등 5종(12-06)**은 전날 다뤘습니다. kernel.org 기준 그 뒤 새 stable은 없습니다 [[12]](#ref-12).

## 9. AI Safety

- **[사실] Claude Code의 auto 모드 안전 검사 전환**은 6장에 정리했습니다 [[6]](#ref-6). 클라이언트 내장 검사에서 서버 측 검사로 옮겨 가는 과정으로 읽힙니다. 다만 릴리스 노트에 전환 일정은 적혀 있지 않습니다. **[미확인]**
- **[사실] Anthropic의 사회과학 RCT**는 1장에 정리했습니다 [[4]](#ref-4). 결과 지표를 사전 등록해 "효과 없음"까지 보고한 사례입니다.
- **[미확인]** 12-07에 주요 랩의 새 정렬 연구 발표는 확인하지 못했습니다. OpenAI의 정렬 측정 글(12-03)과 Anthropic·OpenAI의 암호학 공동성명(12-05)은 이전 브리핑에서 다뤘습니다.

## 10. MCP

- **[사실] deepagents-code 0.2.17이 MCP 서버 탐색을 시작 경로에서 뺐습니다(12-07)** [[7]](#ref-7). 서버마다 한 번만 탐색합니다.
- **[사실] Claude Code v2.1.339는 MCP 프롬프트 명령이 따옴표 인자를 쪼개던 문제와, 실패한 MCP 도구 결과의 이미지를 Claude가 보지 못하던 문제를 고쳤습니다** [[6]](#ref-6).
- **[사실] MCP Registry.** 12-06의 v1.8.23 이후 새 릴리스는 없습니다. 사양 저장소의 최신 버전은 2026-07-28 그대로입니다.

## 11. MLOps·피처스토어

- **[사실] Feast 0.69.0 (2026-12-04, 최신 아님)** [[21]](#ref-21). 이전 브리핑에는 실리지 않았습니다.
  - feature view의 TTL을 넘긴 값은 온라인 조회에서 `OUTSIDE_MAX_AGE` 상태로 돌려줍니다.
  - ClickHouse 시점(point-in-time) 조인에서 `ON TRUE`와 다중 `USING` 조인을 피합니다.
  - emSign G3 루트 불신에 맞춰 `certifi`를 2026.10.23으로 올렸습니다.
  - Go 피처 서버 이미지에 Debian 보안 업데이트를 적용했습니다.
  - **[추론]** TTL 상태 처리가 바뀌었으므로, 온라인 조회 결과의 상태 값을 검사하는 서빙 코드는 업그레이드 전에 확인해야 합니다.
- **[사실] MLflow·Kubeflow.** MLflow 최신은 3.18.0(11-04), Kubeflow Pipelines 최신은 2.18.3(12-02)입니다. 12-07 새 릴리스는 없습니다.

## 12. 에이전트 관측성

- **[사실] OTel GenAI 시맨틱 컨벤션 PR #798 병합 (2026-12-07 04:40 UTC)** [[20]](#ref-20).
  - 레퍼런스 캡처에서 라이브러리 자체(native) 텔레메트리를 끄고 직접 기록하도록 요구하는 PR입니다. 전날 브리핑에서 "미병합"으로 적었습니다.
  - 문서 재구성 PR #797은 아직 열려 있습니다 [[22]](#ref-22).
  - 후속 PR #799~#802(OpenAI Agents, Google ADK, ADK A2A, Agent Framework 레퍼런스에서 native 텔레메트리 끄기)도 아직 열려 있습니다.
  - **[추론]** 레퍼런스 캡처가 "라이브러리가 알아서 내는 스팬"이 아니라 "컨벤션대로 직접 만든 스팬"이 되면, 컨벤션 검증 기준선이 깨끗해집니다. 계측 라이브러리를 직접 만든다면 후속 PR에서 각 프레임워크의 native 텔레메트리를 끄는 방법을 참고할 만합니다.

## 13. 그린 컴퓨팅

- **[추론·간접]** GKE의 노드 예약 기본값 개선(3장)은 같은 노드에서 쓸 수 있는 메모리를 늘립니다. 결과적으로 노드 수를 줄일 여지가 생깁니다. 다만 Google은 이를 에너지 효율로 홍보하지 않았고, 수치(10~15%)도 벤더 주장입니다 [[14]](#ref-14).
- **[미확인]** 12-07에 1차 출처로 확인한 그린 컴퓨팅 발표는 없습니다.

## 14. 한국 기업 기술블로그 (네카라쿠배당토)

12-07(월)에는 우선 확인 대상 8곳의 원 도메인에서 새 기술 글을 확인하지 못했습니다.

| 회사 | 제목 | 게시일 | 상태 |
| --- | --- | --- | --- |
| 카카오(보도자료) | 카카오, KAIST 공동 연구 논문 'NeurIPS 2026' 채택 [[23]](#ref-23) | 2026-12-07 | 신규 — 1장 참조 |
| 우아한형제들 | 날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며 [[24]](#ref-24) | 2026-12-04 | 12-05 브리핑에서 다룸 |
| 토스 | 그냥 넘기던 약관, 제대로 이해하게 만들 수 있을까? [[25]](#ref-25) | 2026-12-04 | 12-05 브리핑에서 다룸 |
| 네이버 D2 | JuiceFS P2P 워밍업 [[26]](#ref-26) | 2026-12-03 | 12-04~12-05 브리핑에서 다룸 |

- **[미확인] LINE(LY)·쿠팡·당근·두나무.** 12-05~12-07 새 글은 원 도메인에서 확인하지 못했습니다. 애그리게이터에만 보이는 항목은 싣지 않았습니다.

## 15. Java/Spring 프리랜서 공고

공개 상세 페이지만 확인했습니다. 로그인이 필요한 상세 업무 내용은 수집하지 않았습니다. 이전 브리핑에 실린 공고(159538, 159586, 159636, 159737, 159811, 159847, 159855, 159859, 159871, 160000 등)는 새 정보가 없어 제외했습니다.

| 플랫폼 | 제목 | 스택 | 계약형태 | 금액 | 수집일 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | 한의원 웹사이트(Java/JSP·SQL) 연간 유지보수 | Java, JSP, SQL | 외주, 예상 기간 365일 | 3,000,000원(총액) | 2026-12-08 | [160023](https://www.wishket.com/project/160023/) |
| 위시켓 | 금융사(캐피탈) 홈페이지 유지보수 | Kotlin, Next.js(페이지 표기) | 기간제, 150일, 시작 2027-01-04, 서울역 인근 | 월 6,500,000원(백엔드, 미드 레벨 4~7년 차) | 2026-12-08 | [160022](https://www.wishket.com/project/160022/) |

- **[사실]** 두 공고 모두 2026-12-07에 등록됐습니다. 조회 시점(12-08 오전) 페이지에 "모집 중"이 표시돼 있었습니다. 마감일은 160023이 12-14, 160022가 12-21입니다.
- **[사실]** 160022는 Java가 아니라 Kotlin(JVM) 백엔드입니다. Spring 사용 여부는 공개 영역에 적혀 있지 않습니다. **[미확인]**
- **[사실]** 프리모아·이랜서에서는 12-07에 등록된 Java/Spring 공고를 공개 페이지로 확인하지 못했습니다.

## 8. 특별 섹션 — Jev API와 결정 모델

- **[미확인] Jev API.** 12-07에 새 공식 발표는 확인하지 못했습니다.
- **결정 모델 관점에서 오늘 읽을거리**
  - **[사실]** Microsoft는 Exchange 완화를 "5월과 같은 조치를 다시 켠다"로 정의했습니다. 기존 완화를 유지한 서버는 별도 조치가 필요 없습니다 [[1]](#ref-1).
  - **[사실]** CISA KEV 항목은 조치 기한(3일)과 함께 "포렌식 분류 필요 여부"를 필드로 표시합니다 [[2]](#ref-2).
  - **[사실]** Anthropic RCT는 결과 지표를 미리 등록한 뒤 효과가 없는 지표까지 보고했습니다 [[4]](#ref-4).
  - **[추론]** 세 사례의 공통점은 "무엇을 할지"를 상태 변수로 결정한다는 것입니다. 패치 결정 모델에 다음 세 가지를 넣으면 대응 우선순위가 기계적으로 정해집니다.
    1. **기존 완화의 재사용 가능 여부**: 이미 막혀 있으면 조치 비용은 0입니다.
    2. **외부 권위의 기한**: KEV 기한이 우선순위의 하한이 됩니다.
    3. **사후 점검 필요 여부**: 패치 전에 침해됐을 수 있으면 포렌식 단계를 추가합니다.

## 사실 · 추론 · 미확인 정리

- **사실**
  - Exchange SE CVE-2026-145693 악용·KEV 등재(12-06~12-07)
  - Anthropic 사회과학 RCT(12-07)
  - Claude Code v2.1.339, deepagents 0.7.46·deepagents-code 0.2.17/0.2.18, LangGraph CLI 0.5.0, ty 1.3.0(12-07)
  - AWS Bedrock 새 콘솔·Web Search 확장(12-07), Google SecOps(12-07), BigQuery 데이터 에이전트 CI/CD 글(12-07)
  - OTel GenAI PR #798 병합(12-07)
  - K8s 패치 예정일 12-08, v1.38.0-rc.0(12-04), Linux 7.4-rc6(12-06)
  - Feast 0.69.0(12-04), TypeScript 7.1 RC(12-04)
  - 위시켓 공고 2건(12-07 등록, 모집 중 표시)
- **벤더 주장**
  - GKE 노드 예약 개선의 메모리 10~15% 증가. 중립 재현은 부재합니다.
  - RCT 수치는 저자 보고이고, 중립 재현은 아직 없습니다.
- **추론**
  - Exchange 완화 적용 순서
  - Python 3.10 지원 중단 흐름
  - 헤드리스 Claude Code 점검 항목
  - Feast TTL 상태 변경의 영향
  - 결정 모델 설계 변수
- **미확인**
  - auto 모드 안전 검사의 전환 일정
  - Azure·Naver Cloud 신규 발표
  - BCI·그린 컴퓨팅 신규 발표
  - LINE·쿠팡·당근·두나무 신규 글
  - Jev API 소식
  - 160022 공고의 Spring 사용 여부

## References

1. <a id="ref-1"></a>Microsoft Exchange Team, "Addressing the Exchange Server December 2026 vulnerability CVE-2026-145693" (2026-12-06, 12-07 갱신) — https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
2. <a id="ref-2"></a>CISA, "CISA Adds One Known Exploited Vulnerability to Catalog" (2026-12-07) — https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog
3. <a id="ref-3"></a>Canadian Centre for Cyber Security, "Microsoft security advisory (AV26-1236)" (2026-12-07) — https://www.cyber.gc.ca/en/alerts-advisories/microsoft-security-advisory-av26-1236
4. <a id="ref-4"></a>Lyttelton, Massenkoff, Wilmers, "Can coding agents accelerate social science?", Anthropic (2026-12-07) — https://www.anthropic.com/research/social-science-rct
5. <a id="ref-5"></a>Claude by Anthropic, "How Anthropic's engineers turn ideas into AI agents" (2026-12-07) — https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents
6. <a id="ref-6"></a>Anthropic, Claude Code v2.1.339 release (2026-12-07) — https://github.com/anthropics/claude-code/releases/tag/v2.1.339
7. <a id="ref-7"></a>LangChain, deepagents releases (deepagents==0.7.46, deepagents-code==0.2.17/0.2.18, 2026-12-07) — https://github.com/langchain-ai/deepagents/releases
8. <a id="ref-8"></a>LangChain, langgraph cli==0.5.0 release (2026-12-07) — https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.5.0
9. <a id="ref-9"></a>Kubernetes, "Patch Releases" — https://kubernetes.io/releases/patch-releases/
10. <a id="ref-10"></a>Kubernetes, GitHub Releases — https://github.com/kubernetes/kubernetes/releases
11. <a id="ref-11"></a>kubernetes-announce, "Kubernetes v1.38.0-rc.0 is live!" (2026-12-04) — https://groups.google.com/g/kubernetes-announce/c/47FCVMH4EB4
12. <a id="ref-12"></a>kernel.org, releases.json (2026-12-08 조회) — https://www.kernel.org/releases.json
13. <a id="ref-13"></a>Google Cloud, Google SecOps release notes (2026-12-07) — https://docs.cloud.google.com/chronicle/docs/secops/release-notes
14. <a id="ref-14"></a>Google Cloud, GKE release notes (new features, 2026-12-02) — https://docs.cloud.google.com/kubernetes-engine/docs/release-notes-new-features
15. <a id="ref-15"></a>AWS What's New, "Introducing the new Amazon Bedrock console" (2026-12-07) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-new-console-runtime/
16. <a id="ref-16"></a>AWS What's New, "Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint" (2026-12-07) — https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/
17. <a id="ref-17"></a>Google Cloud Blog, "How to build CI/CD pipelines for BigQuery data agents" (2026-12-07) — https://cloud.google.com/blog/products/data-analytics/how-to-build-cicd-pipelines-for-bigquery-data-agents
18. <a id="ref-18"></a>Astral, ty 1.3.0 release (2026-12-07) — https://github.com/astral-sh/ty/releases/tag/1.3.0
19. <a id="ref-19"></a>Microsoft, TypeScript v7.1-rc release (2026-12-04) — https://github.com/microsoft/TypeScript/releases
20. <a id="ref-20"></a>OpenTelemetry, semantic-conventions-genai PR #798 "Keep native telemetry out of reference captures" (2026-12-07 병합) — https://github.com/open-telemetry/semantic-conventions-genai/pull/798
21. <a id="ref-21"></a>Feast, v0.69.0 release (2026-12-04) — https://github.com/feast-dev/feast/releases/tag/v0.69.0
22. <a id="ref-22"></a>OpenTelemetry, semantic-conventions-genai PR #797 (open) — https://github.com/open-telemetry/semantic-conventions-genai/pull/797
23. <a id="ref-23"></a>카카오, "카카오, KAIST 공동 연구 논문 'NeurIPS 2026' 채택… 언어모델 성과 발표" (2026-12-07) — https://www.kakaocorp.com/page/detail/12218
24. <a id="ref-24"></a>우아한형제들 기술블로그, "날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며" (2026-12-04) — https://techblog.woowahan.com/28592/
25. <a id="ref-25"></a>토스 테크 (2026-12-04) — https://toss.tech/
26. <a id="ref-26"></a>NAVER D2, "JuiceFS P2P 워밍업 - GPU 노드들이 캐시를 서로 나눠 채우게 하기" (2026-12-03) — https://d2.naver.com/home
27. <a id="ref-27"></a>Feast, v0.68.0 release (2026-11-10, "Python 3.11 or newer is required") — https://github.com/feast-dev/feast/releases/tag/v0.68.0
