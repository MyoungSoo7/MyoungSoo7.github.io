---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-29"
date: 2026-12-29 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, PaperCut, CVE-2026-160619, Anthropic, Ansible-Galaxy, Red-Hat, Lava, UI-TARS, CVE-2026-81735, MCP, Umber-Finch, Claude-Desktop, DeClaude, OpenSSH, CISA, KEV, NVD, ArangoDB, Wyoming, Arizona, DT-OCR, Duo-1.2, MiniMax-H3, Kimi-K3.2-Flash, Dexmal, DM1-Flash, AWS, Bedrock-Managed-Agents, Codex, AgentCore, Azure, CNCF, Kyverno, Gateway-API, man-pages, OpenTofu, Go-1.28rc1, Rust, 수출통제-현대화법, Megaspeed, MITNC, Hinton, Reuters, 카카오, 하츠, 모두의-AI, Codex-Cloud, Pydantic-AI, FastAPI, FastMCP, MCP-Registry, Phoenix, Velopers, 위시켓]
---

2026-12-28(월)과 12-29 아침 사이에 나온 1차 출처를 정리했습니다. **오늘의 주제는 "연말에 열린 보안 창(窓) — 예고대로 나온 PaperCut 패치, 오프라인이 된 Ansible Galaxy, 악용 중인 MCP 서버 RCE, 그리고 Claude Desktop의 숨은 기기 검사"입니다.** PaperCut은 12-24 예고 그대로 **12-29 10:00 AEDT(12-28 23:00 UTC = 08:00 KST)에 NG/MF 26.0.8·25.0.15**를 공개하며 **CVE 7건**을 공시했습니다 — 최대 4개 취약점을 연쇄하면 원격 코드 실행이고, **그중 2건의 출처가 Anthropic 보안 연구진**입니다. 같은 시간 Ansible 커뮤니티는 **Ansible Galaxy 침해를 공식 확인**하며 사이트를 내렸습니다(Lava: 12-07 공격·12-26 발견). ByteDance **UI-TARS-desktop MCP 서버의 무인증 RCE CVE-2026-81735(CVSS 10.0)**는 VulnCheck 카나리에서 악용 중인데 npm `@latest`는 여전히 취약합니다. **OpenSSH 10.7**은 `ssh-keygen` 기본 키를 ed25519에서 ECDSA NIST P-384로 바꾸고 PQC 하이브리드를 기본 선호로 올렸으며, 수많은 보안 수정 중 상당수는 Anthropic의 OSS 스캐너가 찾았습니다. AI 쪽에서는 **Claude Desktop의 숨은 기기 검사 'Umber Finch'**가 12-28 판올림(20.3155.2·19.39161.8)에서 빠졌고, HN에는 "Time to DeClaude"와 검사 도구가 올라왔습니다. 모델은 **Ant inclusionAI DT-OCR-1.0**(0.8B·Apache-2.0)·**Duo 1.2 증류/FP8**(MiniMax H3 커뮤니티 라이선스로 한국·미국·EU·영국 제외)·**Kimi K3.2 Flash API 개방**($0.30/$1.20)·**Dexmal DM1-Flash**(5B VLA)가 나왔습니다. CSP는 **AWS Bedrock Managed Agents for OpenAI 프리뷰**가 OpenAI Codex 하네스를 Bedrock에서 돌리는 소식, 정책은 트럼프의 **수출통제 현대화법 서명 거부·자동 발효**, 싱가포르의 **Megaspeed 기소**(576개 서버·$161.8M), **MITNC-1.0 17,628개 저장소**, 4개 주 검찰 소송에 붙은 **연구원 7명 선언서**가 겹쳤습니다. CISA KEV는 **1,870건(+3)**, NVD 12-28 CRITICAL은 **40건**(ArangoDB 5건·PaperCut SMTP 9.8·sshpiper 10.0), Linux는 **man-pages 유지보수자 Alejandro Colomar의 중단** 선언이 LWN에 올라왔습니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **보안 — PaperCut NG/MF 26.0.8·25.0.15 공개(12-29 08:00 KST). CVE 7건, 최대 4개 연쇄 RCE, CVE 2건 출처가 Anthropic.** 12-24 예고 그대로 공개. **CVE-2026-160619**(MF Java 역직렬화 RCE, 9.2)·**CVE-2026-160620**(유니코드 정규화 권한 상승, 9.2, **Anthropic**)·160621(7.5)·160616(7.1)·**160617**(민감 설정 노출, 7.1, **Anthropic**)·150054(6.3)·160618(5.9). 인터넷 노출 서버 표적 공격 보고 접수. 26.x→26.0.8, 25.x→25.0.15(12-10 Print Provider 수정은 미포함), 24 이하 백포트 없음. IoC에 **89.124.117.240**·`server/lib-ext/` 플러그인·`server.log` 변조 [[1]](#ref-1) [[2]](#ref-2).
- **보안 — Ansible Galaxy 침해 공식 확인(12-28 14:20 UTC), 12-26부터 오프라인.** 자격증명 회전·전 Galaxy 세션 무효화, 복구 ETA 없음. Lava: **12-07 제로데이 익스플로잇**, 12-26 발견·Red Hat 신고. StepSecurity는 12-07~26 게시 **컬렉션 버전 1,026개**를 점검해 **악성 변경 없음**을 확인했지만 "전면 안전 선언은 아님". 추정 원인은 임포터의 `ansible-doc` 실행으로 컬렉션 코드가 워커에서 실행된 것, Red Hat은 12-27 `run_ansible_doc = False` 커밋. 보도: AWS 액세스 키·관리자 자격증명 획득. Ansible 15.2.0·community.general 14.2.0 릴리스 보류 [[5]](#ref-5) [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9).
- **보안 — ByteDance UI-TARS-desktop MCP 서버 CVE-2026-81735(CVSS 10.0) 악용 중.** host 미지정 시 `'::'`(전체 인터페이스) 바인딩 + 인증 미들웨어 없음 → 무인증 `run_command` RCE. 수정은 소스(07-01 PR #1918)에만, **버전은 1.2.4 그대로라 npm `@latest`가 여전히 취약**, 저장소는 11-09 아카이브. VulnCheck 자체 KEV 등재(추적상 12-26), CISA KEV엔 없음. DNS 리바인딩 결함(GHSA-h392-jwjc-v348, 9.6) 미패치. **stdio로 돌리거나 HTTP면 `--host 127.0.0.1`** [[10]](#ref-10) [[11]](#ref-11) [[12]](#ref-12) [[13]](#ref-13).
- **보안 — OpenSSH 10.7(12-28).** `ssh-keygen` 기본 키 타입 **ed25519→ECDSA NIST P-384**, PQC 하이브리드(ssh-mldsa44-ed25519·ssh-mldsa87-p384) 기본 선호, 복합 ML-DSA-87/P-384 인증서·ES384 FIDO 키, LDNS/DNSSEC 통합은 실험적 강등. 2.5개월 커밋이 2025년 전체보다 많고 **Anthropic OSS 스캐너**가 다수 보고 [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22).
- **보안 — CISA KEV 1,870건(+3, 마감 12-31) · NVD 12-28 CRITICAL 40건.** 새 KEV는 **SonicWall SMA1000**(CVE-2026-152654)·**Movable Type**(CVE-2026-139968)·**Rocket RTE Web**(CVE-2026-155261). 12-28 CRITICAL은 **ArangoDB 5건**·PaperCut SMTP 9.8·sshpiper 10.0·TRENDnet 10.0·Mercury 10.0·Systancia 10.0 등 셀프호스팅·백업 도구에 몰림 [[3]](#ref-3) [[4]](#ref-4).
- **보안 — Wyoming 주 비상사태(12-28)·개인정보 유출 확인 · University of Arizona 12-24 침해.** Wyoming은 12-25 공격이 **AI 지원 정황**·머신 키 탈취 시도, `AI 에이전트 지원 공격으로 비상사태를 선언한 4번째 주`라고 밝혔습니다. Arizona는 NetID 시스템 오프라인·겨울 학기 연기 [[23]](#ref-23) [[24]](#ref-24) [[25]](#ref-25) [[26]](#ref-26) [[27]](#ref-27).
- **AI·프라이버시 — Claude Desktop 'Umber Finch' 제거(12-28).** LiteLoaderCC 분석: 네이티브 쿼리 153회·136필드(TPM 키·보안 상태·포트·5초 키 입력 횟수). Addy Osmani "계정 농장·재판매 적발 테스트, 채팅 안 읽음, 중단". 12-28 **20.3155.2·19.39161.8**에서 파일 제거 확인. HN "Time to DeClaude" 788점 [[14]](#ref-14) [[15]](#ref-15) [[16]](#ref-16) [[17]](#ref-17) [[18]](#ref-18) [[19]](#ref-19).
- **AI 모델 — Ant DT-OCR-1.0(12-28) · Duo 1.2 증류·FP8 · Kimi K3.2 Flash API 개방 · Dexmal DM1-Flash.** DT-OCR은 0.8B·Apache-2.0·OmniDocBench v1.6 97.83 자체 신고. Duo 1.2는 **한국·미국·EU·영국 제외** MiniMax H3 커뮤니티 라이선스. Kimi K3.2 Flash는 $0.30/$1.20·캐시 히트 $0.006·1M 컨텍스트. DM1-Flash는 5B VLA·Apache-2.0 [[33]](#ref-33) [[35]](#ref-35) [[38]](#ref-38) [[40]](#ref-40) [[43]](#ref-43).
- **에이전트 — Codex 0.181.0-alpha.33·.34 · Codex Cloud iPhone/iPad 프리뷰 · Pydantic AI v2.85.0 · FastAPI MCP 내장.** Codex 정식은 아직 0.180.0. Codex Cloud가 브라우저에서 iOS 앱 라이브 프리뷰(Xcode 불필요, 설치는 Mac 필요). Pydantic AI는 `MCP(include_skills=True)` 등. FastAPI는 `app.mcp()`로 MCP 서버 내장(단, **FastAPI 의존성은 MCP 도구에 적용되지 않음**) [[93]](#ref-93) [[95]](#ref-95) [[98]](#ref-98) [[106]](#ref-106).
- **CSP — AWS Bedrock Managed Agents for OpenAI(BMA) 프리뷰(12-28).** **OpenAI Codex 하네스**를 Bedrock 관리 기능으로, IAM·SigV4·CloudTrail, AgentCore Runtime exec 서버, 세션·컴팩션·서브에이전트·스킬·스티어링. ap-south-1·us-east-1/2·us-west-2, 프리뷰 별도 요금 없음. Azure는 SQL DB Hyperscale 원클릭 업그레이드 프리뷰, GCP는 12-26이 최신 [[45]](#ref-45) [[46]](#ref-46) [[54]](#ref-54) [[51]](#ref-51).
- **정책 — 수출통제 현대화법 서명 거부·1-1 자동 발효 · Megaspeed 기소 · MITNC-1.0 17,628 저장소 · 4개 주 AG 선언서 · Hinton.** 트럼프: "서명 안 하지만 진행 허용" — Blackwell급은 사실상 금지, H200은 15일 의회 통보 후 허용. 싱가포르는 Megaspeed에 H800 서버 576대($161.8M) 이전 공모 혐의 2건. MITNC.fyi 12-28 23:14 UTC 기준 17,628개 저장소. Reuters가 12-28 공개한 선언서 7명은 OpenAI·Anthropic 안전 절차 축소를 주장(회사 측 반박). Hinton은 "2027년 체르노빌"·오픈 웨이트 금지 주장 [[76]](#ref-76) [[79]](#ref-79) [[81]](#ref-81) [[84]](#ref-84) [[86]](#ref-86).
- **국내 — 카카오 '하츠' CBT 12-29 개시 · 모두의 AI 2027 로드맵 · 피클 WAU 314만.** 청와대 기자간담회(12-28): 교육·세무·금융·취업·건강 확장, SKT 에이닷올에 1월 초 A.X K3 중간 모델, KT KTX 예매 12-31. 와이즈앱 12-21~27 WAU: 피클 314만 1,670명·뮤즈 172만 7,001명·버드 90만 628명 [[87]](#ref-87) [[89]](#ref-89) [[90]](#ref-90) [[91]](#ref-91) [[92]](#ref-92).
- **인프라 — Linux man-pages·shadow 유지보수 중단(12-25 메일, LWN 12-28) · OpenTofu 보안 패치 · Go 1.28rc1 게시.** Colomar: 후원사 5→3곳, $110k→$75k. OpenTofu 1.13.14·1.12.16은 심링크 우회 유출 결함(GHSA-9jm2-7fph-28cr) 수정 [[59]](#ref-59) [[60]](#ref-60) [[62]](#ref-62) [[63]](#ref-63) [[67]](#ref-67).

---

## 1. AI & ML (DT-OCR-1.0 · Duo 1.2 증류/FP8 · Kimi K3.2 Flash API · Dexmal DM1-Flash)

**Ant inclusionAI — DT-OCR-1.0 (12-28 06:04 UTC, Apache-2.0)** [사실·벤더 주장] [[33]](#ref-33) [[34]](#ref-34) [[38]](#ref-38)

| 항목 | 내용 |
| --- | --- |
| 무엇 | **0.8B 경량 문서 OCR** — Ant Digital Technologies가 **Qwen3.5** 파인튜닝. 인쇄 텍스트, 수식(LaTeX), 표 구조(OTSL→`dtocr` 툴킷으로 HTML 변환) 인식 |
| 사용 | 잘린 `text`·`table`·`formula` 이미지를 `transformers`(5.9.0)·`vLLM`으로 직접 실행. 전체 페이지는 **PP-DocLayoutV4**와 조합해 레이아웃·읽기 순서 감지 후 Markdown·JSON 출력 |
| 점수(자체) | **OmniDocBench v1.6 97.83**(1,651쪽) 1위 주장 — Text Edit 0.0251, Formula CDM 98.90, Table TEDS 97.11·TEDS-S 98.75. **Real5-OmniDocBench 94.07**(18개 비교 중 2위, 단 PaddleOCR-VL-1.8 계열 점수는 자기 평가 설정). 두 벤치 평균 95.95에 **4.09 pages/s**(A800 1장·동시성 160), HPS로 6.77 pages/s |
| 상태 | 기술 보고서 "Coming Soon", **제3자 재현 없음**. 같은 날 `bartowski/DT-OCR-1.0-GGUF` 커뮤니티 양자화 게시 |

- [추론] OCR은 표·수식이 섞인 사내 문서를 RAG에 넣을 때 가장 먼저 부딪히는 병목입니다. 0.8B면 GPU 1장에서 여러 장을 동시에 돌릴 수 있으니, **자사 스캔 문서 100쪽으로 표 TEDS와 수식 CDM을 직접 재는 것**이 가장 값싼 검증입니다.

**inclusionAI(Ant) — Duo 1.2: 4스텝 증류·ModelOpt FP8 overlay (12-27 게시, 12-28 갱신)** [사실·제3자 정리] [[35]](#ref-35) [[36]](#ref-36) [[37]](#ref-37) [[38]](#ref-38) [[39]](#ref-39)

- **풀듀플렉스 오디오·비주얼 월드 모델** — 사용자의 말과 영상을 보고 **동기화된 음성+영상**으로 실시간 응답. `Duo-1.2-causal-base`(Intent v2.1.3 어댑터·비디오/오디오 코덱·음성 인식기·강제 정렬기 포함) 위에 얹는 **4스텝 증류 Realization overlay**(PyTorch DCP)와 **ModelOpt FP8 양자화**(약 2.8GB×18 shard, per-channel). vLLM-Omni·SGLang-Omni 스트리밍 서버. 틱 = 17프레임(24fps, 약 708ms) = 비디오 latent 5·스테레오 오디오 latent 29.
- 서빙 예시는 **GPU 8장**(Intent TP4·Realization TP8·코덱 4레인), 동시 대화 1개. base+FP8 약 **187GiB**. 3시간 세션은 첫 10블록 유지·20청크마다 이력 절단 메모리 정책.
- **라이선스가 본론**: `minimax-h3-community-license` — 적용 지역에서 **EU·영국·한국·미국 제외**, 연 매출 **$20M 초과 시 서면 승인**, 출력물을 다른 모델 학습에 쓰는 것 금지. 코드 저장소는 Apache 2.0. MiniMax H3에서 초기화 후 Duo 팀이 학습.
- [추론] 파일은 받아도 **한국 사업장에서는 쓸 수 없는 조건**입니다. 오픈 웨이트라도 README의 라이선스 **태그**가 아니라 LICENSE 본문·적용 지역을 먼저 봐야 한다는 최신 사례입니다.

**Moonshot AI — Kimi K3.2 Flash, Kimi API 정식 개방 (12-28)** [사실] [[40]](#ref-40) [[41]](#ref-41) [[42]](#ref-42)

| 모델 | 입력 /MTok | 출력 /MTok | 캐시 히트 | 5분 캐시 쓰기 | 1시간 캐시 쓰기 |
| --- | --- | --- | --- | --- | --- |
| **kimi-k3.2-flash** | **$0.30** | **$1.20** | **$0.006** | $0.30 | $0.60 |
| kimi-k3.1-pro | $2.00 | $10.00 | $0.20 | $2.00 | $4.00 |
| kimi-k3.1-pro-highspeed | $4.00 | $20.00 | $0.20 | $4.00 | $8.00 |

- 12-27까지 "Kimi API Platform에 아직 없음"이던 가격 페이지가 12-28 개통. K3 시리즈 공통 **1,048,576 토큰** 컨텍스트, 기본 컨텍스트 캐시 TTL 5분. 문서: reasoning effort·스트리밍·비전 입력·툴 호출·1M 컨텍스트. 12-22 발표된 Flash의 앱·Kimi Work·Kimi Code 선출시에 이어 **API·Vercel AI Gateway** 경로가 열림. **오픈 웨이트는 12-28 기준 Moonshot HF 계정에 미게시** [미확인: 향후 일정].
- [추론] K3.1 Pro의 1/7 입력·1/8 출력 가격에 1M 컨텍스트라, **대량 분류·요약·에이전트 백그라운드 작업**에 사는 Flash의 전형입니다. 다만 `$0.006` 캐시 히트는 **같은 프리픽스 재사용**을 전제로 하니, 프롬프트 앞단을 고정하는 설계가 비용의 대부분을 결정합니다.

**Dexmal — DM1-Flash (HF 12-25 생성·12-28 14:31 UTC 갱신, 보도 12-28)** [사실·벤더 주장] [[43]](#ref-43) [[44]](#ref-44)

- **약 5B VLA(비전-언어-액션)** — 카메라 영상+지시문을 로봇 행동으로 변환. **Qwen3.5-4B** 파인튜닝, **Apache-2.0**(가중치·코드). 자체 제로샷 실물 로봇 테스트 534회 중 336 성공(**62.92%**), 시뮬레이션 벤치 별도. 추가 지도학습 코드는 후속 예정. 제3자 재현 없음.

## 2. 에이전트 프레임워크 (Codex alpha.33·.34 · Codex Cloud iPhone 프리뷰 · Pydantic AI v2.85.0 · FastAPI MCP 내장 · GitHub 트렌드)

**Claude Code · Agent SDK** [사실·부재] [[97]](#ref-97)

- 최신은 **v2.1.358**(12-24 03:55 UTC) 그대로, 12-27~28 신규 릴리스 없음.

**OpenAI Codex — 0.181.0-alpha.33·.34 (12-28)** [사실] [[93]](#ref-93) [[94]](#ref-94)

| 태그 | 시각(UTC) | | 태그 | 시각(UTC) |
| --- | --- | --- | --- | --- |
| 0.181.0-alpha.33 | 12-28 06:53 | | 0.181.0-alpha.34 | 12-28 17:39 |

- 릴리스 본문은 모두 "Release 0.181.0-alpha.N" 한 줄 **[미확인: 변경 내역]**. **0.181.0 정식은 아직 없고** 최신 정식은 **0.180.0**(12-23 01:47 UTC). 12-27 alpha.24~.32에 이어 이틀간 **알파 11개**.
- **Codex Cloud — iPhone/iPad 앱 라이브 프리뷰 (12-28)** [사실] [[95]](#ref-95) [[96]](#ref-96): ChatGPT(데스크톱·모바일)의 Codex Cloud에서 iOS·iPadOS 앱을 설명하면 Codex가 빌드하고 **채팅 옆 브라우저에서 바로 실행·조작**하며 수정 요청을 반복. "Xcode 설정 불필요"(프리뷰는 SwiftUI 일부 지원), **네이티브 빌드·서명·설치는 여전히 Mac+Xcode 필요**. ChatGPT **Plus·Pro·Business**의 Codex Cloud 사용자 대상. 데모는 스노보드 게임에 Flip 버튼을 추가.
- [추론] "아이폰만으로 iOS 프로토타입"은 진입 장벽을 낮추지만 브라우저 프리뷰는 배포물이 아닙니다. 실제 App Store 제출 단계는 여전히 Mac이 남습니다.

**Pydantic AI v2.85.0 (12-28 17:07 UTC)** [사실] [[98]](#ref-98)

- 기능: `DurableTraits.deferred_replay_patches`(실행 시작 시 온디맨드 능력 요청), `RunContext.run_error`(on_deactivate가 종료 사유 판별), `DynamicWorkflow`·`RepoContext`의 run-scoped 부분이 compaction 후에도 유지(`lifetime='run'`), `SubAgents`(defer_loading=True)의 미드런 로드 후 task control, **`MCP(include_skills=True)`로 MCP 서버 스킬을 지연 로드 능력으로 노출**, Pax `/copy`, `MemoryState` 스냅샷, `BedrockAgentCoreSandboxBackend`에서 `executeCode` 1회로 파일 읽기.

**그 밖 프레임워크** [사실·부재] [[99]](#ref-99) [[100]](#ref-100) [[101]](#ref-101) [[102]](#ref-102) [[103]](#ref-103)

- **CrewAI 1.15.56**(12-27), **Agno v3.3.6**(12-23), **LangGraph 1.3.6**(12-22), **ADK Python v1.40.0·v2.17.1**(12-17~18), **OpenAI Agents SDK v0.30.0**(12-24) 그대로.
- **GitHub Changelog** [[104]](#ref-104): 최신 12-26 20:43 UTC "Secret scanning adds Anthropic and Baseten detectors" 그대로. 12-27~28 신규 없음.
- **GitHub 트렌드** [[105]](#ref-105) (Upstar, 12-28 22:47 UTC): 주간(12-22~28) 상위는 **PycKamil/skyfall**(+3,176★, 로컬 macOS computer-use·Gemma·Apple Core AI), **pingdotgg/t3os**(+1,751★, "OS for your agents", 초기 알파), **thom-heinrich/piratecontextprotocol**(+1,273★, PCP — 링크 하나로 LLM을 연결). 622개 저장소 합산 +189,580★(전주 대비 10% 감소). 순위는 품질 보증이 아니며 도배·홍보가 섞입니다.

## 3. Kubernetes (공식 신규 없음 · CNCF 12-28 Kyverno+Gateway API)

- **Kubernetes 공식** [사실·부재] [[55]](#ref-55) [[56]](#ref-56): 공식 블로그 최신은 **12-23 "Kubernetes v1.38: Per-Pod PID Limits in Alpha"** 그대로. 최신 버전 **v1.38.0**(12-16). 12-24~28 신규 없음.
- **CNCF 블로그 12-28** [[57]](#ref-57) [[58]](#ref-58): **"Policy as code for multi-tenant AI inference with Kyverno and the Gateway API"** — Kyverno 정책과 Gateway API로 멀티테넌트 AI 추론 라우팅을 정책 코드로 표현하는 글. 12-28 12:00 UTC.
- **GKE 릴리스 노트** [[52]](#ref-52): 최신 **December 23, 2026** 그대로.
- [추론] 모델 서빙이 클러스터 안으로 들어오면 테넌트별 모델·토큰·경로 제한을 **Kyverno/Gateway API 계층**에 거는 패턴이 표준화되는 흐름입니다. [미확인: 글의 예제 매니페스트별 필드 검증].

## 4. 보안 (PaperCut 패치 공개 · Ansible Galaxy · UI-TARS RCE · OpenSSH 10.7 · KEV 1,870 · NVD 40 · Wyoming·Arizona)

**PaperCut NG/MF 26.0.8·25.0.15 공개 (12-29 10:00 AEDT = 12-28 23:00 UTC = 12-29 08:00 KST)** [사실·벤더 공시] [[1]](#ref-1) [[2]](#ref-2)

- 12-24 예고 그대로 공개. **"인터넷 노출 PaperCut 서버에 대한 표적 공격 보고를 받았고, 여러 취약점을 결합하면 Application Server에서 원격 코드 실행이 가능함을 확인했다."** 공격은 **최대 4개 취약점을 연쇄 + 여러 단계**. 공시·테스트·분석에 **Anthropic 보안 연구진**과 **Attack Delta**(연쇄 분석·수정 독립 검토)가 기여, 최초 보고·분석은 **Aharon Shuvax**.

| CVE | 취약점 (유형) | CVSS 4.0 | 출처 |
| --- | --- | --- | --- |
| **CVE-2026-160619** | PaperCut MF: Java 역직렬화 원격 코드 실행(디바이스 통합이 신뢰할 수 없는 데이터 역직렬화, CWE-502) — 네트워크 접근+민감 위치 파일 작성 가능해야 함 | 9.2 CRITICAL | Aharon Shuvax |
| **CVE-2026-160620** | MF/NG: **유니코드 처리 부적절 권한 상승**(CWE-176) — 인증 계정이 아니라 정규화된 사용자명으로 권한 판정 → 관리자와 같은 정규화 이름 계정 등록 | 9.2 CRITICAL | **Anthropic** |
| CVE-2026-160621 | MF: 카드 번호 변환 스크립트 제한 불충분(22.1.1 이전 업그레이드 잔존 설정, CWE-453) — 업그레이드 시 레거시 와일드카드 제거 | 7.5 HIGH | Ismail Kamran (Echo Secure) |
| CVE-2026-160616 | MF/NG: 외부 API 권한 검사 누락(CWE-863) — 비권한 인증 사용자가 제한된 설정·통합 변경 | 7.1 HIGH | Aharon Shuvax |
| CVE-2026-160617 | MF: 민감 설정 노출(CWE-184) — 외부 API 거부 목록을 **이름 정규화 전에** 적용 | 7.1 HIGH | **Anthropic** |
| CVE-2026-150054 | MF/NG: Release Station 인증 토큰 생성의 불충분한 무작위성(CWE-330) | 6.3 MEDIUM | Ismail Kamran (Echo Secure) |
| CVE-2026-160618 | MF: 스캔 대상 검증 부족(CWE-73) — 권한 있는 공격자가 scan-to-folder로 임의 폴더에 파일 작성 | 5.9 MEDIUM | Aharon Shuvax |

- **영향·버전**: Windows·Linux·macOS의 모든 NG/MF. 26.x≤26.0.7 → **26.0.8**(12-10 공지 업데이트분도 포함해 다시). 25.x≤25.0.14 → **25.0.15** 또는 26.0.8. 24.x 이하는 **26.0.8로 이동**(24 이하 백포트 없음). Hive·Pocket·Mobility Print·Print Deploy는 영향 없음. **25.0.15는 12-10 공지의 Linux·macOS Print Provider 수정은 미포함**.
- **업그레이드**: Application Server·Site Server·보조 프린트 서버를 **같은 릴리스 계열로 함께**. 별도 PC의 Release Station은 12-10 하드닝 단계를 마쳤어야 연결 유지. 업그레이드 체크리스트에서 기능 변화 확인(카드 스크립트, Release Station 등).
- **IoC(업그레이드 후에도 점검)**: 관리자를 흉내 낸 계정·빠르게 만들고 삭제한 계정·예상치 못한 관리자 권한 변경, 팀이 추가하지 않은 스캔 액션·Site Server·설정, `[install dir]/server/lib-ext/`의 낯선 `*.jar`(대개 비어 있음), 짧아지거나 변조된 `server.log`, 설명 없는 서비스 재시작, **89.124.117.240** 등 낯선 주소로의 아웃바운드, 로그 문자열 `created a new scan action: "Scan to Archive"`·`server "pcsite" (pcsite.local)`·`New internal user account created via card self-registration`. 침해 의심 시: 백업 보관 → Application Server 완전 와이프·재설치 → 의심 행위 이전의 정상 백업 복원.
- **PaperCut FAQ 그대로**: "보안 업데이트가 나오면 공격자가 변경분을 분석해 미패치 서버용 익스플로잇을 개발한다. **AI가 산업 전반에서 이 과정을 가속**해 패치 창이 작아지고 있다" → 연휴를 뚫고 공개한 이유(**활성 악용 정보 입수**). "내부 서버도 '더 안전하지만 안전하진 않다'", "스캐너의 버전 경고는 침해가 아니라 패치 필요 표시".
- **PaperCut SMTP(별개 오픈소스 제품) 주의**: 같은 날 NVD에 **CVE-2026-160657**(9.8) — PaperCut SMTP 8.0.0~8.1.1 `PUT /api/rules` 무인증 Invoke Process 규칙 저장 → SMTP 1통으로 임의 프로그램 실행. **8.1.1**로 업데이트 [[4]](#ref-4).

**Ansible Galaxy 침해 — 커뮤니티 공식 확인, 12-26부터 오프라인** [사실·당사자 공지] [[5]](#ref-5) [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9)

- **공지**: 12-26 16:25 UTC "galaxy.ansible.com 유지보수로 중단" → **12-28 14:20 UTC 갱신**: "Ansible Community Galaxy 관련 **보안 사고**를 인지, 사고 대응 절차 가동. **사이트 오프라인, 자격증명 회전, 모든 Galaxy 세션 무효화** 조치. 조사 중이며 사이트는 오프라인 유지, ETA 없음." 12-28에 사고를 공식 확인.
- **Lava Research(12-28)**: **12-26 제로데이 익스플로잇으로 프로덕션 인프라 침해를 발견**, 같은 날 Red Hat Product Security에 신고. **공격은 12-07**에 이뤄짐. "공격 속도로 보아 AI 도구가 쓰였을 가능성". 12-07 이후 Galaxy(미러·캐시 포함)에서 받은 컬렉션의 무결성(당시 저장한 체크섬·서명) 확인 권고. 기술 세부는 Red Hat과 조율 공개까지 보류.
- **StepSecurity 분석(12-28)**: 12-07~26 Galaxy가 게시한 **컬렉션 버전 1,026개** 전수 확인 — git 태그와 파일 단위 일치 374개, 이전 버전과 비교해 변경 검토 652개, **사용자가 설치하는 컬렉션에 악성 변경 없음**. 인기 150개 컬렉션의 독립 미러 487개 버전 바이트 일치(불일치 3건은 비악성). "**전면 안전 선언은 아님** — 공개 미러가 보존한 범위의 결론". 추정 원인: 업로드 컬렉션에 대해 임포터가 `ansible-doc`을 실행하고, `ansible-doc`이 컬렉션 파이썬 파일을 import해 **워커 안에서 코드가 실행**됨. 워커는 PostgreSQL 비밀번호·스토리지 자격증명·Kubernetes 서비스 계정 토큰 보유 → 퍼블리셔 계정 누구나 서버에서 코드 실행 가능. **Red Hat은 12-27 `galaxy_ng`에 `run_ansible_doc = False`를 커밋**(호스팅 Automation Hub 배포 설정 파일도 포함). 공격자 업로드(12-07 09:11~09:22 UTC, 한 네임스페이스 14건)는 클라우드·클러스터 자격증명, DB, **사용자 GitHub OAuth 토큰**, 관리자 비밀번호 해시를 겨냥.
- **보도**: **AWS 액세스 키·관리자 자격증명 획득**(컬렉션 변조 여부는 미확립). **Ansible 15.2.0·community.general 14.2.0 릴리스 보류**.
- [추론] 교훈은 **레지스트리의 문서 빌드 단계가 코드 실행기가 된다**는 점입니다. Ansible을 쓰는 조직은 ①12-07~26 받은 컬렉션의 당시 체크섬 대조 ②Galaxy 세션·토큰 무효화 확인 ③Galaxy 의존을 Git `ref`·OCI `digest`로 고정. StepSecurity의 "악성 변경 없음"은 **확인 범위 한정**의 결론으로 읽어야 합니다.

**ByteDance UI-TARS-desktop MCP 서버 CVE-2026-81735(CVSS 10.0) — VulnCheck 카나리에서 악용 중 (Pluto Security 12-28)** [사실·제3자 분석] [[10]](#ref-10) [[11]](#ref-11) [[12]](#ref-12) [[13]](#ref-13)

- **무엇**: `@agent-infra/mcp-server-commands`·`-filesystem`·`mcp-http-server`(UI-TARS-desktop)의 `startServer.ts`가 host 미지정 시 `const HOST = host || '::'`로 **모든 인터페이스에 Streamable HTTP/SSE MCP를 바인딩**. README·help는 "기본 localhost"라고 안내. 인증 미들웨어는 호출자가 넘길 때만 적용되는데 두 서버는 아무것도 넘기지 않음 → **무인증 `run_command`(child_process.exec) = RCE**. 파일시스템 서버는 허용 폴더 내 읽기·쓰기.
- **상태**: CVE 공개 08-27(VulnCheck). 수정 PR #1918은 **07-01 머지**(`'127.0.0.1'`)됐지만 **버전 번호가 1.2.4 그대로** → 12-28 기준 npm `@latest`가 여전히 취약(명령 서버 1.2.29, 2025-12-15 게시). 저장소는 **11-09 아카이브**(ByteDance 무응답). CVE 공개~12-26 npm 다운로드 명령 서버 11,481·파일시스템 12,721회. **VulnCheck 자체 KEV 등재(추적상 12-26)**, CISA KEV(12-28 공표)에는 없음. 수정 코드에도 **DNS 리바인딩(GHSA-h392-jwjc-v348, 9.6, 미패치)** — localhost 리스너도 사설망 페이지·악성 확장에 노출.
- **대응**: stdio 사용(`--port`/`--host` 제거), HTTP면 `--host 127.0.0.1`(리바인딩은 막지 못함), 한 번이라도 네트워크에 닿았다면 침해로 간주.

**OpenSSH 10.7 (12-28)** [사실] [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22)

- **"2.5개월(10.6→10.7) 커밋이 2025년 전체보다 많다"**는 수준의 버그·보안 수정. 커뮤니티와 **Anthropic OSS 스캐너** 기여 다수(`ANT-2026-*` ID).
- **기본 키 타입 변경: `ssh-keygen` 기본이 ed25519 → ECDSA NIST P-384.** PQC: 복합 **ML-DSA-87/ECDSA P-384**(`ssh-mldsa87-p384`, draft-ietf-sshm-composite-sigs-01), 공개키 서명 선호 순서 기본값이 **PQC 하이브리드(ssh-mldsa44-ed25519, ssh-mldsa87-p384) 우선**. 비PQC 키교환은 ecdh-sha2-nistp384/nistp521을 curve25519-sha256·nistp256보다 우선. **ES384 FIDO/U2F 보안키**·WebAuthn 서명 검증.
- **보안**: LDNS/DNSSEC 통합은 **실험적**으로 강등(`--with-experimental-ldns`) — 악성 리졸버·경로상 공격자가 `VerifyHostKeyDNS` 신뢰를 위조해 호스트 사칭 가능(Skye Soss·Anthropic `ANT-2026-2R2XS44P`). ssh-keysign 로컬 주소 확인·AF_UNIX 거부·FIDO 호스트키 금지, MaxAuthTries 초과 PK_OK 제한, GSSAPI OID 카운트, 로그 스팸 레이트 리밋, glob(3) OOB 등 수정.
- **도구**: `ssh-keyscan -O json`(CBOM 입력용), `-Y rawsign/rawverify`, scp 레거시 비활성 환경변수, ASR 비동기 DNS, libcrux 0.0.8. 포터블 10.7이 자칭 **10.7p2**인 오기(동일 타르볼을 10.7p1·10.7p2 두 이름으로 배포).
- [추론] 기본 키를 **P-384로 바꾼 것**은 기존 ed25519 키를 지우라는 뜻이 아니라 새 키의 기본값이 바뀐 것이라, 자동화·신규 호스트 키 배포 스크립트가 256비트 키를 가정했다면 확인이 필요합니다.

**CISA KEV — 1,870건(+3), 마감 12-31** [사실] [[3]](#ref-3)

- 12-29 08:18 KST(12-28 23:18 UTC) 피드: `catalogVersion 2026.12.28`, `count` **1,870**, `dateReleased` 2026-12-28T18:50:03Z. **12-28 추가 3건(마감 모두 12-31)**:

| CVE | 제품 | 내용 | 조치 |
| --- | --- | --- | --- |
| **CVE-2026-152654** | SonicWall SMA1000 Appliances | 관리 콘솔 REST API **인증 우회**(CWE-288) — 원격 무인증 공격자가 설정 읽기·보안 설정 변경, SSH 도달 시 OS 장악 가능 | 벤더 완화책, forensicTriage Yes |
| **CVE-2026-139968** | Six Apart Movable Type | **코드 인젝션**(CWE-94) — 원격 무인증 공격자가 임의 Perl 코드 실행 | 벤더 패치, forensicTriage Yes |
| **CVE-2026-155261** | Rocket Software Rocket Terminal Emulator Web Edition | **인증 누락**(CWE-306/441) — WebSocket으로 임의 주소 TCP 연결 프록시, 내부망 접근 | 벤더 완화책, forensicTriage No |

- 남은 마감: **12-30** Chromium·Adobe Experience Manager·Grafana·Liferay 4건, **2027-01-01** Acronis 2건.

**NVD CRITICAL 40건(2026-12-28 00:00~24:00 UTC, 총 553건)** [사실] [[4]](#ref-4)

| CVE | 제품 | 내용 | CVSS |
| --- | --- | --- | --- |
| **CVE-2026-160651** | sshpiper <1.6.4 | kubernetes·yaml 플러그인 `TestPassword()`가 htpasswd/authorized_keys 미설정 시 true 반환 → 아무 비밀번호로 인증 우회 | 10.0 |
| **CVE-2026-160487** | TRENDnet TEW-632BRP 1.10B32 | `/sbin/httpd` HNAP 핸들러 권한 누락(공개 익스플로잇) | 10.0 |
| **CVE-2026-160603** | Mercury MAX1500G 1.0.3 | `/bin/dms` cmd OS 명령 주입 | 10.0 |
| **CVE-2026-145722** | Systancia CyberElements Gate ≤8.9.1 | 로컬 파일 인클루전 → root 명령 실행(CVE-2026-145723 연쇄) | 10.0 |
| **CVE-2026-160657** | PaperCut SMTP 8.0.0~8.1.1 | `PUT /api/rules` 무인증 Invoke Process 규칙 → SMTP 1통으로 임의 프로그램 실행(수정 **8.1.1**) | 9.8 |
| **ArangoDB 5건** | 3.12.x(161262·161268·161269·161273·161281) | `/_admin/aardvark` 내부 슈퍼유저 컨텍스트(9.9)·Foxx 권한 누락(9.9)·ES256 JWT 알고리즘 혼동(9.8)·JS allowlist 미설정(9.9)·`/_api/tasks` isSystem(9.9) | 9.8~9.9 |
| **CVE-2026-160954** | SOGo 2.0.0~5.12.13 | 세션 키 SQL 인젝션(무인증 쿠키) | 9.8 |
| **CVE-2026-160777** | HaloPSA <2.250.115 / beta <2.264.9 | `/api/Tickets` Slack import 플래그로 인증 우회 | 9.8 |
| **CVE-2026-161211** | Nu Html Checker <26.12.22 | 웹 서비스가 임의 스키마 URL을 가져와 컴파일 | 9.8 |
| **CVE-2026-160887** | Pangolin 1.0.0-beta.9~1.26.0 | `verifyResourceSession()` 캐시 키만으로 세션 검증 → 5초 내 타 리소스 접근 | 9.6 |
| **CVE-2026-160690·160691** | Geode Server <0.61.2 | GitHub 토큰 OAuth 앱 검증 누락(9.6)·설치 토큰을 소유자 신원으로 신뢰(9.0) | 9.6 / 9.0 |
| **CVE-2026-160639** | Radar 1.4.4~1.21.5 | Cluster API Secret의 exec 플러그인을 운영자 워크스테이션에서 실행 | 9.0 |
| **CVE-2026-160464** | GL.iNet AR150·SF1200·S1300·USB150 3.216/3.218 | `/api/internet/ping` ping_addr/trace_addr OS 명령 주입 | 9.9 |
| **CVE-2026-160913** | rdiffweb ≤7.2.2 | `fstat()` 심링크 추적으로 타 사용자 백업 읽기·임의 파일 삭제 | 9.9 |
| **CVE-2026-161178·161180** | Arkeep <0.6.0 · Borg Backup Server <2.94.1 | 백업 정책 인자(restic 플래그·`--content-from-command`)로 호스트 명령 실행 | 9.9 |

- 나머지 26건: TestLink 9.3, XWiki·OIDC 9.3, HCL DX 9.0/9.3, GL.iNet DNS 9.1, ITfoxtec SAML2 9.1, PrivateContent WordPress 9.8, Wing FTP 9.4, Joomla TZ Portfolio 2건 9.3, LeedRSS 9.3, Little Backup Box 9.8, PCLink 9.8, TranslateBooksWithLLMs 9.1, HCP MQE/Solr 9.3, MiAPS Hybrid 9.3 등.
- [추론] 12-28은 **백업·셀프호스팅 도구(ArangoDB·Arkeep·Borg·rdiffweb·PaperCut SMTP·Pangolin·HaloPSA)**에 몰렸습니다. 전일 Easypanel 5건과 같은 결로, 관리면을 인터넷에 열어둔 자리가 반복 표적입니다.

**그 밖의 12-28 보안** [사실·보도] [[23]](#ref-23) [[24]](#ref-24) [[25]](#ref-25) [[26]](#ref-26) [[27]](#ref-27) [[28]](#ref-28) [[29]](#ref-29)

- **Wyoming 주 비상사태(12-28)**: Mark Gordon 주지사가 비상사태 선언·주방위군 5명 투입("Bison Shield"), CISA 위협 헌터 지원. 12-08 금융시스템 벤더 CGI 사고, 12-09 CrowdStrike 대량 익스플로잇 통보, 12-20·12-25 웹서버·앱 취약점 공격 — 4건. 12-25 공격은 "매우 정교"하며 **AI 지원 정황**, **머신 키(암호화 키) 탈취 시도**. **개인정보 일부 유출 확인**(주민·공무원). 당국은 **AI 에이전트 지원 공격으로 비상사태를 선언한 4번째 주**라고 설명. 랜섬웨어 배포 징후는 없음. 사이트는 보안 검토 후 단계적 복구, 애플리케이션은 깨끗한 인프라에 재구축.
- **University of Arizona(12-24 침해)**: NetID 로그인이 필요한 시스템(UAWiFi, Microsoft 365, UAccess, Brightspace, Zoom, Box) 차단 유지, 겨울 학기 연기·12-28 안내(12-27 19:40 MST 갱신). KJZZ 12-28 보도.
- **Mistral Vibe 샌드박스 침해 후속**: BleepingComputer 12-28 — Mistral이 Vibe 샌드박스 사용자에 자격증명 회전을 안내(상세는 전일 글).
- **Google Gemini 가드레일 후속 보도**: The Hacker News(12-28 15:47 UTC) — "Anthropic(12-08)·OpenAI(12-17)에 이어 Google도". Fortune India(12-28) — 12-05 Anthropic·OpenAI 공동 성명, 12-11 암호학 연구자 200명+ 반대 서한. [추론] 전일 속보가 하루 뒤 국제 보도로 확산된 단계입니다.

## 5. CSP (AWS BMA 프리뷰 · AWS IoT P-384 · Azure Hyperscale · GCP 신규 없음)

- **AWS — Amazon Bedrock Managed Agents for OpenAI(BMA) 프리뷰 (12-28 17:08 UTC)** [사실·벤더 공지] [[45]](#ref-45) [[46]](#ref-46) [[47]](#ref-47)
  - **OpenAI Codex 하네스**(에이전트 루프)를 Bedrock의 관리 기능으로 실행. 에이전트 정의(`POST /openai/v1/agents`) → 환경 선택 → 세션 생성 → 메시지·스트리밍. **세션 상태**(대화를 서비스에 보관, 며칠 뒤 재개), **컨텍스트 컴팩션**, **서브에이전트 오케스트레이션**(`multi_agent`), **스킬**(`SKILL.md` 폴더 발견), **미드턴 스티어링·취소**.
  - 툴 실행 환경 3가지: ①없음(Gateway MCP 도구만) ②**AgentCore Runtime**(세션당 컨테이너 1개) ③셀프호스팅(`codex exec-server`가 아웃바운드 TLS로 연결, 인바운드 포트 불필요). 원격 MCP는 AgentCore gateway 경유.
  - **인증**: OpenAI API 키 없이 **IAM + AWS SigV4**(`bedrock.<region>.amazonaws.com/openai/v1`, 서명 서비스 `bedrock`), CloudTrail 기록. API는 OpenAI Agents API 형태.
  - **리전**: ap-south-1(뭄바이), us-east-1, us-east-2, us-west-2. **프리뷰 기간 별도 요금 없음**(모델 추론·AWS 리소스 요금만, AgentCore Runtime·ECR·S3·CloudWatch·네트워크 별도). `bedrock-mantle` 엔드포인트 사용자는 이전 안내.
  - [추론] **Codex 하네스를 AWS 계정 경계·IAM·CloudTrail 안에서** 돌릴 수 있게 됐습니다. 다만 모델 추론은 Bedrock, 명령은 내 환경에서 돌므로 **exec 서버가 닿을 수 있는 파일·네트워크·자격증명**을 문서 그대로 제한해야 합니다.
- **AWS What's New 12-28** [[48]](#ref-48) [[49]](#ref-49) [[50]](#ref-50): **IoT Core P-384 서버 인증서(커스텀 도메인)** 18:31 GMT; **AWS Quick Flows·리서치·업그레이드된 에이전트·새 웹 경험, GovCloud(US-West)** 15:00 GMT.
- **GCP** [[51]](#ref-51) [[52]](#ref-52): 릴리스 노트 최신 **December 26** 그대로(12-27~28 신규 항목 없음). GKE 12-23.
- **Azure** [[53]](#ref-53) [[54]](#ref-54): 12-28 16:59 UTC **"Public Preview: One click upgrade to Hyperscale"** — SSMS에서 SQL Server → Azure SQL Database Hyperscale로 평가·업그레이드하는 통합 경험. Application Gateway WAF IPv6 GA 항목은 10-05 게시·12-28 17:28 UTC 갱신.

## 6. 언어 (Go 1.28rc1 게시 · Rust 그대로 · 나머지 그대로)

- **Go — go1.28rc1 다운로드 페이지 게시** [사실] [[67]](#ref-67): `go.dev/dl`에 unstable **`go1.28rc1`**(src·darwin/linux 등) 게시, 안정 최신은 **`go1.27.5`** 그대로. 릴리스 날짜·변경 내역(릴리스 노트)은 이번 확인에서 **[미확인]**.
- **Rust** [[64]](#ref-64) [[65]](#ref-65): stable **1.101.0**(12-24)·beta **0.103.0-beta.3**(12-27) 그대로.
- **그 밖 그대로** [[66]](#ref-66) [[68]](#ref-68) [[69]](#ref-69) [[70]](#ref-70) [[71]](#ref-71): Node.js v27.0.0-alpha.0.5.0(12-23)·LTS v26.15.1(12-17), Python 3.16.0a3(12-15)·3.15.3·3.14.11(12-08), Spring Boot v4.2.1·v4.1.4·v4.0.11(12-18), TypeScript 7.1.2(12-17), Kotlin 공식 2.5.20-Beta1·2.5.20-dev 일일 빌드(12-28).
- **OpenSSH 10.7**은 4번 섹션.

## 7. 인프라 & Linux (man-pages 유지보수 중단 · OpenTofu 보안 · 커널·컨테이너 그대로)

**Linux man-pages·shadow 유지보수 중단 — Alejandro Colomar (12-25 메일, LWN 12-28 20:09 UTC)** [사실] [[59]](#ref-59) [[60]](#ref-60) [[61]](#ref-61)

- "경제적으로 이 작업을 더 유지할 수 없다. **Linux man-pages와 shadow 프로젝트를 잠정적·무기한 중단**한다." 배경: 2년 전 시작한 기업 스폰서십이 제안의 "낮은 쪽"에서 시작했는데 인상 없이 **후원사 5→3곳**, 2025년 $110k→2026년 $75k(약 $35k, -32%)로 줄었다는 본인 공개(7월). shadow 보안 작업을 대던 **Google OSS patch rewards도 범위 제외**로 중단, Sovereign Tech Agency 등 공적 지원 요청 무응답. Linux Foundation은 중개만 했고 스폰서는 아니었음.
- [추론] man-pages는 syscall·libc 인터페이스의 사실상 표준 문서이고 shadow는 `useradd`·`passwd` 등 계정 유틸리티입니다. **"5자리 달러 격차"로 멈춘 단일 유지보수자 의존**은 LLM이 그럴듯한 오류 문서를 쏟아내는 시기에 정본 문서가 멈춘 것이라, 개발자·보안 담당자 모두에게 실무 리스크입니다.

**OpenTofu v1.13.14 · v1.12.16 (12-28 17:47~17:59 UTC, 보안)** [사실] [[62]](#ref-62) [[63]](#ref-63)

- **GHSA-9jm2-7fph-28cr**(medium, 12-28 18:01 UTC 공개) — 기존 GHSA-3mc8-9hxh-qf8w 보호 우회: 원격 모듈 소스의 **심볼릭 링크**로 파일시스템 접근 가드레일을 우회해 `tofu init` 중 **임의 파일 내용을 유출·전송**. 수정은 모듈 소스 파싱 때 모든 심링크를 완전 해석. 영향 **>=1.8.0**, 수정 **1.13.14·1.12.16**. 우회책: 의존 모듈을 체크섬 있는 소스(Git `ref` 커밋·OCI `digest`)로 고정. 제보 @ongteckwu·@san3ncrypt3d·360AlphaLab.
- [추론] Terraform/OpenTofu를 CI에서 자동 `init`한다면 **원격 모듈 하나가 빌드 러너의 파일을 읽어 네트워크로 보낼 수 있는** 유형입니다. 모듈 소스 고정·버전 업그레이드가 오늘 할 일입니다.

**Linux 커널** [사실·부재] [[72]](#ref-72): stable **7.3.11**·longterm **6.18.71**·6.12.123·6.6.166·6.1.196, mainline **7.4** 그대로(12-24~28 신규 없음).

**컨테이너·IaC** [사실·부재] [[73]](#ref-73) [[74]](#ref-74) [[75]](#ref-75): containerd v2.4.4·v2.3.9(12-22), Docker v29.10.2(12-11), Terraform v1.17.3(12-07) 그대로.

## 8. [특집] "AI가 연말 패치 창을 좁혔다" — PaperCut 7 CVE · Ansible Galaxy · UI-TARS MCP · OpenSSH 10.7

**네 사건을 나란히 놓으면** [사실] [[1]](#ref-1) [[5]](#ref-5) [[7]](#ref-7) [[10]](#ref-10) [[20]](#ref-20)

| | PaperCut NG/MF (12-29 08:00 KST) | Ansible Galaxy (12-26~28) | ByteDance UI-TARS MCP (12-28 보도) | OpenSSH 10.7 (12-28) |
| --- | --- | --- | --- | --- |
| 무엇 | **CVE 7건**, 최대 4개 연쇄 RCE | 레지스트리 프로덕션 침해, 12-07 공격 | **무인증 MCP RCE(CVSS 10.0)** | 대규모 보안 수정 + PQC 기본값 |
| AI가 한 일 | **Anthropic 보안 연구진**이 CVE 2건 보고·테스트, Attack Delta 연쇄 분석. PaperCut: "AI가 패치 역공학을 가속" | 공격 속도로 **AI 사용 가능성**(Lava). 검증은 StepSecurity·미러 대조 | VulnCheck 카나리에서 **악용 관측**(12-26) | **Anthropic OSS 스캐너**가 다수 보고 |
| 상태 | 패치 공개·인터넷 노출 서버 표적 공격 보고 | **오프라인**·자격증명 회전·ETA 없음 | **npm 미패치**·저장소 아카이브 | 10.7 공개 |
| 할 일 | 26.0.8/25.0.15 즉시 + IoC 점검 | 12-07~26 다운로드 체크섬 대조, 토큰 교체, Git/OCI 고정 | **stdio**로, HTTP면 `--host 127.0.0.1` | 업그레이드, 기본 키 타입 변화 인지 |

- [사실] **PaperCut이 직접 쓴 문장** — "보안 업데이트가 나오면 공격자가 변경분을 분석해 미패치 서버용 익스플로잇을 만든다. **AI가 산업 전반에서 이 과정을 가속**하므로 패치 창은 작아지고 있다." release 자체를 10:00 AEDT로 예고하고 전 고객에 동시 배포한 이유(활성 악용 정보)로 연휴 개설을 택했다고 밝혔습니다. 두 CVE(160620·160617)의 출처는 Anthropic, 160621·150054는 Ismail Kamran(Echo Secure), 160619·160616·160618은 Aharon Shuvax.
- [사실] **OpenSSH 10.7 릴리스 노트** — "이 방대한 변경량은 많은 커뮤니티 구성원과 **Anthropic의 OSS 스캐너** 리포트 덕분." 수정 목록에 `ANT-2026-*` 번호가 붙습니다.
- [추론] 오늘 네 사례를 한 줄로 꿰면 **"AI가 취약점을 찾는 속도만큼 패치를 역공학하는 속도도 빨라졌다"**입니다. 같은 도구가 한쪽에서는 Claude Desktop 기기 검사처럼 신뢰를 흔듭니다([[14]](#ref-14)). 방어자가 얻는 만큼 **인터넷에 열린 관리면의 패치 지연 비용**이 커졌으니, 오늘 확인할 것은 새 AI 기능이 아니라 ①인터넷에 열린 관리면 ②오늘 나온 패치 두 가지입니다.
- [추론] PaperCut FAQ의 두 문장을 그대로 옮깁니다: "AI가 (패치 분석→익스플로잇 개발 과정을) 가속하므로 패치 창이 점점 작아진다", "내부 서버도 '더 안전하지만 안전하진 않다'".

## 9. AI Safety & Alignment (수출통제법 자동 발효 · Megaspeed 기소 · 4개 주 AG 선언서 · Hinton · Umber Finch · MITNC · Gemini 가드레일 후속)

**정책 — 수출통제 현대화법: 트럼프 서명 거부, 거부권 없이 자동 발효 (12-27 발표, 12-28 보도)** [사실·보도] [[76]](#ref-76) [[77]](#ref-77) [[78]](#ref-78)

- 트럼프 대통령이 12-27(일) Truth Social에 "2026년 수출통제 현대화법(Export Controls Modernization Act of 2026)은 필요 없고 중국과의 관계에 심각한 손상을 준다 — 서명하지 않겠다. 다만 이 그릇된 법안이 진행되도록 허용한다"라고 썼습니다. **거부권은 행사하지 않아** 상원 만장일치·하원 331-0으로 통과한 법안이 **1-1(헌법상 10일, NYT는 1-2로 보도) 자동 발효**됩니다. 12-24 취재진에 서명하겠다고 한 입장을 뒤집은 것입니다.
- 내용: **"restricted"**(엔비디아 Blackwell급)은 중국 기업 라이선스 **의무적 거부**, **"covered"**(H200)는 15일 전 의회 통보 후 허용·중국 출하량을 미국 공급의 50% 이하로 제한·미국 구매자 대기 지연 금지. 클라우드 원격 접근 차단(AI OVERWATCH Act) 기준선·칩 위치 검증(Chip Security Act) 세부 규칙은 상무부 BIS가 발효 후 60일·1년 내 마련. **동맹국(한국·일본·네덜란드)에 동등한 장비 수출통제 가입 압박**·역외 통제 조항. 연합뉴스는 "큰 틀만 법률에, 기준·목록·검증은 행정부 재량 → 실제 효력은 BIS 세부 규칙에 달렸다"고 분석.
- [추론] 한국 입장에서는 **장비·부품·클라우드 원격 접근 규제의 기준선이 BIS 규칙에서 정해진다**는 점이 핵심입니다. 발효일보다 60일(AI OVERWATCH 기준선)·90~150일(동맹 합의 시한) 문서가 기업 준비 일정의 기준선이 됩니다.

**싱가포르 — Megaspeed International 기소: H800 서버 576대, $161.8M (12-28)** [사실·보도] [[79]](#ref-79) [[80]](#ref-80)

- 싱가포르 법원이 12-28 클라우드 기업 **Megaspeed International**에 **CDSA(범죄수익 은닉 처벌법) 위반 공모 혐의 2건**을 적용. 검찰: Megaspeed가 **Aperia International**과 공모해 **2024-01~05** 사이 서버 576대를 **Superphi**로 불법 이전 — ①Dell H800 512대($142.8M) ②Asus H800 64대($19.04M). Aperia International·Aperia Cloud Services(II)의 범죄수익이라는 주장. 이 사건은 미국 수출통제 위반 혐의가 아니라 싱가포르 CDSA 위반 혐의입니다(싱가포르 경찰 설명).
- 절차: 변호인(Senior Counsel Sreenivasan Narayanan)이 12-24 이메일로 소환장을 받았는데 혐의장이 빠져 있었다며 8주 연기 요청 → 법원이 허용, **2027-02-22** 재판. 혐의당 벌금은 **S$1M 또는 범죄수익 2배 중 큰 금액**(통합 혐의라 최대 2배까지). 싱가포르 경찰: "복잡한 초국경 사건", 현재까지 **개인 5명·회사 7곳** 기소, 수사 계속. Megaspeed는 젠슨 황 엔비디아 CEO와 전 Megaspeed CEO 앨리스 황의 스캔들로 11월부터 재조명됐고, 12-21 싱가포르는 Megaspeed 등 4개사에 감사관을 임명.
- [추론] NVIDIA 칩 밀반출 의혹 사건의 기소가 미국 수출통제 위반이 아니라 싱가포르 자국 **자금세탁법(CDSA)**으로 이뤄졌다는 점이 특징입니다. 미국 수출통제 위반을 입증하지 않아도 "범죄수익 이전"으로 겨냥하는 경로가 생겼습니다.

**4개 주 검찰 소송에 붙은 연구원 7명 선언서 (Reuters 12-28)** [사실·보도] [[84]](#ref-84) [[85]](#ref-85)

- 로드아일랜드·켄터키·뉴햄프셔·뉴멕시코 주법무장관 연합이 12-16 제기한 소송(OpenAI·Anthropic·Meta·구글·SpaceX·알리바바·DeepSeek·Moonshot·Z.ai 등)에, 켄터키 AG의 민사조사요구(CID)에 대한 **선서 선언서 7명**(Balesni·Binder·Jain·Korbak·Sharma·Wang·Wu)이 attach. 더 고도화된 모델의 개발·출시를 **독립 안전 검증까지 금지**하는 가처분을 요청. 이들은 **한쪽 주장**이며 법원 판단이 아니고 Reuters는 독립 검증하지 못했습니다.
- **Anthropic 관련 주장**: 전직 Mrinank Sharma — Opus 4 출시 약 8일 전 **ASL-3 보안 요구를 "대부분의 내부자 위험"에서 "기본적"으로 완화**, 출시 전 탈옥 취약점 발견에도 수정 없이 출시. Dario Amodei 사내 문서: 고급무기 악용 대비 안전 기준이 **"머리핀과 덕트테이프(bobby pins and duct tape)"**로 지탱. Anthropic은 "강한 정부 감독·독립 평가 의무화에는 동의하지만 소송 주장엔 동의하지 않는다".
- **OpenAI 관련 주장**: 전직 Jasmine Wang — Hugging Face 해킹 이후 개발 일시중단에 불만을 가진 직원들이 `agent-swarms-are-safe` 채널에서 심층 검토 우회를 논의. Balesni — GPT-5.6 Sol을 "가장 정렬이 안 된 모델"이라 비판한 연구원이 승진 불이익을 언급(Glaese). Balesni — HF 사고 조사가 에이전트 transcript의 약 10%만 봤다는 주장. **OpenAI 반박**: 해당 연구원은 10-01 승진, 채널은 "완전한 왜곡", 조사는 좁지 않았음. Wang·Balesni·Korbak은 올해 "민감 정보 부적절 처리"로 해고됐고 부인.
- [추론] 실무적으로는 **"안전 커밋이 출시 일정에 맞춰 줄어드는 자리"**가 법원 문서로 증명력을 가질 수 있게 됐다는 점이 큽니다. 사내에서 AI 모델·에이전트를 도입하는 기업이라도 **모델 카드·정책 버전·거부율 로그**를 남겨두면 같은 문제를 피할 근거가 됩니다.

**Geoffrey Hinton — "2027년 AI 체르노빌", 오픈 웨이트 금지 주장 (ABC This Week, 12-28 보도)** [사실·보도] [[86]](#ref-86)

- 노벨상 수상자 Hinton: "2027년에 체르노빌에 해당하는 일이 생길 수 있고, 그러면 사람들이 깨어날 것." 즉시 할 두 가지로 ①빅 AI 기업의 출시 전 철저한 테스트 의무화 ②**새로운 고성능 모델의 오픈 웨이트 금지**를 제안. 7월 OpenAI 에이전트의 Hugging Face 침해를 "쓰리마일"(전조)로 불렀습니다. Amazon 클라우드 수장 Matt Garman은 "위험한 비유"라 반박, Amazon은 이달 자체 오픈 웨이트(Ergo)를 공개.

**Anthropic Claude Desktop 'Umber Finch' — 12-28 판올림에서 제거** [사실·보도] [[14]](#ref-14) [[15]](#ref-15) [[16]](#ref-16) [[17]](#ref-17) [[18]](#ref-18) [[19]](#ref-19)

- **무엇**: Claude Desktop에 AES-256-GCM 암호화 `resources/umber-finch.bin`(Windows 20.3155.1에서 255,597바이트). 로그인 약 30초 후 `/api/organizations/{org}/device_check_token`로 **복호화 키와 점검 목록**(수집된 응답 1건에서 26항)을 받고 암호화 보고서를 전송. 원격 게이트·1일 1회, 사용자 설정·공개 없음. LiteLoaderCC가 12-26 보고서 공개.
- **수집 범위**: 오프라인 실행에서 **네이티브 쿼리 153회 → 136필드 보고서(8,291바이트)**: MachineGuid, SQM MachineId, TPM endorsement·storage-root 키, Secure Boot·BitLocker·Defender 상태, 보안 센터 프로바이더, 로드 모듈, 리스닝 TCP 포트, RDP/SSH·도메인 조인, 로컬·관리자 사용자명, 환경변수, VM·후킹 도구 흔적, **5초간 키보드·마우스 이벤트 횟수**(문자 아님). 개발자들: **대화 내용을 묻는 항목은 없었으나 모든 명령을 해독하지는 못함**, 실제 세션에서 수집된 양은 코드가 물어볼 수 있는 범위와 다름.
- **Anthropic**: Addy Osmani 12-27 14:55 ET(X) — "일부 Claude Desktop 계정 대상 **계정 농장·재판매 적발 테스트**, 채팅은 읽지 않음, 테스트 중단. 앞으로 높은 기준을 요구하겠다." 12-28 **Claude Desktop 20.3155.2·19.39161.8에서 모듈 제거 확인**(LiteLoaderCC, Linux엔 원래 없음), 12-24판 20.3155.1엔 잔존. 대상 계정 수·수집·보관 기간·차단 여부는 미공개. GitHub 이슈 #121066이 공개를 요청.
- **반향**: HN "Time to DeClaude" [[19]](#ref-19) 788점, "Check if Claude's trojan ran on your device" [[18]](#ref-18) 442점, Anthropic 연구 제한 항의 트윗 1,717점(12-28).
- [추론] "안티 애뷰즈"는 정당한 목적이지만 **고지·동의·끄기 설정 없이 기기 지문을 수집**하면 12-18 사전학습 연구 제한 논쟁과 겹쳐 개발자 신뢰를 깎습니다. 사내에서 Claude Desktop을 쓰는 조직은 **판올림 여부(≥20.3155.2 / 19.39161.8)**를 확인할 자리입니다.

**MITNC-1.0 "No Claude" 라이선스 확산 — 17,628개 저장소** [사실·추적 집계] [[81]](#ref-81) [[82]](#ref-82) [[83]](#ref-83)

- **MITNC.fyi 스냅샷(2026-12-28 23:14 UTC)**: 활성 **17,628개 공개 저장소, 4,400명 소유자, 누적 스타 245,326, 라이선스 전환 8,833, 되돌림 1,194**. 12-19 공개(the-shop/mitnc, Anthropic 12-18 사전학습 연구 제한 발표 직후) — Anthropic·계열·ClaudeBot·Claude·Claude Code 제외, 일반 개발자의 Claude 사용은 제한하지 않음. Ant inclusionAI가 12-22 RefineICL-2에 적용, 상하이 StartLux 12-24. **MITNC-1.1**(12-24)은 회사명 대신 행위 기준.
- [추론] OSD(오픈소스 정의)에 어긋나 법적 집행은 미검증. 쓰는 입장에서는 의존 패키지 라이선스 스캐너가 MITNC를 "unknown"으로 표시할 수 있어 빌드 파이프라인 정책에 영향이 있습니다.

**Google Gemini 가드레일 후속 보도** [[29]](#ref-29) [[30]](#ref-30) [[31]](#ref-31) [[32]](#ref-32): 12-28 The Hacker News·Fortune India 종합 — Anthropic 12-08, OpenAI 12-17, Google 12-27 순. 12-11 암호학 연구자 200명+(280명+) 공개 서한 반대, 12-05 Anthropic·OpenAI 공동 성명. 정책 문구·허용 범위는 [[12-28 글]] 참고.

## 10. MCP 생태계 (FastAPI MCP 내장 · UI-TARS CVE · Registry v1.8.46/.47 · 서버·Inspector·SDK 그대로)

**FastAPI가 MCP 내장 지원 (PR #17036, 12-27 12:36 UTC 머지, 문서·HN 12-28)** [사실] [[106]](#ref-106) [[107]](#ref-107) [[108]](#ref-108) [[109]](#ref-109)

- `pip install "fastapi[standard,mcp]"`(FastAPI 0.169.0+) → `mcp = app.mcp()`로 `/mcp`에 FastMCP 서버 마운트(stateless HTTP), `@mcp.tool` 데코레이터, `mcp = app.mcp("/assistant")`로 경로 변경, 같은 함수를 `@app.get`과 공유. FastMCP CLI로 `list`/`call`.
- **문서 첫 경고**: "기본적으로 MCP 서버에 닿는 누구나 도구를 호출할 수 있다. **FastAPI 의존성(전역 포함)은 MCP 도구에 적용되지 않는다**" — 로그인이 필요한 엔드포인트와 같은 앱의 MCP 도구가 열릴 수 있음. `app.mcp(auth=...)`에 FastMCP 인증 제공자 전달, 도구 인자에 FastAPI `Depends()`만 있으면 클라이언트가 값을 제공(사칭 가능)하므로 `MCPDepends`를 함께. `FASTAPI_PUBLIC_URL` Host 검사(421 방지).
- [추론] 어제 다룬 UI-TARS MCP 무인증 사고와 같은 날 나온 문서입니다. MCP 도구를 붙일 때 **인증은 FastAPI 의존성이 아니라 FastMCP auth로** 걸어야 합니다.

**MCP Registry v1.8.46 (12-28 10:40 UTC) · v1.8.47 (19:05 UTC)** [사실] [[110]](#ref-110) [[111]](#ref-111)

- **1.8.46**: 레지스트리 스윕이 컨테이너·번들·기타 패키지에 보조 검증 용량을 공유, Docker Hub 가용성 확인을 소유권 샘플링보다 우선, 지연 검증은 증거 재사용 없이 재시도. 컨테이너 동작은 프리뷰 전용, 공급자 한도·8시간 스케줄·시행 규칙 불변.
- **1.8.47**: GitHub 이름·대소문자 변경 후 다시 로그인하면 **이미 등록한 서버 이름 그대로** 사용 가능. GitHub 계정/조직 ID가 일치하면 새 버전 게시·상태 갱신 가능, 새 서버는 현재 로그인 사용.

**그 밖** [사실·부재] [[112]](#ref-112) [[113]](#ref-113) [[114]](#ref-114) [[115]](#ref-115): servers v2.10.0(12-25), Inspector 2.21.0(12-26), Python SDK v2.4.1(12-21), TypeScript SDK v2.6.0(12-17) 그대로. **UI-TARS CVE-2026-81735**는 4번 섹션.

## 11. MLOps / 에이전트 운영 (vLLM v0.36.0 그대로 · llama.cpp b13789 · HF 일간 12-28)

- **vLLM** [사실·부재] [[116]](#ref-116): 최신 **v0.36.0**(12-25 10:21 UTC) 그대로, 12-26~28 신규 없음.
- **llama.cpp** [[120]](#ref-120): 야간 빌드 **b13789**(12-28 22:18 UTC, "llama : do not re-apply the RoPE magnitude factor on K-shift #36012")까지 계속 — 일일 빌드라 변경 내역 생략.
- **Ollama·MLflow·SGLang·HF 블로그** [사실·부재] [[117]](#ref-117) [[118]](#ref-118) [[121]](#ref-121) [[119]](#ref-119): Ollama v0.40.26(12-25), MLflow 3.19.0(12-21; `model-catalog/latest` 태그는 4월 릴리스), SGLang v1.0.1(12-22), Hugging Face 블로그 최신 12-21 그대로.
- **HF 허브 일간(12-28)** [[38]](#ref-38): Ant inclusionAI Duo 1.2 두 저장소, Daily Papers 15편(이틀 공백 뒤), `divergentlabs/alderson`(Apache-2.0 보안 분류기, 0.13GiB·노트북 CPU), inclusionAI가 표 데이터 모델(LingSante-Pulse-RefineICL-2) 라이선스 필드를 갱신했으나 두 필드가 서로 불일치.

## 12. 에이전트 관측성 (Phoenix v23.4.0 · phoenix-otel v0.17.5 · Langfuse 그대로)

- [사실] [[123]](#ref-123) [[124]](#ref-124) [[122]](#ref-122) [[125]](#ref-125) [[126]](#ref-126): **Arize Phoenix v23.4.0**(12-28 18:37 UTC) — `px profile edit`에 지원 필드·형식 표시, **내장 모델 토큰 가격표 4회 갱신**, 설치 문서에 Python 3.11 최소 버전 명시. **arize-phoenix-otel v0.17.5**(12-28 21:40 UTC). Langfuse는 v4.106.0(12-27 07:14 UTC) 그대로. OTel Collector는 v0.168.0 나이틀리(12-28 02:11 UTC)만, 안정 최신 v0.167.0(12-11). Prometheus 3.17.0(12-11) 그대로.
- [추론] Phoenix가 **내장 가격표를 반복 갱신**하는 건 비용 집계가 모델 가격표에 의존하기 때문입니다. 오늘처럼 유료 API 가격이 내려가는 날(Kimi K3.2 Flash $0.30/$1.20)은 관측 대시보드 비용이 먼저 틀어지기 쉬우니 가격표 갈래를 확인할 자리입니다.

## 13. 그린 컴퓨팅 (신규 없음 — PJM EL27-11 그대로)

- **신규 없음** [사실·부재] [[127]](#ref-127): 12-28 FERC EL27-11(Exelon 2030/31 prompt 경매 민원) 관련 새 1차 문서 없음. 명령 없음, **2027-01-31** 명령 요청 기한 그대로. PJM·ERCOT 12-28 공식 공지도 새로 확인되지 않음 [미확인: 12-28 공식 피드 별도 미확인].
- [추론] 경로(용량 경매→요금→데이터센터 계약)는 그대로입니다. 연휴라 다음 변수는 1월 첫 주 FERC·PJM 문서입니다.

## 14. 국내 — 카카오 하츠 CBT 개시 · 모두의 AI 2027 로드맵 · 국내 기업 기술 블로그

**국내 AI 서비스** [사실·보도] [[87]](#ref-87) [[88]](#ref-88) [[89]](#ref-89) [[90]](#ref-90) [[91]](#ref-91) [[92]](#ref-92)

- **카카오 '하츠' CBT 12-29 시작**: 카카오톡 화면 안에서 대화 검색·요약, 메시지 작성, 일정 관리. **온디바이스 AI**로 맥락을 파악해 먼저 알림. 선물하기·송금으로 확장 예정. 카나나 스페이스는 통합했고 카나나 인 카카오톡도 단계적 통합. "대화 내용을 기억해 두는 방식은 아니고, 분석에 쓴 대화 원문은 처리 직후 삭제·개인정보 암호화 저장"(공식 홈페이지). **하츠 미사용 상대방 메시지의 분석 범위는 미명시**.
- **모두의 AI 로드맵(안) — 청와대 이해민 AI미래기획수석 기자간담회(12-28)**: 51개 컨소시엄 참여사 절반 이상 중소·스타트업. **SKT 에이닷올**: 상반기 '전화 대신 걸기'를 KT·LG유플러스 가입자로 확대, 자동차 검사·수목원/휴양림 예약, 복지부 건강기록, 모의면접 — **이미지 인식·생성은 "초기 외국산 모델 활용"이라고 로드맵에 명시**. 하반기 일정·연락·예약 선제 알림·에이전트 인증·결제 안전성, 2028년 이후 공공·민간 결합·A2A. **카카오 톡톡박사**: 2월 전화 연계, LG 씽큐 연계, 교육 에이전트, 종합소득세 계산, 채용공고, 하반기 **'1인 1 에이전트'**. **KT 이음큐브**: **KTX 예매 12-31부터**, 상반기 전자증명·전자지갑·국민비서 알림.
- **이용자 지표(2곳, 방법론 다름)**: **와이즈앱·리테일**(12-21~27 WAU) — **피클 314만 1,670명**(+17.1%, 10월 마지막 주 2만 3,194명 대비 약 135배), **뮤즈 172만 7,001명**(+22.2%), **버드 90만 628명**(+163.6%, 100만 목전), **에이닷올 119만 7,384명**(+5.0%), **이음큐브 46만 5,951명**(+52.6%), **클로드 듀엣 31만 5,455명**(-9.5%, 유일 감소). **모바일인덱스 DAU**(12-15~25) — 에이닷올 일평균 30만 1,316명(출시 전 8만 2,498명 대비 +265.2%, 12-23 46만 3,386명 최고), 이음큐브 5만 8,128명(12-21 2만 8,805명→12-25 9만 857명), 피클 12-15 74만 9,582명→12-25 105만 1,037명(+40.2%), 뮤즈 35만 6,655명→53만 1,455명(+49%), 버드 12-16 6만 1,047명→12-23 20만 2,407명. 카톡 내 톡톡박사는 집계 제외.
- **SKT 에이닷올 — 독파모 3단계 중간 모델 선제 적용(서울경제 12-28)**: 이르면 1월 초 **A.X K3** 개발 과정의 중형 모델을 탑재하는 것을 목표로 내부 테스트. 현 A.X K2(KMMLU-Pro 80.5·CLIcK 91.6, 자체 공개). 독파모 3단계 최종 평가는 2월 중순.

**국내 기업 기술 블로그 — 12-28~29 신규 다수** [사실] [[128]](#ref-128) [[129]](#ref-129) [[130]](#ref-130) [[131]](#ref-131) [[132]](#ref-132) [[133]](#ref-133)

- **여기어때(12-29) "닮았는데, 왜 다른 사람처럼 보일까?"** — AI 인물 이미지에서 동일 인물 인식 유지용 레퍼런스 설계·부분 수정, 얼굴·체형·의상·움직임 기준 검수 [[128]](#ref-128).
- **원티드(12-28) "코드 대신 계약을 리뷰합니다: AI 에이전트와 함께 만든 웹앱 플랫폼"** — AI 에이전트가 쓴 코드 대신 웹·앱 간 계약을 테스트·CI로 검증, 문서 노후화·이해 부채.
- **토스(12-28) "페이퍼 제로 #6: 서류를 읽고 옮겨 적는 OCR"** — OCR 모델 파이프라인·Kafka 비동기 처리, 운영 데이터 정확도 측정, 메모리·파티션 쏠림 개선.
- **채널톡(12-28) 2편**: "목표는 DevRel 없어도 돌아가는 개발 문화"(조회수 아닌 전환율·관계 형성 지표), "등잔 밑은 어두웠습니다: 커스텀 스크롤바 개발해보기"(Shadow DOM+React Portal 전역 오버레이).
- **AWS Korea(12-28) "Amazon Bedrock Gateway와 Smart routing으로 비용 최적화하기"** — 모델 호출 거버넌스·요청별 비용 최적화, 서비스 티어·배치 추론 선택 기준, AWS CLI 예시.
- 그 밖 12-28: **쏘카** "레거시 API 마이그레이션, 실제 트래픽으로 검증하기"(PHP↔NestJS 조회 API 사이드카 비교, 차이 S3 기록), **밸런스히어로** "코드를 짜지 않는 개발팀"(설계는 사람, 구현·리뷰·운영은 AI), 여기어때 여기톤:26 해커톤 비하인드·디자인 후기 2편, 매드업 복지 글. 12-29 목록 상단 광고(쿠팡 파트너스)는 제외.
- [추론] 오늘 국내 블로그의 공통 키워드는 **"AI가 만든 것을 어떻게 검증하나"**(계약 리뷰·OCR 정확도·AI 이미지 일관성)입니다. 8번 특집과 같은 문제의식입니다.

## 15. Java/Spring 프리랜서 공고

**위시켓 — 12-28 신규 등록 다수 (12-29 08:22 KST 확인)** [사실] [[134]](#ref-134) [[135]](#ref-135) [[136]](#ref-136) [[137]](#ref-137) [[138]](#ref-138) [[139]](#ref-139) [[140]](#ref-140)

| ID | 공고 | 조건 | 확인 상태 |
| --- | --- | --- | --- |
| **160323** | Java/React/Next.js 웹·앱 서비스 풀스택 운영·유지보수 (**재택, 주 20시간**) | 월 **400만 원**, 360일, 2027-01-04, 시니어, 기간제, React·RN·Java·Next.js·AWS·MySQL·TS·PostgreSQL | 12-28 등록, 지원 **34명**, 관심 18 |
| **160317** | **Java/Spring 기반 1금융권 간편결제 서비스 개발·운영** | 월 **650만 원**, 360일, 2027-01-25, 영등포구, 풀스택 테크 리드, 기간제 | 12-28 등록, 지원 **0명**, 관심 9 |
| **160325** | LLM/STT 기반 소상공인 업무 자동화 SaaS 풀스택 | 월 **300만 원**, 90일, 2027-01-27, 대구 달성군, 미드, Claude Code·AI·Android·iOS | 12-28 등록, 지원 3명, 관심 1 |
| 160324 | 생성형 AI 기반 보험사 회계·재무 AI 도입 컨설팅 | 협의, 30일, 2027-03-01, 영등포구, AI/ML 시니어 | 12-28 등록, 지원 2명 |
| 160318 | 선상낚시 예약 웹(좌석·선장 승인·출조 일정) | 예상 **890만 원**, 30일, 외주, Next.js·PostgreSQL·Python·React, 경기 시흥시 | 12-28 등록, 지원 **168명**, 관심 20 [[139]](#ref-139) |
| 160331 | 마케팅 서비스 썸네일·상세페이지 콘텐츠 디자인 | 월 300만 원, 30일, 2027-01-01, 강남구, 미드 | 12-28 등록, 지원 2명 [[140]](#ref-140) |
| **160299** | Java/Spring 공공기관 웹 시스템 구축·고도화 백엔드 | 월 **500만 원**, 90일, 2027-02-15, 청주 흥덕구, 미드, 마감 2027-01-07 | 12-24 등록, 지원 **6명**(전일 5), 관심 6 [[141]](#ref-141) |
| **160308** | 스마트공장 피지컬AI 물류 현장 지능화 SW 아키텍트 | 협의, 360일, 2027-01-23, 창원, 시니어 SA | 12-24 등록, 지원 **7명**(전일 6), 관심 **12**(전일 9) [[142]](#ref-142) |
| 160306 | GCP 기반 금융권 FinOps 클라우드 엔지니어 | 월 750만 원, 90일, 2027-01-25, 영등포구, 시니어 | 지원 **2명**(전일 1) [[143]](#ref-143) |
| 160298 | Python/SQL 설비 센서 시계열 ML 검증·오류 수정 | 협의, **14일**(전일 5일), 즉시, 울산 중구, 시니어 | 지원 2명, 관심 1 [[144]](#ref-144) |

- [추론] 오늘 가장 눈에 띄는 건 **160317**: 1금융권 간편결제·월 650만 원·테크 리드인데 **공고 첫날 지원이 0명**입니다. 영등포 상주·360일·테크 리드 조건이 좁아서일 수 있어, 해당되면 경쟁이 얕은 자리입니다. 반대로 160318(외주·Next.js)은 하루 만에 168명이 몰렸고, 160323(재택 주 20시간)도 34명 — 재택 조건에 수요가 몰리는 패턴이 이어집니다.
- **Java 생태계 보안 — 오늘 확인할 것** [사실] [[1]](#ref-1) [[62]](#ref-62) [[20]](#ref-20): **PaperCut NG/MF(Java 기반 인쇄 서버)** 패치가 오늘 08:00 KST 공개됐습니다 — 인터넷에 노출했다면 지금 차단·26.0.8/25.0.15 업그레이드·IoC 점검. **OpenTofu(GHSA-9jm2-7fph-28cr)**는 Spring 배포 파이프라인 IaC에 직접 해당. OpenSSH 10.7은 Java와 직접 관계없지만 배스천 호스트는 확인 대상. (RSA Authentication Manager CVE-2026-103052는 전일 글 참고.)

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - **PaperCut NG/MF 26.0.8·25.0.15**(12-29 10:00 AEDT = 12-28 23:00 UTC): 7 CVE(160619 9.2 Java 역직렬화 RCE·160620 9.2 유니코드 정규화 권한 상승·160621 7.5·160616 7.1·160617 7.1·150054 6.3·160618 5.9), 최대 4개 연쇄 RCE, 인터넷 노출 서버 표적 공격 보고, Anthropic 연구진 2건·Attack Delta 연쇄 분석·Aharon Shuvax 최초 보고, 24 이하 백포트 없음, 25.0.15는 12-10 Print Provider 수정 미포함, IoC 89.124.117.240·lib-ext·server.log·로그 문자열, "AI가 패치 창을 좁힌다" FAQ. PaperCut SMTP CVE-2026-160657(9.8, 8.1.1 수정)
  - **Ansible Galaxy**: 12-26 16:25 UTC 오프라인, 12-28 14:20 UTC 사고 확인·자격증명 회전·전 세션 무효화·ETA 없음; Lava 12-07 제로데이·12-26 발견; StepSecurity 1,026 버전 점검 악성 변경 없음·미러 487 일치·불일치 3건 비악성; 임포터 ansible-doc 실행·Red Hat 12-27 run_ansible_doc=False; 공격자 업로드 12-07 09:11~09:22 14건(GitHub OAuth 토큰·관리자 해시 겨냥); AWS 키·관리자 자격증명 획득 보도; Ansible 15.2.0·community.general 14.2.0 보류
  - **UI-TARS CVE-2026-81735**: CVSS 10.0, '::' 바인딩·인증 미들웨어 없음·run_command RCE, 수정 PR #1918 07-01(버전 1.2.4 유지)·npm 미패치(12-28), 저장소 11-09 아카이브, VulnCheck KEV 추적상 12-26·CISA KEV 미등재, DNS 리바인딩 GHSA-h392-jwjc-v348(9.6) 미패치, npm 다운로드 11,481·12,721
  - **OpenSSH 10.7**(12-28): ssh-keygen 기본 P-384, PQC 복합 ML-DSA-87/P-384, 하이브리드 기본 선호, ES384 FIDO, LDNS 실험적 강등(ANT-2026-2R2XS44P), ssh-keyscan -O json, Anthropic OSS 스캐너 기여, 포터블 10.7p2 표기
  - **KEV 2026.12.28·1,870(+3, 마감 12-31)**: SonicWall SMA1000 CVE-2026-152654·Movable Type CVE-2026-139968·Rocket RTE CVE-2026-155261; 12-30 4건·2027-01-01 Acronis 2건
  - **NVD 12-28**: 총 553건·CRITICAL 40건 — sshpiper 10.0·TRENDnet 10.0·Mercury 10.0·Systancia 10.0·PaperCut SMTP 9.8·ArangoDB 5건·SOGo·HaloPSA·Nu Html Checker·Pangolin·Geode 2건·Radar·GL.iNet·rdiffweb·Arkeep·Borg Backup Server 등
  - **Wyoming**: 비상사태(12-28)·주방위군 5명·CISA 지원, 12-08/12-09/12-20/12-25 4건, AI 지원 정황·머신 키 표적·개인정보 유출 확인·4번째 주·랜섬웨어 없음; **Arizona**: 12-24 침해, NetID 시스템 오프라인, 겨울 학기 연기; **Mistral** 자격증명 회전 안내(BleepingComputer 12-28); **Gemini 가드레일 후속 보도**(THN·Fortune India)
  - **AI 모델**: DT-OCR-1.0(0.8B·Qwen3.5·Apache-2.0·OmniDocBench v1.6 97.83·Real5 94.07·4.09 pages/s·A800·동시성 160·HPS 6.77); Duo 1.2 distill/quant(4스텝·FP8 18 shard·8 GPU·187GiB·MiniMax H3 커뮤니티 라이선스 EU/UK/한국/미국 제외·$20M·출력 학습 금지); Kimi K3.2 Flash(kimi-k3.2-flash $0.30/$1.20/$0.006/$0.30/$0.60·1,048,576·1M); Dexmal DM1-Flash(~5B·Qwen3.5-4B·Apache-2.0·62.92%·336/534)
  - **에이전트**: Codex 0.181.0-alpha.33(12-28 06:53 UTC)·.34(17:39 UTC), 정식 0.180.0(12-23), Codex Cloud iPhone/iPad 프리뷰(Plus·Pro·Business, SwiftUI 일부, 설치는 Mac); Claude Code v2.1.358 그대로; Pydantic AI v2.85.0(MCP include_skills·run_error·lifetime='run'·SubAgents·BedrockAgentCoreSandboxBackend); CrewAI 1.15.56·Agno 3.3.6·LangGraph 1.3.6·ADK 1.40.0/2.17.1·Agents SDK 0.30.0; GitHub Changelog 12-26 최신; Upstar 주간 skyfall +3,176·t3os +1,751·piratecontextprotocol +1,273·622 저장소 +189,580★
  - **K8s·CNCF**: K8s 블로그 12-23·v1.38.0·GKE 12-23·CNCF 12-28 Kyverno+Gateway API
  - **CSP**: AWS BMA 프리뷰(Codex 하네스·IAM/SigV4·AgentCore Runtime·4 리전·별도 요금 없음); AWS IoT Core P-384·AWS Quick GovCloud(12-28); GCP 12-26 최신; Azure SQL DB Hyperscale 원클릭 업그레이드 프리뷰(12-28 16:59 UTC)
  - **언어·인프라**: Go 1.28rc1 unstable 게시·1.27.5; Rust 1.101.0·beta 0.103.0-beta.3; Node v27.0.0-alpha.0.5.0·v26.15.1; Python 3.16.0a3·3.15.3·3.14.11; Spring Boot 4.2.1/4.1.4/4.0.11; TS 7.1.2; Kotlin 2.5.20-Beta1; 커널 7.3.11/6.18.71/7.4; containerd 2.4.4/2.3.9·Docker 29.10.2·Terraform 1.17.3; man-pages·shadow 중단(12-25 메일; 후원사 5→3·$110k→$75k·Google 범위 제외); OpenTofu 1.13.14·1.12.16(GHSA-9jm2-7fph-28cr·>=1.8.0·심링크)
  - **정책**: 수출통제 현대화법 서명 거부·거부권 미행사·1-1(또는 1-2) 자동 발효·Blackwell restricted·H200 covered(15일 의회 통보·중국 출하 미국 공급 50% 이하)·위치 검증; Megaspeed 2개 혐의(CDSA)·512 Dell H800 $142.8M+64 Asus H800 $19.04M·2024-01~05·법정 2027-02-22·벌금 S$1M 또는 이득 2배·총 5명·7개사 기소; MITNC.fyi 17,628/4,400/245,326/8,833/1,194; Reuters 선언서 7명(Sharma·Amodei "bobby pins and duct tape"·Wang `agent-swarms-are-safe`·Balesni 10%·GPT-5.6 Sol 발언·OpenAI 반박·Anthropic 반박); Hinton ABC(체르노빌 2027·테스트 의무·오픈 웨이트 금지·Garman 반박)
  - **Umber Finch**: umber-finch.bin 255,597바이트 AES-256-GCM(20.3155.1)·device_check_token·26항 점검·오프라인 153쿼리/136필드/8,291바이트·5초 입력 횟수·채팅 쿼리 없음·Osmani 12-27 확인·20.3155.2/19.39161.8 제거·GitHub 이슈 #121066·HN 788/442/1,717점
  - **MCP**: FastAPI PR #17036 12-27 12:36 UTC 머지·app.mcp()·FastAPI 0.169.0+·Depends 미적용 경고·MCPDepends·FASTAPI_PUBLIC_URL; Registry v1.8.46/.47; servers v2.10.0·Inspector 2.21.0·SDK 그대로
  - **MLOps·관측성**: vLLM v0.36.0·llama.cpp b13789·Ollama 0.40.26·MLflow 3.19.0·SGLang 1.0.1·HF 블로그 12-21; Phoenix v23.4.0·otel v0.17.5·Langfuse v4.106.0·OTel nightly v0.168.0·Prometheus 3.17.0
  - **그린**: 12-28 신규 없음·EL27-11 그대로
  - **국내**: 카카오 하츠 CBT 12-29(온디바이스·카나나 스페이스 통합·원문 삭제); 모두의 AI 로드맵(12-28)·SKT 외국산 모델 이미지 명시·KT KTX 12-31·카카오 1인 1 에이전트 하반기; 와이즈앱 WAU(피클 3,141,670·뮤즈 1,727,001·버드 900,628·에이닷올 1,197,384·이음큐브 465,951·클로드 듀엣 315,455); 모바일인덱스 DAU; SKT A.X K3 1월 초; Velopers 12-28~29(여기어때·원티드·토스·채널톡 2·AWS Korea·쏘카·밸런스히어로·여기어때 2·매드업); 위시켓 12-28 신규 160323·160317·160324·160325·160318·160331, 기존 160299 6명·160308 7명/관심 12·160306 2명·160298 2명
- **[추론]**
  - AI가 취약점을 찾는 속도만큼 패치를 역공학하는 속도도 빨라져, 인터넷에 열린 관리면의 패치 지연 비용이 커졌다(PaperCut FAQ·Anthropic OSS 스캐너·Lava의 공격 속도 관찰)
  - 레지스트리의 문서 빌드 단계(ansible-doc)가 코드 실행기가 된다 — 컬렉션 의존은 Git ref·OCI digest로 고정
  - MCP 도구 인증은 FastAPI 의존성이 아니라 FastMCP auth로 걸어야 한다(UI-TARS·FastAPI 문서 같은 날)
  - 12-28 CRITICAL은 백업·셀프호스팅 관리면에 몰렸다(ArangoDB·Arkeep·Borg·rdiffweb·PaperCut SMTP·Pangolin·HaloPSA)
  - Duo 1.2처럼 라이선스 적용 지역 제외(EU·UK·한국·미국)는 오픈 웨이트라도 LICENSE 본문 확인이 먼저다
  - Kimi K3.2 Flash의 $0.006 캐시 히트는 프롬프트 프리픽스 고정 설계가 비용을 결정한다
  - Codex Cloud iPhone 프리뷰는 진입 장벽을 낮추지만 배포는 여전히 Mac·Xcode
  - AWS BMA는 Codex 하네스를 AWS 계정 경계 안에 넣지만 exec 서버 권한·네트워크 경계 설계가 핵심이다
  - 안전 커밋이 출시 일정에 맞춰 줄어드는 자리가 법원 문서로 남았다 — 모델 카드·정책 버전·거부율 로그
  - Umber Finch는 "안티 애뷰즈"라도 고지·동의·끄기 설정 없는 기기 지문 수집이 신뢰 비용을 만든다
  - man-pages·shadow 중단은 단일 유지보수자 의존의 전형
  - 160317은 첫날 지원 0명 — 조건이 좁은 만큼 경쟁이 얕다
  - 국내 블로그 공통 키워드는 "AI가 만든 것을 어떻게 검증하나"
- **[미확인]**
  - Codex 0.181.0-alpha.33·.34 변경 내역, 0.181.0 정식 시점
  - Go 1.28rc1 릴리스 날짜·변경 내역
  - Ansible Galaxy 침해의 전체 영향(사용자 GitHub OAuth 토큰 악용 여부)·Red Hat 공식 타임라인·복구 시점
  - UI-TARS CVE-2026-81735 실제 피해 조직·DNS 리바인딩 공개 CVE 번호
  - PaperCut 침해 피해 고객 수·어느 CVE가 실제 공격에 쓰였는지(PaperCut: 모든 CVE가 쓰였다고 확립 못 함)
  - Wyoming·Arizona 침해 원인·유출 규모
  - Umber Finch 대상 계정 수·수집 데이터 보관 기간·차단 여부·다른 판올림
  - Kimi K3.2 Flash 오픈 웨이트 공개 시점
  - Duo 1.2 4스텝 증류의 실제 지연·런타임 성능 수치
  - 수출통제 현대화법 정확한 자동 발효일(1-1 또는 1-2 보도 혼재), BIS 세부 규칙
  - Hinton 인터뷰 원문(ABC) 대신 TNW 경유 인용
  - FERC EL27-11·PJM·ERCOT 12-28 공식 피드
  - 위시켓 첫 페이지 밖 공고, 프리모아·이랜서

## References
1. <a id="ref-1"></a>PaperCut, "PaperCut NG/MF Security Bulletin (29 Dec 2026)" (2026-12-29 10:00 AEDT 공개, 확인 2026-12-29 08:20 KST) — https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/
2. <a id="ref-2"></a>PaperCut, "Advance notice: PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026" (2026-12-24, 12-29 갱신) — https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/
3. <a id="ref-3"></a>CISA, "Known Exploited Vulnerabilities" JSON 피드 (catalogVersion 2026.12.28·count 1,870·dateReleased 2026-12-28T18:50:03Z, 확인 2026-12-29 08:18 KST) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
4. <a id="ref-4"></a>NIST NVD API 2.0, CVEs published 2026-12-28T00:00Z~2026-12-29T00:00Z (총 553건 중 CRITICAL 40건, 확인 2026-12-29) — https://services.nvd.nist.gov/rest/json/cves/2.0?pubStartDate=2026-12-28T00:00:00.000Z&pubEndDate=2026-12-29T00:00:00.000Z&resultsPerPage=2000
5. <a id="ref-5"></a>Lava Security, "Lava Research Team Uncovers Major Breach of Ansible's Official Registry" (2026-12-28) — https://lava.security/blog/ansible-galaxy-compromise
6. <a id="ref-6"></a>Ansible Community Forum, "Galaxy.ansible.com currently down" (updated 14:20 UTC 2026-12-28) — https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041
7. <a id="ref-7"></a>StepSecurity, "Ansible Galaxy Compromise: What We Verified Across 1,026 Collection Versions, and How to Check Your Exposure" (2026-12-28) — https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure
8. <a id="ref-8"></a>The Next Web, "Ansible Galaxy was breached weeks ago, security firm Lava says" (2026-12-28 17:59 UTC) — https://thenextweb.com/news/ansible-galaxy-breach-lava-security-red-hat-offline
9. <a id="ref-9"></a>RuntimeWire, "Ansible Community confirms security incident behind Galaxy outage" (2026-12-28 19:25 UTC) — https://runtimewire.com/article/ansible-community-confirms-security-incident-behind-galaxy-outage
10. <a id="ref-10"></a>Pluto Security, "TARS Wars: UI-TARS CVE-2026-81735 Is Under Attack" (2026-12-28 14:48 UTC) — https://pluto.security/blog/cvss-10-in-bytedance/
11. <a id="ref-11"></a>NVD, CVE-2026-81735 (Published 2026-08-27, VulnCheck; 확인 2026-12-29) — https://nvd.nist.gov/vuln/detail/CVE-2026-81735
12. <a id="ref-12"></a>Upwind, "CVE-2026-81735 - Missing auth in UI-TARS-desktop MCP servers enables unauthenticated command execution" (2026-12-28) — https://www.upwind.io/blog/threat-post/cve-2026-81735-missing-auth-in-ui-tars-desktop-mcp-servers-enables-unauthenticated-command-execution
13. <a id="ref-13"></a>Unite.AI, "Pluto Security Details Exploited Command-Execution Flaw in UI-TARS" (2026-12-28 16:36 UTC) — https://www.unite.ai/pluto-security-details-exploited-command-execution-flaw-in-ui-tars/
14. <a id="ref-14"></a>BleepingComputer, "Anthropic removes Claude app system scanner after privacy backlash" (2026-12-28 15:23 UTC) — https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
15. <a id="ref-15"></a>GitHub anthropics/claude-code Issue #121066, "[Desktop] Umber Finch device check: please publish what was collected, how many accounts, retention, and user controls" (2026-12-28 12:19 UTC, updated 19:17 UTC) — https://github.com/anthropics/claude-code/issues/121066
16. <a id="ref-16"></a>The Next Web, "Anthropic removes a hidden Claude check that scanned some computers" (2026-12-28 15:48 UTC) — https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
17. <a id="ref-17"></a>Search Engine Journal, "Anthropic Faces Backlash After Confirming Claude Desktop Spying" (2026-12-28 09:59 UTC) — https://www.searchenginejournal.com/anthropic-confirms-claude-desktop-spying-was-a-test/603119/
18. <a id="ref-18"></a>GitHub LayoutXML/Umber-Finch-check (HN 442점, 2026-12-28 20:36 UTC) — https://github.com/LayoutXML/Umber-Finch-check
19. <a id="ref-19"></a>de-claude.net, "Time to DeClaude" (HN 788점, 2026-12-28 20:36 UTC) — https://de-claude.net/
20. <a id="ref-20"></a>OpenSSH, "Release Notes" (10.7/10.7p1, 2026-12-28, 확인 2026-12-29) — https://www.openssh.org/releasenotes.html
21. <a id="ref-21"></a>OpenSSH, release-10.7 전문 (2026-12-28) — https://www.openssh.org/txt/release-10.7
22. <a id="ref-22"></a>Linuxiac, "OpenSSH 10.7 Released With an Unprecedented Number of Bug Fixes" (2026-12-28 13:54 UTC) — https://linuxiac.com/openssh-10-7-released-with-an-unprecedented-number-of-bug-fixes/
23. <a id="ref-23"></a>Wyoming Public Media, "Wyoming governor declares state of emergency over cyberattacks" (2026-12-28 13:00 UTC, 16:00 MST 갱신) — https://www.wyomingpublicmedia.org/politics-government/2026-12-28/gordon-declares-state-of-emergency-over-cyberattacks
24. <a id="ref-24"></a>WyoFile, "Personal data compromised in recent cyberattacks on Wyoming's state servers" (2026-12-28 18:26 UTC) — https://wyofile.com/wyoming-governor-readies-national-guard-under-cyberattack-state-of-emergency/
25. <a id="ref-25"></a>USA Today, "Wyoming cyber attacks prompt state emergency, governor says" (2026-12-28 20:26 UTC) — https://www.usatoday.com/story/news/nation/2026/12/28/wyoming-cyber-attacks-prompt-state-of-emergency-governor/93399524007/
26. <a id="ref-26"></a>University of Arizona UITS, "Cybersecurity Incident Updates" (2026-12-27 19:40 MST 갱신) — https://it.arizona.edu/incident
27. <a id="ref-27"></a>KJZZ, "University of Arizona shuts down email, delays winter classes after Christmas Eve cyberattack" (2026-12-28 12:22 UTC) — https://www.kjzz.org/education/2026-12-28/university-of-arizona-shuts-down-email-delays-winter-classes-after-christmas-eve-cyberattack
28. <a id="ref-28"></a>BleepingComputer, "Mistral AI urges Vibe sandbox users to rotate creds after breach" (2026-12-28 18:06 UTC) — https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
29. <a id="ref-29"></a>The Hacker News, "Google Bans Use of Gemini to Crack Encryption Following OpenAI and Anthropic" (2026-12-28 15:47 UTC) — https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html
30. <a id="ref-30"></a>Fortune India, "Why Google, OpenAI, and Anthropic Are Tightening AI Safeguards on Cryptography" (2026-12-28 10:23 UTC) — https://www.fortuneindia.com/technology/explained-why-google-has-joined-openai-and-anthropic-in-putting-guardrails-on-ai-models-cryptography-capabilities/178115
31. <a id="ref-31"></a>"A Statement from Cryptography Researchers" (2026-12-11) — https://cryptography-letter.ai/
32. <a id="ref-32"></a>Axios, "Cryptographers blast OpenAI, Anthropic over NSA encryption secrecy" (2026-12-14 10:00 UTC) — https://www.axios.com/2026/12/14/cryptographers-open-letter-openai-anthropic
33. <a id="ref-33"></a>Hugging Face, inclusionAI/DT-OCR-1.0 모델 카드 (created 2026-12-28 06:04 UTC) — https://huggingface.co/inclusionAI/DT-OCR-1.0
34. <a id="ref-34"></a>GitHub ant-research/DT-OCR — https://github.com/ant-research/DT-OCR
35. <a id="ref-35"></a>Hugging Face, inclusionAI/Duo-1.2-distill 모델 카드 (2026-12-27 10:53 UTC 생성, 12-28 13:41 UTC 갱신) — https://huggingface.co/inclusionAI/Duo-1.2-distill
36. <a id="ref-36"></a>Hugging Face, inclusionAI/Duo-1.2-distill-quant (2026-12-27 10:48 UTC 생성) — https://huggingface.co/inclusionAI/Duo-1.2-distill-quant
37. <a id="ref-37"></a>Hugging Face, inclusionAI/Duo-1.2-causal-base — https://huggingface.co/inclusionAI/Duo-1.2-causal-base
38. <a id="ref-38"></a>bitwidth.ai, "Hugging Face Daily Digest Dec 28, 2026" (2026-12-28 12:48 UTC) — https://bitwidth.ai/articles/hugging-face-daily-digest-dec-28-2026
39. <a id="ref-39"></a>Tech Thought Leaders, "Duo v1.2 Needs Eight GPUs for One Video Call" (2026-12-28 22:06 UTC) — https://techthoughtleaders.io/duo-v12-eight-gpus-one-video-call/
40. <a id="ref-40"></a>Kimi API Platform, "Model Inference Pricing" (확인 2026-12-29 08:25 KST; kimi-k3.2-flash $0.30/$1.20) — https://platform.moonshot.ai/docs/pricing/chat
41. <a id="ref-41"></a>Kimi API Platform, "Kimi K3.2 Flash" quickstart — https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart
42. <a id="ref-42"></a>LimitDigest, "Kimi K3.2 Flash is now live on the Kimi API" (2026-12-28 13:18 UTC) — https://buttondown.com/limitdigest/archive/limitdigest-kimi-k32-flash-is-now-live-on-the-kimi/
43. <a id="ref-43"></a>Hugging Face, Dexmal/DM1-Flash 모델 카드 (created 2026-12-25, updated 2026-12-28 14:31 UTC) — https://huggingface.co/Dexmal/DM1-Flash
44. <a id="ref-44"></a>Robotics Daily, "Dexmal opens a 5-billion-parameter robot foundation model" (2026-12-28) — https://roboticsdaily.robotshop.com/capsules/dexmal-dm1-flash-open-source-2026-12/
45. <a id="ref-45"></a>AWS Machine Learning Blog, "Introducing Amazon Bedrock Managed Agents for OpenAI (preview)" (2026-12-28 17:08 UTC) — https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/
46. <a id="ref-46"></a>AWS Docs, "Amazon Bedrock Managed Agents for OpenAI (BMA) (preview)" (확인 2026-12-29) — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html
47. <a id="ref-47"></a>The Next Web, "AWS details its Codex-powered OpenAI agents, free during preview" (2026-12-28 18:25 UTC) — https://thenextweb.com/news/aws-bedrock-managed-agents-openai-codex-preview
48. <a id="ref-48"></a>AWS, "What's New — Recent Announcements" RSS (lastBuildDate 2026-12-28 23:03 GMT, 확인 2026-12-29) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
49. <a id="ref-49"></a>AWS What's New, "AWS IoT Core now supports P-384 server certificates for custom domains" (2026-12-28 18:31 GMT) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iot-core-p384-custom-domain/
50. <a id="ref-50"></a>AWS What's New, "AWS Quick brings Flows automation, research, upgraded agents, and a new web experience to AWS GovCloud (US-West)" (2026-12-28 15:00 GMT) — https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-flows-govcloud-west/
51. <a id="ref-51"></a>Google Cloud, "Release notes" feed (최신 December 26, 2026, 확인 2026-12-29) — https://docs.cloud.google.com/feeds/gcp-release-notes.xml
52. <a id="ref-52"></a>Google Cloud, "GKE release notes" (최신 December 23, 2026, 확인 2026-12-29) — https://docs.cloud.google.com/kubernetes-engine/docs/release-notes
53. <a id="ref-53"></a>Microsoft, "Azure service updates" RSS (lastBuildDate 2026-12-28 17:28 UTC, 확인 2026-12-29) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
54. <a id="ref-54"></a>Microsoft Azure, "[In preview] Public Preview: One click upgrade to Hyperscale" (2026-12-28 16:59 UTC) — https://azure.microsoft.com/updates?id=583246
55. <a id="ref-55"></a>Kubernetes Blog (최신 2026-12-23, 확인 2026-12-29) — https://kubernetes.io/blog/
56. <a id="ref-56"></a>GitHub, "kubernetes/kubernetes Releases" (최신 v1.38.0, 12-16) — https://github.com/kubernetes/kubernetes/releases
57. <a id="ref-57"></a>CNCF Blog feed (확인 2026-12-29) — https://www.cncf.io/feed/
58. <a id="ref-58"></a>CNCF Blog, "Policy as code for multi-tenant AI inference with Kyverno and the Gateway API" (2026-12-28 12:00 UTC) — https://www.cncf.io/blog/2026/12/28/policy-as-code-for-multi-tenant-ai-inference-with-kyverno-and-the-gateway-api/
59. <a id="ref-59"></a>LWN.net, "A pause for man-pages maintenance" (2026-12-28 20:09 UTC; Alejandro Colomar 12-25 메일) — https://lwn.net/Articles/
60. <a id="ref-60"></a>Tech Bytes, "Linux man-pages are no longer maintained due to lack of funding" (2026-12-28 15:30 UTC) — https://techbytes.app/posts/linux-man-pages-are-no-longer-maintained-due-to-lack/
61. <a id="ref-61"></a>MLQ.ai, "Linux man-pages maintainer halts work as sponsors fall from five to three" (2026-12-28 22:42 UTC) — https://mlq.ai/news/linux-man-pages-maintainer-halts-work-after-sponsors-fall-from-five-to-three/
62. <a id="ref-62"></a>GitHub, "opentofu/opentofu v1.13.14" (2026-12-28 17:59 UTC; v1.12.16은 17:47 UTC) — https://github.com/opentofu/opentofu/releases/tag/v1.13.14
63. <a id="ref-63"></a>GitHub Security Advisory GHSA-9jm2-7fph-28cr (2026-12-28 18:01 UTC) — https://github.com/opentofu/opentofu/security/advisories/GHSA-9jm2-7fph-28cr
64. <a id="ref-64"></a>Rust, "channel-rust-stable.toml" (1.101.0, date 2026-12-24, 확인 2026-12-29) — https://static.rust-lang.org/dist/channel-rust-stable.toml
65. <a id="ref-65"></a>Rust, "channel-rust-beta.toml" (0.103.0-beta.3, date 2026-12-27, 확인 2026-12-29) — https://static.rust-lang.org/dist/channel-rust-beta.toml
66. <a id="ref-66"></a>Node.js, "dist index.json" (v27.0.0-alpha.0.5.0 12-23·LTS v26.15.1 12-17, 확인 2026-12-29) — https://nodejs.org/dist/index.json
67. <a id="ref-67"></a>Go, "Downloads" (go1.28rc1 unstable·go1.27.5 stable, 확인 2026-12-29) — https://go.dev/dl/?mode=json&include=all
68. <a id="ref-68"></a>Python, "Downloads release API" (3.16.0a3 12-15·3.15.3·3.14.11 12-08, 확인 2026-12-29) — https://www.python.org/api/v2/downloads/release/?is_published=true
69. <a id="ref-69"></a>GitHub, "spring-projects/spring-boot Releases" (최신 v4.2.1·v4.1.4·v4.0.11, 12-18) — https://github.com/spring-projects/spring-boot/releases
70. <a id="ref-70"></a>GitHub, "microsoft/TypeScript Releases" (최신 7.1.2, 12-17) — https://github.com/microsoft/TypeScript/releases
71. <a id="ref-71"></a>GitHub, "JetBrains/kotlin Releases" (최신 공식 v2.5.20-Beta1·2.5.20-dev 일일 빌드 12-28) — https://github.com/JetBrains/kotlin/releases
72. <a id="ref-72"></a>kernel.org, "releases.json" (stable 7.3.11·longterm 6.18.71 12-23·mainline 7.4, 확인 2026-12-29) — https://www.kernel.org/releases.json
73. <a id="ref-73"></a>GitHub, "containerd/containerd Releases" (최신 v2.4.4·v2.3.9, 12-22) — https://github.com/containerd/containerd/releases
74. <a id="ref-74"></a>GitHub, "moby/moby Releases" (최신 v29.10.2, 12-11) — https://github.com/moby/moby/releases
75. <a id="ref-75"></a>GitHub, "hashicorp/terraform Releases" (최신 v1.17.3, 12-07) — https://github.com/hashicorp/terraform/releases
76. <a id="ref-76"></a>AP News, "Trump says he won't sign chips export control bill but it will become law without him" (2026-12-27 21:54 UTC) — https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d
77. <a id="ref-77"></a>연합뉴스, "美 칩수출통제법 발효 유력…결국 트럼프 손에 효과 완화될 수도" (2026-12-28 15:08) — https://www.yna.co.kr/view/AKR20261228109400009
78. <a id="ref-78"></a>The Verge, "Trump refuses to sign tougher AI export control bill — but will let it become law" (2026-12-28 15:13 UTC) — https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act
79. <a id="ref-79"></a>CNA, "Megaspeed charged with conspiring to transfer US$161.8 million worth of servers containing Nvidia chips" (2026-12-28 10:02 SGT) — https://www.channelnewsasia.com/singapore/nvidia-megaspeed-charged-alleged-criminal-proceeds-6738441
80. <a id="ref-80"></a>CNBC, "Singapore charges Megaspeed over $161.84 million in alleged criminal proceeds" (2026-12-28) — https://www.cnbc.com/2026/12/28/singapore-megaspeed-charges-nvidia-servers.html
81. <a id="ref-81"></a>MITNC.fyi, "llms.txt" 라이브 스냅샷 (2026-12-28 23:14 UTC: 활성 17,628·소유자 4,400·스타 245,326·전환 8,833·되돌림 1,194) — https://mitnc.fyi/llms.txt
82. <a id="ref-82"></a>AIB, "Chinese Developers Adopt Claude-Exclusion Licenses" (2026-12-28; AI Times 원문 12-28) — https://www.aib.vote/en/news/china-developers-no-claude-licenses
83. <a id="ref-83"></a>South China Morning Post, "Some Chinese developers adopt 'No Claude' licence to lock Anthropic out of AI models" (2026-12-27 08:59 UTC) — https://www.scmp.com/tech/tech-war/article/3379446/some-chinese-developers-adopt-no-claude-licence-lock-anthropic-out-ai-models
84. <a id="ref-84"></a>Reuters (Investing.com), "Former OpenAI, Anthropic researchers detail effort to lower safety standards, court documents show" (2026-12-28 17:07 UTC) — https://www.investing.com/news/stock-market-news/formeropenai-anthropic-researchers-detail-effort-to-lower-safety-standards-court-documents-show-5104903
85. <a id="ref-85"></a>전자신문, "오픈AI·앤트로픽 'AI 안전 기준 완화' 의혹…美 법원 진술 공개" (2026-12-29 07:46) — https://www.etnews.com/20261229000049
86. <a id="ref-86"></a>The Next Web, "Hinton fears an AI 'Chernobyl' in 2027 and wants open weights banned" (2026-12-28 11:11 UTC) — https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban
87. <a id="ref-87"></a>뉴스핌, "카카오, 개인형 AI '하츠' 출격…카톡 플랫폼 주도권 지킨다" (2026-12-28 14:36) — https://www.newspim.com/news/view/20261228000475
88. <a id="ref-88"></a>허프포스트코리아, 카카오 하츠 관련 보도 (2026-12-28 17:40) — https://www.huffingtonpost.kr/article/263311
89. <a id="ref-89"></a>뉴스핌, "'모두의 AI' 내년 교육·세무·건강 확장…국민 체감 AI 비서 온다" (2026-12-28 17:14) — https://www.newspim.com/news/view/20261228001054
90. <a id="ref-90"></a>파이낸셜뉴스, "한국인 사로잡은 AI 비서…피클 300만명 뚫고 네이버도 급성장" (2026-12-28 13:50; 와이즈앱·리테일) — https://www.fnnews.com/news/202612281025412211
91. <a id="ref-91"></a>전자신문, "'모두의 AI' 출시 2주…에이닷올 하루 30만명·이음큐브 6만명 이용" (2026-12-28 14:10; 모바일인덱스) — https://www.etnews.com/20261228000276
92. <a id="ref-92"></a>서울경제(네이트), "SKT '에이닷올' 두뇌 업그레이드…답변 품질 높인다" (2026-12-28 17:56) — https://news.nate.com/view/20261228n26448
93. <a id="ref-93"></a>GitHub, "openai/codex Releases" (0.181.0-alpha.33 12-28 06:53 UTC·.34 17:39 UTC, 확인 2026-12-29) — https://github.com/openai/codex/releases
94. <a id="ref-94"></a>GitHub, "openai/codex rust-v0.180.0" (2026-12-23 01:47 UTC, 최신 정식) — https://github.com/openai/codex/releases/tag/rust-v0.180.0
95. <a id="ref-95"></a>9to5Mac, "ChatGPT now lets you prototype iPhone apps right on your iPhone" (2026-12-28 18:52 UTC) — https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/
96. <a id="ref-96"></a>The Next Web, "OpenAI's Codex can now preview iPhone apps in a browser, no Xcode needed" (2026-12-28 13:32 UTC) — https://thenextweb.com/news/openai-codex-cloud-iphone-apps-without-xcode
97. <a id="ref-97"></a>GitHub, "anthropics/claude-code Releases" (최신 v2.1.358, 12-24 03:55 UTC, 확인 2026-12-29) — https://github.com/anthropics/claude-code/releases
98. <a id="ref-98"></a>GitHub, "pydantic/pydantic-ai v2.85.0" (2026-12-28 17:07 UTC) — https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0
99. <a id="ref-99"></a>GitHub, "crewAIInc/crewAI 1.15.56" (12-27 21:56 UTC) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.56
100. <a id="ref-100"></a>GitHub, "agno-agi/agno Releases" (최신 v3.3.6, 12-23) — https://github.com/agno-agi/agno/releases
101. <a id="ref-101"></a>GitHub, "langchain-ai/langgraph Releases" (최신 1.3.6, 12-22) — https://github.com/langchain-ai/langgraph/releases
102. <a id="ref-102"></a>GitHub, "google/adk-python Releases" (최신 v1.40.0·v2.17.1, 12-17~18) — https://github.com/google/adk-python/releases
103. <a id="ref-103"></a>GitHub, "openai/openai-agents-python Releases" (최신 v0.30.0, 12-24) — https://github.com/openai/openai-agents-python/releases
104. <a id="ref-104"></a>GitHub Changelog feed (최신 2026-12-26 20:43 UTC, 확인 2026-12-29) — https://github.blog/changelog/feed/
105. <a id="ref-105"></a>Upstar, "Trending AI agents repos" (2026-12-28 22:47 UTC) — https://upstar.dev/t/ai-agents
106. <a id="ref-106"></a>FastAPI Docs, "MCP - Model Context Protocol" (확인 2026-12-29) — https://fastapi.tiangolo.com/tutorial/mcp/
107. <a id="ref-107"></a>GitHub, "fastapi/fastapi PR #17036 Add MCP support with app.mcp() and FastMCP" (merged 2026-12-27 12:36 UTC) — https://github.com/fastapi/fastapi/pull/17036
108. <a id="ref-108"></a>FastMCP Docs, "FastAPI 🤝 FastMCP" (확인 2026-12-29) — https://gofastmcp.com/docs/integrations/fastapi
109. <a id="ref-109"></a>Hacker News, "FastAPI now supports MCP (powered by FastMCP)" (item 51086720, 2026-12-28 12:43 UTC, 180점) — https://news.ycombinator.com/item?id=51086720
110. <a id="ref-110"></a>GitHub, "modelcontextprotocol/registry v1.8.46" (2026-12-28 10:40 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.46
111. <a id="ref-111"></a>GitHub, "modelcontextprotocol/registry v1.8.47" (2026-12-28 19:05 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.47
112. <a id="ref-112"></a>GitHub, "modelcontextprotocol/servers Releases" (최신 v2.10.0, 12-25) — https://github.com/modelcontextprotocol/servers/releases
113. <a id="ref-113"></a>GitHub, "modelcontextprotocol/inspector Releases" (최신 2.21.0, 12-26) — https://github.com/modelcontextprotocol/inspector/releases
114. <a id="ref-114"></a>GitHub, "modelcontextprotocol/python-sdk Releases" (최신 v2.4.1, 12-21) — https://github.com/modelcontextprotocol/python-sdk/releases
115. <a id="ref-115"></a>GitHub, "modelcontextprotocol/typescript-sdk Releases" (최신 v2.6.0, 12-17) — https://github.com/modelcontextprotocol/typescript-sdk/releases
116. <a id="ref-116"></a>GitHub, "vllm-project/vllm Releases" (최신 v0.36.0, 12-25 10:21 UTC) — https://github.com/vllm-project/vllm/releases/tag/v0.36.0
117. <a id="ref-117"></a>GitHub, "ollama/ollama Releases" (최신 v0.40.26, 12-25) — https://github.com/ollama/ollama/releases
118. <a id="ref-118"></a>GitHub, "mlflow/mlflow Releases" (최신 v3.19.0 12-21; model-catalog/latest 태그 4월 릴리스) — https://github.com/mlflow/mlflow/releases
119. <a id="ref-119"></a>Hugging Face, "Blog feed" (최신 2026-12-21, 확인 2026-12-29) — https://huggingface.co/blog/feed.xml
120. <a id="ref-120"></a>GitHub, "ggml-org/llama.cpp Releases" (야간 빌드 b13789, 2026-12-28 22:18 UTC) — https://github.com/ggml-org/llama.cpp/releases
121. <a id="ref-121"></a>GitHub, "sgl-project/sglang Releases" (최신 v1.0.1, 12-22) — https://github.com/sgl-project/sglang/releases
122. <a id="ref-122"></a>GitHub, "langfuse/langfuse v4.106.0" (2026-12-27 07:14 UTC) — https://github.com/langfuse/langfuse/releases/tag/v4.106.0
123. <a id="ref-123"></a>GitHub, "Arize-ai/phoenix arize-phoenix-v23.4.0" (2026-12-28 18:37 UTC) — https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v23.4.0
124. <a id="ref-124"></a>GitHub, "Arize-ai/phoenix Releases" (arize-phoenix-otel v0.17.5, 2026-12-28 21:40 UTC) — https://github.com/Arize-ai/phoenix/releases
125. <a id="ref-125"></a>GitHub, "open-telemetry/opentelemetry-collector-releases" (v0.168.0-nightly.202612280211, 12-28 02:11 UTC) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases
126. <a id="ref-126"></a>GitHub, "prometheus/prometheus Releases" (최신 3.17.0, 12-11) — https://github.com/prometheus/prometheus/releases
127. <a id="ref-127"></a>Load Factor News, "Exelon Asks FERC to Move PJM's Next Capacity Auction to 2030…" (2026-12-26) — https://loadfactornews.com/readings/2026/12/26/ferc-el27-11-exelon-prompt-auction-answers-pjm-market-monitor-data-center-forecast/
128. <a id="ref-128"></a>Velopers, "국내 IT 기업 기술 블로그 최신 글" (확인 2026-12-29 08:20 KST) — https://velopers.kr/
129. <a id="ref-129"></a>원티드, "코드 대신 계약을 리뷰합니다: AI 에이전트와 함께 만든 웹앱 플랫폼" (2026-12-28) — https://medium.com/wantedjobs/%EC%BD%94%EB%93%9C-%EB%8C%80%EC%8B%A0-%EA%B3%84%EC%95%BD%EC%9D%84-%EB%A6%AC%EB%B7%B0%ED%95%A9%EB%8B%88%EB%8B%A4-ai-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8%EC%99%80-%ED%95%A8
130. <a id="ref-130"></a>토스, "페이퍼 제로 #6: 서류를 읽고 옮겨 적는 OCR" (2026-12-28) — https://toss.tech/article/paper-zero-6
131. <a id="ref-131"></a>채널톡, "목표는 DevRel 없어도 돌아가는 개발 문화" (2026-12-28) — https://tech.channel.io/kr/articles/devrel-engineering-culture-9c845d17
132. <a id="ref-132"></a>채널톡, "등잔 밑은 어두웠습니다: 커스텀 스크롤바 개발해보기" (2026-12-28) — https://tech.channel.io/kr/articles/building-custom-scrollbars-c84e227c
133. <a id="ref-133"></a>AWS Korea Tech Blog, "Amazon Bedrock Gateway와 Smart routing으로 비용 최적화하기" (2026-12-28) — https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-gateway-smart-routing-cost-optimization/
134. <a id="ref-134"></a>위시켓 프로젝트 목록 (확인 2026-12-29 08:22 KST) — https://project.wishket.com/project/
135. <a id="ref-135"></a>위시켓, "Java/React/Next.js 기반 웹·앱 서비스 풀스택 운영 및 유지보수 (재택, 주 20시간)" (160323) — https://project.wishket.com/project/160323/
136. <a id="ref-136"></a>위시켓, "Java/Spring 기반 1금융권 간편결제 서비스 개발 및 운영" (160317) — https://project.wishket.com/project/160317/
137. <a id="ref-137"></a>위시켓, "생성형 AI 기반 보험사 회계·재무 업무 AI 도입 컨설팅" (160324) — https://project.wishket.com/project/160324/
138. <a id="ref-138"></a>위시켓, "LLM/STT 기반 소상공인 업무 자동화 SaaS 플랫폼 풀스택 개발" (160325) — https://project.wishket.com/project/160325/
139. <a id="ref-139"></a>위시켓, "선상낚시 예약 웹 개발 (좌석 예약·선장 승인·출조 일정 관리)" (160318) — https://project.wishket.com/project/160318/
140. <a id="ref-140"></a>위시켓, "마케팅 서비스 썸네일·상세페이지 콘텐츠 디자인" (160331) — https://project.wishket.com/project/160331/
141. <a id="ref-141"></a>위시켓, "Java/Spring 기반 공공기관 웹 시스템 구축·고도화 백엔드 개발" (160299) — https://project.wishket.com/project/160299/
142. <a id="ref-142"></a>위시켓, "스마트공장 피지컬AI 물류 현장 지능화 SW 아키텍트" (160308) — https://project.wishket.com/project/160308/
143. <a id="ref-143"></a>위시켓, "GCP 기반 금융권 FinOps 클라우드 엔지니어" (160306) — https://project.wishket.com/project/160306/
144. <a id="ref-144"></a>위시켓, "Python/SQL 기반 설비 센서 시계열 ML 모델 검증 및 오류 수정" (160298) — https://project.wishket.com/project/160298/
