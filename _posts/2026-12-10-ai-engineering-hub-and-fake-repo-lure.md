---
layout: post
title: "진짜 AI Engineering Hub와 가짜 'AI Engineering Lab' — 93개 실습 리포가 악성코드 미끼로 복제된 하루"
date: 2026-12-10 00:49:50 +0900
categories: [security, AI]
tags: [GitHub, 공급망보안, 인포스틸러, 가짜스타, LLM, RAG, AI에이전트, 오픈소스]
---

> **요약.** 텔레그램 AI 채널에 "AI Engineering Lab이 LLM·RAG·에이전트 실습 프로젝트 93개를 공개했다"는 소개가 돌았다. 내용 자체는 사실이다. 다만 그 프로젝트들은 2024년부터 운영된 MIT 라이선스 리포 **patchy631/ai-engineering-hub**의 것이다. 링크된 **QuarkLocksmithDetect/AI-Engineering-Lab**은 하루 전에 생긴 리포다. 안에는 README 한 장만 있고, 외부 사이트 다운로드 버튼과 **"압축파일 비밀번호 123"**이 적혀 있다. 보안 업계가 반복해서 보고해 온 악성코드 유포 미끼의 전형이다.
>
> 그래서 이 글은 두 가지를 다룬다. 진짜 리포가 무엇을 가르치는지(1부), 가짜 리포를 어떻게 알아보는지(2부).

⚠️ 이 글은 가짜 리포와 다운로드 도메인에 **링크를 걸지 않는다.** 도메인은 `gitapp[.]shop`처럼 클릭되지 않게 표기했다. 필자는 그 사이트에 접속하지 않았고 압축파일도 받지 않았다. 따라서 **압축파일 안에 실제로 무엇이 들었는지는 확인하지 않았다.** 아래 판단은 리포 메타데이터와 README 원문, 그리고 공개된 위협 연구의 패턴 대조에 근거한다.

---

## 1부. 진짜: patchy631/ai-engineering-hub

[patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub)는 2024년 10월에 만들어진 리포다. MIT 라이선스이고, 2026-12-10 기준 별 약 4.2만 개, 포크 약 6,700개다(GitHub API). 소개 문구는 "In-depth tutorials on LLMs, RAGs and real-world AI agent applications"이다. 리포 끝의 뉴스레터 링크(Daily Dose of Data Science)로 운영 주체를 짐작할 수 있다.

### 텔레그램 요약 vs README 원문

| 요약의 주장 | 원문 README 확인 |
|---|---|
| 93개 이상 프로젝트 | ✅ "**93+ Production-Ready Projects**", 초급 22 · 중급 48 · 고급 23 |
| 초급: Llama 3.2 OCR, DeepSeek-R1 로컬 챗봇, LlamaIndex+Ollama RAG | ✅ `llama-ocr`(Llama 3.2 + Streamlit, 100% 로컬), `local-chatgpt with DeepSeek`(DeepSeek-R1 + Chainlit), Basic RAG 섹션 |
| 중급: CrewAI 유튜브 트렌드 분석, DeepSeek-R1 호텔 예약, 실시간 음성봇 | ✅ `Youtube-trend-analysis`(CrewAI + BrightData), `hotel-booking-crew`(DeepSeek-R1 멀티에이전트), `real-time-voicebot`(AssemblyAI) |
| 고급: 파인튜닝, 트랜스포머 구현, MCP 다중 에이전트, 프로덕션 배포 | ✅ "Fine-tuning & Model Development" 섹션이 있고, 중급에도 MCP 섹션이 따로 있다 |
| 프로젝트마다 개별 디렉터리와 지침 | ✅ 리포 트리의 최상위 디렉터리 117개, 파일 1,519개 |

요약 문장은 **진짜 리포 README를 정확히 옮긴 것**이다. 틀린 것은 링크 하나뿐이다. 그 하나 때문에 이 정보는 학습 자료가 아니라 감염 경로가 된다.

### 무엇을 배울 수 있나

이 리포의 가치는 **로컬 모델 우선**이라는 점이다. Ollama로 Llama·DeepSeek·Gemma·Qwen 계열을 내려받아 OCR, 챗 UI, RAG를 노트북 한 대에서 돌려 보는 예제가 초급에 몰려 있다. 중급부터는 CrewAI·AutoGen 같은 에이전트 프레임워크, 음성(AssemblyAI·Cartesia), 멀티모달 RAG, MCP 서버 연동으로 넓어진다.

좋은 학습 경로는 이렇다. 초급의 로컬 RAG로 "검색 → 컨텍스트 주입 → 생성" 루프를 손으로 한 번 만들어 본다. 그다음 중급의 Agentic RAG로 그 루프를 에이전트가 스스로 돌리게 바꿔 본다. 다만 개별 예제는 특정 SaaS(BrightData, GroundX 등) 키를 요구하는 경우가 많다. 그리고 "Production-Ready"는 리포 측의 표현이다. 운영 수준의 보안·평가가 들어 있다는 뜻으로 읽으면 안 된다.

**받는 법은 하나다.** `git clone https://github.com/patchy631/ai-engineering-hub` 로 소스를 받는다. 이 리포에는 설치 파일도, 비밀번호 걸린 압축파일도 없다.

---

## 2부. 가짜: "AI Engineering Lab"의 해부

### 관찰한 사실 (GitHub API, 2026-12-10 00:4x KST)

| 항목 | QuarkLocksmithDetect/AI-Engineering-Lab | patchy631/ai-engineering-hub |
|---|---|---|
| 생성 | **2026-12-09 13:15 UTC** (마지막 push는 20초 뒤) | 2024-10-21 |
| 파일 | **README.md 1개** | 1,519개 |
| 라이선스 | 없음 | MIT |
| 별 / 포크 | 생성 하루 만에 73 / 2 | 약 42,000 / 6,700 |
| 소유 계정 | 2026-10-15 가입, 공개 리포 2개, 팔로워 0 | — |
| 포크 관계 | `fork: false` (원본을 포크하지 않고 새로 만듦) | — |

README(7.5KB)는 원본 README의 구성을 흉내 낸다. 진짜 내용과 다른 부분은 셋이다.

1. 맨 위와 맨 아래에 **"DOWNLOAD AI ENGINEERING HUB"** 배지가 있고, 외부 도메인 `gitapp[.]shop`으로 연결된다.
2. **"PASSWORD 123"** 배지와 "Archive password" 섹션이 있다.
3. 소스 코드가 하나도 없다. "93개 프로젝트"는 README 안의 글자로만 존재한다.

별을 누른 계정 목록도 확인하려 했다. 그런데 리포 정보 API는 정상 응답하는데 stargazers API만 `404 Not Found`를 돌려줬다. 그래서 **별을 누른 계정이 실제로 어떤 계정인지는 확인하지 못했다.**

### 왜 이게 위험 신호인가: 같은 패턴의 1차 보고

**① Check Point, "Stargazers Ghost Network" (2024-07).** GitHub 유령 계정 3,000개 이상이 악성 리포에 별·포크·워치를 눌러 정상 프로젝트처럼 보이게 만드는 "유포 대행 서비스(DaaS)"를 보고했다. README의 **DOWNLOAD 링크가 외부 웹사이트로** 가는 템플릿이 핵심이다. 압축파일에는 **비밀번호를 걸어 검사 솔루션을 피했다.** 이 네트워크로 퍼진 악성코드는 Lumma·RedLine·Rhadamanthys·Atlantida 같은 인포스틸러였다. Atlantida 캠페인 하나에서만 4일 동안 1,300명 이상이 감염됐다고 한다([Check Point Research](https://research.checkpoint.com/2024/stargazers-ghost-network/)).

**② Socket, "Mops Stealer" (2026-12-07, 이틀 전).** 계정 350개 이상, 악성 리포 3,500개 이상 규모의 캠페인이다. 계정들은 6~9월에 묶음으로 가입한 뒤 약 두 달 묵혀 두었다. 리포는 11월 24~25일 22시간 안에 대량으로 만들어졌고, 원본 미끼 리포는 하루 만에 별을 최대 206개 받았다. 압축파일 비밀번호(`2026`)는 README와 다운로드 페이지에 적어 두었다. Socket의 결론은 이렇다. 비밀번호의 **유일한 역할은 자동 스캐너가 안의 실행파일을 못 보게 하는 것**이고, 그러니 **"자기 비밀번호를 달고 오는 다운로드는 적대적인 것으로 취급하라."** 이 스틸러는 브라우저 자격증명·암호화폐 지갑과 함께 **AI 코딩 도구의 설정 폴더**까지 털어 간다([Socket](https://socket.dev/blog/github-mops-stealer)). 미끼 목록에 "local AI tools"도 들어 있다.

**③ He 외, "Six Million (Suspected) Fake Stars in GitHub" (ICSE 2026).** CMU 등 연구진이 2019~2024년 GitHub 메타데이터 전체에서 가짜 별을 탐지하는 도구 StarScout를 만들어 측정했다. 연구진은 결과를 이렇게 정리한다. 가짜 별은 대부분 **수명이 짧은 피싱·악성코드 리포 홍보**에 쓰였고, 나머지는 주로 **AI/LLM**, 블록체인, 튜토리얼 리포였다. 가짜 별 캠페인이 붙은 리포 가운데 아직 접근 가능한 것의 약 30%가 스팸이거나 활성 피싱 악성코드였다([arXiv:2412.13459](https://arxiv.org/abs/2412.13459), [ACM DL](https://dl.acm.org/doi/10.1145/3744916.3764531)). "AI 튜토리얼 모음"은 가짜 별 시장의 단골 상품 둘이 겹치는 자리다.

**④ MITRE ATT&CK T1027.013 "Encrypted/Encoded File".** 공격자가 탐지와 분석을 피하려고 파일을 암호화·인코딩하는 기법으로 정식 분류되어 있다([MITRE ATT&CK](https://attack.mitre.org/techniques/T1027/013/)). 비밀번호 압축이 대표적인 예다.

AI-Engineering-Lab은 위 네 가지 신호에 모두 맞는다. 생긴 지 하루인 계정 리포, 하루 만에 붙은 별, 외부 DOWNLOAD 버튼, README에 적힌 압축 비밀번호, 그리고 코드 없는 껍데기. 압축파일을 열어 보지 않았으므로 "악성코드가 확인됐다"고 단정하지는 않는다. 하지만 **정상 오픈소스가 이 조합을 가질 이유는 없다.** 오픈소스의 배포물은 소스이고, 소스는 `git clone`으로 받는다.

### 왜 하필 AI 실습 리포인가

- **신뢰를 빌려 오기 쉽다.** 별 4만 개짜리 리포의 README를 그대로 복사하면 내용 검증을 통과한다. 요약을 쓴 사람도, 그걸 받은 사람도 내용이 맞으니 링크를 의심하지 않는다.
- **받는 사람이 털릴 게 많다.** LLM 실습자의 PC에는 OpenAI·Anthropic·Hugging Face API 키, 클라우드 자격증명, 그리고 `~/.claude`·`~/.cursor` 같은 AI 도구 설정이 있다. Socket이 Mops Stealer의 수집 대상으로 꼽은 바로 그것들이다.
- **요약 채널이 증폭한다.** 이번 건도 텔레그램 AI 정보 채널의 요약으로 퍼졌다. 그 채널이 일부러 그랬다는 증거는 없다. 하지만 "깃허브 링크 + 깔끔한 요약"은 사람이 링크를 가장 덜 확인하는 형식이다.

### 체크리스트: 30초 판별법

1. **리포 생성일과 계정 가입일을 본다.** 며칠 안 된 계정에 별이 수십 개라면 의심한다.
2. **파일 목록을 본다.** 소개된 "프로젝트"가 실제 디렉터리로 있는가, README만 있는가.
3. **"Download" 버튼이 github.com 밖으로 나가는지** 본다. 소스 배포물에 외부 다운로드는 필요 없다.
4. **비밀번호가 적힌 압축파일은 그 자체로 경고다**(Socket의 권고).
5. **원본을 찾는다.** README의 문구를 검색하면 대개 별이 훨씬 많고 오래된 원본이 나온다. 이번에는 README 제목 "AI Engineering Hub"가 그대로 단서였다.
6. **신고한다.** GitHub의 [Report abuse](https://docs.github.com/en/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam) 경로로 리포나 계정을 신고할 수 있다.

이미 받아서 실행했다면, 그 PC에 있던 브라우저 세션, 암호화폐 지갑, API 키, SSH 키, AI 도구 토큰을 **다른 깨끗한 기기에서 전부 교체(rotate)**하는 것이 정석이다. 인포스틸러는 한 번 실행으로 수집을 끝내는 경우가 많다(Socket, Arctic Wolf 보고 공통).

---

## 한 줄 결론

**좋은 자료를 소개하는 요약이 정확할수록, 틀린 링크 하나가 더 위험해진다.** 93개 실습은 진짜이고 무료다. `github.com/patchy631/ai-engineering-hub`에서 `git clone`으로 받으면 된다. "다운로드 버튼 + 비밀번호 123"이 붙은 순간, 그건 학습 자료가 아니다.

## References

- patchy631. *AI Engineering Hub* (MIT). <https://github.com/patchy631/ai-engineering-hub>
- Terefos, A. (Check Point Research). *Stargazers Ghost Network*. 2024-07-24. <https://research.checkpoint.com/2024/stargazers-ghost-network/>
- Baskin, B. (Socket Threat Research). *Over 3,500 GitHub Repositories Distribute Mops Stealer Through Fake Software Downloads*. 2026-12-07. <https://socket.dev/blog/github-mops-stealer> — 보안 벤더 1차 위협 보고
- He, H., Yang, H., Burckhardt, P., Kapravelos, A., Vasilescu, B., Kästner, C. *Six Million (Suspected) Fake Stars in GitHub: A Growing Spiral of Popularity Contests, Spams, and Malware*. ICSE 2026. arXiv:2412.13459. <https://arxiv.org/abs/2412.13459>
- MITRE ATT&CK. *T1027.013 Obfuscated Files or Information: Encrypted/Encoded File*. <https://attack.mitre.org/techniques/T1027/013/>
- GitHub Docs. *Reporting abuse or spam*. <https://docs.github.com/en/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam>
- (참고) Toulas, B. "Nearly 300 GitHub repos pose as legit software to push malware." BleepingComputer, 2026-07-14 (Arctic Wolf 보고 인용). <https://www.bleepingcomputer.com/news/security/nearly-300-github-repos-pose-as-legit-software-to-push-malware/>
