---
layout: post
title: "\"RSA 뚫렸다\"는 소식 다음 날 — 양자암호가 아니라 양자내성암호, 무엇을 어떤 순서로 바꾸나"
date: 2026-12-04 11:36:52 +0900
categories: [security, cryptography]
tags: [PQC, 양자내성암호, ML-KEM, ML-DSA, RSA, TLS, QKD, 암호민첩성, KpqC]
---

## 한 줄 요약

**RSA-2048 은 뚫리지 않았다.** 11월 말 "AI 가 RSA 를 깼다"는 소문이 돌았지만, 공개된 결과는 *양자내성암호(격자)* 에 대한 이론적 양자 알고리즘이었고 실용성은 없다. 그런데 12월 2일 NSA 가 "현재 쓰는 일부 암호에 영향을 주는 발견"을 언급하며 즉시 전환을 권고했다. 그래서 할 일은 바뀌지 않았고, 오히려 빨라졌다.

- 부랴부랴 알아볼 것은 **양자암호(QKD)가 아니라 양자내성암호(PQC)** 다.
- 당장 바꿀 수 있는 건 **TLS 키 교환** 이다. 서명·인증서는 그다음이다.
- 가장 먼저 할 일은 교체가 아니라 **"어디에 RSA·ECC 가 쓰이는지" 목록 만들기** 다.

> 주변에서 "RSA 뚫렸다는 소식에 양자암호를 부랴부랴 알아본다, 당장 교체할 수 있는 건 없고 무엇으로 어떻게 바꿀지 알아만 보는 중"이라는 이야기를 들었다. 그 "알아보는 중"에 바로 쓸 수 있게 정리했다.

---

## 1. 무슨 일이 있었나 — 날짜순 사실관계

| 날짜 (현지) | 사건 | 출처 |
| --- | --- | --- |
| 11/25~29 | "AI 연구소가 RSA-2048 을 깼다"는 소문 확산. 증거·논문 없음 | [한겨레](https://www.hani.co.kr/arti/international/america/1289921.html), [데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=209856) |
| 11/30 | Anthropic, 격자 암호 관련 논문 4편 공개. 독립 암호학자 21명의 CIRG 가 첫 평가문 발표 | [CIRG 평가문](https://cirg.org/statements/1/) |
| 12/2 | NSA, 국가안보시스템에 **PQC 즉시 전환** 권고. 같은 날 ONCD·NSA·CISA 공동성명 | [NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), [CISA 공동성명](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) |
| 12/2~3 | 빅테크 8개사 공동지지 성명. Cloudflare, 전면 PQ 전환 목표를 2029 → **2027** 로 당김 | [Cloudflare](https://blog.cloudflare.com/project-quantum-leap/) |
| 12/3 | NIST, "우리 PQC 표준의 안전성을 여전히 확신한다" 성명 | [NIST](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) |

### 1-1. 공개된 결과: RSA 가 아니라 격자

CIRG 평가문의 요지는 이렇다([CIRG](https://cirg.org/statements/1/)).

- Anthropic 의 핵심 주장은 **일부 모듈 격자 문제에 대한 양자, 준다항시간(quasi-polynomial) 알고리즘** 이다. 이 문제는 NIST 표준 ML-KEM·ML-DSA 의 기반이다.
- 현재 표준 파라미터에 적용하면 기존 공격보다 **훨씬 더 많은** 계산이 든다. 평가문은 규모를 "galactic" 이라 표현했다. 가장 작은 파라미터(ML-KEM-512, ML-DSA-44)에서도 $2^{1000}$ 양자 연산으로는 한참 부족하다고 한다.
- 고전(비양자) 공격의 개선은 없었다.
- 의미는 **점근적** 이다. ML-KEM·ML-DSA 는 링 차수 $n=256$ 을 고정하고 모듈 랭크 $k$ 를 키워 보안을 올린다. 공격의 이득은 $n$ 이 커지는 방향에 있다.
- 그럼에도 결론은 **"PQC 전환을 계속하라"** 이다. 전환을 미루면 이번 공격보다 훨씬 적은 양자 자원으로 깨지는 기존 암호(RSA·ECC)에 더 오래 기대게 된다는 이유다.

평가문이 밝힌 실행 시간은 다음과 같다. 랭크 $k$ 를 고정하면 다항식보다는 빠르게, 지수보다는 훨씬 느리게 증가한다.

$$
n^{\,\mathrm{poly}(k)\cdot \log n} \;=\; n^{O(\log n)} \quad (k\ \text{고정})
$$

### 1-2. 그런데 왜 NSA 는 "즉시"라고 했나

여기가 헷갈리는 지점이다. 공동성명은 미국 AI 기업들이 **"현재 사용 중인 일부 암호"** 에 영향을 주는 발견을 공개했다고 하면서도, *즉각적이고 광범위한 위협은 아니라고* 평가했다([CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)). 어느 회사가, 어느 알고리즘에 대해 무엇을 찾았는지는 **밝히지 않았다**.

공개된 Anthropic 논문은 *아직 거의 배포되지 않은* PQC 에 관한 것이다. 그래서 "현재 사용 중인" 암호에 대한 별개의 발견이 있다는 해석이 나온다. 영국 NCSC CTO 도 FT 에 "새로운 발견이 있었고 타당성도 확인됐다"고 말했다([IT조선](https://it.chosun.com/news/articleView.html?idxno=3000000002597)). 다만 그 발견이 RSA-2048 을 무너뜨린 것은 아니라고 관계자들이 설명했다고 같은 기사가 전한다.

암호공학자 Filippo Valsorda 는 NSA 기술 권고문이 *P-384·P-521 이외의 타원곡선과 EdDSA* 를 점검 대상으로 명시한 점을 근거로, 256비트 타원곡선(P-256, X25519, Ed25519)이 생각보다 약해졌을 가능성을 제기했다([IT조선 보도](https://it.chosun.com/news/articleView.html?idxno=3000000002597)). **이건 공개 문서에서 끌어낸 추론이지 확인된 사실이 아니다.** 이 글도 그 이상을 주장하지 않는다.

정리하면, 공개 기록으로는 **RSA 도 ECC 도 깨진 증거가 없다.** 그런데 정부와 빅테크가 동시에 "전환을 서둘러라"고 말했다. 실무자가 받아들일 메시지는 "무엇이 깨졌나"가 아니라 **"전환 일정을 앞당겨라"** 다.

### 1-3. 덤: RSA-1024 는 실제로 위험해졌다

소문과 별개로 확인된 사실이 하나 있다. 2026년 9월 GPU 로 RSA-260(862비트) 소인수분해 기록이 나왔다. 저자는 알고리즘 개선은 없다고 했고, RSA-2048 은 의미 있게 영향받지 않는다고 했다. 다만 1024비트 RSA 는 대규모 GPU 를 가진 조직에게 깨질 수 있는 범위로 들어왔다는 평가가 나온다([PostQuantum.com 정리](https://postquantum.com/security-pqc/sa-260-factored-gpu-devin/)). **DKIM 키, 오래된 임베디드 장비, 레거시 인증서에 남은 RSA-1024 는 지금 교체 대상이다.** 양자와 상관없는 이야기다.

## 2. "양자암호"와 "양자내성암호"는 다른 것이다

"양자암호를 알아본다"는 말을 들으면 이것부터 확인해야 한다. 이름이 비슷해서 자주 섞인다.

| | 양자암호 / QKD (Quantum Key Distribution) | 양자내성암호 / PQC (Post-Quantum Cryptography) |
| --- | --- | --- |
| 원리 | 물리(광자의 양자 상태)로 키를 나눔 | 양자컴퓨터로도 풀기 어려운 **수학 문제** |
| 구현 | 전용 광섬유·장비 필요 | **소프트웨어**. 기존 서버·라이브러리 업데이트로 적용 |
| 인증 | 스스로 못 함. 상대 확인에 별도 공개키·사전 공유키 필요 | 서명 알고리즘(ML-DSA 등)으로 인증까지 제공 |
| 정부 입장 | NSA·영국 NCSC·NATO 모두 정부·군사용으로 **권고하지 않음** | NIST 표준(FIPS 203/204/205), 각국 전환 정책의 중심 |

NSA 는 QKD 의 한계를 다섯 가지로 정리한다([NSA, QKD and QC](https://www.nsa.gov/Cybersecurity/Quantum-Key-Distribution-QKD-and-Quantum-Cryptography-QC/)).

1. 키 분배만 하는 부분 해법이고, 송신자 인증은 못 한다.
2. 전용 장비가 필요하다.
3. 신뢰 중계기가 필요해 비용과 내부자 위험이 커진다.
4. 실제 보안은 물리 법칙이 아니라 하드웨어 구현에 좌우된다.
5. 도청 감지 특성 때문에 서비스 거부에 취약하다.

결론은 PQC 가 더 싸고 관리하기 쉽다는 것이다. 영국 NCSC 도 정부·군사용 QKD 를 지지하지 않는다([NCSC](https://www.ncsc.gov.uk/sites/default/files/2026-05/Quantum-security-technologies.pdf)). NATO 문서도 같은 입장을 밝힌다([BSI 게재 NATO DPC 문서](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Crypto/NATO_Position-QKD.pdf?__blob=publicationFile&v=3)).

**일반 기업·서비스가 "양자 대비"로 검토할 것은 PQC 다.** QKD 영업을 받았다면 이 표를 먼저 떠올리면 된다.

## 3. 무엇으로 바꾸나 — 표준 알고리즘 지도

### 3-1. 국제(NIST)

| 용도 | 지금 쓰는 것 | 바꿀 것 | 표준 |
| --- | --- | --- | --- |
| 키 교환·캡슐화 | RSA 키 전송, ECDH (X25519, P-256) | **ML-KEM** (기본 권장 ML-KEM-768) | FIPS 203 |
| 전자서명 | RSA, ECDSA, EdDSA | **ML-DSA** | FIPS 204 |
| 전자서명(보수적 대안) | — | **SLH-DSA** (해시 기반, 서명 크기 큼) | FIPS 205 |
| 대칭키·해시 | AES, SHA-2/3 | 그대로. 키 길이 충분히(AES-256 등) | — |

NIST IR 8547 최종본(2026년 10월)의 일정은 다음과 같다([NIST IR 8547](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)).

- RSA·ECDSA·EdDSA·ECDH 같은 양자 취약 공개키 암호는 **2030년 이후 deprecated, 2035년 이후 disallowed** 된다.
- 기본 파라미터로 **ML-KEM-768** 을 권장한다.
- 키 교환은 *"지금 수집, 나중에 해독(harvest now, decrypt later)"* 때문에 TLS·IKE 같은 프로토콜에서 먼저 옮기도록 우선순위를 둔다.

IR 8547 은 정보 제공 문서다. 미국 연방기관의 구속력 있는 기한은 행정명령 14412 와 OMB M-26-15 에서 나온다. 고가치·고영향 시스템은 키 교환을 2030년 말, 서명을 2031년 말까지 옮겨야 한다(같은 문서).

### 3-2. 국내(KpqC)

- 한국형 양자내성암호 공모전(KpqC)에서 **2025년 1월 4종이 최종 선정** 됐다([KISA](https://seed.kisa.or.kr/kisa/ngc/pqc.do)).
  - 키 캡슐화: **NTRU+**, **SMAUG-T** (격자)
  - 서명: **HAETAE** (격자), **AIMer** (영지식+대칭키)
- 국정원은 2026년 11월 16일 「암호 안전성 기준」과 「양자내성암호 전환 가이드북」 **초안** 을 공개했다([국정원 보도자료](https://www.nis.go.kr/common/download.do?seq=CC0749BE2562AC001D184E5E85E08434)).
  - 국가 기밀·기반시설 등 중요시스템의 전환 목표를 **2035년 → 2031년** 으로 앞당겼다.
  - 확정본은 2027년 상반기 예정이다.

국가·공공기관 납품 시스템이라면 국정원 기준과 KpqC 를 따라야 할 수 있다. 일반 웹 서비스라면 브라우저·OS·클라우드가 따르는 NIST 표준(ML-KEM·ML-DSA)이 현실적인 기본값이다.

### 3-3. 이번 사건이 더한 교훈: 한 우물만 파지 말 것

CIRG 는 전환을 계속하라고 하면서 세 가지를 덧붙였다([CIRG](https://cirg.org/statements/1/)).

- 감당할 수 있는 **가장 높은 보안 수준** 을 고를 것
- 서로 다른 수학에 기반한 방식을 묶는 **하이브리드** 를 쓸 것
- 개별 방식을 빨리 갈아끼울 수 있게 **민첩하게(agile)** 설계할 것

ML-KEM·ML-DSA 는 둘 다 *구조화된 격자* 에 기대고 있다. 이번 결과는 당장 위협은 아니어도 바로 그 구조를 겨냥했다. 국내에서도 한국암호포럼 의장이 "예비 알고리즘과 신속한 교체 체계"를 강조했다([데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=209856)).

## 4. "당장 교체할 수 있는 건 없다"? — 사실 하나는 있다

### 4-1. 지금 바로 되는 것: TLS 키 교환 (하이브리드)

가장 급한 건 **키 교환** 이다. 오늘 오가는 암호문을 누가 저장해 두면, 나중에 깨는 순간 과거 내용이 열린다. 서명은 미래에 깨져도 이미 끝난 대화를 열지 못한다. Cloudflare 도 이 이유로 암호화를 먼저 바꾸고 인증을 나중에 했다고 설명한다([Cloudflare](https://blog.cloudflare.com/project-quantum-leap/)).

현재 표준적인 선택은 **X25519MLKEM768** 하이브리드다. 기존 X25519 와 ML-KEM-768 을 함께 써서 둘 중 하나만 버텨도 안전하다.

이미 꽤 깔려 있다.

- **브라우저 → Cloudflare 구간:** Cloudflare 기준 사람이 만든 연결의 73% 가 이미 PQ 암호화돼 있다(위 블로그, 2026년 12월 기준. 벤더 자체 측정).
- **OpenSSL 3.5:** ML-KEM·ML-DSA·SLH-DSA 를 지원하고, TLS 기본 키 공유에 X25519MLKEM768 이 들어간다([OpenSSL 3.5 릴리스 노트](https://github.com/openssl/openssl/blob/openssl-3.5/NEWS.md)).
- **Go 1.24:** `crypto/mlkem` 을 추가했고, `crypto/tls` 가 기본으로 X25519MLKEM768 을 제안한다([Go 1.24 Release Notes](https://go.dev/doc/go1.24)).
- **JDK 24:** ML-KEM(JEP 496), ML-DSA(JEP 497) API 가 들어갔다([JEP 496](https://openjdk.org/jeps/496), [JEP 497](https://openjdk.org/jeps/497)). JSSE(TLS) 의 하이브리드 키 교환 지원 여부는 사용하는 JDK 버전의 릴리스 노트로 따로 확인해야 한다.

즉 **"교체"가 아니라 "버전 업 + 설정"** 으로 되는 구간이 있다. 엣지(로드밸런서·CDN·인그레스)부터 확인하면 된다.

### 4-2. 아직 어려운 것: 인증서·서명

- **웹 인증서(WebPKI):** 공인 CA 가 PQ 인증서를 아직 일반 발급하지 않는다. Cloudflare 는 Merkle Tree Certificates 로 2027년 초 발급을 계획 중이다(위 블로그). 여기는 생태계를 기다려야 한다.
- **펌웨어 서명·하드웨어 신뢰 루트:** NSA 가 가장 먼저 짚은 곳이다. 제품을 산 뒤에는 알고리즘을 바꾸기 어렵기 때문이다([NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)). **지금 구매하는 장비부터** PQC 지원을 요구 조건에 넣는 게 현실적인 대응이다.
- **내부 JWT·mTLS·SSH 키:** 라이브러리 지원이 따라와야 한다. 다만 서명 크기가 커서(ML-DSA 서명은 수 KB 단위) 헤더 크기 한도, 토큰 저장 공간, MTU 를 미리 점검해야 한다.

## 5. 순서 — 실무 체크리스트

NSA 권고의 3단계는 *목록화 → 위험 평가 → 분류·실행* 이다([NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)). 백엔드 조직 기준으로 풀면 이렇다.

**① 목록화 (이번 주에 시작할 수 있는 것)**
- TLS 종단점별 프로토콜 버전과 키 교환 그룹. 외부 엣지, 내부 서비스 간, DB 연결을 나눠서 본다.
- 인증서와 키 알고리즘·길이: RSA-1024 가 남아 있으면 그것부터 교체한다.
- 코드 안의 서명·암호화: JWT 서명 알고리즘(RS256/ES256), 웹훅 서명, 저장 데이터 암호화의 키 래핑.
- 외부 의존: PG·은행·클라우드 KMS·HSM 의 PQC 지원 로드맵.

**② 위험 평가 — "얼마나 오래 비밀이어야 하나"**
데이터 보존 기간이 길수록 먼저 옮긴다. 의료·금융·신원 정보처럼 10년 뒤에도 노출되면 안 되는 데이터를 실어 나르는 구간이 1순위다. 평가 축은 *지금 수집, 나중에 해독* 이다.

**③ 실행 (쉬운 것부터)**
1. 엣지 TLS 를 **TLS 1.3 + X25519MLKEM768** 로 바꾼다. 라이브러리 버전 업과 설정으로 된다.
2. 내부 서비스 간 TLS·서비스 메시에도 같은 설정을 넣는다.
3. 신규 장비·SaaS 구매 조건에 PQC 지원을 명시한다.
4. 서명(JWT·코드서명·인증서)은 **알고리즘을 설정값으로 빼 두는** 것부터 한다. 바로 갈아끼우지 못해도 갈아끼울 수 있는 구조를 먼저 만든다.

**④ 암호 민첩성 (이번 사건의 진짜 교훈)**
알고리즘 이름이 코드에 하드코딩돼 있으면 다음 발표 때 또 "알아만 보는" 상태가 된다. 알고리즘은 설정으로 분리하고, 버전 필드를 데이터 포맷에 넣고, 이중 서명 기간을 운영할 수 있게 만든다. 그러면 다음 교체는 프로젝트가 아니라 배포가 된다.

## 근거의 한계

- **NSA 가 언급한 "현재 사용 중인 암호"에 대한 발견은 공개되지 않았다.** 어느 알고리즘인지, 얼마나 심각한지는 공개 기록으로 확인할 수 없다. 1-2절의 해석(256비트 타원곡선 가능성)은 공개 문서에서 나온 **추론** 이다.
- **Anthropic 논문의 수학은 직접 검증하지 않았다.** 이 글은 독립 검토 그룹 CIRG 의 평가와 NIST 성명을 근거로 썼다. CIRG 는 개인 자격 연구자 모임이고, 평가는 "초기" 평가다.
- **Cloudflare 의 73% 수치는 벤더 자체 측정** 이다. 중립적 제3자 측정은 찾지 못했다.
- **국정원 기준·가이드북은 초안** 이다. 2027년 상반기 확정 때 내용이 바뀔 수 있다.
- **라이브러리 지원 현황(OpenSSL·Go·JDK)** 은 각 릴리스 노트 기준이다. 실제 배포 환경의 버전과 빌드 옵션에 따라 다르다. 적용 전에 직접 핸드셰이크를 떠서 확인해야 한다.
- 이 글은 일반 기업·서비스 관점이다. 국가·공공기관 납품 시스템은 국정원 「암호 안전성 기준」을 따라야 한다.

## References

**1차·공식 문서**
1. CIRG, *Initial Assessment of Anthropic's Findings on Lattice Cryptography* (2026-11-30). <https://cirg.org/statements/1/>
2. NSA, *NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems* (2026-12-02). <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
3. ONCD·NSA·CISA, *Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities* (2026-12-02). <https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities>
4. NIST, *NIST Statement on Implications of Recent Research on Cryptographic Security* (2026-12-03). <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>
5. D. Moody et al., *NIST IR 8547: Transition to Post-Quantum Cryptography Standards* (Final, 2026-10). <https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf>
6. NIST, *FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA)* (2024-08). <https://csrc.nist.gov/projects/post-quantum-cryptography>
7. NSA, *Quantum Key Distribution (QKD) and Quantum Cryptography (QC)*. <https://www.nsa.gov/Cybersecurity/Quantum-Key-Distribution-QKD-and-Quantum-Cryptography-QC/>
8. UK NCSC, *Quantum security technologies*. <https://www.ncsc.gov.uk/sites/default/files/2026-05/Quantum-security-technologies.pdf>
9. NATO DPC, *Position Paper on Quantum Key Distribution* (BSI 게재). <https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Crypto/NATO_Position-QKD.pdf?__blob=publicationFile&v=3>
10. KISA 암호이용활성화, *양자내성암호*. <https://seed.kisa.or.kr/kisa/ngc/pqc.do>
11. 국가정보원, *국정원, 양자시대 대비 안전한 '암호 사용기준ㆍ지침' 제시* (2026-11-16). <https://www.nis.go.kr/common/download.do?seq=CC0749BE2562AC001D184E5E85E08434>
12. OpenJDK, *JEP 496: Quantum-Resistant Module-Lattice-Based Key Encapsulation Mechanism*. <https://openjdk.org/jeps/496>
13. OpenJDK, *JEP 497: Quantum-Resistant Module-Lattice-Based Digital Signature Algorithm*. <https://openjdk.org/jeps/497>
14. The Go Authors, *Go 1.24 Release Notes*. <https://go.dev/doc/go1.24>
15. OpenSSL, *NEWS for OpenSSL 3.5*. <https://github.com/openssl/openssl/blob/openssl-3.5/NEWS.md>

**벤더 1차 (벤더 주장으로 읽을 것)**
16. Cloudflare, *Project Quantum Leap: Cloudflare will be fully post-quantum in 2027* (2026-12-03). <https://blog.cloudflare.com/project-quantum-leap/>
17. Cloudflare, *Post-quantum cryptography is still safe* (2026-12-01). <https://blog.cloudflare.com/pq-is-still-safe/>

**보도 (사실관계 보조)**
18. 한겨레, *금융거래 암호체계 'RSA-2048' 해독설…독일, 집중 점검 나서* (2026-12-01). <https://www.hani.co.kr/arti/international/america/1289921.html>
19. IT조선, *AI 암호 해독 우려 재확산에 PQC 전환 가속…연구 공개 방식 논란* (2026-12-04). <https://it.chosun.com/news/articleView.html?idxno=3000000002597>
20. 데일리시큐, *RSA-2048 해독설에 글로벌 암호학계 긴장* (2026-11-30). <https://www.dailysecu.com/news/articleView.html?idxno=209856>
21. PostQuantum.com, *RSA-260 Factored on GPUs With Code Built by Devin Agent*. <https://postquantum.com/security-pqc/sa-260-factored-gpu-devin/>
