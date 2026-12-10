---
layout: post
title: "아마존 '자바를 러스트로 다시 짠다' — 10~30%와 90%는 서로 다른 숫자다"
date: 2026-12-10 18:02:07 +0900
categories: [rust]
tags: [rust, java, jvm, aws, memory, aws-transform, migration]
---

디지털투데이가 「메모리 부족 시대, 자바 소프트웨어 러스트로 다시 짜라」를 실었다([디지털투데이](https://www.digitaltoday.co.kr/news/articleView.html?idxno=721807)). 원 출처는 The Information이 re:Invent 현장에서 한 AWS 데이브 트레드웰(Dave Treadwell) 수석부사장 인터뷰다([The Information](https://www.theinformation.com/newsletters/applied-ai/aws-dave-treadwell-memory-cpu-crunch), 유료). 요지는 이렇다.

- AI 수요로 AI 칩·CPU·메모리가 모두 부족하다. 가장 효과적인 대응은 소프트웨어 효율화다.
- 아마존은 "기본적으로 자바 회사"다. 그런데 메모리 절감의 핵심 수단으로 **AI를 시켜 자바 코드를 러스트로 바꾸는 작업**을 하고 있다.
- 일부 서비스는 이미 운영 환경에 배포됐다. **향후 1~2년 안에 아마존 서비스 대부분이 다시 작성될 가능성**이 있다.

자바·스프링으로 먹고사는 입장에서 그냥 넘기기 어려운 기사다. 그래서 숫자가 정확히 무엇을 가리키는지, 그리고 그 숫자가 내 서비스에도 해당하는지를 따져 봤다.

## 숫자 두 개를 분리해서 읽어야 한다

기사에는 두 숫자가 나온다. 둘은 성격이 다르다.

| 숫자 | 무엇을 바꿔서 나온 값인가 | 출처의 표현 |
| --- | --- | --- |
| **메모리 10~30% 절감** | **언어 전환만** | "low teens to low thirties percent", 서비스마다 크게 다름 |
| **D램·CPU 최대 90% 절감** | 언어 전환 **+ AI에 맡긴 성능 최적화**(자료구조·알고리즘·구현 변경) | "a small number of services", "as much as 90%" |

인터뷰 전문을 옮긴 번역본을 보면 트레드웰은 둘을 분명히 구분했다([Tiger Brokers 전재 인터뷰](https://www.itiger.com/news/1101904869)). 90%는 *몇몇* 서비스에서 나온 *최대치*이고, 언어만 바꾼 효과가 아니다. 자료구조와 알고리즘을 갈아엎으면 자바로 다시 짜도 메모리는 줄어든다. 따라서 **"러스트로 바꾸면 90% 준다"는 읽기는 틀리다.** 언어 효과로 볼 수 있는 숫자는 10~30%다.

두 숫자 모두 **아마존 경영진의 자기 보고**다. 어떤 서비스에서 어떻게 측정했는지는 공개되지 않았다. 재현할 수 있는 자료도, 중립적인 제3자 검증도 아직 없다.

## 벤치마크에서는 차이가 훨씬 크다. 그런데 왜 10~30%일까

언어별 효율 연구로 가장 많이 인용되는 논문은 Pereira 등의 「Ranking programming languages by energy efficiency」다([Science of Computer Programming, 2021](https://www.sciencedirect.com/science/article/pii/S0167642321000022), [저자 PDF](https://haslab.github.io/SAFER/scp21.pdf)). AWS도 2022년 러스트 홍보 글에서 이 연구를 인용했다([AWS Open Source Blog](https://aws.amazon.com/blogs/opensource/sustainability-with-rust/)). 이 논문의 Table 4를 보면 평균 피크 메모리는 가장 적은 언어(Pascal) 대비 **Rust 1.54배, Java 6.01배**다. 마이크로벤치마크에서는 자바가 러스트보다 약 4배 메모리를 더 쓴다.

그런데 아마존이 실제 서비스에서 언어만 바꿔 얻은 값은 10~30%다. 차이가 나는 이유는 이렇게 짐작된다(추론이다).

- **벤치마크는 런타임 오버헤드가 전부다.** Computer Language Benchmarks Game 문제는 작다. JVM 자체와 GC 여유분이 측정값 대부분을 차지한다.
- **실제 서비스 메모리는 대부분 데이터다.** 캐시, 커넥션 풀, 요청 버퍼처럼 *담고 있는 것*이 크다. 언어를 바꿔도 담는 데이터의 양은 그대로다.
- **벤치마크 코드는 극한까지 튜닝돼 있다.** 논문도 각 언어에서 *가장 빠른* 풀이만 골랐다. 일반 업무 코드와는 다르다.

정리하면 "자바는 러스트보다 몇 배 무겁다"는 벤치마크 감각을 그대로 서비스에 옮기면 과대평가가 된다. 아마존 자신의 숫자가 그 반증이다.

## AWS Transform은 실제로 이 일을 하는 도구인가

기사는 아마존이 **AWS Transform** 같은 AI 시스템으로 자바를 러스트로 바꾼다고 전했다. 공식 문서와 대조하면 이렇다.

- AWS Transform custom은 언어 간 마이그레이션을 지원 패턴으로 명시한다. 다만 **복잡도를 "Very High"로 분류**한다. 문서에 나온 예시는 Java→Python, C→Rust 등이고 **Java→Rust는 예시에 없다**([AWS Transform 사용자 가이드](https://docs.aws.amazon.com/transform/latest/userguide/custom.html)).
- 변환 방식은 자연어·문서·코드 샘플로 "변환 정의"를 만드는 것이다. 이 정의는 `SKILL.md` 형식이다. 파일럿을 돌린 뒤 대규모로 실행하고, 개발자가 결과를 검토하는 4단계 흐름이다.

그러니 "버튼 하나로 자바가 러스트가 된다"가 아니다. 사람이 변환 규칙을 정의하고 검토하는 **에이전트 기반 대규모 리라이트 파이프라인**에 가깝다. 아마존은 자사 서비스에 이것을 쓰고 있다는 뜻으로 읽는 게 맞다. 이 리라이트를 정말 믿을 수 있는지 검증하는 문제는 [Anthropic의 러스트 리라이트 검증 글](/2026/11/28/anthropic-katelyn-lesse-rust-rewrite-verification/)에서 따로 다뤘다.

## 그럼 스프링 서비스는 지금 러스트로 다시 짜야 하나

아마존의 결정을 내 서비스에 옮기기 전에 따져 볼 것이 있다.

**1. 규모가 다르다.** 아마존의 셈은 "절약한 메모리 = 다른 AWS 사업에 줄 수 있는 용량"이다. 수만 대에서 10%를 줄이면 데이터센터 하나를 만들어 낸 셈이 된다. 파드 몇 개짜리 서비스에서 10~30%는 노드 한 대 값도 안 될 수 있다. 반면 리라이트 비용과 러스트를 유지할 인력은 고정비로 남는다. 트레드웰은 AI 변환 비용을 "한 번만 드는 비용"이라고 했지만, **유지보수 비용**은 그 말에 들어 있지 않다.

**2. JVM 안에서 먼저 줄일 수 있는 게 있다.** 언어를 바꾸기 전에 해 볼 수 있는 것들이다.

- **압축 객체 헤더(Compact Object Headers).** JDK 25에서 정식 기능이 됐다([JEP 519](https://openjdk.org/jeps/519)). JEP 본문에 따르면 한 SPECjbb2015 설정에서 힙을 22% 덜 쓰고 CPU 시간을 8% 덜 썼다. 기본값은 아니다. `-XX:+UseCompactObjectHeaders`로 켜야 한다(기본값화는 별도 [JEP 534](https://openjdk.org/jeps/534)).
- **힙 상한 점검.** 컨테이너 메모리 대비 힙 비율을 확인한다. 과하게 잡힌 힙은 그 자체로 낭비다.
- **자료구조 점검.** 박싱된 컬렉션, 거대한 캐시가 없는지 본다. 90% 절감의 상당 부분은 이런 최적화에서 나왔다.

이 항목들은 리라이트 없이 바로 적용할 수 있다. 아마존 90%의 절반쯤이 "최적화" 몫이라는 걸 생각하면 먼저 해 볼 가치가 있다.

**3. 러스트가 맞는 자리는 따로 있다.** 처리량이 크고 지연 시간에 민감한 데이터 플레인, 사이드카, 프록시가 그렇다. 2022년 AWS 글에 실린 Tenable 사례가 그런 자리였다. 자바스크립트로 된 메트릭 필터 사이드카를 러스트로 바꿔 메모리를 95% 줄였다([AWS Open Source Blog](https://aws.amazon.com/blogs/opensource/sustainability-with-rust/), 사례 기업 수치). 언어를 바꿔 실제 효과를 본 사례는 대부분 이런 *작고 뜨거운* 컴포넌트다. [디스코드의 Go→Rust 사례](/2026/06/10/discord-rewrites-go-service-in-rust-actual-impact/)도 같은 유형이다.

## 정리

- 기사 내용 자체는 원 인터뷰와 맞다. 다만 **10~30%(언어만)와 90%(언어+최적화, 일부 서비스 최대치)를 구분해서 읽어야** 한다.
- 두 숫자 모두 아마존 경영진의 자기 보고다. 측정 방법은 공개되지 않았고 중립 검증도 없다.
- 마이크로벤치마크의 자바·러스트 메모리 차이(약 4배)는 실제 서비스에 그대로 옮겨지지 않는다. 아마존 자신의 10~30%가 그 증거다.
- AWS Transform은 언어 간 변환을 "Very High" 복잡도로 분류하는, 사람이 검토하는 파이프라인이다.
- 보통 규모의 스프링 서비스라면 순서가 있다. **JVM 튜닝(JDK 25 압축 헤더 등)과 자료구조 점검을 먼저** 하고, 그다음 핫스팟 컴포넌트만 골라 러스트로 옮긴다. "전부 다시 짜기"는 아마존의 규모와 인력에서 나온 결정이다.

## References

1. 황치규, 「[Tech Insight] "메모리 부족 시대, 자바 소프트웨어 러스트로 다시 짜라"」, 디지털투데이, 2026-12-09. <https://www.digitaltoday.co.kr/news/articleView.html?idxno=721807>
2. Catherine Perloff, "AWS' Dave Treadwell on the Memory and CPU Crunch", The Information, 2026-12-08(유료). <https://www.theinformation.com/newsletters/applied-ai/aws-dave-treadwell-memory-cpu-crunch>
3. 위 인터뷰의 번역 전재(Q&A 전문), Tiger Brokers. <https://www.itiger.com/news/1101904869>
4. AWS, "Custom — AWS Transform User Guide". <https://docs.aws.amazon.com/transform/latest/userguide/custom.html>
5. Rui Pereira et al., "Ranking programming languages by energy efficiency", *Science of Computer Programming*, 2021. <https://www.sciencedirect.com/science/article/pii/S0167642321000022> (저자 PDF: <https://haslab.github.io/SAFER/scp21.pdf>)
6. Shane Miller, Carl Lerche, "Sustainability with Rust", AWS Open Source Blog, 2022-02-11. <https://aws.amazon.com/blogs/opensource/sustainability-with-rust/>
7. OpenJDK, "JEP 519: Compact Object Headers" (JDK 25). <https://openjdk.org/jeps/519>
8. OpenJDK, "JEP 534: Compact Object Headers by Default". <https://openjdk.org/jeps/534>
