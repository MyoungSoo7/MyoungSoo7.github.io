---
layout: post
title: "'크롬에 작별'이라는 Rust 브라우저 Obscura — X 게시물의 숫자를 README·벤치마크와 대조해 봤다"
date: 2026-12-12 13:20:00 +0900
categories: [AI, Agent]
tags: [obscura, rust, headless-browser, puppeteer, playwright, mcp, crawling, AI에이전트]
---

> **요약.** X에 "한 개발자가 구글이 수년간 못 한 일을 해냈다"며 Rust 브라우저 **Obscura**를 소개하는 글이 돌았다. RAM 30MB, 페이지 로드 85ms, 추적 도메인 3,500개 차단, Puppeteer·Playwright·MCP 호환, Apache 2.0. 저장소([h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura))와 별도 벤치마크 저장소를 읽어 보니 **기능 목록은 대부분 사실**이다. 다만 숫자에는 조건이 붙어 있고, "크롬을 대체한다"는 틀은 과장이다. Obscura는 사람이 쓰는 브라우저가 아니라 **크롤링·AI 에이전트용 헤드리스 엔진**이다.

⚠️ 이 글의 성능 수치는 모두 **Obscura 프로젝트가 직접 잰 자체 벤치마크**다. 필자는 바이너리를 내려받아 재현하지 않았다. 저장소는 2026-12-12 기준 main 브랜치(최신 커밋 2026-12-10)를 읽었다.

---

## 게시물 주장 vs 저장소 원문

| 게시물의 주장 | 저장소 확인 결과 |
|---|---|
| Rust로 만든 오픈소스 | ✅ Rust, **Apache-2.0**. 단 자바스크립트는 **V8**(크롬과 같은 엔진)로 실행한다 |
| RAM 30MB | ⚠️ 자체 벤치마크의 **콜드 프로세스·렌더링 없는 프로필**에서 React 앱 1페이지 30MB(헤드리스 크롬 190MB). 실제 사이트 98곳에서는 중앙값 **64.2MB**(크롬 201.2MB) |
| RAM 10분의 1 | ⚠️ 자체 수치로도 약 1/3~1/7이다. 10분의 1은 근거를 찾지 못했다 |
| 약 85ms 페이지 로드 | ⚠️ README 표의 "JS + XHR + fetch" 84ms(크롬 약 800ms). 콜드 프로세스 기준. 실제 사이트 98곳의 중앙 지연은 **Obscura 5.2초, 크롬 2.1초로 오히려 느렸다** |
| 3,500개 넘는 추적 도메인 차단 | ✅ 3,520개. 단 **stealth 빌드 + `--stealth` 플래그**일 때만 켜진다 |
| 탐지 회피용 브라우저 지문 변경 | ✅ 세션마다 GPU·화면·캔버스·오디오 값 무작위화, `navigator.webdriver = false` 등. 역시 stealth 빌드 전용 |
| Puppeteer·Playwright·MCP 호환 | ✅ CDP(Chrome DevTools Protocol) 엔드포인트로 붙는다. MCP 서버는 stdio·HTTP 둘 다 지원 |
| 스크린샷·PDF·화면 녹화 | ✅ 렌더링 포함 빌드에서. PDF는 래스터(이미지) PDF다. "녹화"는 CDP 스크린캐스트(프레임 스트림)이고 **MCP로는 안 된다** |
| 독립 실행형 바이너리 | ✅ 크롬·Node.js 설치가 필요 없다. 병렬 `scrape`를 쓰려면 함께 든 `obscura-worker`를 같은 폴더에 둬야 한다 |
| 구글이 못 한 일, 크롬에 작별 | ❌ 과장. 렌더링은 아직 크로뮴과 다를 수 있다고 README가 직접 밝힌다. WebGL은 실험용 미리보기뿐이다 |

이름이 같은 다른 프로젝트가 있다. GitHub에서 "obscura headless browser"로 찾으면 다른 계정의 저장소도 나온다. 이 글이 다루는 것은 README에 공식 사이트(obscura.sh)와 X 계정이 연결된 **h4ckf0r0day/obscura**다. 게시물 스크린샷에는 저장소 링크가 보이지 않아서, 게시물 작성자가 같은 저장소를 가리킨 것인지는 확인하지 못했다.

## 숫자를 조건과 함께 읽기

벤치마크 저장소([h4ckf0r0day/obscura-benchmark](https://github.com/h4ckf0r0day/obscura-benchmark))의 마지막 전체 실행일은 2026-09-11이다. 측정 조건은 README에 적혀 있다.

**1. "30MB"는 콜드 프로세스, 렌더링 없는 프로필이다.**

| 페이지 | Obscura | 헤드리스 크롬 |
|---|---|---|
| react | 81ms, 30MB | 815ms, 190MB |
| preact | 45ms, 30MB | 745ms, 191MB |
| vue | 86ms, 31MB | 796ms, 190MB |

페이지마다 **프로세스를 새로 띄워** 잰 값이다. 크롬은 매번 브라우저 전체를 새로 시작하는 비용을 낸다. 벤치마크 문서 스스로 "운영 환경의 크롬은 브라우저 하나를 탭 여러 개가 재사용하므로, 이 콜드 프로세스 수치는 크롬의 최악 조건"이라고 적어 두었다. 정직한 단서다.

**2. 실제 사이트에서는 메모리 차이가 줄고, 속도는 뒤집힌다.**

| 엔진 | 렌더링 성공 | 중앙 지연 | 중앙 최대 RSS |
|---|---|---|---|
| Obscura | 94 / 98 | 5.2s | 64.2MB |
| 헤드리스 크롬 | 85 / 98 | 2.1s | 201.2MB |

메모리는 여전히 약 3배 적다. 하지만 지연은 크롬이 빨랐다. 문서 설명으로는 무거운 SPA에서 Obscura의 로드 후 대기(`--wait`)가 중앙값을 끌어올렸다. 크롬의 실패는 대부분 데이터센터 IP를 막는 안티봇·CAPTCHA 때문이라고 한다. 즉 "85ms"는 가벼운 콜드 스타트 조건의 값이고, 실제 웹 크롤링 속도를 약속하는 숫자가 아니다.

**3. 동시성에서 차이가 가장 크다.** React 앱 24회 로드 기준, 워커 4개에서 Obscura는 초당 40페이지·112MB, 크롬은 초당 3페이지·4.2GB였다. 대량 크롤링에서 노드 한 대에 몇 개를 띄울 수 있느냐가 이 표에서 갈린다.

**4. 호환성은 "대부분"이다.** WPT(Web Platform Tests) 중 DOM·HTML·URL·fetch를 묶은 Core 등급 통과율이 83.3%다. 남은 16.7%가 내가 긁으려는 사이트에 걸릴 수 있다.

## 백엔드 개발자 시선에서 쓸 자리

크롬을 버릴 물건이 아니라, **크롬을 띄우기엔 아까운 작업**을 덜어 줄 물건으로 보는 게 맞다.

**크롤링·수집 배치.** `obscura scrape`가 워커 프로세스로 병렬 수집하고 JSON으로 결과를 낸다. 자바 쪽에서 Puppeteer를 직접 붙이기 번거롭다면, 배치 잡에서 CLI를 호출하고 JSON만 받아 파싱하는 구성이 가장 단순하다.

```bash
obscura scrape https://example.com https://news.ycombinator.com \
  --concurrency 10 \
  --eval "document.title" \
  --format json --quiet
```

**기존 Puppeteer·Playwright 코드 재사용.** `obscura serve --port 9222`로 CDP 서버를 띄우고, Puppeteer는 `puppeteer.connect({ browserWSEndpoint })`, Playwright는 `chromium.connectOverCDP()`로 붙는다. 다만 README의 CDP 표에 있는 도메인(Target, Page, Runtime, DOM, Network, Fetch, IO, Storage, Input 등)만 구현돼 있다. 기존 스크립트가 다른 CDP 기능에 기대고 있다면 그 부분은 동작을 직접 확인해야 한다.

**AI 에이전트·RAG 수집.** `obscura mcp` 한 줄로 MCP 서버가 뜬다. 이동·스냅샷·클릭·입력·JS 실행·네트워크 요청 조회 같은 도구 14개를 에이전트에 준다. RAG 문서 수집에는 `--dump markdown`과 CDP의 `LP.getMarkdown`(DOM→마크다운 변환)이 쓸 만하다. HTML을 따로 정제하는 단계를 줄일 수 있다.

**서버에 올릴 때 볼 것.**

- **기본값이 안전한 편이다.** 사설·내부 IP로 가는 요청을 기본 차단한다(SSRF 방지). 로컬 개발 서버를 보려면 `--allow-private-network`를 명시해야 한다.
- **Docker 포트를 조심한다.** README는 `-p 127.0.0.1:9222:9222`처럼 루프백에만 묶으라고 권한다. `-p 9222:9222`는 모든 인터페이스에 열린다. CDP 포트가 열리면 누구나 브라우저를 조종할 수 있으니 `OBSCURA_CDP_TOKEN`도 함께 쓴다.
- **워커는 재활용한다.** 며칠 돌리면 워커 메모리가 늘 수 있다고 문서가 직접 적었다. `--worker-max-rss`, `--worker-max-connections`로 교체 주기를 건다.
- **무거운 SPA는 시간 예산을 늘린다.** 스크립트 실행 예산 기본값은 30초다(`OBSCURA_SCRIPT_DEADLINE_MS`).

## 쓰기 전에 걸리는 것

**"탐지 회피"는 기술보다 약관 문제다.** stealth 모드는 사이트의 봇 탐지를 피하려고 만든 기능이다. 그 사이트의 이용약관과 robots.txt를 어기는 수집이라면 엔진이 가볍다는 장점은 의미가 없다. robots.txt를 따르는 옵션(`--obey-robots`)이 있으니 업무용이라면 켜 두는 쪽을 권한다. 참고로 README의 후원사 두 곳은 모두 레지덴셜 프록시 업체다. 이 프로젝트가 어떤 사용자를 염두에 두는지 보여 주는 대목이다.

**렌더링 결과는 크롬과 다를 수 있다.** README가 직접 "긴 꼬리 CSS, 일부 Web API, 미디어 재생, 컴포지터 효과, 폰트 래스터화는 크로뮴과 다를 수 있다"고 적었다. 스크린샷·PDF를 고객에게 보여 줄 결과물로 쓴다면 크롬과 나란히 비교해 보고 결정해야 한다.

**클라우드 버전이 준비 중이다.** "Obscura Cloud"라는 호스팅 버전의 대기자를 받고 있다. README는 오픈소스 엔진의 기능을 제한하지 않겠다고 약속한다.

참고로 Cloudflare는 에이전트용 브라우저 Kitesurf를 만들며 첫 프로토타입을 Obscura를 Workers로 옮기는 데서 시작했다고 블로그에 밝혔다([Cloudflare Blog](https://blog.cloudflare.com/kitesurf/), 2026-08-06). 크롬을 몰아낸 것은 아니지만, 이 분야에서 진지하게 참고되는 엔진이라는 점은 맞다.

## 정리

- 기능 목록(Rust, Apache 2.0, Puppeteer·Playwright·MCP, 스크린샷·PDF, 단일 바이너리, 추적기 차단)은 저장소 원문과 맞다.
- 30MB·85ms는 **콜드 프로세스·렌더링 없는 조건의 자체 벤치마크**다. 실제 사이트에서는 메모리 약 3배 절감, 속도는 크롬보다 느렸다.
- 추적기 차단과 지문 변경은 **stealth 빌드 + `--stealth`**에서만 켜진다.
- "크롬에 작별"이 아니라 **크롤링·에이전트용 경량 엔진**으로 보는 게 맞다. 대량 수집, MCP 에이전트, RAG 문서 수집처럼 크롬 프로세스 비용이 부담인 자리에 먼저 시험해 볼 만하다.
- 수치는 내 작업 조건에서 직접 재 보고 판단해야 한다. 벤치마크 저장소에 비교 스크립트(`scripts/run-compare.sh`)가 있다.

## References

1. h4ckf0r0day, "Obscura" README, GitHub(main 2026-12-10 커밋 기준). <https://github.com/h4ckf0r0day/obscura>
2. h4ckf0r0day, "obscura-benchmark" README, GitHub(전체 실행 2026-09-11). <https://github.com/h4ckf0r0day/obscura-benchmark>
3. Obscura 문서, "Run in production at scale", "CLI reference", "Use the MCP server". <https://github.com/h4ckf0r0day/obscura/tree/main/docs>
4. Cloudflare, "Kitesurf" 엔지니어링 블로그, 2026-08-06. <https://blog.cloudflare.com/kitesurf/>
