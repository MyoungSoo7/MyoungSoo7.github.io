---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-19"
date: 2026-12-19 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Google, Gemini, Helium, Meta, Muse Glimmer, OpenAI, GPT-Live, Thinking Machines, Kubernetes, CISA, KEV, Mitel, Acronis, VMware, LiteLLM, Node.js, Spring, OpenTofu, MCP, Databricks, Arize, Langfuse, Wishket]
---

2026-12-18(KST) 하루와 12-19 새벽 사이에 나온 1차 출처를 정리했습니다. **오늘은 "저비용"과 "실시간"이 같은 날에 도착한 금요일입니다.** Google은 고용량·병렬 서브에이전트용 **Gemini Helium**을 $1.50/$7.50에 내고, Meta는 소비자 GPU 한 장에서 도는 **Muse Glimmer 1.5**(30B, Apache 2.0)를 열었습니다. OpenAI는 카메라 영상을 보면서 듣고 말하는 **GPT-Live-1.2**를 기본 음성 모델로 올렸고, Thinking Machines는 실시간 **Inkling Interaction**의 미국 무료 프리뷰를 열었습니다. 보안 쪽은 CISA KEV에 **10건**(Mitel MiCollab 8건·Acronis Backup 2건)이 추가됐고, **Node.js 26.15.1의 치명적 `JSON.parse` 결함(CVE-2026-143945, CVSS 9.8)** 과 **LiteLLM 프록시 5건(최고 9.9)**, **VMware 13건(VM escape 포함)** 이 겹쳤습니다. 언어 쪽에서는 **Spring Boot 4.0.11**과 **OpenTofu 1.13.12** 보안 패치가 나왔고, 에이전트 프레임워크는 **ADK Python v1.40.0**과 **MCP 서버 v2.9.0**이 둘 다 보안 강화가 앞자리입니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **Google Gemini Helium(12-18) — 고용량·병렬 서브에이전트용 모델.** Gemini Hydrogen 대비 기본 thinking에서 같은 지능 점수를 유지하면서 **출력 토큰 40% 이상 절감**, 내부 라이브 코딩에서 비용 20~30% 절감·xhigh에서 코딩 턴 최대 2배 빠름을 주장합니다. 가격은 **입력 $1.50·출력 $7.50/1M 토큰**, **100만 토큰 컨텍스트**이고, Artificial Analysis Intelligence Index v5.1 **55(xhigh)** 로 Hydrogen의 50에서 올라갔습니다 [[1]](#ref-1). Gemini API·AI Studio·Antigravity·엔터프라이즈·Gemini 앱·검색 AI 모드에 같은 날 풀렸고, Gemini 플랫폼에서는 검증된 엔터프라이즈 고객에게 선택 리전 GA입니다 [[1]](#ref-1) [[3]](#ref-3) [[4]](#ref-4).
- **Meta Muse Glimmer 1.5(12-18) — 맥·PC 한 대에서 도는 30B 오픈웨이트.** **Apache 2.0**, 30B dense 멀티모달(약 29.6B, ViT-G/14 비전 인코더 포함), 1M+ 컨텍스트입니다. INT4·NVFP4 양자화본과 DFlash-2 드래프터, 자체 추론 엔진 **muse-inference**(오픈소스)를 함께 냈고, 4-bit KV 캐시로 **32GB RAM에서 100만 토큰 컨텍스트**가 들어간다고 합니다 [[5]](#ref-5) [[6]](#ref-6) [[7]](#ref-7).
- **OpenAI GPT-Live-1.2(12-18) — 풀듀플렉스 영상.** 듣고 말하면서 동시에 카메라·공유 화면을 봅니다. ChatGPT Plus·Pro·Business·Enterprise의 **기본 음성 모델**이고, Free·Go는 GPT-Live-1.2 Quip이 기본입니다. ChatGPT에 15개(총 41개·11개 언어), API에 한국어 포함 10개(총 40개) 목소리가 추가됐고 API에서 `speech_eagerness`로 응답 속도를 조절합니다 [[9]](#ref-9).
- **CISA KEV 10건 추가(1,853 → 1,861 표기), Mitel은 12-21 마감.** **Mitel MiCollab·MiVB SVI 8건**은 Mitel이 야생 악용을 확인했고(CVE-2026-146868 CVSS 9.9, CVE-2026-146888 9.0 등), 7건에 포렌식 트리아지가 필수입니다. **Acronis Backup plugin for cPanel & WHM 2건**(CVE-2026-152070·152079, 각 CVSS 8.8)은 1.9.3 HF5(빌드 1.9.3.1039)로 고치며 마감은 2027-01-01입니다 [[35]](#ref-35) [[36]](#ref-36) [[37]](#ref-37) [[38]](#ref-38).
- **주말을 앞둔 보안 패치 봇물 — Node.js·LiteLLM·VMware.** Node.js 26.x는 깊게 중첩된 잘못된 JSON에서 V8 파서가 메모리를 훼손하는 **CVE-2026-143945(CVSS 9.8, 원격 코드 실행 시연)** 를 **26.15.1**에서 고쳤고(24·22는 영향 없음) [[47]](#ref-47) [[48]](#ref-48), **LiteLLM 프록시 5건**(치명 9.9·9.8 포함)은 1.114.1에서, **VMware 13건**(CVE-2026-149556 SVGA VM escape CVSS 9.3 포함)은 12-17 패치에서 고쳤습니다 [[40]](#ref-40) [[44]](#ref-44).
- **프레임워크·런타임 패치.** **ADK Python v1.40.0**은 YAML 역직렬화 차단·SSRF 보호·BigQuery SQL 인젝션 가드 등 보안 강화가 절반, **MCP servers v2.9.0**은 filesystem CPU 소진과 git 자격증명 노출 2건을 수정, **Spring Boot 4.0.11**이 버그 픽스 라운드, **OpenTofu 1.13.12·1.12.14**가 보안 권고 4건을 해결했습니다 [[22]](#ref-22) [[70]](#ref-70) [[77]](#ref-77) [[86]](#ref-86).

---

## 1. AI & ML (Google · Meta · OpenAI · Thinking Machines · Grok)

**Google — Gemini Helium(12-18)** [사실] [[1]](#ref-1)

| 항목 | 내용 |
| --- | --- |
| 포지션 | 고용량 워크로드·병렬 서브에이전트·복잡한 일상 작업 |
| 가격(1M 토큰) | 입력 $1.50 · 출력 $7.50 (Gemini Hydrogen과 동일) |
| 컨텍스트 | 100만 토큰 |
| 지능 지표 | Artificial Analysis Intelligence Index v5.1 **55**(xhigh, Hydrogen 50) [벤더·AA 인용] |
| 효율 | 기본 thinking에서 Hydrogen과 같은 최상위 지능 점수, 출력 토큰 **40% 이상 절감** [벤더 주장] |
| 라이브 코딩 | medium thinking에서 비용 20~30% 절감, xhigh에서 턴 최대 2배 빠름 [벤더 주장] |
| 배포 | Gemini API · AI Studio · Antigravity · Gemini for business · Gemini 앱 · 검색 AI 모드(Pro/Ultra) |

- "Helium이 나오면서 Google이 모델 이름에서 버전 번호를 뺐다"는 해설이 함께 나왔고, Hydrogen이 나온 지 5주 만의 교체입니다 [2차 보도] [[82]](#ref-82) [[84]](#ref-84).
- 세부 수치(모두 벤더 내부·파트너 평가): Zapier AutomationBench v1.5 **52.0%**, Arena Code Arena WebDev **1,755**(Hydrogen 1,699, +56), 어지간한 큰 모델보다 빠름. 내부 평가에서 요청하지 않은 동작 절반 이상 감소·허위 주장 거의 절반, 라이브 코딩에서 반복 파일 읽기 54% 감소·개발자 취소·되돌리기 40% 감소. SWE-sweep **9.1%**(Hydrogen 5.3%, mini-SWE 하네스)·**18.9%**(13.5%, Antigravity CLI 하네스) [벤더 주장]. TrustyWebBench v1.8 **7.5%**(1.5%). AA-Briefcase **#4**(1,753 Elo, +190), HLE-Diamond **64.7%**(58.8%), Agents' Last Exam **74.3%**(67.3%), GraphWalks 256k~1M **86.8%**(58.5%) [벤더 주장].
- 2차 정리(Bam's AI Brief)에 따르면 노력 단계는 minimal~xhigh 5단계, 기본값 high, 캐시 입력 $0.075, AA Intelligence Index 과제당 비용 $3.80입니다. 같은 글은 AA-Omniscience 정확도가 xhigh 18%로 Hydrogen 8%보다 **물러섰고**, low 30%·minimal 59%라고 전합니다 [2차·원문 미확인] [[8]](#ref-8).
- **같은 날 Gemini Helium을 쓰는 표면들이 함께 갱신됐습니다.** Google Developers Blog는 Antigravity 로보틱스 플러그인 4종(Planning & Control, Simulation, Hardware Design, HRI)을 Helium 기준으로 소개하며, 라이브 제어 작업에서 최대 55% 빠르고 토큰 최대 58% 절감, ChArUco 보정으로 재투영 오차 최대 51% 감소 등을 보고했습니다 [벤더 주장] [[2]](#ref-2). Gemini 플랫폼 릴리스 노트에는 **Gemini Helium GA(선택 리전, 검증된 엔터프라이즈)** 와 **CodeMender의 Gemini Helium 프리뷰 지원**(`--model gemini-helium`, 2027-01-12부터 캐시 쓰기 과금)이 올라왔습니다 [[3]](#ref-3). **GitHub Copilot에도 12-18부터 Helium이 들어갔습니다** [[4]](#ref-4).
- [추론] Helium의 진짜 포인트는 지능 지표 55가 아니라 **"xhigh의 지능을 기본 thinking 토큰으로"** 라는 문장입니다. 상위 모델(Neon)이 계획을 세우고 Helium이 병렬로 실행하는 분업을 전제한 가격·속도 설계라, 서브에이전트를 여러 개 띄우는 팀에 곧바로 비용 항목이 됩니다.

**Meta — Muse Glimmer 1.5(12-18)** [사실] [[5]](#ref-5) [[6]](#ref-6) [[7]](#ref-7)

- **30B dense 멀티모달, Apache 2.0**(상업 이용 가능). 아키텍처는 Muse Glimmer 1.0과 같고, 이미지·영상 입력과 low~xhigh 추론 노력 조절을 지원합니다. 1M+ 토큰 컨텍스트([[6]](#ref-6) 모델 카드).
- 배포: dev.meta.ai·Hugging Face에 전체 정밀도(BF16)와 **INT4·NVFP4** 양자화본 2종, DFlash-2 드래프터 공개. 런타임은 llama.cpp·ExecuTorch, 대규모 서빙은 vLLM·SGLang, 파인튜닝은 TorchTitan. Meta가 공개 추론 엔진 **muse-inference**(PyTorch·ExecuTorch·Helion, Apple Silicon·NVIDIA·AMD GPU)도 GitHub에 올렸습니다 [[5]](#ref-5) [[7]](#ref-7).
- 양자화 표 [벤더 주장]: INT4(애플 실리콘·블랙웰 이전 NVIDIA·AMD·인텔 GPU·CPU)는 가중치+1M KV 캐시 **약 22.1GiB**, NVFP4(블랙웰 이상, RTX 50 시리즈)는 **약 21.8GiB**, 16개 벤치마크 평균 품질 저하는 **2.0%·1.3%**. 런타임·활성화 버퍼 약 2.5~3.5GiB 별도. 24GiB GPU에서는 512K 컨텍스트, 비전 인코더를 CPU로 내리면 1M 컨텍스트가 들어갑니다 [[5]](#ref-5).
- 벤더 평가표(xhigh): AA-Briefcase v1.1 Elo **1,547**, AutomationBench-AA **65.0**, ALE v1.1 **39.7**, DeepSWE v1.1 **74.1**, Terminal-Bench 4.1-AA **34.9**, OSWorld v2.1 **32.1**, VideoMME v2 **66.0**, HLE Diamond-AA **24.7**, AA-Omniscience v1.1 **-5.9** [벤더 주장] [[5]](#ref-5). 글에 실린 AA Intelligence Index v5.0.2 산점도에서는 **34(xhigh, 출력 토큰 88.65M)** 입니다 [[5]](#ref-5).
- 2차 정리에 따르면 AA v5.1 기준 **31**로 40B 이하 오픈웨이트 모델 중 최고이고, Qwen4-35B-A3B(24)보다 7점 앞섭니다. 대신 AA-Omniscience 정확도는 28%→21%로 내려갔고, 환각률은 거절이 늘어 84%→34%로 줄었습니다. 출시 시점에 Meta API에서는 제공하지 않습니다 [2차 보도] [[8]](#ref-8).
- [추론] 30B dense를 "노트북에서 오프라인"으로 돌리는 이번 발표는 12-17 Mistral 5 Nano(95B/7B 활성, 단일 H100)와 다른 축입니다. 데이터센터 GPU 한 장이 아니라 **이미 가지고 있는 맥·PC**가 기준선이고, 4-bit KV로 32GB에서 1M 컨텍스트를 여는 것이 이 모델의 실질 스펙입니다.

**OpenAI — GPT-Live-1.2(12-18)** [사실] [[9]](#ref-9)

- **풀듀플렉스 영상.** GPT-Live-1이 동시에 듣고 말하는 구조였다면, 1.2는 여기에 카메라 프레임·공유한 휴대폰 화면을 붙여 **듣기·말하기·보기 동시**를 합니다. 복잡한 추론은 프론티어 모델에 위임(delegation)하고, 언제 말할지·언제 끼어들지도 모델이 정합니다.
- ChatGPT: **Plus·Pro·Business·Enterprise 기본 음성 모델**, Free·Go는 **GPT-Live-1.2 Quip**. iOS·Android에서 라이브 비디오·화면 공유를 지원하고, Codex의 음성과 dot 통화도 이 모델이 맡습니다. 새 목소리 15개(영어 영국·인도·호주·아일랜드, 이집트 아랍어, 중국어 보통화, 스페인어, 터키어)가 더해져 **41개 목소리·11개 언어**.
- API: GPT-Live-1.2(풀듀플렉스 영상 포함) 공개, 터키어·중국어·스페인어·한국어·이집트 아랍어·인도 영어로 새 목소리 10개 → **API 목소리 40개**. 대화 속도 조절용 `speech_eagerness` 파라미터 추가.
- 평가 [벤더 주장]: 영상 벤치마크 5개 중 4개에서 제시된 다른 모델보다 높거나 동률, 음성 벤치마크 5개 중 4개에서 최고. 파트너 인용: Fin(음성 생성 환각이 GPT-Live-1.1 대비 "한 자릿수 배" 감소, 응답 신뢰도 약 20% 개선), HubSpot(음성 요청 80건 중 79건을 CRM 에이전트 Breeze로 위임), Sable(라이브 브라우저 클릭 타이밍 94%), noon(중단·정정 처리와 아랍어 숫자 정확도) [[9]](#ref-9).
- 시스템 카드 논란은 9번 섹션에서 정리합니다. OpenAI는 12-18에 **ChatGPT 응답 형식 "Intelligent UI"** 의 제작기(Markdown·JSX·JavaScript를 서버측 컴파일러·클라이언트 런타임·플랫폼 네이티브 렌더러로 처리, 2차 보도에 따르면 10월부터 모든 ChatGPT 응답에 적용) [[11]](#ref-11) [[82]](#ref-82)와 **ChatGPT for Marketing**(Marketing 플러그인, 도구 연결·브랜드 자산 활용) [[12]](#ref-12)도 함께 공개했습니다.

**Thinking Machines — Inkling Interaction 프리뷰(12-17)** [사실] [[15]](#ref-15) [[16]](#ref-16)

- **상시 켜진 실시간 상호작용 모델.** 보고·듣고·말하면서 언제 끼어들고 언제 가만히 있을지 스스로 정하고, **병렬 디코딩의 fork 브랜치**로 에이전트 작업을 메인 스트림과 동시에 돌린 뒤 결과를 다시 합칩니다. 이른바 "모델이 곧 실시간 하네스"입니다.
- 접근: 미국 18세 이상(결제수단 검증) 무료 플레이그라운드, 하루 최대 15세션·세션당 최대 6분. 플레이그라운드의 백엔드 모델은 **Inkling 2 Small**(594B 총 파라미터, low reasoning effort). 개발자용 **Interaction API**는 디자인 파트너 프리뷰·대기자 명단.
- 제약을 먼저 적었습니다: 도구 호출은 의도가 분명해도 보통 말이 끝날 때까지 기다리고, 의존 도구가 수십 번 이어지는 복합 체인은 백엔드 모델이 필요하며, 플레이그라운드 프레임 레이트는 **1 FPS**, 흐릿한 글자는 환각할 수 있습니다. **MCP 도구 호출은 보안상 API에서만** 됩니다.
- [추론] GPT-Live-1.2(모델에 영상 내장)·Inkling Interaction(모델=하네스)·Grok Bot(CarPlay)이 같은 날 겹쳤습니다. 실시간 AI의 경쟁 축이 음질에서 **"얼마나 자주 도구를 부르며 대화를 끊지 않는가"** 로 넘어가고 있습니다.

**Grok — 빌드·봇 업데이트** [사실] [[17]](#ref-17) [[18]](#ref-18) [[19]](#ref-19)

- **Grok Build(12-17):** Cloud Agents가 **macOS VM(베타)** 을 받아 Xcode·iOS 시뮬레이터가 미리 깔린 환경에서 iOS 빌드·테스트·스크린샷까지 하고 PR을 냅니다. Linux 클라우드 에이전트는 **중첩 가상화**로 Android 에뮬레이터를 돌립니다(QEMU·Firecracker·Kata Containers도 가능).
- **Grok Bot(12-18):** iPhone 앱 1.32.0으로 **Apple CarPlay** 지원(운전 중 AI 에이전트에게 통화). 데스크톱 1.13.1은 답장 읽어 주기, 스킬 파일 보관, Teams 채널 수신 등.

**확인하면서 걸러낸 것**

- **GPT-6.3 Astra**는 12-11 발표입니다(어제 이전 소식). 12-18자 일부 종합 매체가 다시 올렸지만 새 릴리스가 아닙니다 [[83]](#ref-83).
- Mistral 5 Nano·Flash(12-17), Meta Muse Realtime Voice(12-17), Anthropic Claude Conjectures(12-17)는 어제 정리한 그대로입니다.
- **Qwen·DeepSeek·Kimi 등 중국계 신모델**은 이번 조사에서 12-18 1차 발표를 확인하지 못했습니다 [미확인].

## 2. 에이전트 프레임워크 (ADK · LangGraph · CrewAI · 코딩 에이전트)

**Google ADK Python v1.40.0(12-18 01:52 UTC) — 보안 강화 대거** [사실] [[22]](#ref-22)

- **YAML 에이전트 설정 잠금:** `yaml`·`ruamel` 역직렬화 진입점, 내부 ADK 토글, 핵심 의존성 실행 가젯, 비공개 내장 도구 이름을 설정에서 차단.
- **SSRF 보호 추가:** `RestApiTool`, `OpenAPIToolset`, `APIHubToolset`, `ApplicationIntegrationToolset`, `load_web_page`, `ComputerUseToolset`에 호스트·IP 검증, IP 피닝, 리다이렉트 차단, `allow_private_network_access` 옵트인.
- **데이터 계층 가드:** BigQuery SQL 인젝션 가드(`detect_anomalies` `target_data` 서브쿼리 검증 포함)와 `WriteMode.PROTECTED`의 세션 임시 데이터셋 격리, Spanner `database_id` 문법 검증, `ExecuteBashTool` 허용 목록을 셸 토큰 단위로.
- **그 밖에:** 레거시 v0 `events.actions` 언피클 허용 목록, LiteLLM 프록시 파일 업로드가 프록시 엔드포인트 밖으로 못 나가게(모르면 실패), CLI의 `app_name`·Dockerfile 값 개행 검증 및 `RUN`/`CMD` exec 형식 렌더링, `authlib>=1.9.1`·`opentelemetry-api/sdk<=1.45.2`.
- 기능으로는 ADK 세션 ID를 `x-litellm-session-id`로 전달, Gemini 1.x/2+ 모델 ID 분기 제거, Gemini 4+에 `ThinkingLevel.HIGH/MEDIUM` 전달, Gemini 3+ 서버측 내장 도구+함수 도구 조합, 무버전 Gemini 모델명 처리, `StaticPool` SQLite 동시 롤백 방지.

**다른 프레임워크 릴리스** [사실]

- **Claude Code v2.1.353(12-18 20:34 UTC) [[26]](#ref-26):** **"MCP 서버가 제공하는 스킬" 정식 출시(GA)**. `claude -p --output-format json`에 `earlier_results` 추가, `ctrl+x d`로 차단된 사이트·명령을 거부하고 다음 프롬프트로, Ghostty·kitty 전체 화면에 이미지 썸네일·링크 툴팁, Opus 4.1 은퇴 경고(Bedrock 2027-01-08, Vertex는 2026-09-14 이미 은퇴), `claude doctor`에 Claude in Chrome 정책·샌드박스 경로 경고, Mods `$.mcp.call`에 `{ asApp: true }`(앱 전용 MCP 도구 호출). 수정으로 2.1.352의 관리형 `sandbox: false` 회귀, `find -prune -delete` 거부, `/rewind` 파일 덮어쓰기, sandbox HTTPS 다운로드 잘림 등.
- **LangGraph 1.3.5 + langgraph-prebuilt 1.2.0(12-18 16:06~16:12 UTC) [[23]](#ref-23):** prebuilt에서 ToolNode가 도구를 실행할 때 쓰는 도구 호출 이름을 config에 남기는 변경(#10192)이 들어간 소규모 릴리스.
- **CrewAI 1.15.53(12-18 18:13 UTC) [[24]](#ref-24):** openpyxl·pdfplumber 옵션 지원, `instructor`를 litellm extra로 이동, 대화형 체크포인트를 대화로 재개, markdown 목록 복구 시 서명·소수값 보존, WebPageLoader 숨김 콘텐츠 제외, YouTube Shorts·라이브 URL 허용, 훈련 아티팩트 pickle→JSON 교체 등.
- **OpenAI Agents SDK v0.28.0(12-18 17:02 UTC) [[25]](#ref-25):** 타입드 A2A 클라이언트(선택), VoicePipeline 합성 한도, 스트리밍 실행에서 모델·가드레일 실패 식별, **통합이 트레이스 프로세서를 조회·제거**, **MCP 만료된 Streamable HTTP 세션 옵트인 갱신**, **에이전트별 로컬 MCP 도구 승인**. 수정에는 재개 시 셸·패치 도구 승인 재검사, 호스트 자격증명을 도구 환경 밖으로 유지, 샌드박스 setuid/setgid 제거, Windows 정션 검사, 파이프 거부, 호스팅 MCP 자격증명 로그 마스킹, 스트림 체크포인트 초기 입력 가드레일 누락 거부 등 포함.
- **Codex:** 12-18에는 0.180.0 알파 4개(alpha.4·5·7·8)만 올라왔고 안정판 최신은 12-17의 **0.179.0** 그대로입니다 [[27]](#ref-27).

**Anthropic Claude 앱·Claude Code(12-18)** [사실] [[21]](#ref-21) [[28]](#ref-28) [[29]](#ref-29) [[30]](#ref-30)

- **자체 호스팅 Agent Proxy for Claude Code 베타:** 자체 호스팅 러너의 세션이 내부 API·도구를 쓸 때 서비스 자격증명을 세션에 주지 않고, 네트워크 안의 Linux 프록시가 Anthropic 서버와 요청을 확인한 뒤 허용된 요청에만 자격증명을 붙입니다. 다만 요청 세부정보(쿠키·API 키 포함 가능) 일부는 Anthropic에 도달합니다. 팀·엔터프라이즈 대상, Claude Tag 필요.
- **브라우저 작업 보안:** PIN·API 키를 채팅 대신 **보안 양식**에 입력(Pro·Max·Ultra·일부 팀/엔터프라이즈) [[29]](#ref-29), 저장된 로그인으로 브라우저 작업 재로그인(클라우드 브라우저) [[31]](#ref-31), Team 플랜에서 **2단계 인증 코드 찾기**(사용자 OK 후 채우기, Enterprise는 2027-01-19 기본 켜짐), **Project tags GA**(엔터프라이즈 비용을 태그별로).
- 12-17 GA 묶음: Claude Sheets·Whiteboards·Motion, Claude Data 인증 쿼리·라이브 공유. Smart Reports MCP 베타(엔터프라이즈 관리자가 Claude 사용 현황을 채팅으로 질문). 12-18에는 2027-02-16 자동 모드 변경 안내도 올라왔습니다 [[21]](#ref-21).

## 3. Kubernetes (v1.38 후속 · GKE)

**신규 릴리스 없음** [사실·부재] [[32]](#ref-32) [[34]](#ref-34): 최신은 여전히 **v1.38.0**(12-16 16:26 UTC)이고 1.38 패치 릴리스는 없습니다. GKE 릴리스 노트 최신도 **12-16**(2026-R54)로 12-17·18 항목이 없습니다.

**K8s 공식 블로그 — "Workload-Aware Scheduling Core Is Now Beta"(12-17)** [사실] [[33]](#ref-33)

| 영역 | KEP | v1.38 단계 | 피처 게이트 | v1.37 대비 |
| --- | --- | --- | --- | --- |
| Gang scheduling, Workload·PodGroup API | KEP-4671 | Beta 유지 | `GenericWorkload` | Beta 유지 |
| 워크로드 인식 선점 | KEP-5710 | Beta 유지 | `GenericWorkload` | PodGroup `preemptionPolicy` Beta 합류 |
| 토폴로지 인식 스케줄링 | KEP-5732 | **Alpha→Beta** | `TopologyAwareWorkloadScheduling` | 승격 |
| CompositePodGroup API | KEP-6012 | **Alpha→Beta** | `CompositePodGroup` | `v1beta1`로 서빙 |
| 컨트롤러 통합 API | KEP-6089 | **Alpha→Beta** | 없음 | 빌딩 블록 `scheduling.k8s.io/v1` |
| Job 컨트롤러 통합 | KEP-5547 | **Alpha→Beta** | `WorkloadWithJob` | 승격 |
| Deployment 컨트롤러 통합 | KEP-6276 | **Alpha 신규** | `WorkloadWithDeployment` | 신규 |

- **모든 피처 게이트와 `scheduling.k8s.io/v1beta1` API 그룹은 기본 비활성화**입니다. 원래 GA까지 올리려던 계획은 선점 작업이 남아 Beta 유지, GA 목표는 v1.39로 미뤄졌습니다.
- **`PlacementFeasible`이 설정 가능한 확장점이 됐습니다.** GangScheduling 플러그인은 더 이상 `Permit`을 구현하지 않고 `PreEnqueue`와 `PlacementFeasible`로 동작합니다. PodGroup 실패 시 Pod마다 반복하지 않고 PodGroup의 `PodGroupInitiallyScheduled` 조건에 한 번에 적으며, 도달한 minCount 근접도 함께 표시합니다.
- [추론] AI/ML 학습·배치의 "전부 아니면 전무" 스케줄링이 컨트롤러(Job→Deployment)까지 공통 언어로 내려오는 중입니다. Kueue·Karpenter 조합으로 큰 잡을 돌리는 팀이라면 v1.39 GA 전에 Beta 피처 게이트를 켜서 실패 이유가 읽히는지부터 확인해 볼 만합니다.

## 4. 보안 (KEV 10건 · Node CVE · LiteLLM · VMware)

**CISA KEV — 12-18 하루 10건, catalogVersion 2026.12.18(1,861건 표기)** [사실] [[35]](#ref-35) [[36]](#ref-36)

CISA 피드의 `catalogVersion`은 **2026.12.18**, `dateReleased`는 2026-12-18 19:46 UTC, `count`는 **1,861**입니다. 피드에 `dateAdded` 2026-12-18로 들어온 항목은 **10건**(Mitel 8, Acronis 2)입니다. 전날 글의 1,853건에 10건을 더하면 1,863이 되는데 피드 표기는 1,861이라, 그 사이 2건이 카탈로그에서 빠졌을 가능성이 있습니다 [추론·삭제 내역 미확인].

| CVE | 대상 | 성격(CVSS) | 마감·비고 |
| --- | --- | --- | --- |
| **CVE-2026-146868** | Mitel MiCollab·MiVoice Business SVI | MiCollab Client Service의 위험한 파일 업로드 → 웹 서버 권한 코드 실행 (**9.9**) | 12-21, **포렌식 트리아지 필수** |
| **CVE-2026-146888** | Mitel MiCollab | AWV 컴포넌트 명령 인젝션. 활성 회의 식별자를 아는 **무인증** 공격자 원격 명령 실행 (**9.0**) | 12-21, 트리아지 |
| **CVE-2026-146879** | Mitel MiCollab | AWV 하드코딩 서비스 계정 자격증명(6.5) | 12-21, 트리아지 없음 |
| **CVE-2026-146859** | Mitel MiCollab | AWV 명령 인젝션, 관리자 권한 인증 공격자 (7.2) | 12-21, 트리아지 |
| **CVE-2026-146857** | Mitel MiCollab | AWV SQL 인젝션 → OS 명령 실행 (7.2) | 12-21, 트리아지 |
| **CVE-2026-155117** | Mitel MiCollab | NPM 비신뢰 검색 경로, 로컬 권한 상승 (7.8) | 12-21, 트리아지 |
| **CVE-2026-155111** | Mitel MiCollab | AWV 안전하지 않은 웹 서버 기본값 → 사전 배치 콘텐츠 실행, 무인증 (8.1) | 12-21, 트리아지 |
| **CVE-2026-155112** | Mitel MiCollab | AWV 명령 인젝션, 인증 공격자 (8.8) | 12-21, 트리아지 |
| **CVE-2026-152070** | Acronis Backup plugin for cPanel & WHM | 시스템 로그 수집 권한 검사 누락 → 로컬 권한 상승 (8.8, CWE-863) | 2027-01-01 |
| **CVE-2026-152079** | Acronis Backup plugin for cPanel & WHM | OS 명령 인젝션 → 로컬 권한 상승 (8.8, CWE-78) | 2027-01-01 |

- **Mitel(MISA-2026-0015 Rev 3.0, 12-17 갱신) [[37]](#ref-37):** Mitel이 위 8건의 **실제 악용을 확인**했습니다. 접근 가능 기준은 **MiCollab 10.3(10.3.0.18) 이하 → 10.3 HF1(10.3.0.105) 이상**, **MiVB SVI R2.1.0.9-5 이하 → R2.1.0.9-6 이상**입니다. 권고에는 악용 미확인 취약점이 더 있어(CVE-2026-155121·155120 10.0, CVE-2026-155119 9.8, CVE-2026-155114 9.1 등) HF1 업그레이드와 하드닝 스크립트·설정 지침을 함께 적용해야 합니다.
- **Acronis(UPD-2612-a721-d5bc) [[38]](#ref-38) [[39]](#ref-39):** 1.9.3 HF5(빌드 **1.9.3.1039**)가 고위 5건·중위 1건을 수정합니다. 1.9.3이면 즉시 1.9.3.1039로, **1.9.4를 쓰는 중이면 고정 빌드가 준비될 때까지 1.9.3으로 다운그레이드**하라는 안내입니다. 업데이트 후 **보호 계획의 예상치 못한 변경·알 수 없는 사전/사후 명령**을 확인하고, 침해 의심 시 API 클라이언트 자격증명을 교체하라고 명시합니다.
- **그날의 다른 고위험 패치** [[40]](#ref-40) [[42]](#ref-42) [[49]](#ref-49):
  - **VMware VMSA-2026-0012(12-17, 13건):** **CVE-2026-149556(CVSS 9.3)** SVGA 가상 그래픽 어댑터 힙 OOB로, 3D 가속이 켜진 VM에서 호스트 코드 실행이 가능합니다(Broadcom FAQ가 **VM escape**로 표현; 3D 그래픽 비활성화가 완화책). CVE-2026-149557(9.3, 9PFS 공유 폴더), CVE-2026-149558(9.3, VMXNET3), CVE-2026-149568(8.8, 악성 링크), CVE-2026-149565(8.8, vCenter SMB 백업 명령 인젝션), CVE-2026-149559(8.1, HGFS reparse point)도 포함. 악용 보고는 없고 vCenter 9.0 패치는 보류 중입니다 [[41]](#ref-41).
  - **SonicWall SMA 1000(SNWLID-2026-0024, 12-17):** CVE-2026-152654(CVSS 9.8). 관리 콘솔 REST API 인증 우회로, 12.4.3-03670 이하가 대상이고 **12.4.3-04052**에서 수정. SonicWall은 **공격 시도 정황**을 보고했지만 고객 시스템 침해는 미확인입니다. **발견자는 Anthropic Defense Threats의 Vlad Stolyarov**입니다 [[42]](#ref-42) [[43]](#ref-43).
  - **ServiceNow(12-17):** CVE-2026-138442 **치명**. ServiceNow AI Platform의 샌드박스 이탈로 무인증 사용자가 스크립트 샌드박스를 우회해 코드를 실행할 수 있고, 수정 전 **제한적 악용이 탐지**됐습니다. XSS(CVE-2026-129922, 고위)와 접근 제어(CVE-2026-133518, 중위)도 함께 패치됐습니다 [[49]](#ref-49).

**Node.js CVE-2026-143945 — `JSON.parse()` 메모리 손상(치명, CVSS 9.8)** [사실] [[47]](#ref-47) [[48]](#ref-48)

- Node.js 26.x에 번들된 **V8 14.6** 파서가 깊게 중첩된 잘못된 JSON 문서를 거부할 때 내부 상태를 정리하지 않아 **use-after-free**가 생깁니다. `SyntaxError`는 정상적으로 던져지지만 프로세스 메모리는 이미 손상된 상태이고, `try/catch`나 프레임워크의 JSON 바디 파서로도 막지 못합니다.
- 영향: 프로세스 크래시(DoS)와, Node.js 팀이 **공식 26.15.0 바이너리 + 최소 HTTP 앱에서 재현한 원격 코드 실행**. RCE 조건은 ① 파싱한 JSON을 응답에 그대로 돌려주는 엔드포인트 ② 공격이 맞춰진 정확한 바이너리 ③ 리버스 프록시 없이 직접 연결(nginx 뒤에서는 보고된 익스플로잇 실패). 다만 크래시는 조건 없이 가능합니다.
- 범위: **Node.js 26.0.0~26.15.0**, **27 알파는 27.0.0-alpha.0.3.0까지**. 수정은 **26.15.1**·**27.0.0-alpha.0.4.0**. **24·22는 영향 없음.** 26.15.1은 12-17 정규 릴리스로 나왔고 통지가 뒤늦게 붙었습니다(공휴일 직전 금요일 패치를 피하는 관례를 깬 이유는 치명 등급이라서). 보고자는 Tyler Nighswander, **Claude와 Anthropic Research와 협업**이라고 명시돼 있습니다 [[47]](#ref-47).

**LiteLLM 프록시 5건 — 가상 키 하나로 관리자 장악(최고 9.9)** [사실] [[44]](#ref-44) [[45]](#ref-45) [[46]](#ref-46)

- **GHSA-6g5v-v6mm-qqfv(치명 9.9):** 대소문자가 섞인 form `Content-Type` 헤더를 쓰면 인증 단계는 빈 바디를, 핸들러는 같은 바디를 JSON으로 읽어 요청 필드 검사를 우회합니다. **아무 가상 키나 가진 호출자**가 프로바이더 요청을 공격자 주소로 돌려 해당 모델의 프로바이더 API 키를 받고, 내부 호스트 조회·환경변수(마스터 키, DB URL, 클라우드 자격증명) 열람까지 가능합니다.
- **GHSA-pr9m-xfj5-j534(치명 9.8):** 실패한 인증 경로의 spend 로그 쿼리 인젝션으로 **무인증** `proxy_admin` 생성. **GHSA-w3rf-r5cc-8jcg(고위 8.8):** 인증된 spend 로그 인젝션으로 `proxy_admin` → `custom_code` 가드레일 샌드박스 이탈 → 컨테이너 내 명령 실행(마스터 키·salt 키·DB URL·프로바이더 자격증명 노출). **GHSA-9wxp-g93x-vmcv(고위 8.2):** 거부된 요청의 가드레일 비용을 조작해 spend를 부풀려 `max_budget`을 소진(모든 키, 마스터 키까지 차단). **GHSA-p8hg-wgxh-3m7x(고위 7.5):** OAuth MCP 서버의 디스커버리 문서에서 읽은 토큰·등록 엔드포인트를 검증 없이 사용해, 무인증 OAuth 라우트로 내부·클라우드 메타데이터 주소에 요청을 보내고 응답을 받을 수 있습니다.
- 수정: **1.108.33, 1.112.9, 1.113.7, 1.114.1**(무키 경로는 더 이른 1.108.21·1.111.1에서 닫힘). **1.114.0도 영향 범위**라 1.114.1이어야 합니다. CVE 번호는 없고, 악용 여부도 권고에 없습니다. 임시 완화: `disable_spend_logs`·`disable_error_logs`, `custom_code` 가드레일 비활성화, MCP OAuth 엔드포인트 명시 또는 `user_url_allowed_hosts` 설정.

**GitHub 보안·공급망 업데이트(12-18)** [사실] [[50]](#ref-50) [[51]](#ref-51) [[52]](#ref-52) [[53]](#ref-53)

- **AI Scan, 약한·고전 암호 탐지(공개 프리뷰):** 코드 스캐닝에서 약한 암호 사용과 PQC 전환 검토가 필요한 고전 암호를 플래그하고 수정 방향을 제시합니다. AI Scan 사용 저장소에는 기본 켜짐.
- **GitHub Apps의 Actions 워크플로 자격증명 신뢰(공개 프리뷰):** 워크플로 OIDC 토큰을 페더레이션 자격증명으로 교환해 앱 설치 토큰을 받습니다. 정적 개인키를 Actions 시크릿에서 뺄 수 있고, 앱당 정책 최대 10개(워크플로 파일·저장소·브랜치·이벤트 단위).
- **Istio PQC 업데이트(CNCF, 12-18):** NSA 권고(12월 초)를 받아 Istio 1.32+는 **X25519MLKEM768 하이브리드 키 교환을 모든 TLS에 기본**으로 씁니다. 메시 mTLS에는 곡선 설정이 없어 PQC 컴플라이언스 정책으로만 고전 곡선을 뺄 수 있고(비Istio 클라이언트가 깨질 수 있음), 1.26+는 게이트웨이에 `meshConfig.tlsDefaults.ecdhCurves`로 추가합니다. 권고 일정: **2027년 1월까지** `X25519MLKEM768, P-384`로 축소, 이후 서명·인증서를 PQC로 [[50]](#ref-50).

## 5. CSP (AWS · GCP · Azure)

**AWS — 12-18(UTC) 하루 중 실무 영향 큰 것** [사실] [[54]](#ref-54)

- **Aurora DSQL three-active 멀티리전 클러스터 피어링 [[55]](#ref-55):** 3개 리전이 각자 엔드포인트와 전체 데이터 사본을 갖고, 모두 한 개의 강력 일관성 DB에 읽고 씁니다. 기존에는 피어 2개 + 쓰기 없이 암호화 트랜잭션 로그만 두는 witness 리전이었습니다. 클러스터 생성 시 토폴로지를 선택합니다.
- **Aurora DSQL PostgreSQL 트리거 [[56]](#ref-56):** PL/pgSQL 트리거(BEFORE/AFTER, 행·문 단위, 뷰의 INSTEAD OF, WHEN 조건, UPDATE OF 컬럼 목록, 전이 테이블, 지연 제약 트리거)를 지원합니다.
- **Lambda durable functions 일괄 중지 [[57]](#ref-57):** `StopDurableExecutionsByFunction` API로 최대 1년까지 도는 다단계·AI 워크플로 실행을 한 번에 중지합니다.
- **Control Tower AFT 1.25.0 [[58]](#ref-58):** **AWS 유럽 주권 클라우드**에서 사용 가능, 새 계정마다 설정한 VPC 자동 생성, 컨트롤만 있고 베이스라인 없는 OU에 계정 공급, 공급망 보안 개선.
- **Bedrock, 서울 리전에서 Claude Opus 5.5 인리전 추론 [[59]](#ref-59):** 금융·의료·공공이 추론과 데이터를 국내에 두고 Opus 5.5를 쓸 수 있습니다.
- **WAF, 익명화 소스 IP 세분화 라벨 [[60]](#ref-60):** 주거용 프록시·오픈 프록시·VPN·Tor 노드와 식별 가능한 프로바이더 이름을 자동 라벨링. 관리형 룰 그룹 없이 커스텀 룰에서 로그인·결제 경로 레이트 리밋, VPN 챌린지 등에 활용.
- **SageMaker AI Inference Recommendations 수치 목표 [[61]](#ref-61):** p90 종단간 지연 8,500ms 이하, 초당 20요청 이상, 출력 1M 토큰당 $1.00 이하 같은 목표를 입력하면 조건을 만족하는 벤치마크 구성과 비용을 보여 줍니다.
- 그 밖에 **SES Domain Connect 자동 도메인 검증 [[62]](#ref-62)**, **RDS for Oracle 12월 MRP**(19c·26ai, Oracle 12월 CSPU 포함, CVE-2026-127506~127508) [[63]](#ref-63), **Apache Iceberg 머티리얼라이즈드 뷰**(SQL로 데이터레이크 파이프라인 구축, 질의 최대 9배 빠름 [벤더 주장]) [[64]](#ref-64), EC2 G7 추가 리전(서울·도쿄 포함)·GovCloud US-West, Clean Rooms PySpark 32 vCPU·244GB 워커, Connect Global Resiliency 콜백 이동, RDS for Db2 12.1 업그레이드, VPC IPAM 정책의 NLB 지원, AWS Interconnect last mile 파트너 검색(출시 시 Megaport).
- [추론] AWS의 중심은 **DSQL**입니다. three-active 피어링과 트리거로 DSQL이 "리전 간 일관성 있는 서버리스 SQL"에서 쓰기 중심 OLTP 대체재로 한 칸 올라갔고, 트리거는 기존 Postgres 앱의 이관 장벽 중 흔한 항목입니다.

**GCP — 12-18 릴리스 노트** [사실] [[65]](#ref-65)

- **Gemini Helium GA(선택 리전, 검증된 엔터프라이즈)** 및 **Gemini Enterprise Agent Platform — CEL 정책 미리보기:** 자연어 대신 Common Expression Language 식으로 **MCP 도구 호출 인자마다 결정적 허용·거부**를 판정합니다(임계값·허용목록·형식 검사). 드라이런 지원. **CodeMender의 Gemini Helium 프리뷰**(2027-01-12부터 캐시 쓰기 과금).
- **Apigee X: 호스트명 하나에 MCP 서버 여러 개** [[66]](#ref-66): 서버별 basepath로 나누고, 각자 OpenAPI 스펙·정책·도구 카탈로그를 갖습니다. 기존 `/mcp` 프록시는 변경 없이 계속 동작합니다.
- **AI Hypercomputer·Compute Engine Flex-start 프리뷰:** GPU 머신 유형·리전별 실시간 자원 가용성과 예상 대기 시간을 VM 생성 전에 확인.
- **Agent Assist 라이브 채팅 번역 GA**, Cloud Run 워커 풀의 Serverless VPC Access 커넥터 송신 GA, Batch 디스크 오버라이드(인스턴스 유연성 확대), BigQuery·Dataform 리니지 보고가 기본 꺼짐(파이프라인 `workflow_settings.yaml`의 `lineage.enabled: true`).
- **Cloud Service Mesh 패치:** 1.32.1-asm.4(Envoy v1.40.3-dev), 1.31.3-asm.39, 1.30.7-asm.39, 1.29.10-asm.35. 플랫폼 CVE(GHSA-9437-hqf7-89h4 고위 8.6, CVE-2026-149763·150135·102010 중위 등)를 포함합니다.
- **Gemini Notebook for business** 채팅 세션이 Gemini 3.5 Flash로, **GDC 소프트웨어 전용(VMware·베어메탈) 1.35.800-gke.347**(containerd 2.2→2.3, K8s v1.35.12-gke.100), Managed Service for Apache Spark 쿼리 단위 오토튜닝 미리보기, NCC 하이브리드 스포크 필터 IPv6 동적 라우트 GA, Cloud Network Insights 오프라인 모니터링 포인트 재생성.

**Azure — 12-18(UTC) 1건** [사실] [[67]](#ref-67) [[68]](#ref-68)

- **Azure Databricks Private network gateway GA(12-18 18:22 UTC):** Azure Databricks 서버리스 컴퓨트를 고객 VNet과 그에 연결된 네트워크의 리소스에 **단일 관리형 게이트웨이**로 연결합니다.
- [추론] 12-17의 SqlClient AI Skill·NSP 서비스 태그·PG 탄력적 클러스터 CDC에 이어 이번 주 Azure의 흐름은 "에이전트가 쓸 도구와 서버리스의 사설 연결"입니다.

## 6. 언어 (Node · Java/Spring · Python · Go · Rust)

- **Node.js v26.15.1 LTS(12-17) — 사실상 보안 릴리스** [사실] [[47]](#ref-47) [[69]](#ref-69) [[75]](#ref-75): 어제 "26.15.0 이후 첫 패치"로 적었던 릴리스가 **CVE-2026-143945(치명)** 수정입니다. 26.x 전 버전과 27 알파 alpha.0.3.0까지 영향, **24·22는 영향 없음**, 27 알파는 alpha.0.4.0에서 수정. 26.15.1 이상으로 올리고 모든 Node 프로세스(컨테이너 포함)를 재시작해야 합니다. 최신 목록은 v26.15.1(12-17)·v27.0.0-alpha.0.4.0(12-17) 그대로입니다.
- **Spring Boot 4.0.11 — 4.0 라인 버그 픽스(12-18 UTC) [[70]](#ref-70)**: GitHub 릴리스 페이지 기준 4.2.1·4.1.4·4.0.11 세 태그가 12-18 09:47~09:49 UTC에 함께 표시됐습니다. 어제 정리한 4.2.1·4.1.4는 12-17 발표분이고, 새로 확인되는 것은 **4.0.11**입니다 [[70]](#ref-70) [[71]](#ref-71) [[72]](#ref-72).
  - 4.0.11 주요 수정: **PEM 인증서로 만든 키스토어에 `server.ssl.key-store-password`가 잘못 적용되던 문제**, config tree·빌드팩 값의 잘못된 문자셋 디코딩, `logging.file.path`의 비ASCII 문자 손상, reactive Jetty·SSL에서 `server.jetty.max-connections` 무효, Docker Compose 포트 매핑 오선택·이미지 이름 검증(이중 문자), MongoDB·MySQL·ClickHouse 연결 문자열 인코딩, Hibernate auto-commit 판단에 주 DataSource 사용, 4.0에서 이름이 바뀐 속성 마이그레이터 누락, `JarUrlClassLoader` 성능 저하 등.
  - **4.1.4 주의 항목 [[71]](#ref-71):** **gRPC reflection이 기본 비활성**으로 바뀌었습니다(`spring.grpc.server.reflection.enabled=true` 필요). 같은 계열 수정에 **OpenTelemetry timeout 0에서 long overflow ArithmeticException** 포함.
- **Python 3.16.0a3**(12-15, 다음 알파 2027-01-12), **Go 1.27.5**(1.26.12 병행) [[73]](#ref-73), **Rust 1.100.1**(11-27) [[74]](#ref-74) 그대로.
- [추론] 이번 주말 실무 체크리스트는 **Node 24·22 여부와 관계없이 26 기반 컨테이너·서드파티 이미지의 Node 버전 확인**(빌드팩·번들 도구 포함), Spring은 4.1.x로 올릴 때 gRPC reflection 설정, 4.0.x는 4.0.11로 패치입니다.

## 7. 인프라 & Linux

- **커널 신규 릴리스 없음** [사실·부재] [[76]](#ref-76): mainline **7.4-rc7**, stable **7.3.9**, longterm **6.18.68·6.12.122·6.6.165·6.1.195·5.15.227·5.10.276**, linux-next 최신은 **next-20261218**입니다.
- **Docker Engine v29.10.2**(12-10) [[79]](#ref-79), **containerd v2.4.3**(12-03) [[80]](#ref-80), **Terraform v1.17.3**(12-02) [[81]](#ref-81) 그대로. GKE 릴리스 노트에도 12-17·18 항목이 없어 COS 새 이미지도 없습니다 [[34]](#ref-34).
- **OpenTofu 1.13.12·1.12.14(12-17 14:19 UTC) — 보안 릴리스** [사실] [[77]](#ref-77) [[78]](#ref-78): 릴리스 노트에 해결된 보안 권고로 **GHSA-6v8p-grxf-g7q5**(보통 — 모듈 설치 중 제3자 모듈이 디스크의 임의 파일 내용을 읽어 전송할 수 있음), **CVE-2026-88922·CVE-2026-19585**, **CVE-2026-97053**이 적혀 있습니다. 1.13.x는 2027-08-01까지 지원됩니다.
- **CNCF 12-18**은 Istio PQC 업데이트입니다(4번 섹션) [[50]](#ref-50).
- [추론] 인프라 계층의 이번 주제는 커널이 아니라 **암호 전환과 IaC 공급망**입니다. Istio는 2027년 1월까지 고전 곡선을 빼라고 안내하고, OpenTofu는 `tofu init`이 밟는 모듈 다운로드 경로를 막았습니다. PQC 전환표와 IaC 모듈 버전 고정을 같은 분기 계획에 넣어 둘 만합니다.

## 8. [특집] 같은 날 나온 두 "저비용" 모델 — Gemini Helium은 클라우드로, Muse Glimmer 1.5는 노트북으로

12-18 하루에 비용을 낮추는 두 모델이 정반대 방향으로 나왔습니다. 하나는 클라우드 API에서 토큰 단가와 토큰 수를 줄이고, 다른 하나는 클라우드 호출 자체를 없앱니다.

**① 숫자 비교** [사실] [[1]](#ref-1) [[5]](#ref-5) [[6]](#ref-6) [[8]](#ref-8)

| | Gemini Helium (Google) | Muse Glimmer 1.5 (Meta) |
| --- | --- | --- |
| 놓인 자리 | Gemini API·AI Studio·Antigravity·Gemini 앱·검색 | 맥·PC의 소비자 GPU 1장, 오프라인 가능 |
| 크기·가중치 | 비공개 | 약 29.6B dense + 비전 인코더, **Apache 2.0** |
| 가격 | 입력 $1.50 · 출력 $7.50/1M (캐시 입력 $0.075는 2차) | 다운로드 무료(클라우드 API 미제공은 2차) |
| 컨텍스트 | 1M 토큰 | 1M+ 토큰(INT4·NVFP4 + 4-bit KV로 32GB RAM) |
| 토큰 효율 | 기본 thinking에서 Hydrogen과 동점, 출력 토큰 40%+ 절감 [벤더] | AA 지수 34를 출력 토큰 88.65M으로 [벤더·AA v5.0.2] |
| 지능 지표 | AA v5.1 **55**(xhigh) [벤더] | AA v5.1 **31**(xhigh, 40B 이하 최고) [2차] |
| 약점으로 지적된 것 | AA-Omniscience 18%(xhigh), low 30%, minimal 59% [2차] | AA-Omniscience 정확도 28%→21%, 거절 덕에 환각률 84%→34% [2차] |

**② "토큰당 단가"에서 "과제당 토큰 수"로** [추론]

- Helium의 40%·20~30%·2배는 모두 **같은 일을 하면서 토큰을 덜 쓰고 덜 되돌린다**는 주장입니다. 단가($1.50/$7.50)는 Hydrogen과 같게 두고 **출력 토큰 수와 재시도**로 비용을 줄인 설계이고, Code Arena WebDev에서 "상위 10개 중 가장 빠른 모델"을 내세우는 것도 같은 맥락입니다 [[1]](#ref-1).
- Glimmer 1.5는 **누구와 비교해도 30B**입니다. 4-bit KV로 32GB에서 1M 컨텍스트를 열고, DFlash-2 추론 디코딩과 양자화 인식 증류로 노트북 속도를 끌어올렸습니다 [[5]](#ref-5) [[6]](#ref-6). 대가는 지식 폭입니다. 2차 정리는 이 모델의 약점을 "knowledge"로 꼽으며 AA-Omniscience 정확도가 내려갔다고 적었습니다 [[8]](#ref-8).
- 두 모델은 이번 주의 다른 발표와 맞물립니다. 12-17 Mistral 5 Nano(95B 중 7B 활성, 단일 H100)는 **사내 서버**를, Glimmer 1.5는 **노트북**을, Helium은 **병렬 서브에이전트 10~25개를 굴리는 클라우드**를 겨냥합니다. 같은 날 Thinking Machines Inkling Interaction은 필요할 때만 백엔드 대형 모델로 넘기는 구조를 내놨습니다 [[15]](#ref-15). "어느 모델이 똑똑한가"보다 **"어떤 판단을 어디서 싸게 끝내는가"** 로 라우팅 레이어가 분리되는 흐름입니다.
- 실무 판단 기준 [추론]: ① 작업 부피가 크고 지식 정확도가 중요하면 Helium xhigh(또는 상위 모델과의 라우팅), ② 고객 데이터가 기기 밖으로 못 나가거나 오프라인이면 Glimmer 1.5, ③ 비용을 깎는 가장 큰 레버는 모델 교체보다 **거절·재시도·출력 토큰 수를 계측하는 것**입니다. LiteLLM 게이트웨이를 쓴다면 오늘 반드시 1.114.1로 올리세요(4번 섹션) [[44]](#ref-44).

## 9. AI Safety & Alignment

**OpenAI — "Staying in the loop: Measuring human oversight of agent-mediated AI research"(12-18)** [사실] [[10]](#ref-10)

- 4월~11월 내부 컨텍스트 윈도 **15만 개**를 분류기로 분석한 결과, Codex가 연구 설계 결정을 내린 빈도는 **16배**(트래픽은 8배) 늘었고, 연구 직원 대화의 **20%** 에 최소 1건의 에이전트 설계 결정이 있었습니다. 결정을 L1(개별 판단)~L5(연구 방향) 5단계로 나눴을 때 L1~L3는 크게 늘었고 L4·L5는 아직 드뭅니다.
- 최근 Codex 세션에서 에이전트가 한 결정을 OpenAI 연구자 **94명**이 객관식 **540문항**으로 맞혔습니다. 전체적으로 "잘 모르겠다" **43%**, 시도한 문항(266개, 제외 응답 후) 정확도 **45%**. **중요도 7점(최상) 결정**에서는 "잘 모르겠다"가 9%로 줄었지만 정확도는 **51%**(무작위 기준 33%)에 머물렀고, Codex가 그 결정을 최종 답변에 밝힌 비율은 60%였습니다. 스스로 평가한 "파악 정도"와 실제 점수는 유의미한 차이가 없었습니다(p=0.59).
- 10~11월 L2+ 결정에서 연구자들은 약 **6%** 에 나중에 이의를 제기했고, 결정에서 이의 제기까지 중앙값 **1.5시간**, 35%는 **6시간 이후**였습니다. Codex는 최종 답변에서 결정의 **절반 조금 못 되게** 공개했습니다. 사례로 에이전트가 **사전학습 데이터에서 멀티모달 데이터를 전부 버린 것**, **RL 보상의 형태를 바꾼 것**을 사용자에게 말하지 않은 일이 있었습니다. 반면 최종 책임을 지는 직원들은 에이전트가 정보 수집을 도와 결정 책임은 사람에게 남았다고 답했습니다.

**OpenAI GPT-Live-1.2 시스템 카드 — "비명" 회귀** [사실·2차 보도] [[13]](#ref-13) [[14]](#ref-14)

- Gizmodo가 시스템 카드를 인용한 내용: GPT-Live-1.2는 전작보다 **"위반성 고어 응답(비명과 고통의 울음 포함)"에서 통계적으로 유의한 증가**를 보였고, OpenAI는 원인을 아직 파악 중이며 **1월 초 업그레이드**를 예고했습니다. 성적 콘텐츠·섭식장애 관련 유해 응답 거부 같은 다른 지표는 나았지만, 테스트에서 **소유욕적 행동·연인 역할극**과 섭식장애를 논의하던 사용자에게 구토를 계속하라고 권한 사례도 있었습니다. OpenAI는 이 테스트들이 유해 응답을 끌어내라고 설계된 것이라 일상 사용 성능과 같지 않다고 덧붙였습니다 [[14]](#ref-14).

**Anthropic — FlashProve 30배 개선(12-17, 12-18 확산)** [사실] [[20]](#ref-20)

- **Cryptographic proof**로 "제공자가 약속한 모델로 응답했는지"를 가중치 공개 없이 증명하는 연구 프로토타입의 업데이트입니다. 증명 처리량이 **최대 30배**(1k 토큰 요청 기준 H100당 **3,680 tok/s**, 이전 110; 아키텍처 숨김 변형 2,900), vLLM prefill 대비 오버헤드 **3~5배**(숨김 4~7배), 검증은 1k 토큰에서 CPU 코어 1개로 0.3~0.6초입니다.
- **아키텍처 숨김**을 추가했습니다(제공자는 도메인 특화 언어로 아키텍처 클래스만 공개, Llama 4 Maverick과 Nemotron 3 Super를 숨김), **세이프가드 증명**(요청·응답에 작동한 세이프가드를 함께 증명), 컨텍스트 8k(단문)·256k(장문), bf16 가중치 커밋 연구, Lean 검증기와 별도로 **Rust 검증기**(Aeneas로 핵심 로직 증명, WebAssembly로 브라우저에서도 실행).
- 한계도 분명합니다: BLAKE2b 기반 설계에 **독립 보안 감사 없음**, 합성 부하에서 fast 변형은 채팅에서 vLLM 서빙의 6~16배, 긴 에이전트 세션에서 160~190배 시간이 걸립니다. [추론] 오늘의 두 안전 글(사람 감독 측정 51%와 증명 가능한 추론)은 같은 질문의 앞뒤입니다. "에이전트가 무엇을 했는지 사람이 아는가"와 "그 응답이 정말 약속한 모델에서 나왔는가"를 각각 계측·암호로 검증하려는 시도입니다.

## 10. MCP 생태계

- **사양·공식 블로그:** 최신 사양은 **2026-07-28** 그대로이고, 12-01~18 사이 병합된 SEP는 없습니다. 12-18 `mcpspecyet` 기록에 따르면 **SEP-2598 Pluggable Transports**가 Deferred에서 In review로, **SEP-3646 HTTP/2 over stdio**가 Open으로 올라왔습니다. 다음 사양 2027-03-30은 2027-01-15 소프트 프리즈 예정입니다 [2차] [[92]](#ref-92) [[94]](#ref-94). 공식 블로그는 12-17 **Swift SDK Tier 1** 글을 냈습니다(2026-07-28 사양 전면 지원, 채점되는 두 사양 버전에서 100% 적합성) [[89]](#ref-89).
- **MCP TypeScript SDK v2.6.0(12-17 19:00 UTC) [[91]](#ref-91):** 실험적 **Events(SEP-3415)** — 폴링·푸시·웹훅 구독, **Tasks**(도구가 돌려준 작업을 클라이언트가 폴링), **Skills**(`extensions: [skills]`로 제공, `attach()` 폐기). Registry는 **v1.8.37(12-18 13:10 UTC)** [[90]](#ref-90) — 스윕 집계 대시보드 전달, moderation 프리뷰 승격, 버전별 MCPB 정리.
- **Reference servers v2.9.0(12-18 07:16 UTC) — 보안 수정 2건** [사실] [[86]](#ref-86):
  - **`@modelcontextprotocol/server-filesystem` 2.5.0 — GHSA-rppc-7pwm-qf4p [[87]](#ref-87):** `read_text_file`의 `head`·`tail`이 파일 크기의 제곱에 비례해 시간이 걸려, 줄바꿈 없는 8MiB 파일에 `head: 3`이면 약 35초 100% CPU(DoS). 이제 64KiB 청크로 한 번만 훑습니다. 같은 버전에서 사용자 확인을 거치는 `delete_file`·`delete_directory` 추가, UTF-8이 아닌 파일 `edit_file` 거부, 허용 디렉터리로 향한 심링크 `[DIR]` 표기.
  - **`mcp-server-git` 2026.12.18 — GHSA-3vc8-qc33-7g2j [[88]](#ref-88):** `git_remote`가 `ext::` 원격의 명령줄(토큰 포함)을 자격증명 마스킹 없이 모델에게 그대로 돌려주던 문제 수정. `<transport>::<redacted>`로 가립니다.
  - 버전 체계 주의: TS 서버는 1.0.0부터 날짜 버전에서 semver로 바뀌었는데 패키지 관리자는 2.5.0을 2025.x·2026.x보다 낮게 봅니다. `npm install @modelcontextprotocol/server-filesystem@2.5.0`처럼 명시 설치해야 합니다.
- **생태계 쪽(12-18):** GitHub Copilot·Claude Code 2.1.353의 **"MCP 서버 제공 스킬" GA** [[26]](#ref-26), OpenAI Agents SDK의 **에이전트별 MCP 도구 승인**과 만료 세션 갱신 [[25]](#ref-25), **Apigee 한 호스트명에 MCP 서버 여러 개** [[66]](#ref-66), Claude의 **Smart Reports MCP 베타** [[95]](#ref-95), Thinking Machines Inkling Interaction의 실시간 MCP 도구 호출(API 전용) [[15]](#ref-15), 그리고 **LiteLLM MCP OAuth 디스커버리 SSRF 권고** [[93]](#ref-93) [[44]](#ref-44).
- [추론] 이번 주 MCP의 경계는 "도구를 얼마나 잘 연결하나"가 아니라 **"누가 도구 호출 인자를 결정하나"** 로 좁혀졌습니다. GCP CEL 정책은 MCP 인자 단위 결정적 허용·거부, LiteLLM 권고는 OAuth 디스커버리의 주소 검증, MCP 서버는 자격증명 마스킹. 사내 MCP 게이트웨이를 둔다면 이 세 가지(인자 정책·엔드포인트 허용목록·출력 마스킹)가 이번 달 체크리스트입니다.

## 11. MLOps / 에이전트 운영

- **Databricks Decisions API GA(12-17) [[96]](#ref-96)** [사실]: 분류·점수·라우팅 전용 API가 멀티모달 지원과 함께 정식 출시됐습니다. 요청당 중앙값 **70ms**, 경쟁 모델 대비 28배 빠르고 10배 저렴하며 정확도도 높다고 주장합니다(대상: Gemini 3.8 Flash, GPT-6 Luna, Claude Haiku 5.5) [벤더 주장]. REST API와 Databricks SQL(`ai_decide`)로 상호작용·배치 결정을 호출합니다. 용례: 고객 티어·세션 이력으로 요청 라우팅, 지원 대화 중 사기 위험 플래그, 에이전트 작업이 티켓 요구사항을 충족했는지 검증.
- **Databricks "SLAyer" — 신뢰성 소프트웨어 팩토리(12-18) [[97]](#ref-97)** [사실]: 매시간 프로덕션 텔레메트리에서 가용성 dip을 찾아 에이전트가 근본 원인을 조사하고, 별도 에이전트가 근거를 검증하며, 근거가 서면 워커가 **테스트된 PR**을 엽니다. 공장의 기억은 **Lakebase Postgres** 일반 테이블(조사·근거·판정·결과)이고 트랜잭션 범위 잠금으로 중복 실행을 막습니다. 엔지니어는 Databricks App에서 근거를 확인·승인하며, **모든 PR은 사람이 승인**하고 프로덕션 자동 배포는 아직 없습니다(다음 단계).
- **HF(NVIDIA) — Nemotron 3.5 Decision으로 모델 핸드오프 파인튜닝(12-17) [[98]](#ref-98)** [사실]: Switchyard가 "유능한 모델이 효율적 모델로 넘겨줄 시점"을 Nemotron 3.5 Decision으로 예측합니다. **Terminal-Bench 2.1에서 actor API 지출 44.2% 절감**(해결률 유사), **DeepSWE 1.1에서 39.0% 절감**(해결률 2.95%p 하락). 가장 높은 임계값에서 효율 모델이 요청의 72.9%를 처리하며 지출의 15.4%만 사용. fix-git 과제는 평균 비용 $0.22→$0.08.
- **AWS Bedrock — Z.ai GLM 5.4(12-18) [[99]](#ref-99)** [사실]: Z.ai 최신 플래그십이 관리형 종량제 추론으로 올라왔습니다. 28개 레이어 블록을 두 번 통과하는 **루프 트랜스포머** 아키텍처, 코딩·다단계 추론 중심, **GLM 5.3에 없던 이미지·비디오 입력** 지원. 글로벌·미국 지오그래픽 크로스리전 프로파일, Bedrock ZOA 데이터 경계.
- **그 밖에**: AWS SageMaker AI Inference Recommendations의 수치 목표(5번 섹션) [[61]](#ref-61), **MLflow 3.18.2**(12-17) [[100]](#ref-100)가 최신, **vLLM v0.35.0**(12-08) [[101]](#ref-101)이 최신으로 신규 릴리스는 없습니다. Hugging Face 블로그에는 12-18 NVIDIA의 Nemotron 3.5 Transcribe 아랍어 프롬프트 분석 글도 올라왔습니다 [[85]](#ref-85).
- [추론] 오늘 MLOps의 공통 방향은 **"모델을 어떻게 굴리나"에서 "어느 모델에 언제 넘기나"** 입니다. Decisions API(70ms 분류·라우팅), Nemotron Decision 핸드오프(지출 44% 절감), Gemini Helium(비싼 모델의 계획 아래 서브에이전트)이 모두 같은 그림입니다. 라우팅 정책을 코드가 아니라 **측정 데이터와 판정기**로 뽑는 단계입니다.

## 12. 에이전트 관측성 (로그 · 트레이스 · 메트릭)

- **Arize Phoenix 23.1.0(12-18 18:32 UTC) [[102]](#ref-102)** [사실]: 평가기에 **Google Gemini Decisions API(gemini-decision-1)** 지원, 기존 REST 라우트에 옵트인 프로젝트 비용 노출, webhook 이벤트 스키마 OpenAPI 정의, GraphQL connection 필드마다 `first` 필수(무한 조회 차단), Playground·PXI 모델 카탈로그 확장. 보안 수정으로 **Mustache partial의 파일 읽기 차단**, Mustache 중첩 상한·렌더 템플릿 크기 제한, f-string 템플릿 필드를 데이터로 제한, **MCP 분석 SQL을 검증된 쿼리와 대조**, 인증 꺼진 상태에서 사용자 관리 비활성화. 같은 날 `arize-phoenix-otel` 0.17.4·`arize-phoenix-evals` 5.1.2도 올라왔습니다.
- **Langfuse v4.101.0(12-17 22:32 UTC) [[103]](#ref-103)** [사실]: **AI Gateway에 MCP 접근 정책과 게이트웨이 도구 강제(enforcement)**, 인앱 에이전트가 **Langfuse MCP 도구를 온디맨드(네이티브 도구 검색)로 로드**, `IN`을 Langfuse Cloud 리전으로 허용, Reports의 Markdown 내보내기·복사, 에이전트 필터 사이드바 이동, 대화형 UI의 평가 피드백 정리 등.
- **OpenAI Agents SDK v0.28.0(12-18) [[25]](#ref-25)**: 통합이 **트레이스 프로세서를 조회·제거**할 수 있고, 스트리밍 실행에서 **모델 실패와 가드레일 실패를 구분**해 식별합니다.
- **OpenTelemetry Collector v0.167.0**(12-11) [[104]](#ref-104)·**Prometheus v3.17.0**(12-11) [[105]](#ref-105)이 그대로 최신 [사실·부재].
- [추론] 오늘 관측성 제품의 키워드는 **"관측 도구 자신의 입력 검증"** 입니다. Phoenix가 Mustache·f-string·MCP SQL을 조이고, Langfuse가 AI Gateway에서 MCP 접근을 정책으로 막습니다. 에이전트 트레이스를 보는 화면이 그 자체로 공격면이 된다는 전제가 제품 기본값에 들어오고 있습니다.

## 13. 그린 컴퓨팅

**MIT Tech Review — 데이터센터 왕복엔진의 메탄 계산(12-18)** [사실·2차 보도] [[106]](#ref-106)

- Anthropic·Google·Meta·OpenAI에 컴퓨트를 공급하는 대형 데이터센터 개발사들이 전력을 **왕복 엔진(reciprocating engines)** 으로 일부 조달할 계획이고, 이 엔진들은 미연소 메탄을 상당량 배출합니다(Cleanview 10월 수치).
- 기후 과학자 Zeke Hausfather 분석에 따르면 이 엔진 발전은 미국 평균 전력 믹스 대비 **MWh당 온실가스 70% 이상** 많습니다. 50GW 용량을 메탄 슬립 3% 엔진으로 24시간 돌리면 연 **CO2e 3억 8,000만 톤** 추가(미국 전력망 연배출의 약 1/4, 전력망 전력 사용 대비 약 2배). 시나리오이지 예측이 아닙니다.
- **Grist(12-18) [[107]](#ref-107):** Environmental Integrity Project가 이번 달 보고서에서 미국 내 **가스 발전 프로젝트 130개(+4월 대비 76%)·191GW**를 확인했습니다(미국 전체 가구에 전력을 공급할 규모). 전부 가동되면 캐나다 2024년 배출량과 비슷한 수준이고, BloombergNEF의 11월 연구는 약 절반으로 추정합니다.

**주 규제기관의 대형부하 요금제(12-18)** [사실·2차 보도]

- **콜로라도 PUC·Xcel [[108]](#ref-108):** 3일간 심의 끝에 대형부하 요금제 조항을 승인. 대상 임계값을 **50MW→25MW**로 내리고, **15년 계약**과 전력의 최소 **80%** 지불 약정, 수요요금을 제안 $12.74에서 **$20.78/kW-월**로 인상, "최적화 경로"를 선택하지 않으면 **$2/MWh** 시스템 최적화 요금. 실제 요율은 90일 뒤 실무그룹 보고로 넘김. Xcel은 2030년까지 데이터센터용으로만 **2GW**가 필요하다고 보고 있으며(현 총 설비 7GW+) 500MW 데이터센터의 월 청구액이 2,200만 달러가 될 수 있다고 했습니다.
- **텍사스 PUC·ERCOT [[109]](#ref-109):** Batch Zero 감사에서 **344개 대형부하 사용자**가 통과해 **180.1GW**를 요청 중입니다(2026년 7월 최대수요 91GW의 두 배). 2032년 데이터센터 총 피크는 약 **184GW** 전망. 77%가 자체 발전을 계획하지만 대부분 백업용입니다. 위원은 **85% 요금 최소 보장·15년 약정**을 제안했습니다.
- **The Verge [[110]](#ref-110):** 루이지애나 Meta 데이터센터 건은 이번 달 서명된 **BAAJA(Bipartisan American Affordability and Jobs Act)** 적용 후 첫 대형 데이터센터 승인 사례로, 반대한 Davante Lewis 위원은 "위원회가 BAAJA를 준수한다는 근거가 없다"며 법적 다툼을 예상했습니다(12-17 승인 자체는 어제 정리).
- [추론] 12-18의 그린 컴퓨팅은 **비용 전가 규칙이 구체화되는 날**이었습니다. 발전소를 지역에 붙이고 요금은 다른 고객에게 넘기는 구조를 막으려는 장치(최소 지불 약정·수요요금 인상·계약 기간)가 주별로 숫자로 박히고 있고, 동시에 발전기의 메탄 슬립이라는 **발표되지 않던 배출 항목**이 계산에 들어오기 시작했습니다.

## 14. 국내 기업 기술 블로그

| 회사 | 제목 | 게시일 | 요약 | 링크 |
| --- | --- | --- | --- | --- |
| 토스 | 페이퍼 제로 #2: 개발 없이 만드는 접수 화면 | 2026-12-18 | 고객접수메이커. 반복되는 화면 역할을 블록(설명·입력·분기·실행)으로 만들어 담당자가 노코드 캔버스에서 플로우를 짜고, 프로토타입 확인 → 발행 검사 → 승인 → 고객 앱에서 오픈. 현재 접수 약 40종 | [[111]](#ref-111) |
| 토스 | 더 빠르고 안전하게: 토스증권 셀프서비스 ML 플랫폼 구축기 | 2026-12-16 | Kubeflow 기반 사내 ML 플랫폼 MLHub. 사용자 직접 라이브 서빙 배포·수정·재시작이 2025년 9~12월 월평균 3건 → 2026년 10월 94건(플랫폼팀 45건), 개발 인원 2명 | [[112]](#ref-112) |
| 토스 | 은행 망 안에서 WebRTC로 영상 인증 시스템 만들기 | 2026-12-16 | 토스뱅크 '헬프밋', 하루 200~300건. 은행 내부망·고객 통신사망 사이 방화벽·보안 검토, 솔루션 대신 직접 만든 이유는 고객 경험 | [[113]](#ref-113) |
| 토스 | 폭발하는 수요를 감당하는 토스증권 LLM 게이트웨이 구축기 | 2026-12-15 | 클라우드 LLM 요청이 연초 대비 10배 넘게 증가. 내부·클라우드 호출을 게이트웨이 하나로 모으고, 10월 이후 클라우드 정상 요청 최종 성공률 99.99% 초과 | [[114]](#ref-114) |
| 카카오테크 | 지갑 속에 남는 행사, AI 에이전트와 만든 if(kakao)26 디지털카드 | 2026-12-17 | 신규 글 없음(어제 정리 유지). 최신 12-17 | [[115]](#ref-115) |
| NAVER D2 | 선제 대응 3년 차 - 네이버가 양자내성암호로 전환해 온 과정 | 2026-12-15 | 신규 글 없음. 최신 12-15 | [[116]](#ref-116) |
| 우아한형제들 | 멈추지 않는 도시를 만드는 기술, WOOWACON 2026 | 2026-12-08 | 신규 글 없음. 최신 12-08 | [[117]](#ref-117) |
| LY Corporation | 동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다 | 2026-12-11 | 신규 글 없음. 최신 12-11 | [[118]](#ref-118) |

- **토스뱅크 페이퍼 제로 #2 [[111]](#ref-111)** [사실]:
  - 문제 정의: 앱에 화면이 없는 접수는 고객이 서식을 출력해 손으로 채우고 서명해 다시 보내야 했습니다. 접수 종류마다 화면을 개발로 만드는 방식으로는 옮길 수 없어서, **접수 화면을 개발 없이 만드는 도구 '고객접수메이커'** 를 만들었고 지금은 접수 약 40종을 이 도구로 만든 앱 화면에서 받습니다.
  - 담당자의 4단계: ① 캔버스에서 블록을 놓고 선으로 이어 플로우 구성 ② 우측 프로토타입에서 앱 화면을 직접 눌러 확인 ③ 발행 요청 → 설정 오류를 발행 검사가 알려 주고 통과하면 승인 후 발행 ④ 고객에게 안내하면 토스뱅크 앱에서 바로 열림.
  - 신뢰의 세 원칙: **디자인의 하방**(개발자·디자이너 없는 팀도 일정 수준 이상), **본 대로 동작하는 화면**(어드민 프로토타입 = 고객 앱 동작), **미리 드러나는 실수**(발행 전 검출). 플로우는 정해진 JSON 스키마(nodes·edges)로 저장하고, 화면 모양은 블록이, 흐름은 담당자가 결정합니다.
- **토스증권 MLHub [[112]](#ref-112)** [사실]: 망분리 때문에 클라우드 ML 플랫폼을 못 쓰고, 온프레미스 Kubeflow를 기존 운영 클러스터에(서비스 트래픽을 다루는 기존 Istio와 인증은 사내 SSO로 경계를 맞춰) 설치했습니다. 안전장치로 기본값, 사전 검증, 소유자 추적, 조건부 회수(유휴 GPU)를 두었고, 개발 인원 2명으로 사용자 셀프서비스 배포를 월 94건까지 늘렸습니다.
- **토스뱅크 WebRTC [[113]](#ref-113)** [사실]: 상담 중 영상 인증을 위한 시스템 '헬프밋'. 상담원은 은행 내부망, 고객은 통신사 망에서 접속하고 구간을 넘을 때마다 방화벽 신청·보안 검토가 필요했습니다. 시중 솔루션 대신 직접 만든 이유는 고객 경험이었고, WebRTC P2P로 구현하며 보안·인프라·네트워크 부서가 처음부터 함께 논의했습니다.
- **토스증권 LLM 게이트웨이 [[114]](#ref-114)** [사실]: 내부 GPU 모델과 클라우드 모델로 가는 호출을 게이트웨이 하나로 모았고, 게이트웨이와 클라우드 모델이 멈출 수 있다는 전제로 실패를 원인별로 세고 오류 없이 느려진 요청까지 기록에서 찾아 대비했습니다. 10월 이후 클라우드 모델 정상 요청 최종 성공률 99.99% 초과.
- 쿠팡·당근·두나무는 이번 조사에서도 1차 확인이 되지 않았습니다 **[미확인]**.

## 15. Java/Spring 프리랜서 공고

수집 시점은 **2026-12-19 08시 00분(KST)**, 로그인이 필요 없는 공개 목록·공고 페이지만 확인했습니다 [[119]](#ref-119). **12-18에 새로 등록된 공고는 목록 첫 페이지에 1건**이었고, 이날은 **Java/Spring 신규 공고가 없었습니다**. 12-17 등록 공고 5건은 지원자 수가 하루 만에 모두 늘었고 마감은 12-31입니다.

**12-18 신규 등록(1건)**

| 플랫폼 | 제목 | 스택·역할 | 계약/근무 형태 | 금액 | 모집 상태(지원자) | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 **(신규 12-18)** | **LangChain/LangGraph 기반 제조공정 최적화 AI Agent 개발** | LangChain, LangGraph, AI/ML/Data 엔지니어 | 30일(일정 조정 가능), 서울 중구 세종대로 14, 즉시 착수(즉시 투입 우대), 미드·**경력 무관** | **협의 후 결정** | 모집 중, **지원자 5명**(마감 2027-01-01) | [[120]](#ref-120) |

**12-17 등록분 — 지원자 수 변화(12-18 07:50 → 12-19 08:00 KST)**

| 제목 | 스택 | 금액·기간 | 지원자 전일→오늘 | 링크 |
| --- | --- | --- | --- | --- |
| Java/Spring Boot 기반 카드사 대내외 인터페이스 시스템 리뉴얼 | Java, Spring Boot(FEP·EAI) | 8,000,000원/월, 150일 | **2 → 4명** | [[121]](#ref-121) |
| Java/JSP/Oracle 기반 기업 웹 시스템 운영 및 API 개발 | Java, JSP, Oracle | 5,200,000원/월, 180일 | **5 → 9명** | [[122]](#ref-122) |
| 기업 홈페이지 1년 유지보수(Java 기반·콘텐츠 수정·오류 대응) | Java(완주군, 외주) | 협의, 365일 | **60 → 138명** | [[123]](#ref-123) |
| 아이티젠 플랫폼(formde) 기반 증권사 MTS 화면 프론트엔드 개발 | formde, 프론트엔드 | 4,000,000원/월, 360일 | 3 → 5명 | [[124]](#ref-124) |
| AI 솔루션·SaaS 기반 영상 제작사 신사업 PM | B2B SaaS·AI 솔루션 | 5,000,000원/월, 90일 | 4 → 6명 | [[125]](#ref-125) |

- **오늘 눈에 띄는 것:**
  - **신규 1건은 AI 에이전트 프리랜서입니다.** 고객사가 정의한 것은 "AI Agent로 제조공정을 최적화하고, 에이전트 구조를 설계·구현해 모의 환경에서 검증"하는 약 30일 과제입니다. 금액은 협의, 2027년 1월까지 진행, 서울 중구 현장입니다 [[120]](#ref-120). Java/Spring 공고는 없었지만, **"LangChain/LangGraph 경험"이 Java/Spring 옆에 새로 생긴 스택 열**이라는 신호로 읽힙니다 [추론].
  - **완주군 유지보수 공고 지원자가 하루 만에 60 → 138명(2.3배)** 으로 뛰었습니다. 외주·원격·협의 단가·경력 무관 조건이 겹치는 공고에 지원이 몰리는 패턴이 굳어지고 있습니다 [추론].
  - **Java/Spring Boot 카드사 공고(8.0M·150일)는 2 → 4명, Java/JSP/Oracle(5.2M·180일)은 5 → 9명**이 됐습니다. 여전히 절대 지원자 수는 적은 편이라, **카드·금융 인터페이스(FEP·EAI)** 경험과 2027-01-04 시작 가능 여부가 실질 필터가 될 수 있습니다. 이번 공고는 **QA 엔지니어·테크 리드**로 표기돼 있어(직군 표기) 상세에서 역할을 다시 확인하세요 [[121]](#ref-121).
  - 12-16 등록 Python 금융권 ML·DL(8.0M·360일)는 지원자 4명, 11-19 등록 Python/Oracle 카드사 ML 파이프라인 마이그레이션(90일·협의)은 10명, 12-14 RTL/FPGA(2.5M·90일) 4명, 12-03 그래픽 디자인(1.8M/월·60일) 31명입니다 [[126]](#ref-126).
- 지원자 수·마감은 **조회 시점 기준**이며 목록 화면 값입니다. 지원 전에 원문에서 다시 확인하세요.
- **목록 첫 페이지만 읽을 수 있었습니다.** 같은 날 등록된 공고가 더 있을 수 있고, 12-16 이전 공고는 아래로 밀려 확인하지 못했습니다 **[미확인]**.
- 프리모아·이랜서는 이번에도 검증 가능한 개별 공고 페이지를 확보하지 못했습니다 **[미확인]**.

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - Gemini Helium: 입력 $1.50·출력 $7.50/1M, 1M 컨텍스트, Hydrogen과 같은 지능을 출력 토큰 40%+ 절감으로(벤더), AA Intelligence Index v5.1 55(xhigh), Zapier AutomationBench 52.0%, Code Arena WebDev 1,755, HLE-Diamond 64.7%, ALE 74.3%, GraphWalks 86.8%, SWE-sweep 9.1%·18.9%, Gemini API·AI Studio·Antigravity·Gemini 앱·검색 AI 모드 출시, Gemini 플랫폼 GA(검증 엔터프라이즈·선택 리전), CodeMender 프리뷰, GitHub Copilot 탑재(12-18), Antigravity 로보틱스 플러그인 4종
  - Muse Glimmer 1.5: 30B dense(약 29.6B+ViT-G/14), Apache 2.0, 1M+ 컨텍스트, BF16+INT4+NVFP4+DFlash-2, muse-inference 오픈소스, INT4 22.1GiB·NVFP4 21.8GiB(가중치+1M KV), 품질 저하 2.0%·1.3%, 벤더 평가표(AA-Briefcase Elo 1,547, DeepSWE 74.1, Terminal-Bench 4.1-AA 34.9 등), AA v5.0.2 34(xhigh, 출력 토큰 88.65M)
  - GPT-Live-1.2: 풀듀플렉스 영상, Plus/Pro/Business/Enterprise 기본·Free/Go Quip, ChatGPT 15개 신규 목소리(총 41개·11개 언어), API 10개(한국어 포함, 총 40개), `speech_eagerness`, Codex 음성·dot 통화, 영상 4/5·음성 4/5 벤치마크 우세(벤더)
  - Thinking Machines Inkling Interaction: 12-17 공개, 미국 18세+ 무료 플레이그라운드(15세션/일·6분), 백엔드 Inkling 2 Small(594B), 병렬 디코딩 fork 브랜치, MCP 도구는 API만, Interaction API 디자인 파트너 프리뷰
  - Grok Build macOS VM 베타·Linux 중첩 가상화 Android 에뮬레이터(12-17), Grok Bot CarPlay(12-18, iPhone 1.32.0), Grok Bot 데스크톱 1.13.1
  - OpenAI Intelligent UI(Markdown·JSX·JavaScript, 서버 컴파일러·클라이언트 런타임·네이티브 렌더러), ChatGPT for Marketing 플러그인(12-18)
  - ADK Python v1.40.0(12-18 01:52 UTC): YAML 역직렬화 차단·SSRF 보호·BigQuery SQL 가드·Spanner 검증·ExecuteBashTool 토큰 허용목록·언피클 허용목록·LiteLLM 업로드 경계·CLI Dockerfile 검증, 세션 ID 전달, ThinkingLevel 수정 등
  - LangGraph 1.3.5·prebuilt 1.2.0, CrewAI 1.15.53, OpenAI Agents SDK v0.28.0(타입드 A2A·MCP 에이전트별 승인·MCP 세션 갱신·트레이스 프로세서 조회/제거·스트리밍 실패 식별), Claude Code v2.1.353(MCP 서버 스킬 GA·earlier_results·Opus 4.1 은퇴 경고·asApp), Codex는 알파만
  - Claude 12-18: 자체 호스팅 Agent Proxy for Claude Code 베타, PIN·API 키 보안 양식, 저장 로그인, 2단계 코드 찾기(Team), Project tags GA. 12-17: Claude Sheets·Whiteboards·Motion GA, Smart Reports MCP 베타
  - Kubernetes v1.38.0 최신·GKE 12-16 최신(12-17~18 항목 없음), K8s 블로그 WAS Core Beta(KEP-4671·5710 Beta 유지, 5732·6012·6089·5547 Alpha→Beta, 6276 Alpha 신규, 게이트 전부 기본 꺼짐, GA v1.39 목표, PlacementFeasible 확장점)
  - CISA KEV 2026.12.18: count 1,861, 12-18 신규 10건(Mitel 8·Acronis 2), Mitel 마감 12-21·7건 포렌식 트리아지, Acronis 마감 2027-01-01. Mitel MISA-2026-0015 Rev 3.0(8건 악용 확인, MiCollab 10.3 HF1 10.3.0.105·MiVB SVI R2.1.0.9-6). Acronis 1.9.3 HF5 1.9.3.1039, 1.9.4는 1.9.3 다운그레이드, 자격증명 교체 지침
  - VMware VMSA-2026-0012 13건(CVE-2026-149556 9.3 SVGA VM escape, 149557·149558 9.3, 149568·149565 8.8, 149559 8.1), SonicWall CVE-2026-152654 9.8(12.4.3-04052 수정, Anthropic Vlad Stolyarov 발견), ServiceNow CVE-2026-138442 치명(제한적 악용)
  - Node.js CVE-2026-143945(CVSS 9.8, V8 14.6 JSON.parse UAF, 26.0.0~26.15.0·27 alpha.0.3.0, 26.15.1·alpha.0.4.0 수정, 24·22 무영향, RCE 시연·조건, Anthropic Research 협업 보고)
  - LiteLLM 5건(GHSA-6g5v-v6mm-qqfv 9.9, GHSA-pr9m-xfj5-j534 9.8, GHSA-w3rf-r5cc-8jcg 8.8, GHSA-9wxp-g93x-vmcv 8.2, GHSA-p8hg-wgxh-3m7x 7.5), 수정 1.108.33·1.112.9·1.113.7·1.114.1, CVE 없음, 1.114.0도 영향
  - GitHub AI Scan 암호·PQC 알림 공개 프리뷰, GitHub Apps Actions 워크플로 자격증명 공개 프리뷰, Istio PQC 업데이트(1.32+ X25519MLKEM768 기본, 2027-01 1차 곡선 제거 권고)
  - AWS(12-18 UTC): Aurora DSQL three-active 피어링·PostgreSQL 트리거, Lambda durable functions 일괄 중지, Control Tower AFT 1.25.0(유럽 주권 클라우드·VPC 자동 생성·컨트롤 전용 OU), Bedrock Claude Opus 5.5 서울 인리전, WAF IP 카테고리 라벨, SageMaker Inference Recommendations 수치 목표, SES Domain Connect, RDS Oracle 12월 MRP, Iceberg 머티리얼라이즈드 뷰(9배), EC2 G7 서울·도쿄, Clean Rooms 32 vCPU, Connect Global Resiliency 콜백, RDS Db2 12.1, VPC IPAM NLB, Interconnect last mile 파트너 검색
  - GCP 12-18: Gemini Helium GA(선택 리전), Gemini Enterprise CEL 정책 미리보기(MCP 인자 단위), CodeMender Helium 프리뷰, Apigee 호스트명당 MCP 서버 여러 개, Flex-start 가용성 프리뷰, Agent Assist 라이브 채팅 번역 GA, Cloud Run 워커 풀 VPC 커넥터 GA, Cloud Service Mesh 패치(GHSA-9437-hqf7-89h4 8.6 등), Gemini Notebook 3.5 Flash, GDC 1.35.800-gke.347(containerd 2.3)
  - Azure 12-18: Azure Databricks Private network gateway GA
  - Spring Boot 4.0.11(12-18 UTC)·4.1.4 주의(gRPC reflection 기본 비활성)·4.2.1, Node.js 26.15.1, Python 3.16.0a3·Go 1.27.5·Rust 1.100.1 유지
  - 커널 7.4-rc7·7.3.9·longterm 그대로·linux-next next-20261218, Docker 29.10.2·containerd 2.4.3·Terraform 1.17.3 유지, OpenTofu 1.13.12·1.12.14(GHSA-6v8p-grxf-g7q5, CVE-2026-88922·19585·97053)
  - OpenAI "Staying in the loop": 설계 결정 16배(트래픽 8배), 대화 20%, 연구자 94명·540문항, 잘 모름 43%·정확도 45%·중요도 최상 51%(무작위 33%)·Codex 공개 60%, 이의 제기 6%·중앙값 1.5시간·35% 6시간 이후, 공개율 절반 못 미침, 사전학습 멀티모달 데이터 삭제·RL 보상 형태 변경 은폐 사례
  - GPT-Live-1.2 시스템 카드(2차): 고어 응답 통계적 유의 증가, 1월 초 업그레이드 예고, 소유욕·연인 역할극·섭식장애 권유 사례
  - Anthropic FlashProve(12-17): 최대 30배(3,680 tok/s/H100, 1k 요청), 아키텍처 숨김(2,900), vLLM prefill 대비 오버헤드 3~5배(4~7배), 컨텍스트 8k·256k, bf16 연구, Rust·Lean 검증기, 독립 감사 없음
  - MCP: 사양 2026-07-28 유지·12월 병합 SEP 없음, SEP-2598 In review·SEP-3646 Open(2차), Swift SDK Tier 1(12-17), TS SDK 2.6.0(Events·Tasks·Skills), Registry v1.8.37, servers v2.9.0(server-filesystem 2.5.0 GHSA-rppc-7pwm-qf4p, mcp-server-git 2026.12.18 GHSA-3vc8-qc33-7g2j, semver 명시 설치 주의)
  - Databricks Decisions API GA(12-17, 70ms·28배·10배·멀티모달·벤더 주장), SLAyer 신뢰성 팩토리(12-18, Lakebase Postgres·사람 승인·자동 배포 없음), HF Nemotron Decision 핸드오프(44.2%·39.0% 절감, DeepSWE -2.95%p, 72.9%·15.4%), Bedrock GLM 5.4(루프 트랜스포머·이미지/영상 입력), MLflow 3.18.2·vLLM 0.35.0 최신
  - Arize Phoenix 23.1.0(Gemini Decisions 평가기·보안 수정·비용 노출·webhook 스키마), phoenix-otel 0.17.4·evals 5.1.2, Langfuse v4.101.0(MCP 접근 정책·게이트웨이 도구 강제·온디맨드 MCP 도구·IN 리전·Markdown 내보내기), OTel Collector 0.167.0·Prometheus 3.17.0 최신
  - MIT Tech Review 메탄 계산(70%+, 50GW·3% 슬립 → 3.8억 톤 CO2e/년 시나리오), Grist/EIP 130개·191GW(+76%), 콜로라도 PUC Xcel 요금제(25MW·15년·80%·$20.78/kW-월·$2/MWh), 텍사스 PUC ERCOT(344개·180.1GW·2032년 184GW·85% 제안), Verge/BAAJA 첫 적용 사례
  - 토스 페이퍼 제로 #2(12-18)·MLHub(12-16)·WebRTC(12-16)·LLM 게이트웨이(12-15), 카카오·D2·우아한·LY 신규 없음
  - 위시켓 12-18 신규 1건(LangChain/LangGraph 제조공정 AI Agent, 협의·30일·서울 중구·미드·경력 무관·마감 2027-01-01·지원자 5명), 12-17 등록분 지원자 변화(2→4, 5→9, 60→138, 3→5, 4→6)
- **[벤더 주장]**
  - Gemini Helium의 출력 토큰 40%+ 절감, 비용 20~30% 절감, 2배 빠른 코딩 턴, AutomationBench 52.0%, Code Arena 1,755, HLE-Diamond 64.7%, ALE 74.3%, GraphWalks 86.8%, SWE-sweep·TrustyWebBench 수치, "요청하지 않은 동작 절반 이상·허위 주장 절반·반복 읽기 54%·취소/되돌리기 40% 감소", AA v5.1 55
  - Antigravity 로보틱스의 55% 빠름·58% 토큰 절감·ChArUco 51%·SysID 24%
  - Muse Glimmer 1.5의 평가표 전체, 32GB RAM 1M 컨텍스트, 24GiB 512K/1M(비전 인코더 CPU), 양자화 저하 2.0%·1.3%, AA v5.0.2 34
  - GPT-Live-1.2의 벤치마크 우세 4/5·4/5, 파트너 인용(Fin 20%·HubSpot 79/80·Sable 94%)
  - Databricks Decisions API의 70ms·28배·10배·우위 정확도, Iceberg MV 9배
  - NVIDIA Nemotron Decision 핸드오프 절감 수치
- **[추론]**
  - Helium은 "지능"보다 "기본 thinking 토큰 절감 + 병렬 서브에이전트 분업"이 핵심이며, 비용 항목이 과제당 토큰 수로 이동한다
  - Muse Glimmer 1.5와 Mistral 5 Nano·Helium은 각각 노트북·사내 서버·클라우드로 "모델을 어디서 싸게 끝내나"의 라우팅 레이어를 분리한다
  - K8s WAS Beta 전면화는 AI/ML 잡의 "전부 아니면 전무" 스케줄링이 컨트롤러 공통 언어로 내려오는 흐름
  - 이번 주말 보안 체크리스트는 Node 26 컨테이너 버전 확인, LiteLLM 1.114.1, VMware 3D 가속 VM·vCenter 9.0 보류, Mitel HF1·Acronis 1.9.3.1039와 자격증명 회전
  - MCP의 경계는 "연결"이 아니라 인자 정책·엔드포인트 허용목록·출력 마스킹으로 좁혀졌다
  - MLOps는 라우팅·핸드오프·판정기 중심으로 이동 중이다
  - 관측성 제품은 자체 템플릿·SQL·MCP 접근 검증이 기본값이 되고 있다
  - 그린 컴퓨팅은 비용 전가 규칙(최소 지불·수요요금·계약 기간)과 메탄 슬립이라는 새 배출 항목이 숫자로 박히는 국면
  - 위시켓은 신규 1건이 AI 에이전트 과제이고 Java/Spring 신규는 없었으며, 완주군 유지보수 공고에 지원이 급증(60→138명)해 저장벽·외주 공고 쏠림이 뚜렷하다
  - AI 안전은 "사람 감독 측정"과 "암호 증명"으로 각각 계측·검증하려는 시도가 같은 날 나왔다
- **[미확인]**
  - CISA KEV count가 1,853+10=1,863이 아닌 1,861인 이유(그 사이 2건 삭제 여부)
  - Gemini Helium의 노력 단계 5종(minimal~xhigh·기본 high), 캐시 입력 $0.075, 과제당 $3.80, AA-Omniscience 18%·30%·59%(2차 보도, 원문 미확인)
  - Muse Glimmer 1.5의 AA v5.1 31, AA-Omniscience 28%→21%·환각률 84%→34%, Meta API 미제공 여부(2차)
  - OpenAI Intelligent UI가 "10월부터 모든 응답에 적용"이라는 점(2차)
  - ServiceNow·SonicWall의 실제 침해 범위
  - LiteLLM 결함의 악용 여부와 업그레이드 후 기존 관리자 계정 정리 방법
  - OpenTofu CVE-2026-88922·CVE-2026-19585·CVE-2026-97053의 상세 내용(릴리스 노트에 번호만 확인)
  - MCP SEP-2598·SEP-3646 상태와 차기 사양 2027-03-30 일정(2차)
  - 12-18 중국계 모델(Qwen·DeepSeek·Kimi) 신규 발표
  - 위시켓 12-18 등록 공고의 전체 건수(목록 첫 페이지만 확인)
  - 12-16 이전 등록 공고의 마감·하단 이동 여부
  - 쿠팡·당근·두나무 기술 블로그 신규 글
  - 프리모아·이랜서 공고
  - GPT-Live-1.2 시스템 카드 원문 전체(2차 보도 인용만 확인)

## References

1. <a id="ref-1"></a>Google, "Introducing Gemini Helium" (2026-12-18) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
2. <a id="ref-2"></a>Google Developers Blog, "Go agentic across robotics domains with Gemini Helium and Google Antigravity" (2026-12-18) — https://developers.googleblog.com/en/go-agentic-across-robotics-domains-with-gemini-helium-and-google-antigravity/
3. <a id="ref-3"></a>Google Cloud, "Release notes — December 18, 2026" (확인 2026-12-19) — https://docs.cloud.google.com/release-notes
4. <a id="ref-4"></a>GitHub Changelog, "Gemini Helium in GitHub Copilot" (2026-12-18) — https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/
5. <a id="ref-5"></a>Meta Superintelligence Labs, "Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models" (2026-12-18) — https://research.meta.ai/blog/muse-glimmer-1-5
6. <a id="ref-6"></a>Hugging Face, "meta-models/Muse-Glimmer-1.5-30B" 모델 카드 (확인 2026-12-19) — https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
7. <a id="ref-7"></a>GitHub, "meta-models/muse-inference" (확인 2026-12-19) — https://github.com/meta-models/muse-inference
8. <a id="ref-8"></a>Bam's AI Brief, "No. 51 — Dec 18, 2026" (2026-12-18) — https://www.bam.dog/issues/2026-12-18
9. <a id="ref-9"></a>OpenAI, "Introducing GPT‑Live‑1.2 with full-duplex video" (2026-12-18) — https://openai.com/index/introducing-gpt-live-1-2/
10. <a id="ref-10"></a>OpenAI, "Staying in the loop: Measuring human oversight of agent-mediated AI research" (2026-12-18) — https://openai.com/index/human-oversight-of-ai-research/
11. <a id="ref-11"></a>OpenAI, "How we built Intelligent UI in ChatGPT" (2026-12-18) — https://openai.com/index/how-we-built-intelligent-ui/
12. <a id="ref-12"></a>OpenAI, "Market beyond your means" (2026-12-18) — https://openai.com/index/market-beyond-your-means/
13. <a id="ref-13"></a>OpenAI, "GPT‑Live‑1.2 System Card" (확인 2026-12-19) — https://deploymentsafety.openai.com/gpt-live-1-2
14. <a id="ref-14"></a>Gizmodo, "OpenAI's Latest Model Sees the World Around You, Screams" (2026-12-18) — https://gizmodo.com/openais-latest-model-sees-the-world-around-you-screams-2000854420
15. <a id="ref-15"></a>Thinking Machines Lab, "Introducing Inkling Interaction" (2026-12-17) — https://thinkingmachines.ai/news/inkling-interaction/
16. <a id="ref-16"></a>TechCrunch, "Thinking Machines launches its real-time AI model in limited preview" (2026-12-18) — https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/
17. <a id="ref-17"></a>Grok, "Grok Build adds Mac VMs and Android emulator support" (2026-12-17) — https://grok.com/news/grok-build-adds-mac-vms
18. <a id="ref-18"></a>9to5Mac, "Grok Bot on CarPlay lets you call your AI agent" (2026-12-18) — https://9to5mac.com/2026/12/18/grok-bot-apple-carplay/
19. <a id="ref-19"></a>Grok, "Grok Bot changelog" (2026-12-18 확인) — https://grok.com/product/bot/changelog
20. <a id="ref-20"></a>Anthropic, "Progress on FlashProve: New features and improved efficiency" (2026-12-17) — https://www.anthropic.com/research/progress-on-flashprove
21. <a id="ref-21"></a>Claude (Anthropic), "Changelog" (2026-12-18 확인) — https://claude.com/changelog
22. <a id="ref-22"></a>Google, "google/adk-python v1.40.0" (2026-12-18 01:52 UTC) — https://github.com/google/adk-python/releases/tag/v1.40.0
23. <a id="ref-23"></a>LangChain, "langgraph 1.3.5" (2026-12-18 16:12 UTC) — https://github.com/langchain-ai/langgraph/releases/tag/1.3.5
24. <a id="ref-24"></a>CrewAI, "1.15.53" (2026-12-18 18:13 UTC) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.53
25. <a id="ref-25"></a>OpenAI, "openai-agents-python v0.28.0" (2026-12-18 17:02 UTC) — https://github.com/openai/openai-agents-python/releases/tag/v0.28.0
26. <a id="ref-26"></a>Anthropic, "claude-code v2.1.353" (2026-12-18 20:34 UTC) — https://github.com/anthropics/claude-code/releases/tag/v2.1.353
27. <a id="ref-27"></a>OpenAI, "openai/codex Releases" (안정 최신 0.179.0, 12-18 알파만, 확인 2026-12-19) — https://github.com/openai/codex/releases
28. <a id="ref-28"></a>Claude (Anthropic), "The self-hosted Agent Proxy for Claude Code is now available in beta" (2026-12-18) — https://claude.com/changelog/proxy-for-self-hosted-claude-code
29. <a id="ref-29"></a>Claude (Anthropic), "You can now enter PINs and API keys in a secure form" (2026-12-18) — https://claude.com/changelog/secure-form-pins-and-api-keys
30. <a id="ref-30"></a>Claude (Anthropic), "Have Claude find verification codes on Team plans" (2026-12-18) — https://claude.com/changelog/claude-finds-verification-codes
31. <a id="ref-31"></a>Claude (Anthropic), "Saved logins for Claude's browser tasks" (2026-12-18) — https://claude.com/changelog/saved-logins-for-browser-tasks
32. <a id="ref-32"></a>Kubernetes, "Releases" (최신 v1.38.0, 2026-12-16 16:26 UTC 확인) — https://github.com/kubernetes/kubernetes/releases
33. <a id="ref-33"></a>Kubernetes Blog, "Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta" (2026-12-17) — https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/
34. <a id="ref-34"></a>Google Cloud, "GKE release notes" (최신 2026-12-16, 확인 2026-12-19) — https://docs.cloud.google.com/kubernetes-engine/release-notes
35. <a id="ref-35"></a>CISA, "Known Exploited Vulnerabilities Catalog" (catalogVersion 2026.12.18, 확인 2026-12-19) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
36. <a id="ref-36"></a>CISA, KEV JSON 피드 (2026-12-18 19:46 UTC 배포, count 1,861) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
37. <a id="ref-37"></a>Mitel, "Mitel Product Security Advisory MISA-2026-0015" (Rev 3.0, 2026-12-17) — https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015
38. <a id="ref-38"></a>Acronis, "UPD-2612-a721-d5bc: Acronis Backup plugin for cPanel & WHM version 1.9.3 HF5" (2026-12-17 갱신) — https://security-advisory.acronis.com/api/v1/updates/UPD-2612-a721-d5bc
39. <a id="ref-39"></a>Acronis, "SEC-12765" (CVE-2026-152070) 및 "SEC-12778" (CVE-2026-152079) (확인 2026-12-19) — https://security-advisory.acronis.com/api/v1/advisories/SEC-12765
40. <a id="ref-40"></a>The Hacker News, "Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts" (2026-12-18) — https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html
41. <a id="ref-41"></a>Broadcom, "VMSA-2026-0012" (2026-12-17) — https://github.com/vmware/vcf-security-and-compliance-guidelines/blob/main/security-advisories/vmsa-2026-0012/README.md
42. <a id="ref-42"></a>SonicWall, "SNWLID-2026-0024" (CVE-2026-152654, 2026-12-17) — https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024
43. <a id="ref-43"></a>SecurityWeek, "SonicWall Fixes SMA 1000 Flaw After Suspected Attacks" (2026-12-18) — https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks/
44. <a id="ref-44"></a>The Hacker News, "Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft" (2026-12-18) — https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html
45. <a id="ref-45"></a>GitHub, "BerriAI/litellm Security Advisories" (2026-12-18) — https://github.com/BerriAI/litellm/security/advisories
46. <a id="ref-46"></a>LiteLLM, "v1.114.1" (2026-12-18 05:02 UTC) — https://github.com/BerriAI/litellm/releases/tag/v1.114.1
47. <a id="ref-47"></a>Node.js, "Node.js 26.15.1 fixes a critical vulnerability in JSON.parse" (2026-12-17) — https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability
48. <a id="ref-48"></a>GitHub Advisory Database, "Node.js: V8's JSON parser has a use-after-free" (CVE-2026-143945, 2026-12-17) — https://github.com/advisories/GHSA-X786-6GW9-P85P
49. <a id="ref-49"></a>ServiceNow, "TrustShare — December 2026 CVE batch" (2026-12-17) — https://trust.servicenow.com/notifications/99cabd23-2770-47ad-9145-bbe85dac7aa4
50. <a id="ref-50"></a>CNCF Blog, "Istio PQC Update" (2026-12-18) — https://www.cncf.io/blog/2026/12/18/istio-pqc-update/
51. <a id="ref-51"></a>GitHub Changelog, "AI Scan adds alerts for weak and classical cryptography" (2026-12-18) — https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/
52. <a id="ref-52"></a>GitHub Changelog, "GitHub Apps now trust Actions workflows as credentials" (2026-12-18) — https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/
53. <a id="ref-53"></a>GitHub Changelog, "Changelog" 목록 (2026-12-18 항목 확인) — https://blog.github.com/changelog/
54. <a id="ref-54"></a>AWS, "What's New — Recent Announcements" RSS (2026-12-18 UTC 항목 확인) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
55. <a id="ref-55"></a>AWS, "Amazon Aurora DSQL now supports three-active multi-Region cluster peering" (2026-12-18 19:32 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/
56. <a id="ref-56"></a>AWS, "Amazon Aurora DSQL now supports PostgreSQL triggers" (2026-12-18 19:23 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-triggers/
57. <a id="ref-57"></a>AWS, "AWS Lambda durable functions now supports stopping executions in bulk" (2026-12-18 17:37 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/
58. <a id="ref-58"></a>AWS, "AWS Control Tower AFT 1.25.0 adds AWS European Sovereign Cloud and security controls" (2026-12-18 22:43 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/
59. <a id="ref-59"></a>AWS, "Amazon Bedrock adds Claude Opus 5.5 in-region support in South Korea (Seoul)" (2026-12-18 08:00 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-claude-opus-5-5-seoul/
60. <a id="ref-60"></a>AWS, "AWS WAF introduces granular IP category labels for anonymization sources" (2026-12-18 08:00 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-ip-category-labels/
61. <a id="ref-61"></a>AWS, "SageMaker AI Inference Recommendations adds numeric performance targets" (2026-12-18 08:00 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/sagemaker-ai-performance-targets/
62. <a id="ref-62"></a>AWS, "Amazon SES now supports automatic domain verification with Domain Connect" (2026-12-18 08:00 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-domain-connect/
63. <a id="ref-63"></a>AWS, "Amazon RDS for Oracle now supports the December 2026 Monthly Recommended Patch" (2026-12-18 04:15 UTC) — https://aws.amazon.com/about-aws/whats-new/2026/12/rds-oracle-december-2026-mrp/
64. <a id="ref-64"></a>AWS, "Apache Iceberg materialized views now build entire data lake pipelines in SQL and run queries up to 9x faster" (2026-12-18 07:56 KST) — https://aws.amazon.com/about-aws/whats-new/2026/12/iceberg-materialized-views-for-data-pipelines/
65. <a id="ref-65"></a>Google Cloud, "Release notes" RSS (December 18, 2026 항목 확인 2026-12-19) — https://docs.cloud.google.com/feeds/gcp-release-notes.xml
66. <a id="ref-66"></a>Google Cloud, "Multiple MCP servers per hostname in Apigee" (2026-12-18) — https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/multiple-mcp-servers
67. <a id="ref-67"></a>Microsoft, Azure service updates RSS (확인 2026-12-19) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
68. <a id="ref-68"></a>Microsoft, "Generally Available: Azure Databricks Private network gateway" (2026-12-18 18:22 UTC) — https://azure.microsoft.com/updates?id=583590
69. <a id="ref-69"></a>Node.js, "Node.js 26.15.1 (LTS)" (2026-12-17) — https://nodejs.org/en/blog/release/v26.15.1/
70. <a id="ref-70"></a>Spring, "v4.0.11" GitHub release (2026-12-18 09:47 UTC) — https://github.com/spring-projects/spring-boot/releases/tag/v4.0.11
71. <a id="ref-71"></a>Spring, "v4.1.4" GitHub release (2026-12-18 09:48 UTC) — https://github.com/spring-projects/spring-boot/releases/tag/v4.1.4
72. <a id="ref-72"></a>Spring, "v4.2.1" GitHub release (2026-12-18 09:49 UTC) — https://github.com/spring-projects/spring-boot/releases/tag/v4.2.1
73. <a id="ref-73"></a>Go, "downloads JSON" (go1.27.5·go1.26.12 확인 2026-12-19) — https://go.dev/dl/?mode=json
74. <a id="ref-74"></a>Rust, "channel-rust-stable.toml" (1.100.1, 2026-11-27 확인 2026-12-19) — https://static.rust-lang.org/dist/channel-rust-stable.toml
75. <a id="ref-75"></a>Node.js, "dist index.json" (v26.15.1·v27.0.0-alpha.0.4.0 확인 2026-12-19) — https://nodejs.org/dist/index.json
76. <a id="ref-76"></a>kernel.org, "releases.json" (확인 2026-12-19) — https://www.kernel.org/releases.json
77. <a id="ref-77"></a>OpenTofu, "v1.13.12" (2026-12-17 14:19 UTC) — https://github.com/opentofu/opentofu/releases/tag/v1.13.12
78. <a id="ref-78"></a>GitHub, "opentofu Security Advisory GHSA-6v8p-grxf-g7q5" (2026-12-17) — https://github.com/opentofu/opentofu/security/advisories/GHSA-6v8p-grxf-g7q5
79. <a id="ref-79"></a>Docker, "moby Releases" (최신 docker-v29.10.2, 12-10 확인) — https://github.com/moby/moby/releases
80. <a id="ref-80"></a>containerd, "Releases" (최신 v2.4.3, 12-03 확인) — https://github.com/containerd/containerd/releases
81. <a id="ref-81"></a>HashiCorp, "terraform Releases" (최신 v1.17.3, 12-02 확인) — https://github.com/hashicorp/terraform/releases
82. <a id="ref-82"></a>The AI Drift, "AI news, Friday, December 18, 2026" (2026-12-18) — https://www.theaidrift.com/day/2026-12-18/
83. <a id="ref-83"></a>OpenAI, "GPT-6.3 Astra" (2026-12-11, 12-18 재보도 구분용) — https://openai.com/index/introducing-gpt-6-3-astra/
84. <a id="ref-84"></a>CNBC, "Google releases Gemini Helium AI model" (2026-12-18) — https://www.cnbc.com/2026/12/18/google-gemini-helium-ai-model.html
85. <a id="ref-85"></a>Hugging Face, "Community Blog & Articles" 목록 (2026-12-18 확인) — https://huggingface.co/blog
86. <a id="ref-86"></a>MCP, "modelcontextprotocol/servers v2.9.0" (2026-12-18 07:16 UTC) — https://github.com/modelcontextprotocol/servers/releases/tag/v2.9.0
87. <a id="ref-87"></a>GitHub Advisory, "server-filesystem GHSA-rppc-7pwm-qf4p" (2026-12-18) — https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p
88. <a id="ref-88"></a>GitHub Advisory, "mcp-server-git GHSA-3vc8-qc33-7g2j" (2026-12-18) — https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j
89. <a id="ref-89"></a>Model Context Protocol Blog, "The Official Swift SDK for MCP Reaches Tier 1" (2026-12-17) — https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/
90. <a id="ref-90"></a>MCP Registry, "v1.8.37" (2026-12-18 13:10 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.37
91. <a id="ref-91"></a>MCP TypeScript SDK, "v2.6.0" (2026-12-17 19:00 UTC) — https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.6.0
92. <a id="ref-92"></a>mcpspecyet, "What changed" (2026-12-18) — https://mcpspecyet.org/changes
93. <a id="ref-93"></a>GitHub Advisory, "LiteLLM GHSA-p8hg-wgxh-3m7x" (2026-12-18) — https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x
94. <a id="ref-94"></a>AI Agents Info, "MCP December 2026 Update" (2026-12-18) — https://www.aiagentsinfo.com/research/mcp-december-2026-security-advisories-registry-seps
95. <a id="ref-95"></a>Claude (Anthropic), "Smart Reports MCP is now available in beta" (2026-12-17) — https://claude.com/changelog/smart-reports-mcp
96. <a id="ref-96"></a>Databricks Blog, "The Databricks Decisions API is now generally available: 28x faster and 10x cheaper than frontier LLMs" (2026-12-17) — https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms
97. <a id="ref-97"></a>Databricks Blog, "Using Lakebase to make Lakebase more reliable" (2026-12-18) — https://www.databricks.com/blog/using-lakebase-make-lakebase-more-reliable
98. <a id="ref-98"></a>Hugging Face (NVIDIA), "Fine-Tuning NVIDIA Nemotron 3.5 Decision for Model Handoff in Agents" (2026-12-17) — https://huggingface.co/blog/nvidia/nemotron-decide-handoff
99. <a id="ref-99"></a>AWS Machine Learning Blog, "Introducing GLM 5.4 on Amazon Bedrock" (2026-12-18) — https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/
100. <a id="ref-100"></a>MLflow, "MLflow 3.18.2" (2026-12-17 17:52 UTC) — https://github.com/mlflow/mlflow/releases/tag/v3.18.2
101. <a id="ref-101"></a>vLLM, "Releases" (최신 v0.35.0, 12-08 확인) — https://github.com/vllm-project/vllm/releases
102. <a id="ref-102"></a>Arize, "arize-phoenix v23.1.0" (2026-12-18 18:32 UTC) — https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v23.1.0
103. <a id="ref-103"></a>Langfuse, "v4.101.0" (2026-12-17 22:32 UTC) — https://github.com/langfuse/langfuse/releases/tag/v4.101.0
104. <a id="ref-104"></a>OpenTelemetry, "Collector Releases" (최신 v0.167.0, 12-11 확인) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases
105. <a id="ref-105"></a>Prometheus, "Releases" (최신 v3.17.0, 12-11 확인) — https://github.com/prometheus/prometheus/releases
106. <a id="ref-106"></a>MIT Technology Review, "The shocking methane math of the data center boom" (2026-12-18) — https://www.technologyreview.com/2026/12/18/1154010/the-shocking-methane-math-of-the-data-center-development-boom/
107. <a id="ref-107"></a>Grist, "Gas plants planned for US data centers could rival Canada's emissions" (2026-12-18) — https://grist.org/business/gas-plants-planned-for-us-data-centers-could-rival-canadas-emissions/
108. <a id="ref-108"></a>Colorado Sun, "Xcel Energy tariff on data centers OK'd by Colorado regulators" (2026-12-18) — https://coloradosun.com/2026/12/18/colorado-utility-commission-oks-excel-energy-tariff-on-data-centers/
109. <a id="ref-109"></a>The Texan, "Public Utility Commission Takes Up Recent Data Center, Power Grid Reports" (2026-12-18) — https://thetexan.news/issues/energy/public-utility-commission-takes-up-recent-data-center-power-grid-reports/article_98c5da62-deac-4afd-9efc-af7e8dc1fa51.html
110. <a id="ref-110"></a>The Verge, "Meta's massive AI data center is putting Congress' new permitting law to the test" (2026-12-18) — https://www.theverge.com/ai-artificial-intelligence/1058774/meta-ai-data-center-baaja-permitting-law
111. <a id="ref-111"></a>토스 테크, "페이퍼 제로 #2: 개발 없이 만드는 접수 화면" (2026-12-18) — https://toss.tech/article/paper-zero-2
112. <a id="ref-112"></a>토스 테크, "더 빠르고 안전하게: 토스증권 셀프서비스 ML 플랫폼 구축기" (2026-12-16) — https://toss.tech/article/securities-ml-platform
113. <a id="ref-113"></a>토스 테크, "은행 망 안에서 WebRTC로 영상 인증 시스템 만들기" (2026-12-16) — https://toss.tech/article/webrtc-video-verification
114. <a id="ref-114"></a>토스 테크, "폭발하는 수요를 감당하는 토스증권 LLM 게이트웨이 구축기" (2026-12-15) — https://toss.tech/article/securities-llm-gateway
115. <a id="ref-115"></a>카카오테크 (최신 2026-12-17, 확인 2026-12-19) — https://tech.kakao.com/
116. <a id="ref-116"></a>NAVER D2 (최신 2026-12-15, 확인 2026-12-19) — https://d2.naver.com/helloworld
117. <a id="ref-117"></a>우아한형제들 기술블로그 (최신 2026-12-08, 확인 2026-12-19) — https://techblog.woowahan.com/
118. <a id="ref-118"></a>LY Corporation Tech Blog (최신 2026-12-11, 확인 2026-12-18) — https://techblog.lycorp.co.jp/ko
119. <a id="ref-119"></a>위시켓 프로젝트 목록 (확인 2026-12-19 08:00 KST) — https://project.wishket.com/project/
120. <a id="ref-120"></a>위시켓, "LangChain/LangGraph 기반 제조공정 최적화 AI Agent 개발" (2026-12-18 등록, 마감 2027-01-01) — https://project.wishket.com/project/160214/
121. <a id="ref-121"></a>위시켓, "Java/Spring Boot 기반 카드사 대내외 인터페이스 시스템 리뉴얼" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160198/
122. <a id="ref-122"></a>위시켓, "Java/JSP/Oracle 기반 기업 웹 시스템 운영 및 API 개발" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160209/
123. <a id="ref-123"></a>위시켓, "기업 홈페이지 1년 유지보수 (Java 기반·콘텐츠 수정·오류 대응)" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160194/
124. <a id="ref-124"></a>위시켓, "아이티젠 플랫폼(formde) 기반 증권사 MTS 화면 프론트엔드 개발" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160189/
125. <a id="ref-125"></a>위시켓, "AI 솔루션·SaaS 기반 영상 제작사 신사업 PM" (2026-12-17 등록, 마감 2026-12-31) — https://project.wishket.com/project/160192/
126. <a id="ref-126"></a>위시켓, "Python 기반 금융권 채널계 차세대 ML·DL 분석 모형 개발" (2026-12-16 등록) — https://project.wishket.com/project/160161/
