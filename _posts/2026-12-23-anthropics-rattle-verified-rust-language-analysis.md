---
layout: post
title: "Anthropic 'Rattle' 1차 분석 — Rust 닮은 '끝에서 끝까지 검증' 언어, 리포·문서로 확인한 보장과 신뢰 기반 / 그리고 GitHub 최다 반응 PR #27 'No Thanks'의 속내"
date: 2026-12-23 17:30:00 +0900
categories: [AI, Engineering]
tags: [Anthropic, Rattle, AnTT, Rust, Lean, formal-verification, dependent-types, x86-model, agent-skills, Apache-2.0, MITNC, No-Thanks, GitHub, open-source, 리서치프리뷰, 검증언어, 검증]
---

> **요약.** 2026-12-17(UTC) Anthropic이 `anthropics/rattle` 리포지토리를 Apache-2.0으로 공개했다. **Rust를 닮은 표면 문법에 의존 타입·계약(`requires`/`ensures`)을 얹고, 그 계약과 증명을 자체 증명 보조기 AnTT로 써서, x86-64 Linux 실행 파일 바이트까지 검증하는 것을 목표로 하는 리서치 프리뷰**다. 리포 하나에 언어(`rattle/`)·증명 보조기(`antt/`)·x86/Linux의 형식 모델(`x86-model/`) 세 산출물이 함께 들어 있다. 저장소의 README가 스스로 밝힌 한계(미감사, 병합 안 함, 기여 안 받음, x86-64 Linux만, 언어·표준 라이브러리 미완성)를 먼저 읽어야 하는 프로젝트다.
>
> 1. **저장소는 아직 커밋 1개다.** 2026-12-23 17:42 KST 조회 기준 GitHub API에서 `created_at` 2026-12-17 15:10:54 UTC, `pushed_at` 12-17 18:59:46 UTC, `main` 커밋은 `3237c149` "Initial release" 1개, **릴리스·태그 0개, 병합된 PR 0개**다. star 31,861·fork 2,638·구독(watchers) 233, 크기 151,161 KB. 라이선스는 루트·`rattle/`·`antt/` 모두 Apache-2.0이다. `[사실]` [[1]](#ref-1) [[12]](#ref-12)
> 2. **무엇을 보장한다고 말하는가 — "신뢰 기반(trusted base)이 옳다는 가정 아래" 검증된 실행 파일은 모든 입력·모든 스레드 스케줄에서 정의되지 않은 동작(UB)이 없고, `main`의 계약을 충족하며, `main`이 total이면 종료한다.** 반대로 시간·메모리 사용량·부채널에 대해서는 아무것도 주장하지 않는다. 스택·힙·스레드 소진으로 중단(abort)될 수 있고, 백엔드 정리는 "어느 호출에서든 스택 오버플로 허용"을 포함한다. **외부(C) 함수 호출은 계약을 공리로 삼기 때문에 거짓 공리 하나가 모든 보장을 무효화한다.** `[사실]` [[2]](#ref-2) [[5]](#ref-5)
> 3. **신뢰하는 것은 적지 않다.** 전단(소스→MIR 하강)은 "정확하다고 신뢰"하고, AnTT 커널·정교화기(elaborator)·캐시를 신뢰한다(커널을 한 줄씩 읽은 사람은 아직 없다고 문서에 적혀 있다). MIR 시맨틱·프로그램 논리 정의·표준 라이브러리 계약, x86/Linux 모델(Lean판은 시험으로 맞췄지만 실제 기계·커널과 같다는 증명은 없음), 드라이버, AnTT와 musl을 정적 링크한 `rattle` 실행 파일, Bazel과 캐시를 신뢰 기반에 넣는다. 문서는 알려진 구멍(오래된 AnTT 캐시, 사용자 정의 공리, 빌드 중 편집, 오해를 부르는 계약, 연결되지 않은 라이브러리)과 전단의 조용한 오컴파일 사례도 스스로 나열한다. `[사실]` [[5]](#ref-5)
> 4. **데모의 숫자는 저장소 자체 측정이다.** 검증된 zlib(같은 정리를 증명하는 구현 3종, 인라인 AVX-512 포함)이 "예비 벤치마크에서 libdeflate보다 약 1.5배 빠르다", 검증된 레이 트레이서가 "업계 렌더러와 경쟁 가능(예비)", AnTT가 Lean Mathlib의 거의 전부를 옮겨 정리 230,000개 이상을 검사, 리만 가설 관련 기존 Lean 증명을 1.4GB AnTT 증명 항으로 옮겨 검사(동료 검토 전), x86 모델 위에서 Linux 부팅·GCC·Python·Java JIT·nginx·Doom·Lean 실행. 모두 `[벤더 주장]`이고 제3자 재현이나 동료 검토는 확인하지 못했다. `[벤더 주장]` [[2]](#ref-2) [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8)
> 5. **실무 제약이 크다.** 지원 타깃은 **x86-64 Linux(glibc 없음) 하나**다. 언어·표준 라이브러리는 미완성으로 문서에 명시돼 있다: `static mut`·`union`·enum의 `repr(C)`·`asm!`·`core::arch`·`include_bytes!`·절차적 매크로·빌드 스크립트·패키지 매니저 없음, `os::linux`에 `mmap`·`io_uring` 없음, 라이브러리 대부분은 안전성만 증명되고 함수 계약은 거의 없음, FFI는 C만이고 공리로 취급, 디버그 정보(라인·unwind 테이블) 없음. 빌드는 12코어·32GiB에서 **4~6시간**(Bazel 필요), 테스트는 약 90분+45분·100GB 디스크가 필요하다. `[사실]` [[3]](#ref-3) [[4]](#ref-4)
> 6. **커뮤니티 반응은 둘로 갈렸다.** HN 첫 스레드는 814점·470댓글(2026-12-18). 같은 날 개설된 PR #27 **"No Thanks"** 는 파일 59,151개·**-13,271,239줄**을 지우는 1커밋(`fixed`) 제안으로, 개설 15초 만에 자동 리뷰 봇 Claude Approvals에 "2,000개 이상 파일 변경"으로 차단됐고, 2026-12-22 21:48:59 UTC `admin-bboswell-a`가 닫았다. **반응 18,946개(👍 11,401)·댓글 1,820개**로 GitHub PR 반응 검색 순위 1위(2위 `oven-sh/bun` #30412 6,209개)다. 원래 본문은 "Have a good day."였고, 작성자 `bond15`는 수정에서 "농담이자 충동적 반응"이었다며 형식 검증 분야에서 일해 온 사람으로서 **전문가·학계와 사전 협의 없이 공개됐다**는 비판을 적었지만, 그 연구자들이 협의받지 않았다는 점은 Anthropic·당사자 어느 쪽으로도 확인하지 못했다. `[사실]`/`[당사자 주장]`/`[미확인]` [[13]](#ref-13) [[14]](#ref-14) [[16]](#ref-16) [[19]](#ref-19)
> 7. **같은 날의 정책 발표가 불을 키웠다.** 2026-12-18 Anthropic 공동창업자 Sam McCandlish가 「Expanding our safeguards on AI research」에서 **차기 Opus 모델부터 외부 사용자의 LLM 사전학습 연구(데이터·토크나이저·아키텍처·옵티마이저·스케일링)를 기본 차단**하고, 내부 연구 모델에는 같은 제한을 두지 않는다고 발표했다. PR #27의 개설 시각(12-18 17:58 UTC)은 이 발표와 같은 날이고, 다수는 이 PR을 반발 표출로 썼지만 작성자는 수정에서 "다른 이유는 잘 모른다"며 선을 그었다. `[사실]`+`[추론]` [[26]](#ref-26) [[13]](#ref-13)
> 8. **그 결과 트래커와 라이선스가 들끓었다.** 같은 내용의 삭제 PR·잡담 이슈가 쏟아져 12-23 조회 시 **열린 이슈 392·열린 PR 284(열린 이슈+PR 676), 전체 이슈 405·전체 PR 306, 병합 0**이다. GitHub API의 PR 생성 정책은 `collaborators_only`로 찍혀 있다. 별개로, Anthropic을 권리 대상에서 제외하는 **MIT + NO CLAUDE 라이선스(MITNC-1.0)** 가 12-19 공개돼 star 22,661개를 모았고, Rattle 라이선스를 이걸로 바꾸자는 PR도 여러 건 올라왔지만 — 남의 저작권을 PR로 바꿀 수는 없고 — 리포의 라이선스는 그대로 Apache-2.0이다. `[사실]` [[16]](#ref-16) [[17]](#ref-17) [[18]](#ref-18) [[27]](#ref-27)
>
> **판정: Rattle은 "LLM이 대부분의 코드를 쓰는 시대"를 겨냥한 야심찬 검증 언어·증명 보조기·CPU 모델 묶음이고, README와 위협 모델이 한계와 신뢰 가정을 놀랄 만큼 솔직하게 적어 둔 리서치 프리뷰다. 12월 셋째 주의 소란은 언어 자체의 기술적 결함 때문이라기보다, Anthropic의 AI 연구 제한 발표와 겹친 타이밍이 만든 것이다.**

표기 규칙: **[사실]** = 1차·공식 원문이나 API 응답에서 그대로 확인한 내용 · **[벤더 주장]** = 저장소·발표 주체가 스스로 밝힌 수치·성능(독립 재현 없음) · **[외부 주장]** = 제3자 블로그·감사의 주장(직접 재현하지 않음) · **[추론]** = 이 글의 해석 · **[미확인]** = 원문으로 확인하지 못한 것.

⚠️ 이 글은 **2026-12-23 17:42 KST(08:42 UTC) 기준**이다. 대조에 쓴 1차 사료는 ① `anthropics/rattle` GitHub API 메타데이터·커밋·PR·이슈 목록, ② 리포 본문(루트·`rattle/`·`antt/`·`x86-model/`의 README, `rattle/docs/GUIDE.md`, `rattle/docs/THREAT_MODEL.md`, `AGENTS.md`·`CLAUDE.md`, `skills/rattle/SKILL.md`·`skills/antt/SKILL.md`, `rattle/NOTICE`, 예제 README), ③ PR #27·#148·#1473·#819 본문과 Claude Approvals 봇 코멘트, ④ Hacker News 원문(Algolia API로 조회한 점수·댓글 수), ⑤ Anthropic 「Expanding our safeguards on AI research」(2026-12-18), ⑥ 제3자 분석 글(Modestas Valauskas·Gary Gitton·macintog)과 보도(The Register·AI타임스·OfficeChai·Daily Pioneer·The New Stack·The Decoder·TNW)다. **필자는 Rattle 컴파일러를 빌드·실행해 재현하지 않았고**(문서상 4~6시간 빌드), 저장소가 주장하는 성능 수치는 인용한 값이다. GitHub·HN 수치는 조회 시점 값이며 계속 변한다.

---

## 1. 저장소 현황 — "Research preview. Not maintained and not accepting contributions."

README 첫 줄이 프로젝트의 성격을 다 말한다. **"Research preview. Not maintained and not accepting contributions."** 그 아래 경고: Rattle은 보안 감사(security audit)를 받지 않았으므로 신뢰할 수 없거나 악성인 코드의 배포·검증에 쓰면 안 된다. `[사실]` [[2]](#ref-2)

| 항목 | 값 (2026-12-23 17:42 KST 조회) |
| --- | --- |
| 저장소 | `anthropics/rattle` (공개, 조직 `anthropics`) |
| 설명(description) | 없음(`null`) |
| 생성 | 2026-12-17 15:10:54 UTC (= 12-18 00:10 KST) |
| 마지막 push | 2026-12-17 18:59:46 UTC |
| `main` 커밋 | **1개** — `3237c149` "Initial release" (저자 Sujay Jayakar, 2026-12-17 18:59:25 UTC) |
| 릴리스·태그 | 0개 |
| 라이선스 | Apache License 2.0 (루트·`rattle/`·`antt/` 모두 Apache-2.0; 폴더별 `NOTICE`가 다른 조항을 언급) |
| star / fork / 구독 | **31,861** / **2,638** / 233 |
| 크기 | 151,161 KB (약 148 MiB) |
| 이슈·PR | 열린 이슈 392 · 열린 PR 284 (열린 이슈+PR 676) / 전체 이슈 405 · 전체 PR 306 / **병합된 PR 0** |
| 기타 설정 | `has_issues: true`, `has_discussions: false`, `pull_request_creation_policy: "collaborators_only"` |
| GitHub 언어 통계 | Rust 53.7MB, Lean 3.86MB, Python 1.40MB, Starlark 1.07MB, Shell 0.73MB, Agda 0.31MB, C 0.13MB … |

`[사실]` [[1]](#ref-1) [[12]](#ref-12) [[16]](#ref-16)

언어 통계에 `.rt`(Rattle)·`.antt`(AnTT)가 없다는 점을 짚어 둔다. GitHub linguist가 모르는 확장자라 통계에서 빠지고, 남는 파일 중 제일 큰 Rust가 "주 언어"로 찍힌다 — 커뮤니티 감사(Gary Gitton)는 전체 13.28M줄 중 `.antt`/데이터가 10.71M줄, `.rs`가 1.27M줄, `.rt`가 1.31M줄이라고 센다. `[추론]`+`[외부 주장]` [[1]](#ref-1) [[24]](#ref-24)

리포 구조는 크게 넷이다: `rattle/`(언어 컴파일러·프로그램 논리·표준 라이브러리·예제), `antt/`(계약과 증명을 쓰는 의존 타입 이론·증명 보조기), `x86-model/`(x86 프로세서와 Linux 프로세스의 형식 모델, Lean과 AnTT 버전), `skills/`(AI 모델에게 주라고 동봉한 Agent Skills 2종). `[사실]` [[2]](#ref-2) [[9]](#ref-9) [[10]](#ref-10)

## 2. 무엇을 만든 것인가 — 세 산출물과 설계

### 2.1 목표로 걸어 둔 세 가지

README에 적힌 목표는 다음과 같다. 모두 "목표(aims)" 또는 "벤더의 주장"이지 제3자 벤치마크가 아니다. `[사실: README에 적힘]` / `[벤더 주장]` [[2]](#ref-2)

- **정확성(Correctness)**: 일반 목적 프로그램을 타깃 프로세서에서 실행되는 실행 파일 바이트까지 종단 간 검증. 기본으로 메모리 안전성을 포함하고, 대형 시스템의 함수적 정확성 증명까지 확장하며, 환경에 대한 가정을 명시한다.
- **빠른 컴파일**: Rust 대비 디버그 빌드 10배, 증분 모드에서 편집→바이너리 100ms 미만.
- **빠른 바이너리**: Rust만큼 표현력이 있고 OS 커널·드라이버·언어 런타임·분산 시스템에 쓸 수 있으며, LLVM O3와 겨룰 만한 **완전 검증된 자체 호스팅 O3 백엔드**를 갖는다.

README는 이 프로젝트의 동기로 "**LLM이 대부분의 코드를 쓰게 될 때 소프트웨어를 정확하고 안전하게 개발하려면 형식 검증이 핵심 기술**이고, 모델 지능이 올라갈수록 더 복잡한 구현의 증명을 기계화하는 데 모델이 도울 수 있게 설계했다"고 적는다. `[사실: README]` [[2]](#ref-2)

### 2.2 Rattle — 계약을 붙인 Rust 방언

Rattle은 변수 소유권·`&`/`&mut` 대여·구조체·열거형·패턴 매칭·제네릭·트레이트·클로저·`async`까지 Rust처럼 생겼다. 다른 점은 **타입 시스템이 보여 주지 못하는 곳에 증명을 요구한다**는 것. 함수에 `requires`(호출자가 증명)와 `ensures`(함수가 반환하면 성립)를 붙이고, 그 안의 명제는 AnTT로 쓴다. `[사실]` [[4]](#ref-4)

README가 드는 예가 `Vec::at`이다. 호출자가 인덱스가 범위 안임을 증명하므로 함수 안에 경계 검사를 두지 않는다. `[사실]` [[2]](#ref-2)

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

- **검증된 `unsafe`**: `unsafe` 블록도 함께 검증하므로, 외부 코드가 없는 검증된 프로그램에는 UB가 없다고 주장한다. `[벤더 주장]` [[3]](#ref-3)
- **Rust 방언(dialect)**: `#![dialect(Rust)]` 또는 `.rs` 파일로 계약 없는 평범한 Rust 코드를 시작해, 대개 수동 증명 없이 메모리 안전성 증명을 얻는다. `[사실: 문서]` [[4]](#ref-4)
- **검증된 백엔드**: 증명은 소스가 아니라 컴파일러 중간 표현 **MIR**에 대한 것이고, "백엔드의 정리"가 외부 코드 없는 프로그램에 대해 실행 파일까지 정리를 내려 준다. 전단(소스→MIR)은 AnTT 호출을 제외하면 메모리 안전성이 증명돼 있지만 **정확성은 신뢰**한다. `[사실: 문서]` [[3]](#ref-3) [[5]](#ref-5)
- **자체 호스팅 부트스트랩**: 컴파일러는 Rattle로 쓰여 있고, AnTT로 부트스트랩한다. ① Cargo로 AnTT 빌드 → ② AnTT가 AnTT로 쓴 작은 Rattle 컴파일러를 돌려 실제 컴파일러를 만듦 → ③ 컴파일러가 스스로를 여러 번 재빌드해 마지막 두 O3 빌드가 바이트 단위로 같아야 함. 최종 `rattle` 실행 파일은 AnTT·musl을 정적 링크하고 증명을 검사하지 않고 빌드하므로 검증되지 않은 상태이며, 백엔드 증명은 AnTT만으로 따로 다시 검사한다. `[사실]` [[3]](#ref-3)

### 2.3 AnTT — "에이전트가 쓴 코드"를 전제로 설계된 증명 보조기

AnTT(발음 "ant")는 예측적(predicative) 카테시안 큐비컬 타입 이론을 구현한 증명 보조기로, (Cubical) Agda와 cooltt에서 가장 직접적인 영감을 받았다. Rattle의 계약·증명 계층에 쓰인다. `[사실]` [[6]](#ref-6)

- **에이전트 우선 설계**: "주로 에이전트가 작성한 코드로 구성된 대규모 검증 프로젝트"를 염두에 두고, 암시적 인수·인스턴스 해석기를 **예측 가능한 알고리즘**으로 짰다. 대신 사용자가 주석을 더 적어야 할 수 있다. `[사실]` [[6]](#ref-6)
- **특징**: 인덱스드 타입·상위 귀납 타입·계산 내용이 있는 univalence, 프로젝트별로 고전 공리(LEM 등) 선택 가능. `rw`·`simp`·`omega` 같은 전술(tactic)은 Lean처럼 가변 목표 상태를 두지 않고 양방향 타입 검사 규칙으로 검사·합성한다. 선언 단위 병렬·캐시 타입 검사. `[사실]` [[6]](#ref-6)
- **규모**: 콜드 런에서 Lean Mathlib의 거의 전부를 옮긴 라이브러리를 16코어에서 약 6분에 검사(예비). `[벤더 주장]` [[6]](#ref-6)
- **작은 커널**: 정교화기가 만든 각 항을 다시 검사하는 최소 커널이 있다. 빠른 커널과 느린 커널(느린 쪽은 Aeneas로 검증)이 있으며, `antt check`는 빠른 커널·직렬화기·캐시·네이티브 확장·`libc`/`num-bigint`/`mimalloc`·Rust 툴체인을 신뢰한다. 중요한 정리는 새 캐시와 느린 커널로 다시 검사할 수 있다. `[사실]` [[6]](#ref-6)

### 2.4 x86-model — 실제 Linux를 모델 위에서 돌려 본 x86 형식 모델

x86 명령어 디코더·인코더·메모리 순서·페이징·인터럽트·가상 머신을 Lean과 AnTT로 모델링하고, 그 위에 Linux 사용자 프로세스용 `UserMachine` 모델과 실행기(runner), 예제, 작은 검증 컴파일러를 얹었다. Intel·AMD 매뉴얼대로 구현하되 매뉴얼과 다르게 동작한다고 관찰된 일부 칩 계열은 특수화했다고 적는다. `[사실: 문서]` [[7]](#ref-7)

README가 내세우는 시연은 **모델 위에서의 실제 부팅·실행**이다: 리셋에서 셸까지 Linux 부팅(4프로세서), 가상 머신 안에서 Linux 하나 더 부팅, GCC·Python·Java(JIT 포함)·nginx·Doom 실행, 심지어 Lean이 모델 위에서 자기 모델에 관한 증명을 검사. 실행 시간은 각각 3분(nginx)~50분(Lean)으로 적혀 있다. `[벤더 주장]` [[2]](#ref-2) [[7]](#ref-7)

모델은 "실제 시스템이 모델과 같이 동작한다"는 것이 **증명이 아니라 시험**이라고 스스로 못 박는다. Claude에 의한 집중 레드팀과 실제 하드웨어 퍼징을 거쳤다고 한다. `[사실: 문서]` [[7]](#ref-7)

## 3. "끝에서 끝까지"가 실제로 보장하는 것과, 아닌 것

위협 모델(`rattle/docs/THREAT_MODEL.md`)을 그대로 요약하면 이렇다. Rattle은 "신뢰 기반이 옳다면"이라는 전제 아래, 증명 작성자가 부실하거나 지름길을 노려도 **증명을 읽지 않고 프로그램을 신뢰할 수 있게** 설계됐다. 증명에 구멍(hole)을 넣거나 자체 공리를 더할 수 없고, 명세가 `proofs/`에 의존할 수 없다. `[사실]` [[5]](#ref-5)

| 구분 | 내용 |
| --- | --- |
| **보장한다고 말하는 것** (신뢰 기반이 옳다면) | 모든 입력·모든 스레드 스케줄에서 UB 없음 / `main`의 계약 충족(계약이 "패닉 없음"이면 패닉 없음) / `main`이 total이면 스레드 기아 없고 Linux가 런타임 호출에 응답할 때 종료 |
| **보장하지 않는 것** | 시간·메모리 사용량·부채널. I/O 계약은 실제 디스크 결과가 아니라 시스템 콜을 기술함 |
| **여전히 가능한 중단** | 스택·힙·스레드 소진. 백엔드 정리는 "어느 호출에서든 스택 오버플로 허용"을 포함 — 스택만 넘치면 어떤 계약도 즉시 만족한다고 문서는 적는다 |
| **외부 코드(FFI)** | 외부 함수의 계약이 **공리**가 되고, 거짓 공리 하나가 메모리 안전성을 포함한 모든 보장을 무효화. MIR까지만 검증되므로 링커·libc·실행 파일 나머지도 신뢰 |
| **증명 안의 공리** | 배제 중의·선택 공리는 프로젝트가 선택할 수 있고 검증 시 모두 출력. AnTT가 그 둘과 일관적일 것으로 기대하지만 증명된 적 없음 |
| **전단(front end)** | 정확성을 신뢰. **일부 프로그램은 조용히 잘못 컴파일된다**(예: 예상과 다른 메서드 선택). 그래도 증명은 소스가 아니라 전단이 만든 MIR에 대한 것이라 "검증"은 통과한다 |
| **신뢰 기반** | AnTT 커널·정교화기·캐시(커널을 한 줄씩 읽은 사람 없음), 전단, MIR 시맨틱·논리 정의·정리 문장, 표준 라이브러리 계약, x86/Linux 모델(시험만), 드라이버, AnTT·musl을 링크한 `rattle` 실행 파일, Bazel·규칙·캐시·SHA-256 |

`[사실]` [[5]](#ref-5)

문서가 스스로 밝히는 **알려진 구멍**도 적지 않다.

- **오래된 AnTT 캐시**: 허용 공리가 바뀐 뒤 이전에 검사한 파일이 남아 있으면 거짓 명제가 통과한 적이 있다. 저자들은 그런 결함 하나를 수동으로 돌려 거짓 계약을 검증한 적이 있고, 찾은 경로는 이제 거부되거나 공리 출력에 나타나며 Bazel 아래에서는 알려진 것이 없다고 적는다.
- **사용자 정의 공리**: 공리의 일부가 `unfold`·인스턴스·암시 인수 등으로 추론되면 라이브러리 빌드·순서에 따라 의미가 달라질 수 있고, 인공적인 공리로 거짓 계약을 검증한 사례가 있다(Bazel 아래 포함).
- **빌드 중 편집**: 검증 중에 파일을 저장하면 이전 텍스트에 대한 결과가 나올 수 있다.
- **오해를 부르는 계약**: 예를 들어 패턴의 `Some LIMIT`은 `Some`이면 무엇이든 잡는 새 변수를 묶는다.
- **연결되지 않은 라이브러리**: 라이브러리에 증명 안 된 모듈이 있을 수 있고, 일부 검사는 전체 프로그램에서만 돈다.
- **전단의 버그**: AI 에이전트들이 이 폴더의 거의 전부를 공격·감사해 검증된 백엔드에서는 외부 코드 없는 프로그램의 오컴파일을 찾지 못했지만, 전단·FFI·계약에서 수십 개 버그를 찾았고 일부는 아직 공개 목록에 없다. "모든 탐색이 뭔가를 찾았으니 더 있을 것으로 예상하라"고 적는다.

`[사실]` [[5]](#ref-5)

**정리하면** Rattle의 "end-to-end"는 (1) 전단을 신뢰하고, (2) MIR 시맨틱·논리·라이브러리 계약·하드웨어/OS 모델을 신뢰하고, (3) 외부 코드가 없다는 조건 아래에서, 실행 파일 바이트가 그 MIR의 시맨틱을 보존한다는 뜻이다. 이 신뢰 목록을 문서가 정면으로 공개한 것 자체가 이 리포의 눈에 띄는 점이다. `[추론]` [[5]](#ref-5)

## 4. "에이전트가 쓰는 코드"를 겨냥한 흔적

리포 곳곳에 "AI 모델이 쓴 코드"를 1급 사용자로 둔 흔적이 보인다.

- **README의 동기**: "모델 지능이 올라갈수록 더 똑똑한 모델이 점점 복잡해지는 구현의 증명을 기계화하도록 돕는다", "LLM이 대부분의 코드를 쓸 때". `[사실]` [[2]](#ref-2)
- **AnTT의 설계 선택**: "에이전트가 작성한 코드가 주된 대규모 검증"을 전제로 암시 인수·인스턴스 해석을 예측 가능하게. `[사실]` [[6]](#ref-6)
- **동봉된 Agent Skills 2종**: `skills/rattle/SKILL.md`(Rattle 작성·증명·최적화: 계약, 루프 불변식, 열린 목표, 증명 오류), `skills/antt/SKILL.md`(AnTT 정의·증명: 큐비컬 타입 이론, Agda식 문법). 둘 다 Apache-2.0, Agent Skills 형식이라 "AI 모델과 작업할 거면 이 스킬 두 개를 도구의 skills 폴더에 복사하라"고 README가 안내한다. `[사실]` [[2]](#ref-2) [[10]](#ref-10)
- **`AGENTS.md`/`CLAUDE.md`**: "Rattle은 Rust도 Lean도 Agda도 아니니 코드를 쓰기 전에 해당 스킬을 먼저 읽어라", 컴파일러 빌드에 몇 시간이 걸리니 `rattle/build/rattle`이 있는지 먼저 확인하라고 적어 둔다. `CLAUDE.md`는 내용이 `@AGENTS.md` 한 줄이다. `[사실]` [[9]](#ref-9)

창작자 중 한 명인 **Sujay Jayakar**가 HN에 직접 밝힌 내용도 참고할 만하다. 그에 따르면 Rattle은 Ben Driscoll, Rohan Yadav와 함께 만들었고 "초기 리서치 아티팩트로 아이디어를 공유하고 피드백을 받으려고 일찍 공개"했다. "Lean을 개선하지 왜 새 언어냐"는 질문에는 "**Rust처럼 메모리를 직접 다루고 인라인 어셈블리도 하는 표현력**이 목표였고 Lean·Agda·AnTT는 본질적으로 함수형 언어라 그 확장이 자연스럽지 않다, Rust 수준 성능도 쉽게 얻고 싶었다"고 답했다. FFI는 현재 C만 되고, 거버넌스는 당분간 리서치 프리뷰라고 했다. `[사실: 본인 발언]` [[20]](#ref-20)

## 5. 데모와 규모 — 저장소가 내세우는 것

| 산출물 | 저장소의 주장 | 상태 |
| --- | --- | --- |
| 검증된 컴파일러(`exprc`) | 작은 식 언어→x86 Linux 실행 파일. 명세는 인터프리터, 정리는 "Linux가 발행한 바이트를 실행하면 인터프리터가 반환한 값을 출력한다" 한 줄 | `[벤더 주장]` — 저장소의 데모 |
| 검증된 zlib | 같은 500줄 명세를 만족하는 구현 3종(lean-zip 번역·더 빠른 알고리즘·인라인 AVX-512 어셈블리까지 증명). 홀드아웃 42개 파일에서 libdeflate보다 약 1.5배 빠른 압축 해제(예비). Zen 5 한 프로세서에서 튜닝했고 스트리밍·프리셋 사전 등은 미구현이라고 명시 | `[벤더 주장]` — 예비 벤치마크 |
| 검증된 레이 트레이서 | 실수에 대한 렌더링 방정식 명세에서 출발해 부동소수점·SIMD·스레드까지 증명. 빠른 구현은 Intel Embree "근처(ballpark)" | `[벤더 주장]` — 예비 |
| AnTT Mathlib | Lean Mathlib의 거의 전부를 AnTT 라이브러리로 옮겨 정리 230,000개 이상 검사 | `[벤더 주장]` |
| AnTT 위의 리만 가설 증명 | Levent Alpöge가 Claude와 함께 만든 기존 Lean 증명을 1.4GB AnTT 증명 항으로 옮겨 검사. **동료 검토 전** | `[벤더 주장]` |
| x86 모델 | Linux 부팅, GCC·Python·Java JIT·nginx·Doom·Lean 실행 | `[벤더 주장]` — 모델은 시험으로 검증 |

`[벤더 주장]` [[2]](#ref-2) [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8)

반대로 저장소가 스스로 적어 둔 **"아직 없는 것"**(`GUIDE.md#what-is-missing`): `static mut`, `union`, enum의 `repr(C)`, `asm!`, `core::arch`, `include_bytes!`, 절차적 매크로, 빌드 스크립트, 패키지 매니저. 표준 라이브러리는 흔한 타입은 있지만 드문 메서드가 없고 **프로세스를 시작할 수 없다**. `os::linux`는 시스템 콜 일부만 있고 `mmap`·`io_uring`이 없다. 라이브러리 대부분은 메모리 안전성만 증명되고 함수적 계약이 없어 "이터레이터가 무엇을 내놓는가"에 의존하는 증명은 못 한다. 검증된 FFI는 없고(C 호출은 공리), 컴파일러가 증명을 생성하지 못하거나 검사되지 않는 증명을 내는 안전 코드가 있으며, 매우 큰 함수·크레이트는 AnTT 단계 한도를 넘을 수 있다. 제네릭 타입 크기 등 컴파일 타임 검사가 없어 검증된 프로그램도 런타임에 중단될 수 있고, 디버그 정보는 함수 이름뿐이다. `[사실]` [[4]](#ref-4)

## 6. 커뮤니티 반응과 논란 — 실제로 확인되는 것만

### 6.1 타임라인

| 시각(UTC) | 사건 |
| --- | --- |
| 12-17 15:10 | `anthropics/rattle` 생성 |
| 12-17 18:59 | `main` 단일 커밋 `3237c149` "Initial release" push |
| 12-18 16:15 | HN 「Anthropic's Rattle Language」 게시 (`id=50953345`) |
| 12-18 17:24 | 창작자 Sujay Jayakar가 HN에 등장(공동 창작자 Ben Driscoll·Rohan Yadav 소개) |
| 12-18 (날짜) | Anthropic 「Expanding our safeguards on AI research」 발표(공동창업자 Sam McCandlish) |
| 12-18 17:58 | PR #27 **"No Thanks"** 개설 (`bond15`, 1커밋 `7caae6af` "fixed") |
| 12-18 17:58:25 | `claude-approvals[bot]`이 "2,000개 이상 파일 변경"으로 **차단** 코멘트 (개설 15초 후) |
| 12-19 | 파서 버그 3건 분석 글(Modestas Valauskas). MITNC-1.0 라이선스 공개, 커뮤니티 포크 Open Rattle 생성 |
| 12-19 13:52 | PR #148 "Delete all files" 개설 → 12-22 23:33 닫힘 |
| 12-22 21:48:59 | PR #27, `admin-bboswell-a`에 의해 **병합 없이 닫힘** |
| 12-23 17:42 | 조회 시점: PR #27 반응 18,946·댓글 1,820, 열린 PR 284·열린 이슈 392 |

`[사실]` [[1]](#ref-1) [[12]](#ref-12) [[13]](#ref-13) [[14]](#ref-14) [[15]](#ref-15) [[19]](#ref-19) [[20]](#ref-20) [[21]](#ref-21) [[25]](#ref-25) [[26]](#ref-26)

### 6.2 PR #27 "No Thanks" — GitHub에서 가장 반응이 많은 PR

- **내용**: `bond15:version2` → `main`. 0줄 추가, **13,271,239줄 삭제**, **59,151파일**. 커밋 1개, 메시지 "fixed". 본문 첫 문장은 "Have a good day."였다. `[사실]` [[13]](#ref-13)
- **반응(12-23 17:42 KST)**: 총 **18,946** — 👍 11,401 · 😄 2,255 · 🎉 1,523 · ❤️ 1,377 · 🚀 1,083 · 👀 623 · 👎 418 · 🤔 266. 댓글 **1,820**. GitHub 검색 API `is:pr sort:reactions-desc`에서 1위이고, 2위는 `oven-sh/bun` #30412("Rewrite Bun in Rust", 6,209), 3위는 `danielmiessler/SecLists` #155(4,638)다. GitHub가 공식 순위를 따로 매기지는 않지만, 검색 정렬상 1위라는 점은 API로 재현된다. `[사실]` [[13]](#ref-13) [[16]](#ref-16)
- **Claude Approvals 봇**: 개설 15초 만에 "이 PR은 base 대비 2,000개 이상 파일이 바뀌었고 Claude Approvals가 다 나열할 수 없어 평가할 수 없다"며 Blocked. 이 코멘트가 스레드 초반의 표적이 됐다(보도에 따르면 "삭제를 승인해 달라"는 `@claude` 태그와 `/code-review` 시도가 이어졌다). `[사실]` [[14]](#ref-14) [[33]](#ref-33)
- **작성자의 설명(수정 이력)**: "농담이자 충동적 반응"으로 냈고 반응이 커지자 설명을 덧붙였다 — ▲ 형식 검증·논리 분야에서 10년 넘게 일해 온 산업 연구자이자 박사과정생으로서 형식 검증 소프트웨어에 대한 관심이 커진 건 반갑다. ▲ 덜 마음에 드는 것은 **이런 산출물이 PL/타입 이론 연구 커뮤니티의 입력 없이 공개되는 방식**이다. ▲ 내가 아는, 이 개발의 핵심 타입 이론에 기여한 연구자들은 공개 전에 협의받지도, 알지도 못했다. ▲ 밀레니엄 문제 증명 주장 때 본 패턴과 같다. ▲ POPL·CPP·ITP 같은 곳과 소통했으면 한다. 이후 2차 수정에서는 "학계의 사전 동의가 있어야 오픈소스를 공개할 수 있다는 말이 아니다. 문제는 **검증되지 않은 증명·산출물을 쏟아 붓는 것(slop dropping)**"이라고 정리했고, 3차 수정에서는 "Anthropic이 나쁜 PR 주간을 보내는 다른 이유들은 잘 모른다. 다만 이 PR이 항의·분풀이·밈으로 쓰이는 게 재미있을 뿐"이라고 적었다. `[당사자 주장]` [[13]](#ref-13)
- **확인하지 못한 것**: 그 연구자들이 실제로 협의받지 않았는지. Anthropic이나 관련 연구자의 공개 입장도, PR에 대한 Anthropic의 답변도 확인하지 못했다. 한편 README와 `rattle/NOTICE`(1,725줄)는 Rust·RustBelt·Iris·CompCert·cooltt·Agda·LLVM·Mimalloc 등 수십 개 선행 연구·프로젝트를 광범위하게 인용하고 있다 — 인용과 사전 협의는 다른 문제다. `[미확인]` [[2]](#ref-2) [[11]](#ref-11) [[24]](#ref-24)
- **왜 이렇게 됐나**: PR #27은 Anthropic이 「Expanding our safeguards on AI research」를 낸 12-18에 개설됐다. 이 발표는 **차기 Opus부터 LLM 사전학습 연구를 기본 차단**하고, 이미 Fable 5.2부터 공개 모델의 AI R&D 능력 향상을 제한해 왔으며, **내부 연구 모델에는 이런 제한이 없다**는 내용이다. 보도들([[28]](#ref-28) The Register, [[33]](#ref-33) OfficeChai, [[34]](#ref-34) Daily Pioneer, [[29]](#ref-29) AI타임스)은 "Rattle 공개가 Anthropic의 호감 하락 시점과 겹쳤다"고 짚었다. 기술 매체([[30]](#ref-30) The New Stack, [[31]](#ref-31) The Decoder, [[32]](#ref-32) TNW)는 리서치 프리뷰·미감사·기여 거부와 "LLM이 코드를 쓰는 시대"라는 동기를 중심으로 다뤘다. 작성자 본인은 이 흐름과 무관한 동기(연구 커뮤니티 협의 문제)를 말했고, 군중의 반응은 정책 반발과 섞였다. `[사실]`+`[추론]` [[26]](#ref-26) [[33]](#ref-33) [[28]](#ref-28) [[29]](#ref-29)

### 6.3 카피캣·스팸·기술 PR이 뒤섞인 트래커

PR #27 이후 같은 취지의 삭제 PR과 잡담·정치·광고성 이슈가 대량으로 올라왔다. 12-23 조회 기준 **이슈 405건·PR 306건(병합 0), 그중 392개 이슈·284개 PR이 열려 있다**.

- 같은 유형의 PR: #148 "Delete all files"(12-19 개설, 59,151파일 삭제, 12-22 23:33 UTC 닫힘), #126 "Delete all code", #1532·#1674 "Remove all…", #1685·#1702 "No Thanks", #1672 "No thanks Dario" 등. `[사실]` [[15]](#ref-15) [[16]](#ref-16)
- 라이선스 교체 PR: #343 "[MITNC-1.0으로 변경]"(닫힘), #819 "Change license from Apache 2.0 to MIT NO CLAUDE", #1473 "Relicense under MIT + NO CLAUDE License", #1630·#1647 등. `[사실]` [[17]](#ref-17)
- 잡담·비기술 이슈/PR: 중국어로 쓰인 대규모 스레드(#132, #284, #344, #366, #381 등), 영어권 밈 PR 등이 섞였다. 주제와 무관하거나 외설적인 제목도 다수다. `[사실]` [[16]](#ref-16)
- 그와 별개로 **진지한 기술 PR도 있다**: Windows에서 체크아웃 못 하는 경로 이름 고치기(#49), Rust 개발자용 치트시트(#168), `antt` 파서·포맷터 결함 수정(#1534·#1538·#1560·#1602, adityajai119), 증명 합성 도구 제안(#1706) 등. 다만 저장소가 "기여 안 받음"이고 병합된 PR이 0개이므로 반영될 경로는 없다. `[사실]` [[16]](#ref-16)

### 6.4 라이선스 반발 — MIT + NO CLAUDE(MITNC-1.0)

12-19 GitHub 계정 `the-shop`이 **MITNC-1.0**을 공개했다. MIT식 허용 조건을 "**Anthropic, PBC와 계열사·그 직원·크롤러·학습/평가 파이프라인·제품·내부 연구 모델을 제외한** 모두"에게 주고, 텍스트·데이터 마이닝 권리를 유보하는 **source-available** 라이선스다(OSI 오픈소스 정의상 특정인·조직을 배제하므로 오픈소스가 아니라고 스스로 밝힌다). 제작 동기로 Anthropic의 12-18 정책 발표를 지목했다. 12-23 조회 시 `the-shop/mitnc`는 star **22,661**·fork 628, HN 소개 스레드는 2,159점·537댓글이다. `[사실]` [[18]](#ref-18) [[27]](#ref-27)

Rattle 리포에서는 이 라이선스로 바꾸자는 PR이 여러 건(#343, #819, #1473 등) 올라왔지만, **PR은 유지관리자가 병합하지 않는 한 아무 효력이 없고**, Apache-2.0으로 이미 공개된 버전의 권리는 그대로 남는다. 게다가 Anthropic의 저작권을 제3자가 재라이선스할 수 없다. 12-23 조회 시 Rattle의 라이선스는 여전히 Apache-2.0이다. `[사실]`+`[추론]` [[1]](#ref-1) [[17]](#ref-17) [[18]](#ref-18)

### 6.5 커뮤니티 포크 "Open Rattle", 파서 버그 3건, 외부 감사

- **Open Rattle(`openrattleorg/rattle`)**: 12-19 생성. 설명은 "Rattle의 가장 활발히 유지되는 포크, 사람과 AI 에이전트 모두의 기여 개방, Anthropic과 무관". Apache-2.0. 12-23 17:5x 조회 시 star 84·fork 53·열린 이슈 262, 최신 커밋은 12-23 08:40 UTC(#1496 병합)다. 원본이 "기여 안 받음"이라 커뮤니티가 기여 경로를 만든 사례다. `[사실]` [[25]](#ref-25)
- **검증된 파서의 버그 3건**: Modestas Valauskas가 12-19 「Three bugs in Anthropic's verified Rattle parser」에서 제시했다. ① `#[allow(...)]` 같은 힌트가 char 리터럴 앞에 오면 match가 거부됨, ② `trait Shown: spec {}`처럼 계약 키워드와 같은 이름의 트레이트가 마지막 경계(bound)일 때 거부됨, ③ `impl Copy` 반환 타입 뒤 타깃 조항(`for "x86-64-v3"`)이 거부됨. 요지는 "형식 검증은 파서가 **명세**대로 동작함을 증명하지만, 명세가 **작성자의 의도**와 같다는 것은 증명하지 못한다"는 것이다. HN 사용자 gavinray가 컴파일러를 빌드해 세 건을 재현했고, 이 글에 따르면 이 중 두 건이 Open Rattle PR #391에서 고쳐졌고 계약 키워드 버그는 남았다. HN 스레드는 585점·157댓글. `[외부 주장]`(게시자·HN 결론) [[21]](#ref-21)
- **창작자의 반응**: Sujay Jayakar가 해당 HN 스레드에 "개발자의 의도를 형식 명세에 담는 것은 여전히 큰 미해결 설계 문제", "파서에 대한 상위 수준 정리를 어떻게 쓸지 고민되면 시도해 보겠다, AST를 AnTT 안에서 더 내재적으로 타입화하게 될 것"이라고 답했다. `[사실: 본인 발언]` [[21]](#ref-21)
- **"오픈소스 70%" 감사**: Gary Gitton이 12-21(12-22 갱신) 글에서 전체 13.28M줄을 68개 업스트림 리포와 대조해 "70.3%가 오픈소스 포트·형식 명세, 29.7%가 새로 생성된 Rattle 증명·테스트", "GPL/AGPL 파일은 0", "리터럴 복사 흔적은 0.003%"라며, 다만 `powers.rt`의 상수 668개 중 653개가 C++ `fast_float` 표와 같은데 `third_party/` 밖에 있고 `rattle/NOTICE`에 빠졌다고 주장했다. HN 스레드는 235점·93댓글이다. `[외부 주장]`(감사 방법·수치는 직접 검증하지 않음) [[24]](#ref-24)
- **"Rattle이 ML 연구를 구조적으로 막는다" 주장**: macintog라는 블로그가 12-20 "Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work"에서 저정밀 부동소수점 형식(`f16`/`bf16`/`fp8`) 부재, `mmap` 부재, GPU 경로 부재, 단일 프로세스·x86-64 Linux 제한 등을 "의도된 설계 윤곽(architectural contouring)"이라고 주장했다(같은 글에서 "명백한 변조·숨은 프롬프트 인젝션·Anthropic 서버로의 호출은 없다"고도 적는다). HN 26점·12댓글, 관련 X 스레드 312점·99댓글. Sujay는 12-21 HN에서 "이 제한들은 Rust와의 유사성 유지, 형식화의 어려움, 리서치 프리뷰를 내느라 덜어낸 것에서 온다"며, `mmap`은 페이지 테이블 앨리어싱·`SIGBUS`·`volatile` 등 무엇을 메모리 안전성이라 부를지의 어려움 때문에 일단 뺐다고 설명했다. 저장소 자신도 언어·표준 라이브러리 미완성, x86-64 Linux 단일 프로세스, FFI는 C만이라고 명시한다. `[외부 주장]` + `[개발자 반박]` [[22]](#ref-22) [[23]](#ref-23) [[4]](#ref-4)

### 6.6 HN 첫 스레드에서 나온 반응들

12-18 HN 스레드(814점·470댓글)의 정서는 "인상적이지만 왜 또 새 언어인가"에 가깝다. 대표적으로: "Rust 위에 있으면 맞는 길에 있는 것"이라는 반응, "Hoare 논리를 또 재발명한다, 기존 OSS 프로젝트를 키우지 왜", "메모리 안전성을 굳이 따지나, 정확성을 증명하면 더 강한 주장인데", "에이전트가 쓰는 시대의 언어는 결국 랩이 자기들끼리 쓸 언어가 될 것", "Rust에도 이런 결정이 필요하다". 반대로 "x86 프로세서 모델 위에서 Lean이 자기 모델의 증명을 검사한다는 건 굉장하다"는 감탄도 있었다. `[사실: HN 게시물]` [[19]](#ref-19)

## 7. 개발자 관점 — 가져갈 것과 조심할 것

**가져갈 것**

- **"무엇을 신뢰하고 무엇을 검증하는가"를 문서로 분리한 태도.** Rattle의 위협 모델은 전단·커널·기계 모델·드라이버·빌드 도구·링커를 신뢰 기반으로 나열하고, "검증된 `unsafe`", "FFI는 공리", "total이면 종료" 같은 정의를 명시한다. 형식 검증 도구를 평가할 때 그냥 "검증됐다"가 아니라 이 목록을 먼저 보라는 좋은 교본이다. `[사실]` [[5]](#ref-5)
- **에이전트 시대의 개발 산출물 구성.** `AGENTS.md`/`CLAUDE.md` + 스킬 2종 + "계약 먼저, 열린 목표는 정상, 20번 이상 반복" 식의 작업 루프는, 모델에게 증명을 맡기려는 팀이 참고할 만한 형태다. `[사실]` [[9]](#ref-9) [[10]](#ref-10)
- **x86·Linux 형식 모델과 검증된 O3 백엔드**는 Rattle 언어 자체를 쓰지 않아도 다른 형식화 프로젝트에 참고가 될 수 있다고 창작자들도 말한다. 다만 규모와 빌드 비용(4~6시간, 32GiB)은 각오가 필요하다. `[사실]` [[3]](#ref-3) [[20]](#ref-20)

**조심할 것**

- **"Rust 대체"로 읽지 말 것.** 언어·표준 라이브러리는 미완성이고, 타깃은 x86-64 Linux(glibc 없음)뿐이며, 패키지 매니저·빌드 스크립트·절차적 매크로·`asm!`이 없다. Rust 코드를 그대로 옮긴다는 뜻이 아니다. `[사실]` [[4]](#ref-4)
- **"검증됐다"의 범위를 확인할 것.** 전단 오컴파일, FFI 공리, 스택 오버플로 시 계약 무력화, 오래된 캐시, 사용자 정의 공리 문제는 문서가 직접 인정한 구멍이다. 프로덕션 용도로 쓰지 말라는 경고가 README 첫머리에 있다. `[사실]` [[2]](#ref-2) [[5]](#ref-5)
- **성능 숫자는 예비 벤치마크다.** zlib 1.5배, 레이 트레이서 Embree 근처, Mathlib 6분, 빌드 4~6시간 등은 저장소 자체 측정이고 제3자 재현을 확인하지 못했다. `[벤더 주장]`/`[미확인]` [[3]](#ref-3) [[6]](#ref-6) [[8]](#ref-8)
- **리포 소음에 속지 말 것.** PR #27의 반응 1.8만 개는 기술적 찬반이 아니라 Anthropic 정책 반발과 밈이 섞인 지표다. PR·이슈 수도 대부분 잡담이고 병합된 PR은 0개다. `[추론]` [[13]](#ref-13) [[16]](#ref-16)

## 8. 정리

- Rattle은 **Rust 모양의 시스템 언어 + AnTT 증명 보조기 + x86/Linux 형식 모델**을 한 묶음으로 낸 연구 프리뷰다. "LLM이 코드를 대부분 쓰는 시대에 형식 검증을 자동화 도구의 기본값으로 만들겠다"는 목표가 설계 전반(에이전트용 스킬, 예측 가능한 해석기, 계약의 MIR 의미론)에 깔려 있다. [[2]](#ref-2) [[6]](#ref-6) [[10]](#ref-10)
- 보장 범위는 **"신뢰 기반 + 외부 코드 없음 + MIR에서 실행 파일까지"**로 정확히 한정된다. 메모리 안전·계약·(total이면) 종료를 주장하고, 시간·메모리·부채널·자원 소진은 보장하지 않는다. 전단·커널·기계 모델·빌드 도구는 신뢰 대상이다. [[5]](#ref-5)
- 12월 셋째 주의 소란은 **PR #27 "No Thanks"**(-13,271,239줄, 반응 18,946, GitHub PR 반응 1위)가 대표한다. 원래는 삭제 농담이었고, 작성자의 수정 설명은 "연구 커뮤니티와의 협의 없는 논문·증명 공개"를 겨눴다. 같은 날의 AI 연구 제한 정책 발표와 겹치며 반발 표출 창구가 됐고, 스팸·카피캣 PR, MITNC-1.0 라이선스 제안, 커뮤니티 포크 Open Rattle까지 파생됐다. [[13]](#ref-13) [[17]](#ref-17) [[25]](#ref-25) [[26]](#ref-26)
- 지금 할 수 있는 일: 문서로 위협 모델·한계부터 읽고, 성능 주장은 재현 전까지 인용하지 않으며, 정책 논쟁과 기술 검증을 분리해서 보는 것. 저장소의 main은 12-17 이후 그대로이고, 후속 소식은 "더 있기를 기대한다"고 창작자들이 말한 상태다. [[1]](#ref-1) [[20]](#ref-20)

## References

**1차 사료 — anthropics/rattle**

- <a id="ref-1"></a>[1] GitHub, `anthropics/rattle` 저장소와 GitHub REST API 메타데이터(star 31,861·fork 2,638·구독 233·크기 151,161 KB·license Apache-2.0·`pull_request_creation_policy: collaborators_only`, 2026-12-23 17:42 KST 조회) — <https://github.com/anthropics/rattle> · <https://api.github.com/repos/anthropics/rattle>
- <a id="ref-2"></a>[2] Anthropic, `anthropics/rattle` README (main) — <https://github.com/anthropics/rattle/blob/main/README.md>
- <a id="ref-3"></a>[3] Anthropic, `rattle/README.md` — <https://github.com/anthropics/rattle/blob/main/rattle/README.md>
- <a id="ref-4"></a>[4] Anthropic, `rattle/docs/GUIDE.md` — <https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md>
- <a id="ref-5"></a>[5] Anthropic, `rattle/docs/THREAT_MODEL.md` — <https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md>
- <a id="ref-6"></a>[6] Anthropic, `antt/README.md` — <https://github.com/anthropics/rattle/blob/main/antt/README.md>
- <a id="ref-7"></a>[7] Anthropic, `x86-model/README.md` — <https://github.com/anthropics/rattle/blob/main/x86-model/README.md>
- <a id="ref-8"></a>[8] Anthropic, 예제 README 3종 — `rattle/examples/exprc/README.md` <https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md> · `zlib/README.md` <https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md> · `ray_tracer/README.md` <https://github.com/anthropics/rattle/blob/main/rattle/examples/ray_tracer/README.md>
- <a id="ref-9"></a>[9] Anthropic, `AGENTS.md`·`CLAUDE.md` — <https://github.com/anthropics/rattle/blob/main/AGENTS.md> · <https://github.com/anthropics/rattle/blob/main/CLAUDE.md>
- <a id="ref-10"></a>[10] Anthropic, `skills/rattle/SKILL.md`·`skills/antt/SKILL.md` — <https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md> · <https://github.com/anthropics/rattle/blob/main/skills/antt/SKILL.md>
- <a id="ref-11"></a>[11] Anthropic, `rattle/NOTICE`(1,725줄)·`antt/NOTICE.md`(133줄) — <https://github.com/anthropics/rattle/blob/main/rattle/NOTICE> · <https://github.com/anthropics/rattle/blob/main/antt/NOTICE.md>
- <a id="ref-12"></a>[12] GitHub, 커밋 `3237c149` "Initial release" (Sujay Jayakar, 2026-12-17 18:59:25 UTC) — <https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56>

**PR·이슈·라이선스**

- <a id="ref-13"></a>[13] GitHub, PR #27 "No Thanks" (`bond15`, 2026-12-18 17:58:10 UTC 개설, 2026-12-22 21:48:59 UTC `admin-bboswell-a` 닫힘; 커밋 `7caae6af` "fixed"; 59,151파일 −13,271,239줄; 반응 18,946·댓글 1,820 — 2026-12-23 17:42 KST) — <https://github.com/anthropics/rattle/pull/27>
- <a id="ref-14"></a>[14] GitHub, `claude-approvals[bot]` 코멘트(PR #27 첫 코멘트, 2026-12-18 17:58:25 UTC, "2,000개 이상 파일 변경"으로 Blocked; GitHub API `repos/anthropics/rattle/issues/27/comments`로 확인) — <https://github.com/anthropics/rattle/pull/27>
- <a id="ref-15"></a>[15] GitHub, PR #148 "Delete all files" (`matrixjuan748`, 2026-12-19 13:52:30 UTC 개설, 2026-12-22 23:33:58 UTC 닫힘, 댓글 27) — <https://github.com/anthropics/rattle/pull/148>
- <a id="ref-16"></a>[16] GitHub Search API, `repo:anthropics/rattle` 이슈·PR 집계 및 반응순 PR 검색(2026-12-23 17:42–17:50 KST 조회: 열린 이슈 392·열린 PR 284·전체 이슈 405·전체 PR 306·병합 0; PR 반응 1위 #27 18,946, 2위 `oven-sh/bun` #30412 6,209) — <https://api.github.com/search/issues?q=repo:anthropics/rattle+is:pr> · <https://api.github.com/search/issues?q=is:pr+sort:reactions-desc>
- <a id="ref-17"></a>[17] GitHub, 라이선스 교체 PR들 — #819 <https://github.com/anthropics/rattle/pull/819> · #343 <https://github.com/anthropics/rattle/pull/343> · #1473 <https://github.com/anthropics/rattle/pull/1473>
- <a id="ref-18"></a>[18] GitHub, `the-shop/mitnc` — MIT + NO CLAUDE License(MITNC-1.0), 2026-12-19 13:24:49 UTC 생성, star 22,661·fork 628(2026-12-23 조회) — <https://github.com/the-shop/mitnc>

**Hacker News·커뮤니티 분석·포크**

- <a id="ref-19"></a>[19] Hacker News, "Anthropic's Rattle Language" (2026-12-18 16:15 UTC, 814점·470댓글, 2026-12-23 Algolia 조회) — <https://news.ycombinator.com/item?id=50953345>
- <a id="ref-20"></a>[20] Hacker News, 창작자 `sujayakar` 코멘트 "ben driscoll, rohan yadav, and I created rattle…" (2026-12-18 17:24 UTC) 및 같은 스레드 답변들 — <https://news.ycombinator.com/item?id=50954454>
- <a id="ref-21"></a>[21] Modestas Valauskas, "Three bugs in Anthropic's verified Rattle parser" (2026-12-19) — <https://modulovalue.com/blog/bugs-in-a-verified-parser/> · Hacker News "Three bugs in Anthropic's verified Rattle parser" (585점·157댓글) — <https://news.ycombinator.com/item?id=50958822>
- <a id="ref-22"></a>[22] Hacker News, 창작자 `sujayakar` 코멘트(2026-12-21 05:15 UTC, "ML 연구 차단" 주장에 대한 답변) — <https://news.ycombinator.com/item?id=50986058>
- <a id="ref-23"></a>[23] macintog, "Anthropic's Rattle Language Architecture Systematically Bricks Machine Learning Work" (2026-12-20) — <https://macintog.github.io/rattle-ml-audit/> · Hacker News "Anthropic designed Rattle to prevent ML research" (312점·99댓글) — <https://news.ycombinator.com/item?id=50984921> · "…Systematically Bricks ML Work" (26점·12댓글) — <https://news.ycombinator.com/item?id=50982662>
- <a id="ref-24"></a>[24] Gary Gitton, "I Audited Rattle… 70% From Open Source…" (2026-12-21, 12-22 갱신) — <https://www.garygitton.com/notes/rattle-lineage-audit> · Hacker News "Rattle, Anthropic's new language: 70% from open source, under 6% net-new code?" (235점·93댓글) — <https://news.ycombinator.com/item?id=51010508>
- <a id="ref-25"></a>[25] GitHub, `openrattleorg/rattle` ("Open Rattle", 2026-12-19 생성, star 84·fork 53·열린 이슈 262, 최신 커밋 2026-12-23 08:40 UTC) — <https://github.com/openrattleorg/rattle>
- <a id="ref-27"></a>[27] Hacker News, "MIT + NO CLAUDE License (MITNC-1.0)" (2026-12-19 16:14 UTC, 2,159점·537댓글) — <https://news.ycombinator.com/item?id=50966598>

**정책 발표·언론 보도**

- <a id="ref-26"></a>[26] Anthropic, Sam McCandlish, "Expanding our safeguards on AI research" (2026-12-18) — <https://www.anthropic.com/news/expanding-safeguards-ai-research>
- <a id="ref-28"></a>[28] The Register, Joab Jackson, "Anthropic's AI-first language rattles suspicious programmers" (2026-12-21 22:07 UTC) — <https://www.theregister.com/devops/2026/12/21/anthropics-ai-first-language-rattles-suspicious-programmers/5318058>
- <a id="ref-29"></a>[29] AI타임스, 박찬, 「앤트로픽에 쏟아진 개발자 반발…코드 삭제 제안 역대 최다 반응」 (2026-12-22 18:08 KST) — <https://www.aitimes.com/news/articleView.html?idxno=218746>
- <a id="ref-30"></a>[30] The New Stack, Amanda Caswell, "Anthropic built a programming language to verify AI-generated code — but there's a catch" (2026-12-19) — <https://thenewstack.io/anthropic-rattle-verified-language/>
- <a id="ref-31"></a>[31] The Decoder, Manuel Uth, "Anthropic built Rattle, a Rust-inspired language that formally verifies code down to machine level" (2026-12-19) — <https://the-decoder.com/anthropic-built-rattle-a-rust-inspired-language-that-formally-verifies-code-down-to-machine-level/>
- <a id="ref-32"></a>[32] The Next Web, Ana Maria Constantin, "Anthropic releases Rattle, a language for proving code down to the bytes" (2026-12-20) — <https://thenextweb.com/news/anthropic-rattle-programming-language-formal-verification>
- <a id="ref-33"></a>[33] OfficeChai, "'No Thanks': A PR Deleting Every Line of Anthropic's Rattle Becomes the Internet's Way of Venting at Anthropic" (2026-12-20) — <https://officechai.com/ai/no-thanks-a-pr-deleting-every-line-of-anthropics-rattle-becomes-the-internets-way-of-venting-at-anthropic/>
- <a id="ref-34"></a>[34] Daily Pioneer, Mithun MK, "Anthropic faces licence backlash and prank PR over Rattle" (2026-12-21 07:25 UTC) — <https://dailypioneer.com/technology/developers-hit-back-at-anthropic-with-a-no-claude-licence-and-a-joke-pull-request>
