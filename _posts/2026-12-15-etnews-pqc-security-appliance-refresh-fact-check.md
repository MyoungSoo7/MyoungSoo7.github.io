---
layout: post
title: "「양자암호 전환…보안장비 교체 가속」 전자신문 1면 — '133조원'과 'AI 무력화'를 1차 출처로 다시 계산해 봤다"
date: 2026-12-15 07:40:00 +0900
categories: [Security]
tags: [PQC, 양자내성암호, NSA, CNSA2.0, NIST, FIPS203, 시스코, 포티넷, 체크포인트, F5, 팔로알토, KISA, 암호민첩성, crypto-agility]
---

> **요약.** 전자신문이 2026-12-13 저녁에 올리고 12-14 지면 1면에 실은 「양자암호 전환 물결…보안장비 교체 가속」은 **장비사 실적 전망 기사**다. 축은 하나다. "미 정부가 PQC 전환을 서두르라고 했으니 방화벽·스위치를 바꿔야 하는 수요가 온다." 기사를 뒤에 받쳐주는 1차 사료는 대부분 **투자자 콘퍼런스 발언**이고, 발언 자체는 내가 읽은 원문과 일치한다. 다만 숫자와 인과가 기사에서 한 겹씩 밀렸다.
>
> 1. **기사에 나온 발언은 실제로 있었다.** 시스코·포티넷·체크포인트·F5·팔로알토 CEO/CFO가 12월 9~10일 바클레이스 제24회 글로벌 기술 콘퍼런스와 나스닥 제55회 런던 투자자 콘퍼런스에서 한 말이 맞다. `[사실]`
> 2. **"노후장비 수요 133조원"은 PQC 시장 규모가 아니다.** 시스코 CFO가 말한 1000억 달러는 **이미 수명이 끝난(EoL·EoS) 자사 설치 기반**이고, 그 기반이 PQC를 못 쓴다는 뜻이다. 시스코 스스로 PQC를 "아마도 가속 요인일 것(probably more of an accelerator)"이라고 불렀다. `[사실]` / 헤드라인 환산은 기사 해석. `[추론]`
> 3. **"AI가 기존 암호체계를 무력화"의 실제 사건은 앤트로픽의 11월 30일 논문이고, 대상은 기존 암호가 아니라 PQC 표준(ML-KEM·ML-DSA)의 격자 수학이다.** 미 NSA·CISA·백악관 국가사이버국장실(ONCD)은 같은 주 공동성명에서 "최근 AI 발전이 즉각적이고 광범위한 위협은 아니다"라고 못 박았다. 기사는 이 반대편 문장을 지웠다. `[사실]`
> 4. **NSA의 12월 2일 권고는 기한을 새로 정하지 않았다.** 2027-01-01 신규 도입, 2030-12-31 미지원 장비 퇴출, 2031-12-31 전면 사용은 2026년 6월 행정명령 14412와 CNSSP 15에 이미 있던 날짜다. 바뀐 건 어조다. `[사실]`
> 5. **한국은 기사의 톤과 반대 방향의 숫자가 있다.** 국내 TLS 서비스의 PQC 키교환 지원율은 2.3%(세계 20.1%)다. "관심이 높아지고 있다"는 업계 관계자 말과 별개로, 실제 배포는 가장 뒤처진 축이다. `[사실]`
>
> **판정: 기사는 틀리지 않았지만, 헤드라인의 두 숫자("AI가 무력화", "133조원")가 실제 근거보다 세다.** 기사 본문은 "아직 본격적인 도입 수요는 아니다"라고 스스로 단서를 달아 두었다. 제목만 읽으면 그 단서가 사라진다.

⚠️ 이 글은 2026-12-15 08시(KST) 기준이다. 대조에 쓴 1차 사료는 NSA 보도자료·CSA 전문, CNSA 2.0 FAQ 2.2, 행정명령 14412 원문, OMB M-26-15, NIST FIPS 203/204/205 공고, 그리고 5개 장비사의 컨퍼런스 발언 전문(재게재본)이다. 기자 개인 인터뷰(시큐아이·안랩·파이오링크 관계자)는 원문 외에 교차 확인할 공개 자료를 찾지 못해 따로 표시했다.

---

## 1. 기사가 실제로 쓴 것

| 항목 | 기사 표기 |
| --- | --- |
| 발행 | 2026-12-13 16:00, 지면 2026-12-14 1면 |
| 부제 | "AI 기존 암호체계 무력화 우려·국가 정책 변화…기업도 대응. '노후장비 수요 133조원 달해'" |
| 핵심 주장 | AI가 기존 암호를 무력화할 수 있다는 우려 → PQC 전환이 보안·네트워크 장비 시장의 성장 변수 → 통상 5~7년 교체 주기가 앞당겨진다 |
| 근거로 든 자리 | 바클레이스 글로벌 기술 콘퍼런스, 나스닥 런던 투자자 콘퍼런스 |
| 핵심 숫자 | 시스코 "약 1000억 달러(약 133조원) 규모 노후 네트워크 장비가 PQC를 지원하지 못한다" |
| 정책 근거 | NSA가 12월 2일 국가안보시스템 운영기관·장비 공급업체에 즉각 가속 권고 |
| 반대편 단서 | "아직 본격적인 도입 수요는 아니지만" (본문 3문단) |

기사 구조는 이렇다. **투자자 자리에서 나온 전망 → 고객 문의 증가 → 노후 장비 규모 → 교체·증설 수요 → 시점 앞당김 → 미 정책 → 국내 업계.** 산업 데스크가 실적 시즌 발언을 묶어 1면에 올린 전형적인 형태다. 문제는 그 발언들이 **모두 "우리 회사 매출이 늘 것"이라고 말하는 자리에서 나왔다는 점**인데, 기사는 그 사실을 한 문장("투자자를 상대로 한 자리에서 이 같은 전망이 나왔다는 점에서")으로만 처리했다.

## 2. 주장별 대조

| 기사 주장 | 1차 사료 확인 결과 | 판정 |
| --- | --- | --- |
| 5개 장비사가 바클레이스·나스닥 런던에서 PQC 교체 가속을 전망 | 시스코·F5·포티넷·팔로알토는 **바클레이스 제24회 글로벌 기술 콘퍼런스**(2026-12-09~10), 체크포인트는 **나스닥 제55회 런던 투자자 콘퍼런스**(2026-12-09)에서 실제로 이 주제를 다뤘다 | ✅ `[사실]` |
| 시스코 "1000억 달러 규모 노후 장비가 PQC 미지원" | CFO 마크 패터슨: "end of life, end of support stuff … **this $100 billion** … none of that's going to be PQC compliant. You're not going to be able to upgrade that, or put a patch to it" | ✅ 발언은 사실, **의미는 다름**(3절) |
| 통상 5~7년 교체 주기가 앞당겨진다 | 시스코 CFO: "Maybe it's not seven, it's five" / 포티넷 CEO 켄 지: "normal hardware refresh cycles run five to seven years, and PQC is now helping accelerate those cycles" | ✅ `[사실]` (전망) |
| 포티넷 "거의 모든 고객·투자자 미팅에서 PQC 거론" | 켄 지: "**Pretty much every meeting** to customer, to investor, talk about PQC." | ✅ `[사실]` |
| 체크포인트 "교체 대상 장비·전환 계획 문의 잇따라" | CTO 조나단 잰거: "Even in the past week, we got a lot of calls from customers" | ✅ `[사실]` |
| PQC 지원 장비도 성능 저하 → 증설 수요 | F5 CEO 프랑수아 로코-도누: rSeries는 지원하지만 "there is a performance degradation … likely to require them to have **more capacity**" / 팔로알토 CEO: "There is a throughput impact … not clear that every piece of current equipment can handle that" | ✅ `[사실]` |
| F5 "당초 2028년 하반기 예상이 더 빨라질 것" | F5 CEO: 인베스터데이 때 "in the back half of 2028 as a kind of starting point"였는데 "with the recent news and the NSA directive, we think it is likely that these upgrades get accelerated **from that timeframe, but it's too soon to know**" | ✅ 단서 삭제됨 |
| 팔로알토 CEO "Y2K 대응에 비유" | 니케시 아로라, 12-09 CNBC 인터뷰: "Updating cryptography is going to be like a **Y2K event**." 같은 날 바클레이스에서도 유사 발언 | ✅ `[사실]` |
| NSA가 12월 2일 즉각 가속 권고 | NSA 보도자료·CSA 「Immediate Actions to Push Toward Post-Quantum」 2026-12-02. 대상은 **NSS 소유자·운영자·공급업체** | ✅ `[사실]` |
| AI가 기존 암호체계를 무력화할 수 있다는 우려 | 실제 방아쇠는 앤트로픽의 2026-11-30 격자 암호 논문이고, 정부 공동성명은 "즉각적·광범위한 위협 아님"이라고 반박 | ⚠️ `[사실]`이나 프레임이 반쯤 틀림(4절) |
| 안랩·시큐아이·파이오링크가 SW 업데이트로 PQC 전환 지원 | 시큐아이는 2023년 차세대 방화벽 VPN에 Kyber 상용 적용, 2027년 5월까지 전 제품 ML-KEM 계획(디지털데일리). 안랩은 계열사 안랩블록체인컴퍼니가 PQC 특허 2건 출원. 파이오링크는 기사 외 확인 실패 | 🔶 `[벤더 주장]` / 파이오링크 `[미확인]` |

한 가지 덧붙이면, 기사가 "투자자를 상대로 한 자리"라고 쓴 표현은 정확하다. 그 자리에서 나온 말은 **1년 뒤 매출 가이던스의 근거**로 쓰이는 말이다. 시스코 CFO는 같은 발언에서 "I'm not sure we ever guessed that we would be doing that work so quickly"라고도 했다. 기대와 확신 사이의 간격을 본인이 말한 셈이다.

## 3. "1000억 달러 = 133조원"의 정체

기사에서 가장 눈에 띄는 숫자다. 부제에까지 올라갔다. 그런데 시스코가 이 숫자를 처음 꺼낸 맥락은 **PQC가 아니다.** 바클레이스 콘퍼런스 원문 순서는 이렇다.

1. 캠퍼스 스위치 교체 사이클 이야기 — 4K는 이번 달, 6K는 내년에 수명 종료(EoL).
2. "우리가 이야기해 온 약 **1000억 달러**어치의 EoL·EoS 장비" — 10~20년 쓴 자산. 신제품 전환율은 "10% 미만".
3. 그다음에 PQC가 나온다. "그것들 중 어느 것도 PQC 컴플라이언스가 안 된다. 패치로 되는 게 아니다. 교체해야 한다. 그래서 (PQC는) 아마도 **가속 요인(accelerant)**일 것."

즉 1000억 달러는 **이미 교체해야 할 것으로 잡혀 있던 판**이고, PQC는 그 판을 조금 앞당기는 변수다. 기사는 "PQC 때문에 133조원 시장이 열린다"로 읽히게 썼지만, 원문은 "133조원어치가 이미 교체 대상인데 PQC가 등속을 붙인다"다. 두 문장의 투자 함의는 꽤 다르다.

환산도 기사 자체 계산이다. 1000억 달러 → 133조원은 원/달러 약 1,330원을 적용한 값이다. 시스코는 원화 금액을 말한 적이 없다. `[추론]`

그리고 이 숫자는 **시스코 자사 설치 기반 추정치**다. 시장조사기관 집계가 아니고, 다른 벤더의 장비는 포함하지 않는다. 크립토브리핑도 같은 지적을 했다 — "the $100 billion figure is Cisco's own estimate, presented to investors." 참고로 같은 발언에서 나온 "미 정부 계획은 캠퍼스 네트워크 장비의 20~25%가 양자 대응 때문에 교체가 필요하다고 본다"는 별개 출처의 추정인데, 기사에는 없다. 그쪽이 오히려 보수적인 숫자다.

## 4. "AI가 기존 암호체계를 무력화" — 실제로 무슨 일이 있었나

기사의 첫 문장은 "인공지능(AI)이 기존 암호체계를 무력화할 수 있다는 우려가 커지면서"로 시작한다. 사건의 순서를 원출처로 재구성하면 이렇게 된다.

| 날짜 | 사건 |
| --- | --- |
| 2026-11-30 | **앤트로픽**, 격자 암호 논문 4편과 Lean 형식화 공개. 대상은 NIST PQC 표준 **ML-KEM(FIPS 203)과 ML-DSA(FIPS 204)**. "실용적 위협은 아니다", "구조적 격자에 대한 장기적 신뢰가 낮아졌다"고 자체 명시 |
| 2026-11-30 | **암호사고검토그룹(CIRG)**: 이 공격은 기존 최선 공격보다 계산량이 압도적으로 많고("galactic"), 2^1000 양자 연산으로도 가장 작은 파라미터셋에 못 미친다. "PQC 전환을 계속하라" |
| 2026-12-01 | **클라우드플레어**: "순수 이론이며 배포된 암호체계의 안전성에 영향 없다". 논리 큐비트 수십억 개 필요. 12-03에 자사 전환 일정을 2029 → **2027**로 앞당김 |
| 2026-12-02 | **NSA 권고** + **ONCD·NSA·CISA 공동성명**: "최근 AI 발전은 (양자 취약 암호에 대해) **즉각적이고 광범위한 위협을 제시하지 않는다**" |
| 2026-12-09 | 장비사 5곳이 투자자 자리에서 "교체 사이클이 온다" |

두 가지가 분명해진다.

**첫째, AI가 노린 것은 "기존 암호"가 아니라 "PQC 표준의 수학"이다.** 기사의 "기존 암호체계"는 RSA·ECC를 뜻하는데, 앤트로픽 논문은 그 반대편, 즉 양자컴퓨터를 견디도록 새로 만든 격자 기반 표준의 수학적 기반을 흔든 결과다. 이 구분이 중요한 이유는, 두 경우의 대응이 정반대이기 때문이다. 기존 암호가 뚫리면 PQC로 빨리 가야 하고, PQC가 흔들리면 **암호 민첩성(crypto-agility)**, 즉 알고리즘을 갈아끼울 수 있는 구조가 답이 된다. 후자가 실제로 이번 사건의 교훈으로 반복해서 등장한다.

**둘째, "우려"의 세기는 발언자마다 다르다.** 팔로알토 아로라는 "일반 컴퓨팅으로 6~9개월 안에 현재 프로토콜이 뚫릴 수도 있다"고 했고, 마켓비트는 그가 이를 **"확신이 아니라 두려움(a fear rather than a certainty)"**이라고 표현했다고 적었다. 반면 포티넷 CISO 칼 윈저는 한국어 보도자료에서 "공격에 필요한 양자 연산 자원이 지금은 물론 앞으로도 오랫동안 확보하기 어려운 수준"이라며 "당장 실현 가능한 공격은 아니다"라고 선을 그었다. **같은 주에 같은 사안을 두고 한쪽은 6~9개월, 한쪽은 수십 년을 말한다.** 기사는 앞쪽만 인용했다.

정부 문서의 어조도 갈린다. NSA 권고문은 "즉시 가속(immediately accelerate)"이라고 강하게 쓰지만, 같은 날 3자 공동성명은 "즉각적이고 광범위한 위협은 아니다"라고 균형을 잡는다. 두 문서를 같이 읽어야 실제 정책 온도가 나온다.

## 5. NSA 권고와 기한 — 새 날짜는 없다

기사는 "NSA가 지난 2일 즉각 가속을 권고했다"까지만 쓴다. 실제 권고문의 요구사항은 더 구체적이고, 기한은 이미 정해져 있던 것이다.

**권고문(CSA, 2026-12-02)이 요구한 즉시 조치**
- 암호 의존성 목록화(공개키 알고리즘, 전자서명, 펌웨어 검증)
- 양자내성 **펌웨어 서명**과 **하드웨어 신뢰 루트** 우선 — 구매 후에는 못 바꾸는 부품이라서
- 조달 시 CNSA 2.0 요구 명시
- 배치된 장비의 전환 계획(필요하면 하드웨어 교체)
- 암호 민첩성 확보(향후 알고리즘용 연산·메모리·용량 여유)
- 취약 시스템 추적·보고

**날짜의 출처**

| 날짜 | 내용 | 출처 |
| --- | --- | --- |
| 2024-08-13 | FIPS 203(ML-KEM)·204(ML-DSA)·205(SLH-DSA) 확정 | NIST |
| 2026-06-22 | 행정명령 14412 — 연방 HVA·고영향 시스템 키교환 2030-12-31, 전자서명 2031-12-31 | 백악관 |
| 2026-06-24 | OMB M-26-15 — 5단계 전환(2026~2027 인벤토리, 2027~2028 파일럿, 2028~2030 우선 전환, 2031 서명, 2035 잔여) | OMB |
| 2027-01-01 | **NSS 신규 조달에 CNSA 2.0 필수** | CNSSP 15 |
| 2030-12-31 | CNSA 2.0 미지원 NSS 장비·서비스 퇴출 | CNSSP 15 |
| 2031-12-31 | CNSA 2.0 사용 의무(전면 양자내성) | CNSSP 15 |
| 2035 | NSM-10 원래 목표 — NSA는 "그보다 훨씬 앞당길 것"이라고 명시 | NSM-10 |

Ars Technica는 이 권고를 두고 "새 권고나 변경은 없다. 다만 어조가 이전보다 훨씬 급해졌다"고 정리했다. 기사가 "정책 변화"라고 쓴 부분은 **정확히는 어조의 변화이고, 기한은 6월에 이미 앞당겨져 있던 것**이다. 이 구분이 실무에서 중요한 이유는, 2027-01-01이 **90일도 안 남은 날짜**이기 때문이다.

## 6. 한국 — 기사에 없는 세 가지

기사는 "국내에서도 관련 움직임이 감지된다"고만 쓰고 구체적 근거를 대지 않는다. 확인되는 것과, 기사 톤과 반대 방향인 것을 함께 적는다.

**(1) 국내 정책은 이미 여러 단계 진행됐다.** 2023년 7월 암호체계 전환 마스터플랜 → 2025년 9월 양자내성암호 전환 종합 추진계획 → 2026년 5월 양자기술산업법 개정(11월 20일 시행) → 2026년 12월 9일 과기정통부·KISA 「민간 양자내성암호 전환 가이드」 **초안** 배포(잠실 시그니엘, 300여 명). 시범전환은 2025년 에너지·의료·행정 3개 분야에서 2026년 통신·금융·교통·국방·우주 5개 분야로 확대됐다. KISA는 같은 자리에서 암호알고리즘·키길이 이용 안내서도 공개했다. 국가정보원은 중요시스템 전환 목표를 2035년에서 2031년으로 앞당기는 지침 초안을 낸 상태다. `[사실]`

**(2) 배포율은 세계 평균의 9분의 1이다.** Censys가 인터넷 노출 TLS 서비스의 키교환 단계 PQC 지원 여부를 조사한 결과, **국내 서비스 약 1,519만 개 중 PQC 지원은 2.3%**였다. 세계 평균 20.1%, 미국 27.1%, 일본 18.2%, 중국 8.4%다. 지원 서비스가 10만 개 이상인 국가 중 최저다. `[사실]` (아시아경제 2026-12-11, Censys 인용)

이 숫자는 기사 본문의 "공공·금융·대기업을 중심으로 관심이 높아지고 있다"와 모순되지 않는다. 관심과 배포는 다른 축이고, 국내는 앞쪽만 올라가 있다. 기사가 1면에서 "국내에서도 관련 움직임"이라고 쓴 대목에 이 숫자를 붙였다면 산업 기사의 무게가 달라졌을 것이다.

**(3) 국내 벤더의 실제 진행 상황은 기사보다 구체적이다.** 시큐아이는 2023년 차세대 방화벽 블루맥스 NGF의 VPN 구간에 격자 기반 Kyber를 상용 적용했고, 2027년 5월까지 네트워크 보안 전 제품에 NIST 표준(ML-KEM)을 탑재하겠다는 계획을 밝혔다. 디지털데일리는 아톤·엑스게이트·라온시큐어·한컴위드 등의 금융권 사례를 함께 정리했다. 반면 공공 시장은 **국가용 보호프로파일(PP)에 PQC 평가 항목이 없어** 제품에 기능이 있어도 활성화가 막히는 제도 간극이 있다. 이 대목이 국내 기사에서 실무적으로 가장 중요한 부분인데, 원 기사에는 한 줄도 없다. `[사실]`

## 7. 판정 요약

| 기사의 요소 | 판정 | 근거 |
| --- | --- | --- |
| 장비사들이 투자자 자리에서 교체 가속을 전망했다 | `[사실]` | 5개사 컨퍼런스 발언 전문 |
| 교체 주기 5~7년이 앞당겨질 것 | `[사실]` (전망) | 시스코·포티넷 발언 |
| PQC 지원 장비도 증설이 필요할 수 있다 | `[사실]` | F5·팔로알토 발언 |
| NSA가 12월 2일 즉각 가속을 권고했다 | `[사실]` | NSA 보도자료·CSA |
| 시스코 1000억 달러 노후 장비가 PQC 미지원 | `[사실]` — 단, **EoL 설치 기반**이고 PQC는 가속 요인 | 시스코 CFO 원문 |
| "노후장비 수요 133조원" | `[추론]` — 자사 추정치의 원화 환산, PQC 시장 규모 아님 | 시스코 발언 + 환산 |
| "AI가 기존 암호체계를 무력화" | ⚠️ 부분 사실 — 대상은 PQC 표준의 수학, 실용적 위협 아님 | 앤트로픽·CIRG·클라우드플레어·공동성명 |
| "정책 변화" | ⚠️ 어조 변화. 기한은 2026-06 행정명령에서 이미 확정 | EO 14412, CNSA 2.0 FAQ |
| 국내 관심 증가·문의 증가 | 🔶 `[벤더 주장]` — 인터뷰 발언, 독립 지표 없음 | 기사 외 확인 실패 |
| 국내 PQC 배포 수준 | 기사 미언급 — 실제는 2.3% | Censys |

## 8. 개발자 시선 — 이 기사에서 가져갈 것은 "교체"가 아니라 "목록"이다

정산·결제 백엔드를 하는 입장에서 이 기사를 읽으면 순서가 달라진다. 기사의 결론은 "장비를 사라"인데, NSA 권고문의 첫 번째 행동은 **"암호를 어디에 쓰는지 목록을 만들어라"**다. 순서를 뒤집으면 예산만 쓰고 끝난다.

**1) 지금 우리 시스템이 실제로 뭘 쓰는지부터.** NSA CSA의 1단계는 인벤토리다. TLS, IPsec, SSH, PKI/인증서, 코드 서명, Wi-Fi, 신원 자격증명. 백엔드에서 이건 대개 이런 목록이 된다 — 외부 HTTP 엔드포인트의 TLS 설정, 내부 서비스 간 mTLS, JWT 서명 알고리즘, 세션 쿠키 암호화, DB 컬럼 암호화, 파일·백업 암호화, 배포 산출물 서명. 이걸 한 장으로 못 만들면 전환 계획도 못 만든다.

**2) 크기가 문제다.** KISA가 공개한 수치로는 ML-DSA-65 서명이 **3,309바이트**로, ECDSA P-256의 약 64바이트 대비 **52배**다. 공개키도 ML-KEM-768이 1,184바이트, ML-DSA-65가 1,952바이트다(RSA-2048 약 256바이트, ECC P-256 약 64바이트). 시스코는 키가 40~80배 커진다고 표현했다. 이게 백엔드에서 터지는 자리는 정해져 있다.

- **JWT/세션 토큰**: 서명이 커지면 토큰이 커지고, 쿠키 4KB 한도와 리버스 프록시 헤더 한도에 걸린다.
- **DB 컬럼**: 인증서·서명·공개키를 `VARCHAR(2048)`에 넣어 뒀다면 잘린다. 지금 스키마를 볼 때 이 여유를 먼저 본다.
- **TLS 핸드셰이크 크기**: 인증서 체인이 커지면 첫 패킷이 MTU를 넘어 단편화되고, UDP 기반에서는 재전송이 늘어난다. RTT가 긴 구간에서 체감 지연으로 나타난다.
- **처리량**: 팔로알토 아로라가 말한 "throughput impact"는 암호 연산량 때문이다. 정산 배치처럼 서명 검증이 많은 작업은 처리 시간이 늘어난다.

**3) 자바 쪽은 절반만 와 있다.** JDK 24에 ML-KEM(JEP 496)과 ML-DSA(JEP 497) 구현이 표준 라이브러리로 들어왔다. 그런데 두 JEP 모두 **`javax.net.ssl`, 즉 JSSE의 TLS 지원은 명시적으로 non-goal로 빼 두었다** — "필요한 표준이 아직 없기 때문"이라는 이유였다. 즉 `KeyPairGenerator`로 키를 만들고 `Signature`로 서명할 수는 있어도, 톰캣·스프링이 여는 HTTPS 연결은 아직 하이브리드 키교환을 협상하지 않는다. 애플리케이션 코드를 고쳐서 되는 문제가 아니라, JSSE·프록시·로드밸런서 계층에서 먼저 와야 하는 문제다.

**4) 그래서 지금 할 일은 셋이다.**

- **인벤토리**: 위 7개 항목을 목록화하고, 각각 "SW 교체 가능 / 하드웨어 교체 필요 / 교체 불가(펌웨어·신뢰 루트)"로 분류한다. NSA가 펌웨어 서명을 최우선으로 꼽은 이유가 여기 있다 — 구매 후에는 못 바꾼다.
- **TLS 1.3 + PQC 프로파일**: 외부 노출 서비스부터. Ars Technica는 IETF RFC 10024를 지목했고, 클라우드플레어는 자사 전환 일정을 2027년으로 앞당겼다. 우리 서비스가 어느 CDN·프록시 뒤에 있느냐가 실제 협상 알고리즘을 결정한다.
- **암호 민첩성**: 알고리즘 이름을 코드에 박아 넣지 않는다. 이번 앤트로픽 사건이 남긴 진짜 교훈은 "ML-KEM이 안전하다"가 아니라 **"어떤 알고리즘이든 갈아끼울 수 있어야 한다"**다. 라온시큐어 관계자도 같은 말을 했다 — "PQC 역시 영구 안전성을 보장하는 기술은 아니다."

마지막으로 시계를 하나 더 놓자. KISA가 든 국내 선례는 **2004년 공인인증 체계 고도화 정책 발표 → 2012년 1월 가입자 인증서 전환, 약 8년**이다. NIST가 SHA-2 전환을 권고한 2006년에서 구글이 SHA-1 충돌쌍을 발표한 2017년까지 11년. 암호 전환은 원래 이 속도로 간다. 2030년까지 5년 남았다는 건 넉넉하다는 뜻이 아니라, **인벤토리조차 아직 안 만든 조직에게는 촉박하다**는 뜻이다.

## 정리

- 기사에 인용된 장비사 발언은 **원문과 일치한다.** 다만 그 발언들은 전부 투자자 대상 실적 전망이고, "얼마나 빨라질지는 아직 모른다"는 단서(F5: "too soon to know")가 기사에서 빠졌다.
- **"133조원"은 PQC 시장 규모가 아니라 시스코 자사 EoL 설치 기반의 원화 환산**이다. 시스코 스스로 PQC를 "가속 요인"이라고 불렀다.
- **"AI가 기존 암호체계를 무력화"는 정확하지 않다.** 앤트로픽이 흔든 것은 PQC 표준(ML-KEM·ML-DSA)의 격자 수학이고, 미 정부 공동성명은 "즉각적이고 광범위한 위협은 아니다"라고 명시했다.
- **NSA 권고는 기한을 새로 정하지 않았다.** 2027-01-01 신규 도입, 2030-12-31 퇴출, 2031-12-31 의무는 6월 행정명령에서 이미 확정된 날짜다. 다만 **2027-01-01은 90일도 안 남았다.**
- **국내 배포율 2.3%(세계 20.1%)**. 기사 톤과 가장 크게 어긋나는 숫자이고, 기사에는 없다.
- 개발자에게 이 기사의 실질 지시문은 "장비 교체"가 아니라 **"암호 인벤토리 작성과 암호 민첩성 확보"**다. 8년 걸린 전례를 기억하면 순서가 명확해진다.

## References

**원 기사**
- 전자신문, 「양자암호 전환 물결…보안장비 교체 가속」, 2026-12-13 16:00(지면 2026-12-14 1면), 박진형 기자 — <https://www.etnews.com/20261213000086> / 모바일 <https://m.etnews.com/20261213000086>
- 같은 기사 영문판(AI 번역·기자 검수) — <https://en.etnews.com/20261214200007>

**미 정책 1차 사료**
- NSA, "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems", 2026-12-02 — <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
- NSA, CSA 「Immediate Actions to Push Toward Post-Quantum」, 2026-12-02 — <https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF>
- NSA, 「CNSA Suite 2.0 and Quantum Computing FAQ」 Ver. 2.2, 2026-10 — <https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF>
- 백악관, Executive Order 14412 「Securing the Nation Against Advanced Cryptographic Attacks」, 2026-06-22 — <https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/>
- OMB, M-26-15 「Execution of the Migration to Post-Quantum Cryptography」, 2026-06-24 — <https://whitehouse.gov/wp-content/uploads/2026/06/m-26-15-execution-of-the-migration-to-post-quantum-cryptography.pdf>
- NIST, FIPS 203/204/205 확정 공고, 2024-08-13 — <https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards>

**장비사 발언 원문(재게재본)**
- 시스코 CFO 마크 패터슨, Barclays 24th Annual Global Technology Conference, 2026-12-09 — <https://stockanalysis.com/stocks/csco/transcripts/809605-barclays-24th-annual-global-technology-conference/> / Wells Fargo TMT Summit, 2026-12-08 — <https://www.investing.com/news/transcripts/cisco-at-wells-fargo-tmt-summit-growth-cycle-broadens-93CH-5074758>
- F5 CEO 프랑수아 로코-도누, Barclays, 2026-12-09 — <https://stockanalysis.com/stocks/ffiv/transcripts/824698-barclays-24th-annual-global-technology-conference/>
- 포티넷 CEO 켄 지, Barclays, 2026-12-09 — <https://www.investing.com/news/transcripts/fortinet-at-barclays-tech-conference-ai-pqc-and-growth-93CH-5077334>
- 팔로알토 CEO 니케시 아로라, Barclays, 2026-12-10 — <https://uk.investing.com/news/stock-market-news/palo-alto-networks-at-barclays-tech-conference-ai-threat-surge-93CH-5030836>
- 체크포인트 CTO 조나단 잰거·CFO 로에이 골란, Nasdaq 55th Annual London Investor Conference, 2026-12-09 — <https://ca.investing.com/news/stock-market-news/check-point-at-55th-annual-nasdaq-london-investor-conference-platform-push-93CH-5004585>
- 아로라 Y2K 발언, CNBC 「Squawk on the Street」, 2026-12-09 — <https://www.cnbc.com/2026/12/09/palo-alto-post-quantum-cryptography.html>
- 시스코 1000억 달러 추정 관련 — <https://cryptobriefing.com/cisco-100-billion-quantum-safe-hardware-replacement/>

**앤트로픽 논문과 그 평가**
- BBC, "Anthropic says it has found theoretical weaknesses in encryption technology", 2026-12-01 — <https://www.bbc.com/news/articles/c6y80vl349zko>
- CIRG, "Initial Assessment of Anthropic's Findings on Lattice Cryptography", 2026-11-30 — <https://cirg.org/statements/1/>
- Cloudflare, "Post-quantum cryptography is still safe", 2026-12-01(12-03 갱신) — <https://blog.cloudflare.com/pq-is-still-safe/>
- Ars Technica, "NSA advises immediate transition to quantum-safe crypto. What you should know.", 2026-12-03 — <https://arstechnica.com/security/2026/12/nsa-advises-immediate-transition-to-quantum-safe-crypto-what-you-should-know/>
- CyberScoop, "NSA urges faster move to quantum-resistant encryption", 2026-12-02 — <https://cyberscoop.com/nsa-post-quantum-cryptography-advisory/>

**한국**
- 과기정통부 보도자료, 「과기정통부, '양자내성암호 전환' 민간 확산 발판 마련」, 2026-12-09 — <https://www.msit.go.kr/bbs/view.do?bbsSeqNo=94&nttSeqNo=3188067&sCode=user>
- KISA 암호이용활성화, 「민간 양자내성암호 전환 가이드(초안)」, 2026-12-09 — <https://seed.kisa.or.kr/kisa/Board/230/detailView.do>
- ZDNet Korea, 「KISA "PQC 전환, 지금 준비해야"…9일 지침 공개」, 2026-12-07 — <https://zdnet.co.kr/view/?no=20261206191311>
- 아시아경제, 「"양자내성암호 지원율 2%대"…대응 강화하는 국내 보안업계」, 2026-12-11 — <https://view.asiae.co.kr/article/2026121108590094017>
- 디지털데일리, 「[암호전환의 시간 ③] PQC로 무장한 보안업계」, 2026-12-12 — <https://www.ddaily.co.kr/page/view/2026121110295181299>
- 포티넷 코리아, 「포티넷 "양자내성암호 도입 서둘러야"…단계별 전환 로드맵 제시」, 2026-12-07 — <https://www.fortinet.com/kr/corporate/about-us/newsroom/press-releases/2026/fortinet-accelerate-the-adoption-of-post-quantum-cryptography>

**자바**
- JEP 496: Quantum-Resistant Module-Lattice-Based Key Encapsulation Mechanism (JDK 24) — <https://openjdk.org/jeps/496>
- JEP 497: Quantum-Resistant Module-Lattice-Based Digital Signature Algorithm (JDK 24) — <https://openjdk.org/jeps/497>
