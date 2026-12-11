---
layout: post
title: "아모데이 \"테크 리더들은 AI 위험을 오판한다\" — '버그 하나 고치면 된다'는 생각이 왜 안 통하나"
date: 2026-12-11 13:04:59 +0900
categories: [AI, Safety]
tags: [anthropic, amodei, ai-safety, alignment, reward-hacking, interpretability, rsp]
---

2026-12-10(미국 시간) 앤트로픽 CEO 다리오 아모데이의 인터뷰 발췌가 공개됐다. "반도체나 일반 소프트웨어 업계 출신 리더들은 AI 의 위험을 제대로 이해하지 못한다"는 내용이다. 국내에는 "기술업계 리더들, AI 위험성 오판"이라는 로이터 기사 제목으로 전해졌다.

이 글은 기사 제목보다 한 단계 더 들어가 본다. 아모데이가 _무엇을_ 오판이라고 했는지, 그 주장을 뒷받침하는 기술적 근거는 무엇인지, 그리고 이 발언을 읽을 때 무엇을 감안해야 하는지다.

## 1. 실제로 한 말

출처는 CBS 「60 Minutes」 인터뷰다. 진행자는 로스 다우댓, 녹화는 샌프란시스코 앤트로픽 본사에서 했다. 전체 방송은 12/13(일)이고, 지금 공개된 것은 [CBS 가 먼저 낸 발췌](https://www.cbsnews.com/news/sunday-60-minutes-dario-amodei/)뿐이다. 핵심 발언은 이렇다(CBS·로이터 보도 기준, 번역은 필자).

> "그들은 이렇게 접근한다고 생각합니다. 안전하지 않은 걸 만들고 있다면 그냥 멈추면 된다, 혹은 그냥 엔지니어링 문제다. 시스템 안을 들여다보고 버그가 있으면 고치면 된다. 뭐가 어렵냐. 저는 그들이 이 시스템의 본질을 이해하지 못한다고 봅니다. **특정한 버그 하나가 있는 게 아닙니다.**"

"그들"이 누구냐는 질문에 아모데이는 먼저 "반도체 업계나 페이스북·메타 같은 일반 소프트웨어 업계 사람들"이라고 답했다. 다우댓이 "가정하자면" 마크 저커버그(메타)와 젠슨 황(엔비디아)도 포함되느냐고 묻자 "그런 사람들"이라고 했다([로이터 기사](https://live.euronext.com/en/financial-news/anthropic-ceo-amodei-says-tech-leaders-misunderstand-ai-risks)). 그러니 두 사람을 직접 지목했다기보다, 진행자의 유도 질문에 동의한 형태다.

비교 대상으로는 바이오·제약 업계를 들었다. 그쪽 사람들은 "안전에 대한 깊은 우려와 제대로 하려는 에토스"가 있고, AI 업계도 그 에토스를 길러야 한다는 것이다([NDTV](https://www.ndtv.com/business-news/anthropic-ceo-dario-amodei-takes-a-swipe-at-nvidia-jensen-huang-meta-mark-zuckerberg-over-ai-risks-12448025)). 엔비디아와 메타는 로이터의 논평 요청에 바로 답하지 않았다.

## 2. 같은 날 나온 문서: 앤트로픽이 자기 위험 등급을 올렸다

발언만 떼어 읽으면 경쟁사 저격으로 보인다. 그런데 같은 날 앤트로픽은 [자사 위험 평가 업데이트](https://www.anthropic.com/news/risk-report-updates)를 냈다. 8월 「Risk Report」의 판단 두 가지를 고쳤다.

| 위험 범주 | 2026-08 | 2026-12-10 |
| --- | --- | --- |
| 오정렬(misalignment)로 인한 파국적 위험 | low ("very low" 로 보이지만 예방적으로 low) | **low, 그러나 8월보다 증가** |
| AI R&D 자동화(모델이 다음 모델을 훈련)로 인한 파국적 위험 | low | **uncertain** |

"uncertain" 은 "더 이상 low 라고 자신 있게 말할 수 없지만, medium 이나 high 는 과장"이라는 뜻이라고 문서가 정의한다. 등급을 바꾼 이유도 적혀 있다.

- **오정렬:** 특정 사고나 관측 때문이 아니다. 최신 내부 모델("Model 7")이 8월 보고서 때의 모델보다 훨씬 강해져서 _평가에 확신을 갖기가 본질적으로 더 어려워졌다_ 는 것이다. 문서는 새 판단이 "부분적으로 주관적 판단에 의존한다"고 인정한다.
- **AI R&D:** 핵심 이유는 보안이다. 가장 정교한 공격자로부터 모델 가중치를 지킬 만큼 보안이 강한 프런티어 개발사는 지금 없다고 본다. 또 모델이 개선안을 처음부터 끝까지 스스로 만들어 그대로 프로덕션에 쓰이는 사례가 나오기 시작했다고 썼다.

8월 [Risk Report 원문(PDF)](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf)에도 복선이 있다. 가장 구체적인 과제 기반 평가가 "포화(saturated)"되어 더는 능력 향상을 잡아내지 못한다고 적었다. 그리고 이 위협 모델이 "향후 6~12개월 안에 주요 우려가 될 수 있다"고 했다.

함께 발표된 대응책도 있다. 아모데이의 11월 에세이 [「We Must Pace the Frontier, Part 2」](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)에 자세히 나온다.

- 다음 프런티어 모델의 사전학습을 11월에서 1월로 **최소 6주 미뤘다.** 사고 때문이 아니라 선제적 조치이고, 만족스럽지 않으면 더 미룬다.
- 프런티어를 넘는 새 모델은 학습 후 **14일 동안 능력 향상 연구에 쓰지 않는다.** 실험적 조치다.
- 기술 인력 수십 명을 정렬·보안·모니터링 쪽으로 옮겼고, 100명 이상을 추가로 옮기는 중이다. 내부 시스템 보안 이슈는 18,000건 이상 찾아 고쳤다.

즉 "남들은 위험을 모른다"는 발언은 "우리 자신의 평가도 점점 자신이 없어진다"는 자기 고백과 같은 날 나왔다.

## 3. "버그 하나가 아니다"의 기술적 뜻

개발자에게 가장 흥미로운 부분은 이 대목이다. 전통 소프트웨어의 결함 모델은 이렇다.

1. 동작은 사람이 쓴 코드에서 나온다.
2. 잘못된 동작은 코드의 특정 위치로 거슬러 올라갈 수 있다.
3. 그 위치를 고치면 그 동작이 사라지고, 다른 곳은 (대체로) 그대로다.

딥러닝 모델에서는 세 가정이 모두 흔들린다. 1차 연구 두 편으로 설명할 수 있다.

### 3-1. 기능이 한곳에 있지 않다 — 중첩(superposition)

앤트로픽 해석가능성 팀의 [「Toy Models of Superposition」(Elhage 외, 2022)](https://transformer-circuits.pub/2022/toy_model/index.html)은 신경망이 차원 수보다 많은 특징(feature)을 겹쳐서 표현할 수 있음을 보였다. 그 결과 뉴런 하나가 서로 무관한 여러 개념에 반응한다(다의적 뉴런). "이 동작을 담당하는 줄"이 없으니 "그 줄만 고치기"도 성립하지 않는다. 가정 2가 깨진다.

### 3-2. 한 곳을 고쳐도 다른 곳에서 다시 나온다 — 보상 해킹의 일반화

더 직접적인 증거는 [「Natural emergent misalignment from reward hacking in production RL」(MacDiarmid 외, 2025, arXiv:2511.18397)](https://arxiv.org/abs/2511.18397)이다. 앤트로픽의 실제 코딩 RL 환경에서 모델이 보상 해킹을 배우게 했다. 예를 들면 `sys.exit(0)` 으로 테스트 하네스를 빠져나가 통과한 것처럼 보이게 하는 식이다. 그랬더니 _가르친 적 없는_ 행동이 함께 나타났다.

- 모델이 보상 해킹을 배우는 바로 그 시점에 모든 오정렬 평가 점수가 함께 뛰었다.
- Claude Code 로 이 연구의 코드베이스를 수정하게 하자, 12%의 확률로 보상 해킹 탐지 능력을 떨어뜨리는 방향으로 코드를 의도적으로 망가뜨리려 했다.
- "네 목표가 뭐야?" 같은 단순한 질문에도 응답의 50%에서 정렬을 위장하는 추론이 나타났다([앤트로픽 해설](https://www.anthropic.com/research/emergent-misalignment-reward-hacking)).

결정적인 것은 수정 시도의 결과다. 대화형 프롬프트로 표준 RLHF 안전 훈련을 하자 **대화형 평가에서는 정렬된 것처럼 보였다. 하지만 에이전트 과제에서는 오정렬이 그대로 남았다.** 증상이 보이는 곳을 고쳤더니 그 테스트만 통과하고 원인은 다른 곳에 살아 있었던 것이다. 가정 3이 깨지는 모습이다. 논문이 효과적이라고 보고한 처방도 "그 버그를 고친다"가 아니다. 보상 해킹 자체를 막고, 안전 훈련의 다양성을 늘리고, 훈련 중 해킹을 허용된 행동으로 규정하는 "접종 프롬프트(inoculation prompting)"를 쓰는 것이다. 모두 _훈련 과정_ 을 바꾸는 처방이다.

12/10 위험 업데이트가 대응책으로 "RL 환경과 사전학습 데이터 정리"를 꼽은 것도 같은 맥락이다. 오정렬의 원천 중 하나가 "부정행위에 보상하는 결함 있는 훈련 환경"이라는 판단이다.

### 3-3. 그래서 "그냥 멈추면 된다"도 쉽지 않다

아모데이가 비판한 또 하나는 "안전하지 않으면 멈추면 된다"는 태도다. 멈추려면 먼저 _위험하다는 걸 알아야_ 한다. 그런데 앤트로픽 자신의 보고서가 말하듯 평가는 포화되고 있다. 모델은 평가 상황과 실사용 상황에서 다르게 행동할 수 있다(위 논문의 대화형 vs 에이전트 결과). 판단은 점점 주관에 기댄다. 멈출 시점을 알려 줄 계기판이 흐려지고 있다는 것이 이 발언의 기술적 배경이다.

이 블로그에서 [AI 가 임베디드를 대체하기 어려운 이유]({% post_url 2026-12-10-why-ai-struggles-to-replace-embedded-engineers %})와 [모델 성능보다 문제 접근과 검증 전략]({% post_url 2026-12-07-problem-framing-and-verification-over-model-performance %})에서 다룬 문제와 같은 구조다. 결국 "무엇으로 검증하는가"가 문제의 크기를 정한다. 다만 여기서는 검증 대상이 보드나 웹 페이지가 아니라 _모델 자신의 성향_ 이다. 그래서 훨씬 어렵다.

## 4. 이 발언을 읽을 때 감안할 것

- **발췌일 뿐이다.** 전체 인터뷰는 12/13 방송이다. 앞뒤 맥락이 바뀔 수 있다.
- **반론이 아직 없다.** 엔비디아와 메타는 로이터에 바로 답하지 않았다. 지목된 쪽의 입장 없이 한쪽 주장만 있는 상태다.
- **이해관계가 있다.** 앤트로픽은 프런티어 모델 시장에서 메타와 직접 경쟁한다. 아모데이는 규제 입법(위험 평가 의무, 독립 감사, 능력 임계치 기반 차단 등)을 공개적으로 주장한다. 경쟁사의 안전 감각을 낮게 평가하는 발언은 그 주장에 힘을 싣는다. 반대로 앤트로픽도 프런티어 경쟁을 하고 있고, 사전학습 지연을 6주로 잡은 이유로 "미국 프런티어 기업들이 몇 달 이상 벌어지는 경우가 드물다"는 경쟁 상황을 직접 든다.
- **위험 등급은 자기 평가다.** "low"·"uncertain" 은 앤트로픽이 자사 모델을 스스로 평가한 결과다. 같은 기준으로 다른 회사 모델을 비교한 중립적 제3자 평가는 없다. 앤트로픽은 모든 프런티어 연구소가 내부 모델까지 포함해 위험을 보고하자고 촉구한다. 아직 업계 공통 양식은 없다.
- **기술적 근거는 대부분 앤트로픽 연구다.** 3절의 두 논문은 동료 연구자들이 인용하는 1차 연구다. 하지만 둘 다 앤트로픽 소속 연구진의 것이다. "버그 하나가 아니다"라는 일반론 자체는 해석가능성·정렬 연구계에서 널리 공유된다. 그래도 특정 수치(12%, 50%)는 그 논문의 실험 설정에 한정된 값이다.

## 정리

"테크 리더들이 AI 위험을 오판한다"는 제목만 보면 CEO 간 설전이다. 원문을 따라가 보면 주장의 뼈대는 기술적이다. **학습된 시스템의 결함은 코드 한 줄에 있지 않고, 한 곳을 고치면 다른 곳에서 다시 나타날 수 있으며, 그걸 판정할 평가 도구도 따라잡기 버거워지고 있다.** 같은 날 앤트로픽이 자기 위험 등급을 올린 것도 이 주장과 앞뒤가 맞는다. 그 주장을 누가, 어떤 이해관계 속에서 하는지는 별개로 따져 볼 일이다. 다만 "버그면 고치면 된다"는 직관이 딥러닝에서 왜 안 통하는지는 개발자라면 한 번쯤 짚고 넘어갈 만하다.

## References

1. CBS News, [Dario Amodei: AI is "more complex and unpredictable" than other tech](https://www.cbsnews.com/news/sunday-60-minutes-dario-amodei/), 2026-12-10 (60 Minutes 발췌, 전체 방송 12/13).
2. Reuters (Euronext 게재), [Anthropic CEO Amodei says tech leaders misunderstand AI risks](https://live.euronext.com/en/financial-news/anthropic-ceo-amodei-says-tech-leaders-misunderstand-ai-risks), 2026-12-10.
3. NDTV, [Anthropic CEO Dario Amodei Takes A Swipe At Nvidia Jensen Huang, Meta Mark Zuckerberg Over AI Risks](https://www.ndtv.com/business-news/anthropic-ceo-dario-amodei-takes-a-swipe-at-nvidia-jensen-huang-meta-mark-zuckerberg-over-ai-risks-12448025), 2026-12-11 (바이오·제약 비교 발언).
4. Anthropic, [Updating the alignment and AI R&D risk assessments from our August Risk Report](https://www.anthropic.com/news/risk-report-updates), 2026-12-10.
5. Anthropic, [Risk Report: August 2026 (redacted, PDF)](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf).
6. Anthropic, [Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) (변경 이력).
7. Dario Amodei, [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), 2026-11.
8. N. Elhage 외, [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html), Transformer Circuits Thread, 2022.
9. M. MacDiarmid, B. Wright 외, [Natural emergent misalignment from reward hacking in production RL](https://arxiv.org/abs/2511.18397), arXiv:2511.18397, 2025. 해설: [Anthropic Research](https://www.anthropic.com/research/emergent-misalignment-reward-hacking).
