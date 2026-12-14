---
layout: post
title: "uv 0.13 + CPython 3.14 free-threading + FastAPI 0.168 — 4코어에서 직접 재 본 '2026년 말 파이썬 조합'"
date: 2026-12-15 00:42:00 +0900
categories: [Python, 성능]
tags: [uv, CPython, freethreading, PEP779, FastAPI, Pydantic, asyncio, AnyIO, 성능측정, 실측]
---

> **검증 방법 고지.** 이 글은 파이썬 생태계에서 요즘 가장 자주 같이 묶이는 네 가지 — 패키지·런타임 관리자 `uv`, CPython 3.14의 free-threading 빌드, `FastAPI`, `Pydantic` v2 — 를 **문서로 확인하고, 4 vCPU 리눅스 컨테이너에서 직접 설치·실행·측정**한 기록이다. 측정 시각은 2026-12-15 00:50~01:15 KST, 환경은 Linux x86_64 컨테이너 4 vCPU, `uv 0.13.15`, `cpython 3.14.11`(GIL)과 `cpython 3.14.11+freethreaded`(uv 관리 배포판), `fastapi 0.168.0`, `pydantic 2.14.4`, `pydantic-core 2.50.5`, `starlette 1.10.0`, `uvicorn 0.57.0`, `anyio 4.16.0`이다. 아래 숫자 중 "실측"이라고 적은 것은 전부 이 환경에서 세 번씩 반복한 값이고, 문서에서 인용한 것은 1차 문서 원문으로 확인했다. 버전·휠 태그는 조회 시점 값이라 읽는 시점에는 달라져 있을 수 있다. 조사·정리에 AI를 썼고, 판정은 인용한 1차 자료와 이 환경의 측정값에만 기댔다.

**라벨 범례**

- **[사실]** — 1차·공식 출처(CPython 문서, PEP, Astral·FastAPI·Pydantic 문서와 릴리스, PyPI 메타데이터) 또는 이 글의 실측으로 확인한 내용
- **[벤더 주장]** — 벤더가 자체 측정·발표한 수치. 중립 재현 여부를 함께 적음
- **[추론]** — 위 사실을 바탕으로 한 필자의 해석
- **[미확인]** — 이 글에서 1차 출처나 측정으로 확정하지 못한 내용

## 한눈에 보기

- **조합은 성립한다.** `uv python install 3.14t` 한 줄로 free-threading 인터프리터가 깔리고, `uv.lock` 하나가 GIL·free-threading 양쪽 휠을 모두 담아 두고, `.python-version`에 `3.14t`를 적으면 `uv sync`가 알아서 `cp314t` 휠을 고른다. 이 경로를 끝까지 밟아 봤고, 실제로 `.cpython-314t-x86_64-linux-gnu.so`가 깔렸다.
- **효과는 `def` 엔드포인트에만 있다.** CPU를 0.1초 쓰는 동기(`def`) 엔드포인트에 4건을 동시에 때리면, GIL 빌드는 0.406초(직렬), free-threading 빌드는 0.113초였다 — **3.6배**. 반면 `async def` 엔드포인트는 두 빌드 모두 0.39~0.42초로 **차이가 없었다**.
- **프리 스레딩은 "asyncio를 빠르게 하는 기술"이 아니다.** 이벤트 루프는 여전히 한 스레드다. 빨라지는 것은 FastAPI가 스레드풀로 넘기는 동기 코드, 즉 `def` 경로 연산과 동기 의존성이다.
- **대가는 메모리다.** 같은 앱의 상주 메모리(RSS)가 GIL 빌드 50.3MB, free-threading 빌드 60.3~61.3MB였다 — **약 +21%**(실측, 2회). PEP 779가 목표로 적은 20%와 같은 방향·같은 크기다.

## 이 글의 버전 기준

| 구성 요소 | 이 글의 버전 | 확인한 1차 출처 |
| --- | --- | --- |
| `uv` | 0.13.15 (2026-12-12 릴리스) | uv GitHub 릴리스 노트[3] |
| CPython | 3.14.11 (GIL) / 3.14.11+freethreaded | `uv python list`, uv 0.13.15 릴리스 노트의 "Add CPython 3.14.11 and 3.15.3"[3] |
| `fastapi` | 0.168.0 (2026-12-11) | GitHub 릴리스, `pyproject.toml`(`requires-python = ">=3.11"`)[11], [12] |
| `pydantic` | 2.14.4 (2026-11-19) | GitHub 릴리스, PyPI 메타데이터[17], [19] |
| `pydantic-core` | 2.50.5 | PyPI 메타데이터(`pydantic==2.14.4`가 `pydantic-core==2.50.5` 고정)[17], [18] |
| `starlette` / `uvicorn` / `anyio` | 1.10.0 / 0.57.0 / 4.16.0 | 프로젝트 `uv.lock` |
| `uvicorn[standard]` 추가분 | `uvloop 0.24.0`, `httptools 0.9.0`, `watchfiles 1.3.0`, `websockets 17.4` | free-threading venv에 직접 설치해 확인 |

[사실] `fastapi 0.168.0`의 의존성은 `starlette>=1.6.0`, `anyio>=4.1.0`, `pydantic>=2.9.0`이고 `requires-python`은 `>=3.11`이다.[12] 즉 3.14는 지원 대상이지만 **free-threading 빌드를 특별히 보장하는 문구는 패키지 메타데이터에 없다**(휠 태그가 아니라 파이썬 버전으로만 선언한다).

## 1. uv: "런타임 선택"까지 한 줄로 내려온 지점

uv는 스스로를 "pip, pip-tools, pipx, poetry, pyenv, twine, virtualenv를 대체하는 단일 도구"라고 소개하고, 그중 pyenv 자리를 실제로 가져왔다.[1] 파이썬 버전 요청 형식에 **`3.13t`(free-threading), `3.13+freethreaded`, `3.14+gil`** 같은 접미사가 공식 문법으로 들어 있다.[2] 이게 이 조합의 출발점이다.

실제로 이 글에서 돌린 명령과 출력이다.

```bash
$ uv python install 3.14t
Downloading cpython-3.14.11+freethreaded-linux-x86_64-gnu (31.4MiB)
Downloaded  cpython-3.14.11+freethreaded-linux-x86_64-gnu (31.4MiB)
Installed 1 version in 1.13s
 + cpython-3.14.11+freethreaded-linux-x86_64-gnu (python3.14t)
```

[사실] uv가 까는 CPython은 파이썬 공식 바이너리가 아니라 Astral의 `python-build-standalone` 배포판이다.[4], [23] 그리고 중요한 제약이 문서에 그대로 적혀 있다 — **"사용 가능한 파이썬 버전 목록은 uv 릴리스마다 고정된다(frozen)"**.[2] 실제로 uv 0.13.15의 릴리스 노트에 "CPython 3.14.11과 3.15.3 추가"가 들어 있다.[3] 즉 **새 CPython 패치를 쓰려면 uv부터 올려야 한다.** "pyenv를 지웠더니 런타임 업데이트가 uv 업데이트에 묶였다"는 이 구조는 장점이자 잠금이다. `uv python upgrade 3.12`는 패치 버전만 올리고 마이너는 못 넘긴다.[2]

그다음 프로젝트 쪽이다.

```bash
$ uv init --bare --python 3.14
$ uv add fastapi "uvicorn[standard]" httpx
 + fastapi==0.168.0
 + pydantic==2.14.4
 + pydantic-core==2.50.5
 + starlette==1.10.0
 + uvicorn==0.57.0
 + anyio==4.16.0
$ printf '3.14t\n' > .python-version
$ uv sync
```

[사실] 이때 만들어진 `uv.lock`은 `version = 1`, `revision = 5`, `requires-python = ">=3.14"`로 시작하는 **유니버설 잠금 파일**이고, 그 안에 `cp314t` 태그가 붙은 휠 항목이 **15개** 들어 있었다(`grep -c cp314t uv.lock` → 15). 같은 수가 PyPI의 `pydantic-core 2.50.5` 릴리스에서 `cp314t` 휠 개수와 정확히 일치한다 — 140개 파일 중 `cp314` 31개, `cp314t` 15개.[18]

[추론] 이 구조의 실익은 "잠금 파일을 두 벌 관리하지 않는다"는 것이다. GIL 빌드로 개발하고 free-threading 빌드로 배포하거나, CI에서 두 빌드를 모두 검사해도 `pyproject.toml`과 `uv.lock`은 하나다. 인터프리터 태그에 따라 어떤 휠을 깔지는 sync 시점에 결정된다.

## 2. CPython 3.14: free-threading이 '실험'에서 '지원'으로

[사실] PEP 779는 free-threaded 빌드를 "공식 지원(phase II)"으로 올리는 기준을 정하고, 2026-06-16에 승인되어 **Status: Final**이 됐다.[5] 3.14 What's New도 "PEP 779: Free-threaded Python is officially supported"를 릴리스 변경 항목에 넣었다.[6]

PEP이 적어 둔 숫자는 이렇다.[5]

| 항목 | phase II 기준 | PEP 779 작성 시점 실측 |
| --- | --- | --- |
| 단일 스레드 성능 손실 | 15% 이내(hard target) | 약 10%(macOS 약 3%) |
| 메모리 사용 | 20% 이내(기하평균) | 15~20% |
| API 안정성 | 3.13 API를 깨지 않을 것 | 깨지지 않음 |

[사실] 3.14 What's New는 손실 폭을 더 좁혀 적는다 — "**단일 스레드 코드의 성능 손실은 이제 대략 5~10%**"이고, 3.13에서 꺼져 있던 특화 적응형 인터프리터(PEP 659)가 free-threaded 모드에서도 켜졌다.[6] 이 글의 실측에서 1건 처리 시간은 GIL 0.100초, free-threading 0.102초로 사실상 차이가 없었지만, 이 마이크로벤치(순수 파이썬 루프)로는 5~10%를 판별할 수 없다 — 아래 "이 글의 한계"에 적는다.

여기서 **요즘 블로그 글을 그대로 믿으면 틀리는 부분**이 하나 있다. 3.14 초기 릴리스의 증분 GC(incremental GC) 이야기다.

> [사실] "Python 3.14.0–3.14.4 shipped with a new incremental GC. However, due to a number of reports of significant memory pressure in production environments, it has been reverted back to the generational GC from 3.13. This is the GC now used in Python 3.14.5 and later."[6]

즉 2025년 말에 나온 "3.14는 GC 일시정지가 10분의 1로 줄었다"는 설명은 **3.14.0~3.14.4 한정 이야기**이고, 지금 쓰는 3.14.5+ 에서는 3.13의 세대별 GC로 돌아갔다. 이 글의 측정 환경(3.14.11)도 후자다. free-threading과 메모리를 같이 이야기할 때 이 되돌림을 빼면 계산이 어긋난다.

[사실] 3.15에서 바뀌는 것도 두 개만 짚어 둔다. 3.15는 **PEP 803: free-threaded 빌드용 Stable ABI(`abi3t`)** 를 추가했고[9], [10], 같은 문서가 여전히 "버전 전용 ABI인 `cp315t`"를 별도로 언급한다 — **3.15에서도 free-threading은 기본이 아니라 선택 빌드**라는 뜻이다(uv의 버전 목록에도 `3.15.3`과 `3.15.3+freethreaded`가 따로 있다). 그리고 3.15의 macOS 공식 바이너리는 "free-threading 지원을 기본으로 설치"한다.[9]

## 3. FastAPI + Pydantic: 어디로 스레드가 흘러가는가

측정 결과를 이해하려면 FastAPI가 `def`와 `async def`를 다르게 다룬다는 사실이 먼저다.

> [사실] "When you declare a path operation function with normal `def` instead of `async def`, it runs in an external threadpool that is then awaited, instead of being called directly (as it would block the server)."[13]

코드로 확인하면 경로가 분명하다. `fastapi/routing.py`는 `run_in_threadpool`을 쓰고[14], Starlette의 그 함수는 `anyio.to_thread.run_sync`로 넘긴다. AnyIO의 워커 스레드 기본 상한은 **40**이다 — anyio 4.16.0에서 `current_default_thread_limiter().total_tokens`를 직접 찍어 확인했다(`40`).[15], [16]

[추론] 그래서 free-threading이 바꾸는 것은 정확히 이 지점이다. GIL 빌드에서는 40개 스레드가 있어도 CPU를 쓰는 순간 한 번에 하나씩 돈다. free-threading 빌드에서는 그 40개가 **진짜로** 동시에 돈다. 반대로 `async def` 경로는 스레드풀을 거치지 않고 이벤트 루프 한 스레드에서 돌기 때문에, free-threading이든 아니든 CPU 바운드 코드는 그대로 직렬화된다.

Pydantic 쪽은 상황이 더 단순하다. [사실] `pydantic 2.14.4`는 `pydantic-core==2.50.5`를 고정하고,[17] 그 코어는 Rust로 만들어지며 `cp314t` 휠 15개를 포함한 140개 파일을 배포한다.[18]

[사실] pydantic 2.14 릴리스는 "Python 3.9 지원을 끊고 3.15 지원을 추가"했다.[19]

[사실] 무료 추적표 기준으로 `pydantic`은 2.11.0, `pydantic-core`는 2.29.0부터 free-threading을 지원한다.[20]

## 4. 실측: 4 vCPU에서 GIL vs free-threading

### 실험 설계

- 앱: `POST /burn`(동기 `def`)과 `POST /burn-async`(`async def`). 둘 다 같은 순수 파이썬 루프(`sum((i*i) % 7 for i in range(n))`, n=2,000,000)를 돈다. 1회 약 0.1초.
- 요청 본문은 Pydantic 모델(`Burn`)로 검증한다 — 실제 앱과 같은 경로를 지나게 하려고.
- 서버: `uvicorn app:app`(워커 1개). 클라이언트: `urllib` + `ThreadPoolExecutor(4)`로 4건 동시 POST. 워밍업 1회 후 **3회 반복**해 평균.
- 비교: 같은 `uv.lock`으로 만든 두 venv. 하나는 `.python-version` 없이 3.14.11(GIL), 하나는 `3.14t`.

### 결과

| 경로 | 빌드 | 1건 | 4건 동시 | 동시/1건 |
| --- | --- | --- | --- | --- |
| `def` `/burn` | 3.14.11 (GIL) | 0.100초 | **0.406초** | 4.1× |
| `def` `/burn` | 3.14.11 free-threading | 0.102초 | **0.113초** | 1.1× |
| `async def` `/burn-async` | 3.14.11 (GIL) | 0.105초 | 0.417초 | 4.0× |
| `async def` `/burn-async` | 3.14.11 free-threading | 0.097초 | 0.390초 | 4.0× |

- [사실] 동시 4건 기준 **GIL 0.406초 → free-threading 0.113초**, 3.6배.
- [사실] 반대로 `async def` 경로는 **0.417초 → 0.390초**, 사실상 같다(회차별 값 0.386~0.452로 흔들렸다).
- [사실] GIL 빌드의 `def` 경로가 4.1배로 늘어난 것은 "스레드 4개를 만들었지만 GIL 때문에 하나씩 실행됐다"는 뜻이고, 이 값이 사실상 이 실험의 대조군이다. 즉 free-threading의 1.1배는 **나머지 3개가 진짜로 병렬로 돌았다**는 뜻이다.
- [사실] `uvicorn[standard]`(uvloop 0.24.0, httptools 0.9.0)를 깐 free-threading venv에서도 같은 앱이 그대로 떴고, 동시 4건 0.112초로 결과가 같았다. [추론] 서버 스택이 free-threading에서 막히지 않는다는 뜻이지만, uvloop 내부 스레드 모델까지 확인한 것은 아니다.

### 메모리

| 빌드 | VmRSS (기동 직후, 2회) |
| --- | --- |
| 3.14.11 (GIL) | 50.3MB / 50.3MB |
| 3.14.11 free-threading | 60.3MB / 61.3MB |

- [사실] 같은 앱, 같은 의존성, 워커 1개에서 **약 +21%**. PEP 779의 목표치(20%)와 방향·크기가 맞는다.[5]
- [추론] 이 10MB는 공짜가 아니다. 컨테이너 메모리 한도가 100MB 근처인 서비스라면, "스레드로 병렬화"의 이득보다 이 10MB가 먼저 걸린다.

## 5. 숫자를 읽는 법: 무엇이 빨라지고 무엇이 그대로인가

[추론] 이 표를 "free-threading이 3.6배 빠르다"로 읽으면 틀린다. 정확히는 이렇게 읽어야 한다.

| 하고 싶은 일 | 이 조합에서 실제로 일어나는 일 |
| --- | --- |
| 동기 라이브러리(블로킹 DB 드라이버, 이미지 처리, 암호화)를 `def` 엔드포인트로 돌린다 | free-threading 빌드에서 **코어 수만큼 병렬** |
| `async def` 안에서 CPU 바운드 코드를 돌린다 | 그대로 직렬. 프리 스레딩은 도움이 안 된다 |
| I/O 바운드 비동기 서비스(`await` 위주) | 두 빌드 모두 동일. 애초에 GIL이 병목이 아니다 |
| CPU 바운드 작업을 별도 스레드로 던진다(`to_thread`, `asyncio.to_thread`) | free-threading 빌드에서 병렬. GIL 빌드에서는 직렬 |

[추론] 그래서 이 조합의 실제 수혜자는 "async로 다 뜯어고치기 어려운 기존 동기 코드"다. Django ORM이나 동기 DB 드라이버 위에 FastAPI를 얹었거나, GIL 때문에 `ProcessPoolExecutor`로 우회하던 배치 계산이 있다면 — 프로세스 대신 스레드로 같은 병렬성을 얻을 수 있다. 반대로 이미 `await`로 잘 짜인 서비스라면 이 글의 조합은 **성능이 아니라 메모리를 더 쓰는 선택**이 된다.

[추론] 병렬화 단위를 정리하면 이렇게 된다.

| 방법 | 격리 | 비용 | 이 글에서 확인한 것 |
| --- | --- | --- | --- |
| `--workers N`(프로세스) | 강함(메모리 공유 없음) | 프로세스 수 × 기본 메모리 | 워커 구성의 메모리·처리량은 이 글에서 측정하지 않았다 |
| free-threading(스레드) | 약함(메모리 공유) | 기본 메모리 +20% 수준 | 동시 4건 3.6배, RSS +21% |
| 서브인터프리터(PEP 734) | 중간 | 해석기별 초기화 비용 | 3.14에 `concurrent.interpreters`가 표준 라이브러리로 들어왔지만[6], [8] 이 글에서 측정하지 않았다 |

## 6. 도입 전에 확인할 것 — 생태계와 제약

[사실] free-threading 지원은 "인터프리터가 준비됐다"와 "내 의존성이 준비됐다"가 별개다. 커뮤니티 추적표는 확장 모듈을 가진 패키지별 첫 지원 버전을 적어 둔다: `pydantic 2.11.0`, `pydantic-core 2.29.0`, `uvloop 0.22.1`, `httptools 0.8.0`, `uv 0.4.24`, `sqlalchemy 2.0.45`, `cryptography 46.0.0`, `numpy 2.1.0`, `pandas 2.2.3`, `psutil 7.1.2`.[20] 반대로 표에 첫 지원 버전이 **비어 있는** 프로젝트도 여럿이다 — `orjson`, `polars`, `psycopg`, `grpcio`, `spacy`, `protobuf`, `Nuitka` 등.[20]

[추론] 휠 자동 추적 사이트[21]와 함께 보면 "내 requirements에 빈칸이 있는지"를 5분 만에 알 수 있다.

[사실] 이 글에서 실제로 깔린 서버 스택은 전부 free-threading venv에 들어갔다: `uvloop 0.24.0`, `httptools 0.9.0`, `watchfiles 1.3.0`, `websockets 17.4`, `python-dotenv 1.2.4`, `pyyaml 6.0.4`. 추적표의 첫 지원 버전(uvloop 0.22.1, httptools 0.8.0)보다 높은 버전이라 당연한 결과다.

[사실] 알아 둘 기본값 차이도 있다. free-threaded 빌드에서는 `-X context_aware_warnings`와 `thread_inherit_context`가 **기본 true**, GIL 빌드에서는 **기본 false**다.[6]

[추론] 경고 필터(`warnings.catch_warnings`)나 `decimal` 컨텍스트에 의존하는 코드가 있다면 두 빌드의 동작이 다를 수 있다 — 이건 성능이 아니라 정확성 문제라 더 조용히 틀린다.

[사실] Windows에서 free-threaded용 확장 모듈을 빌드할 때는 이제 빌드 백엔드가 `Py_GIL_DISABLED`를 직접 지정해야 한다(3.14부터 컴파일러가 자동 판별하지 않는다).[6]

[추론] 사내에서 C 확장을 직접 빌드한다면 CI 매트릭스에 `314t`를 넣는 것만으로 끝나지 않고 이 매크로를 확인해야 한다.

## 7. 이 글의 한계

- **마이크로벤치다.** 0.1초짜리 순수 파이썬 루프 하나로 잰 값이다. 실제 서비스는 Pydantic 검증·직렬화·네트워크·DB가 섞여 있어 배수는 훨씬 작아진다. 이 표의 "3.6배"를 처리량(TPS) 배수로 옮겨 읽으면 안 된다.
- **1건 처리 시간으로 5~10% 손실을 판별하지 못했다.** 회차별 값이 0.096~0.108초로 흔들려, 문서가 말하는 단일 스레드 손실(5~10%)은 이 환경 분해능 밖이다.
- **워커(프로세스) 비교를 하지 않았다.** `--workers 4`로도 병렬성은 얻을 수 있지만, 워커별 RSS와 처리량을 같은 조건에서 재지 못해 표에 넣지 않았다.
- **시각화(값)가 아니라 CPU 시간을 재지 않았다.** 4건 동시에 걸었을 때 총 CPU 시간이 얼마나 늘었는지(오버헤드)는 측정하지 않았다. free-threading은 공짜가 아니라 "병렬로 도는 대신 조금 더 드는" 구조다.
- **Pydantic 코어가 검증 중 GIL을 놓는지는 확인하지 못했다.** 검증 자체가 병렬화에 기여하는지는 이 실험으로 분리되지 않는다(본문 부하는 경로 연산 안의 루프다).
- **서브인터프리터(PEP 734)는 측정하지 않았다.** 표준 라이브러리에 `concurrent.interpreters`가 들어온 것은 사실이지만,[6], [8] 서드파티 확장 호환성이 아직 제한적이라는 것이 같은 문서의 서술이다.
- **uv의 "pip보다 10~100배"는 벤더 주장**이고, 이 글에서 재현하지 않았다.[1]

## 정리

- **2026년 말의 파이썬 조합은 "도구가 런타임까지 고르는" 형태로 굳었다.** `uv python install 3.14t` → `.python-version`에 `3.14t` → `uv sync`. 잠금 파일은 한 벌, 휠 선택은 sync 시점. 이 경로는 문서상 문법이고, 이 글에서 실제로 끝까지 돌아갔다.
- **free-threading은 만능 가속기가 아니라 "동기 코드용 병렬화 스위치"다.** `def` 경로 4건 동시 0.406 → 0.113초(3.6배), `async def` 경로는 변화 없음. 이 비대칭이 이 조합을 쓸지 말지를 정한다.
- **값은 메모리로 낸다.** 같은 앱 RSS +21%(50.3 → 60.3~61.3MB). PEP 779가 목표로 적은 20%와 같은 크기다.
- **문서의 최신성을 먼저 확인하라.** 3.14의 증분 GC는 3.14.5에서 3.13의 세대별 GC로 **되돌려졌고**,[6] free-threading은 3.15에서도 여전히 선택 빌드다(`cp315t`, `abi3t`).[9], [10] 2025년 말~2026년 초 글을 그대로 인용하면 이 두 지점에서 틀린다.
- **도입 체크리스트**: ① `requirements`의 C 확장이 `cp314t` 휠을 내는가(추적표[20]·휠 추적[21]) ② CPU 바운드가 `def`/`to_thread` 경로에 있는가 ③ 컨테이너 메모리 한도에 +20% 여유가 있는가 ④ 경고 필터·스레드 컨텍스트 기본값 차이를 감당할 수 있는가.

## References

1. Astral. "uv — An extremely fast Python package and project manager." <https://docs.astral.sh/uv/> — 기능 목록, "10-100x faster than pip"(벤더 주장)
2. Astral. "Python versions." uv docs. <https://docs.astral.sh/uv/concepts/python-versions/> — `3.13t`·`3.13+freethreaded`·`3.14+gil` 요청 형식, "available Python versions are frozen for each uv release", `python upgrade` 범위
3. Astral. "uv 0.13.15" (2026-12-12). <https://github.com/astral-sh/uv/releases/tag/0.13.15> — "Add CPython 3.14.11 and 3.15.3"
4. Astral. "Installing Python." uv docs. <https://docs.astral.sh/uv/guides/install-python/> — `python-build-standalone` 배포판 사용
5. T. Wouters, M. Page, S. Gross. "PEP 779 – Criteria for supported status for free-threaded Python." Final, Resolution 2025-06-16. <https://peps.python.org/pep-0779/>
6. A. Turner, H. van Kemenade (eds.). "What's New In Python 3.14." <https://docs.python.org/3/whatsnew/3.14.html> — free-threaded mode 개선·5~10% 손실, PEP 779, PEP 734, 3.14.5의 GC 되돌림, `context_aware_warnings`·`thread_inherit_context` 기본값, `Py_GIL_DISABLED`
7. S. Gross. "PEP 703 – Making the Global Interpreter Lock Optional in CPython." <https://peps.python.org/pep-0703/>
8. E. Snow. "PEP 734 – Multiple Interpreters in the Stdlib." <https://peps.python.org/pep-0734/> — `concurrent.interpreters`, `InterpreterPoolExecutor`
9. "What's New In Python 3.15." <https://docs.python.org/3.15/whatsnew/3.15.html> — `abi3t`, `cp315t`, macOS 바이너리의 free-threading 기본 설치, mimalloc 기본 할당자
10. "PEP 803 – Stable ABI for Free-Threaded Builds." <https://peps.python.org/pep-0803/>
11. FastAPI. Release 0.168.0 (2026-12-11). <https://github.com/fastapi/fastapi/releases/tag/0.168.0>
12. FastAPI. `pyproject.toml` @ 0.168.0. <https://github.com/fastapi/fastapi/blob/0.168.0/pyproject.toml> — `requires-python = ">=3.11"`, `starlette>=1.6.0`, `pydantic>=2.9.0`
13. FastAPI. "Concurrency and async / await — Very Technical Details." <https://fastapi.tiangolo.com/async/> — "`def` ... runs in an external threadpool that is then awaited"
14. Starlette. `starlette/concurrency.py`(`run_in_threadpool` → `anyio.to_thread.run_sync`), `fastapi/routing.py`. <https://github.com/encode/starlette/blob/master/starlette/concurrency.py> · <https://github.com/fastapi/fastapi/blob/master/fastapi/routing.py>
15. AnyIO. "Working with threads." <https://anyio.readthedocs.io/en/stable/threads.html>
16. AnyIO. API reference — `to_thread.run_sync`, `current_default_thread_limiter`. <https://anyio.readthedocs.io/en/stable/api.html> — anyio 4.16.0에서 기본 `total_tokens` 40 확인
17. PyPI. `pydantic` 2.14.4 메타데이터. <https://pypi.org/pypi/pydantic/2.14.4/json> — `pydantic-core==2.50.5`, `requires-python >=3.10`
18. PyPI. `pydantic-core` 2.50.5 파일 목록. <https://pypi.org/pypi/pydantic-core/2.50.5/json> — 140개 파일, `cp314` 31개, `cp314t` 15개
19. Pydantic. Release v2.14.0 (2026-10-08) · v2.14.4 (2026-11-19). <https://github.com/pydantic/pydantic/releases/tag/v2.14.0> · <https://github.com/pydantic/pydantic/releases/tag/v2.14.4>
20. Quansight Labs 외. "Python Free-Threading Guide — Compatibility Status Tracking." <https://py-free-threading.github.io/tracking/> — 패키지별 첫 지원 버전, 빈칸 항목
21. H. van Kemenade. "Free-threaded wheels tracker." <https://hugovk.github.io/free-threaded-wheels/>
22. Encode. uvicorn 릴리스·문서. <https://github.com/encode/uvicorn> — `[standard]` 추가 의존성(uvloop·httptools·watchfiles 등)
23. Astral. `python-build-standalone`. <https://github.com/astral-sh/python-build-standalone>

[1]: https://docs.astral.sh/uv/
[2]: https://docs.astral.sh/uv/concepts/python-versions/
[3]: https://github.com/astral-sh/uv/releases/tag/0.13.15
[4]: https://docs.astral.sh/uv/guides/install-python/
[5]: https://peps.python.org/pep-0779/
[6]: https://docs.python.org/3/whatsnew/3.14.html
[7]: https://peps.python.org/pep-0703/
[8]: https://peps.python.org/pep-0734/
[9]: https://docs.python.org/3.15/whatsnew/3.15.html
[10]: https://peps.python.org/pep-0803/
[11]: https://github.com/fastapi/fastapi/releases/tag/0.168.0
[12]: https://github.com/fastapi/fastapi/blob/0.168.0/pyproject.toml
[13]: https://fastapi.tiangolo.com/async/
[14]: https://github.com/encode/starlette/blob/master/starlette/concurrency.py
[15]: https://anyio.readthedocs.io/en/stable/threads.html
[16]: https://anyio.readthedocs.io/en/stable/api.html
[17]: https://pypi.org/pypi/pydantic/2.14.4/json
[18]: https://pypi.org/pypi/pydantic-core/2.50.5/json
[19]: https://github.com/pydantic/pydantic/releases/tag/v2.14.0
[20]: https://py-free-threading.github.io/tracking/
[21]: https://hugovk.github.io/free-threaded-wheels/
[22]: https://github.com/encode/uvicorn
[23]: https://github.com/astral-sh/python-build-standalone
