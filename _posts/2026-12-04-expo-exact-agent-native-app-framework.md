---
layout: post
title: "Expo Exact 해부 — 에이전트가 직접 빌드·조작·검증하는 Rust 앱 프레임워크"
date: 2026-12-04 11:37:49 +0900
categories: [AI, Frontend]
tags: [expo, exact, rust, agent-native, cross-platform, contract, ios, react-native]
---

React Native 툴체인 Expo 를 만든 회사에서 완전히 다른 프레임워크가 나왔다. [expo/exact](https://github.com/expo/exact) 다. 2026-11-09 Expo 공동창업자이자 CEO 인 Charlie Cheever 가 직접 공개했고, 스스로 **"pre-alpha preview"** 라고 불렀다 ([Cheever, *A preview of Exact*](https://ccheever.expo.app/)).

한 줄 요약은 이렇다. **UI 는 에이전트용으로 새로 설계한 언어 Contract 로 쓰고, Rust 런타임이 그것을 플랫폼마다 진짜 네이티브 UI 로 그린다.** 코딩 에이전트는 명령 10개짜리 드라이버 하나로 모든 플랫폼의 앱을 조작하고 검증한다.

> **근거 범위:** 이 글은 공식 README·문서와 Cheever 본인의 발표 글만 근거로 썼다. 직접 빌드해 보지 않았다. 본문의 성능 수치는 전부 **Expo 측이 주장한 값**이다. 이를 재현한 중립 제3자 측정은 찾지 못했다.

## 1. 저장소 현황 (2026-12-04 GitHub API 조회)

| 항목 | 값 |
| --- | --- |
| 언어 / 라이선스 | Rust / MIT |
| 저장소 생성 | 2026-11-02 (공개 발표 11-09) |
| 별 / 포크 | 약 5,800 / 196 |
| 태그 릴리스 | **없음** — 체크아웃해서 직접 빌드 |
| 최다 커밋 | ccheever 3,893 · ide(James Ide) 740 · ide-agent 165 |

README 첫머리에 경고가 박혀 있다. *"Exact 는 1.0 이전이고 매일 바뀐다. 패키지 릴리스도, API 안정성 보장도, 하위 호환 계층도 없다."*

기여자 목록에 `ide-agent` 같은 **에이전트 계정**이 있다. 그리고 저장소 루트에 `CLAUDE.md`·`AGENTS.md`·`.claude/` 가 있다. 만드는 과정 자체가 에이전트 중심이라는 뜻이다.

## 2. "cross-platform" 이 아니라 "all-platform"

README 는 Exact 가 cross-platform 프레임워크가 **아니라고** 선을 긋는다. cross-platform 도구는 최소공통분모를 맞추느라 각 플랫폼의 강점을 버린다는 것이다. Exact 는 반대로 *"각 플랫폼에서 그 플랫폼 방식대로 훌륭하게"* 만들고, 여러 플랫폼 지원은 그 **부수효과**일 뿐이라고 말한다.

| 플랫폼 | 상태 (README) | 렌더링 방식 |
| --- | --- | --- |
| Web | 동작 | 브라우저 DOM, 약 20 KB 런타임 (레이아웃 엔진 미탑재) |
| iOS | 동작 (시뮬레이터·실기기) | UIKit 뷰·네이티브 컨트롤·시스템 바 |
| macOS | 동작 | AppKit (SwiftUI 아님) |
| Linux | 동작 | 자체 painter 로 Wayland / DRM·KMS / headless 렌더 |
| Android | 동작 (Material 3 마감 중) | HWUI `RenderNode` 캔버스 + 네이티브 `EditText`·다이얼로그 |
| Windows | 초기 | DirectX 11 `ink` 또는 CPU painter |

tvOS·watchOS·Android TV·터미널 호스트도 저장소에 들어 있다. Cheever 는 성숙도를 iOS > Web·macOS > Android·Windows·Linux 순이라고 직접 밝혔다.

기준은 명확하다. 고유한 UI 관례가 강한 iOS·macOS·웹에서는 **진짜 플랫폼 컨트롤**을 쓴다. 표준이 약한 Linux·Windows 에서는 직접 그린다. README 가 내건 테스트 문장은 이렇다. *"그 플랫폼을 아는 사람이 눈치챌까?"* 색·글자 크기·컨트롤 모양을 지정하지 않으면 각 호스트가 자기 네이티브 모양으로 그린다. 저장소의 `scripts/no-tells.mjs` 가 이 규칙을 강제한다.

## 3. Agent Native — 이 프레임워크의 핵심

다른 프레임워크는 AI 지원을 문서나 래퍼 스크립트로 *나중에 덧붙인다*. Exact 는 처음부터 에이전트 루프에 맞춰 설계했다고 주장한다. 실체는 네 가지다.

### 3-1. 명령 10개짜리 단일 드라이버

`scripts/agent.mjs` 하나가 웹·macOS·iOS 시뮬레이터·실제 iPhone·Linux·Android·Windows 를 **같은 명령 10개**로 조작한다.

> `tree` · `screenshot` · `tap` · `type` · `state` · `layout` · `logs` · `clock` · `prefer` · `perf`

```bash
bun scripts/agent.mjs web tree "tap change-station" "type station-search Palo" \
  "clock +60000" state "screenshot out.png"
```

`web` 을 `macos`·`ios`·`android` 로 바꾸기만 하면 같은 시나리오가 다른 플랫폼에서 돈다. 플랫폼마다 Playwright·XCUITest·Espresso 를 따로 배울 필요가 없다는 것이 요점이다. 드라이버는 소스보다 오래된 빌드를 조작하려 하면 **거부**하고 재빌드 명령을 알려 준다. 에이전트가 낡은 바이너리를 보고 헛다리 짚는 흔한 사고를 막는 장치다.

### 3-2. 되감을 수 있는 결정적 시간

드라이버가 앱을 조작하는 모드에서는 **드라이버가 시계를 움직일 때만 시간이 흐른다** (`clock +60000`, `clock settle`). 에이전트와 테스트는 애니메이션이나 타이머를 기다리며 `sleep()` 하지 않는다.

Cheever 의 설명에 따르면 에이전트가 시계를 진행시킨 *다음* 결과를 읽는다. 그래서 스크린샷과 상태 읽기가 전환 애니메이션과 경합하지 않는다. 플레이키 테스트의 최대 원인인 타이밍 경합을 구조적으로 없앤 것이다. 모션도 `"screenshot film.png over 600 every 50"` 처럼 시계를 진행시키며 프레임을 모아 결정적으로 찍는다.

### 3-3. 명령 한 번으로 검증

`bun exact.mjs verify` 한 번이 다음을 한꺼번에 돌리고 구조화된 리포트 하나로 낸다.

- 빌드와 작성된 테스트 전체
- 라이트·다크 모드와 여러 화면 폭
- 접근성 트리
- dynamic-type 오버플로
- 스크롤 감각

### 3-4. 가르쳐 주는 컴파일러

Contract 컴파일러는 한 번 돌 때 서로 독립적인 오류를 **최대 20개**까지, 안정적인 ID 와 정확한 수정 제안을 붙여 보고한다.

```text
app.contract:4:5 [type-assign] `count` is `number`, cannot assign `string`
app.contract:7:23 [lower-unknown-attr] `text` has no attribute `size`; `size` is spelled `font-size` here, the web's name
```

Cheever 는 그 의도를 이렇게 설명한다. Contract 는 새 언어라 어떤 모델의 가중치에도 들어 있지 않다. 그러니 에이전트는 문법을 *추측*할 수밖에 없다. 긴 매뉴얼로 컨텍스트를 채우는 대신, **틀린 순간에 필요한 만큼만** 컴파일러가 가르쳐 준다. *"목표가 분명한 오류 메시지는 에이전트가 필요한 문서만 읽게 만드는 가장 싼 방법 중 하나"*라는 것이다.

## 4. Contract — 에이전트를 위해 일부러 제약한 UI 언어

Contract 는 Python 처럼 들여쓰기가 의미를 갖고, Rust 처럼 명시적이고 강하게 타입이 붙는다. React 가 하던 UI 기술과 Redux·TanStack Query 가 하던 상태·데이터 흐름 기술을 한 언어에 담는다. 가장 작은 앱은 다음과 같다.

```text
component App
  state count = 0
  action increment
    count = count + 1
  view
    button press=increment
      text `Count: ${count}`
```

색도, 폰트도, 크기도 지정하지 않았다. 그래서 iOS 에서는 UIKit 버튼으로, macOS 에서는 AppKit 버튼으로, 웹에서는 `<button>` 으로 그려진다.

핵심은 **일부러 막아 둔 것들**이다 (README *Guardrails*).

- **뷰에 JavaScript·I/O 금지.** 표현식은 순수해야 하고, 부수효과는 action 에서만 일어난다.
- **action 안에 루프·`await` 금지.** 목록은 키를 붙인 `for` 뷰에서, 변환은 `derive`·`fn` 에서, 비동기 작업은 데이터 소스에서 처리한다.
- **`fn` 은 단일 표현식이고 재귀가 없다.**
- **`style` 에 cascade 가 없다.** 인라인 속성이 항상 이긴다.

이렇게 막으면 프로그램 전체를 **정적으로 분석**할 수 있다. Cheever 는 React 에서 성능 문제를 일으키는 `useEffect`·재귀 루프 같은 위험 요소가 Contract 에는 *애초에 없다*고 쓴다. 분석이 가능하니 빌드 시점에 **첫 화면과 상수 데이터를 plan 에 미리 구워 넣을(bake)** 수 있다. 정적 HTML 생성을 네이티브 앱에 적용한 셈이다.

### UI 와 로직 사이에는 경계(data seam)가 하나만 있다

뷰는 데이터를 직접 바꾸지 않는다. 할 일 목록 예제를 보면 흐름은 이렇다.

1. action 이 타입이 붙은 *mutation* 을 `send` 한다.
2. `app.ts`(TypeScript) 또는 Rust 크레이트가 상태를 갱신하고, 검증된 shape 를 돌려준다.
3. `refreshes todos` 가 목록을 다시 읽는다.

로직 언어는 고를 수 있다.

- **TypeScript:** 네이티브에서는 미리 컴파일한 Hermes 바이트코드로, 웹에서는 브라우저 엔진으로 돈다.
- **Rust:** 네이티브로 돌거나 Wasm 으로 돌고, 실행 중 교체(live replacement)도 된다.
- **TS 도 Rust 도 없이:** HTTP/GraphQL 조회를 Contract 에 직접 선언할 수 있다. 그러면 네이티브 빌드에 **JS 엔진을 아예 링크하지 않는다**.

네트워크·파일·SQLite·카메라·비밀값 접근은 앱이 명시한 **grant** 로 막는다. 예를 들면 `export const grants = 'net.fetch https://api.example.com'` 이다.

## 5. 동작 구조

README 의 구조를 순서대로 옮기면 다음과 같다.

1. **Contract 컴파일러** (`contract/`): 문법 → 타입 → 분석 → lowering 의 4패스로 `.contract` 를 테이블과 바이트코드로 된 *plan* 으로 만든다.
2. **웹 타깃** (`host/web-js/`): plan 을 ES 모듈 하나로 미리 컴파일한다. 런타임은 약 20 KB 이고, 레이아웃·페인트는 브라우저가 직접 한다.
3. **러너·레이아웃 커널** (`runner/`, `kernel/`): 네이티브에서는 Rust VM 이 plan 을 실행한다. 레이아웃은 패치한 [Taffy](https://github.com/DioxusLabs/taffy)(CSS 기반 Rust 레이아웃 엔진)가 계산한다. 텍스트 측정은 Apple 에서 CoreText 가 맡는다.
4. **네이티브 호스트** (`host/`): Apple 에서는 Rust 정적 라이브러리가 AppKit·UIKit 프레젠터(`ExactKit`) 밑에 붙는다. Android 는 Rust 의 페인트 스트림을 HWUI `RenderNode` 에 다시 재생한다.

레이아웃을 CSS 기반으로 고른 것도 에이전트를 위한 선택이다. 모델이 이미 잘 아는 어휘(`flex`, `font-size` …)를 그대로 쓰게 했다. 위 컴파일러 오류에서 `size` 를 *"웹 이름인 `font-size`"* 로 고쳐 주는 것도 같은 맥락이다.

탈출구는 두 단계다.

- **네이티브 모듈:** 사각형 영역 하나를 Swift·Kotlin·Rust 코드에 통째로 맡긴다(예: `exact-map` 의 MapKit).
- **Access hatch** (`hatch="name"`): Exact 가 만든 *진짜* `UIView`·내비게이션 컨트롤러·DOM 노드를 그대로 넘겨받아 속성을 붙인다.

## 6. 성능 주장 — 전부 벤더 측정이다

아래는 모두 **Expo/Cheever 가 내놓은 수치**다. 측정 조건 전체가 공개돼 있지 않거나 영상·차트로만 제시된 것은 옮기지 않았다.

| 주장 | 출처 | 비고 |
| --- | --- | --- |
| 콜드 스타트 → 첫 상호작용 프레임 100 ms p50 | README `rules/RULES.md` | **목표 예산**(target). 지속 검사하고 회귀는 커밋 단위로 자동 bisect 한다고 함 |
| 저장 → 화면 반영 100 ms p50 | README | 목표 예산 |
| 첫 픽셀 전 앱 JS 실행 0 | README | 구조적 성질 (첫 화면을 구워 둠) |
| RealWorld(Conduit) 웹 빌드 26 KB vs React 19 81 KB | README | 벤더 측정 |
| Android 콜드 스타트 중앙값 약 90 ms | README | 벤더 측정 |
| SwiftUI 는 프레임이 떨어지는데 Exact 는 120fps 유지 | Cheever 글 | 영상 비교. 수치 재현 불가 |

`100 ms` 는 "측정해 보니 100 ms 였다"가 아니라 **지켜야 할 예산**이다. 둘을 섞어 읽으면 안 된다. 중립 제3자가 측정한 결과는 아직 없다.

## 7. 솔직한 한계 — README 가 직접 적은 것

README 는 React Native·Flutter 와 비교하는 표 아래에 *"Honest trade-offs"* 를 따로 붙였다.

- 버전 릴리스·대형 커뮤니티·플러그인 생태계(npm·pub.dev)는 RN·Flutter 쪽이 압도적이다.
- **JSX·React 계층이 없다.** RN·Flutter 플러그인은 동작하지 않는다(순수 JS npm 패키지만 데이터 모듈에서 import 가능).
- **패키지로 배포되는 CLI 가 없다.** 저장소를 클론해서 쓴다.
- Windows 는 초기 단계이고 Android Material 3 도 아직 마감 중이다.
- TypeScript 와 Rust 를 **함께** OTA 로 배포하는 기능은 아직 구현되지 않았다.
- 첫 네이티브 macOS·iOS 빌드는 노트북에서 10–15분 걸린다고 README 에 적혀 있다.

Expo 와의 관계에 대해서도 Cheever 가 분명히 했다. *"Expo 프레임워크는 사라지지 않는다."* RN 기반 Expo 는 계속 지원하고, Exact 는 Expo 의 빌드·업데이트·호스팅 클라우드와 연동할 계획이라고 했다. 정식 릴리스 절차는 *"아직 정하지 않았다"*고 한다.

## 8. 정리 — 이 설계가 던지는 질문

Exact 를 지금 프로덕션에 쓸 이유는 거의 없다. pre-alpha 이고, 매일 바뀌고, 생태계가 없다. 그래도 읽어 볼 가치는 충분하다. **"에이전트가 일하기 좋은 프레임워크란 무엇인가"**에 대해 구체적인 답 여러 개를 코드로 내놓았기 때문이다.

1. **결정적 시간.** 테스트 플레이키를 재시도로 덮지 않고, 시간을 드라이버가 소유하게 해서 없앤다.
2. **플랫폼마다 따로가 아니라 단일 조작 표면.** 명령 10개로 모든 호스트를 다룬다.
3. **제약이 곧 기능.** 루프·`await`·이펙트를 금지해서 정적 분석과 첫 화면 굽기, 짧은 컨텍스트를 동시에 얻는다.
4. **문서 대신 오류 메시지.** 모델 가중치에 없는 새 언어를 가르치는 가장 싼 경로다.
5. **낡은 빌드 거부.** 에이전트가 잘못된 바이너리를 관찰하는 사고를 도구가 막는다.

남은 질문도 분명하다. 학습 데이터에 없는 새 언어를 에이전트가 실제로 얼마나 안정적으로 쓰는가? Cheever 는 Next.js 보다 빨리 정답을 냈다는 *자체 authoring 벤치마크*를 언급했지만, 중립적인 재현은 아직 없다. 그리고 RN 생태계를 포기하는 비용을 감수할 만큼 이득이 큰가? 이 두 질문의 답은 1.0 이후 실사용 사례가 나와야 알 수 있다.

---

## References

**1차·공식**

- expo/exact GitHub 저장소 · README (MIT) — <https://github.com/expo/exact> (별·포크·기여자 수치는 2026-12-04 GitHub API 조회값)
- Exact 공식 문서 — <https://exact.expo.dev/>
- Charlie Cheever, *A preview of Exact* (2026-11-09) — <https://ccheever.expo.app/>
- expo/exact-templates (James Ide) — <https://github.com/expo/exact-templates>
- DioxusLabs, *Taffy* (Rust 레이아웃 엔진) — <https://github.com/DioxusLabs/taffy>

**중립 제3자 벤치마크:** 2026-12-04 기준 찾지 못함. 본문의 성능 수치는 모두 벤더 측정값이거나 목표 예산이다.
