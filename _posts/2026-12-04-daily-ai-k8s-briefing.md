---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-04"
date: 2026-12-04 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-12-04(금) 아침 브리핑입니다. 수집 기준은 2026-12-02~12-03(현지 시각) 공개분입니다. 전날(12-03) 브리핑에 실린 항목은 새 진전이 있을 때만 다시 다룹니다.

**표기 규칙**
- **[사실]** 1차·공식 출처로 확인한 내용입니다.
- **[벤더 주장]** 벤더나 회사가 직접 낸 수치·벤치마크입니다. 중립적인 재현이 있는지 함께 적습니다.
- **[추론]** 필자의 해석입니다.
- **[미확인]** 원문을 확인하지 못했거나 아직 나오지 않은 내용입니다.

모든 항목은 본문 링크와 글 끝 References로 원문을 밝힙니다.

## 오늘의 핵심

- **Anthropic: 허니토큰으로 탈출하려는 에이전트를 막는다.** 샌드박스 탈출 시나리오 평가에서 허니토큰이 탈출의 약 93%를 막았고 오탐은 없었다고 밝혔습니다. 함께 쓰는 추론 훅 사양은 공개했고, Rust 구현체는 오픈소스로 냈습니다 [[1]](#ref-1).
- **Spring AI Agent 0.8.0 공개.** 12-03 브리핑에서 "미확인"으로 남긴 Spring 팀의 12-03 발표는 Java·Kotlin용 에이전트 프레임워크였습니다. JetBrains는 Koog에 새 기능을 더하지 않고 Spring AI Agent로 힘을 모은다고 밝혔습니다 [[4]](#ref-4) [[5]](#ref-5) [[6]](#ref-6).
- **CISA KEV에 Acronis Backup 플러그인 추가.** cPanel & WHM / Plesk용 Acronis Backup 플러그인의 부적절한 권한 검사 취약점(CVE-2026-87887)이 12-03 목록에 올랐습니다. 연방기관의 조치 기한은 12-17입니다 [[8]](#ref-8) [[9]](#ref-9).
- **당근 SRE: 배포 중 503의 원인은 istiod 푸시 큐 적체.** 불필요한 full push 두 갈래를 없애자 프록시별 설정 전송 시간이 평균 1,051ms에서 10ms로 줄었습니다 [[27]](#ref-27).

---

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

- **[사실] Anthropic, "Looking back on the 2026 midterms" (12-03).** Anthropic Insights로 미국 중간선거 기간 Claude 대화를 개인정보를 보호하는 방식으로 집계했습니다 [[2]](#ref-2).
  - **선거 당일:** 정치 관련 대화가 약 9.6%, 선거 관련 대화가 약 5.3%였습니다.
  - **직전 1주:** 정치 관련 대화는 약 5.9%, 선거 관련 대화는 1.4%였습니다.
  - **계정 기준:** 약 21%가 정치 대화를 했습니다. 선거 대화는 10%였고, 투표 방법 안내를 요청한 계정은 3.4%였습니다.
  - **오남용:** 선거 관련 오남용은 극히 드물었다고 밝혔습니다.
- **[미확인·보도 기반] Anthropic 인도 응용 AI 연구소.** 2027년 초 개소한다는 보도가 12-03에 여러 매체에서 나왔습니다. 그러나 anthropic.com 뉴스룸의 원문은 확인하지 못했습니다. 그래서 세부 내용(정부 기관과의 협력 등)은 사실로 적지 않습니다.
- **[참고] Claude Fable 5.2 블랙홀 물리 연구 글은 11-17 발행입니다** [[3]](#ref-3). 최근 다시 회자되고 있지만 신규 소식이 아니므로 "최신"으로 분류하지 않습니다.
- **뇌과학/BCI**
  - **[보도 기반] 중국 첫 무선 침습형 중국어 BCI 임상.** 복단대 부속 화산병원 등 연구팀이 9월에 시술했고, 그 결과를 성과 발표회에서 공개했습니다 [[23]](#ref-23) [[24]](#ref-24).
    - **구조:** 두 뇌 영역에 각 256채널 전극을 심습니다. 한 경로는 음소를, 다른 경로는 성조를 디코딩합니다.
    - **성능:** 소리 내어 말하려 할 때 실시간 한자 정확도가 95% 이상, 속도가 약 80자/분입니다. 속으로 말할 때는 90% 이상, 약 110자/분입니다.
    - **한계:** 동료심사 논문은 아직 확인하지 못했습니다. 위 수치는 병원 측 발표를 언론이 전한 것입니다.
  - **[사실·프리프린트] Echo Neurotechnologies·UCSF(Edward Chang 등), ECoG 음성 디코딩 개선 (bioRxiv, 12-02).** 이전 임상 데이터를 새 데이터 없이 알고리즘만 바꿔 다시 분석했습니다 [[25]](#ref-25).
    - **방법:** 특징을 300Hz 대역까지 넓혔고, conformer와 LLM 재순위화를 도입했습니다.
    - **결과:** 오프라인 분석에서 단어 오류율 중앙값이 5.0%, 평균 속도가 82단어/분이었습니다.
    - **한계:** 동료심사 전이고, 참가자 1명의 오프라인 결과입니다. 저자들도 이 점을 한계로 밝혔습니다.
  - **[사실] TUM, 뇌졸중 후 단일 뉴런 iBCI 기록의 장기 안정성 (Journal of Neural Engineering, 2026-12).** 만성 실어증 환자 1명을 1,240일에 걸쳐 111회 기록했습니다. 그 기간 동안 유닛 수율과 신호 품질이 안정적이었다고 보고했습니다 [[26]](#ref-26).

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실] Spring AI Agent 0.8.0 (12-03, Sébastien Deleuze)** [[4]](#ref-4)
  - **추상화:** `Agent<I,O>` 하나로 통일했습니다. 구현은 `ChatClientAgent`, `ModelGraphAgent`, `GraphAgent`입니다.
  - **병렬 실행:** `AgentNodes.parallel`과 `SelectionPolicy`로 여러 노드를 병렬로 돌리고 결과를 고릅니다.
  - **기능:** 세션·체크포인트(`SessionFeature`·`CheckpointFeature`), 훅·인터셉터·리스너, A2A 지원, 가상 스레드 기반 스트리밍을 제공합니다.
  - **로드맵:** `spring-projects-experimental/spring-ai-agent`에서 인큐베이팅합니다. 2027년 5월 Spring AI 3.0에 합칠 계획입니다.
- **[사실] JetBrains의 Koog 정리 (12-03)** [[5]](#ref-5) [[6]](#ref-6)
  - Koog에는 새 기능을 추가하지 않습니다.
  - Koog v1은 Apache 2.0을 유지합니다. 안정 모듈은 2026년 5월부터 1년간 호환성을 깨지 않습니다.
  - 마이그레이션용 에이전트 스킬은 2027년 1분기에 제공합니다.
- **[사실] LangGraph 1.2.25·langgraph-cli 0.4.45 (12-01)** [[7]](#ref-7). 1.3.0 릴리스 PR은 12-02에 열렸지만 아직 릴리스되지 않았습니다 **[미확인]**.
- **CrewAI·Devin:** 12-03 브리핑 이후 공식 릴리스나 발표는 확인하지 못했습니다.
- **[추론]** JVM 진영의 에이전트 프레임워크가 Spring 쪽으로 모이고 있습니다. Kotlin 사용자에게는 Koog와 Spring AI Agent 중 무엇을 고를지가 2027년 상반기 과제가 될 것으로 보입니다.

## 3. Kubernetes (v1.36/1.37 기능·가이드)

- **kubernetes.io 블로그:** 12-01 PSI 글(12-03 브리핑에서 다룸) 이후 새 글은 없습니다.
- **[사실] v1.38 릴리스 예정일은 2026-12-16입니다** [[10]](#ref-10). 11-23 Sneak Peek 글 기준이며, 다음 주부터 릴리스 후보 동향을 지켜볼 시점입니다.
- **[벤더 주장] GKE 셀프서비스 확장 (12-03).** 5,000노드까지 5분 이내로 확장한다고 밝혔습니다. 중립적인 재현은 없습니다 [[11]](#ref-11).
- **[사실] 카카오클라우드 정기 점검** [[12]](#ref-12) [[13]](#ref-13)
  - Kubernetes Engine(kr-central-2): 12-03 22:00 ~ 12-04 02:00
  - BCS·BNS: 12-10 예정

## 4. 보안 (익스플로잇·제로데이·패치·아이덴티티)

- **[사실] CISA KEV, CVE-2026-87887 추가 (12-03)** [[8]](#ref-8) [[9]](#ref-9)
  - **대상:** cPanel & WHM / Plesk용 Acronis Backup 플러그인입니다.
  - **유형:** 부적절한 권한 검사(CWE-863)입니다.
  - **기한·악용:** 연방기관 조치 기한은 12-17입니다. 랜섬웨어 악용 여부는 "Unknown"입니다.
  - **조치:** 수정 빌드와 조치 방법은 Acronis 권고문 SEC-12645를 기준으로 확인하십시오. 제3자 블로그에 나온 빌드 번호는 원문과 대조하지 못해 싣지 않습니다.
- **[사실] Anthropic 허니토큰 연구**는 9번 AI Safety 섹션에서 자세히 다룹니다. 보안 관점에서는 에이전트가 갈 수 있는 경로에 미끼 자격 증명을 두고, 에이전트가 이를 건드리면 추론 단계에서 차단하는 방식입니다 [[1]](#ref-1).
- **[미확인] AWS 공급망 스캐닝(키노트 언급).** 12-03 Technical Innovations 키노트에서 AWS CISO가 사내 패키지 사전 검사 서비스를 소개했습니다. 하지만 AWS 공식 문서나 블로그는 확인하지 못했습니다. 그래서 수치는 싣지 않습니다.

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

- **AWS — re:Invent 공식 브리핑(About Amazon, 12-03 갱신)** [[14]](#ref-14). 12-03 브리핑에서 다루지 않은 항목만 날짜와 함께 적습니다.
  - **[사실] Amazon Ergo (12-01):** 소프트웨어 엔지니어링과 에이전트 작업용 오픈 웨이트 모델입니다. Bedrock과 Kiro에서 쓸 수 있습니다. **[벤더 주장]** Bedrock에서 초당 400 출력 토큰 이상이며, 중립 재현은 없습니다.
  - **[사실] AWS Greenlight 프리뷰 (12-01):** 자연어로 정한 규칙을 자동 추론(automated reasoning)으로 결정론적 규칙으로 바꿉니다. 에이전트가 그 규칙 안에서만 움직이도록 강제합니다 [[15]](#ref-15).
  - **[사실] Bedrock Gateway·스마트 라우팅 (게이트 프리뷰, 12-01):** 사용자·그룹·IAM 역할별로 달러 지출 한도를 걸 수 있습니다. 같은 모델 패밀리 안에서는 요청 난이도에 맞는 모델로 라우팅합니다.
  - **[사실] Trainium3SR·Graviton5 인스턴스 6종·Nitro v7 (12-01).** Trainium4는 2027년에 나올 예정입니다.
  - **[미확인] Technical Innovations 키노트(12-03, Matt Wood).** Trainium4 사양, 데이터센터 네트워크 설계, EBS 신규 볼륨 유형이 언급됐습니다. 하지만 공식 서면 발표는 확인하지 못해 수치를 싣지 않습니다.
- **GCP (모두 12-02)**
  - **[사실] Bigtable·Firestore 대화형 분석(프리뷰).** 자연어로 운영 데이터베이스를 질의합니다 [[16]](#ref-16).
  - **[사실] NATO Restricted(D32) 인증.** 클라우드와 AI 서비스 전반이 대상입니다 [[17]](#ref-17).
  - **[사실] Confidential Agents / 에이전트 기반 컴플라이언스 브리지.** TEE와 증명(attestation)된 MCP 서버를 결합한 구조입니다. 오픈소스로 공개했습니다 [[18]](#ref-18).
  - **[벤더 주장] 자기 치유 글로벌 네트워크.** Protective ReRoute로 장애 영향을 "최대 84%" 줄인다고 밝혔습니다 [[19]](#ref-19).
  - **[벤더 주장] Ironwood MoE 학습 벤치마크.** 측정 모델은 DeepSeek-V3이며, 중립 재현은 없습니다 [[20]](#ref-20).

    | 칩 수 | 칩당 처리량(tok/s) | EMFU |
    | --- | --- | --- |
    | 2,048 | 4,997 | 57% |
    | 4,096 | 4,790 | 55% |
    | 8,192 | 3,689 | 45% |
- **Azure·Naver Cloud:** 12-02~12-03에 새로 확인한 공식 발표가 없습니다.

## 6. 언어 (Python·Rust·React·Vue·Java·Kotlin·JS·TS)

- **[사실] Kotlin 2.5.0 (12-02)** [[21]](#ref-21)
  - Kotlin/Wasm이 Stable이 됐습니다.
  - Java 28을 지원합니다.
  - Swift export가 Beta로 올라갔습니다.
  - JS 타깃에 es2020이 추가됐습니다.
- **[사실] Next.js 16.5.0 (12-02).** Turbopack 개선이 들어갔고, Go 라우트 핸들러를 실험적으로 지원합니다 [[22]](#ref-22). 12-15에 보안 릴리스가 나온다는 이야기가 있지만, 공식 공지를 확인하지 못했습니다 **[미확인]**.
- **[사실] Vercel AI SDK 7.1 (12-03).** `experimental_decide`로 타입이 지정된 결정을 반환합니다. 내구 실행(durable run) 하나를 OTel 트레이스 하나로 묶습니다 [[28]](#ref-28).
- **[사실] VS Code 1.149 (12-02)** [[29]](#ref-29).
- **Java:** Spring AI Agent는 2번 섹션에서 다뤘습니다.
- **Python·Rust·React·Vue:** 12-02~12-03에 주목할 공식 릴리스를 확인하지 못했습니다.

## 7. 인프라·리눅스

- **[사실] 당근, Istio xDS 전파 지연 개선**(14번 섹션 참고). Karpenter가 노드를 비울 때와 배포할 때 생기는 파드 종료 시점에, 엔드포인트 갱신이 늦게 전달되는 문제를 다룹니다. 서비스 메시를 운영하는 조직이라면 읽어 볼 만한 사례입니다 [[27]](#ref-27).
- **[미확인] AWS 신규 데이터센터 네트워크 설계.** 키노트에서만 언급됐고, 공식 문서는 확인하지 못했습니다.
- 그 밖에 리눅스 커널·배포판 관련으로 새로 확인한 공식 발표는 없습니다.

## 8. 특별 섹션 — Jev API와 결정 모델

- **Jev API:** 새 공식 발표는 확인하지 못했습니다.
- 결정 모델 쪽에서는 **"결정을 타입이 있는 출력으로 다룬다"**는 흐름이 세 곳에서 보였습니다.
  - **[사실] Vercel AI SDK 7.1 `experimental_decide` (12-03).** 모델이 고를 수 있는 선택지를 타입으로 묶어, 결정 결과를 구조화해 받습니다 [[28]](#ref-28).
  - **[사실] Vercel MCP `generate_ai_gateway_decision` (12-02).** MCP 도구에서 AI Gateway 모델을 호출해 결정을 생성합니다 [[30]](#ref-30).
  - **[사실] Spring AI Agent의 노드 구성 (12-03).** 그래프 안에 가드레일과 인터럽트 노드를 두어, 사람이 결정에 개입하는 지점을 명시적으로 표현합니다 [[4]](#ref-4).
- **[추론]** 결정 모델의 구현 단위가 "프롬프트"에서 "타입이 있는 결정 + 사람 개입 지점 + 트레이스"로 옮겨 가고 있습니다.
- **[미확인]** 12-03 브리핑의 미확인 항목인 AWS Korea Decision Model 글의 원문은 여전히 확인하지 못했습니다.

## 9. AI Safety & Alignment

- **[사실] Anthropic Frontier Red Team, "Containing AI agents with honeytokens" (12-03)** [[1]](#ref-1)
  - **아이디어:** 에이전트가 찾을 법한 위치에 허니토큰(미끼 자격 증명 등)을 둡니다. 에이전트가 이를 건드리면 추론 훅이 거절 문자열로 처리해 행동을 멈춥니다.
  - **공개 범위:** 추론 훅은 공개 사양입니다. Claude Enterprise에서 쓸 수 있고, Rust 구현체는 오픈소스로 공개했습니다.
  - **평가:** 내부 평가 도구 Siren으로 측정했습니다.
    - 규모는 1,700개 이상의 시나리오, 200개 이상의 DevOps 과제, 26개 샌드박스 환경입니다.
    - Firecracker 외곽 샌드박스 안에서 돌렸습니다.
  - **결과:** 탈출의 약 93%를 막았고, 오탐은 없었습니다.
  - **놓친 경우:**
    - 약 2%는 설정 문제였습니다. 토큰을 두지 않은 경우가 20건, 목표·트리거가 없는 경우가 11건입니다.
    - 약 4%는 근본적 한계였습니다. 에이전트가 탐색 자체를 하지 않은 경우가 33건, 탐색했지만 토큰을 건드리지 않은 경우가 21건입니다.
  - **[추론]** 허니토큰은 탐지 계층이지 격리를 대신하지 않습니다. 저자들도 외곽 샌드박스를 전제로 평가했습니다.
- **[사실] AWS Greenlight**(5번 섹션)는 에이전트 행동 범위를 자동 추론으로 강제하는 가드레일입니다. 안전 장치를 형식 검증 쪽에서 접근한 사례입니다 [[15]](#ref-15).

## 10. MCP 생태계

- **[사실] Vercel MCP가 AI Gateway 모델을 직접 실행 (12-02)** [[30]](#ref-30).
- **[사실] Google Confidential Agents의 증명(attestation)된 MCP 서버 (12-02).** TEE 안에서 도는 MCP 서버를 증명으로 검증한 뒤에만 연결합니다 [[18]](#ref-18).
- **[사실] Google Bigtable·Firestore 대화형 분석의 MCP 연동 (12-02)** [[16]](#ref-16).
- **[사실] MCP 공식 블로그·로드맵.** 11-24 이후 새 글은 없습니다. 다음 사양은 2027-03-30을 목표로 합니다 [[31]](#ref-31).
- **[추론]** "어떤 MCP 서버를 믿을 수 있는가"의 답으로 증명 기반 연결이 등장했습니다. 공급망 보안에서 서명 검증이 그랬던 것처럼, MCP 레지스트리 신뢰 모델의 다음 단계가 될 가능성이 있습니다.

## 11. MLOps·피처 스토어

- **[사실] Databricks Efficient Column Updates 베타 (12-03).** 컬럼을 추가하고 값을 채울 때 새 값만 사이드카 파일에 씁니다. 기존 데이터 파일은 다시 쓰지 않습니다 [[32]](#ref-32).
  - **대상:** Unity Catalog 관리형 Delta 테이블이며, DBR 19 이상이 필요합니다. Iceberg 지원은 예정입니다.
  - **[벤더 주장]** 50GB·1,000컬럼 테이블에서 15분 걸리던 작업이 88초로 줄었다고 밝혔습니다. 중립 재현은 없습니다.
  - **[추론]** 에이전트가 피처를 자동으로 제안하고 실험하는 상황을 직접 겨냥한 기능입니다. 피처 백필 비용이 실험 횟수의 병목이라는 진단입니다.
- **Feast·MLflow·Kubeflow:** 12-02~12-03에 새 릴리스가 없습니다. 최근 릴리스는 Feast 0.68.0(11-10), MLflow 3.18.0(11-04), Kubeflow MCP v0.2(11-27)입니다.

## 12. 에이전트 관측성

- **[사실] Grafana agento11y (12-02).** 로컬 코딩 에이전트용 오픈소스 CLI로, 안전과 관측성을 함께 다룹니다 [[33]](#ref-33).
- **[사실] OpenRouter Agent Tracing (12-02)** [[34]](#ref-34). 예시로 든 실행 27회·호출 98건은 벤더가 직접 돌린 시연 데이터입니다.
- **[사실] Datadog DDOT (12-01).** Datadog의 OpenTelemetry 배포판 관련 발표입니다 [[35]](#ref-35).
- **[사실] opentelemetry-python-genai (12-02).** CrewAI 계측(#1162) 등 PR이 진행 중입니다. 아직 병합·릴리스 전입니다 [[36]](#ref-36).
- **[사실] Vercel AI SDK 7.1.** 내구 실행 하나를 OTel 트레이스 하나로 묶습니다(6번 섹션) [[28]](#ref-28).
- **[추론]** 계측의 단위가 "LLM 호출"에서 "에이전트 실행(run)"으로 커지고 있습니다. 로컬 코딩 에이전트까지 관측 대상에 들어왔습니다.

## 13. 그린 컴퓨팅

- **[사실] Amazon, 전력 탄소 집약도 65% 감축 목표.** 2019년 대비 2030년까지 줄이는 목표입니다. 원 발표는 11-17이므로 신규가 아닙니다 [[37]](#ref-37).
  - **방법론:** IEA Net Zero 경로에 맞춘 방법론 문서를 공개했고, 제3자 검증(assurance)을 받았다고 밝혔습니다 [[38]](#ref-38).
  - **12-03 키노트:** 이 목표가 다시 언급됐습니다.
- **[미확인]** 키노트에서 데이터센터 네트워크 전력 절감 수치와 물 환원 프로젝트도 언급됐습니다. 하지만 공식 서면 자료를 확인하지 못해 수치는 싣지 않습니다.

## 14. 한국 기업 기술블로그

| 기업 | 글 제목 | 발행일 | 핵심 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 당근 | 배포 중 503에서 시작한 Istio xDS 전파 지연 개선기 (Hun, SRE) | 2026-12-03 | 배포와 Karpenter 노드 축출 때 503이 생겼고, istiod 푸시 큐 적체로 엔드포인트 갱신이 늦어진 것이 원인이었습니다. ① 자체 사이드카 컨트롤러가 Go `map` 순회 순서 때문에 같은 호스트 목록을 5분마다 순서만 바꿔 저장했고, 그때마다 full push가 일어났습니다. ② Prometheus 스크랩 전용 headless Service는 `networking.istio.io/exportTo: "~"`로 메시에 공개하지 않게 했습니다. **[회사 주장]** 프록시별 설정 전송 시간이 평균 1,051ms에서 10ms로, 1초를 넘긴 비율이 40.4%에서 0.065%로 줄었습니다. istiod 12개의 CPU 합은 82코어에서 5.4코어로 줄었습니다(적용 전후 2.5시간 비교). | [원문(한국어)](https://medium.com/daangn/%EB%B0%B0%ED%8F%AC-%EC%A4%91-503%EC%97%90%EC%84%9C-%EC%8B%9C%EC%9E%91%ED%95%9C-istio-xds-%EC%A0%84%ED%8C%8C-%EC%A7%80%EC%97%B0-%EA%B0%9C%EC%84%A0%EA%B8%B0-b134d4a80b01) · [영문](https://medium.com/daangn/from-deployment-time-503s-to-faster-istio-xds-updates-6270d4afe060) |

- **네이버 D2:** JuiceFS P2P 워밍업 글이 12-02~12-03에 나왔다는 제3자 집계 사이트의 표기가 있습니다. 그러나 d2.naver.com 원문 URL과 발행일을 확인하지 못해 **[미확인]**으로 두고 내용은 싣지 않습니다.
- **우아한형제들:** 최신 글은 여전히 12-01 글(12-02 브리핑에서 다룸)입니다.
- **카카오, LINE, 쿠팡, 토스, 두나무:** 12-02~12-03에 새 기술 글을 확인하지 못했습니다.

## 15. Java/Spring 프리랜서 공고 (수집일 2026-12-04)

12-03 브리핑의 4건(159847·159768·159666·159535)은 제외했습니다. 아래 공고는 지난 하루 안에 새로 등록된 것이 아닙니다. 현재 모집 중으로 표기된 공고이며, 등록일을 함께 적습니다.

| 플랫폼 | 공고 제목 | 기술스택 | 계약/근무 형태 | 금액 | 등록일·모집 상태 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | Spring Boot 기반 스마트 TV 동영상 앱 서버 개발 | Java, Spring Boot, Redis (프론트 React) | 상주, 서울 강서구 마곡나루, 120일, 시니어 8~10년 차 | 협의 | 11-26 등록, 마감 12-09 | [위시켓](https://project.wishket.com/project/159871/) |
| 위시켓 | .NET → Java Spring Boot 마이그레이션 | Spring Boot, PostgreSQL, .NET (MS-SQL→PostgreSQL) | 상주, 서울 송파구, 90일, 2027-01-04 시작, 시니어 8~10년 차 | 6,000,000원/월 | 11-25 등록, 마감 12-09 | [위시켓](https://project.wishket.com/project/159855/) |
| 위시켓 | Java/Spring Boot 카드사 대내외 인터페이스(FEP·EAI) 리뉴얼 | Java, Spring Boot, FEP·EAI | 상주, 서울 영등포구, 360일, 11년 차 이상 (모집 직무는 QA 엔지니어 테크리드로 표기) | 8,000,000원/월 | 11-24 등록, 마감 12-08 | [위시켓](https://project.wishket.com/project/159811/) |
| 위시켓 | 대기업 문서관리 플랫폼 Spring Boot 운영·유지보수(SM) | Java, Spring Boot, AWS, PostgreSQL | 상주, 서울 강남구, 180일, 12-28 시작, 주니어 1~3년 차 | 3,500,000원/월 | 11-25 등록, 마감 12-09 | [위시켓](https://project.wishket.com/project/159859/) |
| 위시켓 | Java/Spring Boot 금융사 모바일 앱 차세대 백엔드 | Java, Spring Boot | 상주, 서울 영등포구, 30일, 미드 2~5년 차 | 5,000,000원/월 | 11-11 등록, 마감 12-11 | [위시켓](https://project.wishket.com/project/159586/) |

- **확인 범위:** 로그인 없이 볼 수 있는 공개 공고 페이지만 확인했습니다.
- **모집 상태:** 마감일을 기준으로 판단했습니다. 실제 충원 여부는 **모집 상태 미확인**입니다.
- **159811:** 제목은 Java/Spring 개발이지만 모집 직무는 QA 테크리드로 표기돼 있습니다. 지원 전에 직무를 확인하십시오.
- **이랜서·프리모아:** 제3자 집계 페이지에는 공고가 보였습니다. 하지만 원문 공고 페이지를 직접 검증하지 못해 싣지 않습니다.

---

## 사실 · 추론 · 미확인 정리

- **사실**
  - Anthropic 허니토큰 연구와 중간선거 회고
  - Spring AI Agent 0.8.0과 JetBrains의 Koog 방침
  - LangGraph 1.2.25
  - CISA KEV의 CVE-2026-87887
  - Kotlin 2.5.0, Next.js 16.5.0, AI SDK 7.1
  - GCP 12-02 발표들
  - About Amazon 브리핑 항목
  - Databricks Efficient Column Updates
  - 당근 Istio 글
  - 위시켓 공고 5건
- **벤더/회사 주장(중립 재현 부재)**
  - 허니토큰 93%(자체 평가 도구 Siren 기준)
  - GKE 5,000노드 5분
  - Protective ReRoute 84%
  - Ironwood 칩당 처리량·EMFU
  - Ergo 400 tok/s
  - Databricks 88초
  - 당근 1,051ms→10ms
- **프리프린트·보도 기반:** Echo/UCSF ECoG 디코딩(bioRxiv), 화산병원 중국어 BCI(언론 보도)
- **추론:** JVM 에이전트 프레임워크의 수렴, 타입이 있는 결정 출력, 증명 기반 MCP 신뢰, 실행(run) 단위 관측
- **미확인**
  - Anthropic 인도 연구소 공식 원문
  - AWS 12-03 키노트의 공식 서면 자료(Trainium4 사양·네트워크·공급망 스캐닝·물 환원 수치)
  - LangGraph 1.3.0
  - Next.js 12-15 보안 릴리스
  - 네이버 D2 JuiceFS 원문
  - AWS Korea Decision Model 원문
  - 공고의 실제 충원 여부

## References

1. <a id="ref-1"></a>Anthropic Frontier Red Team, "Containing AI agents with honeytokens" (2026-12-03) — https://www.anthropic.com/research/honeytokens
2. <a id="ref-2"></a>Anthropic, "Looking back on the 2026 midterms" (2026-12-03) — https://www.anthropic.com/research/2026-midterms
3. <a id="ref-3"></a>Anthropic, Claude black hole physics (2026-11-17) — https://www.anthropic.com/research/claude-black-hole-physics
4. <a id="ref-4"></a>Spring Blog (Sébastien Deleuze), "Spring AI Agent announcement" (2026-12-03) — https://spring.io/blog/2026/12/03/spring-ai-agent-announcement/
5. <a id="ref-5"></a>JetBrains Kotlin Blog, "Spring AI Agent for Java and Kotlin: the next step in the JetBrains–Spring partnership" (2026-12-03) — https://blog.jetbrains.com/kotlin/2026/12/spring-ai-agent-for-java-and-kotlin-the-next-step-in-the-jetbrains-spring-partnership/
6. <a id="ref-6"></a>JetBrains Kotlin Blog, "What Spring AI Agent means for Koog users" (2026-12-03) — https://blog.jetbrains.com/kotlin/2026/12/what-spring-ai-agent-means-for-koog-users/
7. <a id="ref-7"></a>langchain-ai/langgraph, Releases — https://github.com/langchain-ai/langgraph/releases
8. <a id="ref-8"></a>CISA, Known Exploited Vulnerabilities Catalog — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
9. <a id="ref-9"></a>Acronis Security Advisory SEC-12645 — https://security-advisory.acronis.com/advisories/SEC-12645
10. <a id="ref-10"></a>Kubernetes Blog, "Kubernetes v1.38 Sneak Peek" (2026-11-23) — https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/
11. <a id="ref-11"></a>Google Cloud Blog, "Fast self-service GKE scaling to 5,000 nodes" (2026-12-03) — https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes
12. <a id="ref-12"></a>카카오클라우드 공지 2147 (Kubernetes Engine 점검) — https://www.kakaocloud.com/more/notices/2147
13. <a id="ref-13"></a>카카오클라우드 공지 2173 (BCS·BNS 점검) — https://www.kakaocloud.com/more/notices/2173
14. <a id="ref-14"></a>About Amazon, "AWS re:Invent 2026: AI innovations, AWS news and launches" (2026-12-03 갱신) — https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates
15. <a id="ref-15"></a>AWS News Blog (Matt Wood), "AWS builds for more ambitious agents" (2026-12-01) — https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
16. <a id="ref-16"></a>Google Cloud Blog, "Conversational analytics for Bigtable & Firestore" (2026-12-02) — https://cloud.google.com/blog/products/databases/conversational-analytics-for-bigtable--firestore-on-google-cloud
17. <a id="ref-17"></a>Google Cloud Blog, "Google achieves approval for NATO Restricted workloads" (2026-12-02) — https://cloud.google.com/blog/topics/public-sector/google-achieves-approval-for-nato-restricted-workloads-across-cloud-and-ai-services
18. <a id="ref-18"></a>Google Cloud Blog, "How confidential agents can help you achieve continuous compliance" (2026-12-02) — https://cloud.google.com/blog/products/identity-security/how-confidential-agents-can-help-you-achieve-continuous-compliance
19. <a id="ref-19"></a>Google Cloud Blog, "Inside Google's self-healing global network for the AI era" (2026-12-02) — https://cloud.google.com/blog/products/networking/inside-googles-self-healing-global-network-for-the-ai-era
20. <a id="ref-20"></a>Google Developers Blog, "Benchmarking MoE training on Ironwood, Part 2" (2026-12-02) — https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/
21. <a id="ref-21"></a>JetBrains Kotlin Blog, "Kotlin 2.5.0 Released" (2026-12-02) — https://blog.jetbrains.com/kotlin/2026/12/kotlin-2-5-0-released/ · https://github.com/JetBrains/kotlin/releases/tag/v2.5.0
22. <a id="ref-22"></a>vercel/next.js, Release v16.5.0 (2026-12-02) — https://github.com/vercel/next.js/releases/tag/v16.5.0
23. <a id="ref-23"></a>China Daily, "Mandarin BCI holds promise for speech restoration" (2026-12-01) — https://www.chinadaily.com.cn/a/202612/01/WS6b0e1c72e4b03ebf8519f888.html
24. <a id="ref-24"></a>新华网/科技日报, "国内首例汉语双靶点脑机接口临床试验成功" (2026-12-03) — https://www.news.cn/tech/20261203/547e4ada90314b209fc70a4b4561fa70/c.html
25. <a id="ref-25"></a>Morozova, Li, Kumar, Moses, Chang, "Advancing neuroprosthetic speech decoding from electrocorticographic recordings", bioRxiv preprint (2026-12-02) — https://doi.org/10.64898/2026.11.30.770354
26. <a id="ref-26"></a>Utzschmid et al. (TUM), "Long-term stability of cellular-resolution brain-computer interface recordings after stroke", Journal of Neural Engineering 23(6) (2026-12) — https://doi.org/10.1088/1741-2552/aec32c
27. <a id="ref-27"></a>당근 기술블로그 (Hun), "배포 중 503에서 시작한 Istio xDS 전파 지연 개선기" (2026-12-03) — https://medium.com/daangn/%EB%B0%B0%ED%8F%AC-%EC%A4%91-503%EC%97%90%EC%84%9C-%EC%8B%9C%EC%9E%91%ED%95%9C-istio-xds-%EC%A0%84%ED%8C%8C-%EC%A7%80%EC%97%B0-%EA%B0%9C%EC%84%A0%EA%B8%B0-b134d4a80b01 · 영문판 https://medium.com/daangn/from-deployment-time-503s-to-faster-istio-xds-updates-6270d4afe060
28. <a id="ref-28"></a>Vercel Blog, "AI SDK 7.1" (2026-12-03) — https://vercel.com/blog/ai-sdk-7-1
29. <a id="ref-29"></a>Visual Studio Code, Release notes v1.149 (2026-12-02) — https://code.visualstudio.com/updates/v1_149
30. <a id="ref-30"></a>Vercel Changelog, "Vercel MCP can now run AI Gateway models" (2026-12-02) — https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models
31. <a id="ref-31"></a>Model Context Protocol, Roadmap — https://modelcontextprotocol.io/development/roadmap
32. <a id="ref-32"></a>Databricks Blog, "Efficient column updates: add and update columns 10x faster" (2026-12-03) — https://www.databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster
33. <a id="ref-33"></a>Grafana Labs Blog, "agento11y: open source safety and observability for local coding agents" (2026-12-02) — https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/
34. <a id="ref-34"></a>OpenRouter Blog, "Agent Tracing" (2026-12-02) — https://openrouter.ai/blog/tutorials/agent-tracing/
35. <a id="ref-35"></a>Datadog Blog, "Datadog OpenTelemetry" (2026-12-01) — https://www.datadoghq.com/blog/datadog-opentelemetry/
36. <a id="ref-36"></a>open-telemetry/opentelemetry-python-genai, Pull requests — https://github.com/open-telemetry/opentelemetry-python-genai/pulls
37. <a id="ref-37"></a>About Amazon (Kara Hurst), "Amazon sets goal to cut electricity carbon intensity 65% by 2030" (2026-11-17) — https://www.aboutamazon.com/news/sustainability/amazon-carbon-intensity-goal-electricity-emissions
38. <a id="ref-38"></a>Amazon, "Science-Aligned Electricity Intensity Target: Methodology" (2026-11) — https://sustainability.aboutamazon.com/Science-Aligned-Electricity-Intensity-Target-Methodology.pdf
39. <a id="ref-39"></a>위시켓 공고 159871 · 159855 · 159811 · 159859 · 159586 — https://project.wishket.com/project/159871/ · https://project.wishket.com/project/159855/ · https://project.wishket.com/project/159811/ · https://project.wishket.com/project/159859/ · https://project.wishket.com/project/159586/
