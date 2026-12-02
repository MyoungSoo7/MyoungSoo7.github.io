---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-03"
date: 2026-12-03 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-03(목) 아침 브리핑입니다. 수집 기준은 2026-12-01~12-02(현지 시각) 공개분이고, 전날(12-02) 브리핑에 실린 항목은 새 진전이 있을 때만 다시 다룹니다.

**표기 규칙** — **[사실]** 1차·공식 출처로 확인 / **[벤더 주장]** 벤더 자체 수치·벤치마크(중립 재현 여부 명시) / **[추론]** 필자의 해석 / **[미확인]** 원문을 확인하지 못했거나 아직 나오지 않은 것. 모든 항목은 본문 링크와 글 끝 References로 원문을 밝힙니다.

## 오늘의 핵심

- **Claude, 고객 데이터센터에서 돈다.** 12-02 브리핑에서 "AWS 원문 미확인"으로 남겨 둔 온프레미스 Claude 보도가 AWS 공식 발표로 확인됐습니다. AWS AI Factories 안에서 Bedrock을 통해 Claude를 고객 데이터센터에서 추론합니다 [[1]](#ref-1) [[2]](#ref-2).
- **Anthropic, 범용 오라클 없이 로직 버그 찾기.** 과거 로직 버그 21건 벤치마크에서 Claude Code 에이전트 리뷰가 힌트 없이 11건을 다시 찾았고, 같은 조건의 퍼징·기호 실행 방식은 0건이었습니다 [[3]](#ref-3).
- **Kubernetes 공식 블로그: CPU 사용률 대신 PSI를 보라.** 두 실행이 똑같이 2001m CPU를 썼는데 CPU pressure는 0.33%와 99.63%로 갈렸습니다 [[6]](#ref-6).
- **AWS re:Invent Data & AI 키노트.** Aurora 데이터베이스 브랜칭(프리뷰), DuckDB 기반 Athena(프리뷰), AWS Ops Agent의 코드 변경 위험 분석 GA가 나왔습니다 [[9]](#ref-9) [[10]](#ref-10).

---

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

### Anthropic — Claude 사용자 2,000명 대상 웰빙 연구 (12-02)
- **[사실]** 2026년 3월에 약 2,000명을 설문하고 9월에 624명을 추적 조사한 관찰 연구입니다. 목적을 갖고(intentional) 쓰는 사용 방식은 더 높은 웰빙과 연관됐지만, Claude.ai 사용량 자체는 웰빙과 거의 관계가 없었습니다 [[4]](#ref-4).
- **[사실]** 자기 역량(capabilities) 평균 점수는 4.21에서 4.12로 내려갔고, 18~24세에서는 0.27 떨어졌습니다. 참가자의 80%는 AI에 대해 전반적으로 긍정적이었습니다 [[4]](#ref-4).
- **[사실]** Anthropic 스스로 밝힌 한계는 세 가지입니다. 상관관계일 뿐 인과가 아니고, 표본 선택 편향이 있으며, 비교군이 없습니다 [[4]](#ref-4).
- **[추론]** 중립 제3자의 재현 연구는 아직 **부재**합니다. 젊은 층의 역량 점수 하락은 후속 연구로 확인해야 할 신호로 읽는 편이 맞습니다.

### Google — Gemini 4 Live / Gemini 4 Live Translate (12-02)
- **[사실]** 70개 이상 언어와 2,000개 이상 음성을 지원하고, 생성 음성에는 SynthID 워터마크가 붙습니다. 인텔리전트 아이웨어는 12-10 판매를 시작하며 미국과 한국에서 먼저 출시됩니다 [[5]](#ref-5).
- **[벤더 주장]** 첫 오디오까지 걸리는 시간이 3배 넘게 빨라져 0.39초라고 합니다. Tau Voice v2 점수는 79.6%로, 이전의 65.1%보다 높다고 밝혔습니다. 모두 Google 자체 측정이고 중립 재현은 **부재**합니다 [[5]](#ref-5).

### 뇌과학/BCI
- 12-01~12-02에 1차 출처로 확인한 신규 항목은 없습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실] CrewAI 1.15.48 (12-02)** [[7]](#ref-7)
  - 여러 턴에 걸쳐 도구 호출과 결과를 유지합니다.
  - 지정한 도구는 실행 전에 턴을 멈추고 승인을 받습니다.
  - `load_skill`이 참조 파일을 읽을 수 있습니다.
  - MCP HTTP 요청에 `httpx.Auth` 서명을 붙입니다.
  - 경로 순회(path traversal) 판정을 `..` 세그먼트로 좁혀 고쳤습니다.
  - GHSA-3qgw-g8j9-rcg4 대응으로 semver를 3.1.3 이상으로 올렸습니다.
- **[사실] LangGraph.js (12-01)** — `@langchain/langgraph` 1.7.6과 `langgraph-checkpoint-postgres` 1.2.0이 나왔습니다. 후자에는 `PostgresSaver.prune`이 추가돼 `keep_latest`와 `delete` 전략으로 체크포인트를 정리할 수 있습니다 [[8]](#ref-8).
- **Devin** — 12-01~12-02 공식 채널에서 새 발표를 확인하지 못했습니다.
- **[추론]** CrewAI의 "실행 전 승인"과 LangGraph의 체크포인트 정리는 둘 다 장기 실행 에이전트를 운영할 때 필요한 기능입니다. 프레임워크 경쟁의 중심이 기능 수에서 운영성으로 옮겨 가고 있습니다.

## 3. Kubernetes (v1.36/1.37 기능·가이드)

### PSI로 리소스 경합 진단하기 (kubernetes.io 블로그, 12-01)
- **[사실]** PSI(Pressure Stall Information) 지표는 v1.36부터 stable입니다 [[6]](#ref-6).
- **[사실]** 글의 실험에서 실행 A와 B는 둘 다 2001m CPU를 썼지만 CPU pressure는 0.33%와 99.63%였습니다. 500m limit을 건 실행 C는 75.23% pressure와 1905번의 throttled period를 기록했습니다 [[6]](#ref-6).
- **[사실]** 지표를 읽는 경로는 두 가지입니다. kubelet Summary API의 `.node.cpu.psi`와 cAdvisor의 `container_pressure_cpu_waiting_seconds_total`입니다 [[6]](#ref-6).
- **[추론] 운영 가이드.** HPA나 알림을 CPU 사용률만으로 걸어 두었다면, 같은 사용률에서도 대기 시간이 크게 다를 수 있습니다. 지연에 민감한 워크로드는 PSI waiting 비율을 함께 보고, limit 때문에 throttle되는지(실행 C 유형)도 따로 확인하는 편이 좋습니다.

### 일정
- **[사실]** v1.38은 12-16 릴리스 예정이고 sneak peek은 11-23에 나왔습니다. kube-proxy IPVS 모드 제거 일정은 11-16 글에 있습니다. 둘 다 이전에 공개된 내용이라 "최신"은 아닙니다.

## 4. 보안 (익스플로잇·제로데이·패치·아이덴티티)

- **[사실] 오늘 기한.** HFS CVE-2026-61500의 미 연방기관 조치 기한이 오늘(12-03)입니다. LiteLLM CVE-2026-40217은 어제(12-02)가 기한이었습니다. 두 항목 모두 이전 브리핑에서 다뤘고, 이번에는 기한 도래만 알립니다 [[11]](#ref-11).
- **[미확인]** 12-01~12-02 사이 CISA KEV의 신규 추가는 확인하지 못했습니다(수집 시점의 카탈로그 버전은 2026.11.30). 정확한 상태는 CISA 원문에서 직접 확인하시기 바랍니다 [[11]](#ref-11).
- **[사실] 방어 연구 — Anthropic Frontier Red Team "Finding logic bugs without general-purpose bug oracles" (12-02)** [[3]](#ref-3)
  - 저자는 Fleischer, Matrosov, Carlini, Nasr입니다.
  - 과거 로직 버그 21건 벤치마크에서 Claude Code 에이전트 리뷰가 힌트 없이 11건을 다시 찾았습니다. 같은 조건에서 퍼징과 기호 실행 방식은 0건이었습니다.
  - Caliptra, macOS, eBPF, Rust 컴파일러에서 새 버그를 찾았습니다.
  - 권고는 "방어자는 에이전트 코드 리뷰와 비형식적 정확성 증명부터 시작하라"입니다.
  - 벤치마크 설계와 수치는 Anthropic 자체 것이며, 중립 재현은 **부재**합니다.
- **[사실]** CrewAI 1.15.48의 경로 순회 수정과 의존성 보안 권고(GHSA) 대응은 2절에 정리했습니다 [[7]](#ref-7).

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

### AWS
- **[사실] 온프레미스 Claude (12-02)** — 12-02 브리핑의 미확인 항목에 대한 새 진전입니다. [[1]](#ref-1) [[2]](#ref-2)
  - Claude가 AWS AI Factories 안에서 Bedrock을 통해 제공되고, 추론은 고객 자체 데이터센터에서 이뤄집니다.
  - Nitro v7로 Zero Operator Access를 제공합니다.
  - 공개된 고객은 Akbank, Forlex, Petrobras입니다.
  - AWS What's New에 따르면 AI Factories에서 OpenAI 모델도 제공되며, 모델별 제공 지역은 다릅니다.
- **[사실] Data & AI 키노트 (12-02)** [[9]](#ref-9)
  - Aurora: PostgreSQL 데이터베이스 브랜칭(프리뷰), 데이터 그룹(프리뷰, 클러스터당 1,000개 이상, 그룹별 암호화 키), 데이터베이스 클러스터 그룹(프리뷰, Aurora MySQL), Aurora PostgreSQL→S3 Tables(Iceberg) 연동(프리뷰).
  - Athena: DuckDB 기반 엔진(프리뷰). **[벤더 주장]** "최대 2배 빠르고 최대 50% 저렴"하다고 했지만 중립 재현은 **부재**합니다.
  - DuckDB Scales(프리뷰)는 2027년에 오픈소스로 공개할 예정입니다. EMR과 Redshift에도 DuckDB가 들어옵니다.
  - AWS Context: 컨텍스트 그래프 생성·저장이 무료입니다. 온톨로지와 Snowflake·Databricks 카탈로그 연동은 프리뷰이고, "Context for code"는 내년 초 예정입니다.
- **[사실] AWS Ops Agent(구 DevOps Agent)** — 코드 변경 위험 분석이 GA됐습니다 [[10]](#ref-10).

### GCP
- **[사실]** API Gateway 릴리스 노트(12-02)에 `google/skills` 저장소의 에이전트 스킬이 추가됐습니다. REST API를 MCP 도구로 노출하는 기능도 포함되며, 이 기능은 Preview입니다 [[12]](#ref-12).
- TPU 8tx/8i Max와 GKE dynamic slicing GA는 11-09 발표라 최신이 아닙니다.

### Azure·Naver Cloud
- 12-01~12-02 공식 채널에서 새로 확인한 항목은 없습니다.

## 6. 언어 (Python·Rust·React·Vue·Java·Kotlin·JS·TS)

- **[사실] Spring AI** — "From ChatMemory to the Session API in Spring AI 2.1"(Tzolov, 11-30)에 따르면 `ChatMemory`는 deprecated이고 3.0.0에서 제거됩니다. 11-30 글이라 최신은 아닙니다 [[13]](#ref-13).
- **[사실]** Spring AI 2.1.0 GA 노트(11-20)에 따르면 12월 초에 Spring AI Agent 프로젝트가 Spring Projects Experimental에서 인큐베이팅을 시작합니다. 12월에 나올 2.1.1에는 STDIO와 WebClient MCP 트랜스포트가 들어갑니다 [[14]](#ref-14).
- Python, Rust, Node.js, TypeScript, React, Vue, Kotlin은 12-01~12-02에 1차 출처로 확인한 신규 릴리스가 없습니다.

## 7. 인프라·리눅스

- **[사실]** PSI 지표는 커널 기능을 kubelet이 노출하는 것입니다. 노드 운영 관점의 진단 방법은 3절을 참고하십시오 [[6]](#ref-6).
- 커널 메인라인과 배포판에서 12-01~12-02에 새로 확인한 항목은 없습니다. 5.15와 5.10 EOL은 12-02 브리핑에서 다뤘습니다.

## 8. 특별 섹션 — Jev API와 결정 모델

- **[미확인]** Spring 팀은 Spring AI 후속 발표를 "this Thursday, December 3"(미국 시각)에 하겠다고 예고했습니다. 이 글을 쓰는 시점(한국 12-03 오전)에는 아직 나오지 않았습니다. 12-02에 다룬 Spring AI 2.1의 `DecisionModel`과 이어지는 내용인지는 발표 후에 확인해야 합니다 [[14]](#ref-14).
- **[미확인]** AWS Korea의 "Decision Model로 RAG 파이프라인 최적화하기"(12-02) 글은 애그리게이터에서만 봤고 aws.amazon.com 원문은 확인하지 못했습니다. 그래서 내용을 인용하지 않습니다.
- Jev API 자체의 새 공식 발표는 12-01~12-02에 없었습니다.
- **[추론]** 결정 모델을 에이전트 런타임에 넣는 흐름(Spring AI `DecisionModel`, 에이전트 실행 전 승인 게이트)이 여러 프레임워크에서 동시에 보입니다. Jev API를 도입할 계획이라면 "모델 출력 → 결정 → 승인 → 실행"의 경계를 어디에 둘지 먼저 정해 두는 편이 좋습니다.

## 9. AI Safety & Alignment

- **[사실]** Anthropic 웰빙 연구(1절)와 로직 버그 연구(4절)가 이번 주기의 1차 안전 관련 공개물입니다 [[3]](#ref-3) [[4]](#ref-4).
- **[추론]** 로직 버그 연구는 같은 역량이 공격에도 쓰일 수 있는 이중 용도 연구입니다. 공격자보다 먼저 방어자가 에이전트 리뷰를 쓰라는 권고는 Anthropic의 기존 Frontier Red Team 방향과 일치합니다.
- 12-02에 다룬 Redwood Research 사보타주 글과 arXiv 두 편 이후, 12-02 하루에 새로 확인한 정렬 논문은 없습니다.

## 10. MCP 생태계

- **[사실] n8n — Skills over MCP 지원 프리뷰 (12-02)** — SEP-2640 기반이며, 이 확장은 Beta입니다 [[15]](#ref-15).
- **[사실]** Google API Gateway가 REST API를 MCP 도구로 노출하는 스킬을 Preview로 내놨습니다(5절) [[12]](#ref-12).
- **[사실] 사양 일정** — 다음 사양 릴리스 목표는 2027-03-30입니다. 앞서 잡았던 2026년 12월 목표를 대신하는 일정으로, 11-16에 갱신된 로드맵에 있습니다. 이전에 공개된 내용입니다 [[16]](#ref-16).
- **[추론]** n8n과 Google이 같은 주에 "스킬을 MCP로" 노출하는 기능을 냈습니다. MCP가 도구 목록에서 스킬 패키지 배포로 범위를 넓히고 있지만, 해당 SEP가 아직 Beta여서 사양이 바뀔 수 있다는 점은 감안해야 합니다.

## 11. MLOps·피처 스토어

- **[사실]** AWS가 Aurora PostgreSQL→S3 Tables(Iceberg) 연동과 DuckDB 기반 Athena를 프리뷰로 냈습니다. 피처 파이프라인을 운영 DB에서 레이크하우스로 옮기는 비용을 줄이는 방향입니다(5절) [[9]](#ref-9).
- Feast 0.68.0과 MLflow 3.18.0은 12-02 브리핑에서 다뤘고, 그 뒤 새 릴리스는 확인하지 못했습니다.

## 12. 에이전트 관측성

- **[사실]** CrewAI 1.15.48은 턴 사이에 도구 호출과 결과를 유지합니다. LangGraph.js 체크포인트에는 정리(prune) API가 생겼습니다. 둘 다 실행 이력 추적에 직접 영향을 줍니다 [[7]](#ref-7) [[8]](#ref-8).
- **[사실]** AWS Ops Agent의 코드 변경 위험 분석 GA는 배포 전 단계의 관측성 항목입니다 [[10]](#ref-10).
- OTel GenAI semconv v0.1.0은 12-02에 다뤘고, 그 뒤 새 진전은 없습니다.

## 13. 그린 컴퓨팅

- 12-01~12-02 1차 출처에서 새로 확인한 항목은 없습니다.
- **[추론]** PSI로 실제 경합을 측정해 CPU limit과 요청량을 조정하면 과잉 프로비저닝을 줄일 수 있습니다. 이것이 클러스터 차원에서 효율을 올리는 가장 손쉬운 방법이지만, 전력 절감 효과를 수치로 보고한 1차 자료는 **부재**합니다.

## 14. 한국 기업 기술블로그

| 기업 | 글 제목 | 발행일 | 핵심 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 당근 | Slipper: 에이전트로 모바일 앱을 디버깅하고 테스트하기 (Luke) | 2026-11-30 | 맥 앱이자 MCP 서버입니다. 에이전트에게 Android·iOS 기기의 화면 텍스트, 네트워크, 이벤트, 로그, 앱 데이터를 주고 기기 조작을 허용합니다. 화면 읽기는 OS 기본 도구의 2초 이상에서 수십 ms로 줄었고, 결과 판정은 서버가 로그와 대조해 통과·실패·판정 불가로 돌려줍니다. 도구 설명 총량은 45,000자로 제한합니다. **[회사 주장]** 스크린샷 방식보다 토큰과 시간이 각각 30% 넘게 줄었다고 하나, 측정 조건은 원문에 없습니다. | [원문](https://medium.com/daangn/slipper-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8%EB%A1%9C-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EC%95%B1%EC%9D%84-%EB%94%94%EB%B2%84%EA%B9%85%ED%95%98%EA%B3%A0-%ED%85%8C%EC%8A%A4%ED%8A%B8%ED%95%98%EA%B8%B0-042a562b9938) |
| LINE (LY) | 수동 모니터링을 줄이는 유사 텍스트 필터: MinHash 기반 검색부터 k-NN 분류까지 | 2026-11-30 | 콘텐츠 검수 파이프라인입니다. OpenSearch MinHash로 후보를 최대 30개 찾고, 정확한 Jaccard 유사도로 재순위화한 뒤, 5-NN으로 정책을 분류합니다. 모델을 따로 학습하지 않습니다. 반복 패턴(도배) 때문에 생긴 거짓 양성은 로그 변환을 적용한 가중 Jaccard로 보정했습니다. **[회사 주장]** 유사도 0.7 기준에서 R@30은 대체로 95% 이상, Hit@30은 99% 이상입니다. | [원문](https://techblog.lycorp.co.jp/ko/similar-text-filter-minhash-knn) |

- 우아한형제들의 최신 글은 여전히 12-01 글(12-02 브리핑에서 다룸)입니다.
- 네이버 D2, 카카오, 쿠팡, 토스, 두나무는 12-01~12-02에 새 기술 글을 확인하지 못했습니다.
- 두 글 모두 11-30 발행이라 엄밀히 "최신"은 아니지만, 이전 브리핑에서 다루지 않아 이번에 실었습니다.

## 15. Java/Spring 프리랜서 공고 (수집일 2026-12-03)

| 플랫폼 | 공고 제목 | 기술스택 | 계약/근무 형태 | 금액 | 등록일·모집 상태 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | 신세계라이브쇼핑 TV앱(T-Commerce) API 및 백엔드 운영·개발자 | 백엔드(Java·WebtoB·JEUS는 이랜서 동일 공고 표기, 위시켓 본문에는 스택 미노출) | 기간제 상주, 서울 성동구, 360일, 12-21 시작, 8~10년 차 | 6,000,000원/월 | 11-25 등록, 마감 12-09(모집 중 표기) | [위시켓](https://project.wishket.com/project/159847/) |
| 위시켓 | Java 기반 카드사 선불카드 프로세스 구축 계정계 개발 | Java, 계정계 SI | 상주, 서울 영등포구 여의도, 150일, 2027-01-04 시작, 시니어 8~10년 차 | 7,000,000원/월 | 11-20 등록, **마감 12-04** | [위시켓](https://project.wishket.com/project/159768/) |
| 위시켓 | Java/Airflow·K8s 기반 Datalake EDS 비정형 데이터 처리 파이프라인 개발 | Java, Airflow, k8s, Iceberg, MinIO, PostgreSQL, Kafka, Jenkins, Argo CD | 경기 성남 분당, 90일, 12-01 시작, 시니어 8~20년 차 | 7,300,000원/월 | 11-16 등록, 마감 12-16 | [위시켓](https://project.wishket.com/project/159666/) |
| 위시켓 | Spark/Airflow 기반 대기업 데이터레이크 파이프라인 개발 | Java, k8s, Spark, Airflow | 경기 성남 분당, 90일, 즉시 시작(진행 중), 시니어 7~20년 차 | 7,300,000원/월 | 마감 12-09, 등록일 미확인 | [위시켓](https://project.wishket.com/project/159535/) |

- 모두 로그인 없이 볼 수 있는 공개 페이지만 확인했습니다. "모집 중"은 마감일을 기준으로 판단했으며, 실제 충원 여부는 **모집 상태 미확인**입니다.
- 프리모아와 이랜서에서는 공개 페이지로 검증할 수 있는 새 Java/Spring 공고를 확인하지 못했습니다.

---

## 사실 · 추론 · 미확인 정리

- **사실:** AWS AI Factories의 온프레미스 Claude, Anthropic 로직 버그·웰빙 연구, Kubernetes PSI 가이드, CrewAI 1.15.48, LangGraph.js checkpoint-postgres 1.2.0, AWS Data & AI 발표(프리뷰·GA 구분), n8n Skills over MCP, Google API Gateway MCP 스킬, 당근·LINE 기술 글, 위시켓 공고 4건.
- **벤더/회사 주장(중립 재현 부재):** Athena DuckDB의 "최대 2배·50%", Gemini 4 Live의 0.39초와 Tau Voice v2 점수, Anthropic 21건 중 11건, 당근 Slipper의 30%, LINE의 R@30·Hit@30.
- **추론:** 에이전트 프레임워크의 운영성 경쟁, PSI 기반 효율화, 결정 모델의 경계 설계, 스킬 배포 단위로서의 MCP.
- **미확인:** 12-01~12-02 KEV 신규 추가 여부, Spring 팀의 12-03(미국 시각) 발표 내용, AWS Korea Decision Model 글 원문, 공고의 실제 충원 여부.

## References

1. <a id="ref-1"></a>About Amazon, "AWS and Anthropic bring Claude on premises with managed agents" (2026-12-02) — https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents
2. <a id="ref-2"></a>AWS What's New, "AI Factories: frontier models on premises" (2026-12) — https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/
3. <a id="ref-3"></a>Anthropic Frontier Red Team (Fleischer, Matrosov, Carlini, Nasr), "Finding logic bugs without general-purpose bug oracles" (2026-12-02) — https://www.anthropic.com/research/finding-logic-bugs
4. <a id="ref-4"></a>Anthropic, "Wellbeing and AI use: a study of 2,000 Claude users" (2026-12-02) — https://www.anthropic.com/research/wellbeing-ai-use
5. <a id="ref-5"></a>Google, "Gemini 4 Live and Gemini 4 Live Translate" (2026-12-02) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
6. <a id="ref-6"></a>Kubernetes Blog (Nitin Ware), "Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention" (2026-12-01) — https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/
7. <a id="ref-7"></a>crewAIInc/crewAI, Release 1.15.48 (2026-12-02) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.48
8. <a id="ref-8"></a>langchain-ai/langgraphjs, Releases (2026-12-01) — https://github.com/langchain-ai/langgraphjs/releases
9. <a id="ref-9"></a>AWS News Blog, "AWS helps agents do more with your data" (2026-12-02) — https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/
10. <a id="ref-10"></a>AWS What's New (2026-12) — https://aws.amazon.com/about-aws/whats-new/2026/12/
11. <a id="ref-11"></a>CISA, Known Exploited Vulnerabilities Catalog — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
12. <a id="ref-12"></a>Google Cloud, API Gateway release notes (2026-12-02) — https://docs.cloud.google.com/api-gateway/docs/release-notes
13. <a id="ref-13"></a>Spring Blog (Christian Tzolov), "From ChatMemory to the Session API in Spring AI 2.1" (2026-11-30) — https://spring.io/blog/2026/11/30/spring-ai-chat-memory-to-session-api/
14. <a id="ref-14"></a>Spring Blog — https://spring.io/blog
15. <a id="ref-15"></a>n8n Blog, "Skills over MCP support in n8n" (2026-12-02) — https://blog.n8n.io/skills-over-mcp-support-in-n8n/
16. <a id="ref-16"></a>Model Context Protocol, Roadmap — https://modelcontextprotocol.io/development/roadmap
17. <a id="ref-17"></a>당근 기술블로그 (Luke), "Slipper: 에이전트로 모바일 앱을 디버깅하고 테스트하기" (2026-11-30) — https://medium.com/daangn/slipper-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8%EB%A1%9C-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EC%95%B1%EC%9D%84-%EB%94%94%EB%B2%84%EA%B9%85%ED%95%98%EA%B3%A0-%ED%85%8C%EC%8A%A4%ED%8A%B8%ED%95%98%EA%B8%B0-042a562b9938
18. <a id="ref-18"></a>LINE Engineering (LY Corporation), "수동 모니터링을 줄이는 유사 텍스트 필터: MinHash 기반 검색부터 k-NN 분류까지" (2026-11-30) — https://techblog.lycorp.co.jp/ko/similar-text-filter-minhash-knn
19. <a id="ref-19"></a>위시켓 공고 159847 · 159768 · 159666 · 159535 — https://project.wishket.com/project/159847/ · https://project.wishket.com/project/159768/ · https://project.wishket.com/project/159666/ · https://project.wishket.com/project/159535/
