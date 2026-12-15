---
layout: post
title: "「엔비디아 가고 … AI 판 뒤집을 추론 5대장 온다」 5단 스택을 1차 출처로 대조 — MI300A는 2023년 HPC 칩이고, 델 매출을 만든 건 베라 루빈이다"
date: 2026-12-15 09:00:00 +0900
categories: [AI, Infra]
tags: [NVIDIA, AMD, Dell, SanDisk, BloomEnergy, Anthropic, 추론, inference, MI300A, MI455X, Helios, KV캐시, 팩트체크]
---

> **요약.** 매일경제가 2026-12-13 올린 「엔비디아 가고 … AI 판 뒤집을 추론 5대장 온다」(문일호 기자)는 인포그래픽 한 장으로 요약되는 기사다. 위에서 아래로 **AMD(연산) → 델(서버) → 샌디스크(저장) → 블룸에너지(전력) → 앤트로픽(답변)**. 축은 "AI의 무게중심이 학습에서 추론으로 옮겨갔고, 그 판에서 엔비디아 대신 이 다섯이 선다"는 것이다.
>
> 5개 사의 **실적 숫자는 대체로 정확하다.** 내가 회사 공시·IR로 확인한 값과 기사 수치가 거의 일치한다(샌디스크 FY26 +175%, 블룸 2026 가이던스 +122%, 델 FY27 $202B, 앤트로픽 9개월 $33.2B). 틀린 곳은 숫자보다 **인과와 주어**다.
>
> 1. **"추론의 선두에 선 AMD MI300A"는 2023년 12월에 나온 HPC용 APU다.** 스펙(24코어·228 CU·128GB)은 AMD 제품 페이지와 정확히 일치하지만, 그 칩이 들어간 곳은 로렌스리버모어 EL Capitan(46,080개)이고 델 서버 라인업이 아니다. 2026년 12월 AMD가 추론용으로 파는 것은 MI355X/MI455X + Helios 랙이다. `[사실]`
> 2. **"엔비디아 대비 절반 이하 가격"은 2024년 초 씨티의 MI300X 추정가**($10~15k vs H100 $30~40k)다. AMD는 가격을 공시하지 않고, MI300A는 공개 리스트 프라이스 자체가 없다. `[벤더 주장]`/`[미확인]`
> 3. **델의 78% 성장을 만든 것은 AMD 서버가 아니다.** 델 COO는 3분기 실적 콜에서 "신규 AI 주문의 과반수가 엔비디아 베라 루빈 NVL72 기반", CFO는 12월 9일 "백로그의 과반이 베라 루빈"이라고 말했다. 델은 AMD 서버도 실제로 만들지만(XE9785·R9815/R9825·Helios 랙), 성장의 축은 아니다. `[사실]`
> 4. **샌디스크 +175%는 사실이나 "추론 개화" 탓만은 아니다.** FY26 매출 $20.25B 중 데이터센터는 25%($5.15B)이고 60%는 스마트폰·PC용 Edge다. 4분기 순차 성장의 3분의 2가 **가격**이었다. `[사실]`
> 5. **다섯 회사는 한 줄로 이어져 있지 않다.** 확인되는 실제 계약 연결은 **AMD↔델**(OEM), **AMD↔앤트로픽**(2GW·최대 $5B 투자, 2026-07-22) 둘뿐이다. 델↔샌디스크, 샌디스크↔앤트로픽, 블룸↔나머지 4곳의 공급 계약은 공시·보도자료에서 찾지 못했다. `[사실]`/`[미확인]`
> 6. **앤트로픽은 2026년 흑자 전환이 아니다.** 9개월 GAAP 순손실 $104B(전환사채 공정가치 평가), 3분기 영업손실 $567M이다. 흑자로 돌아선 쪽은 블룸에너지뿐이다. `[사실]`
>
> **판정: 기사는 "왜 추론이 중요해졌나"를 맞게 썼고, "그래서 누가 벌고 있나"를 틀리게 붙였다.** 이 기사는 아키텍처 기사가 아니라 **주가 로테이션 기사**다. 그리고 그 로테이션은 기사가 나온 주에 이미 꺾여 있었다(AMD 한 달 -23.5%, 델 3개월 -44%, 엔비디아는 4분기 -45%).

⚠️ 이 글은 2026-12-15 09시(KST) 기준이다. 대조에 쓴 1차 사료는 AMD IR·제품 페이지, 델 Q3 FY27 보도자료와 콜 전문, 샌디스크 FQ4'26·FQ1'27 보도자료와 IR 슬라이드, 블룸에너지 Q3'26 보도자료, 앤트로픽 S-1 관련 공시 보도와 Claude 변경 로그다. 주가는 2026-12-14 종가 기준이다.

---

## 1. 기사가 실제로 쓴 것

| 항목 | 기사 표기 |
| --- | --- |
| 발행 | 2026-12-13 16:03, 23:12 업데이트 |
| 인포그래픽 | AMD(연산) → 델(서버) → 샌디스크(저장) → 블룸에너지(전력) → 앤트로픽(답변) |
| 핵심 주장 | 학습→추론 전환, 엔비디아 단일 GPU 패권 흔들림, "AMD 계열 수직 생태계" 부상 |
| 방아쇠로 든 것 | 메타 '뮤즈' 12-10 한국 출시, 오픈AI '닷츠' 12-02, 앤트로픽 '클로드 듀엣' 12-10 150개국 |
| AMD | MI300A = CPU 24코어·GPU 228 CU·메모리 128GB 단일 패키지, "엔비디아 대비 절반 이하 가격", 메타·MS 채택 증가, 2026 매출 $50B↑, 2027 $96.8B(+85.4%) |
| 델 | AMD 칩 탑재 "최적화 AI 서버" 조립·납품, FY27 매출 $201.76B(+77.7%), 순이익률 5.7%→9.5% |
| 샌디스크 | 모델 가중치·데이터를 초고속 낸드에 저장해 추론 병목 해결, FY26 +175.3%, FY27 +145.6% |
| 블룸에너지 | SOFC로 데이터센터 24시간 전력, 2026 매출 $4.4B대(+120.1%) |
| 앤트로픽 | 2025 $4.585B → 2026 $54.8B(10배↑), 11-19 상장, 블룸과 함께 2025 적자→2026 흑자 전환 |
| 주가 | 델·샌디스크·블룸 2026년 들어 두 배 이상(12-11까지), AMD는 12-07까지 두 배 이상, 나스닥은 제자리 |
| 반대편 | 엔비디아는 고점 부담·중국 수출 규제·CEO 리스크, 브로드컴은 좋은 실적에도 탄력 없음 |

기사 구조는 이렇다. **AI 비서 확산 → 추론 수요 폭증 → 하이브리드 추론 인프라 → 5개 사의 수직 스택 → 각 사의 실적 전망 → 엔비디아 아웃.** 산업 데스크가 "질문 하나가 만드는 생태계"라는 내러티브를 세우고, 그 위에 애널리스트 컨센서스 숫자를 얹은 형태다. 숫자를 하나씩 떼어 보면 대부분 회사 가이던스와 맞는다. 문제는 그 숫자들이 **서로 다른 이유로 오르고 있다**는 점이다.

## 2. 주장별 대조

| 기사 주장 | 1차 사료 확인 결과 | 판정 |
| --- | --- | --- |
| MI300A = 24코어 CPU + 228 CU + 128GB | AMD 제품 페이지: Zen 4 24코어, CU 228, HBM3 128GB, 5.3TB/s, TDP 550W(피크 760W), 출시 2023-12-06 | ✅ `[사실]` |
| "추론 과정의 선두에 선 MI300A" | MI300A의 실제 대량 탑재처는 LLNL **El Capitan**(HPE Cray, 노드당 4개, 총 46,080개). 델 PowerEdge 라인업에 MI300A 제품 없음. 2026년 추론용 라인업은 MI355X(288GB HBM3E)·MI455X(432GB HBM4) | ⚠️ **시제 오류** |
| "엔비디아 대비 절반 이하 가격" | 2024-02 씨티 추정: MI300X $10~15k(MS 대량 $10k) vs H100 $30~40k. AMD는 가격 미공시, MI300A 리스트 프라이스 없음 | 🔶 `[벤더 주장]`/`[미확인]` |
| "메타·마이크로소프트 등 채택 증가" | 실제 2026년 약정은 **MI450** 기준이다. 메타 6GW(2026-02-24, 커스텀 MI450, 워런트 1.6억 주), MS는 11-23 Azure 랩에서 Helios 검증 중, 오픈AI 6GW, 오라클 5만 장 | ✅ `[사실]` (단 주어가 MI450) |
| AMD 2026 매출 $50B↑, 2027 $96.8B | Q3'26 $13.38B, Q4 가이던스 $17.0B. 회사는 2027년 매출 성장 **80% 이상** 가이드(≈$94B↑). 컨센서스 $96.8B와 정합 | ✅ `[사실]` |
| 델 FY27 $201.76B(+77.7%) | 델 가이던스 **$202.0B(+78%)**. FY27 AI 서버 매출 가이던스 $78B(+216%) | ✅ `[사실]` |
| 델 성장의 엔진 = AMD 탑재 서버 | Q3 콜: "신규 주문의 **과반수가 엔비디아 베라 루빈 NVL72**". 12-09 바클레이스: "백로그의 과반이 베라 루빈 기반" | ❌ **인과 뒤바뀜** |
| 샌디스크 FY26 +175.3% | FY26(2026-07-03 결산) $20.248B, **+175%**, 데이터센터 $5.153B(+437%) | ✅ `[사실]` |
| 샌디스크 성장 = 추론 병목 해결 | DC는 FY26 매출의 25%, Edge 60%. Q4 순차 성장의 1/3 물량·**2/3 가격**. 회사 IR 슬라이드는 KV 캐시·추론을 근거로 제시 | ⚠️ 부분 사실 |
| 블룸 2026 $4.4B대(+120.1%) | 2026 가이던스 **$4.4~4.6B(+122% 중간값)**, Q3 매출 $1.236B(+138%), S&P500 편입 | ✅ `[사실]` |
| 블룸 "친환경 에너지 공급자" 지위 확실 | SOFC는 천연가스·수소 혼소 기반 **저배출**이지 무탄소가 아니다. 블룸 자체 표현도 "continuous low-emission" | 🔶 `[벤더 주장]` |
| 앤트로픽 2026 $54.8B, 10배↑ | 9개월 $33.2B(+1,206%), Q3 $17.0B, 10-31 런레이트 **$81B**(28일 환산) | ✅ `[사실]` |
| 앤트로픽 "올해 흑자 전환" | 9개월 GAAP 순손실 **$104B**(전환사채 평가), Q3 영업손실 $567M(Q2 영업이익 $974M 뒤) | ❌ **틀림** |
| 뮤즈 12-10 한국 출시 / 닷츠 12월 초 / 듀엣 150개국 | 연합뉴스·코리아타임스 12-10 뮤즈 출시, 앤트로픽 변경 로그 12-10 듀엣 정식 출시·150개국(EEA·영국·스위스 제외) | ✅ `[사실]` |
| 뮤즈 미국 출시 한 달 만에 1000만 다운로드 | 원출처 확인 실패 | `[미확인]` |
| 피클 11월 신규 설치 55만 건, 19배 | 원출처 확인 실패. 같은 주 연합뉴스는 피클 **주간 사용자 117만 명**(11-30~12-06, 아이디어웨어)로 다른 지표를 인용 | `[미확인]` |
| 델·샌디스크·블룸 두 배 이상, AMD 두 배 이상, 나스닥 제자리 | 12-14 종가 YTD: 델 **+139.7%**, 블룸 **+103.3%**, AMD **+90.7%**, S&P500 +3.1%. AMD는 12-07까지 두 배가 맞고 이후 -23.5%. 샌디스크는 10월까지 월간 수익률을 복리하면 4배 안팎(11-19 8:1 분할) | ✅ `[사실]`(날짜 기준 명시) |
| 엔비디아 주가 급락 | 4분기 **-45%**, 10월 고점 대비 시총 **$2.7조 이상** 감소, 7주 연속 하락(2008년 이후 최장) | ✅ `[사실]` |

## 3. 레이어 1 — AMD: 스펙은 맞고, 제품은 3년 늦다

기사가 든 MI300A의 스펙은 **정확하다.** AMD 제품 페이지 그대로다. CPU 24코어, CU 228개, HBM3 128GB, 대역폭 5.3TB/s, 트랜지스터 1,460억 개. 기사가 설명한 "세 가지가 메모리를 함께 쓰며 끊김 없이 처리"도 맞다. MI300A는 CPU와 GPU가 **같은 HBM3를 캐시 일관성 있게 공유**하는 APU이고, LLNL 문서도 "CCD와 XCD가 통합 HBM3 메모리 시스템을 공유해 데이터 복사 없이 직접 로드·스토어한다"고 적는다.

문제는 그다음 문장이다. **2026년 12월에 그 칩은 추론 시장의 선두가 아니다.**

| | MI300A (기사가 든 칩) | MI355X (2026년 델 서버) | MI455X (2026년 하반기) |
| --- | --- | --- | --- |
| 아키텍처 | CDNA3 | CDNA4 | CDNA5 |
| 출시 | 2023-12-06 | 2025 | 2026-07-23 |
| 메모리 | 128GB HBM3 | 288GB HBM3E | **432GB HBM4** |
| 대역폭 | 5.3TB/s | 8TB/s | **23.3TB/s** |
| FP4 | — | 지원 | 40.3 PFLOPS |
| 전력 | 550W(피크 760W) | 1,400W | 2,500W |
| 실제 탑재처 | El Capitan(46,080개), Tuolumne | 델 XE9785 8-way | Helios 랙(72개) |
| 가격 | **비공개** | 비공개 | 비공개 |

MI300A가 어디에 들어갔는지는 LLNL 문서로 명확하다. El Capitan은 MI300A 46,080개로 2.89 EF(피크)를 내는 NNSA용 머신이고, MI300A의 설계 목표는 **CPU+GPU 메모리 공유로 시뮬레이션을 돌리는 HPC**였다. LLNL 관계자가 "이 기계가 AI 학습·추론에도 강력한 기계가 된다"고 말한 대목은 있지만, 그것은 부수 효과이지 상용 추론 플릿의 주력이라는 뜻이 아니다. **내가 확인한 델의 AMD 라인업(XE9785, XE7745·R7725, R9815·R9825, Helios 랙)에는 MI300A 기반 제품이 없다.** 델의 AMD 서버는 MI355X, MI350P, MI455X다.

"절반 이하 가격"도 원출처를 따라가면 성격이 달라진다. 이 비교의 출처는 **2024년 2월 씨티의 추정치**다(MS 대량 구매 $10k, 일반 $15k vs H100 $30~40k). AMD는 그때도 "가격은 공개하지 않는다"고 답했고, 지금도 MI455X 가격은 공시되지 않는다. 2026년의 비교 대상은 H100이 아니라 엔비디아 베라 루빈이다. **3년 전 추정가를 2026년 기사에 그대로 쓰면 안 되는 이유가 여기 있다.**

반면 기사가 **맞게 쓴 것**도 있다. "메타·마이크로소프트 채택이 늘고 있다"는 사실이다. 다만 그 주어는 MI300A가 아니라 MI450 계열이다.

- **메타**: 2026-02-24 6GW 계약, 첫 1GW는 MI450 아키텍처 기반 커스텀 GPU + EPYC Venice. 워런트 최대 1.6억 주(행사가 $0.01, 최종 트랜치 주가 $600 조건).
- **오픈AI**: 2025-10-06 6GW, 첫 1GW 2026 하반기, 워런트 1.6억 주.
- **오라클**: MI450 5만 장 초기 배치.
- **마이크로소프트**: 2026-11-23 Azure 랩에서 첫 Helios 랙 전원 인가·워크로드 검증. "추론을 위해 Helios를 스케일 배치할 계획"이라고 AMD가 직접 밝혔다.
- **앤트로픽**: 아래 5절.

즉 **"엔비디아 대항마"의 실체는 MI300A가 아니라 MI450 + Helios 랙 + 하이퍼스케일러 4곳의 기가와트 계약**이다. 기사는 그 계약들을 한 줄도 쓰지 않고, 3년 된 칩 스펙만 설명했다. 2026년 AMD의 서사에서 가장 중요한 사실이 빠진 셈이다.

## 4. 레이어 2 — 델: AMD 서버도 만들지만, 매출은 베라 루빈이 만들었다

델 숫자 자체는 기사가 정확하다. Q3 FY27(2026-10-30 마감) 매출 **$54.9B(+103%)**, AI 서버 매출 **$22.0B(+291%)**, AI 주문 **$60.2B**, 백로그 **$132.3B**, AI Factory 고객 7,500곳. FY27 가이던스는 **$202.0B(+78%)**, AI 서버 $78B(+216%).

그런데 그 매출의 구성을 델 경영진이 직접 말했다.

> "지난 4개 분기에 $1,800억 주문을 받았고, **신규 주문의 과반수는 엔비디아 베라 루빈 NVL72 기반**이다." — 제프 클라크 부회장·COO, Q3 FY27 콜
>
> "**우리 백로그의 과반은 베라 루빈 기반**이다. 더 큰 프로젝트는 그중 액체냉각일 것이다." — 데이비드 케네디 CFO, 2026-12-09 바클레이스

기사는 "델은 이 AMD 칩을 탑재한 '최적화 AI 서버'를 조립·납품한다"고 쓴다. 이 문장은 **틀리지 않았지만 주어가 바뀌어 있다.** 델은 AMD 서버를 정말 판다.

| 델의 AMD 라인업 (2026) | 구성 |
| --- | --- |
| PowerEdge XE9785 / XE9785L | 8× MI355X(288GB), 액체냉각, MLPerf Inference 6.1 제출 |
| PowerEdge XE7745 · R7725 | MI350P PCIe GPU 모듈형 구성 |
| PowerEdge R9815 / R9825 | 2026년 신형 AMD 기반 플랫폼(델 표현 "업계 최초") |
| AMD Helios Rack-scale Solution from Dell | 72× MI455X, 2.9 EF FP4, 단일 벤더 랙 |

여기서 한 가지 구조적 사실이 중요하다. **Helios는 AMD가 파는 제품이 아니라 참조 설계(reference design)다.** AMD 제품 페이지가 "이것은 판매 제품이 아니라 OEM/ODM이 자기 브랜드로 만드는 청사진"이라고 명시한다. 그래서 "AMD 칩 → 델 서버"라는 연결은 실재하고, 또 필연적이다. 그러나 **델의 $202B 중 AMD가 차지하는 몫은 공시되지 않았고, 델 스스로 밝힌 성장 축은 엔비디아다.** 기사는 이 구분을 지우고 AMD 서버를 성장의 원인처럼 배치했다.

참고로 엔비디아 쪽 숫자를 하나 붙이면 그림이 더 분명해진다. 엔비디아는 **루빈이 양산 첫 분기에 약 $200억 규모**였다고 밝혔다(24/7 Wall St가 델 콜과 함께 인용). 델의 분기 AI 서버 매출 $22B와 같은 자릿수다. 엔비디아가 밀려난 것이 아니라, **투자자들이 엔비디아 주가만 먼저 깎은 것**이다.

## 5. 레이어 3 — 샌디스크: +175%는 사실, 원인은 절반만 추론

샌디스크 숫자는 기사가 정확하다. FY26(2026-07-03 결산) 매출 **$20.248B, +175%**. FY25는 $7.355B였고, 기사가 쓴 "2025년 +10.4%"도 그 직전 회계연도와 정합한다. FQ1'27(9월 분기)은 **$11.03B(+378% YoY)**, 데이터센터 $4.80B(+1,682% YoY), 매출총이익률 **85.1%**.

여기에 기사가 쓰지 않은 두 가지가 있다.

**(1) 데이터센터는 아직 4분의 1이다.**

| 샌디스크 FY26 | 매출 | 비중 | YoY |
| --- | --- | --- | --- |
| Datacenter | $5.153B | 25% | +437% |
| Edge(스마트폰·PC·자동차) | $12.160B | 60% | +195% |
| Consumer | $2.935B | 15% | +29% |
| 합계 | $20.248B | 100% | +175% |

AI 데이터센터 스토리로 +175%를 설명하려면 나머지 60%가 설명되지 않는다. 같은 기간 Edge가 3배가 된 것은 **낸드 가격 사이클**이다. 샌디스크 CFO는 FQ4'26 콜에서 "순차 성장의 약 **3분의 1이 물량, 3분의 2가 가격**"이라고 말했다. FQ1'27도 "물량 60%, 가격 40%"다. **추론 수요가 진짜라 해도, 이 회사의 손익은 메모리 가격이 결정했다.**

**(2) 그런데 "추론 → 낸드"라는 기술 논리는 1차 자료로 확인된다.** 이건 기사의 손을 들어줄 부분이다. 샌디스크 IR 슬라이드는 이렇게 적는다.

- 토큰 하나를 만들 때마다 앞선 문맥을 참조하므로 **KV 캐시**가 계속 커진다. 프롬프트가 길고 추론이 복잡해질수록 스토리지 요구량이 커진다.
- HBM·DRAM은 최상위 성능 계층, **플래시는 더 넓은 문맥을 보관해 재계산 비용을 피하는 용량 계층**.
- TLC는 지연 민감 KV 캐시, QLC는 데이터레이크·벡터DB·검색 저장소.
- **SSD를 쓴 시스템이 휘발성 메모리만 쓴 시스템보다 토큰 처리량 약 3배, 에너지 약 75% 절감** `[벤더 주장]`
- KV 캐시가 2030년까지 AI 데이터센터 플래시 시장의 **약 3분의 1**을 차지할 전망 `[벤더 주장]`

즉 "샌디스크가 추론 병목을 푼다"는 서사는 **회사 자신의 마케팅 프레임과 일치한다.** 다만 그 프레임은 벤더 자료이고, 실제 손익은 가격 사이클이 만들었다는 점을 같이 읽어야 한다.

한 가지 실무 주의. **샌디스크는 2026-11-19 8대1 주식분할을 했다**(11-20 분할 조정 거래 시작). 그래서 주가 데이터 사이트의 "1개월 -90%" 같은 수치는 분할 착시다. 12-14 종가 $86.20.

**(3) 그런데 기사 제목의 "삼전닉스 나가 있어"는 확인되지 않는다.** 기사는 샌디스크가 "삼전닉스(삼성전자·SK하이닉스) 대비 가성비로 존재감을 키우고 있다"고 쓴다. 이 문장에 대응하는 1차 자료(수주·점유율·단가 비교)를 찾지 못했다. `[미확인]` 확인되는 것은 **레이어가 다르다**는 사실이다. HBM·DRAM은 대역폭 계층이고 낸드는 용량 계층이다. 샌디스크는 분사 이후 **낸드 플래시 전문 회사**로, HBM도 DRAM도 만들지 않는다. 같은 AI 붐에서 가격이 오르는 건 맞지만, 대체 관계가 아니라 직렬 관계다. 샌디스크의 데이터센터 매출 $5.15B는 반도체 사이클에서 HBM 공급사들의 규모와 같은 자릿수로 비교할 대상이 아니다. `[추론]`

## 6. 레이어 4 — 블룸에너지: 숫자는 가장 깔끔하고, 연결은 가장 없다

블룸은 기사 수치가 거의 다 맞는 유일한 회사다.

| 항목 | 기사 | 실제 |
| --- | --- | --- |
| 2026 가이던스 | $4.4B대, +120.1% | **$4.4~4.6B, +122%(중간값)** |
| Q3 매출 | — | $1.236B, +138.1% |
| Q3 영업이익 | — | $225.4M(비GAAP $285.7M) |
| 2026 EPS | — | 비GAAP $3.10~3.40 (2025년은 적자) |
| 2023~24 매출 | 10억 달러대 | 2025년 $2.0B 수준에서 역산하면 $1.3B → $1.4B대(기사 증가율과 정합) `[추론]` |
| 2025 성장 | +37.3% | +37% 수준 |

그리고 기사가 언급하지 않은 계약들이 오히려 이 회사의 실체다.

- **오라클**: 2026-04-13 마스터 계약 **최대 2.8GW**, 그중 1.2GW 계약 완료·미국 프로젝트 배치 중. 작년에 오라클 유타 사이트에 **55일** 만에 전력을 공급한 사례를 근거로 삼았다.
- **NTT DATA**: 2026-11-05 데이터센터에 **900MW** 연료전지 배치.
- **네비우스**: 뉴저지 300MW 사이트, 첫 블록 가동 준비.
- **AEP**(미국전력), **코어위브**: 데이터센터 캠퍼스에 블룸 연료전지.
- 2026년 **S&P 500 편입**.

기사가 쓴 "데이터센터에 SOFC로 24시간 안정적 전력"은 맞다. 다만 두 가지를 붙여야 한다. 첫째, SOFC는 **천연가스·수소 혼소로 전기를 만드는 저배출 설비**이지 무탄소 설비가 아니다. "친환경 에너지 공급자"는 블룸의 표현이다. 둘째, **이 회사의 매출은 소수 고객에 몰려 있다.** 3분기 최대 계약 상대방이 매출의 43%였다(2분기 73%에서 낮아짐). 성장은 진짜지만 다변화는 아직이다.

그리고 **5개사 중 블룸과 나머지 4곳을 잇는 계약은 없다.** 블룸은 오라클·NTT·네비우스·AEP에 팔고, 그 고객들이 우연히 같은 AI 빌드아웃에 있다. "앤트로픽의 전력은 블룸"이라는 연결은 현재 **계약이 아니라 추측**이다. 앤트로픽 S-1의 'Anthropic Direct'(5년 $1,252억 리스)는 시설 파트너가 전력을 조달하는 구조이고, 블룸은 그중 경로상의 후보일 뿐 수주 발표가 없다. `[미확인]`

## 7. 레이어 5 — 앤트로픽: 상장은 사실, "흑자 전환"은 아니다

앤트로픽은 기사에서 가장 크게 틀린 곳이다.

| 항목 | 기사 | 실제 |
| --- | --- | --- |
| 상장 | 11-19 미국 증시 | 11-18 $83에 공모가 확정(희망밴드 $70~78 초과), 11-19 ANT로 거래 시작 |
| 2025 매출 | $4.585B | 공시 9개월 2025 $2.5B → 연간 $4.5B 수준으로 정합적 `[사실]`(원문 대조는 못함) |
| 2026 매출 | $54.8B↑ | 9개월 **$33.2B**(+1,206%), Q3 **$17.0B**. 연간 $50B대 초중반 |
| 런레이트 | — | 10-31 기준 **$81B**(최근 28일 사용료×13 + 구독료×12) |
| 손익 | "블룸과 함께 2025 적자→2026 흑자 전환" | 9개월 GAAP 순손실 **$104B**(전환사채·파생 공정가치), Q3 영업손실 **$567M** |

**$81B 런레이트와 $33.2B 매출은 같은 것이 아니다.** 런레이트는 28일 창을 1년으로 환산한 값이고, 회사 스스로 "짧은 구간을 연환산한 것이며 성장률은 앞으로 크게 낮아질 수 있다"고 공시에 적었다. 기사가 쓴 $54.8B는 매출 기준으로는 타당한 전망이지만, **"10배 성장"과 "흑자 전환"을 한 문장에 묶으면 성격이 다른 두 수치가 섞인다.**

반대로 기사가 정확히 쓴 것도 있다. **클로드 듀엣은 2026-12-10 리서치 프리뷰를 졸업하고 150개 이상 국가에 대기자 명단 없이 풀렸다**(EEA·영국·스위스 제외, 팀 플랜은 12-17부터). 기본 모델은 Opus 5.5, 자체 클라우드 컴퓨터와 브라우저를 갖고 아침 브리핑을 보내는 구조다. 기사 설명("지시를 기다리지 않고 이메일·메신저·일정표를 미리 살펴 초안을 만든다")과 일치한다.

그리고 여기가 이 기사에서 **유일하게 확인되는 수직 연결**이다.

> **AMD–앤트로픽 (2026-07-22)**: 앤트로픽이 **최대 2GW**의 MI450 계열(MI455X)을 AMD Helios 랙으로 배치, **첫 1GW는 2027년 상반기** 시작. 구성은 MI455X + EPYC Venice + Pensando 네트워킹 + ROCm. AMD는 앤트로픽에 **최대 $5B 지분 투자**. 앤트로픽은 이미 MI355X를 쓰고 있었다.

이 한 줄이 "AMD(연산) → … → 앤트로픽(답변)"에서 실제로 계약으로 존재하는 유일한 화살표다. 나머지 화살표는 그림이다.

## 8. "수직 생태계"의 실체 — 계약 그래프로 다시 그리면

기사가 그린 5단 사슬과, 공시·보도자료로 확인되는 실제 연결을 나란히 놓으면 이렇게 된다.

| 연결 | 실제 관계 | 근거 |
| --- | --- | --- |
| AMD → 델 | ✅ 실재. 델이 AMD GPU·CPU로 서버·랙 조립(XE9785, Helios 랙). 단 Helios는 AMD 참조 설계 | 델 블로그(2026-11-16), 제품 페이지 |
| AMD → 앤트로픽 | ✅ 실재. 2GW MI450, 최대 $5B 투자 | AMD 보도자료(2026-07-22) |
| 델 → 앤트로픽 | ❓ 확인 안 됨. 앤트로픽의 시설 파트너로 델이 이름을 올린 자료 없음 | — |
| 샌디스크 → 델/앤트로픽 | ❓ 확인 안 됨. 샌디스크는 "미국 하이퍼스케일러 3곳"과 NBM 계약만 공개 | 샌디스크 FQ1'27 콜 |
| 블룸 → 나머지 4곳 | ❌ 없음. 블룸 고객은 오라클·NTT·네비우스·AEP·코어위브 | 블룸 보도자료 |
| 델 → 엔비디아 | ✅ 실재, 그리고 **물량의 축**. 신규 주문·백로그 과반이 베라 루빈 | 델 Q3 콜, 바클레이스 |

정리하면 이렇다. **기사가 그린 것은 공급망이 아니라 "같은 방향으로 주가가 움직인 5개 종목"이다.** 5개 사 중 3개(델·샌디스크·블룸)의 2026년 성장은 각각 다른 이유에서 나왔다 — 델은 엔비디아 랙 조립, 샌디스크는 낸드 가격, 블룸은 그리드 대기 우회 수요. 이걸 하나의 사슬로 묶으면 인과가 아니라 상관이 된다.

## 9. 숫자를 다시 계산해 보면 — 2GW는 무엇인가

기사에서 가장 중요한 숫자는 사실 "2GW"인데, 본문에는 한 번도 나오지 않는다(앤트로픽 투자 문단에 없다). 헬리오스 랙 스펙으로 역산해 보면 이 숫자의 무게가 보인다.

| 항목 | 값 | 출처 |
| --- | --- | --- |
| 랙 1대 소비 전력 | **245kW**(50V DC 버스바) / 256kW(AC 입력) | HPE QuickSpecs |
| 랙 1대 GPU | 72× MI455X, GPU당 2.5kW | AMD / HPE |
| 랙 1대 HBM | 31TB(432GB×72) | AMD |
| 랙 1대 메모리 대역폭 | 1.67PB/s | AMD |
| 랙 무게 | 약 3,946kg(액체 충전) | HPE |

2GW를 245kW로 나누면 **약 8,160랙**, GPU로는 **약 58.8만 장**, HBM만 **약 254PB**다. 원전 1기(1.4GW급)를 거의 두 대 붙여야 하는 규모이고, 여기에 CPU·NIC·냉각까지 얹으면 계약서의 "2GW"는 대략 IT 부하 기준으로 맞아떨어진다. `[추론]`

이 계산이 기사의 주장을 **부분적으로 뒷받침한다.** 2026년 AI 인프라의 병목이 GPU가 아니라 **전력·부지·냉각**으로 옮겨간 것은 사실이고, 그래서 블룸 같은 온사이트 발전 업체가 주가를 받은 것도 사실이다. 델 COO가 "AI 주문은 자본·고객 품질·**부지와 전력** 접근성까지 심사한다"고 말한 대목이 그 증거다. 다만 그 병목은 **5개 사를 하나로 묶는 병목이 아니라, 모든 사의 공통 제약**이다. 엔비디아 랙도 245kW를 먹는다.

## 10. 주가 — 기사는 로테이션의 정점에서 쓰였다

기사의 주가 문장은 **날짜를 붙였기 때문에 틀리지 않았다.** AMD는 12-07까지 두 배가 맞고(그 뒤 -23.5%), 델·샌디스크·블룸은 12-11까지 두 배가 맞다. 그런데 그 문장이 나온 주에 이 복합체가 같이 무너졌다.

| 종목 | YTD(12-14) | 최근 1개월 | 최근 3개월 |
| --- | --- | --- | --- |
| 델 | +139.7% | -13.3% | **-44.0%** |
| 블룸 | +103.3% | -8.0% | -31.3% |
| AMD | +90.7% | **-23.5%** | -17.2% |
| 엔비디아 | 4분기 **-45%** | — | — |
| S&P500 | +3.1% | -7.5% | -8.1% |

즉 **"엔비디아에서 추론 5대장으로"라는 로테이션은 11월까지의 이야기이고, 12월에는 5대장도 같이 팔렸다.** 이유는 기사가 쓴 것과 다르다. 엔비디아 쪽은 CEO 리스크(11월 중순 사임 → 11-23 복귀 → 복귀 랠리 전부 반납), SEC·법무부·상무부 조사, H200 대중 수출 중단, 그리고 **네오클라우드 자금 조달 경색**(엔스케일 웨스트버지니아 건설 중단)이다. 5대장 쪽은 금리 상승과 AI 설비투자 회수 의문이다. **같은 원인이고, 방향만 반대였을 뿐이다.**

이 대목이 이 기사를 읽는 핵심이다. 기사는 "왜 이 다섯이 오르나"를 회사 실적에서 찾았지만, 실제로는 **"엔비디아를 팔아서 생긴 자금이 어디로 갔나"**의 답에 가깝다. 그래서 엔비디아가 반등하거나 AI capex 우려가 커지면 다섯이 같이 빠진다. 실제로 그렇게 됐다.

## 11. 개발자 시선 — 이 기사에서 가져갈 것은 종목이 아니라 제약조건이다

정산·결제 백엔드를 하는 입장에서 이 기사를 읽으면 순서가 달라진다. 기사의 결론은 "이 다섯을 보라"인데, 우리 시스템에 영향을 주는 것은 그 아래 세 가지다.

**1) 추론 비용은 칩 스펙이 아니라 메모리에서 결정된다.** 이건 기사가 맞게 짚은 부분이고, 숫자로 확인된다.

- KV 캐시 크기는 `2 × 레이어 수 × KV헤드 수 × 헤드 차원 × 바이트`다. 70B급 모델(80레이어, GQA KV헤드 8, 헤드 128)을 FP8로 서빙하면 **토큰당 약 160KB**다.
- 128k 컨텍스트 한 건이면 **약 20GB**. 동시 세션 100개면 2TB.
- MI455X 한 장이 432GB이므로, 8장 노드(3.4TB)에 128k 세션 170개 남짓이 HBM에 들어간다. 넘치면 재계산하거나 플래시로 내려야 한다. **샌디스크의 "SSD 3배 처리량" 주장이 나오는 자리가 정확히 여기다.** `[추론]`(모델 구조 가정에 따른 계산)
- 그래서 랙 스펙에서 봐야 할 값은 FLOPS가 아니라 **HBM 용량·대역폭**(랙당 31TB / 1.67PB/s)이다.

**2) 에이전트는 추론을 곱한다 — 이게 진짜 비용 구조다.** 기사 표현대로 "한 업무에도 추론 연산이 여러 차례 반복"된다. AMD 리사 수는 OCP 2026에서 "월간 추론 토큰이 2년간 95배", "에이전트가 만든 트래픽이 올해 14배"라고 말했다. 백엔드 관점에서 이건 **API 한 번 호출 = 모델 호출 N번**이라는 뜻이다. 툴 콜 5단계짜리 에이전트 기능은 같은 답을 내는 단일 호출보다 토큰을 5~10배 쓴다. 단가가 20% 싼 칩으로 갈아타는 것보다, **툴 콜 왕복을 줄이고 컨텍스트를 캐시하는 것**이 먼저다.

**3) 락인은 CUDA만의 문제가 아니다 — 이제 랙 단위다.** AMD Helios는 UALink·UEC·OCP ORW 같은 개방 표준을 내세우지만, 245kW 액체냉각·50V DC 버스바·전용 매니폴드가 필요한 랙은 **데이터센터를 같이 고쳐야 한다**. 소프트웨어는 ROCm으로 열려 있고 vLLM·PyTorch가 day-zero로 붙지만, 전력·냉각·부지는 물리적으로 안 열린다. 뉴스에서 "개방형"이라는 단어를 볼 때 무엇이 열리고 무엇이 안 열렸는지 나눠 봐야 하는 이유다.

**4) 그래서 이 기사를 읽는 체크리스트는 셋이다.**

- **누가 누구에게 파는가**: 5개 사 중 계약으로 이어진 쌍은 AMD↔델, AMD↔앤트로픽 둘뿐이다. 나머지는 같은 테마다.
- **매출의 어느 부분이 그 테마인가**: 델은 AI 서버가 매출의 40%지만 그 과반이 엔비디아다. 샌디스크는 데이터센터가 25%다. 블룸은 최대 고객이 43%다.
- **숫자의 시제**: MI300A(2023)와 MI455X(2026)를 같은 문단에 놓으면 안 된다. "절반 가격"은 2024년 H100 대비 추정가다.

## 12. 판정 요약

| 기사의 요소 | 판정 | 근거 |
| --- | --- | --- |
| 학습→추론으로 무게중심 이동 | `[사실]` | AMD·델·샌디스크 콜 공통, 리사 수 "추론이 AI 시장 60%" |
| MI300A 스펙(24코어·228CU·128GB) | `[사실]` | AMD 제품 페이지 |
| MI300A가 추론의 선두 | ⚠️ 시제 오류 | El Capitan용 2023년 HPC APU, 델 라인업에 없음 |
| 엔비디아 대비 절반 이하 가격 | 🔶 `[벤더 주장]`/`[미확인]` | 2024년 씨티 MI300X 추정가, AMD 가격 미공시 |
| 메타·MS 등 빅테크 채택 증가 | ✅ `[사실]` (MI450 기준) | 메타 6GW, MS Helios 검증, 오픈AI 6GW, 오라클 5만 장 |
| AMD 2026 $50B↑ / 2027 $96.8B | ✅ `[사실]` | Q3 $13.38B, Q4 가이드 $17B, 2027 +80% 가이드 |
| 델이 AMD 칩 서버를 조립·납품 | ✅ `[사실]` | XE9785, R9815/R9825, Helios 랙 |
| 델 성장 = AMD 서버 | ❌ 인과 뒤바뀜 | 신규 주문·백로그 과반이 엔비디아 베라 루빈 |
| 델 FY27 $201.76B | ✅ `[사실]` | 가이던스 $202.0B |
| 샌디스크 FY26 +175.3% | ✅ `[사실]` | $20.248B |
| 샌디스크 성장이 추론 병목 해결 때문 | ⚠️ 부분 사실 | DC 25%, Edge 60%, 성장 2/3가 가격 |
| 추론→낸드(KV 캐시) 기술 논리 | 🔶 `[벤더 주장]` — 단 회사 IR이 같은 근거 제시 | 샌디스크 IR 슬라이드 |
| 샌디스크가 '삼전닉스 대비 가성비' | `[미확인]` — 1차 자료 없음 | 레이어가 다름(낸드=용량, HBM/DRAM=대역폭) |
| 블룸 2026 +120%대 | ✅ `[사실]` | $4.4~4.6B 가이드 |
| 블룸 "친환경" | 🔶 `[벤더 주장]` | 천연가스 기반 저배출 |
| 앤트로픽 $54.8B / 10배 | ✅ `[사실]` | 9개월 $33.2B, 런레이트 $81B |
| 앤트로픽 2026 흑자 전환 | ❌ 틀림 | 9개월 순손실 $104B, Q3 영업손실 $567M |
| 뮤즈·닷츠·듀엣 출시일 | ✅ `[사실]` | 연합뉴스, Claude 변경 로그 |
| 5개사 "수직 생태계" | ⚠️ 편집된 프레임 | 실제 계약 연결 2개 |
| 주가 두 배 이상 | ✅ `[사실]`(날짜 명시) — 단 그 주에 반전 | YTD 델 +140%, 블룸 +103%, AMD +91% |
| 엔비디아 급락 | ✅ `[사실]` | 4분기 -45%, 시총 -$2.7조 |

## 정리

- **숫자는 대체로 맞고, 문장이 틀렸다.** 5개 사의 가이던스·매출·성장률은 1차 공시와 거의 일치한다. 어긋난 곳은 "누가 그 성장을 만들었나"다.
- **MI300A는 2023년 12월 HPC용 APU**이고 실제 탑재처는 El Capitan(46,080개)이다. 2026년 추론 라인업은 MI355X/MI455X + Helios 랙이고, 기사는 정작 그 계약(메타 6GW·오픈AI 6GW·앤트로픽 2GW·오라클 5만 장·MS Azure)을 쓰지 않았다.
- **"절반 이하 가격"은 2024년 씨티 추정가**다. AMD는 지금도 가격을 공시하지 않는다.
- **델의 성장은 엔비디아가 만들었다.** 신규 AI 주문과 백로그의 과반이 베라 루빈 NVL72라고 델 경영진이 직접 말했다. 델은 AMD 서버도 진짜 만들지만, 그건 별개의 라인업이다.
- **샌디스크 +175%는 사실이나 데이터센터는 매출의 25%**, 순차 성장의 2/3가 가격이었다. "추론→KV 캐시→낸드" 논리는 회사 IR이 직접 제시하는 근거이긴 하다.
- **블룸은 숫자가 가장 깔끔하고 연결이 가장 없다.** 오라클 2.8GW·NTT 900MW가 실체이고, 앤트로픽과의 관계는 계약이 아니라 경로상 후보다.
- **앤트로픽은 흑자 전환이 아니다.** 9개월 GAAP 순손실 $104B, 3분기 영업손실 $567M. $81B는 런레이트이고 매출은 $33.2B(9개월)다.
- **유일한 실계약 연결은 AMD↔앤트로픽(2GW·$5B)** 과 AMD↔델이다. 나머지 세 회사는 각자 다른 이유로 올랐다.
- **주가는 날짜를 붙였기 때문에 틀리지 않았지만, 기사가 나온 주에 반전했다.** 12월에는 5대장도 같이 팔렸고, 원인은 엔비디아와 같았다(AI capex 회수 의문·금리·네오클라우드 자금).
- 개발자에게 남는 것은 종목이 아니라 **세 가지 제약**이다: HBM 용량·대역폭(KV 캐시)이 단가를 결정하고, 에이전트는 추론을 곱하며, 락인은 이제 랙 단위(전력·냉각)다.

## References

**원 기사**
- 매일경제, 「엔비디아 가고 … AI 판 뒤집을 추론 5대장 온다」, 2026-12-13 16:03(23:12 업데이트), 문일호 기자 — <https://www.mk.co.kr/news/it/12232897>
- 영문판 — <https://www.mk.co.kr/en/it/12232897>
- 매일경제, 「"엔비디아·삼전닉스, 나가 있어" … 내년 AI판 뒤집는다는 '추론 5대장'」, 2026-12-07 — <https://www.mk.co.kr/news/business/12228144>
- 매일경제, 「AMD, AI 에이전트 전용 서버 '헬리온' 공개」, 2026-10-13(리사 수 "추론의 해", 토큰 95배, 에이전트 트래픽 14배) — <https://www.mk.co.kr/en/it/12174373>
- 매일경제TV 같은 기사 — <https://mbnmoney.mbn.co.kr/news/view?news_no=MM1005982876>

**AMD**
- AMD Instinct MI300A 제품 페이지(24코어·228CU·128GB HBM3·5.3TB/s·출시 2023-12-06) — <https://www.amd.com/en/products/accelerators/instinct/mi300/mi300a.html>
- AMD Instinct MI455X 제품 페이지(432GB HBM4·23.3TB/s·40.3 PFLOPS MXFP4·출시 2026-07-23) — <https://www.amd.com/en/products/accelerators/instinct/mi400/mi455x.html>
- AMD Helios 랙스케일 솔루션(72×MI455X, 2.9EF FP4, 31TB HBM4, "참조 설계") — <https://www.amd.com/en/products/rackscale-solutions/helios.html>
- AMD, 2026년 3분기 실적(매출 $13.38B, DC $8.55B, Q4 가이드 $17B) — <https://ir.amd.com/news-events/press-releases/detail/1303/amd-reports-third-quarter-2026-financial-results>
- AMD Q3'26 프리페어드 리마크(2027 매출 +80% 이상 가이드) — <https://newsroom.amd.com/documents/2026/11/84f4476b-f064-4f0f-957c-fe484853e178.pdf>
- AMD·앤트로픽 전략적 파트너십(2GW MI450, 최대 $5B 투자, 2026-07-22) — <https://ir.amd.com/news-events/press-releases/detail/1292/amd-and-anthropic-announce-strategic-partnership-to-deploy-up-to-2-gigawatts-of-amd-instinct-mi450-series-gpus>
- AMD·오픈AI 6GW(2025-10-06, 워런트 1.6억 주) — <https://ir.amd.com/news-events/press-releases/detail/1260/amd-and-openai-announce-strategic-partnership-to-deploy-6-gigawatts-of-amd-gpus>
- AMD·메타 6GW(2026-02-24) — <https://ir.amd.com/financial-information/sec-filings/content/0000002488-26-000045/pressreleasedatedfebruary2.htm> / 8-K <https://www.sec.gov/Archives/edgar/data/2488/000000248826000045/amd-20260223.htm>
- AMD, 마이크로소프트 Helios 워크로드 검증(2026-11-23) — <https://newsroom.amd.com/news/microsoft-running-workload-validation-amd-helios-rackscale-solution/>
- LLNL, El Capitan 시스템 사양(MI300A 46,080개, 2.89EF) — <https://hpc.llnl.gov/hardware/compute-platforms/el-capitan>
- LLNL, El Capitan 하드웨어 개요(24 Zen4 코어, HBM3 공유, 6 XCD×38 CU) — <https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/hardware-overview>
- AMD, El Capitan 1위 등극(2024-11-18) — <https://ir.amd.com/news-events/press-releases/detail/1227/amd-accelerates-exascale-computing-to-new-heights-powering-the-fastest-supercomputer-ever-el-capitan>
- Tom's Hardware, 「Nvidia's H100 AI GPUs cost up to four times more than AMD's competing MI300X」(2024-02-02, 씨티 추정 $10~15k vs $30~40k, AMD 가격 미공시 확인) — <https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-h100-ai-gpus-cost-up-to-four-times-more-than-amds-competing-mi300x-amds-chips-cost-dollar10-to-dollar15k-apiece-nvidias-h100-has-peaked-beyond-dollar40000>

**델**
- Dell, FY27 3분기 실적(매출 $54.9B, AI 서버 $22B, 백로그 $132.3B, 가이드 $202B) — <https://investors.delltechnologies.com/news-events/press-releases/detail/1665/dell-technologies-delivers-third-quarter-fiscal-2027-financial-results>
- Dell Q3 FY27 콜 전문("신규 주문 과반이 베라 루빈 NVL72") — <https://investors.delltechnologies.com/_assets/_4168568ad3b2a99ca990b00268d4e269/delltechnologies/db/3595/34778/webcast_transcript/Q3_FY27_Transcript.pdf>
- Dell, 바클레이스 글로벌 테크놀로지 콘퍼런스(2026-12-09, "백로그 과반이 베라 루빈") — <https://investors.delltechnologies.com/_assets/_af6f8a5cf295ce4a3902adc34e941958/delltechnologies/db/3572/34783/file/Barclays_DELL_Transcript.pdf>
- Dell, SC26 AMD 확장(PowerEdge M8825, Helios 랙 72×MI455X, 2.9EF) — <https://www.dell.com/en-us/blog/dell-technologies-and-amd-offer-more-ways-to-deploy-ai-from-first-node-to-full-rack>
- Dell, AI Platform with AMD 모듈형 구성(XE7745·R7725, MI350P) — <https://www.dell.com/en-us/blog/dell-ai-platform-with-amd-adds-new-modular-configurations>
- Dell, MLPerf Inference 6.1(XE9785L + 8×MI355X) — <https://www.dell.com/en-us/infohub/articles/mlperf-inference-6-1-latest-benchmarking-results-with-dell-poweredge-xe9785l-equipped-with-amd-instinct-mi355x-and-dell-poweredge-xe7745-equipped-with-mi350p>
- PowerEdge XE9785 제품 페이지 — <https://www.dell.com/en-us/shop/ipovw/poweredge-xe9785>
- 24/7 Wall St, 「Most of Dell's New AI Server Orders Are Now for Nvidia's Vera Rubin」(2026-11-25, 루빈 첫 분기 $200억 언급) — <https://247wallst.com/investing/2026/11/25/most-of-dells-new-ai-server-orders-are-now-for-nvidias-vera-rubin/>

**샌디스크**
- Sandisk, FQ4 2026 실적(FY26 $20.248B +175%, DC $5.153B +437%) — <https://investor.sandisk.com/news-releases/news-release-details/sandisk-reports-fiscal-fourth-quarter-2026-financial-results>
- Sandisk, FQ1 2027 실적($11.03B, DC $4.80B) — <https://investor.sandisk.com/news-releases/news-release-details/sandisk-reports-fiscal-first-quarter-2027-financial-results>
- Sandisk, FQ1'27 IR 슬라이드(AI Inference / KV 캐시 / TLC·QLC / SSD 3배 처리량) — <https://investor.sandisk.com/static-files/4ca97b6e-7da4-4d52-b4ac-0e80f462716f>
- Sandisk, 8대1 주식분할 FAQ(2026-10-29, 11-20 분할 조정 거래) — <https://investor.sandisk.com/static-files/adc41ac6-9db7-4e6a-a29f-f73c1a0123e4>
- Motley Fool, 「Sandisk Revenue Up 378% on Datacenter, Edge」(2026-10-29) — <https://www.fool.com/investing/2026/10/29/sandisk-revenue-up-378-on-datacenter-edge-rapid-earnings-reaction/>

**블룸에너지**
- Bloom Energy, Q3 2026 실적·가이던스 상향 — <https://investor.bloomenergy.com/press-releases/press-release-details/2026/Bloom-Energy-Reports-Record-Third-Quarter-2026-Financial-Results-and-Raises-Full-Year-2026-Guidance/default.aspx>
- Bloom·오라클 최대 2.8GW 마스터 계약(2026-04-13) — <https://www.bloomenergy.com/news/bloom-energy-and-oracle-expand-strategic-partnership-to-deploy-up-to-2-8-gw-to-accelerate-ai-infrastructure-build-out/>
- The Globe and Mail(Motley Fool), 「2 Customers Made Up 69% of Bloom Energy's Revenue Last Quarter」(최대 상대방 43%) — <https://www.theglobeandmail.com/investing/markets/markets-news/motley/9234970/2-customers-made-up-69-of-bloom-energy-s-revenue-last-quarter-is-that-a-warning-sign-or-a-moat/>
- WSI.news, 「Bloom's Anthropic Opportunity Runs Through Power Partners」(2026-11-01, 계약 아닌 잠재 경로) — <https://www.wsi.news/bloom-anthropic-opportunity-power-partners/>
- The Model Press, AI 데이터센터 트래커(NTT DATA·블룸 900MW, 2026-11-05) — <https://themodelpress.com/ai-data-centers>

**앤트로픽**
- Claude 변경 로그, 「Claude Duet is out of research preview」(2026-12-10) — <https://claude.com/changelog/claude-duet-out-of-research-preview>
- Anthropic, 「Work has a new rhythm with Claude Duet」(2026-12-10, 150개국·EEA/영국/스위스 제외) — <https://claude.com/resources/articles/claude-duet-waitlist-lifted>
- TechCrunch, 「Anthropic sets IPO price range of $70 to $78」(2026-11-10, 9개월 $33.2B·런레이트 $81B) — <https://techcrunch.com/2026/11/10/anthropic-sets-ipo-price-range-of-70-to-78-per-share-to-reach-an-implied-valuation-of-1-404-trillion/>
- CNBC, 「Anthropic IPO: Cramer on revenue growth and valuation」(2026-11-10) — <https://www.cnbc.com/2026/11/10/anthropic-ipo-revenue-growth-cramer.html>
- New Runtime, 「Anthropic's IPO filing confirms an $81B October run-rate」(2026-11-17, 9개월 순손실 $104B·런레이트 정의) — <https://newruntime.com/analysis/research-anthropic-s-ipo-filing-confirms-an-81b-october-run-rate-and-a-26b-placement/>
- Frenzy Capital, 「Anthropic Sets Its IPO Range」(공모가 $83 확정, 11-19 거래) — <https://www.frenzycap.com/blog/anthropic-ipo-price-range>

**엔비디아·시장**
- CNBC, 「Nvidia stock erases gains sparked by Jensen Huang's surprise return」(2026-12-10, 4분기 -45%, 시총 -$2.7조, $130B 가이드) — <https://www.cnbc.com/2026/12/10/nvidia-stock-sinks-below-where-it-stood-before-huangs-surprise-comeback.html>
- CNBC, 「Nvidia plunges, longest weekly losing streak since 2008」(2026-11-20) — <https://www.cnbc.com/2026/11/20/nvidias-7-week-losing-streak-is-longest-since-2008-financial-crisis.html>
- Investing.com, 「Nvidia erases Huang comeback rally—and then some」(2026-12-14) — <https://www.investing.com/news/stock-market-news/nvidia-erases-huang-comeback-rallyand-then-some-5085957>
- Axios, 「Jensen Huang scrutiny lingers as Nvidia stock plunges」(2026-12-04) — <https://www.axios.com/2026/12/04/nvidia-jensen-huang-scrutiny-stock>
- SharpeShare, AMD·DELL·BE 수익률(2026-12-14 종가) — <https://www.sharpeshare.com/securities/AMD/performance> / <https://www.sharpeshare.com/securities/DELL/performance> / <https://www.sharpeshare.com/securities/BE/performance>

**AI 비서 출시**
- 연합뉴스, 「Meta launches Muse in S. Korea」(2026-12-10, 피클 주간 사용자 117만 명 인용) — <https://en.yna.co.kr/view/AEN20261210011100320>
- Korea Times, 「Meta's Muse enters Korea as AI agent race heats up」(2026-12-10, KTX 결제 단계 실패·요금제) — <https://www.koreatimes.co.kr/business/tech-science/20261210/metas-muse-enters-korea-as-ai-agent-race-heats-up>

**하드웨어 스펙**
- HPE, 「AMD Helios AI Rack by HPE QuickSpecs」(랙당 245kW@50VDC / 256kW AC, 72×MI455X, 18트레이 1P:4G, 약 3,946kg) — <https://www.hpe.com/us/en/collaterals/collateral.a50014674enw.html>
- AMD, Helios 블루프린트 브로슈어 — <https://www.amd.com/content/dam/amd/en/documents/products/accelerators/instinct/amd-instinct-helios-blueprint-brochure.pdf>
