---
layout: post
title: "36GB 맥 스튜디오에 Qwen4-35B-A3B 올리기 — oMLX 세팅 후기 정리와 공식 문서 대조"
date: 2026-12-08 00:04:13 +0900
categories: [ai, local-llm]
tags: [qwen4, mlx, omlx, apple-silicon, moe, mtp, local-llm]
---

Qwen4-35B-A3B 가 2026년 12월 4일 공개됐다. 다음 날 김덕구 님이 [36GB 맥 스튜디오에 이 모델을 올린 후기](https://duckblog.dev/blog/ai/qwen4-35b-a3b-mac-studio-omlx-setup)를 올렸다. 이 글은 그 후기를 요약하면서, 모델 구조와 런타임 동작에 관한 주장을 **공식 모델 카드와 oMLX 저장소** 와 하나씩 대조한 것이다.

먼저 출처 등급을 구분한다.

- **공식 1차 출처로 확인한 것**: 모델 구조, 파라미터 수, `reasoning_effort` 단계, oMLX 0.8.5 의 Qwen4 지원과 SSD 오프로드 옵션.
- **원글 저자의 개인 측정치**: tok/s, 메모리 점유, 한자 누출 0건 등. 한 사람이 한 대의 기계에서 잰 값이고 제3자 재현은 없다. 이 글에서는 "저자 측정"이라고 표시한다.

## 한 줄 요약

> "35B" 라는 이름과 달리 실제 파라미터는 약 56.8B 다. 20B 넘는 n-gram 임베딩 표를 **SSD 에 두고 필요한 행만 읽게** 해야 36GB 맥에 들어간다. 그다음 함정은 셋이다. Homebrew 빌드에서 빠진 Metal 커널, Qwen4 에 없는 `reasoning_effort="medium"`, 한국어 답변에 섞이는 한자.

## 1. 모델 — 이름보다 큰 35B

[공식 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B)에 적힌 구성은 다음과 같다.

| 항목 | 값 |
| --- | --- |
| 파라미터 | 35B(활성 3B) + n-gram 임베딩 20B + MTP 2B |
| 레이어 | 40 = 10 × (Gated DeltaNet 3 + Qwen Sparse Attention 1) |
| 전문가 | 256개 중 라우팅 8 + 공유 1 |
| 어휘 | 248,320 (패딩 포함) |
| 컨텍스트 | 1,048,576 토큰(네이티브) |
| 입력 | 텍스트·이미지(비전 인코더 내장) |

Hugging Face API 가 보고하는 safetensors 파라미터 수는 56,823,261,808 개다([API](https://huggingface.co/api/models/Qwen/Qwen4-35B-A3B)). 원글이 말한 "총 56.8B" 와 일치한다.

활성 파라미터는 출처마다 다르게 적혀 있다. 모델 카드는 "3B activated" 라고 쓰고, [Hugging Face 공식 블로그](https://huggingface.co/blog/qwen4)는 "~3.8B active" 라고 쓴다. 이 차이를 어떻게 세었는지는 두 문서 모두 설명하지 않는다.

**PLE(Per-Layer N-gram Embedding) 표** 가 큰 몫을 차지한다. HF 블로그에 따르면 두 번째 디코더 레이어에 약 20.5B 파라미터짜리 표가 있고, 토큰마다 이 표의 16행만 읽는다(직전 2-gram 8행, 3-gram 8행). 모든 행을 쓰는 게 아니므로 표를 메모리에 다 올릴 필요가 없다. 이것이 SSD 오프로드가 가능한 이유다.

40개 레이어 중 10개만 일반 어텐션(QSA)이고 30개는 고정 크기 상태를 쓰는 Gated DeltaNet 이다. 그래서 KV 캐시가 작다. 원글은 토큰당 22.73KB 로 쟀다(저자 측정).

## 2. 36GB 에 들어가게 하기 — SSD n-gram 오프로드

원글의 메모리 비교(저자 측정):

| 조합 | 기본 점유 | SSD 오프로드 | 판정 |
| --- | --- | --- | --- |
| `Qwen4-35B-A3B-4bit` + `mlx-lm` | 32.2 GB | 미지원 | OOM·스왑 위험 |
| `Qwen4-35B-A3B-oQ4e-mtp` + oMLX 0.8.5 | 35.2 GB | 21.9 GiB | 안정 구동 |
| `Qwen4-35B-A3B-oQ3e-mtp` + oMLX 0.8.5 | 30.9 GB | 18.1 GB | 여유 우선 대안 |

공식 쪽 확인:

- [oMLX 0.8.5 릴리스 노트](https://github.com/jundot/omlx/releases/tag/v0.8.5)(2026-12-04)에 Qwen4 MoE 지원이 들어 있다. 토크나이저가 모델 저장소 안의 코드로 배포되므로 **Trust Remote Code 를 켜야 한다** 고 적혀 있다. 원글 설정의 `"trust_remote_code": true` 가 이것이다.
- HF 블로그는 oMLX 가 QSA 와 gated residual 용 커스텀 Metal 커널, 이미지 입력, MTP, PLE SSD 오프로드를 지원한다고 쓴다.
- [oQ4e 모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)에 따르면 가중치는 기본 35.2 GB(32.8 GiB)이고, SSD N-gram Offload 를 켜면 22.4 GB(20.9 GiB)다. 빠지는 n-gram 표만 12.8 GB 다. 원글의 21.3–21.9 GiB 와 같은 규모다. 카드는 KV 캐시와 런타임 버퍼가 이 숫자에 더해진다고 적고 있다.

원글이 쓴 설정은 다음과 같다.

```json
{
  "Qwen4-35B-A3B-oQ4e-mtp": {
    "qwen4_ple_ssd_offload": true,
    "mtp_enabled": true,
    "mtp_adaptive_max_depth": 5,
    "a8_prefill_enabled": true,
    "trust_remote_code": true,
    "max_context_window": 32768
  }
}
```

설치 중 한 번 막힌 곳도 있었다. 커스텀 토크나이저가 `xgrammar` 패키지를 요구해서 oMLX 가상환경에 따로 설치해야 했다고 한다.

SSD 오프로드는 공짜가 아니다. oMLX [PR #6065](https://github.com/jundot/omlx/pull/6065)(2026-12-06 머지)의 측정에 따르면, 오프로드 상태에서 PLE 레이어의 디코드 한 스텝 호스트 시간이 4.8ms 로 상주 상태(0.37ms)보다 길었다. 이 PR 이 인덱스 해싱을 CPU 로 옮겨 디코드 속도를 2.5–5% 되찾았다. 0.8.5 릴리스 이후 main 에 들어간 변경이다.

## 3. 함정 ① — Homebrew 빌드엔 Metal 커널이 없었다

첫 측정에서 16K 컨텍스트 디코드가 94.5 tok/s 에 머물렀다(저자 측정). 원인을 찾아 보니 커스텀 Metal 커널 5종(`attention`, `lowbit`, `oqh`, `quant_matmul`, `sparse_index`)이 전부 `available: false` 였다.

- 원글 저자의 진단: 맥에 Xcode 없이 CommandLineTools 만 있어 `metal` 컴파일러 없이 빌드됐다.
- 해결: 공식 DMG 안에 들어 있는 프리컴파일 `.so` 와 `.metallib` 를 Homebrew 설치본의 `custom_kernels/` 에 복사.

이 우회는 저자 개인의 방법이다. 공식 문서가 권하는 절차가 아니고, 업그레이드하면 덮어써질 수 있다. 처음부터 공식 DMG 로 설치하는 편이 단순하다. 어떤 경우든 `native_kernel_status()` 로 커널이 실제로 올라왔는지 확인하는 것이 핵심이다.

## 4. 커널을 넣은 뒤의 속도 (저자 측정)

비교 대상은 저자가 쓰던 `Qwen3.8-27B-4bit` + DFlash2 투기적 디코딩이다.

| 항목 | 이전 | Qwen4 + 커널 5종 |
| --- | --- | --- |
| 짧은 코딩 | 85.9–97.0 tok/s | 141.1–148.7 tok/s |
| 8K–16K 긴 문맥 디코드 | 41.2–49.9 tok/s | 118.6–129.0 tok/s |
| 16K 캐시 없는 프리필 | 약 770 tok/s | 3,962–4,997 tok/s |
| 캐시 적중 시 TTFT | – | 0.22초 |
| 스왑 증가 | +782 MB | 0.0 MB |
| 이미지 입력 | 엔진 수동 전환(8초) | 내장 |

MTP(다중 토큰 예측) 설정별 비교(16K):

| 설정 | tok/s |
| --- | --- |
| MTP 끔 | 92.3 |
| `mtp_fixed_depth=4` | 105.0 |
| `mtp_adaptive_max_depth=5` | **129.0** (수락률 85.4%) |

깊이를 고정하면 매 스텝 검증 비용이 커진다. 적응형 깊이가 가장 빨랐다.

코드 품질은 작은 자동 채점 3문제(LRU 캐시, 구간 병합, TypeScript 툴콜 패치)로 비교했고 두 모델 모두 3/3 통과했다. 문제 수가 3개라 품질 차이를 말하기엔 표본이 너무 작다. 속도 비교로만 읽는 게 맞다.

참고로 PR #6065 의 측정(M5 Pro 64GB, MTP, 16K)은 약 94–98 tok/s 였다. 원글의 129 tok/s 와 기계·설정이 달라 직접 비교할 수는 없다.

## 5. 함정 ② — Qwen4 에는 `medium` 이 없다

[모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B)의 Thinking Control 절에 지원 값이 명시돼 있다.

| 값 | 용도 |
| --- | --- |
| `xhigh` | 품질이 가장 중요한 복잡한 작업 |
| `high` | 일반 작업 (**기본값**) |
| `low` | 생각을 최소화한 빠른 응답 |
| `off` | 생각 끔 (`enable_thinking=False` 와 같음) |

`medium` 은 없다. 원글이 찾아낸 문제는 이렇다. oMLX 는 템플릿이 `medium` 을 거부하면 조용히 `high` 로 올려 버린다(원글이 인용한 `omlx/reasoning_effort.py` 의 별칭 폴백). 저자의 프록시와 에이전트 프로필 5개가 기본값으로 `medium` 을 보내고 있었으니, 평소 대화가 전부 `high` 로 길게 생각하고 있었던 셈이다. 기본값을 `low` 로 맞추고 명시적인 `high`·`xhigh` 만 통과시키도록 고쳤다.

다만 모델 카드에는 반대 방향의 주의도 있다. 다중 턴 에이전트 작업에서는 낮은 effort 가 분석 부족과 재시도를 낳아 **전체 시간이 오히려 늘 수 있다** 고 적혀 있다. `low` 를 기본으로 둘지는 작업 종류에 따라 정해야 한다.

## 6. 함정 ③ — 한국어 답변에 섞이는 한자

긴 한국어 설계 문서를 쓰게 하면 간체자 한자가 섞여 나왔다고 한다. 시스템 프롬프트로는 완전히 막히지 않았다.

저자가 고려한 두 방법:

1. **가중치를 보정한 파생 모델(KO-Gate)**: oQ4e-mtp 용 MLX 버전이 없었고, 한국어 문맥에서 영어 단어까지 감점해 코딩 용도엔 맞지 않았다.
2. **추론 시점 로짓 패널티**: 한자·가나 토큰을 금지(−∞)하지 않고 로짓에서 5만 뺀다.

2번을 골랐다. 로짓에서 $\Delta$ 를 빼면 소프트맥스 확률은 대략 $e^{\Delta}$ 배가 된다(그 토큰들의 확률 합이 작을 때의 근사).

$$
p'_i \approx p_i \cdot e^{-5} \approx \frac{p_i}{148}
$$

원글의 "약 1/150" 이 이 값이다. 완전히 막지 않았으므로 번역처럼 한자·가나가 필요한 요청에서는 여전히 정상 출력된다.

구현 요점:

- 248,320개 어휘 중 한자·가나 토큰 58,888개에 −5.0 을 채운 벡터를 로드 시 한 번 만든다.
- **생각 구간이 끝난 뒤(최종 답변)에만** 더한다. 생각 구간은 모델이 편한 언어로 두어 추론 품질을 지킨다.
- oMLX 0.8.5 는 OpenAI API 의 `logit_bias` 를 지원하지 않아서 내부 `logits_processors` 로 넣었다.

여기서도 함정이 있었다. MTP 는 초안 토큰을 검증하다 롤백하는데, 프로세서에 상태 스냅샷·복원을 빼먹었더니 속도가 67 tok/s 로 반토막 났다. oMLX 내부 프로세서 프로토콜에 맞춰 스냅샷 복원과 오프셋 처리를 넣은 뒤 131.0 tok/s 로 돌아왔다. 한국어 스트레스 테스트 2회(총 6,499자)에서 한자·가나 누출은 0건이었다(저자 측정).

`brew upgrade` 로 패치가 사라질 수 있어 다시 덮어쓰는 멱등 스크립트를 따로 두었다고 한다.

## 7. 정리 — 36GB 맥에서 따라 할 때 확인할 것

1. 메모리 예산부터 계산한다. 이름의 "35B" 가 아니라 실제 가중치 크기를 본다. 36GB 면 PLE SSD 오프로드가 사실상 필수다.
2. 런타임 버전을 확인한다. Qwen4 는 oMLX 0.8.5 부터, Trust Remote Code 필요.
3. 커스텀 Metal 커널이 실제로 올라왔는지 `native_kernel_status()` 로 확인한다.
4. `reasoning_effort` 는 `xhigh/high/low/off` 중에서 고른다. 클라이언트가 `medium` 을 보내지 않는지 확인한다.
5. 한국어 출력 품질은 프롬프트보다 로짓 처리로 잡는 편이 확실하다. 단 MTP 롤백과 호환되게 만들어야 한다.

이 글의 교훈은 이전 글 [모델 성능보다 문제 접근과 검증 전략]({% post_url 2026-12-07-problem-framing-and-verification-over-model-performance %})과 같다. 원글 저자는 "느리다"는 느낌에서 멈추지 않고, 커널 상태를 찍어 보고, 토크나이저 코드를 열어 지원 값을 확인하고, 폴백 코드를 읽어 숨은 승격을 찾았다. 속도 차이의 대부분은 모델이 아니라 **확인 절차** 에서 나왔다.

## 근거의 한계

- 속도·메모리·누출 건수는 모두 원글 저자 한 명이 한 대(M5 Max 36GB)에서 잰 값이다. 반복 횟수, 분산, 측정 스크립트는 공개되지 않았다. 제3자 재현은 확인되지 않았다.
- Metal 커널이 빠진 원인(CommandLineTools 만 있는 환경)은 저자의 진단이다. oMLX 공식 문서나 이슈에서 따로 확인하지는 못했다.
- oMLX 의 `medium → high` 폴백은 원글이 인용한 소스 내용이다. 이 글을 쓰면서 해당 파일을 직접 열어 보지는 않았다.
- 모델 카드("3B activated")와 HF 블로그("~3.8B active")의 활성 파라미터 수가 다르다.
- 모델과 oMLX 모두 공개된 지 며칠 되지 않았다. 버전이 바뀌면 수치와 옵션 이름이 달라질 수 있다.

## References

1. 김덕구. "36GB 맥 스튜디오 Qwen4-35B-A3B 세팅과 한자 제어 삽질기." duckblog.dev, 2026-12-05. [링크](https://duckblog.dev/blog/ai/qwen4-35b-a3b-mac-studio-omlx-setup) — 요약 대상 원글
2. Qwen Team. *Qwen4-35B-A3B* 모델 카드. Hugging Face. [https://huggingface.co/Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
3. A. Yakefu, P. Cuenca, A. Villanova del Moral, J. Kim, A. Vlasjuk. "Welcome Qwen 4: Cutting-edge intelligence on-device." Hugging Face Blog, 2026-12-04. [https://huggingface.co/blog/qwen4](https://huggingface.co/blog/qwen4)
4. jundot/omlx. *oMLX 0.8.5* 릴리스 노트, 2026-12-04. [https://github.com/jundot/omlx/releases/tag/v0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5)
5. jundot/omlx PR #6065. "perf(qwen4): hash SSD-backed PLE rows on the host…", 2026-12-06 머지. [https://github.com/jundot/omlx/pull/6065](https://github.com/jundot/omlx/pull/6065)
6. mlx-community. *Qwen4-35B-A3B-oQ4e-mtp* 모델 카드. [https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)
7. Hugging Face Hub API, Qwen/Qwen4-35B-A3B 메타데이터. [https://huggingface.co/api/models/Qwen/Qwen4-35B-A3B](https://huggingface.co/api/models/Qwen/Qwen4-35B-A3B)
