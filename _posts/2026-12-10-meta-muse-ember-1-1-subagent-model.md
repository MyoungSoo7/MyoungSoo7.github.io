---
layout: post
title: "Meta Muse Ember 1.1 — '서브에이전트 전용' 소형 모델, 숫자를 어디까지 믿을까"
date: 2026-12-10 00:48:00 +0900
categories: [AI, LLM]
tags: [Meta, MuseEmber, 서브에이전트, LLM가격, 벤치마크, 에이전트]
---

Meta 가 2026년 12월 8일 자사에서 가장 작고 비용 효율이 높은 모델 **Muse Ember 1.1** 을 공개했다([Meta Research](https://research.meta.ai/blog/muse-ember-1-1)). Meta 의 한 줄 요약은 "에이전트·코딩·멀티모달 성능이 좋아졌고, **작업당 비용은 1.0 의 약 절반**" 이다.

이 글은 발표 내용을 정리하면서, 각 숫자가 **누가 어떤 조건에서 잰 것인지** 를 함께 적는다. 결론부터 말하면 성능 수치는 대부분 **Meta 발표값(벤더 주장)** 이다. 일부는 제3자 평가기관인 Artificial Analysis(AA)의 실행 결과를 인용한 것이고, AA 의 공개 페이지에서 확인되는 수치도 있다. 다만 Meta 와 무관한 쪽이 처음부터 끝까지 다시 돌린 독립 헤드투헤드는 찾지 못했다.

## 1. 어떤 모델인가 — "계획은 큰 모델, 반복은 Ember"

Meta 문서는 Ember 의 자리를 분명히 정해 둔다.

> Pair it with Muse Spark or Muse Wonder: the larger model plans, and Muse Ember handles the volume.
> — [Meta Model API 문서](https://dev.meta.ai/docs/muse-ember)

권장 용도는 네 가지다. 메인 에이전트가 넘겨주는 **서브에이전트 작업**, 워크플로 안의 **도구 호출**, 요청을 분류해 넘기는 **라우팅**, 수천 개 파일·이미지·레코드에 같은 작업을 돌리는 **대량 처리** 다. 반대로 "어려운 단발 코딩 문제, 지식 위주 질문, 비주얼 코딩" 은 상위 모델(Spark·Wonder)을 쓰라고 문서가 직접 적어 둔다.

| 항목 | 값 |
| --- | --- |
| 모델 ID | `muse-ember-1.1` (1.0 과 요청 형식 동일 — 모델 ID 만 바꾸면 됨) |
| 입력 / 출력 | 텍스트·이미지·영상·오디오·PDF / 텍스트 |
| 컨텍스트 / 최대 출력 | 1,048,576 / 524,288 토큰 |
| 추론 강도 | `minimal` ~ `max`, **기본값 `max`** |
| 엔드포인트 | Responses, Chat Completions, Messages |
| 가중치 | 비공개(proprietary) |

출처: [Meta Model API 문서](https://dev.meta.ai/docs/muse-ember)

추론 강도의 기본값이 `max` 라는 점은 기억해 둘 만하다. 아래 벤치마크도 전부 `max` 기준이다. 서브에이전트로 대량 호출하면서 강도를 낮추면 성능과 비용이 모두 이 표와 달라진다.

## 2. 가격 — 토큰 단가 30% 인하, 장문 할증 폐지

| 단가 (100만 토큰당) | Ember 1.0 | Ember 1.1 |
| --- | --- | --- |
| 입력 | $0.10 | **$0.07** |
| 출력 | $0.50 | **$0.35** |
| 캐시된 입력 | — | **$0.002** (Meta 발표 기준 50% 인하) |
| 장문(200K 초과) 할증 | 있음 | **없음** |

출처: [Meta 개발자 블로그](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1), [Meta Model API 문서](https://dev.meta.ai/docs/muse-ember). 1.0 단가와 장문 할증 배율(3배)은 [VentureBeat](https://venturebeat.com/technology/meta-launches-updated-small-proprietary-model-muse-ember-1-1-cutting-per-task-costs-in-half) 보도 기준.

**12월 15일 오후 11시 59분(PST)까지 무료** 다. Meta Model API, Muse Code 플랜, 그리고 Google Cloud(용량 한도 내)·OpenCode·OpenRouter·Oracle·Vercel 에서 쓸 수 있다. 약관과 레이트 리밋은 그대로 적용된다([Meta 개발자 블로그](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)).

"토큰 단가 30% 인하" 와 "작업당 비용 절반" 은 서로 다른 말이다. 작업당 비용은 단가 × 쓴 토큰 수이므로, 모델이 같은 일을 더 적은 토큰으로 끝내거나 같은 점수에 더 낮은 추론 강도로 도달하면 단가보다 더 많이 내려간다. Meta 차트(AA 지수 기준, 각 모델 최고 강도)에서 1.0 은 작업당 $0.136, 1.1 은 **$0.077** 로 약 43% 낮다. "약 절반" 은 이 차이를 말한다([Meta Research](https://research.meta.ai/blog/muse-ember-1-1)).

AA 공개 페이지도 같은 숫자를 보여 준다. AA Intelligence Index **41**, 지수 작업당 비용 **$0.0773** 이다([Artificial Analysis](https://artificialanalysis.ai/models/muse-ember-1-1)). 다만 AA 는 같은 페이지에서 "100만 토큰당 혼합 단가 $0.15 미만 모델들 중에서는 **다소 비싼 편**(입력 중앙값 $0.0575, 출력 중앙값 $0.20)" 이고, 작업당 출력 토큰도 9.59만 개로 비교군 중앙값(8.36만)보다 **다소 장황하다** 고 평가했다. "가장 효율적" 이라는 Meta 의 주장은 지능 대비 비용이라는 축에서 나온 것이고, 단가만 보면 더 싼 모델은 있다.

## 3. 장문 비용 곡선을 눕혔다

이번 발표에서 엔지니어 입장에서 가장 실용적인 변화는 이 부분이다. Meta 는 아키텍처를 바꿔(개발자 블로그는 **sparse attention** 을 언급) 컨텍스트가 길어질 때 토큰당 비용이 덜 오르게 했다고 설명한다.

> With 256K tokens of context, Muse Ember 1.1 costs about as much per generated token as Muse Ember 1.0 did with 48K.
> — [Meta Research](https://research.meta.ai/blog/muse-ember-1-1)

VentureBeat 가 Meta 차트를 읽은 바에 따르면, 32K 를 1배로 놓았을 때 **1M 토큰** 에서 1.0 의 상대 비용은 prefill 11.9배·decode 13.1배였고, 1.1 은 각각 **1.9배·3.5배** 다. 이 값은 Meta 가 GPU 당 서빙 처리량으로 추정한 내부 측정치다([VentureBeat](https://venturebeat.com/technology/meta-launches-updated-small-proprietary-model-muse-ember-1-1-cutting-per-task-costs-in-half), [Meta Research](https://research.meta.ai/blog/muse-ember-1-1)).

에이전트는 대화가 길어질수록 매 호출마다 이전 맥락 전체를 다시 넣는다. 그래서 이 곡선이 실제 청구서를 좌우한다. 캐시 입력 단가 $0.002 와 장문 할증 폐지가 같은 방향을 향한다. **같은 긴 맥락을 여러 번 재사용하는 서브에이전트 패턴** 에 맞춘 가격 설계다.

## 4. 벤치마크 — 숫자와 조건을 같이 읽기

Meta 가 공개한 표의 일부다(모두 `max` 추론 강도).

| 벤치마크 | Ember 1.1 | Ember 1.0 | Claude Haiku 5.5 | GPT-6 Luna | 결과 출처 |
| --- | --- | --- | --- | --- | --- |
| Terminal-Bench 4.1-AA | **54.0** | 41.9 | 33.3 | 12.6 | AA 실행 |
| AutomationBench-AA | **42.2** | 37.8 | 13.9 | 20.2 | AA 실행 |
| FrontierCode 2.0.1-AA | 29.7 | 27.0 | **34.9** | 25.2 | AA 실행 |
| OSWorld 2.1 (부분점수) | **75.7** | 69.5 | 68.9 | 50.5 | Meta 내부 실행 |
| OSWorld 2.1 (완전 성공률) | **39.1** | 33.8 | 27.8 | 17.0 | Meta 내부 실행 |
| AA Intelligence Index | **41** | 36 | 37 | 28 | AA |

출처: [Meta Research](https://research.meta.ai/blog/muse-ember-1-1), 조건은 [평가 방법론](https://research.meta.ai/static/muse-ember-1-1-evaluation-methodology)

방법론 문서를 읽으면 숫자마다 무게가 다르다는 게 보인다.

- **AA 가 돌린 항목과 Meta 가 돌린 항목이 섞여 있다.** Terminal-Bench 4.1 은 AA 가 모든 모델에 같은 하네스(mini-swe-agent)를 써서 돌린 결과다. 비교의 공정성이 상대적으로 높다. 반면 OSWorld 2.1 은 **공식 러너가 아니라 Meta 내부 프레임워크** 로 돌렸고, 모델 기반 채점은 Claude Sonnet 4.6 이 맡았다.
- **경쟁 모델 수치는 "best-effort" 다.** Meta 가 직접 돌린 경쟁 모델 결과는 "프롬프트·도구·런타임이 상대 모델에 최적화되지 않았을 수 있다" 고 방법론에 적혀 있다.
- **OSWorld 의 두 숫자.** 흔히 인용되는 75.7 은 작업당 **부분점수 평균** 이다. 작업을 끝까지 완수한 비율은 **39.1%** 다. 컴퓨터 조작을 사람 없이 맡길지 판단할 때는 뒤의 숫자가 더 가깝다. VentureBeat 도 이 점을 짚으며, 어려운 머지와 무인 GUI 조작은 검증 게이트 뒤에 두라고 권했다.
- **약한 데도 있다.** 실제 저장소 작업을 "메인테이너가 머지할 만한가" 로 채점하는 FrontierCode 에서는 Haiku 5.5(34.9)가 Ember 1.1(29.7)보다 높다. Meta 가 "어려운 코딩은 상위 모델로" 라고 적어 둔 것과 맞아떨어진다.
- **코딩 에이전트 지수는 하네스 비교이기도 하다.** AA Coding Agent Index 는 Ember 를 Muse Code 에서, Haiku 를 Claude Code 에서, Luna 를 Codex 에서 돌린다. 모델만이 아니라 **모델+에이전트 제품** 의 조합을 비교한 값이다.

## 5. Meta 가 내세운 레시피 — 서브에이전트 구조가 늘 이득은 아니다

개발자 블로그의 사례 중 흥미로운 것이 하나 있다. Pygments 렉서 16개를 Python 에서 Rust 로 옮기는 작업이다. 1.0 레시피는 **Muse Wonder 가 계획하고 Ember 1.0 워커 41개가 병렬로** 옮겼다. 1.1 레시피는 **Ember 1.1 에이전트 하나가 혼자** 렉싱 엔진·체커·벤치마크를 만들고 62개 검증 파일을 모두 통과했다. 비용은 $5.78 → **$0.24**(정가 기준 96% 절감), 입력 토큰은 59% 적었다([Meta 개발자 블로그](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)).

이것도 Meta 의 자체 사례다. 그래도 시사점은 있다. 서브에이전트용으로 내놓은 모델의 대표 사례가 **"큰 모델 + 작은 워커 41개" 보다 "작은 모델 하나" 가 싸게 끝났다** 는 이야기다. 오케스트레이션에도 비용이 든다. 작업이 쪼갤 만큼 크지 않으면 쪼개는 비용이 더 클 수 있다.

## 6. 안전성

Meta 는 출시 전 자사 *Meta Superintelligence Scaling Framework* 로 화학·생물, 사이버보안, 통제 상실 위험을 평가했고, 완화 조치 후 세 영역 모두 고위험 임계치 아래였다고 밝혔다. 상위 모델과 같은 핵심 안전 훈련과 시스템 가드레일을 적용한다고 한다([Meta Research](https://research.meta.ai/blog/muse-ember-1-1)). 이 역시 자체 평가이며, 외부 평가 결과는 발표에 포함되지 않았다.

## 정리

Ember 1.1 이 바꾸려는 것은 "가장 똑똑한 모델" 의 순위가 아니다. 에이전트 비용의 대부분을 차지하는 **수백 번의 반복 호출** 쪽 단가다. 그 목적에 맞춰 토큰 단가를 30% 내렸고, 캐시 입력은 거의 공짜에 가깝게 만들었고, 장문 할증을 없애고 장문 비용 곡선 자체를 눕혔다.

쓰기 전에 볼 것은 이렇다.

1. **성능 수치는 Meta 발표값** 이다. 일부는 AA 의 실행 결과를 인용했고, OSWorld 는 Meta 내부 프레임워크로 잰 값이다. 독립 헤드투헤드는 아직 없다.
2. **OSWorld 75.7 은 부분점수** 다. 완수율은 39.1% 다.
3. **어려운 코딩(FrontierCode)은 Haiku 5.5 보다 낮다.** Meta 도 그 용도는 상위 모델을 권한다.
4. **단가만 보면 최저가는 아니다.** AA 기준으로 같은 가격대에서 다소 비싸고 다소 장황하다. "효율" 은 지능 대비 비용 축의 이야기다.
5. **기본 추론 강도가 `max`** 다. 서브에이전트로 대량 호출할 때 강도 설정이 비용을 가른다.

12월 15일까지 무료이므로, 지금 쓰는 서브에이전트 워크로드에서 **모델 ID 만 바꿔** 직접 재 보는 것이 가장 정확한 평가다.

## References

1. Meta. *Muse Ember 1.1: Pushing the Intelligence-Efficiency Frontier* (2026-12-08). [research.meta.ai](https://research.meta.ai/blog/muse-ember-1-1) — 벤더 1차 발표. 성능·비용 수치는 벤더 주장.
2. Meta. *Muse Ember 1.1 — Evaluation Methodology*. [research.meta.ai](https://research.meta.ai/static/muse-ember-1-1-evaluation-methodology)
3. Meta. *Build for everyday coding and agent workflows with Muse Ember 1.1* (2026-12-07). [dev.meta.ai](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)
4. Meta. *Muse Ember — Meta Model API docs*. [dev.meta.ai](https://dev.meta.ai/docs/muse-ember)
5. Artificial Analysis. *Muse Ember 1.1 — Intelligence, Performance & Price Analysis*. [artificialanalysis.ai](https://artificialanalysis.ai/models/muse-ember-1-1) — 제3자 평가기관. 단, Meta 가 수치를 인용한 출처이기도 하다.
6. Franzen, C. *Meta launches updated small proprietary model Muse Ember 1.1, cutting per-task costs in half*. VentureBeat (2026-12-08). [venturebeat.com](https://venturebeat.com/technology/meta-launches-updated-small-proprietary-model-muse-ember-1-1-cutting-per-task-costs-in-half)
