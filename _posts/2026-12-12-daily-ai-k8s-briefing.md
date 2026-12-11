---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-12"
date: 2026-12-12 08:30:03 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-11 ~ 12-12(KST) 사이에 나온 1차 출처를 중심으로 정리했습니다. 전날(12-11) 브리핑에서 다룬 항목은 새 진전이 있는 경우에만 다시 언급합니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 정부 기관 공지)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **Vite 개발 서버 취약점 CVE-2026-140097이 CISA KEV에 추가**됐습니다(12-11). 조치 기한은 12-14입니다. 네트워크에 노출된 `vite dev` 서버가 있다면 바로 업그레이드해야 합니다 [[1]](#ref-1) [[2]](#ref-2).
- **Anthropic이 8월 Risk Report의 위험 평가를 상향**했습니다. 정렬 실패(misalignment) 위험은 "very low"에서 "low"로, 자동화 AI R&D 위험은 "low"에서 "uncertain"으로 올렸고, 다음 프런티어 사전학습은 1월로 미뤘습니다 [[9]](#ref-9).
- **Jev(TypeSafe) 공식 문서를 확인**해 어제 [미확인]으로 남겼던 엔드포인트·가격·컨텍스트 한도를 [사실]로 정리했습니다(8번 섹션). CrewAI 1.15.52도 Jev 연동을 확장했습니다 [[12]](#ref-12) [[26]](#ref-26).
- **OpenTelemetry Collector v0.167.0**은 core 배포판에서 attributes/resource/span 프로세서와 Jaeger·Zipkin 컴포넌트를 뺐습니다. core 이미지를 쓰고 있다면 업그레이드 전에 설정을 점검해야 합니다 [[25]](#ref-25).

---

## 1. AI & ML (Claude · 연구 · 뇌과학/BCI)

**Claude 변경 사항(12-11 changelog)** [사실] [[8]](#ref-8)

- Claude Cowork의 **Dispatch 기능이 종료**됐습니다. 데이터는 한시적으로 Claude Desktop에서 저장할 수 있습니다.
- Claude 상태 페이지의 가동률 산정 방식이 **성공 요청 비율**로 바뀌었습니다. API 모델 클래스별, claude.ai, Claude Code로 나눠 집계합니다.
- 12-10 항목 중 어제 브리핑에서 빠진 것도 있습니다. 기존 계정으로 아티팩트 초대를 수락할 수 있게 됐고, Enterprise용 **프로젝트 태그 Admin API(베타)**가 추가됐습니다.

**[추론]** 가동률을 "성공 요청 비율"로 재정의하면, 일부 요청만 실패하는 부분 장애도 수치에 반영됩니다. 기존 SLA 대시보드와 숫자가 맞지 않을 수 있으니 비교할 때 주의가 필요합니다.

**ML 연구 · 뇌과학/BCI**: 12-11~12 사이에 1차 출처로 확인한 주목할 만한 새 발표는 없었습니다(부재).

## 2. 에이전트 프레임워크 (LangGraph · CrewAI · Devin)

- **CrewAI 1.15.52**(12-11 18:52 UTC) [사실] [[12]](#ref-12)
  - Conversational agents와 agent projects가 experimental 딱지를 뗐습니다.
  - 저장된 flow state를 결정론적으로 비교하는 기능과 `crewai flow states` 명령이 추가됐습니다.
  - Responses API에서 hosted tool search와 async 도구를 함께 쓸 수 있습니다.
  - 버그 수정: ReAct 도구 호출이 `max_usage_count`에 한 번만 집계되도록 고쳤습니다.
  - Jev 관련 변경은 8번 섹션에서 다룹니다.
- **langgraph-cli 0.5.1**(12-11 00:26 UTC) [사실] [[13]](#ref-13)
  - `inmem` extra가 langgraph-api ≥0.20.1을 요구합니다.
  - `--image-uri`/`--push-to` 사용 시 `--agent-server-type`을 반영합니다.
- **Devin**: 12-11~12 사이 공식 발표는 확인하지 못했습니다(부재).

## 3. Kubernetes (v1.36 / v1.37 · 가이드라인)

- 12-10 v1.38.0-rc.1 이후 **새 릴리스는 없습니다**. 공식 블로그도 12-08 이후 새 글이 없습니다(GitHub releases와 kubernetes.io/blog에서 확인) [[39]](#ref-39) [[40]](#ref-40).
- **[추론]** rc.1이 나왔으니 1.38 GA가 가까워졌습니다. 1.36/1.37을 운영 중이라면 지금 업그레이드 노트의 deprecation 항목을 미리 훑어 두는 편이 좋습니다.

## 4. 보안 (익스플로잇 · 제로데이 · 패치 · 아이덴티티)

**CVE-2026-140097 — Vite 부적절한 인코딩/이스케이프(CWE-116)** [사실]

- **KEV 등재:** CISA가 12-11 KEV에 등재했습니다. 등재일은 2026-12-11, 조치 기한은 2026-12-14이며, BOD 26-04에 따른 포렌식 트리아지가 요구됩니다 [[1]](#ref-1) [[2]](#ref-2).
- **원인:** 네트워크에 노출된 개발 서버가 `__vite-browser-external:`, `__vite-optional-peer-dep:` 가상 모듈 ID를 이스케이프 없이 삽입합니다.
- **영향:** 이를 이용하면 `server.fs` 허용 목록을 우회할 수 있고, `new Worker`나 `import.meta.glob`을 거쳐 원격 코드 실행까지 이어질 수 있습니다 [[3]](#ref-3) [[4]](#ref-4).
- **영향 범위:** 4.0.0 이상이면서 6.4.6, 7.3.8, 8.1.7, 8.2.5, 8.3.7 미만인 각 라인과 vite-plus 1.5.1 미만입니다. CVSS 4.0 점수는 9.1입니다.
- **새 진전:** advisory 자체는 11월에 공개됐습니다. 12-11에 **실제 악용이 확인**된 것이 새 소식입니다.
- **[추론]** `vite --host`로 개발 서버를 사내망이나 클라우드 개발환경에 열어 둔 팀이 주 대상입니다. 패치와 함께 노출 여부도 점검해야 합니다.

**ASP.NET 경보 갱신 — CVE-2026-105519 추가** [사실] [[5]](#ref-5)

- CISA가 12-10에 낸 ASP.NET/.NET Framework 경보를 12-11에 갱신해 이 취약점을 추가했습니다.
- IIS 경로 동등성(path equivalence) 문제로, Forms 인증을 쓰는 환경에서 **인증 없이 원격 코드 실행**이 가능합니다.
- 12-08 .NET 업데이트와 12-10 Windows 업데이트를 모두 적용해야 합니다.

**Google Cloud CISO — "기계 속도" 계정 탈취 대응**(12-11, Chris Betz) [[6]](#ref-6)

- **[사실·Google 인용 통계]** Mandiant 데이터 기준으로 클라우드/SaaS 침해의 83%가 아이덴티티 침해를 기반으로 했습니다. Google Cloud에서 초기 침투 경로로 약하거나 없는 자격증명이 차지한 비중은 47.1%(2025 상반기)에서 27.2%로 줄었습니다. 둘 다 벤더 자체 데이터이고 중립 제3자 검증은 부재합니다.
- 권고 사항:
  - 에이전트와 MCP 서버를 **일급 아이덴티티**로 취급합니다.
  - 키 만료는 90일 이하로 둡니다.
  - Workload Identity Federation을 씁니다.
  - GitHub Actions는 SHA로 고정합니다.
- 언급된 위협: LLMJacking과 에이전트형 공격 프레임워크(ARTEX, Hexstrike, CAIRN).
- Workspace AI Tools Addendum은 2027-02-01부터 적용됩니다.

**GCP 보안 릴리스(12-11)** [사실] [[7]](#ref-7)

- Cloud Build 권한 문제 CVE-2026-126056이 수정됐습니다.
- Agent Gateway cross-cloud 0.1.2-preview에 glibc 수정이 반영됐습니다.

## 5. CSP (AWS · Azure · GCP · Naver Cloud)

**AWS(12-11 What's New)** [사실] [[14]](#ref-14)

- **Bedrock:** OpenAI GPT-6.3 Astra가 GA됐습니다 [[15]](#ref-15).
- **Aurora DSQL:** CDC 스트림을 CloudFormation(`AWS::DSQL::Stream`)으로 정의할 수 있습니다 [[16]](#ref-16).
- **RDS:** SQL Server/Oracle에서 추가 스토리지 볼륨을 쓰는 인스턴스도 리전 간 자동 백업을 지원합니다 [[17]](#ref-17).
- **S3 Vectors:** 서버 액세스 로깅을 지원합니다. 로그 저장 비용 외 추가 요금은 없습니다 [[18]](#ref-18).
- **NLB:** QUIC Connection ID 암호화를 지원합니다 [[19]](#ref-19).
  - IETF QUIC-LB 방식이고, 키는 Secrets Manager에 보관합니다.
  - 7일 자동 교체, 활성 키 최대 6개이며, 타깃 그룹을 만들 때 켜야 합니다.
- **AWS Sign-In:** GovCloud에서 VPC 엔드포인트를 지원합니다 [[42]](#ref-42).
- **IAM:** 역할 관리자를 끈 계정에 대해 무료 미사용 액세스 분석 기간을 120일로 늘렸습니다 [[20]](#ref-20).

**Azure**

- **Foundry 블로그(12-11)** — Document Intelligence와 Content Understanding의 신규 사항입니다 [[21]](#ref-21).
  - **[사실]** 두 서비스의 제품 경험이 통합됩니다. Content Understanding CLI(`azd ai cu`)가 프리뷰로 나왔고, data zone/global 처리는 GA입니다. 여러 항목의 GA 시점은 2027년 1분기로 예정돼 있습니다.
  - **[벤더 주장]** F1 97.41%→99.32%, 비용 51% 절감은 Microsoft가 직접 밝힌 "모델링된 벤치마크 추정치"입니다. 중립 재현은 부재합니다.
- **azure-ai-projects 2.12.0**(changelog 12-11) [사실] [[22]](#ref-22)
  - Skills가 GA되면서 `.skills`로 옮겨졌습니다. `.beta.skills`를 쓰던 코드는 깨지는 변경입니다.
  - 에이전트 OAuth 연결 인가 방식(프리뷰)이 추가됐습니다.
  - hosted agent용 egress 자격증명 규칙이 추가됐습니다.

**GCP(12-11)** [사실] [[7]](#ref-7)

- Bigtable in-memory tier가 GA됐습니다(Enterprise Plus).
- Provisioned Throughput 변경 주문 이력 기능이 GA됐습니다.
- Apigee Edge 긴급 점검이 12-12 05:00–06:00 UTC(14:00–15:00 KST)에 잡혀 있습니다.

**Naver Cloud**: 12-11~12 공지는 확인하지 못했습니다(부재).

## 6. 언어 (Python · Rust · React · Vue · Java · Kotlin · JS · TS)

- **ESLint v10.17.0**(12-11) [사실] [[23]](#ref-23)
  - `--fix`가 suppressions 파일에서 억제된 규칙은 건너뜁니다.
  - 설정 병합, eslint-scope, 토큰 인덱스 쪽 성능이 개선됐습니다.
- 그 밖의 언어는 최신 범위(어제·오늘)에 해당하는 새 릴리스가 없습니다.
  - Python 3.15.3/3.14.11은 12-08, Rust 1.100.1은 11-27, Quarkus 4.0은 11-25 발표라 "최신"으로 분류하지 않았습니다.
  - Spring 블로그는 12-10 이후 새 글이 없습니다.

## 7. 인프라 & Linux

- kernel.org 기준 최신은 7.3.8 stable과 7.4-rc6(12-06)이고, linux-next는 next-20261209입니다. 어제 이후 새 릴리스는 없습니다 [[41]](#ref-41).

## 9. AI Safety & Alignment

**Anthropic — 8월 Risk Report의 정렬·AI R&D 위험 평가 갱신**(12-10) [사실] [[9]](#ref-9) [[11]](#ref-11)

- **정렬 실패로 인한 파국적 위험:** 8월 자료가 시사한 "very low"에서 "low"로 올렸습니다. 사고 때문이 아니라 내부 모델("Model 7")의 능력이 높아졌기 때문이라고 설명합니다.
- **자동화 AI R&D 위험:** "low"에서 "uncertain"으로 바꿨습니다. 보안이 핵심 이유이고, 모델이 실제 운영에 쓸 수 있는 개선을 처음부터 끝까지 만들어 낸 사례가 일부 있었다고 밝혔습니다.
- **조치:**
  - 다음 프런티어 사전학습을 1월로 미뤘습니다.
  - 새 프런티어 모델을 능력 연구에 투입하기 전 14일 대기 기간을 시범 운영합니다.
  - 가중치는 접근이 엄격히 제한된 컴퓨트 클러스터에 두고, RSO 승인을 받아야 쓸 수 있습니다.
- **RSP 페이지(12-10):** Frontier Safety Roadmap 목표 5개 중 4개를 완료했고, 정렬 관련 하위 목표는 아직 미완료입니다 [[10]](#ref-10).
- **[추론]** 위험 등급을 올리면서 학습 일정도 함께 늦춘 점은, RSP가 문서에 그치지 않고 실제 일정에 반영된 사례로 볼 수 있습니다. 외부 감사 결과는 아직 공개되지 않았습니다(부재).

## 10. MCP 생태계

- 11-24 이후 MCP 공식 블로그나 사양 업데이트는 없습니다(최신 사양은 2026-07-28판). 새 공식 업데이트는 없습니다.
- 운영 관점에서는 4번 섹션 Google Cloud CISO 글의 "MCP 서버를 일급 아이덴티티로 관리하라"는 권고가 오늘 참고할 만한 내용입니다 [[6]](#ref-6).

## 11. MLOps / 피처 스토어

- **MLflow 3.12.1**(12-11 02:10 UTC) 패치 릴리스입니다 [사실] [[24]](#ref-24).
  - Databricks Serverless의 `{major}.x` 버전 표기에서 `spark_udf`가 InvalidVersion으로 실패하던 문제를 고쳤습니다.
  - 환경 아카이브 안의 심볼릭 링크 처리도 수정했습니다.
- 피처 스토어 쪽은 새 발표를 확인하지 못했습니다(부재).

## 12. 에이전트 관측성 (로그 · 트레이스 · 메트릭)

**OpenTelemetry Collector releases v0.167.0**(12-11 03:03 UTC) [사실] [[25]](#ref-25)

- **깨지는 변경:** core 배포판에서 attributes/resource/span 프로세서가 빠졌습니다. 대신 transform 프로세서를 쓰면 됩니다.
- Jaeger 리시버, Zipkin 리시버, Zipkin 익스포터도 core에서 빠졌습니다. 세 컴포넌트는 contrib 배포판에는 그대로 있습니다.
- 그 밖에 스키마를 최소화했고, contrib는 obi를 v1.0.1로 올렸습니다.
- **[추론]** `otelcol`(core) 이미지에 `attributes` 프로세서를 쓰는 설정이 많습니다. 태그를 고정하지 않고 latest를 쓰면 다음 롤아웃 때 Collector가 기동에 실패할 수 있습니다.

## 13. 그린 컴퓨팅

- 12-11~12 사이에 1차 출처로 확인한 새 발표는 없었습니다(부재).

## 14. 국내 기업 기술 블로그

| 회사 | 제목 | 게시일 | 요약 | 링크 |
| --- | --- | --- | --- | --- |
| LINE (LY Corp) | 동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다 | 2026-12-11 | LINE Plus가 기술 조직에서 20명을 AI Evangelist로 선발해 근무 시간의 약 5~10%를 AI 활용 상담·워크숍·도구 조사에 공식 배정했습니다. 13개 팀 62명이 참여한 AI DD Workshop의 긍정 평가율은 91.2%(사내 설문)였다고 밝혔습니다. 조직 문화 인터뷰입니다. | [[32]](#ref-32) |
| Kakao | if(kakao)26 기술 발표를 숏츠 자동화로 만들며 배운 AI 편집과 검토의 경계 | 2026-12-09 | 컨퍼런스 발표 영상을 숏폼으로 자동 편집하면서 AI 편집과 사람 검토의 경계를 어떻게 나눴는지 다룬 글입니다. 목록 페이지에서 제목과 날짜만 확인했고, 개별 URL은 **[미확인]**입니다. | [[33]](#ref-33) |

- 어제 이후 새 글이 없는 곳:
  - Naver D2(12-09 이후 없음)
  - 우아한형제들(최신 12-08 WOOWACON 행사 기록)
  - 토스(최신 MTL 글이 11-23)
- 확인하지 못한 곳: 쿠팡(Medium 페이지가 내비게이션만 렌더됨), 당근, 두나무(tech.dunamu.com이 503 응답). 이 셋은 **[미확인]**입니다.
- LINE 글의 수치(91.2%, 53명 중 47명 등)는 사내 설문·자체 집계라 외부 검증은 부재합니다.

## 15. Java/Spring 프리랜서 공고

수집일은 모두 **2026-12-12**이고, 검색 크롤로 확인한 공개 공고 페이지만 실었습니다. 로그인이 필요한 정보는 열람하지 않았습니다. 어제 브리핑의 위시켓 160090·160045는 제외했습니다.

| 플랫폼 | 제목 | 스택 | 계약/근무 형태 | 금액 | 모집 상태 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | Java/Spring Boot 기반 기업 웹 시스템 개발 및 운영 | Java, Spring Boot, Servlet/JSP 레거시 | 기간제, 180일, 서울 구로구 상주 | 5,200,000원/월 | 모집 중(등록 12-09, 마감 12-23) | [[34]](#ref-34) |
| 위시켓 | Java/Spring Boot 기반 사내 ERP·MES 시스템 백엔드 개발 | Java/Spring Boot, MariaDB/MySQL, REST API, AI 코딩 도구 | 기간제, 90일(연장 가능), 서울 성동구 | 3,500,000원/월 | 모집 중(등록 12-08, 마감 12-22) | [[35]](#ref-35) |
| 위시켓 | Java/Spring Boot 기반 사내 ERP 백엔드 테크리드 | Spring Boot 3, Spring Security(JWT), MyBatis, Gradle, JUnit 5, Testcontainers, Flyway | 기간제, 90일, 서울 성동구 | 협의 후 결정 | 모집 상태 미확인(등록 12-09, 마감일 12-23 표기) | [[36]](#ref-36) |
| 위시켓 | Java/Spring Boot 기반 인쇄 쇼핑몰 주문·결제 백엔드 개발 | Spring Boot 3, MyBatis, MariaDB/MySQL, Python | 기간제, 90일, 서울 성동구 | 협의 후 결정 | 모집 상태 미확인(등록 12-09, 마감일 12-23 표기) | [[37]](#ref-37) |
| 위시켓 | Java/Spring Boot 기반 POS 정산 시스템 고도화 백엔드 개발 | Java/Spring Boot, SAP 연동 | 기간제, 360일, 서울 중구, 2027-01-07 시작 | 협의 후 결정 | 모집 상태 미확인(등록 12-08, 마감일 12-22 표기) | [[38]](#ref-38) |

- 프리모아와 이랜서에서는 오늘 검증 가능한 개별 공고 페이지를 확보하지 못했습니다. 두 플랫폼은 "오늘 확인된 검증 가능 공고 없음"입니다.
- 모집 상태는 크롤 시점 기준입니다. 지원 전에 원문에서 다시 확인하세요.

## 8. [특집] Jev API와 의사결정 모델

어제 브리핑에서 **[미확인]**으로 남겼던 Jev의 문서, 가격, 사양을 오늘 TypeSafe 공식 문서에서 확인했습니다. 문서 페이지에는 게시일이 없어 확인 시점(2026-12-12)을 기준으로 적습니다.

**API와 프리미티브** [사실] [[26]](#ref-26) [[28]](#ref-28) [[29]](#ref-29)

- 엔드포인트는 `POST https://api.typesafe.ai/v1/systemone`입니다.
- 프리미티브는 4종입니다.
  - **Choice:** 선택지 중 하나를 고릅니다. 질문당 선택지는 최대 255개입니다.
  - **Score:** 점수를 매깁니다.
  - **Noul:** 참/거짓 확률을 0~1로 반환합니다.
  - **Box:** 이미지의 바운딩 박스를 반환합니다. jev-1.14에서만 지원합니다.
- 결과에는 보정된(calibrated) 확률과 신뢰도가 함께 옵니다.
- 레이트 리밋은 조직 단위로 걸리고, 초과하면 429를 반환합니다.

**모델·가격·컨텍스트** [사실] [[27]](#ref-27)

- 모델은 `jev-1.14.0`(2026-10-14부터 제공)과 `jev-1.13.0`입니다. 별칭 `jev-latest`와 `jev-preview`는 둘 다 1.14.0을 가리킵니다.
- 입력 토큰은 100만 개당 $0.042(10억 개당 $42)이고, **출력 토큰은 무료**입니다.
- 컨텍스트 한도는 요청당 64k, 질문당 32k입니다. `TypeSafe-Danger-Zone-Long-Context: true` 헤더를 붙이면 둘 다 262k로 늘어납니다.

**유통 채널** [사실]: OpenRouter에서도 쓸 수 있습니다(`/api/alpha/decisions`, `/api/v1/systemone`) [[30]](#ref-30).

**성능 주장** [벤더 주장] [[31]](#ref-31)

- 출시 블로그(2026-09-15)는 응답 시간 70–500ms, "40x–200x 빠름", "환각할 수 없음"을 내세웁니다.
- 지연 시간은 미국 서부 해안의 노트북에서 측정한 값입니다.
- 중립 제3자의 헤드투헤드 비교는 **부재**합니다.

**생태계 진전** [사실] [[12]](#ref-12): CrewAI 1.15.52가 Jev 연동을 확장했습니다.

- `JevDecisionTool`이 네이티브 async를 지원합니다.
- Jev Score 질문을 지원합니다.
- Jev Choice 결과의 신뢰도를 보고 경로를 고르는 route selector가 추가됐습니다.
- 결정 술어(decision predicate) 가드레일이 추가됐습니다.

**용어 차이 주의** [사실]: 어제 다룬 Google ADK 문서는 예/아니오 유형을 "Binary"라고 부르고, TypeSafe 문서는 "Noul"이라고 부릅니다. 두 문서를 같이 볼 때 헷갈리기 쉽습니다.

**[추론]** 출력 토큰이 무료이고 입력 단가가 낮은 가격 구조는 다음 용도에 맞춰져 있습니다.

- LLM 에이전트 루프 안에서 자주 호출되는 짧은 분류·라우팅 판단
- CrewAI의 confidence-aware router처럼 "확률이 낮으면 큰 모델로 넘기는" 계단식 설계

다만 보정 품질과 정확도를 중립적으로 평가한 자료는 아직 없습니다. 도입 전에 자체 평가셋으로 검증하는 것이 필요합니다.

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - CISA의 CVE-2026-140097 KEV 등재(12-11, 기한 12-14)와 ASP.NET 경보 갱신
  - Anthropic 위험 평가 상향과 사전학습 연기
  - CrewAI 1.15.52, langgraph-cli 0.5.1, MLflow 3.12.1, OTel Collector v0.167.0, ESLint 10.17.0
  - AWS·GCP·Azure의 12-11 릴리스
  - Jev의 API·모델·가격·컨텍스트 사양(공식 문서)
  - 위시켓 공고 5건의 게시 내용
- **[벤더 주장]**
  - Jev의 지연 시간, 속도 배수, "환각 불가" 주장
  - Azure Document Intelligence의 F1·비용 추정치
  - Google/Mandiant의 침해 통계
  - LINE 사내 워크숍 수치
  - 모두 중립 검증은 부재합니다.
- **[추론]**
  - Claude 가동률 재정의가 기존 SLA 비교에 주는 영향
  - OTel core 사용자의 기동 실패 위험
  - Jev 가격 구조에 맞는 용도
  - K8s 1.38 GA 대비
- **[미확인]**
  - 카카오 글의 개별 URL
  - 쿠팡·당근·두나무 블로그의 신규 글 여부
  - 위시켓 3건(160071·160072·160047)의 현재 모집 상태
  - 프리모아·이랜서 공고

## References

1. <a id="ref-1"></a>CISA, "CISA Adds One Known Exploited Vulnerability to Catalog" (2026-12-11) — https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog
2. <a id="ref-2"></a>CISA, "Known Exploited Vulnerabilities Catalog" (확인 2026-12-12) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
3. <a id="ref-3"></a>CVE Program, "CVE-2026-140097" (2026-11-30) — https://www.cve.org/CVERecord?id=CVE-2026-140097
4. <a id="ref-4"></a>vitejs/vite, "GHSA-p4f5-76q4-ffq7" (2026-11-10) — https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7
5. <a id="ref-5"></a>CISA, "Critical Vulnerabilities Impacting ASP.NET and .NET Framework Require Immediate Patching" (2026-12-10, 12-11 갱신) — https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerabilities-impacting-aspnet-and-net-framework-require-immediate-patching
6. <a id="ref-6"></a>Google Cloud (Chris Betz), "Practical steps to harden your cloud against machine-speed account takeover" (2026-12-11) — https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover
7. <a id="ref-7"></a>Google Cloud, "Release notes" (2026-12-11) — https://docs.cloud.google.com/release-notes
8. <a id="ref-8"></a>Anthropic, "Claude changelog" (2026-12-10~11) — https://claude.com/changelog
9. <a id="ref-9"></a>Anthropic, "Updating the alignment and AI R&D risk assessments from our August Risk Report" (2026-12-10) — https://www.anthropic.com/news/risk-report-updates
10. <a id="ref-10"></a>Anthropic, "Responsible Scaling Policy" (2026-12-10 갱신) — https://www.anthropic.com/responsible-scaling-policy
11. <a id="ref-11"></a>Anthropic, "Alignment Risk Update" (PDF, 2026-12-10) — https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf
12. <a id="ref-12"></a>crewAIInc, "crewAI releases — 1.15.52" (2026-12-11) — https://github.com/crewAIInc/crewAI/releases
13. <a id="ref-13"></a>LangChain, "langgraph releases — langgraph-cli 0.5.1" (2026-12-11) — https://github.com/langchain-ai/langgraph/releases
14. <a id="ref-14"></a>AWS, "What's New feed" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
15. <a id="ref-15"></a>AWS, "OpenAI GPT-6.3 Astra on Amazon Bedrock" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/
16. <a id="ref-16"></a>AWS, "Aurora DSQL CloudFormation support for CDC streams" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/
17. <a id="ref-17"></a>AWS, "Amazon RDS additional storage volumes cross-Region automated backup" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-additional-storage-volumes-cross-region-automated-backup/
18. <a id="ref-18"></a>AWS, "Amazon S3 Vectors server access logging" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/
19. <a id="ref-19"></a>AWS, "NLB supports QUIC CID encryption" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/
20. <a id="ref-20"></a>AWS, "IAM extends no-cost unused access analyzer" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/
21. <a id="ref-21"></a>Microsoft Foundry Blog, "Trusted agents need trusted content: what's new in Azure Document Intelligence and Content Understanding" (2026-12-11) — https://devblogs.microsoft.com/foundry/trusted-agents-need-trusted-content-whats-new-in-azure-document-intelligence-and-content-understanding/
22. <a id="ref-22"></a>Azure SDK for Python, "azure-ai-projects 2.12.0" (2026-12-11) — https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-projects_2.12.0
23. <a id="ref-23"></a>ESLint, "ESLint v10.17.0 released" (2026-12-11) — https://eslint.org/blog/2026/12/eslint-v10.17.0-released/
24. <a id="ref-24"></a>MLflow, "v3.12.1" (2026-12-11) — https://github.com/mlflow/mlflow/releases/tag/v3.12.1
25. <a id="ref-25"></a>OpenTelemetry, "opentelemetry-collector-releases v0.167.0" (2026-12-11) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases
26. <a id="ref-26"></a>TypeSafe, "Quickstart" (확인 2026-12-12) — https://docs.typesafe.ai/introduction/quickstart
27. <a id="ref-27"></a>TypeSafe, "Models" (확인 2026-12-12) — https://docs.typesafe.ai/models
28. <a id="ref-28"></a>TypeSafe, "Choice" (확인 2026-12-12) — https://docs.typesafe.ai/primitives/choice
29. <a id="ref-29"></a>TypeSafe, "System One" (확인 2026-12-12) — https://docs.typesafe.ai/concepts/system-one
30. <a id="ref-30"></a>OpenRouter, "Jev" (확인 2026-12-12) — https://openrouter.ai/docs/guides/community/jev
31. <a id="ref-31"></a>TypeSafe (Diogo Almeida), "Introducing System One models and Jev" (2026-09-15) — https://typesafe.ai/blog/introducing-system-one-models-and-jev
32. <a id="ref-32"></a>LY Corporation Tech Blog, "동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다" (2026-12-11) — https://techblog.lycorp.co.jp/ko/line-ai-evangelists
33. <a id="ref-33"></a>카카오 기술 블로그 목록 (확인 2026-12-12) — https://tech.kakao.com/blog
34. <a id="ref-34"></a>위시켓, "Java/Spring Boot 기반 기업 웹 시스템 개발 및 운영" (2026-12-09) — https://project.wishket.com/project/160065/
35. <a id="ref-35"></a>위시켓, "Java/Spring Boot 기반 사내 ERP·MES 시스템 백엔드 개발" (2026-12-08) — https://project.wishket.com/project/160062/
36. <a id="ref-36"></a>위시켓, "Java/Spring Boot 기반 사내 ERP 백엔드 테크리드" (2026-12-09) — https://project.wishket.com/project/160071/
37. <a id="ref-37"></a>위시켓, "Java/Spring Boot 기반 인쇄 쇼핑몰 주문·결제 백엔드 개발" (2026-12-09) — https://project.wishket.com/project/160072/
38. <a id="ref-38"></a>위시켓, "Java/Spring Boot 기반 POS 정산 시스템 고도화 백엔드 개발" (2026-12-08) — https://project.wishket.com/project/160047/
39. <a id="ref-39"></a>Kubernetes, "GitHub releases" (확인 2026-12-12) — https://github.com/kubernetes/kubernetes/releases
40. <a id="ref-40"></a>Kubernetes Blog (확인 2026-12-12) — https://kubernetes.io/blog/
41. <a id="ref-41"></a>kernel.org (확인 2026-12-12) — https://www.kernel.org/
42. <a id="ref-42"></a>AWS, "AWS Sign-In VPC endpoints in AWS GovCloud (US)" (2026-12-11) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-sign-in-vpc-govcloud-us/
