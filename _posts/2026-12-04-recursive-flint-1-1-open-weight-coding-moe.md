---
layout: post
title: "Recursive Flint 1.1 정리 — 활성 2.5B 코딩 에이전트 MoE, 고친 건 '툴 호출 형식'이었다"
date: 2026-12-04 21:06:17 +0900
categories: [AI, LLM]
tags: [flint, recursive, moe, open-weight, coding-agent, tool-calling, quantization, sglang]
---

Recursive 가 2026-12-02 코딩 에이전트 전용 오픈 웨이트 모델 **Flint 1.1** 을 Apache 2.0 으로 공개했다 ([모델 카드](https://huggingface.co/RecursiveSI/flint-v1.1)). 10월에 나온 Flint(1.0)와 **사전학습 베이스는 같고, 사후학습(post-training)만 새로 한** 모델이다.

이번 릴리스에서 가장 읽을 만한 숫자는 SWE-bench 점수가 아니다. **하네스별 "실행 불가 툴 호출" 비율**이다. 1.0 은 Claude Code 안에서 답변의 78% 가 하네스가 실행할 수 없는 형식이었다. 1.1 은 그 비율이 0.1% 다.

> **근거 범위:** 아래 수치는 전부 Recursive 가 자체 측정해 모델 카드와 [공식 벤치마크 문서](https://docs.recursive.com/models/benchmarks)에 텍스트로 공개한 값이다. 2026-12-04 기준 중립 제3자의 재현 결과는 찾지 못했다. 직접 돌려 보지도 않았다.

## 1. 구조 — 39.8B 중 토큰당 약 2.5B

모델 카드의 사양표와 저장소 `config.json` 을 대조하면 다음과 같다.

| 항목 | 값 | config.json 키 |
| --- | --- | --- |
| 전체 / 활성 파라미터 | 39.8B / 약 2.5B (출력 헤드 포함, 본체만은 약 2.2B) | — |
| 층 | 49 = 앞 2개 dense + 47개 MoE | `num_hidden_layers: 49`, `mlp_only_layers: [0, 1]` |
| 전문가 | 층마다 라우팅 전문가 256개 중 6개 선택 + 항상 켜진 공유 전문가 1개 | `num_experts: 256`, `num_experts_per_tok: 6` |
| 어텐션 | 슬라이딩 윈도 35층 + 전체 어텐션 14층 | `layer_types`, `sliding_window: 513` |
| 헤드 | 쿼리 32 / KV 4 (GQA), 헤드 차원 128 | `num_key_value_heads: 4` |
| 위치 인코딩 | 슬라이딩 층만 RoPE, 전체 어텐션 층은 위치 인코딩 없음 | `no_rope_layer_indices` |
| 문맥 | 262,144 토큰 (입력 + 출력 합산) | `max_position_embeddings` |
| 지식 컷오프 | 2026년 6월 (모델 카드 명시) | — |

구조에서 눈에 띄는 점은 두 가지다.

- **대부분의 층은 최근 512 토큰만 본다.** 49층 중 35층이 슬라이딩 윈도 513(현재 토큰 + 직전 512)이다. 긴 문맥은 4층마다 끼워 넣은 전체 어텐션 층 14개가 처리한다. KV 캐시의 대부분이 윈도 크기로 고정되므로, 26만 토큰 문맥을 받으면서도 메모리를 아끼는 설계다.
- **전체 어텐션 층에는 RoPE 가 없다(NoPE).** 위치 정보는 슬라이딩 층의 RoPE 가 담당한다. 여기에 헤드별 QK RMSNorm 과 학습되는 attention sink 를 붙였다.

모델 카드는 *"262,144 토큰은 용량 한도이지, 모든 길이에서 정확도가 균일하다는 보장이 아니다"*라고 직접 경고한다.

## 2. 핵심 개선 — 하네스를 가리지 않는 툴 호출

코딩 에이전트는 툴 호출을 줄줄이 이어 일한다. "이 파일 열어", "저 명령 실행해" 같은 식이다. 그런데 하네스마다 툴 이름과 인자 형식이 다르다. 모델이 형식을 틀리면 그 단계는 실행조차 되지 않는다.

Recursive 는 하네스 구성 6개에서 과제 200개씩, 과제당 1회만 시도해 측정했다. 공식 문서의 표를 그대로 옮긴다.

| 하네스 구성 | 해결률 1.0 → 1.1 | 실행 불가 툴 호출 1.0 → 1.1 |
| --- | --- | --- |
| Pi | 92.0% → 91.0% | 0.2% → 0.1% |
| Mini-SWE-Agent (기본 인자) | 86.0% → 92.5% | 0.1% → 0.0% |
| Mini-SWE-Agent (**인자 이름 바꿈**) | 73.0% → 92.0% | **75.7% → 0.1%** |
| Claude Code | 67.0% → 93.5% | **78.0% → 0.1%** |
| Cline | 88.0% → 91.0% | 32.2% → 0.1% |
| Codex | 83.5% → 92.0% | 21.2% → 0.4% |

읽을 때 주의할 점이 세 가지 있다.

1. **"툴 호출 오류"는 과제 실패율이 아니다.** 문서 정의는 *"하네스가 실행할 수 없었던 모델 답변의 비율"*이다. 1.0 이 Claude Code 에서 78% 오류를 내고도 67% 를 해결한 이유가 이것이다. 형식이 틀린 답변이 많아도 재시도 끝에 과제를 푼 경우가 있었다.
2. **"인자 이름 바꿈" 행이 진짜 일반화 테스트다.** 같은 하네스에서 툴 파라미터 이름만 바꿨더니 1.0 은 답변 4개 중 3개가 실행 불가였다. 특정 형식을 *외워서* 쓰고 있었다는 뜻이다. 1.1 은 처음 보는 인자 이름에서도 0.1% 다.
3. **Pi 는 오히려 1점 내려갔다.** 1.0 이 원래 잘하던 하네스다. 전 구간에서 오른 것은 아니다.

여섯 구성의 평균 해결률은 81.6% → 92.0% 다. 다만 평균만 보면 변화가 작아 보인다. 78% 의 형식 오류는 "점수가 낮은" 상태가 아니라 **그 하네스에서는 쓸 수 없는** 상태였기 때문이다.

공식 문서는 이 결과가 *"모든 공개 런타임·하네스 연동이 제대로 구성됐다는 증명은 아니다"*라고도 적었다. 실제로 Claude Code 연결은 문서에서 **"실험적(experimental)"** 설정으로 분류돼 있다.

## 3. 공개 벤치마크 — 1.0 대비

| 벤치마크 | 지표 | Flint 1.0 | Flint 1.1 |
| --- | --- | --- | --- |
| Terminal-Bench 2.1 | pass@1, 5회 평균 | 54.9% | 64.5% |
| SWE-bench Pro v2 | pass@1, 5회 평균 | 89.7% | 91.5% |
| SWE-bench Verified | pass@1, 5회 평균 | 74.2% | 76.6% |
| MCP-Atlas (필터) | pass@0.75 | 44.2% | 66.8% |
| WideSearch | Item F1 | 58.0 | 66.6 |
| IFEval | pass@1, 5회 평균 | 95.1% | 96.2% |

크게 오른 것은 **MCP-Atlas(+22.6점)** 와 **Terminal-Bench(+9.6점)** 다. 둘 다 툴을 다루는 능력을 재는 벤치마크로, 2절의 개선과 방향이 같다. SWE-bench Verified 는 2.4점 오르는 데 그쳤다.

비교할 때 확인해야 할 측정 조건은 다음과 같다.

- **샘플링:** temperature 1.0, top-p 0.95, top-k 20.
- **하네스:** Terminal-Bench 는 Terminus 2 로 돌렸고, 웹 검색으로 얻은 풀이는 실패로 셌다. SWE-bench 두 종은 mini-swe-agent 로 돌렸다.
- **MCP-Atlas:** 고장 난 과제를 빼고 500개 중 **407개만** 썼다. 문서도 *"같은 필터 세트에서만 비교하라"*고 쓴다.
- **WideSearch:** 해결률이 아니라 Item F1 이다.

하네스·필터·지표가 다르면 다른 모델의 리더보드 점수와 그대로 나란히 놓을 수 없다.

## 4. 4비트 양자화에 강해졌다

| 모델 | BF16 해결률 | 4비트 해결률 | 하락 | 툴 호출 오류 (BF16 → 4비트) |
| --- | --- | --- | --- | --- |
| Flint 1.0 | 81.6% | 78.2% | 3.4점 | 34.6% → 32.7% |
| Flint 1.1 | 92.0% | 90.8% | **1.2점** | 0.1% → 0.0% |

단서가 하나 있다. 이 4비트는 **NVFP4 를 BF16 위에서 시뮬레이션**한 값이다. 실제 양자화 체크포인트를 실제 런타임에서 돌린 결과가 아니다. 문서도 *"정확도 비교일 뿐 속도·메모리 벤치마크가 아니며, Apple Silicon INT4 런타임은 측정하지 않았다"*고 명시한다.

## 5. 실제로 돌리려면

**데이터센터 GPU (BF16 원본)**

- 가중치는 약 80 GB 다.
- 공식 SGLang 키트 기준으로 **레플리카당 141 GB 이상인 GPU 한 장**이 필요하다. B300·B200·H200 이 해당한다. 키트 README 는 *"80 GB GPU 는 지원하지 않는다"*고 못 박았다.
- B300 에서 첫 기동에 약 4분 걸린다.
- Transformers 용 모델링 코드는 아직 포함되지 않았다.
- 서버는 인증 없이 `0.0.0.0` 에 열린다. 포트를 localhost 로만 열거나 `--api-key` 를 붙이라고 키트 문서가 경고한다.

**로컬 (양자화)**

Hugging Face 의 RecursiveSI 조직에 1.1 용 `flint-v1.1-nvfp4`·`flint-v1.1-int4` 저장소가 따로 있다. 2026-12-04 조회 기준으로 **GGUF 저장소는 1.0 용(`flint-int4-gguf`, `flint-nvfp4-gguf`)만** 보인다.

공식 문서는 로컬 실행 경로로 자체 런타임 `rec`(v0.1.3), Ollama, Unsloth, LM Studio, llama.cpp 를 안내한다. 지원되는 Mac 이나 DGX Spark 에서는 `rec` 에 Pi 하네스를 붙이는 조합을 권장한다.

**호스팅 (무료)**

- [Vercel AI Gateway](https://vercel.com/changelog/flint-v1-1-now-available-on-ai-gateway-for-free): `recursive/flint-v1.1` 를 무료로 제공하며 기존 v1 을 대체했다. Chat Completions·Responses·Anthropic Messages API 를 지원한다.
- OpenRouter: 공개 API 에 `recursive/flint-v1.1:free` 가 입력·출력 모두 $0, 문맥 262,144 로 올라와 있다(2026-12-04 조회).

모델 카드는 *"호스팅 API 약관과 데이터 처리 방침은 가중치 라이선스와 별개"*라고 적었다. 무료 제공 기간과 입력 데이터 처리 방식은 확인하지 못했다. 사내 코드를 넣기 전에 각 게이트웨이 약관을 따로 봐야 한다.

**권장 설정**

- temperature 1.0, top-p 0.95, top-k 20.
- 어려운 문제에는 추론을 포함해 **출력 32,768 토큰 이상**을 잡는다. 추론이 길어 출력 예산을 다 써 버릴 수 있다고 모델 카드가 경고한다.
- 반환된 `reasoning_content` 는 대화 이력에 그대로 유지해야 한다.

## 6. 정리

Flint 1.1 이 보여 준 것은 "작은 모델이 더 똑똑해졌다"보다 구체적이다. **에이전트 모델의 병목은 추론 능력보다 하네스 적응력에 있었다.** 같은 베이스 모델이 사후학습만으로 Claude Code 해결률을 67% 에서 93.5% 로 끌어올렸다. 그중 상당 부분은 툴 호출 형식을 맞추게 된 덕으로 보인다.

그래서 자기 환경에 붙일 때 확인할 것도 명확하다.

1. **자기 하네스, 자기 툴 스키마로 직접 재 볼 것.** 공식 수치는 200과제 × 1회이고, 학습한 쪽이 직접 채점했다.
2. **실제로 쓸 정밀도·런타임으로 볼 것.** 4비트 수치는 시뮬레이션이다.
3. **긴 문맥 품질은 따로 검증할 것.** 층 대부분이 512 토큰 윈도이고, 26만 토큰은 용량일 뿐이다.

그리고 1.1 에서 처음 보는 인자 이름 대응이 75.7% → 0.1% 로 바뀌었다는 사실은 반대 방향의 교훈도 준다. 오픈 웨이트 모델을 커스텀 툴 스키마에 붙일 때는 **벤치마크 점수보다 "형식 오류율"을 먼저 측정해야 한다.**

---

## References

**1차·공식**

- Recursive, *Flint 1.1 model card* (Apache 2.0) — <https://huggingface.co/RecursiveSI/flint-v1.1> (`config.json`·`sglang/README.md` 포함, 2026-12-04 조회)
- Recursive, *Flint 1.1 benchmarks* — <https://docs.recursive.com/models/benchmarks>
- Recursive, *Flint documentation* — <https://docs.recursive.com/getting-started>
- Hugging Face API, RecursiveSI 조직 모델 목록 — <https://huggingface.co/RecursiveSI>
- Vercel, *Flint v1.1 now available on AI Gateway for free* (2026-12-02) — <https://vercel.com/changelog/flint-v1-1-now-available-on-ai-gateway-for-free>
- OpenRouter, *Flint 1.1 (free)* — <https://openrouter.ai/recursive/flint-v1.1:free>

**중립 제3자 벤치마크:** 2026-12-04 기준 찾지 못함. 본문의 성능 수치는 모두 Recursive 자체 측정값이다.
