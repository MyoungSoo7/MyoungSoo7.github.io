---
layout: post
title: "카파시 autoresearch 루프를 범용 프롬프트로 — 원본과 각색본을 나란히 읽기"
date: 2026-12-06 11:41:20 +0900
categories: [AI, Agents]
tags: [autoresearch, karpathy, agent-loop, prompt, gemini-4-neon, git-ratchet, eval]
---

한 장짜리 프롬프트 이미지가 돌고 있다. 제목은 *"Andrej Karpathy · Gemini 4 Neon · Autoresearch Loop"*다. 맨 아래에 작은 글씨로 이렇게 적혀 있다.

> Adapted from Andrej Karpathy's open-source karpathy/autoresearch (MIT) for Gemini 4 Neon. Wording adapted by @Argona0x; **not written or endorsed by Karpathy.**

카파시 본인이 쓴 글이 아니라 **제3자가 각색한 프롬프트**라는 뜻이다. 이 글은 두 가지를 나란히 놓고 읽는다. 하나는 원본인 [`karpathy/autoresearch`](https://github.com/karpathy/autoresearch)의 `program.md`, 다른 하나는 이 각색본이다. 각색본이 원본에서 무엇을 가져왔고 무엇을 더했는지, 더한 것 중 어디까지 사실로 확인되는지를 정리한다.

## 1. 원본: autoresearch 는 무엇인가

`karpathy/autoresearch`는 2026년 3월에 공개됐다. 2026-12-06 기준 GitHub 스타는 약 10.1만 개, 라이선스는 README 에 MIT 로 적혀 있다. README 의 한 줄 요약은 이렇다.

> give an AI agent a small but real LLM training setup and let it experiment autonomously overnight. — [README](https://github.com/karpathy/autoresearch)

구조는 파일 세 개가 전부다.

| 파일 | 누가 고치나 | 역할 |
| --- | --- | --- |
| `prepare.py` | 아무도 못 고침 | 데이터, 토크나이저, **평가 함수 `evaluate_bpb`** (정답 기준) |
| `train.py` | **에이전트만** | 모델·옵티마이저·학습 루프 전체 |
| `program.md` | **사람만** | 에이전트에게 주는 지시문 (README 표현으로 "가벼운 skill") |

카파시는 사람이 파이썬 파일이 아니라 `program.md`를 프로그래밍한다고 설명한다. 연구 조직의 "코드"가 마크다운이라는 뜻이다.

### 원본 루프의 규칙 (`program.md` 기준)

- **고정 시간 예산.** 학습은 언제나 5분(벽시계 기준)이다. 시간당 약 12회, 자는 동안 약 100회 실험할 수 있다는 계산이 README 에 나온다.
- **지표 하나.** `val_bpb`(validation bits per byte), 낮을수록 좋다. 어휘 크기와 무관해서 구조를 바꿔도 공정하게 비교된다.
- **git 래칫.**
  1. `train.py`를 고친다.
  2. 커밋한다.
  3. `uv run train.py > run.log 2>&1`로 돌린다. tee 를 쓰지 말라고 한다. 출력이 컨텍스트를 덮기 때문이다.
  4. `grep "^val_bpb:"`로 값을 뽑는다.
  5. 나아졌으면 커밋을 남기고, 같거나 나쁘면 `git reset`으로 되돌린다.
- **결과 기록.** `results.tsv`에 commit, val_bpb, memory_gb, status(keep/discard/crash), description 을 남긴다. 쉼표를 쓰면 설명이 깨지므로 탭으로 구분한다. 이 파일은 git 에 넣지 않는다. 넣으면 reset 할 때 같이 사라진다.
- **단순함 기준.** 0.001 개선에 지저분한 코드 20줄이 붙으면 버린다. 코드를 지우고도 결과가 같으면 남긴다.
- **크래시 처리.** grep 결과가 비면 크래시다. `tail -n 50 run.log`로 원인을 본다. 오타 같은 사소한 실수면 고치고, 아이디어 자체가 틀렸으면 crash 로 적고 넘어간다. 10분이 넘으면 죽인다.
- **NEVER STOP.** 루프가 시작되면 사람에게 "계속할까요?"라고 묻지 않는다. *"The human might be asleep."*

## 2. 각색본: 무엇이 바뀌었나

각색본은 `<goal>`, `<inputs>`, `<bootstrap>`, `<scope>`, `<ratchet_loop>`, `<anti_cheat>`, `<simplicity>`, `<eval_contract>`, `<crashes>`, `<results_log>`, `<neon_engine>`, `<autonomy>`, `<delivery>` 블록으로 이뤄진다. 큰 변화는 **LLM 학습 전용 루프를 아무 대상에나 쓰는 템플릿으로 바꾼 것**이다. 대상(`TARGET`)은 스크립트, 프롬프트, 스크래퍼, 웹페이지 중 아무것이나 될 수 있다.

### 원본에서 그대로 가져온 것

| 각색본 | 원본 대응 |
| --- | --- |
| 고칠 수 있는 파일은 `target.*` 하나 | 에이전트는 `train.py`만 수정 |
| 평가기 `eval.py`는 고칠 수 없음 | `prepare.py` / `evaluate_bpb` 수정 금지 |
| 새 패키지 설치 금지 | `pyproject.toml`에 있는 것만 사용 |
| `run.log`로 리다이렉트, tee 금지 | 동일 |
| `grep "^metric:"`로 추출, 비면 크래시 | `grep "^val_bpb:"` |
| 나아지면 유지, 같거나 나쁘면 `git reset --hard` | 동일 |
| 탭 구분 `results.tsv`, git 에 넣지 않음 | 동일 |
| 단순함 기준 (지운 줄 + 같은 지표 = 유지) | 동일 |
| NEVER STOP | 동일 |

### 각색본이 더한 것

1. **평가기 잠금.** `chmod 444 eval.py`로 읽기 전용으로 만들고, `shasum -a 256` 해시를 `.eval.sha256`에 저장한다. 커밋을 남기기 전마다 해시를 대조한다. 원본에는 "수정 금지"라는 *지시*만 있고 기계적인 검사는 없다.
2. **diff 범위 검사.** `git diff --name-only HEAD~1`에 `target.*` 말고 다른 파일이 나오면 그 커밋을 즉시 되돌린다.
3. **공개하지 않은 검증셋.** 저장소 밖 `../heldout/`에 처음 보는 케이스 5~10개를 둔다. 루프가 끝나면 우승 커밋을 여기서 한 번 더 확인한다. 평가셋에만 과적합되는 것을 막는 장치다.
4. **잡음 처리.** 결과가 흔들리는 과제는 seed 3개로 돌리고, 향상이 표준편차 1배를 넘을 때만 인정한다. 원본은 "strictly better"면 남긴다.
5. **평가 계약.**
   - 같은 대상을 다시 돌리면 같은 지표가 나와야 한다.
   - 평가 한 번은 10~45초 정도로 짧게 유지한다. 라운드가 빨리 돌고 캐시가 식지 않게 하려는 것이다.
   - UI·HTML 대상은 렌더링한 스크린샷을 멀티모달로 읽은 뒤 다음 수정을 한다.
6. **부트스트랩 자동화.**
   - `autoresearch/<tag>` 브랜치를 판다.
   - `results.tsv`와 `run.log`를 `.gitignore`에 넣는다.
   - 기준값(Run 0)을 잰다.
   - **일부러 나쁜 수정 하나를 넣어 자동 되돌림이 작동하는지 확인**한 뒤에 시작한다.
7. **HANDOFF.md.** 컨텍스트를 중간에 압축하지 않는다. 대신 15~20라운드마다 15줄짜리 인수인계 문서를 쓴다. 내용은 최고 커밋, 막다른 길, 다음 아이디어다. 그리고 새 세션에서 이어 간다.
8. **종료 기준.** `ROUNDS` 상한(기본 50) 도달, 연속 8회 discard, 평가기 잠금 해제, 사람의 중단. 원본은 사람이 끊을 때까지 계속 돈다.
9. **납품.** 끝나면 기준값과 최종값, `git diff <base>..HEAD --stat`, 전체 `results.tsv`, 상위 3개 성공 사례를 출력한다.

1~4번이 이 각색본에서 가장 쓸모 있는 부분이다. 사람이 자는 동안 도는 루프에서 가장 위험한 것은 **에이전트가 지표를 속이는 것**이다. 원본은 평가 코드가 `prepare.py` 안에 숨어 있고 과제가 LLM 학습 하나로 정해져 있어서 그 위험이 작았다. 대상이 아무것이나 될 수 있게 되면 평가기가 쉽게 공격 표면이 된다. 테스트를 지우거나, 정답을 하드코딩하거나, 검사를 건너뛰는 식이다. 각색본의 `<anti_cheat>` 블록이 바로 이것들을 금지한다(*"No hardcoded answers, lookup hacks, or skipped checks."*).

## 3. Gemini 4 Neon 관련 주장 검증

각색본의 `<neon_engine>` 블록은 Gemini 4 Neon 전용 조언이다. 공식 자료와 대조했다.

| 각색본 주장 | 확인 결과 |
| --- | --- |
| 캐시된 입력 $0.15/M, 일반 입력 $3/M (95% 할인) | **사실.** [Google 블로그](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)·[AI Studio 가격표](https://aistudio.google.com/docs/pricing): 입력 $3, 출력 $15(thinking 토큰 포함), 캐시 입력 $0.15 |
| 그러니 `program.md`·`eval.py` 접두부를 고정하라 | **타당.** Neon 은 *암묵적 캐싱만* 지원하고 명시적 캐싱은 지원하지 않는다([모델 문서](https://aistudio.google.com/docs/models/gemini-4-neon)). 프롬프트 앞부분이 매번 같아야 캐시가 맞는다 |
| 캐시 TTL 약 5분 | **공식 자료에서 찾지 못함** |
| 실행 명령 `agy --model gemini-4-neon --effort high` | **공식 CLI 문서에서 이 플래그를 확인하지 못함.** `agy`는 Google Antigravity 의 CLI 다 |
| xhigh 는 비용 +55~72%, 중간에 effort 를 바꾸면 캐시가 깨짐 | **수치는 확인 불가.** 공식 가격표에 따르면 thinking 토큰은 출력 단가로 과금되므로 effort 를 올리면 비용이 는다는 방향은 맞다 |

그 밖에 확인한 공식 사실이 있다. Neon 은 **무료 티어가 없다.** 컨텍스트 창은 1,048,576 토큰이고, 동기 호출의 최대 출력은 65,536 토큰이다. 각색본이 Neon 을 고른 이유는 루프 구조와 잘 맞기 때문으로 보인다. 같은 접두부를 수십~수백 번 다시 보내는 구조라서 캐시 할인 폭이 큰 모델이 유리하다. 이 원리는 다른 모델에도 그대로 적용된다.

이미지 상단의 `LOOP 87/100`, `$0.15/M CACHE`, `+12% KEEP` 배지는 **UI 장식**이다. 실제 실행 결과라는 근거는 이미지 어디에도 없다.

## 4. 실제로 쓰기 전에 볼 것

- **`git reset --hard`가 루프의 일부다.** 커밋하지 않은 작업이 있는 작업 트리에서 돌리면 그 작업이 날아간다. 원본처럼 전용 브랜치에서 돌리고, 가능하면 별도 worktree 나 clone 에서 돌린다.
- **`chmod 444`는 잠금이 아니다.** 같은 권한으로 도는 에이전트는 `chmod 644`로 되돌릴 수 있다. 해시 대조도 에이전트가 직접 실행하는 검사다. 진짜 격리가 필요하면 평가기를 에이전트 밖에서 실행해야 한다. 예를 들어 읽기 전용 마운트나 별도 프로세스, CI 를 쓴다. 각색본도 "잠금이 풀리면 멈춰라"를 종료 조건으로 두는 데 그친다.
- **held-out 셋이 같은 디렉터리 트리에 있으면 에이전트가 읽을 수 있다.** `../heldout/`은 저장소 밖일 뿐 에이전트 권한 밖은 아니다. 지시문이 금지해도 읽을 수 있으면 오염은 일어날 수 있다.
- **비교 가능성.** README 가 지적하듯 고정 시간 예산은 결과를 *그 기계에 최적화*한다. 다른 하드웨어에서 낸 결과와는 비교할 수 없다. 각색본의 10~45초 평가도 마찬가지다.
- **NEVER STOP 과 비용.** 사람에게 묻지 않고 도는 루프는 토큰 비용도 묻지 않고 쓴다. 각색본이 `ROUNDS` 상한과 연속 8회 discard 를 종료 조건으로 둔 것은 원본보다 안전한 선택이다.

## 정리

원본 autoresearch 가 보여 준 것은 하나다. **고정된 평가기 + 한 파일만 고칠 수 있는 범위 + git 래칫 + 탭 구분 로그**만 있으면 에이전트가 밤새 혼자 연구할 수 있다. 각색본은 이 뼈대를 일반 대상으로 넓혔고, 넓히면서 생기는 지표 속이기 위험을 해시 대조, diff 범위 검사, held-out 검증으로 막으려 했다. 방향은 맞다. 다만 그 장치들은 전부 에이전트가 스스로 지키는 규칙이라 진짜 격리는 아니다. 모델별 비용 수치 일부는 공식 자료로 확인되지 않는다.

---

## References

**1차·공식**

- Andrej Karpathy, `karpathy/autoresearch` — [README](https://github.com/karpathy/autoresearch) · [`program.md`](https://github.com/karpathy/autoresearch/blob/master/program.md) (MIT)
- Koray Kavukcuoglu, *Introducing Gemini 4 Neon*, Google Blog (2026-11-18) — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/>
- Google AI Studio, *Gemini 4 Neon* 모델 문서 — <https://aistudio.google.com/docs/models/gemini-4-neon>
- Google AI Studio, *Gemini Developer API pricing* — <https://aistudio.google.com/docs/pricing>

**분석 대상 (2차)**

- @Argona0x, *Autoresearch Loop Prompt — Gemini 4 Neon* (이미지로 유포). 이미지에 *"not written or endorsed by Karpathy"*라고 적혀 있다. 이 글은 텔레그램으로 받은 이미지를 바탕으로 했고, 원게시물 URL 은 확인하지 못했다.
