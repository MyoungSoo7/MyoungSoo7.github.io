---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-02"
date: 2026-12-02 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

**표기 규칙:** [사실]은 1차·공식 출처로 확인한 내용, [벤더 주장]은 벤더가 직접 낸 수치·벤치마크(중립 재현 없음), [보도]는 언론 보도, [추론]은 필자 해석, [미확인]은 원문을 확인하지 못한 내용입니다. 날짜는 원문 기준이고, 미국 발표는 한국 시간으로 하루 뒤일 수 있습니다. 어제(12-01) 브리핑에서 다룬 항목은 새 진전이 있을 때만 다시 적었습니다.

## 오늘의 핵심

- **Anthropic의 격자 암호 연구에 업계가 일제히 응답.** Anthropic은 모듈 격자에 대한 양자 준다항식 알고리즘 논문 4편을 Lean 4 형식화와 함께 공개했습니다. CIRG, IBM Research, Trail of Bits, Cloudflare가 같은 결론을 냈습니다. **"ML-KEM·ML-DSA 파라미터에는 실용적 위협이 아니고, PQC 전환은 계속해야 한다."** [사실] [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4) [[5]](#ref-5)
- **Dario Amodei, "We Must Pace the Frontier, Part 2"를 발표.** 입법 원칙 5개를 제안하고 Anthropic이 자발적으로 취할 조치를 공개했습니다. 차기 모델 사전학습을 최소 6주 늦추고, 새 프런티어 모델을 역량 연구에 쓰기 전 14일을 대기하는 내용 등입니다. [사실] [[6]](#ref-6)
- **AWS re:Invent 12-01 발표가 쏟아짐.** Claude Managed Agents for Amazon Bedrock(프리뷰), AWS Context GA, 보안 제품군 Continuum(프리뷰), WAF의 MCP·A2A 탐지 등이 나왔습니다. [사실] [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9) [[10]](#ref-10)
- **Spring 쪽 발표 두 건.** Spring AI 2.1의 `DecisionModel` API(11-26)와 새 스트리밍 기반 Stream-Source 0.8.0(12-01)입니다. [사실] [[11]](#ref-11) [[12]](#ref-12)
- **리눅스 5.15와 5.10 longterm이 EOL.** 12-01 마지막 릴리스(5.15.227, 5.10.276)에 EOL 표기가 붙었습니다. [사실] [[13]](#ref-13)

---

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

### Anthropic 격자 암호 논문 4편과 업계 평가

- **[사실]** Anthropic은 `anthropics/formal-math` 리포에 격자 관련 논문 4편과 Lean 4 형식화를 공개했습니다. [[1]](#ref-1)
  - 1번 논문은 "Galactic quasi-polynomial quantum algorithms for integral and module lattices"입니다.
  - 2~4번 논문은 환원(reduction) 결과입니다. SVP→SIS/SIVP/LWE, dual attack의 역, GapSVP 기반 PKE를 다룹니다.
  - README는 "결과는 점근적이며, 알고리즘은 ML-KEM·ML-DSA 파라미터 집합에 실용적이지 않다"고 명시합니다.
- **[사실] CIRG 초기 평가(11-30)** [[2]](#ref-2)
  - Anthropic이 11-16에 결과를 사전 공유했습니다.
  - 공격 대상은 2의 거듭제곱 원분환(power-of-two cyclotomic) 위의 모듈 격자이고, 양자 준다항식 알고리즘입니다.
  - 고전 알고리즘에 대한 개선은 없습니다. 비구조 격자에 대한 양자 개선도 없습니다.
  - 권고: PQC 전환 지속, 가능한 높은 보안 레벨 선택, 하이브리드 사용, crypto-agility 설계, NIST가 더 다양한 방식을 표준화할 것.
- **[사실] IBM Research(Vadim Lyubashevsky, 12-01).** 표준 방식은 링 차수를 256으로 고정하고 랭크만 키웁니다. 그래서 공격 비용이 여전히 지수적으로 증가한다는 해설입니다. [[3]](#ref-3)
- **[사실] Trail of Bits FAQ(12-01)** 는 FN-DSA(FIPS 206)에 미치는 영향도 함께 다룹니다. [[4]](#ref-4)
- **[사실] Cloudflare "Post-quantum cryptography is still safe"(12-01).** 운영 중인 하이브리드 PQ 키 교환을 유지한다는 입장입니다. [[5]](#ref-5)
- **[보도]** Nature 뉴스(12-01)도 이 결과를 다뤘습니다. [[14]](#ref-14)
- **[추론]** 실무 영향은 "당장 교체"가 아니라 "알고리즘 다양성과 crypto-agility를 확보할 근거"에 가깝습니다. 비구조 격자나 다른 계열 방식을 대안으로 준비해 둘 이유가 생겼습니다.

### Claude 제품

- **[사실]** Claude Managed Agents가 Amazon Bedrock에 프리뷰로 들어갔습니다. 14개 리전에서 추가 요금 없이 제공되고 IAM·CloudTrail과 통합됩니다. [[7]](#ref-7)
- **[보도]** TechCrunch는 AWS AI Factories와 Nitro v7을 통한 온프레미스 Claude 제공을 보도했습니다. AWS 원문에서는 이 부분을 별도로 확인하지 못했습니다. [[15]](#ref-15)
- **[미확인]** Team·Enterprise용 Projects 기본 활성화(12-09부터), Artifacts를 데스크톱 앱으로 설치하는 기능은 2차 매체에서만 봤습니다. Anthropic 공식 공지를 확인하지 못해 사실로 적지 않습니다.

### ML/DL·뇌과학/BCI

- **[사실]** AWS가 오픈 웨이트 모델 Amazon Ergo를 GA로 발표했습니다. 가격은 입력 100만 토큰당 $1, 출력 100만 토큰당 $3입니다. [[16]](#ref-16)
  - **[벤더 주장]** "Opus 5.5 대비 3.5배 빠르고 비용은 1/10"이라는 수치는 AWS 자체 수치이고, 중립 재현은 없습니다.
- **뇌과학/BCI:** 오늘(12-01~12-02) 1차 출처로 확인한 신규 발표는 없습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실] LangGraph 1.2.25(12-01).** `stream_mode="tools"` 버그와 `add_messages`의 id 처리를 고쳤습니다. 같은 날 langgraph-cli 0.4.45도 나왔습니다. [[17]](#ref-17)
- **[사실] CrewAI 1.15.47(11-30).** 문서와 litellm 모델 카탈로그만 갱신한 릴리스입니다. 기능 변화는 없습니다. [[18]](#ref-18)
- **[사실] Devin 릴리스 노트(11-30)** [[19]](#ref-19)
  - Local Hands는 외부인이 접근할 수 있는 Bot이 있으면 실행을 거부합니다.
  - 공개 리포 리뷰는 계정 정책에 따라 실행됩니다.
  - 보안 개요 화면이 재설계됐습니다.
- **[사실]** AWS는 re:Invent에서 Kiro Crew 공유 기능을 발표했습니다. 같은 발표에서 Project C2가 오픈소스 22개 프로젝트에서 버그 800여 건을 찾았다고 밝혔는데, 이 수치는 **[벤더 주장]** 입니다. [[20]](#ref-20)

## 3. Kubernetes (v1.36·1.37·1.38)

- **[사실]** 11-25 패치(1.37.3/1.36.7/1.35.11) 이후 kubernetes.io에 새 릴리스 공지는 없습니다. v1.38 정식 릴리스는 12-16 예정입니다. 전날 브리핑과 같은 상태입니다.
- **[사실]** Laravel Cloud 엔지니어링 글(12-01)이 v1.38 알파 목표인 EvictionRequest API를 노드 패킹 관점에서 언급했습니다. [[21]](#ref-21)
- **[사실] 당근 SRE(11-24)** 는 kube-proxy를 iptables 모드에서 nftables 모드로 바꾼 과정을 공개했습니다. 실무 가이드로 쓸 만해서 이 섹션에도 적습니다. [[22]](#ref-22)
  - 버전 선택: v1.32 이후 conntrack 정리 성능 저하 이슈(kubernetes#135323, v1.36에서 해결)를 피하려고 kube-proxy v1.31을 유지하고 모드만 바꿨습니다.
  - nftables 모드의 NodePort는 노드 primary IP로 들어온 요청만 처리하고, localhost 접근은 지원하지 않습니다.
- **[사실]** NGINX 블로그(12-01)는 2026년 3월 은퇴한 Ingress-NGINX에 더 이상 보안 패치가 나오지 않는다고 다시 안내했습니다. Gateway API로 이전할 근거입니다. [[23]](#ref-23)

## 4. 보안 (익스플로잇·제로데이·패치·아이덴티티)

- **[사실]** CISA KEV에서 12-01 신규 추가는 확인하지 못했습니다. 11-30 추가분(Rejetto HFS, TYPO3)은 어제 다뤘습니다.
- **[보도] 진전:** BleepingComputer(12-01)에 따르면 Shadowserver가 인터넷에 노출된 HFS 인스턴스를 900개 이상 관측했습니다. 연방기관 패치 기한은 12-03입니다. [[24]](#ref-24)
- **[사실] AWS 보안 발표(12-01)** [[9]](#ref-9) [[25]](#ref-25)
  - Continuum for software supply chain(프리뷰)은 악성 패키지와 MCP 서버를 차단합니다.
  - Continuum for threats와 Continuum for agents는 게이티드 프리뷰입니다. AWS·Azure·GCP에 걸친 에이전트를 탐색합니다.
  - AWS WAF가 LLM·MCP·A2A 엔드포인트를 탐지합니다. 새 AI Security 관리형 규칙 그룹은 잘못된 MCP·A2A 메시지를 차단합니다.
  - ACM이 어디서나 쓸 수 있는 공개 인증서를 추가 비용 없이 발급합니다.
  - **[벤더 주장]** "OpenSSF에 악성 패키지 19만 5천 건 이상 보고"라는 수치는 AWS 자체 수치입니다.
- **[사실] 아이덴티티:** AWS는 에이전트용 IAM과, 자동 추론으로 에이전트 정책을 검증하는 AWS Greenlight(프리뷰)를 발표했습니다. [[16]](#ref-16)
- **[사실] PQC:** 1번 섹션의 격자 암호 평가를 참고하세요. 공식 권고는 "전환 지속 + 하이브리드"입니다. [[2]](#ref-2)

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

**AWS (re:Invent 12-01)**

- **[사실]** "AWS builds for more ambitious agents"(Matt Wood) [[16]](#ref-16)
  - Amazon Ergo GA. Turbo 모드는 제한 프리뷰입니다.
  - Bedrock Gateway와 스마트 라우팅은 프리뷰입니다.
  - CloudWatch Omni에 에이전트 실험 기능이 들어갔습니다. AWS Assurance는 GA입니다.
  - 하드웨어: Graviton5 인스턴스, Trainium3SR, P7-Rubin GA, Nitro v7을 발표했고 Trainium4는 2027년 하반기 예정입니다.
- **[사실]** AWS Context GA. 컨텍스트 그래프를 MCP 도구로 노출하며, 리전은 us-east-1, us-west-2, eu-west-1입니다. [[10]](#ref-10)
- **[사실]** Athena가 DuckDB 엔진으로 동작하게 됐고, 새 Amplify도 나왔습니다(About Amazon 정리). [[20]](#ref-20)

**Azure**

- **[사실] Azure DevOps Enterprise Live Migrations GA(11-30).** Azure Repos를 데이터 레지던시가 있는 GitHub Enterprise Cloud(ghe.com)로 무중단에 가깝게 옮깁니다. Git LFS를 지원하고 컷오버는 사용자가 직접 시작합니다. 표준 github.com은 아직 대상이 아닙니다. [[26]](#ref-26)
- **[사실] Azure Updates(11-30~12-01)** [[27]](#ref-27)
  - Azure SQL Hyperscale에서 geo-replica를 최대 4개까지 지원(GA).
  - Azure Database for MySQL의 8.0→8.4 메이저 업그레이드 사전 검증(GA).
  - PostgreSQL PITR Immutability(프리뷰).

**GCP (12-01)**

- **[사실]** BigQuery `AI.AGG()` GA. `output_schema`로 테이블 전체의 비정형 데이터에서 구조화된 인사이트를 뽑습니다. [[28]](#ref-28)
- **[사실]** Knowledge Catalog의 context sets로 "borderless context" 비전을 발표했습니다. [[29]](#ref-29)
- **[미확인]** GKE ambient용 Network Services Monitoring 프리뷰와 Agent Gateway on GKE는 2차 집계 사이트에서만 확인했습니다.

**Naver Cloud**

- 오늘 1차 출처로 확인한 신규 발표는 없습니다.

## 6. 언어·프레임워크 (Python·Rust·React·Vue·Java·Kotlin·JS·TS)

- **[사실] ty 1.0(Astral, 12-01).** Python 타입 체커가 1.0이 됐습니다. [[30]](#ref-30)
  - 타입 시스템 적합성(conformance) 스위트 파일의 95%를 통과합니다.
  - **[벤더 주장]** 속도 벤치마크는 Astral 자체 수치입니다.
- **[사실] Spring "Introducing Stream-Source"(Rossen Stoyanchev, 12-01).** 현재 0.8.0이고 1.0 GA는 2027년 5월 목표입니다. Spring AI 3.0과 MCP Java SDK가 이 위에 올라갈 예정이며, Spring AI 쪽 발표는 12-03 예정입니다. [[12]](#ref-12)
- **[사실]** Laravel이 Rust판 Laravel 베타를 발표했습니다(12-01). [[31]](#ref-31)
- **[사실]** Docker VMM이 GA가 됐습니다(12-01). [[32]](#ref-32)
- **[미확인]** Node.js 26.14.0, TypeScript 7.1 Beta, Compose Multiplatform 1.13.0은 2차 집계 사이트에서만 봤습니다. 원문 확인 전이라 세부 내용은 생략합니다.

## 7. Infra & Linux

- **[사실] kernel.org** [[13]](#ref-13)
  - 메인라인: 7.4-rc5(11-29).
  - 5.15.227과 5.10.276(12-01)이 **[EOL]** 로 표기됐습니다. 두 계열 모두 마지막 릴리스입니다.
  - 남은 longterm은 6.18, 6.12, 6.6, 6.1입니다. 7.3.7, 6.18.66, 6.12.120(11-30)은 어제 다뤘습니다.
  - **[추론]** 5.10·5.15 커널을 쓰는 노드 OS 이미지는 배포판 자체 지원 정책을 확인하고 교체 계획을 세울 시점입니다.
- **[사실]** AWS Nitro v7과 Graviton5가 발표됐습니다(5번 섹션). [[16]](#ref-16)

## 8. 특별 섹션 — Jev API와 결정 모델

> 결정 모델(decision model)은 문자열을 생성하지 않습니다. 정해진 선택지 안에서 타입이 있는 답과 확률을 돌려주는 모델입니다.

- **[사실] Spring AI 2.1 `DecisionModel` API(Christian Tzolov, 11-26).** 이번 주 This Week in Spring(12-01)에도 소개됐습니다. [[11]](#ref-11)
  - 질문 타입은 `YesNoQuestion`, `ChoiceQuestion`, `ScoreQuestion` 세 가지입니다.
  - 프로바이더는 세 가지입니다.
    - Ollama: 로컬, API 키 불필요, 기본 모델 `d1-omni:600m`.
    - OpenAI Decisions API.
    - System One 프로토콜(`POST /v1/systemone`): TypeSafe Jev, Laya, llmman, Ollama가 지원합니다.
  - 기존 커뮤니티 프로젝트 Spring AI TypeSafe는 보관(archive) 처리됩니다. `Noul/Choice/Score`는 `YesNo/Choice/Score Question`으로 바뀌고, `Jev…` 클래스는 `Decision…` 접두어를 씁니다.
  - 글이 강조하는 주의점입니다. "결정 모델은 틀릴 수 있다. 임계값은 모델마다 다르므로 실제 데이터로 정하고, 모델이나 질문을 바꾸면 다시 정하라."
- **[사실]** System One 공식 레퍼런스 문서는 TypeSafe Jev를 기준 구현으로 둡니다. 백엔드를 바꾸면 임계값을 다시 확인하라고 안내합니다. [[33]](#ref-33)
- **[벤더 주장]** Spring 글은 "독립 연구에서 Jev가 프런티어 채팅 모델과 3점 이내 차이, 중앙 지연 0.15초, 비용 1% 미만"이라는 외부 연구를 인용합니다. 수학·코드·논리처럼 판정을 도출해야 하는 과제에서는 뒤처졌다고도 적었습니다. 필자는 인용된 연구의 원문을 확인하지 못했습니다. 중립적인 헤드투헤드 재현은 공개된 것이 없습니다.
- **[사실] 배경.** TypeSafe는 2026-09-15에 Jev를 발표했습니다. [[34]](#ref-34)
  - **[벤더 주장]** 홈페이지의 "193.6배 빠르고 444.6배 싸다"는 자사 workflow eval 결과입니다. 발표문 스스로 이 수치가 높은 쪽 추정일 수 있다고 적었습니다.
- **[추론]** 프레임워크 흐름이 "LLM-as-a-Judge" 위주에서 "결정 모델로 1차 판정, 애매한 건만 채팅 모델로 보내기"라는 2단 구성으로 옮겨가고 있습니다. 가드레일과 라우팅처럼 매 호출마다 실행되는 경로에 먼저 적용될 가능성이 큽니다.

## 9. AI Safety & Alignment

- **[사실] Dario Amodei, "We Must Pace the Frontier, Part 2"** [[6]](#ref-6)
  - 입법 원칙 5개
    1. 위험 평가.
    2. 테스트와 감사.
    3. 직원 수준의 접근권을 가진 상주 평가자.
    4. 완전한 재귀적 자기개선(RSI)을 막는 60~90일 속도 제한.
    5. 프런티어 속도 조절.
  - 자발적 조치
    - 새 프런티어 모델을 역량 연구에 쓰기 전 14일 대기.
    - 차기 모델 사전학습을 최소 6주 연기(11월→1월).
    - 정렬·보안 업무에 100명 이상 추가 배치.
    - 고도로 제한된 연산 클러스터 운영.
    - 내부 보안 이슈 1만 8천 건 이상 수정.
    - 서드파티 의존성을 자체 개발 소프트웨어로 대체.
  - **[보도]** Ars Technica와 CNBC가 11-30에 보도했습니다. [[35]](#ref-35)
- **[사실] Redwood Research(12-01), "Preventing AI research sabotage will be very hard."** 사람 감사자가 연구 사보타주를 가려낸 성능은 AUROC 0.59였습니다. 표본이 22개라 결과에는 한계가 있습니다. [[36]](#ref-36)
- **[사실] arXiv 신규** [[37]](#ref-37) [[38]](#ref-38)
  - 2611.41434 "AgentDoG2".
  - 2611.41030 "Honesty and Its Limits".
  - 모두 프리프린트이고 동료심사 전입니다.

## 10. MCP 생태계

- **[사실]** AWS Context GA가 컨텍스트 그래프를 MCP 도구로 제공합니다. [[10]](#ref-10)
- **[사실]** AWS WAF가 MCP·A2A 엔드포인트를 탐지하고 잘못된 메시지를 차단하는 관리형 규칙을 냈습니다. Continuum for software supply chain은 MCP 서버도 차단 대상에 넣습니다. [[9]](#ref-9)
- **[사실]** Skills Over MCP 워킹그룹(SEP-2640) 세션이 12-01에 열렸습니다. 스펙 최신판은 여전히 2026-07-28입니다.
- **[보도]** Amazon Ads MCP Server가 12-08부터 2026-07-28 프로토콜을 선택적·stateless 방식으로 지원한다고 합니다. 2차 매체 보도이고 Amazon 원문 공지는 확인하지 못했습니다.
- **[사실]** 국내 사례: 네이버 D2(11-25) "운영자의 시간을 아끼는 AI 에이전트 2부 — MCP부터 Agent 설계까지". 14번 섹션 표에 있습니다.

## 11. MLOps·피처 스토어

- **[사실] Feast 0.68.0(11-10)** [[39]](#ref-39)
  - Pinecone 온라인 스토어와 Apache Polaris(Iceberg 카탈로그)를 지원합니다.
  - Milvus 기능을 확장했고 `feast serve --gc-freeze` 옵션을 추가했습니다.
  - **Python 3.11 이상이 필수**가 됐습니다(3.10 지원 종료).
  - 12월 신규 릴리스는 아닙니다. 업그레이드할 때 주의할 점이 있어 적습니다.
- **[사실]** MLflow 최신은 3.18.0(11-02)이고 어제와 변동 없습니다. [[40]](#ref-40)
- **[사실]** BigQuery `AI.AGG()` GA는 피처 엔지니어링 파이프라인에 직접 쓸 수 있습니다(5번 섹션). [[28]](#ref-28)

## 12. 에이전트 관측성 (Observability)

- **[사실]** OTel GenAI semconv의 첫 독립 릴리스 v0.1.0(11-21)은 어제 다뤘습니다. 오늘은 **브레이킹 체인지** 위주로 다시 정리합니다. [[41]](#ref-41)
  - `gen_ai.client.token.usage` 히스토그램이 없어지고 inference용 input/output tokens 히스토그램으로 바뀌었습니다.
  - inference, embeddings, invoke_agent, execute_tool이 각자 전용 duration 메트릭을 씁니다. 공용 `gen_ai.client.operation.duration`에서 빠졌습니다.
  - MCP span의 JSON-RPC 에러 코드는 `rpc.status_code`로 기록합니다.
  - A2A 프로토콜 semconv가 새로 들어왔습니다.
  - 모든 GenAI 항목은 여전히 Development 상태입니다.
- **[사실]** AWS CloudWatch Omni에 에이전트 실험 기능이 들어갔습니다. [[16]](#ref-16)
- **[사실]** 국내 사례: 네이버 D2 "Spark 배치 파이프라인 Distributed Tracing 도입"(11-23), "Devops Agent 리포트 평가"(11-19). [[42]](#ref-42)
- **[추론]** v0.1.0 이전 속성명을 쓰는 대시보드와 알림 규칙은 계측 라이브러리를 업그레이드할 때 깨질 수 있습니다. 대시보드 쿼리를 먼저 점검하는 편이 안전합니다.

## 13. 그린 컴퓨팅

- 오늘 1차 출처로 확인한 신규 그린 컴퓨팅 발표(에너지·탄소 지표 공개, 효율 표준 등)는 없습니다.
- **[벤더 주장]** Graviton5(AWS), Cobalt 200(Azure, Ignite 11월 GA) 같은 Arm 서버 칩은 벤더가 전력 대비 성능 개선을 내세웁니다. 중립 측정은 없습니다. [[16]](#ref-16)

## 14. 한국 기업 기술블로그

| 기업 | 글 제목 | 발행일 | 핵심 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 우아한형제들 | 켜져만 있던 린트가 다시 일하게 되기까지: ESLint에서 oxlint로 | 2026-12-01 | 위반이 9천 건 넘게 쌓인 린트를 정리했습니다. 린트와 AI 룰의 역할을 나누고 oxlint로 옮긴 과정입니다. | [원문](https://techblog.woowahan.com/) |
| 당근 | 파드는 떴는데 왜 통신이 안 될까? kube-proxy nftables 전환 여정 | 2026-11-24 | 대규모 EKS(Service 약 1,400개, NAT 규칙 약 8만 개)에서 새 노드의 첫 규칙 동기화가 피크 70~90초 걸리던 것을 4~5초로 줄였습니다. Istio `ca request failed` 로그가 0건이 됐고, kube-proxy CPU는 약 2배로 늘었습니다(트레이드오프). | [원문](https://medium.com/daangn/%ED%8C%8C%EB%93%9C%EB%8A%94-%EB%96%B4%EB%8A%94%EB%8D%B0-%EC%99%9C-%ED%86%B5%EC%8B%A0%EC%9D%B4-%EC%95%88-%EB%90%A0%EA%B9%8C-kube-proxy-nftables-%EC%A0%84%ED%99%98-%EC%97%AC%EC%A0%95-545dfd2cfc4f) |
| 네이버 D2 | 운영자의 시간을 아끼는 AI 에이전트 1부·2부 (RCA·Q&A 지식그래프 / MCP부터 Agent 설계까지) | 2026-11-25 | OpenSearch 운영 문의에 운영자보다 먼저 답하는 에이전트 care-ai를 만들었습니다. 운영 이슈에서 RCA를 추출해 Neo4j 지식그래프에 쌓습니다. | [D2](https://d2.naver.com/home) |
| 네이버 D2 | AI가 만든 결과를 그대로 믿고 계신가요? | 2026-11-25 | 돌연변이 테스팅, 훅, 에이전트 팀으로 AI의 자기 보고를 기계가 반증하게 만든 방법입니다. | [D2](https://d2.naver.com/home) |
| 카카오 | 같은 GPU로 더 많은 AI 요청을 처리할 수 있을까? ― KV 캐시 오프로딩 × EPP 라우팅 | 2026-11-18 | KV 캐시를 오프로딩하고 EPP 라우팅으로 다음 요청이 캐시된 결과를 찾아가게 해 GPU 처리량을 높이는 설계입니다. 카카오 블로그 최신 글은 11-26입니다. | [원문](https://tech.kakao.com/blog) |
| 토스 | (멀티태스크 학습으로 목적·상품별 트리 모델 수백 개를 2개로 통합) | 2026-11-23 (미러 메타데이터 기준) | 모델이 늘면서 커진 운영 부담을 줄이려고 MTL 모델 2개로 묶었습니다. 성능 수치는 토스 자체 A/B 결과입니다. **원문 제목과 발행일은 직접 확인하지 못했습니다(미확인).** | [toss.tech](https://toss.tech/) |

- LINE, 쿠팡, 두나무는 오늘 확인 범위에서 11-30~12-02 신규 글을 찾지 못했습니다.
- 우아한형제들 "AI에게 일머리 가르치기" 2편(11-30)은 어제 다뤘습니다.
- 네이버 D2와 우아한형제들 글은 목록 페이지에서 날짜와 요약을 확인했고, 링크는 목록 페이지로 걸었습니다.

## 15. Java/Spring 프리랜서 공고 (수집일 2026-12-02)

| 플랫폼 | 공고 제목 | 기술스택 | 계약/근무 형태 | 금액 | 등록일·모집 상태 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | Java 주니어 백엔드 개발자 신규 구인 (공공기관 회의 운영관리 시스템 보완개발) | Java, Spring Framework, Nexacro, Oracle SQL | 기간제, 90일, 경북 경주 상주 | 협의 후 결정 | 등록 2026-12-01, 마감 2026-12-15 표기 (실시간 모집 상태 미확인) | [링크](https://project.wishket.com/project/159955/) |
| 위시켓 | Spring Boot/Kafka 기반 EV 플랫폼 구축 백엔드 개발 | Java, Spring Boot, Kafka | 기간제, 210일, 서울 강남(선릉) | 미드 월 500만 / 시니어 월 600만 | 등록 2026-11-20, 마감 2026-12-04 표기 (모집 상태 미확인) | [링크](https://project.wishket.com/project/159753/) |
| 위시켓 | Java/Spring Boot 기반 금융사 모바일 앱 차세대 구축 백엔드 개발 | Java, Spring Boot (앱 API·어드민) | 기간제, 30일, 서울 영등포 | 미드 월 500만 | 등록일 미확인, 마감 2026-12-11 표기 (모집 상태 미확인) | [링크](https://project.wishket.com/project/159586/) |
| 위시켓 | 대기업 문서관리 플랫폼 Spring Boot 백엔드 운영·유지보수 개발자 | Java, Spring Boot, AWS, PostgreSQL | 기간제(유지보수), 180일, 서울 강남 | 주니어 월 350만 | 등록 2026-11-25, 마감 2026-12-09 표기 (모집 상태 미확인) | [링크](https://project.wishket.com/project/159859/) |
| 위시켓 | Java/Spring Boot·React/Vue 기반 공공·민간 SI/SM 웹 서비스 풀스택 개발 | Java, Spring Boot/MVC/Data JPA/Security, Redis, Kafka, NestJS 등 | 기간제, 360일, 경기 용인 | 미드 월 400만 | 등록 2026-11-13, 마감 2026-12-11 표기 (모집 상태 미확인) | [링크](https://project.wishket.com/project/159636/) |

- 어제 소개한 3건(.NET→Spring Boot 마이그레이션, Vue/Spring Boot 대기업 풀스택, 스마트TV 동영상 앱 서버)은 빼고, 아직 소개하지 않은 공개 공고만 골랐습니다.
- 금액과 마감일은 공개 공고 페이지 표기를 그대로 옮겼습니다. 실제 지원 가능 여부는 링크에서 다시 확인하세요.
- 프리모아와 이랜서는 오늘 로그인 없이 검증할 수 있는 신규 Java/Spring 공고를 확인하지 못했습니다.

---

## 사실 · 추론 · 미확인 정리

- **사실:**
  - Anthropic 격자 논문 4편과 CIRG·IBM·Trail of Bits·Cloudflare의 "ML-KEM·ML-DSA 실용 위협 아님" 평가.
  - Amodei 에세이의 입법 원칙과 자발적 조치.
  - AWS re:Invent 12-01 발표(Claude Managed Agents for Bedrock 프리뷰, AWS Context GA, Continuum, WAF의 MCP·A2A 탐지).
  - Azure ELM GA, GCP `AI.AGG()` GA.
  - Spring AI `DecisionModel` API, Spring Stream-Source 0.8.0, ty 1.0.
  - LangGraph 1.2.25.
  - Linux 5.15·5.10 EOL.
  - OTel GenAI semconv 브레이킹 체인지.
  - 당근 nftables 전환기.
- **벤더 주장:**
  - Amazon Ergo의 "Opus 5.5 대비 3.5배·1/10".
  - Continuum의 악성 패키지 보고 건수, Project C2의 버그 800여 건.
  - ty 벤치마크.
  - Jev의 "193.6배·444.6배"와 Spring 글이 인용한 Jev 정확도·비용 연구.
  - Arm 칩 효율.
- **보도:** Amodei 에세이 언론 반응, Claude 온프레미스(TechCrunch), HFS 노출 인스턴스 900개 이상(BleepingComputer), Nature 뉴스, Amazon Ads MCP 프로토콜 지원.
- **추론:**
  - PQC는 "교체"가 아니라 "crypto-agility 강화" 국면.
  - 결정 모델을 앞단에 두는 2단 판정 구성이 확산.
  - OTel 속성명 변경으로 대시보드가 깨질 위험.
  - 5.10·5.15 기반 노드는 교체 계획 필요.
- **미확인:**
  - Claude Projects 기본 활성화와 Artifacts 앱 설치.
  - GKE Network Services Monitoring과 Agent Gateway.
  - Node.js 26.14.0, TypeScript 7.1 Beta, Compose Multiplatform 1.13.0.
  - 토스 글의 원문 제목과 날짜.
  - 뇌과학/BCI와 Naver Cloud 신규 발표.

## References

1. <a id="ref-1"></a>Anthropic, formal-math — lattices README (Lean 4 형식화·논문 4편). <https://github.com/anthropics/formal-math/blob/main/lattices/README.md>
2. <a id="ref-2"></a>CIRG, Initial assessment of Anthropic's lattice results (2026-11-30). <https://cirg.org/statements/1/>
3. <a id="ref-3"></a>IBM Research, Vadim Lyubashevsky, "Anthropic PQC security" (2026-12-01). <https://research.ibm.com/blog/anthropic-pqc-security>
4. <a id="ref-4"></a>Trail of Bits, Keegan Ryan, "Answering your questions about Anthropic's lattice cryptography results" (2026-12-01). <https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/>
5. <a id="ref-5"></a>Cloudflare, "Post-quantum cryptography is still safe" (2026-12-01). <https://blog.cloudflare.com/pq-is-still-safe/>
6. <a id="ref-6"></a>Dario Amodei, "We Must Pace the Frontier, Part 2" (2026-11). <https://darioamodei.com/post/we-must-pace-the-frontier-part-2>
7. <a id="ref-7"></a>AWS What's New, "Claude Managed Agents for Amazon Bedrock (preview)" (2026-12-01). <https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/>
8. <a id="ref-8"></a>AWS Blog, "AWS builds for more ambitious agents" (2026-12-01). <https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/>
9. <a id="ref-9"></a>AWS Blog, "AWS is making a higher standard of security possible" (2026-12-01). <https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/>
10. <a id="ref-10"></a>AWS What's New, "AWS Context is now generally available" (2026-12-01). <https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/>
11. <a id="ref-11"></a>Spring Blog, Christian Tzolov, "Decision Models in Spring AI 2.1: Yes, No, and How Sure" (2026-11-26). <https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges/>
12. <a id="ref-12"></a>Spring Blog, Rossen Stoyanchev, "Introducing Stream-Source" (2026-12-01). <https://spring.io/blog/2026/12/01/stream-source-announcement/>
13. <a id="ref-13"></a>The Linux Kernel Archives (kernel.org) 릴리스 표 (2026-12-01 기준). <https://www.kernel.org/>
14. <a id="ref-14"></a>Nature News (2026-12-01). <https://www.nature.com/articles/d41586-026-03913-3>
15. <a id="ref-15"></a>TechCrunch, re:Invent 2026 Claude 온프레미스 보도 (2026-12-01). <https://techcrunch.com/>
16. <a id="ref-16"></a>AWS Blog, Matt Wood, "AWS builds for more ambitious agents" — Ergo·Greenlight·IAM for agents·Graviton5·Nitro v7 (2026-12-01). <https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/>
17. <a id="ref-17"></a>LangGraph release 1.2.25 (2026-12-01). <https://github.com/langchain-ai/langgraph/releases/tag/1.2.25>
18. <a id="ref-18"></a>CrewAI changelog. <https://docs.crewai.com/edge/en/changelog>
19. <a id="ref-19"></a>Devin release notes 2026. <https://docs.devin.ai/release-notes/2026>
20. <a id="ref-20"></a>About Amazon, "AWS re:Invent 2026 AI news updates". <https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates>
21. <a id="ref-21"></a>Laravel Blog, "How Cloud packs Kubernetes nodes" (2026-12-01). <https://laravel.com/blog/how-cloud-packs-kubernetes-nodes>
22. <a id="ref-22"></a>당근 테크블로그, Karin, "파드는 떴는데 왜 통신이 안 될까? kube-proxy nftables 전환 여정" (2026-11-24). <https://medium.com/daangn/%ED%8C%8C%EB%93%9C%EB%8A%94-%EB%96%B4%EB%8A%94%EB%8D%B0-%EC%99%9C-%ED%86%B5%EC%8B%A0%EC%9D%B4-%EC%95%88-%EB%90%A0%EA%B9%8C-kube-proxy-nftables-%EC%A0%84%ED%99%98-%EC%97%AC%EC%A0%95-545dfd2cfc4f>
23. <a id="ref-23"></a>NGINX Blog (2026-12-01). <https://blog.nginx.org/>
24. <a id="ref-24"></a>BleepingComputer, "CISA orders feds to patch critical HFS flaw exploited in attacks by Thursday" (2026-12-01). <https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/>
25. <a id="ref-25"></a>AWS What's New, "Continuum for software supply chain (preview)" (2026-12-01). <https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/>
26. <a id="ref-26"></a>Azure DevOps Blog, Soo Stahl, "Enterprise Live Migrations is now generally available" (2026-11-30). <https://devblogs.microsoft.com/devops/elm/>
27. <a id="ref-27"></a>Azure Updates (공식). <https://azure.microsoft.com/en-us/updates>
28. <a id="ref-28"></a>Google Cloud Blog, BigQuery AI.AGG (2026-12-01). <https://cloud.google.com/blog/products/data-analytics/extract-structured-insights-from-across-entire-tables-of-unstructured-data-with-bigquery-ai>
29. <a id="ref-29"></a>Google Cloud Blog, "From borderless data to borderless context" (2026-12-01). <https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context>
30. <a id="ref-30"></a>Astral, "ty 1.0" (2026-12-01). <https://astral.sh/blog/ty-1.0>
31. <a id="ref-31"></a>Laravel Blog, "Introducing Laravel for Rust" (2026-12-01). <https://laravel.com/blog/introducing-laravel-for-rust>
32. <a id="ref-32"></a>Docker Blog, "Announcing Docker VMM GA" (2026-12-01). <https://www.docker.com/blog/announcing-docker-vmm-ga/>
33. <a id="ref-33"></a>Spring AI Reference, System One Decision Models. <https://docs.spring.io/spring-ai/reference/api/decision/systemone-decision.html>
34. <a id="ref-34"></a>TypeSafe, Diogo Almeida, "Introducing System One Models & Jev" (2026-09-15). <https://typesafe.ai/blog/introducing-system-one-models-and-jev>
35. <a id="ref-35"></a>Ars Technica·CNBC, Amodei 에세이 보도 (2026-11-30). <https://arstechnica.com/> · <https://www.cnbc.com/>
36. <a id="ref-36"></a>Redwood Research, Keshav Shenoy, "Preventing AI research sabotage will be very hard" (2026-12-01). <https://www.redwoodresearch.org/blog/preventing-ai-research-sabotage-will-be>
37. <a id="ref-37"></a>arXiv 2611.41434, AgentDoG2. <https://arxiv.org/abs/2611.41434>
38. <a id="ref-38"></a>arXiv 2611.41030, "Honesty and Its Limits". <https://arxiv.org/abs/2611.41030>
39. <a id="ref-39"></a>Feast releases, v0.68.0 (2026-11-10). <https://github.com/feast-dev/feast/releases>
40. <a id="ref-40"></a>MLflow Releases. <https://mlflow.org/releases/>
41. <a id="ref-41"></a>OpenTelemetry semantic-conventions-genai v0.1.0 (2026-11-21). <https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0>
42. <a id="ref-42"></a>NAVER D2. <https://d2.naver.com/home>
