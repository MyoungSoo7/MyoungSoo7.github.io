---
layout: post
title: "\"P=BQP\" 다섯 글자 팩트체크 — 에런슨의 HOLY SHIT 은 무엇이었고, 비트코인 700만 개는 정말 떨고 있나"
date: 2026-12-04 21:05:36 +0900
categories: [security, complexity]
tags: [P=BQP, 계산복잡도, 양자컴퓨터, RSA, 비트코인, 리만가설, 팩트체크, PQC]
---

## 한 줄 요약

**P=BQP 는 증명되지 않았다.** 소문의 진원지로 지목된 스콧 에런슨(Scott Aaronson)은 자기 블로그 댓글에서 "그게 아니다"라고 직접 부인했다. "HOLY SHIT" 글은 P=BQP 이야기가 아니다. AI 가 대수 버전의 P≠NP(VP≠VNP)를 증명하고 행렬곱 지수를 확정했다는 이야기다.

다만 영상이 깔고 있는 배경 중 상당수는 **사실** 이다. AI 의 리만 가설 증명, 딥마인드의 RSA-1024 연구, 비트코인 약 600만~700만 개의 공개키 노출이 그렇다. 그래서 이 글은 "다 가짜"라고 하지 않는다. 주장 하나하나에 판정을 붙인다.

> 유튜브 채널 AI Times Inside 의 영상 「석학이 "HOLY SHIT"을 외친 단 5글자, 양자컴퓨터와 700만 비트코인이 동시에 떨고 있는 이유」([링크](https://www.youtube.com/watch?v=8ZyjPktNQrM)) 의 요약본을 받아 원문 출처와 대조했다. 영상 자체가 아니라 그 요약본을 기준으로 했다.

이 글은 같은 날 쓴 {% post_url 2026-12-04-rsa-broken-rumor-and-what-to-replace-with-pqc %} 의 짝이다. 그 글이 "무엇으로 어떻게 바꾸나"를 다뤘다면, 이 글은 **"P=BQP 가 뭐길래 다들 떠드나"** 를 다룬다.

---

## 1. 판정표

| 영상(요약본)의 주장 | 판정 | 근거 |
| --- | --- | --- |
| 에런슨이 블로그에서 "P=BQP" 다섯 글자로 화제가 됐다 | **틀림** | HOLY SHIT 글의 실제 내용은 VP≠VNP, 행렬곱 지수 $\omega = 9/4$, 리만 가설 증명이다. "P=BQP 냐"는 댓글 질문에 에런슨은 "아니다"라고 답했다 ([글](https://scottaaronson.blog/?p=10379), [후속글 댓글 #87](https://scottaaronson.blog/?p=10387)) |
| 에런슨이 "AI 연구소들이 암호 분야 폭탄을 깔고 앉아 있다"고 했다 | **맞음 (단서 있음)** | 원문은 "여러 신뢰할 만한 출처로 거의 확신한다". 바로 뒤에 "그 폭탄의 정체는 훨씬, 훨씬 덜 확신한다"고 덧붙였다 ([글](https://scottaaronson.blog/?p=10379)) |
| 딥마인드 AI 가 RSA-1024 에서 약점을 발견했다 | **맞음 (범위 제한)** | 키 하나를 깬 게 아니다. 서명 위조 비용을 줄이고 여러 키를 일괄 소인수분해하는 비용을 이론적으로 추정했다. 2048비트는 해당 없음 ([SecurityWeek](https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/)) |
| AI 가 리만 가설을 증명했다 | **맞음** | 앤트로픽 Alpöge 가 Claude 로 만든 Lean 증명이 독립 검증됐다 ([Nature](https://www.nature.com/articles/d41586-026-03812-7), [IEEE Spectrum](https://spectrum.ieee.org/riemann-ai-proof)) |
| 공개키가 노출된 비트코인이 700만 개 이상이다 | **대체로 맞음 (기준에 따라 다름)** | Project Eleven 약 691만 개, Glassnode 604만 개, CoinShares 약 160만 개. 주소 재사용을 셈에 넣느냐에 따라 갈린다 (2절) |
| 사토시 추정 지갑이 100만 BTC 다 | **추정치** | 2017년 추정으로 60만~110만 BTC ([Chaincode Labs 보고서](https://chaincode.com/bitcoin-post-quantum.pdf)가 인용) |
| 크롬·아이메시지·시그널이 이미 양자내성암호를 적용했다 | **맞음** | 크롬 131 ML-KEM 하이브리드, 애플 PQ3, 시그널 PQXDH·SPQR (4절) |
| 비트코인은 전환 방식을 두고 아직 논쟁 중이다 | **맞음** | BIP-360 은 여전히 Draft 상태다 ([BIP-360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)) |
| P=BQP 면 일반 컴퓨터로 은행·카드 보안이 당장 위험해진다 | **과장** | 이론상 다항시간이어도 상수와 지수가 현실성을 가른다. 또 양자내성암호는 P=BQP 로 자동 붕괴하지 않는다 (3절) |

## 2. 실제로 무슨 일이 있었나

### 2-1. "HOLY SHIT" 글의 진짜 내용

에런슨의 11월 25일 글 제목은 "HOLY SHIT" 네 번 반복이다. 본문이 충격이라고 꼽은 건 이렇다([원문](https://scottaaronson.blog/?p=10379)).

- OpenAI 와 앤트로픽의 **VP ≠ VNP** 증명. 밸리언트(Valiant)가 정의한 "대수 버전의 P vs NP" 다.
- OpenAI 의 **행렬곱 지수 $\omega = 9/4$** 증명. 상한과 일치하는 하한까지 나왔다. 1969년 슈트라센 이래의 질문이다.
- 푸리에 변환에 필요한 선형 게이트 수가 $N(\log N)^{1/2+o(1)}$ 이라는 결과. 역시 상한과 하한이 일치한다.
- 그 직전에 나온 Alpöge/앤트로픽의 **리만 가설** 증명.

에런슨은 이를 보고 "P≠NP 증명이 멀지 않았다고 처음으로 뼛속까지 느낀다"고 썼다. 암호 이야기는 글 후반에 짧게 나온다. 그것도 "암호 이야기가 이 지적 사건의 크기를 가리지 않았으면 한다", "비트코인 지갑이 걱정이면 다른 데 가서 소문을 찾으라"는 맥락이다.

### 2-2. P=BQP 는 어디서 나왔나

P=BQP 는 에런슨의 글이 아니라 **X(트위터)에서 돈 소문** 이다. 11월 29일 에런슨 블로그의 후속글 댓글에서 한 독자가 "말 못 한다는 그 결과가 P=BQP 냐"고 물었다. 에런슨의 답은 이렇다([댓글 #84·#87](https://scottaaronson.blog/?p=10387)).

- 자신은 P≠BQP 에 약 70% 를 걸고 있지만, 실제로 아는 건 아니다.
- 그가 들은 결과는 **P=BQP 가 아니다.** P=BQP 라면 (상수와 지수에 따라) 현행 암호에 임박한 위험이 될 텐데, 그가 알고 있는 결과는 그런 게 아니라고 이미 말했다.

같은 글 본문에서 에런슨은 자신이 "구체적 정보"를 가진 결과는 "현재 배포된 어떤 암호 시스템에도 임박한 위험을 낳지 않는" 이론적 암호해독 성과라고 했다. 위험한 해독에 대한 소문은 "구체적이고 실행 가능한 정보가 없다"고 선을 그었다([Every call](https://scottaaronson.blog/?p=10387)). 실제로 11월 30일 앤트로픽이 공개한 것은 격자 문제에 대한 "galactic" 한 양자 알고리즘이었다. 이 내용은 {% post_url 2026-12-04-rsa-broken-rumor-and-what-to-replace-with-pqc %} 에서 다뤘다.

정리하면, 영상의 제목과 1장은 **소문을 원문처럼** 다룬다. "석학이 HOLY SHIT 을 외친 다섯 글자"는 성립하지 않는다.

## 3. P=BQP 가 정말 나오면 무슨 뜻인가

영상의 "자동차와 헬리콥터" 비유 자체는 쓸 만하다. 다만 보정할 곳이 세 군데 있다.

### 3-1. 클래스의 위치

알려진 포함 관계는 다음과 같다.

$$
\mathrm{P} \subseteq \mathrm{BPP} \subseteq \mathrm{BQP} \subseteq \mathrm{PP} \subseteq \mathrm{PSPACE}
$$

- **P**: 결정론적 고전 컴퓨터가 다항시간에 푸는 결정 문제
- **BPP**: 동전 던지기(무작위성)를 허용한 고전 컴퓨터가 작은 오류 확률로 다항시간에 푸는 문제
- **BQP**: 양자 컴퓨터가 작은 오류 확률로 다항시간에 푸는 문제

쇼어(Shor, 1994)의 알고리즘 덕에 소인수분해(의 결정 버전)는 BQP 에 있다. 고전적으로 빠른 방법은 아직 모른다. 이것이 "BQP 가 P 보다 크다"고 믿는 가장 큰 이유다. 반대로 BPP≠BQP 를 **증명** 하는 것도 엄청나게 어렵다. 에런슨은 그러려면 첫 단계로 P≠PSPACE 를 증명해야 한다고 썼다([댓글 #13](https://scottaaronson.blog/?p=10387)). 포함 관계의 어느 한 단계도 "진짜 더 크다"고 증명된 적이 없다.

### 3-2. "양자컴퓨터가 쓸모없어진다"는 아니다

P=BQP 는 **결정 문제** 에 관한 등식이다. 에런슨은 P=BQP 라도 양자 우위의 질문이 약속 문제(PromiseBPP vs PromiseBQP)와 샘플링(SampBPP vs SampBQP) 형태로 남는다고 짚었다([댓글 #84](https://scottaaronson.blog/?p=10387)). 양자 시뮬레이션 같은 응용이 전부 고전으로 넘어온다는 보장도 없다. "양자컴퓨터의 가장 강력한 무기가 사라진다"는 영상의 표현은 쇼어 알고리즘에 한정하면 맞다. 하지만 산업 전체의 부정으로 읽으면 과장이다.

### 3-3. "당장 은행이 위험하다"도 아니다

- **다항시간 ≠ 실용적.** 에런슨은 P=NP 라도 공개키 암호가 "이론적으로" 깨질 뿐이고, 남는 건 "상수와 지수라는 실용적 문제"라고 했다([댓글 #176](https://scottaaronson.blog/?p=10379)). 영상이 3절 "남은 벽"에서 든 "은하 알고리즘" 이야기가 바로 이 점이다. 이번 주 실제로 나온 앤트로픽 격자 결과도 독립 검토단 CIRG 가 "galactic" 이라고 평가했다([CIRG](https://cirg.org/statements/1/)).
- **양자내성암호는 자동으로 무너지지 않는다.** P=BQP 는 "양자컴퓨터가 할 수 있는 걸 고전 컴퓨터도 한다"는 뜻이다. ML-KEM 같은 양자내성암호는 애초에 양자컴퓨터로도 어렵도록 설계됐다. P=BQP 하나만으로는 이것들이 깨지지 않는다. 깨지는 건 RSA·타원곡선처럼 쇼어 알고리즘에 이미 취약한 것들이다.

결국 P=BQP 시나리오에서도 처방은 같다. **RSA·ECC 에서 양자내성암호로 옮기는 것.** 시간표만 당겨질 뿐이다.

## 4. 영상에서 맞는 부분 — 출처와 함께

### 4-1. 딥마인드의 RSA-1024 연구 (11월 6일)

딥마인드는 AI 에이전트가 사람의 감독 아래 1024비트 RSA 공격 비용을 낮추는 두 가지 방법을 찾았다고 발표했다([SecurityWeek](https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/)).

- **서명 위조:** 서명 블록의 절반 이상을 공격자가 고를 수 있으면 패딩(PKCS#1 v1.5)이 보호를 못 한다. 실제로 돌린 건 기존 학술 공격의 재실행이었다. CPU 시간이 1,380 코어-년에서 391 코어-년으로 약 3.5배 줄었다. 다만 키를 복구한 게 아니다. 공격 전에 약 40억 번의 서명 질의가 필요하고, 장치 내부에서 해시하는 서명기에는 통하지 않는다.
- **일괄 소인수분해:** 같은 크기 키를 여러 개 깰 때 키 하나당 비용이 이전 최선보다 약 30배 싸진다는 **이론 추정** 이다. 구현되지 않았다. 사전 계산에 키 하나를 깨는 만큼의 비용이 든다.

딥마인드 측 표현대로 영향은 "구식 1024비트 RSA" 에 한정되고, 2048비트 이상은 안전하다(같은 기사). 영상의 "1024비트 약점 발견"은 맞다. 하지만 "깨졌다"로 읽으면 틀린다.

### 4-2. AI 의 리만 가설 증명 (11월 20일)

앤트로픽 수학자 레벤트 알푀게(Levent Alpöge)가 Claude 와 함께 리만 가설 증명을 발표했다([Nature](https://www.nature.com/articles/d41586-026-03812-7)).

- 형태는 Lean 코드 약 1,740만 줄이다.
- MIT 앤드루 서덜랜드 등이 여러 검증기로 독립 재검증했다. 정식 명제가 바꿔치기되지 않았는지도 확인했다([IEEE Spectrum](https://spectrum.ieee.org/riemann-ai-proof)).
- Lean FRO 와 Mathlib Initiative 는 증명이 옳다고 공동 성명을 냈다(같은 기사들).

단서가 둘 있다. 첫째, 사람이 이해할 수 있는 형태의 증명은 아직 정리 중이다. 둘째, 클레이 연구소의 밀레니엄 상 기준(학술지 게재 후 2년 등)은 충족되지 않았다(IEEE Spectrum).

영상이 "리만 가설 등 백수십 년 묵은 난제의 증명"을 근거로 든 건 사실에 기반한다. 다만 **리만 가설 증명이 RSA 를 깨는 건 아니다.** 소수의 분포가 매끄럽다는 정리이지, 소인수분해 알고리즘이 아니다. 에런슨도 리만 가설과 VP≠VNP 는 일상에 직접적인 함의가 없을 것이라고 썼다([원문 Update 2](https://scottaaronson.blog/?p=10379)).

### 4-3. "700만 비트코인"

양자컴퓨터는 **이미 공개된 공개키** 로부터 개인키를 계산할 수 있다. 그래서 집계 대상은 "공개키가 체인에 이미 보이는 코인"이다. 기관마다 숫자가 다르다.

| 출처 | 노출 BTC | 무엇을 셌나 |
| --- | --- | --- |
| Chaincode Labs (2025-05) | 약 626만 개 (범위 400만~1,000만) | P2PK·P2MS·P2TR + 주소 재사용. Project Eleven 2025년 1월 데이터 인용 ([보고서](https://chaincode.com/bitcoin-post-quantum.pdf)) |
| Glassnode (2026-05-20) | 604만 개 (발행량의 30.2%) | 구조적 노출 192만 개 + 사용 습관으로 인한 노출 412만 개 ([Glassnode](https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/)) |
| Project Eleven (2026) | 약 691만 개 | P2PK 172만 개, Taproot 20만 개, 재사용 주소 499만 개 ([Cointribune 비교 정리](https://www.cointribune.com/en/quantum-risk-8-to-35-of-bitcoin-exposed/)) |
| CoinShares | 약 160만 개 | 주로 P2PK. 주소 재사용은 "일시적 위험"으로 보고 제외 (같은 정리) |

"700만 개 이상"은 가장 넓게 센 숫자에 가깝다. 그중 소유자가 옮길 수 있는 코인(거래소의 재사용 주소 등)은 옮기면 위험이 사라진다. 진짜 영구 위험은 **주인이 움직일 수 없는 코인** 이다. 사토시 시대의 P2PK 코인(60만~110만 BTC 추정)과 분실 코인이 여기에 해당한다(Chaincode). 영상이 말한 "현상금 사냥"은 이 부분을 두고 하는 이야기다. 물론 실제로 깰 수단이 있어야 성립한다.

### 4-4. 이미 양자내성암호를 쓰는 곳

- **크롬:** 크롬 124 부터 하이브리드 Kyber 를 썼고, 크롬 131 부터 표준 ML-KEM 하이브리드(X25519MLKEM768)로 바꿨다([Google Security Blog](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)).
- **애플 아이메시지:** 2024년 PQ3 프로토콜을 도입했다([Apple Security Research](https://security.apple.com/blog/imessage-pq3/)).
- **시그널:** 2023년 PQXDH 를 도입했고([Signal](https://signal.org/blog/pqxdh/)), 이후 양자내성 래칫 SPQR 을 추가했다([Signal](https://signal.org/blog/spqr/)).
- **비트코인:** Taproot 의 키 경로 지출을 없앤 새 출력 타입 P2MR 을 제안한 BIP-360 이 아직 **Draft** 다([BIP-360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)). 방향과 일정, 그리고 옮기지 않는 코인을 어떻게 할지를 놓고 논쟁이 계속되고 있다.

영상의 이 부분은 정확하다. 차이는 **통신(키 교환)은 앞서 갔고, 서명과 블록체인은 뒤처졌다** 는 점이다. 통신 쪽은 "지금 수집, 나중에 해독" 위험 때문에 먼저 움직였다.

## 5. 이 영상에서 가져갈 것과 버릴 것

**버릴 것**
- "P=BQP 가 석학 입에서 나왔다"는 프레임. 에런슨은 부인했고, 증명도 논문도 없다.
- "일반 컴퓨터로 당장 은행이 뚫린다"는 함의. 공개된 어떤 결과도 2048비트 RSA 나 배포된 양자내성암호를 실용적으로 깨지 못했다.

**가져갈 것**
- **AI 의 수학 속도가 위협 시간표를 바꿨다.** 이건 사실이다. 리만 가설, VP≠VNP, 행렬곱 지수가 몇 주 사이에 나왔다. 에런슨도 "일부 알고리즘은 현재 배포된 암호 시스템을 깰 것"이라고 예상했다([원문](https://scottaaronson.blog/?p=10379)). 양자 하드웨어가 아니라 **수학이 먼저 올 수 있다** 는 영상의 결론은 소문을 걷어내도 남는다.
- 그래서 할 일은 소문의 진위와 무관하다. **RSA·ECC 를 쓰는 곳을 목록화하고, 키 교환부터 양자내성암호로 옮기고, 알고리즘을 갈아끼울 수 있게 만든다.** 구체 순서는 {% post_url 2026-12-04-rsa-broken-rumor-and-what-to-replace-with-pqc %} 에 정리했다.

## 근거의 한계

- **영상 원본은 보지 않았다.** 받은 요약본(타임스탬프 포함)을 기준으로 판정했다. 요약 과정에서 영상의 뉘앙스가 바뀌었을 수 있다.
- **"AI 연구소가 쥐고 있다는 미공개 결과"의 정체는 공개 기록으로 확인할 수 없다.** 에런슨 본인도 정체를 모른다고 했다. 이 글은 그 결과가 무엇인지 추측하지 않는다.
- **딥마인드 1차 발표 페이지는 확인하지 못했다.** 내용은 SecurityWeek 보도와 그 보도가 인용한 딥마인드 측 발언에 기댔다. 두 논문 모두 동료심사 전 워킹페이퍼다.
- **비트코인 노출 수치는 기관마다 정의가 다르다.** 특히 주소 재사용을 포함하느냐에 따라 3~4배 차이가 난다. Project Eleven 과 CoinShares 수치는 비교 정리 기사(Cointribune)를 거쳐 인용했다.
- 영상의 "젠슨 황 발언으로 양자컴퓨터 주가 하락" 부분은 이 글의 주제(계산복잡도·암호) 밖이라 검증하지 않았다.

## References

**1차 출처**
1. S. Aaronson, *HOLY SHIT HOLY SHIT HOLY SHIT HOLY SHIT*, Shtetl-Optimized (2026-11-25, 본문 Update 및 댓글 #27·#176 포함). <https://scottaaronson.blog/?p=10379>
2. S. Aaronson, *Every call*, Shtetl-Optimized (2026-11-27, 댓글 #13·#84·#87 포함). <https://scottaaronson.blog/?p=10387>
3. CIRG, *Initial Assessment of Anthropic's Findings on Lattice Cryptography* (2026-11-30). <https://cirg.org/statements/1/>
4. A. Milton, C. Shikhelman, *Bitcoin and Quantum Computing: Current Status and Future Directions*, Chaincode Labs (2025-05). <https://chaincode.com/bitcoin-post-quantum.pdf>
5. Glassnode Research, *Measuring Bitcoin's Quantum-Exposed Supply* (2026-05-20). <https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/>
6. H. Beast, E. Heilman, I. Foxen Duke, *BIP-360: Pay-to-Merkle-Root (P2MR)*, Status: Draft. <https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki>
7. Google Security Blog, *A new path for Kyber on the web* (2024-09-13). <https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html>
8. Apple Security Research, *iMessage with PQ3: The new state of the art in quantum-secure messaging at scale* (2024-02). <https://security.apple.com/blog/imessage-pq3/>
9. Signal, *Quantum Resistance and the Signal Protocol* (2023-09). <https://signal.org/blog/pqxdh/>
10. Signal, *Signal Protocol and Post-Quantum Ratchets*. <https://signal.org/blog/spqr/>
11. P. W. Shor, *Algorithms for quantum computation: discrete logarithms and factoring*, FOCS 1994. <https://doi.org/10.1109/SFCS.1994.365700>

**보도·2차 (사실관계 보조)**
12. D. Castelvecchi, *Mathematicians astounded by AI and human-written proofs of iconic Riemann hypothesis*, Nature (2026-11-20). <https://www.nature.com/articles/d41586-026-03812-7>
13. IEEE Spectrum, *Inside the Riemann AI Proof Shaking Prime Number Theory* (2026-12-02). <https://spectrum.ieee.org/riemann-ai-proof>
14. SecurityWeek, *Google DeepMind's AI Agents Make 1024-Bit RSA Keys Cheaper to Attack*. <https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/>
15. Cointribune, *Quantum Risk: 8% to 35% of Bitcoin Exposed* (2026-11-23). <https://www.cointribune.com/en/quantum-risk-8-to-35-of-bitcoin-exposed/>
16. AI Times Inside, 「석학이 "HOLY SHIT"을 외친 단 5글자, 양자컴퓨터와 700만 비트코인이 동시에 떨고 있는 이유」 (YouTube). <https://www.youtube.com/watch?v=8ZyjPktNQrM>
