---
layout: post
title: "딥마인드 AI 가 RSA-1024 의 약점을 찾았다? — 잰 것·증명한 것·추정한 것을 나눠 읽기"
date: 2026-12-08 00:02:02 +0900
categories: [security, cryptography]
tags: [rsa, nfs, deepmind, pkcs11, hsm, ai-agents, pqc]
---

2026년 11월 초 Google DeepMind 가 RSA 관련 워킹페이퍼 두 편을 냈다. 그 뒤로 "AI 가 RSA-1024 를 깼다"는 말이 돌았다. 논문 원문을 읽어 보면 **깬 것은 없다.** 다만 _1024비트 RSA 서명 인터페이스_ 에 대한 공격 비용을 실제로 다시 쟀고, 몇 가지는 증명했고, 나머지는 점근식으로 추정했다. 이 글은 그 셋을 섞지 않고 나눠서 정리한다.

이전 글과 이어지는 내용이다:

- [P=BQP 루머 팩트체크]({% post_url 2026-12-04-p-equals-bqp-rumor-fact-check %}) — 이 논문을 한 절로 짧게 다뤘다.
- [RSA 가 깨졌다는 소문과 PQC 로 무엇을 바꿀지]({% post_url 2026-12-04-rsa-broken-rumor-and-what-to-replace-with-pqc %})

## 한 줄 요약

> 1024비트 키의 **개인키를 복원하지도, 인수분해하지도 않았다.** 서명 오라클에 약 40억 번 질의할 수 있다는 전제에서 "임의 메시지 서명 하나 위조"의 비용을 **1,380 → 391 CPU 코어·년**으로 줄였다(실측). 개선은 알고리즘이 아니라 구현에서 나왔다. 2048비트 이상 RSA 는 영향이 없다고 저자들이 직접 적었다.

## 1. 배경 — 무엇을 푸는 문제인가

RSA 의 안전성은 "$N$ 을 인수분해하지 않고는 $x^e \bmod N$ 의 $e$ 제곱근을 구할 수 없다"는 가정에 기댄다. 가장 좋은 일반 공격은 수체체(GNFS)로 $N$ 을 인수분해하는 것이고, 비용은

$$
L_N[a, c] = \exp\!\big((c + o(1))(\ln N)^{a}(\ln\ln N)^{1-a}\big), \qquad
c_{\text{GNFS}} = (64/9)^{1/3} \approx 1.9230
$$

에서 $L_N[1/3, 1.9230]$ 이다. 이 분야의 진전은 지수 상수 $c$ 를 얼마나 낮추느냐로 잰다. 아래에서 $L[c]$ 는 $L_N[1/3, c]$ 를 줄여 쓴 것이다.

Joux, Naccache, Thomé (2007)는 이렇게 물었다. **잠시 서명 오라클을 쓸 수 있다면 그 뒤에 남의 메시지 서명을 만들기가 얼마나 쉬워지는가?**

- **오프라인 단계**: 공격자가 고른 값들의 $e$ 제곱근(=서명)을 오라클에게 받는다. 질의는 표적을 알기 전에 모두 끝낸다(비적응형).
- **온라인 단계**: 오라클이 사라진다. 무작위 표적 $t$ 의 $t^{1/e} \bmod N$ 을 스스로 계산해야 한다.

오라클은 두 종류다.

- **무제한 오라클**: 어떤 값이든 받는다. PKCS#11 의 raw RSA(`CKM_RSA_X_509`)가 여기에 해당한다.
- **아핀 오라클**: 고정된 $c$ 에 작은 $z$ 를 더한 $c+z$ 꼴만 받는다. 서명 장치가 호출자의 데이터를 정해진 패딩 형식에 끼워 넣는 상황을 모델링한다.

무제한 오라클의 경우 온라인 비용은 특수 수체체(SNFS) 수준인 $L[c_{\text{SNFS}}]$, $c_{\text{SNFS}} = (32/9)^{1/3} \approx 1.5263$ 이다. 일반 인수분해($1.9230$)보다 훨씬 싸다.

Shea, Haller, Suhl, Heninger, Thomé 는 이를 1024비트에서 실제로 돌렸다([IACR ePrint 2026/2131](https://eprint.iacr.org/2026/2131), 2026년 9월). 오프라인 약 1,200 코어·년, 질의 $4.07 \times 10^9$ 회, 표적 하나의 근에 180 코어·년이 들었다. DeepMind 논문은 이 결과 위에 쌓은 후속 연구다.

## 2. 실제로 돌려서 잰 것 (measured)

[Modular Roots from a Restricted Oracle 워킹페이퍼](https://storage.googleapis.com/deepmind-media/papers/Faster_Affine_Root_and_a_1024bit%20Computation.pdf) §1 과 §5 에 나온 내용이다.

| 항목 | Shea 외 (2026) | DeepMind | 비율 |
| --- | --- | --- | --- |
| 오프라인 | 1,200 코어·년 | 318 코어·년 | |
| 온라인(첫 근) | 180 코어·년 | 73 코어·년 | |
| 합계 | **1,380** | **391** | **3.5×** |
| 달력 시간 | 약 5개월 | 3.2일(전체 규모 체 시작부터) | 주로 병렬도 차이 |

- **같은 인스턴스를 다시 돌렸다.** 모듈러스, 다항식, 인수기저 범위가 모두 이전 연구와 같다. 저자들은 3.5배가 알고리즘 개선이 아니라 구현과 실행에서 나왔다고 명시한다.
- 단계별로 보면 두 체(sieving) 단계에서 2.7배와 4.0배, 하강(descent)에서 2.2배, 근 추출에서 약 6배가 줄었다. 같은 기계에서 최적화한 시버가 CADO-NFS 보다 1.8–4.4배 빨랐다.
- 장비는 최대 30만 CPU 코어와 GPU 16장이었다.
- 이 계산은 **무제한 오라클** 을 가정한다.
- **인수분해는 하지 않았다.** 같은 모듈러스를 인수분해하는 데는 50만–100만 코어·년이 들 것으로 추정한다. 즉 결과물은 "개인키"가 아니라 "오라클이 사라진 뒤 서명 하나 만들기"다.

## 3. 증명한 것 (proved)

### 3-1. √N 임계값 정리

핵심 질문은 이것이다. **패딩 형식이 정말 공격을 어렵게 만드는가?**

논문의 정리 4.1, 따름정리 4.2, 명제 4.3 은 다음을 증명한다. 고정된 어떤 $c$ 에 대해서든, 가변부 $z$ 가 $O(N^{1/2})$ 개 값을 가질 수 있으면 아핀 오라클은 무제한 오라클을 흉내 낼 수 있다. 질의 하나에 두 번 질의하면 되고, 재무작위화는 평균 상수 번이면 된다.

원리는 이렇다. $c+z \equiv \rho(c+z') \pmod N$ 이면 $\rho$ 의 근은 허용된 두 입력의 근의 비율이다. 이런 $(z, z')$ 을 찾는 일은 행렬식이 $N$ 인 2차원 격자의 최근접 벡터 문제가 된다. Lagrange–Gauss 축약과 Babai 최근접 평면법으로 두 좌표가 모두 $2.08\,N^{1/2}$ 아래인 점을 찾는다.

반대 방향도 증명했다. 창이 $N^{1/2}$ 보다 작으면 필요한 재추첨 수의 하한이 비트를 하나 뺄 때마다 4배씩 커진다.

이 부분은 저자들 표현으로 "휴리스틱 가정 없이" 증명된 것이다. 이 글에서 가장 단단한 결과다.

### 3-2. PKCS#11 메커니즘에 대입하면

논문 §4.2 의 분류를 옮기면 다음과 같다(1024비트 기준).

| 서명 인터페이스 | 해당 모델 | 의미 |
| --- | --- | --- |
| `CKM_RSA_X_509` (raw RSA) | 무제한 | §2 의 계산이 그대로 적용됨 |
| `CKM_RSA_PKCS` + 반 블록(약 64바이트) 초과 데이터 | 무제한과 동등 | 패딩이 방어가 되지 않음 |
| `CKM_RSA_PKCS` + 64바이트 다이제스트 | 임계값 위(실측) | 아래 참고 |
| `CKM_RSA_PKCS` + 32바이트 다이제스트 | 아핀 | 더 어려운 문제로 남음 |
| 장치 내부에서 해시(`CKM_SHA256_RSA_PKCS` 류) | 두 모델 모두 밖 | 이 공격 모델이 성립하지 않음 |

정확히 $N^{1/2}$ 지점은 증명이 아니라 **측정**이다. 1024비트에서 $2^{512}$ 개 오프셋 창(무작위 모듈러스 비트의 정확히 절반)은 질의당 평균 1.26회의 재무작위화가 필요했다(논문 그림 4).

## 4. 추정한 것 (estimated)

여기부터는 모두 점근식이다. 이 크기에서 실제로 돌린 것은 없다.

### 4-1. 아핀 문제의 비용

32바이트 다이제스트처럼 창이 짧아 §3 의 환원이 통하지 않는 경우다(정리 3.1).

- 근 하나당 비용(오프라인 포함): $L[1.8171] \to L[1.5803]$
- 오프라인을 $L[1.5930]$ 으로 키우면 온라인은 $L[c_{\text{SNFS}}] = L[1.5263]$
- 오프라인을 $L[1.6373]$ 까지 키우면 온라인은 $L[(8/3)^{1/3}] = L[1.3867]$ 에 한없이 가까워진다

개선은 두 곳에서 나왔다. 하나는 매끄러움(smoothness) 검사의 **다단 조기 중단(early abort)** 을 임의 단계 수에 대해 최적화한 것이고, 다른 하나는 허용된 입력만으로 인수기저를 확장한 것이다. 오프라인 비용 $L[1.6373]$ 도 인수분해 비용 $L[1.9230]$ 보다 한참 낮다.

발표 때 돈 "약 1,600배"라는 숫자는 이런 지수 차이를 환산한 이론값이다. 측정치가 아니다. 점근식의 $o(1)$ 항은 구체적인 비트 크기에서 얼마인지 정해지지 않는다.

### 4-2. Fan Factories — 여러 키를 한꺼번에 인수분해할 때

[두 번째 워킹페이퍼](https://storage.googleapis.com/deepmind-media/papers/Fan_Factories_Multiple_Number_Fields_in_Factorization_Factories_and_Batch_NFS.pdf)(2026-11-05)는 서명이 아니라 **진짜 인수분해** 를 다룬다. 다만 같은 크기의 정수를 **여러 개** 인수분해하는 상황에 한정된다.

- 기존: Coppersmith 의 다중 수체체(MNFS)는 사전계산 없이 $L[1.9019]$. 같은 Coppersmith 의 인수분해 공장(factory)은 사전계산 $L[2.0069]$ 를 치르면 정수 하나당 $L[1.6386]$.
- 문제는 그 중간이었다. 사전계산 예산이 GNFS 한 번 정도면 1993년 이후 최선은 MNFS 의 $L[1.9019]$ 였다.
- 새 결과: 정수마다 자기만의 수체 "부채(fan)"를 주고 공통 유리측 사전계산을 같이 쓰면, 예산이 GNFS 한 번일 때 추가 정수 하나당 $L[1.7929]$ 가 된다.
- 선행 차수 추정(즉 $o(1)$ 을 0 으로 둔 값)으로 1024비트에서 추가 키 하나가 GNFS 한 번의 약 1/58, MNFS 보다 약 30배 싸다. 사전계산까지 포함해도 정수가 3개 이상이면 MNFS 보다 싸다.
- 대수 항등식과 실현가능성 증거는 **Lean 4 로 기계 검증** 했다고 적혀 있다. 하지만 알고리즘을 구현해 돌린 것은 아니다.
- 정수 **하나** 만 인수분해할 때는 아무 이득이 없다.

저자들은 "선행 차수 추정은 개선의 크기를 가리킬 뿐 실행 시간을 예측하지 않는다"(§4 취지)고 직접 선을 긋는다.

## 5. 위협 모델 — 누가 걱정해야 하나

§2·§3 의 공격이 실제로 성립하려면 다음이 **모두** 필요하다.

1. **1024비트 RSA 키.** NIST 는 1024비트 RSA 를 서명 생성용으로 승인하지 않는다([NIST SP 800-131A Rev. 2](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final)).
2. **원시 입력을 고를 수 있는 서명 인터페이스.** HSM 이나 PKCS#11 토큰에서 raw RSA 를 허용하거나, 호출자가 반 블록 넘는 데이터를 패딩에 직접 넣을 수 있는 경우다. 블라인드 RSA 같은 프로토콜도 사실상 서명 오라클을 노출한다.
3. **표적을 알기 전에 약 40억 회 질의.** 논문의 계산에서는 오라클이 40억 5,591만 6,065회 질의에 20분 배치로 답했다. 실제 장치가 이 속도와 횟수를 허용하는지는 별개의 문제다.
4. **수백 코어·년의 계산.**

반대로 말하면 이렇다.

- 2048비트 이상 RSA 는 해당하지 않는다. 두 논문 모두 첫 쪽에 이를 명시한다. Fan Factories 의 2048비트 사전계산만 해도 약 $2^{117}$ 연산 규모라 현실 위협이 아니다.
- 해시를 장치 안에서 계산하는 메커니즘은 이 모델 밖이다.
- 공개키만 가진 외부 공격자에게는 해당하지 않는다.

## 6. "AI 가 했다"는 부분

이 연구가 화제가 된 진짜 이유는 계산을 누가 했느냐다. 논문 §6 에 따르면 다음과 같다.

- **두 에이전트 구조**: 감독자(Model A)가 설계를 쓰고 체크포인트를 정하고 모든 결과를 감사했다. 실행자(Model B)가 코드를 쓰고 분산 작업을 돌리고 장애를 고쳤다.
- 규모: 새 코드 약 33,500줄, 분산 실험 336회, 4일 미만.
- 사람 연구자는 짧은 메시지 약 20개를 보냈다. 대부분 승인이었다.
- 리허설에서 드러나지 않던 문제를 실행 중에 해결했다. 시버의 하강 모드가 포기한 82–85비트 노드가 있었고, **32비트 인덱스 오버플로 때문에 처음 계산한 근이 틀렸다**(표 4). 이 오류는 검증 단계에서 잡혔다.
- Fan Factories 는 한 모델이 증명을 만들고 다른 모델이 검증하는 구조였다.

여기서 읽어야 할 교훈은 "AI 가 혼자 했다"가 아니다. **틀린 첫 결과를 잡아낸 것이 검증 단계였다** 는 점이다. 서명 하나는 $s^e \equiv t \pmod N$ 으로 공개키만 있으면 누구나 검증할 수 있다. 결과를 값싸게 검증할 수 있는 문제였기 때문에 에이전트에게 맡길 수 있었다. 이 점은 [모델 성능보다 문제 접근과 검증 전략]({% post_url 2026-12-07-problem-framing-and-verification-over-model-performance %})에서 다룬 이야기와 같다.

공저자 중에는 Nadia Heninger(UCSD/Inria)와 Emmanuel Thomé(Inria, CADO-NFS 개발진)가 있다. 둘 다 이 분야의 1차 연구자이고, 선행 연구 Shea 외 (2026)의 공저자다. 결과의 신뢰도를 판단할 때 고려할 만한 사실이다.

## 7. 그래서 무엇을 해야 하나

1. **1024비트 RSA 키가 아직 있다면 폐기 일정을 잡는다.** 새 결과가 아니어도 이미 NIST 기준 밖이다.
2. **HSM·PKCS#11 에서 raw RSA(`CKM_RSA_X_509`)를 끈다.** 서명은 장치 내부에서 해시하는 메커니즘(`CKM_SHA256_RSA_PKCS`, `CKM_SHA256_RSA_PKCS_PSS` 등)으로 노출한다.
3. **서명 API 의 질의 횟수와 입력 형식을 감사한다.** 수십억 건 질의가 경보 없이 통과하는 구조인지 확인한다.
4. **장기적으로는 PQC 로 옮긴다.** 이 논문과는 별개로 양자 위협 때문이다. 대체 알고리즘은 [이전 글]({% post_url 2026-12-04-rsa-broken-rumor-and-what-to-replace-with-pqc %})에 정리했다.

## 근거의 한계

- 두 논문 모두 **워킹페이퍼** 다. 동료심사를 거치지 않았고, 전체 증명과 구현 세부는 "full version"으로 미뤄져 있다. 코드도 공개되지 않았다.
- §2 의 391 코어·년은 저자 측 1차 측정이다. 같은 인스턴스를 제3자가 재현한 결과는 아직 없다. GPU 선형대수(약 330 GPU·시간)는 CPU 코어·년 합계에 포함되지 않았다.
- §4 의 모든 수치는 점근 지수 또는 $o(1)$ 을 0 으로 둔 선행 차수 추정이다. 구체적인 실행 시간을 뜻하지 않는다.
- 공식 발표는 Pushmeet Kohli 의 X 게시글("Advancing the frontier of cryptanalysis", 2026-11-06)이다. deepmind.google 블로그 페이지는 확인되지 않았다(시도한 URL 404). 이 글의 수치는 모두 논문 PDF 에서 직접 확인한 것이다.
- 보도 기사와 2차 해설은 수치를 반올림하거나 "깼다"로 과장한 경우가 많아 근거로 쓰지 않았다.

## References

1. K. Dvijotham, N. Heninger, O. Jones, P. Kohli, B. Kozlovskii, S. Kushagra, C. Pabbaraju, R. Stanforth, A. Thakurta, E. Thomé, N. Tomašev, A. Z. Wagner. *Modular Roots from a Restricted Oracle: Faster Affine Roots and a 1024-bit Computation.* Google DeepMind working paper, 2026. [PDF](https://storage.googleapis.com/deepmind-media/papers/Faster_Affine_Root_and_a_1024bit%20Computation.pdf)
2. 같은 저자들. *Fan Factories: Multiple Number Fields in Factorization Factories and Batch NFS.* Google DeepMind working paper, 2026-11-05. [PDF](https://storage.googleapis.com/deepmind-media/papers/Fan_Factories_Multiple_Number_Fields_in_Factorization_Factories_and_Batch_NFS.pdf)
3. J. Shea, M. Haller, J. Suhl, N. Heninger, E. Thomé. *Forging 1024-bit RSA signatures in nearly SNFS time.* IACR ePrint 2026/2131. [https://eprint.iacr.org/2026/2131](https://eprint.iacr.org/2026/2131)
4. A. Joux, D. Naccache, E. Thomé. *When e-th Roots Become Easier Than Factoring.* ASIACRYPT 2007, LNCS 4833. (논문 1 의 [JNT07])
5. NIST. *SP 800-131A Rev. 2: Transitioning the Use of Cryptographic Algorithms and Key Lengths.* 2019. [https://csrc.nist.gov/pubs/sp/800/131/a/r2/final](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final)
6. CADO-NFS. [https://cado-nfs.gitlabpages.inria.fr/](https://cado-nfs.gitlabpages.inria.fr/)
