---
layout: post
title: "데일리 AI·Kubernetes·프리랜서 브리핑 — 2026-12-28"
date: 2026-12-28 08:15:00 +0900
categories: [AI, Kubernetes, Cloud, Freelance]
tags: [AI, DeepMind, Gemini, cryptanalysis, post-quantum, OpenAI, BSD, Lean, inclusionAI, Uni-Merge, Qwen4, SK-hynix, HBM4E, 모두의-AI, 시사저널, Anthropic, China-AI-Law, LA-Times, Singapore, AOF, ARTEX, Blackboard, Mistral, Vibe, Samsung, FreakHosting, Easypanel, NVD, KEV, PaperCut, CrewAI, Codex, Claude-Code, Langfuse, MCP, Registry, GCP, Rust, Kubernetes, CNCF, Wishket, Superintelligence-1, Paribu]
---

2026-12-27(KST) 일요일과 12-28 아침 사이에 나온 1차 출처를 정리했습니다. **오늘의 주제는 "AI가 암호와 수학의 벽을 밀어붙이는 속도, 그리고 그 앞에 세워진 가드레일"입니다.** Google DeepMind가 12-27 **Gemini Carbon·Neon에서 널리 쓰이는 암호를 깨는 요청을 거부하는 cryptanalysis 가드레일**을 배포하기 시작했고, 같은 날 OpenAI는 **모든 수체 위 아벨다양체에 대한 Birch–Swinnerton-Dyer(BSD) 공식(full/strong form)**을 주장하는 원고 8편과 Lean 형식화를 `openai/math` PR #11로 공개했습니다(12-19 rank 증명 뒤 6일 만, 20,964개 파일·약 428만 줄 추가). MIT·워털루의 독립 Lean 검증은 12-27 밤 기준 아직 진행 중(70/88 통과)입니다. 보안에서는 싱가포르 경찰·CSA가 12-27 **최근 침해에 ARTEX·CyberStrikeAI·Cairn 같은 에이전트형 공격 프레임워크(AOF)**가 쓰였다고 공동 발표했고, **Blackboard는 무단 접근을 확인**하며 복구 개시 후 24~36시간이 걸린다고 밝혔습니다. **Mistral AI의 Vibe 샌드박스 침해**와 **삼성전자 협력사 저장소에서 훔친 인증서로 업무 클라우드에 침입한 1,625건 유출**도 12-27에 드러났습니다. 산업 쪽은 **SK하이닉스가 HBM4E 8단 32GB를 업계 처음으로 조기 양산**에 들어갔고, **시사저널이 '모두의 AI' 에이닷올의 이미지 생성에 미국 OpenAI GPT 모델이 쓰이고 사진 파일이 미국으로 전송된다**고 단독 보도했습니다. 오픈 웨이트는 **Ant inclusionAI의 Uni-Merge-Qwen4-35B-A3B-10in1**(10개 전문 모델을 재학습 없이 합친 57B)이 새로 올라왔고, 에이전트는 **Codex 0.181.0 알파가 하루에 9개(.24~.32)**, **CrewAI 1.15.56**, **Langfuse v4.106.0**이 나왔습니다. CISA KEV는 1,867건 그대로(추가 없음), NVD 12-27 CRITICAL은 15건으로 **Easypanel 5건**과 임베디드·측정 장비(D-Link·Linksys·Tektronix)가 눈에 띕니다. 중국 전인대 상무위가 오늘(12-28)부터 나흘간 **인공지능법 초안** 첫 심의에 들어갑니다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(벤더 공식 문서, 릴리스 노트, 보안 게시판)에서 텍스트로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치나 성능 주장. 중립 제3자 검증 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 검색 결과에는 보이지만 1차 출처로 확인하지 못한 내용

## 오늘의 핵심

- **AI — Google DeepMind, Gemini cryptanalysis 가드레일 배포(12-27).** 최신 모델 **Carbon·Neon**에서 ①널리 쓰이는 암호 체계를 깨는 요청 ②암호가 기대는 경도 가정을 약화하는 요청 ③암호에 영향을 주는 계산 복잡도 클래스 간 격차를 줄이는 요청을 거부합니다. **Generative AI Prohibited Use Policy**에도 "널리 쓰이는 암호의 보안을 낮추는 용도 금지"를 명시하도록 개정. 이번 달 2일 NSA·CISA·ONCD 권고와 8개 AI·인터넷 기업 공동 성명 후속 조치입니다. PQC 마이그레이션·암호 감사·교육·증명 검증은 계속 허용, 일부 **불필요한 거부(false positive)** 가능성을 인정했습니다 [[16]](#ref-16) [[17]](#ref-17) [[18]](#ref-18).
- **AI 수학 — OpenAI, 강한 형태 BSD 공식 주장(원고 8편+Lean, 12-27 07:10 UTC 머지).** 모든 수체 위 아벨다양체에서 L-함수의 s=1 소거 차수가 Mordell–Weil rank와 같고 **선두 Taylor 계수가 BSD가 예측한 산술값**이라고 주장(Paper V·VII). 타원곡선의 RH, Artin twist 등가 BSD 차수, Sato–Tate, ℓ-독립 모노드로미 군, Sha 규정, Kato 길이 공식 등 11개 Comparator 명제. **MIT Sutherland 70/88 통과(17:27 UTC)**, **워털루 Rubinstein 18,108모듈 컴파일 0오류·Comparator 2/11·post-build 80.2%(23:21 UTC)** — 최종 검증 전입니다 [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22) [[23]](#ref-23) [[24]](#ref-24).
- **보안 — 싱가포르 경찰·CSA: 최근 침해에 ARTEX·CyberStrikeAI·Cairn 같은 AOF 사용(12-27).** 해외 거점 위협 행위자가 **AI 모델·에이전트를 보안 도구와 결합한 agentic offensive framework**로 자격증명·노출 시스템·API 취약점을 자동 탐색·악용했다고 발표. NHG Health 약 110만 명 침해(12-24 공개)가 최근 사례입니다. 용의자 신원 일부 확보, 국제 공조 중 [[56]](#ref-56) [[57]](#ref-57).
- **보안 — Blackboard "무단 접근 확인", 복구 시작 후 24~36시간(12-27 18:06 UTC).** 조사 초기 단계 완료·치료(remediation) 거의 끝, **"오늘 늦게" 복구 시작** 예고. 일부 고객은 복구 전 **설정 변경** 필요(직접 영향 고객 + 추가 고객·파트너). 12-27 18:06 UTC 기준 LMS 오프라인 약 **35시간**. 원인·공격자·개인정보 유출 여부는 미공개 [[51]](#ref-51) [[52]](#ref-52) [[53]](#ref-53).
- **보안 — Mistral AI Vibe 샌드박스 침해(12-24 통지, 12-27 보도) · 삼성전자 협력사 인증서로 클라우드 침입(1,625건, 한겨레 12-27 단독).** Mistral은 **11-03~04 생성돼 침입 당시 활성 상태였던 소수 Vibe 샌드박스**에 제3자 무단 접근 확인 — GitHub 저장소 소스코드, Vibe 업로드 파일, 세션 내용·이력이 복사됐을 수 있으며 무엇이 복사됐는지는 확인 불가. 삼성은 DS부문 외부 협력사 **소스코드 저장소 해킹으로 탈취한 인증서**가 계정 인증을 통과해 문서공유 플랫폼→클라우드 파일 다운로드(12-06~08 약 53시간). 유출은 **1,625건**(휴대폰 975·회사 전화 642 등), 개인정보위가 12-23 조사 착수 [[60]](#ref-60) [[61]](#ref-61) [[62]](#ref-62) [[63]](#ref-63) [[64]](#ref-64).
- **보안 — KEV 1,867건 그대로(추가 없음) · NVD 12-27 CRITICAL 15건(Easypanel 5건·D-Link·Linksys·Tektronix 10.0) · PaperCut 패치는 오늘 23:00 UTC(12-29 08:00 KST).** 다음 KEV 마감은 **12-30** Chromium·Adobe Experience Manager·Grafana·Liferay 4건. Easypanel은 5건(컨테이너 셸·tRPC·serviceLogs·upload-code·WordPress tRPC) 모두 공개 익스플로잇, 벤더 무응답. PaperCut NG/MF **26.0.8·25.0.15**가 오늘 23:00 UTC 공개 예정 [[49]](#ref-49) [[50]](#ref-50) [[67]](#ref-67).
- **AI 산업 — inclusionAI Uni-Merge(12-27 01:32 UTC): 10개 Qwen4 전문가를 재학습 없이 합친 57B MoE, Apache 2.0.** 부모 Qwen4-35B-A3B 대비 SecEval 60.6→**78.0**, C-Eval 59.8→**76.1**, CTI-MCQ 63.0→**74.4**, HumanEval+ 87.8→**90.9**(전부 자체 신고). BF16 105.9GiB, Q4_K_M 41.10GiB. 합병 툴킷 Uni-Merge(Apache 2.0)도 공개 [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4).
- **국내 — SK하이닉스 HBM4E 8단 32GB 업계 첫 조기 양산(12-27) · '모두의 AI' 에이닷올 이미지 생성에 OpenAI GPT 사용(시사저널 단독) · 내년 2,500억 예산·에이전트 실증(전자신문).** HBM4E는 핀당 **16Gbps+**, 전력 효율 **+20%**(vs HBM4), 32Gb 1c D램·12nm 베이스 다이·Advanced MR-MUF. 시사저널은 에이닷올이 그린 이미지에서 OpenAI **gpt-image-2.6-flare** 흔적을 확인, 개인정보 처리방침에만 MS Azure OpenAI 전송·7일 내 삭제 명시. SKT "안정성 검증된 외부 모델 일부 활용". 정부는 2027년 모두의 AI에 **2,500억 원**(GPU 사용료 1,700억·서비스 개발 300억·대국민 특화 500억) 편성 [[6]](#ref-6) [[7]](#ref-7) [[9]](#ref-9) [[10]](#ref-10) [[11]](#ref-11).
- **에이전트 — Codex 0.181.0 알파 .24~.32 하루 9개 · 3차 홀리데이 리셋(4pm PST 12-27=09:00 KST 오늘) · CrewAI 1.15.56 · Langfuse v4.106.0.** Codex 정식은 아직 **0.180.0**(12-23). Tibo는 12-26 2차 리셋이 Plus에서 막혔다가 완료됐다며 **12-27 4pm PST까지 3차 리셋** 예고 — 대상 플랜·한도 종류는 미명시. CrewAI는 LLM 모델별 설정·`create_model_from_schema` 강화·Selenium 쿠키 범위 수정. Langfuse는 세션 규칙 매칭·OTel 세션 ID 반환 추가 [[32]](#ref-32) [[34]](#ref-34) [[40]](#ref-40) [[101]](#ref-101).
- **Kubernetes·CSP — K8s·CNCF 신규 없음, AWS·Azure 신규 없음, GCP는 12-26 항목 1건.** GCP는 Gemini Enterprise Agent Platform에서 `x-goog-request-id` 응답 헤더 정식 GA(오류 전 첫 청크까지 동일 ID). GKE 노트는 12-23 최신 [[45]](#ref-45) [[47]](#ref-47) [[74]](#ref-74) [[75]](#ref-75).
- **정책 — 중국 전인대 상무위, 오늘(12-28)부터 인공지능법 초안 첫 심의 · 미국 하원 캘리포니아 의원들 연방 AI 안전 입법 주도(LA Times 12-27).** 119대 의회 AI 안전 법안 65건 중 통과는 1건(성적 딥페이크). 뉴욕시 시의회 청문회 12-29, 뉴욕주 RAISE Act 2027-01-01 시행 [[26]](#ref-26) [[27]](#ref-27) [[28]](#ref-28).

---

## 1. AI & ML (Uni-Merge-Qwen4-35B-A3B · SK하이닉스 HBM4E 8단 양산 · '모두의 AI' 3건 · Superintelligence 1 · 특집 8: DeepMind·OpenAI BSD)

**inclusionAI(Ant) — Uni-Merge-Qwen4-35B-A3B-General-10in1(12-27 01:32 UTC, 10:32 KST)** [사실·벤더 주장] [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4)

| 항목 | 내용 |
| --- | --- |
| 무엇 | Qwen4-35B-A3B 기반 **57B(56.82B) 희소 MoE** 합병 체크포인트. **10개 Apache-2.0 전문 모델**(BF16 풀 파인튜닝 3개 + LoRA·어댑터 7개, 예: ukisai/Swift-Qwen4-35B-A3B, bottlecapai/ThinkingCap-Qwen4-35B-A3B, inclusionAI/Agent-Venus-35BA3B)을 **재학습 0·추론 오버헤드 0**으로 융합. 방법론 **CalibFlow**(base-anchored zero-init sparse-MoE hybrid merging) |
| 구조 | 40 히든 레이어, 256 전문가. HF safetensors 56,823,261,843 파라미터(=Qwen4-35B-A3B와 동일). 비전 타워(mmproj-F16 857.6MiB) 유지 |
| 크기·포맷 | BF16 **105.9GiB**(12배치), 공식 imatrix 양자화 Q8_0 55.33GiB·**Q4_K_M 41.10GiB**(+0.35% PPL). 카드 주장: `-ot 'per_layer_token_embd\\.weight=CPU'`로 24GB GPU·Apple Silicon에서 Q4_K_M 구동 가능(측정 아님) |
| 컨텍스트 | config 1,048,576 포지션. 단, 카드의 llama.cpp·vLLM 예제는 **32,768 토큰**에서 실행 — 장기 컨텍스트는 측정되지 않음 |
| 점수(자체, base 대비) | SecEval 60.60→**78.00**(+17.4), C-Eval 59.81→**76.08**, CTI-MCQ 63.00→**74.40**, IFEval 76.34→**81.70**, MATH-500 79.60→**83.00**, HumanEval+ 87.80→**90.85**; LiveCodeBench 50.9(+2.9), BFCL-v3 86.3(+2.0), MMMU 77.8(+1.0). **제3자 재현 없음** |
| 툴킷·형제 | **Uni-Merge 툴킷**(Apache-2.0): 기존 병합 베이스라인 17개 + CalibFlow·CADS-Flow·ModuleFit, **MergeBench-VL**, Auto-Merge Agent. Qwen3.5 0.8B~9B 형제(전문가 10~16개, 12-22~24)는 OCRia-1 포함 탓에 **전년 매출 $2M 초과 기업 상업 이용 제한**(수정 OpenRAIL-M류). 논문 arXiv 2612.38977 |

- [추론] 합병(merge)은 새 학습 비용 없이 **여러 도메인 능력을 1개 가중치로 접는 가장 싼 방법**입니다. 다만 대부분의 점수가 **자기 체크리스트·자기 평가**이고 1M 컨텍스트는 설정값만 있어, 에이전트 백본으로 쓰기 전에 본인 업무 과제(툴 호출·긴 컨텍스트)에서 32K 이상 동작과 양자화 손실을 직접 재야 합니다.

**SK하이닉스 — HBM4E 8단 32GB 개발 완료·업계 첫 조기 양산(12-27 09:08 KST)** [사실·벤더 발표] [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8)

- **8단 32GB HBM4E**(32Gb D램 8개 적층) 양산 개시. 지난 6월 12단 48GB 샘플을 공급한 뒤, 고객 요구가 **8단 32GB 중심**으로 재편돼 양산 시점을 당초(2027년 초)보다 앞당겼습니다.
- 성능: 핀당 **16Gbps 이상**, 전력 효율 **HBM4 대비 20% 이상 개선**. 공정: 10나노급 6세대(1c) 32Gb D램, **12nm 베이스 다이**(TSMC 협력), **Advanced MR-MUF** 패키징.
- 김주선 AI인프라 총괄(CMO): "검증용 양산 제품을 다수 글로벌 고객사에 제공하고 고객별 시스템 최적화를 본격화". 차선용 개발 총괄: 요소 기술 경쟁력을 높여 최적화.
- [추론] 12단보다 **8단을 먼저** 양산하는 것은 고객(엔비디아 차세대 '베라 루빈 울트라' 관련 보도)이 HBM 용량보다 **GPU 대수 확대**를 택한 흐름과 맞물립니다. 메모리 증량 없이 모델을 띄우는 쪽(오늘의 Uni-Merge·양자화·루핑 모델)과 반대로, 하드웨어는 **용량당 단가를 낮추는 방향**으로 갑니다.

**'모두의 AI' — 12-27 보도 3건** [사실·보도] [[9]](#ref-9) [[10]](#ref-10) [[11]](#ref-11) [[12]](#ref-12) [[13]](#ref-13) [[14]](#ref-14) [[15]](#ref-15)

- **시사저널 단독(12-27 18:56 KST) — SKT '에이닷올' 이미지 생성에 OpenAI GPT.** 광화문 태극기·로봇 그림을 요청해 생성한 이미지를 OpenAI 콘텐츠 출처 확인 도구에 넣자 "OpenAI 툴로 생성" 판정 — 모델은 **gpt-image-2.6-flare**(11월 공개)·SynthID 워터마크 기반. 개인정보 처리방침 '국외 이전' 항목에 **이미지 요청 시 업로드 파일이 미국 MS(Azure OpenAI)로 전송, 7일 내 삭제**라고 적혀 있으나 홈페이지·챗봇·FAQ(138개)에는 안내 없음. SKT는 "오픈AI 모델을 가져다 쓰는 방식은 아니라는 점은 확실"이라다가 "AI가 외부 웹 검색 결과를 참고해 답변했을 가능성"이라고 설명. 과기정통부는 "공모 단계부터 외산 모델 제한적 활용을 안내, 세부 기술까지 일일이 안내하기 어렵다". 7월 공모안내서는 국산 모델 원칙 + 고난도 추론·멀티모달 등 최소 기능에 외산 허용.
- **연합뉴스(12-27 17:39 KST) — 추론 오류 개선.** '세차장 50m면 걸어가나'·'9.11 vs 9.9' 같은 오류에 대해: 유사 Q&A **102개 추가 학습**·답변 전 조건 재확인, 불필요한 검색 지시 제거·소수점 자릿수 확인, 한국 역사·문화 **상식 1천 건 추가 학습**·실시간 웹 검색 처리 용량 확대. SKT는 12-21부터 전화 대행 시 휴대전화 연락처 먼저 확인, 이달 말 서버 증설로 **분당 전화 처리 4배**; 카카오는 12-18 지도 대중교통 길찾기 연동·이달 마지막 주 '지금 실행' 기능; KT는 12-18 코드 작성 정식 지원, **12-31부터 KTX 승차권 예매·결제**.
- **전자신문(12-27 12:00) — 2027년 2,500억 원·에이전트 실증·유통.** GPU 사용료 지원 1,700억, 서비스 개발·관리·성능 개선 300억, 대국민 특화 AI 서비스 500억. 내년 초 공고 앞서 **1월 말 사업설명회**. 부처 AI 서비스 연계('AI 민생 10대 프로젝트' — 알뜰 소비정보·AI 국세상담·국가유산 해설 등), NIA·카카오 개방형 에이전트 마켓 **'비마이에이전트'**(에이전트·**MCP 기반 도구**·스킬 등록 300개 이상 → 2027년 누적 1,000개 이상)와 모두의 AI 연계 추진.
- **청와대 이해민 AI미래기획수석 — KBS '일요진단 라이브'(12-27).** "해외 최상위 모델과 비교하면 부족한 것은 맞다. 인정해야 한다", "국민 피드백으로 개선", 연말정산 기능 도입은 "완결성 때문에 조금 늦어졌다", 내년은 교육·세금 분야. 이데일리 칼럼(12-27)은 카카오 **하츠(Hearts) CBT가 12-29 시작**이라며 '멀티 AI 비서' 구도를 정리했습니다.

**그 밖** [사실·벤더 주장] [[5]](#ref-5)

- **CyberTofue 'Superintelligence 1'**(MarkTechPost 12-27): **72.9M dense** 추론 모델(v1.0 12-25·v1.1 12-26), 20B 토큰 사전학습, Apache-2.0, 2,048 컨텍스트, GGUF 50.8MB(Q4_K_M)~146.6MB. 자체 신고 GSM8K 18.95%(v1.0 17.51%), SciQ 79.40%, **MATH-500 4.00%**. 학습 코드·원시 결과 공개. 이름과 달리 크기가 아니라 **모두 공개된 소형 모델 학습 레시피**가 값어치.
- **DeepMind cryptanalysis 가드레일·OpenAI 강한 BSD·싱가포르 AOF**는 8번 [특집]에서 자세히 다룹니다.

## 2. 에이전트 프레임워크 (Codex 0.181.0-alpha.24~.32 · 3차 리셋 · CrewAI 1.15.56 · agent-orchestrator/open-code MCP 결함 · GitHub 트렌드)

**Claude Code · Agent SDK** [사실·부재] [[31]](#ref-31)

- 최신은 **v2.1.358**(12-24 03:55 UTC) 그대로, 12-25~27 신규 릴리스 없음. TypeScript SDK v0.3.358·Python SDK v0.2.205 그대로.

**OpenAI Codex — 0.181.0-alpha.24~.32(12-27 하루 9개)** [사실] [[32]](#ref-32) [[33]](#ref-33)

| 태그 | 시각(UTC) | | 태그 | 시각(UTC) |
| --- | --- | --- | --- | --- |
| 0.181.0-alpha.24 | 12-27 01:07 | | 0.181.0-alpha.29 | 12-27 09:53 |
| 0.181.0-alpha.25 | 12-27 02:52 | | 0.181.0-alpha.30 | 12-27 14:15 |
| 0.181.0-alpha.26 | 12-27 04:49 | | 0.181.0-alpha.31 | 12-27 18:40 |
| 0.181.0-alpha.27 | 12-27 06:27 | | 0.181.0-alpha.32 | 12-27 20:21 |
| 0.181.0-alpha.28 | 12-27 08:18 | | | |

- 릴리스 본문은 모두 "Release 0.181.0-alpha.N" 한 줄 **[미확인: 변경 내역]**. **0.181.0 정식은 아직 없고** 최신 정식은 **0.180.0**(12-23 01:47 UTC).
- **홀리데이 리셋 3차**: Tibo(Thibault Sottiaux)가 12-27 01:21 UTC "Plus reset got a bit stuck, but done now. Tomorrow there is another one... Lands by 4pm PST" — 2차 리셋(12-26 22:21 UTC "It is time")은 **Plus에서 지연 후 완료**, 3차는 **12-27 16:00 PST = 12-28 00:00 UTC = 09:00 KST**까지 예고. 12-28 08:15 KST 기준 **실제 반영 여부 [미확인]**. 대상 플랜·5시간/주간 한도 중 무엇이 초기화되는지는 이번에도 명시 없음. "며칠 매일 리셋" 언급([[12-27 글]])은 날짜 확정 아님 [[40]](#ref-40) [[41]](#ref-41).

**CrewAI 1.15.56(12-27 21:56 UTC)** [사실] [[34]](#ref-34)

- 기능: LLM 목록 항목 아래 **모델 노트**, LLM 객체에서 **모델별 개별 설정**.
- 수정: 배포 점검 중 프로젝트 파일이 **NumPy 등 라이브러리를 대체하던 문제**, **`create_model_from_schema`를 신뢰하지 않는 스키마에 대해 강화**, **`SeleniumScrapingTool`이 쿠키를 자기 사이트에만 전송**, 계획된 채팅 턴이 도구 결과를 보존해 앞선 결과를 활용.
- 그 밖 프레임워크 [사실·부재] [[35]](#ref-35) [[36]](#ref-36) [[37]](#ref-37) [[38]](#ref-38) [[39]](#ref-39): **Agno v3.3.6**(12-23), **Pydantic AI v2.84.0**(12-22), **LangGraph 1.3.6**(12-22), **ADK Python v1.40.0·v2.17.1**(12-17~18), **OpenAI Agents SDK v0.30.0**(12-24) 그대로.
- **GitHub Changelog** [사실·부재] [[42]](#ref-42): 최신은 12-26 20:43 UTC "Secret scanning adds Anthropic and Baseten detectors"([[12-27 글]]) 그대로. 12-27 신규 항목 없음.

**에이전트 도구 자체의 결함 두 건(NVD 12-27)** [사실] [[50]](#ref-50)

- **OrchestratorInc agent-orchestrator ≤0.14.5 — CVE-2026-160196(CVSS 9.6)**: `backend/internal/httpd/terminal_mux.go`의 `terminalMuxHandler` **권한 검사 누락**(Terminal Mux WebSocket)으로 원격 조작 가능. 공개 익스플로잇, **0.14.6**에서 수정(패치 `b087ce79`).
- **OpenCOOP opencode-plugin <1.15.0 — CVE-2026-160567(CVSS 9.1)**: host 모드에서 인증 없이 `/mcp`·`/sse`·`/messages`로 **MCP 도구 호출을 원격 실행**. `read_file`·`write_file`로 작업공간 파일 읽기·덮어쓰기, `/ui/api`로 설정 읽기·팀 초대 생성 가능. 0.0.0.0 리스너나 공개 터널에 도달 가능한 경우가 조건.
- [추론] 둘 다 "**에이전트를 원격으로 다루는 웹소켓/HTTP 엔드포인트에 인증이 없다**"는 같은 유형입니다. 이런 도구를 공개 터널로 노출했다면 **지금 버전을 확인하고 리스너를 사설망·VPN 뒤로** 옮기는 게 우선입니다.

**GitHub 트렌드(12-27, 제3자 집계)** [사실·제3자 집계] [[43]](#ref-43) [[44]](#ref-44)

- 주간(12-21~27) 에이전트 저장소: **NVIDIA/NOCA**(Open Computer Agent) +10,814★, **PycKamil/skyfall**(로컬 macOS computer-use) +3,153★, **pingdotgg/t3os** +1,608★, **future-agi/omega** +4,336★. 일간 12-27은 **Thysrael/Horizon**, **0x0funky/agent-sprite-forge**, **Panniantong/Agent-Reach**, **sergebulaev/linkedin-skills**, **opendatalab/MinerU**, **googlecolab/colab-mcp**(+37★) 등. 순위는 품질 보증이 아니며 스타 급증 항목엔 홍보·도배도 섞입니다.

## 3. Kubernetes (신규 없음 — 블로그 12-23 · v1.38.0 · CNCF 12-25 · GKE 12-23)

**Kubernetes 공식** [사실·부재] [[45]](#ref-45) [[46]](#ref-46) [[47]](#ref-47) [[48]](#ref-48)

- 공식 블로그 최신은 **12-23 "Kubernetes v1.38: Per-Pod PID Limits in Alpha"** 그대로(12-24~27 신규 없음). 최신 버전 **v1.38.0**(12-16) 그대로. CNCF 블로그도 **12-25** 두 편(서명 알고리즘 은퇴 시점·OTel 메시지 브로커)이 최신. GKE 릴리스 노트도 **December 23, 2026**가 최신.
- [추론] 연말 일요일이라 클러스터 쪽은 조용합니다. 내일(12-29)부터 연말 업데이트와 1월 KubeCon 준비 소식이 다시 올라올 시점입니다.

## 4. 보안 (KEV 1,867 그대로 · NVD 12-27 CRITICAL 15건 · Blackboard 무단 접근 확인 · 싱가포르 AOF · Mistral·삼성·FreakHosting·Plusnet·Jio·Triple Whale·Vagaro · PaperCut D-0)

**CISA KEV — 추가 없음, 1,867건 그대로** [사실] [[49]](#ref-49)

- 12-28 08:20 KST(12-27 23:20 UTC) 피드 기준 `catalogVersion 2026.12.23`, `count` **1,867**, `dateReleased` 2026-12-23T17:48:01Z 그대로. 최근 등재는 12-23 Quantum CatDV 2건·Six Apart Movable Type 2건. **다음 마감은 12-30** Chromium CVE-2024-3157·Adobe Experience Manager CVE-2025-54249·Grafana CVE-2025-4123·Liferay CVE-2024-25608 4건, 2027-01-01 Acronis 2건.

**NVD CRITICAL 15건(2026-12-27 00:00~24:00 UTC)** [사실] [[50]](#ref-50)

| CVE | 제품 | 내용 | CVSS |
| --- | --- | --- | --- |
| **CVE-2026-160176** | D-Link DCS-6501LH 3.03.02 | `mydlink_set_hostname`(aoni_ipc) OS 명령 주입, 원격·공개 익스플로잇 | 10.0 |
| **CVE-2026-160317** | Tektronix Series DPO ≤2.24.4/2.26.13/2.28.19 | SetSFPAdapterInfo 데몬 OS 명령 주입, 수정 **2.30.14** | 10.0 |
| **CVE-2026-160180** | Linksys E5600 1.1.0.26 | mod_session 부적절한 인증, 원격 | 10.0 |
| **CVE-2026-160185** | HestiaCP ≤1.10.5 | `/bin/v-change-web-domain-ftp-path` ftp_path OS 명령 주입, 수정 **1.10.6** | 9.9 |
| **CVE-2026-160307** | Easypanel ≤2.30.0 | `/ws/containerShell` 권한 검사 누락 | 9.9 |
| **CVE-2026-160308** | Easypanel ≤2.32.0 | tRPC `projects.getDockerContainers` 권한 검사 누락 | 9.9 |
| **CVE-2026-160309** | Easypanel ≤2.32.0 | `/ws/serviceLogs` composeInternalService OS 명령 주입 | 9.9 |
| **CVE-2026-160310** | Easypanel ≤2.32.0 | `/api/upload-code` serviceName 경로 순회 | 9.9 |
| **CVE-2026-160325** | Easypanel ≤2.32.0 | tRPC `services.wordpress.*`(activatePlugin·createUser·optionAdd·installPlugin) OS 명령 주입, 수정 **2.32.2** | 9.9 |
| **CVE-2026-160551** | SadFile ≤2.0 | `islogin()` 실행 후 리다이렉트(EAR) 인증 우회 → 스토리지 키 조회·관리자 비번 변경·파일 삭제 | 9.8 |
| **CVE-2026-160555** | brook-web ≤1.1 | `/api/addport` username·password → `os.system()` OS 명령 주입(무인증) | 9.8 |
| **CVE-2026-160196** | OrchestratorInc agent-orchestrator ≤0.14.5 | terminalMuxHandler 권한 검사 누락(에이전트 WebSocket), 수정 **0.14.6** | 9.6 |
| **CVE-2026-160242** | GoYourLife GOLiFE CARE X 2.02.05 | BLE 펌웨어 명령 핸들러 OOB write(근거리 네트워크), 지원 종료 제품 | 9.6 |
| **CVE-2026-160556** | omxremote ≤0.2.0 | `httpRemoveFile()` 경로 순회로 미디어 밖 파일 재귀 삭제(`/remove`) | 9.1 |
| **CVE-2026-160567** | OpenCOOP opencode-plugin <1.15.0 | host 모드 무인증 **MCP 도구 호출**(`/mcp`·`/sse`·`/messages`) → read_file/write_file | 9.1 |

- [추론] 12-27은 **Easypanel 한 제품에서 5건**이 몰렸습니다(전부 공개 익스플로잇, "벤더에 조기 연락했으나 무응답"이라고 NVD 기록). 셀프호스팅 PaaS를 인터넷에 열어둔 경우 즉시 업데이트·접근 제한이 필요합니다. D-Link·Linksys·Tektronix·GOLiFE는 **원격 펌웨어·장비**라 패치가 늦어지는 자리입니다.

**Blackboard — "무단 접근" 확인, 복구 시작 후 24~36시간(12-27)** [사실] [[51]](#ref-51) [[52]](#ref-52) [[53]](#ref-53) [[54]](#ref-54) [[55]](#ref-55)

- 12-27 13:06 EST(18:06 UTC = 12-28 03:06 KST) 상태 업데이트: 조사 초기 단계 완료, 복구 개시에 필요한 **치료 단계 거의 완료**, **"오늘 늦게" 복구 시작** 예정. 시작 후 **대부분 고객 24~36시간 내** 복구(정확한 시작 시각은 미명시).
- 표현 변화: 12-26 "예방 조치로 오프라인" → 12-27 **"unauthorized access(무단 접근)"**를 제한하기 위해 오프라인이 도움이 됐다고 밝힘(영향 파악·취약점 치료·직접 영향 고객 통지). **영향 고객은 "LMS 고객의 일부 고립된 집합"**.
- **두 부류가 복구 전 설정 변경 필요**: 직접 영향 고객 + 직접 영향 없지만 설정 변경이 필요한 추가 고객·파트너. 변경 내용·규모 미공개. 12-27 18:06 UTC 기준 **LMS 오프라인 약 35시간**. 다음 업데이트에 사고 세부·더 구체적 복구 일정 예고.
- KU Leuven은 12-27 19:30(현지) "Blackboard가 복구 시작을 알렸고 대부분 24~36시간 내 복구 예상, 더 구체적 일정 없음"이라며 임시 Toledo 아카이브를 시험 기간 끝까지 유지. 개인정보 유출 여부·원인·공격자는 미공개.

**싱가포르 SPF·CSA 공동 발표 — 최근 침해에 AI 에이전트형 공격 프레임워크(AOF) 사용(12-27)** [사실·당국 발표] [[56]](#ref-56) [[57]](#ref-57) [[66]](#ref-66)

- 싱가포르 경찰(SPF)과 사이버보안청(CSA)이 12-27 공동 발표: 최근 싱가포르 조직 침해에 **AI 지원 도구, 그중에서도 agentic offensive framework(AOF)**가 쓰였고, 해외 거점 위협 행위자로 추정. 예시로 **ARTEX, CyberStrikeAI, Cairn**. 일부 공격에 연루될 수 있는 인물의 **신원을 경찰이 확보**, 해외 법집행 공조 중.
- AOF는 AI 모델·에이전트를 보안 도구와 결합해 기본·탈취 자격증명 탐색, 노출 시스템 스캔, 취약점·오설정 악용, API·설계 약점 공격, 내부 이동·데이터 추출을 자동화. **조사에서 범죄자들이 특히 ARTEX를 사용**한 것으로 확인. 노출된 자산의 자격증명·시크릿, 오설정, 인터넷 노출 앱·API를 노렸습니다.
- 권고: 원격·관리자 계정 전면 MFA, 인터넷 노출 앱에 CAPTCHA·속도 제한, 불필요한 인터넷 접근 제거·미사용 계정 삭제, 오프라인 백업, 노출 자격증명·API 키·토큰 교체, 인터넷 노출 시스템 패치 우선.
- 배경: NHG Health가 12-24 약 **110만 명** 개인정보 접근(피드백 설문 앱 경유, 의료기록은 별도 시스템)을 공개했고, 싱가포르에서 최근 MoneyMax·Koufu·Aspial 등도 침해를 신고. Straits Times는 ARTEX가 **한국 은행·일본 기업 공격**과 최근 수백 기관 표적 캠페인에도 지목됐다고 적었습니다.

**Mistral AI — Vibe 샌드박스 침해 통지(12-24 이메일, 12-27 보도)** [사실·회사 통지] [[58]](#ref-58) [[60]](#ref-60) [[61]](#ref-61)

- Mistral이 12-24 보낸 사용자 이메일: **11-03~04 생성된 소수 Vibe 샌드박스**에 미확인 제3자 무단 접근 확인. 침입 당시 **활성 상태였던** 샌드박스만 해당, 11-04 이후 Vibe에 공유된 정보는 영향 없음.
- 샌드박스는 Vibe Code·Vibe Work가 작업 동안만 쓰고 삭제하는 임시 격리 작업공간. 노출 가능 데이터: **GitHub 저장소 소스코드, Vibe 업로드 파일, Vibe 세션 내용·이력**. "어느 샌드박스에 무엇이 있었고 무엇이 복사됐는지 정확히 확인 불가". 무단 접근 차단·인프라 보안 조치 완료, 자격증명·시크릿 교체 권고.
- Mistral 문서상 Vibe Code Web 샌드박스에는 선택 저장소에 한정된 **GitHub 앱 사용자 토큰**이 기본 존재하나, 통지문은 토큰 탈취를 언급하지 않음. 통지 시점은 11-04 이후 **50일** 뒤. 공개 보안 공지 목록에는 12-27 기준 해당 건 없음 [[60]](#ref-60).

**삼성전자 — 협력사 저장소에서 훔친 인증서로 업무 클라우드 침입, 1,625건 유출(한겨레 12-27 단독)** [사실·보도] [[62]](#ref-62) [[63]](#ref-63) [[64]](#ref-64) [[73]](#ref-73)

- 한겨레가 김형연 의원실(조국혁신당)을 통해 개인정보위 자료 확인: 삼성전자 **DS(반도체) 부문 외부 협력사**가 해킹돼, 해커가 **협력사 소스코드 저장소에서 훔친 인증서**로 삼성 계정 인증을 통과 → 문서공유 플랫폼 → 클라우드 저장 파일 다운로드. 유출 기간 **12-06~08 약 53시간**, 12-09 저녁 인지, 12-11 개인정보위 등에 신고, **개인정보위 12-23 조사 착수**.
- 유출 **1,625건**: 이름+휴대폰 145, 휴대폰만 830(휴대폰 합 975), 회사 전화 642, 문의 담당자 이름 7, 계정 ID 1. 비밀번호·금융정보·반도체 설계 파일은 공개 목록에 없음. 파일 수·총량은 미공개(IT조선은 수천 건 문서·수십 GB 추정 보도, 12-11).
- 대응: 12-08 문제 계정 인증서 교체·기존 인증서 폐기, 12-09 앱 계정 실시간 모니터링, 12-10 **외부 IP 로그인 차단**, 운영용 개인키를 **사내 통제환경에서 생성·보관**하도록 지침 강화, 협력사 보안 실사·교육. 삼성은 "한국인터넷진흥원 조사 결과를 기다린다".
- [추론] 12-26 특집에서 다룬 **NemesIIS·Adoptium·PaperCut**과 같은 줄기입니다 — **공급망의 저장소 하나가 회사 인증서의 원천**이 됩니다. 협력사가 쓰는 배포·코드 저장소의 시크릿 스캔과 **인증서 발급·보관 위치를 사내 통제로** 옮기는 것이 핵심입니다.

**그 밖의 12-27 보안** [사실·보도] [[58]](#ref-58) [[59]](#ref-59) [[65]](#ref-65) [[69]](#ref-69) [[70]](#ref-70) [[71]](#ref-71) [[72]](#ref-72)

- **FreakHosting 침해(12-27 22:30 UTC 갱신)**: 전체 고객 DB가 복사 — **고객이 자기 서버·서비스에 쓰는 로그인과 비밀번호** 포함, **2단계 로그인 설정까지** 복사, 지원 티켓 1,100건 이상 열람, 해지 고객도 영향.
- **Plusnet(독일 기업 통신)**: 내부 IT 인프라 일부 접근·고객 데이터 탈취. 사업 고객 4만+ , 비밀번호·접근 정보 교체 중. "고객 시스템 침해 징후는 없다".
- **Jio Payments Bank(인도)**: 외부 소프트웨어사의 에이전트 결제 시스템을 경유해 **12-19 17분 동안 ₹3.63 crore** 이체, 약 ₹68 lakh 동결·수사 착수.
- **Triple Whale**: 비밀번호·계좌·전체 카드번호는 미접근. 비즈니스 고객 **약 1/3** 영향, 쇼퍼 연락·주문 데이터·스태프 이메일(최대 7.4만 매장). 홍콩 개인정보위는 Vita Green 고객 약 **145,472명** 추정.
- **Vagaro**: 비밀번호 복호화 키 포함 데이터 유출, **16,880,667명**.
- **Paribu(터키 거래소)**: 12-22 39건 핫월렛 출금으로 약 **$13.6M(6,718 ETH)**, 약 12분간. 경로는 제3자 보안 도구 SQL 인젝션+직원 GitHub 세션 쿠키. CEO는 "고도 AI 도구 가능성" 언급 — 회사 자체 평가, 제3자 확인 없음.
- **BESCOM(벵갈루루 전력)**: 태양광 옥상 신청 서버 LockBit 3.0 랜섬웨어 주장, 경찰 사건 접수. **라자스탄**: 랜섬웨어 의심으로 정부 웹사이트 **120개+** 오프라인. **Orlando Health**: ARTEX 공격이 IT 중단 원인임을 확인. **IPCRIME 주간(12-21~27)** 집계에는 Ivanti 클라우드 ITSM 중단·Dicker Data 57개 Microsoft 테넌트 접근·Blackboard·Kraków·룩셈부르크 토지대장·캐나다 Sault Ste. Marie·Canadian Blood Services·Guitar Center 약 437만 명·일본 2nd STREET 54,059건·Supré 32,462명 등이 정리됐습니다.
- **PaperCut NG/MF**: 12-24 예고 그대로 **26.0.8·25.0.15를 12-28 23:00 UTC(12-29 08:00 KST)** 공개 예정. 26.0.7·25.0.14도 새 릴리스 필요, 24 이하 백포트 없음. 공개 전까지 인터넷 노출 서버 차단·IoC 점검 유지. 다중 CVE 체인, CVE 번호·세부는 릴리스와 함께 공시 [[67]](#ref-67) [[68]](#ref-68).
- **RSA Authentication Manager CVE-2026-103052(CVSS 9.8)**: 12-26 CVSS 기록 — CT-KIP 웹 서비스(무인증 노출 설계)에서 **무인증 RCE**. 원인은 번들 Apache Axis 1.x(CVE-2026-90436, KEV 11-18 등재). RSA-2026-21 수정: **8.9 P4 / 8.8 P5 / 8.7 SP2 P8**(주·복제본·웹티어 전부). RSA 자체 악용 언급 없음. `SecureCyberVM`은 같은 브리핑에서 **Keycloak CVE-2026-127227(9.6·공개 익스플로잇·악용 미확인)**·**Mynaportal 약 30만 명(일본 디지털청 12-25)**도 정리 [[65]](#ref-65).

## 5. CSP (AWS·Azure 신규 없음 · GCP 12-26 `x-goog-request-id` GA · GKE 12-23)

- **AWS** [사실·부재] [[74]](#ref-74): What's New 최신은 **12-24 18:09 GMT EC2 M8a 런던 리전**·08:30 GMT RDS SQL Server CU/GDR 그대로. 피드 `lastBuildDate`는 12-27 23:03 GMT로 갱신됐으나 12-25~27 신규 항목 없음.
- **GCP** [사실] [[75]](#ref-75): 전체 릴리스 노트 최신이 **December 26, 2026**로 넘어갔습니다 — **Gemini Enterprise Agent Platform**: Gemini API `generateContent` 백엔드 응답과 `streamGenerateContent` 백엔드의 첫 청크 전 오류에 **`x-goog-request-id` HTTP 응답 헤더 정식 GA**(`responseId`와 같은 불투명 식별자, Cloud Customer Care 문의용). `streamGenerateContent`의 성공 응답·중간 오류에는 헤더가 없고 오류 전 스트림 청크에 `responseId`가 들어감. GKE 릴리스 노트는 **12-23** 최신 [[48]](#ref-48).
- **Azure** [사실·부재] [[76]](#ref-76): 피드 `lastBuildDate` **2026-12-21 17:59 UTC** 그대로. 최신 항목도 12-21 mssql-python·tedious(Node.js) 벡터 데이터 타입 GA.

## 6. 언어 (Rust beta 0.103.0-beta.3(12-27) · Node·Go·Python·Spring·TS·Kotlin 그대로)

- **Rust** [사실] [[77]](#ref-77) [[78]](#ref-78): stable 2026-12-24 **1.101.0** 그대로. beta 채널이 12-27 날짜로 **0.103.0-beta.3**(b4f2284b3, 12-22 빌드)로 갱신(직전 0.102.0 beta에서 진행). 세부 변경 내역은 릴리스 노트로 확인하지 않아 **[미확인]**.
- **그 밖 그대로** [사실·부재] [[79]](#ref-79) [[80]](#ref-80) [[81]](#ref-81) [[82]](#ref-82) [[83]](#ref-83) [[84]](#ref-84): Node.js `v27.0.0-alpha.0.5.0`(12-23)·LTS `v26.15.1`(index 최신 항목까지 동일), Go `go1.27.5`·`go1.26.12`, Python **3.16.0a3**(12-15)·3.15.3·3.14.11(12-08), Spring Boot v4.2.1·v4.1.4·v4.0.11(12-18), TypeScript 7.1.2(12-17), Kotlin 2.5.20-Beta1(12-22).
- Ruby 4.1.0은 [[12-27 글]] 참고.

## 7. 인프라 & Linux (커널·containerd·OpenTofu·Docker·Terraform 그대로)

- **Linux 커널** [사실·부재] [[85]](#ref-85): stable **7.3.11**·longterm **6.18.71**·6.12.123·6.6.166·6.1.196(12-19·12-23), mainline **7.4**(12-20) 그대로. 12-24~27 신규 없음.
- **컨테이너·IaC** [사실·부재] [[86]](#ref-86) [[87]](#ref-87) [[88]](#ref-88) [[89]](#ref-89): containerd v2.4.4·v2.3.9(12-22), OpenTofu v1.13.13·v1.12.15(12-22), Docker 29.10.2(12-10), Terraform v1.17.3(12-02) 그대로.
- **이어지는 항목**: PaperCut NG/MF 패치가 12-28 23:00 UTC(4번 섹션), GCP의 `x-goog-request-id` 헤더(5번 섹션).

## 8. [특집] "AI와 암호" — DeepMind의 선제 가드레일 · OpenAI의 강한 BSD 증명 · 싱가포르의 AOF

**세 사건을 나란히 놓으면** [사실] [[16]](#ref-16) [[20]](#ref-20) [[56]](#ref-56)

| | Google DeepMind(12-27) | OpenAI math(12-27 머지, 원고 12-25자) | Anthropic(12-21~23) |
| --- | --- | --- | --- |
| 무엇 | **Gemini cryptanalysis 가드레일** + 금지 이용 정책 개정 | **강한 BSD 공식(모든 수체 위 아벨다양체)** 원고 8편+Lean | Opus 5.6·Sonnet 5.6의 **수학·암호학 거부·5.5 폴백** |
| 방식 | 모델 레벨 차단 — 널리 쓰이는 암호 깨기, 경도 가정 약화, 복잡도 클래스 격차 축소 요청 거부 | 공개 저장소에 미검증 원고 8편(2,478쪽)·Lean 형식화·11개 Comparator 명제 | 분류기로 암호학·정수론·복잡도·양자알고리즘 등 연구 차단 |
| 근거 | NSA·CISA·ONCD 12-02 권고, 8개 AI·인터넷 기업 공동 성명, 정부·방어자 협의 | 12-19 rank 증명(48/48 Lean 검사)에 이은 6일 만의 확장 | "단일 탈옥이 인터넷 프라이버시를 깰 수 있다" |
| 현재 | Carbon·Neon부터 배포, 오거부 가능성 인정 | **독립 Lean 검증 진행 중**(MIT 70/88, 워털루 80.2%) | 수학자들 반발("대부분 수학자에게 쓸모없다") |

**구글 DeepMind — Dedicated cryptanalysis safeguards for Gemini(12-27 14:50 UTC, 23:50 KST)** [사실] [[16]](#ref-16) [[17]](#ref-17) [[18]](#ref-18) [[19]](#ref-19)

- "일부 널리 쓰이는 암호가 AI·양자컴퓨터를 쓰는 공격자에게 예전만큼 안전하지 않다"며, **최신 Gemini 모델(Carbon·Neon)에서 ①널리 쓰이는 암호 체계를 깨는 것 ②암호의 경도 가정(hardness assumption)을 약화하는 것 ③암호에 영향을 주는 방식으로 계산 복잡도 클래스 간 격차를 줄이는 것**을 막는 가드레일 배포를 시작. **Generative AI Prohibited Use Policy**도 "널리 쓰이는 암호의 보안을 낮추는 용도 금지"를 더 명시적으로 개정.
- 앞서 NSA·CISA·ONCD가 12-02 권고를 내고 8개 AI 랩·인터넷 기업이 공동 성명으로 PQC 전환 지원에 동참. DeepMind는 "방어자·미국 정부와 광범위한 논의" 후 조치.
- **허용 유지**: PQC 코드 이식, 암호 라이브러리로 소프트웨어 보호, 보안 리뷰·방어적 보안 운영, 암호학·cryptanalysis 알고리즘의 교육·교재 학습, 수학 증명 생성·검증(Signal 프로토콜의 AlphaProof Code 형식 검증 포함). "영향은 매우 구체적인 소수 요청에 제한될 것", **불필요한 거부 가능성 인정·false positive 지속 축소**. TechCrunch는 Anthropic 사례를 언급하며 "유사한 길을 간다"는 반응이 나왔다고 적었습니다.

**OpenAI — 강한 Birch–Swinnerton-Dyer(BSD) 공식, 원고 8편+Lean(PR #11, 12-27 07:10 UTC 머지)** [사실·미검증 원고] [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22) [[23]](#ref-23) [[24]](#ref-24) [[25]](#ref-25)

- `openai/math` 저장소 **PR #11**("Add December 25 mathematics manuscripts and Lean formalizations")이 12-27 07:08 UTC 생성·**07:10 UTC 머지**(merge commit `0364b3e0`, **20,964 파일, +4,280,748줄**), family **387**.
- 주장: **"number field 위 모든 abelian variety에 대해 L-함수의 s=1 소거 차수가 Mordell–Weil rank와 같고, 선두 Taylor 계수가 BSD가 예측한 산술값과 정확히 같다"**(Paper VII Theorem 1.1) — 12-19의 rank 등식(weak form)에서 **선두 계수(full/strong form)**까지. 타원곡선(ℚ)에 대해서도 별도 정리(Paper V Theorem 1.1, global minimal Weierstrass·Formal Conjectures 형식).
- 함께 실린 8편: Artin holomorphy and positive interpolation, **Synthetic arithmetic cohomology I~IV**, strong BSD over Q, BSD for abelian varieties over number fields, Artin twists and equivariant BSD. Lean 가이드가 8편·**11개 Comparator 명제** 연결. 추가 결과: ℚ 위 타원곡선의 **Riemann hypothesis**, 켤레 weight-2 eigenform의 해석적 rank 동일성, Artin twist 등가 BSD rank, **Sato–Tate 등분포**, 연결 모노드로미 군의 ℓ-독립성, 규정된 p-primary Sha 재현, Kato cyclotomic length 공식. 12-19 finiteness 논문 Proposition 18.3(p.479)의 generator count 정정(정리 자체는 불변).
- **독립 검증(진행 중)**: MIT **Andrew Sutherland** 페이지(12-27 17:27 UTC 갱신) — 11개 export 모두 제공, 검사 88개 중 **70개 통과**. `EllipticCurveRiemannHypothesis` 8/8(17:08 UTC)·`MonodromyIndependence` 8/8(16:24 UTC) 완료, 나머지 9개 running. 워털루 **Michael Rubinstein**(12-27 23:21 UTC) — **18,108 모듈 0오류 컴파일**, axioms 0, `leanchecker` 재재생 18,083/18,108, Comparator **2/11**, 커널 체커 3/6, post-build 검증 **80.2%**.
- **논문 자체의 한계 고지**: L-함수의 해석적 연속은 **s=1 근방 원판까지만**이고 전역 meromorphic continuation·함수방정식은 "일반적으로 미해결". Artin twist는 **차수만**(twisted leading coefficient 없음). Kato zeta class를 Kato 원래 class와 맞추는 비교 결과 **일부는 Lean 밖**. README는 이 모음을 "raw research data"라 부르며 일부 비형식화 결과에 "문제가 있을 수 있다"고 적었습니다. TechMeasured는 **2,478쪽** 규모, 이름 없는 내부 모델 원고·동료평가 前임을 짚었습니다.

- [추론] 오늘 세 소식을 한 줄로 꿰면 **"암호·수학의 난제를 AI가 푸는 속도가 빨라지자, 프론티어 랩이 같은 주에 서로 다른 대응을 택했다"**입니다. DeepMind는 **모델에 브레이크**를 걸었고, OpenAI는 **결과물을 전부 공개하고 Lean 검증에 맡겼으며**, Anthropic은 이미 12-21 모델에 브레이크를 걸어 수학자 반발을 샀습니다. 실무자는 ①Gemini Carbon·Neon에서 암호·정수론 관련 요청 거부가 늘 수 있음을 감안하고 ②OpenAI 논문은 **"Lean이 정리를 증명했다"와 "정리가 BSD 추측을 말한다"가 별개**라는 점을 기억해야 합니다. Sutherland 페이지도 "명제가 의도한 수학적 객체와 맞는지는 별도의 사람 과제"라고 적습니다.

**싱가포르 AOF — 왜 같은 특집에 넣나** [사실] [[56]](#ref-56) [[57]](#ref-57)

- DeepMind가 막으려는 **cryptanalysis**와 싱가포르 당국이 지목한 **ARTEX 류 AOF**는 같은 동전의 양면입니다. ARTEX는 자율 침투 테스트용으로 공개된 오픈소스·멀티에이전트 AI 프레임워크로, 자격증명·오설정·API 약점을 찾아 익스플로잇하고 내부 이동·유출까지 자동화합니다. **공격자의 속도**가 방어자의 패치 주기(PaperCut 24~48시간 내 역공학 무기화)를 앞지르는 상황에서, 모델 수준의 가드레일은 **방어 쪽에도 똑같이 걸리는 비용**이라는 점이 오늘의 딜레마입니다.

## 9. AI Safety & Alignment (중국 인공지능법 초안 첫 심의 · 미국 의회 AI 안전 입법 · DeepMind 가드레일 · 일정)

**중국 전인대 상무위 — 인공지능법 초안 첫 심의(12-28~31)** [사실·보도] [[27]](#ref-27) [[28]](#ref-28) [[29]](#ref-29) [[30]](#ref-30)

- 제14기 전국인민대표대회 상무위원회 제26차 회의가 12-28(오늘)부터 31일까지 베이징에서 열려 **국무원이 제출한 '인공지능법 초안'**을 심의합니다. 조리원 회의(12-21)에서 의제 확정, 12-24 법공위 기자회견에서 안건 확인.
- **초안 전문은 12-22 기준 비공개**. 입법법상 보통 **3차 심의** 후 표결. SCMP 인용 보도(The Star)는 12-31 또는 1월 초 **공개 의견 수렴**을 예상. 중국은 그동안 2023년 생성형 AI 서비스 임시 규정, 2025년 AI 생성 콘텐츠 표시 규정 등 분야별 규칙으로 관리해 왔고, 차분(알고리즘 추천) 규정 등이 더해짐. Secrss 집계로 10월 말까지 **1,245개 서비스**가 생성형 AI 규정에 등록.
- [추론] 첫 심의는 내용보다 **"전국 통일 입법의 출발점"**이라는 신호가 전부입니다. 중국 시장에 AI 서비스를 내거나 데이터를 보내는 기업은 공개 의견 수렴 때 조문(데이터·컴퓨팅·모델 책임)을 봐야 합니다.

**미국 — 캘리포니아 연방의원들이 AI 안전 입법 주도(LA Times 12-27)** [사실·보도] [[26]](#ref-26)

- 119대 의회에서 AI 안전 법안 **65건**이 발의됐지만 서명된 것은 성적 딥페이크 제한 1건뿐(Brennan Center 집계). 민주당은 내년 1월 연방 차원의 첫 AI 가드레일을 만들겠다고 다짐하며, 캘리포니아 의원들이 중심에 섭니다 — **Ted Lieu**(D-Torrance, 내년 민주당 코커스 회장)가 **10개 항 'AI Bill of Rights'** 작성에 참여("프론티어 AI 연구는 투명해야 하고 실질적 감독을 받아야 한다", 잠재적 위험한 **재귀적 자기개선** 규제, 독립 테스트, 지속 모니터링, 중대 보안 사고 즉시 공개), **Sam Liccardo**(D-San José)·**Zoe Lofgren**(하원 과학위원장)·당선인 **Scott Wiener**(캘리포니아 첫 AI 안전법 입안자)·**George Whitesides**(하원 AI 안전·혁신 코커스). 하원 의장 예정자 Hakeem Jeffries는 **의무적 독립 안전 테스트** 지지(Reuters 12-22).
- Lieu 의원은 민주당의 **10개 항 'AI Bill of Rights'** 작성에 참여: "프론티어 AI 연구는 투명해야 하고 실질적 감독을 받아야 한다", 잠재적 위험한 **재귀적 자기개선** 규제, 독립 테스트, 지속 모니터링, 중대 보안 문제 즉시 공개. 하원 의장 예정자 Hakeem Jeffries는 **의무적 독립 안전 테스트** 지지(Reuters 12-22).
- **일정**: 뉴욕시 시의회 청문회 **12-29**, 뉴욕주 **RAISE Act 2027-01-01 시행**. ([12-27 글] 참고.)

**이어지는 AI 안전 소식** [사실] [[16]](#ref-16) [[17]](#ref-17)

- **DeepMind 가드레일**은 8번 특집. Anthropic이 12-21 Opus 5.6·Sonnet 5.6에 건 암호학 가드레일과 수학자 반발(The Verge 12-23), Anthropic이 12-22 `crypto-notes` 저장소에 미검증 암호 연구 노트를 올린 일은 12-24 글에서 다뤘습니다.
- Anthropic의 2026년 결산 페이지 **Reflect**(Settings > Wellbeing > Reflect, Free~Ultra·메모리 켜짐)가 12-28 아침 다시 소개됐지만, 기능 자체는 11월 말 정식·12월 초 문서화된 기존 기능입니다 [[25]](#ref-25).

## 10. MCP 생태계 (Registry v1.8.45 · opencode-plugin MCP 무인증 결함 · 서버·Inspector·SDK 그대로)

**MCP Registry v1.8.45(12-27 09:48 UTC)** [사실] [[90]](#ref-90)

- 레지스트리 스윕이 **누락된 이미지 태그 재검사 우선**, Docker Hub·GHCR의 정상 형제 태그 검증 가능. 컨테이너 추천은 여전히 **미리보기 전용**, 스윕 일정·시행 규칙 변경 없음. v1.8.44(12-26)에 이은 연속 유지보수 릴리스.

**OpenCOOP opencode-plugin CVE-2026-160567(CVSS 9.1) — host 모드 MCP 무인증** [사실] [[50]](#ref-50)

- 1.15.0 이전: host 모드에서 인증 없이 `/mcp`·`/sse`·`/messages`로 **MCP 도구 호출 디스패치**. 공격자는 `read_file`·`write_file`로 작업공간 파일을 읽고 덮어쓰며, `/ui/api`로 설정을 읽거나 팀 초대를 생성. **0.0.0.0 리스너나 공개 터널에 도달할 수 있으면** 원격에서 가능.
- [추론] MCP 서버를 띄우는 도구가 늘면서 **"로컬 MCP 엔드포인트가 인증 없이 열림"**이 반복되는 패턴입니다. MCP 서버는 기본을 loopback 바인딩으로 두고, 터널·프록시 뒤에 둘 때 토큰 인증을 붙이는 게 안전합니다.

**그 밖** [사실·부재] [[91]](#ref-91) [[92]](#ref-92) [[93]](#ref-93) [[94]](#ref-94)

- reference servers **v2.10.0**(12-25), Inspector **2.21.0**(12-26)·1.0.10(12-26), Python SDK v2.4.1(12-21), TypeScript SDK v2.6.0(12-17) 그대로. 12-27은 Registry 외 신규 없음.
- GitHub 일간 트렌드에 **googlecolab/colab-mcp**(Google Colab용 MCP 서버, +37★)가 올라왔습니다 [[44]](#ref-44).

## 11. MLOps / 에이전트 운영 (vLLM v0.36.0 그대로 · llama.cpp b13735 · HF 블로그 신규 없음)

- **vLLM** [사실·부재] [[95]](#ref-95): 최신 **v0.36.0**(12-25 10:21 UTC) 그대로. 12-26~27 신규 없음. (참고: NVIDIA Dory2.0 4B의 vLLM 지원은 **PR #69214 리뷰 중** — 릴리스 전에는 브랜치 설치가 필요하다고 모델 카드가 안내.)
- **Ollama·MLflow·HF 블로그** [사실·부재] [[96]](#ref-96) [[97]](#ref-97) [[98]](#ref-98): Ollama v0.40.26(12-24), MLflow v3.19.0(12-21) 그대로. Hugging Face 블로그 피드 최신도 **12-21** "Up to 4.5x faster LFM3…" 그대로(12-22~27 신규 게시물 없음). HF 허브 일간 다이제스트(12-27)는 **llama.cpp 팀이 `ggml-org/drama-3-GGUF`(Fish Audio 35B TTS)에 파일 추가(03:55 UTC)**, Meta FAIR의 Universal Brain 카드 4건에 논문 인용 추가, Daily Papers는 주말 내내 비어 있었다고 전합니다 [[3]](#ref-3).
- **llama.cpp** [[99]](#ref-99): 야간 태그 **b13735**(12-27 17:59 UTC)까지 계속 — 일일 빌드라 변경 내역 생략. **SGLang** v1.0.1(12-22) 그대로 [[100]](#ref-100).

## 12. 에이전트 관측성 (Langfuse v4.106.0·v3.227.3 — 세션 규칙·OTel 세션 ID · 나머지 그대로)

- [사실] [[101]](#ref-101) [[102]](#ref-102): **Langfuse v4.106.0**(12-27 07:14 UTC) — ① **세션 규칙(session rules) 매칭과 세션 활동 버퍼링을 수집(ingestion) 단계로 이동** ② native에서 **OTel 세션 ID 반환**·샘플링 세션 가중치 ③ 대시보드 필터에서 Tracing 필드명 사용 ④ datasets 라우터·서비스 전략 플래그 분리, 토픽스 UI·관리 엔드포인트 등. 같은 날 **v3.227.3**(10:42 UTC)은 storage: v3에서 **유휴 S3 연결 정리**·필드 매핑 갱신·GitHub App 릴리스 수정.
- [사실·부재] [[103]](#ref-103) [[104]](#ref-104) [[105]](#ref-105): Phoenix arize-phoenix-v23.3.0(12-23), OpenTelemetry Collector v0.167.0(12-11), Prometheus 3.17.0(12-11) 그대로.
- [추론] Langfuse가 **세션 단위 활동을 수집 시점에 버퍼링하고 OTel 세션 ID를 되돌려주는** 방향은, 어제 다룬 CrewAI의 자체 OTLP 인코더와 맞물려 "세션 = 비용·품질 단위"로 관측 데이터 모델이 수렴하는 신호입니다. OTel Collector에서 span 속성 매핑을 검증해 두면 비용 집계 일관성이 유지됩니다.

## 13. 그린 컴퓨팅 (일요일 신규 없음 — PJM EL27-11 그대로 · PJM 거버넌스 경고 보도)

- **신규 없음** [사실·부재]: 12-27은 일요일로 PJM·ERCOT·FERC 관련 새 1차 문서가 없었습니다. **FERC EL27-11**(Exelon 2030/31 prompt 경매 민원)은 답변 제출(12-21) 뒤 **명령 없음**, 2027-01-31 명령 요청 기한 그대로 [[108]](#ref-108). ERCOT BSCL은 해당 고객 0곳·2027-01-13 워크숍 예정 그대로.
- **States Newsroom 보도(12-27)** [[106]](#ref-106): PJM 지역 전력난 관련 — 독립 시장감시기구 보고서가 **데이터센터발 $50억~100억**이 전력 요금에 더해질 수 있다고 추정(지난달 보고서 인용). 2029/30 용량 경매 **16.3GW 부족**(예비율 8% vs 목표 20.4%) 분석([[12-25 글]])이 이어지는 맥락입니다 [[107]](#ref-107).
- [추론] 데이터센터 전력 비용은 **용량 경매 가격 → 요금 → 데이터센터 계약 조건** 순서로 내려옵니다. FERC가 1월 말까지 EL27-11에 답해야 PJM 5월 경매의 가격·입찰자 구도가 정해집니다.

## 14. 국내 기업 기술 블로그

**12-27(일) 신규 — 없음** [사실·부재] [[109]](#ref-109)

- Velopers 최신 목록: 새 글이 없는 일요일. 최신은 **12-26 비브로스**(Snowflake DataOps·Semantic View, [[12-27 글]])이고, 그 아래로 12-24 공개분(당근마켓 Spark 2편·Event Bus, 토스증권 Capacity Engineering, NAVER D2 연말결산, SSG.COM 쿠폰, 아임웹 conntrack 등)이 그대로입니다. 12-28 날짜 행은 **쿠팡 파트너스 광고**(개발서적).
- mock.co.kr의 12-28 테크 스카우트·AI 주간 브리핑은 국내 블로그 신규가 아니라 **GitHub TrendShift·해외 보도 요약**입니다(12-28 테크 스카우트: 에이전트 도구 6개·신규 언어 'Blood' 저장소 3개, 검토 가치 14개·홍보 의심 11개) [[110]](#ref-110) [[111]](#ref-111).
- [추론] 국내 기업 블로그 신규는 평일인 화요일~수요일부터 다시 올라올 가능성이 큽니다.

## 15. Java/Spring 프리랜서 공고

**위시켓 — 12-27~28 신규 등록 없음(12-28 08:28 KST 확인)** [사실] [[112]](#ref-112)

- 첫 페이지 10건은 모두 **12-21~24 등록분** 그대로(신규 0건). 주말 동안 **지원자·관심 수**만 움직였습니다.

| ID | 공고 | 조건 | 12-28 확인 상태 |
| --- | --- | --- | --- |
| **160299** | **Java/Spring 기반 공공기관 웹 시스템 구축·고도화 백엔드 개발** | 월 **500만 원**, 90일, 2027-02-15 시작, 청주시 흥덕구, 미드 4~7년 차, 기간제 | 12-24 등록, 2027-01-07 마감. 지원 **3→5명**, 관심 5 [[113]](#ref-113) |
| **160272** | **Java/Spring Boot 기반 차량 관제 카셰어링 시니어 백엔드** | 협의, 360일, 2027-01-04 시작, 강서구, 시니어(Java·MySQL), 기간제 | 12-22 등록. 지원 23명, 관심 **10→13**, 평가 우수(4.8) [[114]](#ref-114) |
| 160263 | Java/MiPlatform 보험사 개인대출 시스템 운영(SM) 풀스택 | 월 **550만 원**, 360일, 즉시, 종로구, 시니어 | 지원 3·관심 3 [[115]](#ref-115) |
| **160279** | 글로벌 CCS 표준화·운영 자동화 백엔드 | 월 **450만 원**, 150일, 즉시, 용산구, 미드(Java Spring Boot·SQL·REST·GitLab·Argo CD 3년+) | 지원 3·관심 5 [[116]](#ref-116) |
| 160287 | JavaScript/Oracle 자산관리 스마트 태그 풀스택 | 월 **600만 원**, 180일, 즉시, 이천, 미드 | 지원 **7→8명**, 관심 6 [[117]](#ref-117) |
| 160234 | Java/React 임베디드뱅킹 운영 유지보수 풀스택 | 월 **650만 원**, 360일, 2027-01-04, 영등포, 테크 리드 | 지원 9·관심 7 [[118]](#ref-118) |
| 160278 | OrCAD/PADS AI 비전 안전 시스템 IO 제어보드 회로 설계·HW | 월 **550만 원**, 120일, 즉시, 서초구, 미드 PL | 지원 3·관심 3 |
| 160298 | Python/SQL 설비 센서 시계열 ML 모델 검증 | 협의, 5일, 즉시, 울산 중구, 시니어 | 지원 2 |
| 160306 | GCP 기반 금융권 FinOps 클라우드 엔지니어 | 월 **750만 원**, 90일, 2027-01-25, 영등포, 시니어 | 지원 1·관심 1 |
| 160308 | 스마트공장 피지컬AI 물류 현장 지능화 SW 아키텍트 | 협의, 360일, 2027-01-23, 창원, 시니어 SA | 지원 **5→6명**, 관심 **8→9** [[112]](#ref-112) |

**Java 생태계 보안·운영 — 오늘 확인할 것** [사실] [[65]](#ref-65) [[67]](#ref-67) [[50]](#ref-50)

- **PaperCut NG/MF 26.0.8·25.0.15, 12-28 23:00 UTC(12-29 08:00 KST) 공개**: 26.0.7·25.0.14도 업그레이드 필요. 사내 인쇄 서버가 인터넷에 열려 있으면 오늘 안에 차단하고, 패치 후 24~48시간 안에 역공학·무기화가 이뤄진다는 PaperCut 경고를 감안해 **즉시 적용** [[67]](#ref-67).
- **RSA Authentication Manager CVE-2026-103052(9.8)**: CT-KIP 웹 서비스 무인증 RCE — 수정 **8.9 P4 / 8.8 P5 / 8.7 SP2 P8**. Java 기반 번들 Apache Axis 1.x(CVE-2026-90436)가 원인.
- **NVD 12-27 CRITICAL 중 Java 프로젝트 직접 해당 항목은 없음**. Easypanel(Node/TS)·opencode-plugin(MCP)·agent-orchestrator(Go) 등은 인프라·에이전트 도구 쪽입니다.
- [추론] 월요일(12-28)부터 위시켓 신규 공고가 올라올 가능성이 큽니다. 160299(청주 공공 SI)는 지원 5명·160308은 6명으로 늘어 여전히 경쟁이 얕고, **160272(강서 카셰어링)**는 지원 23명·관심 13으로 가장 붐빕니다.

## 사실 · 추론 · 미확인 정리

- **[사실]**
  - **DeepMind Gemini cryptanalysis 가드레일**(12-27): Carbon·Neon, 암호 깨기·경도 가정 약화·복잡도 클래스 격차 축소 요청 거부, Prohibited Use Policy 개정, NSA·CISA·ONCD 12-02 권고·8개사 공동 성명, PQC·감사·교육·증명 검증 허용, 오거부 인정, AlphaProof Code Signal 검증 언급
  - **OpenAI strong BSD**(PR #11 12-27 07:10 UTC, 원고 12-25자, 20,964 파일 +4,280,748줄, merge `0364b3e0`, family 387): 모든 수체 위 아벨다양체 BSD 공식·ℚ 타원곡선 strong BSD, 8편·11 Comparator, RH/Sato–Tate/등가 BSD/Sha/Kato 등; Sutherland MIT 70/88(17:27 UTC), Rubinstein 워털루 18,108 모듈 0오류·Comparator 2/11·80.2%(23:21 UTC); 2,478쪽; s=1 근방만 연속·Artin twist 차수만·Kato 비교 일부 Lean 밖·raw research data
  - **Uni-Merge-Qwen4-35B-A3B-General-10in1**(12-27 01:32 UTC): 56.82B·10 전문가·CalibFlow·Apache-2.0·BF16 105.9GiB·Q4_K_M 41.10GiB·32,768 예제·1,048,576 config·SecEval 78.0 등 자체·Uni-Merge 툴킷·arXiv 2612.38977·형제 Qwen3.5 일부 제한 라이선스
  - **SK하이닉스 HBM4E 8단 32GB**(12-27): 업계 첫 양산, 16Gbps/pin+, 전력 효율 +20%, 1c 32Gb·12nm 베이스 다이·MR-MUF, 6월 12단 48GB 샘플
  - **모두의 AI**: 시사저널(에이닷올 gpt-image-2.6-flare·Azure OpenAI로 파일 전송·7일 삭제·처리방침 후반부만·SKT 부인·과기부 입장), 연합(102 Q&A·상식 1천 건·SKT 연락처 12-21·전화 4배·카카오 지도 12-18·KT 코드 12-18·KT KTX 12-31), 전자신문(2,500억=GPU 1,700+서비스 300+특화 500·1월 말 설명회·비마이에이전트 MCP 도구 300→1,000), 靑 AI수석(성능 부족 인정·연말정산 지연), 카카오 하츠 CBT 12-29
  - **Superintelligence 1**(72.9M·20B tokens·Apache-2.0·GSM8K 18.95%·MATH-500 4.00%)
  - **에이전트**: Claude Code v2.1.358·SDK 그대로; Codex 0.181.0-alpha.24~.32(12-27 01:07~20:21 UTC) 9개, 정식 최신 0.180.0; 2차 리셋 Plus 지연 후 완료(12-27 01:21 UTC), 3차 12-27 16:00 PST(12-28 00:00 UTC) 예고; CrewAI 1.15.56(모델 노트·모델별 설정·NumPy 대체 수정·create_model_from_schema 강화·Selenium 쿠키·도구 결과 보존); Agno 3.3.6·Pydantic AI 2.84.0·LangGraph 1.3.6·ADK 1.40.0/2.17.1·Agents SDK 0.30.0; NVD agent-orchestrator CVE-2026-160196(9.6, 0.14.6)·opencode-plugin CVE-2026-160567(9.1, MCP 무인증); GitHub 트렌드 NOCA·skyfall·t3os·Horizon 등
  - **K8s**: 블로그 12-23·v1.38.0·CNCF 12-25·GKE 12-23, 신규 없음
  - **보안**: KEV 2026.12.23·1,867(추가 없음)·12-30 4건·2027-01-01 Acronis 2건; NVD 12-27 CRITICAL 15건(Easypanel 5·D-Link 10.0·Tektronix 10.0·Linksys 10.0·HestiaCP 9.9·SadFile·brook-web·GOLiFE CARE X·omxremote·agent-orchestrator·opencode-plugin); Blackboard 무단 접근 확인·복구 개시 후 24~36시간·일부 설정 변경·35시간 오프라인·고립 부분 집합; SPF/CSA AOF(ARTEX·CyberStrikeAI·Cairn·해외·신원 확보·NHG Health 110만); Mistral Vibe 샌드박스(11-03~04·GitHub 소스·업로드 파일·세션 이력·12-24 통지·50일); 삼성 협력사 인증서(1,625건=145+830+642+7+1·53시간 12-06~08·12-09 인지·12-11 신고·12-23 개보위 조사·12-10 외부 IP 차단); FreakHosting(전체 고객 DB·서버 로그인/비번·2FA 설정·티켓 1,100+); Plusnet 4만+; Jio Payments Bank ₹3.63 crore·17분·12-19; Triple Whale 1/3 고객·145,472명 추정·74,000 매장; Vagaro 16,880,667; Paribu $13.6M·6,718 ETH·39건·12-22; BESCOM LockBit 3.0; 라자스탄 120+ 사이트; Orlando Health ARTEX 확인; IPCRIME 주간; PaperCut 26.0.8·25.0.15 12-28 23:00 UTC; RSA AM CVE-2026-103052 9.8·8.9 P4/8.8 P5/8.7 SP2 P8
  - **CSP**: AWS 12-24 최신(피드 12-27 23:03 GMT 갱신, 신규 없음); GCP 12-26 `x-goog-request-id` GA(Gemini Enterprise Agent Platform); GKE 12-23; Azure 12-21
  - **언어·인프라**: Rust beta 0.103.0-beta.3(12-27)·stable 1.101.0; Node·Go·Python 3.16.0a3·Spring Boot 4.2.1·TS 7.1.2·Kotlin 2.5.20-Beta1; 커널 7.3.11/6.18.71/7.4; containerd·OpenTofu·Docker·Terraform 그대로
  - **MCP**: Registry v1.8.45(스윕 이미지 태그·sibling 검증·미리보기); servers v2.10.0·Inspector 2.21.0·SDK 그대로; colab-mcp 트렌드
  - **MLOps**: vLLM v0.36.0·Ollama 0.40.26·MLflow 3.19.0·HF 블로그 12-21 그대로; llama.cpp b13735; SGLang 1.0.1; HF 일간(lama.cpp drama-3-GGUF·Meta FAIR 카드)
  - **관측성**: Langfuse v4.106.0(세션 규칙·수집 버퍼링·OTel 세션 ID)·v3.227.3(S3 유휴 연결); Phoenix 23.3.0·OTel 0.167.0·Prometheus 3.17.0 그대로
  - **정책**: 중국 전인대 상무위 12-28~31 AI법 초안 첫 심의(전문 비공개·3차 심의·1,245 서비스 등록); LA Times 65건 중 1건·AI Bill of Rights 10항·Jeffries 독립 테스트 지지; NYC 청문회 12-29·RAISE Act 1-1
  - **국내**: 국내 기업 기술 블로그 12-27 신규 없음(Velopers, 12-26 비브로스 최신); 위시켓 신규 없음·지원자 변동(160299 5·160308 6·160287 8·160298 2·160272 23·160279 3·160263 3·160234 9·160306 1·160278 3)
- **[추론]**
  - AI가 암호·수학 난제를 밀어붙이는 속도만큼 모델 수준 가드레일의 오거부 비용이 커진다(DeepMind도 인정)
  - "Lean이 정리를 증명했다"와 "정리가 BSD 추측을 말한다"는 별개 검증 문제다
  - 공급망 저장소 하나가 회사 인증서의 원천이 된다(삼성·PaperCut·Adoptium)
  - 에이전트의 원격 제어 엔드포인트(WebSocket·MCP) 무인증이 반복 결함 패턴이다
  - Easypanel 5건은 셀프호스팅 PaaS를 인터넷에 열어둔 자리의 위험을 보여준다
  - 합병 모델은 값싼 도메인 융합 수단이지만 자기평가·긴 컨텍스트 검증이 필요하다
  - HBM은 용량보다 GPU 대수 확대(8단 우선)로, 소프트웨어는 모델 증량 없이 능력을 뽑는 쪽으로 간다
  - 데이터센터 전력 비용은 용량 경매→요금→계약 조건으로 내려온다
  - Langfuse의 세션 단위 수집·OTel 세션 ID는 "세션=비용 단위" 수렴 신호다
  - 위시켓은 월요일부터 신규가 올라올 가능성이 크다
- **[미확인]**
  - OpenAI BSD 원고의 최종 Lean 검증 결과·수학계 동료평가, 범위(국소 s=1 연속·Artin twist 차수만·Kato 비교 Lean 밖)
  - DeepMind 가드레일의 실제 거부율·Carbon·Neon 외 모델 확대 시점, 정책 문구 확정판(1-5 예고본)
  - Codex 0.181.0-alpha.24~32 변경 내역, 3차 리셋 실제 반영·대상 플랜, 0.181.0 정식 시점
  - Blackboard 원인·공격자·개인정보 유출 여부·복구 개시 시각·설정 변경 대상 규모
  - 싱가포르 경찰이 확보한 용의자 국적·수, NHG Health에 쓰인 도구
  - Mistral Vibe 침해 규모·발견 시점·침입 경로·GitHub 토큰 탈취 여부
  - 삼성 협력사 이름·다운로드 파일 수·과징금 여부
  - FreakHosting 피해 고객 수, Plusnet·Jio·Triple Whale·Vagaro·Paribu의 독립 확인
  - PaperCut CVE 번호·영향 범위(12-29 공시 예정)
  - 중국 인공지능법 초안 내용·공개 의견 수렴 일정
  - Rust 0.103.0-beta.3 변경 내역
  - 위시켓 첫 페이지 밖 주말 등록분, 프리모아·이랜서
  - '모두의 AI' 에이닷올의 외부 모델 사용 범위(SKT 공식 확인)

## References

1. <a id="ref-1"></a>Hugging Face, "inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1" 모델 카드 (created 2026-12-27 01:32 UTC, 확인 2026-12-28) — https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1
2. <a id="ref-2"></a>emergent.fm, "Uni-Merge Qwen4 35B A3B ships BF16 and GGUF, hits 78.0 SecEval (+17.4)" (2026-12-27 08:54 UTC) — https://emergent.fm/news/909
3. <a id="ref-3"></a>bitwidth.ai, "Hugging Face Daily Digest Dec 27, 2026" (2026-12-27 13:04 UTC) — https://bitwidth.ai/articles/hugging-face-daily-digest-dec-27-2026
4. <a id="ref-4"></a>vibecoding.inc, "Ant Group's inclusionAI releases Uni-Merge toolkit and merged Qwen checkpoints" (2026-12-27) — https://vibecoding.inc/articles/ant-groups-inclusionai-releases-uni-merge-toolkit-and-merged-qwen-checkpoints
5. <a id="ref-5"></a>MarkTechPost, "Meet Superintelligence 1: A 72.9M Reasoning Model" (2026-12-27 10:47 UTC) — https://www.marktechpost.com/2026/12/27/cybertofue-superintelligence-1-release/
6. <a id="ref-6"></a>SK hynix Newsroom, "SK hynix Completes Development and Begins Mass Production of 'HBM4E'" (2026-12-27) — https://news.skhynix.com/en/mass-production-hbm4e/
7. <a id="ref-7"></a>연합뉴스, "SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합)" (2026-12-27 09:08) — https://www.yna.co.kr/view/AKR20261227012800003
8. <a id="ref-8"></a>전자신문, "SK하이닉스, 업계 최초 'HBM4E' 8단 조기 양산 돌입" (2026-12-27 17:00) — https://www.etnews.com/20261227000005
9. <a id="ref-9"></a>시사저널, "[단독] '독자 모델' 강조 '모두의 AI', '미국 GPT'로 이미지 생성" (2026-12-27 18:56) — https://www.sisajournal.com/news/articleView.html?idxno=398849
10. <a id="ref-10"></a>연합뉴스, "세차장에 걸어가라던 '모두의 AI'…답변 오류 개선 나서" (2026-12-27 17:39) — https://www.yna.co.kr/view/AKR20261227046500017
11. <a id="ref-11"></a>전자신문, "'모두의 AI'에 공공·민간 서비스 모은다…내달 에이전트 실증사업 윤곽" (2026-12-27 12:00) — https://www.etnews.com/20261227000004
12. <a id="ref-12"></a>아주경제, "靑 '모두의 AI 연말정산 기능 도입 늦어져…독자기술 유무, 핵무기 보유만큼 차이'" (2026-12-27 14:47) — https://www.ajunews.com/view/20261227144537868
13. <a id="ref-13"></a>이데일리, "靑 AI수석 '모두의 AI 성능 부족 인정…국민 피드백으로 개선'" (2026-12-27) — https://www.edaily.co.kr/News/Read?newsId=01679366645682784
14. <a id="ref-14"></a>이데일리, "AI 비서, 하나일 필요 없다…카카오 '하츠'와 '모두의 AI'" (2026-12-27 05:05) — https://www.edaily.co.kr/News/Read?mediaCodeNo=257&newsId=01095526645682784
15. <a id="ref-15"></a>전자신문, "'모두의 AI' 서비스 개선 속도…답변 정확도 높이고 KTX 예매 지원" (2026-12-27 17:03) — https://www.etnews.com/20261227000134
16. <a id="ref-16"></a>Google DeepMind, "Dedicated cryptanalysis safeguards for Gemini" (2026-12-27 14:50 UTC) — https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
17. <a id="ref-17"></a>TechCrunch, "Google says it's adding guardrails to prevent Gemini from weakening cryptography" (2026-12-27 19:32 UTC) — https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/
18. <a id="ref-18"></a>Reuters (Investing.com), "Google rolls out Gemini safeguards to curb cryptography risks" (2026-12-27 16:36 ET) — https://www.investing.com/news/stock-market-news/google-rolls-out-gemini-safeguards-to-curb-cryptography-risks-5104213
19. <a id="ref-19"></a>The Decoder, "Google DeepMind rolls out new safeguards to stop Gemini from helping break encryption" (2026-12-27 18:35 UTC) — https://the-decoder.com/google-deepmind-rolls-out-new-safeguards-to-stop-gemini-from-helping-break-encryption/
20. <a id="ref-20"></a>GitHub, "openai/math PR #11 Add December 25 mathematics manuscripts and Lean formalizations" (merged 2026-12-27 07:10 UTC) — https://github.com/openai/math/pull/11
21. <a id="ref-21"></a>GitHub, "openai/math history.md" (December 25, 2026·December 19, 2026 항목) — https://raw.githubusercontent.com/openai/math/master/history.md
22. <a id="ref-22"></a>Andrew V. Sutherland (MIT), "Verification files for Lean proofs of the BSD conjecture…" (2026-12-27 17:27 UTC 갱신) — https://math.mit.edu/~drew/full-bsd/
23. <a id="ref-23"></a>Michael Rubinstein (University of Waterloo), "OpenAI's proof of the strong Birch and Swinnerton-Dyer conjecture" (2026-12-27 23:21 UTC) — https://www.math.uwaterloo.ca/~mrubinst/openai_bsd/
24. <a id="ref-24"></a>TechMeasured, "OpenAI now claims the full Birch and Swinnerton-Dyer conjecture in 2,478 new pages. What is checked and what isn't" (2026-12-27 19:15 UTC) — https://techmeasured.com/science/openai-claims-full-birch-swinnerton-dyer-conjecture-2478-pages-what-is-checked
25. <a id="ref-25"></a>The Last Three Minutes, "AI news for Monday, December 28, 2026" (2026-12-27 22:00 UTC) — https://thelastthreeminutes.com/en/issues/2026-12-28/
26. <a id="ref-26"></a>Los Angeles Times, "How Californians in Congress seek to lead on federal AI safety" (2026-12-27 11:00 UTC) — https://www.latimes.com/politics/story/2026-12-27/how-californians-in-congress-seek-to-lead-on-federal-ai-safety
27. <a id="ref-27"></a>Capital Times, "China Draft AI Law Goes to NPC Standing Committee Dec. 28-31" (2026-12-27 03:12 UTC) — https://capitaltimes.asia/tech/ai/china-draft-ai-law-npc-december-session-data-rules/
28. <a id="ref-28"></a>연합뉴스, "中전인대 상무위, 28∼31일 AI법 초안 심의" (2026-12-22 17:36) — https://www.yna.co.kr/view/AKR20261222166000089
29. <a id="ref-29"></a>财新网, "人工智能法草案即将提请审议" (2026-12-21 17:59) — https://china.caixin.com/2026-12-21/102517558.html
30. <a id="ref-30"></a>新京报, "全国人大常委会会议12月28日起举行，拟审议人工智能法草案等" (2026-12-24 17:36) — https://www.bjnews.com.cn/detail/1798104896129943.html
31. <a id="ref-31"></a>GitHub, "anthropics/claude-code Releases" (최신 v2.1.358, 2026-12-24 03:55 UTC, 확인 2026-12-28) — https://github.com/anthropics/claude-code/releases
32. <a id="ref-32"></a>GitHub, "openai/codex Releases" (rust-v0.181.0-alpha.24~.32, 2026-12-27) — https://github.com/openai/codex/releases
33. <a id="ref-33"></a>GitHub, "openai/codex rust-v0.180.0" (2026-12-23 01:47 UTC, 최신 정식) — https://github.com/openai/codex/releases/tag/rust-v0.180.0
34. <a id="ref-34"></a>GitHub, "crewAIInc/crewAI 1.15.56" (2026-12-27 21:56 UTC) — https://github.com/crewAIInc/crewAI/releases/tag/1.15.56
35. <a id="ref-35"></a>GitHub, "agno-agi/agno Releases" (최신 v3.3.6, 12-23) — https://github.com/agno-agi/agno/releases
36. <a id="ref-36"></a>GitHub, "pydantic/pydantic-ai Releases" (최신 v2.84.0, 12-22) — https://github.com/pydantic/pydantic-ai/releases
37. <a id="ref-37"></a>GitHub, "langchain-ai/langgraph Releases" (최신 1.3.6, 12-22) — https://github.com/langchain-ai/langgraph/releases
38. <a id="ref-38"></a>GitHub, "google/adk-python Releases" (최신 v1.40.0·v2.17.1, 12-17~18) — https://github.com/google/adk-python/releases
39. <a id="ref-39"></a>GitHub, "openai/openai-agents-python Releases" (최신 v0.30.0, 12-24) — https://github.com/openai/openai-agents-python/releases
40. <a id="ref-40"></a>sysnote, "OpenAI's Tibo announces a third holiday Codex usage-limit reset by 4pm PST on December 27 after the Plus reset got stuck" (2026-12-27 07:40 UTC) — https://sysnote.net/news/openai-s-tibo-announces-a-third-holiday-codex-usage-limit-reset-by-4pm-pst-on-de
41. <a id="ref-41"></a>AI Tamer, "OpenAI's Tibo says the stuck holiday reset is done and schedules another by 4pm PST Dec 27" (2026-12-27 07:17 UTC) — https://aitamer.news/posts/openai-codex-holiday-usage-reset-by-4pm-pst-dec-27/
42. <a id="ref-42"></a>GitHub Changelog feed (최신 2026-12-26 20:43 UTC, 확인 2026-12-28) — https://github.blog/changelog/feed/
43. <a id="ref-43"></a>Upstar, "Trending AI agents repos" (2026-12-27 22:48 UTC) — https://upstar.dev/t/ai-agents
44. <a id="ref-44"></a>OrangeBot.AI, "GitHub Trending Today" (2026-12-27) — https://orangebot.ai/github-trending-today
45. <a id="ref-45"></a>Kubernetes Blog (최신 2026-12-23, 확인 2026-12-28) — https://kubernetes.io/blog/
46. <a id="ref-46"></a>GitHub, "kubernetes/kubernetes Releases" (최신 v1.38.0, 12-16) — https://github.com/kubernetes/kubernetes/releases
47. <a id="ref-47"></a>CNCF Blog feed (최신 2026-12-25, 확인 2026-12-28) — https://www.cncf.io/feed/
48. <a id="ref-48"></a>Google Cloud, "GKE release notes" (최신 December 23, 2026, 확인 2026-12-28) — https://docs.cloud.google.com/kubernetes-engine/docs/release-notes
49. <a id="ref-49"></a>CISA, "Known Exploited Vulnerabilities" JSON 피드 (catalogVersion 2026.12.23·count 1,867, 확인 2026-12-28 08:20 KST) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
50. <a id="ref-50"></a>NIST NVD API 2.0, CRITICAL CVEs published 2026-12-27T00:00Z~2026-12-28T00:00Z (15건, 확인 2026-12-28) — https://services.nvd.nist.gov/rest/json/cves/2.0?pubStartDate=2026-12-27T00:00:00.000Z&pubEndDate=2026-12-28T00:00:00.000Z&cvssV3Severity=CRITICAL&resultsPerPage=300
51. <a id="ref-51"></a>Blackboard Inc. Status, "Blackboard LMS Service Interruption - Global" (2026-12-27 13:06 EST 갱신) — https://status.blackboard.com/
52. <a id="ref-52"></a>hacked.com, "Blackboard confirms unauthorized access, gives recovery estimate" (2026-12-27 19:36 UTC 갱신) — https://hacked.com/news/blackboard-lms-global-outage-security-incident/
53. <a id="ref-53"></a>CASRAI, "Blackboard Confirms Intrusion, Plans Restoration" (2026-12-27 18:19 UTC) — https://casrai.org/news/blackboard-unauthorised-access-restoration-24-36-hours-2026
54. <a id="ref-54"></a>DFIR Wire, "Blackboard Outage: 24–36 Hour Restoration Timeline" (2026-12-27 19:58 UTC) — https://dfirwire.com/articles/blackboard-outage-most-universities-may-regain-access-within-36-hours
55. <a id="ref-55"></a>KU Leuven ICTS Status, "Toledo courses available again through temporary platform" (2026-12-27 19:37 현지) — https://status.kuleuven.io/posts/01marspn0kj5hpyp4rvk5pf5zs?lang=en
56. <a id="ref-56"></a>CNA, "Recent data breaches in Singapore involved use of AI-enabled tools including agentic offensive frameworks: SPF, CSA" (2026-12-27 12:48 SGT) — https://www.channelnewsasia.com/singapore/data-breaches-singapore-involved-ai-enabled-tools-including-aofs-spf-csa-6738081
57. <a id="ref-57"></a>The Straits Times, "AI tools used in Singapore data breaches: Police, CSA" (2026-12-27 10:54 SGT) — https://www.straitstimes.com/singapore/recent-data-breaches-involved-use-of-ai-agentic-offensive-frameworks-such-as-artex-police-csa
58. <a id="ref-58"></a>CyberSIXT Briefing, "FreakHosting breach exposes customer server passwords and service logins" (2026-12-27 22:30 UTC 갱신) — https://cybersixt.com/briefing/2026-12-27
59. <a id="ref-59"></a>IPCRIME, "The Week in Cybercrime: December 21–27, 2026" (2026-12-27 21:54 UTC) — https://www.ipcrime.com/2026/12/27/week-in-cybercrime-december-21-27-2026/
60. <a id="ref-60"></a>CyberSIXT, "Mistral AI data breach: intruder reached Vibe coding sandboxes" (2026-12-27 12:32 UTC) — https://cybersixt.com/originals/mistral-ai-vibe-data-breach
61. <a id="ref-61"></a>hacked.com, "Mistral Vibe security notice covers November 3 and 4 sandboxes" (2026-12-27 16:59 UTC) — https://hacked.com/news/mistral-vibe-sandbox-access-notification/
62. <a id="ref-62"></a>한겨레, "[단독] 삼성전자도 뚫렸다, 반도체 협력사 '해킹' 여파…개인정보 1625건 유출" (2026-12-27 15:32) — https://www.hani.co.kr/arti/economy/economy_general/1293821.html
63. <a id="ref-63"></a>Seoul Economic Daily (EN), "Samsung Chip Staff Data Leaked After Supplier Hacking" (2026-12-27 20:04 KST) — https://en.sedaily.com/politics/2026/12/27/samsung-chip-staff-data-leaked-after-supplier-hacking
64. <a id="ref-64"></a>CyberSIXT, "Samsung data breach: supplier's stolen certificate opened cloud" (2026-12-27 07:25 UTC) — https://cybersixt.com/originals/samsung-electronics-data-breach-supplier
65. <a id="ref-65"></a>SecureCyberVM, "Daily Threat Briefing: 27 December 2026" (2026-12-27 01:17 UTC; RSA AM·Keycloak·Mynaportal) — https://securecybervm.com/daily-threat-briefing-2026-12-27/
66. <a id="ref-66"></a>TechCrunch, "Asia-Pacific ends 2026 on high cyber alert" (2026-12-27 17:00 UTC) — https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/
67. <a id="ref-67"></a>PaperCut, "Advance notice: PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026" (2026-12-24) — https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/
68. <a id="ref-68"></a>BleepingComputer, "PaperCut NG, MF servers targeted in AI-assisted zero-day attacks" (2026-12-24 13:02 UTC) — https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/
69. <a id="ref-69"></a>SecureResearch, "Daily Cyber Brief - Dec 27, 2026" (Orlando Health ARTEX 확인) — https://secureresearch.com/briefings/2026-12-27.html
70. <a id="ref-70"></a>1001rss, "IT Security News Roundup: 2026-12-27 – Ransomware and breaches hit BESCOM, Springer Nature and Rogers" (2026-12-27 17:06 UTC) — https://1001rss.com/article/4823191-it-security-news-roundup-2026-12-27-ransomware-and-breaches-hit-bescom-springer-nature-and-rogers
71. <a id="ref-71"></a>HARD Live, "28 December 2026 in security" (확인 2026-12-28; 라자스탄 120+ 사이트) — https://hard.fyi/live/today/
72. <a id="ref-72"></a>AiCryptoCore, "CZ on Bitcoin's Quantum Threat: AI x Crypto Asia Session Roundup" (2026-12-27 12:27 UTC; Paribu) — https://aicryptocore.com/ai-crypto-asia-session-roundup-2026-12-27
73. <a id="ref-73"></a>TMC Insight, "Supplier Hack Exposes 1,625 Samsung Personal Data Records" (2026-12-27 14:16 UTC) — https://insight.tmcnet.com/insight/supplier-hack-exposes-1625-samsung-personal-data-records-a8e154
74. <a id="ref-74"></a>AWS, "What's New — Recent Announcements" RSS (최신 2026-12-24 18:09 GMT, 피드 2026-12-27 23:03 GMT, 확인 2026-12-28) — https://aws.amazon.com/about-aws/whats-new/recent/feed/
75. <a id="ref-75"></a>Google Cloud, "Release notes" feed (최신 December 26, 2026, 확인 2026-12-28) — https://docs.cloud.google.com/feeds/gcp-release-notes.xml
76. <a id="ref-76"></a>Microsoft, "Azure service updates" RSS (lastBuildDate 2026-12-21 17:59 UTC, 확인 2026-12-28) — https://www.microsoft.com/releasecommunications/api/v2/Azure/rss
77. <a id="ref-77"></a>Rust, "channel-rust-stable.toml" (1.101.0, date 2026-12-24, 확인 2026-12-28) — https://static.rust-lang.org/dist/channel-rust-stable.toml
78. <a id="ref-78"></a>Rust, "channel-rust-beta.toml" (0.103.0-beta.3, date 2026-12-27, 확인 2026-12-28) — https://static.rust-lang.org/dist/channel-rust-beta.toml
79. <a id="ref-79"></a>Node.js, "dist index.json" (v27.0.0-alpha.0.5.0 12-23·v26.15.1, 확인 2026-12-28) — https://nodejs.org/dist/index.json
80. <a id="ref-80"></a>Go, "downloads JSON" (go1.27.5·go1.26.12, 확인 2026-12-28) — https://go.dev/dl/?mode=json
81. <a id="ref-81"></a>Python, "Downloads release API" (3.16.0a3 12-15·3.15.3·3.14.11 12-08, 확인 2026-12-28) — https://www.python.org/api/v2/downloads/release/?is_published=true
82. <a id="ref-82"></a>GitHub, "spring-projects/spring-boot Releases" (최신 v4.2.1, 확인 2026-12-28) — https://github.com/spring-projects/spring-boot/releases
83. <a id="ref-83"></a>GitHub, "microsoft/TypeScript Releases" (최신 7.1.2) — https://github.com/microsoft/TypeScript/releases
84. <a id="ref-84"></a>GitHub, "JetBrains/kotlin Releases" (최신 v2.5.20-Beta1) — https://github.com/JetBrains/kotlin/releases
85. <a id="ref-85"></a>kernel.org, "releases.json" (stable 7.3.11·longterm 6.18.71 2026-12-23·mainline 7.4, 확인 2026-12-28) — https://www.kernel.org/releases.json
86. <a id="ref-86"></a>GitHub, "containerd/containerd Releases" (최신 v2.4.4) — https://github.com/containerd/containerd/releases
87. <a id="ref-87"></a>GitHub, "opentofu/opentofu Releases" (최신 v1.13.13) — https://github.com/opentofu/opentofu/releases
88. <a id="ref-88"></a>GitHub, "moby/moby Releases" (최신 docker-v29.10.2) — https://github.com/moby/moby/releases
89. <a id="ref-89"></a>GitHub, "hashicorp/terraform Releases" (최신 v1.17.3) — https://github.com/hashicorp/terraform/releases
90. <a id="ref-90"></a>GitHub, "modelcontextprotocol/registry v1.8.45" (2026-12-27 09:48 UTC) — https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.45
91. <a id="ref-91"></a>GitHub, "modelcontextprotocol/servers Releases" (최신 v2.10.0, 12-25) — https://github.com/modelcontextprotocol/servers/releases
92. <a id="ref-92"></a>GitHub, "modelcontextprotocol/inspector Releases" (최신 2.21.0, 12-26) — https://github.com/modelcontextprotocol/inspector/releases
93. <a id="ref-93"></a>GitHub, "modelcontextprotocol/python-sdk Releases" (최신 v2.4.1, 12-21) — https://github.com/modelcontextprotocol/python-sdk/releases
94. <a id="ref-94"></a>GitHub, "modelcontextprotocol/typescript-sdk Releases" (최신 v2.6.0, 12-17) — https://github.com/modelcontextprotocol/typescript-sdk/releases
95. <a id="ref-95"></a>GitHub, "vllm-project/vllm v0.36.0" (2026-12-25 10:21 UTC) — https://github.com/vllm-project/vllm/releases/tag/v0.36.0
96. <a id="ref-96"></a>GitHub, "ollama/ollama Releases" (최신 v0.40.26, 12-24) — https://github.com/ollama/ollama/releases
97. <a id="ref-97"></a>GitHub, "mlflow/mlflow Releases" (최신 v3.19.0, 12-21) — https://github.com/mlflow/mlflow/releases
98. <a id="ref-98"></a>Hugging Face, "Blog feed" (최신 2026-12-21, 확인 2026-12-28) — https://huggingface.co/blog/feed.xml
99. <a id="ref-99"></a>GitHub, "ggml-org/llama.cpp Releases" (야간 빌드 b13735, 2026-12-27 17:59 UTC) — https://github.com/ggml-org/llama.cpp/releases
100. <a id="ref-100"></a>GitHub, "sgl-project/sglang Releases" (최신 v1.0.1, 12-22) — https://github.com/sgl-project/sglang/releases
101. <a id="ref-101"></a>GitHub, "langfuse/langfuse v4.106.0" (2026-12-27 07:14 UTC) — https://github.com/langfuse/langfuse/releases/tag/v4.106.0
102. <a id="ref-102"></a>GitHub, "langfuse/langfuse v3.227.3" (2026-12-27 10:42 UTC) — https://github.com/langfuse/langfuse/releases/tag/v3.227.3
103. <a id="ref-103"></a>GitHub, "Arize-ai/phoenix Releases" (최신 v23.3.0, 12-23) — https://github.com/Arize-ai/phoenix/releases
104. <a id="ref-104"></a>GitHub, "open-telemetry/opentelemetry-collector-releases" (최신 v0.167.0, 12-11) — https://github.com/open-telemetry/opentelemetry-collector-releases/releases
105. <a id="ref-105"></a>GitHub, "prometheus/prometheus Releases" (최신 v3.17.0) — https://github.com/prometheus/prometheus/releases
106. <a id="ref-106"></a>Rappahannock News / States Newsroom, "Grid operator warns of urgent need for more electricity" (2026-12-27 00:59 UTC) — https://www.rappnews.com/technology/regional-power-grid-operator-warns-of-urgent-need-for-more-electricity-18221365
107. <a id="ref-107"></a>Data Center Knowledge, "PJM Auction Falls 16.3 GW Short of Needed Power as Data Center Demand Grows" (2026-12-24) — https://www.datacenterknowledge.com/ai-data-centers/pjm-auction-falls-16-3-gw-short-of-needed-power-as-data-center-demand-grows
108. <a id="ref-108"></a>Load Factor News, "Exelon Asks FERC to Move PJM's Next Capacity Auction to 2030…" (2026-12-26) — https://loadfactornews.com/readings/2026/12/26/ferc-el27-11-exelon-prompt-auction-answers-pjm-market-monitor-data-center-forecast/
109. <a id="ref-109"></a>Velopers, "국내 IT 기업 기술 블로그 최신 글" (확인 2026-12-28) — https://velopers.kr/
110. <a id="ref-110"></a>mock.co.kr, "2026-12-28 테크 스카우트: 에이전트 도구 확산과 신규 언어 Blood" (확인 2026-12-28) — https://mock.co.kr/public/tech-scout/2026-12-28-tech-scout
111. <a id="ref-111"></a>mock.co.kr, "AI 뉴스 주간 브리핑: 칩 통제 서명 직전, 과학 가설 논쟁, 신뢰 적자" (2026-12-28) — https://mock.co.kr/public/tech-news/2026-12-28-ai-news
112. <a id="ref-112"></a>위시켓 프로젝트 목록 (확인 2026-12-28 08:28 KST) — https://project.wishket.com/project/
113. <a id="ref-113"></a>위시켓, "Java/Spring 기반 공공기관 웹 시스템 구축·고도화 백엔드 개발" (160299) — https://project.wishket.com/project/160299/
114. <a id="ref-114"></a>위시켓, "Java/Spring Boot 기반 차량 관제 카셰어링 서비스 시니어 백엔드 개발" (160272) — https://project.wishket.com/project/160272/
115. <a id="ref-115"></a>위시켓, "Java/MiPlatform 기반 보험사 개인대출 시스템 운영(SM) 풀스택 개발" (160263) — https://project.wishket.com/project/160263/
116. <a id="ref-116"></a>위시켓, "글로벌 CCS 표준화·운영 자동화 백엔드 개발" (160279) — https://project.wishket.com/project/160279/
117. <a id="ref-117"></a>위시켓, "JavaScript/Oracle 기반 자산관리 스마트 태그 시스템 풀스택 개발 및 유지보수" (160287) — https://project.wishket.com/project/160287/
118. <a id="ref-118"></a>위시켓, "Java/React 기반 임베디드뱅킹 운영 유지보수 풀스택 개발" (160234) — https://project.wishket.com/project/160234/
