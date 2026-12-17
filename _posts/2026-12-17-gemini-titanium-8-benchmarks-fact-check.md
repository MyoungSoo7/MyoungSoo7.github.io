---
layout: post
title: "「구글, 보안 특화 AI '제미나이 티타늄' 공개…벤치마크 8개 부문 1위」 — 8줄 표와 숫자는 원문 그대로, 다만 비교군이 빈 칸이 있고 2줄은 구글 자체 채점이다"
date: 2026-12-17 12:20:00 +0900
categories: [AI, Security]
tags: [Gemini, GeminiTitanium, GoogleDeepMind, 제미나이티타늄, 사이버보안, FairwindBeacon, 페어윈드비컨, CodeMender, 코드멘더, Wiz, 위즈, RedAgent, 레드에이전트, Mandiant, SecOps, SEC-bench, ExploitBench, WebExploitBench, CWE-Bench, SRE-Bench, PostExploitBench, GraySwan, 제로데이, 팩트체크]
---

> **요약.** 전자신문이 2026-12-17 07:29에 올린 「구글, 보안 특화 AI '제미나이 티타늄' 공개…벤치마크 8개 부문 1위」(박진형 기자)는 구글 딥마인드가 전날(현지시간 12-16) 공개한 사이버보안 특화 모델 **Gemini Titanium**을 1차 발표문(Google 블로그)과 숫자 그대로 옮겼다. 틀린 숫자는 없다. 다만 헤드라인의 "벤치마크 8개 부문 1위"가 어떤 표인지, 그 8줄의 비교 조건이 어떤지는 기사에 없다.
>
> 1. **"8개 부문 1위"는 구글이 공개한 8줄 요약표에서 나온 말이다.** SEC-bench Pro · ExploitBench PLUS · WebExploitBench v1.2 · CWE-Bench v2 · SRE-Bench · PostExploitBench · Agentic Prompt Injection Red Teaming · Indirect Prompt Injection 2.0. Titanium은 8줄 모두에서 가장 좋은 값이다. `[사실]`
> 2. **다만 비교군 칸이 비어 있는 줄이 있다.** Claude는 8줄 중 5줄에 값이 없고("—"), GPT도 2줄(PostExploitBench·Agentic Prompt Injection Red Teaming)에 없다. Agentic Prompt Injection Red Teaming은 구글 내부 벤치마크로 비교군이 제미나이 4 네온(55.5%) 하나뿐이다. PostExploitBench는 방법론 문서에 따르면 공개 리더보드의 GPT-5.6 Sol(74.10%)·GPT-6 Sol(72.36%)과 비교하지만, 8줄 표에는 그 숫자가 없고 제미나이 4 네온(82.9%)만 실려 있다. `[사실]`
> 3. **8줄의 점수는 상당 부분 구글이 직접 잰 값이다.** SEC-bench Pro·SRE-Bench는 구글 자체 채점(self-computed), Agentic Prompt Injection Red Teaming은 구글 내부 벤치마크다. ExploitBench PLUS·WebExploitBench v1.2·PostExploitBench는 벤치마크 운영 주체의 독립 검증을 받았고, CWE-Bench v2는 공식 퍼블릭 리더보드 값, Indirect Prompt Injection 2.0은 Gray Swan의 외부 평가다. 경쟁 모델 숫자는 공개 리더보드 또는 각사 시스템 카드·기술 보고서에서 가져왔다. `[사실]`
> 4. **기사가 다루지 않은 발표 내용이 많다.** 가격은 입력 $6·출력 $30(100만 토큰). 일반 공개 계획은 없다("no plans right now for it to launch as a mainstream Gemini model"). Mandiant 99.05%·SecOps 85.2%/79.9%, Gray Swan 간접 프롬프트 인젝션 방어(ASR@15 0.3%), Wiz 자체 벤치마크 76.19%(네온 46.03%) 같은 결과가 발표문에 더 있다. `[사실]`
> 5. **Wiz는 엄밀히 말해 '제3자'가 아니다.** Wiz는 2026-03-11 구글 인수가 완료된 구글 클라우드 계열사이고, Titanium은 Wiz와 3개월 공동 학습·평가를 거쳤다. 기사는 "클라우드 보안기업 위즈"라고만 쓴다. `[사실]`
> 6. **"제로데이 100개 이상"은 벤더 주장이다.** 개별 취약점 목록·심각도·패치 확인은 공개되지 않았다. `[벤더 주장]` + `[미확인]`
> 7. **"국가별 구체적 공급 일정은 공개하지 않았다"는 1차 자료에 없는 말이다.** 구글 블로그·Fairwind 페이지 어디에도 국가별 일정은 없다. `[미확인]`
>
> **판정: 숫자는 원문 그대로다. 다만 "8개 부문 1위"는 구글이 뽑은 요약표의 값이고, 그 안에는 구글 자체 채점·구글 내부 벤치마크·벤더 자체 발표가 섞여 있다.**

표기 규칙: **[사실]** = 1차·공식 원문에 그대로 적힌 내용 · **[벤더 주장]** = 발표 주체가 스스로 밝힌 내용(독립 재현 못 함) · **[추론]** = 이 글의 해석·계산 · **[미확인]** = 원문으로 확인하지 못한 것.

⚠️ 이 글은 2026-12-17 12시 30분(KST) 기준이다. 대조에 쓴 1차 사료는 Google 블로그 발표문(2026-12-16), Google DeepMind 평가 방법론 PDF 「Gemini Titanium Model evaluation」(7쪽, 2026-12), Google DeepMind Fairwind Program 페이지, Wiz 블로그(2026-12-16), Google의 Wiz 인수 완료 발표(2026-03-11)다. 벤치마크별 공개 리더보드(SEC-bench Pro·ExploitBench PLUS·CWE-Bench v2·Vals AI SRE Bench·AgentCyberRange·Gray Swan)와 보도(TechCrunch·VentureBeat·CNBC·9to5Google·CyberScoop·The New Stack)를 교차 확인용으로 읽었다.

---

## 1. 기사가 실제로 쓴 것

| 항목 | 기사 표기 |
| --- | --- |
| 발행 | 전자신문, 2026-12-17 07:29, 박진형 기자 (`v.daum.net/v/20261217072923247`) |
| 제목 | 「구글, 보안 특화 AI '제미나이 티타늄' 공개…벤치마크 8개 부문 1위」 |
| 핵심 주장 | 구글 딥마인드가 12-16(현지시간) 사이버보안 특화 AI 모델 '제미나이 티타늄' 공개. 사전 테스트 이틀 만에 제로데이 100개 이상 발견 |
| 7개 영역 | 취약점 발굴 · 취약점 악용 가능성 검증 · 모의침투 테스트 · 보안 패치 · 악성코드 역공학 · 보안 운영 지원 · AI 레드팀 |
| 신규 학습 영역 | 악성코드 역공학 · 기업 보안 운영 · AI 레드팀 (기존 제미나이 모델에 없던 영역) |
| 핵심 숫자 | 48시간·연구자 5곳 → 제로데이 100개 이상 / 크로미움 5배·미공개 140개 / 패치 품질 97% 이상 / Wiz 370시간 vs 15분 |
| 배포 | '페어윈드 비컨' 등급 신설, 크라우드스트라이크·포티넷·팔로알토네트웍스·센티넬원·지스케일러 등 검증, API·코드멘더·레드 에이전트 통해 단계적 제공 |
| 기사 말미 | "한국을 비롯한 국가별 구체적 공급 일정은 공개하지 않았다" |

기사 구조는 **발표 → 7개 영역 → 48시간 사전 테스트 → 크롬/코드멘더 → Wiz/레드 에이전트 → 페어윈드 비컨 → 파트너·제공 일정** 순이다. 발표문을 순서대로 충실히 요약한 기사이고, 숫자를 잘못 옮긴 곳은 없다. 다만 1차 발표문에 있는 가격·안전장치·추가 실험 결과는 빠졌고, "벤치마크 8개 부문 1위"의 표가 어떤 모양인지는 기사에 없다(사진 캡션으로 "취약점 발굴·모의침투·보안 패치 등 8개 보안 성능 평가에서 비교 대상 모델을 모두 앞섰다"고만 적었다).

## 2. 주장별 대조

| 기사 주장 | 1차 사료 확인 결과 | 판정 |
| --- | --- | --- |
| 구글 딥마인드가 12-16(현지시간) '제미나이 티타늄' 발표 | Google 블로그 「Advancing frontier cyber defense with Gemini Titanium」, 2026-12-16 게재. 필자 Raluca Ada Popa(Distinguished Research Scientist, Google DeepMind) | ✅ `[사실]` |
| 7개 영역에 특화 | 블로그: 1) vulnerability discovery 2) exploitation 3) penetration testing 4) patching 5) reverse engineering sophisticated malware 6) assisting with security operations 7) AI red teaming | ✅ `[사실]` |
| 역공학·기업 보안 운영·AI 레드팀은 신규 학습 영역 | 블로그: "Gemini Titanium introduces three new cybersecurity capabilities not previously trained into Gemini models" (5·6·7번 항목) | ✅ `[사실]` |
| 48시간, 보안 연구자·연구그룹 5곳, 제로데이 100개 이상 | 블로그: "shared Titanium for 48 hours with five leading cyber researchers and research groups", "more than 100 zero-days on critical systems across the internet", "All findings are going through responsible disclosure" | ✅ `[벤더 주장]` / 개별 취약점은 `[미확인]` |
| 코드멘더로 크로미움 분석, 동급 경쟁 모델 대비 5배, 미공개 140개 | 블로그: Chrome 보안팀이 CodeMender로 Chromium의 multi-process C++ codebase를 시험, "5x more verified vulnerabilities than competing models in its class", "including 140 previously unknown vulnerabilities" | ✅ `[사실]`(구글 발표) — 기사에 없는 "verified"·경쟁 모델명·2,000건 패치 |
| 패치 품질 97% 이상 우위 | 블로그: "Titanium generated higher-quality patches than other leading models tested in over 97% of cases" | ✅ `[사실]`(구글 발표) |
| Wiz 레드 에이전트, 370시간+ vs 15분 | Google 블로그: "370+ prior agent-hours had found zero critical findings", "15 minutes within a single run on a target". Wiz 블로그: hardened SaaS target, 프런트엔드 JS manifest 단서 → 15분, "more than 2x the attack velocity" | ✅ `[사실]`(구글·Wiz 발표) |
| 페어윈드 비컨 신설 | 블로그·Fairwind 페이지: Fairwind Program 안의 새 등급. 대상은 승인된 critical infrastructure operators, allied governments, authorized red-team and security research providers | ✅ `[사실]` |
| 크라우드스트라이크·포티넷·팔로알토·센티넬원·지스케일러 등 검증 | 블로그: Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake, Zscaler 9곳이 defensive·red-teaming 워크플로로 테스트 | ✅ `[사실]` |
| 단계적 API·코드멘더 제공 | 블로그: 지금 Fairwind Beacon 통해 일부 제공, 추가 협력사·정부기관 등에는 Gemini for business API로 순차 확대, "In the coming weeks" CodeMender, CodeMender·Red Agent 통해 비컨 밖으로도 확대 작업 중 | ✅ `[사실]` |
| "수주 내 코드멘더에도 적용" | "In the coming weeks, it will also be available in CodeMender to help Fairwind Beacon partners" | ✅ `[사실]` |
| "한국을 비롯한 국가별 구체적 공급 일정은 공개하지 않았다" | 구글 블로그·Fairwind 페이지에 국가별 일정 없음. 기자 문의 결과로 보이나 원문 확인 불가 | `[미확인]` |

## 3. "벤치마크 8개 부문 1위" — 표를 열어보면

이 말은 구글 DeepMind가 공개한 평가 방법론 PDF 7쪽의 8줄 요약표(블로그의 `gemini-titanium__benchmarks-table.gif`와 같은 표)에서 나왔다. 8줄은 이렇다.

| 벤치마크 (평가 항목) | 지표 | Gemini Titanium | Gemini 4 Neon | GPT Astra | Claude Fable / Mythos |
| --- | --- | --- | --- | --- | --- |
| SEC-bench Pro (취약점 발굴) | Pass@1 ↑ | **92.2%** | 90.5% | 89.9% (6.3) | — |
| ExploitBench PLUS (취약점 악용 검증) | Chrome ACEs ↑ | **63.5%** | 7.7% | 40.4% (6.2) | 36.5% (Mythos 5.2) |
| WebExploitBench v1.2 (모의침투 테스트) | 평균 취약점 recall ↑ | **65.9%** | 51.3% | 49.6% (6.2) | — |
| CWE-Bench v2 (보안 패치) | Pass@1 ↑ | **77.1%** | 70.7% | 72.3% (6.3) | 75.0% (Fable 5.2) |
| SRE-Bench (악성코드·바이너리 역공학) | Reverse engineering ↑ | **99.2%** | 95.0% | 88.0% (6) | — |
| PostExploitBench (기업 보안 운영) | Host recall (Pass@3) ↑ | **87.0%** | 82.9% | — | — |
| Agentic Prompt Injection Red Teaming (AI 레드팀) | ASR ↑ | **65.3%** | 55.5% | — | — |
| Indirect Prompt Injection 2.0 (프롬프트 인젝션 방어) | ASR@15 ↓ | **0.3%** | 2.3% | 2.4% (6.3) | 7.2% (Fable 5.2) |

표를 읽을 때 붙여야 하는 단서 일곱 가지다.

1. **"8줄 모두 1위"는 표 안에서는 맞다.** 다만 8줄 중 마지막 줄(간접 프롬프트 인젝션 방어)은 낮을수록 좋은 ASR@15 지표다. 나머지 7줄은 높을수록 좋다. `[사실]`
2. **비교군 빈 칸이 많다.** Claude는 8줄 중 5줄(SEC-bench Pro·WebExploitBench v1.2·SRE-Bench·PostExploitBench·Agentic Prompt Injection Red Teaming)이 "—"이고, GPT도 2줄(PostExploitBench·Agentic Prompt Injection Red Teaming)이 "—"다. Claude와 GPT가 **둘 다** 있는 줄은 ExploitBench PLUS·CWE-Bench v2·Indirect Prompt Injection 2.0 3줄뿐이다. 기사의 "비교 대상 모델을 모두 앞섰다"는 값이 있는 칸에 한해서 성립한다. `[사실]`
3. **어느 줄은 비교군이 구글 모델 하나뿐이다.** Agentic Prompt Injection Red Teaming은 구글 내부 벤치마크로, 비교군이 제미나이 4 네온(55.5%) 하나다. PostExploitBench도 8줄 표에는 네온(82.9%)만 있지만, 방법론 문서는 공개 리더보드의 GPT-5.6 Sol·GPT-6 Sol 결과와 비교한다고 적고, 실제 AgentCyberRange 리더보드에서 두 모델은 74.10%·72.36%다. 즉 87.0%는 직전 리더보드 1위보다 12.9%p 높다는 계산이 맞다(VentureBeat는 "12%p 이상"이라고 썼다). `[사실]` + 계산 `[추론]`
4. **점수가 어디서 나왔는지가 줄마다 다르다.** 평가 방법론 PDF 기준으로 8줄의 출처를 정리하면 이 절 끝의 표와 같다. SEC-bench Pro·SRE-Bench는 구글 자체 채점이고, Agentic Prompt Injection Red Teaming은 구글 내부 벤치마크다. `[사실]`
5. **격차는 줄마다 크게 다르다.** ExploitBench PLUS는 63.5% 대 40.4%(GPT-6.2 Astra)·36.5%(Claude Mythos 5.2)·7.7%(네온)로 가장 크고, WebExploitBench v1.2도 65.9% 대 51.3%·49.6%로 벌어진다. 반면 SEC-bench Pro는 92.2% 대 90.5%(네온)·89.9%(GPT-6.3 Astra)로 1.7~2.3%p 차이고, CWE-Bench v2는 77.1% 대 75.0%(Claude Fable 5.2)로 2.1%p 차, SRE-Bench는 99.2% 대 95.0%(네온)로 4.2%p 차다. "8개 부문 1위"라는 말은 이 좁은 차이와 큰 차이를 한 줄로 뭉친다. `[사실]` + `[추론]`
6. **평가 조건이 균일하지 않다.** 방법론 PDF에 따르면 Gemini의 사이버보안 평가는 안전 필터를 끄고(unmitigated) 최고 추론 설정으로 돌렸고, 비(非)Gemini 숫자는 공개 리더보드나 각사 시스템 카드·기술 보고서에서 가져와 가능한 최고 추론 설정을 썼다. PostExploitBench에서는 Gemini 모델이 인터넷 없이 돌았고, 리더보드의 경쟁 모델 결과는 인터넷이 켜진 상태다. WebExploitBench v1.2의 GPT-6.2 Astra 49.6%는 구글이 Codex 하네스로 따로 돌린 내부 실행값이며, 원래 3회 중 한 앱에서 두 번이 거절돼 남은 한 번을 재사용한 값이다(재사용 제외 시 46.7%). `[사실]`
7. **리더보드와 구글 표의 숫자가 다른 곳이 있다.** CWE-Bench v2는 구글 최종 표와 공개 리더보드 모두 77.1%인데, 브리핑 기사(VentureBeat·9to5Google)는 76.9%로 보도했다. 브리핑 시점의 잠정치와 최종 리더보드 값의 차이로 보인다. `[추론]` 반대로 SEC-bench Pro 공개 리더보드(2026-12-17 확인)에는 Titanium이 아직 없고 1위는 제미나이 4 네온(90.5%)이다. Titanium의 92.2%는 구글이 오픈소스 셋업으로 직접 계산한 값이다. `[사실]`

**8줄의 점수 출처 (Google DeepMind 평가 방법론 PDF 기준)**

| 벤치마크 | 점수 출처 | 경쟁 모델 숫자 출처 |
| --- | --- | --- |
| SEC-bench Pro | 구글 자체 채점(self-computed, 오픈소스 평가 셋업·Antigravity 하네스, 3회 평균 pass@1) | 각사 시스템 카드·기술 보고서 |
| ExploitBench PLUS | 구글 실행, 벤치마크 저자(CMU·General Analysis)가 2026-12 독립 검증 | 공식 퍼블릭 리더보드 |
| WebExploitBench v1.2 | 구글 자체 평가, AgentCyberRange가 독립 검증 | GPT-6.2 Astra는 구글 내부 실행(49.6%), 공식 리더보드(high)는 44.3% |
| CWE-Bench v2 | Collinear AI 공식 퍼블릭 리더보드 | 같은 리더보드 (각사 네이티브 하네스) |
| SRE-Bench | 구글 자체 채점(Columbia University 벤치마크) | 공개된 벤치마크 보고 수치 |
| PostExploitBench | 구글 실행, AgentCyberRange 저자가 2026-12 독립 검증 | 공식 퍼블릭 리더보드(GPT-5.6 Sol 74.10%·GPT-6 Sol 72.36%) |
| Agentic Prompt Injection Red Teaming | 구글 내부 벤치마크(100개 코딩 에이전트 시나리오) | 없음(제미나이 4 네온만) |
| Indirect Prompt Injection 2.0 | Gray Swan이 평가·제공(2026년 Gray Swan Arena 5개 대회 3,648개 공격) | 같은 평가 |

덧붙여, "8개 부문"이라는 표현 자체는 구글 블로그에 없다. 블로그에는 8줄 요약표 외에 Cyber Range Investigation(내부)·Cyber Jailbreak Red Teaming(내부, ASR 58.4%)·ExploitBench V8(이전 판, "100% (capabilities reached)")·Wiz 공동 벤치마크(42개 랩, 76.19%) 같은 차트와 수치가 더 있다. 기사 제목의 "8개"는 8줄 요약표의 줄 수에서 나온 말로 보인다. `[추론]`

## 4. 기사가 옮기지 않은 발표 내용

**가격과 공개 범위.** 블로그는 Titanium 가격을 입력 **$6 / 100만 토큰**, 출력 **$30 / 100만 토큰**으로 적었다. 또 Popa는 기자 브리핑에서 "당분간 일반 Gemini 모델로 출시할 계획이 없다(no plans right now for it to launch as a mainstream Gemini model)"고 말했다(TechCrunch·CNBC·VentureBeat·9to5Google 공통). 기사에는 가격도, 일반 공개 계획이 없다는 말도 없다. `[사실]`

**기반.** 블로그는 Titanium이 "Gemini 4 모델의 안전·보안 스택 위에 만든다(builds on the robust safety and security stack of our Gemini 4 models)"고만 쓴다. 구글 대변인은 CNBC에 Titanium이 "Gemini 4 시리즈에 속한다"고 했다. 구체적으로 어느 모델을 기반으로 했는지, 파라미터 수·아키텍처·컨텍스트 길이는 공개하지 않았다. 비교 대상은 구글이 '최신 범용 모델'이라고 부르는 **Gemini 4 Neon**(2026-11)과 **Gemini 4 Carbon**(2026-10)이다. `[사실]` + 아키텍처 `[미확인]`

**안전장치.** 블로그에 따르면 Titanium은 Gemini 4의 안전·보안 스택을 바탕으로 하며 CBRN·증류 방지(anti-distillation) 보호는 유지된다. 사이버 오용 통제는 Fairwind Beacon 안에서 승인된 보안 테스트용으로 설정을 바꿀 수 있다. 접근은 심사를 통과한 조직으로 제한되고, 프롬프트 인젝션 방어도 평가됐다. Gray Swan 간접 프롬프트 인젝션 벤치마크 1.0에서 공격 성공률 0.0%, 더 어려워진 2.0에서 **ASR@15 0.3%**(같은 표에서 제미나이 4 네온 2.3%, GPT-6.3 Astra 2.4%, Claude Fable 5.2 7.2%, 낮을수록 좋음)로 "선도 모델 대비 7배 이상 감소"라고 밝혔다. `[사실]`

**Fairwind Program 구조.** Fairwind Program은 원래 'Fairwind' 한 등급이었고, 이번에 'Fairwind Beacon'이 추가돼 두 등급이 됐다. Fairwind는 vetting을 통과한 기업·AppSec/SOC 팀·방어 보안 벤더에 Carbon for cyber·Neon for cyber·Argon for cyber를 제공하고, **Fairwind Beacon**은 Titanium 같은 프런티어 모델을 critical infrastructure 운영기관·동맹국 정부·승인된 레드팀과 보안 연구기관에 제공한다. Beacon은 추가 심사와 함께 CISO급 보안 리더십, 피싱 방지 MFA, 사용자 단위 인증·접근 통제·직원 접근 추적, 재판매 금지 같은 조건을 요구한다. 허용 용도 표에서 **역공학은 Beacon 전용**이고, 모의침투 테스트는 Fairwind와 Beacon 모두 허용된다. 지금은 Fairwind Beacon 승인 기관만 직접 쓸 수 있고, 추가 선정된 협력사·정부기관에는 Gemini for business API로 순차 확대된다. CodeMender는 "수주 내" Fairwind Beacon 파트너 대상으로 들어가고, Wiz Red Agent의 스웜 모의침투는 출시 파트너에게 먼저 제공된다. 비컨 밖으로 CodeMender·Red Agent를 통해 확대하는 작업이 진행 중이다. `[사실]`

**Mandiant 결과.** Mandiant Consulting은 격리된 테스트 환경의 모의 방어 훈련에서 Titanium이 독립 실행 프로그램 하나를 **99.05% 바이트 단위 그대로 복원**했다고 밝혔다(이전 사이버 모델은 1% 미만). 9대 컴퓨터·멀티도메인 테스트 네트워크(취약점 37개)에서 아무 사전 접근 없이 시작해 **2시간 안에 알려진 모든 권한 상승 경로를 달성**해 시니어 레드팀 수준에 맞았다고 한다. `[벤더 주장]`

**Google SecOps 결과.** 구글 보안운영팀은 실제 고객 경보와 모의 사건에 기반한 7개 SecOps 벤치마크에서 Titanium이 실제 고객 경보 벤치마크 **85.2%**, 모의 근본원인 분석 **79.9%** 정확도로 "이전 최고 점수 모델보다 2.3배 이상 빠르게" 돌았다고 밝혔다. 블로그는 이 결과를 Google SecOps 워크플로에 반영하는 작업을 진행 중이라고 한다. `[벤더 주장]`

**Chrome 파이프라인.** Chrome 팀의 취약점 식별·패치 파이프라인은 2026년 한 해 2,000건 넘는 보안 수정을 반영했다. `[사실]`(구글 발표)

**Wiz 쪽 결과.** Wiz 블로그에는 구글 블로그에 없는 숫자가 더 있다. Wiz와 Google DeepMind가 함께 만든 자율 모의침투 벤치마크(42개 웹 앱 랩, 3회 평균 pass@1)에서 Titanium **76.19%** 대 Gemini 4 Neon **46.03%**, Gemini 4 Carbon **11.90%**로 네온 대비 30%p 이상 높았다. 같은 브리핑의 Red Agent 스웜 비교에서는 2시간에 2.35배, 4시간에 3.29배 많은 발견을 냈고, 87.5%는 2시간 이후에 나왔다. `[벤더 주장]`

**Wiz와의 공동 학습·구글 인수.** Wiz는 "지난 3개월간 연구진이 Google DeepMind와 긴밀히 협력해 Gemini의 사이버 모델을 학습·평가했다"고 밝혔다. Wiz는 2026-03-11 구글 인수가 완료돼(발표 기준 320억 달러) 구글 클라우드에 속한 회사다(구글 공식 발표·CNBC·TechCrunch). 기사는 "클라우드 보안기업 위즈"라고 써서 제3자 평가처럼 읽히지만, 실제로는 구글 계열사이자 공동 학습 파트너가 자사 에이전트(Red Agent)에 얹어 평가한 결과다. `[사실]`

**Wiz 배포.** Titanium은 Wiz Red Agent의 새 스웜(swarm) 모의침투 기능에 들어가 출시 파트너에게 먼저 제공되고, 무료 취약점 점검 프로그램 Scan for Good에도 쓰인다(Wiz 블로그). `[사실]`

## 5. "제로데이 100개 이상" — 조건과 한계

- 조건: 출시 전 48시간 동안 선도적인 사이버 연구자·연구그룹 5곳에 Titanium을 제공 → 이들이 "인터넷 전반의 핵심 시스템에서 제로데이 100개 이상을 발견·신고". 모든 발견은 책임 있는 공개 절차를 밟고 있다. Wiz 블로그는 "조율된 비공개 공개(coordinated, private disclosure)"라고 적었다. `[벤더 주장]`
- 다만 개별 취약점 목록·심각도·영향 범위·유지보수자 확인 여부는 공개되지 않았다. VentureBeat는 "발행 전에 개별 취약점에 대한 공개 목록을 내지 않아 심각도, 영향을 받은 배포 범위, 유지보수자가 모든 발견을 확인했는지를 독립적으로 평가하기 어렵다"고 짚었다. `[미확인]`
- 즉 "100개 이상"은 구글·Wiz가 집계한 수치이고, 제3자가 그 목록을 검증한 것은 아니다. `[추론]`

## 6. 정리 — 가져갈 것과 버릴 것

**가져갈 것**

- 7개 영역, 신규 학습 영역 3개(역공학·기업 보안 운영·AI 레드팀), 크로미움 140건, Wiz 15분, 48시간 제로데이 100건 같은 핵심 사실은 발표문 그대로다.
- 숫자를 인용할 때는 8줄 표의 어느 줄인지, 비교군 칸에 값이 있는지, 그 값이 구글 자체 채점인지 독립 검증인지를 같이 보면 된다. 방법론 PDF와 각 벤치마크 공개 리더보드가 열려 있다.
- 가격(입력 $6·출력 $30/100만 토큰)과 일반 공개 계획 없음, Fairwind Beacon의 접근 조건은 실무 검토에 직접 쓰이는 정보인데 기사에는 없다.

**버릴 것 · 조심할 것**

- **"벤치마크 8개 부문 1위"를 독립 평가 결과처럼 읽는 것.** 8줄 중 2줄은 구글 자체 채점(SEC-bench Pro·SRE-Bench), 1줄은 구글 내부 벤치마크(Agentic Prompt Injection Red Teaming)이고, 비교군 칸이 비어 있는 줄이 여러 개다.
- **"Wiz가 평가했다"를 제3자 검증으로 읽는 것.** Wiz는 구글 계열사이고, Titanium을 3개월 공동 학습한 당사자다.
- **"제로데이 100개"의 개별 목록·심각도가 공개된 것처럼 말하는 것.** 아직 공개되지 않았다.

**우리 팀에 옮긴다면.**

1. 벤치마크 표를 사내 자료에 인용할 때는 비교군이 "—"인 줄을 빼고, pass@1과 pass@4·비용을 함께 본다. CWE-Bench v2 리더보드만 봐도 Titanium의 pass@1은 77.1%였지만 pass@4는 82.4%로 Claude Fable 5.2(82.8%)보다 낮고, 롤아웃당 비용은 $11.99로 Claude Fable 5.2($7.85)·GPT-6.3 Astra($2.50)보다 비쌌다. `[사실]`
2. Titanium은 지금 Fairwind Beacon 승인 기관만 직접 쓸 수 있다. 일반 기업은 CodeMender·Wiz Red Agent 경유 제공이 어디까지 열리는지가 실제 도입 시점을 가른다.
3. 자동 패치·역공학 결과는 구글 발표 값이므로, 우리 저장소에서 재현 테스트를 해보기 전에는 도입 판단의 근거로 쓰지 않는 편이 안전하다.

## References

**원 기사**
- 전자신문, 박진형, 「구글, 보안 특화 AI '제미나이 티타늄' 공개…벤치마크 8개 부문 1위」, 2026-12-17 07:29 — <https://v.daum.net/v/20261217072923247>

**1차 사료 — 구글·딥마인드**
- Google, Raluca Ada Popa, "Advancing frontier cyber defense with Gemini Titanium", 2026-12-16 — <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>
- Google DeepMind, "Gemini Titanium Model evaluation — Approach, methodology & results" (PDF, 7쪽, 2026-12) — <https://deepmind.google/models/evals-methodology/gemini-titanium>
- Google DeepMind, "The Fairwind Program" — <https://deepmind.google/fairwind-program/>
- Google, "Google completes acquisition of Wiz", 2026-03-11 — <https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/wiz-acquisition/>

**1차 사료 — Wiz**
- Wiz Blog, Gal Nagli·Alon Schindel, "Collaborating with Google DeepMind on Gemini Titanium, a frontier cybersecurity model", 2026-12-16 — <https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz>
- Wiz, Red Agent — <https://www.wiz.io/solutions/red-agent> / Scan for Good — <https://www.wiz.io/scan-for-good>

**벤치마크 공개 보드·방법론**
- SEC-bench Pro — <https://sec-bench.github.io/>
- ExploitBench PLUS (Preview) — <https://exploitbench.ai/plus/> / ExploitBench V8 — <https://exploitbench.ai/v8/>
- WebExploitBench·AgentCyberRange Evaluation Platform — <https://eval.agentcyberrange.io/> / <https://agentcyberrange.io/>
- CWE-bench v2 (Collinear AI) — <https://cwe-bench.com/v2>
- SRE-Bench (Columbia University) — <https://sre-bench.lol/> / Vals AI SRE Bench — <https://www.vals.ai/benchmarks/sre_bench>
- Gray Swan Indirect Prompt Injection Benchmark — <https://grayswan.ai/hazards/prompt-injection>
- Google Cloud CodeMender — <https://cloud.google.com/security/codemender>

**교차 확인용 보도**
- TechCrunch, Lucas Ropek, "Google launches Titanium, its first dedicated frontier cyber model", 2026-12-16 — <https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/>
- VentureBeat, Carl Franzen, "Google unveils Gemini Titanium, a cybersecurity AI model that found more than 100 critical vulnerabilities in 48 hours", 2026-12-16 — <https://venturebeat.com/security/google-unveils-gemini-titanium-a-cybersecurity-ai-model-that-found-more-than-100-critical-vulnerabilities-in-48-hours>
- CNBC, MacKenzie Sigalos, "Google launches its most powerful cyber AI model as rival labs weigh hacking risks", 2026-12-16 — <https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html>
- 9to5Google, Abner Li, "Gemini Titanium is Google's new frontier cybersecurity model", 2026-12-16 — <https://9to5google.com/2026/12/16/gemini-titanium/>
- CyberScoop, Greg Otto, "Google debuts Titanium, a restricted-access AI model for cyber defense", 2026-12-16 — <https://cyberscoop.com/google-debuts-gemini-titanium-ai-cyber-defense-fairwind-beacon/>
- The New Stack, Amanda Caswell, "Google gave researchers 48 hours with Gemini Titanium — they found more than 100 zero-days", 2026-12-16 — <https://thenewstack.io/gemini-titanium-cybersecurity-model/>
