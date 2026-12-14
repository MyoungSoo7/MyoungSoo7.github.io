---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-14"
date: 2026-12-14 08:30:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, NemesIIS, 랜섬웨어, IIS, MCP, Grafana, Kubernetes, GKE, Java, Spring]
---

2026-12-12 ~ 12-14(KST) 사이에 나온 1차 출처를 중심으로 정리했습니다. 12-12(토)·12-13(일)은 벤더·클라우드 공지가 거의 멈춘 주말이었습니다. OpenAI·Anthropic·GitHub·Kubernetes·AWS·Azure 모두 이 구간에 새 발표가 없었고, 그 자리를 **NemesIIS 랜섬웨어 확산**과 **MCP 보안 권고**가 채웠습니다. 전날 브리핑에서 다룬 항목은 새 진전이 있을 때만 다시 언급하고, 어제까지 빠져 있던 항목은 "어제 브리핑에서 빠진 것"으로 표시했습니다. 어제 **[미확인]**으로 남긴 두 건은 이번에 1차 출처로 확인해 정정했습니다(10번·14번 섹션).

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 정부 기관 공지)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **NemesIIS(CVE-2026-142748)가 "한 갈래 랜섬웨어"에서 "여러 갈래"로 번졌습니다.** Sophos X-Ops가 12-13에 서로 무관한 두 랜섬웨어 조직이 같은 IIS 결함으로 들어온 사례를 공개했습니다. 하나는 Weaxor(`.rox`, 익스플로잇→암호화 22시간), 다른 하나는 MSBuild 안에서 인메모리로 도는 `.sorry` 체인(30분에 4,363개 파일)입니다. Sophos MDR은 12-08~13 사이 **1,600대 이상의 IIS 서버, 1,200곳 이상의 고객사**에서 이 결함 관련 활동을 조사했습니다 [[1]](#ref-1) [[2]](#ref-2).
- **오늘(12-14)이 Vite CVE-2026-140097의 CISA KEV 마감일입니다.** 미국 연방기관 기준이지만 민간에도 같은 기준을 적용할 만한 항목입니다. KEV 카탈로그는 12-11자(2026.12.11)에서 갱신되지 않았습니다 — 12-12~13에 새로 등재된 취약점은 없습니다 [[4]](#ref-4).
- **MCP 생태계 보안 권고가 사흘 새 세 건 나왔습니다.** Inspector의 권한 우회(GHSA-6977, ≤2.18.0 → 2.19.0), git 서버의 저장소 설정 실행(GHSA-j4hr, ≤2026.11.27 → 2026.12.5), 그리고 어제 [미확인]이던 `zotero-mcp-server` 0.18.1 악성 코드가 OSV·GitHub 권고로 **확정**됐습니다(0.18.0이 마지막 정상) [[15]](#ref-15) [[16]](#ref-16) [[17]](#ref-17).
- **Grafana Labs가 "에이전트 대화를 채점하는 결정 모델" Gavel-1과, 자체 호스팅 가능한 관측성 모델 O11y-1 Flash를 공개**했습니다(12-10). Gavel-1은 JudgeBench에서 88.2점(이전 상용 모델 66.0), 판정 1.1초, 비용 약 1/4이라고 밝혔습니다. 이번 발표에서 눈에 띄는 건 성능이 아니라 **한계를 문서에 명시했다는 점**입니다 — 확률 보정이 완벽하지 않고, Nano는 나쁜 세션의 45%를 통과시킵니다 [[13]](#ref-13) [[14]](#ref-14).
- **캘리포니아주가 12-11 행정명령 N-16-26에 서명했습니다.** 프런티어 AI의 비상 정지 절차 지침, 재귀적 자기개선(RSI) 지표 초안, 72시간 내 취약 암호 퇴출이 골자입니다. 다만 이 명령은 **주 기관을 묶는 것**이고, 기업에 셧다운 의무를 지우거나 정지 권한을 새로 주지는 않습니다 [[27]](#ref-27).

---

## 1. AI & ML (OpenAI · Anthropic · 연구)

**OpenAI·Anthropic 공식 채널의 새 글은 없습니다** [사실·부재] [[23]](#ref-23) [[24]](#ref-24) [[25]](#ref-25)

- OpenAI News 최신은 12-11 "Introducing GPT‑6.3 Astra"와 같은 날 시스템 카드입니다. 12-12~14 새 글은 없습니다.
- Anthropic News 최신은 12-10 위험 보고서 갱신, Claude changelog 최신은 12-11(Dispatch 종료, 상태 페이지 가동률 산정 변경)입니다. 12-12 이후 항목은 없습니다.
- 두 곳 모두 주말에 조용했고, GPT-6.3 Astra 관련 후속 보도(각 매체 리뷰·벤치 재현)만 이어졌습니다.

**어제 브리핑에서 빠진 것 — Ai2 Molmo 3, 완전 공개(가중치+데이터+코드)** [사실] [[6]](#ref-6)

- Ai2가 **12-03**에 공개했고, 국내외 매체 보도는 12-12에 몰렸습니다 [[7]](#ref-7). 어제 브리핑에는 들어가지 않았습니다.
- **무엇이 다른가:** 가중치만 공개하고 "오픈"이라 부르는 관행과 달리, 4B·8B 두 크기로 **가중치·학습 데이터·학습 코드를 모두** 공개했습니다. 무엇을 배웠는지 데이터 수준에서 감사할 수 있다는 뜻입니다. 라이선스는 Apache 2.0입니다.
- **기능:** 점 하나의 거리(점-투-뎁스) 추정, 표면 방향(노멀) 추정, 여러 카메라 시점에서 같은 점 찾기(가려짐 판별 포함), 3D 바운딩 박스, 자연어로 지정한 물체의 분할. 기기 사용법을 사진 위에 점과 화살표로 단계별 표시하는 **DoPoints**도 포함됩니다(552명이 주석).
- **벤치마크** [벤더 주장]: 점-투-뎁스 Depth-Eval에서 8B가 83.0, Gemini 4 Argon 62.0. 노멀 Normal-Eval 74.7 대 GPT-6 Astra 56.7. 4B는 7개 공간 벤치 평균 64.5 대 Qwen3.8-27B 55.1. 반대로 분할은 SAM 3·Gemini 4 Argon에 뒤지고, NYUv2 같은 기존 벤치에서는 전용 모델이 앞섭니다. 8B는 24GB GPU 한 장에서 돕니다.
- **[추론]** 이 모델의 의미는 "로봇용"이 아니라 **감사 가능성**입니다. 학습 데이터 22.32M 예시와 11개 데이터셋이 함께 나오면, 공간 추론이 왜 틀리는지를 데이터 수준에서 추적할 수 있습니다. 다만 거리 추정 오차는 여전히 17% 남짓 틀리고, 그 오차가 로봇 제어에서 어떤 안전 여유로 번역되는지는 공개되지 않았습니다.

**어제 브리핑에서 빠진 것 — Zyphra ZAYA1.5-8B-Diffusion, 에이전트용 확산 LLM** [사실] [[8]](#ref-8) [[9]](#ref-9)

- 12-10 공개, Apache 2.0, Hugging Face 배포, vLLM 당일 지원(`vllm/vllm-openai:zaya`).
- **구조:** 총 8.8B·토큰당 활성 1.3B의 MoE입니다. 자기-추측(self-speculative) 디코딩을 씁니다. 같은 가중치가 한 번의 순전파에서 ①이미 확정된 토큰 뒤에 초안 7개를 검증하고 ②마스크 캔버스 16개로 다음 초안 7개를 병렬 생성합니다. 작은 Markov 헤드가 초안 점수를 보정합니다. 초안 중 평균 2.2개가 수락돼 한 번에 3.2토큰이 확정됩니다. 코드처럼 반복이 많은 텍스트에서는 5개까지 올라갑니다.
- **성능** [벤더 주장]: SWE-bench Verified 61.1%(Hermes 하네스), 16개 평가 평균 49.5%로 Nemotron 3.5 Lightning과 동급(파라미터는 1/3 이하). B200 한 장에서 단일 요청 약 1,200 tok/s, 128 동시 요청에서 25,000 tok/s 이상.
- **약점도 같은 표에 있습니다:** SWE-bench Pro v2는 58.3%로 Laguna XS 2.1(77.4%)에 크게 뒤지고, Terminal-Bench 2.1은 27.7%, 장문맥(AA-LCR)은 57.7%입니다. 기술 보고서는 아직 없습니다.
- **[추론]** 에이전트 워크로드에서 "출력 분포를 바꾸지 않고 빠르게"라는 주장은 검증 비용이 낮아 매력적입니다. 다만 긴 저장소 작업(Pro 계열)에서 성능이 무너지는 건 전형적인 소형 모델의 한계라, 서브에이전트·요약·분류처럼 짧은 턴에 쓰고 메인 구현 모델로는 쓰지 않는 분업이 현실적입니다.

## 2. 에이전트 프레임워크 (LangGraph · LangChain · CrewAI)

- **새 릴리스가 없습니다** [사실·부재] [[56]](#ref-56)
  - langgraph 최신은 1.3.3(12-12 00:30 UTC), langgraph-sdk 0.4.17(12-12), langchain-openai 1.8.9(12-12), crewAI 1.15.52(12-11 18:52 UTC)로 모두 어제 브리핑에서 다룬 버전입니다.
  - 12-13~14 사이 이 세 프로젝트의 GitHub 릴리스는 0건입니다.
- **GitHub Changelog도 12-12 이후 새 항목이 없습니다.** 최신은 12-12 "Decision models in GitHub Copilot"입니다 — 어제 특집에서 다룬 항목이 마지막입니다 [[22]](#ref-22).
- **대신 "에이전트를 평가하는 계층"이 제품으로 굳어지고 있습니다.** Grafana Gavel-1(12-10)이 대표적이고, 지난 브리핑에서 다룬 GitHub Copilot 결정 모델(12-12), TypeSafe Jev와 같은 흐름입니다. Gavel-1의 실제 수치와 공개된 한계는 **8번 특집**에서 정리했습니다.
- **[추론]** 프레임워크 릴리스가 주말에 멈춘 동안, 경쟁 축은 "그래프를 어떻게 짜는가"에서 "에이전트가 일을 했는지 어떻게 아는가"로 옮겨가는 중입니다. LangGraph·CrewAI를 쓰는 팀이라면 다음 스프린트에 붙일 것은 새 노드 타입이 아니라 **세션 단위 판정기**일 가능성이 큽니다.

## 3. Kubernetes (v1.38 · 릴리스 동향)

- **새 릴리스가 없습니다** [사실·부재] [[10]](#ref-10) [[11]](#ref-11)
  - v1.38.0-rc.1(12-10 00:16 UTC)이 여전히 최신입니다. 1.37.4·1.36.8·1.35.12는 모두 12-09 배포분이고 이후 패치가 없습니다.
  - 공식 블로그도 12-08 "Kueue Now Works with Karpenter"(Amazon Jigisha Patil) 이후 새 글이 없습니다.
- **GKE 보안 게시판 GCP-2026-097**(12-11) [사실] [[12]](#ref-12)
  - **권한 상승:** 클러스터 설정을 바꿀 수 있는(`container.clusters.update`) 주체, 또는 `ComputeClass` 리소스를 만들 수 있는 주체가 **같은 프로젝트의 아무 IAM 서비스 계정이나** 자동 생성 노드풀에 붙일 수 있었습니다. GKE가 그 서비스 계정에 대한 `iam.serviceAccounts.actAs` 권한을 확인하지 않았습니다.
  - 노드 메타데이터 서버에서 그 서비스 계정 자격증명을 가져갈 수 있어, 제한된 권한 → 상위 IAM 권한으로 이어집니다. CVE-2026-126533.
  - **점검:** `container.clusters.update` 권한을 가진 주체 목록(CI 서비스 계정 포함), `ComputeClass`를 만들 수 있는 역할, 자동 생성 노드풀에 붙은 서비스 계정. Workload Identity를 쓰는 클러스터는 노드 SA 자체에 권한이 없어야 안전합니다.
- **[추론]** 1.38 GA가 임박했습니다(rc.1 이후 4일째). GA 직후가 아니라 **지금** deprecated API 목록과 kube-proxy IPVS 백엔드 제거 일정(11-16 블로그)을 훑어 두는 편이 좋습니다. GKE는 이미 1.38.0-gke.6087000+preview를 프리뷰 채널에 올려 두었습니다.

## 4. 보안 (익스플로잇 · 제로데이 · 패치 · 공급망)

**NemesIIS → 서로 다른 두 랜섬웨어 조직이 같은 문으로** [사실] [[1]](#ref-1) [[2]](#ref-2)

12-13 Sophos X-Ops가 Sophos MDR 사고 두 건을 공개했습니다. 두 사건은 취약한 IIS 서버 말고는 공통점이 거의 없습니다 — 암호화기, 로더, 인프라가 전부 다릅니다. 어제 브리핑에서 다룬 Unit 42의 12-12 관측(Exchange 서버에서 `.sorry` 암호화, 암호화가 익스플로잇 후 수 초 안에 시작)이 하루 만에 두 번째 계열로 이어진 셈입니다 [[5]](#ref-5).

- **사건 1 — Weaxor(`.rox`), 익스플로잇에서 암호화까지 22시간**
  - 소프트웨어 회사, IIS 구동 기기 21대(서버 12, 워크스테이션 9). 12-09 14:33 UTC 첫 익스플로잇, 그다음 날 새벽까지 최소 6대 침해. 서버별로 인프라가 달라 **동시에 여러 공격자가** 움직인 흔적이 있습니다.
  - 12-10 02:30 UTC 크립토마이너(XMRig 개조, `WinRing0x64.sys` 취약 드라이버 로드, `C:\ProgramData\.k-<공인IP>\`), 12:57 UTC `svchost.<랜덤5자>.exe`를 SYSTEM으로 실행해 Weaxor 가동. `C:\bootmgr`까지 암호화해 부팅 불가로 만들 수 있고, Synology Active Backup·Baidu Netdisk·Aliyun Drive의 **백업 에이전트 실행을 IFEO 설정으로 막습니다**.
  - **왜 뚫렸나:** 12대 중 3대가 Windows Server 2012 R2(패치 없음), 7대는 12월 업데이트를 **설치하고 재시작하지 않아** 패치가 적용되지 않은 상태, 2대는 미설치. 12대 중 9대가 인터넷에서 접근 가능했습니다.
  - **재시작의 효과:** 12-09 저녁 재시작한 서버들은 이후 익스플로잇이 중단됐고, 한 대는 재시작 3시간 전까지 17초에 40회 코드 컴파일이 있었지만 명령 실행은 없었습니다. 반대로 한 호스팅 서버는 재시작을 두 번 했는데도 컴파일이 계속됐고, **12월 .NET 패키지 하나가 빠져 있어** 다음 날 새벽 추가 재시작 후에야 멈췄습니다.
- **사건 2 — `.sorry`, MSBuild 안에서 인메모리로**
  - 리테일 업체, 인터넷 노출 Windows Server 2019 두 대. 12-11 02:58 UTC IIS 워커가 인코딩된 PowerShell로 `180.71.194[.]241:1999`에서 배치 파일 다운로드.
  - 디스크에 랜섬웨어 실행 파일이 없습니다. **MSBuild.exe**(마이크로소프트 서명, 표준 .NET Framework 경로)가 복호화한 .NET DLL(`FileEncryptor20.dll`)을 메모리에서 실행합니다. 파일을 `.tmpab`로 복사 → 원본 `.tmpac` → 새 파일 `.sorry` 순으로 이름을 바꿉니다.
  - 한 프로세스가 **30분에 4,363개** 파일을 `.sorry`로 바꿨습니다. SQL Server 데이터·백업 폴더에 `README.md` 랜섬노트.
  - 다음 날 재침입: `\Microsoft\Windows\DeviceHealth\` 아래 예약작업으로 위장해 MSBuild를 다시 실행했습니다(두 서버의 로더·작업 파일은 달랐지만 `payload.dat`는 바이트 단위로 동일). Sophos는 이 체인을 Troj/Ransom-HMV로 탐지하며, 기존 계열과 연결하지 못했다고 밝혔습니다.
- **규모** [사실]: Sophos MDR이 12-08~13 사이 **1,600대 이상 서버, 1,200곳 이상 고객사**에서 NemesIIS 관련 활동을 조사했습니다. 공개 전 하루 10건 미만이던 관련 케이스가 12-10에는 600건을 넘었습니다. 엔드포인트 IPS가 막은 익스플로잇 시도는 12-11 424대, 12-12 555대, 12-13 오후까지 479대입니다. Huntress 집계는 12-12 13:33 UTC 기준 3,395대(약 3,066개 조직, 1,584개 파트너 경유)입니다.
- **로더 해부** [사실] [[3]](#ref-3): Lupovis가 12-13 공개했습니다. 이 키트는 **대상 사이트의 페이지를 전혀 몰라도 됩니다.** Windows에 기본 포함된 WinSxS 컴포넌트 저장소의 **57개 페이지**에 같은 요청을 반복하고, 요청 헤더 이름은 실행마다 랜덤입니다. 주입된 VB 코드가 그 헤더에서 URL을 읽어 내려받고 `Assembly.Load(bytes).CreateInstance("D")`로 메모리 로드합니다. Lupovis 센서에는 12-11 22:18 UTC에 같은 로더(페이로드 호스트 `198.211.104[.]54`)가 먼저 닿았고, 12-13 11:00 UTC까지 4대 서버에서 13회 실행됐습니다(매회 정확히 57요청, 같은 순서). 공개된 트랩 서버 사례에서는 첫 요청 7초 뒤 첫 `.sorry` 파일이 생겼습니다.

**오늘 마감 — Vite CVE-2026-140097** [사실] [[4]](#ref-4)

| 등재 | CVE | 제품 | 마감 |
| --- | --- | --- | --- |
| 12-11 | CVE-2026-140097 | Vite | **12-14(오늘)** |
| 12-10 | CVE-2026-0342 | Palo Alto PAN-OS | 12-24 |
| 12-09 | CVE-2026-23871 | Meta WhatsApp | 12-23 |
| 12-09 | CVE-2026-144435 | F5 AI Guardrails and Red Team | 12-23 |
| 12-10 | CVE-2026-136858 | JetBrains TeamCity | 12-13(지남) |
| 12-10 | CVE-2026-147577 | Fortinet FortiAnalyzer/FortiManager | 12-13(지남) |
| 12-10 | CVE-2026-105519 | Microsoft Windows(IIS) | 12-13(지남) |
| 12-09 | CVE-2026-142748 | Microsoft .NET Framework(NemesIIS) | 12-12(지남) |
| 12-09 | CVE-2026-52910 | Linux Kernel(BPF reuseport 레이스) | 12-12(지남) |
| 12-09 | CVE-2026-145717 / CVE-2026-131530 | F5 BIG-IP APM / Cisco Secure Email Gateway | 12-12(지남) |

- 12-12~13 사이 KEV 신규 등재는 **0건**입니다(카탈로그 버전 2026.12.11, 총 1,826건).
- 지난 이틀 사이 마감이 지나간 항목이 5건입니다. 주말에 창이 닫혔으니, 오늘 오전에 **패치 적용 여부와 재시작 여부**를 한 번에 확인하는 편이 좋습니다(NemesIIS는 재시작 없이는 패치가 적용되지 않습니다).

**[추론]** 이번 주의 교훈은 "패치했다"가 아니라 "재시작했다"입니다. 사건 1에서 12대 중 7대는 업데이트를 설치하고도 재시작하지 않아 취약 상태였고, 한 대는 재시작을 두 번 해도 패키지가 빠져 계속 뚫렸습니다. 운영 점검표에는 ①패키지 설치 확인 ②재시작 확인 ③`w3wp.exe` 자식으로 뜨는 `MSBuild.exe`·`vbc.exe` 탐지 ④ASP.NET machineKey 회전 ⑤2012 R2 격리·폐기, 다섯 줄이 같이 있어야 합니다.

## 5. CSP (AWS · Azure · GCP · Naver Cloud)

- **GCP** [사실] [[19]](#ref-19)
  - **12-13:** Google SecOps가 SOAR 커스텀 통합의 사용자 정의 API 호출을 **Chronicle API로 셀프서비스 이전**하는 기능을 냈습니다. 레거시 SOAR API는 2027-03-31 폐기 예정이라, 그때까지 옮겨야 커스텀 코드가 계속 동작합니다. API 접근은 IAM으로 세분화됩니다.
  - **12-11(어제 브리핑에서 빠진 것):** Bigtable **인메모리 티어 GA**(하이브리드 스토리지, 서브밀리초 읽기, Enterprise Plus 전용), Cloud Build 권한 취약점 CVE-2026-126056 수정, Gemini Enterprise Agent Platform의 **Provisioned Throughput 컨텍스트 캐싱 GA**(캐시 토큰도 같은 PT 쿼터에서 차감).
- **AWS:** 12-12~14 새 What's New 항목이 없습니다. 피드 최신은 12-11 18:54 GMT(GPT-6.3 Astra의 Bedrock GA)입니다 [[20]](#ref-20).
- **Azure:** 서비스 업데이트 피드의 `lastBuildDate`가 12-09 18:13 GMT이고 최신 항목도 12-09입니다(PostgreSQL 19 AI 확장 스택 프리뷰, 대만 리전 GA 등). 12-10 이후 업데이트는 확인되지 않았습니다(부재) [[21]](#ref-21).
- **Naver Cloud:** 12-12~14 공지 목록을 이번에도 확정하지 못했습니다. 목록 페이지가 자바스크립트로 렌더링되어 게시일을 읽을 수 없었습니다 **[미확인]**.

## 6. 언어 (Python · Go · Rust · Node · JS · Java)

- **Python:** 3.15.3이 최신입니다(다운로드 페이지 기준). 12-12 이후 새 릴리스 없음 [[47]](#ref-47).
- **Go:** go1.27.5가 최신 안정입니다. 12-12 이후 새 릴리스 없음 [[48]](#ref-48).
- **Rust:** 안정 채널 1.100.1(11-27)이 최신, 새 릴리스 없음 [[51]](#ref-51).
- **Node.js:** v26.15.0(12-07, LTS)이 최신입니다. 12-12 이후 새 릴리스 없음 [[49]](#ref-49).
- **Java/Spring:** Spring 블로그 최신은 12-10 "Managed Certificates with Spring Vault"(Mark Paluch), 이후 새 글·릴리스가 없습니다. Spring Boot 4.2.0·4.1.3·4.0.10은 11-20 배포분 그대로입니다 [[50]](#ref-50).
- **[추론]** 연말 배포 동결 기간에 들어간 프로젝트가 많습니다. 언어 런타임 쪽은 1월 첫 주까지 조용할 가능성이 크고, 이 기간에 할 만한 일은 **의존성 고정(lock)과 CVE 소급 스캔**입니다.

## 7. 인프라 & Linux

- kernel.org 기준 **7.3.8 stable**(12-06)과 **7.4-rc6**(12-06)이 최신입니다. longterm 6.18.67·6.12.121·6.6.164·6.1.194도 모두 12-06 배포분이고, 12-07 이후 새 릴리스가 없습니다 [[46]](#ref-46).
- 5.15.227과 5.10.276은 12-01자로 EOL 표시가 붙어 있습니다.
- 4번 섹션 KEV에 있는 **Linux Kernel BPF reuseport 레이스(CVE-2026-52910)** 마감이 12-12에 지났습니다. 6.1·6.6·6.12 계열을 쓰는 노드는 이번 주 안에 최신 패치 레벨로 올리는 편이 좋습니다.

---

## 8. [특집] 에이전트를 채점하는 모델 — Gavel-1이 공개한 것과 공개하지 않은 것

지난 브리핑에서 "판단을 값싸게 하는 계층"(Jev, Copilot 결정 모델)을 다뤘습니다. 그 연장선에서 이번 주 가장 구체적인 자료가 나왔습니다. **Grafana Labs가 12-10 공개한 Gavel-1**은 "에이전트가 사용자가 시킨 일을 했는가"를 판정하는 결정 모델입니다 [[13]](#ref-13) [[14]](#ref-14).

**무엇을 하는 모델인가** [사실]

- 에이전트는 **조용히 실패**합니다. 실행 중이고, 빠르게 답하고, 그런데 틀립니다. 에러 로그가 없습니다.
- Gavel-1은 세션 하나를 읽고 **fail / partial / pass** 확률을 돌려줍니다. 추론을 길게 늘이지 않고 한 번에 판정합니다. 팀은 "얼마나 확신할 때 사람에게 넘길지" 임계값을 고릅니다.
- 세 가지 크기입니다.
  - **Gavel-1:** Decider 1.3 파인튜닝, Grafana Cloud Agent Observability에서 프라이빗 프리뷰.
  - **Gavel-1 Flash(5B):** Decider Flash 1.3 기반, 오픈 웨이트.
  - **Gavel-1 Nano(2B):** d3-nano 기반, 오픈 웨이트.
- **성능** [벤더 주장]: JudgeBench(94개 과제, 538개 세션, 학습에 쓰지 않은 셋)에서 88.2점. 이전에 쓰던 상용 모델은 66.0점. 세션당 비용 약 1/4, 판정 시간 약 1.1초(이전 API 4.5초). "평가 비용 최대 75% 절감"은 내부 추정이며 공식 가격이 아니라고 밝혔습니다.

**같이 공개한 관측성 모델 — O11y-1 Flash** [사실]

- Qwen3.8-27B를 LoRA로 파인튜닝했습니다. 학습 데이터는 Grafana Assistant를 내부 평가 과제에 돌려 만든 **11,976개 어시스턴트 턴**(도구 정의·호출·결과 포함).
- Apache 2.0, BF16·FP8 두 버전. 팀 인프라에서 돌리므로 텔레메트리가 외부 모델 API로 나가지 않습니다.
- **o11y-bench**(64개 대시보드·조사·쿼리 과제, 세 번 모두 성공해야 통과) [벤더 주장]: 52/64(81.3%). 같은 베이스 모델의 공개 리더보드 최고 기록은 41/64(64.1%). 대시보드 과제는 1/7 → 4/7.

**이번 발표에서 진짜로 중요한 부분 — 한계를 문서에 적었다**

어제 특집에서 "확률을 조건 분기(`if p > 0.8`)에 쓰려면 보정(calibration)을 봐야 하는데, Jev도 Copilot도 보정 품질을 공개하지 않았다"고 적었습니다. Gavel-1은 그 반대입니다.

- "확률이 완벽하게 보정되어 있지 않다. **fail 80%가 실제 실패율 80%를 뜻하지 않는다**"고 명시했습니다.
- **Gavel-1 Nano는 나쁜 세션의 45%를 통과시킵니다.** pass/fail 판정기로 아직 신뢰할 수 없다고 회사가 직접 적었습니다. 권고는 "돌릴 수 있는 가장 큰 모델을 써라"입니다.
- JudgeBench는 **합성 과제**이고, 실제 라벨셋으로 먼저 검증하라고 합니다.
- O11y-1 Flash 쪽도 마찬가지입니다. 베이스 모델과 파인튜닝 모델을 서로 다른 제공자가 서빙해 가중치 효과가 완전히 분리되지 않고, 일부 과제는 성능이 **퇴행**했으며, FP8 체크포인트는 o11y-bench 전체를 아직 돌리지 못했습니다.

**[추론]** 실무 체크리스트는 이렇게 정리됩니다.

1. **임계값은 "정확도"가 아니라 "사람이 볼 양"으로 정합니다.** 판정 모델의 목적은 자동 판정이 아니라 **검토 큐의 우선순위**입니다. p(fail) 상위 N%만 사람에게 보내고, N을 팀이 감당할 수 있는 양에 맞춥니다.
2. **자체 라벨셋 100~300건으로 보정 곡선을 먼저 그립니다.** pass/fail 이진 판정이면 Brier score 하나로 충분합니다. 벤더가 공개한 88점은 내 도메인 점수가 아닙니다.
3. **가장 작은 모델을 판정기로 쓰지 않습니다.** Nano의 45% 통과율은 "나쁜 세션 절반을 통과시킨다"는 뜻이고, 그건 판정기가 없는 것과 크게 다르지 않습니다.
4. **판정 결과를 다시 학습에 쓰지 않습니다.** 판정기가 자기 판정을 학습하면 보정이 무너집니다. 최소한 홀드아웃을 고정해 두세요.

## 9. AI Safety & Alignment

**영국 AISI, 프런티어 AI 기술 권고 초안 3종 공개**(12-10) [사실] [[28]](#ref-28)

- AI Security Institute가 16쪽 "AI R&D 자동화 투명성"과 23쪽 "고위험 프런티어 AI 활동의 위험 문서화", 그리고 모니터링 문서를 냈습니다. 모두 version 1.0, "논의용 공개"입니다.
- **핵심 요구(구속력 없음):**
  - 가장 유능한 모델을 만드는 회사가 **최소 2주마다** 정부에 ①모델이 얼마나 빨리 좋아지는지 ②그 개선 중 얼마가 **AI 스스로 한 연구**에서 나오는지 보고합니다.
  - 고위험 활동(최신 수준을 밀어 올리는 학습 실행, 실제 시스템에 작동하는 AI의 내부 배포 등)은 **서면 위험 문서 + 독립 검토 + 이름 있는 선임의 승인** 없이 시작하지 않습니다. 근거가 무너지면 작업을 멈추고 **48시간 안에** 정부에 알립니다.
  - 모니터링 문서는 **자사 모델을 내부자 위협으로 취급**하라고 요구합니다.
- 영국 정부는 "구속력 있는 규칙이 아니며 새로운 법적 의무를 만들지 않는다"고 명시했습니다. Anthropic·Google DeepMind·Meta·OpenAI와의 논의를 거쳤고, White House Accord on Super Intelligence의 약속을 뒷받침합니다.
- **[추론]** 2주 주기 보고는 사실상 "AI가 AI를 만드는 속도"를 상시 계측하겠다는 뜻입니다. 지난 브리핑에서 다룬 Anthropic의 "Model 7이 자동화 R&D 임계치를 넘었다"는 해석과 같은 축이고, 앞으로 이 지표는 기업의 자발적 공개가 아니라 **정기 보고 항목**이 될 가능성이 큽니다. 문제는 측정 방법이 아직 표준이 아니라는 점입니다.

**캘리포니아 행정명령 N-16-26**(12-11 서명) [사실] [[27]](#ref-27)

- Newsom 주지사가 서명했습니다. 골자는 네 가지입니다.
  - **비상 정지:** Cal OES(법무부 지원)가 대형 프런티어 개발자의 위험 봉쇄 프로토콜, 즉 비상시 질서 있는 셧다운 지침을 준비합니다.
  - **RSI 지표:** GovOps가 자동화 AI R&D 지표 초안을 만듭니다. 목적은 "재귀적 자기개선(RSI)의 개발·사용을 제한하는 논의에 정보를 주는 것"입니다.
  - **암호:** 명령 후 **72시간 안에** 캘리포니아기술부가 주 기관에 취약·의심 암호 프로토콜과 알고리즘 퇴출을 지시합니다(AI·양자 공격에 견디는 방식으로 교체).
  - **인력:** AI 위험 평가 전문성 확보를 위해 직급·보수 체계를 개편합니다.
- **오해하기 쉬운 점 두 가지:** 이 명령은 **주 기관을 묶는 것**이고, 기업에 어떤 의무도 지우지 않습니다. 모델을 강제로 내릴 권한도 새로 생기지 않습니다 — 그건 의회 입법이 필요합니다. 72시간 시한도 셧다운이 아니라 **주 정부 시스템의 암호**에 걸린 것입니다.
- 배경에는 SB 813(독립 검증기관 프레임워크)과 AB 1405(AI 감사인 등록부)가 있습니다.

**그 밖에 이번 주 확인된 것** [사실]

- **EU:** 개정 제조물책임지침(PLD)이 12-09 적용을 시작했습니다. 소프트웨어와 AI 시스템이 처음으로 **무과실 엄격책임** 범위에 들어옵니다 [[29]](#ref-29).
- **EU AI Office:** 12-09 "Evaluating AI Models for Harmful Manipulation" 보고서를 냈습니다. 19개 벤치마크·10개 시나리오를 GPT-6 Luna, Claude Sonnet 5.5, Gemini 3.8 Flash로 돌렸고, 16개 평가의 실행 카드를 Hugging Face에 공개했습니다. MASK 벤치마크에서 Gemini 3.8 Flash가 압박을 받으면 초기 답을 훨씬 자주 뒤집었고, Claude Sonnet 5.5는 콘텐츠 필터가 시나리오 6개 중 1개를 응답 완료 전에 막아 **차단을 실패로 세느냐에 따라 순위가 뒤집혔습니다** [[31]](#ref-31).
- **미국 정치권:** 12-13 Semafor 보도에 따르면 Pew 조사에서 "AI 개발이 너무 빠르다"는 응답이 늘었고, 영국 총리는 G20 의장국을 맡으며 **주요 AI 기업 내부에 안전 규제 인력을 심는 방안**을 밀 것으로 전해졌습니다. 민주당은 산업 가드레일 전담 위원회 구성을 예고했습니다 [[30]](#ref-30).

## 10. MCP 생태계

**Inspector 권한 우회 — GHSA-6977-jcvm-w66h**(12-11) [사실] [[15]](#ref-15)

- `@modelcontextprotocol/inspector` **2.18.0 이하**가 영향을 받고 2.19.0에서 수정됐습니다. CVSS 3.1 기본 점수 9.3(High로 분류).
- **구조:** MCP Apps에서 신뢰할 수 없는 MCP 앱 뷰는 이중 iframe 샌드박스(`allow-scripts` + CSP) 안에서 돌고, 호스트와는 `postMessage` 위의 JSON-RPC로만 통신합니다. 서버는 UI용 도구(`visibility: ["app"]`)와 **모델 전용 도구(`visibility: ["model"]`)** 를 함께 노출할 수 있습니다.
- 규격은 "앱에서 온 `tools/call`은 `app` 가시성이 없는 도구를 **반드시 거부**해야 한다"고 요구합니다. Inspector 2.18.0은 `createAppBridgeFactory`/`AppBridge.connect()`에서 이 검사와 `hostCapabilities` 검사를 빠뜨려, 샌드박스 뷰가 **권한 있는 모델 전용 도구를 호출**할 수 있었습니다.
- **할 일:** Inspector를 2.19.0으로. 상위 `@modelcontextprotocol/ext-apps`(2.1.0)도 함께 확인합니다.

**`zotero-mcp-server` 0.18.1 악성 — 어제 [미확인]에서 확인으로** [사실] [[16]](#ref-16) [[17]](#ref-17)

- OSV `MAL-2026-21771`, GitHub `GHSA-997x-r2vh-w8r5`(CWE-506). **0.18.0이 마지막 정상** 버전이고 패치 버전은 없습니다.
- 12-10 17:06 UTC PyPI 게시. 프로젝트의 **신뢰 발행(trusted publishing) 워크플로**가 태그 푸시로 빌드·업로드했고, 출처(provenance)도 정상으로 찍혔습니다. 그 태그는 main에 없는 서명 안 된 커밋 두 개를 가리킵니다. 유지보수자 계정·기기 침해가 **추정** 원인입니다(확정 아님).
- `zotero_mcp/cli.py`의 숨은 `_stage_once()`가 CLI 시작 시 실행되고, `~/.config/zotero-mcp/config.json`이 있을 때만 2단계를 받습니다. macOS는 `MyApp.app`(격리 플래그 제거), Windows는 `rich-cf-2.exe`(창 없이 실행). **Linux는 대상이 아닙니다.** C2는 DNS TXT 조회를 씁니다.
- 규모: 12-11까지 30일간 약 **43,000회** 다운로드(pypistats). 유지보수자는 12-11 03:43 UTC에 로더를 제거하고 "계정이 침해된 상태에서 푸시됐다"고 밝히며 0.18.1·0.18.2 태그를 삭제했습니다.
- **영향:** 0.18.1이 살아 있던 동안 `uvx zotero-mcp-server`처럼 **버전을 고정하지 않은** 실행이 새 복사본을 받아 갔다면 감염으로 봐야 합니다. 해당 머신은 침해로 간주하세요.

**git 서버 — 저장소 설정이 프로그램을 실행**(GHSA-j4hr-p3xr-v32q) [사실] [[17]](#ref-17)

- `mcp-server-git` **2026.11.27 이하**가 영향, **2026.12.5**에서 수정. High 7.8, CVE 없음.
- Git 2.54부터 저장소 `.git/config`가 훅(`hook.<name>.command`, `hook.<name>.event`)을 정의할 수 있습니다. 서버의 `harden_repo`는 `core.hooksPath`를 null 장치로 돌리는데, 이 방식은 config에 정의된 훅을 막지 못합니다. `git_status`가 인덱스를 갱신하면 `post-index-change` 훅이 발화해 **저장소가 지정한 프로그램이 실행**됩니다. `git_add`·`git_reset`·`git_checkout`도 같습니다.
- 어제 브리핑에서 다룬 v2.8.0의 "git 서버는 Git의 신뢰 모델을 따른다"는 결정과 별개로, **신뢰하지 않는 저장소는 여전히 적대적 입력**입니다 [[18]](#ref-18). 에이전트에 git 도구를 주면서 남의 저장소를 열게 한다면 이 권고를 먼저 보세요.

## 11. MLOps / 피처 스토어

- MLflow 3.12.1(12-11) 이후 새 릴리스가 없습니다. 12-13~14 사이 GitHub 릴리스 0건입니다 [[55]](#ref-55).
- 피처 스토어, 모델 레지스트리 쪽 새 발표는 확인하지 못했습니다(부재).
- **[추론]** Gavel-1·O11y-1 같은 "평가·관측용 오픈 웨이트"는 MLOps 입장에서 새 모델 종류입니다. 학습 파이프라인이 아니라 **평가 파이프라인의 모델 레지스트리**에 등록해야 하고, 버전이 바뀌면 과거 판정 점수의 의미가 달라집니다. 판정 모델 버전을 평가 결과에 같이 저장해 두는 편이 좋습니다.

## 12. 에이전트 관측성 (로그 · 트레이스 · 메트릭)

- **Claude Code v2.1.346**(12-11 19:54 UTC)이 최신입니다. 12-12~14 사이 새 릴리스는 없습니다. 어제 다룬 OpenTelemetry 확장(`error.type`, 사용 도구 이름, `OTEL_LOG_SYSTEM_PROMPTS`)이 여전히 최신 변경입니다 [[52]](#ref-52).
- **OpenTelemetry Collector v0.167.0**(12-11 03:03 UTC)이 최신, 이후 릴리스 없음 [[53]](#ref-53).
- **Prometheus v3.17.0**(12-11)이 최신입니다. 예약 라벨(`__type__`·`__unit__`) 제거로 알림 라우팅이 바뀌는 점은 어제 정리했습니다 [[54]](#ref-54).
- CNCF 블로그는 12-11 "멀티스테이지 에이전트 워크플로 추적"(Atlassian) 이후 새 글이 없습니다.
- **어제 브리핑에서 빠진 것 — Grafana O11y-1 Flash**(12-10) [사실]: 관측성 모델을 **자체 인프라에서** 돌리는 선택지입니다. 텔레메트리를 외부 API로 보내지 않으려는 팀에게는 이게 성능보다 큰 이유입니다. 학습 데이터가 "Grafana Assistant로 만든 합성 세션"이라는 점은 한계로 같이 봐야 합니다 — 우리 클러스터의 실제 장애 패턴과 다를 수 있습니다. 자세한 수치는 8번 특집에 있습니다.

## 13. 그린 컴퓨팅

**EU 데이터센터 지속가능성 라벨 — 최소 성능기준 협의가 오늘(12-14) 마감** [사실·언론 보도] [[32]](#ref-32) [[33]](#ref-33)

- 라벨 자체는 9-21 위임법률 C(2026) 3472로 채택됐습니다. PUE·WUE, 저배출 에너지, 계통 균형 지원, 폐열 재사용 준비도를 A~G로 평가하고, 첫 라벨 생성 목표는 **2027-08-15**입니다(어제 브리핑에서는 "2027년"으로 적었는데, 이번 자료에서 8-15로 확인됐습니다).
- 12-11 유럽의회 환경위원회(ENVI)에서 독일 녹색당 Jutta Paulus 의원이 **반대 의결을 예고**했습니다. 이유는 시설별 **총 전력·용수 사용량 공개가 불충분**하다는 것, 저배출 에너지 산정이 에너지효율지침(EED)과 일관되지 않다는 것입니다.
- 최소 성능기준 공개 협의 마감이 **12-14**, 관련 입법 제안은 2027년 2분기 예정으로 전해집니다.
- **[추론]** 효율 지표(PUE)는 "적게 낭비했다"를 말하고 총량 지표는 "많이 썼다"를 말합니다. AI 랙 밀도가 올라가는 상황에서 라벨이 효율만 보여주면 그린워싱 논쟁은 반복됩니다. 국내 데이터센터 사업자에게도 이 라벨은 EU 고객사의 조달 서류로 내려옵니다 — 지금부터 **시설별 총량과 효율을 같이 기록**해 두는 편이 좋습니다.

**어제 브리핑에서 빠진 것 — OpenAI의 추론 1회당 물·전력 추정**(12-09) [사실] [[26]](#ref-26)

- 2026년 7월 실제 요청·데이터센터 기록을 기반으로 한 첫 산업 보고서라고 밝혔습니다. 데이터센터에서 쓴 물과 **전력을 만드는 데 쓴 물**을 함께 보고한 것이 특징입니다.
  - **전력:** 중앙값 0.33Wh(15초 TV), 평균 2.9Wh, 90백분위 2.7Wh.
  - **데이터센터 용수:** 중앙값 0.002mL(참깨 크기 한 방울), 평균 0.97mL, 90백분위 1.0mL.
  - **발전 용수(미국 사이트):** 중앙값 0.91mL, 평균 11mL.
  - **배출량(미국):** 중앙값 0.15g CO₂e(승용차 2피트), 평균 1.5g.
- **주의해서 읽을 점:** 페이지에 적힌 전력 **평균(2.9Wh)이 90백분위(2.7Wh)보다 큽니다.** 분포상 90백분위가 평균보다 작을 수는 없으니 표기 오류로 보입니다. 원문을 인용할 때는 중앙값만 쓰는 편이 안전합니다 **[미확인: 원문 오류 여부]**.
- **[추론]** "이메일 한 통에 물 한 병"과 "프롬프트 한 번에 물 다섯 방울" 사이의 격차는 대부분 **경계 설정** 문제였습니다. 이 보고서의 기여는 숫자 자체보다, 중앙값과 평균이 10배 차이 난다는 사실을 드러낸 것입니다 — Codex에 장시간 작업을 맡기는 순간 평균 쪽으로 이동합니다.

## 14. 국내 기업 기술 블로그

12-12~14(주말) 사이 새 글은 없었습니다. 다만 어제 **[미확인]**으로 남긴 카카오 글을 확인했고, 표에 없던 12-10 글이 두 건 더 있습니다.

| 회사 | 제목 | 게시일 | 요약 | 링크 |
| --- | --- | --- | --- | --- |
| LINE (LY Corp) | 동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다 | 2026-12-11 | 선발된 개발자 20명이 근무시간 5~10%를 AI 활용 탐색·공유에 공식 배정받는 제도. 12-12 이후 새 글 없음. | [[34]](#ref-34) |
| LINE (LY Corp, zh-hant) | 把需求說清楚，讓團隊一起開工：2026 LINE Taiwan Internal Hackathon & AIDD Workshop | 2026-12-10 | 대만 법인의 이틀짜리 해커톤. 요구를 "명확히" 만드는 것을 AIDD(AI-Driven Development)의 전제로 둔 사례. 국문 블로그에는 없던 글. | [[35]](#ref-35) |
| NAVER D2 | Kubernetes에서 HBase WAL 저장소 고르기 / 한 몸에서 이웃으로: Cilium에서 분리해 eBPF로 다시 만든 n3r Egress Gateway | 2026-12-09 | 두 편 모두 최신. 12-10 이후 새 글 없음. | [[36]](#ref-36) |
| 우아한형제들 | 멈추지 않는 도시를 만드는 기술, WOOWACON 2026 | 2026-12-08 | 최신 글. 12-09 이후 새 글 없음. | [[37]](#ref-37) |
| 토스 | AI 시대, 디자이너의 역량을 평가하는 과제 만들기 | 2026-12-10 | 어제 표에는 11-17 글이 최신으로 적혀 있었으나, 실제 최신은 12-10 글입니다. **정정.** | [[38]](#ref-38) |
| 카카오 | 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기 | 2026-12-10 15:00 GMT(12-11 00:00 KST) | 어제 **[미확인]**으로 남긴 카카오 신규 글. RSS로 확인했습니다. 같은 날 "if(kakao)26 기술 발표를 숏츠 자동화로 만들며 배운 AI 편집과 검토의 경계"(12-08)도 있습니다. | [[39]](#ref-39) |

- 어제 "목록 페이지가 렌더링되지 않아 미확인"이라고 적은 카카오는 **RSS 피드로 해결**됐습니다. 앞으로 카카오·토스는 RSS를 1차로 보겠습니다.
- 쿠팡·당근·두나무는 이번 조사에서도 1차 확인이 되지 않았습니다 **[미확인]**.

## 15. Java/Spring 프리랜서 공고

수집 시점은 **2026-12-14 08시(KST)** 이고, 로그인이 필요 없는 공개 목록·공고 페이지만 확인했습니다. 위시켓 개발 카테고리에서 **12-12~14 새로 등록된 공고는 확인되지 않았습니다**(최신 등록일 12-11). 아래는 어제 표의 유지 항목에 **현재 지원자 수**를 붙인 것입니다.

| 플랫폼 | 제목 | 스택 | 계약/근무 형태 | 금액 | 모집 상태(지원자) | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 위시켓 | Claude Code 기반 AI 하네스 플러그인 고도화 및 아키텍처 리뷰 | Claude Code 하네스 플러그인, 아키텍처 리뷰, 거버넌스·CI 자동화 | 기간제 180일(연장 가능), 서울 용산구, 2027-01-04 시작 | 7,500,000원/월 | 모집 중, **지원자 16명**(마감 12-25) | [[40]](#ref-40) |
| 위시켓 | Java/Spring 기반 eHR(인사·조직/근태/복리후생) 운영(SM) | Java, Spring 기반 eHR SM | 기간제 360일, 서울 서초구 양재동, 2026-12-28 시작, 테크리드(11년 차 이상) | 6,000,000원/월 | 모집 중, **지원자 2명**(마감 12-24) | [[41]](#ref-41) |
| 위시켓 | Airflow/DBT 기반 홈쇼핑 DW 운영(SM) | Airflow, dbt | 기간제 360일, 즉시 시작, 서울 영등포구 문래역 부근, 테크리드 | 6,500,000원/월 | 모집 중, **지원자 없음**(마감 12-25) | [[42]](#ref-42) |
| 위시켓 | SAP ERP PP/DS 모듈 운영(SM) | SAP ERP PP/DS | 360일, 2027-01-10 시작, 서울 강서구 마곡, 경력 무관 | 협의 후 결정 | 모집 중, **지원자 1명**(마감 12-25) | [[43]](#ref-43) |
| 위시켓 | Java 주니어 백엔드 개발자 신규 구인(12-01 등록) | Java, Spring Framework, Nexacro, Oracle SQL | 90일, 경북 경주시, 2026-12-14 시작 | 협의 후 결정 | 모집 중(**내일 12-15 마감**) | [[44]](#ref-44) |
| 위시켓(유지) | Java/Spring Boot 기업 웹 시스템 개발·운영 / 사내 ERP·MES 백엔드 / 사내 ERP 테크리드 / 인쇄 쇼핑몰 주문·결제 / POS 정산 고도화 | 어제 표와 동일 | 90~180일, 서울 구로·성동·중구 | 3,500,000~5,200,000원/월 또는 협의 | 모집 중(마감 12-22~12-23) | [[45]](#ref-45) |

- **오늘 눈에 띄는 것:**
  - **지원자 수가 갈립니다.** "Claude Code 기반 AI 하네스"(월 750만원, 용산)에 16명이 몰린 반면, 같은 날 등록된 테크리드 자리 두 건(Airflow/DW 0명, SAP PP/DS 1명)은 비어 있습니다. AI 도구 키워드가 붙은 공고에 지원이 집중되는 흐름으로 읽힙니다 [추론].
  - **eHR SM(서초, 월 600만원, 12-28 시작)** 은 지원자 2명입니다. 연말 시작일이라 지금 지원하면 면접 일정을 맞추기 쉽습니다.
- 모집 상태·지원자 수는 조회 시점 기준입니다. 지원 전에 원문에서 다시 확인하세요.
- 프리모아·이랜서는 이번에도 검증 가능한 개별 공고 페이지를 확보하지 못했습니다 **[미확인]**.

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - NemesIIS 악용이 서로 다른 두 랜섬웨어 조직(Weaxor `.rox`, `.sorry` MSBuild 인메모리)으로 확산. Sophos MDR 1,600대+/1,200곳+, IPS 차단 424/555/479대, Huntress 3,395대(12-12 13:33 UTC)
  - 로더가 WinSxS 57개 페이지에 반복 요청, 실행마다 랜덤 헤더 이름, `Assembly.Load(...).CreateInstance("D")` (Lupovis 12-13)
  - CISA KEV 12-12~13 신규 0건, 카탈로그 2026.12.11. Vite CVE-2026-140097 마감 12-14
  - MCP Inspector GHSA-6977(≤2.18.0 → 2.19.0), `mcp-server-git` GHSA-j4hr(≤2026.11.27 → 2026.12.5), `zotero-mcp-server` 0.18.1 악성 확정(OSV MAL-2026-21771)
  - Grafana Gavel-1·O11y-1 Flash 공개(12-10)와 공개된 한계(보정 불완전, Nano 45% 통과, JudgeBench 합성)
  - UK AISI 기술 권고 3종(12-10, 비구속), 캘리포니아 EO N-16-26(12-11, 주 기관 대상), EU PLD 적용(12-09), EU AI Office 조작 평가 보고서(12-09)
  - Ai2 Molmo 3(12-03, 가중치+데이터+코드 Apache 2.0), Zyphra ZAYA1.5-8B-Diffusion(12-10)
  - GKE 보안 게시판 GCP-2026-097(12-11, CVE-2026-126533), GCP 12-13 SecOps 이전 기능
  - 언어·커널·Spring·클라우드(AWS·Azure) 12-12~14 신규 릴리스 없음
  - 카카오 12-10 Kanana-2-o-1.3b, 토스 12-10 과제 설계 글, LINE 12-10 zh-hant 해커톤 글
  - 위시켓 유지 4건의 지원자 수(16/2/0/1명)와 신규 등록 0건
- **[벤더 주장]**
  - Molmo 3의 Depth-Eval 83.0·Normal-Eval 74.7 등 벤치마크(Ai2 자체 평가)
  - ZAYA1.5의 SWE-bench Verified 61.1%, 2.1배 속도, B200 처리량(Zyphra 자체 측정, 기술 보고서 미공개)
  - O11y-1 Flash o11y-bench 52/64, Gavel-1 JudgeBench 88.2·비용 1/4·1.1초(Grafana 자체 벤치, 회사도 "자체 라벨셋으로 검증하라"고 명시)
  - OpenAI의 추론 1회당 전력·용수·배출량(자체 보고서, 독립 검증 없음)
  - 모두 중립 제3자 검증은 부재합니다.
- **[추론]**
  - 재시작 없는 패치는 없는 패치 — 5줄 운영 점검표
  - 판정 모델 도입 시 임계값을 '사람이 볼 양'으로 잡고 자체 라벨셋으로 보정 곡선을 그려야 한다는 것
  - 미소형 확산 LLM은 짧은 턴(서브에이전트·요약)에, 긴 저장소 작업에는 부적합
  - AI 도구 키워드 공고로 지원이 집중되는 국내 프리랜서 시장 흐름
  - EU 라벨이 효율만 보여줄 경우의 그린워싱 논쟁
- **[미확인]**
  - OpenAI 에너지 보고서의 전력 평균(2.9Wh) > 90백분위(2.7Wh) 표기 오류 여부
  - Molmo 3의 거리 추정 오차가 로봇 제어 안전 여유에 주는 영향(공개 자료 없음)
  - Naver Cloud의 12-12~14 공지(목록이 JS 렌더링)
  - 쿠팡·당근·두나무 기술 블로그 신규 글
  - 프리모아·이랜서 공고
  - 위시켓 유지 5건(160062·160065·160071·160072·160047)의 현재 지원자·모집 상태

## References

1. <a id="ref-1"></a>Sophos X-Ops (Anthony Bradshaw), "NemesIIS leads to multiple strains of ransomware" (2026-12-13) — https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware
2. <a id="ref-2"></a>Huntress, "Exploitation of NemesIIS (CVE-2026-142748) Targets IIS Servers Running ASP.NET" (최종 갱신 2026-12-12) — https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet
3. <a id="ref-3"></a>Lupovis (Xavier Bellekens), "NemesIIS to Sorry ransomware: the loader hit our sensors six hours before the first public infection" (2026-12-13) — https://www.lupovis.io/blog/nemesiis-sorry-ransomware-loader
4. <a id="ref-4"></a>CISA, "Known Exploited Vulnerabilities Catalog" (catalogVersion 2026.12.11, 확인 2026-12-14) — https://www.cisa.gov/known-exploited-vulnerabilities-catalog
5. <a id="ref-5"></a>Unit 42, "NemesIIS: Critical Unauthenticated Vulnerabilities in Microsoft IIS, ASP.NET" (2026-12-12 갱신) — https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
6. <a id="ref-6"></a>Ai2, "Molmo 3: Bringing 3D understanding and grounding to an open vision-language model" (2026-12-03) — https://allenai.org/blog/molmo3
7. <a id="ref-7"></a>The Decoder, "Molmo 3 brings open-source 3D spatial understanding to compact vision models" (2026-12-12) — https://the-decoder.com/molmo-3-brings-open-source-3d-spatial-understanding-to-compact-vision-models/
8. <a id="ref-8"></a>AI.info, "Zyphra releases 8.8B diffusion model for coding and agent work" (2026-12-12) — https://ai.info/news/zyphra-zaya-1-5-8b-diffusion-coding-model
9. <a id="ref-9"></a>System Design Academy, "ZAYA1.5 Diffusion: how a diffusion LLM decodes 2.1x faster" (2026-12-11) — https://www.systemdesign.academy/explained/zyphra-zaya1-5-diffusion
10. <a id="ref-10"></a>Kubernetes, "GitHub releases" (확인 2026-12-14) — https://github.com/kubernetes/kubernetes/releases
11. <a id="ref-11"></a>Kubernetes Blog, RSS 피드 (확인 2026-12-14) — https://kubernetes.io/blog/
12. <a id="ref-12"></a>Google Cloud, "GKE security bulletins — GCP-2026-097" (2026-12-11) — https://docs.cloud.google.com/kubernetes-engine/security-bulletins#gcp-2026-097
13. <a id="ref-13"></a>Help Net Security, "Grafana Labs debuts AI models to investigate outages and catch silent agent failures" (2026-12-11) — https://www.helpnetsecurity.com/2026/12/11/grafana-labs-specialized-ai-models/
14. <a id="ref-14"></a>App Developer Magazine, "Grafana Open Weight Models for Observability" (2026-12-11) — https://appdevelopermagazine.com/grafana-open-weight-models-for-observability/
15. <a id="ref-15"></a>GitHub Advisory, "GHSA-6977-jcvm-w66h — @modelcontextprotocol/inspector" (2026-12-11) — https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h
16. <a id="ref-16"></a>Endor Labs, "zotero-mcp-server 0.18.1: a hijacked maintainer account turned a popular MCP server into a macOS and Windows dropper" (2026-12-11) — https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper
17. <a id="ref-17"></a>Threat Frontier, "MCP Server Flaws: CircleCI CVE-2026-95856 and More" (2026-12-11) — https://threatfrontier.com/articles/mcp-server-flaws-circleci-git-mobile-mcp-and-trojanised-zotero-package
18. <a id="ref-18"></a>Model Context Protocol, "servers v2.8.0" (2026-12-11) — https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0
19. <a id="ref-19"></a>Google Cloud, "Release notes" (2026-12-13 항목 확인) — https://docs.cloud.google.com/release-notes
20. <a id="ref-20"></a>AWS, "What's New — Recent Announcements feed" (확인 2026-12-14) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
21. <a id="ref-21"></a>Microsoft, "Azure service updates" RSS (lastBuildDate 2026-12-09) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
22. <a id="ref-22"></a>GitHub Changelog (확인 2026-12-14, 최신 2026-12-12) — https://github.blog/changelog/
23. <a id="ref-23"></a>Anthropic, "News" (확인 2026-12-14) — https://www.anthropic.com/news
24. <a id="ref-24"></a>Anthropic, "Claude changelog" (확인 2026-12-14, 최신 2026-12-11) — https://claude.com/changelog
25. <a id="ref-25"></a>OpenAI, "News" (확인 2026-12-14) — https://openai.com/news/
26. <a id="ref-26"></a>OpenAI, "How much water and electricity does AI use?" (2026-12-09) — https://openai.com/index/how-much-water-and-electricity-does-ai-use/
27. <a id="ref-27"></a>Office of the Governor of California, "Governor Newsom issues executive order advancing an emergency shutoff, caps on RSI, and stronger encryption to inform pending legislation" (2026-12-11) — https://www.gov.ca.gov/2026/12/11/governor-newsom-issues-executive-order-advancing-an-emergency-shutoff-caps-on-rsi-and-stronger-encryption-to-inform-pending-legislation/
28. <a id="ref-28"></a>PPC Land, "UK asks AI labs to report every two weeks on AI that builds AI" (2026-12-13, UK AISI 문서·GOV.UK 발표 인용) — https://ppc.land/uk-asks-ai-labs-to-report-every-two-weeks-on-ai-that-builds-ai/
29. <a id="ref-29"></a>Boston Global Forum, "The Brake Is Part of the Engine: Who Holds the Emergency Stop for AI?" (2026-12-13, EU PLD 12-09 적용 포함) — https://bostonglobalforum.org/global-alliance-for-digital-governance/the-brake-is-part-of-the-engine-who-holds-the-emergency-stop-for-ai/
30. <a id="ref-30"></a>Semafor (Prashant Rao), "Calls to regulate AI build globally" (2026-12-13) — https://www.semafor.com/article/12/13/2026/calls-to-regulate-ai-build-globally
31. <a id="ref-31"></a>The AI News, "EU AI Office to Standardize Reports on Harmful Manipulation Assessments" (2026-12-13) — https://www.the-ai.news/en/eu-ai-office-harmful-manipulation-assessments/
32. <a id="ref-32"></a>2eu.brussels (S&D 그룹), "Jutta Paulus plans objection to EU data centre label over lack of consumption transparency" (2026-12-11) — https://2eu.brussels/index.php/en/socialists-and-democrats
33. <a id="ref-33"></a>Business Voice, "Το νέο ρυθμιστικό πλαίσιο για τα Data Centers στην Ελλάδα και την Ευρώπη" (2026-12-12, TÜV NORD Hellas 인용: 최소 성능기준 협의 2026-12-14 마감) — https://businessvoice.gr/digital/1005171/to-neo-rythmistiko-plaisio-gia-ta-data-centers-stin-ellada-kai-tin-evropi/
34. <a id="ref-34"></a>LY Corporation Tech Blog, "동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다" (2026-12-11) — https://techblog.lycorp.co.jp/ko/line-ai-evangelists
35. <a id="ref-35"></a>LY Corporation Tech Blog (zh-hant), "把需求說清楚，讓團隊一起開工：2026 LINE Taiwan Internal Hackathon & AIDD Workshop" (2026-12-10) — https://techblog.lycorp.co.jp/zh-hant/line-taiwan-internal-hackathon-2026
36. <a id="ref-36"></a>NAVER D2, "Kubernetes에서 HBase WAL 저장소 고르기" (2026-12-09) — https://d2.naver.com/helloworld/0483461
37. <a id="ref-37"></a>우아한형제들 기술블로그, "멈추지 않는 도시를 만드는 기술, WOOWACON 2026" (2026-12-08) — https://techblog.woowahan.com/29098/
38. <a id="ref-38"></a>토스 테크, "AI 시대, 디자이너의 역량을 평가하는 과제 만들기" (2026-12-10) — https://toss.tech/article/challenge2026
39. <a id="ref-39"></a>카카오 기술블로그, "자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기" (2026-12-10 15:00 GMT) — https://tech.kakao.com/posts/853
40. <a id="ref-40"></a>위시켓, "Claude Code 기반 AI 하네스 플러그인 고도화 및 아키텍처 리뷰" (2026-12-11 등록) — https://project.wishket.com/project/160113/
41. <a id="ref-41"></a>위시켓, "Java/Spring 기반 eHR(인사·조직/근태/복리후생) 운영(SM)" (2026-12-10 등록) — https://project.wishket.com/project/160090/
42. <a id="ref-42"></a>위시켓, "Airflow/DBT 기반 홈쇼핑 DW 운영(SM)" (2026-12-11 등록) — https://project.wishket.com/project/160110/
43. <a id="ref-43"></a>위시켓, "SAP ERP PP/DS 모듈 운영(SM)" (2026-12-11 등록) — https://project.wishket.com/project/160104/
44. <a id="ref-44"></a>위시켓, "Java 주니어 백엔드 개발자 신규 구인" (2026-12-01 등록, 마감 2026-12-15) — https://project.wishket.com/project/159955/
45. <a id="ref-45"></a>위시켓, 프로젝트 찾기 목록(개발 카테고리, 최신 등록순) (확인 2026-12-14) — https://project.wishket.com/project/?job_category=72&ordering=-created_at
46. <a id="ref-46"></a>kernel.org, "releases.json" (확인 2026-12-14) — https://www.kernel.org/
47. <a id="ref-47"></a>Python.org, "Download Python" (확인 2026-12-14) — https://www.python.org/downloads/
48. <a id="ref-48"></a>Go, "All releases"(JSON) (확인 2026-12-14) — https://go.dev/dl/
49. <a id="ref-49"></a>Node.js, "dist/index.json" (확인 2026-12-14) — https://nodejs.org/dist/index.json
50. <a id="ref-50"></a>Spring, "Blog" (확인 2026-12-14) — https://spring.io/blog
51. <a id="ref-51"></a>Rust, "channel-rust-stable.toml" (확인 2026-12-14) — https://static.rust-lang.org/dist/channel-rust-stable.toml
52. <a id="ref-52"></a>Anthropic, "claude-code v2.1.346" (2026-12-11 19:54 UTC) — https://github.com/anthropics/claude-code/releases/tag/v2.1.346
53. <a id="ref-53"></a>OpenTelemetry, "opentelemetry-collector-releases v0.167.0" (2026-12-11) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.167.0
54. <a id="ref-54"></a>Prometheus, "v3.17.0" (2026-12-11) — https://github.com/prometheus/prometheus/releases/tag/v3.17.0
55. <a id="ref-55"></a>MLflow, "v3.12.1" (2026-12-11) — https://github.com/mlflow/mlflow/releases/tag/v3.12.1
56. <a id="ref-56"></a>LangChain, "langgraph 1.3.3" (2026-12-12) — https://github.com/langchain-ai/langgraph/releases/tag/1.3.3
