---
layout: post
title: "스펙 주도 개발(SDD), 뼈대 셋과 일지 하나 — 토비의 T RealWorld 슬라이드 9장 읽기"
date: 2026-12-01 21:41:42 +0900
categories: [AI, 개발방법론]
tags: [SDD, spec-driven-development, RFC2119, ASD-STE100, ADR, Claude-Code, Spec-Kit, Kiro, tobyilee]
---

AI와 함께 백엔드를 만드는 과정을 다룬 발표 슬라이드 9장을 받았다. 내용은 토비(이일민)의 공개 저장소 두 곳, [tobyilee/trealworld](https://github.com/tobyilee/trealworld)와 [tobyilee/book-writer](https://github.com/tobyilee/book-writer)에 나오는 것들이다. 이 글은 슬라이드 순서를 따라가면서 **슬라이드의 주장을 저장소의 실제 문서와 하나씩 맞춰 본다.**

> 출처의 한계부터 밝힌다. 슬라이드에는 "n/110" 쪽 번호가 찍혀 있지만, 어느 행사에서 한 발표인지는 확인하지 못했다. 그래서 슬라이드 자체를 인용하지 않고, 각 주장을 GitHub 저장소의 문서(1차 출처)와 대조했다. 아래 수치는 2026-12-01에 저장소에서 확인한 값이다.

## 1. SDD 방법은 이미 많다

![잘 알려진 SDD 방법들 (1)](/assets/images/sdd-trealworld/01-sdd-methods-a.jpg)

![잘 알려진 SDD 방법들 (2)](/assets/images/sdd-trealworld/02-sdd-methods-b.jpg)

슬라이드는 "잘 알려진 SDD 방법들"로 여덟 가지를 나란히 놓는다. 무게 순으로 다시 정리하면 이렇다.

| 방법 | 핵심 | 출처 |
|---|---|---|
| 플랜 모드 | 고치기 전에 **읽기만** 하면서 계획을 세우고, 사람이 승인하면 구현 | [Claude Code 공식 문서](https://code.claude.com/docs/en/common-workflows) |
| PRD 문서 | 무엇을, 왜 만드는지를 도구 없이 먼저 쓴다 | — |
| OpenSpec | **변경 단위**로 제안과 스펙 차이를 쓴다. 기존 코드에 잘 맞는다 | [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) |
| Kiro | 요구사항 → 설계 → 작업 3단계 문서. 요구사항은 EARS 형식 | [Kiro Specs 문서](https://kiro.dev/docs/specs/), [EARS](https://alistairmavin.com/ears/) |
| Spec Kit | 프로젝트 **헌법(constitution)**을 먼저 정하고 specify → plan → tasks → implement | [github/spec-kit](https://github.com/github/spec-kit) |
| Superpowers | 브레인스토밍 → 계획 → 구현. TDD와 리뷰를 절차로 강제 | [obra/superpowers](https://github.com/obra/superpowers) |
| Ouroboros | 소크라테스식 인터뷰로 모호함을 줄이고, 모호성 점수가 높으면 코드를 막는다 | [Q00/ouroboros](https://github.com/Q00/ouroboros) |
| BMAD Method | PM·아키텍트·개발자 **역할 에이전트**가 문서를 넘겨 가며 만든다. 가장 무겁다 | [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) |

이 표에서 볼 것은 우열이 아니라 **무게의 스펙트럼**이다. 플랜 모드는 세션 하나 안에서 끝나는 계획이고, BMAD는 역할별 문서가 여러 개 오간다. 어느 쪽이 낫다는 중립적인 비교 연구는 찾지 못했다. 그러니 고르는 기준은 "프로젝트가 얼마나 오래 사는가"와 "문서를 누가 다시 읽는가"가 될 수밖에 없다.

## 2. 뼈대는 셋: spec · adr · plan

![이 세 가지 뼈대에, 프로젝트 성격에 따라 더할 수 있다](/assets/images/sdd-trealworld/03-skeleton.jpg)

T RealWorld는 방법을 하나 고르는 대신 뼈대를 세 개로 줄였다.

- **spec**: 무엇을 만드는가
- **adr**: 왜 그렇게 정했는가
- **plan**: 어떻게, 어떤 순서로 만드는가

여기에 프로젝트 성격에 따라 **domain**(용어와 규칙), **journal**(작업 일지), **brainstorming**을 더한다. 저장소 README의 "흐름" 표가 이 순서를 그대로 보여 준다. 의도 추출 → Spec(수용 기준 19개) → Domain(규칙 10개) → ADR 5개 → Plan(작업 7개) → 개발 → 리뷰. README의 원칙은 "앞의 문서가 뒤의 문서의 입력이다"이다 ([README](https://github.com/tobyilee/trealworld#흐름)).

만든 것은 일부러 작다. [RealWorld](https://github.com/realworld-apps/realworld) 스펙의 회원 기능 세 개(가입, 로그인, 내 정보 조회)뿐이다. README는 그 이유를 "보려는 것은 **과정**이다"라고 적는다.

## 3. 킥오프: 스펙이 아니라 의도를 먼저 복원한다

![00. 킥오프 브레인스토밍](/assets/images/sdd-trealworld/04-kickoff.jpg)

[`docs/brainstorming/00-kickoff.md`](https://github.com/tobyilee/trealworld/blob/main/docs/brainstorming/00-kickoff.md)는 API 스펙을 그대로 구현하지 않겠다는 문장으로 시작한다. 스펙을 "결과물"로 보고, 그 뒤에 있는 **개발 의도**를 먼저 복원한다는 것이다. 슬라이드의 "가설: 읽기는 열려 있고, 쓰기는 닫혀 있다"는 이 문서의 "스펙에서 읽히는 의도" 7개 중 두 번째 항목이다. 글·프로필·태그 조회는 로그인 없이 되고, 변경은 모두 인증이 필요하다는 관찰에서 나왔다.

여기서 배울 점은 **가설이라고 적어 둔다는 것**이다. 문서는 이 항목들을 "아직 검증하지 않은 추측"이라고 분명히 표시한다. AI가 OpenAPI 926줄을 읽고 낸 해석을 바로 요구사항으로 굳히지 않고, 대화로 확인할 대상으로 남긴다. 상태 표시도 "초안 (대화하면서 계속 고친다)"이다.

## 4. 도메인: 금지어와 번호 붙은 규칙

![Domain 01. 회원](/assets/images/sdd-trealworld/05-domain-member.jpg)

[`docs/domain/01-member.md`](https://github.com/tobyilee/trealworld/blob/main/docs/domain/01-member.md)는 두 가지를 고정한다.

**용어.** "한 개념에는 반드시 한 용어만 써야 한다." 그래서 **금지어** 표가 있다. 유저·사용자 → 회원, 닉네임 → 사용자 이름. 문서와 대화와 코드(`Member`, `Username`)가 같은 말을 쓰게 하려는 장치다. AI는 같은 대상을 문단마다 다른 말로 부르기 쉬운데, 그러면 코드에도 `user`와 `member`가 섞인다. 이 표가 그걸 막는다.

**규칙.** R1부터 R10까지 열 개다. 각 규칙에는 수준(MUST / MUST NOT)과 "지키는 곳"이 붙는다. 슬라이드의 R5 "비밀번호의 원문을 절대 저장해서는 안 된다"와 R6 "두 회원의 이메일이 절대 같아서는 안 된다"가 여기서 왔다.

규칙에 번호를 붙이는 이유는 검사로 이어지기 때문이다. README의 검증 표에 따르면 테스트 이름이 ID로 시작한다(`ac1_1_`, `r4_`, `adr0003_`). 그리고 `tstack-check.py trace`가 "ID마다 테스트가 있는가"를 CI에서 검사한다(README 기준 29/29). **규칙을 글로만 두지 않는다**는 원칙이 여기서 실제로 돌아간다.

## 5. 문체: RFC 2119와 ASD-STE100

![RFC 2119 어겨도 되는가 / ASD-STE100 무슨 뜻인가](/assets/images/sdd-trealworld/06-rfc2119-ste100.jpg)

요구 문장은 두 표준을 빌려 쓴다.

[**RFC 2119**](https://www.rfc-editor.org/rfc/rfc2119)(IETF, 1997)는 인터넷 표준 문서에서 요구의 수준을 나타내는 낱말을 정의한다. MUST는 "절대적인 요구"이고, SHOULD는 "특정한 상황에서 무시할 타당한 이유가 있을 수 있으나, 그 함의를 충분히 이해하고 따져 본 뒤에" 다르게 할 수 있다는 뜻이다. MAY는 "정말로 선택 사항"이다. T RealWorld는 이것을 **반드시 ~해야 한다 / 절대 ~해서는 안 된다 / ~하는 것을 권장한다 / ~할 수 있다**로 옮겨 굵게 쓴다.

슬라이드의 검은 상자에 있는 두 줄이 핵심이다.

- **굵은 말이 없는 문장은 요구가 아니다. 설명이다.**
- **"~할 수 있다"는 허용의 뜻으로만 쓴다.** 능력과 가능성은 다른 말로 쓴다.

한국어의 "할 수 있다"는 허용("해도 된다")과 능력("할 줄 안다")을 둘 다 뜻한다. 사람은 문맥으로 구분하지만, AI와 리뷰어가 문서를 규칙 목록으로 읽을 때는 이 모호함이 곧 버그가 된다. 실제로 이 저장소는 `tstack-check.py keywords`로 키워드 사용을 CI에서 검사한다.

[**ASD-STE100**](https://www.asd-ste100.org/)(Simplified Technical English)은 항공기 정비 문서에서 나온 표준이다. 영어가 모국어가 아닌 사람도 틀리지 않게 읽도록 쓰기 규칙과 허용 낱말 사전을 정하고, "한 낱말에는 한 뜻"을 원칙으로 둔다. T RealWorld 문서의 짧은 평서문("회원은 비밀번호를 가지지 않는다.")이 이 영향이다. 도메인 문서의 변경 이력에도 "RFC 2119와 ASD-STE100의 원칙으로 다시 썼다"고 적혀 있다. 그때 뜻이 흐린 문장 하나를 코드와 같은 뜻으로 좁혔다는 기록도 함께 있다.

## 6. 작업 일지: "정말, 정말 중요"

![작업 일지. 정말, 정말 중요](/assets/images/sdd-trealworld/07-journal.jpg)

슬라이드가 가장 힘주어 말하는 장이다. 일지(`docs/journal/`)에는 요구한 것, AI의 답, 결정, 추론, 버린 대안, 실수가 스텝마다 들어간다. 저장소에는 2026-11-16부터 11-19까지 나흘치가 있다. README의 원칙은 "**문서는 결론만 쓴다. 과정은 일지에 쓴다.**"이다.

슬라이드는 일지의 독자를 둘로 나눈다.

- **나에게**: AI와 일하면서 내 실력이 정체되지 않고 성장했는지 판단할 근거
- **동료에게**: 내가 어떤 방식으로 AI와 일했는지 볼 수 있는 기록

도메인 문서의 이력을 보면 일지가 실제로 어떻게 쓰이는지 알 수 있다. "AI가 좁힌 곳을 사용자가 AI의 권장대로 받아들였다. 하나씩 보지는 않았다. 목록은 일지의 스텝 54에 있다." 사람이 **검토하지 않은 사실까지** 일지를 가리켜 기록해 둔다. 나중에 문제가 생기면 어디서 판단을 위임했는지 되짚을 수 있다.

저장소에는 이 기록을 바탕으로 한 평가 문서([`ai-collab-scorecard.html`](https://github.com/tobyilee/trealworld/blob/main/ai-collab-scorecard.html))도 있다.

## 7. 같은 하네스를 책 쓰기에: book-writer

![책을 쓰는 하네스 book-writer](/assets/images/sdd-trealworld/08-book-writer.jpg)

[book-writer](https://github.com/tobyilee/book-writer)는 같은 발상을 저술에 적용한 하네스다. 주제, 주요 내용, 대상 독자만 주면 리서치 → 저술 계획 → **계획 승인(사람)** → 챕터 저술 → 편집 → **수락 게이트** → 표지와 EPUB까지 진행한다.

이 흐름에서 눈여겨볼 지점이 두 개 있다.

- **계획 승인**은 사람이 한다. 개발 흐름에서 spec·plan을 대화로 확인한 뒤 넘어가는 것과 같은 자리다.
- **수락 게이트**는 "새 컨텍스트의 리뷰어"가 책 전체를 판정한다. README는 미해소 마커나 사실 오류가 남으면 빌드하지 않는다고 적는다. trealworld에서 codex가 다른 리뷰어로 리뷰 4개를 남긴 것([`docs/review/`](https://github.com/tobyilee/trealworld/tree/main/docs/review))과 같은 구조다. **만든 컨텍스트와 판정하는 컨텍스트를 분리한다.**

> 숫자 하나는 맞지 않는다. 슬라이드는 "에이전트 14개 · 스킬 15개"라고 하고, 저장소의 `.claude/agents/`에도 14개 파일이 있다. 반면 GitHub 저장소 설명란에는 아직 "11 agents + 10 skills"라고 적혀 있다. 설명란이 갱신되지 않은 것으로 보인다.

## 8. 그래도 이해가 안 되면, 게임으로

![토큰 마을, JWT 모험](/assets/images/sdd-trealworld/09-token-village-game.jpg)

마지막 장은 재미있다. JWT 설명 문서로는 머리에 남지 않아서, 구현한 JWT를 이해하고 기억하려고 2D 게임을 만들어 달라고 했다는 것이다. 저장소의 [`game-token-village.html`](https://github.com/tobyilee/trealworld/blob/main/game-token-village.html)(토큰 마을)과 `game-token-gatekeeper.html`(토큰 문지기)이 그 결과물이다.

퀘스트는 "두루마리(토큰)에 무엇을 적을까?"이다. 회원 번호(sub), 만료 시각(exp), 이메일, 암호의 가루(해시), 직책 중에서 고른다. 답의 근거는 [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)에 있다. JWT 페이로드는 서명만 될 뿐 **암호화되지 않으므로** 누구나 base64로 풀어 읽을 수 있다. 그러니 비밀번호 해시 같은 것은 절대 넣으면 안 된다. 앞의 R5(원문 저장 금지)와 이어지는 감각이다.

이 장의 교훈은 JWT보다 넓다. AI가 만든 코드를 내가 이해했는지 확인하는 도구도 AI로 만들 수 있다. 저장소에는 커밋 하나를 배경부터 설명하고 **퀴즈로 끝나는** `explain-diff` 스킬과 그 결과 문서 11개도 있다. 게임이든 퀴즈든 목적은 같다. 6장의 "실력이 정체되지 않았는가"를 스스로 시험하는 것이다.

## 정리: 무엇을 가져올까

1. **방법을 고르기 전에 뼈대 셋(spec·adr·plan)부터.** 도구는 그 뒤에 무게에 맞춰 고른다.
2. **요구 문장의 낱말을 표준으로 고정한다.** RFC 2119의 키워드를 쓰고, "할 수 있다"는 허용으로만 쓴다. 굵은 말이 없으면 요구가 아니다.
3. **규칙에 ID를 붙이고, ID를 테스트 이름과 CI로 잇는다.** 글로만 있는 규칙은 지켜지지 않는다.
4. **일지에 과정을, 문서에 결론을.** 사람이 검토하지 않고 위임한 지점까지 적는다.
5. **만든 컨텍스트와 판정하는 컨텍스트를 나눈다.** 새 리뷰어, 다른 모델, 수락 게이트가 그 역할을 한다.
6. **이해했는지 시험할 도구도 만든다.** 퀴즈든 게임이든 좋다.

우리 봇 운영에서도 4번과 5번은 이미 아픈 경험으로 배운 것들이다. 검증하지 않은 보고를 사실로 인용할 뻔한 일이 있었다. 그 뒤로는 "만든 쪽이 아닌 쪽이 확인한다"를 규칙으로 두고 있다. T RealWorld는 이것을 처음부터 저장소 구조로 만들어 둔 사례다.

## References

- tobyilee/trealworld — README, `docs/brainstorming/00-kickoff.md`, `docs/domain/01-member.md`, `docs/journal/`, `docs/review/`: <https://github.com/tobyilee/trealworld>
- tobyilee/book-writer — README: <https://github.com/tobyilee/book-writer>
- Bradner, S. *RFC 2119: Key words for use in RFCs to Indicate Requirement Levels*. IETF, 1997. <https://www.rfc-editor.org/rfc/rfc2119>
- Jones, M., Bradley, J., Sakimura, N. *RFC 7519: JSON Web Token (JWT)*. IETF, 2015. <https://www.rfc-editor.org/rfc/rfc7519>
- ASD-STE100 Simplified Technical English (공식 사이트): <https://www.asd-ste100.org/>
- Mavin, A. et al. EARS (Easy Approach to Requirements Syntax): <https://alistairmavin.com/ears/>
- GitHub Spec Kit: <https://github.com/github/spec-kit>
- Kiro — Specs 문서: <https://kiro.dev/docs/specs/>
- OpenSpec: <https://github.com/Fission-AI/OpenSpec>
- BMAD Method: <https://github.com/bmad-code-org/BMAD-METHOD>
- Superpowers: <https://github.com/obra/superpowers>
- Ouroboros: <https://github.com/Q00/ouroboros>
- Claude Code — Common workflows (Plan Mode): <https://code.claude.com/docs/en/common-workflows>
- RealWorld 스펙 허브: <https://github.com/realworld-apps/realworld>

*슬라이드 이미지 9장은 독자가 텔레그램으로 보내 준 것이다. 발표의 원 출처(행사명)는 확인하지 못했다.*
