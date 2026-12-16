---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-17"
date: 2026-12-17 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Google, Gemini, Meta, Perplexity, Anthropic, OpenAI, Kubernetes, GKE, CISA, KEV, Cisco, MCP, OpenTelemetry, Python, Go, Spring, Java]
---

2026-12-16(KST) 하루와 12-17 새벽 사이에 나온 1차 출처를 정리했습니다. **오늘의 큰 사건은 Kubernetes v1.38 공개(12-17 01:26 KST)와 CISA KEV 하루 22건 등재입니다.** v1.38은 AI 에이전트·추론 워크로드를 겨냥한 자원·스케줄링 기능(Pod 단위 자원, DRA, 워크로드 인지 스케줄링, 동적 Pod)이 대거 들어왔고, KEV에는 **CVSS 10.0인 Cisco ASA/FTD VPN 취약점**이 활성 악용 상태로 올라왔습니다. AI 쪽은 Google이 **첫 full-duplex 음성 모델과 사이버 방어 특화 모델**을, Meta가 **Muse Video 2·Image 2**를, Perplexity가 **첫 오픈웨이트 모델 Hydra 1 Flash**를 냈습니다. Anthropic은 OpenTelemetry GA·MCP 터널 GA·Rust SDK를 한꺼번에 공개했고, 미국에서는 **4개 주의 AI 안전성 소송과 연방 AI 규제 법안 3건**이 같은 날 나왔습니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **Kubernetes v1.38 "The Lotus of the Heart" 공개(12-17 01:26 KST).** 69개 개선(Stable 12·Beta 28·Alpha 29)입니다. **Pod 단위 자원과 in-place 리사이즈**, **DRA 파티셔너블 디바이스**(GPU MIG·멀티호스트 TPU)가 Stable, **워크로드 인지 스케줄링**이 Beta, **동적 Pod(실행 중 컨테이너 추가·제거)** 가 Alpha로 올라왔습니다. `kubectl` WebSocket 옵트아웃 환경변수 제거, `metrics.k8s.io/v1alpha1`·`apidiscovery.k8s.io/v2beta1` API 제거, `LimitedSwap` 노드의 스왑 동작 변경 등 업그레이드 전에 봐야 할 항목도 있습니다 [[1]](#ref-1) [[2]](#ref-2). 8번 특집에서 따로 정리했습니다.
- **CISA KEV가 하루 만에 22건 늘었습니다(1,828 → 1,850).** 가장 위험한 것은 **Cisco Secure Firewall ASA/FTD VPN 웹서버 무인증 RCE `CVE-2026-131524`(CVSS 10.0)** — 11월부터 실제 악용이 확인됐고 워크어라운드가 없습니다. SAP NetWeaver ABAP(`CVE-2026-120017`), Fortinet FortiWeb(`CVE-2026-142383`), Windows HTTP.sys(`CVE-2026-145705`), Veeam Service Provider Console 2건이 뒤를 이었습니다. 22건 중 18건이 **모레(12-19) 마감**입니다 [[8]](#ref-8) [[9]](#ref-9) [[10]](#ref-10).
- **Google 12-16 다섯 건 — 음성·비디오·사이버·교육.** 첫 full-duplex 모델 **Gemini Live Duplex 1**(보고·듣고·말하기 동시, Artificial Analysis Speech-to-Speech 1위, Full-Duplex-Bench v1.5 88.4%)과 **Gemini Live 1**(70+개 언어·2,000+ 목소리, 암시적 컨텍스트 캐싱 95% 할인), 사이버 방어 특화 **Gemini Titanium**(Fairwind Beacon, 입력 $6·출력 $30, Chrome 미공개 취약점 140건 발견)이 나왔습니다 [[18]](#ref-18) [[19]](#ref-19).
- **Meta도 미디어 모델 — Muse Video 2·Muse Image 2.** 최대 30초·동기화 오디오·다중 장면·영상 확장, API 가격 비디오 초당 $0.08·이미지당 $0.01, 모든 출력에 **Content Seal** 불가시 워터마크가 들어갑니다. 같은 날 **Muse가 미국 Ray-Ban 메타 안경에 베타**로 올라갔습니다 [[23]](#ref-23) [[25]](#ref-25).
- **Perplexity, 첫 오픈웨이트 모델 Hydra 1 Flash(MIT, 321B MoE).** GLM-5.3-Flash를 **순수 강화학습으로 멀티에이전트 리서치**용으로 포스트트레이닝했습니다. 1,000 GB300 약 5일, 외부 Vals AI 법률 리서치 벤치에서 **오픈웨이트 1위(55.77%, $0.09)**. 가중치·Rust 하네스·기술 보고서를 함께 공개했습니다 [[27]](#ref-27) [[29]](#ref-29).
- **Anthropic은 기업 연결을 넓혔습니다.** Claude Platform **OpenTelemetry GA**, **MCP 터널 GA(Claude Enterprise)**, **Rust SDK 공개 베타**, **Claude for Microsoft 365**(Outlook GA) 업데이트가 12-16에 한꺼번에 올라왔습니다 [[33]](#ref-33) [[34]](#ref-34) [[32]](#ref-32) [[31]](#ref-31). 같은 날 **미국 4개 주가 AI 기업들을 상대로 안전성 소송**을 냈고, 상원·하원에서 **연방 AI 규제 법안 3건**도 나왔습니다(9번) [[81]](#ref-81) [[82]](#ref-82).

---

## 1. AI & ML (Google · Meta · Perplexity · Anthropic · OpenAI · NVIDIA)

**Google — 12-16 다섯 건** [사실]

- **Gemini Live 1 · Gemini Live Duplex 1 [[18]](#ref-18).** 둘 다 Gemini 4 Live 기반을 업그레이드한 실시간 오디오·비디오 대화 모델입니다.
  - **Duplex 1:** Google 첫 **full-duplex** 모델로, 보고·듣고·말하기를 동시에 합니다. 사용자가 말하는 중에도 "mm-hmm" 같은 반응으로 듣고 있다는 신호를 보내고, 빈틈이 있으면 끼어들고, 영상이 켜져 있으면 말하면서도 계속 봅니다. Artificial Analysis Speech-to-Speech Index **1위**, Full-Duplex-Bench v1.5 평균 **88.4%**, 영어 위주 최적화에 2,000+ 목소리.
  - **Live 1:** 대규모 음성 에이전트용 프로덕션 모델로 **70+개 언어·2,000+ 목소리**, 다국어 과제 완수 향상, 다단계 도구 호출 중 나레이션 개선. AA Speech-to-Speech Index **3위**.
  - **가격·배포:** 두 모델 모두 **암시적 컨텍스트 캐싱**을 지원합니다(캐시된 입력 토큰 **95% 할인**). AI Studio 및 **Live Interactions API**로 즉시 사용 가능하고, Live 1은 Gemini 앱 모바일의 Live에도 오늘부터 들어갑니다. 별도로 실시간 오디오·비디오 대화 평가용 **LiveAV-Bench**를 공개했습니다.
- **Gemini Titanium [[19]](#ref-19).** 사이버 방어 특화 프런티어 모델입니다. **Fairwind Beacon**이라는 새 신뢰 등급으로만 제공되며, 핵심 인프라 운영자·동맹국 정부·승인된 레드팀/보안 연구기관으로 자격을 제한합니다. 가격은 **입력 $6·출력 $30/1M**.
  - Google 자체 사용: Chrome 보안팀이 CodeMender로 Chromium에서 시험해 **경쟁 모델의 5배 검증 취약점**, **이전에 몰랐던 취약점 140건**을 찾았고, **97% 이상**의 사례에서 더 나은 패치를 냈다고 합니다 [벤더 주장]. Chrome 파이프라인은 2026년 2,000건 넘는 보안 수정을 냈습니다.
  - 외부: Wiz의 Red Agent가 **15분 만에** 내부 프록시 허용 목록 우회를 연결(기존 에이전트 370시간 동안 주요 발견 0건), Mandiant는 격리 테스트망에서 알려진 권한 상승 경로를 **2시간 이내** 모두 재현, Google SecOps는 실제 고객 알림 벤치마크 **85.2%**·근본 원인 분석 **79.9%**·기존 최고 모델보다 **2.3배** 빠름을 보고했습니다 [벤더 주장].
  - 외부 연구자 5명/그룹에 48시간 조기 테스트를 열었더니 **100건 넘는 제로데이**가 나왔고 책임 공개 절차를 밟고 있습니다. 벤치마크는 SEC-bench Pro **92.2% pass@1**, ExploitBench PLUS **63.5%** Chrome ACE, ExploitBench V8 **100%** [벤더 주장].
- **Gemini Notebook 몰입형 오디오 개요 [[20]](#ref-20).** 기존 Deep Dive·Brief에 더해 음악·효과음·다중 화자·언어·억양을 커스터마이즈하는 베타 형식. 누적 오디오 개요 **2억 5,000만 건** 생성. 웹·모바일에서 몇 주 내 순차 공개(18세 이상).
- **학교·학부모 AI 통제 — FTC 합의 후속 [[21]](#ref-21).** K-12 학교 관리자가 AI Overviews·AI Mode·Lens를 뺀 검색 버전을 선택할 수 있고, 학부모도 Family Link로 아이 계정에 같은 설정을 할 수 있습니다. 학교용 Gemini는 기본 꺼짐을 유지하고, 문제 풀이를 단계별로 안내하는 **Guided Learning**을 파일럿 중입니다.
- **Outbreak Resilience [[22]](#ref-22).** Google Earth AI 기반 전염병 대응으로 위기 대응 포트폴리오에 추가됐습니다. 말라위 데이터 공백 보완, 브라질 5,500+개 시군 뎅기열 예측, 콩고민주공화국 에볼라 확산 추적에 조기 접근 파트너가 쓰고 있습니다.

**Meta — Muse Video 2 · Muse Image 2 [[23]](#ref-23) [[24]](#ref-24)**

- **Muse Video 2:** 프롬프트로 최대 **30초** 영상 생성, **네이티브 동기화 오디오**, 영상·이미지·오디오 레퍼런스(@Image·@Audio), 영상에 장면 삽입·스타일/카메라/모션/사운드 편집, 3D 러프 → 완성 샷, 마지막 프레임에서 이어 붙이는 확장(이어붙일 때 끊김 없음). 가격 **초당 $0.08**(입력·출력 영상), **Muse Image 2는 이미지당 $0.01**.
- **Image 2:** "가장 강력한 이미지 모델"로 광실사 디테일·선명한 텍스트·스타일 전이를 내세웁니다 [벤더 주장]. 모든 출력에 불가시 워터마크 **Content Seal**이 들어갑니다.
- 인스타그램·Edits에 Muse Video 2 기반 비디오 효과가 들어가고, Muse Image 2는 WhatsApp Meta AI 채팅에 제공됩니다. API(dev.meta.ai)에서도 쓸 수 있습니다 [[24]](#ref-24).
- **Meta 안경에 Muse 베타 [[25]](#ref-25) [[26]](#ref-26):** 미국에서 Meta Glasses·Ray-Ban Meta(2·3세대·Audio)·Oakley Meta HSTN·Vanguard에 베타로 올라갔습니다. 사용자가 정한 이름으로 부르면 깨고, 다른 기기의 대화 기록·커넥터를 이어받습니다. 음악 일부·Live AI·자동 캡처·내비게이션은 아직 미지원이고, 민감한 정보는 휴대폰 잠금 해제가 필요합니다.

**Perplexity — Hydra 1 Flash [[27]](#ref-27) [[28]](#ref-28) [[29]](#ref-29)** [사실]

- **첫 오픈웨이트 모델**입니다. 321B MoE(레이어당 288개 전문가 중 8개 활성), Z.ai **GLM-5.3-Flash**를 베이스로 **순수 RL 포스트트레이닝**(rank-32 LoRA, SFT 없음, 에이전트 간 메시지에 대한 지도 없음), 약 **212B 토큰**, 최대 12,000개 동시 라이브 웹 샌드박스, **1,000 GB300 GPU 약 5일**.
- 가중치는 **MIT**, 병합 FP8-GPTQ, 1,048,576 토큰 컨텍스트. 같은 정책 가중치를 공유하는 피어 여러 개가 메시지 보드로 웹 리서치를 나눠 합니다. 별도 **Rust 하네스·CLI**(github.com/perplexityai/hydra)와 기술 보고서도 공개했습니다.
- 성능: 자체 벤치 WANDR에서 K=1 고노력 65.5% → K=4 80.6%, 지연 97→69.3분 [벤더 주장]. 외부 **Vals AI**가 Legal Research Bench v2에서 **55.77%·$0.09/task로 오픈웨이트 1위**(GLM-5.3-Flash는 47.60%·$0.23), Finance Agent v2.1 63.52%·$0.06 [2차 검증, 모델 카드 인용].

**Anthropic — 12-16 기업·하드웨어 확장** [사실]

- **Model Hardware Standard(MHS)와 Arm [[30]](#ref-30):** Anthropic·HHMI Janelia·Arm이 MHS(에이전트가 물리 장치를 안전하게 조작하는 스펙)를 센서부터 로봇까지 넓히고 있습니다. Arm은 네트워크 기능을 공동 개발했고, Infineon은 칩 호환, NXP는 탐색 중, Universal Robots는 로봇 프로그래밍에 사용, **AWS는 Strands Agents에 MHS 지원을 추가 중**, Oracle도 탐색 중입니다. 연구 프리뷰 단계이며 **오픈소스 공개를 준비** 중입니다.
- **Claude for Microsoft 365 [[31]](#ref-31):** **Claude for Outlook이 모든 유료 플랜에서 GA**. Word는 변경 내용 추적(redline)을 한 곳에서 보고 대화 옆에서 확인하는 사이드바, PowerPoint는 회사 템플릿 따르기·여러 슬라이드 동시 작업(첫 슬라이드를 스타일 가이드로). Enterprise는 Compliance API 또는 자체 OpenTelemetry 컬렉터로 세션을 검토하고, CMEK·Purview 민감도 레이블 제한을 쓸 수 있습니다. 관리자는 M365 관리 센터에서 설치합니다.
- **Rust SDK 공개 베타 [[32]](#ref-32):** `cargo add anthropic`. 타입화된 요청·응답, 스트리밍, 구조화 출력, 재시도, 페이지네이션, **OpenTelemetry 트레이싱**. Claude API·Bedrock·Claude Platform on AWS·Google Cloud의 Claude 모델·Microsoft Foundry에서 동작합니다(1.0 전에는 마이너 릴리스에 파괴적 변경 가능).

**OpenAI Foundation — 고부담 질병 첫 보조금 $200M [[36]](#ref-36) [[37]](#ref-37)** [사실]

- 첫 **$2억 R&D 보조금**(6개). 결핵과 신생아 사망이 첫 대상입니다. 최대 보조금은 **케이프타운대 $77.2M**(AI 설계 후보 포함 결핵 백신), 다음이 **노스웨스턴대 $37.4M**(신생아 악화 조기 경보). 영국 Simprints에는 $18.6M(5세 미만 영유아 25,000명 얼굴·성장 데이터셋, 가나·에티오피아·남수단·방글라데시)이 갑니다 [Reuters 보도].
- 배경 수치: 결핵은 연 **110만 명 이상** 사망(2025년 활동성 결핵 1,060만 명 추정, 새로 진단·보고 840만 명), 신생아 사망은 연 **200만 명 이상**, 그중 95% 이상이 중·저소득국입니다. 2027년에는 다른 고부담 질병으로 확대할 예정입니다.

**NVIDIA — Jetson 오픈 모델 프로젝트 가이드 [[41]](#ref-41)** [사실]

- Jetson에서 오픈 모델로 바로 시작하는 4개 프로젝트(비주얼 이해, 대화형 로봇, 로봇 학습, 비디오 분석)를 정리했습니다. LLM(Nemotron 3.5, Meta Muse Glimmer, Mistral Ministral), VLM(Cosmos 3, Gemma 4), VLA(Isaac GR00T, FLUX 3 Action, Runway Praxis-1), decision 모델(Liquid AI d1)의 역할 분담을 제시합니다.

**확인하면서 걸러낸 것**

- 12-16에 나온 **GPT-6.3 Astra**·**Skydive** 관련 기사들은 각각 12-11·12-14 발표의 후속·재보도입니다(Verge의 Skydive 체험기 12-16 포함) [[105]](#ref-105). 새 발표가 아닙니다.
- "Google이 Gmail·Drive 에이전트에 MCP 서버를 의무화" 보도는 **11-24 Workspace Updates 발표**를 12-16에 재보도한 것입니다(10번 섹션) [[86]](#ref-86) [[87]](#ref-87).

## 2. 에이전트 프레임워크 (LangGraph · LangChain · CrewAI · NVIDIA)

- **LangGraph:** `langgraph==1.3.4`(12-16 17:53 UTC)와 `langgraph-checkpoint==4.4.1`(17:15 UTC)이 나왔습니다 [[42]](#ref-42) [[43]](#ref-43).
  - 1.3.4: **`invoke()`·`stream()`의 `step_timeout` 폐기 예고**.
  - 체크포인트 4.4.1: `allowed_json_modules` 제한을 **레거시 `lc=1` 생성자에도 적용**하는 보안 수정.
- **LangChain:** 최신은 여전히 **`langchain==1.7.0`**(12-15)입니다. 12-16 새 릴리스는 없습니다 [[44]](#ref-44).
- **CrewAI:** 1.15.52(12-11)가 최신, 12-12 이후 릴리스 없음 [[45]](#ref-45).
- **NVIDIA — 에이전트 스킬의 OCI 패키징·서명 [[40]](#ref-40)** [사실]. `SkillEvaluator`를 오픈소스로 공개하고, NVIDIA 검증 스킬·플러그인(DOCA, FLARE 등)을 **서명·평가 보고서·플러그인 카드**와 함께 GitHub와 NGC에 배포합니다. 각 스킬을 **OCI 아티팩트**로 패키징해 사내 레지스트리에서 버전·서명·SBOM·VEX를 검증한 뒤 배포하는 흐름을 안내합니다. 레지스트리·하네스용 **Agent Package Specification 초안**도 공개했습니다.
- **[추론]** `langgraph up` 폐기(어제)에 이어 `step_timeout` 폐기, 체크포인트 역직렬화 제한 강화는 같은 방향입니다 — **프레임워크가 "편한 개발 도구"에서 "감사 가능한 런타임"으로 이동** 중이고, NVIDIA의 스킬 서명·OCI 배포는 그 공급망(스킬 자체)을 잠그려는 시도로 읽힙니다. 사내 스킬 마켓을 운영한다면 **서명·버전·평가 증거**를 요구 항목으로 올려야 합니다.

## 3. Kubernetes (v1.38.0 · GKE · 보안 권고)

**v1.38.0 "The Lotus of the Heart" — 12-16 16:26 UTC(12-17 01:26 KST)** [사실] [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3)

- **규모:** 개선 69개(Stable 12·Beta 28·Alpha 29). 릴리스 사이클 15주(2026-08-31 ~ 12-16), 최대 **328개 회사·2,762명** 기여. 릴리스 리드 Sreeram Venkitesh.
- **업그레이드 전에 볼 것(요약):**

| 구분 | 내용 | 할 일 |
| --- | --- | --- |
| 제거 | `kubectl`의 `KUBECTL_REMOTE_COMMAND_WEBSOCKETS`·`KUBECTL_PORT_FORWARD_WEBSOCKETS` 환경변수 제거(WebSocket이 Stable) | CI·스크립트에서 삭제 |
| 제거 | API `metrics.k8s.io/v1alpha1`, `apidiscovery.k8s.io/v2beta1` 제거 | 호출처를 `v1`·`v2`로 |
| 변경 | `kubectl`은 더 이상 `/openapi/v2`를 받지 않음(apply/create/replace/diff는 v3·서버 검증) | `explain --output=plaintext-openapiv2` 대체 |
| 변경 | `kuberc` Stable(`v1`) — 자격증명 플러그인 허용 목록에서 `name` 별칭 제거 | `command`로 교체 |
| 변경 | `StrictIPCIDRValidation` Stable — `012.000.001.002`, `::ffff:1.2.3.4`, 모호한 CIDR 거부 | 매니페스트·Helm·DaemonSet 템플릿 점검 |
| 변경 | `LimitedSwap` 노드: Pod 수준 메모리 요청=한도면 **스왑 0** | 스왑 의존 워크로드 확인 |
| 제거 | 장기 Stable 기능 게이트 12개 제거(`DynamicResourceAllocation`, `NodeSwap`, `KubeletTracing` 등) | `--feature-gates`·컴포넌트 설정에서 삭제 |

- **AI 워크로드 관련 주요 기능**은 8번 특집에서 자세히 다룹니다.
- **GKE 12-16 [[6]](#ref-6):**
  - **Agent Identity for GKE 정식 출시(GA)** — AI 에이전트 워크로드마다 자체 신원, 자동 회전 X.509 인증서, 인증서에 묶인 액세스 토큰·ID 토큰. 새 클러스터 기준 **Rapid 1.37.3-gke.1094000+**, **Regular/Extended 1.37.2-gke.1803000+**. GKE 메타데이터 서버가 주는 ID 토큰은 프로젝트 ID·Pod 이름·Pod UID 같은 클레임을 담은 **full 형식**을 쓸 수 있고, Java `google-auth-library-oauth2-http`의 비바인딩 ID 토큰만 기본이 표준 형식입니다.
  - 버전 업데이트(2026-R54): Rapid에 1.34.13-gke.1419000·1.35.12-gke.1052000·1.36.8-gke.1088000·1.37.4-gke.1117000·**1.38.0-gke.6318000+preview**(Alpha), Regular에 1.34.13-gke.1260000·1.35.11-gke.1059000·1.36.6-gke.1403000·1.37.3-gke.1094000, Extended에 1.32.13-gke.3519000·1.33.13-gke.2792000. Stable은 신규 없음.
  - 보안 업데이트: 새 COS 이미지 **cos-121-18867-757-13, cos-125-19216-903-17, cos-129-19506-739-12, cos-133-19999-372-19, cos-dev-139-20408-0-0** 누적 반영.
- **Kubernetes 보안 권고 — `CVE-2026-153332` [[4]](#ref-4) [[5]](#ref-5)** [사실]: `@kubernetes/client-node` **2.0.2**에서 레거시 `gcp`·`azure` kubeconfig 인증 제공자가 옵트인 **ExecCredentialPluginPolicy(DenyAll·Allowlist)** 를 우회합니다. **Medium(CVSS 6.7)**, 기본 설정(AllowAll)과 클러스터·컨트롤 플레인이 아니라 이 라이브러리를 쓰는 애플리케이션만 영향. **2.0.3**에서 레거시 제공자가 제거되며(해당 항목은 조용히 무시) `gke-gcloud-auth-plugin`·`kubelogin` 같은 exec 플러그인으로 옮겨야 합니다.
- **그 밖에:** v1.37.4·1.36.8·1.35.12(12-09)는 그대로 최신이고, 1.38.0 직후의 패치 릴리스는 아직 없습니다 [사실·부재].

## 4. 보안 (KEV 22건 · Cisco 10.0 · 공급망)

**CISA KEV — 12-16 하루에 22건 신규 등재(1,828 → 1,850)** [사실] [[8]](#ref-8) [[9]](#ref-9)

카탈로그 버전 **2026.12.16**(2026-12-16 20:17 UTC 배포). **18건이 모레(12-19) 마감**, 4건이 12-30 마감입니다.

| CVE | 대상 | 결함 성격 | 마감 |
| --- | --- | --- | --- |
| **CVE-2026-131524** [[10]](#ref-10) [[11]](#ref-11) [[12]](#ref-12) | Cisco Secure Firewall **ASA / FTD** VPN 웹서버 | 힙 버퍼 오버플로(CWE-122), **무인증 원격 RCE as root** 또는 DoS. **CVSS 10.0**. IKEv2 RA VPN(client services) 또는 SSL VPN이 켜진 구성이 대상. **2026년 11월 활성 악용 확인**, 워크어라운드 없음. 2026년 9월 하드닝 릴리스에 수정이 들어갔으나 SSL VPN 취약점 권고의 수정까지 포함한 릴리스로 올려야 함 | 12-19 |
| **CVE-2026-120017** [[13]](#ref-13) | SAP NetWeaver AS ABAP·ABAP Platform | 암호 서명 검증 오류 → 구성에 따라 **무인증 인증 우회·사용자 사칭**(권한 계정 포함) | 12-19 |
| **CVE-2026-142383** [[14]](#ref-14) | Fortinet FortiWeb | GUI 경로 순회 → **무인증 인증 우회·관리자 권한 요청 실행** | 12-19 |
| **CVE-2026-145705** [[15]](#ref-15) | Microsoft Windows HTTP.sys | 범위 초과 읽기 → 무인증 원격 **민감 메모리 노출** | 12-19 |
| **CVE-2026-58072 / 58073** [[16]](#ref-16) | Veeam Service Provider Console | 경로 순회(관리 서버 임의 파일 쓰기 → RCE) / 대체 경로 인증 우회(관리 에이전트 사칭·자격증명 탈취) | 12-19 |
| **CVE-2026-41225** [[17]](#ref-17) | F5 BIG-IP iControl REST | 권한 있는 API 오용 — Manager 이상 권한자가 구성 객체로 **임의 명령 실행** | 12-19 |
| **CVE-2024-37152** | Argo CD | `/api/v1/settings` 무인증 접근으로 `passwordPattern` 노출 | 12-19 |
| **CVE-2023-45648** | Apache Tomcat | HTTP 트레일러 헤더 파싱 오류 → 리버스 프록시 뒤 **요청 스머글링** | 12-19 |
| **CVE-2024-38474** | Apache HTTP Server (`mod_rewrite`) | 출력 인코딩·이스케이프 오류 → URL로 못 닿는 디렉터리 스크립트 실행·소스 노출(설정 의존) | 12-19 |
| **CVE-2025-29927** | Vercel Next.js | 미들웨어 인가 우회 | 12-19 |
| **CVE-2025-4123** | Grafana | 클라이언트 경로 순회 XSS·오픈 리다이렉트(Image Renderer 설치 시 SSRF 가능) | 12-30 |
| **CVE-2025-54249** | Adobe Experience Manager | 저권한자 SSRF → 보안 제어 우회·무단 읽기 | 12-30 |
| **CVE-2024-3157** | Google Chromium (Compositing) | GPU 프로세스 장악 후 **UI 제스처로 샌드박스 탈출** 가능(OOB write) | 12-30 |
| 그 밖에 | Liferay Portal/DXP 3건(`CVE-2025-4576`, `CVE-2025-4388`, `CVE-2024-25608`), Apple 2건(`CVE-2022-32793` GPU 드라이버, `CVE-2022-26771` IOSurfaceAccelerator), ADOdb(`CVE-2025-46337` SQL 주입), Claris FileMaker Server(`CVE-2026-86934`), Zyxel 방화벽(`CVE-2022-0342`) | XSS·오픈 리다이렉트·커널 권한 코드 실행·SQL 주입·인증 우회 | 12-19 / 12-30 |

- **지금 할 일:** ① Cisco ASA/FTD — VPN이 켜진 장비는 9월 하드닝 릴리스만으로는 부족할 수 있으니 **SSL VPN 취약점 권고의 수정 릴리스**까지 올리고, 비정상 크래시·VPN 웹 세션 로그를 확인하세요. ② SAP ABAP·FortiWeb·Veeam SP·F5 BIG-IP는 인터넷 경계에 자주 놓이는 장비라 오늘 안에 패치 여부를 확인하는 편이 안전합니다. ③ Argo CD·Tomcat·HTTP Server·Next.js·Grafana는 **개발·배포 파이프라인 안**에도 있어서 "경계만 막으면 된다"는 전제가 통하지 않습니다.
- **그 밖에:** Google의 **Gemini Titanium**은 1번 섹션에서 다룬 방어 특화 모델입니다. 공격용 에이전트가 자동화되는 상황을 전제로 "취약점 발견·익스플로잇 검증·패치·리버싱·SecOps·AI 레드팀"을 한 모델에 묶었습니다 [[19]](#ref-19).
- [추론] 12-16 KEV 22건은 한 달치가 하루에 몰린 규모입니다. 이 중 상당수는 **오래된 CVE**(2022~2024년)입니다 — 새 결함보다 **이미 알려졌지만 늦게 익스플로잇된 것**이 대량으로 올라온 날로 읽힙니다. 자산 목록에서 "오래된 구성요소"를 걸러내는 규칙이 더 중요해졌습니다.

## 5. CSP (AWS · GCP · Azure · Naver Cloud)

- **AWS — 12-16에 10건** [사실] [[48]](#ref-48)
  - **AWS Security Hub, 핵심 기능 무료화 [[49]](#ref-49):** Essentials 플랜 없이도 Security Hub를 켜서 보안 서비스 발견 항목을 한 곳에서 보고·분류·대응할 수 있습니다. Essentials 플랜은 추가 기능이 필요할 때만.
  - **IAM Identity Center, 외부 IdP 최대 3개 연결 [[50]](#ref-50):** Okta·Microsoft Entra ID·Ping Identity 같은 SAML 2.0 IdP를 하나의 인스턴스에 최대 3개까지 붙이고 각 IdP가 자체 사용자·그룹을 프로비저닝합니다.
  - **ElastiCache Valkey 9.2 [[51]](#ref-51)**, **Aurora DSQL 세이브포인트 [[52]](#ref-52)**(`SAVEPOINT`·`RELEASE SAVEPOINT`·`ROLLBACK TO SAVEPOINT`), **FSx for OpenZFS 볼륨 최대 16배·쿼터 20배 [[53]](#ref-53)**, **ECS Managed Instances EBS 볼륨 타입·IOPS·처리량 설정 [[54]](#ref-54)**, **Connect Customer 에이전틱 CX 디자이너 OAuth 2.0 데이터 요청 [[55]](#ref-55)**, **RDS for MariaDB 10.11.20·11.4.14·11.8.10·12.3.4 [[56]](#ref-56)**, **EC2 M8a 스톡홀름 리전 [[57]](#ref-57)**, **DynamoDB 캐싱(ElastiCache Serverless Valkey) AWS 유럽 주권 클라우드(독일) [[58]](#ref-58)**.
  - [추론] 오늘 AWS에서 실무 영향이 가장 큰 것은 **Security Hub 무료화**와 **IAM Identity Center 다중 IdP**입니다. 전자는 "켜지 않을 이유"를 없앴고, 후자는 인수·합병으로 IdP가 둘인 조직의 통합 시나리오를 열었습니다. 에이전틱 CX의 OAuth 2.0은 에이전트가 고객 데이터를 만질 때 **대리 인증을 표준화**하는 흐름입니다.
- **GCP — 12-16 [[7]](#ref-7)** [사실]
  - **AlloyDB for PostgreSQL 19 호환 프리뷰** — `gcloud beta alloydb`·`v1beta` API로 생성, 프리뷰 기간 콘솔 미지원.
  - **Apigee hybrid — MCP 도구 인자의 위치를 OpenAPI 선언대로 전송:** `in: header`는 요청 헤더로, `in: cookie`는 `Cookie` 헤더로 보냅니다(기존에는 둘 다 쿼리 스트링). 쿠키 인자가 하나라도 있으면 `Cookie` 헤더를 선언된 쿠키만으로 **교체**하니 백엔드가 쓰던 다른 쿠키는 `in: cookie`로 선언해야 합니다. 기존 MCP 프록시는 새 리비전을 배포해야 적용됩니다(1.17.0+).
  - **BigQuery:** `VECTOR_SEARCH` 단일 쿼리 문법 GA, 대화형 분석의 `ML.METRICS` 프리뷰.
  - **Cloud SQL for SQL Server — CMAD(고객 관리 AD)에 `secretmanager.secrets.get` 필요(파괴적 변경):** CMAD 생성·복제·복원·변경, PITR 클론 등이 실패합니다. Secret Manager 뷰어 역할(`roles/secretmanager.viewer`)만 있으면 되고, 자격증명 자체를 읽지는 않습니다.
  - **Gemini Enterprise Agent Platform:** 교차 클라우드 Agent Gateway `0.1.3-preview` 보안 업데이트(glibc CVE 8건, Go stdlib 6건→1.27.5) / **시맨틱 거버넌스 정책별 드라이런** — 정책 하나만 `dryRun: true`로 두고 판정은 로그에만 남깁니다. 드라이런 평가 로그에는 `sgpDryRunPolicyEvaluation: true`와 실제로 막은 `enforcingVerdict`가 함께 남고, 샘플링돼 과금 판정 1회로 셉니다(12번 섹션).
  - 그 밖에 Google SecOps `mp` CLI 1.36.0(플레이북 복제·폴더 지정·공유 블록 연결·스테이징 통합 풀), Looker → Looker(Google Cloud core) 자가 이전 시 Elite System Activity 이력 이전, reCAPTCHA Fraud Defense 비밀번호 방어 Python 헬퍼.
- **Azure — 12-16 보도: Azure Boost가 모든 신규 VM 시리즈에 기본 탑재** [사실] [[59]](#ref-59) [[60]](#ref-60)
  - Microsoft가 12-15 Tech Community 글(Max Uritsky, Azure Compute PM)에서 "**모든 신규 Azure VM 시리즈가 Azure Boost와 함께 출시**"한다고 밝혔고, DCD·WindowsForum이 12-16에 정리했습니다. Azure Boost는 네트워킹·스토리지·호스트 관리 같은 하이퍼바이저 작업을 전용 실리콘으로 옮기는 시스템으로, 현재 **Azure 함대의 약 50%** 가 Boost 상태입니다(모든 VM이 아님).
  - 수치: Esv7·Edsv7에서 **최대 400Gbps**(MANA) GA, Dnsv6·Ensv6(프리뷰) **초당 최대 40만 새 연결**, **Guest RDMA 공개 프리뷰**(Intel Emerald Rapids·AMD EPYC 9005 기반 일반용 VM), Esv7·Edsv7 원격 저장소 **초당 20GB·80만 IOPS**. "로컬 117GB/s·2,000만 IOPS"는 **다음 세대 Boost의 엔지니어링 시연**이라 지금 배포하는 VM 스펙이 아닙니다. Storage Disk Cache의 Automatic Cache Bypass는 2027년 1분기 프라이빗 프리뷰 예정.
  - Azure 서비스 업데이트 RSS에는 12-16 항목이 없고 최신은 12-15(SQL Database 지리 복제본 동기화 지연 지표 GA, PostgreSQL Premium SSD v2 autogrow GA)로 어제 브리핑 내용 그대로입니다 [[61]](#ref-61).
- **Naver Cloud:** 공지 목록이 JS 렌더링이라 이번에도 12-16 게시글을 읽지 못했습니다 **[미확인]**.

## 6. 언어 (Python · Go · Rust · Node · Java/Spring)

- **신규 릴리스 없음** [사실·부재] [[64]](#ref-64) [[65]](#ref-65) [[66]](#ref-66) [[67]](#ref-67) [[68]](#ref-68)
  - **Python 3.16.0a3**(12-15)이 최신. 다음 알파는 **2027-01-12** 예정이고, 3.16.0a3이 2026년 마지막 3.16 릴리스입니다.
  - **Go 1.27.5**, **Node.js 26.15.0 LTS**(12-09), **Rust 1.100.1**(11-27) 그대로.
  - **Java/Spring:** Spring 블로그 최신은 12-15자 "This Week in Spring". **Spring Boot 4.2.0**(11-19, Spring Framework 7.1 동반)이 최신 GA이고, `spring-boot` 저장소에는 12-16 머지 커밋만 있습니다. 커뮤니티 정리글 기준 4.2.1 패치가 **12-17 예정**이라고 하나 이 글 작성 시점에는 릴리스 확인을 못 했습니다 **[미확인]** [[67]](#ref-67). 참고로 **Spring Boot 4.0 오픈소스 지원은 2026-12-31 종료** 예정입니다 [2차 보도].
- **[추론]** 이번 주 언어 쪽에서 실무적으로 눈에 띄는 것은 새 버전이 아니라 **Kubernetes v1.38의 kubelet 인증서 키 알고리즘 선택**(ECDSA P-256/P-384·RSA·**ML-DSA**)입니다. 미국 NSA 12월 권고가 P-384·P-521 외 타원곡선을 교체 대상으로 적으면서 "지금 P-256이면 나중에 바꿔야 한다"는 신호가 왔습니다(8번 섹션).

## 7. 인프라 & Linux

- **커널 신규 릴리스 없음** [사실·부재] [[62]](#ref-62): mainline **7.4-rc7**, stable **7.3.9**, longterm **6.18.68·6.12.122·6.6.165·6.1.195·5.15.227·5.10.276**이 그대로 최신입니다. linux-next만 **next-20261216**으로 하루 올라왔습니다(어제 next-20261215).
- **COS 새 이미지:** GKE 12-16 버전 업데이트에 **cos-121-18867-757-13, cos-125-19216-903-17, cos-129-19506-739-12, cos-133-19999-372-19, cos-dev-139-20408-0-0**이 들어왔습니다 [[6]](#ref-6). 누적 보안 수정을 포함하는 방식이라 GKE 노드 이미지 버전과 함께 보면 됩니다.
- **CNCF 12-16:** "The neuroinclusive social contract: One year of neurodiversity in the cloud native ecosystem" — 기술 글보다는 커뮤니티 포용 문화 회고입니다 [[63]](#ref-63). KubeCon Europe 2027 일정(12-15)은 어제 다룬 내용 그대로입니다.
- **미국 NSA 권고(2026-12)** [사실·2차 인용]: Kubernetes v1.38 블로그가 인용한 NSA 권고는 P-384·P-521 외 타원곡선을 **교체 대상 암호**로 명시합니다. kubelet 인증서 키를 `ECDSA-P384`로 바꾸거나 post-quantum **ML-DSA**를 고를 수 있는데, 후자는 API 서버 `CertificateSigningRequestMLDSA` 게이트(1.38 기본 켜짐)·TLS 1.3·외부 서명자/프록시 호환성 확인이 먼저입니다 [[1]](#ref-1).
- **[추론]** 인프라 계층에서 PQC가 "문서상 권고"에서 **kubelet 옵션·이미지 기본값**으로 내려오는 중입니다. 2027년 예산에 노드 OS·PKI 교체 항목이 아직 없다면 지금이 첫 줄을 적을 때입니다.

## 8. [특집] Kubernetes v1.38 — "AI 에이전트 워크로드"를 정면으로 겨냥한 릴리스

v1.38 블로그가 강조하는 기능 다섯 개 중 넷이 **AI·ML 워크로드**를 직접 언급합니다. "에이전트가 컨테이너를 짧게 만들고 지운다", "추론 서버는 모든 복제본이 한꺼번에 떠야 한다", "GPU는 쪼개서 쓴다", "학습은 토폴로지 안에 모여야 한다" — 이 네 요구가 이번 릴리스의 뼈대입니다 [[1]](#ref-1).

**① 기능 지도** [사실]

| 기능 | 상태 | KEP | 무엇이 바뀌나 |
| --- | --- | --- | --- |
| **Pod 수준 자원 + in-place Pod 리사이즈** | Stable | 2837·5419 | `spec.resources`로 Pod 전체 CPU·메모리·hugepages 예산을 한 번에. 컨테이너끼리 공유 가능, **Pod를 다시 만들지 않고** 요청·한도 조정. Linux 기본 켜짐. `LimitedSwap` 노드는 스왑 계산이 Pod 수준 메모리 기준으로 바뀜(요청=한도면 스왑 0) |
| **DRA 파티셔너블 디바이스** | Stable | 4815 | 드라이버가 물리 장치의 분할 방식을 광고(예: **NVIDIA MIG**, 멀티호스트 TPU), 스케줄러가 충돌하는 분할을 동시에 배정하지 않음. `DRAPartitionableDevices` 게이트 잠김 |
| **DRA 소비 가능 용량** | Stable | 5075 | 서로 다른 Pod·네임스페이스의 ResourceClaim이 **같은 장치의 용량을 나눠** 가질 수 있음. 요청별 최소량 같은 `requestPolicy` 지원 |
| **DRA 장치 바인딩 조건** | Stable | 5007 | 외부 인프라(패브릭 GPU·재프로그래밍 FPGA 등)가 준비됐다는 신호를 받을 때까지 PreBind에서 바인딩 보류 |
| **워크로드 인지 스케줄링(WAS)** | Beta | 4671·5710·5732·6012·6089·5547 | 토폴로지 인지 스케줄링, **CompositePodGroup API**, Job의 `spec.scheduling`. 1.38도 **옵트인** |
| **Deployment용 WAS** | Alpha | 6276 | 추론 서버 같은 Deployment를 **갱 스케줄링**으로 한꺼번에 배치. `WorkloadWithDeployment`+`GenericWorkload`, 갱 모드는 `Recreate`만 허용 |
| **동적 Pod** | Alpha | 5972·6395 | 새 `pods/dynamic` 서브리소스. `DynamicContainers` 게이트로 **실행 중 리눅스 Pod에 컨테이너 추가·제거**, `DynamicNodeLocalEphemeralVolumes`로 emptyDir·configMap·secret까지. 명시적 사용처가 "짧은 작업마다 컨테이너를 띄우는 **AI 에이전트**" |
| **EvictionRequest API** | Alpha | 4563 | Pod에 `.spec.evictionResponders`를 두고, 데이터 마이그레이션·계산 완료 같은 절차가 끝난 뒤 축출 |
| **admission webhook에 API 서버 인증** | Alpha | 6060 | API 서버가 webhook에 **단기 서비스어카운트 토큰**으로 자신을 증명(CVE-2025-1974류 사고 대응). client-go·controller-runtime 검증 라이브러리 제공 |
| **컨테이너별 ulimits** | Alpha | 5758 | `Container.securityContext.ulimits`로 `nofile`·`nproc`·`memlock`을 컨테이너 단위로 |
| **kubelet 인증서 키 알고리즘** | 신규 | #142046 | `clientCertificateKeyAlgorithm`·`serverCertificateKeyAlgorithm`으로 ECDSA P-256/P-384·RSA·**ML-DSA** 선택(기본 P-256) |

**② 눈에 덜 띄지만 중요한 것** [사실]

- **informer 스트리밍 리스트 Stable(3157):** etcd를 페이징하지 않고 API 서버 watch 캐시에서 스트림으로 받습니다. 5,000노드 스케일 테스트에서 스트리밍 Pod 리스트 **P99 60초(히스토그램 최대값) → 약 30초**.
- **kubectl WebSocket 천이 Stable(4006):** `exec`·`attach`·`cp`·`port-forward`가 WebSocket 우선(`v5.channel.k8s.io`, `v2.portforward.k8s.io`), SPDY로 폴백. 관련 환경변수 2개 제거.
- **kuberc Stable(3104):** `kubectl.config.k8s.io/v1`, 별칭·기본 플래그·자격증명 플러그인 허용 목록.
- **API 서버 쓰기 처리량 Beta(6404):** `ConsistentGetFromCache` 기본 켜짐 — 쓰기 요청·트랜잭션 충돌 재시도에서 watch 캐시 재사용.
- **IP/CIDR 검증 Stable(4858):** `012.000.001.002`, `::ffff:1.2.3.4`, 네트워크 주소 자리에 호스트 비트가 있는 CIDR을 거부. 기존에 저장된 객체는 유지되지만 **바뀐 값은 거부**됩니다.

**③ 업그레이드 체크리스트** [추론]

1. **매니페스트 grep 먼저:** 리딩 제로 IP, `::ffff:`, `hostAliases`·`dnsConfig.nameservers`·`loadBalancerSourceRanges`·`clusterIPs`, DaemonSet처럼 Pod를 재생성하는 템플릿. 여기서 걸리면 1.38 올리자마자 Pod가 다시 안 뜹니다.
2. **`--feature-gates`·컴포넌트 설정 정리:** 제거된 12개 게이트를 남겨 두면 기동 에러가 납니다.
3. **스왑 의존 워크로드:** cgroup v2 + `LimitedSwap` 노드에서 Pod 수준 메모리 요청=한도인 워크로드는 스왑을 못 받습니다.
4. **kubectl·CI:** WebSocket 옵트아웃 변수 삭제, `openapi/v2` 및 `explain --output=plaintext-openapiv2` 대체, kuberc `name`→`command`, `metrics.k8s.io/v1alpha1` 호출처 확인.
5. **인증서 키 정책 결정:** 지금 P-256을 유지할지, P-384·ML-DSA로 갈지 — 외부 서명자·프록시·프라이빗 CA 호환성부터 확인.

**④ 읽는 법** [추론]

- 1.38의 가장 큰 변화는 기능 수가 아니라 **Kubernetes가 GPU·가속기 스케줄링을 DRA 하나로 흡수**하는 것 같습니다. 파티셔너블 디바이스(장치 분할)와 소비 가능 용량(용량 공유)이 Stable이 되면서 "GPU Operator의 CRD로 때우던" 영역이 표준 API로 옮겨갑니다. 올해 멀티테넌트 GPU 클러스터를 만드는 팀이라면 **새 DRA 드라이버·ResourceClaim 템플릿**을 검토할 시점입니다.
- 동적 Pod(Alpha)는 **에이전트 샌드박스의 단위를 Pod에서 컨테이너로** 내리려는 시도입니다. 지금은 알파지만, "작업 하나 = Pod 하나"로 인한 스케줄링·네트워킹 오버헤드가 큰 팀에는 1~2개 릴리스 뒤의 방향을 예고합니다.
- WAS가 계속 **옵트인**이라는 점은 신중함의 신호입니다. Job·Deployment의 `spec.scheduling`을 쓰기 전에 노드 풀·토폴로지 라벨이 실제로 정확한지부터 점검해야 합니다.

## 9. AI Safety & Alignment

**미국 4개 주, AI 기업 상대로 소송 [[81]](#ref-81)** [사실·2차 보도]

- 12-16(수), **4개 주가 로드아일랜드 연방법원에** OpenAI 등 여러 AI 기업을 상대로 "위험한 기술을 출시했다"며 소송을 냈습니다. 소장에 첨부된 전 OpenAI 안전 연구원 **Jasmine Wang**의 선서 진술서에는 "제3자에게 모델을 테스트할 시간을 줄이라는 **하향식 압박**이 매우 컸다. 종종 기간이 **며칠로 협의**됐다"는 내용이 담겼다고 보도됐습니다.
- [추론] 지금까지 AI 안전 논의는 주로 연방 규제·기업 정책의 언어였습니다. **주(州) 검찰의 소송 + 내부자 진술서**라는 조합은 기업의 안전 테스트 일정 자체를 법정에서 다투는 첫 사례가 될 수 있습니다 — 사내 모델 승인 기록(테스트 기간·누가 결정했는지)을 남겨 두는 것이 방어 자료가 됩니다.

**미국 의회 — 같은 날 법안 3건** [사실]

- **Sen. Mark Kelly(D-AZ) 3법안 패키지 [[82]](#ref-82) [[83]](#ref-83):**
  - **AI Risk Assessment and Safety Act:** NIST·DOE가 위험 역량 평가 공통 프레임워크와 공동 AI Safety Council을 만들고, 능력 기반 위험 등급별 안전장치를 단계화.
  - **Independent AI Examiner Act:** **연방 심사관을 frontier 기업 내부에 상주**시킴. 국가안보 사고·보안 취약점 **24시간 내 보고**, 심사관에게 **긴급 제동** 권한(상무장관 72시간 내 승인, 14일 초과 중지는 법원 승인). 방해·거짓 정보 제공에는 **일 1,000만 달러 또는 연매출 1% 중 큰 금액**의 민사 벌금.
  - **Defense AI Accountability Act:** 국방부가 AI를 국방 임무에 쓰기 전 **증거 기반 안전 사례** 승인, 개발사는 테스트 증거로 안전성 입증·중대 사고 **72시간 내 보고**, 은폐 시 민·형사 책임.
- **Rep. Greg Landsman(D-OH) FAIR Act [[84]](#ref-84):** FDA 같은 독립 연방 규제기구(상원 인준 위원 5명)를 만들어 **범용 AI 모델 라이선스 발급·취소**, 최대 **$1,000만 민사 제재**, 형사 회부. 개발사는 자율 침해·사이버 공격 또는 모델의 중대한 변경 시 **30일 내 통보**. 이번 회기 내 통과는 어렵고 120대 의회에서 재발의가 필요합니다.
- **Rep. Lori Trahan(D-MA) FRONTIER Act 새 초안 [[85]](#ref-85):** 독립 평가자 접근, **상무부에 중대 안전 사고 보고**. 이번 초안은 **주법 효력을 유지**하고 주의회가 연방 기준보다 엄격하게 갈 수 있게 했습니다. 초당적 공동 발의자였던 Obernolte 의원은 이번 판에는 빠졌습니다.

**OpenAI — "Preserving human understanding in the age of superintelligence"(12-14) 후속 보도 [[38]](#ref-38) [[39]](#ref-39)** [사실]

- Head of Alignment **Kai Chen** 이름의 정책 글입니다. 위임이 편해지면 의존이 되고 **독립적 판단 능력이 침식**된다며, "**덜 효율적인 시스템과 느린 진보를 받아들이더라도** 인간이 이해하고 방향을 잡는 능력을 보존해야 한다"고 적었습니다.
- 연구 5개 영역: 약한 감독(supervision) 훈련, 투명한 멀티에이전트 확장, 코드·실험 검토 도구, 모델 내부 과정의 숨은 실패 조사, **산출물과 사람이 검증할 수 있는 것의 간극을 재는 벤치마크**. 안전 담당자는 안전 사례(safety case)를 쓰고 반증 조건을 밝히며 절차 준수를 서약합니다.
- 2차 보도(The Decoder): OpenAI는 내부 **RSI 팀 이름을 "Research Intelligence"로 변경**했고 "완전한 재귀적 자기개선은 추구하지 않는다"고 강조합니다 [2차 보도].

**그 밖에** [사실]

- Google은 **Gemini Live 1·Duplex 1의 모든 오디오 스트림에 불가시 SynthID 워터마크**를 넣고, 짧은 "듣고 있음" 신호가 유해 콘텐츠를 긍정하는 것처럼 들리지 않게 하는 등 연속 오디오·비디오 스트림용 안전 평가·가드레일을 조정했습니다 [[18]](#ref-18). FTC 합의에 따른 학교·학부모 통제도 같은 날 나왔습니다(1번) [[21]](#ref-21).
- Anthropic MHS는 물리 장치를 조작하는 에이전트에 **장치별 안전 한도**를 두는 스펙입니다 [[30]](#ref-30).

## 10. MCP 생태계

- **사양·공식 블로그 새 글 없음** [사실·부재]: 최신은 11-24 "Two Years of MCP Builders", `servers` **v2.8.0**(12-11)이 최신 그대로입니다.
- **Anthropic — MCP 터널 GA(Claude Enterprise) [[34]](#ref-34)** [사실]: 사내 네트워크 안의 MCP 서버에 **인바운드 방화벽 포트를 열지 않고** Claude를 연결합니다. 인프라 팀이 사내에 터널 소프트웨어를 돌리고 구성원은 그 서버를 커스텀 커넥터로 씁니다. **HIPAA 지원 조직에는 미제공**, 연구 프리뷰 터널은 계속 동작하지만 자동 이전되지 않습니다.
- **Claude Desktop(3P) — 관리형 MCP 서버와 파일 주고받기 [[35]](#ref-35)** [사실]: `managedMcpServers`의 `http` 서버에 세션 파일을 보내고 돌려받은 파일을 저장할 수 있습니다(SSH·WSL 세션 제외). **보내기·받기 각각 기본 꺼짐**이며 `mcpFileUploadsEnabled`·`mcpFileDownloadsEnabled`가 전체 서버에 일괄 적용됩니다(버전 19.28495.1+).
- **GitHub Copilot 앱 — MCP Apps 공개 프리뷰(12-16 16:50 UTC) [[69]](#ref-69)** [사실]: 도구가 반환한 **인터랙티브 MCP App**을 대화 안에서 직접 조작하거나(차트 탐색, 대시보드 확인, 폼 입력) 세션 사이드 패널에 열어 둘 수 있습니다. Datadog MCP의 지연 차트, Excalidraw MCP의 아키텍처 다이어그램을 예로 들었습니다. MCP App을 제공하지 않는 도구는 기존처럼 동작합니다.
- **Claude Code v2.1.349(12-16 18:15 UTC) [[46]](#ref-46) [[47]](#ref-47)** [사실]
  - **MCP 서버 이벤트 구독** 추가(Pro·Max·Ultra **옵트인 베타**).
  - 도구 호출 중 MCP 서버나 claude.ai 커넥터가 인증을 요구하면 **로그인 안내**를 띄웁니다.
  - **Claude Platform** 내장 플러그인(대화형 터미널에서 Claude API 문서 검색), `CLAUDE_CODE_WEB_SEARCH_MODEL` 환경변수.
  - 회귀 수정 다수: 2.1.347의 Bash 1만 자 초과 차단, 2.1.348의 Bedrock·Google Cloud Agent Platform `deniedModels` 오류, 샌드박스에서 `$PWD`가 `/`로 확장되던 문제, 재개 세션이 이전 명령·편집을 재실행하던 문제, 중지한 백그라운드 에이전트가 영구 정지하던 문제 등. v2.1.350·351(12-16 19:45·23:15 UTC)은 "버그 수정·안정성"만 있습니다.
- **Databricks — Unity Ontology MCP·API [[70]](#ref-70)** [사실]: 모든 MCP 호환 에이전트가 거버넌스된 비즈니스 컨텍스트를 검색하고 학습 결과를 되돌려 줄 수 있습니다(11번에서 상세).
- **Apigee hybrid — MCP 도구 인자 위치 수정(12-16) [[7]](#ref-7):** `in: header`·`in: cookie` 인자가 쿼리 스트링이 아니라 선언된 위치로 갑니다. **기존 MCP 프록시는 새 리비전을 배포해야 적용**됩니다.
- **Google Workspace MCP 규칙(11-24 발표, 12-16 재보도) [[86]](#ref-86) [[87]](#ref-87) [[88]](#ref-88):** 2027-02-01부터 외부 AI 에이전트·하네스는 Workspace REST API 직접 호출 대신 **Google Workspace MCP 서버 또는 CLI**를 써야 합니다(기술적 강제). MCP·CLI 사용량은 Standard Tier(무료, MCP 하루 5,000회/프로젝트/제품)와 Scaled Tier로 나뉘고, 2027-04-01부터 Scaled Tier 과금이 시작됩니다. **Workspace에서 파생된 기술 정보(임베딩·메모리 인덱스·프로필 등) 보관 30일 제한**, 모델 학습·증류 사용 금지도 Addendum에 들어 있습니다.
- **[추론]** 오늘 MCP 뉴스는 프로토콜 변경이 아니라 **기업 배관** 쪽입니다 — 사내망 터널, 파일 전송(기본 꺼짐), 이벤트 구독, 인터랙티브 앱, 거버넌스된 컨텍스트 서버, 그리고 Google의 "API 대신 MCP" 의무화. MCP가 "연결 규격"에서 **기업 데이터 출입 통제 지점**으로 바뀌고 있어, 사내 MCP 게이트웨이·감사 로그를 먼저 설계하는 팀이 유리합니다.

## 11. MLOps / 피처 스토어

**Databricks — Unity Ontology와 Ontology Manager [[70]](#ref-70) [[71]](#ref-71) [[72]](#ref-72)** [사실]

- **Genie Ontology를 확장해 Unity Ontology로.** Unity Catalog 안에 들어가 **데이터에 걸어 둔 도메인·태그·권한이 그대로 컨텍스트에도 적용**됩니다. 자동으로 학습하는 Ontology Snippets + 팀이 정의한 Domains·Pages·Metric Views. 구조화·비구조화 데이터·AI 자산을 한 카탈로그에서 거버넌스합니다.
- **Unity Catalog OSS 일부로 오픈소스화**(핵심 데이터 모델, Domains/Pages/Ontology Snippets API, Ontology MCP). **Ontology Manager GA** — 탐색·거버넌스·개선의 컨트롤 플레인, 건강 지표와 개선 제안, Genie Code 지원, Power BI 등 지식 소스 연결, 도메인별 관리 위임. **Ontology Management API**(코드로 관리), RDF·OWL·OKF·Ossie 가져오기·내보내기. 모든 Databricks 워크스페이스에서 사용 가능.
- [추론] 에이전트 시대의 "피처 스토어"는 테이블 지표를 넘어 **비즈니스 의미와 정책을 에이전트에게 공급하는 컨텍스트 레이어**로 이동하는 것처럼 보입니다. Unity Catalog 권한 체계를 재사용한다는 점이 실무적으로 큰 차이입니다 — 별도 시스템을 또 인증·동기화하지 않아도 됩니다.

**Red Hat OpenShift AI 3.6 — Developer Preview 두 가지 [[73]](#ref-73) [[74]](#ref-74)** [사실]

- **Model Customization Studio:** 데이터 적재 → 합성 데이터(NVIDIA NeMo Data Designer) → 학습(Training Hub: SFT·continual learning·RL·LoRA, 멀티 GPU/노드) → 평가 → MLflow 추적을 한 흐름으로 묶습니다. 첫 초점은 **에이전트 워크플로의 일부 frontier 호출을 대체하는 과제 특화 SLM**(분류·라우팅·지식 어시스턴트). 스튜디오 어시스턴트(OpenCode)는 별도 OpenShell 샌드박스에서 설정만 만들고 **잡 실행은 사람이 승인**합니다 [벤더 주장·개발 프리뷰].
- **Data Connect Hub:** Postgres·S3·Neo4j·Milvus·URI 커넥션을 한 번 구성해 여러 AI 앱·에이전트가 **원본 자격증명 없이** 최소권한으로 씁니다. Kubernetes secret을 이리저리 마운트하던 반복 작업을 줄이는 게 목표입니다.
- **MLflow:** 신규 릴리스 없음 — v3.12.2·v3.8.3(12-14)이 최신 [[75]](#ref-75).
- **[추론]** 오늘 MLOps 항목 셋(Databricks 컨텍스트 레이어, Red Hat 커스터마이즈 스튜디오·데이터 커넥트 허브, 국내 토스증권의 셀프서비스 ML 플랫폼)이 같은 결론을 가리킵니다: **모델을 만드는 일은 사용자에게 열고, 데이터·컨텍스트·자원 회수·승인은 플랫폼이 잠근다.**

## 12. 에이전트 관측성 (로그 · 트레이스 · 메트릭)

**Anthropic — Claude Platform OpenTelemetry GA [[33]](#ref-33)** [사실]

- **Claude Platform**(Claude Platform on AWS, Anthropic 관리형 Google Cloud의 Claude 모델 포함)에서 OTel 트레이싱이 **정식 출시**. Message Batches API 요청 추적, **도구 사용이 MCP 서버 안까지 이어지는 경로** 추적, **최종 사용자별 토큰 사용량·오류** 추적을 지원하고, 모든 OTel 호환 도구와 파트너 설정 가이드를 제공합니다.
- **Claude for Microsoft 365([[31]](#ref-31)):** Enterprise 보안팀이 **Compliance API로 애드인 세션 검토** 또는 **자체 OpenTelemetry 컬렉터로 활동 스트리밍**, CMEK, Purview 민감도 레이블 제한을 쓸 수 있습니다.
- **[추론]** 어제 Claude Code 2.1.348의 OTel 수정에 이어, 오늘은 **플랫폼 차원의 OTel GA**입니다. 에이전트 관측성의 단위가 "CLI 세션"에서 "**플랫폼 요청 + MCP 도구 호출 + 최종 사용자**"로 올라갔습니다. 비용·오류를 사용자별로 볼 수 있다는 건 요금 청구·권한 회수 정책에 바로 쓸 수 있다는 뜻입니다.

**GCP — 정책별 드라이런의 증거 기록 [[7]](#ref-7)** [사실]

- Gemini Enterprise Agent Platform의 시맨틱 거버넌스에서 **정책 하나만 `dryRun: true`** 로 두고 판정을 로그로만 남길 수 있습니다. 드라이런 로그에는 **`sgpDryRunPolicyEvaluation: true`와 실제로 요청을 막은 `enforcingVerdict`** 가 함께 남아 "무슨 일이 일어났을지"와 "실제로 무엇이 막았는지"를 비교할 수 있습니다. 평가는 요청 경로 밖 샘플링이고, 도구 호출 응답에 드라이런 정책이 하나라도 걸리면 **과금 판정 1회**가 붙습니다.
- **[추론]** "새 정책을 바로 차단하지 말고 기존 정책이 막는 동안 새 정책 판정만 먼저 기록해 검증"하는 이 패턴은 에이전트 가드레일 롤아웃의 표준이 될 만합니다. 관측성(트레이스)과 정책 변경 관리가 같은 로그에서 만납니다.

**그 밖에** [사실·부재]

- OpenTelemetry Collector **v0.167.0**(12-11), Prometheus **v3.17.0**(12-11)이 그대로 최신 [[76]](#ref-76) [[77]](#ref-77).
- CNCF의 "플랫폼은 자기 에이전트가 한 일을 설명해야 한다"(12-15)는 어제 다룬 내용이고, 12-16 CNCF 글은 관측성이 아닌 커뮤니티 문화 글입니다 [[63]](#ref-63).

## 13. 그린 컴퓨팅

**미국 데이터센터용 신규 가스 발전소 — 연 8.64억 톤 [[78]](#ref-78)** [사실·2차 보도]

- Environmental Integrity Project(EIP) 분석(Guardian 보도): 미국에서 건설 중·계획된 데이터센터 전용 발전소가 **최소 130기**의 가스 발전소이며, 가동 시 **연 8.64억 톤** 온실가스를 냅니다. 이는 2024년 **캐나다 또는 독일 전체 배출량**보다 많습니다.
- 데이터센터 수요로 필요한 신규 발전 용량은 **최대 191GW**. EIP 집계는 4월 74기에서 최근 130기로 늘었습니다.
- [추론] "AI 전력 수요"가 **전력망 밖 전용 발전(behind-the-meter)**으로 굳어지면, 데이터센터의 재생에너지·탄소 회계가 기업 PPA에서 **자체 발전 배출**로 옮겨 갑니다. 글로벌 고객의 Scope 3 질문에 답하려면 공급 계약을 이 기준으로 다시 봐야 합니다.

**PJM — 최악의 여름엔 데이터센터 전력 차단 가능성 시사 [[79]](#ref-79)** [사실·2차 보도]

- 미국 최대 계통 운영자 **PJM**(중대서양~일리노이, 6,500만 명)이 내년 여름 **워싱턴 D.C. 수도권의 순환 정전을 막기 위해 데이터센터 전력을 끊어야 할 수도 있다**고 밝혔습니다. 그동안 쓴 임시 조치로는 부족할 수 있다는 것입니다.
- [추론] 어제 브리핑의 NVIDIA "전력망 디머"와 콜로라도 대형부하 요금제의 연장선입니다. **수요 유연성(감축 약정)** 이 대형 데이터센터의 입지·전력 계약 조건으로 제도화되는 흐름이 미국 동부에서 먼저 현실이 됐습니다.

**AirTrunk — 호주 AI 허브에 재생에너지 선계약 [[80]](#ref-80)** [사실·2차 보도]

- 멜버른 북부 MEL3 캠퍼스(추진 중)가 European Energy Australia와 **400MW 풍력·태양광 + 200MW 배터리** 독점 협약을 맺었습니다. 초기에는 MEL3 전력의 **20%** 를 덮고, 늘려가며 2030년 호주 전력 100% 재생에너지 목표에 맞춥니다. 자체 송전선(Donnybrook 변전소) 연결 비용도 부담합니다.
- 배경: 호주에 가동 데이터센터 **165개**, 동부 해안 전력 수요의 **2.8%** → AEMO는 2035년 **13%** 까지 늘 것으로 가정. 주·연방 에너지장관은 데이터센터 전력을 **신규 재생에너지 100%** 로 채우는 국가 기준에 합의했습니다.
- [추론] 앞의 두 미국 사례(가스·차단)와 대조됩니다. 호주는 **재생에너지 신규 추가 의무 + 지역 반대**라는 조건을 먼저 건설 승인 조건으로 못 박고 있어, 국내 사업자가 해외 AI 인프라를 볼 때도 "전력 원천 증명"이 사업성의 전제가 됩니다.

## 14. 국내 기업 기술 블로그

| 회사 | 제목 | 게시일 | 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 토스 | 더 빠르고 안전하게: 토스증권 셀프서비스 ML 플랫폼 구축기 | 2026-12-16 | Kubeflow 기반 MLHub. 사용자가 직접 노트북·서빙을 배포하도록 열고 기본값·사전 검증·소유자 추적·조건부 회수로 통제. **라이브 서빙 배포 2025년 9~12월 월평균 3건 → 2026년 10월 94건**(플랫폼팀 45건). 개발 인원 2명 | [[89]](#ref-89) |
| 토스 | 은행 망 안에서 WebRTC로 영상 인증 시스템 만들기 | 2026-12-16 | 토스뱅크 영상 인증 '헬프밋'(평일 하루 220~260건). P2P 대신 SFU 미디어 서버를 서비스 구간 VM에, 녹화기는 내부에. 내부 상담원은 TURN over TLS, WebRTC라 Kubernetes는 접음(ICE·UDP·전용 노드). 녹화 실패 시 방을 닫고 재시도 | [[90]](#ref-90) |
| NAVER D2 | 선제 대응 3년 차 - 네이버가 양자내성암호로 전환해 온 과정 | 2026-12-15 | 최신 글 유지(어제 브리핑에 정리). 12-16 새 글 없음 | [[91]](#ref-91) |
| 카카오테크 | AI Native 조직으로 가는 길 2편 | 2026-12-15 | 최신 글 유지. 12-16 새 글 없음 | [[92]](#ref-92) |
| LY Corporation | 동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다 | 2026-12-11 | 최신 글 유지. 12-12 이후 새 글 없음 | [[93]](#ref-93) |
| 우아한형제들 | 날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며 | 2026-12-04 | 최신 글 유지. 12-05 이후 새 글 없음 | [[94]](#ref-94) |

- **토스증권 MLHub [[89]](#ref-89)** [사실]:
  - 설계 이유: 개인정보 등 주요 데이터를 **망분리** 환경에서 처리해야 해 클라우드 ML 플랫폼(SageMaker·Vertex AI 등)은 제외, 자체 개발은 인력 한계, BentoML+MLflow 확장은 노트북·환경 격리를 처음부터 만들어야 해 제외 → **Kubeflow** 선택(노트북·서빙·파이프라인을 한 프로젝트에).
  - 설치: 새 클러스터가 아닌 **운영 클러스터에 설치** — 기존 Istio와 충돌하지 않게 Kubeflow의 Istio는 빼고 인증은 사내 SSO로. 준비 2개월 만에 클로즈 베타.
  - 구조: 사용자별 **Profile**(전용 네임스페이스·권한), Kubeflow 화면에서 노트북 생성(기본 이미지 4종 Jupyter/VS Code × CPU/GPU), KServe `InferenceService`로 서빙(전처리·후처리가 필요해 표준 런타임 대신 자체 서버 이미지).
  - **세 가지 안전장치:** 기본값·사전 검증, 소유자 추적(감사 로그·소유자 표시), 조건부 회수. 결과적으로 "권한을 주되 최소한의 안전장치를 걸면 사용자도 플랫폼팀도 더 빠릅니다".
  - [추론] 모델 생성·배포의 **병목이 사람(플랫폼 담당자)에서 권한 설계로** 옮겨간 사례입니다. 사내에 Kubeflow가 있거나 검토 중인 팀은 MLHub의 세 안전장치가 곧 요구사항 목록이 됩니다.
- **토스뱅크 헬프밋 [[90]](#ref-90)** [사실]:
  - 요구사항: ① 녹화 한 건도 누락 금지 ② 녹화 파일·상담 기록은 외부와 닿는 미디어 서버에 두지 않음 ③ 고객이 어느 통신망에서 들어와도 연결 ④ 진행 중 상담을 끊지 않고 배포.
  - 선택: 기능이 한 묶음인 오픈소스 미디어 서버(SFU·TURN·녹화기 포함, Kotlin 서버 SDK·JS 클라이언트 SDK) — 은행 망에서 붙일 때마다 보안 검토·방화벽 신청이 필요해 **붙일 것이 적은 쪽**. Kubernetes는 ICE가 실제 주소를 알리는 문제·UDP 호스트 네트워크·전용 노드·재시작 시 통화 끊김 때문에 포기하고 **서비스 구간 VM**에 미디어 서버, **내부**에 녹화기(TURN over TLS로 연결).
  - 운영에서 걸린 것: 내부+외부 후보 주소를 함께 광고해야 상담원이 연결됨, TCP 폴백 포트는 빈 값이면 기본 포트로 채워지고 **0**을 적어야 꺼짐(같은 파일에서도 항목마다 기본 동작이 다름), 방 상태는 직접 만든 영상 인증 서버 DB에만, 고객 트랙 하나를 재인코딩 없이 녹화, **녹화 실패 시 방을 닫고 재시도**(본인확인 증적 없는 인증은 무의미).
  - [추론] "왜 Kubernetes를 안 썼나"를 구체적 프로토콜 제약(ICE·UDP·세션 지속성)으로 설명한 점이 이 글의 실무 가치입니다. 실시간 미디어·WebRTC를 컨테이너 플랫폼에 올리려는 팀의 체크리스트로 바로 쓸 수 있습니다.
- 쿠팡·당근·두나무는 이번 조사에서도 1차 확인이 되지 않았습니다 **[미확인]**.

## 15. Java/Spring 프리랜서 공고

수집 시점은 **2026-12-17 08시(KST)**, 로그인이 필요 없는 공개 목록·공고 페이지만 확인했습니다 [[95]](#ref-95). **12-16에 새로 등록된 공고가 8건**이고, 모두 **12-30 마감**입니다. 이 중 금융권(은행) 관련이 5건입니다.

| 플랫폼 | 제목 | 스택 | 계약/근무 형태 | 금액 | 모집 상태(지원자) | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 **(신규 12-16)** | Java/BXM 기반 은행 글로벌 비대면 백엔드 개발 | **Java, BXM**(신한DS 발주, ProWorks4→BXM 전환) | 360일, 서울 중구 을지로, **2027-01-04 시작**, 시니어 9~25년 / 미드 6~8년 | 시니어 **7,300,000원/월** / 미드 **6,300,000원/월** | 모집 중, **지원자 1명**(마감 12-30) | [[96]](#ref-96) |
| 위시켓 **(신규 12-16)** | React/WebSquare/Java 기반 은행 글로벌 비대면 프론트엔드 개발 | Java, React, WebSquare | 360일, 서울 중구 을지로, 2027-01-04 시작, 시니어 9~25년 | **7,000,000원/월** | 모집 중, **지원자 3명**(마감 12-30) | [[97]](#ref-97) |
| 위시켓 **(신규 12-16)** | Python/LLM·RAG 기반 시중은행 글로벌 비대면 AI 엔지니어 리드 | Python, LLM, RAG | 180일(2027-01~06), 서울 중구 **신한은행**, 2027-01-04 시작, 테크 리드 9~25년 | **8,000,000원/월** | 모집 중, **지원자 2명**(마감 12-30) | [[98]](#ref-98) |
| 위시켓 **(신규 12-16)** | Python 기반 금융권 채널계 차세대 ML·DL 분석 모형 개발 | Python, AWS | 360일, 서울 영등포 여의도, **즉시 시작**, 테크 리드 11년+ | **8,000,000원/월** | 모집 중, **지원자 3명**(마감 12-30) | [[99]](#ref-99) |
| 위시켓 **(신규 12-16)** | AWS 기반 온프레미스 웹 서버 클라우드 이전 및 연동 엔지니어 | AWS, WEB/WAS/DB 연동·취약점 점검 | 90일, 서울 영등포 여의도, 즉시 시작, 시니어 8~10년 / 테크 리드 11년+ | 시니어 **7,000,000원/월** / 테크 리드 **8,500,000원/월** | 모집 중, **지원자 4명**(마감 12-30) | [[100]](#ref-100) |
| 위시켓 **(신규 12-16)** | CVE·PoC 기반 웹방화벽(WAF) 보안 취약점 분석 및 탐지 룰 개발 | WAF, CVE·PoC 재현 | 360일, 서울 영등포, 즉시 시작, 미드 3~10년 | **10,000,000원/월** (오늘 최고 단가) | 모집 중, **지원자 3명**(마감 12-30) | [[101]](#ref-101) |
| 위시켓 **(신규 12-16)** | Node.js/Python 기반 로봇 통합 관제 플랫폼 백엔드 테크 리드 | Node.js, Python, Physical AI 관제 | 60일, 경기 성남 수정구(제2판교), 즉시 시작, 시니어 8~10년 | **협의** | 모집 중, **지원자 4명**(마감 12-30) | [[102]](#ref-102) |
| 위시켓 **(신규 12-16)** | 대학교 AI 영상 교육 과정 상주 운영진 및 디자인 피드백 담당 | 영상 디자인·운영 | 60일, 서울 동대문구 **서울시립대**, 2026-12-21 시작, 주니어 1~3년 | 3,000,000원/월 | 모집 중, **지원자 3명**(마감 12-30) | [[103]](#ref-103) |
| 위시켓 | Java 기반 금융권 계정계 대출 시스템 구축 백엔드 개발 (12-15 등록) | 계정계(Java) | 150일, 서울 영등포 국회의사당역, 2027-01-14 시작, 시니어 8~10년 | 6,500,000원/월 | 모집 중, 지원자 2명(마감 12-29) | [[104]](#ref-104) |

- **오늘 눈에 띄는 것:**
  - **신한DS 발주 "은행 글로벌 비대면 표준아키텍처" 사업이 3건으로 쪼개져 올라왔습니다.** Java/BXM 백엔드(7.3M)·React/WebSquare/Java 프론트엔드(7.0M)·Python/LLM·RAG AI 리드(8.0M) — 모두 서울 중구 을지로/신한은행, **2027-01-04 착수**입니다. 같은 사업의 AI·ML 파트로 보이는 Python ML/DL(여의도, 8.0M, 즉시)도 같은 날 등록됐습니다 [추론].
  - **순수 Spring Boot 공고는 오늘 없습니다.** Java가 들어간 신규 2건은 **BXM 금융 프레임워크 전환**과 **WebSquare 병행 프론트엔드**입니다. BXM 내부가 Spring 기반인지는 공고에 나오지 않아 **[미확인]**입니다. 금융 레거시 프레임워크 경험을 요구하는 공고가 늘고 있어, Spring Boot 위주 경력자는 "프레임워크 전환 경험"을 어떻게 어필할지 미리 정리해 두는 편이 좋습니다 [추론].
  - **WAF 보안 분석이 10,000,000원/월로 오늘 최고 단가**이고, AWS 전환 테크 리드는 8,500,000원/월이지만 계약 기간이 **90일**로 짧습니다. 360일짜리는 BXM 백엔드·ML/DL·WAF·프론트엔드입니다.
  - **지원자가 아직 1~4명**입니다. 8건 전부 같은 날 등록돼 초기 경쟁이 낮은 구간입니다 [추론].
  - 12-15 등록분 중에는 계정계 대출(6.5M)만 이 목록에 보이고 나머지는 1페이지 아래로 밀렸습니다. 마감 처리로 단정하지는 않았습니다 [미확인].
- 지원자 수·마감은 **조회 시점 기준**이며, 상세 페이지에는 지원자 수가 표시되지 않아 목록 화면 값을 썼습니다. 지원 전에 원문에서 다시 확인하세요.
- 프리모아·이랜서는 이번에도 검증 가능한 개별 공고 페이지를 확보하지 못했습니다 **[미확인]**.

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - Kubernetes **v1.38.0**(12-16 16:26 UTC, "The Lotus of the Heart"): 개선 69(Stable 12·Beta 28·Alpha 29), 15주 사이클 328개사·2,762명. Pod 수준 자원·in-place 리사이즈 Stable, DRA 파티셔너블 디바이스·소비 가능 용량·바인딩 조건 Stable, WAS Beta, Deployment WAS·동적 Pod·EvictionRequest·admission webhook API 서버 인증·컨테이너별 ulimits Alpha. `kubectl` WebSocket 옵트아웃 변수·`/openapi/v2`·`metrics.k8s.io/v1alpha1`·`apidiscovery.k8s.io/v2beta1` 제거, `StrictIPCIDRValidation` Stable, `LimitedSwap` 스왑 동작 변경, 게이트 12개 제거, kubelet 인증서 키 ML-DSA 선택
  - Kubernetes 보안 권고 `CVE-2026-153332`(`@kubernetes/client-node` 2.0.2, Medium 6.7, 레거시 gcp/azure 인증 제공자 정책 우회 → 2.0.3에서 제거)
  - GKE 12-16: **Agent Identity for GKE GA**, 버전 업데이트(Rapid 1.37.4·1.38 alpha 프리뷰 등), COS 이미지 5종 보안 업데이트
  - CISA KEV 2026.12.16 **1,850건**(12-15 대비 +22): 18건 12-19 마감·4건 12-30 마감. `CVE-2026-131524` Cisco ASA/FTD CVSS 10.0 활성 악용(11월), SAP NetWeaver ABAP, FortiWeb, Windows HTTP.sys, Veeam SP 2건, F5 BIG-IP, Argo CD, Tomcat, Apache HTTP, Next.js, Grafana, Adobe AEM, Chromium, Liferay 3, Apple 2, ADOdb, Claris, Zyxel
  - Google 12-16: Gemini Live 1·Live Duplex 1(AA STS 1·3위, Full-Duplex-Bench 88.4%, 70+언어, 2,000+목소리, 컨텍스트 캐싱 95% 할인, SynthID), Gemini Titanium(Fairwind Beacon, $6/$30, SEC-bench Pro 92.2%, Chrome 미공개 취약점 140건, 조기 테스트 제로데이 100+), Gemini Notebook 몰입형 오디오(베타), 학교·학부모 통제(FTC 합의), Outbreak Resilience
  - Meta: Muse Video 2(최대 30초·동기화 오디오·확장, 초당 $0.08)·Muse Image 2(이미지당 $0.01)·Content Seal, Muse 미국 안경 베타
  - Perplexity Hydra 1 Flash: 321B MoE(8/288), GLM-5.3-Flash 순수 RL, MIT, FP8-GPTQ, 1M 컨텍스트, 1,000 GB300 약 5일, Vals AI 법률 벤치 55.77%·$0.09 오픈웨이트 1위
  - Anthropic 12-16: MHS+Arm(Infineon·NXP·Universal Robots·AWS Strands·Oracle), Claude for Microsoft 365(Outlook GA), Rust SDK 공개 베타, Claude Platform OTel GA, MCP 터널 GA(Claude Enterprise), 관리형 MCP 파일 전송
  - OpenAI Foundation 고부담 질병 $200M 6개 보조금(케이프타운대 $77.2M, 노스웨스턴대 $37.4M, Simprints $18.6M); OpenAI 정책 글 "Preserving human understanding"(12-14, Kai Chen)
  - NVIDIA 에이전트 스킬 OCI 패키징·서명·Agent Package Specification 초안(12-16)
  - LangGraph 1.3.4(`step_timeout` 폐기 예고)·checkpoint 4.4.1(`allowed_json_modules` 레거시 생성자 적용), LangChain 1.7.0·CrewAI 1.15.52 유지
  - Claude Code v2.1.349(MCP 서버 이벤트 구독 옵트인 베타, MCP 인증 로그인 안내, Claude Platform 플러그인, `CLAUDE_CODE_WEB_SEARCH_MODEL`)·v2.1.350/351 버그 수정
  - AWS 12-16 10건(Security Hub 핵심 기능 무료, IAM Identity Center 외부 IdP 3개, ElastiCache Valkey 9.2, DSQL 세이브포인트, FSx OpenZFS 16배/20배, ECS Managed Instances EBS 설정, Connect Customer OAuth 2.0, RDS MariaDB, EC2 M8a 스톡홀름, DynamoDB 캐싱 EUSC)
  - GCP 12-16(AlloyDB PG19 프리뷰, Apigee hybrid MCP 인자 위치, BigQuery VECTOR_SEARCH 단일 쿼리 GA, Cloud SQL SQL Server CMAD secretmanager 권한 파괴적 변경, Agent Gateway 보안 업데이트, 정책별 드라이런, SecOps mp 1.36.0, Looker 이전, reCAPTCHA 헬퍼); Azure Boost 모든 신규 VM 시리즈 기본 탑재(12-15 발표, 함대 약 50%)
  - 커널 신규 없음(7.3.9·6.18.68·6.12.122·6.6.165·6.1.195, linux-next next-20261216), COS 새 이미지 5종
  - Go 1.27.5·Node 26.15.0 LTS·Rust 1.100.1·Python 3.16.0a3(다음 2027-01-12)·Spring Boot 4.2.0 유지
  - Databricks Unity Ontology·Ontology Manager GA·Unity Catalog OSS 오픈소스·Ontology MCP; Red Hat OpenShift AI 3.6 Model Customization Studio·Data Connect Hub(개발 프리뷰); MLflow 신규 없음
  - GitHub Copilot 앱 MCP Apps 공개 프리뷰; Google Workspace MCP 의무화(2027-02-01 강제, 11-24 발표)
  - EIP: 데이터센터 전용 가스 발전소 130기·연 8.64억 톤·191GW; PJM 데이터센터 전력 차단 가능성 시사; AirTrunk 400MW 재생+200MW 배터리
  - 미국 4개 주 AI 기업 소송(로드아일랜드 연방법원, Jasmine Wang 선서 진술서), Kelly 3법안, Landsman FAIR Act, Trahan FRONTIER Act 초안
  - 토스 12-16 2편(토스증권 MLHub, 토스뱅크 WebRTC 헬프밋)
  - 위시켓 12-16 신규 8건(모두 12-30 마감): Java/BXM 7.3M·6.3M, React/WebSquare/Java 7.0M, Python/LLM·RAG 8.0M, Python ML/DL 8.0M, AWS 전환 7.0M/8.5M, WAF CVE 분석 10.0M, 로봇 관제 협의, 대학 AI 영상 3.0M
- **[벤더 주장]**
  - Gemini Titanium의 Chrome 취약점 5배·140건·패치 97%·Wiz 15분·Mandiant 99.05%·SecOps 85.2%/79.9%/2.3배·SEC-bench Pro 92.2%·조기 테스트 제로데이 100+
  - Gemini Live Duplex 1의 AA STS 1위·Full-Duplex-Bench 88.4%·Hume VoiceEQ
  - Meta Muse Image 2 "가장 강력"·Muse Video 2 품질
  - Perplexity WANDR 65.5→80.6%·경쟁 모델 대비 비용 절감 (Vals AI 법률 벤치만 외부 평가)
  - Anthropic MHS 파트너 사례(장치별 안전 한도), Claude for M365 기능
  - Red Hat Model Customization Studio의 SLM 절감 효과
  - Neuralwatt·전력 수치(어제 다룬 내용, 12-16 재보도 포함)
- **[추론]**
  - Kubernetes v1.38은 DRA로 GPU·가속기 공유를 표준 API에 흡수하고, 동적 Pod로 에이전트 샌드박스 단위를 Pod에서 컨테이너로 내리려는 방향
  - 12-16 KEV 22건은 오래된 CVE의 대량 익스플로잇 등재 — "오래된 구성요소" 탐지 규칙이 중요
  - MCP가 연결 규격에서 기업 데이터 출입 통제 지점(터널·파일·이벤트·거버넌스·Google 의무화)으로 이동
  - MLOps가 모델 학습에서 컨텍스트·거버넌스·자원 회수로 이동(Databricks·Red Hat·토스증권)
  - Anthropic OTel GA로 에이전트 관측 단위가 플랫폼 요청·MCP 도구 호출·최종 사용자로 확대
  - 미국 전력 규제가 "수요 유연성"으로 이동(가스 전용 발전·PJM 차단·호주 재생 의무)
  - 신한DS 은행 글로벌 비대면 사업 3건 분할 공고, 순수 Spring Boot 공고 부재, 초기 지원율 저조
  - AI 안전 규제가 주 소송·의원 법안·기업 자율 약속으로 병렬 진행
- **[미확인]**
  - Spring Boot 4.2.1의 12-17 릴리스 여부(작성 시점 미확인)
  - BXM 프레임워크 내부 기술 스택(Spring 기반 여부)
  - 12-15 등록 위시켓 공고의 마감·목록 하단 이동 여부
  - Naver Cloud 12-16 공지
  - 쿠팡·당근·두나무 기술 블로그 신규 글
  - 프리모아·이랜서 공고
  - 미국 4개 주 소송의 나머지 원고 주·피고 목록(보도 요약만 확인)

## References

1. <a id="ref-1"></a>Kubernetes Blog, "Kubernetes v1.38: The Lotus of the Heart" (2026-12-16) — https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/
2. <a id="ref-2"></a>Kubernetes, "v1.38.0" GitHub release (2026-12-16 16:26 UTC) — https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0
3. <a id="ref-3"></a>Kubernetes, "Kubernetes 1.38" release page — https://kubernetes.io/releases/1.38/
4. <a id="ref-4"></a>Kubernetes Security Response Committee, "[Security Advisory] CVE-2026-153332: @kubernetes/client-node legacy gcp and azure auth providers bypass ExecCredentialPluginPolicy" (2026-12-16 21:45 UTC) — https://discuss.kubernetes.io/t/security-advisory-cve-2026-153332-kubernetes-client-node-legacy-gcp-and-azure-auth-providers-bypass-execcredentialpluginpolicy/35849
5. <a id="ref-5"></a>GitHub Advisory, "GHSA-mj42-55pj-7cvp" (@kubernetes/client-node) — https://github.com/kubernetes-client/javascript/security/advisories/GHSA-mj42-55pj-7cvp
6. <a id="ref-6"></a>Google Cloud, "GKE release notes — December 16, 2026" — https://docs.cloud.google.com/kubernetes-engine/release-notes
7. <a id="ref-7"></a>Google Cloud, "Release notes — December 16, 2026" — https://docs.cloud.google.com/release-notes
8. <a id="ref-8"></a>CISA, "Known Exploited Vulnerabilities Catalog" (catalogVersion 2026.12.16, 확인 2026-12-17) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
9. <a id="ref-9"></a>CISA, KEV JSON 피드 (2026-12-16 20:17 UTC 배포, 1,850건) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
10. <a id="ref-10"></a>Cisco, "Cisco Secure Firewall ASA and FTD Software VPN Web Server Remote Code Execution Vulnerability" (CVE-2026-131524, 2026-12-16) — https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV
11. <a id="ref-11"></a>BleepingComputer, "Cisco warns of max severity ASA, FTD firewall flaw exploited in attacks" (2026-12-16) — https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/
12. <a id="ref-12"></a>Sophos X-Ops, "Cisco ASA and FTD vulnerability (CVE-2026-131524) in active exploitation" (2026-12-16) — https://www.sophos.com/en-us/vulnerability-advisories/cve-2026-131524
13. <a id="ref-13"></a>SAP, Security Note 3849308 (CVE-2026-120017) — https://me.sap.com/notes/3849308
14. <a id="ref-14"></a>Fortinet PSIRT, "FG-IR-26-280" (CVE-2026-142383) — https://www.fortiguard.com/psirt/FG-IR-26-280
15. <a id="ref-15"></a>Microsoft MSRC, "CVE-2026-145705" — https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705
16. <a id="ref-16"></a>Veeam, "KB4893" (CVE-2026-58072·CVE-2026-58073) — https://www.veeam.com/kb4893
17. <a id="ref-17"></a>F5, "K000160916" (CVE-2026-41225) — https://my.f5.com/manage/s/article/K000160916
18. <a id="ref-18"></a>Google, "Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1" (2026-12-16 20:00 UTC) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
19. <a id="ref-19"></a>Google, "Advancing frontier cyber defense with Gemini Titanium" (2026-12-16 16:00 UTC) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
20. <a id="ref-20"></a>Google, "Make learning more engaging with Immersive Audio Overviews in Gemini Notebook" (2026-12-16 17:00 UTC) — https://blog.google/innovation-and-ai/products/gemini-notebook/immersive-audio-overviews-gemini-notebook/
21. <a id="ref-21"></a>Google, "Providing schools and parents controls for AI products" (2026-12-16 16:16 UTC) — https://blog.google/products-and-platforms/products/education/ai-products-controls/
22. <a id="ref-22"></a>Google, "Applying Google Earth AI to outbreak resilience" (2026-12-16 18:00 UTC) — https://blog.google/innovation-and-ai/models-and-research/google-research/google-earth-ai-outbreak-resilience/
23. <a id="ref-23"></a>Meta, "Introducing Muse Video 2 and Muse Image 2" (2026-12-16) — https://research.meta.ai/blog/muse-video2-and-image2
24. <a id="ref-24"></a>The Verge, "Meta says its new Muse Video 2 model can generate and edit multiple clips from one prompt" (2026-12-16 23:00 UTC) — https://www.theverge.com/ai-artificial-intelligence/1057864/meta-says-its-new-muse-video-2-model-can-generate-and-edit-multiple-clips-from-one-prompt
25. <a id="ref-25"></a>The Verge, "You can talk to Muse on Meta's AI smart glasses now" (2026-12-16 18:30 UTC) — https://www.theverge.com/ai-artificial-intelligence/1057612/meta-ray-ban-ai-glasses-muse
26. <a id="ref-26"></a>TechCrunch, "Muse arrives on Meta AI glasses in the US" (2026-12-16 20:38 UTC) — https://techcrunch.com/2026/12/16/muse-arrives-on-meta-ai-glasses-in-the-us/
27. <a id="ref-27"></a>Perplexity, "Perplexity Hydra 1 Flash" Hugging Face model card (2026-12-16) — https://huggingface.co/perplexity-ai/hydra-1-flash
28. <a id="ref-28"></a>Perplexity, "hydra" harness & CLI — https://github.com/perplexityai/hydra
29. <a id="ref-29"></a>hol.org, "Perplexity Hydra 1 Flash, a 321B open-weight model for web research" (2026-12-16) — https://hol.org/blog/perplexity-hydra-1-flash
30. <a id="ref-30"></a>Anthropic, "Advancing the Model Hardware Standard with Arm" (2026-12-16) — https://www.anthropic.com/news/model-hardware-standard-arm
31. <a id="ref-31"></a>Claude (Anthropic), "Advancing Claude for Microsoft 365" (2026-12-16) — https://claude.com/resources/articles/claude-for-microsoft-365-enterprise
32. <a id="ref-32"></a>Claude (Anthropic), "Rust SDK for the Claude API is now available" (2026-12-16) — https://claude.com/changelog/rust-sdk-for-claude-api
33. <a id="ref-33"></a>Claude (Anthropic), "OpenTelemetry for the Claude Platform is generally available" (2026-12-16) — https://claude.com/changelog/opentelemetry-for-claude-platform-is-generally-available
34. <a id="ref-34"></a>Claude (Anthropic), "MCP tunnels are now generally available on Claude Enterprise" (2026-12-16) — https://claude.com/changelog/mcp-tunnels-is-generally-available
35. <a id="ref-35"></a>Claude (Anthropic), "You can now send and save files with managed MCP servers" (2026-12-16) — https://claude.com/changelog/desktop-3p-mcp-file-transfers
36. <a id="ref-36"></a>OpenAI Foundation, "High-Burden Diseases" (2026-12-16) — https://openaifoundation.org/news/high-burden-diseases
37. <a id="ref-37"></a>Reuters (Investing.com), "OpenAI Foundation commits $200 million in grants to fight TB, newborn deaths" (2026-12-16) — https://www.investing.com/news/stock-market-news/openai-foundation-commits-200-million-in-grants-to-fight-tb-newborn-deaths-5090249
38. <a id="ref-38"></a>OpenAI, "Preserving human understanding in the age of superintelligence" (2026-12-14) — https://openai.com/index/preserving-human-understanding/
39. <a id="ref-39"></a>The Decoder, "OpenAI warns AI could erode human agency and calls for slower progress to preserve understanding" (2026-12-16) — https://the-decoder.com/openai-warns-ai-could-erode-human-agency-and-calls-for-slower-progress-to-preserve-understanding/
40. <a id="ref-40"></a>NVIDIA Technical Blog, "Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills" (2026-12-16 17:00 UTC) — https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/
41. <a id="ref-41"></a>NVIDIA Technical Blog, "Build Your Next AI Project Using Open Models on NVIDIA Jetson" (2026-12-16 16:00 UTC) — https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/
42. <a id="ref-42"></a>LangChain, "langgraph==1.3.4" (2026-12-16 17:53 UTC) — https://github.com/langchain-ai/langgraph/releases/tag/1.3.4
43. <a id="ref-43"></a>LangChain, "langgraph-checkpoint==4.4.1" (2026-12-16 17:15 UTC) — https://github.com/langchain-ai/langgraph/releases/tag/checkpoint==4.4.1
44. <a id="ref-44"></a>LangChain, "Releases" (최신 langchain==1.7.0, 2026-12-15) — https://github.com/langchain-ai/langchain/releases
45. <a id="ref-45"></a>CrewAI, "Releases" (최신 1.15.52, 2026-12-11) — https://github.com/crewAIInc/crewAI/releases
46. <a id="ref-46"></a>Anthropic, "claude-code v2.1.349" (2026-12-16 18:15 UTC) — https://github.com/anthropics/claude-code/releases/tag/v2.1.349
47. <a id="ref-47"></a>Anthropic, "claude-code v2.1.351" (2026-12-16 23:15 UTC) — https://github.com/anthropics/claude-code/releases/tag/v2.1.351
48. <a id="ref-48"></a>AWS, "What's New — Recent Announcements" RSS (2026-12-16 항목 10건 확인) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
49. <a id="ref-49"></a>AWS, "AWS Security Hub now includes core capabilities at no additional charge" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/security-hub-core-capabilities-no-cost/
50. <a id="ref-50"></a>AWS, "AWS IAM Identity Center now supports multiple external identity providers" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/
51. <a id="ref-51"></a>AWS, "Amazon ElastiCache now supports Valkey 9.2" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-elasticache-valkey-9-2/
52. <a id="ref-52"></a>AWS, "Amazon Aurora DSQL now supports savepoints" (2026-12-16 21:55 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/
53. <a id="ref-53"></a>AWS, "Amazon FSx for OpenZFS now supports up to 16x more volumes per file system and up to 20x more user and group quotas per volume" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-fsx-openzfs-higher-volumes-and-user-group-quotas/
54. <a id="ref-54"></a>AWS, "Amazon ECS Managed Instances now supports configuring Amazon EBS volume type, IOPS, and throughput" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-managed-instance-ebs-configuration/
55. <a id="ref-55"></a>AWS, "Amazon Connect Customer makes it easier to authenticate data requests in agentic CX designer" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-customer-agentic-cx-oauth/
56. <a id="ref-56"></a>AWS, "Amazon RDS for MariaDB supports MariaDB minor version 10.11.20, 11.4.14, 11.8.10, and 12.3.4" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-mariadb-community-versions/
57. <a id="ref-57"></a>AWS, "Amazon EC2 M8a instances now available in the Europe (Stockholm) Region" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-m8a-europe-stockholm/
58. <a id="ref-58"></a>AWS, "Amazon DynamoDB caching is now available in the AWS European Sovereign Cloud" (2026-12-16) — https://aws.amazon.com/about-aws/whats-new/2026/12/dynamodb-caching-eusc/
59. <a id="ref-59"></a>DataCenterDynamics, "Azure Boost hardware now available on every new Microsoft VM series" (2026-12-16) — https://www.datacenterdynamics.com/en/news/azure-boost-hardware-now-available-on-every-new-microsoft-vm-series/
60. <a id="ref-60"></a>WindowsForum, "Azure Boost Now Ships With Every New VM Series: Performance Limits and Preview Features" (2026-12-16) — https://windowsforum.com/news/azure-boost-now-ships-with-every-new-vm-series-performance-limits-and-preview-features.457261/
61. <a id="ref-61"></a>Microsoft, Azure service updates RSS (확인 2026-12-17, 최신 2026-12-15) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
62. <a id="ref-62"></a>kernel.org, "releases.json" (확인 2026-12-17) — https://www.kernel.org/
63. <a id="ref-63"></a>CNCF Blog, "The neuroinclusive social contract: One year of neurodiversity in the cloud native ecosystem" (2026-12-16) — https://www.cncf.io/blog/2026/12/16/the-neuroinclusive-social-contract-one-year-of-neurodiversity-in-the-cloud-native-ecosystem/
64. <a id="ref-64"></a>Go, "downloads JSON" (go1.27.5 확인 2026-12-17) — https://go.dev/dl/?mode=json
65. <a id="ref-65"></a>Node.js, "dist index.json" (v26.15.0 LTS 확인 2026-12-17) — https://nodejs.org/dist/index.json
66. <a id="ref-66"></a>Rust Blog (최신 1.100.1, 2026-11-27 확인) — https://blog.rust-lang.org/
67. <a id="ref-67"></a>Spring Blog (최신 This Week in Spring 2026-12-15 확인) — https://spring.io/blog
68. <a id="ref-68"></a>Python Insider, "Python 3.16.0 alpha 3 is now available" (2026-12-15, 다음 알파 2027-01-12) — https://blog.python.org/2026/12/python-3160-alpha-3-is-now-available/
69. <a id="ref-69"></a>GitHub Changelog, "MCP Apps in the GitHub Copilot app" (2026-12-16 16:50 UTC) — https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/
70. <a id="ref-70"></a>Databricks Blog, "Introducing Unity Ontology: the open, governed context layer for enterprise AI" (2026-12-16) — https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai
71. <a id="ref-71"></a>Databricks, "Databricks Introduces Unity Ontology: Open, Governed Context Every Business Can Own" (2026-12-16) — https://www.databricks.com/company/newsroom/press-releases/databricks-introduces-unity-ontology-open-governed-context
72. <a id="ref-72"></a>Databricks Blog, "Introducing Ontology Manager: The control plane for your enterprise ontology" (2026-12-16) — https://www.databricks.com/blog/introducing-ontology-manager-control-plane-your-enterprise-ontology
73. <a id="ref-73"></a>Red Hat, "Introducing Model Customization Studio: An agent-guided experience for purpose-built models" (2026-12-15/16) — https://www.redhat.com/en/blog/introducing-model-customization-studio-agent-guided-experience-purpose-built-models
74. <a id="ref-74"></a>Red Hat, "Data Connect Hub: A unified foundation for security-focused enterprise connectivity" (2026-12-15/16) — https://www.redhat.com/en/blog/data-connect-hub-unified-foundation-security-focused-enterprise-connectivity
75. <a id="ref-75"></a>MLflow, "Releases" (최신 v3.12.2, 2026-12-14) — https://github.com/mlflow/mlflow/releases
76. <a id="ref-76"></a>OpenTelemetry, "opentelemetry-collector-releases v0.167.0" (2026-12-11) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.167.0
77. <a id="ref-77"></a>Prometheus, "v3.17.0" (2026-12-11) — https://github.com/prometheus/prometheus/releases/tag/v3.17.0
78. <a id="ref-78"></a>The Guardian, "New gas-powered US datacenters could add equivalent emissions to Germany's annual amount, study finds" (2026-12-16) — https://www.theguardian.com/environment/2026/dec/16/us-datacenters-emissions-canada-germany
79. <a id="ref-79"></a>AP News, "Cutting power to data centers may be only way to prevent rolling outages in summer, grid agency says" (2026-12-16) — https://apnews.com/article/pjm-states-data-centers-power-electricity-transmission-outages-e7c300d2645e4e9cbeaa42231fc68a00
80. <a id="ref-80"></a>Sydney Morning Herald, "Data centre giant AirTrunk lines up renewables to power huge new AI hub" (2026-12-16) — https://www.smh.com.au/business/companies/data-centre-giant-airtrunk-lines-up-renewables-to-power-huge-new-ai-hub-20261216-p61mya.html
81. <a id="ref-81"></a>Washington Post, "States sue OpenAI, other AI firms alleging they launched dangerous technology" (2026-12-16) — https://www.washingtonpost.com/technology/2026/12/16/openai-anthropic-google-others-sued-by-states-over-ai-safety/
82. <a id="ref-82"></a>NBC News, "Sen. Mark Kelly introduces sweeping AI safeguards as he sees potential for 'serious harm'" (2026-12-16) — https://www.nbcnews.com/politics/congress/sen-mark-kelly-introduces-sweeping-ai-safeguards-rcna614742
83. <a id="ref-83"></a>Sen. Mark Kelly, "Kelly Pushes to Protect Americans from Most Advanced AI Models with New Legislation" (2026-12-16) — https://www.kelly.senate.gov/newsroom/press-releases/kelly-pushes-to-protect-americans-from-most-advanced-ai-models-with-new-legislation/
84. <a id="ref-84"></a>CNBC, "AI oversight bill proposes an FDA-like regulatory agency for industry" (2026-12-16) — https://www.cnbc.com/2026/12/16/ai-commission-greg-landsman.html
85. <a id="ref-85"></a>POLITICO Pro, "Trahan unveils new draft of AI safety bill" (2026-12-16) — https://subscriber.politicopro.com/article/2026/12/trahan-unveils-new-draft-of-ai-safety-bill-01214864
86. <a id="ref-86"></a>Android Authority, "Google to require MCP servers for Gmail and Drive AI agents" (2026-12-16) — https://www.androidauthority.com/google-ai-agent-rules-gmail-drive-mcp-30-day-limit-3747088/
87. <a id="ref-87"></a>Google Workspace Updates, "Simplifying agent access while keeping organizations in control: MCP servers, CLI, standardized usage tiers, and admin policies" (2026-11-24) — https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html
88. <a id="ref-88"></a>Google, "Workspace AI Tools Addendum" (2026-11-24) — https://workspace.google.com/terms/ai-tools/
89. <a id="ref-89"></a>토스 테크, "더 빠르고 안전하게: 토스증권 셀프서비스 ML 플랫폼 구축기" (2026-12-16) — https://toss.tech/article/securities-ml-platform
90. <a id="ref-90"></a>토스 테크, "은행 망 안에서 WebRTC로 영상 인증 시스템 만들기" (2026-12-16) — https://toss.tech/article/webrtc-video-verification
91. <a id="ref-91"></a>NAVER D2, "선제 대응 3년 차 - 네이버가 양자내성암호로 전환해 온 과정" (2026-12-15, 확인 2026-12-17) — https://d2.naver.com/helloworld
92. <a id="ref-92"></a>카카오테크 (최신 2026-12-15, 확인 2026-12-17) — https://tech.kakao.com/
93. <a id="ref-93"></a>LY Corporation Tech Blog (최신 2026-12-11, 확인 2026-12-17) — https://techblog.lycorp.co.jp/ko
94. <a id="ref-94"></a>우아한형제들 기술블로그 (최신 2026-12-04, 확인 2026-12-17) — https://techblog.woowahan.com/
95. <a id="ref-95"></a>위시켓 프로젝트 목록 (확인 2026-12-17 08:00 KST) — https://project.wishket.com/project/
96. <a id="ref-96"></a>위시켓, "Java/BXM 기반 은행 글로벌 비대면 백엔드 개발" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160180/
97. <a id="ref-97"></a>위시켓, "React/WebSquare/Java 기반 은행 글로벌 비대면 프론트엔드 개발" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160182/
98. <a id="ref-98"></a>위시켓, "Python/LLM·RAG 기반 시중은행 글로벌 비대면 AI 엔지니어 리드" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160172/
99. <a id="ref-99"></a>위시켓, "Python 기반 금융권 채널계 차세대 ML·DL 분석 모형 개발" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160161/
100. <a id="ref-100"></a>위시켓, "AWS 기반 온프레미스 웹 서버 클라우드 이전 및 연동 엔지니어" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160165/
101. <a id="ref-101"></a>위시켓, "CVE·PoC 기반 웹방화벽(WAF) 보안 취약점 분석 및 탐지 룰 개발" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160156/
102. <a id="ref-102"></a>위시켓, "Node.js/Python 기반 로봇 통합 관제 플랫폼 백엔드 테크 리드" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160184/
103. <a id="ref-103"></a>위시켓, "대학교 AI 영상 교육 과정 상주 운영진 및 디자인 피드백 담당" (2026-12-16 등록, 마감 2026-12-30) — https://project.wishket.com/project/160170/
104. <a id="ref-104"></a>위시켓, "Java 기반 금융권 계정계 대출 시스템 구축 백엔드 개발" (2026-12-15 등록, 마감 2026-12-29) — https://project.wishket.com/project/160140/
105. <a id="ref-105"></a>The Verge, "ChatGPT's Skydive desktop voice control is a wild glimpse of the future" (2026-12-16 13:00 UTC) — https://www.theverge.com/ai-artificial-intelligence/1056919/chatgpt-skydive-voice-control-hands-on
