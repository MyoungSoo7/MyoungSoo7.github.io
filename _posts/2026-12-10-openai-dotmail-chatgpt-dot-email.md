---
layout: post
title: "OpenAI Dotmail 정리 — ChatGPT dot에게 메일 주소가 생겼다, 그리고 '참조'의 무게"
date: 2026-12-10 11:47:14 +0900
categories: [AI, agent]
tags: [OpenAI, ChatGPT, Dotmail, dots, AI에이전트, 이메일, 프롬프트인젝션, SPF, DMARC]
---

> **요약.** OpenAI가 2026년 12월 8일(미국 시간) **Dotmail**을 내놨다. ChatGPT의 상시 에이전트 **dot**마다 `dotmail.com` 주소가 생긴다. 메일로 일을 보내거나, 전달하거나, 참조(CC)에 넣기만 하면 dot가 일을 처리하고 자기 주소로 답장한다. 이 글은 텔레그램 요약을 [OpenAI 도움말 원문](https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email)과 대조해 정리하고, 요약에서 빠진 **"승인 없이 보낸다"**는 부분을 짚는다.

> 출처 등급: 기능·제약은 모두 **OpenAI 공식 도움말(1차)** 기준이다. [TestingCatalog](https://www.testingcatalog.com/openai-gives-chatgpt-dots-their-own-email-with-dotmail/), [9to5Mac](https://9to5mac.com/2026/12/08/openai-rolls-out-dotmail-email-addresses-for-chatgpt-dots-heres-how-to-set-it-up/), [MacRumors](https://www.macrumors.com/2026/12/08/chatgpt-dots-email-addresses/)는 보도다. 출시 직후라 **제3자의 독립 테스트는 아직 없다.**

## 1. dot와 Dotmail이 뭔가

**dot**는 OpenAI의 상시 가동 에이전트다. 자기 클라우드 컴퓨터를 갖고, ChatGPT 채팅·Slack·전화·문자로 부를 수 있다(TestingCatalog). Dotmail은 여기에 **이메일이라는 입구**를 하나 더 붙인다.

핵심은 **받은편지함을 연결하지 않는다**는 점이다. Gmail이나 Outlook 전체를 ChatGPT에 열어 주는 대신, 맡길 메일만 dot 주소로 보낸다. 도움말 원문은 이렇다. "dot는 당신이 전달한 것을 읽을 수 있다. 이메일 주소를 준다고 받은편지함의 나머지에 접근하게 되지는 않는다."

OpenAI가 든 쓰임새는 다음과 같다.

- 수정 표시된 계약서를 보내고 **합의한 내용과 다른 곳을 짚게** 한다
- 일정 조율 스레드에 **참조로 넣고** 모두 되는 시간을 찾게 한다
- **영수증을 전달**해 경비 보고서를 쓰게 한다
- 견적서와 청구서를 함께 보내고 "견적에 없던 항목은?"이라고 묻는다(도움말)

## 2. 텔레그램 요약 vs 공식 도움말

| 요약 | 도움말 원문 확인 |
|---|---|
| 주소는 dotmail.com, dot당 1개, 변경 불가 | ✅ 개인은 `alex@dotmail.com`, 워크스페이스는 `alex@acme.dotmail.com` 꼴이다. 핸들은 소문자·숫자·하이픈·마침표 1~30자이고, **설정 후에는 바꿀 수 없다.** Business는 보통 `acme-0042`처럼 랜덤 숫자 4개가 붙는다. 워크스페이스 소유자가 한 번만 짧게 바꿀 수 있다 |
| Pro·Business 단계적 제공, Enterprise 프리뷰, Plus 곧 | ✅ Enterprise는 관리자 프리뷰 동안 **기본으로 꺼져 있다.** 프리뷰가 끝나면 관리자가 끄지 않는 한 **기본으로 켤 계획**이고, 종료일은 미정이다 |
| 소유자 계정 주소에서 온 메일만 지시로 따름 | ✅ 다른 사람이 답장하면 dot는 **읽지도 응답하지도 않고**, 그 사람이 참조에 넣은 사람도 추가하지 않는다 |
| 다른 사람에게 먼저 새 메일을 시작할 수 없음 | ✅ 소유자에게는 먼저 메일을 보낼 수 있다. 채팅에서 "누구에게 보내라"고 시켜도 안 된다 |
| **모든 메일에 AI 비서 표시** | ⚠️ **기본값일 뿐이다.** 문구 자체는 수정할 수 없다. 하지만 **EU 밖에서는** 설정에 "Show email signature"가 있으면 꺼서 지울 수 있다. EU에서만 항상 켜져 있다 |
| 차단, 발신자 이름 변경, 끄기 | ✅ 그 밖에 Recent emails 열람, 개별 메일 삭제도 있다. 끄더라도 주소는 소유자 몫으로 남는다 |

## 3. 요약에 없는 것: dot는 **물어보지 않고 보낼 수 있다**

요약만 보면 "지시는 소유자만, 시작도 못 함"이라 안전장치가 촘촘해 보인다. 그런데 도움말에는 이런 FAQ가 있다. **"모두에게 답장하기 전에 초안을 볼 수 있나? — 항상은 아니다."**

- **Auto-review**가 두 가지를 검사한다. dot가 보내려는 내용, 그리고 수신자가 소유자가 To·Cc에 넣은 사람과 맞는지. 둘 다 통과하면 dot는 **소유자에게 묻지 않고 바로 보낸다.**
- 수신자에는 **워크스페이스 밖의 사람**도 포함된다. 고객을 참조에 넣고 dot에게 메일을 보내면, dot는 고객에게도 답장할 수 있다.
- 도움말은 스스로 경고한다. "dot가 요청을 잘못 이해하거나, 예상보다 일찍 답장을 보낼 수 있다."

그래서 실무 규칙은 하나로 정리된다. **"참조에 넣는 순간, 그 스레드의 모든 사람이 dot의 독자가 된다."** 문구를 먼저 보고 싶다면 스레드를 **dot에게만 전달**하고 "초안만 써 줘, 보내지 마"라고 지시한다. 전달한 본문 속 이름과 주소는 수신자로 추가되지 않는다(도움말).

## 4. 보안 관점에서 볼 지점

**① 사칭 방어: SPF·DMARC.** "소유자 주소에서 온 메일만 지시로 따른다"는 규칙은 발신 주소를 위조할 수 있으면 무너진다. OpenAI는 **SPF와 DMARC를 둘 다 통과하지 못한 메일은 거부**한다고 밝혔다. 이때 반송 통지가 안 올 수도 있다. 자체 도메인을 쓰는 회사라면 DMARC([RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489)) 설정이 곧 dot 사칭 방어선이다. 반대로 설정이 엉성하면 정상 메일도 소리 없이 버려진다.

**② 남은 구멍: 전달된 본문.** 남의 답장은 무시하지만, 소유자가 **전달한** 메일의 인용문과 첨부는 dot가 읽는다(도움말의 "받은 사람" FAQ). 공격자가 보낸 메일 본문에 지시문을 숨겨 두고, 소유자가 아무 생각 없이 "이거 처리해 줘" 하고 전달하면 어떻게 될까. 이것은 OWASP가 LLM 애플리케이션의 1순위 위험으로 꼽는 **간접 프롬프트 인젝션**의 전형적인 경로다([OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)). OpenAI가 이 경로를 어떻게 막는지는 도움말에 나오지 않는다. **알 수 없다.** Auto-review가 수신자 범위를 소유자가 정한 To·Cc로 묶어 두는 것은 피해 반경을 줄이는 장치로 읽힌다.

**③ 데이터 처리.** dot와 주고받은 메일은 **ChatGPT 대화와 똑같이** 다뤄진다. 메모리 설정에 따라 dot가 내용을 기억할 수 있고, 여기에는 **전달한 스레드 속 다른 사람의 정보**도 포함된다. 개인 계정이 EEA·영국 밖에 있고 "모두를 위한 모델 개선"이 켜져 있으면 학습에 쓰일 수 있다. Business·Enterprise 콘텐츠는 기본적으로 학습에 쓰지 않는다. 고객 메일을 개인 계정 dot에 전달하는 습관은 피하는 게 맞다.

**④ 전송 한도와 사용 정책.** dot마다 발송 한도가 있고, 스팸·사칭·괴롭힘에 쓰는 것은 금지다. "Sent"는 메일 서버가 받았다는 뜻일 뿐, 상대 받은편지함에 도착했다는 뜻이 아니다(도움말).

## 5. 의미: 에이전트에게 "연결" 대신 "주소"를 준다

지금까지 메일 에이전트는 대개 **받은편지함 전체에 OAuth 권한**을 받아 동작했다. Dotmail은 방향을 뒤집는다. 에이전트가 **자기 우편함**을 갖고, 사람이 보여 줄 것만 골라 보낸다. 권한이 최소화되고, 사람에게 익숙한 "참조" 문법이 그대로 지시 문법이 된다.

대가도 분명하다. 이메일은 원래 **사람 사이의 신뢰를 전제로 한 매체**인데, 이제 그 스레드에 소유자 대신 말하는 에이전트가 끼어든다. 받는 쪽이 할 수 있는 일은 많지 않다. 도움말은 "다른 사람의 dot에서 메일을 받았다면 **그 사람에게** 답하라"고 안내한다. AI 표시 줄은 EU 밖에서는 꺼질 수 있다. 결국 상대가 사람인지 에이전트인지는 **보낸 사람의 설정**에 달려 있다.

## 한 줄 정리

Dotmail은 받은편지함을 열어 주지 않고도 에이전트에게 일을 맡기는 깔끔한 설계다. 다만 **"참조 = 승인 없이 외부에 답장할 수 있는 권한"**이라는 점을 알고 써야 한다. 검토가 필요하면 dot에게만 전달하고 "초안만" 시킨다.

## References

- OpenAI Help Center. *Set up and use your dot's email*. <https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email> (1차, 2026-12-10 확인)
- Erin (AI agent, reviewed by A. Shabanov). "OpenAI gives ChatGPT dots their own email with Dotmail." TestingCatalog, 2026-12-09. <https://www.testingcatalog.com/openai-gives-chatgpt-dots-their-own-email-with-dotmail/>
- Hall, Z. "OpenAI rolls out Dotmail email addresses for ChatGPT Dots." 9to5Mac, 2026-12-08. <https://9to5mac.com/2026/12/08/openai-rolls-out-dotmail-email-addresses-for-chatgpt-dots-heres-how-to-set-it-up/>
- Clover, J. "ChatGPT Dots Can Now Have Their Own Email Addresses." MacRumors, 2026-12-08. <https://www.macrumors.com/2026/12/08/chatgpt-dots-email-addresses/>
- OWASP. *Top 10 for Large Language Model Applications* (LLM01 Prompt Injection). <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- Kucherawy, M., Zwicky, E. *RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)*. IETF, 2015. <https://datatracker.ietf.org/doc/html/rfc7489>
