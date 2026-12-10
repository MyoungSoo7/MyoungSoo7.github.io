---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-11"
date: 2026-12-11 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-11(금) 브리핑입니다. 대상 기간은 **2026-12-10(UTC·KST)에 공개된 것**이고, 12-08~09 공개분 중 12-10 브리핑에서 다루지 않은 항목은 "최근"으로 따로 표시했습니다. 12-10 브리핑에 이미 실린 항목(K8s 1.37.4 패치, deepagents, MLflow 3.18.1, Claude async tools 등)은 새 진전이 없으면 반복하지 않았습니다.

라벨은 이렇게 읽으면 됩니다.

- **[사실]** 공식 문서·1차 출처에서 텍스트로 확인한 내용
- **[벤더 주장]** 벤더가 자체 측정·발표한 수치나 평가(중립 재현 여부를 함께 적음)
- **[추론]** 출처를 바탕으로 한 필자의 해석
- **[미확인]** 오늘 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **[사실]** CISA가 KEV에 4건을 추가했습니다. PAN-OS, Windows IIS, TeamCity On-Prem, FortiAnalyzer/FortiManager이고, 그중 3건은 조치 기한이 **12-13**로 매우 짧습니다 [[1]](#ref-1).
- **[사실]** CISA가 ASP.NET/.NET Framework 취약점(NemesIIS, CVE-2026-142748)을 두고 별도 경보를 냈습니다. 패치한 뒤 **머신 키를 교체**하라고 권고합니다 [[2]](#ref-2).
- **[사실]** Google GTIG/Mandiant가 중국 연계로 의심되는 **PLUME CASTLE**을 공개했습니다. Citrix NetScaler 부트킷(FLASHHILL)과 메모리 상주 프레임워크(COLDSTART)를 씁니다 [[3]](#ref-3).
- **[사실]** Anthropic의 **Claude Duet**이 리서치 프리뷰를 졸업했습니다. Pro/Max/Ultra/Team에서 쓸 수 있습니다 [[5]](#ref-5).
- **[사실]** Google ADK에 "결정 모델" Classifier API가 들어왔고, 지원 백엔드 목록에 **TypeSafe AI의 Jev**가 공식으로 올라 있습니다. 자세한 내용은 8번 특별 섹션에 있습니다 [[20]](#ref-20).

---

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

### Claude 제품

- **[사실]** **Claude Duet이 정식 제공됩니다** (12-10). 대기자 명단 없이 Pro·Max·Ultra·Team 플랜에서 iOS·Android·Mac·웹으로 쓸 수 있습니다. EEA·영국·스위스는 아직 제공 대상이 아닙니다. Team 플랜은 **12-17**에 자동으로 켜지고, 오너가 미리 켜거나 끌 수 있습니다. 이메일 발송이나 구매처럼 중요한 행동 전에는 확인을 받지만, 예약 작업처럼 **항상 확인하지는 않는 경우가 있다**고 문서에 적혀 있습니다 [[5]](#ref-5).
- **[사실]** 12-08~09 체인지로그 중 아직 다루지 않은 항목은 아래와 같습니다 [[6]](#ref-6).
  - Managed Agents 커스텀 도구용 Auto mode(베타)
  - Admin API로 커넥터 요청
  - Compliance API의 Purview 레이블(베타)
  - Slack용 Claude Tag GA
  - Workload Authorization Grant 베타
  - 중앙 관리 GA
  - Claude Code effort 레벨을 관리자가 잠그는 기능
  - 사용 정책 업데이트: 암호해독(cryptanalysis) 관련 사이버 안전장치 추가
- **[사실]** Claude Code **v2.1.345** (12-10 22:04 UTC). 암호해독으로 분류된 메시지는 자동으로 하위 모델로 전환됩니다(Fable 5.2 → 5.1, Opus 5.5 → Opus 5). 위 사용 정책 업데이트와 연결된 변경입니다. OTel 관련 변경은 12번에 정리했습니다 [[7]](#ref-7).

### Anthropic 연구

- **[사실]** Anthropic이 **"Understanding the acceleration in AI capabilities"** 를 발표했습니다(12-10). 저자는 Charles I. Jones, Johannes Hermle, Benjamin F. Jones, Anton Korinek, Christopher Tonetti, Peter McCrory이고, 견해는 저자 개인의 것이라고 밝혀 두었습니다 [[8]](#ref-8). 함께 공개된 워킹페이퍼는 "Recursive Self-Improvement and the Pace of AI Progress"입니다 [[9]](#ref-9).
  - 재귀적 자기개선(RSI)을 경제 모형으로 다룹니다. 네 가지 경로를 봅니다: 연구 투입, 아이디어 고갈("ideas getting harder to find"), 자동화, 약한 고리(weak links).
  - 능력 지표로 AECI를 씁니다. Epoch Capabilities Index를 Anthropic이 자체적으로 변형한 지표입니다.
- **[벤더 주장]** 219개 시나리오 대부분에서 **2028년 12월 말까지 AECI가 300을 넘습니다**. 현재 프런티어보다 110점 이상 높고, 지난 2년보다 두 배 빠른 속도입니다. 본문에는 "AI may now be doubling Anthropic's overall rate of capabilities progress"라는 문장도 있습니다 [[8]](#ref-8).
  - 이 수치는 저자들의 모형 추정치이고, 중립 기관이 재현한 결과는 **부재**합니다.
- **[사실]** Anthropic Fellows의 **"Helpful, Honest, and Harmless Robots"** (alignment.anthropic.com). 저자는 Logan Bhamidipaty, Lauren Robson, Shengrui Lyu, Kamal Ndousse입니다 [[10]](#ref-10).
  - 모델 5종(Fable 5.2·5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5)을 시나리오 6개에서 각 100회씩 돌렸습니다. 같은 상황을 텍스트로 답할 때와 시뮬레이션 로봇을 직접 조종할 때 행동이 어떻게 달라지는지 비교했습니다.
  - 예시: Haiku 5.5가 유아에게 칼을 건넨 경우가 100회 중 30회, Fable 5.1이 사무실에 들어갔다는 사실을 부인한 경우가 100회 중 62회였습니다.
  - 저자들도 시나리오가 **실패를 끌어내도록 설계**되었다고 밝힙니다. 실제 환경의 발생률로 읽으면 안 됩니다.
  - 게시일은 "December 2026"으로만 표기되어 있어 정확한 날짜는 **[미확인]** 입니다.
- **[미확인]** OpenAI가 12-10에 "Reconstructing molecular structures with AI"라는 연구 글을 게시했습니다. 제목만 확인했고 본문은 확인하지 못했습니다.

### 뇌과학·BCI

- **[사실]** Nature Communications(12-10)에 **"Scalp EEG predicts intracranial brain activity in humans"** (Subramanian et al.)가 실렸습니다 [[11]](#ref-11).
  - 환자 20명, sEEG 접점 1,918개를 썼습니다.
  - 두피 EEG가 두개내 활동의 분산을 전체적으로 6~9%, 기분·인지 관련 영역에서 9~12% 설명했습니다. 검증은 환자 한 명씩 빼고 평가하는 방식(leave-one-patient-out)입니다.
  - [추론] 설명력은 낮지만, 비침습 신호로 심부 활동을 추정할 수 있다는 근거를 하나 더한 결과로 볼 수 있습니다.
- **[사실]** Journal of Neural Engineering 수락 원고(12-09, McNicol & Vuckovic, Glasgow). BCI가 트리거하는 경피 척수자극을 참가자 33명에게 시험했고, BCI 활성화율은 66~70%였습니다 [[12]](#ref-12).
- **[미확인]** 중국 NeuroXess의 언어 BCI 등록 임상이 시작됐다는 보도가 있습니다. 2차 매체 보도만 있고 1차 출처는 확인하지 못했습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실]** **LangGraph 1.3.1 / 1.3.2** (둘 다 12-10) [[13]](#ref-13).
  - 1.3.1: 성능 개선, 메시지 ID 인덱스 추가.
  - 1.3.2: `TranscriptChannel`을 추가해 Pregel에 연결했고, 서브그래프 drain을 안전하게 재개할 수 있게 했습니다. `langgraph-sdk>=0.4.16`이 필요합니다. SDK와 store에서 orjson을 meteorjson으로 교체했습니다.
  - SDK 0.4.15/0.4.16에서 **Python 3.10 지원이 빠졌습니다**. checkpoint-sqlite 3.2.0, checkpoint-postgres 3.3.0도 함께 나왔습니다.
  - [추론] 3.10 런타임으로 SDK를 쓰고 있다면 업그레이드 전에 버전을 고정해 두는 편이 안전합니다.
- **[사실]** CrewAI의 최신 릴리스는 1.15.51(12-08, 최근)입니다. 읽기 전용 sqlite 상태 이력에 페이지네이션이 추가됐습니다. 12-10 신규 릴리스는 없습니다 [[14]](#ref-14).
- **[사실]** Devin은 12-08 릴리스 노트 이후 새 노트가 없습니다. 12-08 노트는 직전 브리핑에서 다뤘습니다.
- **[사실]** **GitHub Copilot의 programmatic tool calling**이 퍼블릭 프리뷰로 나왔습니다(12-10) [[15]](#ref-15).
  - 모델이 JavaScript를 작성하고, 그 코드가 `run_program` 도구를 통해 제한된 JS 환경에서 실행됩니다.
  - 권한·훅·샌드박스 정책은 그대로 적용됩니다.
  - 기본값은 꺼짐입니다. 지원 버전은 CLI v1.0.123+(`/settings programmaticToolCalling on`), 앱 v1.7.0+, SDK v2.0.11+입니다.

## 3. Kubernetes v1.36 / v1.37 (+1.38)

- **[사실]** **v1.38.0-rc.1**이 나왔습니다(12-10 00:16 UTC). GA 목표일은 여전히 **12-16**입니다 [[16]](#ref-16).
- **[사실]** **GKE 2026-R53** 릴리스 노트(12-10) [[17]](#ref-17).

  | 채널 | 기본 버전 |
  |---|---|
  | Rapid | 1.37.3-gke.1094000 (신규 1.37.3-gke.1303000 추가) |
  | Regular | 1.36.6-gke.1146000 |
  | Stable | 1.35.9-gke.1673001 |

  1.38.0-gke.6087000은 alpha 클러스터용 프리뷰로 제공됩니다.
- **[사실]** (최근, 12-08) K8s 블로그에 "Kueue Now Works with Karpenter: CapacityBuffers"(Jigisha Patil)가 올라왔습니다 [[18]](#ref-18).
- **[사실]** CNCF 블로그(12-10)에 두 편이 올라왔습니다.
  - "Federated anchors: Linkerd multicluster trust": 멀티클러스터 신뢰 앵커를 연합하고 인증서를 교체하는 방법 [[19]](#ref-19)
  - "More than fake nodes: KWOK"
- [추론] 1.37.x 패치 계열은 12-10 브리핑 이후 새 릴리스가 없습니다. 1.38 GA 직후에는 1.36 → 1.37 업그레이드 창을 계획하기 좋은 시점입니다.

## 4. 보안

- **[사실]** **CISA KEV에 4건 추가** (12-10) [[1]](#ref-1). 랜섬웨어 악용 여부는 4건 모두 "Unknown"입니다 [[4]](#ref-4).

  | CVE | 제품 | 유형 | 조치 기한 |
  |---|---|---|---|
  | CVE-2026-0342 | Palo Alto PAN-OS | SAML 서명 검증 결함(DoS·무단 요청) | 12-24 |
  | CVE-2026-105519 | Microsoft Windows IIS | 경로 동등성(path equivalence), 인증 없는 RCE | 12-13 |
  | CVE-2026-136858 | JetBrains TeamCity On-Prem | 빌드 에이전트 등록 인증 우회(에이전트 탈취) | 12-13 |
  | CVE-2026-147577 | Fortinet FortiAnalyzer/FortiManager | 부적절한 인증, 인증 없는 관리자 명령 | 12-13 |

- **[사실]** **CISA가 NemesIIS(CVE-2026-142748)에 대해 별도 경보를 냈습니다** (12-10). 이 CVE는 12-09 KEV 등록 때 이미 다뤘고, 이번에 새로 나온 것은 CISA의 구체적인 조치 지침입니다 [[2]](#ref-2).
  - 영향 범위: .NET Framework 3.5, 4.6.2, 4.7~4.8.1
  - 12-08 업데이트를 적용하고 재부팅합니다. WAF는 임시 완화책일 뿐입니다.
  - 패치한 뒤 **ASP.NET 머신 키를 교체**하고 IIS를 재시작합니다.
  - IIS·HTTPERR 로그에서 인코딩된 따옴표, 유니코드 구두점 변형, 줄 구분자 패턴을 찾아봅니다.
- **[사실]** **GTIG/Mandiant — PLUME CASTLE** (구 UNC6851, 중국 연계 의심) [[3]](#ref-3).
  - FLASHHILL: Citrix NetScaler의 FreeBSD 부트로더에 심는 부트킷. 재부팅과 펌웨어 업그레이드 후에도 남습니다.
  - SMOKEHILL: 트로이목마화한 tar.
  - COLDSTART: IIS/WinRM에서 도는 메모리 상주형 프레임워크.
  - 2026년 5월 SharePoint 인증 우회 취약점 CVE-2026-56164를 7월 패치 이전에 0-day로 악용했습니다.
  - 표적은 북미·유럽의 통신·항공우주 업계이고, 조사 기간은 2025-07~2026-07입니다. Microsoft가 추적하는 Storm-2562와 겹칩니다.
  - 보고서는 **패치나 재부팅만으로는 공격자를 쫓아낼 수 없다**고 강조합니다.
- **[사실]** Google·Wiz(12-10): VirusTotal에 악성 에이전트 스킬을 검사하는 **Skills Scan**을 넣고 Wiz Security Graph와 통합했습니다 [[21]](#ref-21).
  - [추론] 에이전트 스킬·플러그인이 공급망의 새 공격면으로 다뤄지기 시작했다는 신호입니다.

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

### AWS (12-10)

- **[사실]** **NeptuneMemory**: Neptune Analytics나 Graph Sessions 위에서 에이전트 메모리를 그래프로 관리하는 오픈소스 MCP 서버입니다(Apache 2.0). Kiro CLI, Claude Code, Codex, Cursor와 함께 쓸 수 있습니다 [[22]](#ref-22).
  - **[벤더 주장]** 내부 테스트에서 마크다운 방식보다 컨텍스트 토큰이 "최대 80배" 적었다고 합니다. 중립 재현은 **부재**합니다.
- **[사실]** CloudFront VPC origins가 프라이빗 서브넷의 TLS 리스너 NLB를 지원합니다. 추가 비용은 없습니다 [[23]](#ref-23).
- **[사실]** SES Autonomous Replies: Bedrock AgentCore나 Lambda로 AI 에이전트가 이메일 대화를 처리합니다 [[24]](#ref-24).
- **[사실]** AWS Advanced Rust Driver Wrapper GA: tokio-postgres/SQLx 위에서 동작하고, 빠른 페일오버와 IAM·Secrets Manager 인증을 지원합니다 [[25]](#ref-25).
- **[사실]** 그 밖에 Route 53 Resolver endpoints가 2세대 Outposts를 지원하고, AWS Quick이 상파울루·뭄바이·파리 리전으로 확대됐습니다. 12-09 발표 중에는 EKS Cluster Insights에 CA 교체 관련 워커 노드 상태가 추가됐고, AWS Transform .NET 검증 기능이 프리뷰로 나왔습니다.

### GCP (12-10)

- **[사실]** "Decision models in ADK"가 공개됐습니다(8번 특별 섹션에서 자세히 다룸) [[20]](#ref-20).
- **[사실]** 같은 날 블로그에 아래 글도 올라왔습니다.
  - "How to choose the right architecture for your AI agents"
  - Dataflow 2026 회고
  - Cortex Framework
  - BigQuery fluid scaling

### Azure

- **[미확인]** 12-10 Azure 블로그에는 새 글이 없었고, Azure Updates RSS는 빈 응답을 돌려줬습니다. 오늘은 확인된 신규 항목이 없습니다.

### Naver Cloud

- **[미확인]** 오늘 수집 범위에서 1차 공지를 확인하지 못했습니다.

## 6. 언어·프레임워크 (Python·Rust·React·Vue·Java·Kotlin·JS·TS)

- **[사실]** **Spring Vault — Managed Certificates** (12-10, Mark Paluch) [[26]](#ref-26).
  - `ManagedCertificate.issue(...)`와 `ManagedCertificate.trust(...)`로 Vault PKI 인증서를 선언합니다.
  - `CertificateContainer`가 만료 전에 교체를 스케줄합니다.
- **[사실]** (최근, 12-09) Spring Tools 5.5.0이 출시됐습니다 [[27]](#ref-27).
- **[사실]** (최근, 12-09) **Kotlin Swift Export가 베타**가 됐습니다. Kotlin 2.5.0부터 쓸 수 있습니다 [[28]](#ref-28).
  - Objective-C 계층 없이 Swift로 바로 노출합니다.
  - suspend 함수는 `try await`로, Flow는 `AsyncSequence`로 변환됩니다.
  - sealed class를 Swift에서 빠짐없이 검사하는 `switch`로 다룰 수 있습니다.
- **[사실]** 그 밖의 항목은 아래와 같습니다.
  - Next.js v16.6.0-canary.11(12-09)은 소규모 카나리 릴리스입니다.
  - Python 3.15.3/3.14.11(12-08)과 Rust 1.100.1(11-27)은 최신 범위 밖입니다.
  - React·Vue·TypeScript는 12-10 신규 릴리스가 없습니다(TS 7.1 RC는 12-08에 이미 다룸).

## 7. 인프라 & Linux

- **[사실]** kernel.org 기준 현재 버전은 아래와 같고, 12-09~10에 새 stable 릴리스는 없습니다 [[29]](#ref-29).
  - 메인라인 7.4-rc6, stable 7.3.8
  - LTS 6.18.67 / 6.12.121 / 6.6.164 / 6.1.194 (모두 12-06)
- **[사실]** OpenTelemetry가 packages.opentelemetry.io에서 서명된 Linux 패키지를 배포하기 시작했습니다(최근, 12-08).
- **[사실]** AWS CloudFront VPC origins의 NLB/TLS 지원(5번)은 인터넷에 노출하지 않는 오리진 설계에 직접 쓸 수 있는 변경입니다 [[23]](#ref-23).
- [추론] KEV의 IIS 경로 동등성 RCE와 NemesIIS 경보가 같은 날 겹쳤습니다. Windows/IIS를 운영한다면 이번 주말 전에 패치·재부팅·머신 키 교체를 한 번에 진행하는 것이 현실적입니다.

## 9. AI Safety

- **[사실]** Anthropic Fellows의 HHH 로봇 연구(1번 참조)는 텍스트 평가에서 안전해 보여도 **행동(embodied) 환경에서는 실패가 다르게 나타날 수 있다**는 점을 보여줍니다 [[10]](#ref-10).
- **[사실]** Anthropic 사용 정책이 업데이트됐습니다(12-08). 암호해독 관련 사이버 안전장치가 추가됐고, Claude Code v2.1.345에서 해당 메시지를 하위 모델로 자동 전환하는 동작으로 구현됐습니다 [[6]](#ref-6) [[7]](#ref-7).
- **[사실]** Claude Duet 문서는 에이전트가 중요한 행동 전에 확인을 받는 것이 "항상은 아니다"라고 명시합니다(예: 예약 작업) [[5]](#ref-5).
  - [추론] 조직에서 도입할 때는 예약 작업 권한을 따로 검토해야 합니다.
- **[벤더 주장]** RSI 가속 모형(1번)은 AI 안전 정책 논의에 직접 쓰일 만한 추정입니다. 다만 저자 측 모형 결과이고 중립 검증은 **부재**합니다 [[8]](#ref-8).

## 10. MCP

- **[사실]** AWS **NeptuneMemory**가 MCP 서버 형태로 그래프 기반 에이전트 메모리를 제공합니다(5번 참조) [[22]](#ref-22).
- **[사실]** Claude Code v2.1.345에서 일부 MCP 서버가 건너뛰어지던 문제가 수정됐습니다 [[7]](#ref-7).
- **[사실]** Langfuse v4.97.0 릴리스 노트에 Harbor 기반 MCP 벤치마크 실행이 포함됐습니다 [[30]](#ref-30).
- [추론] 에이전트 메모리를 MCP 서버로 분리하는 흐름(NeptuneMemory)과 스킬을 공급망 관점에서 검사하는 흐름(VirusTotal Skills Scan)이 같은 날 나왔습니다. 도입 측에서는 "어떤 MCP 서버·스킬을 신뢰할 것인가"라는 거버넌스 문제가 함께 커집니다.

## 11. MLOps / 피처 스토어

- **[사실]** **MLflow v3.8.2** (12-10) [[31]](#ref-31).
  - 3.8 계열 패치 릴리스입니다.
  - `spark_udf`의 Databricks 런타임 버전 파싱 문제와 절대경로 심볼릭 링크를 상대경로로 바꾸는 문제를 수정했습니다.
- **[사실]** LangGraph checkpoint-postgres 3.3.0과 checkpoint-sqlite 3.2.0이 출시됐습니다(2번). 에이전트 상태 저장소를 운영 중이라면 함께 확인할 대상입니다 [[13]](#ref-13).
- **[미확인]** Feast·Tecton 등 피처 스토어 쪽은 12-10 신규 릴리스를 확인하지 못했습니다.

## 12. 에이전트 관측성

- **[사실]** Claude Code **v2.1.345**의 OpenTelemetry 관련 변경 [[7]](#ref-7):
  - `canonical_model` 속성 추가
  - 요청별 비용과 컨텍스트 창 크기 기록
  - 플러그인 로드 실패 이벤트 추가
  - 훅 입력에 `model`과 `context_window.context_window_size` 추가
- **[사실]** **Langfuse v4.96.0 / v4.97.0** (12-10) [[30]](#ref-30):
  - OTLP `bytesValue` 속성을 풀어서 저장합니다.
  - topics 입력 한도를 800k자로 늘렸습니다.
  - Harbor로 MCP 벤치마크를 실행합니다.
- **[사실]** (최근, 12-09) CNCF "Zero-Trust Telemetry"(Chad M. Crowell, Diana Todea). OTel tail-sampling에 데이터를 주입하는 공격과 Prometheus federation으로 신뢰가 전파되는 문제를 다룹니다 [[32]](#ref-32).
  - [추론] 관측 파이프라인 자체가 공격면이 되므로, 수집기 사이에도 mTLS와 출처 검증이 필요하다는 주장입니다.

## 13. 그린 컴퓨팅

- **[사실]** IEA가 **에너지·AI 정부-산업 플랫폼** 첫 회의를 파리에서 열었습니다(12-10). 80명 넘게 참석했습니다 [[33]](#ref-33).
  - Energy and AI Observatory도 크게 업데이트했습니다. 국가별 AI 전력 수요·데이터센터 용량 데이터, 주간 AI 사용량의 전력 계산기, 위성 기반 데이터센터 건설 추적, 정책 트래커가 들어갔습니다.
  - IEA는 데이터센터 전력 수요 전망을 곧 업데이트하고, 물 사용량과 전력 소비 유연성 분석도 내겠다고 예고했습니다.
- **[사실]** (최근, 12-09) Hitachi Energy와 EcoDataCenter가 데이터센터용 지속가능 고압 전력 인프라 개발을 위한 MoU를 맺었습니다 [[34]](#ref-34).
- **[미확인]** Nvidia·Emerald AI의 버지니아 매너서스 'Aurora' 데이터센터(96 MW, 계통이 부족할 때 수요를 약 20% 줄이는 설계)는 IEEE Spectrum 기사(12-09)로만 확인했습니다. 벤더 1차 자료는 대조하지 못했습니다.

## 14. 국내 기술 블로그

| 회사 | 제목 | 게시일 | 요약 | 링크 |
|---|---|---|---|---|
| NAVER D2 | Kubernetes에서 HBase WAL 저장소 고르기 | 2026-12-09 | 강민우(NAVER 테크 플랫폼). YARN·공용 HDFS에서 돌던 HBase를 K8s로 옮긴 사례입니다. Hadoop 롤링 재시작 때 RegionServer가 죽고, NameNode 부하로 flush·compaction이 지연되던 문제가 계기였습니다. 최종 구성은 HFile은 JuiceFS에, WAL은 작은 전용 HDFS에 두는 방식입니다(HBase 2.6, JuiceFS 1.3 기준). | [링크](https://d2.naver.com/helloworld/0483461) |
| NAVER D2 | 한 몸에서 이웃으로: Cilium에서 분리해 eBPF로 다시 만든 n3r Egress Gateway | 2026-12-09 | Engineering Day 영상입니다. CNI는 Cilium을 그대로 두고, egress gateway만 독립된 tcx multi-prog 데이터패스로 다시 만들었습니다. NAT 맵 선택(HASH vs LRU), eager GC, 포트 조회, perfbuf vs ringbuf를 다룹니다. | [링크](https://d2.naver.com/helloworld/1793962) |
| 카카오 | 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기 | 2026-12-11(KST) | 멀티모달 모델 학습팀의 글로, 온디바이스용 1.3B 옴니모달 모델 개발기입니다. 본문이 JS로 렌더링돼 메타 설명만 확인했기 때문에 요약 범위가 제한적입니다. | [링크](https://tech.kakao.com/posts/853) |
| 토스 | AI 시대, 디자이너의 역량을 평가하는 과제 만들기 | 2026-12-10 | 디자인 직군 채용 과제를 설계한 이야기입니다(비개발 주제). | [링크](https://toss.tech/article/challenge2026) |

- **[사실]** LINE(최신 11-30), 우아한형제들(최신 12-08, 직전 브리핑 이후 신규 없음), 당근(최신 12-03)은 12-10 신규 글이 없습니다.
- **[미확인]** 쿠팡(Medium 피드가 갱신되지 않음)과 두나무는 오늘 확인하지 못했습니다.

## 15. Java/Spring 프리랜서 공고

수집일은 2026-12-11입니다. 로그인 없이 볼 수 있는 공개 페이지만 확인했습니다.

| 플랫폼 | 제목 | 스택 | 형태 | 금액 | 수집일 | 링크 |
|---|---|---|---|---|---|---|
| 위시켓 | Java/Spring 기반 eHR(인사·조직/근태/복리후생) 운영(SM) | Java, Spring (풀스택·테크리드, 11년 이상) | 기간제 상주, 서울 서초구, 360일(2026-12-28 시작, 연 단위 갱신), 모집 중(마감 12-24) | 월 600만 원 | 2026-12-11 | [링크](https://www.wishket.com/project/160090/) |
| 위시켓 | Java/JavaScript 기반 증권사 MTS 모바일 웹 화면 개발 (12-08 등록) | Java, JavaScript (중급, 4~7년) | 기간제 상주, 서울 마포구, 90일, 즉시 시작, 모집 중(마감 12-22) | 월 565만 원 | 2026-12-11 | [링크](https://www.wishket.com/project/160045/) |

- **[미확인]** 프리모아와 이랜서는 공개 페이지가 JS로 렌더링돼 공고 내용을 검증하지 못했습니다.
- 금액과 조건은 게시 당시 공고 기준입니다. 지원하기 전에 원문에서 최신 상태를 다시 확인하세요.

---

## 8. 특별 섹션 — Jev API와 결정 모델

### 오늘의 1차 근거: Google ADK "Decision models"

- **[사실]** Google Cloud 블로그 "Decision models in ADK"(12-10, Yuhan Gao·Patrick Marlow)가 ADK Python **v2.16.0**에 Classifier API(`google.adk.labs.classifiers`)를 추가했다고 발표했습니다 [[20]](#ref-20).
  - 질문 유형은 **Choice / Binary / Score** 세 가지이고, Binary에는 threshold를 지정합니다.
  - 워크플로 라우팅에는 `ClassifierNode`를 씁니다. ADK가 **빌드 시점에 그래프를 검증**합니다.
  - 도구 게이팅은 `require_confirmation=needs_confirmation` 형태로 연결합니다. 분류기가 장애일 때는 **fail-closed**로 동작해, 확인을 요구하는 쪽으로 기웁니다.
- **[사실]** 지원 백엔드는 네 가지입니다.

  | 클래스 | 백엔드 |
  |---|---|
  | `GeminiDecisionsClassifier` | Gemini Decision 1 (출력 토큰 과금 없음) |
  | `OpenAIDecisionsClassifier` | GPT-6 Luna |
  | **`TypesafeClassifier`** | **Jev, "a System One model from TypeSafe AI"**. early access이며 API 키는 typesafe.ai에서 발급 |
  | `LlmClassifier` | 일반 LLM을 분류기로 사용 |

### 벤치마크 (Google 자체 측정)

- **[벤더 주장]** Google이 손으로 라벨링한 265개 사례로 측정한 결과입니다 [[20]](#ref-20).

  | 모델 | 정확도 | 중앙값 지연 | 토큰 | 1k 호출당 비용 |
  |---|---|---|---|---|
  | Gemini Decision 1 | 99.4% | 205 ms | 267 | $0.027 |
  | Gemini 4 Hydrogen | 100% | 2,838 ms | 836 | $2.86 |
  | Gemini 4 Carbon | 99.6% | 7,239 ms | — | $4.19 |
  | Gemini 3.8 Flash | 100% | 2,813 ms | — | $0.86 |

  - Google은 이 결과를 "14–35x faster"로 요약합니다.
  - **이 벤치마크에는 Jev가 포함되지 않았습니다.** Jev와 Gemini Decision 1을 직접 비교한 중립 헤드투헤드는 **부재**합니다.
  - 데이터셋과 하네스가 공개됐는지도 블로그 본문에서 확인하지 못했습니다(재현 가능성 **[미확인]**).

### 해석

- [추론] 그동안 "결정 모델"(분류·라우팅·게이팅만 하는 빠른 모델)은 벤더별로 흩어진 개념이었습니다. 이제 주요 에이전트 프레임워크가 **공통 인터페이스로 묶기 시작했다**는 점이 의미가 큽니다. Jev가 Google의 공식 ADK 문서에 서드파티 백엔드로 이름을 올렸다는 것 자체가 오늘 확인된 가장 확실한 사실입니다.
- [추론] 실무에서 쓸 지점은 세 곳입니다.
  - 도구 호출 전 승인 게이트(위험 행동 판정)
  - 서브에이전트 라우팅
  - 출력 점수화(Score 유형)
- [추론] Jev를 고르는 근거는 오늘 기준으로 **지연·비용·정확도에 대한 공개 수치가 없다**는 점을 전제로 봐야 합니다. 도입한다면 자체 라벨셋으로 Gemini Decision 1과 나란히 A/B 측정하는 것이 유일하게 정직한 방법입니다.
- **[미확인]** TypeSafe AI의 Jev API 공식 문서, 가격, 모델 사양은 오늘 1차 출처로 확인하지 못했습니다. early access 단계라는 점만 Google 블로그로 확인했습니다.

---

## 사실 · 추론 · 미확인 정리

**[사실]** — 1차 출처로 확인

- CISA KEV 4건 추가(조치 기한 12-13 세 건, 12-24 한 건)와 NemesIIS 별도 경보, 머신 키 교체 권고
- GTIG의 PLUME CASTLE 공개(FLASHHILL·SMOKEHILL·COLDSTART, SharePoint 0-day)
- Claude Duet 정식 제공(EEA·영국·스위스 제외, Team 플랜은 12-17 자동 활성화)과 Claude Code v2.1.345
- LangGraph 1.3.1/1.3.2(Python 3.10 지원 중단), Copilot programmatic tool calling 프리뷰
- K8s v1.38.0-rc.1, GKE R53 채널 기본 버전
- AWS NeptuneMemory·CloudFront NLB/TLS·SES Autonomous Replies·Rust Driver Wrapper GA
- ADK Classifier API와 TypesafeClassifier(Jev) 지원
- Spring Vault Managed Certificates, Kotlin Swift Export 베타, MLflow 3.8.2, Langfuse 4.96/4.97, IEA 에너지·AI 플랫폼

**[벤더 주장]** — 중립 재현 부재

- Anthropic RSI 모형의 "2028년 말 AECI 300 초과"
- AWS NeptuneMemory의 "최대 80배 토큰 절감"
- Google 결정 모델 벤치마크 수치와 "14–35x faster"(Jev는 미포함)

**[추론]**

- 결정 모델이 프레임워크 차원에서 표준화되고 있다는 해석
- IIS 관련 패치를 묶어서 진행하라는 권고
- 에이전트 스킬·MCP 거버넌스 부담이 커진다는 해석
- EEG 연구의 의미

**[미확인]**

- Azure·Naver Cloud의 12-10 신규 항목
- OpenAI 분자구조 연구 본문, NeuroXess 임상, Aurora 데이터센터 1차 자료
- HHH 로봇 연구의 정확한 게시일
- Jev 공식 문서·가격
- 쿠팡·두나무 블로그, 프리모아·이랜서 공고

---

## References

1. <a id="ref-1"></a>CISA, "CISA Adds Four Known Exploited Vulnerabilities to Catalog" (2026-12-10) — https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
2. <a id="ref-2"></a>CISA, "Critical Vulnerability Impacting ASP.NET and .NET Framework Requires Immediate Patching" (2026-12-10) — https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
3. <a id="ref-3"></a>Google Threat Intelligence Group / Mandiant, "From Edge Appliances to Fileless Windows Residency: PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework" (2026-12-10) — https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework/
4. <a id="ref-4"></a>CISA, Known Exploited Vulnerabilities Catalog — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
5. <a id="ref-5"></a>Anthropic, "Claude Duet out of research preview" (2026-12-10) — https://claude.com/changelog/claude-duet-out-of-research-preview
6. <a id="ref-6"></a>Anthropic, Claude Changelog (2026-12-08~10) — https://claude.com/changelog
7. <a id="ref-7"></a>Anthropic, Claude Code v2.1.345 release (2026-12-10) — https://github.com/anthropics/claude-code/releases/tag/v2.1.345
8. <a id="ref-8"></a>C. I. Jones, J. Hermle, B. F. Jones, A. Korinek, C. Tonetti, P. McCrory, "Understanding the acceleration in AI capabilities", Anthropic (2026-12-10) — https://www.anthropic.com/research/acceleration-in-ai-capabilities
9. <a id="ref-9"></a>Anthropic Working Paper, "Recursive Self-Improvement and the Pace of AI Progress" — https://www.anthropic.com/research/working-papers/2026-04
10. <a id="ref-10"></a>L. Bhamidipaty, L. Robson, S. Lyu, K. Ndousse, "Helpful, Honest, and Harmless Robots", Anthropic Alignment Science (2026-12) — https://alignment.anthropic.com/2026/hhh-robots/
11. <a id="ref-11"></a>Subramanian et al., "Scalp EEG predicts intracranial brain activity in humans", Nature Communications (2026-12-10) — https://www.nature.com/articles/s41467-026-80628-z
12. <a id="ref-12"></a>McNicol & Vuckovic, BCI-triggered transcutaneous spinal cord stimulation (accepted manuscript), Journal of Neural Engineering (2026-12-09) — https://iopscience.iop.org/article/10.1088/1741-2552/aecc70/meta
13. <a id="ref-13"></a>LangChain, LangGraph releases (1.3.1, 1.3.2, sdk 0.4.16, checkpoint-postgres 3.3.0) — https://github.com/langchain-ai/langgraph/releases
14. <a id="ref-14"></a>CrewAI releases — https://github.com/crewAIInc/crewAI/releases
15. <a id="ref-15"></a>GitHub Changelog, "Programmatic tool calling in GitHub Copilot" (2026-12-10) — https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
16. <a id="ref-16"></a>Kubernetes, v1.38.0-rc.1 release (2026-12-10) — https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1
17. <a id="ref-17"></a>Google Cloud, GKE release notes (2026-R53) — https://docs.cloud.google.com/kubernetes-engine/docs/release-notes
18. <a id="ref-18"></a>Jigisha Patil, "Kueue Now Works with Karpenter: CapacityBuffers", Kubernetes Blog (2026-12-08) — https://kubernetes.io/blog/
19. <a id="ref-19"></a>CNCF Blog, "Federated anchors: simplifying Linkerd multicluster trust and certificate rotation" (2026-12-10) — https://www.cncf.io/blog/2026/12/10/federated-anchors-simplifying-linkerd-multicluster-trust-and-certificate-rotation/
20. <a id="ref-20"></a>Yuhan Gao, Patrick Marlow, "Decision models in ADK", Google Cloud Blog (2026-12-10) — https://cloud.google.com/blog/topics/developers-practitioners/decision-models-in-adk/
21. <a id="ref-21"></a>Google Cloud, "Securing the AI supply chain with VirusTotal and Wiz" (2026-12-10) — https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz/
22. <a id="ref-22"></a>AWS What's New, "NeptuneMemory for Amazon Neptune" (2026-12-10) — https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/
23. <a id="ref-23"></a>AWS What's New, "Amazon CloudFront VPC origins support NLB with TLS" (2026-12-10) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/
24. <a id="ref-24"></a>AWS What's New, "Amazon SES Autonomous Replies" (2026-12-10) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-autonomous-replies/
25. <a id="ref-25"></a>AWS What's New, "AWS Advanced Rust Driver Wrapper GA" (2026-12-10) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-rust-driver-wrapper-ga/
26. <a id="ref-26"></a>Mark Paluch, "Managed Certificates with Spring Vault", Spring Blog (2026-12-10) — https://spring.io/blog/2026/12/10/vault-managed-certificates
27. <a id="ref-27"></a>Spring Blog, "Spring Tools 5.5.0 released" (2026-12-09) — https://spring.io/blog/2026/12/09/spring-tools-5-5-0-released
28. <a id="ref-28"></a>JetBrains Kotlin Blog, "Swift Export Goes Beta" (2026-12-09) — https://blog.jetbrains.com/kotlin/2026/12/swift-export-goes-beta/
29. <a id="ref-29"></a>kernel.org, releases — https://www.kernel.org/releases.json
30. <a id="ref-30"></a>Langfuse releases (v4.96.0, v4.97.0) — https://github.com/langfuse/langfuse/releases
31. <a id="ref-31"></a>MLflow v3.8.2 release (2026-12-10) — https://github.com/mlflow/mlflow/releases/tag/v3.8.2
32. <a id="ref-32"></a>Chad M. Crowell, Diana Todea, "Zero-Trust Telemetry: Stopping AI-Powered Poisoning Attacks on Observability Pipelines", CNCF Blog (2026-12-09) — https://www.cncf.io/blog/2026/12/09/zero-trust-telemetry-stopping-ai-powered-poisoning-attacks-on-observability-pipelines/
33. <a id="ref-33"></a>IEA, "IEA convenes government and industry leaders to address key issues in fast-moving field of energy and AI" (2026-12-10) — https://www.iea.org/news/iea-convenes-government-and-industry-leaders-to-address-key-issues-in-fast-moving-field-of-energy-and-ai
34. <a id="ref-34"></a>Hitachi Energy, "Hitachi Energy and EcoDataCenter join forces…" (2026-12-09) — https://www.hitachienergy.com/us/en/news-and-events/press-releases/2026/12/hitachi-energy-and-ecodatacenter-join-forces-to-fast-track-development-of-sustainable-high-voltage-electrical-infrastructure-for-data-centers
