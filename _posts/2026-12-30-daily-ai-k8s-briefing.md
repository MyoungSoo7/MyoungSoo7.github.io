---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-30"
date: 2026-12-30 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, Gemini-4, Alphabet, 8-K, Google, Wakefield, glibc, CVE-2026-136270, QEMU, CVE-2026-137688, vhost-net, ConfusedTCP, CVE-2026-157840, BunkerBuster, CVE-2026-157642, CISA, KEV, NVD, Pulumi, MCP, CVE-2026-82515, Anthropic, Umber-Finch, Citrix, Axis, HaloPSA, Lantern, mailcow, SOGo, Livewire, Laravel, Ling-3.3-flash, LLaDA3.0-Live, MiniCPM-o-5.5, Marlin-4B, MAGI-2, FastAPI, MCP-Registry, Phoenix, Langfuse, AWS, GCP, Apigee-hybrid, CNCF, China-AI-Law, MITNC, PJM, 카카오, 하츠, 위시켓]
---

2026-12-29 하루와 12-30 아침 사이에 나온 1차 출처를 정리했습니다. **오늘의 주제는 "크리스마스에 열린 네 개의 경계 — Gemini 4 모델 코드 유출, 26년 묵은 glibc, QEMU 호스트 탈출, 커널 TCP/IP"입니다.** Google은 12-24·25 이틀간 별도 클라우드 테스트 환경이 직원 자격증명 관련 취약점으로 뚫려 **Gemini 4 Hydrogen·Carbon 두 모델의 코드 사본**을 가져갔다고 12-29 공시했습니다(Alphabet은 SEC Form 8-K 제출, HN 1,441점). 같은 주 Wakefield는 **26년 된 glibc 포맷 스트링 CVE-2026-136270**(비밀번호 없이 root, Debian·Ubuntu·RHEL·Fedora·Amazon Linux·Arch 재현, 12-08 패치)의 상세를 12-29 공개했고, **QEMU vhost-net CVE-2026-137688**(CVSS 8.2, 게스트→호스트)은 독일 호스팅 netcup이 12-30 06:00 CET까지 가상서버 전체를 껐다 켜도록 강제했습니다. 커널에서는 **ConfusedTCP CVE-2026-157840**(원격 메모리 손상, 운영 조건 패닉·실험실 RCE, 7.4·7.3.11·6.18.71 수정)이 12-29 공개됐고, **BunkerBuster CVE-2026-157642**(IPv6 방화벽 우회)은 6.6.166·6.12.123·6.18.69·7.3.10·7.4에서 고쳐졌는데 6.12·6.6·6.1 LTS 일부는 아직 패치가 없습니다. AI 쪽에서는 Ant **Ling-3.3-flash**(MIT, 560B/25B, 1M), **LLaDA3.0-Live**(7.9B/1.3B 풀듀플렉스 음성, 오픈 웨이트), OpenBMB **MiniCPM-o 5.5**(35B-A3B 옴니), **Marlin-4B**(2.6GB, HN 413점), **MAGI-2**(482B/27B 오디오비디오)가 사흘 사이에 나왔습니다. 보안에서는 **Pulumi MCP Server CVE-2026-82515(9.8)**가 "무인증 전 인터페이스 MCP + provider 실행"으로 CRITICAL 목록에 들어왔고, Citrix Endpoint Management 클라우드 침해(Apache Axis 1.4 CVE-2026-90436 경유)·HaloPSA Halo2Shell 익스플로잇·Lantern 서명 키·mailcow SOGo·Laravel Livewire가 겹쳤습니다. CISA KEV는 **1,874건(+4)**, NVD 12-29는 **873건(≥9.0 50건)**. 정책은 중국 **인공지능법 초안 12-28 첫 심의(6장 81조)**, **MITNC 17,880개 저장소**, 그린은 **PJM 2029/30 용량 경매 16,313MW 부족·상한 $337.83**이 숫자로 남았습니다. 국내는 **카카오 '하츠' CBT 12-29 오후 시작**(카나나-오 기반, 1월 초 브라우저 에이전트 예고)입니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **AI 보안 — Google·Alphabet, Gemini 4 두 모델 코드 유출 공시(12-29).** 12-24·25 별도 클라우드 테스트 환경 침해, **직원 자격증명 관련 취약점** 이용, **Gemini 4 Hydrogen·Gemini 4 Carbon** 코드 사본 획득. 접근 차단, 모델 변조·내부자·고객/사용자/학습 데이터 접근 징후 없음, 미공개 차세대 모델 미접근, 제품·운영 정상, 수사기관 공조. **Alphabet SEC Form 8-K**(중대 사이버보안 사건, 재무 영향 미기재). 취약점 세부·유출량·가중치 포함 여부 미공시. HN 1,441점 [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4) [[5]](#ref-5).
- **보안 — glibc CVE-2026-136270, "26년 된 glibc가 비밀번호 없이 root를 준다"(CVSS 7.8, Wakefield 12-29 상세).** `OUTPUT_CHARSET`(1999년 도입, unsecvars 목록에 없음)·`LANGUAGE=de`로 setuid 프로그램(`su`·`chfn`·`sudo`·`passwd`·`umount`)의 gettext 에러를 UTF-7로 변환 → null 종료 소실(`+AA`) → getopt가 번역 문자열을 `fprintf` 포맷 스트링으로 사용 → `%n` 쓰기. **glibc 2.2~2.44**, Debian 11~13·Ubuntu 20.04~26.04·RHEL 8/9·Fedora 45·Amazon Linux 2023·Arch·openSUSE Leap 15.6에서 root(확률 1/2~1/1,500). musl(Alpine) 면역, 번역 없는 컨테이너 대개 면역이나 **공식 postgres/postgis 도커 이미지는 번역 포함 → DB 사용자→컨테이너 root**. 11-11 보고, **12-08 패치**(unsecvars에 `OUTPUT_CHARSET` 추가 + secure 모드 `__libc_secure_getenv`). GLIBC-SA-2026-0033 [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8).
- **보안 — QEMU vhost-net CVE-2026-137688(8.2): 게스트 admin → 호스트 코드 실행.** virtio-net 게스트가 이미 해제된 virtqueue 재무장 → 호스트 vhost 워커가 freed QEMU 힙에 used-ring 기록. Wakefield Özgün Kültekin, **Proxmox VE 9.2 22/22 호스트 root**(seccomp 없음), Debian 13·Ubuntu 26.04도 성공. Proxmox `pve-qemu-kvm` 11.1.3-5·11.1.3-7(test), QEMU 업스트림 11.1.5·10.0.17(12-28); Debian·Red Hat 수정 패키지 없음(Red Hat workaround `<backend type='qemu'/>`). **netcup은 12-30 06:00 CET까지 VM 완전 종료·재시작 강제 — OS 내부 reboot 무효** [[9]](#ref-9) [[10]](#ref-10).
- **보안 — Linux 커널 2건: ConfusedTCP CVE-2026-157840 공개(12-29) · BunkerBuster CVE-2026-157642.** ConfusedTCP는 IPv4 ICMP 에러가 IPv6 소켓을 찾는 결함 → out-of-bounds 값을 per-CPU 통계 포인터로 사용, IPv4·IPv6 병행 서버 원격 취약(3.6~7.4). SYN cookie 2^29 추측(40GB)·VM에서 48분에 패닉, 실험실 6.12.118·KASLR 끈 조건에서 80분에 `core_pattern` 덮어쓰기 RCE. **7.4(12-20)·7.3.11·6.18.71 수정, 6.12·6.6·6.1 패치 없음(12-29 기준)**. BunkerBuster는 IPv6 조각 재조립의 transport header 오기록으로 방화벽이 막은 포트(2222)에 도달 — **6.6.166·6.12.123·6.18.69·7.3.10·7.4** 수정, 5.10·5.15·6.1 미기재, 악용 보고 없음 [[11]](#ref-11) [[12]](#ref-12) [[13]](#ref-13) [[14]](#ref-14).
- **보안 — CISA KEV 1,874건(+4, 12-29, 마감 2027-01-01) · NVD 12-29 873건(≥9.0 50건).** 새 KEV는 **Nu.Validator CVE-2026-161211**·**pluginsGLPI GenericObject CVE-2026-52728**·**GLPI CVE-2020-15175**·**CAREL boss Supervisors CVE-2026-149358**. 12-30 마감 4건(Chromium·AEM·Grafana·Liferay). NVD CRITICAL에는 **Pulumi MCP 9.8**·TRENDnet 10.0·DrayTek VigorAP 2건 9.8·Meta proxygen 9.8·cohere-terrarium 9.8·jiuwenswarm 9.8·NocoBase AI 플러그인 9.8·Omada Controller 9.3 [[15]](#ref-15) [[16]](#ref-16).
- **MCP 보안 — Pulumi MCP Server CVE-2026-82515(9.8/4.0 9.3) · 같은 날 MCP 관련 CVE 다수.** `@pulumi/mcp-server` 0.1.6~<0.3.0 HTTP transport가 **전 인터페이스에 바인딩하고 자격증명 없이 MCP 세션 발급**, registry tool이 호출자 제공 provider를 `pulumi package get-schema`로 실행 → 서버 프로세스 권한 RCE(Pulumi 토큰·클라우드 자격증명 접근). **0.3.0 수정**(인자 주입 CVE-2026-82516 6.9도). 같은 날 NVD에 MCPHub Desktop(하드코딩 업데이터 키 7.7)·Gmail-MCP-Server(첨부 파일명 경로 탈출 8.8)·Coder SSRF 6.9·Magpie MCP 라우터 7.1·JiuwenBox 9.8 [[17]](#ref-17) [[18]](#ref-18) [[19]](#ref-19) [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22) [[23]](#ref-23) [[24]](#ref-24).
- **보안 — 'Umber Finch' 후속: <10% 계정·12-15~27·수집 데이터 삭제(12-29).** Anthropic 성명: Free·Pro·Max·Ultra 중 10% 미만, Team·Enterprise·정부 제외. 수집 항목은 기기 식별자·하드웨어·시스템/보안 설정·네트워크(VPN 여부)·지역·기기 설정·특정 도구. 제거 stable 20.3155.2·latest 20.9373.0+·staggered 19.39161.8+, iOS·Android 유사 코드 비활성화. "채팅·문서·입력 내용은 읽지 않았다" [[25]](#ref-25) [[26]](#ref-26) [[27]](#ref-27).
- **보안 — Citrix Endpoint Management 클라우드 침해(12-24 데이터 복사, 12-28 공지) · HaloPSA Halo2Shell · Lantern · mailcow · Livewire.** Citrix는 **Apache Axis 1.4 CVE-2026-90436**(9.8, 11-18 KEV) 경유, 모든 고객에 자격증명·인증서 회전 권고(XenMobile 온프레미스도 공격 → 10.15 RP15·10.16 RP10 Hotfix). HaloPSA는 공개 다음 날 자가 호스팅 익스플로잇(무인증 관리자 API 키·SYSTEM). Lantern은 노출된 옛 Android 서명 키를 직접 다운로드 APK에 그대로 사용. mailcow는 SOGo 무인증 파일 읽기 공격 → **2026-12b**만 수정. Laravel Livewire 4.3.2~<4.4.14 GHSA-cj62-77f8-5j8p → **4.4.14** [[28]](#ref-28) [[29]](#ref-29) [[30]](#ref-30) [[31]](#ref-31) [[32]](#ref-32) [[33]](#ref-33) [[34]](#ref-34).
- **AI 모델 — Ling-3.3-flash(MIT, 560B/25B, 1M) · LLaDA3.0-Live(7.9B 풀듀플렉스) · MiniCPM-o 5.5(35B-A3B) · Marlin-4B(2.6GB) · MAGI-2(482B).** Ling-3.3-flash는 AA Intelligence Index v5.1.1 41(30→41), HLE Diamond 18.5→37.1. LLaDA3.0-Live는 오픈소스 풀듀플렉스 speech-to-speech(중·영), 94.3/100(벤더). MiniCPM-o 5.5는 "네이티브 풀듀플렉스 옴니모달 에이전트" 주장. Marlin-4B는 Qwen3.5-4B 기반 2.6GB·6-exam 66.0%·M4 Max 114.9 tok/s(HN 413점). MAGI-2는 482B/27B 오디오-비디오 [[35]](#ref-35) [[36]](#ref-36) [[37]](#ref-37) [[38]](#ref-38) [[39]](#ref-39) [[40]](#ref-40) [[41]](#ref-41) [[42]](#ref-42).
- **에이전트 — FastAPI 0.170.0~0.170.4(2일간 5개 릴리스) · MCP Registry v1.8.49~v1.8.58(하루 10개) · Phoenix v23.5.0 · Langfuse v4.107.0.** FastAPI는 GET 라우트 자동 HEAD, 205 Content-Length, 스트리밍 반환 어노테이션, PEP 695 별칭 수정. Codex 최신은 0.181.0-alpha.34(12-28) 그대로 [[43]](#ref-43) [[44]](#ref-44) [[45]](#ref-45) [[46]](#ref-46).
- **CSP — AWS 12-29 3건(EC2 Allowed AMIs Organizations/OUs · RDS Blue/Green DB 암호화 변경 · Connect ACW 개별 해제) · GCP 12-28 Apigee hybrid 1.16.18 · Azure 신규 없음.** [[47]](#ref-47) [[48]](#ref-48) [[49]](#ref-49) [[50]](#ref-50) [[51]](#ref-51) [[52]](#ref-52).
- **K8s — 공식 새 글 없음(12-23 그대로) · CNCF 12-29 "코딩 에이전트용 공유 MCP 메모리 on K8s".** Streamable HTTP 무상태 레플리카, 마이그레이션·워커 lease, 설정 드리프트 지문, 레플리카 수로 나눈 레이트리밋 [[53]](#ref-53) [[54]](#ref-54) [[55]](#ref-55) [[56]](#ref-56).
- **정책 — 중국 인공지능법 초안 12-28 전인대 상무위 첫 심의(6장 81조) · MITNC 17,880개 저장소.** 초안은 국가 AI 조정 기전·전 생애주기 리스크 방지 체계·등급/분류 거버넌스·'중요 AI' 특별 규정·법적 책임을 규정. MITNC는 12-29 23:25 UTC 17,880개(전일 17,628), 소유자 4,510, 스타 247,020 [[57]](#ref-57) [[58]](#ref-58) [[59]](#ref-59) [[60]](#ref-60).
- **그린 — PJM 2029/2030 용량 경매 16,313MW 부족·상한 $337.83, NJ 부담 ~$18.6억(12-29).** 확보 142,399.1MW, 예비율 8.0%(목표 20.4%), 총 $16.2B, 데이터센터 수요 27,604MW. NRDC "신규 발전소 몫은 1% 미만" [[61]](#ref-61) [[62]](#ref-62) [[63]](#ref-63) [[64]](#ref-64).
- **국내 — 카카오 '하츠' CBT 12-29 오후 시작(카나나-오 기반) · 국내 기술 블로그 9편(12-29).** 두 손가락 스와이프로 호출, 메시지·송금·선물·일정, 되돌리기 어려운 작업은 사전 확인. 1월 초 브라우저 조작 시범, 상반기 AI 전화 [[65]](#ref-65) [[66]](#ref-66) [[67]](#ref-67) [[68]](#ref-68).
- **프리랜서 — 위시켓 12-29 신규 3건(재택 월 800만 · Python/FastAPI 월 600만 · UX 튜터 월 700만), 160317 지원 0→7명.** 재택 주 20시간 160323은 34→64명 [[69]](#ref-69) [[70]](#ref-70) [[71]](#ref-71) [[72]](#ref-72) [[73]](#ref-73) [[74]](#ref-74).

---

## 1. AI & ML (Ling-3.3-flash · LLaDA3.0-Live · MiniCPM-o 5.5 · Marlin-4B · MAGI-2)

**Ant inclusionAI — Ling-3.3-flash (HF 12-24 생성·12-29 14:01 UTC 갱신, 보도 12-29 15:38 UTC, MIT)** [사실·벤더 주장] [[35]](#ref-35) [[36]](#ref-36)

| 항목 | 내용 |
| --- | --- |
| 무엇 | **native multimodal MoE** — 전체 **560B**, 토큰당 **25B 활성**. 텍스트·이미지·영상 입력, **1M 토큰** 컨텍스트 |
| 라이선스 | **MIT** (상업 이용 가능). Hugging Face·ModelScope 가중치, 호스팅 API는 예정(출시 시점은 자체 호스팅) |
| 점수(벤더) | **Artificial Analysis Intelligence Index v5.1.1 = 41** (Ling-3.2-flash 30 → +11). **Terminal-Bench-Science 0.1 19.1→39.0%**, **HLE Diamond 18.5→37.1**, **AutomationBench-AA 64.4→78.7**, **GDP.pdf 완전 충족 38.0%**(24.8%), **AA-Omniscience 환각 34.7→20.8%**·정확도 31.8→34.0% |
| 함께 | **Ling-Harness** — 긴 작업(반복 컨텍스트 압축·병렬 조사)을 견디는 오픈소스 터미널 코딩 에이전트 |

- [미확인: AA 지수·벤치마크의 독립 재현. AA 리더보드 행은 이번 확인에서 대조하지 않음]
- [추론] 같은 25B 활성 파라미터에서 지수를 11점 올렸다면, 작년까지 "중형 오픈 웨이트"의 상한을 정하던 값이 다시 올라간 것입니다. MIT 라이선스라 국내 사내 서버에 올려 평가하기가 가장 쉬운 후보 중 하나입니다.

**Ant inclusionAI — LLaDA3.0-Live (HF 12-28 14:18 UTC 생성·12-29 README 수정, arXiv:2612.44721, 코드 Apache-2.0)** [사실·벤더 주장] [[37]](#ref-37) [[38]](#ref-38) [[75]](#ref-75)

- **오픈소스 풀듀플렉스 speech-to-speech(중국어·영어)** — 말하는 동안 듣고, "mm-hmm"·짧은 멈춤에 말을 이어가고, 방해하면 멈춤. 백그라운드 에이전트가 검색 중일 때 "금요일로 바꿔"라고 말로 요청을 바꿀 수 있음. 구조: 스트리밍 인코더(16kHz 모노 400ms 청크 → 5 임베딩) + **Thinker(7.9B MoE, 1.3B 활성)** + **Talker**(80ms 프레임, 24kHz, 첫 오디오 프레임 ~10ms). Thinker는 autoregressive+block diffusion을 한 백본에서 공동 최적화(self-speculative, 평균 2.63 tokens/forward).
- **벤더 수치**: Artificial Analysis Intelligence Index **Conversational Dynamics 94.3/100**(일시정지 92·턴테이킹 97·방해 91·맞장구 97) — 오픈소스 최고, 전체 3위 주장(GPT-Live 97.3·Gemini 3.8 Live 96.1에 이어). **FDB v1.5** 중단 600ms·재개 990ms·턴테이킹 0.73s, **FDB v3 Pass@1 53.0%**(백엔드 3종 각각). 음성 제어는 피치·속도 완전, **방언 제어 58.40%로 가장 약함**. GPT-Realtime-2보다 스트리밍 합성 품질 우위 주장.
- **밖에서 본 것(OrcaRouter 12-29)**: HF 메타데이터에 **가중치 라이선스 필드가 없음**(코드만 Apache-2.0), AA 음성 리더보드에 행이 없어 **94.3은 벤더 점수**, 호스팅 API·가격표 없음, 1-GPU 데모만.
- [추론] 풀듀플렉스 음성의 열린 가중치가 나오면 "음성 비서"보다 **에이전트 작업 중 말로 지시를 갈아끼우는 위임**(Agent-Venus-35BA3B와 데모 연결, 12-28) 쪽이 먼저 쓰입니다. 다만 가중치 라이선스 표기가 비어 있는 것은 상업 도입 전에 해결할 질문입니다.

**OpenBMB — MiniCPM-o 5.5 (HF 12-28 07:14 UTC 생성·12-29 17:09 UTC 갱신)** [사실·벤더 주장] [[39]](#ref-39)

- **35B-A3B MoE**, "세계 최초 native full-duplex omni-modal agent model" 주장. **OmniAgent-Flow**: 시분할 다중화(TDM)로 연속 비디오·오디오 지각, 음성 생성, 가변 길이 추론, 도구 실행을 한 타임라인에 인터리브 — 도구가 실행되는 동안에도 장면을 보며 대화, 이용자 끼어들기(barge-in)에 실시간 적응.
- **벤더 수치**: 오픈소스 풀듀플렉스 옴니모달 SOTA(<100B 주장) — Omni-StreamingEval **76.6**, FDB v1.5 **86.4**, FDB v3 **60.0** (각각 Doubao-Seed-Realtime-1.0 61.5·GPT-Live-1 80.1·Gemini 4 Live 59.0 상회 주장). DuFlex(행동 프롬프트·툴 스키마로 턴테이킹 정책 제어), CPM-o Desktop(포그라운드 풀듀플렉스와 백그라운드 에이전트 분리). 모델 카드 front matter Apache-2.0. [미확인: 벤치 독립 재현]

**Simeron Technologies — Marlin-4B·Marlin-9B (GitHub·HN 413점, 12-29 15:45 UTC)** [사실·벤더 주장] [[40]](#ref-40) [[76]](#ref-76) [[41]](#ref-41)

- **Marlin: Recurrent KV Memory for Looped Language Models** — 추가 파라미터 없는 반복 KV 메모리(`marlin-kv`)로 루프 언어 모델을 학습. 파이토치 라이브러리·평가 스위트·오픈 웨이트 포함.
- **Marlin-4B**(Qwen3.5-4B 기반, **2.6GB Q4_K_M**, 256K 컨텍스트): 6개 시험 평균 **66.0%**, **Apple M4 Max 114.9 tok/s**, Apache-2.0. **Marlin-9B**(Qwen3.5-9B, 5.3GB): k=1에서 GPQA Diamond 62.1%(+12.6pp)·HumanEval 90.8%·GSM8K 93.2%. **Marlin-4B-Dory**(NVIDIA Dory 2.0-4B, zero-teacher K=2): MATH-500 21.4→70.0%, 6-exam 51.8→61.1%, OpenMDW-1.1.
- 평가는 전부 zero-shot greedy No-Think(temperature 0, max 2048, B=512 슬롯), 원시 JSON을 `eval_results/`에 커밋. [미확인: 독립 재현]
- [추론] "2.6GB에서 66%"는 4GB 미만 모델 중 최상이라는 자체 주장이지만, 같은 표에서 Gemma 4 12B는 78.0%(7.5GB)입니다. 컨텍스트 256K를 저가 노트북에서 감당하는 용도가 현실적 자리입니다.

**sand.ai — MAGI-2 (HF 12-29 03:48 UTC 갱신)** [사실·벤더 주장] [[42]](#ref-42)

- **482B 총 파라미터·토큰당 ~27B 활성** 오디오-비디오 생성 모델(40층, 2~37층 MoE 256 전문가 중 8 활성). 텍스트(T2V)·첫 프레임(I2V)·참조 이미지/영상/오디오(R2V)로 **영상과 소리를 한 번에** 생성. 540p/720p·25/12.5fps·44.1kHz 스테레오, 16 디노이즈 스텝·CFG 없음, bf16 약 **965GB**. 라이선스 `magi-model-community-license`. 텍스트 인코더 Qwen3.5-27B·비디오 VAE Wan2.2·오디오 VAE EAR_VAE·디코더 TurboVAED.

**HF 트렌딩(12-30 08:xx KST 확인)** [사실] [[77]](#ref-77): zai-org/GLM-5.4 · FermionResearch/Neutrino-2 · meta-models/Muse-Glimmer-1.5-30B · Qwen/Qwen4-35B-A3B · mistralai/NemoChonk-Nano-95B-A7B-Preview · neuphonic/neutts-mini-1 · deepseek-ai/DeepSeek-V4.1-Flash-1214 · tencent/Hy4.1-flash · inclusionAI/Ling-3.3-flash · sand-ai/MAGI-2. 순위는 품질 보증이 아니며 새로 만든 소형 모델이 다수 섞입니다.

## 2. 에이전트 프레임워크 (FastAPI 0.170.0~.4 · Codex alpha.34 그대로 · LangGraph checkpoint-postgres 3.3.1 · Upstar 주간)

**Claude Code · Agent SDK** [사실·부재] [[78]](#ref-78)

- 최신은 **v2.1.358**(12-24 03:55 UTC) 그대로, 12-29 신규 없음.

**OpenAI Codex — 0.181.0-alpha.34 (12-28 18:03 UTC) 그대로** [사실·부재] [[79]](#ref-79)

- 12-29 신규 릴리스 없음. 0.181.0 정식은 아직 없고 최신 정식은 **0.180.0**(12-23). [미확인: 다음 알파/정식 시점]

**FastAPI — 0.170.0(12-28 17:03) → 0.170.1(18:22) → 0.170.2(12-29 10:56) → 0.170.3(15:48) → 0.170.4(23:06 UTC)** [사실] [[43]](#ref-43)

| 버전 | 변경 |
| --- | --- |
| 0.170.0 | GET 라우트 **자동 HEAD 지원**(PR #17052), PyPI 릴리스 **attestation 생성**(#17051) |
| 0.170.1 | 205 Reset Content 응답의 Content-Length 수정(#17054) |
| 0.170.2 | 스트리밍 엔드포인트의 bare `collections.abc` 반환 어노테이션 수정(#17058) |
| 0.170.3 | 스트리밍 엔드포인트의 `Annotated` 반환 타입 수정(#17065) |
| 0.170.4 | `Annotated`로 감싼 PEP 695 의존성 별칭 수정(#17068) |

- 모든 릴리스 본문에 **"공식 skill: `uvx library-skills`로 설치해 코딩 에이전트가 설치 버전 기능을 쓰게 한다"** 안내가 붙음. [미확인: 해당 skill 저장소 세부]
- [추론] MCP 내장(0.169.0) 다음 날부터 이틀간 5개 패치가 나온 것은 신기능의 타입 어노테이션 경계를 빠르게 닫는 중이라는 뜻입니다. HEAD 자동 지원은 로드밸런서 헬스체크·프록시와의 호환에서 실제로 유용합니다.

**Pydantic AI · LangGraph · 그 밖** [사실·부재] [[80]](#ref-80) [[81]](#ref-81) [[82]](#ref-82) [[83]](#ref-83) [[84]](#ref-84) [[85]](#ref-85)

- **Pydantic AI**: 12-29 20:45 UTC `CLAI2 bleeding` 태그는 "main에서 다시 빌드한 sdist, 릴리스 아님". 최신 릴리스는 **v2.85.0**(12-28) 그대로.
- **LangGraph**: `langgraph-checkpoint-postgres==3.3.1`(12-29 05:17 UTC) — DeltaChannel을 쓰는 스레드 prune, httpx2 2.12.0 등.
- **CrewAI 1.15.56**(12-27), **Agno v3.3.6**(12-23), **ADK Python v1.40.0·v2.17.1**(12-17~18), **OpenAI Agents SDK v0.30.0**(12-24) 그대로.
- **GitHub Changelog** [[86]](#ref-86): 최신 12-26 20:43 UTC "Secret scanning adds Anthropic and Baseten detectors" 그대로, 12-27~29 신규 없음.
- **GitHub 트렌드** [[87]](#ref-87) (Upstar, 12-29 22:49 UTC, 주간 12-23~29): **gflow4ai**(+2,062★, TypeScript, Claude·ChatGPT·Cursor·MCP 에이전트가 자기 Google Flow 계정으로 이미지·영상 생성), **t3os**(+1,829★, "OS for your agents", 초기 알파), **skyfall**(+3,008★, 로컬 macOS computer-use·Gemma·Apple Core AI), **piratecontextprotocol**(+1,789★, 24시간 +689★, 링크 하나로 LLM 연결), **paywall-expert**(+1,269★, Claude Code 가격·페이월 결정 스킬). 616개 저장소 +188,882★(전주 대비 6% 감소).

## 3. Kubernetes (공식 새 글 없음 · CNCF 12-29 공유 MCP 메모리 on K8s)

- **Kubernetes 공식** [사실·부재] [[53]](#ref-53) [[54]](#ref-54): 블로그 최신은 **12-23 "Kubernetes v1.38: Per-Pod PID Limits in Alpha"** 그대로. 최신 버전 **v1.38.0**(12-16). 12-29 신규 없음.
- **GKE 릴리스 노트** [[55]](#ref-55): 최신 **December 23, 2026** 그대로.
- **CNCF 12-29 12:00 UTC Member Post** [[88]](#ref-88) [[56]](#ref-56): **"Running shared MCP memory for coding agents on Kubernetes: Stateless replicas, lease coordination, and guardrails"** — Mohammad Lareb Zafar(ClickHouse).
  - **MCP 엣지는 무상태로**: Streamable HTTP(`POST /mcp`)의 각 호출이 JSON-RPC 1건 또는 배치(1~64)를 싣고 JSON 본문으로 응답. Deployment·Service·Ingress 뒤 동일 레플리카가 공유 루트 시크릿으로 bearer 검증 → sticky session·어피니티 쿠키 불필요. 롤아웃 `maxUnavailable: 0`·`maxSurge: 1`·readiness `/v1/health/ready`(5초·실패 2). PDB `maxUnavailable: 1`+`unhealthyPodEvictionPolicy: AlwaysAllow`. HPA(autoscaling/v2) `stabilizationWindowSeconds: 600`, 120초마다 최대 1개 축소.
  - **레이트리밋**: 레플리카별 정적 한도는 HPA 확장 시 총량이 곱절이 됨 → 각 레플리카가 10초마다 공유 인스턴스 테이블에 하트비트, 배포 전체 refill rate ÷ 라이브 레플리카 수. 버스트 용량은 레플리카당 그대로 유지(로드밸런서 불균등 분배 때문에 나누면 합법 요청 1/4를 거짓 거부). 초과 시 JSON-RPC 오류·HTTP 429 `RATE_LIMITED`·`retry_after_s`.
  - **싱글턴은 lease로**: 마이그레이션은 storage-backed migrate lease(첫 파드가 획득, 나머지는 대기), 백그라운드 정리·색인 스케줄은 `workers_supervisor` lease. startupProbe 예산 15분(10초×90)로 lease 대기+git mirror 클론. 설정 드리프트(embedding 제공자·모델·차원·루트 시크릿 HMAC 지문)를 하트비트로 비교 → 어긋나면 readiness 실패·`503 CONFIG_DRIFT`.
  - **무거운 색인은 분리**: 컴파일러 티어는 StatefulSet(`<release>-workers`, headless, `podManagementPolicy: Parallel`, `volumeClaimTemplates` 캐시 PVC, `persistentVolumeClaimRetentionPolicy` Delete, `topologySpreadConstraints` ScheduleAnyway, PDB). NetworkPolicy·시크릿·툴 경계 절도.
- [추론] "MCP 서버를 노트북 플러그인에서 플랫폼 서비스로" 옮기는 글의 핵심은 기능이 아니라 **동시 실행·레이트리밋·설정 드리프트**입니다. 어제 다룬 Pulumi MCP 무인증 사고와 정확히 반대편 설계 노트입니다.

## 4. 보안 (Gemini 4 코드 유출 · glibc CVE-2026-136270 · QEMU CVE-2026-137688 · ConfusedTCP·BunkerBuster · KEV 1,874 · NVD 50 CRITICAL · Umber Finch 후속 · Citrix·HaloPSA·Lantern·mailcow·Livewire)

**Google·Alphabet — Gemini 4 Hydrogen·Carbon 코드 유출 공시 (12-29)** [사실·회사 공시] [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4) [[5]](#ref-5)

- **무엇**: 12-24·25 이틀간 **별도 클라우드 테스트 환경**(standalone cloud testing environment, Gemini 모델 호스팅) 침해. 공격자는 **직원 자격증명과 관련된 취약점**을 이용해 "널리 제공되는 두 AI 모델 버전 **Gemini 4 Hydrogen·Gemini 4 Carbon**의 코드 사본"을 획득. Google 보안팀은 접근 차단.
- **영향**: 모델 변조·내부자 개입·고객/사용자/학습 데이터 무단 접근 징후 없음. 미공개 차세대 모델을 포함한 다른 모델 접근 징후 없음. 제품·운영 정상. 수사기관과 공격자 식별 협력. **Alphabet은 12-29 SEC Form 8-K(중대 사이버보안 사건 항목) 제출** — 재무 영향 미기재.
- **Google blog(Heather Adkins VP Security Engineering·Chris Betz CISO Google Cloud)**: "Google과 다른 AI 기업의 모델 코드에 접근·증류·유출을 시도하는 여러 캠페인을 봤다" — 자동 탐지, **anti-distillation sampling**, 신속한 계정 집행, SAIF 계층 통제로 대응. "빠른 적에 맞서는 집단 방어" 강조.
- **미공시**: 취약점의 정확한 성격, 유출된 코드 분량, **모델 가중치 포함 여부**, 공격자 신원. BleepingComputer는 2026년 하반기 AI 공격 프레임워크(ARTEX·Cairn) 흐름과 연결하되 Google은 AI 도구 사용 여부를 밝히지 않았다고 적음. HN 1,441점(12-29 14:16 UTC).
- [추론] "widely available 두 모델의 코드 사본"이라는 문구가 핵심입니다. 가중치가 아닌 코드라지만 학습·서빙 코드는 다음 세대의 청사진이고, 8-K를 낸 것 자체가 Google이 중대성(규모 또는 영향)을 인정했다는 뜻입니다. Mistral Vibe(12-28)·Anthropic Umber Finch와 같은 주에 겹친 것도 눈에 띕니다.

**glibc CVE-2026-136270 — "26년 된 glibc 버그가 비밀번호 없이 root를 준다" (Wakefield, 12-29 상세 공개)** [사실·연구팀 발표] [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8)

- **경로**: Linux는 `LANGUAGE`로 메시지 언어를, `OUTPUT_CHARSET`으로 출력 인코딩을 정합니다. `LANGUAGE=de OUTPUT_CHARSET=UTF-7 su -Z`로 실행하면 glibc gettext가 독일어 오류("Ungültige Option")를 UTF-7로 변환하는데, **glibc의 UTF-7 변환기는 null 바이트를 통과시키지 않고 Base64(`+AA`)로 씁니다** → gettext 메시지가 null로 끝나지 않음 → `getopt`가 번역 문자열을 그대로 `fprintf`의 **포맷 스트링**으로 전달 → `%n` 쓰기 원시 연산자. `OUTPUT_CHARSET` 값의 나머지 바이트가 메시지 뒤 메모리에 남아 포맷을 이룸.
- **왜 지금**: 1999년 `OUTPUT_CHARSET` 도입 때 setuid 검사 없음, 2000년 `unsecvars.h` 보호 목록에도 빠짐 → 2020년 두 커밋(2.32 charset 이름 파서가 힙에 임시 복사, 2.33 gettext가 그 파서 사용)으로 힙 배치가 맞물리며 악용 가능.
- **영향**: **glibc 2.2~2.44**, NVD CVSS **7.8**(12-08 공개). 연구팀 재현: Debian 11/12/13, Ubuntu 20.04·22.04·24.04·26.04, RHEL 8·9, Fedora 45, Amazon Linux 2023, Arch, openSUSE Leap 15.6 — `su`·`chfn`·`sudo`·`passwd`·`umount`으로 root. 성공 확률 **1/2 ~ 1/1,500**(실패 시 해당 프로그램이 크래시, 재시도; Ubuntu는 시도당 수십 ms, RHEL 9 실VM은 평균 약 30분). RHEL 계열은 util-linux 패키지 자체 번역으로도 가능. **musl(Alpine) 면역**. Ubuntu server·cloud 이미지와 번역을 제거한 대부분의 컨테이너는 면역 — 단 **공식 postgres·postgis Docker 이미지는 번역을 포함**해 DB 사용자 또는 `COPY … TO PROGRAM` 권한자가 컨테이너 안 root가 됨. Amazon Linux 2·CentOS 7은 기법상 면역(그래도 패치 제공).
- **패치**: 11-11 보고(모든 지원 브랜치 패치 동봉) → **12-08 배포**(glibc commit 360590d3, GLIBC-SA-2026-0033): `unsecvars.h`에 `OUTPUT_CHARSET` 추가 + gettext가 secure 모드에서 `__libc_secure_getenv`. 연구자 Yigit Colakoglu·Toon Kling·Özgün Kultekin·Taha Biyikli(Wakefield) — "우리 에이전트들이 비밀번호 프롬프트 전에 root를 얻었다", 익스플로잇 작성에 "몇 센트".
- [추론] 패치는 12-08에 나왔고 상세가 12-29에 공개됐습니다. `ldd --version`이 2.32~2.44이면 배포판 업데이트를 넣고, 컨테이너는 번역 패키지(locales·glibc-lang 수준) 포함 여부를 확인할 자리입니다. 세 개의 다른 경로(QEMU·커널 2건)까지 같은 주에 보면 **호스트·게스트·유저 공간의 경계가 모두 이번 주 이슈**입니다.

**QEMU vhost-net CVE-2026-137688 (8.2) — VM 탈출, VPS 강제 전원 재시작** [사실·제3자 보도] [[9]](#ref-9) [[10]](#ref-10)

- **무엇**: virtio-net을 vhost-net 데이터 경로로 쓰는 게스트가 QEMU가 이미 해제한 virtqueue를 재무장 → 호스트 커널 vhost 워커가 freed QEMU 힙에 used-ring 엔트리(게스트가 고른 버퍼 인덱스 포함)를 기록. Red Hat 예비 CVSS **8.2**, "QEMU 호스트 프로세스에서 코드 실행 악용 시연". 게스트 내 admin 권한 필요(임대 VM 고객은 이미 갖고 있음). 11-25 비공개 보고, 지난주 공개(NVD 12-22).
- **연구**: Wakefield **Özgün Kültekin** — Proxmox VE 9.2에서 **22/22 호스트 root**(QEMU가 seccomp 없이 root로 실행), Debian 13·Ubuntu 26.04 반복 성공. AlmaLinux 10.2 SELinux enforcing에서는 libvirt 계층 두 번째 결함이 추가로 필요(별도 보고). 익스플로잇 코드는 비공개·메인테이너 한정.
- **상태**: Proxmox `pve-qemu-kvm` **11.1.3-5**(공개 다음날)·**11.1.3-7**(test, OVMF+virtiofs 부팅 문제 수정); **Debian** 모든 릴리스 취약·수정 패키지 없음; **Ubuntu** "Needs evaluation"(Medium); **QEMU 업스트림 11.1.5·10.0.17**(12-28 월요일 태그); **Red Hat** 수정 패키지 없음, workaround로 virtio NIC를 `<backend type='qemu'/>`(vhost-net 밖 QEMU 유저스페이스 네트워킹)로 바꾸고 VM 완전 종료·재시작 — 호스트 CPU 소폭 상승·처리량 소폭 하락. RHEL 6·7·8.4는 QEMU 5.1.0 이전이라 면역.
- **netcup(독일 호스팅)**: 12-28 보안 공지, 고객에게 **12-30 06:00 CET까지 가상서버 완전 종료 후 재시작** 요구 — "OS 내부 reboot는 부족". 기한 후에는 공지 없이 자체 power cycle, 악용 징후 발견 시 조기 개입 가능. Server Control Panel에 "KVM Update" 표시. 공지에 공격·침해 언급 없음. 악용 보고 없음, KEV 미등재.
- [추론] 클라우드 계정만 보지 말고 **사내 Proxmox/KVM 호스트**가 있으면 패키지 업그레이드와 "VM 전원 껐다 켜기"가 한 쌍입니다. 커널은 패치됐는데 QEMU는 고객이 재시작하기 전까지 옛 코드입니다.

**Linux 커널 — ConfusedTCP CVE-2026-157840 (oss-security 12-29 14:01 EST)** [사실·연구자 공개] [[11]](#ref-11) [[12]](#ref-12)

- **무엇**: IP/TCP 스택에서 IPv4 ICMP 에러 처리 코드가 그 인용 패킷을 보낸 소켓을 IPv4 주소 필드로 찾다가 **IPv4를 보낸 적 없는 IPv6 소켓**을 찾음(type confusion) → out-of-bounds로 읽은 값을 **per-CPU 통계 카운터 증가용 포인터**로 사용 → 원격 비인증 메모리 손상. IPv4·IPv6을 모두 지원하는 서버가 취약.
- **공격 경로 3가지**(레이스 없음): ① v4mapped 주소 **해시 충돌** 브루트포스 2^32회(1.2TB), ② **SYN cookie** 추측 2^29회(40GB), ③ L2TP over UDP/IPv6(비기본, `::` 바인딩)면 추측 없이 결정적. 4 vCPU·nginx·Ubuntu 24.04 VM에서 SYN cookie 경로가 **48분에 커널 패닉**. 해시 충돌 경로는 반복 가능(재부팅 전까지). 실험실 RCE는 6.12.118+deb13-cloud-amd64·KASLR 비활성·같은 데이터센터에서 **80분** 만에 `core_pattern`을 파이프 명령으로 덮어씀(원격 충돌 탐지 오라클은 평균 16.1시간, n=6).
- **버전**: v2.6.12-rc2 이하(2005) 도입, 원격 메모리 손상은 **v3.6(2012-09-30)~v7.4**. **7.4(2026-12-20, commit 10d1066aa67c) 수정**, 안정판 **7.3.11·6.18.71**에도 수정. **6.12·6.6·6.1 패치는 2026-12-29 기준 없음**.
- **완화**: ICMPv4 destination-unreachable 중 `127.0.0.6→127.0.0.6` 인용 패킷 차단(`iptables -I INPUT ! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0>>22&0x3C@…0x7f000006" -j DROP`), L2TP over UDP/IPv6를 쓰면 `net.ipv4.ip_no_pmtu_disc=2`(IPv4 PMTU 끔). 둘 다 netns별·재부팅 시 소실, 컨테이너의 자체 IPv4 주소에도 적용 필요. 상세·PoC 설명은 agus.red/ConfusedTCP.
- [추론] 개인 연구자 1인이 공개한 원격 커널 패닉이라 연휴 중 우선순위가 낮아지기 쉽습니다. 6.12·6.6·6.1 LTS를 쓰는 배포판은 벤더 백포트 전까지 위 iptables 규칙이 실질 방어입니다.

**Linux 커널 — BunkerBuster CVE-2026-157642 (Ikotas Labs, THN 12-29)** [사실·제3자 보도] [[13]](#ref-13) [[14]](#ref-14)

- **무엇**: IPv6 큰 메시지가 조각으로 오면 conntrack이 재조립한 뒤 방화벽이 검사. 확장 헤더가 조각 데이터 앞에 오면 `nf_ct_frag6_reasm()`이 transport header를 조각 헤더로 잘못 기록 → **방화벽은 허용된 포트를 검사, 커널은 다른 포트(예: TCP 2222)로 전달**. Ubuntu 24.04·Arch 재현, 데모에서 2222를 막은 규칙을 우회해 OpenSSH 배너 수신·일반 사용자 비밀번호 로그인까지. "서비스 자체 인증은 그대로 적용". 악용 보고 없음.
- **버전**: 2014년 3.13(및 3.10.23·3.12.4) 유입. 수정 **6.6.166·6.12.123·6.18.69·7.3.10·7.4**(Ikotas Ryosuke Iwahashi 패치 기반). 5.10·5.15·6.1 수정 릴리스 미기재(안전 의미 아님). **Ubuntu** Medium·24.04+ 표준 커널 작업 중·이전 LTS 취약 표시; **Debian 12·13** 보안 커널 취약 표시(6.12.122-1은 139281은 고침, 157642는 취약); **RHEL 8·9·10** 영향·업데이트 없음·Important 예비 **7.6**; **Amazon Linux** 패치 대기; KEV 미등재.
- 11-30 공개된 **CVE-2026-139281**(9.1)과 같은 재조립 코드·다른 결함 — 12월 커널 업데이트로 막히지 않음. 임시 조치는 Red Hat 지침(IPv6 비활성, 앱·컨테이너 네트워킹이 깨질 수 있음)뿐.
- [추론] 7.3.11은 BunkerBuster(7.3.10)와 ConfusedTCP(7.3.11)를 **둘 다** 포함합니다. 배포판 커널 배너만으로 구분이 안 되니 업스트림 7.3.11·7.4로 올리거나 두 CVE를 배포판 표에서 각각 확인하는 것이 안전합니다.

**CISA KEV — 1,874건(+4), 마감 2027-01-01** [사실] [[15]](#ref-15)

- 12-30 08:2x KST(12-29 17:48 UTC) 피드: `catalogVersion 2026.12.29`, `count` **1,874**, `dateReleased` 2026-12-29T17:48:43Z. **12-29 추가 4건(모두 마감 2027-01-01, forensicTriage Yes)**:

| CVE | 제품 | 내용 | 조치/근거 |
| --- | --- | --- | --- |
| **CVE-2026-161211** | Validator Nu.Validator | 체커 웹 서비스가 악성 스키마를 받아 코드 생성 제어 실패 → 서비스 사용자 권한 임의 명령 실행(CWE-73·94). 전일 NVD CRITICAL 9.8로 소개한 건 | 수정 **26.12.22**(GHSA-h42g-x9f9-rgvr) |
| **CVE-2026-52728** | pluginsGLPI GenericObject | object-type 이름 처리 코드 생성 제어 실패 → 인증 사용자가 생성 로케일 파일에 PHP 주입, 별도 인가 약점과 연쇄 시 무인증 RCE(CWE-78·94) | GHSA-6r3j-74pf-v7q5 |
| **CVE-2020-15175** | GLPI | `pluginimage.send.php`에 조작 파라미터 → files 디렉터리 `.htaccess` 제거 → 로그·세션 노출, 관리자 세션 탈취(CWE-552) | GHSA-rm52-jx9h-rwcp, 9.5.2 |
| **CVE-2026-149358** | CAREL boss Supervisors | 내장 특권 계정의 예측 가능한 자격증명(CWE-1391) → 웹 관리자 접근 시 관리자 권한 | CAREL 권고 |

- 마감: **12-30 4건** Chromium(CVE-2024-3157)·Adobe Experience Manager(CVE-2025-54249)·Grafana(CVE-2025-4123)·Liferay(CVE-2024-25608), **12-31 3건**, 2027-01-01 6건.

**NVD CRITICAL 50건(2026-12-29 UTC, 총 873건)** [사실] [[16]](#ref-16)

| CVE | 제품 | 내용 | CVSS |
| --- | --- | --- | --- |
| **CVE-2026-82515** | Pulumi MCP Server 0.1.6~<0.3.0 | HTTP transport 전 인터페이스 바인딩·무인증 세션 + registry tool이 호출자 provider를 `pulumi package get-schema`로 실행 → 서버 프로세스 권한 RCE, Pulumi 토큰·클라우드 자격증명 접근 | **9.8**(4.0 9.3) |
| **CVE-2026-161531** | TRENDnet TEW-673GRU 1.00B40 | httpd HNAP 핸들러 권한 누락, 공개 익스플로잇. 2012 EOL·패치 계획 없음 | **10.0** |
| **CVE-2026-89014·89015** | DrayTek VigorAP 805·905·962C(DrayOS5 <5.1.2) | `json_proc` pid 명령 주입·`webproc.cgi` op 552 빈 요청 인증 우회 | 9.8·9.8 |
| **CVE-2026-155693** | Meta proxygen < v2026.12.28.00 | HTTP/3 stream-codec UAF → 원격 피어가 프로세스 종료 | 9.8 |
| **CVE-2026-61522** | cohere-terrarium ≤1.0.1 | Pyodide 샌드박스 `ctypes` 미차단 → `ctypes.CDLL(None)`·`emscripten_run_script` → 호스트 Node.js에서 JS 실행. 저장소 아카이브(미유지보수) | 9.8(4.0 9.3) |
| **CVE-2026-162065** | jiuwenswarm ≤0.2.11 JiuwenBox | 샌드박스 서버 전 인터페이스 리슨·`JIUWENBOX_API_TOKEN` 미설정 시 토큰 검사 생략 → exec | 9.8 |
| **CVE-2026-162051** | NocoBase @nocobase/plugin-ai 2.1.0~<2.2.66 | `aiWorkflowTasks` 권한 누락 → 기본 member 역할 권한 상승 | 9.8 |
| **CVE-2026-161571** | Manage My Damn Life 0.10.5~<0.11.1 | `otpIsValid()`가 이메일 코드가 아닌 저장된 제출 시도로 검증 → 무인증 비번 재설정 | 9.8 |
| **CVE-2026-161356** | DRYTRIX TimeTracker 5.20.0~<5.23.0 | SAML 로그인 인증 우회(유효 사용자명 POST) | 9.8 |
| **CVE-2026-126502** | TP-Link Omada Controller | 클러스터 조정 서비스의 반사 호출 검증 부족 → 임의 코드 실행 | 9.3 |
| **CVE-2026-162279·162280** | Ruby debug gem <1.11.2 | 원격 디버거 연결 쿠키 미검증(DAP/CDP는 쿠키를 못 실음) | 9.2 |
| **CVE-2026-161295·161302** | Rocket RTE Web·WDM | 하드코딩 서비스 토큰(9.2)·LDAP 검색 필터 주입(9.1), 10.3.1.5 수정 | 9.2·9.1 |
| **CVE-2026-162164·162163** | Meteor | accounts-passwordless NoSQL 인젝션(9.3)·EJSON `$escape` 프로토타입 오염(9.3) | 9.3 |
| **CVE-2026-161908·161903** | XWiki Platform | XWikiUserNotificationsSheet 스크립트 주입·대시보드 템플릿 제목 평가(권한 있는 사용자 권한으로) | 9.3 |
| **CVE-2026-160619·160620** | PaperCut MF/NG | 전일 공개 CVE의 NVD 등재(Java 역직렬화 RCE·유니코드 정규화 권한 상승) | 9.2 |

- 그 밖: Netis WF2419E 9.9, Microweber 9.8, UVdesk 9.8, upload-server-1 9.8, Magic 9.8, MeetingHub 9.8, HentaiPark 9.3, Unmark 9.3, Joomla JoomVideos·Fabrik 다수 9.3, REDCap 9.2, OpenAM 9.1, dj-rest-auth 9.1, Twenty 9.1, Nebulynk 9.1, Needle 9.1, CoAI 9.1 등.
- [추론] 어제의 "백업·셀프호스팅 관리면"에 이어 오늘 CRITICAL에 **MCP 서버·AI 샌드박스**가 들어왔습니다(Pulumi MCP·cohere-terrarium·JiuwenBox·NocoBase AI 플러그인·Magpie·Gmail-MCP-Server·Coder). 반복되는 패턴은 "**무인증 + 전 인터페이스 바인딩**"입니다.

**Anthropic — 'Umber Finch' 후속: 계정 10% 미만·12-15~27 테스트·수집 데이터 삭제 (12-29)** [사실·회사 발표] [[25]](#ref-25) [[26]](#ref-26) [[27]](#ref-27)

- **성명**: Claude Desktop의 "intrusive module" 제거, **Android·iOS 앱의 유사 코드도 비활성화**(추가 수집 중단·기수집 데이터 삭제, 향후 릴리스에서 코드 제거). **무료·Pro·Max·Ultra 계정 중 10% 미만**, **12-15~27** 실행. Team·Enterprise, 서드파티 Claude, Claude for Government는 미실행.
- **수집 항목(회사 공개)**: 기기 식별자(Machine ID, 하드웨어 시리얼, 보안칩 공개키) / 하드웨어(CPU·메모리·GPU·디스크 모델) / 시스템·보안 설정(OS 버전, 디스크 암호화, 안티바이러스) / 네트워크 설정(연결 유형, VPN·프록시 사용 여부) / 지역(시간대·언어·국가) / 기기 설정(원격 접속·직장·학교 관리 여부) / 특정 도구(기기 위장 도구 포함). "채팅·문서·입력은 읽지 않았다".
- **제거 버전**: stable **20.3155.2**, latest **20.9373.0+**, staggered **19.39161.8+**. 배경: WildVariable01이 12-27 X에 공개(Windows 오프라인 테스트 153개 쿼리·136개 필드); Patrick Wardle은 macOS에 37개 항목(버전·CPU·RAM·로캘·시간대·가동 분 등)이 있다고 분석 — "전통적 스파이웨어로 보진 않지만 계정 농장 탐지 설명은 개연성 있다".
- **사과문**: "사기 방지는 중요하지만 이 테스트로 우리 앱에 코드를 넣어 무엇을 왜 수집하는지 혼란을 만들었다… 이 코드는 테스트에 필요한 것보다 넓었고, 수집하지 않은 데이터까지 접근할 수 있었다".
- [추론] 어제 "12-28 판올림에서 제거"에서 오늘은 **범위·항목·삭제**가 공개됐습니다. 남은 질문은 EU 데이터보호법 위반 여부와 감독기관 대응 [미확인].

**그 밖의 12-28~29 보안** [사실·보도] [[28]](#ref-28) [[29]](#ref-29) [[30]](#ref-30) [[31]](#ref-31) [[32]](#ref-32) [[33]](#ref-33) [[34]](#ref-34) [[89]](#ref-89) [[90]](#ref-90) [[91]](#ref-91) [[92]](#ref-92) [[93]](#ref-93) [[94]](#ref-94)

- **Citrix Endpoint Management(CEM) 클라우드 침해(12-28 공지)**: 12-24(목) 공격자가 침입해 고객 데이터 복사. 경로는 **Apache Axis 1.4 CVE-2026-90436**(CVSS 9.8; Apache는 EOL 1.x 수정 계획 없음, 11-18 CISA KEV 등재, 11-13 Confluence Data Center 익스플로잇 관측) — KEV 등재 36일·공개 48일 후 침해. 모든 고객에 **7가지 조치**: API 키·액세스 토큰(Apple VPP·DEP 포함), 인증서·APNs, AD·Entra ID 비밀번호(LDAP 바인드 계정 포함), 정책으로 배포한 Wi-Fi·VPN 비밀번호, 기타 서비스 구성 자격증명 회전. 암호화된 값도 노출로 간주. XenMobile Server 온프레미스 공격도 관측 → **10.15 Rolling Patch 15 Hotfix·10.16 Rolling Patch 10 Hotfix**(기본 RP 릴리스 노트엔 보안 수정 없음 — Hotfix 여부 확인). NetScaler WAF 시그니처 업데이트는 보조.
- **HaloPSA 'Halo2Shell'(CVE 없음)**: 공개 다음 날 자가 호스팅 미패치 인스턴스 익스플로잇 관측. 무인증으로 **관리자 API 키 생성·관리자 비밀번호 재설정** 후 `SeImpersonate`·`McpManagementService` COM objref로 **SYSTEM 셸**. Huntress: 12-28 기준 최소 1개 조직 영향, 공격 IP `103.77.192[.]145`·`69.8.133[.]250`·`213.218.161[.]200`; 호스팅 인스턴스는 패치·복구, 침해 징후 없음.
- **Lantern VPN**: 12월 침해로 노출된 **옛 Android 서명 키를 직접 다운로드 채널에 그대로 사용**(12-28 테스트 빌드 확인; 악용 증거 없음). Why: 설치된 앱이 기존 인증서로 서명된 업데이트만 받으므로 키를 바꾸면 기존 설치 사용자가 업데이트를 못 받음. Google Play 업로드는 새 키로 이전, Linux 저장소 키 교체(서버매니저 0.0.29→0.0.30, 지문 공개), Spark 모듈 키 0.1.6. 이메일·계정 ID·구독 상태 유출은 중국어 포럼 게시자 주장 [미확인].
- **mailcow SOGo**: SOGo 무인증 파일 읽기 결함 공격 관측 → SOGo 컨테이너 안 파일로 서버의 모든 메일함 접근 가능. **mailcow 2026-12b**(12-28)만 수정(12-16 2026-12·12-17 2026-12a 미포함). 버전 표시는 둘 다 SOGo 5.12.14라 구분 불가(`ghcr.io/mailcow/sogo:5.12.14-1→-2`, `dovecot:2.3.21.1-6→-7`). `DOVECOT_MASTER_PASS` 수동 설정 시 변경, 임시 `SKIP_SOGO=y`.
- **Laravel Livewire GHSA-cj62-77f8-5j8p**: `livewire/livewire >=4.3.2 <4.4.14`. `WithPagination` trait을 쓴 컴포넌트(공개 회원가입 뒤 포함)에 닿을 수 있으면, 무인증자가 서버가 서명한 데이터를 위조 → 컴포넌트 업데이트 시 임의 클래스 인스턴스화 → Laravel 내장 클래스로 **APP_KEY·설정 노출·DB 레코드 읽기·PHP 코드 실행**. **4.4.14** 수정, workaround 없음, 침해 의심 시 APP_KEY 회전. 제보 @lukmanazri·@vicevirus.
- **12-28 이월**: **Japan My Number Portal** 침해로 일부 온라인 서비스 중단; **Blackboard** 침해가 글로벌 LMS 장애의 원인; 산업 자동화 **Phoenix Contact** 사이버 공격; **React2Shell** 공격자가 **LiteLLM 마스터 키**를 탈취해 **$1M 예산 가상 키** 생성; **AdalFlow** PyPI 릴리스 9개 백도어(제거 후에도 살아남는 스틸러).
- **LWN Security updates Tuesday(12-29)**: Debian DSA-6737-1 pound·DSA-6736-1 xen(12-29), DSA-6734-1 condor·DSA-6735-1 mariadb(12-28), Fedora 28건.

## 5. CSP (AWS 12-29 3건 · GCP 12-28 Apigee hybrid 1.16.18 · Azure 신규 없음)

- **AWS — 12-29 What's New 3건** [사실·벤더 공지] [[47]](#ref-47) [[48]](#ref-48) [[49]](#ref-49) [[50]](#ref-50)
  - **Amazon EC2 — Allowed AMIs가 Organizations·OU 지원**(12-29, Posted on Dec 29, 2026): 계정의 **조직 경로(organization path)**를 새 AMI에 스탬프하고, Allowed AMIs에서 조직·OU 단위로 허용. 개별 계정 목록 대신 한 설정으로 AMI 거버넌스. 프라이빗 공유·조직 공유·퍼블릭 모두 경로 유지. **모든 리전, 추가 요금 없음**.
  - **Amazon RDS — Blue/Green 배포로 데이터베이스 암호화 변경**(12-29): green 환경을 blue와 **다른 KMS 키**로 암호화 → 암호화되지 않은 DB를 AWS 관리형/고객 관리형 키로, 또는 키 A→키 B로 전환. 기존엔 스냅샷·복원에 장기 다운타임; 이제 복제로 동기 유지 후 최소 다운타임 전환. **Aurora MySQL·PostgreSQL, RDS MySQL·PostgreSQL·MariaDB**, 전 리전.
  - **Amazon Connect Customer — 개별 상담원의 After Contact Work(ACW) 해제**(12-29): 관리자가 채널별로 ACW를 끄거나, 상담원이 필요할 때 타임아웃 설정으로 수동 요청. 상업 리전·GovCloud(US-West).
- **GCP — 12-28 Apigee hybrid v1.16.18**(12-28, Pacific) [사실·벤더 공지] [[51]](#ref-51): 패치 릴리스. 런타임은 v1.16.14 이후 **ApigeeValkey**를 계속 사용(`ao.args.valkeyBackend` 기본 true, `apigee-redis` 차트는 롤백용으로 유지). 이번 버전은 Valkey 마이그레이션 변경 없음. GCP 릴리스 노트 최신은 **December 28, 2026**.
- **Azure** [사실·부재] [[52]](#ref-52): 최신 항목은 **12-28 16:59 UTC SQL DB Hyperscale 원클릭 업그레이드 프리뷰** 그대로. 12-29 신규 없음.
- [추론] AWS의 세 항목은 모두 "운영자가 손으로 하던 일을 설정 하나로" 줄이는 결이 같습니다(AMI 허용 목록·암호화 키 전환·ACW 예외). 연휴 마지막 주에는 큰 플랫폼 발표가 멈춘 상태입니다.

## 6. 언어 (FastAPI는 2번 · Kotlin 2.5.10-RC-443 · Go·Rust·Node·Python·Spring 그대로)

- **Go** [사실·부재] [[95]](#ref-95): `go.dev/dl` unstable **`go1.28rc1`**, 안정 **`go1.27.5`** 그대로. Go 블로그 최신은 12-17 "Go, 256-bit ECC, and Post-Quantum Cryptography"·12-14 "Go Contributions in the LLM Era"로 1.28 릴리스 글 없음 [[96]](#ref-96).
- **Rust** [사실·부재] [[97]](#ref-97) [[98]](#ref-98): stable **1.101.0**(12-24)·beta **0.103.0-beta.3**(12-27) 그대로.
- **Node.js** [사실·부재] [[99]](#ref-99): unstable **v27.0.0-alpha.0.5.0**(12-23), LTS **v26.15.1**(Lithium, 12-17) 그대로.
- **Python** [사실·부재] [[100]](#ref-100): 3.16.0a3(12-15)·3.15.3·3.14.11(12-08)·install manager 26.5(12-08) 그대로.
- **Spring Boot** [사실·부재] [[101]](#ref-101): v4.2.1·v4.1.4·v4.0.11(12-18) 그대로.
- **TypeScript** [사실·부재] [[102]](#ref-102): 7.1.2(12-17) 그대로.
- **Kotlin** [사실] [[103]](#ref-103): **2.5.10-RC-443**(12-29 11:25 UTC)와 2.5.20-dev 일일 빌드(build-2.5.20-dev-9377~9430, 12-28~29). [미확인: 2.5.10 정식 일정·RC 변경 내역]

## 7. 인프라 & Linux (ConfusedTCP·BunkerBuster·QEMU·glibc는 4번 · LWN 12-29 · 커널·컨테이너 그대로)

**Linux 커널 릴리스 상태** [사실] [[104]](#ref-104)

- stable **7.3.11**·longterm **6.18.71**·6.12.123·6.6.166·6.1.196, mainline **7.4**(2026-12-20). kernel.org 피드는 12-24~29 신규 릴리스 없음(7.4·7.3.11·6.18.71은 12-20~23 게시분 그대로). 오늘의 커널 이슈 3건(ConfusedTCP·BunkerBuster·QEMU)은 4번 섹션.
- **LWN 12-29** [[105]](#ref-105) [[106]](#ref-106): "[$] In-place memory conversion for confidential VMs"(기밀 VM 메모리의 제자리 변환), "[$] File descriptors with strings attached"(12-28, 파일 디스크립터를 문자열처럼 다루는 제안), "Security updates for Tuesday"(12-29).
- **컨테이너·IaC** [사실·부재] [[107]](#ref-107) [[108]](#ref-108) [[109]](#ref-109) [[110]](#ref-110): containerd v2.4.4·v2.3.9(12-22), Docker v29.10.2(12-11), Terraform v1.17.3(12-07), OpenTofu v1.13.14·v1.12.16(12-28, GHSA-9jm2-7fph-28cr·전일 글) 그대로.
- [추론] 오늘 Linux 쪽에서 실무자가 할 일은 세 줄로 정리됩니다: **glibc 패키지 업데이트**(2.32~2.44), **커널 7.3.11/7.4 또는 배포판 백포트 확인**(6.12·6.6·6.1은 ConfusedTCP 패치 없음), **QEMU 패치 후 VM 완전 전원 재시작**.

## 8. [특집] "크리스마스에 열린 네 개의 경계" — Gemini 4 코드 유출 · glibc CVE-2026-136270 · QEMU CVE-2026-137688 · ConfusedTCP·BunkerBuster

**네 가지를 나란히 놓으면** [사실] [[1]](#ref-1) [[6]](#ref-6) [[9]](#ref-9) [[11]](#ref-11) [[13]](#ref-13)

| | Gemini 4 코드 유출 (12-29 공시) | glibc CVE-2026-136270 (12-08 패치·12-29 상세) | QEMU CVE-2026-137688 (12-22 공개) | ConfusedTCP CVE-2026-157840 · BunkerBuster CVE-2026-157642 (12-29) |
| --- | --- | --- | --- | --- |
| 어디서 | 별도 클라우드 테스트 환경 | 유저 공간 — setuid 프로그램의 gettext | 게스트→호스트 — vhost-net | 원격 — IP/TCP 스택·IPv6 방화벽 |
| 무엇 | Gemini 4 Hydrogen·Carbon **코드 사본**, 직원 자격증명 관련 취약점 | `OUTPUT_CHARSET`+UTF-7 → **포맷 스트링**, 비밀번호 없이 root(7.8) | UAF → 호스트 QEMU 프로세스 코드 실행(8.2) | 원격 메모리 손상(패닉·실험실 RCE)·방화벽 포트 우회 |
| 누가 찾았나 | Google 보안팀·수사기관(공격자 미상), AI 사용 여부 미공시 | **Wakefield**(Colakoglu·Kling·Kultekin·Biyikli) — "우리 **에이전트**가 root를 얻었다" | **Wakefield** Özgün Kültekin(Proxmox 22/22) | ConfusedTCP Juan Agustin Niccolini(개인) · BunkerBuster Ikotas(Ryosuke Iwahashi) |
| 상태(12-30 08시) | 접근 차단·8-K 제출, 가중치 유출 여부 미공시 | **패치 12-08**, 지원 배포판 대부분 재현됨 | Proxmox 패치·QEMU 11.1.5/10.0.17, Debian·RHEL 미패치, **netcup VM 강제 재시작** | 7.4·7.3.11·6.18.71(ConfusedTCP)·6.6.166/6.12.123/6.18.69/7.3.10(방화벽), LTS 일부 미패치 |
| 할 일 | 상세 미공시 — 결과 발표 주시 | `ldd --version` → 패키지 업데이트. 컨테이너의 번역 포함 여부 | 패치 + **VM 종료→시작**. RHEL workaround `<backend type='qemu'/>` | 업스트림 7.3.11/7.4, 안 되면 ICMP 인용 패킷 차단·IPv6 정책 확인 |

- [사실] **AI 에이전트가 취약점 연구의 손이 됐다**: Wakefield 글은 "우리 에이전트들이 UTF-7 오류 보고를 테스트하다 root를 얻었다", "익스플로잇 작성에 우리 에이전트는 몇 센트를 썼다"라고 씁니다. glibc와 QEMU 두 건 모두 이 회사에서 나왔고, 주제도 각각 "유저→root"와 "게스트→호스트"로 같은 계열입니다.
- [사실] **같은 주의 세 번째 AI 기업 사고**: Mistral Vibe 샌드박스 침해(12-28 보도)에 이어 Google Gemini 4 코드 유출. Google은 "접근·증류·유출 시도가 여러 건 있었다"며 **anti-distillation sampling**을 언급했습니다. [추론] 모델 가중치·학습 코드를 겨냥한 시도가 이제 상시 캠페인이라는 회사의 인정입니다.
- [추론] 이번 주가 시사하는 바는 한 줄로 꿰입니다 — **"경계마다 오래된 가정이 하나씩 깨졌다"**: setuid는 환경변수를 믿지 않는다(glibc는 `OUTPUT_CHARSET`을 받았다), 게스트는 호스트를 못 넘는다(QEMU는 넘어갔다), 방화벽이 본 포트가 도착 포트다(재조립이 다른 위치를 적었다), 잘 알려진 모델의 코드는 덜 민감하다(Google은 8-K를 냈다). 연휴 전에 확인할 것이 새 AI 기능이 아니라 **패키지 버전 3개(glibc·커널·QEMU)**라는 날입니다.

## 9. AI Safety & Alignment (중국 AI법 초안 첫 심의 · MITNC 17,880 · Anthropic 테스트 사과 · Cyera 샌드박스 · Gemini 4 코드 유출)

**중국 — '인공지능법(초안)' 12-28 전인대 상무위 첫 심의 (6장 81조)** [사실·공식] [[57]](#ref-57) [[58]](#ref-58) [[59]](#ref-59)

- 12-28 제14기 전국인대 상무위 제26차 회의에 **「중화인민공화국 인공지능법(초안)」**이 상정되어 **첫 심의**. 6장 **81조**, AI 발전·거버넌스·국제협력을 규정하고 산업별 적용을 위한 제도적 공간을 남김.
- 주요 내용(신화): ① 총칙 — 발전과 안전 균형, **국가 AI 조정 기전**, 전 생애주기 안전 리스크 방지 체계 ② 발전 촉진 — 전 밸류체인 혁신·생태계, 사회 영향 평가 ③ 거버넌스 — **등급·분류 거버넌스 기전**, 과학적·동태적 규제 체계, 윤리 준칙·안전 거버넌스 일반 규정, **'중요(关键) AI' 특별 규정** ④ 국제협력 — 광범위 참여의 공정한 글로벌 규칙 ⑤ **법적 책임** — 안전 의무 불이행·AI 자체 안전 위해 행위.
- SCMP: 첫 심의 후 수정안이 **다음 달 공개 의견 수렴**을 거쳐 2차 심의로 이어질 예상. '중요 AI'가 어떤 모델·서비스를 가리키는지는 발표에서 미특정. 12-28 브리핑에서 예고한 "12-28~31 전인대 상무위 AI법 초안 심의"가 확정된 단계 [미확인: 법안 전문·벌칙 조항].
- [미확인: AI Policy Brief #101은 "연구 면제 조항 없음·벌금 미명시"라 정리 — 초안 요약 기준] [[111]](#ref-111)

**MITNC-1.0 추적 — 17,880개 저장소 (12-29 23:25 UTC)** [사실·추적 집계] [[60]](#ref-60)

- 활성 **17,880**(12-28 23:14 UTC 17,628 → +252), 소유자 **4,510**(4,400), 누적 스타 **247,020**(245,326), 이전 라이선스에서 전환 **8,915**(8,833), 되돌림 **1,262**(1,194).
- [추론] 하루 +250 수준으로 둔화했지만 되돌림도 늘고 있어(1,194→1,262) "잠깐 달았다가 내리는" 유입이 섞입니다. 추적치는 개별 저장소 신고가 아니라 자동 검증 스냅샷입니다.

**Anthropic — 사기 방지 테스트 사과·수집 데이터 삭제** [사실·회사 발표] [[26]](#ref-26) [[25]](#ref-25) — 상세는 4번·오늘의 핵심. 12-15~27, 계정 10% 미만, iOS·Android 코드 비활성. "채팅·문서·입력 내용은 읽지 않았다".

**사이버-샌드박스 — Cyera "Sandcastles, Not Sandboxes" 연구와 cohere-terrarium CVE-2026-61522 (NVD 12-29)** [사실·NVD] [[112]](#ref-112) [[113]](#ref-113)

- Cyera Research(DEF CON 34, 8월 공개)는 **Pyodide 기반 파이썬 실행 샌드박스 7개 제품**(n8n·Grist·smolagents·LangChain 샌드박스·stlite·cibuildwheel 등)에서 import denylist가 불완전함을 보였고, 12-29 NVD에 **cohere-terrarium ≤1.0.1**(CVSS 9.8/4.0 9.3)이 등재: `ctypes`를 막지 않아 `ctypes.CDLL(None)`→`emscripten_run_script`로 호스트 Node.js에서 JS 실행, 저장소는 아카이브(미유지보수).
- [추론] 에이전트 프레임워크의 "코드 실행 샌드박스"는 언어 수준 denylist가 아니라 OS/VM 격리로 증명해야 한다는 사례가 NVD 번호를 받은 셈입니다. 오늘 Pulumi MCP(무인증 MCP)·JiuwenBox와 함께 "에이전트 샌드박스 경계"가 하나의 보안 주제로 묶입니다.

**정책 단신** [사실·보도] [[111]](#ref-111)

- **수출통제 현대화법**: 트럼프가 서명하지 않고 진행 허용 → **2027-01-01 자동 발효**(NYT 보도 1-2와 하루 차이, 전일 글). NBC 12-29는 상무부가 칩 위치 추적 규칙을 준비 중이라고 전함 [미확인: BIS 세부 규칙].
- **METR의 Anthropic 통제 평가**(12-22 공개, 12-23 글에서 다룸): AI Policy Brief #101(12-29)이 재요약 — 861건 주입 중 자동 차단 15%, 사람 검토자 도달 2%, 눈에 띄게 의심으로 표시된 건 0. Anthropic은 일부 격차를 보수했고 더 강한 통제 예정이라고 밝힘.
- 같은 브리핑: 8개 White House Accord 서명사가 **12-31까지 외부 안전 평가자**를 두겠다고 밝힘; Frontier Model Forum은 AI 사고 보고 프레임워크 작성 중 [미확인: 원문 미열람].

## 10. MCP 생태계 (Pulumi MCP CVE-2026-82515 · MCP 관련 NVD 5건 · Registry v1.8.49~v1.8.58)

**Pulumi MCP Server CVE-2026-82515 (CVSS 3.1 9.8·4.0 9.3, 12-29 14:19 UTC)** [사실·NVD] [[17]](#ref-17) [[18]](#ref-18)

- `@pulumi/mcp-server` **0.1.6 이상 0.3.0 미만**: HTTP transport가 **기본으로 모든 인터페이스에 바인딩**하고 자격증명 없이 MCP 세션을 발급. 여기에 registry tool이 호출자 제공 `provider` 값을 `pulumi package get-schema`에 그대로 넘겨 **명명한 provider를 내려받아 실행** → 서버 프로세스 권한의 코드 실행, **운영자의 Pulumi 액세스 토큰·클라우드 자격증명** 접근. 수정 **0.3.0**(npm).
- 같은 패키지 **CVE-2026-82516**(6.9): registry tool이 `provider` 값을 `--` 구분자 없이 `pulumi package get-schema`로 넘겨 `-`로 시작하는 값이 CLI 옵션으로 해석되는 인자 주입.
- [추론] 어제 UI-TARS(무인증 `run_command`)에 이어 이틀 연속 **MCP 서버의 HTTP 바인딩 기본값**이 RCE로 이어졌습니다. stdio로 돌리거나, HTTP면 `127.0.0.1` 바인딩 + 인증을 명시하고, `pulumi package get-schema`에는 신뢰할 수 없는 provider를 넘기지 않아야 합니다.

**같은 날 NVD에 오른 MCP·에이전트 도구 CVE** [사실·NVD] [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22) [[23]](#ref-23) [[24]](#ref-24)

| CVE | 제품 | 내용 | CVSS |
| --- | --- | --- | --- |
| CVE-2026-162065 | jiuwenswarm ≤0.2.11 JiuwenBox | 샌드박스 서버 전 인터페이스 리슨, `JIUWENBOX_API_TOKEN` 미설정 시 토큰 검사 생략 → `/api/v1/sandboxes` exec로 임의 명령 | 9.8 |
| CVE-2026-161558 | Gmail-MCP-Server 1.1.10~1.1.11 | `download_attachment`가 정리되지 않은 첨부 파일명으로 `savePath` 밖 파일 쓰기 — 공격자가 메일 제목·파일명에 `../` | 8.8 |
| CVE-2026-161333 | MCPHub Desktop ≤26.11.25 | Tauri 업데이터 개인 키 `src-tauri/updater/mcphub.key`가 빈 비밀번호로 공개 저장 → 악의 업데이트 서명 가능 | 7.7 |
| CVE-2026-162057 | Magpie 0.1.4629~<0.1.7844 | MCP 라우터 `run_code`가 제한 게이트웨이 키로 Library 스킬 권한 검사 우회 | 7.1 |
| CVE-2026-162053 | Coder 2.37.0~2.37.15 | `isBlockedMCPDiscoveryAddr()`가 NAT64·6to4·Teredo를 빠뜨려 MCP 디스커버리 SSRF | 6.9 |

**MCP Registry — v1.8.49~v1.8.58 (12-29 08:35~23:21 UTC, 하루에 10개)** [사실] [[44]](#ref-44)

- **1.8.49**: npm/PyPI 패키지가 없는 서버의 웹사이트 설치 대안 프리뷰. **1.8.50**: 게시·스윕 간 엔드포인트 재사용 프리뷰. **1.8.51**: 저장소 가용성 프리뷰·정확 엔드포인트 강제 옵트인. **1.8.52**: Docker Hub·GHCR에서 확인된 누락 태그에 대한 옵트인 모더레이션. **1.8.53**: 이미지 모더레이션 규칙 2종 프리뷰·공급자 장애 시 스윕 결정 보호. **1.8.54**: 확인된 릴리스 메타데이터로 **로컬 MCP 대안** 프리뷰. **1.8.55**: 로컬 MCP 설정 검사 프리뷰·생태계 간 스윕 증거 보존. **1.8.56**: 스윕 범위 확대·게시자 프리플라이트/API 검사 공유. **1.8.57**: 패키지 검증·게시자 CLI 자격증명 정리. **1.8.58**: **레지스트리 로그인 호환성·게시자 CLI 안내**(기존 DNS·HTTP 게시자 키 유지, GitHub 로그인은 최종 HTTPS 레지스트리 URL 직접, DB 마이그레이션 없음).
- **그 밖** [사실·부재] [[114]](#ref-114) [[115]](#ref-115) [[116]](#ref-116) [[117]](#ref-117): servers v2.10.0(12-25), Inspector 2.21.0(12-26), Python SDK v2.4.1(12-21), TypeScript SDK v2.6.0(12-17) 그대로.
- [추론] Registry가 하루 10번 릴리스하며 "없는 패키지의 대안(웹사이트·로컬)"과 "누락 태그 모더레이션"을 프리뷰로 켜는 것은, npm/PyPI에서 사라지거나 바뀐 MCP 패키지를 레지스트리가 어떻게 검증할지가 다음 전선이라는 뜻입니다.

## 11. MLOps / 에이전트 운영 (vLLM v0.36.0 그대로 · llama.cpp b13809 · HF 블로그 12-21 그대로)

- **vLLM** [사실·부재] [[118]](#ref-118): 최신 **v0.36.0**(12-25 10:21 UTC) 그대로, 12-26~29 신규 없음.
- **llama.cpp** [[119]](#ref-119): 야간 빌드 **b13799~b13809**(12-29 11:42~22:56 UTC) 계속 — 일일 빌드라 변경 내역 생략.
- **Ollama·SGLang·MLflow·HF 블로그** [사실·부재] [[120]](#ref-120) [[121]](#ref-121) [[122]](#ref-122) [[123]](#ref-123): Ollama v0.40.26(12-25), SGLang v1.0.1(12-22), MLflow 3.19.0(12-21). `model-catalog/latest` 태그가 12-29 17:22 UTC에 갱신됐지만 본문은 "공급자별 모델 카탈로그 파일, CI가 주간 갱신". Hugging Face 블로그 피드 최신은 **12-21** 그대로(9일째 새 글 없음).
- **HF 허브(12-28~29)** [[77]](#ref-77): MiniCPM-o 5.5(12-28 07:14 UTC 생성), Ling-3.3-flash·MAGI-2·Agent-Venus-35BA3B 갱신, LLaDA3.0-Live(12-28 14:18 UTC 생성).
- [추론] 블로그가 멈춘 동안 새 모델은 허브에만 올라옵니다 — **모델 카드가 사실상 문서**인 주간이라, 라이선스 필드(LLaDA3.0-Live)와 벤치 표(전부 자체 평가)를 그대로 확인해야 합니다.

## 12. 에이전트 관측성 (Phoenix v23.5.0 · phoenix-evals v5.2.0 · Langfuse v4.107.0 · OTel nightly)

- [사실] [[45]](#ref-45) [[46]](#ref-46) [[124]](#ref-124) [[125]](#ref-125):
  - **Arize Phoenix v23.5.0**(12-29 18:44 UTC) — 플레이그라운드 **OpenRouter 1급 지원**(chat·decision 모델), 프로젝트 evaluator 주석을 해당 evaluator trace에 연결, 모든 출력에 답할 수 없는 LLM evaluator 프롬프트 거부, CONTRIBUTING에 AI 지원 기여 'golden rule' 도입, 자동 계측 skills 목록에 TypeSafe AI 추가(TypeScript 최소 버전 수정).
  - **arize-phoenix-evals v5.2.0**(12-29 18:55 UTC) — evaluator에 `score_names`, 형식 지정자·인덱싱이 있는 f-string 템플릿 탐지, decision 모델 평가를 `DECISION` 주석 종류로 보고, Python 3.11 최소 명시.
  - **arize-phoenix-otel v0.17.5**(12-28 21:40 UTC) — register·span processor에서 파일 엔드포인트 자격증명 경고, register에 `api_key`를 넘길 때 환경 클라이언트 헤더 보존.
  - **Langfuse v4.107.0**(12-29 16:04 UTC) — **J/K로 다음 trace 이동**, **단일 trace를 JSON으로 복사**, 대시보드 필터 URL 공유, 고정 위젯 시간 버킷·저장 기본 범위, tRPC OTel 미들웨어를 자체 span 미들웨어로 교체, model-price-audit가 platform.openai.com 허용.
  - OTel Collector **v0.168.0-nightly.202612290216**(12-29 02:16 UTC), 안정 최신 v0.167.0 그대로. Prometheus **3.17.0**(12-11) 그대로.
- [추론] Phoenix가 플레이그라운드에서 OpenRouter를 1급으로 받으면 평가·재생을 특정 모델 제공자 안에 가두지 않습니다. Langfuse의 "trace JSON 복사·필터 URL 공유"는 감사·재현 문서화에 바로 쓰이는 작은 개선입니다.

## 13. 그린 컴퓨팅 (PJM 2029/30 용량 경매 16,313MW 부족·상한 $337.83 · NJ 부담 ~$18.6억)

- **PJM 2029/2030 Base Residual Auction 보고서(12-22 게시)** [사실] [[61]](#ref-61) [[62]](#ref-62) [[63]](#ref-63): 확보 용량 **142,399.1MW**(unforced), 요구 대비 **16,313.3MW 부족**(직전 경매 6,831.3MW). **모든 zone이 상한 $337.83/MW-day**(직전 $325.00)에 청산. RPM 설치예비율 **7.1%**(RTO 8.0%) — 목표 20.4%, 직전 14.7%에서 하락. 청산 총액 **$16.2B**(전 $16.4B). 수요 축은 데이터센터 — 예측 피크가 직전 주기보다 약 6,000MW 높았고 예측 내 데이터센터 수요 27,604MW(신규 16,821.6MW), 공급 축은 경매 밖 장기계약으로 이탈(−6,061.1MW).
- **NJ Board of Public Utilities(12-29)** [[62]](#ref-62): "지역 전력 부족 2배 이상" — 뉴저지 몫 약 **$18.6억**. 예비율 14.7%→8%, 목표 20.4%. "정전을 뜻하지는 않지만 신뢰성·가격 문제 제기". **Ohio Capital Journal(12-29)** [[63]](#ref-63): 오하이오 소비자 옹호국 등이 FERC에 데이터센터 수요를 용량시장에서 분리하라고 요청 — 12월 경매가 데이터센터발 **$50억~$100억**을 요금에 전가한다고 경고. NRDC Tom Rutigliano: "$16.2B 중 신규 발전소로 가는 몫은 1% 미만, $16.1B는 대개 기존 화석연료 발전소". **PJM Inside Lines 12-29 "2026 in Review"** [[64]](#ref-64): 15년 내 여름 피크 +85,000MW→241,000MW 전망, **Reliability Backstop Procurement** 2027-03 개통(최대 $555/MW-day·최대 15년), **Fast Energization**(연계 검토 1년).
- [미확인: FERC EL27-11·12-29 공식 문서 — 이번 확인에서 새 1차 문서 없음]
- [추론] 상한 가격에서도 16GW가 비는 경매는 "가격 신호가 공급을 부르지 못하는" 상태입니다. 다음 변수는 PJM의 **1월 말 수정안**과 2027-03 백스톱 입찰입니다.

## 14. 국내 — 카카오 '하츠' CBT 12-29 오후 시작 · 국내 기술 블로그 9편

**카카오 — 카카오톡 AI 에이전트 '하츠(Hearts)' 비공개 베타 12-29 오후 시작** [사실·보도] [[65]](#ref-65) [[66]](#ref-66) [[67]](#ref-67)

- **일정**: 12-29 오후부터 선정된 소수 이용자 대상 **CBT** 순차 진행, **2027년 상반기 정식 출시** 목표. 이르면 **1월 초 AI가 웹브라우저를 직접 조작하는 기능 시범 공개**, 상반기 중 하츠에 그 기능과 **AI 전화 기능** 추가 계획.
- **무엇으로**: 카카오 자체 모델 **카나나-오(Kanana-o)** 기반 — 문자·음성을 함께 이해, 한국어 추론 특화. 별도 앱 없이 카카오톡 어느 화면에서든 **두 손가락으로 쓸어내려 호출**(캐릭터 '죠르디'). 음성·문자로 읽지 않은 메시지 요약, 메시지 작성·전송, 대화방 검색, 일정 관리, 알림 설정·글자 크기 변경, 카카오페이 송금·선물 추천, 선물함 관리·톡클라우드 파일 검색·카카오페이 혜택 조회.
- **안전**: **메시지 전송·읽음 처리·보이스톡 발신·송금** 같은 되돌리기 어려운 작업은 반드시 이용자 사전 확인.
- **관계**: 10월 '이프 카카오 26'의 '카나나 스페이스'를 통합한 AI 브랜드. 기존 '카나나 인 카카오톡'도 단계적 통합. 모두의 AI 카카오 컨소시엄의 '톡톡박사'(12-15 출시)와는 **별개 서비스**. 맥락을 파악해 먼저 제안하는 기능은 예정.
- [추론] 전일 브리핑의 "온디바이스·원문 삭제" 설명에 더해, 오늘 보도로 **카나나-오 기반·사전 확인 대상 작업·1월 초 브라우저 에이전트**가 확정됐습니다. 되돌리기 어려운 작업에 확인을 건 것은 우리 작업 원칙(지워지지 않는 것은 사용자가 고른다)과 같은 선입니다.

**국내 기업 기술 블로그 — 12-29 신규 9편** [사실] [[68]](#ref-68) [[126]](#ref-126) [[127]](#ref-127) [[128]](#ref-128) [[129]](#ref-129) [[130]](#ref-130) [[131]](#ref-131) [[132]](#ref-132) [[133]](#ref-133) [[134]](#ref-134)

- **네이버 클라우드 플랫폼(12-29) "[클로바 시선 #61] 무엇을 선택하고 어떻게 조합할까: 이미지 생성 모델 학습 레시피"** — 이미지 생성·편집 모델의 학습 레시피를 작은 모델 실험으로 검증. VAE·Muon·Self-Flow 조합, 지표와 실제 품질을 함께 평가.
- **원티드(12-29) "6년 묵은 iOS 앱 모듈화, AI 에이전트와 4개월 만에 돌파하기"** — 20만 줄 iOS 단일 타깃을 도메인 Feature 구조로. 실측·파일럿·자동 검증으로 이관 속도와 아키텍처 규칙 지속성 확보.
- **원티드(12-29) "기술 부채, 이자 상환은 하고 가야지?"** — 8단계로 Next.js·React·라우터·번들러 점진 전환, 동등성 검증 체계, Turbopack 성능 개선·App Router 메모리 문제.
- **채널톡(12-29) "MAB로 빠르게 실험하고 확률적으로 배포하기"** — Thompson Sampling·계층 모형으로 채널별 모델 배정 비중을 확률적으로 조정, 고정 A/B의 대기 시간 축소.
- **메가존클라우드(12-29) "인터넷에 공개하지 않고 Azure Managed Grafana에서 AKS 내부 ClickHouse 조회하기"** — Azure Managed Grafana와 AKS 내부 ClickHouse를 Private Link로 비공개 연결, TLS·권한·시간 경계 검증.
- **큐브리드(12-29) "신뢰할 수 있는 성능 벤치마크 설계"** — JOB 기반 DB 성능 벤치마크의 측정 변동·신뢰구간, 쿼리별 기록·트레이스로 **2.84% 성능 회귀** 원인 추적.
- **메가존클라우드(12-29) "Azure OpenAI PTU 사용률이 100%를 넘었는데 왜 429 오류가 발생하지 않을까?"** — PTU 사용률과 모델·APIM 429를 분리 분석, 재시도 지연·호출 제한 관측.
- **올리브영(12-29) "글로벌 US 쿠폰 첫 오픈 준비기, 부하 테스트로 정합성 문제를 찾기까지"** — k6·nGrinder로 부하 테스트, 비동기 DB 기록의 순서 역전으로 사용취소 정합성 오류 발견.
- **무신사(12-29) "행동만 알던 공간이 처음 보는 검색어를 읽기까지"** — RotatE 전환으로 행동 기반 통합임베딩의 추천 품질·앱푸시 클릭률 향상, 언어모델 공동 학습으로 미등록 검색어 배너 추천.
- [추론] 어제의 "AI가 만든 것을 어떻게 검증하나"가 오늘은 **"AI 에이전트가 대규모 리팩터링을 맡을 때의 실측·자동 검증"**(원티드 iOS)과 **"측정의 신뢰성"**(큐브리드 벤치마크, 메가존 PTU)으로 구체화됐습니다.

## 15. Java/Spring 프리랜서 공고

**위시켓 — 12-29 신규 3건, 12-28 공고 지원자 급증 (12-30 08:3x KST 확인)** [사실] [[69]](#ref-69) [[70]](#ref-70) [[71]](#ref-71) [[72]](#ref-72) [[73]](#ref-73) [[74]](#ref-74) [[135]](#ref-135) [[136]](#ref-136) [[137]](#ref-137) [[138]](#ref-138) [[139]](#ref-139)

| ID | 공고 | 조건 | 확인 상태 |
| --- | --- | --- | --- |
| **160347** | React Native/Next.js 기반 글로벌 부동산 공동중개 플랫폼 풀스택(**재택**) | 월 **800만 원**, 30일, 2027-01-28, 미드·**5년 차 이상**, 기간제, React·TS·RN·PostgreSQL | 12-29 등록, 마감 2027-01-26, 지원 **43명**, 관심 17 |
| **160336** | Python/FastAPI 기반 AI 교육 플랫폼 백엔드(글로벌 세일즈 교육 HRD) | 월 **600만 원**, 360일, 즉시, 서울 구로구(디지털로34길 27), 미드 **4~7년 차** | 12-29 등록, 마감 2027-01-12, 지원 **4명**, 관심 7 |
| 160339 | Figma/AI 기반 UX/UI 디자인 교육과정 오프라인 튜터 | 월 **700만 원**, 285일, 2027-02-22, 서울 구로구, 미드 | 12-29 등록, 지원 1명, 관심 3 |
| **160317** | **Java/Spring 기반 1금융권 간편결제 서비스 개발·운영** | 월 **650만 원**, 360일, 2027-01-25, 영등포구, 풀스택 테크 리드, 기간제 | 12-28 등록, 지원 **7명**(전일 0), 관심 **12**(전일 9) |
| **160323** | Java/React/Next.js 웹·앱 풀스택 운영·유지보수(**재택, 주 20시간**) | 월 **400만 원**, 360일, 2027-01-04, 시니어, React·RN·Java·Next.js·AWS·MySQL·TS·PostgreSQL | 12-28 등록, 지원 **64명**(전일 34), 관심 **25**(전일 18) |
| 160324 | 생성형 AI 기반 보험사 회계·재무 AI 도입 컨설팅 | 협의, 30일, 2027-03-01, 영등포구, AI/ML 시니어 | 지원 7명(전일 2), 관심 3 |
| 160325 | LLM/STT 기반 소상공인 업무 자동화 SaaS 풀스택 | 월 **300만 원**, 90일, 2027-01-27, 대구 달성군, 미드, Claude Code·AI | 지원 7명(전일 3), 관심 6 |
| 160331 | 마케팅 서비스 썸네일·상세페이지 콘텐츠 디자인 | 월 300만 원, 30일, 2027-01-01, 강남구, 미드 | 지원 5명(전일 2), 관심 2 |
| 160156 | CVE·PoC 기반 웹방화벽(WAF) 보안 취약점 분석·탐지 룰 개발 | 월 **1,000만 원**, 360일, 즉시, 영등포구, 인프라 엔지니어 미드 | 12-16 등록, 지원 7명, 관심 13 |
| **160299** | Java/Spring 기반 공공기관 웹 시스템 구축·고도화 백엔드 | 월 **500만 원**, 90일, 2027-02-15, 청주 흥덕구, 미드, 마감 2027-01-07 | 12-24 등록, 지원 6명 그대로, 관심 **9**(전일 6) |

- 첫 페이지 밖으로 밀린 12-28 공고(160318 선상낚시 168명·160308·160306·160298)의 현재 지원자는 [미확인: 첫 페이지 밖]. 160336의 "유사 프로젝트"에는 **Java 기반 금융권 마이데이터 연계솔루션(협의, 362일, 2027-01-04, 서울 중구, 시니어)**, **글로벌 CCS 표준화·운영 자동화 백엔드(월 450만 원, 150일, 즉시, java spring boot 3~15년)**, **Java/Spring Boot 차량 관제 카셰어링 시니어 백엔드**가 보이나 ID·지원자 수는 [미확인].
- [추론] 어제 "첫날 지원 0명"이라 적은 160317이 하루 만에 **7명**이 됐고, 재택 160323은 34→64명, 재택 월 800만 원 160347은 첫날 **43명**이 몰렸습니다. 재택·고단가·풀스택에 수요가 집중되는 패턴이 반복됩니다. 160336(즉시·구로·600만 원·4~7년)은 아직 4명으로 경쟁이 얕습니다.
- **Java 생태계 보안 — 오늘 확인할 것** [사실] [[6]](#ref-6) [[7]](#ref-7) [[9]](#ref-9) [[11]](#ref-11) [[10]](#ref-10): **glibc CVE-2026-136270**(모든 JVM 호스트 — 2.32~2.44), **QEMU CVE-2026-137688**(가상화 호스트), **ConfusedTCP·BunkerBuster**(커널), **Apache Axis 1.4 CVE-2026-90436**(Citrix 침해 경로 — 사내 레거시 Axis 1.4 SOAP 서비스가 있으면 지금 확인), **Pulumi MCP**(CI·IaC MCP 서버). PaperCut NG/MF 7 CVE 패치(전일 글)는 Java 기반 인쇄 서버라 해당 조직은 계속 확인. Laravel Livewire는 PHP지만 같은 날 웹 RCE라 사내 PHP 서비스도 확인 대상.

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - **Google·Alphabet**: 12-24·25 별도 클라우드 테스트 환경 침해, 직원 자격증명 관련 취약점, Gemini 4 Hydrogen·Carbon 코드 사본, 접근 차단, 모델 변조·내부자·고객/사용자/학습 데이터 접근 징후 없음, 미공개 모델 미접근, 제품 정상, 수사기관 공조, Form 8-K, SAIF·anti-distillation sampling·자동 탐지·신속 계정 집행, HN 1,441점
  - **glibc CVE-2026-136270**(7.8, glibc 2.2~2.44): `OUTPUT_CHARSET`(1999)·UTF-7 null→`+AA`·gettext→`fprintf` 포맷 스트링·`%n`; 2020 커밋 2.32/2.33; Debian 11~13·Ubuntu 20.04~26.04·RHEL 8/9·Fedora 45·Amazon Linux 2023·Arch·openSUSE Leap 15.6 root; 1/2~1/1,500; musl 면역; Ubuntu server/cloud·대부분 컨테이너 면역, 공식 postgres/postgis 포함; 11-11 보고·12-08 패치(unsecvars + `__libc_secure_getenv`, commit 360590d3, GLIBC-SA-2026-0033); Wakefield 4인·"에이전트가 root"·"몇 센트"
  - **QEMU CVE-2026-137688**(8.2): vhost-net virtqueue 재무장 UAF, 11-25 비공개 보고, NVD 12-22; Proxmox VE 9.2 22/22 root(Wakefield Özgün Kültekin), Debian 13·Ubuntu 26.04; Proxmox pve-qemu-kvm 11.1.3-5·11.1.3-7(test), QEMU 11.1.5·10.0.17(12-28); Red Hat workaround `<backend type='qemu'/>`; RHEL 6/7/8.4 면역; netcup 12-30 06:00 CET power cycle·내부 reboot 무효
  - **커널**: ConfusedTCP CVE-2026-157840(2.6.12-rc2 이하 도입, 3.6~7.4, 7.4 12-20 commit 10d1066aa67c·7.3.11·6.18.71 수정, 6.12/6.6/6.1 패치 없음; 해시 충돌 2^32/1.2TB·SYN cookie 2^29/40GB·L2TP UDP/IPv6 결정적; 48분 패닉·80분 실험실 RCE core_pattern; iptables u32 규칙·ip_no_pmtu_disc=2); BunkerBuster CVE-2026-157642(Ikotas, 3.13/3.10.23/3.12.4 유입, 6.6.166·6.12.123·6.18.69·7.3.10·7.4 수정, 5.10/5.15/6.1 미기재, Ubuntu Medium·RHEL Important 7.6·Debian 12/13 취약, CVE-2026-139281과 별개, 악용 보고 없음)
  - **KEV 2026.12.29·1,874(+4, 마감 2027-01-01)**: Nu.Validator CVE-2026-161211·pluginsGLPI CVE-2026-52728·GLPI CVE-2020-15175·CAREL CVE-2026-149358; 12-30 4건·12-31 3건·2027-01-01 6건
  - **NVD 12-29**: 873건·≥9.0 50건 — Pulumi MCP 9.8·TRENDnet 10.0·DrayTek 2건·Meta proxygen 9.8·cohere-terrarium 9.8·jiuwenswarm 9.8·NocoBase 9.8·Manage My Damn Life 9.8·TimeTracker 9.8·Omada 9.3·Ruby debug 9.2·Rocket RTE 9.2/9.1·Meteor 2건·XWiki 2건·PaperCut 2건 등
  - **Umber Finch 후속**: 12-29 성명, 10% 미만(Free·Pro·Max·Ultra), 12-15~27, Team·Enterprise·정부 제외, 수집 항목 7군, 제거 stable 20.3155.2·latest 20.9373.0+·staggered 19.39161.8+, iOS·Android 비활성·데이터 삭제, WildVariable01·Wardle
  - **그 밖 보안**: Citrix CEM 12-24 데이터 복사·CVE-2026-90436(Axis 1.4 9.8, KEV 11-18)·XenMobile 10.15 RP15 Hotfix·10.16 RP10 Hotfix; HaloPSA Halo2Shell(무인증 Admin API 키·SYSTEM)·IP 3개·Huntress 12-28 최소 1개 조직; Lantern 옛 Android 키 유지·Play 새 키·Linux 키 교체 지문; mailcow 2026-12b(SOGo 5.12.14-1→-2·dovecot -6→-7); Laravel Livewire >=4.3.2 <4.4.14 → 4.4.14; Japan My Number Portal·Blackboard·Phoenix Contact·LiteLLM 마스터 키($1M 가상 키)·AdalFlow 9개; LWN Debian DSA-6737 pound·DSA-6736 xen
  - **AI 모델**: Ling-3.3-flash(560B/25B·1M·MIT·AA Index 41·Terminal-Bench-Science 39.0·HLE Diamond 37.1·AutomationBench 78.7·GDP.pdf 38.0%·환각 20.8%·Ling-Harness); LLaDA3.0-Live(7.9B/1.3B·400ms→5 임베딩·80ms 프레임·24kHz·10ms·94.3·600/990ms·FDB v3 53.0%·방언 58.40%·Apache-2.0 코드·가중치 라이선스 필드 없음); MiniCPM-o 5.5(35B-A3B·OmniAgent-Flow·76.6/86.4/60.0·DuFlex·CPM-o Desktop); Marlin-4B/9B(2.6GB·66.0%·114.9 tok/s M4 Max·GPQA 62.1%·HumanEval 90.8%·GSM8K 93.2%·Dory MATH-500 70.0%·arXiv 2612.39723); MAGI-2(482B/27B·965GB·540p/720p·44.1kHz·16 스텝·magi-model-community-license)
  - **에이전트·MCP·관측성**: FastAPI 0.170.0~.4; Codex 0.181.0-alpha.34(12-28); Claude Code v2.1.358; Pydantic AI CLAI2 bleeding(릴리스 아님)·v2.85.0; langgraph-checkpoint-postgres 3.3.1; MCP Registry v1.8.49~.58; Phoenix v23.5.0·evals v5.2.0·otel v0.17.5; Langfuse v4.107.0; OTel nightly 12-29; llama.cpp b13809; Upstar 주간 gflow4ai +2,062·t3os +1,829·skyfall +3,008·piratecontextprotocol +1,789·paywall-expert +1,269·616 저장소 +188,882
  - **K8s·CSP·언어·인프라**: K8s 블로그 12-23·v1.38.0·GKE 12-23; CNCF 12-29 공유 MCP 메모리; AWS EC2 Allowed AMIs Organizations/OU·RDS Blue/Green KMS 변경·Connect ACW 개별 해제; GCP 12-28 Apigee hybrid 1.16.18; Azure 최신 12-28; Go 1.28rc1/1.27.5·Rust 1.101.0/0.103.0-beta.3·Node v27.0.0-alpha.0.5.0/v26.15.1·Python 3.16.0a3/3.15.3/3.14.11·Spring Boot 4.2.1/4.1.4/4.0.11·TS 7.1.2·Kotlin 2.5.10-RC-443; 커널 7.3.11/6.18.71/7.4; containerd 2.4.4·Docker 29.10.2·Terraform 1.17.3·OpenTofu 1.13.14/1.12.16
  - **정책·그린·국내**: 중국 AI법 초안 12-28 첫 심의 6장 81조; MITNC 17,880/4,510/247,020/8,915/1,262; PJM 2029/30 BRA 142,399.1MW·16,313.3MW 부족·$337.83 상한·8.0%(목표 20.4%)·$16.2B·데이터센터 27,604MW; NJ ~$18.6억; PJM Reliability Backstop 2027-03·$555·15년·Fast Energization; 카카오 하츠 CBT 12-29 오후·카나나-오·1월 초 브라우저·상반기 정식·사전 확인 4종·톡톡박사와 별개; Velopers 12-29 9편; 위시켓 12-29 신규 160347·160336·160339와 기존 160317 7명·160323 64명·160299 6명/관심 9
- **[추론]**
  - 이번 주는 유저→root(glibc), 게스트→호스트(QEMU), 방화벽 포트(재조립), 잘 알려진 모델의 코드(Gemini 4·8-K) — 경계마다 오래된 가정이 하나씩 깨졌다
  - glibc·QEMU 두 건 모두 Wakefield, "에이전트가 취약점 연구의 손"이 됐다(포맷 스트링·VM 탈출 둘 다)
  - 패치(12-08)와 상세(12-29) 사이 3주 공백 — 연휴 전 glibc·커널·QEMU 세 버전을 확인할 날
  - 7.3.11은 BunkerBuster(7.3.10)와 ConfusedTCP(7.3.11)를 모두 포함; 배포판 배너만으로는 구분 불가
  - MCP 서버의 HTTP 기본 바인딩·무인증이 이틀 연속 RCE(UI-TARS→Pulumi) — stdio 또는 127.0.0.1+인증
  - AI 샌드박스는 언어 denylist가 아니라 OS/VM 격리로 증명해야 한다(cohere-terrarium·JiuwenBox·Pulumi MCP)
  - "widely available 모델의 코드"라도 8-K를 낸 것 자체가 중대성 인정 — anti-distillation sampling은 상시 캠페인의 인정
  - Registry가 "없는 패키지의 대안·누락 태그 모더레이션"을 켜는 중 — MCP 공급망 검증이 다음 전선
  - PJM 상한 가격에서도 16GW 부족 — 가격 신호가 공급을 부르지 못한다; 1월 말 수정안·2027-03 백스톱
  - 카카오 하츠가 되돌리기 어려운 작업(전송·읽음·보이스톡·송금)에 사전 확인을 건 것은 AI 에이전트 권한 설계의 정석
  - 국내 블로그의 키워드는 "AI 에이전트가 맡은 대규모 리팩터링의 실측·자동 검증"과 "측정의 신뢰성"
  - 위시켓: 160317 지원 0→7명, 재택 160323 34→64명, 재택 160347 첫날 43명 — 재택·고단가에 수요 집중
  - ling-3.3-flash는 MIT라 사내 평가에 가장 쉬운 후보; LLaDA3.0-Live는 가중치 라이선스 표기가 빈칸
- **[미확인]**
  - Gemini 4 유출 취약점의 정확한 성격·유출 코드 분량·가중치 포함 여부·공격자 신원·AI 도구 사용 여부
  - glibc GLIBC-SA-2026-0033 권고 원문·배포판별 백포트 버전(이번 확인은 연구팀 글·NVD 기준)
  - QEMU CVE-2026-137688의 Ubuntu·Debian 패치 일정, Enforcing SELinux용 libvirt 두 번째 결함 공개
  - ConfusedTCP 6.12·6.6·6.1 백포트 시점, BunkerBuster 5.10·5.15·6.1 수정 릴리스
  - 중국 AI법 초안 전문·벌칙·'중요 AI' 정의
  - Lantern 이메일 주소·계정 ID·구독 상태 유출 규모(중국어 포럼 게시자 주장)
  - FERC EL27-11·PJM·ERCOT 12-29 공식 문서, BIS 칩 추적 규칙 세부
  - White House Accord 외부 안전 평가자·Frontier Model Forum 사고 보고 프레임워크 원문
  - LLaDA3.0-Live 가중치 라이선스·Ling-3.3-flash AA 지수 독립 재현·MiniCPM-o 5.5·Marlin 벤치 독립 재현
  - Kotlin 2.5.10 정식 일정
  - 위시켓 첫 페이지 밖 공고(160318·160308·160306·160298)의 현재 지원자, 160336 유사 프로젝트 ID, 프리모아·이랜서

## References
1. <a id="ref-1"></a>Google Blog, "Unauthorized exfiltration from a testing environment" (2026-12-29, Heather Adkins·Chris Betz) — https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
2. <a id="ref-2"></a>The Hacker News, "Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack" (2026-12-29) — https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html
3. <a id="ref-3"></a>BleepingComputer, "Google confirms hackers stole Gemini 4 AI model code in breach" (2026-12-29 10:00 ET, Form 8-K 언급) — https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/
4. <a id="ref-4"></a>SecurityWeek, "Google Working to Identify Hacker Who Stole Gemini AI Code" (2026-12-29 12:58 ET) — https://www.securityweek.com/google-working-to-identify-hacker-who-stole-gemini-ai-code/
5. <a id="ref-5"></a>Hacker News, Google blog "Unauthorized exfiltration from a testing environment" (1,441점, 2026-12-29 14:16 UTC, item 51104011) — https://news.ycombinator.com/item?id=51104011
6. <a id="ref-6"></a>Wakefield, "A 26-year-old glibc bug gives you root without a password" (CVE-2026-136270, updated 2026-12-29) — https://wakefield.co/research/glibc-local-privilege-escalation
7. <a id="ref-7"></a>NVD, CVE-2026-136270 (published 2026-12-08, CVSS 7.8; 확인 2026-12-30) — https://nvd.nist.gov/vuln/detail/CVE-2026-136270
8. <a id="ref-8"></a>Hacker News, "A 26-year-old glibc bug that gives you root without a password" (494점, 2026-12-29 20:01 UTC, item 51109070) — https://news.ycombinator.com/item?id=51109070
9. <a id="ref-9"></a>The Hacker News, "QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough" (2026-12-29) — https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html
10. <a id="ref-10"></a>NVD, CVE-2026-137688 (QEMU vhost-net, published 2026-12-22, CVSS 8.2; 확인 2026-12-30) — https://nvd.nist.gov/vuln/detail/CVE-2026-137688
11. <a id="ref-11"></a>oss-security, Juan Agustin Niccolini, "CVE-2026-157840 'ConfusedTCP': Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4" (2026-12-29 14:01 EST) — https://www.openwall.com/lists/oss-security/2026/12/29/9
12. <a id="ref-12"></a>agus.red, "ConfusedTCP" (완화·악용 상세, 확인 2026-12-30) — https://agus.red/ConfusedTCP
13. <a id="ref-13"></a>The Hacker News, "New 'BunkerBuster' Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules" (2026-12-29) — https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html
14. <a id="ref-14"></a>NVD, CVE-2026-157642 (netfilter nf_conntrack_reasm, published 2026-12-22; 확인 2026-12-30) — https://nvd.nist.gov/vuln/detail/CVE-2026-157642
15. <a id="ref-15"></a>CISA, "Known Exploited Vulnerabilities" JSON 피드 (catalogVersion 2026.12.29·count 1,874·dateReleased 2026-12-29T17:48:43Z, 확인 2026-12-30 08:25 KST) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
16. <a id="ref-16"></a>NIST NVD API 2.0, CVEs published 2026-12-29T00:00Z~2026-12-30T00:00Z (총 873건 중 CVSS ≥9.0 50건, 확인 2026-12-30) — https://services.nvd.nist.gov/rest/json/cves/2.0?pubStartDate=2026-12-29T00:00:00.000Z&pubEndDate=2026-12-30T00:00:00.000Z&resultsPerPage=2000
17. <a id="ref-17"></a>NVD, CVE-2026-82515 (published 2026-12-29 14:19 UTC, CVSS 3.1 9.8·4.0 9.3) — https://nvd.nist.gov/vuln/detail/CVE-2026-82515
18. <a id="ref-18"></a>VulnCheck, "Pulumi MCP Server 0.3.0 Unauthenticated Remote Code Execution via HTTP Transport" (확인 2026-12-30) — https://www.vulncheck.com/advisories/pulumi-mcp-server-0.3.0-unauthenticated-remote-code-execution-via-http-transport
19. <a id="ref-19"></a>NVD, CVE-2026-82516 (Pulumi MCP Server argument injection, CVSS 6.9) — https://nvd.nist.gov/vuln/detail/CVE-2026-82516
20. <a id="ref-20"></a>NVD, CVE-2026-161333 (MCPHub Desktop hard-coded updater key, CVSS 7.7) — https://nvd.nist.gov/vuln/detail/CVE-2026-161333
21. <a id="ref-21"></a>NVD, CVE-2026-161558 (Gmail-MCP-Server path traversal, CVSS 8.8) — https://nvd.nist.gov/vuln/detail/CVE-2026-161558
22. <a id="ref-22"></a>NVD, CVE-2026-162053 (Coder MCP discovery SSRF, CVSS 6.9) — https://nvd.nist.gov/vuln/detail/CVE-2026-162053
23. <a id="ref-23"></a>NVD, CVE-2026-162057 (Magpie MCP router run_code, CVSS 7.1) — https://nvd.nist.gov/vuln/detail/CVE-2026-162057
24. <a id="ref-24"></a>NVD, CVE-2026-162065 (jiuwenswarm JiuwenBox sandbox server missing auth, CVSS 9.8) — https://nvd.nist.gov/vuln/detail/CVE-2026-162065
25. <a id="ref-25"></a>The Hacker News, "Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code" (2026-12-29) — https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html
26. <a id="ref-26"></a>Anthropic Support, "Removing a fraud prevention test from Claude" (2026-12-29) — https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
27. <a id="ref-27"></a>BleepingComputer, "Hidden Claude Code data collector used on less than 10% of users" (2026-12-29) — https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/
28. <a id="ref-28"></a>The Hacker News, "Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation" (2026-12-29) — https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html
29. <a id="ref-29"></a>SecurityWeek, "Citrix Cloud Service Hacked via Known Apache Vulnerability" (2026-12-29) — https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/
30. <a id="ref-30"></a>The Hacker News, "Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers" (2026-12-29) — https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html
31. <a id="ref-31"></a>SecurityWeek, "HaloPSA Zero-Day Halo2Shell Exploited One Day After Disclosure" (2026-12-29) — https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/
32. <a id="ref-32"></a>The Hacker News, "Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One" (2026-12-29) — https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html
33. <a id="ref-33"></a>The Hacker News, "mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server" (2026-12-29) — https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html
34. <a id="ref-34"></a>The Hacker News, "Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code" (2026-12-29) — https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html
35. <a id="ref-35"></a>Hugging Face, inclusionAI/Ling-3.3-flash 모델 카드 (created 2026-12-24, updated 2026-12-29 14:01 UTC) — https://huggingface.co/inclusionAI/Ling-3.3-flash
36. <a id="ref-36"></a>tao.media, "Ant Group Releases Ling-3.3-flash With MIT-Licensed Weights and a 1M-Token Context" (2026-12-29 15:38 UTC) — https://www.tao.media/ant-group-releases-ling-3-3-flash-with-mit-licensed-weights-and-a-1m-token-context/
37. <a id="ref-37"></a>Hugging Face, inclusionAI/LLaDA3.0-Live (repo created 2026-12-28 14:18 UTC, README updated 2026-12-29) — https://huggingface.co/inclusionAI/LLaDA3.0-Live
38. <a id="ref-38"></a>arXiv:2612.44721, "LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex" (2026-12-28) — https://arxiv.org/abs/2612.44721
39. <a id="ref-39"></a>Hugging Face, openbmb/MiniCPM-o-5_5 모델 카드 (created 2026-12-28 07:14 UTC, updated 2026-12-29 17:09 UTC) — https://huggingface.co/openbmb/MiniCPM-o-5_5
40. <a id="ref-40"></a>GitHub, simeronAI/marlin — "Marlin: Parameter-free recurrent KV memory for looped language models (arXiv:2612.39723)" (확인 2026-12-30) — https://github.com/simeronAI/marlin
41. <a id="ref-41"></a>Hacker News, "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s" (413점, 2026-12-29 15:45 UTC, item 51105330) — https://news.ycombinator.com/item?id=51105330
42. <a id="ref-42"></a>Hugging Face, sand-ai/MAGI-2 모델 카드 (updated 2026-12-29 03:48 UTC) — https://huggingface.co/sand-ai/MAGI-2
43. <a id="ref-43"></a>GitHub, "fastapi/fastapi Releases" (0.170.0 12-28 17:03 UTC ~ 0.170.4 12-29 23:06 UTC, 확인 2026-12-30) — https://github.com/fastapi/fastapi/releases
44. <a id="ref-44"></a>GitHub, "modelcontextprotocol/registry Releases" (v1.8.49~v1.8.58, 2026-12-29 08:35~23:21 UTC) — https://github.com/modelcontextprotocol/registry/releases
45. <a id="ref-45"></a>GitHub, "Arize-ai/phoenix Releases" (arize-phoenix v23.5.0 12-29 18:44 UTC·evals v5.2.0 18:55 UTC·otel v0.17.5 12-28) — https://github.com/Arize-ai/phoenix/releases
46. <a id="ref-46"></a>GitHub, "langfuse/langfuse v4.107.0" (2026-12-29 16:04 UTC) — https://github.com/langfuse/langfuse/releases/tag/v4.107.0
47. <a id="ref-47"></a>AWS, "What's New — Recent Announcements" RSS (최신 2026-12-29 19:50 GMT, 확인 2026-12-30) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
48. <a id="ref-48"></a>AWS What's New, "Amazon EC2 supports Organizations and OUs in Allowed AMIs" (2026-12-29) — https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-allowed-ami-org/
49. <a id="ref-49"></a>AWS What's New, "Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime" (2026-12-29 17:00 GMT) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/
50. <a id="ref-50"></a>AWS What's New, "Amazon Connect Customer now lets you disable after contact work for individual agents" (2026-12-29 18:00 GMT) — https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-disable-acw/
51. <a id="ref-51"></a>Google Cloud, "Release notes" feed (최신 December 28, 2026: Apigee hybrid v1.16.18, 확인 2026-12-30) — https://docs.cloud.google.com/feeds/gcp-release-notes.xml
52. <a id="ref-52"></a>Microsoft, "Azure service updates" RSS (최신 2026-12-28 16:59 UTC, 확인 2026-12-30) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
53. <a id="ref-53"></a>Kubernetes Blog (최신 2026-12-23, 확인 2026-12-30) — https://kubernetes.io/blog/
54. <a id="ref-54"></a>GitHub, "kubernetes/kubernetes Releases" (최신 v1.38.0, 12-16) — https://github.com/kubernetes/kubernetes/releases
55. <a id="ref-55"></a>Google Cloud, "GKE release notes" (최신 December 23, 2026, 확인 2026-12-30) — https://docs.cloud.google.com/kubernetes-engine/docs/release-notes
56. <a id="ref-56"></a>CNCF Blog, "Running shared MCP memory for coding agents on Kubernetes: Stateless replicas, lease coordination, and guardrails" (2026-12-29 12:00 UTC, Mohammad Lareb Zafar, ClickHouse) — https://www.cncf.io/blog/2026/12/29/running-shared-mcp-memory-for-coding-agents-on-kubernetes-stateless-replicas-lease-coordination-and-guardrails/
57. <a id="ref-57"></a>Xinhua, "China's top legislature mulls draft AI law" (2026-12-28 14:15) — https://english.news.cn/20261228/8da61002ce054943b336062eeeba8564/c.html
58. <a id="ref-58"></a>中国人大网, "人工智能法草案提请全国人大常委会会议初次审议" (2026-12-28, 新华社) — http://www.npc.gov.cn/npc/c2/c30834/202612/t20261228_459499.html
59. <a id="ref-59"></a>South China Morning Post, "China's top legislature begins reviewing first comprehensive AI law" (2026-12-28 09:55 UTC) — https://www.scmp.com/news/china/politics/article/3379549/chinas-top-legislature-begins-reviewing-first-comprehensive-ai-law
60. <a id="ref-60"></a>MITNC.fyi, "llms.txt" 라이브 스냅샷 (2026-12-29 23:25 UTC: 활성 17,880·소유자 4,510·스타 247,020·전환 8,915·되돌림 1,262) — https://mitnc.fyi/llms.txt
61. <a id="ref-61"></a>THE D*AI*LY BRIEF (beri.net), "PJM's 2029/2030 Auction Misses Reliability Target by 16,313 MW" (2026-12-29 21:38 UTC; PJM 12-22 보고서 기준) — https://www.beri.net/article/pjm-2029-2030-capacity-auction-16-3-gw-shortfall-data-center-non-firm-service-colocation-power-contract-checklist
62. <a id="ref-62"></a>New Jersey Board of Public Utilities, "Regional Power Shortfall More Than Doubles as Auction Price Hits Collar; New Jersey Presses for Grid Reform" (2026-12-29) — https://nj.gov/bpu/newsroom/2026/approved/20261229.html
63. <a id="ref-63"></a>Ohio Capital Journal, "Power auction spells higher bills for Ohio utility customers" (2026-12-29 15:19 UTC) — https://ohiocapitaljournal.com/2026/12/29/power-auction-spells-higher-bills-for-ohio-utility-customers/
64. <a id="ref-64"></a>PJM Inside Lines, "2026 in Review: Planning Advances Solutions for Addressing Reliability" (2026-12-29 14:47 UTC) — https://insidelines.pjm.com/2026-in-review-planning-advances-solutions-for-addressing-reliability/
65. <a id="ref-65"></a>연합뉴스, "말 한마디에 카톡 답장·송금까지…카카오 AI 비서 '하츠' 출격(종합)" (2026-12-29 18:12) — https://www.yna.co.kr/view/AKR20261229089551017
66. <a id="ref-66"></a>연합뉴스, "카카오 AI비서 '하츠' 비공개테스트 개시…내년 상반기 공식출시" (2026-12-29 11:48) — https://www.yna.co.kr/view/AKR20261229089500017
67. <a id="ref-67"></a>뉴스1, "카카오 '하츠' CBT 시작…내년 1월초 '에이전트 기능' 공개" (2026-12-29 18:06) — https://www.news1.kr/it-science/internet-platform/6402199
68. <a id="ref-68"></a>Velopers, "국내 IT 기업 기술 블로그 최신 글" (확인 2026-12-30 08:4x KST) — https://velopers.kr/
69. <a id="ref-69"></a>위시켓 프로젝트 목록 (확인 2026-12-30 08:4x KST) — https://project.wishket.com/project/
70. <a id="ref-70"></a>위시켓, "React Native/Next.js 기반 글로벌 부동산 공동중개 플랫폼 풀스택 개발 (재택)" (160347, 12-29 등록) — https://project.wishket.com/project/160347/
71. <a id="ref-71"></a>위시켓, "Python/FastAPI 기반 AI 교육 플랫폼 백엔드 개발" (160336, 12-29 등록) — https://project.wishket.com/project/160336/
72. <a id="ref-72"></a>위시켓, "Figma/AI 기반 UX/UI 디자인 교육과정 오프라인 튜터" (160339, 12-29 등록) — https://project.wishket.com/project/160339/
73. <a id="ref-73"></a>위시켓, "Java/Spring 기반 1금융권 간편결제 서비스 개발 및 운영" (160317) — https://project.wishket.com/project/160317/
74. <a id="ref-74"></a>위시켓, "Java/React/Next.js 기반 웹·앱 서비스 풀스택 운영 및 유지보수 (재택, 주 20시간)" (160323) — https://project.wishket.com/project/160323/
75. <a id="ref-75"></a>OrcaRouter Blog, "LLaDA3.0-Live: Ant's open full-duplex voice model ships" (2026-12-29 09:44 UTC) — https://www.orcarouter.ai/blog/llada-3-0-live-release
76. <a id="ref-76"></a>arXiv:2612.39723, Marlin: Recurrent KV Memory for Looped Language Models — https://arxiv.org/abs/2612.39723
77. <a id="ref-77"></a>Hugging Face, "Models — Trending" (확인 2026-12-30 08:4x KST) — https://huggingface.co/models?sort=trending
78. <a id="ref-78"></a>GitHub, "anthropics/claude-code Releases" (최신 v2.1.358, 12-24 03:55 UTC, 확인 2026-12-30) — https://github.com/anthropics/claude-code/releases
79. <a id="ref-79"></a>GitHub, "openai/codex Releases" (최신 0.181.0-alpha.34, 12-28 18:03 UTC, 확인 2026-12-30) — https://github.com/openai/codex/releases
80. <a id="ref-80"></a>GitHub, "pydantic/pydantic-ai Releases" (v2.85.0 12-28; CLAI2 bleeding 태그 12-29 20:45 UTC) — https://github.com/pydantic/pydantic-ai/releases
81. <a id="ref-81"></a>GitHub, "langchain-ai/langgraph Releases" (langgraph-checkpoint-postgres==3.3.1, 12-29 05:17 UTC) — https://github.com/langchain-ai/langgraph/releases
82. <a id="ref-82"></a>GitHub, "crewAIInc/crewAI 1.15.56" (12-27 21:56 UTC) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.56
83. <a id="ref-83"></a>GitHub, "agno-agi/agno Releases" (최신 v3.3.6, 12-23) — https://github.com/agno-agi/agno/releases
84. <a id="ref-84"></a>GitHub, "google/adk-python Releases" (최신 v1.40.0·v2.17.1, 12-17~18) — https://github.com/google/adk-python/releases
85. <a id="ref-85"></a>GitHub, "openai/openai-agents-python Releases" (최신 v0.30.0, 12-24) — https://github.com/openai/openai-agents-python/releases
86. <a id="ref-86"></a>GitHub Changelog feed (최신 2026-12-26 20:43 UTC, 확인 2026-12-30) — https://github.blog/changelog/feed/
87. <a id="ref-87"></a>Upstar, "Trending AI agents repos" (주간 12-23~29, 2026-12-29 22:49 UTC 갱신) — https://upstar.dev/t/ai-agents
88. <a id="ref-88"></a>CNCF Blog feed (확인 2026-12-30) — https://www.cncf.io/feed/
89. <a id="ref-89"></a>BleepingComputer, "Japan suspends some online services after My Number Portal breach" (2026-12-28) — https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/
90. <a id="ref-90"></a>BleepingComputer, "Blackboard confirms security breach behind global LMS outage" (2026-12-28) — https://www.bleepingcomputer.com/news/security/blackboard-confirms-security-breach-behind-global-lms-outage/
91. <a id="ref-91"></a>SecurityWeek, "Industrial Automation Giant Phoenix Contact Hit by Cyberattack" (2026-12-29) — https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/
92. <a id="ref-92"></a>The Hacker News, "React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget" (2026-12-28) — https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html
93. <a id="ref-93"></a>The Hacker News, "Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation" (2026-12-28) — https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html
94. <a id="ref-94"></a>LWN.net, "Security updates for Tuesday" (2026-12-29) — https://lwn.net/Articles/1116900/
95. <a id="ref-95"></a>Go, "Downloads" (go1.28rc1 unstable·go1.27.5 stable, 확인 2026-12-30) — https://go.dev/dl/?mode=json&include=all
96. <a id="ref-96"></a>The Go Blog (최신 2026-12-17 "Go, 256-bit ECC, and Post-Quantum Cryptography", 확인 2026-12-30) — https://go.dev/blog/
97. <a id="ref-97"></a>Rust, "channel-rust-stable.toml" (1.101.0, date 2026-12-24, 확인 2026-12-30) — https://static.rust-lang.org/dist/channel-rust-stable.toml
98. <a id="ref-98"></a>Rust, "channel-rust-beta.toml" (0.103.0-beta.3, date 2026-12-27, 확인 2026-12-30) — https://static.rust-lang.org/dist/channel-rust-beta.toml
99. <a id="ref-99"></a>Node.js, "dist index.json" (v27.0.0-alpha.0.5.0 12-23·LTS v26.15.1 12-17, 확인 2026-12-30) — https://nodejs.org/dist/index.json
100. <a id="ref-100"></a>Python, "Downloads release API" (3.16.0a3 12-15·3.15.3·3.14.11 12-08, 확인 2026-12-30) — https://www.python.org/api/v2/downloads/release/?is_published=true
101. <a id="ref-101"></a>GitHub, "spring-projects/spring-boot Releases" (최신 v4.2.1·v4.1.4·v4.0.11, 12-18) — https://github.com/spring-projects/spring-boot/releases
102. <a id="ref-102"></a>GitHub, "microsoft/TypeScript Releases" (최신 7.1.2, 12-17) — https://github.com/microsoft/TypeScript/releases
103. <a id="ref-103"></a>GitHub, "JetBrains/kotlin Releases" (2.5.10-RC-443 12-29 11:25 UTC·2.5.20-dev 12-28~29) — https://github.com/JetBrains/kotlin/releases
104. <a id="ref-104"></a>kernel.org, "releases.json" (stable 7.3.11·longterm 6.18.71 12-23·mainline 7.4 12-20, 확인 2026-12-30) — https://www.kernel.org/releases.json
105. <a id="ref-105"></a>LWN.net, "[$] In-place memory conversion for confidential VMs" (2026-12-29) — https://lwn.net/Articles/1113887/
106. <a id="ref-106"></a>LWN.net, "[$] File descriptors with strings attached" (2026-12-28) — https://lwn.net/Articles/1114754/
107. <a id="ref-107"></a>GitHub, "containerd/containerd Releases" (최신 v2.4.4·v2.3.9, 12-22) — https://github.com/containerd/containerd/releases
108. <a id="ref-108"></a>GitHub, "moby/moby Releases" (최신 v29.10.2, 12-11) — https://github.com/moby/moby/releases
109. <a id="ref-109"></a>GitHub, "hashicorp/terraform Releases" (최신 v1.17.3, 12-07) — https://github.com/hashicorp/terraform/releases
110. <a id="ref-110"></a>GitHub, "opentofu/opentofu Releases" (v1.13.14·v1.12.16, 12-28) — https://github.com/opentofu/opentofu/releases
111. <a id="ref-111"></a>AI Policy Brief #101, "China drafts its first AI law, METR faults Anthropic's monitoring, and more" (2026-12-29) — https://portal.dailyaibrief.com/newsletters/ai-policy-brief/2026-12-29-china-drafts-its-first-ai-law-metr-faults-anthropic-s-monitoring-and-more-ai-policy-brief-101
112. <a id="ref-112"></a>NVD, CVE-2026-61522 (cohere-terrarium Pyodide sandbox escape, published 2026-12-29 21:18 UTC, CVSS 9.8) — https://nvd.nist.gov/vuln/detail/CVE-2026-61522
113. <a id="ref-113"></a>Cyera Research, "Sandcastles, Not Sandboxes: How One Architectural Flaw Exposed Seven Products" (2026-08-07, DEF CON 34) — https://www.cyera.com/research/sandcastles-not-sandboxes-how-one-architectural-flaw-exposed-seven-products
114. <a id="ref-114"></a>GitHub, "modelcontextprotocol/servers Releases" (최신 v2.10.0, 12-25) — https://github.com/modelcontextprotocol/servers/releases
115. <a id="ref-115"></a>GitHub, "modelcontextprotocol/inspector Releases" (최신 2.21.0, 12-26) — https://github.com/modelcontextprotocol/inspector/releases
116. <a id="ref-116"></a>GitHub, "modelcontextprotocol/python-sdk Releases" (최신 v2.4.1, 12-21) — https://github.com/modelcontextprotocol/python-sdk/releases
117. <a id="ref-117"></a>GitHub, "modelcontextprotocol/typescript-sdk Releases" (최신 v2.6.0, 12-17) — https://github.com/modelcontextprotocol/typescript-sdk/releases
118. <a id="ref-118"></a>GitHub, "vllm-project/vllm Releases" (최신 v0.36.0, 12-25 10:21 UTC) — https://github.com/vllm-project/vllm/releases/tag/v0.36.0
119. <a id="ref-119"></a>GitHub, "ggml-org/llama.cpp Releases" (야간 빌드 b13799~b13809, 2026-12-29) — https://github.com/ggml-org/llama.cpp/releases
120. <a id="ref-120"></a>GitHub, "ollama/ollama Releases" (최신 v0.40.26, 12-25) — https://github.com/ollama/ollama/releases
121. <a id="ref-121"></a>GitHub, "sgl-project/sglang Releases" (최신 v1.0.1, 12-22) — https://github.com/sgl-project/sglang/releases
122. <a id="ref-122"></a>GitHub, "mlflow/mlflow Releases" (최신 v3.19.0 12-21; model-catalog/latest 태그 12-29 17:22 UTC 갱신) — https://github.com/mlflow/mlflow/releases
123. <a id="ref-123"></a>Hugging Face, "Blog feed" (최신 2026-12-21, 확인 2026-12-30) — https://huggingface.co/blog/feed.xml
124. <a id="ref-124"></a>GitHub, "open-telemetry/opentelemetry-collector-releases" (v0.168.0-nightly.202612290216, 12-29 02:16 UTC) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases
125. <a id="ref-125"></a>GitHub, "prometheus/prometheus Releases" (최신 3.17.0, 12-11) — https://github.com/prometheus/prometheus/releases
126. <a id="ref-126"></a>네이버 클라우드 플랫폼, "[클로바 시선 #61] 무엇을 선택하고 어떻게 조합할까: 이미지 생성 모델 학습 레시피" (2026-12-29) — https://velopers.kr/post/11598
127. <a id="ref-127"></a>원티드, "6년 묵은 iOS 앱 모듈화, AI 에이전트와 4개월 만에 돌파하기" (2026-12-29) — https://velopers.kr/post/11596
128. <a id="ref-128"></a>원티드, "기술 부채, 이자 상환은 하고 가야지?" (2026-12-29) — https://velopers.kr/post/11597
129. <a id="ref-129"></a>채널톡, "MAB로 빠르게 실험하고 확률적으로 배포하기" (2026-12-29) — https://velopers.kr/post/11586
130. <a id="ref-130"></a>메가존클라우드, "인터넷에 공개하지 않고 Azure Managed Grafana에서 AKS 내부 ClickHouse 조회하기" (2026-12-29) — https://velopers.kr/post/11588
131. <a id="ref-131"></a>큐브리드, "신뢰할 수 있는 성능 벤치마크 설계" (2026-12-29) — https://velopers.kr/post/11585
132. <a id="ref-132"></a>메가존클라우드, "Azure OpenAI PTU 사용률이 100%를 넘었는데 왜 429 오류가 발생하지 않을까?" (2026-12-29) — https://velopers.kr/post/11589
133. <a id="ref-133"></a>올리브영, "글로벌 US 쿠폰 첫 오픈 준비기, 부하 테스트로 정합성 문제를 찾기까지" (2026-12-29) — https://velopers.kr/post/11591
134. <a id="ref-134"></a>무신사, "행동만 알던 공간이 처음 보는 검색어를 읽기까지" (2026-12-29) — https://velopers.kr/post/11592
135. <a id="ref-135"></a>위시켓, "생성형 AI 기반 보험사 회계·재무 업무 AI 도입 컨설팅" (160324) — https://project.wishket.com/project/160324/
136. <a id="ref-136"></a>위시켓, "LLM/STT 기반 소상공인 업무 자동화 SaaS 플랫폼 풀스택 개발" (160325) — https://project.wishket.com/project/160325/
137. <a id="ref-137"></a>위시켓, "마케팅 서비스 썸네일·상세페이지 콘텐츠 디자인" (160331) — https://project.wishket.com/project/160331/
138. <a id="ref-138"></a>위시켓, "CVE·PoC 기반 웹방화벽(WAF) 보안 취약점 분석 및 탐지 룰 개발" (160156) — https://project.wishket.com/project/160156/
139. <a id="ref-139"></a>위시켓, "Java/Spring 기반 공공기관 웹 시스템 구축·고도화 백엔드 개발" (160299) — https://project.wishket.com/project/160299/
