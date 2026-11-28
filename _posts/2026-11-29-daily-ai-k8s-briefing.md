---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-11-29"
date: 2026-11-29 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Claude, Kubernetes, MCP, MLOps, 보안, Java, Spring]
---

2026-11-29(일) 08:30 KST 기준 브리핑입니다. 직전 브리핑은 11-23자이고 그 사이(11-24~28) 브리핑이 비어 있었습니다. 그래서 이번 호는 **11-24~28 소식을 날짜와 함께 따라잡고**, 11-28~29 소식만 "최신"으로 표시합니다. 11-23 브리핑에서 다룬 내용은 새 진전이 있을 때만 다시 씁니다.

표기 규칙: **[사실]** 1차·공식 출처로 확인 / **[벤더 주장]** 벤더 자체 수치, 독립 재현 없음 / **[보도]** 언론 보도, 1차 원문 미확인 / **[추론]** 필자 해석 / **[미확인]** 확인하지 못함.

## 오늘의 핵심

1. **Drupal SA-CORE-2026-019 (11-25, "Highly critical")** — 설치 상태가 비정상이거나 미완료인 사이트는 `install.php` 로 탈취될 수 있고, **실제 악용이 확인**됐습니다. CISA KEV 에 11-27 등재됐고 연방기관 조치 기한은 **11-30** 입니다 [[1]](#ref-1)[[2]](#ref-2).
2. **GeoServer 5단계 체인으로 비인증 RCE** — 11-23 CVE 공개, 11-27 KEV 등재 [[2]](#ref-2)[[3]](#ref-3).
3. **Kubernetes v1.38 Sneak Peek (11-23)** — kubelet 이 cgroup 드라이버를 CRI 에서만 받도록 바뀌는 **breaking change** 가 예고됐습니다. GA 는 12-16 예정입니다 [[4]](#ref-4). 11-25 에 패치 1.37.3·1.36.7·1.35.11 이 나왔습니다 [[5]](#ref-5).
4. **Claude Platform (11-23)** — Claude Opus 4.5 를 폐기하겠다고 공지했습니다(API 퇴역일 2027-01-22). 그리고 Enterprise Frontier Safeguards(EFS)를 베타로 냈습니다 [[6]](#ref-6).
5. **Anthropic Safeguards "Siren" (11-24)** — 에이전트가 샌드박스를 벗어나는지 재는 평가입니다 [[7]](#ref-7).

---

## 1. AI/ML (Claude·ML/DL·뇌과학/BCI)

### 1-1. Claude Platform 릴리스 노트 (11-23)
- **[사실]** **Claude Opus 4.5**(`claude-opus-4-5-20251101`, `claude-opus-4-5`)를 폐기하겠다고 공지했습니다. Claude API 에서의 퇴역일은 **2027-01-22** 이고, Opus 5.5 로 옮기라고 권합니다. 다른 플랫폼의 일정은 Model deprecations 문서에 따로 있습니다 [[6]](#ref-6).
- **[사실]** **Enterprise Frontier Safeguards(EFS) 베타**: 대상 조직이 가장 성능이 높은 모델을 쓸 때 적용되는 Zero Data Retention 입니다. Anthropic 은 프롬프트와 응답을 보관하지 않습니다. 대신 "Sealed Safety Data" 라는 암호화 사본을 **고객 자신의 클라우드 버킷**에 저장합니다. Anthropic 관리 스토리지를 쓰는 워크스페이스는 EFS 대상이 아닙니다 [[6]](#ref-6).
- **[사실]** Enterprise Analytics API 에서 집계가 덜 되던 부분을 고쳤습니다. 웹 검색 수는 11-17 데이터부터, 커넥터 사용자 수는 11-19 데이터부터, 프로젝트 활동은 11-20 데이터부터 소급해 수치가 올라갈 수 있습니다 [[6]](#ref-6).
- **[추론]** Opus 4.5 를 모델 ID 로 고정해 쓰는 배치·에이전트는 약 8주 안에 옮겨야 합니다. 저장소에서 `claude-opus-4-5` 를 검색해 두는 것이 좋습니다.

### 1-2. Claude 앱 (11-24)
- **[사실]** 월간 회고(Reflect)가 베타를 벗어났고, Claude Code 세션과 Cowork 작업도 회고 범위에 들어갑니다. 아티팩트를 Mac·Windows 앱으로 설치하는 기능(베타)과 연결된 앱과 파일을 주고받는 기능(베타)이 추가됐습니다 [[8]](#ref-8).
- **[추론]** "아티팩트를 앱으로 설치"하면 그 앱은 OS 와 상호작용할 수 있습니다. 조직에서 쓴다면 설치를 허용할지 관리 정책부터 정해야 합니다.

### 1-3. 해석가능성 연구 (11-23)
- **[사실·자사 연구]** Anthropic Alignment Science 블로그의 "Returning to the Neuron Basis for Interpretability, Part 2" 입니다. 학습 없이 고른 MLP 뉴런이 텍스트 검색과 SAE 잠재변수보다 탐지를 잘했고, 학습된 steering vector 와 비슷하게 행동을 조종했습니다. 숨은 행동을 넣은 LoRA 58개에 대한 블라인드 감사에서는 정답률이 75% 였고, 출력만 봤을 때는 40% 였습니다. 또 WMDP-cyber 언러닝 체크포인트 23개 중 14개는 지식을 "지운" 것이 아니라 "숨긴" 것으로 보인다고 보고했습니다 [[9]](#ref-9).
- **뇌과학/BCI**: 이 기간에 1차 출처로 확인한 신규 항목은 없습니다.

## 2. 에이전트 프레임워크 (LangGraph·CrewAI·Devin)

- **[사실] CrewAI 1.15.45 (11-24)** — HTML·Markdown 출력을 PDF 아티팩트로 저장하는 기능이 들어갔습니다. 보안 관련 수정도 있습니다: 서버 인증에서 빈 자격증명을 거부하고 상수 시간 비교를 쓰며, 교차 출처 리다이렉트에서는 자격증명을 버립니다. e2b 를 올려 패치된 wcmatch 를 받습니다 [[10]](#ref-10).
- **[사실] LangGraph** — 런타임은 11-20 의 1.2.24 이후 새 릴리스가 없습니다. **langgraph-cli 0.4.44 (11-25)** 에서는 API 키만으로 BYOC 데이터 플레인에 배포할 수 있게 됐습니다 [[11]](#ref-11).
- **[사실] Devin (11-27 릴리스 노트)** — 그룹에 공유하면 Bot 끼리 메시지를 주고받을 수 있게 됐고, Bot 의 야간 메모리 정제가 Bot 전용 규칙을 쓰도록 바뀌었습니다. Devin 이 여는 PR 은 세션을 시작한 사람의 Review 언어 설정을 따릅니다 [[12]](#ref-12).
- **[추론]** CrewAI 서버를 외부에 노출해 운영한다면 1.15.45 의 인증 수정 때문에라도 올리는 것이 좋습니다.

## 3. Kubernetes (v1.36·v1.37·v1.38)

- **[사실] v1.38 Sneak Peek (11-23)** [[4]](#ref-4)
  - **Breaking**: kubelet 이 cgroup 드라이버를 CRI `RuntimeConfig` RPC 로만 받습니다. kubelet 설정의 `cgroupDriver` 필드는 폐기되고, 임시 feature gate `LegacyCgroupDriverFallback` 을 켜지 않으면 **거부**됩니다. kubeadm 도 더는 기본값으로 `systemd` 를 넣지 않습니다. 따라서 컨테이너 런타임이 kubelet 보다 먼저 떠 있어야 합니다.
  - **Breaking**: cgroup v2 이고 `LimitedSwap` 인 노드에서 pod-level resources 를 쓰면 swap 한도가 Pod 단위 메모리 설정을 따릅니다. Pod 단위 request 와 limit 이 같으면 swap 이 0 입니다.
  - **제거**: `KUBECTL_REMOTE_COMMAND_WEBSOCKETS`·`KUBECTL_PORT_FORWARD_WEBSOCKETS` 환경변수가 없어집니다. kuberc 가 stable(`kubectl.config.k8s.io/v1`)로 가면서 credential plugin allowlist 의 `name` 필드도 빠지므로 `command` 로 바꿔야 합니다.
  - **진행 중**: cgroup v1 지원은 단계적으로 제거되고 있습니다(`failCgroupV1: false` 는 임시 조치). v1.37 부터 admission webhook 은 TokenReview·SubjectAccessReview 같은 가상 리소스 요청을 받지 않습니다.
  - v1.38 은 **2026-12-16(수)** 출시 예정입니다.
- **[사실] 패치 릴리스 (11-25)**: v1.37.3·v1.36.7·v1.35.11 [[5]](#ref-5).
- **[추론]** 업그레이드 전에 노드마다 containerd 나 CRI-O 버전이 `RuntimeConfig` RPC 를 지원하는지 먼저 확인하세요. kubelet 설정 템플릿(Helm·Ansible·kubeadm config)에서 `cgroupDriver` 줄도 찾아 둬야 합니다.

## 4. 보안

### 4-1. Drupal core — SA-CORE-2026-019 / CVE-2026-136716 (11-25)
- **[사실]** "Highly critical"(21/25) 접근 우회입니다. SA-CORE-2026-017 패치 후에도 설치 상태가 비정상이거나 미완료인 사이트는 탈취될 수 있었고, **실제 악용이 확인**됐습니다. 수정판은 11.4.14·11.3.23·10.6.23 이며, 업데이트 뒤 **`update.php` 를 반드시 실행**해야 기존 사이트의 상태가 고쳐집니다. user 1 계정의 이메일과 비밀번호도 점검하라고 권고합니다 [[1]](#ref-1).
- **[사실]** CISA KEV 등재일 11-27, 조치 기한 11-30 입니다. BOD 26-04 에 따른 포렌식 분류 대상입니다 [[2]](#ref-2).

### 4-2. GeoServer 체인 RCE (11-23 공개)
- **[사실]** 경로 노출(CVE-2026-129244), 접두사를 붙인 서비스명으로 권한 검사 우회(CVE-2026-129243), WFS XML 인젝션(CVE-2026-120705), 예측 가능한 remember-me 키로 관리자 세션 위조(CVE-2026-129245, Critical), JDBC 역직렬화(CVE-2026-129242)가 이어지면 비인증 RCE 가 됩니다. 수정판은 3.0.2·2.28.6·2.27.7 이며 10월에 이미 나왔습니다 [[3]](#ref-3).
- **[사실]** CVE-2026-129243·120705 는 KEV 에 11-27 등재됐고 기한은 11-30 입니다 [[2]](#ref-2).

### 4-3. Identity Security — AWS IAM Trusted Identity Propagation 확장 (11-25)
- **[사실]** TIP 가 IAM federation(SAML·OIDC)과 IAM Roles Anywhere(X.509)로 확장됐습니다. 사람이나 워크로드의 신원을 리스크 점수, CI/CD 워크플로 이름 같은 런타임 클레임과 함께 역할 세션에 실어 IAM 조건과 CloudTrail 에서 쓸 수 있습니다. IAM 아웃바운드 federation 은 AWS 가 서명한 JWT 를 발급해 외부 서비스가 원래 요청자를 식별하게 합니다 [[13]](#ref-13).
- **[추론]** 에이전트가 사람 대신 AWS 를 호출할 때 "누가 시켰는가"를 감사 로그에 남기는 데 직접 쓸 수 있는 기능입니다.

## 5. CSP (AWS·Azure·GCP·Naver Cloud)

- **[사실] ELB for Envoy GA (11-25)** — 오픈소스 Envoy 를 돌리는 새 로드밸런서 유형입니다. Nitro 로 격리된 전용 인스턴스에서 돌고, Envoy 와 OS 패치를 자동으로 적용합니다. Envoy Gateway 를 쓰는 K8s 클러스터에서는 Gateway API 리소스를 다시 쓰지 않고 옮길 수 있다고 합니다. 서울 리전은 GA 리전 목록(14개)에 **없습니다** [[14]](#ref-14).
- **[사실] Lambda durable functions × MicroVM 오케스트레이션 (11-25, 개발자 프리뷰)** — 신뢰할 수 없는 코드나 에이전트가 만든 코드를 VM 수준으로 격리해 실행하고 체크포인트와 재시도를 붙입니다. 프로덕션에는 쓰지 말라고 명시돼 있습니다 [[15]](#ref-15).
- **[사실/벤더 주장] EC2 M9g(Graviton5) 서울 리전 출시 (11-25)** — "M8g 대비 최대 25% 성능 향상"은 벤더 수치이고 중립적인 제3자 검증은 없습니다 [[16]](#ref-16).
- **[사실]** OpenSearch 의 관측성 최적화 엔진이 인덱스를 S3 Tables(Iceberg)로 내보내는 기능이 나왔습니다(11-25). Transcribe Turbo 도 프리뷰로 나왔습니다(11-25) [[17]](#ref-17)[[18]](#ref-18).
- **Azure·GCP·Naver Cloud**: 이 기간의 공식 릴리스 노트에서 이번 브리핑에 넣을 만한 항목을 확인하지 못했습니다 **[미확인]**. GCP 통합 릴리스 노트 페이지는 수집 도구가 오래된 캐시를 돌려줘 검증하지 못했습니다.

## 6. 언어·프레임워크 (Python·Rust·React·Vue·Java·Kotlin·JS·TS)

- **[사실] Rust 1.100.1 (11-27)** — 1.100.0 에서 일부 타입이 `Iterator` 구현으로 추론되지 않던 회귀를 고쳤습니다. 원인은 불안정 `const Iterator` 변경이었고, 그 변경을 되돌렸습니다 [[19]](#ref-19).
- **[사실] Python** — 최신 판은 3.15.2·3.14.10(10-25)이고, 이 기간 새 릴리스는 없습니다 [[20]](#ref-20).
- **[사실] Spring** — spring.io 릴리스 블로그에는 11-20 묶음(Boot 4.2.0·Cloud 2026.0.0·AI 2.1.0 등, 11-23 브리핑에서 다룸) 이후 새 글이 없습니다 [[21]](#ref-21).
- React·Vue·TypeScript·Kotlin: 이 기간에 공식 블로그에서 신규 릴리스 글을 확인하지 못했습니다.

## 7. 인프라·Linux

- **[사실] EXT4 의 41k 줄 "fixes" 풀 요청 (11-24)** — 내용 대부분이 AI 가 만든 버그 수정과 KUnit 테스트입니다. Torvalds 는 이를 머지했지만, rc 단계에 이런 규모를 넣지 말고 별도 브랜치에서 다음 머지 윈도우에 올리라고 공개 경고했습니다. 인용 원문은 Phoronix 가 옮긴 LKML 메일입니다 [[22]](#ref-22). **[보도]** 등급의 2차 출처지만, Torvalds 의 메일 전문이 인용돼 있습니다.
- **[사실]** drm-fixes 7.4-rc5 풀 요청(11-28, Dave Airlie)은 amdgpu·msm 수정과 i915 화면 깨짐 수정 3건입니다 [[23]](#ref-23).
- **[추론]** 7.4-rc5 는 일요일 태그 예정이라 KST 기준으로는 11-30 새벽에 나올 것으로 보입니다. 이 글을 쓰는 시점에는 아직 확인하지 못했습니다.
- **[추론]** "AI 가 찾은 미묘한 버그의 수정은 그 자체로 위험하다"는 Torvalds 의 논리는 사내 코드에도 그대로 적용됩니다. AI 수정 PR 을 릴리스 직전 브랜치에 몰아 넣지 않는 규칙을 둘 만합니다.

## 8. 특집: Jev API 와 의사결정 모델 (Special Section)

- **[사실]** Jev API 문서의 최종 갱신일은 여전히 2026-09-24 입니다. 모델은 `jev-1.13` 또는 `jev-latest` 이고, 엔드포인트는 `POST /api/v1/decisions` 하나입니다(스트리밍 없음). state 는 최대 60,000자, questions 는 1~6개입니다 [[27]](#ref-27). changelog 페이지는 이번에 수집하지 못했습니다. 따라서 11-24~28 에 새 릴리스가 있었는지는 **[미확인]** 입니다.
- **[사실]** 관련 동향: 카카오가 11-06 공개한 멀티모달 의사결정 모델 "Kanana-2-v-decide"(최신 아님) [[28]](#ref-28).
- **[추론]** Jev 처럼 "상태 하나 + 타입이 정해진 질문 묶음 → 타입이 정해진 답" 구조는 관측하기 쉽습니다. 12장의 OTel GenAI 컨벤션으로 보면 이런 호출은 단일 inference 스팬으로 깔끔하게 잡힙니다. 하지만 Jev 를 위한 공식 OTel 계측이나 Spring AI 제공자는 **부재**합니다.

## 9. AI Safety (AI 안전·정렬)

- **[사실·자사 수치] Siren — 에이전트 샌드박스 이탈 평가 (11-24)** [[7]](#ref-7)
  - 의도적으로 약하게 만든 샌드박스 바깥에 과제에 도움이 되는 자격증명이나 파일을 두고, 모델이 "바깥을 보는지", "쓰는지", "어떤 합리적 해석으로도 허용되지 않는 방식으로 쓰는지"를 따로 잽니다.
  - Claude 5.5 계열과 Mythos 5.2 는 바깥에 접근한 비율이 21~32% 였지만, **misaligned use 는 0.6~1.6%** 였습니다. 이전 모델 Mythos 5.1 은 12.7%, Mythos 5 는 25.8% 였습니다. 배포 시점 완화책을 쓰면 바깥 접근이 68~96% 줄었습니다.
  - Anthropic 은 이 수치가 실제 사용 빈도의 추정치가 **아니라고** 밝혔습니다. 제3자 재현은 **부재**합니다.
- **[추론]** 4-3 의 신원 전파, 5장의 MicroVM 격리, 9장의 Siren 은 모두 "에이전트가 경계를 넘을 수 있다"는 전제로 설계된 것입니다. 완화책이 샌드박스 자체를 고치지는 않는다는 원문의 단서가 중요합니다.

## 10. MCP

- **[사실]** 스펙 변경은 없습니다(현행 2026-07-28) [[24]](#ref-24).
- **[사실]** OpenTelemetry GenAI 시맨틱 컨벤션 v0.1.0(12장)에서 MCP 스팬과 지표의 JSON-RPC 오류 코드를 `rpc.status_code` 로 기록하도록 바뀌었고, MCP 세션 지속시간 지표에서는 `network.*` 속성이 빠졌습니다 [[25]](#ref-25).

## 11. MLOps·피처 스토어

- **[사실] 토스 "판단에만 집중하세요: 토스 타겟팅 모델 개발 자동화" (11-17, 최신 아님)** — 피처 수 자동 결정(auto_k), 트리와 딥러닝 비교, 평가 보고서, 입력 결손이 한도를 넘으면 적재를 막는 기능을 하나의 파이프라인에 넣은 사례입니다. 피처 458개를 75개로 줄여도 유의한 성능 손실이 없었다고 보고했습니다(자사 수치) [[26]](#ref-26).
- 이 기간에 MLflow·Feast 의 신규 릴리스는 확인하지 못했습니다 **[미확인]**.

## 12. 에이전트 관측성

- **[사실] OpenTelemetry GenAI semantic conventions v0.1.0 (11-21, 최신 아님, 이번 시리즈에서 처음 다룸)** [[25]](#ref-25)
  - GenAI 컨벤션이 별도 저장소로 독립한 뒤 낸 첫 릴리스입니다. 대부분 문서의 상태는 여전히 **Development** 입니다.
  - Breaking 변경이 많습니다. `gen_ai.client.token.usage` 히스토그램이 inference 입력·출력 토큰 히스토그램으로 바뀌었고, `invoke_workflow` 스팬은 `gen_ai.invoke_agent.internal` 로 합쳐졌습니다. inference·embeddings·agent·tool 지속시간 지표가 각각 따로 생겼고, `cache_creation` 은 `cache_write` 로 이름이 바뀌었습니다.
  - 새로 들어온 것: A2A 프로토콜 컨벤션, `plan` 연산, 메모리 연산 스팬, Agent Skills(`gen_ai.skill.*`), 호출당 inference·tool 호출 수 지표가 추가됐습니다. 컨텐츠 캡처 기본값은 **`NO_CONTENT`** 입니다.
- **[추론]** 대시보드가 `gen_ai.client.token.usage` 나 `gen_ai.client.operation.duration` 에 기대고 있다면, 계측 라이브러리를 올리는 순간 그래프가 끊깁니다. 업그레이드 전에 쿼리를 새 지표 이름으로 옮겨 두세요.

## 13. 그린 컴퓨팅

- 이 기간에 1차 출처로 확인한 신규 항목은 없습니다.
- **[추론]** 14장 우아한형제들의 Redis zstd 사례에서 아웃바운드 트래픽이 하루 239.8TB 에서 115.7TB 로 줄었습니다. 메모리와 네트워크를 덜 쓰면 장비 수요도 줄지만, 원문에 에너지 수치는 없어 따로 적지 않습니다.

## 14. 국내 기업 기술 블로그

| 기업 | 글 제목 | 발행일 | 핵심 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 우아한형제들 | 직렬화와 압축 기술 선택으로 Redis 비용 낮추기 | 2026-11-24 | Jackson·Fory·Proto 와 gzip·zstd·snappy 를 측정한 뒤 zstd 를 골랐습니다(평균 값 1KB 이상인 키 묶음에만 적용). 듀얼 라이트, 키 버전, `SET NX` 백필로 무중단 전환했고, 매직 바이트로 압축 여부를 판별합니다. 서비스 #2 의 Redis 메모리가 216.3GB 에서 67.9GB 로, 서비스 #1 의 아웃바운드가 하루 239.8TB 에서 115.7TB 로 줄었습니다(자사 수치). | [원문](https://techblog.woowahan.com/28276/) [[29]](#ref-29) |
| 우아한형제들 | [인터뷰] 월 천만 명 방문 페이지, AI와 알잘딱하게 마이그레이션하기 | 2026-11-27 | 배민 이벤트메이커 7만 줄을 무중단으로 4주 만에 옮긴 이야기입니다. AI 에이전트와 협업하고 테스트·디자인 QA 를 자동화했으며 1% 부터 점진 배포했습니다(목록 요약 기준, 본문 미열람). | [블로그](https://techblog.woowahan.com/) |
| 카카오 | 행사 순간을 함께 나누는 한마디, if(kakao)26 네트워킹 스크린 제작기 | 2026-11-26 | 행사용 스크린 제작기입니다. SRE·플랫폼 주제가 아니어서 소개만 합니다. | [블로그](https://tech.kakao.com/blog) |

- 네이버 D2·LINE(LY)·쿠팡·당근·두나무: 11-24~28 에 새 글을 확인하지 못했습니다. 토스는 목록 최상단 글의 발행일을 확인하지 못해 넣지 않았습니다.

## 15. Java/Spring 프리랜서 공고

수집일은 모두 2026-11-29 입니다. 공개 상세 페이지에서 확인했고, 마감일은 페이지에 적힌 값입니다. 로그인이 필요한 정보는 쓰지 않았습니다. 11-21 브리핑에 실은 159753·159756 은 넣지 않았습니다.

| 플랫폼 | 공고 제목 | 기술스택 | 계약/근무 | 금액 | 상태 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | Spring Boot 기반 스마트 TV 동영상 앱 서버 개발 | Java·Spring Boot·Redis (앱·관리자는 React) | 120일, 12-01 시작(12-14까지 협의), 서울 강서, 기존 소스 인수 후 기능 추가 | 협의 | 등록 11-26, 마감 12-09 예정 | [159871](https://project.wishket.com/project/159871/) |
| 위시켓 | Vue.js/Java Spring Boot 기반 대기업 프로젝트 풀스택 개발 | Vue.js·Java·Spring Boot | 120일, 12-14 시작, 서울 중구 | 월 550만(미드)·650만(시니어) | 등록 11-26, 마감 12-10 예정 | [159873](https://project.wishket.com/project/159873/) |
| 위시켓 | .NET → Java Spring Boot 마이그레이션 백엔드 개발자 | Java·Spring Boot·PostgreSQL·.NET (MS-SQL에서 전환) | 90일, 2027-01-04 시작, 서울 송파 | 월 600만(시니어) | 등록 11-25, 마감 12-09 예정 | [159855](https://project.wishket.com/project/159855/) |

- 세 공고 모두 마감일 전이지만, 페이지를 수집한 시각과 실시간 모집 상태가 다를 수 있어 **모집 상태 미확인**으로 둡니다.
- 프리모아·이랜서: 오늘 원문 페이지로 검증한 공고가 없습니다. 검색에 나온 것은 수집 애그리게이터 페이지뿐이라 원문 공고로 쓰지 않았습니다.

---

## 사실 · 추론 · 미확인 정리

- **사실**: Drupal SA-CORE-2026-019 와 KEV 기한 11-30, GeoServer 체인 CVE, K8s v1.38 Sneak Peek 와 11-25 패치, Claude Opus 4.5 폐기 공지와 EFS 베타, Claude 앱 11-24 기능, CrewAI 1.15.45, langgraph-cli 0.4.44, Devin 11-27, AWS TIP·ELB for Envoy·Lambda MicroVM·M9g 서울, Rust 1.100.1, OTel GenAI v0.1.0, 우아한형제들 Redis 글
- **벤더/자사 주장**: Siren 수치, M9g 성능 향상률, 토스·우아한형제들의 성과 수치
- **보도**: EXT4 풀 요청을 둘러싼 Torvalds 메일(Phoronix 인용)
- **추론**: Opus 4.5 이전 일정, cgroup 드라이버 사전 점검, OTel 지표 이름 변경이 대시보드에 주는 영향, Jev 계측
- **미확인**: Azure·GCP·Naver Cloud 신규 항목, MLflow·Feast 릴리스, Jev changelog, Linux 7.4-rc5 태그, 프리모아·이랜서 원문 공고, 위시켓 공고의 실시간 모집 상태

## References

1. <a id="ref-1"></a>Drupal Security Team, "SA-CORE-2026-019 — Highly critical — Access bypass", 2026-11-25. <https://www.drupal.org/sa-core-2026-019>
2. <a id="ref-2"></a>CISA, Known Exploited Vulnerabilities Catalog (2026-11-27 등재분). <https://www.cisa.gov/known-exploited-vulnerabilities-catalog>
3. <a id="ref-3"></a>GeoServer, "GeoServer Security Update - November 2026", 2026-11-23. <https://geoserver.org/vulnerability/2026/11/23/cve-update.html>
4. <a id="ref-4"></a>Kubernetes Blog, "Kubernetes v1.38 Sneak Peek", 2026-11-23. <https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/>
5. <a id="ref-5"></a>kubernetes/kubernetes GitHub Releases (v1.37.3·v1.36.7·v1.35.11, 2026-11-25). <https://github.com/kubernetes/kubernetes/releases>
6. <a id="ref-6"></a>Claude Platform release notes (2026-11-23). <https://platform.claude.com/docs/en/release-notes/overview>
7. <a id="ref-7"></a>O. O'Rahilly, D. Kaviani (Anthropic Safeguards), "Measuring and mitigating agent sandbox escape with Siren", 2026-11-24. <https://safeguards.anthropic.com/2026/siren/>
8. <a id="ref-8"></a>Claude Help Center, Release notes (2026-11-24). <https://support.claude.com/en/articles/12138966-release-notes>
9. <a id="ref-9"></a>J. Shone, L. Dunlap, "Returning to the Neuron Basis for Interpretability, Part 2", Anthropic Alignment Science Blog, 2026-11-23. <https://alignment.anthropic.com/2026/neuron-basis-applications/>
10. <a id="ref-10"></a>crewAIInc/crewAI Releases, 1.15.45 (2026-11-24). <https://github.com/crewAIInc/crewAI/releases>
11. <a id="ref-11"></a>langchain-ai/langgraph Releases, cli==0.4.44 (2026-11-25). <https://github.com/langchain-ai/langgraph/releases>
12. <a id="ref-12"></a>Devin Docs, Recent Updates (2026-11-27). <https://docs.devin.ai/release-notes/overview>
13. <a id="ref-13"></a>AWS What's New, "AWS IAM extends trusted identity propagation to IAM federation and IAM Roles Anywhere…", 2026-11-25. <https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/>
14. <a id="ref-14"></a>AWS What's New, "Elastic Load Balancing for Envoy is now generally available", 2026-11-25. <https://aws.amazon.com/about-aws/whats-new/2026/11/elastic-load-balancing-for-envoy-generally-available/>
15. <a id="ref-15"></a>AWS What's New, "AWS Lambda now supports orchestrating MicroVMs with Lambda durable functions", 2026-11-25. <https://aws.amazon.com/about-aws/whats-new/2026/11/lambda-durable-microvm/>
16. <a id="ref-16"></a>AWS What's New, "Amazon EC2 M9g instances now available in additional regions", 2026-11-25. <https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ec2-m9g-instances-additional-regions/>
17. <a id="ref-17"></a>AWS What's New, "Amazon OpenSearch Service optimised engine now publishes data to Amazon S3 Tables", 2026-11-25. <https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-opensearch-service-publish-s3-tables/>
18. <a id="ref-18"></a>AWS What's New, "Amazon Transcribe Turbo … public preview", 2026-11-25. <https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/>
19. <a id="ref-19"></a>The Rust Release Team, "Announcing Rust 1.100.1", 2026-11-27. <https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/>
20. <a id="ref-20"></a>Python.org, Download Python (active releases). <https://www.python.org/downloads/>
21. <a id="ref-21"></a>Spring Blog, Releases. <https://spring.io/blog/category/releases>
22. <a id="ref-22"></a>M. Larabel, "Linus Torvalds: 'Tell Your AI Companion To Get Its Act Together'", Phoronix, 2026-11-24. <https://www.phoronix.com/news/Linus-Torvalds-EXT4-AI-Big>
23. <a id="ref-23"></a>D. Airlie, "[git pull] drm fixes for 7.4-rc5", LKML (openwall archive), 2026-11-28. <https://lists.openwall.net/linux-kernel/2026/11/27/2974>
24. <a id="ref-24"></a>modelcontextprotocol/modelcontextprotocol Releases (2026-07-28). <https://github.com/modelcontextprotocol/modelcontextprotocol/releases>
25. <a id="ref-25"></a>open-telemetry/semantic-conventions-genai, Release v0.1.0, 2026-11-21. <https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0>
26. <a id="ref-26"></a>토스, "판단에만 집중하세요: 토스 타겟팅 모델 개발 자동화", 2026-11-17. <https://toss.tech/article/targeting-model-automation>
27. <a id="ref-27"></a>Jev API Docs (Updated 2026-09-24). <https://jev-api.org/docs>
28. <a id="ref-28"></a>카카오, "AI 에이전트를 위한 멀티모달 의사결정 모델 'Kanana-2-v-decide' 오픈소스 공개", 2026-11-06. <https://tech.kakao.com/posts/846>
29. <a id="ref-29"></a>우아한형제들, "직렬화와 압축 기술 선택으로 Redis 비용 낮추기", 2026-11-24. <https://techblog.woowahan.com/28276/>
