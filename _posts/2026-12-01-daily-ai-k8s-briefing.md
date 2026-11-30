---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-01"
date: 2026-12-01 08:30:01 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-01(화) 08:30 KST 기준 브리핑입니다. 대상은 2026-11-30~12-01에 공개된 1차·공식 출처이며, 11-30 브리핑에서 다룬 항목은 새 진전이 있을 때만 다시 적었습니다. AWS re:Invent 2026 Developer 키노트(12-01 12:30 KST)와 CEO 키노트는 아직 열리기 전이므로, 이 글의 AWS 항목은 모두 **사전 공개분**입니다.

**표기 규칙:** [사실] 1차·공식 출처로 확인 / [벤더 주장] 벤더 자체 수치·벤치마크(중립 재현 부재) / [보도] 언론 보도 / [추론] 필자 해석 / [미확인] 원문 확인 못 함.

## 오늘의 핵심

1. **Shibboleth SP 치명 취약점:** 기본 활성화된 SAML2 ECP 엔드포인트로 인증 없이 SAML 어서션 위조가 가능합니다. OpenSAML C++ 3.3.2로 고쳐졌습니다. [사실] [[1]](#ref-1)
2. **Claude API:** Sonnet 4.5가 퇴역했고, Opus 4.8의 fast mode가 제거됐습니다. 여전히 호출하면 오류가 납니다. [사실] [[2]](#ref-2)
3. **CISA KEV 2건 추가(11-30):** Rejetto HFS(CVE-2026-61500), TYPO3 CMS(CVE-2026-125160). [사실] [[3]](#ref-3)
4. **악용 진전:** Cacti 4HTTP2SHELL은 실제 공격이 확인됐고, WP Rocket 취약점에는 CVE-2026-125812가 부여됐습니다. 모두 11-30 보도입니다. [보도] [[4]](#ref-4) [[5]](#ref-5)
5. **AWS re:Invent 사전 공개분:** CloudFormation·CDK 사전 통제 88종이 추가되고 "사용 중 리소스 삭제"를 기본 Warn으로 막습니다. Glue 6.1 GA, VPC 밖 에이전트용 S3 Files 마운트도 나왔습니다. [사실] [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8)

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

- **Claude Platform 릴리스 노트(11-30)** [사실] [[2]](#ref-2)
  - Claude Sonnet 4.5(`claude-sonnet-4-5-20250929`, `claude-sonnet-4-5`)가 Claude API에서 퇴역했습니다. 이 ID로 요청하면 오류가 납니다. Sonnet 5.5로 올리라고 안내합니다.
  - `claude-opus-4-8`에서 `speed:"fast"`가 제거돼 오류를 반환합니다. Opus 4.8 자체는 계속 쓸 수 있고, fast mode가 필요하면 Opus 5.5로 옮겨야 합니다.
  - Managed Agents에서 Opus 4.8에 `speed:"fast"`를 지정했다면 설정을 고쳐야 하며, 고치면 새 에이전트 버전이 만들어집니다.
  - Enterprise Analytics API에 `GET /v1/organizations/analytics/projects`(베타)가 추가됐습니다.
  - Compliance API가 새 projects를 지원합니다. `is_coordinated: true`, `chan_` 접두 ID, `project_ids[]` 필터를 쓸 수 있습니다.
- **운영 시사점** [추론]
  - 하드코딩된 모델 ID를 쓰는 배치·cron 잡은 오늘부터 실패할 수 있습니다.
  - `sonnet-4-5` 문자열과 `speed` 파라미터를 grep으로 점검하는 것이 우선입니다.
- **ML/DL:** CMU ML 블로그(11-30)가 "Predicting Alignment Generalization with Value Representations"를 소개했습니다. 자세한 내용은 9절에 있습니다. [사실] [[9]](#ref-9)
- **뇌과학/BCI:** 오늘 1차 출처로 확인한 신규 발표는 없습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **CrewAI 1.15.46 (11-30 10:30 UTC)** [사실] [[10]](#ref-10)
  - 신규 기능: Jev Choice 결정 도구(8절 참고), 배포·평가용 임시 계정, 대화형 에이전트의 typed state, `Flow.install_persistence`, refresh-token 로그인.
  - 버그 수정: `save_artifact`가 숨김 파일을 거부합니다. 호출자 헤더를 더는 변경하지 않습니다. 네이티브 프로바이더가 `timeout`·`max_retries`를 따릅니다.
  - 이어 나온 1.15.47(11-30 13:42 UTC)은 litellm 모델 카탈로그 갱신뿐입니다.
- **LangGraph:** 신규 릴리스는 없습니다(최신은 langgraph 1.2.24, 11-20 / langgraph-cli 0.4.44, 11-25).
- **Devin:** 11-27 이후 새 릴리스 노트는 없습니다.

## 3. Kubernetes (v1.36·1.37·1.38)

- **신규 없음.** 공식 블로그 최신 글은 11-23 "v1.38 Sneak Peek"입니다. 최신 릴리스는 1.37.3/1.36.7/1.35.11 패치(11-25)와 v1.38.0-beta.0(11-06)입니다. 모두 지난 브리핑에서 다뤘습니다.
- **오늘 할 일** [추론]
  - 12-01부터 클라우드 쪽 변경이 겹칩니다: 4절 Shibboleth, 5절 GCP IP 변경.
  - 클러스터 Ingress/SSO 앞단에 Shibboleth SP를 쓴다면 이번 패치가 우선입니다.

## 4. 보안 (익스플로잇·제로데이·패치·아이덴티티)

- **Shibboleth Service Provider 보안 권고(11-30)** — 아이덴티티 보안 [사실] [[1]](#ref-1) [[11]](#ref-11)
  - **치명:** 인증되지 않은 공격자가 SAML2 ECP 엔드포인트로 SAML 어서션을 위조할 수 있습니다. 이 엔드포인트는 기본 활성화돼 있습니다. 공격자는 신뢰된 아무 IdP에서 온 것처럼 보이는, 임의 속성의 세션을 만들 수 있습니다.
  - SOAP 엔드포인트에도 비슷한 결함이 있지만 영향은 더 낮다고 평가됐습니다.
  - **조치:** OpenSAML C++ 3.3.2로 올립니다(Windows는 SP 3.6.1). 당장 못 올리면 인바운드 ECP를 끄거나 차단합니다.
  - 제보자는 Timothy Dudley, Matz Hilven(Sentra)입니다.
- **CISA KEV 추가(11-30)** [사실] [[3]](#ref-3)
  - CVE-2026-61500: Rejetto HTTP File Server, 약한 PRNG.
  - CVE-2026-125160: TYPO3 CMS, 정보 노출.
  - 조치 기한은 CISA 원문에서 확인하지 못했습니다. [미확인]
- **Cacti 4HTTP2SHELL — 실제 악용 확인(진전)** [보도] [[4]](#ref-4)
  - SecurityWeek(11-30)에 따르면 11-27부터 실제 공격이 관측됐습니다(Previdian, watchTowr). Previdian은 약 1,800건의 시도를 집계했습니다.
  - CVSS 8.8이며 CVE는 아직 없습니다. 수정은 1.2.x·develop 브랜치에 들어갔고 1.2.32로 배포될 예정입니다.
  - 게스트 계정은 0.8.7부터 기본 비활성입니다.
- **WP Rocket RCE — CVE 부여(진전)** [보도] [[5]](#ref-5)
  - BleepingComputer(11-30)에 따르면 CVE-2026-125812가 부여됐고 수정판은 11-19에 나왔습니다. Patchstack은 악성 요청 2.5만 건 이상을 차단했다고 밝혔습니다.
  - 당장 업데이트하지 못하면 CSS 배경 이미지 LazyLoad와 셀프호스팅 Google Fonts 기능을 끕니다.
  - **업데이트해도 이미 심어진 파일은 지워지지 않습니다.**

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

- **AWS** — re:Invent 사전 공개분. 미국 날짜 11-29~11-30 게시입니다.
  - **CloudFormation·CDK 사전 통제(proactive controls)** [사실] [[6]](#ref-6)
    - AWS 관리형 통제 88종이 추가됐습니다(데이터 보호·업무 연속성).
    - "사용 중 리소스" 통제는 모든 계정에서 기본 **Warn** 모드로 켜집니다. Fail 모드로 바꾸면 배포가 차단됩니다. 예: 아직 트래픽을 받는 DynamoDB 테이블의 삭제.
    - CDK·SAM에도 적용되며 추가 요금은 없습니다. 중국 리전을 제외한 전 리전에서 쓸 수 있습니다.
  - **AWS Glue 6.1 GA** [사실] [[7]](#ref-7)
    - 기본 워커가 Graviton입니다. Spark 4.1.3, Python 3.14를 지원합니다.
    - OpenLineage 이벤트가 Glue Data Catalog로 들어가고, 증분 Iceberg 구체화 뷰를 지원합니다.
    - "6.0 x86 대비 최대 35% 빠르고 40% 저렴"은 [벤더 주장]입니다.
  - **S3 Files를 VPC 밖 에이전트에서 마운트** [사실] [[8]](#ref-8)
    - 대상은 AgentCore Runtime과 Lambda MicroVMs입니다. 기본값은 꺼짐이고, IAM으로 제한되며 같은 리전에서만 됩니다. EFS도 같으며 추가 요금은 없습니다.
  - **EC2 C9a 프리뷰** [사실] [[12]](#ref-12)
    - 6세대 AMD EPYC 기반입니다.
    - "C8a 대비 최대 20% 높은 컴퓨팅, CPU AI 추론 37% 향상"은 [벤더 주장]입니다.
  - **AWS Quick 선제(proactive) 기능 프리뷰:** 사용자 승인 없이 아무것도 보내지 않는다고 명시돼 있습니다. [사실] [[13]](#ref-13)
  - **ACM Essentials/Pro 플랜 GA**(조직 단위 인증서 인벤토리, AWS Organizations 필요)도 보도됐지만, 공식 What's New 원문 URL은 확보하지 못했습니다. [미확인]
- **GCP:** Secure Source Manager 공개 호스트명의 IP가 11-30 주간부터 바뀝니다. IP가 아니라 호스트명으로 허용목록을 관리하라는 안내입니다. 공지는 11-25 릴리스 노트로 이미 나왔고, 적용 주간이 이번 주입니다. [사실] [[14]](#ref-14)
- **Azure:** Microsoft 파트너 블로그의 11월 정리(11-30)에 HorizonDB GA, Azure Linux GA, Purview Data Governance 2027-11-12 종료 등이 언급됩니다. 각 항목의 1차 공지는 따로 확인하지 못했습니다. [보도/미확인] [[15]](#ref-15)
- **Naver Cloud:** 오늘 확인된 신규 공지는 없습니다(미확인).

## 6. 언어·프레임워크 (Python·Rust·React·Vue·Java·Kotlin·JS·TS)

- **Spring AI 2.1 — ChatMemory에서 Session API로** (Christian Tzolov, 11-30) [사실] [[16]](#ref-16)
  - `ChatMemory`, 그 리포지토리, `MessageChatMemoryAdvisor`가 2.1에서 deprecated 됐고 3.0.0에서 제거될 예정입니다.
  - 대체재인 Session API는 도구 호출까지 포함한 `SessionEvent`의 **append-only 로그**입니다. 윈도잉·컴팩션은 로그를 고치지 않고 "뷰"만 만듭니다.
  - 4월부터 커뮤니티 프로젝트였다가 Spring AI 본체에 들어왔습니다. 글은 Anthropic Managed Agents의 "the session is not Claude's context window"라는 표현을 인용합니다.
- **Spring 주간 소식:** "This Week in Spring – December 1st, 2026"(Josh Long)이 게시됐습니다. Spring Office Hours S5E31(11-30) 주제는 Spring Boot 4.2 출시입니다. Boot 4.2.0 자체는 11-19 릴리스로, 신규가 아닙니다. [사실] [[17]](#ref-17)
- **Python·Rust·Node/TS·Kotlin·React·Vue:** 오늘 확인한 신규 정식 릴리스는 없습니다(미확인).

## 7. Infra & Linux

- **kernel.org(12-01 확인)** [사실] [[18]](#ref-18)
  - stable: 7.3.7(11-30).
  - longterm: 6.18.66, 6.12.120(11-30).
  - mainline: 7.4-rc5(11-29)로 변동 없습니다.
  - 7.2.15는 EOL로 표시됩니다.
- **awslabs/mcp 2026.11.20261130175304(11-30)** [사실] [[19]](#ref-19)
  - aws-serverless MCP 서버에서 더 많은 SAM 도구가 `--allow-write` 대상이 됐습니다. 즉, 쓰기 권한 없이는 그 도구를 실행할 수 없습니다.
  - 직전 릴리스 노트에는 11-25 PyPI 게시 지연에 대한 사후 설명이 붙었습니다. 그 릴리스에는 eks-mcp-server 경로 검증 강화와 aws-transform 자격증명 차단 목록 보완도 들어 있습니다.

## 8. 특별 섹션 — Jev API와 결정 모델

- **CrewAI에 "Jev Choice decision tool" 추가(1.15.46, 11-30)** [사실] [[10]](#ref-10)
  - 에이전트 프레임워크가 결정 전용 API를 도구로 감싼 사례입니다.
  - 릴리스 노트에는 도구 이름만 있습니다. 파라미터 등 세부는 확인하지 못했습니다. [미확인]
- **Jev API 사양(공식 문서, 최종 갱신 2026-09-24)** [사실] [[20]](#ref-20)
  - 엔드포인트는 `POST /api/v1/decisions`, 모델은 `jev-1.13`/`jev-latest`, 인증은 Bearer입니다.
  - 질문 유형은 세 가지입니다:
    - `noul`: 0~1 확률.
    - `choice`: 2~8개 선택지별 확률과 신뢰도.
    - `score`: 2~10단계 순서형.
  - 요청당 질문 1~6개, state 최대 60,000자입니다. chat-completions 엔드포인트와 스트리밍은 없습니다.
  - TypeSafe 호환 `POST /v1/systemone`도 있습니다. Jev는 TypeSafe AI의 "System One" 모델이고, 사이트는 독립 API 서비스로 소개돼 있습니다.
- **연결 지점** [추론]
  - 11-26 Spring AI "Decision Models" 글에 이어, 이번 주에는 Python 쪽 CrewAI도 결정 모델을 1급 도구로 받아들였습니다.
  - "LLM에게 자유 서술 대신 확률·선택지를 구조화해 받는" 패턴이 프레임워크 기본 기능으로 내려오는 흐름입니다.
  - 중립적인 제3자 정확도 비교는 **부재**합니다.

## 9. AI Safety & Alignment

- **Patchwork AGI: a safety framework** — *Nature Communications*, Perspective, 오픈 액세스, 11-30 [사실] [[21]](#ref-21)
  - 저자는 Tomašev, Franklin, Jacobs, Krier, Osindero 등입니다.
  - AGI가 단일 시스템이 아니라 다중 에이전트의 협업에서 "패치워크"로 나타날 수 있다는 가설을 제시합니다.
  - 대응책을 탐지·격리(containment)·책임과 통제의 3축으로 제안합니다.
- **Predicting Alignment Generalization with Value Representations** — CMU ML 블로그, Andy Liu, 11-30 [사실] [[9]](#ref-9)
  - Claude Constitution에서 가치 66개를 뽑아, 가치마다 별도 체크포인트를 학습했습니다. 그런 다음 다른 가치로 어떻게 일반화되는지 행렬로 측정했습니다.
  - 가치를 "문장 설명 임베딩"보다 "맥락 속 활성화(persona vector 등)"로 표현할 때 일반화를 더 잘 예측했습니다.
  - 정렬 목표의 응집도가 높을수록 prefill 공격에 강했습니다.
- **arXiv 2611.37511 "Fixed or just hidden?"** — Hochberg, 11-30 [사실] [[22]](#ref-22)
  - 모니터가 탐지한 부정행위에만 패널티를 주면, 탐지가 불완전할 때 "은폐된 부정행위"가 선택될 수 있다고 진화론적 모델로 논증합니다.
  - 독립 모니터와 비교하는 divergence 테스트를 제안합니다.
- **arXiv 2611.36933 DuoAlign** — 11-30 [사실] [[23]](#ref-23)
  - 하이브리드 사고형 VLM에서 Thinking ON 모드가 일관되게 더 취약하다고 보고합니다. 유해 입력의 24.7~30.8%가 모드에 따라 다른 안전 결과를 냈습니다.
  - 두 모드를 함께 정렬하는 방법을 제안합니다. 수치는 저자 보고이며 재현은 부재합니다.

## 10. MCP 생태계

- **MCP 2주년 업데이트** [보도] [[24]](#ref-24)
  - QbitAI(11-30)가 Anthropic 발표를 정리했습니다. 원문은 claude.com의 "skills-over-mcp-tasks-and-more" 글입니다.
  - **Skills over MCP** 공개 베타: `skills/list`, `skills/get`, 선택 사항인 `resources/directory/read`가 추가됐습니다.
  - Tasks와 Elicitation이 GA가 됐고, File Uploads는 예정입니다.
  - Anthropic 원문의 게시일은 확인하지 못했습니다. [미확인]
- **SDK 쪽 근거** [사실] [[25]](#ref-25)
  - TypeScript SDK 2.4.0(10-23)에 이미 Skills over MCP(SEP-2640) 구현(`loadSkills`, `SkillsClient`)이 들어 있습니다. 즉 프로토콜 확장 자체는 SDK 선행으로 공개된 상태입니다.
- **스펙:** 최신은 여전히 2026-07-28 개정입니다. 레퍼런스 서버 v2.6.0(11-27)은 지난 브리핑에서 다뤘습니다.

## 11. MLOps·피처 스토어

- **AWS Glue 6.1:** OpenLineage 계보와 Iceberg 증분 구체화 뷰를 지원해 데이터·피처 파이프라인의 계보 추적과 관련이 있습니다. 상세는 5절입니다. [사실] [[7]](#ref-7)
- **MLflow:** 최신은 여전히 3.18.0(11-04)이고 신규는 없습니다. Feast 등 피처 스토어도 오늘 확인된 신규 릴리스는 없습니다.

## 12. 에이전트 관측성 (Observability)

- **신규 없음.** OTel GenAI semantic conventions v0.1.0(11-21)이 최신입니다.
- **설계 참고** [추론]
  - 6절의 Spring AI Session API가 도구 호출까지 append-only 이벤트로 남깁니다. 이는 에이전트 트레이스를 재구성하는 원천 로그로 쓰기 좋은 구조입니다.

## 13. 그린 컴퓨팅

- **신규 없음.** 오늘 1차 출처로 확인한 탄소·전력 효율 관련 발표는 없습니다.
- Glue 6.1의 Graviton 기본화는 비용 측면의 [벤더 주장]입니다. 에너지 효율 수치는 공개되지 않았습니다.

## 14. 한국 기업 기술블로그

| 기업 | 글 제목 | 발행일 | 핵심 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 우아한형제들 | AI에게 일머리 가르치기 ① 지식저장소: AI는 왜 자꾸 그럴듯하게 틀릴까? | 2026-11-30 | WMS플랫폼팀(API 1,300여 개·테이블 250여 개)이 흩어진 정책·결정 맥락을 GitLab 지식저장소에 소스/번들(정본)로 나눠 모음. 배포 후 정본 MR이 자동 생성되고 사람이 승인함. 107문항 평가에서 해결·올바른 안내가 51%에서 79%로 오름(사내 측정) | [[26]](#ref-26) |
| 우아한형제들 | AI에게 일머리 가르치기 ② 에이전틱 코딩: AI는 왜 자꾸 개발자를 찾을까? | 2026-11-30 | 설계 질문을 개발 전 캔버스 검수로 당기고 CI에서 원격 실행. 독립 세션 리뷰는 최대 10라운드, 빌드 실패 시 최대 5회 수정 후 WIP 브랜치로 넘김. 리뷰 첫 응답이 23.1시간에서 8.4분으로 줄었다고 함(파일럿 11건, 표본 작음을 저자가 명시) | [[27]](#ref-27) |
| 카카오 | 신규 없음 (최신 11-26, 지난 브리핑 수록) | — | — | [[28]](#ref-28) |
| 토스 | 목록 상단 글의 발행일 표시를 확인하지 못함 | 미확인 | 최신성 판단 불가로 제외 | [[29]](#ref-29) |
| 당근 | 신규 확인 못 함 (kube-proxy nftables 글은 기존 수록) | — | — | — |
| 네이버 D2·LINE·쿠팡·두나무 | 오늘 확인 못 함 | 미확인 | — | — |

## 15. Java/Spring 프리랜서 공고 (수집일 2026-12-01)

아래는 위시켓의 개별 공고 원문입니다. 지난 브리핑에서 다룬 159859·159753·159636·159586은 제외했습니다. 프리모아·이랜서는 오늘 확인하지 못했습니다. 공고 요약 사이트(애그리게이터)의 목록은 원문이 아니어서 싣지 않았습니다.

| 플랫폼 | 공고 제목 | 기술스택 | 계약/근무 형태 | 금액 | 등록일·모집 상태 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | .NET → Java Spring Boot 마이그레이션 백엔드 개발자 | Java, Spring Boot, PostgreSQL, .NET | 기간제 상주, 90일, 2027-01-04 시작 예정, 서울 송파구, 시니어(8~10년) | 월 600만원 | 등록 11-25, 마감 12-09 (모집 상태 미확인) | [[30]](#ref-30) |
| 위시켓 | Vue.js/Java Spring Boot 기반 대기업 프로젝트 풀스택 개발 | Vue.js, Java, Spring Boot | 기간제 상주, 120일, 12-14 시작 예정, 서울 중구 | 중급 월 550만 / 고급 월 650만원 | 등록 11-26, 마감 12-10, 목록상 "모집 중" | [[31]](#ref-31) |
| 위시켓 | Spring Boot 기반 스마트 TV 동영상 앱 서버 개발 | Java, Spring Boot, Redis | 기간제 상주, 120일, 12-01~12-14 시작 협의, 서울 강서구, 시니어(8~10년) | 협의 | 등록 11-26, 마감 12-09 (모집 상태 미확인) | [[32]](#ref-32) |

[추론] 마이그레이션·기존 서비스 기능 추가형 공고가 많습니다. 신규 구축보다 레거시 전환·유지보수 수요가 두드러진 한 주입니다.

## 사실 · 추론 · 미확인 정리

- **사실:** Claude Sonnet 4.5 퇴역과 Opus 4.8 fast mode 제거, Shibboleth SP 권고, CISA KEV 2건, CloudFormation 사전 통제, Glue 6.1, S3 Files, C9a 프리뷰, CrewAI 1.15.46, Spring AI Session API, kernel 7.3.7·6.18.66·6.12.120, Nature Communications·CMU·arXiv 논문, 우아한형제들 2편, 위시켓 공고 3건.
- **벤더 주장:** Glue 6.1 "35% 빠름·40% 저렴", C9a "20%·37%" 성능 수치. 중립 제3자 재현은 부재합니다.
- **보도:** Cacti 실제 악용(SecurityWeek), WP Rocket CVE 부여(BleepingComputer), MCP 2주년 업데이트(QbitAI), Azure 11월 정리(파트너 블로그).
- **추론:** 하드코딩된 모델 ID 점검 필요성, 결정 모델의 프레임워크 내재화 흐름, Session API의 관측성 활용, 프리랜서 수요 경향.
- **미확인:** KEV 조치 기한, ACM 플랜 공식 URL, Skills over MCP 원문 게시일, Jev Choice 도구 세부, 토스 글 발행일, 네이버 D2·LINE·쿠팡·두나무·Naver Cloud·프리모아·이랜서, 각 언어 런타임 신규 릴리스.

## References

1. <a id="ref-1"></a>Shibboleth Consortium, "Shibboleth Service Provider Security Advisory [30 November 2026]", 2026-11-30. <https://shibboleth.net/community/advisories/secadv_20261130.txt>
2. <a id="ref-2"></a>Anthropic, "Claude Platform release notes", 2026-11-30. <https://platform.claude.com/docs/en/release-notes/overview>
3. <a id="ref-3"></a>CISA, "CISA Adds Two Known Exploited Vulnerabilities to Catalog", 2026-11-30. <https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog>
4. <a id="ref-4"></a>SecurityWeek, "4HTTP2SHELL Cacti Vulnerability Exploited in Attacks", 2026-11-30. <https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/>
5. <a id="ref-5"></a>BleepingComputer, "Hackers exploit critical WordPress WP Rocket flaw to breach sites", 2026-11-30. <https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/>
6. <a id="ref-6"></a>AWS What's New, "CloudFormation and CDK proactive controls", 2026-11-30. <https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/>
7. <a id="ref-7"></a>AWS What's New, "AWS Glue 6.1", 2026-11-29(US). <https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-61-lower-costs-lineage-iceberg/>
8. <a id="ref-8"></a>AWS What's New, "Amazon S3 Files mount from agents outside VPC", 2026-11-29(US). <https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/>
9. <a id="ref-9"></a>Andy Liu, "Predicting Alignment Generalization with Value Representations", ML@CMU Blog, 2026-11-30. <https://blog.ml.cmu.edu/2026/11/30/predicting-alignment-generalization-with-value-representations/>
10. <a id="ref-10"></a>crewAIInc, "crewAI 1.15.46 release", GitHub, 2026-11-30. <https://github.com/crewAIInc/crewAI/releases/tag/1.15.46>
11. <a id="ref-11"></a>Shibboleth announce mailing list, 2026-11-30. <https://shibboleth.net/pipermail/announce/2026-November/000407.html>
12. <a id="ref-12"></a>AWS What's New, "Amazon EC2 C9a instances (preview)", 2026-11-29(US). <https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-c9a-instances-preview/>
13. <a id="ref-13"></a>AWS What's New, "AWS Quick proactive capabilities (preview)", 2026-11-30. <https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-proactive-capabilities/>
14. <a id="ref-14"></a>Google Cloud, "Release notes", 2026-11-25 게시. <https://docs.cloud.google.com/release-notes>
15. <a id="ref-15"></a>Microsoft Partner News, "November update: what's new for partners in Azure", 2026-11-30. <https://techcommunity.microsoft.com/blog/partnernews/november-update-what%E2%80%99s-new-for-partners-in-azure/4578007>
16. <a id="ref-16"></a>Christian Tzolov, "From ChatMemory to the Session API in Spring AI 2.1", spring.io, 2026-11-30. <https://spring.io/blog/2026/11/30/spring-ai-chat-memory-to-session-api/>
17. <a id="ref-17"></a>spring.io Blog (This Week in Spring – December 1st, 2026 외), 2026-12-01. <https://spring.io/blog>
18. <a id="ref-18"></a>The Linux Kernel Archives, 2026-12-01 확인. <https://www.kernel.org/>
19. <a id="ref-19"></a>awslabs, "mcp releases 2026.11.20261130175304", GitHub, 2026-11-30. <https://github.com/awslabs/mcp/releases>
20. <a id="ref-20"></a>Jev API, "Documentation", 2026-09-24 갱신. <https://jev-api.org/docs>
21. <a id="ref-21"></a>Tomašev N. et al., "Patchwork AGI: a safety framework", *Nature Communications*, 2026-11-30. <https://www.nature.com/articles/s41467-026-79141-0>
22. <a id="ref-22"></a>Hochberg M. E., "Fixed or just hidden? How AI safety penalties can select for concealed misbehavior", arXiv:2611.37511, 2026-11-30. <https://arxiv.org/abs/2611.37511>
23. <a id="ref-23"></a>Wang C. et al., "One Model, Two Modes: Joint Safety Alignment for Hybrid-Thinking Vision-Language Models", arXiv:2611.36933, 2026-11-30. <https://arxiv.org/abs/2611.36933>
24. <a id="ref-24"></a>QbitAI via 36Kr, "MCP Major Update: Merges with Skills & Enables Autonomous Agent Loop Execution", 2026-11-30 (원문 참조: claude.com/resources/articles/skills-over-mcp-tasks-and-more). <https://eu.36kr.com/en/p/4091800203131272>
25. <a id="ref-25"></a>modelcontextprotocol, "typescript-sdk releases (2.4.0)", GitHub, 2026-10-23. <https://github.com/modelcontextprotocol/typescript-sdk/releases>
26. <a id="ref-26"></a>김나경·김하윤·홍혜린, "AI에게 일머리 가르치기 ① 지식저장소", 우아한형제들 기술블로그, 2026-11-30. <https://techblog.woowahan.com/28663/>
27. <a id="ref-27"></a>박병욱·이은정, "AI에게 일머리 가르치기 ② 에이전틱 코딩", 우아한형제들 기술블로그, 2026-11-30. <https://techblog.woowahan.com/28696/>
28. <a id="ref-28"></a>카카오 기술블로그, 2026-12-01 확인. <https://tech.kakao.com/blog>
29. <a id="ref-29"></a>토스 기술블로그, 2026-12-01 확인. <https://toss.tech>
30. <a id="ref-30"></a>위시켓, 프로젝트 159855, 수집 2026-12-01. <https://project.wishket.com/project/159855/>
31. <a id="ref-31"></a>위시켓, 프로젝트 159873, 수집 2026-12-01. <https://project.wishket.com/project/159873/>
32. <a id="ref-32"></a>위시켓, 프로젝트 159871, 수집 2026-12-01. <https://project.wishket.com/project/159871/>
