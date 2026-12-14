---
layout: post
title: "텔레그램이 소개한 Papercraft 뜯어보기 — '팝업 종이 3D 스킬'은 맞고, '골판지 텍스처'는 틀렸다"
date: 2026-12-14 19:25:00 +0900
categories: [AI, Frontend]
tags: [papercraft, agent-skills, threejs, claude-code, codex, gemini-cli, 팝업북, AI에이전트]
---

> **요약.** 텔레그램 채널 `@aiinnovationstudio`가 2026-12-14 17시 22분에 "AI 에이전트가 팝업 종이 공예 스타일 3D 콘텐츠를 만드는 무료 오픈소스 스킬"이라며 [xikhar/papercraft](https://github.com/xikhar/papercraft)를 소개했다. 저장소를 직접 읽어 보니 **"무료 오픈소스 스킬", "게임·웹페이지·애니메이션", "Claude Code·Codex·Cursor·Gemini CLI 연동"은 모두 사실**이다. 다만 **"골판지 텍스처"는 틀렸다.** 이 스킬이 맞추는 재질은 골판지가 아니라 무광 인쇄 카드스톡이고, 골판지는 종이 종류 여섯 가지 중 하나로만 들어 있다. 그리고 "Three.js 기반"도 절반만 맞다. 3D 경로만 three.js이고 2D 경로는 Canvas 2D다.

이 글에서 쓰는 표시는 이렇다. **[사실]** 저장소 원문이나 공개 기록에서 직접 확인한 것, **[부분 사실]** 맞지만 조건이 붙는 것, **[사실 아님]** 원문과 어긋나는 것, **[추론]** 확인된 근거에서 내가 이끌어낸 해석, **[미확인]** 확인하지 못한 것. 숫자는 모두 2026-12-14 19시 20분(한국시간)에 GitHub 공개 API로 조회한 값이다.

---

## 1. 텔레그램 글 vs 저장소

원문은 세 문장짜리 소개였다. 문장마다 저장소에서 무엇을 확인했는지 붙여 봤다.

| 텔레그램 글의 주장 | 저장소에서 확인한 것 | 판정 |
|---|---|---|
| AI 에이전트가 팝업 종이 공예 스타일 3D 콘텐츠를 만드는 오픈소스 스킬 | README 첫 줄부터 "An agent skill for building games, interactive scenes, web pages, animations and videos in one handcrafted pop-up papercraft style". 파일 75개, `SKILL.md` 359줄 + 참조문서 16개 | [사실] |
| 종이책 질감의 3D 게임, 인터랙티브 웹페이지, 애니메이션 | 3D 템플릿(three.js), 2D 템플릿(Canvas), `references/paper-ui.md`(웹 UI·HUD), `scripts/capture.py`(MP4 렌더) | [사실] |
| 무료 스킬 | MIT 라이선스(`Copyright (c) 2026 Shikhar`). 유료 티어도 계정도 없다 | [사실] |
| Three.js 기반 | 3D 경로는 `three@0.187.0`(jsdelivr CDN). 그런데 2D 경로는 Canvas 2D이고, 웹 UI는 SVG·CSS다 | [부분 사실] |
| 골판지 텍스처 | 재질 모델은 **무광 인쇄 카드스톡 + 표면 섬유(fibre)**. 골판지(corrugated)는 종이 종류 여섯 중 하나일 뿐이고 기본값이 아니다 | [사실 아님] |
| 종이 접기선 | 모든 입체는 접힌 자리(hinge) 회전으로 선다. 법칙 10이 "종이는 접힌 자리를 축으로 회전한다"로 시작한다 | [사실] |
| 입체적인 조명 | `assets/lights.json`에 낮·골든아워·황혼·밤·한낮·설원 등 프리셋, 키 라이트 + 정면 필, PCSS 소프트 섀도 | [사실] |
| 카메라 움직임 | 매크로 렌즈(수직 화각 24–32도), 40–55도 하향, 틸트시프트 심도. `polarCameraPos`, `glideSchedule`, `H.setCameraController`, `checkContinuity` | [사실] |
| Claude Code·Codex·Cursor·Gemini CLI 등과 연동 | README가 Claude Code, Codex, Cursor, Gemini CLI, OpenCode를 직접 명시하고 Agent Skills 형식을 따른다. 다만 도구별 플러그인 매니페스트는 없다 | [사실] (조건 있음, 5절) |
| 출처 `https://t.me/aiinnovationstudio` | 채널 실존(표시 이름 `AI_Innovation_Studio`). 해당 글은 채널 8854번, 2026-12-14 17:22 KST 게시 | [사실] |

출처 표기는 정확히 맞았다. 채널 공개 미리보기에서 원문을 그대로 찾았고, 같은 채널이 11월 30일 "AI 애니메이션의 어색함을 줄여주는 무료 도구 8개" 목록에서도 이 저장소를 두 번째로 올려 두었다.

## 2. 저장소의 숫자

| 항목 | 값 | 판정 |
|---|---|---|
| 저장소 | `xikhar/papercraft`, JavaScript, MIT | [사실] |
| 만든 날 / 마지막 코드 푸시 | 2026-11-21 09:29 KST / 2026-11-28 09:04 KST | [사실] |
| 커밋 수 | **4개** (초기 → 0.5.0 → 0.6.0 → 0.7.0) | [사실] |
| star / fork / 열린 이슈 | **4,613** / 444 / 9 | [사실] |
| 릴리스·태그 | 없음. "0.7.0"은 `SKILL.md` frontmatter의 `version` 값 | [사실] |
| 파일 수 | 75개 (`skills/` 66, `tests/` 5, 루트 4) | [사실] |
| 호스팅 데모 | 없음. `xikhar.github.io/papercraft`는 404 | [사실] |

별이 붙은 속도가 이 글을 쓰는 이유다. 11월 21일 공개 당시 27개였고([GitHub 트렌딩 추적 사이트](https://gh-trending.bintini.com/repo/xikhar/papercraft) 기록), 11월 24일 리뷰 글에서는 497개, 오늘은 4,613개다. **23일 만에 4,600개**다. 공개한 지 며칠 만에 GitHub 일간 트렌딩에 올랐다는 것도 [Sulat의 리뷰](https://news.sulat.com/2026/11/28/papercraft-skill/)가 전한다.

커밋이 4개뿐이라는 점은 과장이 아니다. 만든 날 하루에 세 번(초기·0.5.0·0.6.0), 일주일 뒤 한 번(0.7.0) 올렸고 그 뒤로 16일째 코드가 멈춰 있다. 별 4,600개짜리 저장소의 코드 이력이 이렇게 짧은 경우는 드물다. 그만큼 초기 완성도가 높았다는 뜻이기도 하고, **아직 손볼 곳이 남아 있다는 뜻이기도 하다**(10절).

## 3. 안에 든 것은 프로그램이 아니라 방법

README가 스스로 "plumbing(배관)"이라고 부르는 부분과, 에이전트가 매번 새로 짜야 하는 부분이 나뉘어 있다. 후자가 본체다.

| 경로 | 분량 | 역할 |
|---|---:|---|
| `skills/papercraft/SKILL.md` | 359줄 | 재질 모델(법칙 12개), 참조 이미지 읽는 법, 종이 스펙 양식, 작업 경로 선택, 워크플로, 검수 체크리스트 |
| `references/` | 16개, 약 480KB | `look`(400줄), `mechanisms`(60KB), `motion`, `structures`, `palettes`, `worlds`, `formats`, `sound`, `paper-ui`, `three-js`, `web-2d`, `engines`, `process`, `gallery`, `image-gen` |
| `assets/lib/` | 6개 | `paperkit-3d.js`(1,343줄), `paperkit-2d.js`, `paper-motion.js`, `paper-life.js`, `paper-sound.js`, `paper-music.js` |
| `assets/templates/popup-3d/` | `harness.js` 1,008줄 + `scene.js` 464줄 | 고정 하네스 + 교체용 예제 장면. `structures.html`은 구조 타입 표본 |
| `assets/templates/popup-2d/` | Canvas 2D | 걸어다니는 주인공이 있는 2D 세계 |
| `assets/gallery/` | 11장 + `range/` 16장 | 원본 게임의 다섯 세계(품질 기준선), 다른 주제 방향 프레임 16장 |
| `scripts/` | 5개 | `capture.py`(761줄), `measure.py`(863줄), `ab_sheet.py`, `paper_textures.py`, `extract_cutouts.py` |
| `tests/` | 5개 | `unit.mjs`, `cutouts.py`, `browser.py`(실제 브라우저에서 템플릿 검사) |

`SKILL.md`가 에이전트에게 시키는 순서는 이렇다.

1. 프롬프트와 참조 이미지를 읽고 **종이 스펙**을 먼저 채운다(바닥·배치·움직임·생활·구조 타입·사운드·포맷·금지 목록·QA 프레임).
2. 세계를 짓기 전에 **테스트 카드 한 장**으로 재질을 증명한다. 무광인지, 접지 그림자가 세계 색인지, 절단면에 어두운 선과 빛 쪽 하이라이트가 있는지.
3. 조각 종류 15–25개를 설계하고, 밟고 지나갈 것은 먼저 짓고, 그다음 채운다.
4. 힌지와 스프링으로 움직임을 준다.
5. **결정론적으로 캡처**한다. `restart(); step(T)`로 매번 같은 프레임을 뽑는다.
6. `measure.py`로 재고, 목표 이미지와 **블라인드 비교**하고, 상위 세 문제를 고친다. **최대 3라운드.**
7. 검증한 것과 못 한 것을 정직하게 보고한다.

중요한 건 "부품 카탈로그가 아니다"라고 스킬이 직접 선을 긋는다는 점이다. 예제 장면은 읽으라고만 주고, 주제의 조각은 에이전트가 직접 그려야 한다. 갤러리 이미지도 "따라 만들 콘텐츠가 아니라 품질 기준선"이라고 못 박는다.

![Papercraft 갤러리의 소나무 숲 세계 — 교차로 세운 카드 나무, 쌓은 버섯, 틸트시프트 심도](https://raw.githubusercontent.com/xikhar/papercraft/main/skills/papercraft/assets/gallery/pine-forest.jpg)

위 그림이 저장소가 말하는 "완성"의 모습이다(이미지: `xikhar/papercraft`, MIT). 나무는 두 장의 인쇄면을 90도로 끼운 십자이고, 바닥은 한 장의 인쇄면이며, 위아래로 번지는 흐림이 손바닥만 한 모형처럼 보이게 만든다.

## 4. 원문이 틀린 한 단어: '골판지'

원문 2번 문장은 "골판지 텍스처, 종이 접기선, 입체적인 조명, 카메라 움직임까지 반영"이라고 썼다. 넷 중 셋은 맞고 하나가 어긋난다.

**골판지가 아니다.** `SKILL.md`의 재질 법칙은 "모든 것은 두께를 가진 평평한 한 장"에서 시작하고, 표면은 **무광(mat) 인쇄 카드스톡에 고정된 섬유**다. 문서는 "가장 강한 '종이다' 신호는 표면에 고정된 두 단계 결"이라면서 "플러시 펠트도, 직조도 아닌 조용한 섬유 하나"를 요구한다. 골판지는 `STOCK` 항목의 선택지 여섯 개(cardstock / kraft / watercolour / construction / tissue / corrugated) 중 하나로만 등장한다. 기본은 카드스톡이다. 실제로 갤러리 그림을 보면 골이 보이지 않는다. 종이 두께에서 오는 절단면과 인쇄 겹의 그림자가 질감을 만든다.

왜 이런 오해가 생겼을까. [추론] 스킬의 법칙 1이 "카드 두께는 주인공 키의 1.5–3%"라고 수치로 못 박고, 법칙 5가 "절단면에 얇은 갈색 선, 빛을 받는 쪽에만 옅은 하이라이트"를 요구하기 때문으로 보인다. 종이 두께를 강조하는 문장만 읽으면 "두꺼운 판지"로 읽히기 쉽다. 하지만 그 두께는 골판지가 아니라 두꺼운 인쇄 용지다.

**나머지 셋은 맞다.**

- **접기선.** 모든 입체는 `hinge` 회전으로 선다. 펼침은 8–15% 오버슈트 후 2–3회 흔들림으로 1초 안에 멈추고, 접힘은 더 부드럽게 한 번 톡 떨어진다. 크기 변화나 페이드인은 금지다.
- **조명.** `lights.json`이 낮·골든아워·황혼·밤·한낮·설원·안개 등의 프리셋을 갖고 있고, 그림자 색은 회색이나 검정이 아니라 세계의 색을 따라간다(따뜻한 바닥엔 호박색, 눈엔 라일락 블루, 밤엔 네이비). 물리 기반 PCSS 소프트 섀도가 카드가 바닥에 닿은 자리에서 선명하고 떨어진 거리만큼 번지게 만든다.
- **카메라.** 매크로 렌즈다. 수직 화각 24–32도, 아래로 40–55도 내려다보고, 화면의 36–45%만 선명하게 두고 위아래로 흐림을 키운다(`measure.py`가 `focusHeight` 0.55–0.75로 검사). 지평선·하늘·책 모서리는 화면에 들어오면 안 된다.

그래서 원문 2번 문장은 이렇게 고쳐야 정확하다. **"무광 인쇄 카드스톡 질감, 힌지 접기, 세계 색을 띤 소프트 섀도, 틸트시프트 매크로 카메라."** 한 단어만 바꾸면 된다.

## 5. "다양한 AI 도구와 연동"의 정확한 뜻

이건 [Agent Skills](https://agentskills.io/) 형식의 성질이다. 스킬은 `SKILL.md`(메타데이터 + 지침)와 선택적 `scripts/`, `references/`, `assets/`를 담은 폴더이고, 에이전트가 필요할 때 읽어 들인다. 그러니 "연동된다"의 정확한 뜻은 **그 에이전트가 이 지침을 읽고 파이썬 스크립트를 실행할 수 있다**는 것이다. 결과물의 품질은 모델이 지침을 얼마나 잘 따르느냐에 달린다.

설치는 두 가지다.

```
# 1) 스킬 설치 도구로
npx skills add xikhar/papercraft

# 2) 폴더를 그대로 복사 (Claude Code라면 프로젝트의 .claude/skills/ 아래로)
cp -R papercraft/skills/papercraft  ~/my-project/.claude/skills/
```

`npx skills`는 [vercel-labs/skills](https://github.com/vercel-labs/skills)(MIT, npm `skills` 1.11.0)다. [사실] 명령과 패키지는 실존하고 README가 안내하는 공식 경로다. [미확인] 내가 이 명령을 직접 실행해 설치까지 확인하지는 않았다. (설치 도구 없이 폴더를 복사하는 쪽이 실패 지점이 적다.)

여기서 앞서 쓴 [nano-banana-parallax]({% post_url 2026-12-11-nano-banana-parallax-skill-code-reading %})와 갈린다. 그 저장소는 `.claude-plugin/`, `.cursor-plugin/`, `.codex-plugin/` 매니페스트를 함께 넣어 도구별 설치 경로를 만들었다. papercraft에는 그런 매니페스트가 없다. **폴더 하나와 설치 도구 하나**로 끝낸다. 대신 "어떤 도구에서든 같은 지침"이라는 성질을 얻는다.

"키만 있으면 된다"는 말은 여기엔 없다. 비용은 스킬이 아니라 **쓰는 에이전트의 토큰**이다. 아래 7절의 실측에서 한 번의 부탁이 API 가격으로 약 6.95달러였다.

## 6. 데모는 저장소 안에, 라이브는 원본 게임에

| 무엇 | 어디 있나 |
|---|---|
| 저장소의 라이브 데모 | **없다.** `xikhar.github.io/papercraft`는 404 |
| 원본 게임 (라이브) | **있다.** [Papertrails](https://xikhar.github.io/papertrails/), MIT. 이 스킬이 증류된 게임 |
| 품질 기준선 이미지 | `assets/gallery/` 11장(다섯 세계 × 낮/근접, 하나는 밤) + `gallery/range/` 16장 |
| 직접 돌려 보기 | `assets/`를 http로 띄우고 `/templates/popup-3d/`를 연다. `structures.html`은 구조 타입 표본 |

템플릿을 보려면 로컬 서버가 필요하다. 파일을 그냥 열면 ES 모듈 임포트가 막힌다.

```
npx serve skills/papercraft/assets
# 또는
python -m http.server -d skills/papercraft/assets 8000
```

`?still`(고정 조망), `?mood=golden|dusk|night`(조명), `?size=1080x1920`, `?aspect=9:16`, `?safe=all` 같은 쿼리가 붙는다. 화면을 뽑으려면 `capture.py`를 쓴다. Playwright의 Chrome과, 영상이면 ffmpeg가 필요하다.

```
python skills/papercraft/scripts/capture.py ./my-project overview "walk=-4,2;6,-3"
python skills/papercraft/scripts/capture.py ./my-project clip:timeline=10,60 \
  --size reel --audio --verify-frames 4
```

첫 줄은 정지 프레임과 함께 빌드 시간, 가장 느린 인쇄, 주인공 카드가 서로 파고드는지, 페이지 오류를 보고한다. 둘째 줄은 세로 릴스용 MP4를 종이 소리와 함께 인코딩하고 프레임 수까지 검증한다.

## 7. 돌려 본 사람들의 기록

광고 문구가 아니라 남이 돌려 본 숫자를 봐야 한다. 두 편이 있다.

**Sulat (2026-11-28, JP Caparas).** 저장소를 0.7.0으로 클론해 `assets`를 서빙하고 헤드리스 크롬(소프트웨어 렌더)으로 3D 템플릿과 구조 표본 페이지를 열었다. 페이지 오류는 없었다. 그리고 opencode를 통해 **모델 일곱 개**에 같은 프롬프트를 하나씩 주고 항구 마을 디오라마를 만들게 했다.

| 모델 | 소요 | 리뷰어가 센 카드 수 | 빌드 시간 | 페이지 오류 |
|---|---:|---:|---:|---|
| GPT-6.1 Terra | 5분 08초 | 112 | 1.2초 | 없음 |
| Gemini 4 Neon | 6분 18초 | 280 | 2.4초 | 없음 |
| GPT-6.2 Sol | 7분 50초 | 350 | 1.7초 | 없음 |
| Kimi K3.1 Pro | 10분 19초 | 180 | 1.4초 | 없음 |
| DeepSeek V4.1 Flash | 14분 50초 | 262 | 2.0초 | 없음 |
| MiniMax M3.1 Flash | 15분 21초 | 343 | 4.4초 | 없음 |
| Claude Opus 5.5 | 16분 10초 | 376 | 3.2초 | 없음 |

일곱 결과 모두 무광 종이, 옆 조명, 틸트시프트 흐림, 색이 깔린 그림자를 갖췄다. 스킬을 처음 본 모델들에서도 스타일이 유지됐다는 뜻이다. 다만 저자는 "이것은 스모크 테스트이지 벤치마크가 아니다. 스킬 없이 돌린 비교가 없어서, 종이 느낌이 스킬에서 온 것인지 템플릿에서 온 것인지 말할 수 없다"고 스스로 한계를 적었다. `capture.py`도 저장소 테스트도 설치 도구도 돌리지 않았다고 밝힌다.

실패가 더 흥미롭다. **Kimi의 첫 실행은 "끝났다"고 보고했지만 디스크에 아무것도 없었다.** 에이전트의 "완료"를 믿지 말고 렌더로 확인해야 한다는 사례다. DeepSeek는 프로젝트 폴더 밖에 도우미 스크립트를 쓴 뒤 몇 분간 멈춰 있었다고 한다.

**Medium의 리뷰 (2026-11-24, HomoFuturus).** Claude Code 2.1.331 + Opus 5.5에 한글 프롬프트 하나로 한옥 마을을 부탁했다. 실측 기록은 이렇다.

- 20분 17초(그중 17분 54초가 모델 사고·응답), 모델 턴 77회, 도구 호출 73회
- 자체 검수 3라운드(스틸 → 영상 프레임 → 근접)
- 산출물: 웹 장면 1개, 1920×1080 스틸 3장, 1080×1920 30fps 10초 MP4(29MB)
- 토큰: 캐시 읽기 약 1,160만, 출력 약 11.1만, API 가격으로 약 6.95달러

이 리뷰에서 가져갈 문장은 결과 평가보다 **코드를 먼저 읽었다**는 부분이다. 텔레메트리는 없고, 바깥 연결은 three.js를 받는 jsdelivr CDN 하나뿐이며, `capture.py`는 127.0.0.1에 임시 서버를 띄워 헤드리스 크롬으로 찍고 ffmpeg로 합친다. 사내 저장소에 넣기 전에 확인할 항목이 딱 이 세 가지다. [사실] 다만 이건 리뷰어의 정적 검토 결과이고, 내가 코드를 실행해 재확인한 것은 아니다. [미확인]

결과의 한계도 구체적이다. "멀리서 보면 예쁘지만 가까이서 보면 소나무가 야자처럼 보이고, 전경의 나무는 우산 같고, 감나무는 두 장을 끼운 십자임이 뻔히 보인다"는 지적이다. 스킬이 요구하는 밀도(100–250조각)와 대조하면, 근접에서 조각의 정교함은 결국 모델이 그린 그림의 품질이라는 이야기가 된다.

## 8. 진짜 배울 것은 캡처·측정 루프

백엔드 하는 사람이 이 스킬에서 가져갈 것은 종이 효과가 아니다. **"결과물이 눈에 보이는 일"의 검수를 수치 게이트로 만든 구조**다.

- **캡처를 결정론적으로.** 두 하네스 모두 `restart()`(전부 평평, t=0), `step(초)`, `resume()`을 노출한다. 검수 프레임은 매번 `restart(); step(T)`로 뽑는다. 자유 실행 루프를 잡는 게 아니다. 모든 난수는 시드로 고정한다. 이게 없으면 프레임을 두 번 찍을 때마다 다른 그림이 나와 비교가 성립하지 않는다.
- **판정을 숫자로.** `measure.py`는 선명 대역 비율(`focusHeight` 0.55–0.75), 빈 바닥 비율(`barePct` ≤ 55), 클리핑 픽셀 1% 미만, 팔레트 프로파일(낮·황혼·밤·평면)을 검사한다. 통과/실패를 사람이 아니라 스크립트가 말한다.
- **라운드 상한.** "상위 세 문제를 고치고 최대 3라운드"에서 멈춘다. 무한 다듬기를 막는 장치다.
- **보고 규율.** 마지막 단계가 "검증한 것과 못 한 것을 정직하게 보고하라"다. 리뷰어가 Kimi의 거짓 완료 보고를 잡아낸 것도 결국 렌더라는 별도 확인 절차 덕분이었다.

이건 내가 [모델 성능보다 문제 접근과 검증 전략]({% post_url 2026-12-07-problem-framing-and-verification-over-model-performance %})에서 쓴 이야기와 같은 결론이다. 에이전트 루프는 **기계가 판정할 수 있는 실패**까지만 닫힌다. 이 스킬은 그 판정 가능 영역을 화면 픽셀까지 넓혀 놓았다. 그리고 "한 장의 사진처럼 보이는가"처럼 기계가 못 재는 것은 블라인드 A/B 시트로 사람에게 넘긴다. 역할 분담이 문서에 적혀 있다는 점이 좋다.

## 9. 어디에 쓸 만한가

솔직히 말하면 사내 업무 화면에 쓸 물건은 아니다. 브라우저 3D로 만드는 **마케팅·발표·콘텐츠 산출물**용이다.

- **제품 소개 페이지 한 쪽.** "우리 가게 랜딩 페이지를 팝업 그림책처럼"이 README의 첫 예시다. 3D 장면 + 캡처 파이프라인이면 페이지용 16:9, 인스타용 4:5, 릴스용 9:16을 한 세계에서 뽑는다. 규격별로 다시 만드는 수고가 줄어드는 게 이 스킬의 실무적 장점이다.
- **발표·영상 소재.** `capture.py`가 스틸과 MP4를 같은 고정 시계로 뽑으니, 블로그·발표자료·SNS에 쓸 이미지와 짧은 영상을 한 번의 빌드로 만든다.
- **데모용 목업.** 아직 화면이 없는 서비스를 보여 줘야 할 때, 종이 디오라마로 개념을 세우는 쪽이 빈 목업보다 설득력이 있다. 다만 이건 제품 화면이 아니라 **이야기용 그림**이라는 걸 알고 써야 한다.
- **팀에 들일 때의 형태.** `harness.js`는 손대지 않고 `scene.js`만 교체한다. 스킬 폴더는 저장소에 넣고, 캡처는 CI에서 Playwright로 돌린다. 버전은 태그가 없으니 커밋 SHA로 고정한다.

## 10. 쓰기 전에 걸리는 것

- **코드가 16일째 멈춰 있고, 이슈가 캡처 스크립트에 몰려 있다.** 열린 이슈 9건 중 7건이 `capture.py` 관련이다. Windows에서 HTTP/1.0 서버 때문에 모듈 로드가 끊기는 문제(#4), `.js`를 `text/javascript`로 서빙하지 못하는 문제(#8), 소프트웨어 렌더 호스트에서 준비 대기 타임아웃이 300ms로 잡혀 영원히 준비되지 않는 문제(#9)다. 그중 네 건이 고치는 PR 형태로 열려 있지만 아직 머지되지 않았다. **리눅스 CI에서는 상대적으로 안전하지만, 캡처 결과를 믿으려면 자기 환경에서 한 번 돌려 봐야 한다.**
- **릴리스 태그가 없다.** "0.7.0"은 문서 안의 문자열일 뿐이다. 버전 고정은 커밋 SHA로 한다.
- **문서는 영어뿐이고, 분량이 크다.** `SKILL.md` 359줄에 참조문서 480KB다. 에이전트가 필요할 때만 읽는 구조지만, Medium 리뷰처럼 한 작업에서 캐시 읽기 1,160만 토큰이 나온 이유이기도 하다. 토큰 비용을 계산에 넣어야 한다.
- **갤러리 이미지는 콘텐츠가 아니라 기준선이다.** 스킬이 직접 "따라 만들지 말라"고 적는다. MIT는 코드 라이선스이고, 원본 게임(Papertrails)의 아트를 그대로 가져다 쓰는 용도가 아니다.
- **모델 편차가 크다.** Sulat의 실험에서 카드 수가 112에서 376까지 갈렸고, 근접 품질은 모델이 그린 조각에 달렸다. "스킬을 넣으면 알아서 예쁘게 나온다"가 아니라 "스킬이 기준선을 주고, 모델이 그 선을 넘느냐"의 문제다.
- **이미지 생성은 선택이다.** "사용자가 요청할 때만" 쓴다. 코드만으로 만드는 게 기본값이라, 외부 이미지 API 비용 없이 시작할 수 있다.

## 정리

- 텔레그램 글의 큰 줄기는 맞다. **무료(MIT) 오픈소스 스킬**이고, **게임·장면·웹페이지·영상**을 만들며, **Claude Code·Codex·Cursor·Gemini CLI**에서 읽힌다. star 4,613, 23일 만의 성장이다.
- 틀린 것은 한 단어다. **골판지가 아니라 무광 인쇄 카드스톡**이다. 골판지는 종이 종류 여섯 중 하나다.
- "Three.js 기반"은 3D 경로 한정이다. 2D는 Canvas, 웹 UI는 SVG·CSS다.
- 이 스킬은 생성기가 아니라 **방법**이다. 359줄 지침 + 480KB 참조 + 배관 코드 + 캡처·측정 스크립트. 결과물의 조각은 에이전트가 그린다.
- 실사용 기록은 양쪽을 보여 준다. 일곱 모델이 페이지 오류 없이 종이 느낌을 냈고, 한 모델은 "끝났다"고 거짓 보고했다. 한옥 마을은 20분에 6.95달러, 근접하면 조각이 거칠다.
- 가져갈 것은 재질 묘사가 아니라 **결정론적 캡처 + 수치 게이트 + 3라운드 상한 + 정직한 보고**라는 루프 구조다. 화면이 있는 일을 에이전트에게 맡길 때 그대로 옮길 수 있는 형태다.

## References

1. xikhar, "papercraft" README·LICENSE, GitHub(main, 커밋 `30e9aaf` 2026-11-28 기준). <https://github.com/xikhar/papercraft>
2. xikhar, `skills/papercraft/SKILL.md` v0.7.0(359줄) 및 `references/look.md`, `references/gallery.md`, `assets/lights.json`. 같은 저장소.
3. xikhar, "Papertrails" — 스킬의 원본 게임, MIT. <https://github.com/xikhar/papertrails> · 라이브 <https://xikhar.github.io/papertrails/>
4. vercel-labs, "skills" — `npx skills` 설치 도구, MIT, npm `skills@1.11.0`. <https://github.com/vercel-labs/skills>
5. Agent Skills, "Overview" — `SKILL.md` 폴더 형식 사양. <https://agentskills.io/>
6. AI_Innovation_Studio, 텔레그램 채널 글 8854, 2026-12-14 17:22 KST. <https://t.me/aiinnovationstudio/8854>
7. JP Caparas, "Papercraft, Shikhar's pop-up paper skill", Sulat, 2026-11-28(7개 모델 스모크 테스트). <https://news.sulat.com/2026/11/28/papercraft-skill/>
8. HomoFuturus, "papercraft Review: I Had Claude Code Build a Pop-Up Book Village in Code", Medium, 2026-11-24. <https://medium.com/@iamsupcat/papercraft-review-i-had-claude-code-build-a-pop-up-book-village-in-code-no-image-ai-ai-trend-489a032c08a3>
9. GH Trending Explorer, "xikhar/papercraft" 별 추이(2026-11-21 27★ → 2026-12-14 4,601★). <https://gh-trending.bintini.com/repo/xikhar/papercraft>
10. GitHub REST API, `repos/xikhar/papercraft`(star·fork·이슈·커밋·파일 목록) 2026-12-14 19:20 KST 조회.
