---
layout: post
title: "pnpm 12.26 — jq·gh 같은 CLI 도구를 lockfile 로 고정하고, 공급망 구멍 세 개를 막았다"
date: 2026-12-04 11:37:39 +0900
categories: [JavaScript, DevOps]
tags: [pnpm, 공급망보안, lockfile, aqua, nodejs, monorepo]
---

pnpm 12.26 이 2026-12-02 (UTC) 에 나왔다 ([릴리스 노트](https://github.com/pnpm/pnpm/releases/tag/v12.26.0)). 바뀐 건 많지만 묶으면 두 갈래다.

1. **npm 패키지가 아닌 것도 pnpm 으로 깐다.** jq, ripgrep, GitHub CLI 같은 바이너리 도구를 *배포자가 올린 릴리스 아카이브* 에서 받아 lockfile 에 체크섬과 함께 고정한다.
2. **보안 수정 세 건.** 라이프사이클 스크립트를 돌리는 셸, tarball 경계 해석, `pnpm view` 출력의 제어문자다.

이 글은 릴리스 노트 원문만 근거로, 각 변경이 *무슨 문제를 풀려고 들어왔는지* 를 정리한다. 성능 수치나 벤치마크는 릴리스 노트에 없으므로 다루지 않는다.

## 1. CLI 도구를 devDependencies 로 — `aqua:` 프로토콜

### 무엇이 바뀌었나

```bash
pnpm add gh@aqua:cli/cli
```

이렇게 하면 `package.json` 의 `devDependencies` 에 다음이 들어간다 (릴리스 노트의 예시 그대로).

```json
"gh": "aqua:cli/cli@^2.106.0"
```

그 뒤 `pnpm install` 이 도구의 명령을 `node_modules/.bin` 에 링크한다. 그래서 `package.json` 의 scripts 에서 `gh`, `jq` 를 그냥 부를 수 있다.

도구 이름은 [aqua registry](https://github.com/aquaproj/aqua-registry) 에 등록된 이름을 쓴다. aqua 는 원래 CLI 도구 버전을 선언적으로 관리하려고 만들어진 별도 프로젝트이고 ([aqua 공식 사이트](https://aquaproj.github.io/)), pnpm 은 그 레지스트리의 *메타데이터* 를 빌려 "이 도구는 어느 GitHub 릴리스의 어떤 파일을 받으면 되는가" 를 알아낸다.

### 풀려는 문제

JS 프로젝트도 빌드·릴리스 스크립트에서 npm 밖의 도구를 자주 쓴다. 지금까지 이런 도구는 보통 둘 중 하나였다.

- **각자 brew·apt 로 깐다** → 사람마다, CI 러너마다 버전이 다르다. "내 맥에선 되는데" 가 여기서 나온다.
- **누군가 npm 에 재포장한 래퍼 패키지를 쓴다** → 공식 배포자가 아닌 제3자를 신뢰해야 한다.

12.26 은 세 번째 길을 연다. 버전은 `package.json` 이, 정확한 파일은 lockfile 이 고정한다.

### lockfile 에 무엇이 남나

> `pnpm-lock.yaml` records the download and its checksum for every platform the tool publishes.

도구가 배포하는 **모든 플랫폼의 다운로드 주소와 체크섬** 이 lockfile 에 기록된다. 맥 개발자가 lockfile 을 만들어도 리눅스 CI 가 같은 lockfile 로 검증된 파일을 받는다는 뜻이다.

GitHub 이 어떤 파일의 체크섬을 제공하지 않으면 pnpm 이 *직접 내려받아* 체크섬을 계산한다고 노트에 적혀 있다. 따라서 그 체크섬은 "배포자가 서명한 값" 이 아니라 "lockfile 을 만든 시점에 받은 파일의 값" 이다. 처음 받은 파일이 이미 잘못됐다면 그것이 고정된다. lockfile 은 **이후의 변조** 를 막는 장치이지 **최초 신뢰** 를 대신해 주지 않는다.

### 제약

- 도구는 **프로젝트의 `devDependencies` 에만** 넣을 수 있다.
- 추가하지 않고 한 번만 돌리려면 `pnx aqua:cli/cli`.
- `supportedArchitectures.required` 를 쓰면, 나열한 플랫폼용 다운로드가 없는 도구는 resolve 단계에서 실패시킨다. 팀에 윈도우 사용자가 있는데 도구가 윈도우 빌드를 안 낸다면 설치 시점이 아니라 추가 시점에 알 수 있다.
- **이름이 `aqua` 인 named registry 는 더 이상 만들 수 없다.** 기존 설정에 그런 이름이 있었다면 업그레이드 전에 바꿔야 한다.

## 2. `supportedArchitectures` 를 lockfile 용과 로컬 설치용으로 분리

```yaml
supportedArchitectures:
  resolve: ...   # lockfile 이 커버할 플랫폼
  fetch: ...     # 이 머신에 실제로 내려받을 플랫폼
```

위 1번과 짝을 이루는 변경이다. lockfile 은 팀 전체가 쓰는 모든 플랫폼(맥 arm64, 리눅스 x64 …)을 담아야 하지만, 각 머신이 그걸 *다 받을* 필요는 없다. `resolve` 와 `fetch` 를 나눠서 "기록은 넓게, 다운로드는 내 것만" 이 가능해졌다.

노트는 **`fetch` 만 바꾸는 건 frozen lockfile 에서도 동작한다** 고 명시한다. CI 에서 `--frozen-lockfile` 로 돌리면서 러너 플랫폼만 골라 받을 수 있다는 의미다.

## 3. `sideEffectsCache.key` — 다른 런타임을 겨냥한 빌드 캐시 분리

pnpm 은 네이티브 애드온처럼 설치 시 빌드되는 의존성의 결과를 store 에 캐시한다 (side-effects cache, [설정 문서](https://pnpm.io/settings)). 문제는 *같은 패키지, 같은 버전* 이라도 무엇을 겨냥해 빌드했느냐에 따라 결과물이 다르다는 점이다. Electron 용으로 빌드한 애드온과 Node.js 용으로 빌드한 애드온은 서로 바꿔 쓸 수 없다.

12.26 의 `sideEffectsCache.key` 는 캐시 키에 넣을 재료를 지정한다.

- `key.env` — 해시에 섞을 환경변수 목록. 노트의 예시는 Electron 프로젝트가 설정하는 `npm_config_runtime` 과 Nix 셸의 `NIX_CC`.
- `key.excludeNodeVersion: true` — Node.js 메이저 버전을 키에서 뺀다. 빌드가 Node 가 아닌 다른 런타임을 겨냥할 때 쓴다.

한 store 를 여러 타깃 프로젝트가 공유해도 캐시가 섞이지 않게 하는 장치다.

## 4. 보안 수정 세 건

릴리스 노트의 Security 절에 있는 세 항목이다. 노트는 CVE 번호나 심각도를 붙이지 않았으므로 여기서도 붙이지 않는다.

### ① 라이프사이클 스크립트는 절대경로 `/bin/sh` 로 실행

> A dependency that ships a bin named `sh` can no longer replace the shell that runs other packages' lifecycle scripts.

윈도우 밖에서는 `/bin/sh`, 안드로이드에서는 `/system/bin/sh` 로 고정됐다.

왜 문제였는지는 구조를 보면 보인다. 패키지 매니저는 `postinstall` 같은 스크립트를 돌릴 때 `node_modules/.bin` 을 `PATH` 앞쪽에 넣는다 ([npm scripts 문서](https://docs.npmjs.com/cli/v11/using-npm/scripts)). 그래야 의존성이 제공한 명령을 스크립트에서 이름만으로 부를 수 있다. 그런데 셸 자체를 `PATH` 에서 찾으면, 어떤 의존성이 `sh` 라는 이름의 bin 을 내놓는 순간 **다른 패키지들의 스크립트까지** 그 가짜 셸 위에서 돌게 된다. 한 패키지의 문제가 설치 과정 전체로 번지는 경로다. 절대경로 고정은 그 경로를 끊는다.

### ② tarball 을 npm 과 같은 지점에서 끝낸다

tar 형식은 512바이트 블록 두 개가 연속으로 0 이면 아카이브 끝으로 본다 ([POSIX pax/ustar 명세](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pax.html)). 노트에 따르면 이전 pnpm 은 "두 개의 0 블록 사이에 npm 이 헤더로 읽지 못하는 블록이 끼어 있는" 경우 그 뒤의 파일까지 설치했고, npm 은 설치하지 않았다.

같은 tarball 을 두 도구가 다르게 풀면, **npm 기준으로 검토한 패키지 내용과 pnpm 이 실제로 디스크에 쓰는 내용이 달라진다.** 레지스트리 쪽 검사나 사람의 리뷰가 보지 못한 파일이 pnpm 사용자에게만 깔릴 수 있는 틈이다. 12.26 은 npm 과 같은 지점에서 아카이브를 끝내도록 맞췄다.

### ③ `pnpm view` 가 레지스트리 메타데이터의 제어문자를 지운다

[`pnpm view`](https://pnpm.io/cli/view) 는 레지스트리의 패키지 정보를 터미널에 찍는다. 그 정보(설명, 작성자 등)는 패키지 게시자가 쓴 것이다. 12.26 부터는 출력 전에 **제어문자와 보이지 않는 서식 문자** 를 제거하고, 요약 출력이나 여러 필드를 고른 출력에서는 값 안의 줄바꿈·탭을 공백으로 바꾼다.

터미널 제어문자를 그대로 찍으면 화면에 보이는 내용을 게시자가 조작할 수 있다. "이 패키지가 뭔지 확인하려고" 친 명령의 출력을 믿을 수 있어야 하므로 의미 있는 수정이다. **`--json` 출력은 바뀌지 않는다** — 스크립트로 파싱하는 쪽은 원문 그대로 받는다.

## 5. 공급망 설정의 예외를 버전 단위로

pnpm 에는 공급망 방어용 설정이 이미 있다 ([pnpm 공급망 보안 문서](https://pnpm.io/supply-chain-security)).

- `minimumReleaseAge` — 게시 후 일정 시간(분)이 지나지 않은 버전은 설치하지 않는다. 막 올라온 악성 버전을 피하려는 설정이다.
- `trustPolicy` — 신뢰 조건을 강제한다.

문제는 예외였다. 사내 도구처럼 "방금 게시했지만 믿을 수 있는" 패키지를 예외로 두면, 그 패키지의 **모든 버전** 이 검사를 건너뛰었다. 12.26 부터 `minimumReleaseAgeExclude`, `trustPolicyExclude`, `sideEffectsCache.exclude` 가 버전을 포함한 패턴을 받는다.

```yaml
minimumReleaseAgeExclude:
  - "@myorg/tool-*@1.2.3"
```

이렇게 쓰면 `1.2.3` 버전만 면제된다. 버전 패턴을 쓰려면 **와일드카드 없는 scope** 가 필요하다 ([#18609](https://github.com/pnpm/pnpm/issues/18609)). 예외의 폭을 좁힐 수 있게 된 것이 핵심이다.

같은 맥락에서, `devEngines.runtime` 으로 Node.js 버전을 고를 때도 이제 `minimumReleaseAge` 를 지킨다 ([#18599](https://github.com/pnpm/pnpm/issues/18599)). 런타임만 검사 밖에 있던 구멍이 메워졌다.

## 6. 그 밖에 눈에 띄는 수정

- **`name` 없는 `package.json`.** `file:` 디렉터리·git 리포·tarball URL 의존성의 `package.json` 에 `name` 이 없으면 이제 `ERR_PNPM_MISSING_PACKAGE_NAME` 으로 실패한다. 예전에는 "keys no lockfile entry" 라는 내부 오류로 죽어서 원인을 알기 어려웠다. 워크스페이스 안의 `name` 없는 프로젝트를 다른 프로젝트가 inject 하거나 `file:` 로 의존해도 같은 오류가 난다.
- **side-effects cache 가 되살아나던 버그.** `PNPM_CONFIG_SIDE_EFFECTS_CACHE` 나 `updateConfig` 훅에서 `read`·`write` 중 하나를 빠뜨린 객체를 주면, 꺼 둔 캐시가 다시 켜졌다. 이제는 빠진 쪽이 현재 값을 유지한다. "껐다고 생각했는데 켜져 있던" 종류의 버그라 CI 재현성에 영향이 있었을 수 있다.
- **frozen install 이 catalog 불일치를 거부.** lockfile 에 기록된 의존성 버전이 catalog 항목과 다르면 frozen install 이 lockfile 을 거부한다 ([#18579](https://github.com/pnpm/pnpm/issues/18579)).
- **설치 실패 수정 두 건.** tarball 에 바이너리 확장 속성(xattr)이 있을 때 ([#18607](https://github.com/pnpm/pnpm/issues/18607)), 번들된 node-gyp 가 Node.js 헤더를 받을 때 ([#18596](https://github.com/pnpm/pnpm/issues/18596)).
- **`pnpm config delete` 가 점 표기 키 지원.** `globalPackagesConfig.virtualStoreType` 처럼 중첩 필드를 지울 수 있다.

## 업그레이드 전에 볼 것

릴리스 노트에서 *기존 동작이 바뀌는* 항목만 추리면 이렇다.

| 바뀐 점 | 영향받는 경우 |
| --- | --- |
| named registry 이름 `aqua` 금지 | 설정에 `aqua` 라는 레지스트리 이름을 쓰던 프로젝트 |
| 스크립트 셸이 `/bin/sh` 로 고정 | `PATH` 의 다른 `sh` 에 기대던 특이한 환경 |
| `name` 없는 의존성이 명시적 오류 | `file:`·git·tarball 로 이름 없는 패키지를 쓰던 경우 (어차피 내부 오류로 실패하던 경우가 많다) |
| frozen install 의 catalog 일치 검사 | catalog 와 lockfile 이 어긋난 채 CI 를 돌리던 워크스페이스 |
| `pnpm view` 요약 출력의 줄바꿈·탭 → 공백 | 비-JSON 출력을 텍스트로 파싱하던 스크립트 (`--json` 은 그대로) |

## 정리

12.26 을 한 문장으로 줄이면 **"설치되는 것의 범위는 넓히고, 설치 과정에서 믿어야 하는 것은 줄였다"** 다. npm 밖의 CLI 도구까지 lockfile 체크섬 아래로 들어왔고, 의존성 하나가 셸을 바꿔치기하거나 npm 과 다른 파일을 깔거나 터미널 출력을 조작할 수 있던 틈은 닫혔다.

다만 새로 생긴 비용도 있다. `aqua:` 도구를 쓰면 **aqua registry 의 메타데이터와 GitHub 릴리스** 가 새 신뢰 대상이 된다. 그리고 체크섬을 배포자가 주지 않는 경우 lockfile 의 값은 "처음 받은 파일" 의 값일 뿐이다. 이 기능은 버전 불일치는 확실히 없애 주지만, 처음 받는 파일이 진짜인지는 여전히 따로 따져야 한다.

## References

1. pnpm. *pnpm 12.26 Release Notes* (v12.26.0, 2026-12-02). [GitHub Releases](https://github.com/pnpm/pnpm/releases/tag/v12.26.0)
2. pnpm. *Settings (pnpm-workspace.yaml)* — `supportedArchitectures`, `sideEffectsCache`, `minimumReleaseAge`, `trustPolicy`. [pnpm.io/settings](https://pnpm.io/settings)
3. pnpm. *Mitigating supply chain attacks*. [pnpm.io/supply-chain-security](https://pnpm.io/supply-chain-security)
4. pnpm. *pnpm view*. [pnpm.io/cli/view](https://pnpm.io/cli/view)
5. aquaproj. *aqua-registry*. [GitHub](https://github.com/aquaproj/aqua-registry) · [aqua 공식 사이트](https://aquaproj.github.io/)
6. npm Docs. *scripts* — 라이프사이클 스크립트와 `PATH` 의 `node_modules/.bin`. [docs.npmjs.com](https://docs.npmjs.com/cli/v11/using-npm/scripts)
7. The Open Group. *POSIX.1-2024 — pax (ustar interchange format)*. [pubs.opengroup.org](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pax.html)
8. pnpm issues [#18609](https://github.com/pnpm/pnpm/issues/18609) · [#18599](https://github.com/pnpm/pnpm/issues/18599) · [#18579](https://github.com/pnpm/pnpm/issues/18579) · [#18607](https://github.com/pnpm/pnpm/issues/18607) · [#18596](https://github.com/pnpm/pnpm/issues/18596)
