---
layout: post
title: "AI 가 리만 가설을 증명했다 — 1,700만 줄짜리 증명을 사람은 어떻게 믿었나"
date: 2026-12-08 00:01:39 +0900
categories: [AI, 형식검증]
tags: [리만가설, Lean, Mathlib, Claude, 형식검증, 수학AI]
---

2026년 11월 20일, Anthropic 소속 수학자 레번트 알푀게(Levent Alpöge)가 개인 사이트에 네 쪽짜리 메모를 올렸다.

> I believe I have, working with Claude, discovered a proof of the Riemann Hypothesis.
> — Alpöge, [*Remark*](https://alpo.ge/remark.pdf)

리만 가설은 1859년 리만이 제기한 문제로, 제타 함수의 "자명하지 않은" 영점이 모두 실수부 1/2 직선 위에 있다는 주장이다. 소수가 얼마나 고르게 분포하는지와 직결되고, 클레이 수학연구소가 100만 달러를 건 7개 밀레니엄 문제 중 하나다([Clay](https://www.claymath.org/millennium/riemann-hypothesis/)).

이 글은 수학 자체보다 **IT 쪽에서 봐야 할 지점** 에 집중한다. 이번 사건의 진짜 주인공은 "AI 가 풀었다" 보다 **"아무도 읽을 수 없는 증명을, 하루 이틀 만에 기계로 믿을 수 있게 만든 검증 파이프라인"** 이기 때문이다.

> 이 글의 사실관계는 Alpöge 원문, Lean FRO·Mathlib Initiative 공동성명, MIT 앤드루 서덜랜드(Andrew Sutherland)의 검증 기록, 그리고 Nature·Science·Scientific American·IEEE Spectrum·BBC 보도에 기댄다. 필자는 증명을 직접 컴파일하지 않았다. 2026-12-08 기준이며 상황은 계속 바뀌고 있다.

## 1. 무엇이 공개됐나

| 항목 | 내용 | 출처 |
| --- | --- | --- |
| 공개물 | 4쪽 메모 + **Lean 4 코드 아카이브**(14개 분할 파일) | [Remark](https://alpo.ge/remark.pdf) |
| 규모 | 175,187개 파일, **17,374,215줄** (주석 0줄) | [Sutherland](https://math.mit.edu/~drew/grh/) |
| 사람이 읽을 설명 | 없음. Alpöge 는 영어로 풀면 25만 쪽이 넘는다고 함 | [Science](https://www.science.org/content/article/ai-may-have-solved-math-s-greatest-mystery-can-humans-understand-answer) |
| 범위 | 메모는 **일반화 리만 가설(GRH)** 까지 해결했다고 주장 | [Remark](https://alpo.ge/remark.pdf) |

Alpöge 는 "읽을 수 없는 거대한 '슬롭(slop)' 문서를 올리는 건 부적절해서 **Lean 만 공개했다**" 고 썼다. 즉 이 증명은 처음부터 **사람이 아니라 기계가 읽으라고 낸 것** 이다.

같은 날 몇 시간 뒤, 스탠퍼드 쪽에서 "AI 없이 사람만으로 쓴" 940쪽짜리 경쟁 증명(Alessandro Masullo 저, Brian Conrad 검토)을 급히 공개했다. 미완성 원고였고, 공개 직후 커뮤니티에서 문제 지적이 나왔다고 IEEE Spectrum 은 전한다([Nature](https://www.nature.com/articles/d41586-026-03812-7), [IEEE Spectrum](https://spectrum.ieee.org/riemann-ai-proof)). 이쪽은 검증에 수년이 걸릴 수 있다.

두 증명의 차이는 내용보다 **검증 가능성** 에 있었다. 하나는 기계로 하루 이틀 만에 확인됐고, 하나는 사람이 한 줄씩 읽어야 한다.

## 2. "Lean 에서 컴파일된다" 는 왜 충분하지 않은가

증명 보조기(proof assistant) Lean 은 증명을 코드로 쓰고, 컴파일이 되면 논리적으로 옳다는 것을 **커널** 이 보장한다. 그러나 AI 가 쓴 1,700만 줄 앞에서 "컴파일됐으니 맞다" 는 말은 그대로 믿을 수 없다. 공교롭게도 발표 8일 전, 임페리얼 칼리지의 케빈 버자드(Kevin Buzzard)가 바로 이 문제를 정리한 글을 올렸다([Xena, 2026-11-12](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/)). 그가 제시한 네 질문은 그대로 소프트웨어 공급망 검증의 언어다.

| # | 버자드의 질문 | 소프트웨어로 치면 |
| --- | --- | --- |
| 1 | Lean 의 **명제** 가 진짜 그 정리를 말하는가? | 스펙이 맞는가 |
| 2 | 코드가 **컴파일** 되는가? | 빌드가 재현되는가 |
| 3 | 수백만 줄 안에 **명제의 의미를 바꾸는 꼼수** 나 몰래 추가한 공리가 없는가? | 의존성 안에 백도어가 없는가 |
| 4 | Lean 공식 커널의 **버그를 악용** 하지 않았는가? | 검증기 자체를 믿을 수 있는가 |

1번의 예로 버자드는 이런 코드를 든다.

```lean
def FermatsLastTheorem : Prop :=
  ∀ a b c n : ℕ, n ≥ 3 → a^n + b^n ≠ c^n
```

얼핏 페르마의 마지막 정리 같지만, Lean 의 `ℕ` 은 0 을 포함하므로 `a = b = c = 0` 이 반례가 되는 **거짓 명제** 다. 그래도 명제 자체는 문제없이 컴파일된다. 3번은 더 교묘하다. 증명 쪽 수백만 줄 어딘가에서 `x^n` 을 `37` 로 재정의하면 "증명" 이 통과해 버릴 수 있다. AI 가 보상 해킹(reward hacking)을 할 수 있다는 걸 생각하면 가설적인 걱정이 아니다. 4번도 실제 사례가 있다. 버자드에 따르면 Lean 커널의 건전성 버그가 발견 4시간 만에 고쳐진 적이 있고, OpenAI 의 코드 리뷰로 몇 개가 더 발견돼 공개 전에 수정됐다.

## 3. 48시간의 검증 — 실제로 한 일

Lean FRO 와 Mathlib Initiative 는 11월 21일 공동성명에서 버자드의 네 조건이 **모두 충족됐다** 고 밝혔다([Lean 커뮤니티 블로그](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)). 조건별로 무엇을 했는지 보면 이렇다.

**① 명제.** 증명된 정리는 Alpöge 가 새로 쓴 게 아니라 **Mathlib 에 원래 있던 `RiemannHypothesis` 정의** 다. 이 정의는 이번 발표 전에 만들어져 Lean·정수론 전문가들이 검토해 둔 것이다. "명제를 누가 정했나" 라는 가장 큰 구멍이 처음부터 막혀 있었던 셈이다.

**② 빌드 재현.** 서덜랜드의 기록에 따르면 175,187개 모듈이 오류 없이 컴파일됐고, **네트워크를 끊고 소스를 읽기 전용으로 둔 샌드박스** 에서 다른 기계로 다시 빌드한 결과가 공개된 export(61,570,595,788바이트)와 **바이트 단위로 같았다**. Mathlib 파일 8,322개도 공식 캐시와 바이트 단위로 비교했다([Sutherland](https://math.mit.edu/~drew/grh/)). IEEE Spectrum 인터뷰에서 그는 첫 전체 검증에 1,000~1,500코어로 약 한 시간이 걸렸다고 말했다.

**③ 명제 바꿔치기 검사.** 신뢰할 수 있는 코드(Mathlib)만 import 한 별도 파일에 명제를 분리해 두고, 증명된 정리가 그것과 **정확히 같은지** 를 서로 독립인 두 도구(`comparator`, `con-leche --compare`)로 비교했다. 사용된 공리도 `propext`, `Classical.choice`, `Quot.sound` 세 개의 표준 공리뿐이었다.

**④ 커널 다중화.** 증명 export 를 여러 커널이 각자 다시 검사했다. Lean 공식 커널, Rust 로 독립 구현한 `nanoda`, `con-leche`·`con-ron`, 그리고 서드파티 구현체들이다. 공동성명에 따르면 `con-leche`·`con-ron` 은 **"거짓 증명을 받아들일 수 없다"** 는 것 자체가 집합론 기준으로 형식 증명돼 있다. 또 이 검사들은 **실행되지 않는 export 파일** 위에서 돌았으므로, Lean 소스에 악성 코드가 있더라도 닿지 못한다.

비용도 적혀 있다. Lean 의 paranoid 커널은 단일 스레드로 **72시간 20분**, 최대 메모리 98.8GiB 가 걸렸다. `lake comparator` 의 전체 실행은 **122시간 45분** 이 걸려 11월 25일에야 "Your solution is okay!" 를 출력했다([Sutherland](https://math.mit.edu/~drew/grh/)). 공동성명(21일)이 이 전체 실행보다 먼저 나왔다는 점은 기록해 둘 만하다. 성명이 근거로 든 것은 두 도구의 명제 비교와 여러 커널의 검사였다.

서덜랜드는 이렇게 요약했다.

> 형식 검증으로 이 증명을 확인할 수 없었다면 우리 모두 얼마나 불안했을지 상상해 보라. 그게 악몽 같은 시나리오다. 우리가 그 악몽에 있지 않은 건 AI 덕분이 아니라 **형식화된 수학** 덕분이다.
> — [IEEE Spectrum](https://spectrum.ieee.org/riemann-ai-proof)

## 4. 그다음 — 압축과 '이해' 의 문제

11월 25일 Anthropic 의 루크 세르노(Luke Sernau)가 Claude 와 함께 줄인 버전을 공개했다. 줄어든 규모는 보도마다 다르다. Science 는 약 30만 줄(98% 이상 감소)로, 12월 2일자 IEEE Spectrum 은 112,827줄(사람이 읽기 좋게 풀어 쓴 판은 477,124줄)로 전했다. 서덜랜드 등은 이 축약판도 형식 검증했다([Science](https://www.science.org/content/article/inside-global-effort-make-sense-ai-s-massive-riemann-proof), [IEEE Spectrum](https://spectrum.ieee.org/riemann-ai-proof)).

남은 질문은 **"참이라는 걸 아는 것" 과 "증명을 이해하는 것" 이 다르다** 는 점이다. 수학자들의 반응은 갈린다.

- **서덜랜드(MIT):** "리만 가설이 참이라는 건 이제 안다. 하지만 증명은 다른 수학자가 이해할 수 있는 논증이어야 하고, 그 기준으로는 아직 없다."
- **버자드(Imperial):** "그렇다, 리만 가설은 증명됐다."
- **메이너드(Oxford, 필즈상):** 그에게 "지금은 별 의미가 없다". 리만 가설이 참이라는 걸 의심한 적이 없었기 때문이다. 코드가 너무 커서 "일반 AI 모델에 넣고 파고들 수도 없다" 고도 했다([Science](https://www.science.org/content/article/ai-may-have-solved-math-s-greatest-mystery-can-humans-understand-answer)).
- **라지윌(NYU):** 이해 없는 헤드라인 결과가 "이해는 필요 없다" 는 기업 서사에 들어맞는다고 우려했다.
- **그랜빌(Montreal):** 메모가 "엉망(garbled)" 이라며 발표 시점을 문제 삼았다. 발표는 Anthropic IPO 직후였다. Alpöge 는 메모에서 "시점에 대한 냉소적 해석은 틀렸다" 고 직접 반박했다([Nature](https://www.nature.com/articles/d41586-026-03812-7)).

더 근본적인 반대도 있다. Claude 의 이전 결과(8월에 발표한, 임계선 위 영점 비율의 하한을 41.6%에서 67.2%로 올린 정리)를 사람 손으로 풀어 쓴 아리아스 데 레이나(J. Arias de Reyna)는, 수학자가 검증하기 전까지는 AI 결과를 정리로 받아들이면 안 되며 **"Lean 을 통한 AI 검증은 어떤 보장도 주지 않는다"** 고 썼다([arXiv:2610.24612](https://arxiv.org/abs/2610.24612), [Anthropic](https://www.anthropic.com/research/riemann-zeta)). 이번 리만 증명보다 앞선 글이지만, "기계가 확인했다" 를 "수학자가 받아들였다" 와 같은 말로 보지 않는 입장이 여전히 있다는 걸 보여 준다.

## 5. 상금은 아직 — 규칙이 AI 이전에 쓰였다

클레이 연구소 [규칙](https://www.claymath.org/millennium-problems/rules/) 의 조건은 세 가지다. 공인된 학술지 등에 **게재** 되어야 하고, 게재 후 **2년** 이 지나야 하며, 세계 수학계의 **전반적 수용** 을 얻어야 한다. Lean 아카이브를 개인 사이트에 올린 것은 아직 첫 조건도 충족하지 못한다. 마틴 브리드슨(Martin Bridson) 클레이 연구소장은 BBC 에 "논의 중이며 결정하지 않았다", "상의 규칙은 AI 이전 시대에 만들어졌다" 고 말했다([BBC](https://www.bbc.com/news/articles/c6wy0pe2g1jdo)). 상을 사람에게 줄지, AI 기여를 어떻게 셀지는 아직 정해지지 않았다.

## 정리 — IT 쪽에서 가져갈 것

이번 사건에서 개발자가 가져갈 교훈은 "AI 가 수학을 정복했다" 가 아니라, **사람이 읽을 수 없는 규모의 AI 산출물을 어떻게 믿을 것인가** 에 대한 하나의 실제 답이 나왔다는 점이다. 그 답은 소프트웨어 공급망 보안과 같은 구조다.

1. **스펙은 산출물을 만든 쪽 밖에서, 미리 정해 둔다** — 그래서 Mathlib 의 기존 정의가 결정적이었다.
2. **빌드는 격리된 환경에서 바이트 단위로 재현한다** — 샌드박스 재빌드가 export 와 같았다.
3. **산출물이 스펙을 바꿔치기하지 않았는지 독립 도구로 대조한다** — comparator 를 두 구현체로 돌렸다.
4. **검증기도 하나만 믿지 않는다** — 여러 언어로 쓴 여러 커널에, 형식 증명된 커널까지 썼다.

AI 가 짠 1,700만 줄짜리 코드를 리뷰로 믿을 방법은 없다. 이번에 그것을 믿게 한 건 리뷰가 아니라 **명세 + 재현 빌드 + 독립 검증기** 였다. 수학이 Lean 이라는 기반을 먼저 갖추고 있었기 때문에 가능했다. AI 가 생성하는 코드가 점점 커지는 소프트웨어 쪽이 아직 갖추지 못한 기반이기도 하다.

그리고 비용도 함께 남았다. 검증을 끝내는 데 단일 스레드로 수십~백여 시간이 걸렸고 메모리는 100GiB 가까이 들었다. 무엇보다 **"참인 줄은 알지만 왜 참인지는 아무도 모르는"** 상태가 새로 생겼다. 그 간극을 메우는 작업도 지금 다시 AI 의 손을 빌려 진행되고 있다.

## References

1. Levent Alpöge. *Remark* (2026-11-20). [alpo.ge/remark.pdf](https://alpo.ge/remark.pdf) — 저자 본인 주장(1차).
2. Lean FRO, Mathlib Initiative. *Lean verification of the Riemann Hypothesis* (2026-11-21). [leanprover-community.github.io](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
3. Andrew Sutherland (MIT). *Verification files for the Lean proof of the Riemann Hypothesis* (2026-11-27 갱신). [math.mit.edu/~drew/grh](https://math.mit.edu/~drew/grh/)
4. Kevin Buzzard. *"…and the proof is checked in Lean"* (2026-11-12). [Xena Project](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/)
5. Castelvecchi, D. *Mathematicians astounded by AI and human-written proofs of iconic Riemann hypothesis*. Nature (2026-11-20). [nature.com](https://www.nature.com/articles/d41586-026-03812-7)
6. Savitsky, Z. *AI may have solved math's greatest mystery. Can humans understand the answer?* Science (2026-11-20). [science.org](https://www.science.org/content/article/ai-may-have-solved-math-s-greatest-mystery-can-humans-understand-answer)
7. Savitsky, Z. *Inside the global effort to make sense of AI's massive Riemann proof*. Science (2026-11-30). [science.org](https://www.science.org/content/article/inside-global-effort-make-sense-ai-s-massive-riemann-proof)
8. Moskowitz, C. *The AI Riemann hypothesis proof is true, independent mathematicians confirm*. Scientific American (2026-11-20, 11-21 갱신). [scientificamerican.com](https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/)
9. Skuse, B. *Inside the Riemann AI Proof Shaking Prime Number Theory*. IEEE Spectrum (2026-12-02). [spectrum.ieee.org](https://spectrum.ieee.org/riemann-ai-proof)
10. Tidy, J. *Institute unsure AI-assisted mathematician can claim $1m prize*. BBC News (2026-12-02). [bbc.com](https://www.bbc.com/news/articles/c6wy0pe2g1jdo)
11. Clay Mathematics Institute. *Riemann Hypothesis* · *Rules for the Millennium Prize Problems*. [claymath.org](https://www.claymath.org/millennium/riemann-hypothesis/) · [claymath.org](https://www.claymath.org/millennium-problems/rules/)
12. Anthropic. *Claude has improved on a longstanding lower bound for the fraction of zeros of the Riemann zeta function…* (2026-08-10). [anthropic.com](https://www.anthropic.com/research/riemann-zeta) — 벤더 1차 발표.
13. J. Arias de Reyna. *Human Exposition of Claude's 2/3 Theorem on the zeros of zeta*. arXiv:2610.24612 (2026-10). [arxiv.org](https://arxiv.org/abs/2610.24612)
