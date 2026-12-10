---
layout: post
title: "구글 nano-banana-parallax 뜯어보기 — '웹사이트 생성 도구'가 아니라 검증 루프가 붙은 스킬이다"
date: 2026-12-11 00:31:43 +0900
categories: [AI, Frontend]
tags: [gemini, nano-banana-3, agent-skills, parallax, playwright, wcag, demolab]
---

"구글이 멋진 웹사이트를 빠르게 만드는 도구의 소스를 공개했다. 이름은 nano-banana-parallax, 제미나이 API 키만 있으면 된다." 텔레그램에 이런 소개가 돌고 있다. 저장소를 직접 클론해 읽어 보니 사실인 부분과 다른 부분이 섞여 있었다.

결론부터 말하면 이것은 **웹사이트를 뽑아 주는 프로그램이 아니다.** 코딩 에이전트에게 읽히는 459줄짜리 작업 지침(`SKILL.md`)이다. 여기에 이미지 생성·후처리 스크립트 하나와 Playwright 스크린샷·대비(contrast) 검사 스크립트 하나가 붙어 있다. 사이트의 HTML/CSS/JS 는 에이전트가 매번 새로 짠다. 이 스킬이 주는 것은 _어떻게 찍고, 어떻게 쌓고, 어떻게 검사할지_ 에 대한 절차다.

이 글은 저장소 [`google-gemini/demolab`](https://github.com/google-gemini/demolab) 의 커밋 `482f4ef`(2026-12-08 머지) 기준이다.

## 1. 저장소에 실제로 들어 있는 것

| 파일 | 줄 수 | 역할 |
| --- | ---: | --- |
| `skills/nano-banana-parallax/SKILL.md` | 459 | 5단계 작업 지침 + "피할 것" 목록 |
| `references/prompt-recipes.md` | 138 | 스타일 앵커·프롬프트 예시 |
| `scripts/layer_pipeline.mjs` | 743 | 이미지 생성, 알파 정리, WCAG 픽셀 대비 검사 |
| `scripts/qa_capture.mjs` | 358 | Playwright 다중 뷰포트 캡처 + 대비 검사 호출 |

같은 저장소에는 `deep-research`, `gemini-frontend-design` 스킬도 있다. Claude Code·Cursor·Codex·Antigravity 용 플러그인 매니페스트(`.claude-plugin/`, `.cursor-plugin/`, `.codex-plugin/`)도 같이 들어 있다. 라이선스는 Apache-2.0 이다. README 끝에는 "구글의 공식 지원 제품이 아니다(not an officially supported Google product)"라는 문구가 있다.

"스킬을 지원하는 모든 에이전트와 함께 작동한다"는 말은 이 형식에서 나온다. [Agent Skills](https://agentskills.io/) 는 `SKILL.md`(이름·설명 메타데이터 + 지침)와 선택적인 `scripts/`, `references/` 를 묶은 폴더 형식이다. 에이전트가 필요할 때 읽어 들인다. 그러니 "작동한다"의 정확한 뜻은 _그 에이전트가 이 지침을 읽고 스크립트를 실행할 수 있다_ 는 것이다. 결과물의 품질은 에이전트가 지침을 얼마나 잘 따르느냐에 달려 있다.

"API 키만 있으면 된다"도 절반만 맞다. `package.json` 에는 Node.js 22 이상이 적혀 있다. 의존성은 `@google/genai`, `sharp`, `playwright` 이고, 스킬은 시작할 때 `npx playwright install chromium` 을 시킨다. 그리고 이미지 생성 API 호출은 공짜가 아니다. 지침대로 장면 5~6개를 장면당 3장씩 만들면, 재시도를 빼고도 4K 이미지 호출이 15~18번이다. (이 횟수는 지침에서 계산한 값이다. 구글이 밝힌 수치가 아니다.)

## 2. 바탕이 된 모델 기능: Nano Banana 3 의 네이티브 투명 배경

이 스킬은 2026-12-08 발표된 **Nano Banana 3**(`gemini-nano-banana-3`)를 전제로 만들어졌다. [구글 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)가 꼽은 새 기능 가운데 이 스킬이 쓰는 것은 _투명 배경_ 이다. [Gemini API 문서](https://aistudio.google.com/docs/image-generation)에 따르면 `v1beta` Interactions API 에서 `response_format.background` 를 `"transparent"` 로 주면 알파 채널이 있는 RGBA PNG 가 나온다. JPEG 와 같이 지정하면 `400 INVALID_ARGUMENT` 다.

스크립트도 정확히 이렇게 호출한다(`layer_pipeline.mjs` 119~143행 요약).

```js
// v1beta enables response_format.mime_type="image/png" and native alpha transparency.
const ai = new GoogleGenAI({ apiVersion: 'v1beta' });
const params = {
  model,                                   // 기본값 'gemini-nano-banana-3'
  input,                                   // 참조 이미지(--ref) + 프롬프트
  generation_config: { thinking_level: thinking },
  response_format: {
    type: 'image', background: bg,         // auto | transparent | opaque
    mime_type: 'image/png', aspect_ratio: '16:9', image_size: '4K',
  },
};
```

이게 왜 중요한가. 예전에는 패럴랙스용 전경 레이어를 만들려면 이미지를 생성한 뒤 누끼(배경 제거)를 따로 해야 했다. 머리카락·나뭇잎 경계가 지저분해지기 쉬운 단계다. 이제는 모델이 처음부터 알파가 있는 레이어를 준다. 이 스킬은 그 한 가지 기능 위에 2.5D 사이트 제작 절차를 얹은 것이다.

한 가지 짚을 점이 있다. 구글 발표문은 Nano Banana 3 가 **기본으로 1K·2K 를 생성하고, 4K·8K 는 업스케일 옵션**이라고 쓴다. 스킬이 말하는 "4K 레이어"는 업스케일을 거친 해상도일 수 있다는 뜻이다. 또 스크립트는 돌려받은 이미지가 정확히 3840×2160 이 아니면 `sharp` 의 `fit: 'fill'` 로 강제로 늘려 맞춘다(179~187행). 응답 크기가 16:9 와 조금이라도 다르면 비율이 미세하게 일그러진다. 생성된 모든 이미지에는 SynthID 워터마크와 C2PA 콘텐츠 자격 증명이 붙는다([Google Cloud 개발자 가이드](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3)).

## 3. 5단계 절차

`SKILL.md` 가 에이전트에게 시키는 순서는 이렇다.

1. **찍기 전에 전체 프레임을 설계한다.** 장면 5~6개(표지 + 중간 3개 이상 + 피날레)를 정한다. 장면마다 깊이 평면 3장을 둔다. `z-scene`(배경), `z-mid`(아래쪽 가장자리로 빠지는 중경 피사체), `z-near`(렌즈 0.5~2m 앞의 전경 프레임)다. 본문이 들어갈 "빈 하늘·빈 벽" 자리도 이때 정한다.
2. **피사체에 맞는 정체성과 문구를 정한다.** 폰트는 주제에 맞춰 고르고, 문구는 4~8단어 헤드라인 + 1~2문장으로 쓴다.
3. **레이어별로 생성하고 검사한다.** 배경을 먼저 만들고 _눈으로 확인한다._ 전경 자리에 랜드마크가 걸렸으면 다시 뽑는다. 그다음 배경 이미지를 `--ref` 로 넘겨 중경·전경을 투명 배경으로 만든다. 카메라 높이, 실제 크기 비율, 바닥 접지가 배경과 맞아야 한다.
4. **무대를 짠다.** `position: fixed` 무대 위에 16:9 레이어를 6~10% 여유를 두고 겹친다. 모든 변환을 스크롤 진행도 `p` 의 순수 함수로 만들어 되감아도 같은 화면이 나오게 한다. 동시에 활성화된 4K 텍스처는 6장 이하로 제한한다.
5. **여러 뷰포트에서 검증한다.** 아래 4절이 이 스킬의 핵심이다.

지침 전체에서 반복되는 원칙은 "**한 대의 카메라로 찍은 한 장의 사진처럼 보여야 한다**"이다(cohesive photograph test). 생성 이미지 3장을 겹치면 원근·크기·접지가 어긋나기 쉽다. 그래서 그 검사를 절차에 박아 두었다.

## 4. 진짜 핵심: 사람 눈 대신 픽셀로 닫는 검증 루프

이 스킬에서 가장 공들인 부분은 생성이 아니라 **검증**이다. 지침은 앱 코드(`app.js`)에 결정론적 QA 훅을 넣으라고 요구한다.

- `?p=0.44` 는 스크롤 진행도를 그 값으로 고정한다.
- `?screenshot=1` 은 스무딩을 끈다. 이미지와 폰트 로드가 끝나고 `requestAnimationFrame` 두 틱이 지나면 `body#screenshot-ready` 를 표시한다. 화면에 보이는 텍스트 박스 좌표와 색은 `window.__QA_TEXT_BOXES__` 로 내보낸다.
- `?reducedMotion=1`

그다음 `qa_capture.mjs` 가 헤드리스 Chromium 으로 1440×900, 1366×768, 390×844 와 감속 모드를 찍는다. 장면 전환 경계는 시작 직전(`start − 0.001`)·시작·25%·50%·95% 지점을 따로 찍는다. 그리고 데스크톱 캡처마다 `check-contrast` 를 돌린다. 이 검사는 텍스트 박스 뒤의 실제 픽셀로 다음을 본다.

- WCAG 2.1 대비 중앙값: 본문 4.5:1, 큰 글씨 3.0:1 ([W3C 성공 기준 1.4.3](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)의 기준값)
- 가장 어두운 15% 픽셀의 대비
- 박스를 3×2 로 나눈 칸별 최솟값
- 아래쪽 30%(마지막 줄)의 대비
- 배경 밝기의 표준편차 `bg_std` — 지평선이나 나무 윤곽선이 글자를 가로지르는지 잡는다

하나라도 실패하면 **0이 아닌 종료 코드**를 낸다(`qa_capture.mjs` 352행 `if (!summary.allPassed) process.exit(1)`). 지침은 "모든 실패를 고치고 초록이 될 때까지 다시 돌려라"라고 한다.

이게 왜 핵심인가. 에이전트가 만든 디자인은 "보기엔 괜찮은데 글자가 안 읽히는" 식으로 실패하는 경우가 많다. 사진 위 텍스트는 특히 그렇다. 사람이 훑어보면 이런 실패를 놓치기 쉽다. 지침도 "눈으로 훑으면 저대비 작은 글씨와 나무 윤곽선 겹침을 확실히 놓친다"고 적었다. 이 스킬은 그 판정을 숫자로 바꿔서, 에이전트가 사람 없이 고치고 다시 검사하는 루프를 돌 수 있게 했다.

얼마 전 쓴 [모델 성능보다 문제 접근과 검증 전략]({% post_url 2026-12-07-problem-framing-and-verification-over-model-performance %})과 [AI 가 임베디드를 대체하기 어려운 이유]({% post_url 2026-12-10-why-ai-struggles-to-replace-embedded-engineers %})의 논지와 같은 이야기다. 자동 루프는 _기계가 판정할 수 있는 실패_ 까지만 닫힌다. 웹 화면은 브라우저가 곧 실험 장비라서 루프를 꽤 멀리까지 닫을 수 있다. 다만 이 스킬도 판정을 전부 기계에 넘기지는 않는다.

- 모바일(390×844)은 `auditContrast: false` 다. 캡처만 하고 대비 검사는 하지 않는다(`qa_capture.mjs` 21~23행).
- "한 장의 사진처럼 보이는가", "전경이 배경의 주인공을 가리지 않는가"는 원본 배경 이미지와 캡처를 _나란히 놓고 눈으로_ 보라고 한다.

## 5. 'AI 티'를 지우는 금지 목록

지침 6절 "피할 것"은 지금 AI 가 만든 페이지가 어떻게 생겼는지 보여 주는 목록으로도 읽힌다. 몇 가지만 옮기면 이렇다.

- 헤드라인 위 작은 머리말(eyebrow/kicker), `01 / 04` 같은 장 번호, 로마 숫자
- "Scroll to explore" 문구나 움직이는 마우스 아이콘
- 엠대시(—)·엔대시(–). 마침표·쉼표·하이픈을 쓰라고 한다
- 순수 `#000000` / `#ffffff`
- "quiet", "unhurried", "whisper", "honest" 같은 분위기 단어 남발
- `v1.0`·`BETA` 버전 도장, 장식용 상태 점, 지어낸 사진 크레딧, `<div>` 로 그린 가짜 제품 UI

구글 제미나이 팀이 자기 모델의 버릇을 이렇게 구체적으로 적어 둔 것이 흥미롭다. README 는 같은 저장소의 `gemini-frontend-design` 스킬에 대해 "모델마다 고유한 디자인 버릇이 있다"고 쓴다.

## 6. 한계와 주의할 점

- **성능 수치가 없다.** README 는 이 스킬을 "광범위하게 테스트했다"고만 쓴다. 성공률 같은 수치는 내지 않았다. 같은 README 가 `gemini-frontend-design` 에 대해 내놓은 "스킬 없는 경우보다 67%, 서드파티 스킬보다 75% 선호"는 **벤더 자체 평가**다. 평가 방법과 데이터가 공개되지 않아 재현할 수 없다. 이 스킬을 다른 에이전트나 다른 이미지 모델과 비교한 중립적인 평가도 찾지 못했다.
- **공식 지원 제품이 아니다.** README 에 그렇게 적혀 있다. 구글의 오픈소스 취약점 보상 프로그램 대상도 아니다.
- **나온 지 며칠 된 코드다.** 스킬은 2026-12-08 커밋 하나로 들어왔다. 실사용 피드백이 쌓이기 전이다.
- **비용과 시간.** 4K 이미지를 여러 장 생성하고, 동시 호출은 2개 이하로 제한하라고 한다. 지침과 스크립트는 레이트리밋과 타임아웃에 대비해 재시도하고(백오프 0·2·5·10초), 요청 타임아웃을 300초로 잡는다. 빠르게 만드는 도구라기보다 _시간을 들여 제대로 만드는 절차_ 에 가깝다.
- **이미지 출처.** 사용자가 준 무드보드 이미지는 `--ref` 로 넘기지 말라고 한다. 대신 한 문장짜리 "스타일 앵커"로 요약해서 쓰게 한다. 저작권을 의식한 설계다.

## 정리

소개글은 "API 키만 있으면 멋진 사이트가 나온다"였다. 코드를 읽고 내린 평가는 이렇다. nano-banana-parallax 는 Nano Banana 3 의 투명 배경 기능을 써서 2.5D 레이어 사이트를 만드는 _작업 지침_ 이고, 그 지침의 무게중심은 생성보다 **검증**에 있다. 에이전트가 사람 없이 "글자가 읽히는가"를 픽셀로 확인하고 고치게 만든 점이 이 저장소에서 가져갈 만한 설계다. 웹이 아닌 다른 영역에서 에이전트 루프를 만들 때도 같은 질문을 던져 볼 만하다. _기계가 판정할 수 있는 실패는 무엇이고, 사람이 봐야 하는 실패는 무엇인가._

## References

1. Google Gemini, [`google-gemini/demolab`](https://github.com/google-gemini/demolab), Apache-2.0. 커밋 `482f4ef`(2026-12-08) 기준으로 `skills/nano-banana-parallax/SKILL.md`, `scripts/layer_pipeline.mjs`, `scripts/qa_capture.mjs`, `references/prompt-recipes.md`, `README.md` 를 직접 읽음.
2. Google, [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), 2026-12-08.
3. Google AI for Developers, [Nano Banana image generation — Gemini API](https://aistudio.google.com/docs/image-generation) (네이티브 알파 투명도, `response_format.background`).
4. Google AI for Developers, [Gemini Nano Banana 3 모델 페이지](https://aistudio.google.com/docs/models/gemini-nano-banana-3).
5. Google Cloud Blog, [Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3), 2026-12-08 (SynthID·C2PA, Interactions API 파라미터).
6. Google Cloud Documentation, [Generate transparent images and layers with Gemini](https://docs.cloud.google.com/gemini/platform/models/capabilities/transparent-images).
7. Agent Skills, [Agent Skills Overview](https://agentskills.io/).
8. W3C, [Understanding Success Criterion 1.4.3: Contrast (Minimum) — WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html).
