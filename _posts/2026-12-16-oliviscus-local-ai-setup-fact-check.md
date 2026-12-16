---
layout: post
title: "「월 $200 대신 노트북에서 $0 로컬 AI」 X 바이럴 글 팩트체크 — 링크 6개는 다 실재하고, '16GB에 Qwen4 35B'와 'Gemma 4 E4B 4.5GB'는 틀렸다"
date: 2026-12-16 15:25:00 +0900
categories: [AI, LocalLLM]
tags: [local-llm, Qwen4, Gemma4, oMLX, Magnitude, HermesAgent, Qwen4Unbound, omlx, apple-silicon, 양자화, 팩트체크]
---

> **요약.** 2026-12-16 새벽 1시 5분(KST), X 계정 **Oliver(@oliviscusAI)** 가 「bye bye OpenAI & Claude 💀」로 시작하는 긴 글(note tweet)과 16초짜리 세로 영상을 올렸다. 요지는 **"월 $200 내지 말고 노트북에서 $0로 로컬 AI를 돌려라"** 이고, ①로컬 AI 앱(oMLX·Magnitude) → ②노트북 사양별 모델(Qwen4-35B-A3B·Gemma 4 E4B) → ③검열 없는 파생 모델(Qwen4 Unbound) → ④에이전트(Hermes Agent) 순서의 4단계 세팅법을 링크 6개와 함께 제시한다. 조회 2만 6천을 넘긴 이 글을 링크마다, 숫자마다 1차 출처로 대조한 결과는 이렇다.
>
> 1. **링크 6개는 전부 살아 있는 실재 프로젝트다.** oMLX(★25,819, Apache-2.0), Magnitude(★20,700, Apache-2.0), Qwen4-35B-A3B, Gemma 4 E4B-it, Qwen4 Unbound, Hermes Agent(★273,185, MIT) 모두 2026-12-16 15:35 KST 기준 실제 저장소·모델 카드가 열린다. `[사실]`
> 2. **스타 수는 셋 중 하나가 틀렸다.** oMLX "25.4K"는 현재 25.8K로 근접, Hermes "270K"는 현재 273K로 근접하지만, **Magnitude "17.1K stars"는 현재 20.7K이고 글에 첨부된 영상 속 GitHub 화면에도 20.2k로 찍혀 있다.** `[사실]`
> 3. **"16GB+ RAM → Qwen4 35B-A3B"는 틀렸다.** 공식 저장소는 BF16 113.6GB(실제 파라미터 56.8B)이고, 커뮤니티 4비트 양자화도 MLX 4bit 32.2GB, oQ4e-mtp 35.2GB(SSD n-gram 오프로드 시 21.9GiB)다. Magnitude 자사 모델 페이지도 이 모델을 **"from 29.4 GB"** 로 적고, 자사 벤치마크 표의 최소 메모리 기기는 Mac mini M2 Pro **32GB** 와 RTX 3060+**32GB RAM** 이다. 글쓴이 자신의 16초 영상도 **48GB Mac mini M5 Pro** 에서 45.6GB NVFP4 파일 4개를 내려받아 돌린 장면이다. `[사실]`/`[추론]`
> 4. **"8GB RAM → Gemma 4 E4B (4.5GB)"의 4.5는 GB가 아니라 파라미터 수다.** 모델 카드의 E4B는 **유효 4.5B 파라미터(임베딩 포함 8B)** 라는 뜻이다. 링크된 공식 저장소는 BF16 **16.0GB** 이고, 공식 QAT q4_0 GGUF가 5.15GB(+비전 mmproj 0.99GB), MLX 4bit가 6.86GB, LiteRT-LM이 3.49GB다. 4.5GB짜리 공식 파일은 없다. 8GB 기기라면 4비트 양자화로 아슬아슬하게 가능할 수도 있지만(미검증), Magnitude 자사 8GB 추천 모델은 Gemma 4 E4B가 아니라 Nemotron 3.5 Bolt E4B(6.9GB)다. `[사실]`/`[추론]`
> 5. **"$0"은 소프트웨어 요금 얘기로는 맞고, 총비용으로는 틀리다.** 6개 프로젝트 라이선스는 모두 무료다(Apache-2.0 또는 MIT). 그러나 이 글의 조합(35B급 4비트 모델 + 에이전트)을 실제로 돌리려면 32~48GB 메모리를 갖춘 기기가 필요하고 전기·하드웨어 값은 0이 아니다. 월 $200 상위 요금제(ChatGPT Pro 200, Claude Ultra)는 실제 존재하지만 $20 요금제도 있다. `[사실]`/`[추론]`
> 6. **"채팅은 기기 안에, 오프라인, rate limit 없음"은 조건부 사실이다.** 모델을 내려받은 뒤 로컬 엔드포인트로 돌리면 맞다. 영상은 Wi-Fi를 끄고 Hermes Agent가 로컬 Qwen4로 `auth/jwt.py`를 고치고 테스트 22개를 통과시키는 장면을 실제로 보여준다. 다만 Hermes는 클라우드 제공자도 지원하므로 프라이버시는 "로컬 엔드포인트로 설정했을 때" 성립하고, 네트워크가 필요한 도구는 오프라인에서 못 쓴다. `[사실]`/`[추론]`
> 7. **"5분 세팅"은 마케팅 수사다.** 16초 타임랩스 영상은 있는데, 45.6GB 다운로드·설치·모델 로딩 시간은 영상 어디에도 없다. `[추론]`/`[미확인]`
> 8. **Qwen4 Unbound는 실재하는 커뮤니티 파인튜닝이지만 "공식 Qwen"이 아니다.** nokeep labs의 `Qwen4-35B-A3B-Unbound` v1.4(2026-12-05 공개, 12-13 갱신, Apache-2.0)이며 링크된 저장소는 BF16 113.7GB다. 거절률 37.0% → 0.2% 같은 수치는 모델 제작사 자체 벤치마크다. `[사실]`/`[벤더 주장]`
>
> **판정: 링크와 방향은 진짜고, 사양표가 틀렸다.** 프로젝트 링크 6개는 모두 실재하고 글의 큰 조언("일상 작업은 로컬, 무거운 것은 클라우드")도 합리적이다. 그러나 이 글을 그대로 따라 사면 16GB 노트북에서는 Qwen4 35B가 안 올라가고, Gemma 4 E4B의 용량표도 4.5B를 4.5GB로 옮겨 적은 것이다. 그리고 이 로컬 스택을 실제로 시연한 기계는 글쓴이 자신의 **48GB Mac mini M5 Pro** 였다.

표기 규칙: **[사실]** = 1차·공식 원문에 그대로 적힌 내용 · **[벤더 주장]** = 발표 주체가 스스로 밝힌 벤치마크(독립 재현 없음) · **[추론]** = 이 글의 해석·계산 · **[미확인]** = 원문으로 확인하지 못한 것.

⚠️ 이 글은 2026-12-16 15:35 KST 기준이다. 대조에 쓴 1차 사료는 ① X 게시물 원문과 첨부 영상(16초, 1080×1350 MP4에서 프레임 직접 추출), ② `jundot/omlx`·`magnitudedev/magnitude`·`NousResearch/hermes-agent`의 README와 GitHub API(스타·릴리즈·라이선스), ③ Hugging Face Hub API와 모델 카드(Qwen4-35B-A3B, Gemma 4 E4B-it, Qwen4-35B-A3B-Unbound의 파일 크기·파라미터 수), ④ Magnitude의 모델·벤치마크 페이지, ⑤ 가격 추적 페이지, ⑥ 2026-12-08 자 이 블로그의 「36GB 맥 스튜디오에 Qwen4-35B-A3B 올리기」다. **필자가 이 스택을 직접 설치해 재현한 것은 아니다.** 속도·품질 수치는 인용한 값이다.

---

## 1. 원문 — 무엇을, 누가, 언제 올렸나

| 항목 | 값 |
| --- | --- |
| 작성자 | Oliver (@oliviscusAI), 팔로워 37,827명, 프로필 "Helping you understand AI. Software Engineer. DM for collabs." |
| 게시 시각 | 2026-12-15 16:05:55 UTC = **2026-12-16 01:05:55 KST** |
| 형식 | note tweet(장문 단일 글). 후속 스레드 없음(`replying_to` 없음) |
| 첨부 | 16초 세로 영상 1개(4:5, 2160×2700) |
| 반응(2026-12-16 15:3x KST 조회) | 조회 26,365 · 좋아요 205 · 재게시 28 · 인용 1 · 답글 11 · 북마크 303 · 커뮤니티 노트 없음 |
| 성격 | "follow me for more useful tools like this"로 끝나는 도구 소개 스레드. 프로필에도 협업 DM 안내가 있다 |

원문의 주장을 그대로 옮기면 이렇다(번역은 필자).

> 안녕히, OpenAI & Claude 💀
>
> 월 $200을 AI에 낼 이유가 뭐죠? 노트북에서 **$0**로 돌릴 수 있는데.
>
> 대화는 기기 안에 남고, 오프라인으로 일할 수 있고, 제공자 rate limit도 없어요.
>
> **5분 세팅**은 이렇습니다:
>
> **01 / 로컬 AI 앱 설치**
> · Mac → oMLX (25.4K stars) `github.com/jundot/omlx`
> · Windows → Magnitude (17.1K stars) `github.com/magnitudedev/magnitude`
>
> **02 / 노트북에 맞는 모델 고르기**
> · 16GB+ RAM → Qwen4 35B-A3B `huggingface.co/Qwen/Qwen4-35B-A3B`
> · 8GB RAM → Gemma 4 E4B (4.5GB) `huggingface.co/google/gemma-4-E4B-it`
>
> **03 / 검열 없는 모델 추가(선택)**
> · Qwen4 Unbound `huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound`
>
> **04 / AI 에이전트 연결**
> · Hermes Agent 1.0 (270K stars) `github.com/NousResearch/hermes-agent`
>
> 로컬 모델에 연결하면 오프라인으로 파일을 다루고 일을 자동화할 수 있어요.
>
> 가장 좋은 점? **Wi-Fi를 꺼도 계속 일할 수 있다**는 겁니다.
>
> 일상 작업은 로컬로 돌리고, 무거운 작업에는 클라우드 AI를 아껴 쓰세요.

링크 6개는 모두 단축 링크를 거치지 않은 원래 주소가 `t.co` 확장으로 확인됐고, 아래에서 하나씩 연다.

## 2. 주장별 대조표

| # | 글의 주장 | 1차 출처 확인 결과 | 판정 |
| --- | --- | --- | --- |
| 1 | 월 $200 vs 로컬 $0 | ChatGPT Pro 200·Claude Ultra(옛 Max 20x) 각 $200/월은 실제 티어(2026-12 가격 추적 기준). $20 티어도 있음. 소프트웨어는 전부 무료 라이선스지만 하드웨어·전기 비용은 별도 | 부분 사실 `[사실]`/`[추론]` |
| 2 | Mac → oMLX (25.4K★) | `jundot/omlx`, Apache-2.0. macOS 15+·Apple Silicon(M1~M5) 전용. **25,819★(25.8K)**. 최신 v0.8.6rc2(12-13) | 대체로 맞음 `[사실]` |
| 3 | Windows → Magnitude (17.1K★) | `magnitudedev/magnitude`, Apache-2.0. **macOS·Windows·Linux** 모두 지원(Apple Silicon/NVIDIA/AMD/Intel/CPU). **20,700★(20.7K)**. 첨부 영상 속 GitHub 화면도 20.2k★ | **별 수 틀림**, 플랫폼 표기 불완전 `[사실]` |
| 4 | 16GB+ RAM → Qwen4 35B-A3B | 공식 BF16 **113.6GB**(56.8B 파라미터). 4비트도 MLX 4bit 32.2GB, oQ4e-mtp 35.2GB(SSD 오프로드 21.9GiB). Magnitude 자사 페이지 "from 29.4 GB", 자사 벤치 최저 32GB. 영상은 48GB Mac mini | **틀림** `[사실]`/`[추론]` |
| 5 | 8GB RAM → Gemma 4 E4B (4.5GB) | 4.5는 **유효 4.5B 파라미터**(임베딩 포함 8B)라는 뜻. 공식 BF16 16.0GB, QAT q4_0 GGUF 5.15GB+mmproj 0.99GB, MLX 4bit 6.86GB. 4.5GB 파일 없음 | **용량 표기 오류**, 8GB는 조건부 `[사실]`/`[추론]` |
| 6 | Qwen4 Unbound(uncensored) | `nokeepai/Qwen4-35B-A3B-Unbound` v1.4, nokeep labs의 커뮤니티 파인튜닝. Apache-2.0, BF16 113.7GB. 공식 Qwen 모델 아님 | 실재, 공식 아님 `[사실]` |
| 7 | Hermes Agent 1.0 (270K★) | `NousResearch/hermes-agent`, MIT. **273,185★(273K)**. 최신 안정 v1.0.4(2026-12-14). "1.0"은 메이저 버전 라인 | 맞음 `[사실]` |
| 8 | 기기 내 대화·오프라인·rate limit 없음 | 로컬 엔진은 모델 다운로드 후 인터넷 없이 동작(Magnitude·oMLX 문서). 영상에서 Wi-Fi 끄고 Hermes 작업 시연. 단 Hermes는 클라우드 제공자도 지원하므로 설정에 달림 | 조건부 사실 `[사실]`/`[추론]` |
| 9 | 5분 세팅 | 설치 명령 자체는 짧지만 45.6GB 모델 다운로드·로딩 시간은 별도. 영상은 16초 타임랩스 | 마케팅 표현 `[추론]`/`[미확인]` |
| 10 | 일상은 로컬, 무거운 것은 클라우드 | 합리적 권고. 로컬 35B가 최상위 클라우드 모델과 동급이라는 근거는 글에 없음 | `[추론]` |

## 3. 앱과 에이전트 — 링크와 스타 수

### 3.1 oMLX — Mac 전용이라는 표기는 맞다

`jundot/omlx`는 **Apple Silicon 전용 LLM 추론 서버**다. README 첫 줄이 "LLM inference, optimized for your Mac"이고, 요구 사항은 **macOS 15.0(Sequoia) 이상, Python 3.11–3.13, Apple Silicon(M1~M5)** 이다. 연속 배칭(continuous batching)과 메뉴 막대 앱, RAM/SSD 2단 KV 캐시, PLE n-gram 표를 SSD에 두는 Qwen4 오프로드, "Trust Remote Code" 토크나이저, Qwen4의 `qwen4_moe` 추론 파서까지 들어 있다. `[사실]`

- 저장소: `jundot/omlx` · Apache-2.0 · Python · 2026-02-13 생성 · **25,819★ / 2,519 포크** (2026-12-16 15:35 KST)
- 최신 릴리즈: `v0.8.6rc2`(2026-12-13). Qwen4 MoE 지원은 `v0.8.5`(2026-12-04) 릴리즈 노트에 들어 있다. `[사실]`
- 오프라인: 관리 대시보드의 CDN 의존성을 저장소에 벤더링해 "완전 오프라인 동작"을 README가 명시한다. 단 **모델 파일은 처음에 내려받아야 한다.** `[사실]`
- Hermes Agent를 포함해 OpenClaw·OpenCode·Codex·Copilot·Pi·Mistral Vibe·DeepSeek Harness를 대시보드에서 원클릭 연결한다. `[사실]`

"25.4K stars"는 조회 시점 25.8K와 제법 가깝다. 별 수는 초 단위로 변하니 "글 쓴 무렵의 값"으로 보면 무리가 없다.

### 3.2 Magnitude — "Windows"가 아니라 크로스플랫폼이고, 별 수는 3.6K 틀렸다

Magnitude(`magnitudedev/magnitude`)는 GPU·RAM·SSD에 걸쳐 모델을 나눠 올리는 추론 엔진이다. README와 저장소 설명은 한결같이 **"Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU"**, 설치 파일도 **macOS(Apple Silicon·Intel), Windows(x64·ARM), Linux(x64·ARM64)** 와 CLI·Docker를 모두 제공한다. 그러니 "Windows → Magnitude"는 Magnitude를 Windows 전용처럼 읽히게 쓴 표기이고, **Mac에서도 Magnitude, Windows에서도 Magnitude** 가 맞다. `[사실]`

더 눈에 띄는 건 별 수다. 글은 **17.1K stars** 라고 썼는데,

- 2026-12-16 15:35 KST GitHub API 값은 **20,700★(20.7K)**,
- **같은 글에 붙은 16초 영상 속 GitHub 저장소 화면에도 "20.2k stars"** 가 찍혀 있다.

즉 글을 쓰는 시점에 이미 영상 속 숫자(20.2k)와 본문 숫자(17.1K)가 어긋나 있었다. `[사실]` 오래된 스타 수를 본문에만 옮겨 적은 것으로 보인다. `[추론]`

- 저장소: `magnitudedev/magnitude` · Apache-2.0 · Rust · 2026-06-12 생성 · **20,700★ / 1,717 포크**
- 최신 CLI 릴리즈: `@magnitudedev/cli@0.3.34`(2026-12-15 22:23 UTC). 영상 속 버전은 0.3.33. `[사실]`
- 에이전트 연결: Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi, Cline을 원클릭 연결, 나머지는 OpenAI 호환 API. `[사실]`
- 프라이버시: README가 "프롬프트·파일·모델은 기기에 남고, 모델을 한 번 내려받으면 토큰 비용·API 키·인터넷 연결이 필요 없다"고 적는다. `[사실]`(자사 문서)

### 3.3 Hermes Agent — "1.0"은 맞고, 270K도 근접하다

`NousResearch/hermes-agent`는 Nous Research의 자기개선형 AI 에이전트다. 라이선스는 **MIT**(README 배지는 MIT, 저장소 LICENSE 파일도 MIT; GitHub API 라이선스 분류는 `NOASSERTION`으로 나온다). 최신 안정 릴리즈는 **v1.0.4**(2026-12-14 공개, 릴리즈 노트상 날짜는 12-13)이며, "Hermes Agent 1.0"이라는 표기는 이 1.0.x 라인을 가리키는 것으로 맞다. `[사실]`

- 저장소: `NousResearch/hermes-agent` · MIT · Python · 2025-07-22 생성 · **273,185★ / 62,596 포크**
- 모델: Nous Portal, OpenRouter, OpenAI, **자체 엔드포인트** 등 아무거나 연결한다. `[사실]`
- 설치: Linux·macOS·WSL2, Windows 네이티브, Android Termux. 데스크톱 앱·CLI·Docker도 있다. `[사실]`

여기서 한 가지 짚을 점. Hermes는 **어떤 모델이든** 붙일 수 있는 에이전트라서, 로컬 모델에 붙이면 프라이버시·오프라인이 성립하지만 클라우드 제공자에 붙이면 그렇지 않다. 글의 "오프라인" 주장은 **로컬 엔드포인트(영상에서는 `provider custom:magnitude`)로 설정했을 때**만 참이다. `[추론]`

### 3.4 스타 수 대조 (2026-12-16 15:35 KST 조회)

| 프로젝트 | 글의 표기 | 조회 값 | 판정 |
| --- | ---: | ---: | --- |
| `jundot/omlx` | 25.4K | 25,819 (25.8K) | 근접 `[사실]` |
| `magnitudedev/magnitude` | 17.1K | **20,700 (20.7K)** | **틀림** (영상 화면 20.2k) `[사실]` |
| `NousResearch/hermes-agent` | 270K | 273,185 (273K) | 근접 `[사실]` |

## 4. 모델 — "노트북에 맞는 모델" 표가 무너지는 곳

### 4.1 Qwen4-35B-A3B — 이름의 35B보다 큰 56.8B, 16GB에는 안 들어간다

[공식 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B)와 Hugging Face API 기준 사양은 이렇다. `[사실]`

| 항목 | 값 |
| --- | --- |
| 공개 | 2026-12-03 생성 / 12-08 갱신 |
| 라이선스 | Apache-2.0 |
| 파라미터 | **56,823,261,843개(56.8B)** — 35B(활성 3B) + n-gram 임베딩 20B + MTP 2B |
| 구조 | 40층 = 10 × (Gated DeltaNet 3 + Qwen Sparse Attention 1), 전문가 256개 중 8+1 활성 |
| 컨텍스트 | 1,048,576 토큰(네이티브) |
| 입력 | 텍스트 + 이미지(비전 인코더 내장) |
| 공식 저장소 크기 | **BF16 safetensors 33조각, 113.65 GB** |
| 다운로드/좋아요 | 331,870 / 9,994 |

이름의 "35B"는 활성 파라미터 기준이고, 실제 가중치는 n-gram 임베딩 20B와 MTP 2B가 붙어 **56.8B** 다. 이 블로그에서도 12월 8일에 다룬 모델이다(36GB 맥 스튜디오에서 PLE n-gram 표를 SSD에 오프로드해 겨우 올리는 구성).

**16GB에서 안 되는 이유는 산수다.** 56.8B 파라미터를 4비트(0.5바이트)로 줄여도 **28.4GB** 가 나온다. 이미 16GB의 두 배에 가깝다. 실제로 내려받아 본 사람들의 파일 크기는 이렇다.

| 형식 | 파일 합계 | 비고 |
| --- | ---: | --- |
| 공식 `Qwen/Qwen4-35B-A3B` (BF16) | **113.65 GB** | 글에 링크된 저장소 그대로 |
| Magnitude 공식 양자화 `magnitudedev/Qwen4-35B-A3B-GGUF` (NVFP4) | **45.58 GB** | NVFP4 22.13+21.76GB + DFlash2 drafter 0.79GB + 비전 mmproj 0.90GB |
| `unsloth/Qwen4-35B-A3B-GGUF` UD-Q4_K_M | 35.18 GB | 23.66 + 11.52GB |
| `lmstudio-community/Qwen4-35B-A3B-MLX-4bit` | 32.17 GB | |
| `mlx-community/Qwen4-35B-A3B-oQ4e-mtp` | **35.22 GB** | SSD n-gram 오프로드 시 상주 22.4GB(20.9GiB) |
| Magnitude 모델 페이지 표기 | **"from 29.4 GB"** | "recommended models" 목록 |
| Magnitude 벤치마크 표의 실제 기기 | NVFP4 **44 GB** on disk | 최소 메모리 기기: Mac mini M2 Pro **32GB**, RTX 3060(12GB)+**32GB RAM** |

- Magnitude 자사 벤치마크(2026-12-07, v0.3.20)의 Qwen4 35B A3B 측정 기기는 RTX 5090(32GB)+64GB RAM, RTX 3090(24GB)+64GB RAM, DGX Spark 128GB, **Mac mini M5 Pro 48GB**, Mac mini M4 Pro 48GB, RTX 3060(12GB)+32GB RAM, **Mac mini M2 Pro 32GB** 뿐이다. **16GB 기기는 표에 없다.** `[사실]`
- 위 벤치마크 디코드 속도는 RTX 5090 710 tok/s, RTX 3090 277, DGX Spark 162, **Mac mini M5 Pro 48GB 99**, Mac mini M4 Pro 48GB 96, RTX 3060 77, Mac mini M2 Pro 32GB 49 tok/s다(자사 측정). `[벤더 주장]`
- oMLX의 SSD 오프로드(oQ4e-mtp)를 켜도 상주 메모리가 21.9GiB다. **16GB RAM으로는 오프로드를 켜고도 모자란다.** `[사실]`(모델 카드·이전 글)
- 16GB 기기에서 SSD 스트리밍으로 어떻게든 돌릴 수 있는지에 대한 제3자 측정은 찾지 못했다. `[미확인]`

그리고 재미있는 대조. **글쓴이의 영상이 자랑하는 데모 기기는 48GB Mac mini M5 Pro** 다(5절). "16GB+ RAM → Qwen4 35B-A3B"를 영상으로 증명한 게 아니라, 48GB 기기에서 45.6GB를 내려받아 돌린 것을 보여준 셈이다.

### 4.2 Gemma 4 E4B — 4.5는 GB가 아니라 4.5B다

[공식 모델 카드](https://huggingface.co/google/gemma-4-E4B-it) 기준. `[사실]`

| 항목 | 값 |
| --- | --- |
| 공개 | 2026-03-02 생성 / 11-03 갱신 (Gemma 4는 E2B·E4B·12B Unified·26B A4B·31B 다섯 크기) |
| 라이선스 | Apache-2.0 (카드의 Gemma 4 라이선스 링크) |
| 파라미터 | **유효 4.5B(임베딩 포함 8B)** + 비전 약 150M + 오디오 약 300M |
| 컨텍스트 | 128K 토큰 |
| 입력 | 텍스트·이미지·영상·**오디오**(E2B·E4B·12B) |
| 공식 BF16 저장소 | **15.99 GB** (safetensors 1조각) |
| 다운로드/좋아요 | 3,465,591 / 2,097 |

**E4B의 "4.5"는 "유효(effective) 4.5B 파라미터"** 라는 뜻이고, Per-Layer Embeddings(PLE) 때문에 임베딩 표까지 합치면 실제 파라미터는 8B다. 모델 카드 표가 그렇게 적는다. 글은 이 4.5에 단위 GB를 붙였다.

실제 배포 파일 크기는 이렇다.

| 형식 | 크기 | 비고 |
| --- | ---: | --- |
| 공식 `google/gemma-4-E4B-it` (BF16) | **15.99 GB** | 글에 링크된 저장소 |
| 공식 QAT `google/gemma-4-E4B-it-qat-q4_0-gguf` | **5.15 GB** + 비전 mmproj 0.99GB | 4비트 QAT GGUF |
| `lmstudio-community/gemma-4-E4B-it-MLX-4bit` | 6.86 GB | Apple Silicon용 |
| `lmstudio-community/gemma-4-E4B-it-MLX-8bit` | 8.97 GB | |
| `litert-community/gemma-4-E4B-it-litert-lm` | 3.49 GB | 모바일/엣지용 LiteRT-LM |
| `unsloth/gemma-4-E4B-it-qat-mobile-GGUF` UD-Q2_K_XL | 3.22 GB | 2비트급 모바일 양자화 |

- **4.5GB짜리 공식 파일은 없다.** 4.5GB에 가장 가까운 건 QAT q4_0의 5.15GB(비전 별도)나 MLX 4bit 6.86GB다. "4.5GB"라는 숫자는 파라미터 수와 단위를 섞은 것일 가능성이 크다. `[추론]`
- "8GB RAM → Gemma 4 E4B"가 되는지는 조건부다. 4비트 양자화 가중치가 5~7GB이므로 8GB 기기에서는 OS·KV 캐시·비전 인코더가 얹히면 매우 빠듯하다. 컨텍스트를 줄이고 텍스트만 쓰면 가능할 수도 있지만, 공식 카드에 "8GB에서 이 모델을 돌렸다"는 식의 표는 없다. `[추론]`/`[미확인]`
- 참고로 **Magnitude의 자사 모델 페이지가 "8GB machines"용으로 추천하는 모델은 Gemma 4 E4B가 아니라 Nemotron 3.5 Bolt E4B(7.5B dense, from 6.9GB)** 다. `[사실]`

### 4.3 Qwen4 Unbound — 실재하는 커뮤니티 파인튜닝, 벤치 숫자는 벤더 주장

`nokeepai/Qwen4-35B-A3B-Unbound`는 nokeep labs가 Qwen4-35B-A3B를 파인튜닝한 파생 모델이다. 현재 카드 제목은 **"Qwen4 Unbound 1.4"**. `[사실]`

- 2026-12-05 생성 / 12-13 갱신 · Apache-2.0 · BF16 저장소 **113.70 GB**(베이스와 같은 33조각) · 다운로드 4,607 / 좋아요 303
- GGUF 양자화(`nokeepai/Qwen4-35B-A3B-Unbound-GGUF`)도 따로 있다. Q4_K_M은 23.23+14.08 = 약 37.3GB다. `[사실]`
- 벤더가 카드에 적은 수치: `unboundBench` 거절률 **37.0% → 0.2%**, MMLU 300문항 중 216 → **244(72.0% → 81.3%)**, BFCL 함수 호출 100개 중 88 → **94**, 17개 언어 408개 응답 중 다른 문자 혼입 136 → **18**. 전부 같은 회사 자체 측정이고 제3자 재현은 확인하지 못했다. `[벤더 주장]`
- 공식 Qwen 저장소가 아니라 커뮤니티 파인튜닝이다. 모델 카드도 "Unbound is nokeep labs' fine-tune of Qwen4-35B-A3B"라고 밝힌다. `[사실]`
- "uncensored"는 거절·안전 필터를 가중치 수준에서 줄인 모델이라는 뜻이다. 무엇을 물어도 답하므로 출력의 법적·윤리적 책임은 사용자에게 온다. 그리고 **메모리 요구량은 베이스와 똑같이 32GB급**이다. `[추론]`

## 5. 첨부 영상 16초를 프레임으로 읽다 — 글보다 영상이 더 정직하다

영상은 왼쪽에 Magnitude GitHub 페이지, 오른쪽에 터미널(`oliviscus — zsh — 80×30`)을 띄운 화면이다. 타임스탬프별로 프레임을 뽑아 읽은 내용은 이렇다.

| 시점 | 화면 내용 |
| --- | --- |
| 0–4초 | GitHub `magnitudedev/magnitude` 페이지. **"20.2k stars"**·1.7k forks, Apache-2.0. README에 "Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU". 16초 내내 `figlet -f ansi-shadow` 풍의 큰 "LOCAL AI" 배너 |
| 4–8초 | 터미널: `curl -fsSL https://magnitude.dev/install.sh` 설치 스크립트를 `sh`로 실행 → `Installing the Magnitude CLI / macOS · arm64` → **Magnitude CLI 0.3.33** 설치 완료. `magnitude serve &` → `Magnitude is ready. http://127.0.0.1:10100` |
| 7–8초 | `magnitude hardware` → **Mac mini M5 Pro / macOS · ARM64 / 48 GB unified memory · Metal / GPU acceleration · in use** |
| 8–11초 | `magnitude models pull Qwen4-35B-A3B` → `magnitudedev/Qwen4-35B-A3B-GGUF:NVFP4` 파일 4개(**NVFP4 22.1GB + 21.8GB, DFlash2-BF16 drafter 0.8GB, mmproj-BF16 vision 0.9GB = 45.6GB**) 100% 다운로드 → `magnitude models load Qwen4-35B-A3B`: 35B total · 3B active · 256 experts, GPU shared layers+hot experts OK, RAM next tier OK, SSD the rest read-only OK |
| 11–14초 | `magnitude connections connect hermes` → `Connected hermes to Magnitude.` → **`networksetup -setairportpower en1 off`** → "wi-fi is off. nothing leaves this machine." 화면 가득 **OFFLINE** 배너 |
| 14–16초 | `hermes -z "audit auth/ and add tests"` → provider `custom:magnitude`, model `Qwen4-35B-A3B` → `auth/jwt.py`의 `verify_exp=False`를 `verify_exp=True`·상수시간 비교로 고치고 `tests/test_auth.py` 작성 → `pytest -q` **22 passed** → `cat magnitude-benchmarks.txt`: Qwen 4 35B A3B decode speed (2026-12-07) RTX 5090 710 / RTX 3090 277 / DGX Spark 162 / Mac mini M5 Pro 99 / Mac mini M4 Pro 96 / RTX 3060 77 / Mac mini M2 Pro 49 tok/s → `magnitude status`: Runtime Ready, Version 0.3.33, Address 127.0.0.1:10100, Active model Qwen 4 35B A3B → 캡션 **"100% local · wi-fi off · $0 in tokens"** |

영상이 증명하는 것과 증명하지 않는 것을 가리면 이렇다.

1. **진짜로 오프라인 로컬 에이전트가 된다.** Wi-Fi를 끄고 에이전트가 코드를 읽고 고치고 테스트를 돌리는 장면은 설득력이 있다. 엔드포인트가 `127.0.0.1:10100` 로컬이고 AI 출력에 "0 tokens" 과금이 없다는 것도 화면에 있다. `[사실]`
2. **그러나 그 기계는 48GB Mac mini M5 Pro다.** 글 본문의 "16GB+ RAM"과 영상의 `48 GB unified memory` 는 서로 다른 말을 한다. `[사실]`
3. **"Windows → Magnitude"인데 영상은 macOS·arm64 설치다.** Magnitude가 크로스플랫폼이라 틀린 건 아니지만, 영상만 보면 Mac에서 돌린 것이다. `[사실]`
4. **영상 속 별 수(20.2k)와 본문 별 수(17.1K)가 다르다.** `[사실]`
5. **다운로드 파일은 45.6GB다.** "5분 세팅"과 "노트북 가벼운 모델"이라는 인상을 주는 문구와 실제 디스크·대역폭 요구는 거리가 있다. `[추론]`
6. 벤치마크 그래프는 Magnitude가 2026-12-07 공개한 자사 측정 페이지(`magnitude.dev/benchmarks`)의 Qwen 4 35B A3B 줄과 숫자가 정확히 일치한다. `[사실]`(전제는 `[벤더 주장]`)

## 6. "$200 vs $0" — 맞는 부분과 빠진 부분

### 6.1 $200은 실제 요금제다. 다만 $20도 있다

2026-12-15 기준 가격 추적 자료에 따르면 OpenAI **ChatGPT Pro 200은 $200/월**, Anthropic **Claude Ultra(2026-10-30에 Max 20x에서 개명)는 $200/월** 이다. 두 회사 모두 개인용 상위 티어로 $200을 실제로 받는다. 다만 **ChatGPT Plus·Claude Pro는 $20/월** 이고, OpenAI에는 $100 티어(Pro 100)와 $500 티어(Pro 500)도 있다. "왜 $200 내나"라는 문장은 최상위 요금제만 떼어 낸 비교다. `[사실]`

### 6.2 "$0"은 라이선스 기준으로는 사실이다

| 대상 | 라이선스 | 유료 여부 |
| --- | --- | --- |
| oMLX | Apache-2.0 | 무료 |
| Magnitude | Apache-2.0 | 무료 |
| Hermes Agent | MIT | 무료 |
| Qwen4-35B-A3B | Apache-2.0 | 무료 |
| Gemma 4 E4B-it | Apache-2.0 (Gemma 4 라이선스) | 무료 |
| Qwen4 Unbound | Apache-2.0 | 무료 |

소프트웨어·가중치 값은 0원이 맞다. `[사실]` 그러나 "노트북에서 $0"을 **총소유비용**으로 읽으면 빠진 게 크다. `[추론]`

- **하드웨어.** 이 글의 추천대로 Qwen4 35B를 돌리려면 32~48GB 메모리 기기(또는 12GB+ VRAM GPU와 32GB 이상 RAM)가 필요하다. 없는 사람에겐 그게 $0이 아니다. 트윗 영상조차 48GB Mac mini M5 Pro다.
- **전기와 시간.** 추론은 전기를 쓰고, 로컬 35B는 클라우드 최상위 모델보다 토큰 품질이 낮을 수 있다. 좋은 CLI·IDE 에이전트에 붙일 때 "일상 작업"이 정말 그대로 대체되는지는 작업마다 다르다.
- **양자화 선택.** 링크된 공식 저장소는 BF16 113.6GB(또는 16.0GB)라, 노트북용으로는 별도로 4비트 MLX·GGUF·NVFP4 파일을 찾아 내려받아야 한다. 링크 그대로 5분 세팅으로 끝나지 않는다.

### 6.3 프라이버시·오프라인·rate limit

- **기기 내 대화·오프라인 추론**: 로컬 추론 엔진을 쓰면 참이다. Magnitude는 "프롬프트·파일·모델이 기기에 남고, 모델을 내려받은 뒤에는 인터넷·API 키가 필요 없다"고 문서화한다. oMLX는 관리 화면 CDN 의존성까지 저장소에 넣어 오프라인 동작을 명시한다. `[사실]`(자사 문서)
- **rate limit 없음**: 외부 제공자 한도는 사라지지만, 속도 한도는 내 GPU·RAM·SSD가 정한다. RTX 3060+32GB RAM에서 77 tok/s, Mac mini M2 Pro 32GB에서 49 tok/s 같은 숫자가 자사 벤치 표에 있다. `[사실]`/`[추론]`
- **조건 세 가지**: ① Hermes Agent를 로컬 엔드포인트로 연결해야 한다(영상의 `provider custom:magnitude`). 클라우드 제공자로 두면 기기 밖으로 나간다. ② 모델·도구를 먼저 내려받아야 한다. ③ 웹 검색·클라우드 브라우저처럼 네트워크를 쓰는 도구는 오프라인에서 못 쓴다. `[추론]`
- 참고로 영상의 `hermes -z "audit auth/ and add tests"`는 **저장소 코드를 읽고 수정·테스트**하는 에이전트 작업의 예다. 이 장면만으로 로컬 35B의 일반 대화·글쓰기 품질이 클라우드 최상위와 동급이라고 말할 수는 없다. `[추론]`

## 7. 판정 — 그리고 실제로 따라 하려면

| 글의 항목 | 판정 | 근거 |
| --- | --- | --- |
| oMLX = Mac용 로컬 AI 앱 | 맞음 | macOS 15+·Apple Silicon 전용, Apache-2.0, Qwen4 지원 `[사실]` |
| Magnitude = Windows용, 17.1K★ | **틀림/불완전** | mac·win·linux 크로스플랫폼, 실제 20.7K★(영상 20.2k) `[사실]` |
| 16GB+ RAM에 Qwen4 35B-A3B | **틀림** | BF16 113.6GB, 4비트도 32GB 이상, 자사 페이지 from 29.4GB, 벤치 최저 32GB, 영상 48GB `[사실]` |
| 8GB RAM에 Gemma 4 E4B (4.5GB) | 용량 표기 **틀림**, 사양은 조건부 | 4.5는 4.5B 유효 파라미터. 공식 BF16 16.0GB, QAT q4_0 5.15GB(+비전 0.99GB), MLX 4bit 6.86GB `[사실]`/`[추론]` |
| Qwen4 Unbound | 실재(커뮤니티 파인튜닝) | nokeep labs v1.4, Apache-2.0, BF16 113.7GB, 수치는 자체 측정 `[사실]`/`[벤더 주장]` |
| Hermes Agent 1.0, 270K★ | 맞음 | MIT, 273K★, 최신 v1.0.4 `[사실]` |
| 오프라인·프라이버시·무제한 | 조건부 사실 | 로컬 엔드포인트 설정 시. 영상에서 Wi-Fi 끄고 시연 `[사실]`/`[추론]` |
| 월 $200 vs $0 | 소프트웨어는 사실, 총비용은 과장 | $200 티어 실재, $20 티어도 있음. 하드웨어·전기 비용 누락 `[사실]`/`[추론]` |

그래서 실제로 해 보려면 이렇게 고쳐 읽는 게 맞다.

1. **32GB 이상 Mac(Apple Silicon)이라면**: oMLX + `Qwen4-35B-A3B-oQ4e-mtp`(35.2GB, SSD n-gram 오프로드로 상주 21.9GiB) 또는 Magnitude + NVFP4 45.6GB. 48GB면 여유가 낫다. 16GB Mac이라면 Qwen4 35B는 접고 Gemma 4 E4B 4비트(5~7GB)나 더 작은 모델을 본다. `[추론]`
2. **Windows·Linux(또는 NVIDIA/AMD GPU)라면**: Magnitude가 1순위. macOS도 지원하므로 "Mac=oMLX, Windows=Magnitude"로 나눌 필요는 없다. `[사실]`
3. **디스크를 확인한다**: Qwen4 35B는 30~46GB, Qwen4 Unbound는 37GB 이상이 필요하다. "5분"은 다운로드 전 얘기다. `[사실]`/`[추론]`
4. **에이전트는 로컬 엔드포인트로 묶는다**: Hermes Agent v1.0.4 + Magnitude(영상의 `provider custom:magnitude`) 또는 oMLX. 이렇게 해야 오프라인·프라이버시 주장이 성립한다. `[사실]`
5. **"uncensored"는 선택 사항이 아니라 책임 문제다**: Qwen4 Unbound는 거절을 줄인 파인튜닝이고, 수치는 제작사 자체 측정이다. `[추론]`

## 근거의 한계

- **필자가 직접 돌려 본 것이 아니다.** 설치·속도·메모리 점유는 README·벤치마크·모델 카드·첨부 영상에서 읽은 값이다. 이 블로그의 12-08 글에 인용된 36GB Mac Studio 실측(작성자 측정)도 제3자 재현은 없는 한 사람의 값이다.
- **X 답글 11개와 인용 1건은 열지 못했다.** X는 로그인 없이는 답글·인용 목록을 제공하지 않고, `web_fetch`는 403이었다. 본문·영상·커뮤니티 노트 유무(없음)는 fxtwitter API와 16초 영상 프레임으로 확인했다. 저자가 답글에서 수정이나 추가 설명을 달았는지는 `[미확인]`이다.
- **스타 수·조회 수·다운로드 수는 조회 시각(2026-12-16 15:35 KST)의 값**이다. 초 단위로 변한다.
- **속도·품질 수치는 대부분 벤더 측정이다.** Magnitude 디코드 속도, Qwen4 Unbound의 거절률·MMLU·BFCL, Qwen4-35B-A3B의 벤치마크(Artificial Analysis·Mercor 인용 포함)는 독립 재현을 확인하지 않았다.
- **Gemma 4 E4B의 8GB 실기 재현은 확인하지 못했다.** 4비트 양자화 파일 크기(5.15~6.86GB)로 가늠한 `[추론]`이다. Magnitude 자사 8GB 추천이 Nemotron 3.5 Bolt E4B라는 점이 참고가 된다.
- **가격은 벤더 페이지를 직접 열지 않고 가격 추적 페이지 2곳**(2026-12-15 갱신)으로 확인했다. 2026-10-30 Anthropic의 Max 20x → Ultra 개명과 $100/$200/$500 티어 구성은 그 자료 기준이다.
- **"5분 세팅"은 측정 대상이 아니다.** 영상은 16초 타임랩스이고 설치·다운로드에 걸린 실제 시간은 나오지 않는다.

## References

**X 원문·첨부 영상**

- Oliver (@oliviscusAI), 「bye bye OpenAI & Claude 💀」, X, 2026-12-15 16:05:55 UTC (2026-12-16 01:05:55 KST) — <https://x.com/oliviscusAI/status/2132869775181365570>
- 같은 글의 메타데이터·원문 텍스트(fxtwitter API, 2026-12-16 조회) — <https://api.fxtwitter.com/oliviscusAI/status/2132869775181365570>
- 첨부 영상(16초, 4:5) — <https://x.com/oliviscusAI/status/2132869775181365570/video/1>

**앱·에이전트 저장소**

- jundot/omlx — <https://github.com/jundot/omlx> · README <https://github.com/jundot/omlx/blob/main/README.md> · 최신 릴리즈 `v0.8.6rc2` (2026-12-13) <https://github.com/jundot/omlx/releases/tag/v0.8.6rc2> · Qwen4 MoE 지원 `v0.8.5` (2026-12-04) <https://github.com/jundot/omlx/releases/tag/v0.8.5>
- magnitudedev/magnitude — <https://github.com/magnitudedev/magnitude> · README <https://github.com/magnitudedev/magnitude/blob/main/README.md> · 최신 CLI `0.3.34` (2026-12-15) <https://github.com/magnitudedev/magnitude/releases> · 모델 페이지 <https://magnitude.dev/models> · 벤치마크 <https://magnitude.dev/benchmarks>
- NousResearch/hermes-agent — <https://github.com/NousResearch/hermes-agent> · README <https://github.com/NousResearch/hermes-agent/blob/main/README.md> · LICENSE(MIT) <https://github.com/NousResearch/hermes-agent/blob/main/LICENSE> · 최신 안정 `v1.0.4` (2026-12-14) <https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.4> · 제공자 문서 <https://hermes-agent.nousresearch.com/docs/integrations/providers>
- GitHub REST API로 조회한 저장소 메타데이터(2026-12-16 15:35 KST): oMLX ★25,819 / 포크 2,519 / Apache-2.0, Magnitude ★20,700 / 포크 1,717 / Apache-2.0, Hermes Agent ★273,185 / 포크 62,596 / MIT

**모델 카드·파일 크기 (Hugging Face API, 2026-12-16 조회)**

- Qwen/Qwen4-35B-A3B 모델 카드 — <https://huggingface.co/Qwen/Qwen4-35B-A3B> · API(56,823,261,843 파라미터, safetensors 113.65GB/33조각) — <https://huggingface.co/api/models/Qwen/Qwen4-35B-A3B?blobs=true>
- google/gemma-4-E4B-it 모델 카드 — <https://huggingface.co/google/gemma-4-E4B-it> · API(BF16 15.99GB, 유효 4.5B/임베딩 포함 8B) — <https://huggingface.co/api/models/google/gemma-4-E4B-it?blobs=true>
- nokeepai/Qwen4-35B-A3B-Unbound 모델 카드 — <https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound> · API(BF16 113.70GB) — <https://huggingface.co/api/models/nokeepai/Qwen4-35B-A3B-Unbound?blobs=true>
- 양자화 크기 확인: <https://huggingface.co/magnitudedev/Qwen4-35B-A3B-GGUF> (NVFP4 45.58GB) · <https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp> (35.22GB) · <https://huggingface.co/lmstudio-community/Qwen4-35B-A3B-MLX-4bit> (32.17GB) · <https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF> (UD-Q4_K_M 35.18GB) · <https://huggingface.co/google/gemma-4-E4B-it-qat-q4_0-gguf> (5.15GB+0.99GB) · <https://huggingface.co/lmstudio-community/gemma-4-E4B-it-MLX-4bit> (6.86GB) · <https://huggingface.co/litert-community/gemma-4-E4B-it-litert-lm> (3.49GB) · <https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF> (Q4_K_M 약 37.3GB)

**요금제·참고**

- LimitWatch, 「Claude Ultra vs ChatGPT Pro 200」 (Claude Ultra $200/mo, ChatGPT Pro 200 $200/mo, 2026-10-30 Max 20x → Ultra 개명) — <https://getlimitwatch.com/compare/claude-max-20x-vs-chatgpt-pro-200>
- Gravity, 「AI Subscription Prices, Checked Daily」 (2026-12-15 갱신: ChatGPT Pro 200 $200, Claude Ultra $200, Plus·Pro $20, Pro 100 $100, Pro 500 $500) — <https://gravity.fast/data/ai-subscription-prices/>
- FelloAI, 「ChatGPT Pro vs Claude Max」 (2026-11-10/12-11 갱신, $100/$200 티어 비교) — <https://felloai.com/chatgpt-pro-vs-claude-max/>
- 이 블로그, 「36GB 맥 스튜디오에 Qwen4-35B-A3B 올리기 — oMLX 세팅 후기 정리와 공식 문서 대조」, 2026-12-08 — <https://myoungsoo7.github.io/2026/12/08/qwen4-35b-a3b-36gb-mac-studio-omlx/>
