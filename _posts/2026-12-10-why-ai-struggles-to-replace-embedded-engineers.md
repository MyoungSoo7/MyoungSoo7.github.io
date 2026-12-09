---
layout: post
title: "AI 가 임베디드를 대체하기 어려운 이유 — 컴파일은 통과해도 보드는 안 움직인다"
date: 2026-12-10 00:44:23 +0900
categories: [AI, Embedded]
tags: [embedded, llm, hardware-in-the-loop, iso-26262, do-178c, functional-safety, ai-coding]
---

웹 백엔드에서는 "AI 가 코드를 짜고 사람은 리뷰만 한다"는 말이 점점 현실이 되고 있다. 임베디드 개발자에게 같은 말을 하면 대개 웃는다. 그 웃음에 근거가 있는지, 아니면 그냥 직업적 방어 본능인지 논문과 표준 문서를 놓고 따져 봤다.

결론부터 말하면 이렇다. **AI 는 임베디드 코드를 꽤 잘 짠다. 그러나 그 코드가 맞는지 확인하는 비용과 책임은 여전히 물리 세계에 묶여 있다.** 대체가 어려운 이유는 생성 능력이 아니라 이 검증 쪽에 있다.

> **출처 등급.** 아래 수치는 전부 동료심사 논문이나 arXiv 논문의 원문 표에서 가져왔다. 각 논문이 쓴 모델과 시점이 다르다(GPT-4 부터 Claude Sonnet 4.5 까지). 그래서 논문끼리 수치를 직접 비교하면 안 되고, 최신 모델은 더 잘할 수 있다. 표준 관련 내용은 ISO·FAA·EASA 공식 문서 기준이다. 이 주제로 최신 모델들을 같은 조건에서 비교한 중립 벤치마크는 찾지 못했다.

## 1. 증거 ① — "단순한 문제"에서도 절반 수준

[EmbedAgent / EmbedBench](https://arxiv.org/abs/2506.11003)(Xu et al., 2025)는 임베디드 프로그래밍·회로 설계·플랫폼 이식을 묶은 벤치마크다. 3개 하드웨어 플랫폼에서 9종 부품을 다루는 126개 케이스로 구성된다. 저자들은 케이스 난도를 "HumanEval 처럼 비교적 단순하다"고 설명한다. 그런데도 결과는 이렇다.

| 과제 | 최고 성적 (pass@1) |
| --- | --- |
| 회로도를 주고 Arduino 코드 작성 | 55.6% (DeepSeek-R1) |
| 회로도까지 직접 설계하고 코드 작성 | 50.0% (DeepSeek-R1) |
| Raspberry Pi Pico MicroPython 으로 이식 | 73.8% (Claude 3.7 Sonnet thinking) |
| ESP32 **ESP-IDF** 로 이식 | **29.4%** (Claude 3.7 Sonnet thinking) |

틀린 이유를 보면 더 흥미롭다.

- **7-세그먼트 디스플레이:** 숫자별로 각 핀에 어떤 전압 레벨을 줘야 하는지 틀린다. 해당 부품 오류의 약 41~44% 가 이 유형이다.
- **푸시 버튼:** 디바운스를 제대로 처리하지 못한다. 버튼 관련 오류의 약 40~48% 를 차지한다.
- **ESP-IDF:** 생성 코드 504건 중 211건(약 41.9%)이 문법 오류였다. 프롬프트에 ESP-IDF 버전을 명시했는데도 그 버전에 없는 함수를 쓴다.

디바운스는 임베디드 입문 첫 주에 배우는 내용이다. 그런데 이런 버그는 컴파일러가 잡지 못한다. 손가락으로 버튼을 눌러 봐야 드러난다.

## 2. 증거 ② — 레지스터 주소를 지어낸다

워싱턴대 [Englhardt et al.](https://arxiv.org/abs/2307.03817)은 실제 센서·액추에이터 쌍을 붙인 hardware-in-the-loop 테스트벤치를 직접 만들었다. 그 위에서 GPT-3.5·GPT-4·PaLM 2 로 450회 실험을 돌렸다.

GPT-4 는 생각보다 잘했다. I2C 인터페이스를 66% 확률로 기능하게 만들었고, nRF52 전력 최적화로 소비 전류를 12.2µA 까지 떨어뜨리기도 했다. 그런데 6축 IMU(LSM6DSO)를 붙이는 과제에서는 결과가 급락했다.

- **GPT-3.5:** 컴파일되는 코드를 꾸준히 냈지만 **전부** 틀린 값을 냈다. 100% 가 레지스터 주소나 설정값 중 하나 이상을 지어냈다.
- **GPT-4:** 실제로 동작하는 코드는 16% 였다. 센서를 읽긴 했지만 g 단위 환산 스케일을 틀린 경우가 따로 16% 더 있었다.

저자들은 원인을 이렇게 본다. 이 센서는 2018년에 나왔고 학습 데이터 시점 이전에 공개된 코드와 문서가 적었다. 이건 임베디드라는 분야의 구조적 문제다. **새 칩, 새 SDK 버전, 새 데이터시트는 매년 쏟아지는데, 모델이 본 예제는 언제나 과거의 것이다.** 웹 프레임워크라면 Stack Overflow 답변 수천 개가 금방 쌓이지만, 신형 MCU 의 특정 주변장치 레지스터 맵은 그 칩의 데이터시트 한 곳에만 있는 경우가 많다.

27개 모델을 ESP32 IoT 시나리오 8종으로 평가한 [Babiuch & Smutný (2026)](https://www.mdpi.com/1999-5903/18/2/94)도 같은 결론이다. 간단한 앱은 19~23개 모델이 컴파일되는 코드를 냈다. 그런데 클라우드 DB 와 Grafana 까지 엮는 복잡한 시나리오에서 실제로 동작한 모델은 3~5개뿐이었다. 가장 흔한 실패는 **존재하지 않는 라이브러리를 지어내거나 API 를 잘못 쓰는 것**이었다.

## 3. 반론 — 전문가 스킬을 주면 거의 다 푼다

공정하려면 반대쪽 증거도 봐야 한다. [IoT-SkillsBench](https://arxiv.org/abs/2603.19583)(Li et al., ACM CAIS 2026)는 Claude Sonnet 4.5 로 Arduino·ESP-IDF·Zephyr 3개 플랫폼의 42개 과제를 풀게 했다. 378회 실험을 모두 **실제 보드에 플래시해서** 검증했다.

| 설정 | ESP-IDF 해결 (BC@5) | Zephyr 해결 (BC@5) |
| --- | --- | --- |
| 스킬 없음 | 31/42 | 28/42 |
| LLM 이 만든 스킬 | 27/42 | 27/42 |
| **사람 전문가가 쓴 스킬** | **41/42** | **41/42** |

사람 전문가가 쓴 짧은 스킬 문서를 주면 거의 다 푼다. 그러니 "AI 는 임베디드를 못 한다"는 말은 이미 틀렸다. 하지만 이 표를 다시 보면 세 가지가 눈에 들어온다.

1. **효과를 낸 건 사람 전문가의 지식이었다.** LLM 이 스스로 만든 스킬은 오히려 스킬이 없을 때보다 성적이 나빴다(ESP-IDF 31 → 27). 저자들은 자동 생성 스킬이 "잘못된 플랫폼 가정을 강화할 수 있다"고 쓴다.
2. **끝까지 못 푼 2건은 펌웨어로는 원래 풀 수 없는 문제였다.** 하나는 5V RTC 모듈을 3.3V ESP32-S3 에 물려서 생긴 불안정이었다. 다른 하나는 로터리 엔코더의 회전 방향 규약이 모델마다 달라서 프롬프트로 정답을 정의할 수 없는 경우였다. 저자들도 이것을 에이전트의 한계가 아니라 "근본적인 하드웨어 모호성"이라고 분류했다.
3. **검증에만 사람 손으로 약 100시간이 들었다.** 저자들이 직접 적은 수치다. 생성은 몇 초 걸리지만, 그 결과를 실제 보드에서 확인하는 일은 사람이 했다.

## 4. 대체가 어려운 다섯 가지 구조적 이유

위 증거를 묶으면 이유가 모델 성능이 아니라 **분야의 구조**에 있다는 게 보인다.

**① 정답이 텍스트가 아니라 물리량이다.** 웹 코드는 테스트를 돌리면 끝난다. 임베디드 코드의 정답은 오실로스코프 파형, 센서 값, 소비 전류, 모터 회전 방향이다. IoT-SkillsBench 는 실패를 세 단계로 나눈다. 컴파일 실패(CF), **컴파일과 플래시는 됐지만 동작이 틀림(BF)**, 동작까지 맞음(BC). AI 코딩의 자동 피드백 루프(컴파일 → 테스트 → 수정)는 CF 까지만 닫힌다. BF 를 보려면 보드와 계측 장비가 있어야 하고, 대개 사람이 있어야 한다.

**② 하드웨어 자체가 모호하다.** 같은 품번이라도 리비전마다 다르고, 칩에는 에라타가 있고, 브레이크아웃 보드마다 풀업 저항이 다르다. 엔코더 방향처럼 정답이 문서에 없는 경우도 있다. 이런 정보는 학습 데이터에 없다. 그 보드를 손에 든 사람만 안다.

**③ 학습 데이터가 늘 뒤처진다.** EmbedBench 의 ESP-IDF 버전 불일치와 Englhardt 의 LSM6DSO 사례가 같은 이야기다. 벤더 SDK 는 메이저 버전마다 API 가 바뀌는데, 모델은 가장 많이 본 옛 버전으로 끌려간다.

**④ 기능안전 인증은 "누가 책임지는가"를 묻는다.** 자동차는 ISO 26262, 항공은 DO-178C 를 따른다. 이런 분야에서 코드는 동작하는 것만으로 부족하고, 요구사항부터 코드와 테스트까지 **추적 가능해야** 한다. 개발 도구가 산출물에 오류를 넣을 수 있다면 그 도구 자체를 자격 인정해야 한다. 항공은 [FAA AC 20-115C](https://www.faa.gov/documentlibrary/media/advisory_circular/ac_20-115c.pdf)가 인정하는 DO-330 을 따르고, 자동차는 [ISO 26262-8](https://www.iso.org/standard/68390.html)의 소프트웨어 도구 신뢰도 조항을 따른다. 그런데 출력이 비결정적인 LLM 을 이 틀에서 어떻게 자격 인정할지는 아직 정해진 답이 없다.
   - 자동차 AI 안전 문서인 [ISO/PAS 8800:2024](https://www.iso.org/standard/83303.html)는 범위에서 이 문제를 명시적으로 뺐다. 적용 범위 설명에 이 문서가 **"AI 방법을 쓰는 소프트웨어 도구에 대한 구체적 지침은 제공하지 않는다"**고 적혀 있다.
   - 항공 쪽 연구([Dmitriev et al., 2023](https://doi.org/10.18420/se2023-ws-19))는 EUROCAE/SAE 작업반의 분석을 인용한다. 실용적인 크기의 ML 모델에서는 학습 데이터와 모델 사이의 추적성 검증을 "실질적으로 수행할 수 없다"는 것이다. 이 논문은 비행 탑재 ML 모델을 다루지만, 추적성이라는 같은 벽이 LLM 이 생성한 코드의 근거를 대는 일에도 있다.
   - EASA 는 [SC-AI-01](https://www.easa.europa.eu/en/final-special-condition-sc-ai-01-trustworthiness-machine-learning-based-systems-issue-01) 같은 특별 조건과 [CoDANN](https://www.easa.europa.eu/en/document-library/general-publications/concepts-design-assurance-neural-networks-codann-ii) 같은 연구로 길을 닦는 중이다. 다만 이 문서들이 다루는 대상은 기체에 탑재되는 ML 시스템이다. LLM 을 코드 생성 도구로 쓰는 경우에 대한 지침은 아니다.
   - 그래서 현실적인 형태는 이렇다. AI 가 초안을 쓰고, **자격 있는 사람이 그 초안을 자기 산출물로 검증하고 서명한다.** 서명하는 사람은 대체되지 않는다.

**⑤ 실패의 비용이 비대칭이다.** 웹 서비스 버그는 롤백하면 된다. 출하된 MCU 펌웨어 버그는 리콜이 되고, 브레이크·인슐린 펌프·산업용 로봇에서는 사람이 다친다. OTA 를 지원하지 않는 기기도 아직 많다. "일단 배포하고 고치자"가 성립하지 않는 분야에서는 생성 속도보다 검증 비용이 훨씬 중요하다.

## 5. 그래서 임베디드 개발자의 일은 어떻게 바뀌나

대체는 어렵지만 일의 모양은 이미 바뀌고 있다. 위 논문들이 공통으로 가리키는 방향은 이렇다.

- **스킬·지식 문서를 쓰는 사람이 된다.** IoT-SkillsBench 에서 성적을 끌어올린 건 모델 교체가 아니라 사람이 쓴 짧은 플랫폼 지식이었다. 핀맵, SDK 버전별 함정, 보드 리비전 차이를 정리한 문서가 그대로 에이전트의 실력이 된다.
- **HIL 테스트벤치를 만드는 사람이 된다.** Englhardt 의 워크플로에서는 사람과 AI 가 함께 작업하자 LoRa 환경센서 구축 성공률이 25% 에서 100% 로 올랐다. 하드웨어 경험이 전혀 없는 참가자도 포함된 결과다. 핵심은 AI 의 출력을 물리적으로 확인하는 루프였다. 이 루프를 설계하고 자동화하는 것이 사람의 일로 남는다.
- **서명하는 사람으로 남는다.** 인증 분야에서 최종 책임은 자격을 갖춘 사람에게 있다. AI 가 빨라질수록 사람의 시간은 작성에서 검증으로 옮겨 간다.

[모델 성능보다 문제 접근 방식과 검증 전략]({% post_url 2026-12-07-problem-framing-and-verification-over-model-performance %})에서 "결과를 정의하고 검증하고 보장하는 사람"이 가장 비싸진다고 썼다. 임베디드는 그 명제가 가장 극단적으로 드러나는 분야다. 여기서는 검증의 대상이 화면 속 테스트 결과가 아니라 **손에 쥔 보드와 그 보드가 움직이는 세상**이기 때문이다.

---

## References

1. Xu, R. et al. *EmbedAgent: Benchmarking Large Language Models in Embedded System Development.* arXiv:2506.11003, 2025. <https://arxiv.org/abs/2506.11003>
2. Englhardt, Z. et al. *Exploring and Characterizing Large Language Models for Embedded System Development and Debugging.* arXiv:2307.03817, 2023. <https://arxiv.org/abs/2307.03817>
3. Li, Y. et al. *Skilled AI Agents for Embedded and IoT Systems Development* (IoT-SkillsBench). ACM Conference on AI and Agentic Systems, 2026. arXiv:2603.19583. <https://arxiv.org/abs/2603.19583> · <https://dl.acm.org/doi/full/10.1145/3786335.3813205>
4. Babiuch, M., Smutný, P. *Benchmarking Large Language Models for Embedded Systems Programming in Microcontroller-Driven IoT Applications.* Future Internet 18(2):94, 2026. <https://www.mdpi.com/1999-5903/18/2/94>
5. ISO. *ISO/PAS 8800:2024 Road vehicles — Safety and artificial intelligence.* <https://www.iso.org/standard/83303.html>
6. ISO. *ISO 26262-8:2018 Road vehicles — Functional safety — Part 8: Supporting processes.* <https://www.iso.org/standard/68390.html>
7. FAA. *Advisory Circular 20-115C, Airborne Software Assurance* (DO-178C·DO-330 인정). 2013. <https://www.faa.gov/documentlibrary/media/advisory_circular/ac_20-115c.pdf>
8. Dmitriev, K. et al. *Tool Qualification Aspects in ML-Based Airborne Systems Development.* SE 2023 Workshops. <https://doi.org/10.18420/se2023-ws-19>
9. EASA. *Final Special Condition SC-AI-01 — Trustworthiness of Machine Learning based Systems.* <https://www.easa.europa.eu/en/final-special-condition-sc-ai-01-trustworthiness-machine-learning-based-systems-issue-01>
10. EASA. *Concepts of Design Assurance for Neural Networks (CoDANN) II.* 2024. <https://www.easa.europa.eu/en/document-library/general-publications/concepts-design-assurance-neural-networks-codann-ii>
