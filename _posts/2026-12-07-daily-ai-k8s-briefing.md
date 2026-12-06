---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-07"
date: 2026-12-07 08:30:03 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-07(월) 아침 브리핑입니다. 수집 기준은 2026-12-05~12-06(현지 시각, 주말) 공개분입니다. 주말이라 공개 건수가 적습니다. 그래서 12-02~12-04에 나왔지만 전날까지 브리핑에 실리지 않은 항목 일부를 함께 다룹니다. 이 항목들은 "최신"으로 부르지 않고 날짜를 따로 적습니다. 전날(12-06) 브리핑에 실린 항목은 새 진전이 있을 때만 다시 다룹니다.

**표기 규칙**
- **[사실]** 1차·공식 출처로 확인한 내용입니다.
- **[벤더 주장]** 벤더나 회사가 직접 낸 수치·벤치마크입니다. 중립적인 재현이 있는지 함께 적습니다.
- **[추론]** 필자의 해석입니다.
- **[미확인]** 원문을 확인하지 못했거나 아직 나오지 않은 내용입니다.

모든 항목은 본문 링크와 글 끝 References로 원문을 밝힙니다.

## 오늘의 핵심

- **리눅스 stable 커널 5종 동시 릴리스(12-06).** 7.3.8, 6.18.67, 6.12.121, 6.6.164, 6.1.194입니다. 각 시리즈 사용자는 모두 업그레이드하라는 공지입니다 [[1]](#ref-1) [[2]](#ref-2).
- **Veeam Service Provider Console 취약점 2건, 실제 악용 보고(12-02 갱신).** CVE-2026-58072/58073입니다. 패치는 8월에 나왔지만 9.2.1.33875 이하 콘솔은 여전히 노출돼 있습니다 [[10]](#ref-10) [[11]](#ref-11).
- **MCP Registry v1.8.22·v1.8.23(12-06).** 제출 검증을 통합했고, 패키지 id·버전에 `.`/`..`를 거부합니다. 프로덕션에는 하루 만에 반영됐습니다 [[15]](#ref-15) [[16]](#ref-16).
- **deepagents 0.7.45(12-06).** 모델별 "선택적 위임" 하네스 프로파일이 추가됐습니다 [[6]](#ref-6).
- **Kubernetes 1.37.4/1.36.8 패치는 12-08 예정입니다.** 아직 나오지 않았습니다 [[8]](#ref-8).

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

- **[사실] Anthropic Alignment Science 블로그, "Automated Researchers Can Mitigate Well-Characterized Alignment Failures"** [[3]](#ref-3).
  - 저자는 Chen Yueh-Han·Jiaxin Wen·Jan Hendrik Kirchner입니다. Anthropic Fellows Program에서 수행한 연구입니다.
  - 자동 정렬 연구자(AAR)가 기만·아첨·탈옥 등 10가지 정렬 실패를 줄이는 후처리 학습 방법을 스스로 제안하게 했습니다.
  - **[벤더 주장]** 가장 좋은 AAR 방법은 보류한 벤치마크와 최대 4.7배 큰 모델에서도 효과가 유지됐습니다. 숙련 연구자 28명(최대 8시간)의 아이디어보다 나았다고 합니다. 저자들은 인간 쪽이 반복 개선을 못 했으므로 직접 비교로 보지 말라고 적었습니다. 중립 재현은 부재합니다.
  - **[미확인]** 게시 날짜는 페이지에서 확인하지 못했습니다. 이전 브리핑에는 실리지 않았습니다.
- **[사실] Anthropic `claude-quickstarts`의 Managed Agents "knowledge-wiki" 예제** [[4]](#ref-4).
  - 원문 문서를 모델이 미리 위키로 정리해 두고, 작은 모델이 그 위키로 답하게 하는 구성입니다.
  - **[벤더 주장]** README는 작은 모델이 원문을 직접 검색하는 큰 모델과 1포인트 이내로 답하고, 답변당 비용은 약 1/15이라고 적었습니다. 중립 재현은 부재합니다.
  - **[미확인]** 커밋 날짜는 확인하지 못했습니다.
- **[미확인] 뇌과학/BCI.** 12-05~12-06에 1차 출처로 확인한 새 발표는 없습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실] deepagents 0.7.45 (12-06)** [[6]](#ref-6).
  - GPT-6.1 Sol과 Kimi K3.1 Pro용 "선택적 위임(selective delegation)" 하네스 프로파일이 추가됐습니다.
  - 스킬이 하나만 든 스킬 소스도 불러올 수 있습니다.
  - `max_tokens` 출력 예약 상한과, 거부된 미디어 처리 후 복구 버그를 고쳤습니다.
  - 의존성은 `langgraph>=1.2.25`, `langchain-core>=1.9.0`입니다.
- **[사실] Devin 릴리스 노트 (12-04)** [[7]](#ref-7).
  - Enterprise 플러그인을 조직 단위로 지정할 수 있습니다.
  - MCP 서버가 HTTP 401을 돌려주면 로그인 흐름을 시작합니다.
  - Azure DevOps PR에서 인라인 리뷰 답글을 지원합니다.
- **[사실] CrewAI.** 12-04의 1.15.50 이후 새 릴리스는 확인하지 못했습니다. 1.15.50은 전날까지 다뤘습니다.

## 3. Kubernetes v1.36/1.37

- **[사실] 다음 패치 릴리스(1.37.4, 1.36.8 등)는 12-08 예정입니다.** 체리픽 마감은 12-04였습니다 [[8]](#ref-8).
  - **[추론]** 월요일 저녁(KST 기준 화요일 새벽)쯤 나올 가능성이 높습니다. 업그레이드 창을 이번 주 중반으로 잡아 두면 좋습니다.
- **[사실] 당근 SRE "배포 중 503에서 시작한 Istio xDS 전파 지연 개선기"(12-03)는 12-04 브리핑에서 다뤘습니다.** 새 진전은 없습니다.

## 4. 보안

- **[사실] Veeam Service Provider Console(VSPC) CVE-2026-58072·58073, 실제 악용 보고** [[10]](#ref-10) [[11]](#ref-11).
  - 캐나다 사이버보안센터(CCCS)가 12-02에 권고 AV26-777을 갱신했습니다. "공개 보고에 따르면 두 CVE가 실제로 악용되고 있다"는 내용입니다.
  - Veeam KB4893 기준입니다.
    - CVE-2026-58073(CVSS v4 9.5): 인증 없이 관리 대상 에이전트를 사칭해 그 자격 증명을 얻습니다.
    - CVE-2026-58072(CVSS v4 9.0): 관리 서버에 임의 파일을 써서 원격 코드 실행으로 이어질 수 있습니다.
  - 영향 범위는 9.2.1.33875 이하의 모든 v9 빌드입니다. 수정 빌드는 9.3.0.35057입니다.
  - **[사실]** Veeam 자체 KB는 악용 여부를 표시하지 않았습니다. 이 글을 쓰는 시점까지 CISA KEV 등재도 확인하지 못했습니다.
  - **[추론]** VSPC는 MSP가 여러 고객의 백업을 한곳에서 관리하는 콘솔입니다. 콘솔 하나가 뚫리면 그 뒤의 테넌트 전체가 영향권입니다. 9.2 라인에는 핫픽스가 없으니 9.3으로 올려야 합니다.
- **[사실] Google SecOps 릴리스 노트(12-06)** [[12]](#ref-12).
  - 조사·Cases 화면에 세분화된 Cloud IAM 권한이 퍼블릭 프리뷰로 들어갑니다. 12-06부터 2027-01-17까지 단계적으로 배포합니다.
  - 기본 접근(Default Access)의 "Select All" 버그를 고쳤습니다. 관리자가 설정을 다시 저장해야 적용됩니다.
- **[사실] 리눅스 커널 stable 업데이트(12-06)**는 7장에 정리했습니다 [[1]](#ref-1).

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

- **[사실] Google Cloud "What's new" (11-30~12-04 주간)** [[13]](#ref-13).
  - 원격 MCP 서버용 OAuth 가이드가 실렸습니다. PKCE와 RFC 9728(보호 리소스 메타데이터)을 다룹니다.
  - Gemini 기반 Dynamic LLM Routing 글도 실렸습니다.
- **[미확인] Azure.** Microsoft Foundry Agent Service의 "자체 게이트웨이로 MCP 도구 거버넌스" 프리뷰와 Azure Firewall 와일드카드 GA 항목이 있습니다. 다만 업데이트 페이지 본문과 게시일을 확인하지 못했습니다.
- **[미확인] AWS·Naver Cloud.** 주말(12-05~12-06) 공식 발표 중 새 항목은 확인하지 못했습니다.

## 6. 언어 (Python·Rust·React·Vue·Java·Kotlin·JS/TS)

- **[사실] Astral ty 1.2.0 (12-05)** [[14]](#ref-14). Python 타입 체커의 버그 수정 릴리스입니다.
- **[사실] Claude Code v2.1.337 (12-04)** [[5]](#ref-5). 요청 한도에 걸렸을 때 MCP 서버에서 온 스킬이 사라지던 문제를 고쳤습니다.
- **[미확인] Java·Kotlin·React·Vue·Rust.** 12-05~12-06에 새 정식 릴리스는 확인하지 못했습니다.

## 7. Infra & Linux

- **[사실] Greg Kroah-Hartman, stable 커널 5종 (12-06)** [[1]](#ref-1) [[2]](#ref-2).
  - 7.3.8, 6.18.67, 6.12.121, 6.6.164, 6.1.194입니다.
  - 각 시리즈 사용자는 모두 업그레이드해야 한다는 공지입니다.
  - **[추론]** 여러 LTS를 동시에 올린 묶음입니다. 배포판 커널을 쓴다면 벤더 백포트 공지를 확인하고, 자체 빌드라면 이번 주 안에 반영하는 편이 안전합니다.

## 9. AI Safety

- **[사실] OpenAI, "How we measure alignment" (12-03)** [[9]](#ref-9).
  - 정렬 측정 방법 세 가지를 설명합니다.
    1. 알려진 위험을 정적 평가로 잽니다.
    2. 실제 배포 환경의 행동을 관찰합니다.
    3. AI 에이전트로 정렬 실패를 적대적으로 끌어냅니다.
  - 각 방법의 한계도 함께 적었습니다. 정적 평가는 모델이 평가 상황을 알아채는 "메타게이밍"에 취약합니다. 배포 관찰은 드문 실패를 잡으려면 관찰량이 많이 필요합니다.
  - 이전 브리핑에는 실리지 않았습니다. 최신(12-05~12-06) 항목은 아닙니다.
- **[사실] Anthropic의 자동 정렬 연구자 연구**는 1장에 정리했습니다 [[3]](#ref-3).
- **[추론]** 두 글은 같은 질문을 다룹니다. "정렬이 나아졌다는 것을 어떻게 재는가"입니다. OpenAI는 측정 수단을 여러 겹으로 둡니다. Anthropic 연구는 측정 가능한 실패라면 개선 자체도 자동화할 수 있다는 쪽입니다.

## 10. MCP

- **[사실] MCP Registry v1.8.22 (2026-12-06 11:41 UTC)** [[15]](#ref-15).
  - 제출 검증 로직을 하나로 합쳤습니다.
  - GitHub JWKS를 캐시합니다.
  - 패키지 id나 버전에 `.`, `..`를 쓰면 거부합니다.
  - 레지스트리 관리자는 GitHub로 로그인합니다.
- **[사실] MCP Registry v1.8.23 (2026-12-06 14:31 UTC)** [[16]](#ref-16).
  - v1.8.22를 프로덕션으로 승격했습니다.
  - PyPI 릴리스 파일이 사라진 활성 등록 항목에 표시를 붙입니다.
  - 제출할 때 패키지, 원격 엔드포인트, 웹사이트 중 하나가 꼭 있어야 합니다.
  - **[추론]** `..` 거부는 경로 순회 방지로 보입니다. 릴리스 노트에 이유는 적혀 있지 않습니다.
- **[사실] Google Cloud의 원격 MCP 서버용 OAuth 가이드**는 5장에 정리했습니다 [[13]](#ref-13).

## 11. MLOps·피처스토어

- **[미확인] MLflow·Feast·Kubeflow.** 12-05~12-06에 새 정식 릴리스는 확인하지 못했습니다. MLflow 최신 하이라이트는 11-02의 3.18.0입니다 [[17]](#ref-17).

## 12. 에이전트 관측성

- **[사실] OpenTelemetry GenAI 시맨틱 컨벤션 저장소, 문서 재구성 진행 중(12-05)** [[18]](#ref-18) [[19]](#ref-19).
  - PR #797(초안)은 스팬·메트릭·이벤트마다 생성 문서 페이지를 만들고, 손으로 쓴 문서를 동작(operation)별로 나눕니다. MCP·A2A 문서도 별도 디렉터리로 옮깁니다.
  - PR #798은 레퍼런스 시나리오가 라이브러리 자체 텔레메트리를 끄고 직접 기록하도록 요구합니다. OpenAI Agents, Google ADK, ADK A2A, Agent Framework 시나리오가 후속 초안으로 올라왔습니다.
  - 두 PR 모두 12-06 기준으로 아직 병합되지 않았습니다.
  - **[추론]** 안정화 작업의 일부입니다. 대시보드에서 문서 링크를 직접 참조한다면 경로 변경에 대비해야 합니다.

## 13. 그린 컴퓨팅

- **[미확인]** 12-05~12-06에 1차 출처로 확인한 새 발표는 없습니다.

## 14. 한국 기업 기술블로그 (네카라쿠배당토)

주말에는 새 글이 없었습니다. 12-02~12-04 글은 대부분 전날까지 다뤘습니다. 아래는 상태만 정리합니다.

| 회사 | 제목 | 게시일 | 상태 |
| --- | --- | --- | --- |
| 우아한형제들 | 날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며 [[20]](#ref-20) | 2026-12-04 | 12-05 브리핑에서 다룸 |
| 당근 | 배포 중 503에서 시작한 Istio xDS 전파 지연 개선기 [[21]](#ref-21) | 2026-12-03 | 12-04 브리핑에서 다룸 |
| 네이버 D2 | JuiceFS P2P 워밍업 - GPU 노드들이 캐시를 서로 나눠 채우게 하기 [[22]](#ref-22) | 2026-12-03 | 12-04~12-05 브리핑에서 다룸 |

- **[사실] 우아한형제들 글의 운영 지표를 다시 짚어 둡니다** [[20]](#ref-20).
  - 다시 짚는 이유는 같은 주 OpenAI·Anthropic의 측정 논의(9장)와 맞닿아 있어서입니다.
  - 팀은 1년치 알람 스레드 274건을 정답 세트로 삼았습니다.
  - 6개 항목을 0/1로 채점하는 루브릭을 썼습니다.
  - 채택 기준(총점 2회 평균 +5 이상)은 실험 전에 커밋해 두었습니다.
  - **[추론]** "나아졌다는 판단을 감이 아니라 사전 등록된 기준으로 한다"는 점에서 랩의 정렬 측정과 같은 원칙입니다.
- **[미확인] 카카오·LINE·쿠팡·토스·두나무.** 12-05~12-06 새 글은 확인하지 못했습니다. 카카오(Kanana-2-audio-encoder)와 토스(12-04)의 최근 글은 전날까지 다뤘습니다.

## 15. Java/Spring 프리랜서 공고

공개 상세 페이지만 확인했습니다. 로그인이 필요한 정보는 수집하지 않았습니다. 이전 브리핑에 실린 공고(159586, 159855, 159859, 159871, 159955, 160000 등)는 새 정보가 없어 제외했습니다.

| 플랫폼 | 제목 | 스택 | 계약형태 | 금액 | 수집일 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | 공공기관 사이트 WebtoB·JEUS → Nginx·Tomcat 이관 개발 (주 8시간, 재택) | Java, Nginx, Tomcat, Tibero(Ncloud) | 기간제·재택, 30일, 시작 12-19(12-31까지 협의) | 월 1,500,000원 | 2026-12-07 | [159737](https://project.wishket.com/project/159737/) |
| 위시켓 | Java/Spring Boot 기반 카드사 대내외 인터페이스 시스템 리뉴얼 (QA 테크 리드) | Java, Spring Boot, FEP·EAI | 기간제, 360일, 서울 영등포 | 월 8,000,000원 | 2026-12-07 | [159811](https://project.wishket.com/project/159811/) |

- **[사실]** 159737은 2026-11-19에 등록됐고 마감일은 12-10입니다. 159811은 2026-11-24에 등록됐고 마감일은 12-08입니다.
- **[미확인] 모집 상태 미확인.** 두 공고 모두 마감 전이지만, 조회 시점에 "모집 중" 표시를 직접 확인하지 못했습니다.
- **[사실]** 프리모아·이랜서에서는 12-05~12-07에 등록된 Java/Spring 공고를 공개 페이지로 확인하지 못했습니다.

## 8. 특별 섹션 — Jev API와 결정 모델

- **[미확인] Jev API.** 12-05~12-06에 새 공식 발표는 확인하지 못했습니다.
- **결정 모델 관점에서 오늘 읽을거리**
  - **[사실]** OpenAI는 정렬 측정 수단마다 "무엇에 쓸 수 있고 무엇은 못 하는지"를 표로 나눴습니다 [[9]](#ref-9).
  - **[사실]** 우아한형제들은 변경을 운영에 적용할지 정하는 기준을 실험 전에 커밋했습니다 [[20]](#ref-20).
  - **[사실]** MCP Registry v1.8.23은 제출 허용 조건을 "패키지·원격 엔드포인트·웹사이트 중 하나"라는 명시적 규칙으로 바꿨습니다 [[16]](#ref-16).
  - **[추론]** 세 사례 모두 판단 기준을 결과를 보기 전에 글로 고정합니다. 결정 모델을 설계할 때 다음 세 가지를 먼저 적어 두면 사후 합리화를 막을 수 있습니다.
    1. 입력 허용 조건
    2. 측정 수단의 적용 범위
    3. 채택 임계값

## 사실 · 추론 · 미확인 정리

- **사실**
  - 리눅스 stable 커널 5종(12-06)
  - VSPC CVE-2026-58072/58073 악용 보고(CCCS 12-02 갱신)
  - MCP Registry v1.8.22/v1.8.23(12-06)
  - deepagents 0.7.45(12-06)
  - Devin 릴리스 노트(12-04)
  - Google SecOps 릴리스 노트(12-06)
  - OpenAI 정렬 측정 글(12-03)
  - ty 1.2.0(12-05)
  - K8s 패치 예정일 12-08
  - OTel GenAI 시맨틱 컨벤션 PR(12-05, 미병합)
- **벤더 주장**
  - Anthropic AAR 연구의 성능 비교
  - knowledge-wiki 예제의 비용 대비 정확도
  - 둘 다 중립 재현은 부재합니다.
- **추론**
  - VSPC를 9.3으로 올려야 하는 이유
  - MCP Registry `..` 거부의 의도
  - 정렬 측정과 사내 에이전트 평가의 공통 원칙
  - 결정 모델 설계 순서
- **미확인**
  - Anthropic AAR 글과 knowledge-wiki 예제의 게시일
  - Azure 업데이트 항목의 본문과 날짜
  - BCI·그린 컴퓨팅·MLOps의 주말 신규 발표
  - Jev API 소식
  - 프리랜서 공고 두 건의 모집 상태

## References

1. <a id="ref-1"></a>LWN.net, "Five more stable kernel updates" (2026-12-06) — https://lwn.net/Articles/1111654/
2. <a id="ref-2"></a>LWN.net, "Stable kernel 7.3.8" (2026-12-06) — https://lwn.net/Articles/1111655/
3. <a id="ref-3"></a>Anthropic Alignment Science Blog, "Automated Researchers Can Mitigate Well-Characterized Alignment Failures" (게시일 미확인) — https://alignment.anthropic.com/2026/automated-alignment-researchers/
4. <a id="ref-4"></a>Anthropic, claude-quickstarts "managed-agents/knowledge-wiki" (GitHub) — https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki
5. <a id="ref-5"></a>Anthropic, Claude Code CHANGELOG (v2.1.337, 2026-12-04) — https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
6. <a id="ref-6"></a>LangChain, deepagents==0.7.45 release (2026-12-06) — https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.45
7. <a id="ref-7"></a>Cognition, Devin Release Notes (2026-12-04 항목) — https://docs.devin.ai/release-notes/overview
8. <a id="ref-8"></a>Kubernetes, "Patch Releases" — https://kubernetes.io/releases/patch-releases/
9. <a id="ref-9"></a>OpenAI, "How we measure alignment" (2026-12-03) — https://openai.com/index/how-we-measure-alignment/
10. <a id="ref-10"></a>Canadian Centre for Cyber Security, "Veeam security advisory (AV26-777) – Update 1" (2026-12-02 갱신) — https://www.cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777
11. <a id="ref-11"></a>Veeam, "KB4893: Vulnerabilities Resolved in Veeam Service Provider Console 9.3" — https://www.veeam.com/kb4893
12. <a id="ref-12"></a>Google Cloud, Google SecOps release notes (2026-12-06) — https://docs.cloud.google.com/chronicle/docs/secops/release-notes
13. <a id="ref-13"></a>Google Cloud Blog, "What's new with Google Cloud" (Nov 30–Dec 4) — https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud
14. <a id="ref-14"></a>Astral, ty releases (1.2.0, 2026-12-05) — https://github.com/astral-sh/ty/releases
15. <a id="ref-15"></a>Model Context Protocol, Registry v1.8.22 (2026-12-06) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.22
16. <a id="ref-16"></a>Model Context Protocol, Registry v1.8.23 (2026-12-06) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.23
17. <a id="ref-17"></a>MLflow, Releases — https://mlflow.org/releases/
18. <a id="ref-18"></a>OpenTelemetry, semantic-conventions-genai PR #797 "Generate registry pages per signal and split docs per operation" (2026-12-05) — https://github.com/open-telemetry/semantic-conventions-genai/pull/797
19. <a id="ref-19"></a>OpenTelemetry, semantic-conventions-genai PR #798 "Keep native telemetry out of reference captures" (2026-12-05) — https://github.com/open-telemetry/semantic-conventions-genai/pull/798
20. <a id="ref-20"></a>우아한형제들 기술블로그, "날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며" (2026-12-04) — https://techblog.woowahan.com/28592/
21. <a id="ref-21"></a>당근 테크블로그, "배포 중 503에서 시작한 Istio xDS 전파 지연 개선기" (2026-12-03) — https://medium.com/daangn/%EB%B0%B0%ED%8F%AC-%EC%A4%91-503%EC%97%90%EC%84%9C-%EC%8B%9C%EC%9E%91%ED%95%9C-istio-xds-%EC%A0%84%ED%8C%8C-%EC%A7%80%EC%97%B0-%EA%B0%9C%EC%84%A0%EA%B8%B0-b134d4a80b01
22. <a id="ref-22"></a>NAVER D2, "JuiceFS P2P 워밍업 - GPU 노드들이 캐시를 서로 나눠 채우게 하기" (2026-12-03) — https://d2.naver.com/helloworld
