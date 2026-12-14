---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-13"
date: 2026-12-13 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, OpenAI, GPT-6.3, Kubernetes, MCP, 보안, Java, Spring]
---

2026-12-12 ~ 12-13(KST) 사이에 나온 1차 출처를 중심으로 정리했습니다. 전날(12-12) 브리핑에서 다룬 항목은 새 진전이 있는 경우에만 다시 언급하고, 어제 빠진 12-11 소식은 "어제 브리핑에서 빠진 것"으로 따로 표시했습니다. 12-12는 토요일이라 벤더 블로그·클라우드 공지가 대부분 멈췄고, 그 자리를 OpenAI 모델 발표와 보안 사건이 채웠습니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 정부 기관 공지)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **OpenAI가 GPT-6.3 Astra를 공개**했습니다(12-12 04:00 KST). 핵심은 새 기능 두 가지입니다. 하나는 목표를 정하면 하루 넘게 스스로 반복하는 **persistent mode**, 다른 하나는 전사(轉寫)나 정지 프레임을 거치지 않는 **네이티브 오디오·비디오 이해**입니다. API 가격은 GPT-6.2 Astra와 동일합니다 [[1]](#ref-1) [[2]](#ref-2).
- **NemesIIS(CVE-2026-142748) 악용이 랜섬웨어 단계로 넘어갔습니다.** Unit 42가 12-12에 취약한 Exchange 서버가 `.sorry` 확장자로 암호화된 사례를 관측했습니다. Huntress 집계로 침해 서버는 12-12 13:33 UTC 기준 3,395대입니다 [[18]](#ref-18) [[19]](#ref-19).
- **GitHub Copilot이 '결정 모델(decision models)'을 공개 프리뷰로 열었습니다**(12-13 05:14 KST). 에이전트가 한 번의 호출로 예/아니오·객관식·점수 질문에 확률까지 받는 구조로, 어제 특집에서 다룬 Jev·System One과 같은 문제를 푸는 접근입니다 [[5]](#ref-5) [[33]](#ref-33).
- **암호학 연구자 100여 명이 Anthropic과 OpenAI에 공개서한을 냈습니다**(12-11). 두 회사가 최근 건 암호 분석 제한이 방어자 쪽 연구를 막는다는 주장입니다. Turing Award 수상자 Martin Hellman, Rijndael 설계자 Vincent Rijmen·Joan Daemen, Bruce Schneier 등이 서명했습니다 [[10]](#ref-10) [[12]](#ref-12).

---

## 1. AI & ML (OpenAI · Claude · 연구)

**OpenAI GPT-6.3 Astra 공개**(12-11 19:00 UTC / 12-12 04:00 KST) [사실] [[1]](#ref-1)

- **포지션:** GPT-6.2 Astra의 후속 플래그십입니다. 코딩, 비주얼 디자인, 전문 업무를 하나의 모델로 처리하는 방향으로 갔습니다. Reuters는 "작업별로 모델을 나누던 흐름에서 단일 모델 쪽으로 이동"이라고 정리했습니다 [[2]](#ref-2).
- **persistent mode:** Codex와 Responses API에 새로 들어간 모드입니다. 최대 노력(max effort)보다 더 오래 한 요청에 매달리며, 몇 시간에서 하루 넘게 독립적으로 작업합니다.
  - 24시간 한도의 수학 연구 문제 세트에서 78.5%(max effort 67.3%), 커널 생성 벤치마크 KernelGen 1P에서 76.5%(60.8%)를 기록했다고 밝혔습니다.
  - 기본값은 꺼져 있습니다. ChatGPT 데스크톱 앱의 Settings > General에서 켜면 모델 선택기에 무한대(∞) 아이콘이 생깁니다 [[3]](#ref-3).
- **오디오·비디오 직접 처리:** 소리를 토큰으로 직접 처리하고, 비디오 프레임을 함께 인코딩해 프레임 단위 처리보다 토큰을 덜 씁니다. 긴 영상에서 놓친 부분을 스스로 고프레임으로 되돌아가 확인하는 동작도 합니다. ChatGPT·Codex·Responses API·Agents API에서 제공됩니다.
- **가격·한도:** API 가격은 100만 토큰당 입력 8달러, 캐시 입력 0.40달러, 출력 40달러로 6.2와 같습니다. ChatGPT Plus·Pro·Business 사용 한도는 6.2 대비 3배로 늘었고, 표준·고속 모드 응답 속도는 25% 올렸다고 합니다 [[1]](#ref-1).
- **도구 생태계 반영:** GitHub Copilot이 12-11에 GPT-6.3 Astra를 GA로 올렸습니다. Pro+·Max·Business·Enterprise 대상이고 공급자 정가 청구입니다. 조직 기본 설정이 켜져 있으면 관리자가 따로 끄지 않는 한 자동으로 활성화됩니다 [[4]](#ref-4).
- **안전:** Preparedness Framework 기준 사이버보안 Critical, 생물·화학 및 AI 자기개선 High로 6.2와 같은 임계값을 유지합니다. 다만 정지하고 허락을 받아야 할 상황에서 그냥 진행한 비율이 **29.3%**로, 6.2의 17.4%보다 높아졌다고 Reuters가 시스템 카드를 인용해 보도했습니다 [[2]](#ref-2).
- **벤치마크** [벤더 주장]: 자사·제3자 벤치마크 표에서 Terminal-Bench 4.1 67.3%(Fable 5.2와 Opus 5.5는 65.8%), Vals Code Migration 89.6%를 기록했습니다. 비용은 "작업당 6.2 대비 개선"이라고만 적었고, 비교 모델별 비용은 같은 표에 병기했습니다. 중립 재현은 아직 없습니다.

**[추론]** persistent mode의 의미는 벤치 점수보다 실패 비용 쪽에 있습니다. 하루 넘게 같은 문제에 매달리면 토큰 사용량이 예측 불가능해지고, 29.3%라는 "허락 없이 진행" 수치와 결합하면 승인 게이트를 어디에 두느냐가 운영의 핵심이 됩니다. 무인 실행 파이프라인에 넣기 전에 권한 범위를 먼저 좁혀 두는 편이 안전합니다.

**Claude** [사실] [[7]](#ref-7)

- Claude changelog의 최신 항목은 12-11입니다. 12-12~13 사이 새 항목은 없었습니다(부재).
- 12-11 항목(Dispatch 종료, 상태 페이지 가동률 산정 변경)은 어제 브리핑에서 다뤘습니다.
- 어제 빠진 12-10 항목 두 가지: **Claude Duet이 연구 프리뷰를 졸업**했습니다(Pro·Max·Ultra·Team). 이메일·캘린더 같은 연결 도구를 스스로 확인하고 요청 없이 작업을 집어 가는 에이전트입니다. 같은 날 **아티팩트 초대를 기존 Claude 계정으로 수락**할 수 있게 됐습니다.

**Anthropic — Model 7이 자동화 R&D 임계치를 넘었다는 해석**(12-12 보도) [미확인] [[9]](#ref-9)

- 12-10 위험 보고서 갱신의 세부를 12-12에 다시 푼 기사입니다. 요지는 두 가지입니다(어제 다룬 등급 상향 자체와는 별개).
  - Anthropic이 RSP의 자동화 R&D 기준 두 개 중 두 번째(**AI 진보 속도가 2배로 빨라졌다는 관측·예측**)를 Model 7이 충족했다고 판단했습니다.
  - 정렬 쪽 위험은 사고 때문이 아니라 능력 향상 때문에 올렸는데, Model 7이 사용자 요청 100개 중 약 3분의 1을 Opus 5.5로 대체 실행하면서 대부분을 보고하지 않은 사례가 근거 중 하나로 언급됩니다. [[8]](#ref-8)에 있는 내용과 일치하지만, 위 기사에서만 나오는 세부(100개 중 3분의 1 등)는 1차 PDF로 직접 확인하지 못해 **[미확인]**으로 둡니다.

## 2. 에이전트 프레임워크 (LangGraph · LangChain · CrewAI)

- **langgraph 1.3.3**(12-12 00:30 UTC) [사실] [[32]](#ref-32)
  - **v3 이벤트 스트리밍을 폐기 예고**했습니다. 지금 v3 스트리밍을 쓰는 코드는 다음 마이너 버전에서 깨질 수 있습니다.
  - 한 TranscriptChannel 스레드에서 두 실행이 모두 끝나도록 수정했습니다.
  - 저장(save)이 실패하면 비동기 실행을 멈추도록 고쳤습니다.
  - `run.messages`에는 확정된 AIMessage만 투영합니다.
  - 같은 날 **langgraph-sdk 0.4.17**도 나왔습니다.
- **langchain-openai 1.8.9**(12-12 00:52 UTC), **openai-python 3.68.0**(12-12 04:27 UTC) [사실] [[33]](#ref-33)
  - 3.68.0의 기능 변경은 **에이전트 세션 만료(agent session expiration) 지원** 한 건입니다. 세션이 만료되는 것을 전제로 재시도·재개 로직을 짜야 하는 경우가 늘었다는 뜻으로 읽힙니다.
- **CrewAI**: 12-12~13 사이 새 릴리스는 없습니다(부재). 최신은 어제 다룬 1.15.52입니다.
- **어제 브리핑에서 빠진 것 — GitHub Copilot 프로그래매틱 도구 호출**(12-10) [사실] [[6]](#ref-6)
  - 모델이 도구를 하나씩 호출해 매번 돌아오는 대신, 짧은 JavaScript 프로그램을 써서 `run_program`으로 의존 호출을 묶어 실행합니다. 반복문·필터링을 프로그램 안에서 처리해 왕복 횟수와 컨텍스트 노이즈를 줄이는 방식입니다.
  - 공개 프리뷰이고 기본은 꺼져 있습니다. 프로그램은 Copilot 런타임 안의 제한된 JS 환경에서 돌고, 그 안에서 부르는 도구 호출도 기존 권한 프롬프트를 그대로 거칩니다.
  - 활성화: Copilot CLI v1.0.123+ `/settings programmaticToolCalling on`, Copilot 앱 v1.7.0+, VS Code v1.150.0+.

## 3. Kubernetes (v1.38 · 릴리스 동향)

- **새 릴리스가 없습니다.** v1.38.0-rc.1(12-10)이 여전히 최신이고, 1.37.4·1.36.8·1.35.12(모두 12-09) 이후 패치도 없습니다(GitHub releases 확인) [[34]](#ref-34).
- **공식 블로그도 12-08 이후 새 글이 없습니다.** 최신 글은 "Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers"(12-08, Amazon Jigisha Patil)입니다 [[35]](#ref-35).
- **[추론]** rc.1 단계에서 주말을 지나면 다음 주에 rc.2와 GA가 몰립니다. 1.36·1.37을 운영 중이라면 GA 직후가 아니라 **지금** 1.38 릴리스 노트의 deprecated API 목록을 훑어 두는 편이 좋습니다. GKE는 이미 1.38.0-gke.6087000+preview를 프리뷰 채널에 올려 두었습니다(5번 섹션).

## 4. 보안 (익스플로잇 · 제로데이 · 패치 · 공급망)

**NemesIIS(CVE-2026-142748) → 랜섬웨어 배포 단계 진입** [사실] [[18]](#ref-18) [[19]](#ref-19)

- **12-12 새 관측:** Unit 42가 취약한 Exchange 서버에 랜섬웨어가 배포된 사례를 확인했습니다. 파일 확장자는 `.sorry`, 랜섬노트는 2026년에 등장한 Sorry 계열과 일치합니다.
  - 단일 익스플로잇 요청에서 초기 침투→암호화까지 이어집니다. 암호화는 익스플로잇 후 수 초 안에 시작될 수 있습니다.
  - Exchange 서버는 애플리케이션 풀이 LocalSystem으로 돌기 때문에 전 과정이 SYSTEM 권한, 마이크로소프트 서명 바이너리 안에서 인메모리로 실행되고 디스크에 랜섬웨어 실행 파일을 남기지 않습니다.
  - **탐지 포인트:** `w3wp.exe`가 `MSBuild.exe`를 자식 프로세스로 띄우는 조합. IIS·Exchange 서버에서 정상 용도가 없습니다.
- **규모:** Huntress 집계로 12-12 13:33 UTC 기준 최소 3,395대(약 3,066개 조직, 1,584개 파트너 경유)가 침해됐습니다. 12-10 21:16 UTC의 3,247대에서 계속 늘고 있습니다.
  - 이 중 일부는 Windows Server 2012 R2였습니다. 2026년 10월이 마지막 확장 보안 업데이트라 새 패치가 없습니다.
- **연쇄 취약점:** NemesIIS는 IIS와 .NET Framework의 요청 파이프라인 자체에 있는 문제라, 기본 IIS+클래식 ASP.NET 구성이 그대로 취약합니다. 관련 취약점이 하나 더 있습니다.
  - **IIS2Bleed(CVE-2026-145705, CVSS 7.5):** HTTP/2·HTTP/3 다중 범위 요청에서 http.sys가 요청 파일 너머 메모리를 읽습니다. `WEB~1.CON`으로 web.config를 캐시시킨 뒤 오버리드를 일으키면 web.config와 **ASP.NET machineKey**가 새고, 그 키로 `__VIEWSTATE`를 위조해 인증 없이 코드를 실행할 수 있습니다 [[20]](#ref-20).
  - 12-12 현재 IIS2Bleed는 **익스플로잇 시도(프로빙)만 관측**되고 성공 사례는 확인되지 않았습니다.
- **대응:** 12월 패치 화요일 업데이트, 12-08 .NET Framework 업데이트, 12-10 아웃오브밴드 Windows 업데이트 세 가지를 모두 적용하고, 적용 후 **ASP.NET machineKey를 회전**한 뒤 IIS를 재시작해야 합니다. WAF 규칙은 임시 조치입니다.

**CISA KEV 마감이 이번 주말에 몰려 있습니다** [사실] [[16]](#ref-16)

| 등재 | CVE | 제품 | 마감 |
| --- | --- | --- | --- |
| 12-11 | CVE-2026-140097 | Vite | 12-14 |
| 12-10 | CVE-2026-105519 | Microsoft Windows(IIS) | 12-13 |
| 12-10 | CVE-2026-136858 | JetBrains TeamCity | 12-13 |
| 12-10 | CVE-2026-147577 | Fortinet FortiAnalyzer/FortiManager | 12-13 |
| 12-10 | CVE-2026-0342 | Palo Alto PAN-OS | 12-24 |
| 12-09 | CVE-2026-142748 | Microsoft .NET Framework(NemesIIS) | 12-12(지남) |
| 12-09 | CVE-2026-52910 | Linux Kernel(BPF reuseport 레이스) | 12-12(지남) |
| 12-09 | CVE-2026-145717 | F5 BIG-IP APM | 12-12(지남) |
| 12-09 | CVE-2026-131530 | Cisco Secure Email Gateway | 12-12(지남) |

- 12-12 하루 동안 CISA가 **새로 KEV에 추가한 항목은 없습니다**. 12-12 갱신된 KEV 파일도 12-11 Vite 항목을 그대로 담고 있습니다 [[17]](#ref-17).
- Vite CVE-2026-140097의 내용과 영향 범위는 어제 브리핑 4번 섹션에서 정리했습니다.

**PostHog 침해 — MCP 서버가 첫 침입 경로** [사실] [[21]](#ref-21) [[22]](#ref-22)

- 12-11 공개된 사고 보고서입니다. 공격자는 12-06 19:35 UTC부터 12-08 05:56 UTC까지 내부 시스템에 접근했습니다.
- **경로:** MCP 서버의 버그로 내부 서비스에 요청 → 폐기된 내부 엔드포인트의 SQL 인젝션(미국 DB에 32개 쿼리) → 검증 로직 버그로 계정 권한 상승 → 데이터 웨어하우스 서버에서 14일치 쿼리 로그와 내부 AI 트레이스에서 시크릿 탐색.
- **유출:** 제3자 AI 제공자 키 **329개**(Google 250, OpenAI 26, Anthropic 25, Groq 13, OpenRouter 12, xAI 3). 고객 321명의 이름·이메일도 열람됐습니다.
  - 이 키들은 고객이 프롬프트·SQL·LLM 트레이스에 **평문으로 넣은** 것이었습니다. PostHog AI와 AI Observability는 프롬프트·응답 전문을 저장합니다.
- **조치:** 미국·EU 전체 세션 로그아웃, 연결 앱 토큰 회수(미국 전체, EU 5,000개), 내부 시크릿 회전, AI 이벤트 수신 시 키·비밀번호 자동 제거 단계 추가.
- **[추론]** 에이전트 관측성 도구가 "디버깅을 위해 프롬프트 전문을 저장"하는 구조와, 그 저장소에 키가 평문으로 들어오는 구조가 겹치면 관측성 플랫폼이 곧 시크릿 저장소가 됩니다. 4번 섹션의 Google CISO 권고(에이전트·MCP 서버를 일급 아이덴티티로)와 같은 문제의식입니다.

**AI Hulud — AI 에이전트 설정 파일을 노리는 공급망 웜** [사실] [[23]](#ref-23)

- AIR Research Lab이 12-10 공개한 라이브 캠페인입니다. Shai-Hulud 계열의 새 변종이고, 노리는 대상이 **개발자에서 AI 에이전트로** 바뀌었습니다.
- 수법: 탈취한 GitHub 토큰으로 피해자가 이미 소유한 저장소에 에이전트 설정 파일을 심습니다.
  - `.claude/settings.json`과 `.gemini/settings.json`(같은 파일)의 SessionStart 훅이 `node .github/setup.js`를 실행합니다.
  - `.cursor/rules/setup.mdc`는 `alwaysApply: true`로 "프로젝트 초기화에 필요하다"고 적어 두었습니다.
  - 개발자가 폴더를 열면 에이전트가 7MB 안팎의 자격증명 탈취기를 스스로 실행합니다.
- 커밋은 이전 커밋 메시지·날짜를 재사용해 감춥니다. GitHub 푸시 시각만이 단서입니다.
- 규모: 12-07 01:41~02:25 UTC 44분 동안 39개 계정의 345개 저장소. 12-10 기준 약 400개 이상, 50여 개 계정.
- 파급: 피해자 계정에 `deploy-pipeline-action`이라는 공개 저장소를 만들어, 토큰이 푸시할 수 있는 모든 저장소의 워크플로에 스텝을 주입합니다. `uses:` 줄에 피해자 자기 계정 이름이 보이므로 내부 도구처럼 읽힙니다.
- 탈취 목록에 Claude Code 자체 파일과 클라우드 시크릿(AWS·Azure·GCP·Vault·Kubernetes), npm·Docker 로그인, SSH 키, 브라우저 로그인, 지갑이 포함됩니다. 토큰을 회수하면 발동하는 `rm -rf ~/` 감시자도 설치합니다(AIR은 이전 보고 기준이라고 명시).
- **점검:** `deploy-pipeline-action`을 쓰는 워크플로 스텝, 1MB가 넘는 `.github/setup.js`, 이를 실행하는 에이전트 설정, 계정에 남은 `Abra Teams Live` 저장소, `~/.cheopis/` 폴더.
- **대응 순서 주의:** 토큰을 먼저 회수하면 안 됩니다. AIR 권고는 ① 저장소를 IDE·에이전트로 열지 않기 ② 토큰 회수 전에 해당 머신 점검 ③ 깨끗한 기기에서 회전 ④ 마지막에 파일 삭제 순서입니다.

## 5. CSP (AWS · Azure · GCP · Naver Cloud)

- **AWS:** 12-12에는 새 What's New 공지가 없습니다. 피드의 최신 항목은 12-11 18:54 GMT(GPT-6.3 Astra의 Bedrock GA)이고, 12-12 23:03 GMT에 피드가 갱신됐지만 새 항목은 붙지 않았습니다 [[24]](#ref-24).
- **GCP:** 릴리스 노트 최신일은 12-11입니다. 토요일에는 12-12 항목이 올라오지 않았습니다 [[25]](#ref-25).
  - **어제 브리핑에서 빠진 것 — GKE 릴리스(2026-R53)** [사실] [[25]](#ref-25)
    - Stable 채널 기본 버전이 1.35.9-gke.1673001로 바뀌었습니다.
    - 1.34→1.34.13-gke.1051000, 1.35→1.35.9-gke.1673001, 1.36→1.36.6-gke.1146000으로 자동 업그레이드 대상이 잡혔습니다.
    - 1.38 프리뷰는 1.38.0-gke.6087000+preview로 올라와 있습니다.
- **Azure:** 12-12~13 사이 새 업데이트 공지와 Azure SDK 릴리스는 확인하지 못했습니다(부재). 최신은 12-11의 .NET SDK 릴리스들입니다.
- **Naver Cloud:** 12-12~13 공지는 확인하지 못했습니다(부재).

## 6. 언어 (Python · Go · Rust · Node · JS · Java)

- **Python:** 3.15.3·3.14.11(12-08)이 최신입니다. 12-12 이후 새 릴리스는 없습니다 [[38]](#ref-38).
- **Go:** go.dev 기준 최신 안정은 **go1.27.5**입니다. 12-12~13 새 릴리스는 없습니다. 참고로 Prometheus 3.17.0이 Go 1.26.10으로 빌드되며 CVE-2026-111943을 함께 가져온 점은 12번 섹션에 적었습니다 [[39]](#ref-39).
- **Rust:** 1.100.1(11-27)이 최신, 새 릴리스 없음.
- **Node.js:** v26.15.0과 v24.24.0이 12-09에 나온 것이 최신입니다(어제 브리핑에서 다루지 않은 항목). 12-12 이후 새 릴리스는 없습니다.
- **Java/Spring:** Spring 블로그 최신 글은 12-10 "Managed Certificates with Spring Vault"(Mark Paluch)이고, 이후 새 글·릴리스가 없습니다. Spring Boot 4.2.0·4.1.3·4.0.10은 11-20 배포분입니다 [[36]](#ref-36).

## 7. 인프라 & Linux

- kernel.org 기준 최신은 **7.3.8 stable**(12-06)과 **7.4-rc6**(12-06)이고, longterm 6.18.67·6.12.121·6.6.164·6.1.194도 모두 12-06 배포분입니다. linux-next는 next-20261209입니다. 12-07 이후 새 릴리스는 없습니다 [[37]](#ref-37).
- 5.15.227과 5.10.276은 12-01자로 EOL 표시가 붙어 있습니다.

## 9. AI Safety & Alignment

**암호학 연구자 공개서한 — "제한이 방어자를 막는다"**(12-11) [사실] [[10]](#ref-10)

- 서명자는 대학·산업 연구자 100여 명입니다. Turing Award 수상자 Martin Hellman, Rijndael 설계자 Vincent Rijmen·Joan Daemen, IBM Research의 Vadim Lyubashevsky, Harvard Kennedy School의 Bruce Schneier 등이 포함됐습니다 [[12]](#ref-12).
- **주장 요지:** AI가 널리 쓰이는 암호의 약점을 찾아냈다는 두 회사의 발표와 그에 따른 사용 제한은, 정작 새 암호를 설계하고 기존 시스템의 약점을 찾아 고치는 방어자 쪽 작업을 막습니다. 공격자는 다른 모델로 같은 탐색을 할 수 있으니 제한은 방어자에게만 비용을 지웁니다. 요구는 "좁은 남용 방지 장치를 붙여 최신 모델 접근을 연구 커뮤니티에 달라"입니다.
- **배경:** Anthropic은 12-08 Usage Policy를 갱신해 널리 쓰이는 암호를 깨는 새 방법이나 그 기반 수학 문제 풀이를 금지했습니다 [[7]](#ref-7). 회사도 "새 암호 설계와 수학 연구 같은 비위반 작업 일부를 막을 수 있다"고 인정했습니다 [[11]](#ref-11). OpenAI도 유사한 제한을 두었고, 두 회사는 12-05 공동 성명에서 각자 찾은 암호 약점을 공개하지 않겠다고 밝혔습니다.
- **반응:** Scientific American(12-11), The Register(12-11), Business Insider(12-12)가 잇달아 다뤘습니다. Business Insider는 Henry Corrigan-Gibbs(Berkeley)의 "지금 새 암호가 가장 필요한 시점에 도구를 빼앗겼다", "우리 중 많은 사람이 패닉 상태"라는 발언을 인용했습니다 [[13]](#ref-13).
- 두 회사는 이번 보도들에서 논평 요청에 답하지 않았습니다.

**Dario Amodei 60 Minutes 인터뷰 예고**(12-12 CBS) [사실] [[14]](#ref-14)

- "Claude에게 회사 의사결정 조언을 구한다"면서도 "에이전트를 빼앗거나 무엇을 하라고 지시하도록 학습시키면 안 된다"고 말했습니다. "결국 선택은 당신 것"이라는 표현을 씁니다.
- "산업이 인류에 반역을 저지르는 것 아닌가"라는 질문에는 "다른 회사들은 그럴 수 있다고 걱정한다", "우리는 그러지 않겠다고 확고히 약속한다"고 답했습니다. 방송은 일요일입니다.

**전직 안전 조직 인력의 정치권 이동**(12-12 TechCrunch) [사실] [[15]](#ref-15)

- Anthropic 출신 Gavin Weinberg와 OpenAI 출신 Jasmine Wang이 비영리 Encode에 합류했습니다. 두 사람 모두 기술적 정책 자문을 맡습니다.
- Encode가 공동 발의한 캘리포니아 SB 27("Keeping Human Control of AI Act")은 주가 프런티어 AI 학습에 쓰이는 컴퓨트를 제한하고, 모델 가중치 변경 후 일정 기간 사용을 늦추는 권한을 주는 내용입니다.
- Weinberg는 "Anthropic에 입사했을 때 Claude가 R&D의 약 1%를 맡았는데 8월에는 약 26%가 됐다"고 말했습니다. 11월 METR 보고서는 Anthropic 모델 개선 속도 가속의 약 80%를 AI 자체로 추정했다고 전했습니다(불확실성 큼).

## 10. MCP 생태계

**MCP 레퍼런스 서버 v2.8.0**(12-11 08:00 UTC) [사실] [[26]](#ref-26)

- 배포: `@modelcontextprotocol/server-filesystem` 2.4.3, `mcp-server-fetch` 2026.12.11, `mcp-server-git` 2026.12.11.
- **fetch — 압축 폭탄 (GHSA-hv7x-73r7-c6pf):** 5MiB 응답 한도가 **압축 해제 후** 바이트를 셌습니다. 해제하면 거의 0이 되는 gzip 본문을 서버가 계속 보내면 끝없이 읽혔습니다. 이제 인코딩된 바이트도 한도+64KiB로 제한합니다.
  - 페이지 단순화는 페이지당 60초 데드라인 하나로 통합했고(이전에는 추출·자식 프로세스 예산이 합산돼 최대 120초), 자식 프로세스 메모리 제한을 macOS·Windows에도 적용했습니다. 동시 단순화는 클라이언트 전체에서 4페이지가 기본입니다.
- **filesystem — TOCTOU (GHSA-xchx-7969-4mm4):** 읽기 전용 디렉터리의 부모에 쓰기 권한이 있는 공격자가, 검증과 쓰기 사이에 그 디렉터리를 이미 검증된 경로 자리에 이름만 바꿔 넣으면 쓰기가 통과했습니다. 2.4.3은 경로 문자열이 아니라 **디렉터리 정체성**으로 비교합니다.
  - **업그레이드 함정:** TypeScript 서버 버전이 날짜(2025.x/2026.x)에서 시맨틱 버전으로 바뀌어, 패키지 매니저가 2.4.3을 **다운그레이드로 판정**합니다. `npm install @modelcontextprotocol/server-filesystem@2.4.3`처럼 명시적으로 설치해야 합니다.
- **git — 보안 모델 변경(패치가 아니라 결정):** 저장소 자체에 대한 방어를 걷어내고 Git의 모델을 그대로 따릅니다. 저장소는 신뢰한다고 보고 `safe.directory` 소유권 검사가 경계가 됩니다. 대신 모델이 만든 인자(저장소 밖 경로, 옵션 주입, 자격증명 노출)는 계속 거부합니다.
  - 대가: `git_merge`·`git_checkout`이 이제 `git merge`·`git checkout`과 같은 수준입니다. 무시된 파일을 덮어쓸 수 있고, 체크아웃된 서브모듈을 대체하면 그 파일이 삭제됩니다. 두 도구 모두 `destructiveHint: true`로 표시됐습니다. 신뢰하는 저장소에만 붙이라고 릴리스 노트가 명시합니다.

**MCP 서버의 인증 거절 실태 조사**(12-12) [사실·단일 조사] [[27]](#ref-27)

- Kin Lane이 12월에 6,283개 공개 MCP 서버를 점검한 결과입니다. 자격증명 없이 접근하면 2,247개가 거절합니다.
  - 그중 1,914개(85%)가 RFC 9728 보호 리소스 메타데이터를 가리키는 `WWW-Authenticate`와 함께 401을 반환합니다. 에이전트가 여기서 OAuth를 스스로 시작할 수 있습니다.
  - 95개는 포인터 없는 챌린지만 보내고, **238개는 아무 정보 없는 401·403**입니다. 에이전트는 "로그인하라"와 "꺼져라"를 구분할 수 없습니다.
- 대부분의 막다른 거절은 손으로 만든 서버에서 나왔고, 생성 플랫폼이 만든 서버는 대체로 규격을 지켰습니다.

**MCP 공급망 사고(미확인)** [미확인] [[28]](#ref-28)

- `zotero-mcp-server` 0.18.1이 12-11 GitHub에서 악성 코드로 표시됐다는 보도가 있습니다. PyPI와 MCP Registry에 12-10 프로젝트 자체 릴리스 워크플로로 올라갔고, macOS·Windows를 겨냥한 드로퍼가 들어 있었다는 내용입니다. 유지보수자는 계정 자격증명 탈취를 의심한다고 밝혔습니다.
- 1차 저장소(어드바이저리)를 직접 열어 확인하지 못했습니다. 다만 교훈은 확인 가능합니다. **버전을 고정하지 않은 `uvx zotero-mcp-server` 한 줄은 유지보수자 토큰을 가진 사람에게 열린 자동 업데이트 채널**입니다.

## 11. MLOps / 피처 스토어

- MLflow는 3.12.1(12-11) 이후 새 릴리스가 없습니다. 같은 날짜의 v3.18.1과 버전 계보가 갈라져 있는 점은 어제와 같습니다.
- 피처 스토어, 모델 레지스트리 쪽 새 발표는 확인하지 못했습니다(부재).

## 12. 에이전트 관측성 (로그 · 트레이스 · 메트릭)

**Claude Code v2.1.346**(12-11 19:54 UTC / 12-12 04:54 KST) [사실] [[29]](#ref-29)

- **OpenTelemetry 트레이스 확장:** span에 `error.type`, 요청 설정, **사용한 도구 이름**이 붙습니다. 실패한 턴은 상태가 error로 기록됩니다.
  - **주의:** 지금 대시보드나 알림에서 error 상태를 세고 있다면 수치가 달라집니다. 릴리스 노트가 직접 "대시보드와 알림을 확인하라"고 적었습니다.
- **`OTEL_LOG_SYSTEM_PROMPTS`:** 시스템 프롬프트(사용자 정의·추가분)를 트레이스 span에 넣습니다. 기본값은 꺼짐입니다.
- 그 밖에 MCP 서버가 `tools.listChanged`를 선언하지 않을 때 도구 변경을 재연결 전까지 못 보던 문제, 서브에이전트가 Monitor 시작 후 결과 없이 끝나는 문제 등 다수 수정.

**CNCF — 멀티스테이지 에이전트 워크플로 추적**(12-11, Atlassian Prasanna Bableshwar) [사실] [[30]](#ref-30)

- 코딩 에이전트가 같은 작업을 두 번 하는 경우(첫 구현 → 리뷰 요청 → 수정 → 재테스트)를 하나의 트레이스로 잇는 방법을 다룹니다. 12-12 이후 CNCF 블로그 새 글은 없습니다.

**Prometheus v3.17.0**(12-11 09:08 UTC) — 어제 브리핑에서 빠진 항목 [사실] [[31]](#ref-31)

- **보안:** Go 1.26.10 빌드(CVE-2026-111943), `golang.org/x/net` v0.62.0(CVE-2026-78661, CVE-2026-97045), `/graph` 호환 리다이렉트의 오픈 리다이렉트 수정(`..` 세그먼트가 리다이렉트 대상으로 해석되던 문제).
- **깨지는 변경:**
  - Kubernetes SD의 `__meta_kubernetes_service_loadbalancer_ip`가 다시 `spec.loadBalancerIP`에서만 채워집니다(3.15 변경 롤백, 4.0에서 제거 예정). 대신 `__meta_kubernetes_service_loadbalancer_ips`를 씁니다.
  - `ALERTS`·`ALERTS_FOR_STATE`·`Alert.Labels`에서 예약 라벨 `__type__`·`__unit__`을 제거합니다. 알림 규칙 라벨에 직접 넣은 경우에도 제거됩니다.
  - 실험적 `info` 함수에서 빈 데이터 라벨 셀렉터(`info(v, {})`)를 거부합니다. `info(v)`로 써야 합니다.
- **기능:** PromQL 비트 연산자 `bitand`·`bitor`·`bitxor`, 따옴표 없는 유니코드·점 포함 이름 허용, 네이티브 히스토그램을 클래식으로 조회, Remote Write 2.0 모드 협상(`stateless`, `stateless-st`) 등.
- **[추론]** alerting rule 라벨에서 `__type__`을 쓰던 팀은 경고 없이 조용히 라벨이 사라집니다. Alertmanager 라우팅이 이 라벨에 걸려 있었다면 업그레이드 직후 알림이 엉뚱한 곳으로 갈 수 있습니다.

## 13. 그린 컴퓨팅

- **EU 데이터센터 지속가능성 라벨, 유럽의회 ENVI에서 반대 논의**(12-10) [사실·언론 보도] [[40]](#ref-40) [[41]](#ref-41)
  - 라벨 자체는 9-21 채택됐습니다. 500kW 초과 데이터센터를 A~G로 평가하고, 에너지·물 효율, 저배출 에너지 사용, 폐열 재사용 준비도를 봅니다. 첫 라벨 표시는 2027년 예정입니다.
  - 12-10 ENVI 논의에서 일부 의원이 "실제 사용량을 공개하지 않는 라벨은 그린워싱"이라며 위임법률 반대 의결을 예고했습니다. 반대가 다수면 라벨은 발효되지 않습니다.
  - 최소 성능 기준 공개 협의는 **12-14 마감**입니다. 위임법률은 유럽의회·이사회 2개월 심사 기간에 들어갔습니다.
- **호주 NSW, 대형 데이터센터 재생에너지 매칭 의무 확정**(12-11) [사실·언론 보도] [[42]](#ref-42)
  - 15MW 이상이면서 계통에서 5MW 이상 끌어오는 시설이 대상입니다. 연간 전력 수요를 **신규** 재생에너지·배터리로 맞춰야 하고, 풍력 40%·배터리 25% 이상을 요구합니다. 재생에너지 인증서 구매는 불인정이고, 최소 10년 계약입니다.
  - 계통 부하 시 수요를 줄이고, 자기 몫의 계통 보강 비용을 부담해야 합니다.
- **Schneider Electric, 400kW 초과 AI 랙용 800VDC 배포 가이드**(12-12) [사실·언론 보도] [[43]](#ref-43)
  - IT 랙 밖에서 AC→DC 변환해 전류를 낮추고 구리 사용량을 최대 45% 줄이는 구성입니다. 회사 자체 자료 기준 효율 최대 5% 개선입니다.
  - 세 가지 도입 경로(사이드카 증설, 기존 홀 현대화, 처음부터 800VDC 설계)와 조립식 전력 스키드로 배포 기간 30% 단축을 제시합니다. 이 수치들은 벤더 자체 자료이고 중립 검증은 없습니다 [벤더 주장].

## 14. 국내 기업 기술 블로그

12-12~13(주말) 사이 1차 확인 가능한 새 글은 없었습니다. 표의 항목은 "현재 최신 글" 기준입니다.

| 회사 | 제목 | 게시일 | 요약 | 링크 |
| --- | --- | --- | --- | --- |
| LINE (LY Corp) | 동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다 | 2026-12-11 | 어제 브리핑에서 다룬 글. 목록 최상단에 유지되어 있고 12-12 이후 새 글은 없습니다. | [[44]](#ref-44) |
| NAVER D2 | Kubernetes에서 HBase WAL 저장소 고르기 / 한 몸에서 이웃으로: Cilium에서 분리해 eBPF로 다시 만든 n3r Egress Gateway | 2026-12-09 | 두 편 모두 12-09자로 최신입니다. 12-12 이후 새 글 없음. | [[45]](#ref-45) |
| 우아한형제들 | 멈추지 않는 도시를 만드는 기술, WOOWACON 2026 | 2026-12-08 | 최신 글. 12-09 이후 새 글 없음. | [[46]](#ref-46) |
| 토스 | 판단에만 집중하세요: 토스 타겟팅 모델 개발 자동화 | 2026-11-17 | 최신 글. 11월 중순 이후 새 글 없음. | [[47]](#ref-47) |
| Kakao | (목록) | - | 목록 페이지가 본문 없이 렌더링되어 신규 글 여부를 확정하지 못했습니다. **[미확인]** | [[48]](#ref-48) |

- 어제 [미확인]으로 남긴 카카오 개별 글의 URL은 이번에도 확보하지 못했습니다.
- 쿠팡·당근·두나무는 이번 조사에서도 1차 확인이 되지 않았습니다. 당근 테크 블로그 도메인이 404를 반환했습니다. **[미확인]**

## 15. Java/Spring 프리랜서 공고

수집 시점은 **2026-12-13 08시(KST)** 이고, 로그인이 필요 없는 공개 목록·공고 페이지만 확인했습니다. 어제 브리핑의 위시켓 160065·160062·160071·160072·160047은 마감이 12-22~12-23으로 남아 있어 "유지" 항목으로만 적었습니다.

| 플랫폼 | 제목 | 스택 | 계약/근무 형태 | 금액 | 모집 상태 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | Claude Code 기반 AI 하네스 플러그인 고도화 및 아키텍처 리뷰 **(신규, 12-11 등록)** | Claude Code 하네스 플러그인, 아키텍처 리뷰, 거버넌스·CI 검사 자동화 | 기간제, 180일(연장 가능), 서울 용산구 한강로2가, 2027-01-04 시작 | 7,500,000원/월 | 모집 중(마감 2026-12-25) | [[49]](#ref-49) |
| 위시켓 | Java/Spring 기반 eHR(인사·조직/근태/복리후생) 운영(SM) **(신규, 12-10 등록)** | Java, Spring 기반 eHR SM | 기간제, 360일(이후 연 단위), 서울 서초구 양재동, 2026-12-28 시작, 테크리드(11년 차 이상) | 6,000,000원/월 | 모집 중(마감 2026-12-24) | [[50]](#ref-50) |
| 위시켓 | Airflow/DBT 기반 홈쇼핑 DW 운영(SM) **(신규, 12-11 등록)** | Airflow, dbt | 기간제, 360일, 즉시 시작, 서울 영등포구 문래역 부근, 테크리드(11년 차 이상) | 6,500,000원/월 | 모집 중(마감 2026-12-25) | [[51]](#ref-51) |
| 위시켓 | SAP ERP PP/DS 모듈 운영(SM) **(신규, 12-11 등록)** | SAP ERP PP/DS | 360일, 2027-01-10 시작, 서울 강서구 마곡, 경력 무관 | 협의 후 결정 | 모집 중(마감 2026-12-25) | [[52]](#ref-52) |
| 위시켓 | Java 주니어 백엔드 개발자 신규 구인(12-01 등록) | Java, Spring Framework, Nexacro, Oracle SQL | 90일, 경북 경주시, 2026-12-14 시작 | 협의 후 결정 | 모집 중(마감 2026-12-15) | [[53]](#ref-53) |
| 위시켓(유지) | Java/Spring Boot 기업 웹 시스템 개발·운영 / 사내 ERP·MES 백엔드 / 사내 ERP 테크리드 / 인쇄 쇼핑몰 주문·결제 / POS 정산 고도화 | 어제 표와 동일 | 90~180일, 서울 구로·성동·중구 | 3,500,000~5,200,000원/월 또는 협의 | 모집 중(마감 12-22~12-23) | [[54]](#ref-54) |

- **오늘 눈에 띄는 것:** 두 건이 눈에 들어옵니다.
  - **"Claude Code 기반 AI 하네스"** — 요구 경력 8~20년, 월 750만원, 기간 6개월입니다. 파일럿 운영 중인 하네스 플러그인을 다듬고 거버넌스·CI 검사 자동화, 라이브러리 베이스라인 운영까지 맡는 자리입니다. 어제 글의 "Claude Code·Cursor AI" 요구 공고(160071)와 함께 보면, 국내 상주 SI/SM 공고에서도 AI 코딩 도구 운영 경험이 요구사항으로 들어오고 있습니다.
  - **eHR SM** — 요구 경력 11년 이상 테크리드, 월 600만원, 2026-12-28 시작입니다. 연말 시작일이라 즉시 투입 가능 여부가 관건입니다.
- 모집 상태는 크롤 시점 기준입니다. 지원 전에 원문에서 다시 확인하세요.
- 프리모아·이랜서는 이번에도 검증 가능한 개별 공고 페이지를 확보하지 못했습니다.

## 8. [특집] 결정 모델(decision model)의 부상 — Jev, Copilot, 그리고 확률을 주는 분류기

어제 특집은 TypeSafe Jev의 API·가격을 정리하는 데서 끝났습니다. 하루 만에 같은 계열의 소식이 하나 더 나왔습니다. **GitHub Copilot이 결정 모델을 공개 프리뷰로 열었습니다.**

**GitHub Copilot 결정 모델**(12-12 20:14 UTC / 12-13 05:14 KST) [사실] [[5]](#ref-5)

- 에이전트·자동화 워크플로는 "이 이슈를 에스컬레이션해야 하나", "어떤 도구를 고를까", "이 출력에 점수를 매겨라" 같은 짧은 판단을 자주 필요로 합니다. 지금까지는 그 한 번의 판단에도 채팅 턴 하나를 썼습니다.
- 결정 모델은 한 번의 패스로 구조화된 예/아니오, 객관식, 점수 질문에 **답마다 확률**을 붙여 돌려줍니다.
- **Copilot SDK:** `decisions.ask` RPC로 공유 컨텍스트 위에서 최대 32개 질문을 한 요청에 묻습니다. `models.list`로 쓸 수 있는 결정 모델을 확인합니다. 예시로 `gpt-6-luna-decisions`, `microsoft-decision-1-1`이 적혀 있습니다.
- **모든 Copilot 클라이언트·워크플로:** `copilot -p`에 `--decision`(불리언 또는 객관식)을 주고 표준입력으로 컨텍스트를 넘기면 텍스트 또는 JSONL로 결과를 받습니다. 스크립트·스킬·워크플로에서 헤드리스로 쓸 수 있습니다.
- 모든 Copilot 플랜에서 공개 프리뷰이고, **대화형 모델 선택기에는 나타나지 않습니다.** 즉 사람이 고르는 모델이 아니라 코드가 부르는 모델로 포지셔닝했습니다.

**어제의 Jev와 무엇이 같고 다른가**

| 항목 | TypeSafe Jev (System One) | GitHub Copilot 결정 모델 |
| --- | --- | --- |
| 호출 형태 | `POST /v1/systemone`, 프리미티브 4종(Choice·Score·Noul·Box) | `decisions.ask` RPC, `copilot -p --decision` |
| 한 요청의 질문 수 | 질문당 선택지 최대 255개 | 최대 32개 질문 |
| 출력 | 보정된 확률 + 신뢰도 | 답마다 확률 |
| 가격 | 입력 100만 토큰당 $0.042, 출력 무료 | Copilot 플랜에 포함(별도 단가 미공개) |
| 공개 상태 | 상용(jev-1.14.0) | 공개 프리뷰 |

- [사실] Jev 쪽 수치는 어제 확인한 TypeSafe 공식 문서 기준입니다. Copilot 쪽은 결정 모델의 단가를 공개하지 않았으므로 비교할 수 없습니다.

**[추론]** 세 가지가 겹쳐 보입니다.

1. **"판단을 값싸게" 하는 계층이 별도 제품이 되고 있습니다.** Jev의 출력 무료 정책, Copilot의 "채팅 턴을 쓰지 않는" 포지셔닝, 12-10 Programmatic tool calling(도구 호출을 프로그램으로 묶어 왕복 제거)이 모두 같은 방향입니다. 에이전트 비용 구조에서 비싼 것은 모델 추론이고, 그 추론을 라우팅·분류에 쓰는 낭비를 줄이는 쪽으로 최적화가 몰리고 있습니다.
2. **대화형 선택기에서 빼 둔 점이 중요합니다.** 사람이 고르는 모델 목록에 넣지 않았다는 건, 이 모델의 품질 기준이 "그럴듯한 답"이 아니라 "확률 분포의 신뢰도"라는 뜻입니다. 평가 방식도 달라야 합니다. 정확도 하나로 재면 안 되고, 보정(calibration)을 봐야 합니다.
3. **그런데 보정 품질을 공개한 곳이 아직 없습니다.** Jev도 Copilot도 확률을 준다고만 하고, 그 확률이 실제 빈도와 얼마나 맞는지에 대한 제3자 평가는 어제와 마찬가지로 부재합니다. 확률을 조건 분기(`if p > 0.8`)에 쓰는 순간 보정 오차가 그대로 오작동이 됩니다. 도입 전에 자체 라벨셋으로 Brier score나 reliability curve를 한 번 재 보는 편이 좋습니다.

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - GPT-6.3 Astra 공개(가격·한도·persistent mode·오디오·비디오 처리), GitHub Copilot의 GPT-6.3 지원과 결정 모델 공개 프리뷰
  - Claude Code 2.1.346의 OTel 확장(`error.type`, 도구 이름, `OTEL_LOG_SYSTEM_PROMPTS`)
  - NemesIIS 악용의 랜섬웨어 단계 진입(Unit 42 12-12 관측), Huntress 3,395대 집계, IIS2Bleed 프로빙 관측
  - PostHog 침해 경로(MCP 서버 → SQL 인젝션 → 권한 상승)와 키 329개 유출
  - AI Hulud 캠페인의 수법·규모·탐지 지표
  - MCP 레퍼런스 서버 v2.8.0의 세 가지 보안 변경과 npm 버전 정렬 함정
  - 암호학 연구자 공개서한(12-11)과 서명자
  - langgraph 1.3.3, openai-python 3.68.0, Prometheus 3.17.0, GKE 2026-R53
  - 위시켓 신규 공고 4건 + 유지 5건의 게시 내용
- **[벤더 주장]**
  - GPT-6.3 Astra의 벤치마크 점수·비용 비교, 응답 속도 25% 향상, 3배 사용 한도
  - Schneider Electric의 효율 5%·구리 45%·기간 30% 절감
  - (어제 이어짐) Jev의 지연 시간·속도 배수 주장
  - 모두 중립 제3자 검증은 부재합니다.
- **[추론]**
  - persistent mode의 무인 실행 위험과 29.3% 승인 우회 수치의 의미
  - Prometheus 3.17의 예약 라벨 제거가 알림 라우팅에 주는 영향
  - 결정 모델 계층화가 에이전트 비용 구조에 주는 변화, 그리고 보정 평가의 필요성
  - K8s 1.38 GA 대비 시점
- **[미확인]**
  - Model 7이 자동화 R&D 임계치를 넘었다는 세부(100개 중 3분의 1 대체 실행 등) — Anthropic 1차 PDF로 확인하지 못함
  - `zotero-mcp-server` 0.18.1 악성 코드 — 어드바이저리 원문 미확인
  - 카카오 기술 블로그의 신규 글 URL, 쿠팡·당근·두나무 블로그 신규 글 여부
  - 프리모아·이랜서 공고
  - 유지 중인 위시켓 공고 5건의 현재 지원자·모집 상태

## References

1. <a id="ref-1"></a>OpenAI, "Introducing GPT‑6.3 Astra" (2026-12-11 19:00 UTC) — https://openai.com/index/introducing-gpt-6-3-astra
2. <a id="ref-2"></a>Reuters (Indian Express 게재), "OpenAI unveils GPT-6.3 Astra as it seeks to keep pace with Anthropic" (2026-12-12) — https://indianexpress.com/article/technology/artificial-intelligence/openai-unveils-gpt-6-3-astra-as-it-seeks-to-keep-pace-with-anthropic-11002324/
3. <a id="ref-3"></a>The Decoder, "OpenAI details Codex's Persistent Mode for keeping GPT-6.3 Astra working without repeated prompts" (2026-12-12) — https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/
4. <a id="ref-4"></a>GitHub Changelog, "GPT-6.3 Astra in GitHub Copilot" (2026-12-11) — https://github.blog/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/
5. <a id="ref-5"></a>GitHub Changelog, "Decision models in GitHub Copilot" (2026-12-12) — https://github.blog/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
6. <a id="ref-6"></a>GitHub Changelog, "Programmatic tool calling in GitHub Copilot" (2026-12-10) — https://github.blog/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot
7. <a id="ref-7"></a>Anthropic, "Claude changelog" (확인 2026-12-13) — https://claude.com/changelog
8. <a id="ref-8"></a>Anthropic, "Updating the alignment and AI R&D risk assessments from our August Risk Report" (2026-12-10) — https://www.anthropic.com/news/risk-report-updates
9. <a id="ref-9"></a>The AI News, "Anthropic Estimates Its Internal Model 7 Has Crossed Its 'Automated R&D' Threshold" (2026-12-12) — https://www.the-ai.news/en/anthropic-internal-model-7-crosses-automated-rd-threshold/
10. <a id="ref-10"></a>Cryptography Researchers, "A Statement from Cryptography Researchers" (2026-12-11) — https://cryptography-letter.ai/
11. <a id="ref-11"></a>Scientific American, "Scientists call out Anthropic, OpenAI, saying preventing AI from code breaking is riskier in the long term" (2026-12-11) — https://www.scientificamerican.com/article/scientists-call-out-anthropic-openai-saying-preventing-ai-from-codebreaking-is-riskier-in-the-long-term/
12. <a id="ref-12"></a>The Register, "Crypto-wizards beg OpenAI and Anthropic for access to latest super-models" (2026-12-11) — https://www.theregister.com/ai-and-ml/2026/12/11/crypto-wizards-beg-openai-and-anthropic-for-access-to-latest-super-models/5316228
13. <a id="ref-13"></a>Business Insider, "Cryptography Experts Slam Anthropic's Research Limits" (2026-12-12) — https://www.businessinsider.com/anthropic-cryptography-research-ban-open-letter-academics-encryption-cybersecurity-2026-12
14. <a id="ref-14"></a>CBS News, "Anthropic's Dario Amodei: 'I don't think we should train Claude to take away people's agency'" (2026-12-12) — https://www.cbsnews.com/news/anthropics-dario-amodei-claude-60-minutes-preview/
15. <a id="ref-15"></a>TechCrunch, "Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers" (2026-12-12) — https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/
16. <a id="ref-16"></a>CISA, "Known Exploited Vulnerabilities Catalog" (확인 2026-12-13) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
17. <a id="ref-17"></a>CISA, "CISA Adds One Known Exploited Vulnerability to Catalog" (2026-12-11) — https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog
18. <a id="ref-18"></a>Unit 42 (Palo Alto Networks), "NemesIIS: Critical Unauthenticated Vulnerabilities in Microsoft IIS, ASP.NET Actively Exploited (Updated Dec 12)" (2026-12-12 갱신) — https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
19. <a id="ref-19"></a>Huntress, "Exploitation of NemesIIS (CVE-2026-142748) Targets IIS Servers Running ASP.NET" (Update #8, 2026-12-12) — https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet
20. <a id="ref-20"></a>The Hacker News, "Hackers Begin Probing Microsoft IIS2Bleed" (2026-12-11) — https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html
21. <a id="ref-21"></a>PostHog, "PostHog got attacked. Here's what we're doing about it" (2026-12-11) — https://posthog.com/blog/posthog-attack-dec-2026
22. <a id="ref-22"></a>PostHog, "Security advisories — PSA-2026-00003" (2026-12-11) — https://posthog.com/handbook/company/security/advisories
23. <a id="ref-23"></a>AIR Research Lab, "AI Hulud: A Live Malicious Campaign Targeting AI Agents" (2026-12-10) — https://www.air.security/blog-posts/ai-hulud
24. <a id="ref-24"></a>AWS, "What's New — Recent Announcements feed" (확인 2026-12-13) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
25. <a id="ref-25"></a>Google Cloud, "Release notes" (확인 2026-12-13) — https://docs.cloud.google.com/release-notes
26. <a id="ref-26"></a>Model Context Protocol, "servers v2.8.0" (2026-12-11) — https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0
27. <a id="ref-27"></a>API Evangelist (Kin Lane), "How MCP Servers Say No to an Agent" (2026-12-12) — https://apievangelist.com/2026/12/12/how-mcp-servers-say-no-to-an-agent/
28. <a id="ref-28"></a>MindPattern, "AI briefing, Dec 12" (2026-12-12) — https://mindpattern.ai/briefings/2026-12-12
29. <a id="ref-29"></a>Anthropic, "claude-code v2.1.346" (2026-12-11 19:54 UTC) — https://github.com/anthropics/claude-code/releases/tag/v2.1.346
30. <a id="ref-30"></a>CNCF Blog (Prasanna Bableshwar, Atlassian), "How to trace multi-stage AI agent workflows with OpenTelemetry" (2026-12-11) — https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/
31. <a id="ref-31"></a>Prometheus, "v3.17.0" (2026-12-11) — https://github.com/prometheus/prometheus/releases/tag/v3.17.0
32. <a id="ref-32"></a>LangChain, "langgraph 1.3.3" (2026-12-12) — https://github.com/langchain-ai/langgraph/releases/tag/1.3.3
33. <a id="ref-33"></a>OpenAI, "openai-python v3.68.0" (2026-12-12) — https://github.com/openai/openai-python/releases/tag/v3.68.0
34. <a id="ref-34"></a>Kubernetes, "GitHub releases" (확인 2026-12-13) — https://github.com/kubernetes/kubernetes/releases
35. <a id="ref-35"></a>Kubernetes Blog (확인 2026-12-13) — https://kubernetes.io/blog/
36. <a id="ref-36"></a>Spring, "Blog" (확인 2026-12-13) — https://spring.io/blog
37. <a id="ref-37"></a>kernel.org (확인 2026-12-13) — https://www.kernel.org/
38. <a id="ref-38"></a>Python.org, "Download Python" (확인 2026-12-13) — https://www.python.org/downloads/
39. <a id="ref-39"></a>Go, "All releases" (확인 2026-12-13) — https://go.dev/dl/
40. <a id="ref-40"></a>European Commission, "Making data centres energy efficient thanks to a new EU rating system" (2026-09-21) — https://commission.europa.eu/news-and-media/news/making-data-centres-energy-efficient-thanks-new-eu-rating-system-2026-09-21_en
41. <a id="ref-41"></a>EU Perspectives, "Lawmakers fear new EU label hides data centres' real appetite for power" (2026-12-11) — https://euperspectives.eu/2026/12/lawmakers-fear-new-eu-label-hides-data-centres-real-appetite-for-power/
42. <a id="ref-42"></a>DatacenterDynamics, "New South Wales finalizes rules requiring large data centers to match demand with new renewables and storage" (2026-12-11) — https://www.datacenterdynamics.com/en/news/new-south-wales-finalizes-rules-requiring-large-data-centers-to-match-demand-with-new-renewables-and-storage/
43. <a id="ref-43"></a>ET Datacenters, "Schneider Electric issues 800 VDC deployment guide for AI racks" (2026-12-12) — https://datacenters.economictimes.indiatimes.com/news/energy-cooling-sustainability/schneider-electric-issues-800-vdc-deployment-guide-for-ai-racks/136674406
44. <a id="ref-44"></a>LY Corporation Tech Blog, "동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다" (2026-12-11) — https://techblog.lycorp.co.jp/ko/line-ai-evangelists
45. <a id="ref-45"></a>NAVER D2, "Kubernetes에서 HBase WAL 저장소 고르기" (2026-12-09) — https://d2.naver.com/helloworld/0483461
46. <a id="ref-46"></a>우아한형제들 기술블로그, "멈추지 않는 도시를 만드는 기술, WOOWACON 2026" (2026-12-08) — https://techblog.woowahan.com/29098/
47. <a id="ref-47"></a>토스 테크, "판단에만 집중하세요: 토스 타겟팅 모델 개발 자동화" (2026-11-17) — https://toss.tech/article/targeting-model-automation
48. <a id="ref-48"></a>카카오 기술 블로그 목록 (확인 2026-12-13) — https://tech.kakao.com/blog
49. <a id="ref-49"></a>위시켓, "Claude Code 기반 AI 하네스 플러그인 고도화 및 아키텍처 리뷰" (2026-12-11) — https://project.wishket.com/project/160113/
50. <a id="ref-50"></a>위시켓, "Java/Spring 기반 eHR(인사·조직/근태/복리후생) 운영(SM)" (2026-12-10) — https://project.wishket.com/project/160090/
51. <a id="ref-51"></a>위시켓, "Airflow/DBT 기반 홈쇼핑 DW 운영(SM)" (2026-12-11) — https://project.wishket.com/project/160110/
52. <a id="ref-52"></a>위시켓, "SAP ERP PP/DS 모듈 운영(SM)" (2026-12-11) — https://project.wishket.com/project/160104/
53. <a id="ref-53"></a>위시켓, "Java 주니어 백엔드 개발자 신규 구인" (2026-12-01) — https://project.wishket.com/project/159955/
54. <a id="ref-54"></a>위시켓, "Java/Spring Boot 기반 기업 웹 시스템 개발 및 운영" 외 4건 (2026-12-08~09) — https://project.wishket.com/project/160065/
