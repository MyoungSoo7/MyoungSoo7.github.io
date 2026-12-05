---
layout: post
title: "Claude Certified Architect – Foundations(CCAR-F) 정리 — 시험 구조, 출제 도메인, 공부 순서"
date: 2026-12-05 23:10:44 +0900
categories: [AI, Certification]
tags: [claude, anthropic, certification, ccar-f, agent-sdk, mcp, claude-code, exam]
---

위키독스에 [『Claude Architect 자격증 준비 가이드』](https://wikidocs.net/book/19518)(AI_Innovation_Studio, 2026-11-30 최종 편집)라는 한국어 수험서가 올라와 있다. 다루는 시험은 Anthropic 의 **Claude Certified Architect – Foundations**, 시험 코드 **CCAR-F** 다.

이 글은 그 책의 구성을 길잡이로 삼았다. 다만 시험 사실은 전부 **Anthropic 공식 페이지**와 **Pearson VUE 페이지**로 다시 확인했다. 책과 공식 자료가 다른 곳, 공식 자료로 확인되지 않는 곳은 따로 표시했다. 책의 본문 해설은 옮기지 않았다. 내용이 궁금하면 원문을 보면 된다.

## 1. 누가 볼 수 있는 시험인가

가장 먼저 확인할 것은 **응시 자격**이다. 공식 FAQ 는 이렇게 적었다 ([FAQ - Certifications](https://anthropic-partners.skilljar.com/page/faq-certifications)).

- **Claude Partner Network 소속 조직의 구성원만** 응시할 수 있다.
- 파트너 기록에 등록된 **회사 도메인 이메일**이 필요하다. 개인 이메일은 안 된다.
- 고객사나 비파트너는 *"현재"* 응시할 수 없다.
- 만 18세 이상이어야 하고, 정부 발급 신분증으로 확인한다.
- 회사 도메인이 파트너 기록에 아직 없으면 추가 요청을 해야 하고, 반영까지 7~10일 걸린다.

개인 자격으로 공부를 시작하기 전에 소속 회사가 파트너인지부터 확인해야 한다.

## 2. 시험 개요

| 항목 | 내용 | 출처 |
| --- | --- | --- |
| 시험 코드 | CCAR-F | Pearson VUE |
| 문항 | 60문항, 객관식 + 복수 선택 (문항마다 고를 개수 표시) | 공식 Exam Guide |
| 시간 | 120분 | 공식 Exam Guide |
| 구성 | 시나리오 6개 중 **4개 무작위** | 공식 Exam Guide |
| 합격선 | 100~1,000 스케일 점수 중 **720** | 공식 Exam Guide |
| 응시료 | **$125** (파트너 등급 할인 전) | Partner Academy 인증 페이지 |
| 유효기간 | 취득일로부터 12개월 | 공식 Exam Guide |
| 응시 방식 | Pearson 온라인 감독(OnVUE) 또는 테스트 센터 | Pearson VUE |
| 결과 | 합격 여부, 스케일 점수, 도메인별 정답률 | 공식 Exam Guide |

**공식 자료로 확인하지 못한 것:** 책은 *"파트너 등급별 최대 50% 할인"*, *"총 좌석 시간 약 135분"*이라고 적었다. 공식 FAQ 와 Pearson 페이지에는 *"파트너 할인이 있으면 결제 시 자동 적용"*이라는 말만 있다. 할인율과 좌석 시간 수치는 찾지 못했다.

**재응시 규칙** ([Pearson VUE](https://www.pearsonvue.com/us/en/anthropic.html))

- 떨어지면 기다려야 하는 기간이 점점 길어진다. 첫 불합격 뒤 14일, 두 번째 뒤 30일, 세 번째 뒤 90일이다.
- 시험별로 최근 12개월 안에 최대 4회까지 응시할 수 있다.
- 일정 변경이나 취소는 테스트 센터면 48시간 전, OnVUE 면 1시간 전까지 해야 한다. 늦으면 응시료를 잃는다.

## 3. 출제 도메인과 비중

공식 Exam Guide 의 blueprint 다. 책도 같은 비중으로 장(Part)을 나눴다.

| 도메인 | 내용 | 비중 | 책의 해당 장 |
| --- | --- | --- | --- |
| 1 | Agentic Architecture & Orchestration | **27%** | 04~06장 |
| 2 | Tool Design & MCP Integration | 18% | 07~08장 |
| 3 | Claude Code Configuration & Workflows | 20% | 09~11장 |
| 4 | Prompt Engineering & Structured Output | 20% | 12~14장 |
| 5 | Context Management & Reliability | 15% | 15~16장 |

비중이 가장 큰 것은 **에이전트 루프와 멀티에이전트 오케스트레이션**이다. 반대로 *모델을 아는가*보다 *Claude 로 시스템을 어떻게 짜는가*를 묻는다. 공식 소개 문구도 시험이 *"실제 솔루션을 구현할 때의 트레이드오프를 판단하는 능력"*을 검증한다고 쓴다.

## 4. 시나리오 6개

모든 문항은 시나리오 안에서 나온다. 시험마다 6개 중 4개가 무작위로 나온다. 책은 17~22장에서 시나리오를 하나씩 다룬다.

| # | 시나리오 | 주 도메인 |
| --- | --- | --- |
| 1 | 고객 지원 해결 에이전트 (Agent SDK + 커스텀 MCP 툴, 첫 응대 해결률 80% 이상 목표, 언제 사람에게 넘길지 판단) | 1·2·5 |
| 2 | Claude Code 로 코드 생성 (슬래시 커맨드, CLAUDE.md, plan mode 와 바로 실행 중 선택) | 3·5 |
| 3 | 멀티에이전트 리서치 시스템 (코디네이터가 검색·분석·종합·보고서 서브에이전트에 위임) | 1·2·5 |
| 4 | 개발자 생산성 도구 (내장 툴 Read·Write·Bash·Grep·Glob + MCP 서버) | 2·3·1 |
| 5 | CI/CD 에 Claude Code 통합 (자동 코드 리뷰·테스트 생성, 오탐 최소화) | 3·4 |
| 6 | 구조화 데이터 추출 (JSON 스키마 검증, 엣지 케이스 처리) | 4·5 |

## 5. Exam Guide 에서 꼭 볼 대목

Exam Guide 는 도메인마다 *task statement* 를 나열한다. 그중 시험의 성격을 잘 보여 주는 것들을 골랐다.

**에이전트 루프 (Task 1.1)**

- `stop_reason` 이 `"tool_use"` 면 루프를 계속하고, `"end_turn"` 이면 끝낸다.
- 툴 결과는 대화 이력에 붙여서 다음 판단에 쓰게 한다.
- **안티패턴으로 명시된 것이 세 가지다.**
  - 자연어 신호를 파싱해서 종료를 판단한다.
  - 임의의 반복 횟수 상한을 *주된* 종료 수단으로 쓴다.
  - 어시스턴트 텍스트가 나왔는지를 완료 신호로 본다.

**멀티에이전트 (Task 1.2~1.3)**

- 허브-앤-스포크 구조다. 서브에이전트 사이의 통신, 오류 처리, 정보 라우팅은 전부 코디네이터가 맡는다.
- **서브에이전트는 코디네이터의 대화 이력을 자동으로 물려받지 않는다.** 필요한 맥락은 명시적으로 넘겨야 한다.
- 서브에이전트는 Task 툴로 띄우고, `allowedTools` 설정이 따라붙는다.

**Message Batches API** (Appendix 에 출제 범위로 명시)

- 비용이 50% 절감된다.
- 처리 창이 최대 24시간이다.
- 요청과 응답은 `custom_id` 로 짝짓는다.
- **멀티턴 툴 호출은 지원하지 않는다.** 그래서 실시간 에이전트 루프에는 맞지 않는다.

**출제 범위 밖으로 명시된 주제** (Appendix)

- 모델 파인튜닝·커스텀 학습
- API 인증·과금·계정 관리
- MCP 서버의 배포·호스팅 인프라
- Claude 내부 구조·학습 과정, Constitutional AI·RLHF
- 스트리밍·SSE 구현, 레이트 리밋·가격 계산
- 특정 클라우드 설정(AWS·GCP·Azure)
- 성능 벤치마크·모델 비교
- 프롬프트 캐싱 구현 세부(존재를 아는 정도까지만), 토크나이징 세부

정리하면 **"설계 판단"을 보고, 운영·인프라·모델 내부는 보지 않는** 시험이다. 책의 27장(출제 범위)과 28장(비출제 범위)이 이 목록을 정리했다. 원문인 Appendix 와 대조하며 보면 좋다.

## 6. 공식 가이드가 권하는 준비 방법

Exam Guide 의 *How to Prepare* 는 전부 **직접 만들어 보라**는 과제다.

1. **Agent SDK 로 에이전트 하나 만들기:** 툴 호출, 오류 처리, 세션 관리를 갖춘 루프를 짠다. 서브에이전트를 띄워 맥락을 넘겨 본다.
2. **실제 프로젝트에 Claude Code 구성하기:**
   - CLAUDE.md 를 계층으로 둔다.
   - `.claude/rules/` 에 경로별 규칙을 만든다.
   - `context: fork`·`allowed-tools` frontmatter 를 쓰는 skill 을 만든다.
   - MCP 서버를 하나 이상 붙인다.
3. **MCP 툴 설계·시험하기:**
   - 비슷한 툴끼리 구분되는 설명을 쓴다.
   - 오류 범주와 재시도 가능 여부를 담은 구조화된 오류 응답을 만든다.
   - 모호한 요청을 던져 툴 선택이 안정적인지 확인한다.
4. **구조화 추출 파이프라인 만들기:** `tool_use` + JSON 스키마, 검증 후 재시도 루프, optional·nullable 필드, Batches API 를 쓴다.
5. **프롬프트 연습:**
   - 모호한 상황용 few-shot 예시를 쓴다.
   - 오탐을 줄이도록 리뷰 기준을 명시한다.
   - 큰 코드 리뷰는 여러 패스로 나눈다.
6. **컨텍스트 관리 연습:**
   - 긴 툴 출력에서 필요한 사실만 뽑는다.
   - 긴 세션에는 스크래치패드 파일을 쓴다.
   - 컨텍스트 한도를 고려해 서브에이전트에 위임한다.

## 7. 2026년 11~12월 바뀐 것

- **등록 절차 (2026-11-12 시행):**
  - Pearson 에 Partner Academy SSO 로 들어간다. Pearson 사이트에서 직접 로그인하는 길은 없어졌다.
  - 결제는 Pearson 체크아웃에서 한다.
  - 기존 예약과 결제는 그대로 이어진다.
  - 프로필 이름은 신분증과 정확히 같아야 하고, 한 번 확정하면 1년간 잠긴다.
  - 책 34장이 이 절차를 다룬다.
- **시험 개정 예고 (2026-12-07):** Pearson 페이지에 개정 대상으로 적힌 것은 **Associate–Foundations, Developer–Foundations, Architect–Professional** 이다. 2026-12-05 조회 기준 **Architect–Foundations(CCAR-F)는 이 목록에 없다.** 응시 직전에 인증 페이지의 최신 Exam Guide 버전을 다시 확인하자.
- **모의고사:** Pearson 으로 옮기면서 이전 플랫폼의 연습 시험은 폐지됐다. 공식 FAQ 는 Exam Guide 의 샘플 문항과 Partner Academy 준비 과정을 쓰라고 안내한다.

## 8. 이 책을 어떻게 쓰면 좋은가

책은 기초(01~03장) → 도메인 1~5(04~16장) → 시나리오(17~22장) → 문제 풀이(23~26장) → 전략(27~31장) → 2026년 11월 업데이트(33~38장) 순서다. 12주 학습 계획표와 치트시트도 있다. 전자책은 8,000원에 판매된다.

권하는 사용법은 이렇다.

1. **기준은 공식 Exam Guide 다.** 공식 FAQ 도 Exam Guide 를 *"출제 범위의 권위 있는 출처(authoritative source)"*라고 부른다. 책 서문 역시 *"응시 전 공식 인증 페이지의 최신 가이드로 다시 확인하라"*고 쓴다.
2. **책은 도메인별 설명과 한국어 용어 정리로 쓴다.** 영어 Exam Guide 의 task statement 를 읽기 전에 개념을 잡는 용도다.
3. **암기보다 6절의 실습 과제를 먼저 한다.** 문항이 전부 "이 상황에서 어떤 설계가 맞는가"를 묻는다.

---

## References

**1차·공식**

- Anthropic Partner Academy, *Claude Certified Architect – Foundations Certification* (Exam Guide PDF 링크 포함) — <https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification>
- Anthropic Partner Academy, *Partner Certifications* (응시료) — <https://anthropic-partners.skilljar.com/page/partner-certifications>
- Anthropic Partner Academy, *FAQ - Certifications* (응시 자격·등록·SSO) — <https://anthropic-partners.skilljar.com/page/faq-certifications>
- Pearson VUE, *Claude Certification Program* (시험 코드·재응시·12-07 개정 예고) — <https://www.pearsonvue.com/us/en/anthropic.html>

**참고 (2차)**

- AI_Innovation_Studio, 『Claude Architect 자격증 준비 가이드』, 위키독스 (2026-11-30 최종 편집) — <https://wikidocs.net/book/19518>

*주: Exam Guide 의 본문(도메인 비중·시나리오·task statement·Appendix)은 Partner Academy 에 링크된 PDF 를 기준으로 했다. 이 PDF 는 파트너 로그인 영역에 있어 직접 내려받지 못했다. 그래서 공개 미러 사본(Version 1.1, Effective November 2026 표기)의 텍스트로 확인했다. 응시자는 반드시 Partner Academy 의 원본으로 다시 확인할 것.*
