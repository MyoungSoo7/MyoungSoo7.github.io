---
layout: post
title: "'한 번 더 확인해'가 비용 23%를 올린다? — Anthropic 「Unhobbling agent harnesses」 원문과 X 게시물 대조"
date: 2026-12-12 19:30:00 +0900
categories: [AI, ClaudeCode]
tags: [ClaudeCode, 프롬프트, CLAUDE.md, 스킬, 하네스, prompt-audit, AI에이전트]
---

> **요약.** X에 "Anthropic이 Claude의 발목을 잡는 프롬프트 작성법을 정리했다"는 글이 돌았다. "한 번 더 확인해" +23%, 도구마다 다른 AI 검사 +89%, 서브 에이전트 필수 위임 +55%, "매번 신중하게" +11%. 원문은 claude.dev 블로그의 **「Unhobbling agent harnesses」**(Lance Martin, 2026-12-08)다. 읽어 보니 **네 숫자와 `/doctor prompt-audit` 명령은 원문 그대로**다. 다만 "모두 정확도가 오르지 않았다"는 두 실험에만 해당하고, 숫자는 Anthropic이 스스로 "장난감(toy)"이라 부른 고객지원 벤치마크에서 나왔다. 내 CLAUDE.md에 바로 옮기기 전에 그 조건을 알고 가자.

⚠️ 이 글의 수치는 모두 원문이 밝힌 **Anthropic 내부 벤치마크** 결과다. 필자가 재현한 값이 아니다. 원문은 2026-12-12에 읽었다.

---

## 출발점: X 게시물

![Claude Code Studio의 X 게시물 캡처(일본어 원문의 한국어 번역 표시)](/assets/images/claude-prompt-habits/01-x-post-claude-code-studio.jpg)

*출처: X 계정 Claude Code Studio의 게시물. 일본어 원문을 X가 한국어로 번역해 보여 준 화면이고, 아래쪽은 잘려 있다.*

CLAUDE.md와 스킬을 꾸준히 손봐 온 사람일수록 뜨끔한 내용이다. 나도 "반드시", "IMPORTANT"를 꽤 써 왔다. 그래서 원문을 찾아 숫자 하나하나를 대조했다.

## 원문은 어디에 있나

- 제목: **Unhobbling agent harnesses**
- 글쓴이: Lance Martin, 2026-12-08, claude.dev 블로그 Playbooks
- 주소: <https://claude.dev/blog/unhobbling-agent-harnesses/>

게시물은 "Anthropic 공식 계정이 기사를 냈다"고 했다. X 계정 쪽 글은 열어 보지 못했고, 확인한 것은 claude.dev 블로그 글이다. 이 블로그가 Anthropic 것이라는 근거는 두 가지다. 글이 Anthropic을 "우리"로 쓰고, Anthropic의 공식 스킬 저장소(anthropics/skills)의 claude-api 스킬 문서가 claude.dev를 first-party 출처로 적어 둔다. InfoQ도 2026-12-10에 "Anthropic이 공개한 플레이북"으로 보도했다.

제목의 unhobbling은 "족쇄를 푼다"는 뜻이다. 핵심 문장은 이것이다.

> 하네스는 구조를 더하는 일과 Claude의 길을 비켜 주는 일 사이에서 균형을 잡아야 한다. Claude가 똑똑해질수록 더는 도움이 안 되는 구조를 걷어 내는 게 중요하다.

## 게시물 주장 vs 원문

| 게시물의 주장 | 원문 확인 결과 |
|---|---|
| "한 번 더 확인해"라고 거듭 강조 → 비용 약 23% 증가 | ⚠️ 숫자는 맞다. 실제 실험은 문구 반복이 아니라 **"환불·에스컬레이션 뒤에는 주문을 다시 조회하라"는 의례(ritual)** 를 넣은 것이다. 티켓당 1.59¢ → 1.95¢, 44개 티켓 평균. 성능 향상 없음 |
| 도구를 쓸 때마다 다른 AI가 검사 → 약 89% 증가 | ✅ 모든 도구 호출을 검사하는 리뷰어 모델. 1.81¢ → 3.42¢. 정확도 개선 없음 |
| 조사를 서브 에이전트에 맡기는 것을 "필수"로 → 약 55% 증가 | ✅ 사실 조사를 전문 에이전트에 **반드시** 보내게 한 경우. "쓸 수 있게만 둔" 하네스 대비 1.63¢ → 2.52¢. 전문 에이전트가 따로 조회하고, Claude도 같은 주문을 또 조회하는 일이 잦았다 |
| "매번 무조건 신중하게" → 약 11% 증가 | ✅ "모든 티켓에서 각별히 신중하라". 환불 티켓마다 환불 이력 조회가 붙어 1.59¢ → 1.77¢ |
| 모두 고객 문의 응대 모의 테스트로 측정 | ✅ 원문 표현은 "toy support-desk benchmark". 티켓·주문 조회·환불·에스컬레이션이 있는 작은 내부 벤치마크다 |
| 거듭 강조하거나 검사를 추가해도 정확도는 오르지 않았다 | ⚠️ 정확도·성능을 밝힌 실험은 **의례(23%)와 리뷰어(89%) 두 개뿐**이다. 위임(55%)과 "신중하게"(11%)는 비용만 보고했다 |
| `claude update` → `claude` → `/doctor prompt-audit` | ✅ 원문에 그대로 있다. Claude Code 변경 기록상 **v2.1.283**에서 추가됐고 `/checkup prompt-audit`로도 부른다 |
| Claude Code도 Opus 5·Fable 5용 시스템 프롬프트를 80% 이상 줄였고 코딩 점수는 그대로 | ✅ "Claude Opus 5, Claude Fable 5 같은 모델에서 Claude Code는 시스템 프롬프트의 80% 이상을 걷어 냈고, 코딩 평가에서 측정 가능한 손실은 없었다" |
| 절차·IMPORTANT·MUST 대신 "목표·이유·완료 조건"을 준다 | ✅ "Claude에게 목표와 그 이유, 완료 기준을 주라. 순서나 빠짐없음이 중요할 때가 아니면 단계를 정해 주지 마라." CRITICAL도 같은 부류로 묶었다 |
| 내용이 얕으면 더 쓰기 전에 effort를 높여라 | ✅ "결과가 얕아 보이면 지시를 더하기 전에 effort부터 올려 보라" |
| claude-api의 harness-audit로 하네스 자체도 점검 | ✅ `/claude-api harness-audit`. anthropics/skills 저장소의 claude-api 스킬에 harness-audit 문서가 있다. 게시물 캡처가 잘려 나머지 문장은 확인하지 못했다 |
| 잘못된 작성법 8가지를 일부러 넣고 점검으로 고치면 비용 약 23% 감소, 정확도 99.1% → 99.9% | ✅ 2.23¢ → 1.72¢, 정확도 약 0.8%p 상승. 단 프롬프트 패턴 5개 + 하네스 패턴 3개를 **하나씩** 심어 잰 평균이고, 원문이 직접 "우리가 심은 패턴이니 예시로만 보라"고 적었다 |

## 숫자를 조건과 함께 읽기

네 실험의 기준선이 모두 같지 않다. 각 실험은 **자기 기준 하네스**와 비교한 값이다.

| 실험 | 기준 | 넣은 뒤 | 증가 | 정확도·성능 |
|---|---|---|---|---|
| 검증 의례(주문 재조회) | 1.59¢ | 1.95¢ | 약 23% | 향상 없음 |
| 모든 도구 호출에 리뷰어 | 1.81¢ | 3.42¢ | 약 89% | 개선 없음 |
| 사실 조사 필수 위임 | 1.63¢ | 2.52¢ | 약 55% | 언급 없음 |
| "각별히 신중하라" | 1.59¢ | 1.77¢ | 약 11% | 언급 없음 |

실험 모델을 밝힌 것은 검증 의례 하나다(Claude Opus 5.5). 나머지는 모델명을 적지 않았다.

비용보다 더 눈에 띈 숫자는 따로 있다. 12개 티켓짜리 근무 시간에 **6,000토큰 예산을 카운트다운으로 보여 주면** 뒤쪽 티켓 해결률이 41%(90개 중 37개)에 그쳤다. 40,000토큰이면 100%(90개 중 90개)였다. 한도를 강제하지도 않았는데 Claude가 일찍 멈추고 아무도 안 읽는 인계 메모를 남겼다고 한다. "토큰 아끼라"는 한 줄이 결과를 반 토막 낼 수 있다는 얘기다.

## 원문이 꼽은 9가지 습관

| 묶음 | 습관 | 원문 권고 |
|---|---|---|
| 이미 메워진 빈틈을 또 메움 | 1. 검증 의례("다시 확인해") | 끝난 작업을 명확한 완료 기준으로 점검. 중간 확인 지시는 빼기 |
| | 2. 중복 리뷰 단계 | 도구 호출마다 말고 마지막에 한 번 완료 점검 |
| | 3. 추론 비계(`<brainstorm>` 태그, think 도구) | 빼기. Opus 5.5에서는 추론을 글로 쓰라는 지시가 요청 거절로 이어질 수도 있다고 원문이 적었다 |
| 푸는 방법을 지시함 | 4. 고정 절차 | 목표·이유·완료 기준. 순서가 중요할 때만 단계 지정 |
| | 5. 좁은 도구 | 셸·SQL처럼 단순한 범용 도구. 경계를 지키는 도구는 유지 |
| | 6. 잘못 맞춘 서브 에이전트 | 필수 위임과 조직도 같은 고정 역할 피하기. 위임이 언제 이득인지 알려 주기 |
| 자원 신호를 숨기거나 왜곡 | 7. 작은 토큰 예산 | 실제 시간·토큰 한도를 보여 주고, 하드 한도는 안전장치로만 |
| | 8. 시간 감각 없음 | 경과 시간과 한도를 보여 주기 |
| | 9. 부스터(IMPORTANT, MUST, CRITICAL) | effort로 조절. 얕으면 effort부터 |

5번의 예로 든 것이 흥미롭다. 페르마의 마지막 정리 형식화 작업에서 좁은 메시징 도구를 공유 SQL DB로 바꿨더니 Claude가 테이블을 직접 만들어 썼고, 출력 토큰은 이전 실행의 3분의 1로 줄었다고 한다.

## 남겨도 되는 규칙

"전부 지워라"는 글이 아니다. 원문은 남길 규칙의 조건도 적었다.

- 남기는 규칙에는 **언제 적용되고 왜 필요한지**를 같이 적는다. 낡은 규칙은 지운다.
- 일찍 멈추지 않게 하려면 피할 멈춤의 종류를 말하되, **필수 승인 절차는 유지**한다.
- 무인 실행에는 문제를 보고할 도구를 준다. 파일이 없거나, 자격 증명이 안 되거나, 도구가 오류 없이 실패하는 경우를 알릴 통로다.

결제·정산처럼 사람의 승인이 꼭 필요한 업무에서는 마지막 두 줄이 특히 중요하다. 승인 게이트는 "구조"가 아니라 **업무 규칙**이다. 이걸 부스터와 같이 걷어 내면 안 된다.

## 점검 명령 세 가지

| 대상 | 명령 | 하는 일 |
|---|---|---|
| Claude Code 설정(CLAUDE.md, 스킬, 에이전트, 커맨드) | `/doctor prompt-audit` | 예전 모델용 문구를 찾아 diff로 제안 |
| Claude API로 만든 앱의 프롬프트·도구 설명·스킬 | `/claude-api prompt-audit` | 같은 기준으로 앱 프롬프트 점검 |
| 하네스 코드 자체 | `/claude-api harness-audit` | 루프·한도·리뷰 단계 같은 하네스 안티패턴 점검. 무인 하네스에 문제 보고 도구가 없으면 추가를 권함 |

```
$ claude update
$ claude
> /doctor prompt-audit
```

그냥 `/doctor`는 설치·설정 점검이라 다른 일을 한다. `prompt-audit`까지 붙여야 한다. 이 명령은 제안만 하고 사용자가 적용하라고 하기 전에는 파일을 바꾸지 않는다. 지난달 정리한 [Lydia Hallie 「Rethinking Claude Code Best Practices」 요약](/2026/11/20/lydia-hallie-rethinking-claude-code-best-practices/)에서도 이 명령을 다뤘다.

## 그래서 내 CLAUDE.md는

원문을 읽고 나서 내 설정에서 먼저 볼 곳은 이렇게 정했다.

1. **"반드시", "절대", "IMPORTANT"가 붙은 줄.** 이유가 같이 적혀 있지 않으면 이유를 쓰거나 지운다. 예: "IMPORTANT: 커밋 전에 반드시 테스트 실행" → "커밋 전 `./gradlew test` 통과가 완료 기준이다. CI가 같은 테스트를 돌리기 때문이다."
2. **"작업 후 다시 한 번 검토하라"류.** 완료 기준(테스트 통과, 빌드 성공)이 있으면 의례는 뺀다.
3. **"조사는 항상 서브 에이전트로".** "언제 위임하면 이득인지"로 바꾼다.
4. **승인·금지 규칙.** 운영 DB, 결제 API 호출 같은 것은 남긴다. 대신 왜 필요한지 한 줄 붙인다.

그리고 고친 뒤에는 원문 권고대로 **고치기 전후를 내 작업으로 비교**해 볼 생각이다. 23%, 89%는 Anthropic의 장난감 벤치마크 숫자이지 내 프로젝트의 숫자가 아니다.

## 정리

- 원문은 claude.dev 블로그 「Unhobbling agent harnesses」(Lance Martin, 2026-12-08)다. 23%·89%·55%·11%, 80%, 2.23¢ → 1.72¢는 모두 원문에 있다.
- "한 번 더 확인해"의 실체는 **환불·에스컬레이션 뒤 주문 재조회 의례**다. 같은 계열이지만 문구 반복 실험은 아니다.
- "정확도가 오르지 않았다"는 **두 실험에서만** 밝혔다. 나머지 두 개는 비용만 있다.
- `/doctor prompt-audit`(v2.1.283+)은 실제 명령이다. API 앱은 `/claude-api prompt-audit`, 하네스 코드는 `/claude-api harness-audit`.
- 지우는 게 목적이 아니다. 남길 규칙에는 **언제·왜**를 붙이고, 승인 절차는 지킨다. 그리고 내 작업으로 전후를 재 본다.

## References

1. Lance Martin, "Unhobbling agent harnesses", claude.dev Blog, 2026-12-08. <https://claude.dev/blog/unhobbling-agent-harnesses/>
2. Claude Code CHANGELOG (v2.1.283 `/doctor prompt-audit` 추가, v2.1.221 claude-api 스킬 `prompt-audit` 추가). <https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md>
3. Anthropic, claude-api 스킬(`prompt-audit`, `harness-audit` 문서 포함), anthropics/skills. <https://github.com/anthropics/skills/tree/main/skills/claude-api>
4. Robert Krzaczyński, "Anthropic Urges Developers to Strip Outdated Structure from Agent Harnesses", InfoQ, 2026-12-10. <https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/>
5. Claude Code Studio, X 게시물(일본어 원문). 이 글의 캡처 출처.
