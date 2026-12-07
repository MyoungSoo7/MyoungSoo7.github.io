---
layout: post
title: "크롬·아이메시지·시그널은 이미 양자내성암호를 쓴다 — 맞는 말이다, 단 '키 교환'까지만"
date: 2026-12-08 00:01:57 +0900
categories: [security, cryptography]
tags: [PQC, 양자내성암호, ML-KEM, X25519MLKEM768, Chrome, iMessage, PQ3, Signal, PQXDH, SPQR]
---

"크롬·아이메시지·시그널이 이미 양자내성암호(PQC)를 적용했다"는 말은 **사실**이다. 세 곳 모두 공식 문서와 블로그로 확인된다. 다만 이 문장만 보면 오해하기 쉽다. 세 곳이 바꾼 것은 **암호화 키를 합의하는 부분(키 교환)** 이다. **상대가 진짜인지 확인하는 부분(인증·서명)** 은 아직 기존 암호 그대로다. 이 글은 각 서비스가 언제, 무엇을, 어디까지 바꿨는지 1차 출처로 정리한다.

RSA·ECC 가 왜 문제이고 기업이 무엇부터 바꿔야 하는지는 앞선 글 [「"RSA 뚫렸다"는 소식 다음 날」](/2026/12/04/rsa-broken-rumor-and-what-to-replace-with-pqc/)에 정리했다.

## 1. 왜 '키 교환'부터인가 — Harvest Now, Decrypt Later

세 회사가 똑같은 이유를 든다. **지금 녹화해 두고 나중에 푸는 공격(Harvest Now, Decrypt Later, HNDL)** 이다.

> In TLS, even though the symmetric encryption algorithms that protect the data in transit are considered safe against quantum cryptanalysis, the way that the symmetric keys are created is not. — [Chromium Blog, 2023-08-10](https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html)

- 본문을 암호화하는 대칭키 암호(AES 등)는 양자컴퓨터에도 대체로 안전하다고 본다.
- 깨지는 것은 그 대칭키를 **합의하는 과정**(ECDH 등)이다.
- 공격자가 오늘 트래픽을 통째로 저장해 두면, 나중에 충분히 큰 양자컴퓨터가 나왔을 때 키 합의를 역산해서 **과거 대화를 소급해서 풀 수 있다.**

반면 인증(서명)은 사정이 다르다. 상대를 사칭하려면 **통신하는 바로 그 순간에** 양자컴퓨터가 있어야 한다. 녹화해 뒀다가 나중에 깰 수 있는 대상이 아니다. 그래서 세 곳 모두 키 교환을 먼저 바꿨다. Apple 은 PQ3 발표에서 이 판단을 직접 적었다(아래 3절).

## 2. 크롬 — TLS 키 교환

| 시점 | 변화 | 출처 |
| --- | --- | --- |
| Chrome 116 (2023-08) | TLS 에 하이브리드 **X25519Kyber768** 지원 시작. 115 는 플래그 뒤에 있었다 | [Chromium Blog](https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html) |
| 2024 | 데스크톱 Chrome 클라이언트 100%에 활성화 | [Google Security Blog](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html) |
| **Chrome 131** (2024-11) | 표준화된 **ML-KEM**(FIPS 203)으로 전환. 코드포인트 0x6399 → **0x11EC (X25519MLKEM768)**. 구 Kyber 지원 중단 | [Google Security Blog](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html) |

이렇게 된 이유가 있다. Kyber 가 ML-KEM 으로 표준화되면서 작은 기술적 변경이 들어갔고, 그 때문에 이미 배포된 버전과 호환되지 않았다. Google 은 두 가지를 동시에 지원하지 않기로 했다. 이유는 두 가지다. 실험용 알고리즘에 생태계가 굳어 버리는 것을 막고 싶었고, 양자내성 키 공유 값은 크기가 커서 두 개를 한꺼번에 미리 보낼 수 없었다.

**주의할 점이 둘 있다.**

- **서버도 지원해야 쓰인다.** 크롬이 X25519MLKEM768 을 제안해도 서버가 고르지 않으면 기존 X25519 로 연결된다.
- **크기가 문제를 일으킨다.** 이 방식은 ClientHello 를 1KB 넘게 키운다. 메시지 크기를 잘못 하드코딩한 미들박스가 연결을 끊는 사례가 있었다. Google 은 기업 관리자용으로 `PostQuantumKeyAgreementEnabled` 정책을 두고 기능을 끌 수 있게 했다. 다만 *임시 조치*라고 못박았다.

**인증서(서명)는 아직이다.** Cloudflare 의 PQC 지원 현황 문서에 따르면 Chrome 은 공개 루트 저장소에 표준 X.509 양자내성 인증서를 넣을 계획이 없다. 대신 IETF 에서 **Merkle Tree Certificates(MTC)** 를 개발하고 있고, 아직 타당성 검토 단계다([Cloudflare Docs](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/)).

## 3. 아이메시지 — PQ3

Apple 은 2024-02-21 **PQ3** 를 발표했다([Apple Security Research](https://security.apple.com/blog/imessage-pq3/)). 요지는 다음과 같다.

- **처음부터 양자내성.** 각 기기가 등록할 때 Kyber(현 ML-KEM) 공개키를 Apple 서버에 올린다. 그래서 상대 기기가 오프라인이어도 **첫 메시지부터** 양자내성 키로 암호화할 수 있다.
- **주기적 재키잉.** 대화 도중에도 새 양자내성 키를 섞는다. 키 하나가 털려도 이후 대화는 다시 안전한 상태로 돌아온다(post-compromise security). Apple 은 이것을 *"Level 3"* 라고 부른다.
- **매번이 아니라 주기적으로.** 양자내성 키는 크다. 그래서 ECDH 키는 응답마다 갱신하고, 양자내성 키는 조건을 만족할 때만 보낸다. 메시지 크기와 서버 용량을 고려한 선택이다.
- **하이브리드.** ECC 와 양자내성 암호를 함께 쓴다. PQ3 를 깨려면 둘 다 깨야 한다.
- **형식 검증.** 두 갈래로 증명했다. 워털루대 Douglas Stebila 교수는 게임 기반 증명을 했고([논문 PDF](https://security.apple.com/assets/files/Security_analysis_of_the_iMessage_PQ3_protocol_Stebila.pdf)), ETH Zürich 의 Basin·Linker·Sasse 는 Tamarin 으로 기계 검증 증명을 했다([USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/linker)).

**인증은 기존 암호 그대로다.** Apple 이 직접 밝혔다.

> With PQ3, iMessage continues to rely on classical cryptographic algorithms to authenticate the sender … because these mechanisms can't be attacked retroactively with future quantum computers. — [Apple Security Research](https://security.apple.com/blog/imessage-pq3/)

**아이메시지만이 아니다.** iOS 26·macOS Tahoe 26 부터는 `URLSession`·`Network` 프레임워크의 TLS 1.3 이 **X25519MLKEM768 을 기본으로 제안**한다. 이 API 를 쓰는 시스템 서비스와 앱에 모두 적용된다([Apple TLS security](https://support.apple.com/guide/security/tls-security-sec100a75d12/web)). 서버 지원 여부는 macOS Tahoe 26 에서 `nscurl --tls-diagnostics https://<서버>`로 확인할 수 있다([Apple Support 122756](https://support.apple.com/en-us/122756)). 여기에도 같은 단서가 붙는다. *서버가 지원할 때만* 쓰이고, 큰 ClientHello 를 읽지 못하는 낡은 서버와는 연결이 실패할 수 있다.

## 4. 시그널 — PQXDH, 그리고 SPQR(Triple Ratchet)

시그널은 두 단계로 바꿨다.

**1단계 — PQXDH (2023-09-19)** ([Signal Blog](https://signal.org/blog/pqxdh/))

- 대화를 처음 열 때 쓰던 X3DH 를 PQXDH 로 올렸다. X25519 와 CRYSTALS-Kyber 로 각각 공유 비밀을 만들고 둘을 합친다. 공격자는 **둘 다** 깨야 한다.
- 양쪽이 최신 앱을 쓰는 **새 대화부터** 적용됐다.
- 시그널도 한계를 적었다. 통신하는 그 순간에 양자컴퓨터를 가진 공격자(contemporaneous quantum attacker)를 막으려면 추가 업그레이드가 필요하다고 했다.

**2단계 — SPQR (2025-10-02)** ([Signal Blog](https://signal.org/blog/spqr/))

- PQXDH 는 *대화의 시작*만 보호했다. 대화가 이어지는 동안 키를 계속 바꿔서 지키는 전방 비밀성(FS)과 침해 후 회복(PCS)은 여전히 기존 Double Ratchet(ECDH)에 의존했다.
- 그래서 ML-KEM 기반의 **Sparse Post-Quantum Ratchet(SPQR)** 을 추가했다. 기존 Double Ratchet 과 나란히 돌리고, 두 키를 KDF 로 섞는다. 이 조합이 **Triple Ratchet** 이다.
- ML-KEM 키는 크다. 그래서 작은 조각으로 쪼개서 보내고, **소실 정정 부호(erasure code)** 로 조각 일부가 사라져도 복원되게 했다. 대역폭이 크게 늘지 않는다.
- **배포는 점진적이다.** 상대가 아직 SPQR 을 모르면 그 세션은 SPQR 없이 진행된다(다운그레이드 허용). 중간자가 이것을 악용하지 못하도록 두 장치를 뒀다. SPQR 데이터는 메시지 MAC 으로 보호되고, 다운그레이드는 첫 왕복에서만 허용된다. 시그널은 모든 클라이언트가 지원하게 되면 SPQR 을 강제하는 업데이트를 내고, 그때 SPQR 없는 오래된 세션을 보관 처리하겠다고 밝혔다. **그 강제 업데이트가 이미 나왔는지는 이 글에서 확인하지 못했다.**

## 5. 한눈에

| | 키 교환 (HNDL 방어) | 대화 중 재키잉 | 인증·서명 | 적용 조건 |
| --- | --- | --- | --- | --- |
| **Chrome** | ✅ X25519MLKEM768 (131+) | 해당 없음 (TLS 세션 단위) | ❌ 기존 인증서. MTC 검토 중 | 서버가 ML-KEM 을 지원해야 함 |
| **iMessage** | ✅ PQ3 | ✅ 주기적 양자내성 재키잉 | ❌ 기존 암호 (Apple 명시) | 양쪽 기기가 PQ3 지원 |
| **Apple OS TLS** | ✅ iOS 26·macOS 26 기본 제안 | 해당 없음 | ❌ 기존 인증서 | 서버가 지원해야 함 |
| **Signal** | ✅ PQXDH (2023) | ✅ SPQR / Triple Ratchet (2025) | ❌ 기존 암호 | 양쪽이 최신 클라이언트. SPQR 강제 시점은 미확인 |

세 곳은 공통된 설계 원칙을 따른다.

1. **하이브리드.** 기존 ECC 를 빼지 않고 양자내성 암호를 *더한다*. Chromium 블로그는 그 이유도 적었다. 2022~2023년 NIST 후보 알고리즘 몇 개가 값싼 일반 하드웨어로 깨졌다. 새 알고리즘을 단독으로 믿기에는 아직 이르다는 판단이다.
2. **ML-KEM(구 Kyber) 하나로 수렴.** 세 곳 모두 같은 KEM 을 쓴다.
3. **크기 문제를 설계로 푼다.** Chrome 은 하나의 키 공유만 미리 보낸다. Apple 은 재키잉을 주기적으로만 한다. Signal 은 조각과 소실 정정 부호를 쓴다.

## 6. 그래서 무엇이 남았나

- **인증·서명의 양자내성 전환.** 세 곳 모두 아직이다. 실시간 양자 공격이 가능해지기 전까지는 시간이 있다는 판단이지만, 언젠가 해야 할 일이다. 웹에서는 양자내성 서명이 인증서 체인을 크게 키운다는 문제가 걸려 있고, MTC 같은 새 구조를 검토하는 이유도 그것이다.
- **서버 쪽.** 브라우저와 OS 는 이미 X25519MLKEM768 을 제안한다. 운영하는 서버가 응답하지 않으면 그 연결은 여전히 기존 키 교환으로 열린다. 자기 서버의 지원 여부는 위 `nscurl` 명령이나 [Cloudflare Radar 의 브라우저 지원 확인 도구](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/)로 볼 수 있다. OpenSSL 3.5·Go 1.24 이후는 기본 지원한다(앞선 글 참고).
- **미들박스.** 큰 ClientHello 를 처리하지 못하는 장비가 아직 있다. Chrome 과 Apple 모두 이 문제를 직접 언급했다.

**정리:** "이미 적용했다"는 사실이다. 정확히 말하면 **"오늘 녹화된 트래픽이 미래에 풀리는 것"은 막기 시작했다**는 뜻이다. "양자컴퓨터 시대에도 완전히 안전하다"는 뜻은 아니다.

---

## References

**1차·공식**

- Chromium Blog, *Protecting Chrome Traffic with Hybrid Kyber KEM* (2023-08-10) — <https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html>
- Google Online Security Blog, *A new path for Kyber on the web* (2024-09-13) — <https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html>
- Apple Security Research, *iMessage with PQ3* (2024-02-21) — <https://security.apple.com/blog/imessage-pq3/>
- Apple Platform Security, *TLS security* · *Quantum-secure cryptography in Apple operating systems* — <https://support.apple.com/guide/security/tls-security-sec100a75d12/web> · <https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web>
- Apple Support, *Prepare your network for quantum-secure encryption in TLS* (2026-06-18) — <https://support.apple.com/en-us/122756>
- Signal Blog, *Quantum Resistance and the Signal Protocol* (PQXDH, 2023-09-19) — <https://signal.org/blog/pqxdh/>
- Signal Blog, *Signal Protocol and Post-Quantum Ratchets* (SPQR, 2025-10-02) — <https://signal.org/blog/spqr/>

**동료심사·학술**

- D. Stebila, *Security analysis of the iMessage PQ3 protocol* (2024) — <https://security.apple.com/assets/files/Security_analysis_of_the_iMessage_PQ3_protocol_Stebila.pdf>
- F. Linker, R. Sasse, D. Basin, *A Formal Analysis of Apple's iMessage PQ3 Protocol*, USENIX Security 2025 — <https://www.usenix.org/conference/usenixsecurity25/presentation/linker>

**참고**

- Cloudflare Docs, *PQC support* (서드파티 지원 현황, Chrome 서명 계획) — <https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/>
