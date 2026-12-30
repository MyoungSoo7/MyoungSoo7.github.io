---
layout: post
title: "구글 'Gemini 4 코드 유출' 공지 분석 — 12월 24~25일 독립형 클라우드 테스트 환경 침입·'직원 자격증명 관련 취약점', 공식 블로그·SEC 8-K·모델 카드로 대조한 확인 사실과 미확인 / 그리고 SAIF·anti-distillation sampling"
date: 2026-12-30 09:46:00 +0900
categories: [AI, Security]
tags: [Google, Gemini4, Gemini4Hydrogen, Gemini4Carbon, Gemini4Neon, Gemini4Argon, 코드유출, 데이터유출, SEC8-K, Item1.05, 사이버보안, SAIF, AntiDistillationSampling, 증류, 모델가중치, 테스트환경, 직원자격증명, Fairwind, GoogleDeepMind, Mistral, Vibe, Anthropic, UmberFinch, 사고분석, 팩트체크]
---

> **요약.** 2026-12-29(현지) Google 보안팀 — Heather Adkins(VP, Security Engineering)와 Chris Betz(CISO, Google Cloud) — 은 「Unauthorized exfiltration from a testing environment」를 올렸고, 같은 날 Alphabet은 SEC Form 8-K(Item 1.05)로 사실상 같은 내용을 공시했다. **12월 24~25일 이틀 동안 Gemini 모델을 호스팅하던 '독립형 클라우드 테스트 환경'에 침입이 있었고, 공격자는 '직원 자격증명과 관련된 취약점'을 악용해 '널리 제공되는 두 AI 모델 — Gemini 4 Hydrogen과 Gemini 4 Carbon — 의 코드 사본'을 획득**했다는 것이다. 구글은 접근을 차단했고, 모델 변조·내부자 개입·고객/사용자/학습 데이터 무단 접근의 징후는 없으며, 미공개 차세대 모델을 포함한 다른 모델에 접근한 징후도 없다고 밝혔다.
>
> 1. **사건의 뼈대는 다섯 문장이고, 블로그와 8-K가 거의 같은 문장이다.** "a standalone cloud testing environment hosting Gemini models"(Gemini 모델을 호스팅하는 독립형 클라우드 테스트 환경), "a vulnerability involving an employee credential"(직원 자격증명과 관련된 취약점), "copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon". 8-K는 접수번호 `0001652044-26-000091`, 2026-12-29 09:24:27 ET(23:24:27 KST) 접수, 보고 기산일 12-24, 서명 Kent Walker(Corporate Secretary), Item 1.05 한 단락과 서명부가 본문 전부다. `[공식 원문]` [[1]](#ref-1) [[2]](#ref-2)
> 2. **8-K가 Item 1.05로 나왔다는 것 자체가 구글의 '중대성(materiality)' 판단이다.** Item 1.05는 "등록회사가 중요하다고 판단한 사이버보안 사고"에만 쓰는 항목이고, 규칙은 중대성 판단 뒤 4영업일 안에 낼 것을 요구한다. 항목 문언은 사고의 성격·범위·시점과 '중요한 영향 또는 중요할 합리적으로 예상되는 영향'(재무 상태·영업실적 포함)을 적으라고 하지만, Alphabet 8-K에는 금액·규모·영향 추정이 없고 별도 보도자료 전시(exhibit)도 없다. 12-30 09:50 KST 기준 수정 8-K(8-K/A)도 아직 없다(EDGAR 제출 이력 확인). `[공식 원문]`+`[추론]` [[2]](#ref-2) [[42]](#ref-42)
> 3. **공격자·수법·피해 규모는 공개되지 않았다.** '직원 자격증명과 관련된 취약점'이 피싱인지, 토큰 탈취인지, 서비스 계정 키인지, 어떤 직원의 어떤 권한이었는지 어디에도 없다. 유출된 코드가 추론·서빙 스택인지 학습 파이프라인인지, 분량이 얼마인지, **모델 가중치(weights)가 포함됐는지**도 밝히지 않았다. 로이터·SecurityWeek·사이버스쿠프·레지스터·VentureBeat이 모두 "가중치 여부는 말하지 않았다"고 적었다. `[미확인]` [[20]](#ref-20) [[23]](#ref-23) [[24]](#ref-24) [[25]](#ref-25) [[28]](#ref-28)
> 4. **노려진 두 모델은 같은 계보의 '프런티어 티어'와 '대중 티어'다.** Carbon은 10-28 발표·11-10 전면 출시된 최상위 모델로 Argon을 기반으로 하고(사이버보안 역량은 Fairwind 검증 방어자에 별도 개방), Hydrogen은 11-12 출시된 '모두에게' 모델로 Carbon에서 파생됐다. 모델 카드가 문서화한 계보는 Argon → Carbon → Hydrogen·Neon이다. `[공식 원문]` [[3]](#ref-3) [[5]](#ref-5) [[7]](#ref-7) [[8]](#ref-8)
> 5. **"코드(code)"와 "가중치(weights)"의 차이가 이 사건의 규모를 가른다.** SentinelOne의 Juan Andres Guerrero-Saade는 로이터에 "모델 코드가 추론 스택이나 주변 시스템을 뜻한다면 그리 걱정할 일이 아니지만, 가중치를 가리키는 모호한 표현이라면 이야기가 전혀 다르다. 가중치는 AI 산업의 왕관 보석"이라고 말했다. Financial Times는 사정을 아는 관계자의 말로 "유출된 코드만으로 두 모델을 재현하는 것은 어렵다"고 전했고, 사이버스쿠프는 Mindgard의 Fergal Glynn이 "사본은 공격자에게 보이지 않는 연습장을 준다"고 말한 것을 실었다. `[외부 주장]` [[20]](#ref-20) [[24]](#ref-24) [[29]](#ref-29)
> 6. **구글이 내세운 대응책은 서로 다른 두 공격면을 한 문장에 묶고 있다.** '자동 탐지', 'anti-distillation sampling', '신속한 계정 제재', 'SAIF의 계층 통제'다. anti-distillation sampling은 API 응답의 다음 토큰 확률분포를 교란해 출력 수집형 증류를 망가뜨리는 디코딩 단계 기법(CMU arXiv:2504.13146)이고, 이번 사건은 API 바깥의 테스트 환경에 들어온 침입자다. 구글은 같은 글에서 "Google과 다른 AI 기업의 AI 모델 코드에 접근·증류·유출을 시도하는 캠페인을 여럿 봤다"며 둘을 함께 언급했다. `[공식 원문]`+`[추론]` [[1]](#ref-1) [[19]](#ref-19) [[30]](#ref-30)
> 7. **구글의 공개 문서에는 생산 단계의 모델 보호 체계도 적혀 있다.** Gemini 4 Carbon Safety & Security Report(2026-11) §3.5는 SAIF를 바탕으로 "모델 가중치에 대한 허용 가능한 행위를 제한하는 강화된 매개 인터페이스(mediated interfaces)로 모델 상호작용 대부분을 라우팅"해 가중치에 직접 접근하는 인원·시스템을 줄인다고 적는다. §4.3은 실시간·오프라인 증류 탐지 스택, 다계정 캠페인 탐지, 사이버 역량을 겨냥한 실시간 방어, thought signature를 통한 추론 흔적 추출 차단을 설명한다. 이번에 뚫린 곳은 그 보호막 밖에 있던 '독립형' 테스트 환경이었다. `[공식 원문]`+`[추론]` [[4]](#ref-4)
> 8. **같은 주에 성격이 다른 AI 기업 사고가 겹쳤다.** Mistral은 11-3·4에 만들어진 Vibe 샌드박스 일부에 외부인이 접근했다며 12-24 고객에게 통지하고 12-27~28 공개했다(고객 소스코드·업로드 파일·세션 기록 노출 가능, 무엇이 복사됐는지는 확인 불가). Anthropic은 Claude Desktop에 문서화되지 않은 기기 지문 모듈 'Umber Finch'를 12-15~27 테스트한 뒤 12-28~29 회수·제거했다(대화 내용은 읽지 않았다고 밝힘 — 코드 유출이 아니라 투명성·신뢰 사고다). 구글 딥마인드는 12-27 Carbon·Neon의 cryptanalysis(암호분석) 안전장치를 발표했으나, 침입 이틀 뒤의 이 발표를 구글은 사건과 연결하지 않았다. `[보도]` [[14]](#ref-14) [[29]](#ref-29) [[33]](#ref-33) [[34]](#ref-34) [[37]](#ref-37) [[38]](#ref-38)
> 9. **실무 관점의 교훈은 '테스트 환경'과 '직원 자격증명'이다.** 프로덕션 모델 코드가 비프로덕션 테스트 환경에 복사돼 있었고, 경로는 직원 자격증명이었다. 복사는 원본을 지우지 않으므로 읽기 이력이 없으면 탐지가 불가능하고(VentureBeat에 실린 Bedrock Data 보안책임자 George Gerchow), 가중치는 매개 인터페이스 뒤에 두라는 것이 구글 문서의 원칙이다. Gemini API 이용자 입장에서는 고객·사용자 데이터 접근 징후는 없고 제품은 정상이라고 공시됐으므로 이번 건으로 회전할 자격증명은 없다 — 다만 "징후 없음"은 구글 자체 조사 결과다. `[공식 원문]`+`[추론]` [[1]](#ref-1) [[2]](#ref-2) [[28]](#ref-28)
>
> **판정: 이 사건은 '가중치를 빼앗겼는가'라는 질문 하나에 결론이 달려 있고, 구글은 그 질문에 답하지 않았다. 확인된 것은 두 모델의 '코드 사본'이 테스트 환경 밖으로 나갔다는 사실, Alphabet이 이를 Item 1.05 중대 사건으로 공시했다는 것, 그리고 구글이 가중치 접근을 매개 인터페이스 뒤로 두는 SAIF 기반 통제를 이미 문서화하고 있었다는 점이다. '직원 자격증명 관련 취약점'이라는 한 구절이 공개된 이상, 테스트 환경의 자격증명·권한·로깅 점검은 남의 일이 아니다.**

표기 규칙: **[공식 원문]** = Google 블로그·Alphabet SEC 8-K·Google DeepMind 모델 카드·안전 보고서·공식 문서에 그대로 적힌 내용(회사가 밝힌 사실이되 독립 검증은 없음) · **[논문 원문]** = 인용한 공개 논문(arXiv)에 적힌 내용 · **[보도]** = 제3자 언론 보도(1차 문서로 직접 대조하지 않은 내용 포함) · **[외부 주장]** = 전문가·관계자의 견해나 인용된 추정(당사자·당국이 확인하지 않음) · **[추론]** = 이 글의 해석 · **[미확인]** = 공개 자료로 확인하지 못한 것.

⚠️ 이 글은 **2026-12-30 09:50 KST(00:50 UTC) 기준**이다. 대조에 쓴 1차 사료는 ① Google 보안 블로그 원문(2026-12-29 14:00 UTC 게시), ② Alphabet SEC Form 8-K 접수번호 `0001652044-26-000091`(2026-12-29 접수)과 EDGAR 제출 이력·첨부 문서 목록, ③ Gemini 4 네 모델(Argon·Carbon·Hydrogen·Neon)의 출시 블로그·모델 카드·Google Cloud 모델 문서, ④ Gemini 4 Carbon Safety & Security Report(2026-11, PDF §3.5·§4.3), ⑤ Google DeepMind 「Dedicated cryptanalysis safeguards for Gemini」(2026-12-27), ⑥ Google Threat Intelligence Group 보고서(2026-02-12), ⑦ Google Secure AI Framework(SAIF) 원 발표(2023-06-08)·SAIF 2.0 발표(2025-10-06)·SAIF Controls 페이지, ⑧ arXiv:2504.13146 「Antidistillation Sampling」(v5, 2025-10-26), ⑨ SEC Item 1.05 최종 규칙(릴리스 33-11216, 2023), ⑩ Reuters·BleepingComputer·The Hacker News·SecurityWeek·CyberScoop·The Register·The Guardian·CNBC·VentureBeat·Decrypt(FT 인용)·Search Engine Journal·9to5Google·BleepingComputer(Mistral·Anthropic) 보도, ⑪ Hacker News 토론(item 51104011, 조회 시점 1,498점·745댓글)이다. 8-K와 블로그의 서술은 구글이 자체 조사로 밝힌 내용이고, 독립 포렌식 감사·제3자 검증·수사기관 확인은 공개되지 않았다. 이 블로그 필자는 Google·Alphabet 관계자나 보안팀에 접촉하지 않았고, 유출된 코드나 가중치를 본 적이 없다.

---

## 1. 공식 원문 — 블로그와 8-K를 나란히 놓기

### 1.1 Google 보안 블로그 (2026-12-29 14:00 UTC = 23:00 KST)

글 제목은 「Unauthorized exfiltration from a testing environment」, 저자는 Heather Adkins(VP, Security Engineering)와 Chris Betz(CISO, Google Cloud)다. 본문은 짧은 도입 문장 뒤 네 단락이고, 사건의 뼈대는 앞 두 단락에 다 들어 있다. `[공식 원문]` [[1]](#ref-1)

> On December 24 and 25, 2026, Google experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models. The attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon.
>
> Our security teams blocked the attacker's access to the testing environment. There are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. We have seen no indication that the perpetrator accessed our other models — including our unreleased, next-generation offerings. Our products and operations continue to operate normally. We are working with law enforcement to investigate the incident and identify the attacker.

마지막 두 단락은 이 사건을 더 넓은 공격 캠페인의 일부로 놓는다. "우리는 Google과 다른 AI 기업의 AI 모델 코드에 접근(access)·증류(distill)·유출(exfiltrate)하려는 여러 시도를 봤다"며, "자동 탐지(automated detection), anti-distillation sampling, 신속한 계정 제재(rapid account enforcement)를 Google의 Secure AI Framework(SAIF)의 계층 통제와 결합한다"고 적는다. 그리고 "빠르게 움직이는 적에 맞서는 것은 집단 방어(collective defense)가 필요하다"며 위협 인텔리전스 공유·파트너 조율·오용 제한·방어 강화를 내걸었다. `[공식 원문]` [[1]](#ref-1)

주목할 점은 **글 어디에도 'weights(가중치)'라는 단어가 없다**는 것이다. 쓰인 단어는 "copies of code"(코드 사본)다. 취약점도 "a vulnerability involving an employee credential"(직원 자격증명과 관련된 취약점)이라고만 했고, 전제조건·권한 범위·영향받은 직원 수를 적지 않았다. `[공식 원문]` [[1]](#ref-1)

### 1.2 Alphabet SEC Form 8-K — 메타데이터와 본문

| 항목 | 값 (EDGAR 원문 확인) |
| --- | --- |
| 제출회사 | Alphabet Inc.(사건 당사자는 자회사 Google LLC) |
| 양식 | Form 8-K (Current Report) |
| 접수번호(accession) | `0001652044-26-000091` |
| 접수일시 | 2026-12-29 09:24:27 ET (= 23:24:27 KST) |
| 보고 기산일(Date of Report) | 2026-12-24 |
| 해당 항목 | **Item 1.05 — Material Cybersecurity Incidents** |
| 서명 | `/s/ Kent Walker`, Corporate Secretary, 2026-12-29 |
| 문서 구성 | `goog-20261224.htm` 본문 + XBRL 표지·스키마·링크베이스 (PUBLIC DOCUMENT COUNT 12). **별도 보도자료 전시(EX-99) 없음** |
| 재무 영향 | 언급 없음(금액·매출·비용 영향 추정 없음) |
| 그 뒤 제출 | 12-30 09:50 KST 기준 Alphabet의 최신 제출은 이 8-K이며, 수정 8-K(8-K/A) 없음 |

`[공식 원문]` [[2]](#ref-2)

8-K의 Item 1.05 본문은 블로그와 문장 단위로 거의 같다. 차이는 주체 표기뿐이다: "Google LLC ('Google'), a subsidiary of Alphabet Inc. ('Alphabet'), experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models."로 시작해, 취약점·두 모델 이름·차단·"no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data"·"no indication that the perpetrator accessed its other models – including its unreleased, next-generation offerings"·"products and operations continue to operate normally"·수사기관 협력까지 블로그와 같은 내용이다. **8-K에는 블로그 마지막 두 단락(공격 캠페인·SAIF·anti-distillation sampling)은 없다.** `[공식 원문]` [[2]](#ref-2)

### 1.3 8-K를 규정에 비춰 보면 — 무엇을 적었고, 무엇을 적지 않았나

SEC는 2023년 최종 규칙(릴리스 33-11216)으로 Form 8-K에 Item 1.05를 신설했다. Item 1.05(a)는 "등록회사가 중요하다고 판단한 사이버보안 사고"에 대해 **사고의 성격·범위·시점의 중요한 측면과, 등록회사에 대한 중요한 영향 또는 중요할 합리적으로 예상되는 영향(재무 상태와 영업실적 포함)** 을 서술하라고 요구한다. 제출 기한은 '발견'이 아니라 '중대성 판단' 시점부터 4영업일이다. 같은 항목의 지침 2는 아직 밝힐 수 없는 정보가 있으면 그렇다고 적고, 알게 된 뒤 4영업일 안에 수정 8-K로 보완하라고 한다. `[공식 원문]` [[42]](#ref-42)

Alphabet 8-K를 그 문언에 비추면 이렇게 보인다. `[추론]`

- **적은 것**: 사고 시점(12-24·25), 성격(독립형 클라우드 테스트 환경 침입·직원 자격증명 관련 취약점 악용), 대상(두 모델의 코드 사본), 차단, 부정적 징후 부재, 제품 정상, 수사기관 협력.
- **적지 않은 것**: 유출 규모·분량, 취약점의 기술적 성격, 공격자, **재무·영업 영향 추정**, "아직 확인되지 않아 밝힐 수 없다"는 지침 2 형식의 문장.
- **해석**: Item 1.05가 요구하는 '중요한 영향' 서술이 사실상 비어 있고, 블로그 본문을 그대로 옮긴 한 단락이 전부다. 규정이 요구하는 '성격·범위·시점' 중 '범위(scope)'도 정성적으로만 적혀 있다. 다만 Item 1.05의 지침 4는 "대응이나 취약점에 관한 기술 정보를 대응·교정을 방해할 정도로 자세히 공개할 필요는 없다"고 허용하므로, 이 간결함 자체가 규정 위반이라고 단정할 수는 없다. **항목이 Item 1.05로 분류됐다는 사실만으로, Alphabet이 이 사건을 '중요하다'고 판단했음을 알 수 있다.**

---

## 2. 타임라인 · 확인된 사실 · 미확인 사항

### 2.1 타임라인 (KST 기준)

| 시점 (KST) | 일어난 일 | 근거 |
| --- | --- | --- |
| 2026-09-30 | Gemini 4 Argon 발표. Fairwind 사이버 방어자 대상 우선 제공 | [[12]](#ref-12) |
| 2026-10-13 | Gemini 4 Argon 전면 출시(유료 API·Ultra 구독자 등) | [[13]](#ref-13) |
| 2026-10-28 | Gemini 4 Carbon 발표 — "가장 강력한 모델", Fairwind 사이버 방어자 우선 개방 | [[6]](#ref-6) |
| 2026-11-10 | Gemini 4 Carbon 전면 출시(유료 개발자·기업·Ultra 구독자), 모델 카드·Safety & Security Report 공개 | [[3]](#ref-3) [[4]](#ref-4) [[5]](#ref-5) |
| 2026-11-12 | Gemini 4 Hydrogen 출시 — 무료 티어 포함 '모두에게', Carbon에서 파생 | [[7]](#ref-7) [[8]](#ref-8) |
| 2026-11-18 | Gemini 4 Neon 출시 — Carbon에서 파생, Gemini 앱 모델 선택기 재편 | [[10]](#ref-10) [[11]](#ref-11) [[32]](#ref-32) |
| **2026-12-24~25** | **독립형 클라우드 테스트 환경 침입. 직원 자격증명 관련 취약점 악용, Hydrogen·Carbon 코드 사본 획득. 보안팀이 접근 차단** | [[1]](#ref-1) [[2]](#ref-2) |
| 2026-12-27 23:50 | Google DeepMind, Carbon·Neon 대상 cryptanalysis 안전장치 발표(침입 이틀 뒤, 사건과 연결 안 함) | [[14]](#ref-14) [[29]](#ref-29) |
| 2026-12-29 23:00 | Google 보안 블로그 게시(14:00 UTC) | [[1]](#ref-1) |
| 2026-12-29 23:24 | Alphabet 8-K 접수(09:24:27 ET) | [[2]](#ref-2) |
| 2026-12-29 밤~30 새벽 | Reuters·CNBC·The Guardian·The Register·BleepingComputer·The Hacker News·SecurityWeek·CyberScoop·VentureBeat 보도. Reuters: "Alphabet 주가 거의 2% 하락 후 낙폭 축소". FT(Decrypt 인용): FBI 수사 | [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22) [[23]](#ref-23) [[24]](#ref-24) [[25]](#ref-25) [[26]](#ref-26) [[27]](#ref-27) [[28]](#ref-28) [[29]](#ref-29) |
| 2026-12-30 09:50 | 추가 공식 발표 없음. HN 스레드 1,498점·745댓글 | [[31]](#ref-31) |

### 2.2 확인된 사실 (공식 원문 기준)

| # | 내용 | 근거 |
| --- | --- | --- |
| 1 | 2026-12-24·25 이틀, Gemini 모델을 호스팅하는 **독립형(standalone) 클라우드 테스트 환경**에 사이버 침입이 있었다 | [[1]](#ref-1) [[2]](#ref-2) |
| 2 | 공격자는 **직원 자격증명과 관련된 취약점(vulnerability involving an employee credential)** 을 악용했다 | [[1]](#ref-1) [[2]](#ref-2) |
| 3 | 공격자는 **널리 제공되는 두 AI 모델 — Gemini 4 Hydrogen, Gemini 4 Carbon — 의 버전에서 코드 사본(copies of code)** 을 획득했다 | [[1]](#ref-1) [[2]](#ref-2) |
| 4 | Google 보안팀이 테스트 환경에 대한 공격자 접근을 차단했다 | [[1]](#ref-1) [[2]](#ref-2) |
| 5 | 모델 변조(model tampering), 내부자 개입, 고객·사용자·학습 데이터 무단 접근의 징후는 없다(구글 조사 기준) | [[1]](#ref-1) [[2]](#ref-2) |
| 6 | 미공개 차세대 모델을 포함해 다른 모델에 접근한 징후는 없다(구글 조사 기준) | [[1]](#ref-1) [[2]](#ref-2) |
| 7 | 제품과 운영은 정상 가동 중이고, 구글은 법집행기관과 협력해 사건을 조사하고 공격자를 특정 중이다 | [[1]](#ref-1) [[2]](#ref-2) |
| 8 | 구글은 "Google과 다른 AI 기업"의 모델 코드에 대한 접근·증류·유출 시도가 여럿 있었다고 밝혔다 | [[1]](#ref-1) |
| 9 | 구글은 자동 탐지·anti-distillation sampling·신속한 계정 제재를 SAIF의 계층 통제와 결합한다고 밝혔다 | [[1]](#ref-1) |
| 10 | Alphabet은 12-29 09:24:27 ET에 Form 8-K Item 1.05로 이를 접수했다(보고 기산일 12-24, 서명 Kent Walker, 재무 영향·전시 없음) | [[2]](#ref-2) |
| 11 | Reuters 보도: Alphabet 주가는 장중 거의 2% 하락했다가 낙폭을 줄였다. Reuters는 전문가들의 말로 이 사건을 "주요 실리콘밸리 기업의 AI 기술 도난이 공개적으로 알려진 첫 사례"로 소개했다 | [[20]](#ref-20) |
| 12 | FT 보도(Decrypt 인용): FBI가 수사 중이고, FBI는 확인도 부인도 하지 않았다 | [[29]](#ref-29) |

### 2.3 미확인 사항 (단정하지 않는다)

| 항목 | 공개 상태 | 어디서 언급됐나 |
| --- | --- | --- |
| 취약점의 정확한 성격 | "직원 자격증명과 관련된 취약점"만 공개. 피싱·비밀번호·토큰·서비스 계정·권한 상승 여부, 관련 직원·자격증명 수 **모름** | [[1]](#ref-1) [[2]](#ref-2) [[23]](#ref-23) [[28]](#ref-28) |
| 유출된 코드의 구성 | "copies of code"가 모델 정의·설정인지, 학습 파이프라인인지, 추론·서빙 스택인지, 커널·평가·안전 분류기인지 **모름** | [[1]](#ref-1) [[20]](#ref-20) |
| 유출 분량 | **모름**. 어느 매체도 분량을 보도하지 않았다 | [[21]](#ref-21) [[23]](#ref-23) |
| **모델 가중치 포함 여부** | 구글은 "code"라고만 했고 "weights"는 쓰지 않았다. 가중치가 애초에 그 환경에 있었는지도 **모름** | [[20]](#ref-20) [[24]](#ref-24) [[25]](#ref-25) [[26]](#ref-26) [[28]](#ref-28) |
| 접근 지속 시간·탐지 시점 | **모름**. "보안팀이 최근(recently) 식별"했다고만 함 | [[1]](#ref-1) |
| 공격자 정체·배후 | **모름**. 법집행기관과 특정 중. 중국·러시아 등 수혜국 추측은 전문가 견해일 뿐 | [[29]](#ref-29) |
| 공격에 AI 도구가 쓰였는지 | 구글 응답 불가(수사 협력). BleepingComputer·가디언은 AI 공격 도구(ARTEX·Cairn) 흐름을 맥락으로 언급했으나 미확인 | [[21]](#ref-21) [[26]](#ref-26) |
| 12-27 cryptanalysis 안전장치와의 관련성 | 구글은 침입과 연결하지 않았다(같은 주). 관련 여부 **모름** | [[14]](#ref-14) [[29]](#ref-29) |
| 다른 기업도 피해를 봤는지 | 구글은 "다른 AI 기업"을 이름 없이 언급. 해당 기업이 누구인지 **모름** | [[1]](#ref-1) |
| 독립 감사·포렌식 | 공개된 외부 감사·포렌식 보고서 없음. 8-K와 블로그는 구글 자체 조사 결과 | [[2]](#ref-2) [[31]](#ref-31) |

---

## 3. Gemini 4 Hydrogen·Carbon은 어떤 모델인가

### 3.1 Gemini 4 패밀리 지도

Google이 2026년 하반기에 공개한 Gemini 4 계열 네 모델을 모델 카드·출시 블로그·Cloud 문서 기준으로 정리하면 아래와 같다. `[공식 원문]` [[3]](#ref-3) [[5]](#ref-5) [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9) [[10]](#ref-10) [[11]](#ref-11) [[12]](#ref-12) [[13]](#ref-13)

| 모델 | 발표 / 출시(GA) | 포지션 | 계보(모델 카드) | 가격(입력 / 출력, 1M 토큰) | 컨텍스트 | 특징 |
| --- | --- | --- | --- | --- | --- | --- |
| **Gemini 4 Argon** | 09-30 / 10-13 | 첫 프런티어. 깊은 추론·장기 작업 | (기준 모델) | $2 / $10 (11-30까지 도입가) → 이후 $4 / $20 | 입력·출력 합산 1M | AA Index v5.0 **50** |
| **Gemini 4 Carbon** | 10-28 / 11-10 | 최상위. 장기 에이전트·복잡한 지식 노동·SW 엔지니어링·**사이버보안**·과학 추론 | **Argon 기반** | $2 / $10 (11-30까지) → 이후 $4 / $20 | 1M | AA Index v5.0 **59**. 사이버 역량은 Fairwind 검증 방어자 채널 포함 |
| **Gemini 4 Hydrogen** | 11-12 / 11-12 | '모두에게' — 일상 코딩·에이전트 작업의 속도·효율 | **Carbon에서 파생** | **$1.50 / $7.50** (1M 전 구간 균일) | 1M | AA Index 51(기본 high)·54(xhigh). thinking 4단계(low·medium·high 기본·xhigh). 무료 티어·Gemini 앱·Search 포함 |
| **Gemini 4 Neon** | 11-18 / 11-18 | 깊이와 효율의 균형. 고빈도 프로덕션 워크플로 | **Carbon에서 파생** | $3 / $15 (캐시 입력 $0.15) | 1M | AA Index 61(xhigh, 전체 3위). Gemini 앱에서 Argon 대체 |

세 모델(Carbon·Hydrogen·Neon)의 모델 카드 모두 지식 컷오프를 **2026년 3월**로 적는다. Neon이 Gemini 앱에서 Argon을 대체했다는 점은 9to5Google 보도 기준이다. `[공식 원문]` [[3]](#ref-3) [[8]](#ref-8) [[11]](#ref-11) [[32]](#ref-32)

### 3.2 Gemini 4 Carbon — 왜 '최상위'이고 무엇이 제한되는가

Carbon은 구글이 "우리 모델 중 가장 강력"하다고 소개한 모델이다. 10-28 발표 당시에는 미국 정부의 출시 전 모델 테스트 자발적 절차에 참여하며 **Fairwind Program의 검증된 사이버 방어자 일부**에게만 먼저 열었고, 11-10에 유료 개발자·기업·Google AI Ultra 구독자에게 전면 출시했다. `[공식 원문]` [[5]](#ref-5) [[6]](#ref-6)

- **강점**: 장기 호라이즌 에이전트 워크플로, 복잡한 지식 노동, 소프트웨어 엔지니어링, **사이버보안**, 과학적 추론. 모델 카드 기준 AA Index v5.0 59, Terminal-Bench 4.0 65.2%, 자율 패치 벤치마크 CWE-bench 71.0%(Argon 68.0%), ExploitGym 54.8%(Argon 42.0%), SEC-bench Pro 88.2%. `[공식 원문]` [[3]](#ref-3) [[4]](#ref-4)
- **가드레일**: 사이버 역량은 Fairwind 채널과 검증된 방어자에게만 열린다. 모델 카드는 "사이버보안 벤치마크 결과는 Fairwind Program을 통한 접근 기준"이라고 명시한다. `[공식 원문]` [[3]](#ref-3)
- **보도의 요약과 공식 문서의 차이**: Reuters는 Carbon을 "사이버보안 역량이 뛰어나 안전상 일반 대중에게 공개되지 않은 모델"로 요약했다. 그러나 구글 문서 기준으로는 **모델 자체는 11-10에 유료 API·Ultra 구독자에게 공개**됐고, **사이버 역량 접근만** Fairwind로 제한된다. 두 문장은 같은 사실의 다른 요약이지만, '비공개 모델'로 읽으면 틀린다. `[보도]`+`[공식 원문]` [[20]](#ref-20) [[3]](#ref-3) [[5]](#ref-5)

### 3.3 Gemini 4 Hydrogen — '모두에게' 모델

Hydrogen은 "최첨단 지능을 모두에게"를 내건 모델로, 깊은 추론보다 **빠른 실행**에 맞춰져 있다. Carbon에서 파생(adapted from Carbon)됐다. 출시 블로그에 따르면 유료 Google AI Studio·Gemini API·Gemini for business·Gemini 앱·Google Search·Antigravity(유료 구독자)에 전면 롤아웃됐고, 무료 티어에서도 쓸 수 있다. 기본 high thinking에서 AA Index 51로 Argon(50)을 넘고, xhigh에서 54에 도달한다고 밝혔다. 1M 컨텍스트 전 구간 균일 가격($1.50/$7.50)이 특징이다. `[공식 원문]` [[7]](#ref-7) [[8]](#ref-8)

### 3.4 왜 하필 이 둘인가 — 확인된 것과 추론

- **확인된 것**: 구글은 두 모델을 "widely available"(널리 제공되는) 모델이라고 불렀다. Hydrogen은 무료 티어까지, Carbon은 유료 개발자·기업·Ultra 구독자에게 공개돼 있었다. 두 모델 모두 모델 카드에 계보가 명시돼 있고(Argon → Carbon → Hydrogen), 같은 계열이다. `[공식 원문]` [[1]](#ref-1) [[3]](#ref-3) [[8]](#ref-8)
- **추론**: 코드 사본 둘이면 같은 계보의 **최상위 티어(Carbon)** 와 **대중 티어(Hydrogen)** 를 함께 덮는다. Neon(11-18 출시, Carbon 파생)이나 Titanium(12-16 공개된 사이버보안 특화 모델, 별도 라인)은 이름에 없었다. 왜 하필 두 버전이 그 테스트 환경에 있었는지는 공개되지 않았다. `[추론]`+`[미확인]` [[10]](#ref-10) [[3]](#ref-3)

---

## 4. "코드 사본(copies of code)" vs "가중치(weights)" — 기술적 의미

### 4.1 모델을 이루는 두 종류의 자산

| 자산 | 무엇인가 | 유출되면 무엇이 가능한가 |
| --- | --- | --- |
| **가중치(weights / parameters)** | 학습이 끝난 뒤 모델 안에 남은 수치 행렬. 모델의 '학습된 능력' 그 자체 | 같은 가중치로 모델을 다시 띄워 재호스팅·파인튜닝하거나, 안전정렬(safety)을 벗겨낼 수 있다. 계산 자원만 있으면 구글 인프라 밖에서 그대로 돌릴 수 있다 |
| **코드(code)** | 가중치 밖의 모든 것: 모델 정의·설정, 학습 파이프라인(데이터 처리·SFT·RL·보상 설계), 추론·서빙 스택(스케줄링·배치·양자화·커널·캐시), 평가 도구, 안전 분류기, 배포 설정 등 | **방법(methods)을 배운다.** 설계 선택·튜닝 비법·가드레일 구조·성능 최적화 기법은 경쟁사에 유용하지만, 가중치 없이 같은 모델을 그대로 재현할 수는 없다 |

위 '코드'의 세부 목록은 일반적인 대형 언어 모델 스택을 기준으로 정리한 것이고, **구글이 실제로 유출됐다고 밝힌 코드의 범위는 아니다**. 구글은 "copies of code"라고만 했다. `[추론]`+`[미확인]` [[1]](#ref-1) [[20]](#ref-20)

### 4.2 전문가와 보도가 본 것

- **Reuters(전문가 인용)**: SentinelOne의 Juan Andres Guerrero-Saade는 "가정컨대 '모델 코드'가 그들의 추론 스택이나 주변 시스템을 뜻한다면 그리 걱정할 일이 아니다. 그러나 '모델 가중치'를 가리키는 모호한 표현이라면 이야기는 전혀 다른 수준이 된다. 모델 가중치는 AI 산업의 왕관 보석(crown jewels)으로 여겨진다. 매우 값비싼 데이터·연산 파이프라인이 압축된 결과이고, 공격자는 그걸로 구글 제공물의 일부를 복제하는 데 쓸 수 있었을 것"이라고 말했다. `[외부 주장]` [[20]](#ref-20)
- **Reuters(업계 반응)**: Semgrep 창업자 Isaac Evans는 "주요 AI 기업의 코드 도난이 공개적으로 알려진 첫 사례"라며 "구글이 보안에 뛰어나서 다른 회사보다 이런 유출을 더 잘 탐지했기 때문일 수 있다"고 했다. `[외부 주장]` [[20]](#ref-20)
- **The Register**: "구글은 침입자가 모델 가중치에 접근했는지는 말하지 않았다… 추측컨대 이는 적대적 기업이나 국가 배후의 계산된 지식재산 절도로 보인다"고 적었다. 같은 글은 **증류(distillation)는 침입해 코드를 훔치는 것과 다르고 그 자체로 불법은 아니다**라고 선을 그었다. `[보도]`+`[외부 추측]` [[25]](#ref-25)
- **Financial Times 보도(Decrypt 인용)**: 사정을 아는 한 관계자는 stolen code만으로 두 모델을 재현하는 것은 "어렵다(hard)"고 했다. 전직 영국 고위 보안 당국자는 가중치가 유출되면 누군가가 모델의 안전장치를 벗겨낼 수 있다고 경고했다. 전 FBI 사이버국 부국장 출신인 Halcyon의 Cynthia Kaiser는 중국·러시아 같은 나라가 유출 코드의 유력 수혜자일 수 있다고 말했다(전문가 견해). `[보도]`+`[외부 주장]` [[29]](#ref-29)
- **CyberScoop**: Mindgard의 Fergal Glynn은 "사본은 공격자가 보이지 않는 곳에서 연습할 곳을 준다. 오늘 추출된 모델은 내일의 실제 배포를 겨냥한 프롬프트 인젝션·탈옥·회피 실험대로 쓰인다"고 말했다. `[외부 주장]` [[24]](#ref-24)
- **VentureBeat**: Bedrock Data 보안책임자 George Gerchow는 "가장 많은 팀은 미리 읽기(reads)를 로깅하고 있었을 때만 알 수 있다. 모델을 복사해도 원본 파일은 제자리에 그대로 있기 때문"이라고 말했다. 그는 또 팀들이 테스트 환경에서는 엔지니어링 조직 전체에 관리자 권한을 주고 노트북·설정 파일에 접근 키를 남기며, "그러면 진짜 모델 코드와 가중치가 그 환경으로 복사되고, 임시 셋업은 테스트가 끝난 뒤에도 몇 달씩 남는다"고 지적했다. `[외부 주장]` [[28]](#ref-28)

### 4.3 Hacker News의 질문들 (1,498점·745댓글, 조회 시점)

HN 스레드(item 51104011)에서 바로 나온 질문이 핵심을 찌른다. `[보도: 커뮤니티 토론]` [[31]](#ref-31)

- "**가중치도 코드로 치나(Are weights considered to be code)?**" — "가중치는 크지만 모델을 정의하는 코드는 크지 않다"는 답이 달렸다.
- "가중치는 테라바이트 단위라 유출되면 눈에 띄지 않겠나" — 공개 가중치 모델 중에도 비양자화 FP16 기준 1TB를 넘는 모델이 있고, 여러 GPU에 텐서·파이프라인 병렬로 나눠 올린다는 논의가 이어졌다. 바이트(GB)와 비트(gbps)를 혼동하지 말라는 정정도 붙었다.
- "**구글처럼 제로트러스트·보안키를 쓰는 곳도 직원 자격증명을 겨냥한 공격은 못 막는데, 나머지는 어떡하나**"는 탄식과, "다른 연구소도 당했을 수 있지만 탐지·공개하지 않았을 수 있다"는 회의가 함께 나왔다. "오히려 구글이 이걸 탐지한 게 보안이 뛰어나다는 증거"라는 반응도 있었다.

### 4.4 경우별 의미 — 이 사건의 무게는 무엇에 달려 있나

| 유출됐다고 가정한 대상 | 경쟁사·공격자에게 주는 것 | 이 사건과의 관계 |
| --- | --- | --- |
| 추론·서빙 스택 코드만 | 서빙 효율·스케줄링·커널·양자화 등 엔지니어링 기법. 성능 최적화의 지름길 | 구글이 "code"라고 말한 범위 안. 전문가들은 "치명적이지 않음"으로 평가 [[20]](#ref-20) |
| 학습 파이프라인·레시피·보상 설계 | 모델 개발 공정의 설계도. 학습 비용·시행착오를 줄임 | "code"에 포함될 수 있으나 **미확인** [[1]](#ref-1) |
| 안전 분류기·가드레일 코드 | 우회·회피 연구의 실험대(사본으로 탈옥·프롬프트 인젝션 연습) | 이번 사본이 그런 코드를 포함하는지 **미확인**. 다만 사본 자체가 "연습장"이 된다는 전문가 지적 [[24]](#ref-24) [[28]](#ref-28) |
| **모델 가중치** | 모델 재호스팅·파인튜닝·안전장치 제거 가능. 재현에 막대한 연산이 성립하면 '왕관 보석'의 이동 | **구글은 언급하지 않음.** 8-K에도 없음 [[2]](#ref-2) [[20]](#ref-20) |
| 고객·사용자·학습 데이터 | 개인정보·학습 코퍼스 | "접근 징후 없음"이라고 공시 [[1]](#ref-1) [[2]](#ref-2) |

---

## 5. 구글의 대응 체계 — SAIF · anti-distillation sampling

### 5.1 SAIF(Secure AI Framework) — 계층 방어와 '모델 반출' 위험

SAIF는 구글이 2023-06-08에 공개한 AI 보안 프레임워크다. "기존 보안 기반을 AI 생태계로 확장, 탐지·대응을 AI 위협으로 확대, 적대적 입력에 대한 자동화 방어, 플랫폼 수준 통제의 일관화, 테스트·사고 피드백에 따른 적응형 통제, 비즈니스 맥락에서 AI 위험 평가" 여섯 요소로 출발했고, 2025-10-06 SAIF 2.0으로 에이전트 위험 지도(Agent risk map)와 에이전트 통제 지침을 더했다. `[공식 원문]` [[16]](#ref-16) [[17]](#ref-17)

현재 SAIF Controls 페이지는 통제 항목마다 대응하는 위험을 매핑해 두었다. 이번 사건과 직접 관련된 것은 **Model Exfiltration(모델 반출)** 위험이며, 여기 매핑된 통제에 **모델·데이터 인벤토리 관리(Model and Data Inventory Management)**, **모델·데이터 접근 통제(Model and Data Access Controls)**, **기본 보안 ML 도구(secure-by-default ML tooling)** 등이 있다. `[공식 원문]` [[18]](#ref-18)

### 5.2 Gemini 4 Carbon 안전 보고서 §3.5 — "가중치는 매개 인터페이스 뒤에"

Gemini 4 Carbon Safety & Security Report(2026-11)의 §3.5 "Security Mitigations"는 구글이 모델과 '모델 파라미터'를 어떻게 지키는지 비교적 구체적으로 적어 둔 공개 문서다. 요지: `[공식 원문]` [[4]](#ref-4)

- SAIF는 데이터·인프라·모델·애플리케이션의 **모든 계층에 보안을 내장하는 심층 방어(defense-in-depth)** 접근이다.
- SAIF와 공통 보안 인프라 위에서 ID·접근 관리, 물리 보안, 레드팀, 엔드포인트 보안, 인프라 강화, 취약점 리포팅 프로그램, 위협 탐지·대응을 구현한다.
- 핵심 요소: "**모델 상호작용의 대부분을 모델 가중치에 관해 허용 가능한 행위를 제한하는 강화된 매개 인터페이스(mediated interfaces)로 라우팅**"해, 전체 모델 생명주기에 걸쳐 가중치에 직접 접근하는 인원·시스템의 수를 줄인다.
- 보안 수준은 RAND 모델 보안 프레임워크 기준으로 **RAND SL2를 기본**으로 하고, 내부자 위협과 자원 많은 비국가 외부 행위자에 대한 추가 조치를 얹은 **'SL2+'** 를 적용 중이며, **RAND SL3를 목표**로 한다. 내부자 위험 전담팀, 민감 접근 인원의 강화된 배경 조사, 학습 데이터 변조 검토, 신뢰할 수 없는 입력용 샌드박스, APT급 레드팀, 24/7 위협 헌팅 등이 SL2 밖의 조치다.

**추론**: 이번에 침입이 일어난 곳은 "독립형 클라우드 테스트 환경"이었다. 보고서에 적힌 SAIF·SL2+ 통제는 생산 모델과 가중치를 매개 인터페이스 뒤에 두는 구조인데, 테스트 환경은 그 구조와 다른 경계에 있었을 가능성이 크다. 다만 그 환경에 가중치가 있었는지는 공개되지 않았다. `[추론]` [[4]](#ref-4) [[1]](#ref-1)

### 5.3 Carbon 보고서 §4.3 — '증류 방지 스택'이 공개 문서에 적힌 내용

같은 보고서 §4.3 "Model Distillation"은 이번 블로그가 부른 '증류 방지' 체계를 상위 수준에서 요약한다. `[공식 원문]` [[4]](#ref-4)

- Gemini의 무단 증류는 이용약관(Google Cloud Platform ToS, Gemini API ToS, Google ToS) 위반이며, 증류된 역량은 적절한 안전장치 없이 배포될 수 있어 **간접적 안전 위험**도 만든다.
- 구글은 **실시간 방어와 오프라인 분류기·에이전트**를 포함한 증류 탐지 스택을 대폭 확장했다. 증류가 탐지되면 실시간 완화와 프로젝트·계정 수준의 제재(enforcement)를 병행한다.
- **여러 계정에 걸친(multi-account) 증류 공격**을 탐지할 수 있고, Gemini 4 Carbon은 **사이버 역량을 겨냥한 증류 캠페인**에 대한 실시간 방어를 추가했다.
- 강한 모델이 내는 **thought signature(생각 서명)와 연관된 추론 흔적(reasoning trace)의 무단 추출** 경로를 차단했고, 교차 모델 추출 완화에 이어 **동일 모델 추론 흔적 추출 완화**도 단계적으로 롤아웃 중이다.

보고서 요약(Executive Summary)에는 "실시간·오프라인 anti-distillation 탐지·제재 스택을 대폭 확장하고 thought signature와 관련된 추론 흔적 무단 추출 경로를 다뤘다"고도 적혀 있다. `[공식 원문]` [[4]](#ref-4)

### 5.4 anti-distillation sampling — 디코딩 단계에서 출력을 '독'으로 만드는 기법

구글이 블로그에서 말한 'anti-distillation sampling'은 같은 이름으로 공개된 카네기멜런대(CMU) 연구팀의 논문 「Antidistillation Sampling」(arXiv:2504.13146v5, 2025-10-26, Savani·Trockman·Feng·Xu·Schwarzschild·Robey·Finzi·Kolter)이 제시한 디코딩 단계 기법과 같은 이름·개념이다. 구글이 이 논문을 구현했다고 밝힌 것은 아니다. `[논문 원문]` [[19]](#ref-19)

- **문제**: 추론 흔적(reasoning trace)을 길게 내는 모델은 그 출력 자체가 다른 모델 학습용 '교사 데이터'가 된다. 출력을 그대로 모으면 적은 비용으로 능력을 복제(증류)할 수 있다.
- **아이디어**: 모델의 **다음 토큰 확률분포를 전략적으로 조금 틀어**, 생성된 추론 흔적이 원래 모델의 유용성(정답률)은 유지하되 그것으로 학습한 학생 모델의 성능은 크게 떨어지게 '오염(poison)'시킨다.
- **논문의 예시 숫자**: MMLU 72%짜리 추론 모델에서 순진하게 탐욕(greedy) 증류를 하면 학생이 최대 52%까지 오른다. 교사가 온도를 높여 정확도를 4%p 잃어도 학생은 여전히 52% 수준이다. 같은 4%p 손실로 antidistillation sampling을 적용하면 학생 정확도가 **40%까지** 내려간다. `[논문 원문]` [[19]](#ref-19)
- **성격 구분**: 이 기법은 API로 응답을 대량 수집해 다른 모델을 학습시키는 **출력 기반 증류**를 겨냥한다. 이번처럼 테스트 환경에 들어와 코드 사본을 가져가는 **침입·반출**과는 공격면이 다르다. 구글의 한 문장은 같은 자산(모델 지식재산)을 노리는 두 위협을 함께 묶어 대응책을 나열한 것이다. `[추론]` [[1]](#ref-1) [[19]](#ref-19)
- Search Engine Journal은 "구글이 anti-distillation sampling을 쓴다고 공식적으로 밝힌 것은 이번이 처음일 수 있다"고 적고, 동 기법을 "토큰 선택 확률을 일부러 바꿔 사용자 답은 유용하게 두면서, 그 출력으로 학습한 다른 모델은 망가지게 하는 것"으로 설명했다. `[보도]` [[30]](#ref-30)

### 5.5 '유출(exfiltration)'과 '증류(distillation)'는 다른 말이다

구글의 블로그는 이 사건을 "접근·증류·유출 시도"의 연장선에 놓았지만, 두 용어는 다르다.

- **유출(exfiltration)**: 이번 사건처럼 접근 권한을 뚫고 코드·데이터를 밖으로 가져가는 침입. The Register는 "증류는 모델을 흉내 내도록 다른 모델을 학습시키는 것이고, 침입해 코드를 훔치는 것과 다르며 그 자체로 불법은 아니다"라고 구분했다. `[보도]` [[25]](#ref-25)
- **증류(distillation / model extraction)**: 정당한 API 접근으로 대량 질의해 출력을 수집하는 방식. 구글 위협 인텔리전스 그룹(GTIG)은 2026-02-12 보고서에서 "2025년 한 해 추적 중인 APT·정보작전 행위자의 프런티어 모델 직접 공격은 관측하지 못했지만, 추론·사고 연쇄를 겨냥한 모델 추출(증류) 공격은 빈번히 관측·차단했다"고 적었다. 비영어권에서 Gemini의 추론 능력을 복제하려는 **10만 프롬프트 이상**의 캠페인도 사례로 들었다. `[공식 원문]` [[15]](#ref-15)
- **대조점**: 2026년 2월 보고서는 "프런티어 모델에 대한 직접 공격 미관측"이라고 했고, 10개월 뒤 12월에는 테스트 환경이 실제로 뚫렸다. 접근 경로가 API 밖 현장(intrusion)으로 넓어졌다는 뜻이다. `[추론]` [[15]](#ref-15) [[1]](#ref-1)

---

## 6. 최근 AI 연구소 보안 동향과의 맥락 (2026년 하반기)

### 6.1 같은 주의 세 사건을 나란히

| | **Google Gemini 4 코드 유출** | **Mistral Vibe 샌드박스** | **Anthropic 'Umber Finch' 모듈** |
| --- | --- | --- | --- |
| 무엇이 문제였나 | 독립형 클라우드 테스트 환경 침입, 두 모델 코드 사본 획득 | Vibe Code·Vibe Work 작업용 임시 샌드박스 일부에 외부인 접근 | Claude Desktop(Windows·macOS)에 문서화되지 않은 기기 지문 수집 모듈 탑재 |
| 시점 | 침입 12-24~25, 공시 12-29 | 샌드박스 생성 11-3~4, 침입 같은 기간, 고객 통지 12-24, 공개 확인 12-27~28 | 테스트 12-15~27, 발견·회수 12-28~29 |
| 누가·어떻게 | 미상. "직원 자격증명 관련 취약점" 악용 | 미상. 침입 경로 미공개 | 회사가 자체 테스트로 투입. 연구자 WildVariable이 역공학으로 발견 |
| 피해·노출 | 모델 코드 사본(가중치 여부 미공개). 고객·사용자·학습 데이터 접근 징후 없음 | 고객 소스코드(GitHub 저장소)·업로드 파일·세션 기록·자격증명 노출 가능. "무엇이 복사됐는지 확인 불가" | 계정 10% 미만(Free·Pro·Max·Ultra)에서 기기 ID·하드웨어·보안 설정·입력 횟수 등 수집(연구자 주장 153개 질의·136개 필드). Anthropic: 대화·문서·입력 내용은 읽지 않음 |
| 대응 | 접근 차단, 8-K 공시, 법집행기관 협력 | 몇 시간 내 차단, 도난 자격증명 폐기, 영향 샌드박스 해제, 고객에 자격증명 회전 권고 | 테스트 종료, 모듈 비활성·제거(20.3155.2), 수집 데이터 삭제, 사과 |
| 성격 | 외부 침입(지식재산 도난) | 외부 침입(고객 데이터·비밀 노출) | 투명성·신뢰 사고(자사 주도) |
| 출처 | [[1]](#ref-1) [[2]](#ref-2) | [[33]](#ref-33) [[34]](#ref-34) [[35]](#ref-35) [[36]](#ref-36) | [[37]](#ref-37) [[38]](#ref-38) [[39]](#ref-39) [[40]](#ref-40) [[41]](#ref-41) |

### 6.2 각 사건의 확인된 범위

**Mistral AI — Vibe 샌드박스 (공개 확인 12-27~28)**

- 미확인 제3자가 2026-11-03·04에 생성돼 공격 당시 활성 상태였던 **제한된 수의 Vibe 샌드박스**에 접근했다. 그 전후에 만들어진 샌드박스는 닿지 않았고, 11-04 이후 Vibe에 공유된 정보는 영향 없다. `[보도]` [[33]](#ref-33) [[36]](#ref-36)
- Mistral은 "각 샌드박스에 어떤 데이터가 있었고 실제로 무엇이 복사됐는지 정확히 확인할 수 없다"며, 사용 방식에 따라 **GitHub 저장소 소스코드, Vibe에 업로드한 파일, Vibe 세션 내용·이력**이 포함됐을 수 있다고 통지했다. 자격증명·비밀을 저장했다면 회전하라고 권고했다. `[보도]` [[33]](#ref-33) [[34]](#ref-34)
- 회사 대변인은 BleepingComputer에 "몇 시간 안에 차단했고, 도난 자격증명을 폐기하고 영향 샌드박스를 전부 해제했다"고 말했다(AFP는 이를 '시스템 자격증명'으로 전했다). 고객 수·발견 시점·침입 경로는 공개되지 않았고, 자체 보안 권고 페이지에도 게시되지 않았다. `[보도]` [[33]](#ref-33) [[35]](#ref-35)
- The Hacker News는 코딩 샌드박스에 사용자 저장소를 읽고 쓰며 PR을 열 수 있는 GitHub 토큰이 들어 있다고 짚었다(사용자 본인 권한과 Mistral GitHub App 권한 중 좁은 쪽으로 제한, 브랜치 보호 우회 불가). 또 GitHub 조직 감사로그의 Git 이벤트 보존 기간이 7일이라 11월 초 기록은 이미 사라졌고, 12-28 기준 도난 토큰이 쓰였다거나 저장소가 바뀐 공개 기록은 없다고 적었다. `[보도]` [[34]](#ref-34)

**Anthropic — 'Umber Finch' (12-28~29 회수)**

- 중국 개발자 WildVariable이 Claude Desktop 20.3155.1을 역공학해 `resources/umber-finch.bin` 모듈을 찾았다. 연구자는 이 모듈이 153회의 네이티브 시스템 질의를 하고 136개 필드 보고서를 만든다고 주장했다(기기 ID·TPM 공개키·하드웨어·보안 소프트웨어·디스크 암호화·VPN·원격 접속·VM/샌드박스 징후, 키보드·마우스 활동 횟수, 유휴·화면 잠금 상태 등). 키 입력 내용이나 마우스 입력 자체를 기록한 증거는 못 찾았다고 했다. `[보도]` [[37]](#ref-37)
- Anthropic은 이 모듈이 **12-15~27 계정 농장·재판매 차단을 위한 사기 방지 테스트**였고, Free·Pro·Max·Ultra 계정 중 10% 미만(Win·macOS 데스크톱 앱)에 적용됐으며, Team·Enterprise·API·Claude Code 터미널 이용자는 제외됐다고 밝혔다. "대화·문서·입력한 것을 읽지 않았다"면서도 "테스트에 필요한 것보다 넓은 코드였고, 수집하지 않은 데이터에 접근할 수 있었을 수 있다"고 인정했다. 테스트는 종료됐고 모듈은 20.3155.2(Windows·macOS)에서 제거됐으며 수집 데이터는 삭제 중이다. `[보도]` [[37]](#ref-37) [[38]](#ref-38) [[39]](#ref-39) [[40]](#ref-40) [[41]](#ref-41)

### 6.3 그 밖의 맥락

- **AI 기반 공격 도구**: BleepingComputer는 2026년 말 취약점 발견·악용·초기 접근을 자동화하는 AI 공격 프레임워크(ARTEX, Cairn)가 늘었고 CISA가 정부 기관·핵심 인프라를 겨냥한 사용을 경고했으며 법무부·반도체 제조사·기술 기업이 피격됐다고 보도했다. 다만 **구글은 이번 사건에 AI 도구가 쓰였는지 밝히지 않았고**, 응답도 하지 않았다. `[보도]` [[21]](#ref-21)
- **DeepMind cryptanalysis 안전장치(12-27)**: DeepMind는 "최근의 암호분석 발전으로 널리 쓰이는 암호 체계가 AI·양자컴퓨터 공격자에게 예전만큼 안전하지 않다"며, 생성형 AI 금지 사용 정책을 더 명시적으로 고치겠다고 하고 **Carbon·Neon**에 '널리 쓰이는 암호 체계를 깨거나 경도 가정을 약화시키거나 복잡도 클래스 격차를 줄이는 용도'를 막는 안전장치를 롤아웃한다고 발표했다. 시점은 침입 이틀 뒤(12-27)지만, 구글은 이 발표를 사건과 연결하지 않았다. `[공식 원문]`+`[보도]` [[14]](#ref-14) [[29]](#ref-29)

---

## 7. 백엔드·클라우드·보안 실무 관점 시사점

### 7.1 '테스트 환경'이라는 라벨은 경계를 만들지 않는다

- 공개된 사건 설명의 첫 구절이 "**독립형(standalone) 클라우드 테스트 환경**"이다. 생산 서비스가 아니라 테스트용 환경이었는데도, 그 안에 **현역 모델 두 개의 코드 사본**이 있었다. `[공식 원문]` [[1]](#ref-1) [[2]](#ref-2)
- 실무 체크: 비프로덕션·스테이징·테스트 환경에 **프로덕션 코드·모델 아티팩트·설정·시크릿이 복사돼 있는가**를 먼저 인벤토리한다. SAIF가 'Model Exfiltration' 위험에 매핑한 통제가 정확히 **Model and Data Inventory Management(모델·데이터 인벤토리)** 와 **Model and Data Access Controls(접근 통제)** 다. `[공식 원문]` [[18]](#ref-18)
- 테스트 환경은 보안 통제가 생산 환경보다 느슨해지기 쉽다(VentureBeat 전문가 지적: 테스트 환경에 관리자 권한을 넓게 주고 노트북·설정 파일에 키를 남기며, 임시 셋업이 몇 달씩 남는다). `[외부 주장]` [[28]](#ref-28)

### 7.2 경로는 '직원 자격증명' 하나였다 — 자격증명의 폭발 반경을 줄여라

- 구글의 빈칸("a vulnerability involving an employee credential")은 우리 쪽에서 이렇게 바꿔 본다: **사람이 쓰는 비밀번호·토큰·서비스 계정 키가 프로덕션급 코드 저장소에 닿을 수 있나?** 피싱 저항 다중요소 인증(보안키·패스키), 수명 짧은 워크로드 아이덴티티, 상시 장기 키 금지, 브레이크글래스 계정의 격리·알림, 퇴사·휴면 계정 정리. `[추론]` [[1]](#ref-1) [[28]](#ref-28)
- HN에서 "구글처럼 제로트러스트와 보안키를 쓰는 곳도 직원 자격증명을 노리는 공격은 못 막는다"는 반응이 나왔듯, **사람 자격증명은 마지막 경계**다. `[보도: 커뮤니티]` [[31]](#ref-31)

### 7.3 복사는 원본을 지우지 않는다 — 읽기 로깅·이그레스·미끼 아티팩트

- Gerchow의 조언을 실무 체크리스트로 옮기면: `[외부 주장]` [[28]](#ref-28)
  1. **테스트 환경에 남은 것 확인** — 어떤 모델 코드·가중치·설정·키가 들어 있는지.
  2. **누가 다운로드할 수 있는지 추적** — 파일 기준으로, 그룹 상속·서비스 계정을 포함해. "누가 소유하고 왜 모델을 다운로드할 수 있는지 아무도 답하지 못하는 자격증명은 오늘 꺼라"는 말이 인상적이다. 휴면 계정·장기 키·MFA 없는 키를 특히 본다.
  3. **복사가 일어나면 알림이 오는지 확인** — 코드 저장소·모델 스토리지의 모든 다운로드를 **테스트 관리자가 손댈 수 없는 곳**에 로깅하고, 비정상 대량 다운로드·외부 저장소 복사에 알림. 여기에 **미끼 모델 파일(canary)** 을 진짜 옆에 두면 합법적 작업은 절대 열지 않으므로 조기 경보다.
- 구글의 '모델 가중치를 매개 인터페이스 뒤에 둔다'(§3.5)는 원칙과 같은 결이다. 가중치·모델 코드에 직접 닿는 주체를 줄이는 것이 먼저다. `[공식 원문]` [[4]](#ref-4)

### 7.4 공시와 사고 대응 — 8-K Item 1.05를 읽는 법

- Item 1.05는 '발견'이 아니라 '**중대성 판단**'에서 4영업일이 흐른다. 이번 건은 12-24·25 사건, 12-29 접수였다(크리스마스 연휴를 낀 5일 뒤). `[공식 원문]` [[42]](#ref-42) [[2]](#ref-2)
- 그러나 8-K에는 **규모·재무 영향·미확정 정보 고지(instructions 2)** 가 사실상 빠져 있다. '공시했다'와 '규모를 알려 줬다'는 다른 일이다. 사고를 읽을 때는 ① 항목 번호(1.05인가), ② 재무 영향 문장 유무, ③ 수정 8-K(8-K/A)로 뒤에 무엇이 채워지는지를 보면 된다. `[추론]` [[2]](#ref-2) [[42]](#ref-42)
- "no signs of…"는 **구글이 자체 조사에서 찾은 징후가 없다**는 뜻이다. 외부 포렌식 감사가 붙지 않은 한, "없다"가 아니라 "찾지 못했다"로 읽는 것이 정확하다. `[추론]` [[1]](#ref-1) [[2]](#ref-2)

### 7.5 "코드"와 "가중치"를 섞지 않기 — 위협 모델을 나눠 적어라

- 같은 사고에서도 **서빙 스택 코드의 유출**과 **가중치의 유출**은 대응이 전혀 다르다(전자는 설정·자격증명·공격면 공개, 후자는 모델 자산 자체의 이동). 사고 보고서에는 "무엇이 나갔는가"를 자산 단위로 적어야 한다: 가중치 / 학습 파이프라인 / 서빙·추론 / 평가·가드레일 / 고객 데이터. `[추론]` [[20]](#ref-20)
- 사본의 또 다른 위험은 Glynn의 표현 그대로 "**보이지 않는 연습장**"이다 — 공격자는 사본으로 탈옥·프롬프트 인젝션·회피를 미리 시험한 뒤 실제 배포를 노릴 수 있다. 가드레일 코드·안전 분류기 사본은 그 실험의 방향을 알려 준다. `[외부 주장]` [[24]](#ref-24)

### 7.6 Gemini API·클라우드 이용자 입장에서는

- 구글은 **고객·사용자·학습 데이터 무단 접근 징후 없음**, **제품·운영 정상**이라고 공시했다. 이번 사건 공지 기준으로 API 이용자가 회전해야 할 자격증명이나 당장 조치할 것은 공개되지 않았다. `[공식 원문]` [[1]](#ref-1) [[2]](#ref-2)
- 다만 두 가지는 염두에 둘 만하다. ① 상류(모델 제공자)의 보안 태세는 곧 내 서비스의 공급망 위험이다(`[추론]`). ② 이번 사건에 이름이 오른 Carbon·Hydrogen과 12-27 cryptanalysis 가드레일 대상인 Carbon·Neon은 같은 Gemini 4 라인이다. 가드레일 변경(오탐·거절)은 API 동작에 영향을 줄 수 있으니 12-27 DeepMind 발표도 함께 읽어 두는 것이 좋다. `[추론]` [[14]](#ref-14) [[30]](#ref-30)

### 7.7 남는 질문과 관전 포인트

1. **가중치가 그 환경에 있었는가** — 구글의 수정 8-K·후속 공지·수사기관 발표에서 이 질문에 답이 나오는지.
2. **취약점의 성격** — 피싱인지, 토큰 탈취인지, 서비스 계정 오용인지. 같은 수법이 다른 환경에 적용될 수 있는지가 여기서 갈린다.
3. **다른 기업 피해** — 구글은 "Google과 다른 AI 기업"의 코드에 대한 시도가 있었다고만 했다. Mistral 샌드박스 건(11월 침입)과 같은 캠페인인지는 공개되지 않았다. `[미확인]` [[33]](#ref-33)
4. **12-27 cryptanalysis 안전장치와의 시점 겹침** — 침입 이틀 뒤였다. 구글은 연결하지 않았지만, Carbon의 사이버 역량이 왜 가드레일 대상이 됐는지의 맥락으로 읽힌다. `[추론]` [[14]](#ref-14) [[29]](#ref-29)
5. **'첫 공개 사례'라는 평가** — Reuters가 인용한 Semgrep CEO의 말처럼, 탐지되지 않았거나 공개되지 않았을 사례가 더 있을 수 있다. `[외부 주장]` [[20]](#ref-20)

---

## 8. 이 글의 참고: 오늘의 데일리 브리핑과 이전 글

- 같은 사건은 오늘 아침 [데일리 AI·Kubernetes·프리랜서 브리핑 2026-12-30](/2026/12/30/daily-ai-k8s-briefing/)의 보안 섹션과 특집에서도 다뤘다. 이 글은 그 브리핑의 요약을 1차 문서(블로그·8-K·모델 카드·안전 보고서)로 다시 대조하고, '코드 vs 가중치'·'SAIF·anti-distillation sampling'·'실무 시사점'을 깊게 편 확장판이다.
- Gemini 계열 모델의 1차 문서는 [Gemini 4 Hydrogen Model Card](https://deepmind.google/models/model-cards/gemini-4-hydrogen/), [Gemini 4 Carbon Model Card](https://deepmind.google/models/model-cards/gemini-4-carbon/)에서 볼 수 있다. 사이버보안 특화 모델 Gemini Titanium(12-16 공개)은 [따로 정리한 팩트체크 글](/2026/12/17/gemini-titanium-8-benchmarks-fact-check/)이 있다.

---

## References

**1차 문서 (Google·Alphabet·관련 논문)**

- <a id="ref-1"></a>[1] Google Blog, Heather Adkins·Chris Betz, "Unauthorized exfiltration from a testing environment" (2026-12-29 14:00 UTC) — <https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>
- <a id="ref-2"></a>[2] SEC EDGAR, Alphabet Inc. Form 8-K (accession `0001652044-26-000091`, filed 2026-12-29, date of report 2026-12-24, Item 1.05, signed Kent Walker) — 본문 <https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm> · 전체 텍스트 <https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/0001652044-26-000091.txt> · 제출 목록 <https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/index.json> · Alphabet 제출 이력 <https://data.sec.gov/submissions/CIK0001652044.json> (2026-12-30 09:50 KST 조회)
- <a id="ref-3"></a>[3] Google DeepMind, "Gemini 4 Carbon — Model Card" (2026-11-10) — <https://deepmind.google/models/model-cards/gemini-4-carbon/>
- <a id="ref-4"></a>[4] Google DeepMind, "Gemini 4 Carbon — Safety & Security Report" (2026-11, PDF; §3.5 Security Mitigations, §4.3 Model Distillation, Executive Summary) — <https://storage.googleapis.com/deepmind-media/gemini/gemini_4_carbon_safety_report.pdf>
- <a id="ref-5"></a>[5] Google Blog, Koray Kavukcuoglu, "Gemini 4 Carbon is now available" (2026-11-10) — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/>
- <a id="ref-6"></a>[6] Google Blog, Koray Kavukcuoglu, "Introducing Gemini 4 Carbon" (2026-10-28) — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/>
- <a id="ref-7"></a>[7] Google Blog, Koray Kavukcuoglu, "Introducing Gemini 4 Hydrogen" (2026-11-12, last updated 11-16) — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/>
- <a id="ref-8"></a>[8] Google DeepMind, "Gemini 4 Hydrogen — Model Card" (2026-11-12) — <https://deepmind.google/models/model-cards/gemini-4-hydrogen/>
- <a id="ref-9"></a>[9] Google Cloud Documentation, "Gemini Hydrogen"·"Gemini Carbon" 모델 페이지 (GA 릴리스 2026-11-12 / 2026-11-10, last updated 2026-12-25) — <https://docs.cloud.google.com/gemini/platform/models/gemini/4-hydrogen> · <https://docs.cloud.google.com/gemini/platform/models/gemini/4-carbon>
- <a id="ref-10"></a>[10] Google Blog, Koray Kavukcuoglu, "Introducing Gemini 4 Neon" (2026-11-18) — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/>
- <a id="ref-11"></a>[11] Google DeepMind, "Gemini 4 Neon — Model Card" (2026-11-18) — <https://deepmind.google/models/model-cards/gemini-4-neon/>
- <a id="ref-12"></a>[12] Google Blog, Koray Kavukcuoglu, "Introducing Gemini 4 Argon" (2026-09-30) — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/>
- <a id="ref-13"></a>[13] Google Blog, Koray Kavukcuoglu, "Gemini 4 Argon is now available for everyone" (2026-10-13) — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/>
- <a id="ref-14"></a>[14] Google DeepMind, "Dedicated cryptanalysis safeguards for Gemini" (2026-12-27 14:50 UTC) — <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>
- <a id="ref-15"></a>[15] Google Threat Intelligence Group, "GTIG AI Threat Tracker: Distillation, Experimentation, and (Continued) Integration of AI for Adversarial Use" (2026-02-12) — <https://cloud.google.com/blog/topics/threat-intelligence/distillation-experimentation-integration-ai-adversarial-use>
- <a id="ref-16"></a>[16] Google Blog, Royal Hansen·Phil Venables, "Introducing Google's Secure AI Framework" (2023-06-08) — <https://blog.google/innovation-and-ai/technology/safety-security/introducing-googles-secure-ai-framework/>
- <a id="ref-17"></a>[17] Google Blog, Evan Kotsovinos, "How we're securing the AI frontier" (SAIF 2.0, 2025-10-06) — <https://blog.google/innovation-and-ai/technology/safety-security/ai-security-frontier-strategy-tools/>
- <a id="ref-18"></a>[18] SAIF, "Security Controls for Generative AI Systems" (Controls) — <https://saif.google/secure-ai-framework/controls>
- <a id="ref-19"></a>[19] Yash Savani·Asher Trockman·Zhili Feng·Yixuan Even Xu·Avi Schwarzschild·Alexander Robey·Marc Finzi·J. Zico Kolter (CMU), "Antidistillation Sampling", arXiv:2504.13146v5 (2025-10-26) — <https://arxiv.org/abs/2504.13146>
- <a id="ref-42"></a>[42] U.S. SEC, "Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure" 최종 규칙 (Release 33-11216, 2023; Form 8-K Item 1.05 및 지침 1·2·4) — <https://www.sec.gov/files/rules/final/2023/33-11216.pdf> · 요약 가이드 <https://www.sec.gov/resources-small-businesses/small-business-compliance-guides/cybersecurity-risk-management-strategy-governance-incident-disclosure>

**언론 보도·전문가 반응·커뮤니티**

- <a id="ref-20"></a>[20] Reuters (NBC News 게재), Raphael Satter·AJ Vicens, "Google says hacker stole code of two Gemini AI models in data breach" (2026-12-29) — <https://www.nbcnews.com/tech/tech-news/google-says-hacker-stole-code-two-gemini-ai-models-data-breach-rcna616960>
- <a id="ref-21"></a>[21] BleepingComputer, Lawrence Abrams, "Google confirms hackers stole Gemini 4 AI model code in breach" (2026-12-29 10:00 ET) — <https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/>
- <a id="ref-22"></a>[22] The Hacker News, Ravie Lakshmanan, "Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack" (2026-12-29) — <https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html>
- <a id="ref-23"></a>[23] SecurityWeek, Eduard Kovacs, "Google Working to Identify Hacker Who Stole Gemini AI Code" (2026-12-29 12:58 ET) — <https://www.securityweek.com/google-working-to-identify-hacker-who-stole-gemini-ai-code/>
- <a id="ref-24"></a>[24] CyberScoop, Tim Starks, "Hackers made off with Google's AI code, company says in SEC disclosure" (2026-12-29) — <https://cyberscoop.com/google-sec-disclosure-gemini-4-carbon-hydrogen-code-theft-breach/>
- <a id="ref-25"></a>[25] The Register, Matt Rosoff, "Google cries thief as attacker steals code from two AI models" (2026-12-29 23:24 UTC) — <https://www.theregister.com/cyber-crime/2026/12/29/google-cries-thief-as-attacker-steals-code-from-two-ai-models/5318581>
- <a id="ref-26"></a>[26] The Guardian, Dan Milmo·Edward Helmore, "Cyber-attackers steal code linked to Google's Gemini AI models" (2026-12-29) — <https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas>
- <a id="ref-27"></a>[27] CNBC, Caleigh Keating, "Google says attacker stole code of Gemini AI models in cyber breach" (2026-12-29) — <https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html>
- <a id="ref-28"></a>[28] VentureBeat, Louis Columbus, "An attacker copied Gemini 4 code from a Google test environment. Here are 3 security checks for yours." (2026-12-29 15:15 PT) — <https://venturebeat.com/security/an-attacker-copied-gemini-4-code-from-a-google-test-environment-here-are-3-security-checks-for-yours>
- <a id="ref-29"></a>[29] Decrypt (Financial Times 보도 인용), Jose Antonio Lanz, "FBI Investigates Hack That Stole Code From Google's Most Powerful AI Model" (2026-12-29 20:34 UTC) — <https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model>
- <a id="ref-30"></a>[30] Search Engine Journal, Roger Montti, "Google Confirms Gemini Code Theft And Anti-Distillation Sampling" (2026-12-29 21:25 UTC) — <https://www.searchenginejournal.com/google-confirms-gemini-code-theft-and-anti-distillation-sampling/603156/>
- <a id="ref-31"></a>[31] Hacker News, "Unauthorized exfiltration from a testing environment (blog.google)" (item 51104011, 2026-12-29 14:16 UTC; 1,498점·745댓글 @ 2026-12-30 09:50 KST 조회) — <https://news.ycombinator.com/item?id=51104011>
- <a id="ref-32"></a>[32] 9to5Google, Abner Li, "Gemini 4 Neon launches: Carbon quality at Flash speeds, for AI Pro" (2026-11-18) — <https://9to5google.com/2026/11/18/gemini-4-neon-announcement/>

**같은 주의 AI 기업 사고 (비교)**

- <a id="ref-33"></a>[33] BleepingComputer, Sergiu Gatlan, "Mistral AI urges Vibe sandbox users to rotate creds after breach" (2026-12-28 10:45) — <https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/>
- <a id="ref-34"></a>[34] The Hacker News, Swati Khandelwal, "Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved" (2026-12-28) — <https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html>
- <a id="ref-35"></a>[35] SecurityWeek, Eduard Kovacs, "Mistral AI Discloses Security Breach Affecting Vibe Users" (2026-12-28 07:15 ET) — <https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/>
- <a id="ref-36"></a>[36] The Next Web, Ana Maria Constantin, "Mistral confirms security incident hit Vibe sandboxes in early November" (2026-12-27) — <https://thenextweb.com/news/mistral-vibe-sandbox-security-incident>
- <a id="ref-37"></a>[37] BleepingComputer, Bill Toulas, "Anthropic removes Claude app system scanner after privacy backlash" (2026-12-28 10:23) — <https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/>
- <a id="ref-38"></a>[38] BleepingComputer, Bill Toulas, "Anthropic says hidden Claude Code data collector impacts 10 percent of users" (2026-12-29 09:43) — <https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/>
- <a id="ref-39"></a>[39] The Verge, Jess Weatherbed, "Anthropic removes Claude feature that silently scanned your devices" (2026-12-29 11:11 UTC) — <https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner>
- <a id="ref-40"></a>[40] Axios, Sam Sabin·Andrew Kay, "Claude users erupt over Anthropic's hidden tracking tool" (2026-12-29) — <https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool>
- <a id="ref-41"></a>[41] The Guardian, Nick Robins-Early, "Anthropic turns off cybersecurity test after AI scanned users' desktops" (2026-12-29) — <https://www.theguardian.com/technology/2026/dec/29/anthropic-fraud-prevention-test-ai-users-data-scan>
