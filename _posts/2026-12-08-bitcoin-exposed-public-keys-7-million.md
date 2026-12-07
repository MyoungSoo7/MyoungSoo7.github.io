---
layout: post
title: "공개키가 노출된 비트코인 700만 개 — 무엇이 '노출'이고, 왜 숫자마다 다르고, 무엇으로 막나"
date: 2026-12-08 00:01:20 +0900
categories: [security, blockchain]
tags: [비트코인, 양자컴퓨터, Shor, ECDSA, Taproot, P2PK, 주소재사용, BIP-360, BIP-361, PQC]
---

> 주장: "공개키가 노출된 비트코인이 700만 개 이상이다."
>
> **판정: 최신 집계 기준으로 맞다. 단, '노출'은 '위험에 처했다'가 아니다.** Glassnode의 2026년 11월 추정은 **712만 BTC(발행량의 35.4%)**다([Binance Research, 2026-12-04](https://www.binance.com/en/research/analysis/Bitcoins-Resilience-and-the-Post-Quantum-Opportunity)가 인용). 같은 Glassnode의 5월 수치는 604만 개였다. 그리고 이 코인을 지금 훔칠 수 있는 컴퓨터는 존재하지 않는다.

이 주장은 12월 4일 글 [「"P=BQP" 다섯 글자 팩트체크」](https://myoungsoo7.github.io/2026/12/04/p-equals-bqp-rumor-fact-check/)의 4-3절에서 한 번 짧게 다뤘다. 이 글은 그 한 줄을 풀어 쓴다. 왜 공개키가 보이는 것만으로 집계 대상이 되는지(메커니즘), 기관마다 숫자가 왜 다른지(측정), 무엇으로 막으려 하는지(대응) 순서로 본다.

## 1. 메커니즘: 비트코인을 지키는 것은 사실 '해시' 한 겹이다

비트코인 소유권은 타원곡선 secp256k1 위의 서명(ECDSA, Taproot 이후 Schnorr)으로 증명한다. 공개키에서 개인키를 거꾸로 구하는 것이 **타원곡선 이산로그 문제(ECDLP)**이고, 고전 컴퓨터로는 사실상 불가능하다.

양자컴퓨터는 사정이 다르다. **쇼어(Shor) 알고리즘**은 이산로그를 다항 시간에 푼다. Roetteler·Naehrig·Svore·Lauter(2017)는 n비트 소수체 위의 타원곡선 이산로그를 **최대 9n + 2⌈log₂n⌉ + 10 큐비트**로 계산할 수 있다고 추정했다([IACR ePrint 2017/598](https://eprint.iacr.org/2017/598)). 256비트 곡선이면 **논리 큐비트 약 2,330개**다. 오류 정정을 포함한 물리 큐비트는 이보다 몇 자릿수 더 많다. 이 논문은 같은 보안 수준에서 **ECC가 RSA보다 더 쉬운 표적**이라고 결론 내린다.

여기서 핵심 질문이 나온다. **공격자가 공개키를 알고 있는가?**

| 출력 타입 | 체인에 보이는 것 | 받는 순간 노출? |
|---|---|---|
| P2PK (2009~2011 초기 채굴 보상 대부분) | **공개키 자체** | ✅ 예 |
| P2MS (bare multisig) | 공개키들 | ✅ 예 |
| P2TR (Taproot) | x-only **출력 공개키** ([BIP-341](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki)) | ✅ 예 |
| P2PKH · P2WPKH · P2SH · P2WSH | 공개키의 **해시** | ❌ 아니오, **첫 지출 전까지는** |

해시형 주소는 공개키 대신 해시만 보인다. 해시를 거꾸로 푸는 데 쓸 수 있는 양자 알고리즘은 그로버(Grover)인데, 제곱근 수준의 속도 향상밖에 주지 못해 실용적인 공격이 되지 않는다([Project Eleven 보고서 2장](https://report.projecteleven.com/section-2/elliptic-curve-digital-signatures)). 그런데 주소에서 한 번 **지출**하면 서명 검증을 위해 공개키가 거래에 실린다. 그 뒤로도 같은 주소에 코인이 남아 있거나 새로 들어오면, 그 코인은 이미 공개된 키로 잠겨 있는 셈이다. 이것이 **주소 재사용** 문제다.

정리하면 '노출'은 두 경로로 생긴다.

- **구조적 노출**: 출력 타입이 처음부터 공개키를 보여 준다(P2PK, P2MS, P2TR).
- **운영상 노출**: 해시형 주소인데 재사용이나 부분 지출, 커스터디 관행 때문에 공개키가 이미 드러났다.

참고로 표준 HD 지갑(BIP-32)에서 주소 하나의 공개키가 드러나도 형제 주소는 위험해지지 않는다. 자식 키가 각각 따로 파생되기 때문이다(Project Eleven 보고서). 노출은 **주소 단위**로 따진다.

### 집계에서 빠진 세 번째 경로: 지출 중인 코인

위 집계는 모두 **정지 상태(at rest)**의 노출만 센다. 해시형 주소라도 지출 거래를 브로드캐스트하면 블록에 담길 때까지 몇 분 동안 공개키가 멤풀에 보인다. 그 사이에 키를 풀 만큼 빠른 양자컴퓨터라면 이론상 거래를 가로챌 수 있다. Glassnode는 이것을 정지 상태와 구분해 "지출 시점(on-spend) 노출"이라고 부르고, 재고가 아니라 타이밍 문제라서 집계하지 않는다([Glassnode](https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/)). 그래서 '안전'으로 분류된 나머지 약 65%도 **"지금 정지 상태로 노출되어 있지 않다"**는 뜻일 뿐, 양자내성이 있다는 뜻은 아니다.

## 2. 측정: 600만이냐 700만이냐는 '어디에 선을 긋느냐'의 차이다

| 출처 | 기준 시점 | 노출 BTC | 무엇을 셌나 |
|---|---|---|---|
| [Project Eleven Risq List](https://bitcoin-risq-list.projecteleven.com/) | 블록 936,882 (2026-02) | **6,909,255** (약 33%, 1,390만 주소) | 재사용 4,994,044 + 스크립트 타입 1,915,211 |
| [BIP-361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki) | 2026-03-01 | "**34% 이상**" | 체인에 공개키를 드러낸 모든 비트코인 |
| [Glassnode](https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/) | 2026-05-20 | **6.04M** (발행량의 30.2%) | 구조적 1.92M + 운영상 4.12M |
| Glassnode (Binance Research 인용) | 2026-11 | **7.12M** (35.4%) | 재사용이 25.8%p(노출분의 72.9%), 그중 거래소 관련 11.6%p |

Project Eleven의 세부 내역을 보면 무게중심이 분명해진다(같은 보고서의 표).

| 노출 경로 | BTC | 비중 |
|---|---|---|
| P2WPKH 재사용 | 1,801,410 | 26.1% |
| P2SH 재사용 | 1,299,221 | 18.8% |
| P2PKH 재사용 | 1,202,064 | 17.4% |
| P2WSH 재사용 | 691,349 | 10.0% |
| **P2PK** (스크립트 타입) | 1,716,814 | 24.8% |
| **P2TR** (스크립트 타입) | 198,106 | 2.9% |
| P2MS (스크립트 타입) | 291 | 0.01% 미만 |

숫자가 다른 이유는 넷이다.

1. **범위.** 주소 재사용을 넣으면 600만~700만 개대다. 빼면 P2PK와 Taproot 중심의 약 190만 개로 줄어든다. 노출분의 7할 이상이 재사용이라서 이 선택 하나가 숫자를 세 배 넘게 바꾼다.
2. **시점.** 재사용 주소는 비워지기도 하고 새로 생기기도 한다. 시계열이 아니라 각기 다른 날의 스냅숏이다.
3. **분모.** "발행량 대비"(Glassnode)와 "유통량 대비"(Project Eleven)는 같은 숫자도 다른 퍼센트로 만든다.
4. **방법.** 블록 높이를 지정해 체인을 직접 질의한 1차 집계(Project Eleven, Glassnode)가 있고, 그것을 인용한 2차 요약이 있다.

5월 604만 개에서 11월 712만 개로 반년 사이 100만 개 넘게 늘었다는 점도 눈여겨볼 만하다. 다만 Binance Research의 11월 수치는 Glassnode 원문이 아니라 인용이라, 5월과 **같은 방법론인지는 원문으로 확인하지 못했다.** 증가분의 원인 분석도 아직 1차 자료가 없다.

## 3. "700만 개가 떨고 있다"를 둘로 쪼개면

노출 코인은 성격이 완전히 다른 두 무리로 나뉜다.

**① 옮기면 끝나는 코인 (재사용 주소, 약 7할).** 주인이 살아 있고 키를 갖고 있다면 새 주소(그리고 나중엔 양자내성 주소)로 옮기면 노출이 사라진다. 거래소 몫이 크다. Glassnode는 5월 기준 거래소 관련 노출을 1.63M BTC로 집계했다. 라벨이 붙은 거래소 보유분의 약 절반이 노출 구간이었고, 비거래소 공급은 30% 미만이었다. 이건 기술이 아니라 **지갑 관리 습관**의 문제이고, 커스터디 관행만 바꿔도 줄일 수 있다.

**② 옮길 수 없는 코인 (초기 P2PK 상당수).** 사토시 시대의 50 BTC 채굴 보상처럼 주인이 사라졌거나 키를 잃은 코인은 스스로 이사하지 못한다. 진짜 영구 위험은 여기에 있다. 그래서 논쟁도 여기서 가장 첨예하다. "충분한 양자컴퓨터가 생기면 이 코인은 먼저 깨는 사람의 것이 되는가, 아니면 프로토콜이 미리 동결하는가."

## 4. 대응: BIP-360과 BIP-361, 둘 다 아직 Draft

| 제안 | 무엇을 하나 | 상태 |
|---|---|---|
| [BIP-360 P2MR](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki) | Taproot와 비슷한 스크립트 트리를 쓰되, 양자에 취약한 **키 경로 지출을 없앤** 새 출력 타입 | Draft |
| [BIP-361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki) (Jameson Lopp) | PQ 출력 타입이 생긴 뒤 **레거시 ECDSA/Schnorr 서명을 예고된 일정에 따라 퇴역**시킨다 | Draft |

BIP-361의 설계는 노골적이다. Phase A에서는 양자 취약 주소로 **보내는 것**을 금지한다. Phase B에서는 활성화 5년 뒤 플래그 데이에 ECDSA/Schnorr 지출 자체를 막고, 양자 안전한 구제 프로토콜로만 꺼낼 수 있게 한다. 문서는 이것을 "업그레이드하지 않으면 자금에 접근할 때 마찰을 겪게 되는 사적 인센티브"라고 설명한다. 동시에 P2PK는 구제 프로토콜을 만들 수 없을 가능성이 높다고 인정한다. 소유자만 아는 정보(knowledge asymmetry)가 없기 때문이다. 그래서 P2PK 몫은 별도 방식("Hourglass")과 함께 쓸 수 있다고 열어 둔다.

여기서 노출 집계의 의미가 바뀐다. 712만 개는 "도둑맞을 코인 수"가 아니라 **"이주 계획이 설득해야 할 코인 수"**다. 그중 ①은 일정과 도구만 있으면 따라온다. ②는 어떤 일정으로도 따라오지 않는다. 동결할지, 열어 둘지는 기술이 아니라 **재산권과 합의의 문제**로 남는다.

Binance Research는 12월 3일 비트코인 기여자 9명이 개인 자격으로 PQ 서명 방식, 스크립트 통합, 새 출력 타입의 초안을 2027년 1월 말까지 내겠다고 밝혔다고 전한다. 이 성명의 원문은 확인하지 못했다. 목표가 "초안"이라는 점, 그 뒤에 공개 검토와 네트워크 채택이 남아 있다는 점은 보고서도 분명히 적는다.

## 5. 개인이 지금 할 수 있는 것

양자컴퓨터 일정과 무관하게 지금 할 수 있는 일은 단순하다.

- **주소를 재사용하지 않는다.** 받을 때마다 새 주소를 쓰는 것이 HD 지갑의 기본값이다.
- **지출하고 남은 잔액을 같은 주소에 두지 않는다.** 거스름돈은 새 주소로 받는다.
- **장기 보관이라면** 키 경로로 노출되는 Taproot 출력에 큰 금액을 오래 두는 것이 양자 관점에서는 불리하다는 점을 안다. Taproot 자체가 나쁜 설계라는 뜻은 아니다. 프라이버시와 효율을 위한 선택이었고, 양자 노출이라는 한 축에서만 비용이 생긴다(Glassnode).
- 자기 주소가 목록에 있는지는 [Project Eleven Risq List](https://bitcoin-risq-list.projecteleven.com/)에서 조회할 수 있다. 조회 쿼리도 [오픈소스](https://github.com/p-11/bitcoin-risq-list-query)다.

## 한 줄 결론

**"700만 개 이상"은 최신 집계로 맞는 숫자다. 하지만 그 7할은 주인이 지갑만 정리하면 사라지는 노출이고, 진짜 난제는 주인이 움직일 수 없는 P2PK 코인의 처리 방식이다.** 이 숫자는 공포 지표가 아니라 이주 작업량으로 읽어야 한다.

## References

- Roetteler, M., Naehrig, M., Svore, K. M., Lauter, K. *Quantum Resource Estimates for Computing Elliptic Curve Discrete Logarithms*. ASIACRYPT 2017. IACR ePrint 2017/598. <https://eprint.iacr.org/2017/598>
- Project Eleven. Bitcoin Risq List (block 936,882, 2026-02) 및 보고서 2장 "Elliptic Curve Digital Signatures". <https://bitcoin-risq-list.projecteleven.com/>, <https://report.projecteleven.com/section-2/elliptic-curve-digital-signatures>
- Schultze-Kraft, R., Heeg, K. (Glassnode). *Measuring Bitcoin's Quantum-Exposed Supply*. 2026-05-20. <https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/>
- Binance Research (Michael JJ, Kexin Liu). *Bitcoin's Resilience and the Post-Quantum Opportunity*. 2026-12-04. <https://www.binance.com/en/research/analysis/Bitcoins-Resilience-and-the-Post-Quantum-Opportunity> — 거래소 리서치(이해관계자), 11월 수치는 Glassnode 인용
- BIP-341 Taproot. <https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki>
- BIP-360 Pay-to-Merkle-Root (P2MR), Draft. <https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki>
- BIP-361 Post Quantum Migration and Legacy Signature Sunset, Draft. <https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki>
