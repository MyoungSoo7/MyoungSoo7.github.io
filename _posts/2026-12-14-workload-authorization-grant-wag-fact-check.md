---
layout: post
title: "에이전트마다 자기 신분증 — Anthropic WAG(Workload Authorization Grant) 베타, 발표문·IETF 초안·구현 문서 삼각 대조"
date: 2026-12-14 23:31:25 +0900
categories: [AI, 보안]
tags: [WAG, OAuth, MCP, 에이전트보안, IETF, WIMSE, ClaudeTag, ClaudeManagedAgents, identity]
---

> **요약.** 2026-12-08 Anthropic이 **Workload Authorization Grant(WAG)** 베타를 알렸다. 에이전트마다 짧게 사는 자기 자격증명을 주고, 공유 API 키를 없애겠다는 이야기다. 원문 발표문, IETF 개인 초안(-02), 그리고 Anthropic이 공개한 구현 문서 세 갈래를 대조한 결과는 이렇다.
>
> 1. **구조에 대한 설명은 정확하다.** 플랫폼의 Workload Identity Provider가 에이전트 하나를 지목한 JWT에 서명하고, 에이전트가 그것을 상대 authorization server의 토큰 엔드포인트에 **RFC 7523 JWT bearer grant**로 제시해 access token으로 바꾼다. 에이전트별 `sub`, 에이전트별 클라이언트 등록 없음, 리프레시 토큰 없음. `[사실]`
> 2. **"오픈 표준"이라는 표현은 앞서 나갔다.** 실제 문서는 **개인 Internet-Draft -02**(2026-11-02, Informational, 2027-05-06 만료)이고, 초안 스스로 "early, exploratory individual draft"라 적는다. 2026-11-30 시작된 IETF **WIMSE 워킹그룹 채택 콜**(12-21 마감)이 진행 중이다. 워킹그룹 문서도, RFC도 아니다. `[사실]`
> 3. **Claude Tag와 Claude Managed Agents는 같은 WAG가 아니다.** Anthropic 문서가 직접 "Claude Tag의 토큰은 형식이 다르고 이 페이지의 검사를 통과하지 못한다"고 적는다. Tag는 전 조직이 **하나의 issuer**를 쓰는 10분짜리 토큰이고, Managed Agents는 **조직별 issuer**에 **45초·1회용** grant다. `[사실]`
> 4. **초안과 구현이 어긋나는 지점이 최소 네 곳**이다. `aud` 형식(단일 값 vs 1원소 배열), `nbf` 유무, `jti` 재전송 거부(초안은 미결 쟁점, Anthropic 문서는 필수 검사), `scope` 클레임 유무. `[사실]`
> 5. **파트너 지원은 수준이 제각각이다.** PostHog은 자사 문서와 머지된 PR로 확인되고, Defakto는 자사 블로그로 확인된다. **Datadog 공식 문서에는 WAG 페이지가 없다**(2026-12-14 확인). Okta는 "만드는 중", CVS Health는 발표문에만 나온다. `[사실]`/`[미확인]`
> 6. **그래서 판정은 "구조는 지금 쓸 만하고, 표준은 아직 안 됐다"** 이다. `[추론]` 도입한다면 AS 쪽에서 `iss`+`sub` **subject 검사**를 직접 구현해야 한다. 그 검사를 빼면 같은 issuer를 쓰는 다른 조직의 에이전트 토큰도 통과한다.

표기 규칙: **[사실]** = 1차·공식 원문에 그대로 적힌 내용 · **[벤더 주장]** = 발표 주체가 스스로 밝힌 내용(독립 재현·문서 확인 못 함) · **[추론]** = 이 글의 해석 · **[미확인]** = 원문으로 확인하지 못한 것.

⚠️ 이 글은 2026-12-14에 발표문·초안·공개 문서를 읽고 쓴 것이다. 필자는 WAG를 실제로 붙여 보지 않았고, Managed Agents 베타에 접근 권한도 없다. 인용한 수명·클레임 값은 모두 원문이 밝힌 값 그대로다.

---

## 1. 링크에 실제로 적힌 것

사용자가 보낸 링크는 단일 공지가 아니라 **2026-12-08자 베타 체인지로그 묶음**이다. WAG가 첫 항목이고, 아래에 여섯 개가 더 붙어 있다. 먼저 페이지 구조부터 정확히 두자.

| 위치 | 내용 |
| --- | --- |
| 페이지 제목 | Workload Authorization Grant is now available in beta |
| 날짜 표기 | Beta · Dec 8, 2026 |
| 부제 | "Give each agent in Claude Tag its own short-lived credential for your systems, in place of a shared API key." |
| 본문 1 | "each agent its own short-lived credential through Workload Authorization Grant (WAG), an open standard built on OAuth, so you can trace each agent across your systems and cut off a single agent without replacing a shared key." |
| 시작 방법 | "Connect your OAuth authorization server in Claude Tag under Admin settings > Claude Tag > Federated agent access to start." |
| 베타 범위 | "public beta for Claude Tag and in private beta for Claude Managed Agents, where you can request access." |

같은 페이지에 함께 실린 항목은 다음과 같다. WAG와 직접 관계없는 별개 공지들이라 한 표로만 정리한다.

| 항목 | 요지 |
| --- | --- |
| Centralized management GA | 조직당 identity provider 여러 개 지원, 베타 종료 |
| Intuit QuickBooks in Claude | 거래 분류·계정 조정·청구 관리 플러그인 |
| Usage Policy·암호분석 안전장치 업데이트 | Cowork 프로젝트 태그별 사용량(베타), Claude Code 조직 전체 effort level 고정, Cowork 예약 작업 보존 기간 |
| Plugins page (Enterprise) | Enterprise 플랜에 통합 플러그인 페이지 |
| Claude Tag read-only GitHub access | GitHub 읽기 전용 접근 지원 |

WAG 항목과 별도로, 같은 날 올라온 본문 기사 「Workload Authorization Grant: an open standard for secure agent access」가 설계 의도와 파트너 현황을 더 자세히 담고 있다. 이 글은 이 기사를 사실 확인의 1차 대상으로 삼는다.

## 2. 왜 필요한가: 공유 키가 무너지는 세 지점

기사는 문제를 이렇게 정리한다. 기존 인증은 "모든 요청 뒤에 사람이 있다"고 가정한다. 그런데 에이전트가 팀·조직을 대신해 일하면 공유 API 키나 서비스 계정에 기대게 되고, 그때 생기는 일은 셋이다.

> - Systems can't tell which agent is calling
> - Agents often get more access than they need
> - Cutting off one agent means replacing the key for all of them

세 번째가 특히 실무적이다. 정산 배치나 알림 봇처럼 여러 개를 돌리면, 하나만 잘못 동작해도 키를 통째로 돌려야 한다. 키 하나를 돌리면 나머지 전부가 순단된다. 이 문제의식은 초안 §1에 더 노골적으로 적혀 있다.

> "Agent platforms host many agents per customer, instantiated and torn down as appropriate… Registering each agent individually at the Authorization Servers it uses is impractical… In practice every agent of an installation ends up sharing one credential, at the cost of any attribution of an individual agent's actions."

WAG의 답은 **에이전트별 신분 + 신뢰 등록은 한 번**이다. 관리자가 AS에 플랫폼의 Workload Identity Provider를 한 번 등록하고, 그 뒤로는 플랫폼이 에이전트마다 grant를 서명한다. AS는 처음 보는 `sub`라도 거부하지 않는다. 이 "개방 등록"이 WAG의 장점이자 가장 큰 논쟁거리다(9절).

## 3. "오픈 표준"의 실제 신분

| 항목 | 값 | 출처 |
| --- | --- | --- |
| 문서 | draft-carleton-workload-authz-grant-**02** | Datatracker |
| 유형 | Active Internet-Draft (**individual**) | Datatracker |
| 게시 | 2026-11-02, 만료 2027-05-06 | 초안 표지 |
| Intended status | Informational | 초안 표지 |
| 저자 | P. Carleton, Ed.(Anthropic) · N. Steele(OpenAI) · A. Parecki(Okta) · A. Schwenk Schuster(Defakto Security) · B. Campbell(Ping Identity) | 초안 표지 |
| 채택 상태 | IETF WIMSE WG 채택 콜 진행 중(2026-11-30 개시, 12-21 마감) | WIMSE 메일링리스트 |

Datatracker는 이 문서에 대해 "This I-D is not endorsed by the IETF and has no formal standing in the IETF standards process"라고 명시한다. 초안의 「Note to Readers」는 더 분명하다.

> "This document is an early, exploratory individual draft, published to solicit discussion of the deployment pattern it describes. It is not a working group document, does not describe a shipped or committed design… Every aspect of it is subject to change or withdrawal, including whether this mechanism should be specified in a separate document at all."

즉 발표문의 "an open standard"는 **지향**이고, 같은 기사의 "proposed as an IETF draft"가 **현재 상태**다. 기사 한 편 안에 두 표현이 같이 있는데, 보안 계획에 인용할 문장은 뒤쪽이다.

**계보**는 분명하다. WAG는 작년 OAuth WG이 채택한 **ID-JAG(Identity Assertion JWT Authorization Grant, 일명 Cross-App Access)** 의 짝이다. ID-JAG은 "사람을 대신해 일하는 에이전트"를 다루고(`draft-ietf-oauth-identity-assertion-authz-grant-06`, WG Document), WAG는 "사람 없이 스스로 일하는 에이전트"를 다룬다. 그래서 WAG는 ID-JAG의 문법을 그대로 빌려 쓴다. `scope`·`tenant`·`aud_tenant` 클레임, AS 메타데이터의 `authorization_grant_profiles_supported`가 모두 ID-JAG에서 온 것이다.

MCP 쪽에도 실험 규격이 있다. `modelcontextprotocol/ext-auth` 저장소의 **Workload Identity Federation** 확장(저자 Paul Carleton(Anthropic), Pieter Kasselman(Defakto))은 "MCP는 WAG를 기반으로 이 패턴을 채택한다"고 적고, 토큰 요청에 `resource` 파라미터를 **MUST**, AS 메타데이터에 grant profile을 **MUST**로 요구한다. MCP 서버 자체에는 새 요구사항이 없다 — access token 검증은 기존 MCP authorization 그대로다. `[사실]`

## 4. 흐름과 토큰

초안 §3의 3단계를 우리말로 옮기면 이렇다.

```
 Workload Identity                     Authorization     Resource
     Provider        Agent             Server (AS)       Server (RS)
         |             |                    |                |
(1)  [관리자가 AS에 Workload Identity Provider를 1회 등록]
         |             |                    |                |
(2)  [플랫폼이 에이전트 생성 — AS·RS에 아무것도 보내지 않음]
         |             |                    |                |
(3)      |-- WAG ----->|                    |                |
         |             |-- POST /token ---->|                |
         |             |   grant_type=jwt-bearer             |
         |             |   assertion=<WAG>   |                |
         |             |   resource=<RS>     |                |
         |             |<-- access token ----|                |
         |             |-- 요청 + access token --------------->|
```

에이전트 식별자는 `sub` 클레임에 실린다. 초안은 이 값이 **불투명하고 재사용되지 않아야** 한다고 못 박는다("MUST NOT be reassigned to a different Agent"). 그리고 AS는 기록을 `sub` 단독이 아니라 **등록된 Provider + `sub` 조합**으로 묶어야 한다고 요구한다. 뒤에서 보겠지만, Claude Tag 구현은 이 자리에 `wimse://` URI를 넣는다.

토큰 요청은 OAuth 표준 그대로다.

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer
&assertion=<WAG>
&resource=https%3A%2F%2Fmcp.example.com%2Fmcp
&scope=tickets%3Aread
```

클라이언트 인증은 없다. `client_id`도 의미가 없다. 초안은 **"An Authorization Server MUST NOT require a client registration per Agent"**, **리프레시 토큰 발급 금지**, `resource`(RFC 8707) 사용 권장을 규정한다. grant 자체의 필수 클레임은 다음 여섯 개다.

| 클레임 | 필수 | 내용 |
| --- | --- | --- |
| `iss` | 필수 | Workload Identity Provider의 issuer (https URL, 쿼리·프래그먼트 없음) |
| `sub` | 필수 | 에이전트 식별자. 불투명, 재할당 금지 |
| `aud` | 필수 | AS의 issuer 식별자 (초안은 단일 값) |
| `exp` `iat` `jti` | 필수 | 만료·발급·고유 ID |
| `scope` | 선택 | 요청 스코프. 최종 허용은 AS 정책 |
| `nickname` | 선택 | 표시용 이름(64자 권장). **인가 판단에 쓰면 안 됨** |

`nickname` 제한은 초안 §10에서 한 번 더 강조된다. 플랫폼이 자유롭게 정하는 텍스트라 중복될 수 있고, 다른 에이전트나 사람을 흉내 낼 수 있으며, 시각적으로 비슷한 문자를 쓸 수도 있다. 그래서 "MUST NOT be used in an authorization decision or as an identifier"다. 감사 로그에 예쁜 이름을 남기고 싶은 유혹이 큰 자리인데, 규격은 그 이름을 신뢰하지 말라고 한다.

## 5. 같은 표준, 다른 두 구현

여기가 이번 발표에서 가장 실무적으로 중요한 부분이다. Anthropic은 WAG를 두 제품에 넣었는데, **두 구현의 토큰은 서로 호환되지 않는다.** Managed Agents 문서가 직접 그렇게 적는다.

> "This page covers Claude Managed Agents only. Claude Tag's tokens have a different format and don't pass the checks on this page."

| 구분 | Claude Managed Agents | Claude Tag (federated agent access) |
| --- | --- | --- |
| 발급 주체 | Anthropic (조직별 issuer) | Anthropic (전 조직 공용 issuer) |
| `iss` | `https://identity.anthropic.com/issuers/iss_…` (조직마다 다름) | `https://identity.anthropic.com/agents` (모두 같음) |
| 수명 | grant는 발급 후 **최대 45초** | identity token은 **10분**(600초) |
| 재사용 | grant 1회용, 교환마다 새 grant | 게이트웨이 요청에 **약 5분간 재사용** 가능 |
| `sub` | `wimse://identity.anthropic.com/issuers/iss_…/agent/agent_…` | `wimse://identity.anthropic.com/org/org_…/agent/cagt_…` |
| `typ` 헤더 | `oauth-wag+jwt` | 문서에 없음 `[미확인]` |
| 추가 클레임 | `tenant` `workspace` `agent_id` `platform` `nickname` `scope` `aud_tenant` | `tenant` `agent_id` `profile_id` `platform` `slack_workspace_id` `slack_channel_id` (scope·roles·groups 없음) |
| 서명 알고리즘 | ES256 (self-hosted는 RS256도 허용) | ES256만 |
| 폐기 | grant 거부 후 back-off, credential 교체로 즉시 갱신 | 연결 삭제 시 게이트웨이는 즉시, 클라우드 역할·AS는 약 1분. **이미 발급된 토큰은 만료까지 유효** |
| 용도 | MCP 서버 호출 (에이전트 자신의 신분) | Slack 채널 에이전트가 게이트웨이·AWS·GCP·AS에 자신을 증명 |

특히 눈에 띄는 건 **폐기 모델**이다. Claude Tag 문서는 "Tokens can't be revoked before they expire. There is no revocation list or introspection endpoint."라고 명시한다. 연결을 지우면 새 토큰 발급은 즉시 멈추지만, 이미 나간 10분짜리 토큰은 그대로 살아 있다. Managed Agents는 grant가 45초·1회용이라 창이 훨씬 짧다. 같은 "WAG"라는 이름 아래에서 폐기 가능 시점이 45초와 10분으로 갈린다. `[사실]`

또 하나. Claude Tag의 issuer는 전 조직이 공유한다. 그래서 문서는 이렇게 경고한다.

> "Every Claude Tag organization's tokens come from the same issuer… so the first four checks can pass for a token that belongs to someone else. Every connection type therefore requires a subject check."

즉 Claude Tag 경로에서는 **subject 검사가 유일한 조직 경계**다. 서명·issuer·audience·만료를 다 통과해도, 다른 회사의 에이전트 토큰일 수 있다. 이 지점은 초안 §6.3이 예상한 "여러 Provider가 issuer 하나를 공유하는 경우"와 정확히 겹치고, §10은 그 위험을 이렇게 적는다.

> "Workload Identity Providers under a shared issuer identifier share its keys, so the claim that tells them apart is only as trustworthy as the party signing for all of them."

## 6. 초안과 구현이 어긋나는 네 곳

문서를 나란히 놓으면 규격과 구현의 간극이 보인다. 규격 위반이라 단정할 수는 없지만(초안이 "MAY"로 열어 둔 것도 있다), **구현하려는 쪽은 둘 다 읽어야 하는** 지점들이다.

| 항목 | 초안 -02 | Anthropic 구현 | 성격 |
| --- | --- | --- | --- |
| `aud` 형식 | "as a single value", 예시도 문자열 | Managed Agents grant는 **1원소 배열**, 문서는 검증 측에 "문자열 또는 배열의 유일 원소"를 받으라고 지시 | 형식 차이 |
| `nbf` | 필수 아님 | 두 구현 모두 `nbf` 포함 (Tag는 `iat` 15초 전) | 구현 확장 |
| `jti` 재전송 | §9 **열린 쟁점**("whether an AS is required to reject a `jti` it has already accepted… stays optional as in RFC 7523") | Managed Agents 문서는 검사 항목 10번으로 **거부 요구**, Tag도 "grant마다 새 `jti`"라며 거부 허용 | 규격 미결, 구현 선행 |
| `scope` 클레임 | 선택 | Managed Agents는 고객 credential에서, **Tag는 없음** | 구현 차이 |
| proof of possession | §9 열린 쟁점(현재는 bearer) | 변경 없음 — 둘 다 bearer | 미결 |
| 에이전트 소유권 | §9 열린 쟁점(issue #13) | 문서에 없음 | 미결 |

`jti` 항목이 특히 흥미롭다. 초안은 재전송 거부를 선택으로 남겨 두고 "Open Issues"에 올려 두었는데, 이미 구현한 쪽(Anthropic·PostHog)은 거부를 기본으로 한다. 규격이 구현을 뒤따라가는 전형적인 모습이다. `[추론]`

반대로 초안이 **강하게** 요구하는데 구현이 느슨해 보이는 곳도 있다. 초안 §5.1은 `typ` 헤더를 `oauth-wag+jwt`로 **MUST**로 고정한다(`RFC 8725` §3.11 권고를 따른 것). Managed Agents 문서는 이 검사를 명시하지만, Claude Tag 문서는 `typ` 값을 아예 적지 않는다. Tag 문서가 스스로 "형식이 다르다"고 한 만큼, Tag 토큰이 `oauth-wag+jwt`가 아닐 가능성이 있다. `[미확인]` — 이건 실제 토큰을 받아 디코드해 보기 전에는 확정할 수 없다.

## 7. 받는 쪽(AS)에서 구현한다면

Managed Agents 문서가 제시하는 검사는 열 개다. 문장은 짧지만, 하나씩 뜯어 보면 구현 부담이 보인다.

| # | 검사 | 실무 메모 |
| --- | --- | --- |
| 1 | `iss`가 저장해 둔 고객 issuer와 정확히 일치 | 고객 온보딩 때 신원을 확인할 수 있는 채널로 issuer URL을 받아야 함 |
| 2 | `kid`로 찾은 키로 서명 검증, `alg` 일치(현재 ES256) | `none`·HMAC 거부. 모르는 `kid`면 JWKS 재조회 |
| 3 | `typ` = `oauth-wag+jwt` | Claude Tag 토큰에는 이 검사를 그대로 쓰면 안 됨 |
| 4 | `aud` = 내 서버 issuer (문자열 또는 유일 원소 배열) | 라이브러리 audience 옵션을 쓰고 원문 문자열 비교는 피할 것 |
| 5 | `nbf` ≤ now ≤ `exp` | `iat`도 검사하면 수 초 skew 허용 |
| 6 | `resource`가 이 고객이 쓸 수 있는 MCP 서버인지 | RFC 8707 |
| 7 | `aud_tenant`를 쓰면 누락 거부, 계정 소유 확인 | PostHog은 프로젝트 URL을 여기 넣게 함 |
| 8 | 호출자 정책 적용 — `iss`+`sub`(또는 `workspace`/`agent_id`) | **issuer만 검사하면 조직 전체 에이전트가 통과** |
| 9 | `scope` 허용 여부, 없으면 기본 스코프 | |
| 10 | `jti` 재사용 거부 | 초안은 아직 선택 사항 |

8번이 핵심이다. 문서 표현 그대로 "If you check only the issuer, every agent in the customer's organization can get access." WAG가 "에이전트별 최소 권한"을 내세우지만, 그 최소 권한은 **받는 쪽이 정책으로 구현해야** 나온다. 규격이 대신 해 주지 않는다.

키는 grant에 실린 위치를 절대 신뢰하면 안 된다. 초안 §6.1은 "MUST verify the signature only under a key configured or retrieved for the matched registration's issuer identifier — never under key material or key locations carried in the assertion"이라고 못 박는다. Managed Agents의 키는 고객 issuer 아래 OIDC 디스커버리(`/.well-known/openid-configuration` → `jwks_uri`)로 가져오고, `issuer` 값이 등록값과 일치하는지 먼저 확인해야 한다.

메타데이터는 이렇게 광고한다.

```json
{
  "issuer": "https://as.example.com",
  "token_endpoint": "https://as.example.com/token",
  "grant_types_supported": [
    "urn:ietf:params:oauth:grant-type:jwt-bearer"
  ],
  "authorization_grant_profiles_supported": [
    "urn:ietf:params:oauth:grant-profile:wag"
  ]
}
```

grant type만으로는 WAG와 다른 JWT assertion 프로필을 구분할 수 없다. 그래서 grant profile 값이 따로 등록된다(초안 §11.2가 IANA OAuth URI 레지스트리에 등록). MCP 확장은 이 값을 **MUST**로 요구하고, Managed Agents 문서는 선택으로 적는다. 여기도 규격과 구현의 온도차다.

## 8. 누가 진짜 지원하나

발표문의 파트너 목록을 **상대편 문서로 확인되는지** 기준으로 다시 정렬했다. 결론부터 말하면, 확인되는 곳은 둘이다.

| 대상 | 발표문 주장 | 확인한 근거 | 판정 |
| --- | --- | --- | --- |
| Claude Managed Agents | "issues WAGs from a credential vault" | 공식 문서: `type: wag` credential, grant ≤45초, 검사 10항목, ZDR·HIPAA **미적용** | `[사실]` (베타, 신청 필요) |
| Claude Tag | "public beta", "federated agent access" | 공식 문서: 게이트웨이·AWS·GCP·AS 4종 연결, 10분 토큰, subject 검사 필수 | `[사실]` |
| PostHog | "support WAG in their MCP servers" | PostHog 문서(Trusted workloads, `aud_tenant`=프로젝트 URL, 45초 1회용) + 머지된 PR #150097·#150098 (`typ: oauth-wag+jwt`) | `[사실]` (점진 롤아웃, 기능 플래그) |
| Defakto | "supports WAG today" | 자사 블로그 2편(2026-12-10): agentic IdP로 WAG 발급 지원 | `[벤더 주장]` (자사 발표, 제3자 확인 없음) |
| Okta | "building support" | Okta 소속 저자의 블로그 "we'll be bringing it to the Okta platform", Okta 직원 LinkedIn 게시물. **제품 문서 없음** | `[벤더 주장]` / 일정 `[미확인]` |
| Datadog | "support WAG in their MCP servers", "Datadog's agents… use WAG to sign in" | Datadog 공식 문서에 **WAG 페이지 없음**(2026-12-14, MCP access·Workload Identity Federation·Cross-App Access 문서만 존재). 그 XAA 문서는 ID-JAG을 다룸 | `[미확인]` |
| CVS Health | "uses WAG to connect agents… to internal MCP servers" | 발표문 외 근거 없음(내부 시스템이라 공개 검증 불가) | `[벤더 주장]` |

Datadog은 짚고 갈 만하다. Datadog 문서에는 이미 **Workload Identity Federation**(AWS·GitHub Actions)과 **Cross-App Access**(ID-JAG, "Claude Auto-Connect")가 있다. 즉 Datadog은 "워크로드 신원 연합"과 "사용자 대리 인가"를 문서로 갖췄지만, **"사람 없이 스스로 일하는 에이전트"(WAG) 문서는 아직 없다.** 발표문이 말한 "Datadog의 에이전트가 WAG로 자기 MCP 서버에 로그인한다"가 사실이더라도, 그 경로는 외부 고객이 쓸 수 있는 기능으로 문서화된 것이 아닐 수 있다. `[추론]`

## 9. 남은 위험과 논쟁

초안 §9의 열린 쟁점 세 가지는 그대로 남아 있다. **에이전트 소유권**, **proof of possession**(현재 bearer), **재전송 방지**. §10의 보안 고려사항도 스스로 "이번 개정판은 인지한 항목만 나열한다"고 밝힌다. 그중 실무에 바로 닿는 것들만 옮기면 이렇다.

- **개방 등록은 상태를 만든다.** "Agents are accepted on their first assertion, so the set of acceptable Agents grows at the Platform with no action at the Authorization Server, and each new Agent creates state there." AS는 등록당 신규 에이전트 수를 제한할 수 있지만, 규격이 요구하지는 않는다.
- **bearer 자격증명이다.** 짧은 수명, `aud`, (강제한다면) `jti` 단일 사용이 탈취된 grant의 가치를 제한한다. proof of possession은 논의 중이다.
- **issuer 통제권이 곧 신뢰다.** "whoever controls an issuer identifier, or the DNS name under it, controls what every trusting Authorization Server accepts."
- **잘못된 조직의 등록이 라우팅을 바꾼다.** 한 AS가 여러 조직을 서비스할 때 다른 조직이 만든 등록이 남의 에이전트를 자기 쪽으로 보낼 수 있다. 누가 등록할 수 있는지는 규격 범위 밖이다.
- **오류 응답이 신뢰 목록을 흘린다.** §7의 `error_description`·`error_uri`가 "어떤 Provider를 신뢰하는지"를 인증되지 않은 제출자에게 알려 준다.

WIMSE 메일링리스트에서는 이 지점이 정면으로 문제 제기됐다. 2026-12-03, Errol Seymour는 채택 반대 의견(C)을 내며 이렇게 적었다.

> "By design draft-carleton-workload-authz-grant-02 creates an open loop token minting factory and there is no closed loop governance in place… a compromised or rogue agent is capable to request assertions from the Workload Identity Provider, which can mint unbounded new workload identities and exchange them for third party access tokens."

의장 Justin Richer는 "거버넌스 질문은 프로토콜 질문과 직교한다"며, 신뢰 결정의 뿌리는 "issuer의 assertion을 받아들이느냐"에 있다고 답했다. 이 논쟁은 채택 콜이 끝나는 12-21 이후에도 이어질 것이다. `[사실]`

발표문 헤드라인의 "cut off a single agent"도 문서 기준으로는 조건부다. Claude Tag에서 문서화된 즉시 차단 단위는 **연결(connection)과 번들**이고, 에이전트 단위 차단은 받는 쪽 AS 정책(subject 거부)으로 구현해야 한다. Managed Agents에서는 credential 교체가 즉시 새 토큰을 강제하는 수단이다. 즉 "에이전트 하나만 끊는다"는 기능은 WAG 자체가 아니라 **받는 쪽 정책의 몫**이다. `[추론]`

## 10. 개발자 시선에서 본 것

정산·결제 백엔드를 다뤄 온 입장에서, 이 규격이 실제로 바꾸는 것은 **비밀값 관리**가 아니라 **감사와 회수의 단위**다.

- **감사 로그의 주체가 사람에서 에이전트로 내려온다.** 지금은 "서비스 계정이 호출했다"까지만 남지만, WAG 경로에서는 `iss`+`sub`로 에이전트를 특정할 수 있다. 다만 `nickname`은 절대 키로 쓰면 안 된다. 로그에는 `sub`와 정책 판정 결과를 남기고 토큰 원문은 남기지 말 것.
- **회수는 "에이전트 하나"와 "연결 하나"를 구분해야 한다.** Claude Tag는 연결 삭제가 즉시/1분이고 이미 발급된 토큰은 최대 10분 살아 있다. 결제·정산처럼 즉시 차단이 필요한 시스템이면 access token 수명을 `expires_in`으로 짧게 돌려주는 쪽(예: 300초)이 안전하다. Managed Agents 예시도 300초다.
- **리프레시 토큰이 없다는 건 갱신을 받는 쪽이 설계해야 한다는 뜻이다.** 문서는 "To renew a token, Anthropic signs a new grant"라고 적는다. 즉 장기 작업은 401 → 새 grant → 재교환 루프를 전제로 짜야 한다.
- **정책 매핑은 우리 몫이다.** `roles` 같은 클레임은 초안 §6.2.1의 **예시**일 뿐 규격이 아니다. "A claim is an assertion by the Workload Identity Provider, meaningful only within the context of that Provider"라는 문장은, 같은 이름의 클레임이라도 Provider마다 뜻이 다를 수 있다는 뜻이다. 클레임 이름으로 권한을 직접 매핑하지 말고 Provider별 매핑 테이블을 두는 편이 낫다.
- **베타의 제약을 먼저 확인할 것.** Managed Agents의 WAG는 ZDR·HIPAA 대상이 아니고, 조직 단위 신청이 필요하며, grant 발급에 분당 한도가 있다. 한도를 넘으면 새 토큰이 필요한 호출이 다음 분까지 실패한다. Claude Tag의 federated agent access는 조직당 게이트웨이 5개 한도(AS의 audience 주소도 1개로 계산)이고, 컴플라이언스 설정에 따라 메뉴 자체가 보이지 않을 수 있다.
- **스펙이 움직인다.** 초안이 -02이고 채택 콜 중이다. 필드는 바뀔 수 있다. 지금 붙인다면 `typ`·`iss`·`aud` 처리와 grant 프로필 광고를 설정값으로 빼 두고, 받은 grant의 헤더·클레임을 디버그 로그에 남겨 규격 개정을 따라갈 수 있게 해 두는 게 현실적이다.

## 11. 근거의 한계

- 필자는 WAG를 실제로 구현하거나 붙여 보지 않았다. Managed Agents 베타 접근 권한이 없고, Claude Tag 조직도 없다. 문서와 초안만 대조했다.
- Claude Tag의 identity token이 `typ: oauth-wag+jwt`인지 확인하지 못했다. 문서에 그 값이 없고, 문서는 오히려 "형식이 다르다"고 적는다.
- Datadog 지원은 발표문 외에 근거를 찾지 못했다. Datadog 문서에 WAG 페이지가 없다는 것은 "지원하지 않는다"는 증명이 아니라 "공개 문서로 확인되지 않는다"는 뜻이다.
- CVS Health 사례는 내부 시스템이라 원리적으로 외부 검증이 불가능하다.
- IETF 채택 콜 결과는 2026-12-21 이후에 나온다. 이 글의 "워킹그룹 문서가 아니다"는 2026-12-14 시점 진술이다.
- PostHog의 지원 범위는 문서상 "모든 계정에 점진 롤아웃 중"이고, 머지된 PR도 기능 플래그 뒤에 있다. 실제 계정에서 켜져 있는지는 별개 문제다.
- 초안 §2의 "플랫폼" 정의와 Claude Tag의 위치(Slack 위에서 동작하는 Anthropic 제품)는 문서만으로 완전히 겹쳐 읽히지 않는다. 이 글에서는 두 제품이 각각 Workload Platform 역할을 한다는 문서 서술을 그대로 인용했다.

## 정리

- **WAG의 구조는 표준 OAuth 조합이다.** RFC 7523 JWT bearer grant + RFC 8707 resource + (선택) RFC 8693 token exchange. 새로운 암호 기법은 없다. 그래서 "이미 OAuth를 쓰던 쪽이면 쉽게 붙는다"는 발표문의 말은 맞다.
- **표준은 아직 아니다.** 개인 초안 -02, Informational, 채택 콜 진행 중. "오픈 표준"은 목표이고, 지금 인용할 문장은 "proposed as an IETF draft"다.
- **두 구현은 같은 이름의 다른 물건이다.** Managed Agents(조직별 issuer, 45초 1회용)와 Claude Tag(공용 issuer, 10분 재사용). 받는 쪽에서 `typ`·`aud`·수명 검사를 제품별로 나눠야 한다.
- **보안의 무게중심은 받는 쪽 정책에 있다.** subject 검사(=`iss`+`sub`)를 빼면 "에이전트별 최소 권한"은 문구로만 남는다.
- **지금 도입한다면**: 정책 매핑 테이블, 짧은 `expires_in`, 401 기반 갱신 루프, `nickname` 비의존, grant 로그 보존. 이 다섯 개가 실무 체크리스트다.

## References

1. Anthropic. "Workload Authorization Grant is now available in beta." Claude changelog, Beta, 2026-12-08. <https://claude.com/changelog/workload-authorization-grant-beta> — 검증 대상 원문(체인지로그 묶음)
2. Anthropic. "Workload Authorization Grant: an open standard for secure agent access." Claude resources, 2026-12-08. <https://claude.com/resources/articles/workload-authorization-grant> — 설계 의도·파트너 현황
3. P. Carleton, Ed. (Anthropic), N. Steele (OpenAI), A. Parecki (Okta), A. Schwenk Schuster (Defakto Security), B. Campbell (Ping Identity). "Workload Authorization Grant." draft-carleton-workload-authz-grant-02, Informational, 2026-11-02, expires 2027-05-06. <https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant> · Datatracker: <https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/>
4. IETF WIMSE WG. "[WIMSE] Workload Authorization Grant (WAG) Call for Adoption." Justin Richer, 2026-11-30, closes 2026-12-21. <https://mailarchive.ietf.org/arch/msg/wimse/BYeXPuOPvC_va_0l3Ihb412TtI4/>
5. IETF WIMSE WG. "[WIMSE] Re: Workload Authorization Grant (WAG) Call for Adoption." Errol Seymour(반대 의견), Justin Richer(답변), 2026-12-03. <https://mailarchive.ietf.org/arch/msg/wimse/SBaPLcKCwsLpTdwczOC07f2cyN8/>
6. A. Parecki, K. McGuinness, B. Campbell. "Identity Assertion JWT Authorization Grant." draft-ietf-oauth-identity-assertion-authz-grant-06, OAuth WG Document, 2026-10-31. <https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/>
7. A. Parecki. "The Workload Authorization Grant: Cross App Access for Agents Without Users." 2026-12-08. <https://aaronparecki.com/2026/12/08/12/workload-authorization-grant> — 공동저자 시점의 채택 콜·Okta 계획
8. Anthropic. "Workload authorization grants." Claude Platform Docs (Managed Agents), Beta. <https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants> — `wag` credential, issuer, ZDR·HIPAA 미적용
9. Anthropic. "Accept workload authorization grants." Claude Platform Docs (Managed Agents). <https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants> — 검사 10항목·클레임 표·45초 수명
10. Anthropic. "Accept workload authorization grants (self-hosted)." Claude Platform Docs. <https://platform.claude.com/docs/en/managed-agents/self-hosted/accept-workload-authorization-grants> — RS256 허용, `iss`+`agent_id` 기준
11. Anthropic. "Federated agent access." Claude.ai Docs. <https://claude.com/docs/claude-tag/admins/federated-access/overview> — 4종 연결 방식, subject 검사 필요성
12. Anthropic. "Identity token reference." Claude.ai Docs. <https://claude.com/docs/claude-tag/admins/federated-access/token-reference> — issuer·JWKS·10분 수명·`wimse://` subject·폐기 불가
13. Anthropic. "Connect an authorization server." Claude.ai Docs. <https://claude.com/docs/claude-tag/admins/federated-access/authorization-server> — RFC 7523 요청 형식·게이트웨이 5개 한도·토큰 캐시 규칙
14. Anthropic. "How agent identity works." Claude.ai Docs. <https://claude.com/docs/claude-tag/concepts/agent-identity> — Claude Tag의 서비스 계정 모델·Agent Proxy
15. P. Carleton (Anthropic), P. Kasselman (Defakto). "Workload Identity Federation." MCP ext-auth experimental extension. <https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/experimental/workload-identity-federation.mdx>
16. Y. Rosomakho, J. Salowey. "Workload Identifier." draft-ietf-wimse-identifier-04, Standards Track, 2026-10-23. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-identifier> — §4.4 `wimse` URI 스킴 정의
17. PostHog. "Connect Claude Managed Agents with a workload authorization grant." PostHog Docs. <https://posthog.com/docs/api/oidc/claude-managed-agents> — Trusted workloads, `aud_tenant`=프로젝트 URL, 45초 1회용
18. PostHog. PR #150097 "feat(workload-identity): accept workload authorization grants from claude managed agents", PR #150098 "feat(mcp): accept workload access tokens". 2026-12-08 생성, 2026-12-09 갱신. <https://github.com/PostHog/posthog/pull/150097> · <https://github.com/PostHog/posthog/pull/150098>
19. Defakto Security. D. McAdams, "Single Sign-On for Workloads"(2026-12-10) · P. Kasselman, "Never Give an Agent a Secret Again"(2026-12-10). <https://www.defakto.security/blog/single-sign-on-for-workloads/> · <https://www.defakto.security/blog/never-give-an-agent-a-secret-again/>
20. Datadog. "Access Control for MCP" · "Workload Identity Federation" · "Cross-App Access". <https://docs.datadoghq.com/account_management/rbac/mcp_access/> · <https://docs.datadoghq.com/account_management/workload_identity_federation/> · <https://docs.datadoghq.com/account_management/org_settings/cross_app_access.md> — WAG 문서 부재 확인(2026-12-14)
21. M. Jones, B. Campbell, C. Mortimore. "JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants." RFC 7523. <https://www.rfc-editor.org/rfc/rfc7523>
22. B. Campbell, J. Bradley, H. Tschofenig. "Resource Indicators for OAuth 2.0." RFC 8707. <https://www.rfc-editor.org/rfc/rfc8707>
23. M. Jones, A. Nadalin, B. Campbell, J. Bradley, C. Mortimore. "OAuth 2.0 Token Exchange." RFC 8693. <https://www.rfc-editor.org/rfc/rfc8693>
24. M. Jones, N. Sakimura, J. Bradley. "OAuth 2.0 Authorization Server Metadata." RFC 8414. <https://www.rfc-editor.org/rfc/rfc8414>
25. D. Sheffer, D. Hardt, M. Jones. "JSON Web Token Best Current Practices." RFC 8725. <https://www.rfc-editor.org/rfc/rfc8725>
