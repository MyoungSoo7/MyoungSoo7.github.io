---
layout: post
title: "「Interview with a Spring Boot Architect in 2026.」 풍자 해부 — EAGER·생성자 27개·4.6GB·가상 스레드 10커넥션 농담을 Spring Boot 4.2·Hibernate 7.4 공식 문서로 대조하면"
date: 2026-12-20 21:50:00 +0900
categories: [backend, spring]
tags: [spring-boot, spring-boot-4, hibernate, jpa, eager-fetching, n-plus-one, ddl-auto, flyway, liquibase, spring-security, virtual-threads, loom, hikaricp, jackson-3, restclient, resttemplate, webclient, spring-debugger, satire, 풍자, 팩트체크]
---

> **요약.** 2026-12-20 밤, Kai Lentit 채널의 개발자 풍자 영상 「Interview with a Spring Boot Architect in 2026.」의 요약본이 전달됐다. 2026-12-11(UTC) 공개된 5분 57초짜리 모큐멘터리로, 가상의 '시니어 스프링 부트 아키텍트 Peter Julange'가 스프링 부트 생태계의 나쁜 관행을 하나도 빠짐없이 "클린 코드"라고 옹호한다. 웃긴 이유는 명확하다. 농담 하나하나가 **실제로 그렇게 동작하는 기본값**이거나, **공식 문서가 명시적으로 경고하는 안티패턴**이기 때문이다.
>
> 1. **영상 정체 — "스프링 부트는 이렇게 하는 것이다"를 끝까지 밀어붙이는 6축 풍자.** 채널은 개발자 풍자 시리즈로 알려진 Kai Lentit(@programmersarealsohuman5909), 영상은 JetBrains의 Spring Debugger 플러그인 스폰서다. 대사에는 "Spring Boot Framework / Interview with senior Spring Boot developer Peter Julange - aired on © The Spring Boot"라고 적혀 있다. `[풍자/영상]`/`[사실]`
> 2. **① 테스트 — "통합 테스트라면 애플리케이션 전체가 떠야 한다" → 문자열 포매터 하나에 컨텍스트·Hibernate·커넥션 풀을 로딩해 "1 test passed. 11 seconds."** 과장이지만 `@SpringBootTest`가 전체 컨텍스트를 띄우는 건 사실이다. 공식 문서는 `@WebMvcTest`·`@DataJpaTest` 같은 **테스트 슬라이스**로 "애플리케이션의 한 조각"만 로딩하라고 안내하고, 순수 단위 테스트로 충분한 것은 스프링 컨텍스트 없이 돌리라고 말한다. `[사실]`/`[실무 해설]`
> 3. **② Hibernate — "전부 EAGER로 둔다. Hibernate는 기본값으로 두는 게 최고다. Raw SQL 금지. N+1? 그게 뭐지?" → 그러면서 중요한 쿼리는 네이티브 PostgreSQL로 짜고, 운영 스키마는 Hibernate가 update하게 둔다.** Jakarta Persistence의 기본값은 `@ManyToOne`·`@OneToOne`이 **EAGER**, `@OneToMany`·`@ManyToMany`가 **LAZY**다. Hibernate 7.4 가이드는 "**EAGER 페칭은 거의 항상 나쁜 선택**"이라 못 박고 N+1을 경고하며, `hbm2ddl.auto=update`는 "**프로덕션 환경에 적합하지 않다**"고 적는다. Flyway/Liquibase 마이그레이션 + `validate`가 정석이다. `[사실]`
> 4. **③ "클린 코드" — 생성자 27개 서비스(SRP라고 주장), 영업시간을 BigDecimal로 반환, "당신은 서비스가 아니라 프록시와 얘기하는 것", "우리 싱글톤은 현재 고객을 저장한다. Clean code."** 27개 인자는 SRP가 아니라 SRP 위반 신호다. `BigDecimal`은 임의 정밀도 10진수(금액·정밀 계산)용이지 영업시간용이 아니다. 프록시는 트랜잭션·캐시·보안을 얹는 AOP 메커니즘이고 self-invocation 같은 문서화된 함정이 있다. **싱글톤 빈에 요청 상태를 저장하는 것은 경쟁 조건과 고객 간 개인정보 유출이다.** Spring 문서는 "stateful 빈은 prototype, stateless 빈은 singleton"을 규칙으로 적는다. `[사실]`/`[실무 해설]`
> 5. **④ 보안·의존성·메모리 — "Spring Security는 아주 쉽다. 필터 18개를 두 달 만에 짰다. 왜 되냐고? 그건 스프링에 물어봐라." · "Maven 의존성 트리가 8,000줄쯤 되나?" · "4.6GB? JVM이 알아서 최적화해 줄 거다."** Spring Security는 `FilterChainProxy` → `SecurityFilterChain` 구조이고 필터 순서는 `FilterOrderRegistration`이 정한다. 문서의 단순 설정 예제 로그에 찍히는 필터가 15개(설정에 따라 달라진다)이니 18개는 과장이지만, 필터 체인을 이해하지 못하는 건 풍자가 아니다. 8,000줄·4.6GB는 측정·관리 대상이고, "JVM이 최적화한다"는 메모리 계획이 아니다. `[사실]`/`[실무 해설]`
> 6. **④ Virtual Threads — "가상 스레드 덕분에 1만 요청이 같은 10개 DB 커넥션을 훨씬 더 효율적으로 기다린다. Spring Boot magic."** `spring.threads.virtual.enabled=true`를 켜도 HikariCP의 `maximumPoolSize` 기본값은 **10**이다. Spring 블로그는 가상 스레드로 동시성을 높이려면 "**커넥션 풀의 가용 커넥션**, 메모리, 남는 CPU가 있어야 한다"고 먼저 적는다. 가상 스레드는 기다림을 가볍게 만들 뿐, 10개 커넥션의 처리량 상한을 늘리지 않는다. `[사실]`
> 7. **⑤ 마이그레이션 — "javax→jakarta는 5분 걸렸다. 의존성을 설득하는 데 48개월 걸렸다." · "Spring Boot 4가 Jackson 3를 줬다. 우리는 Jackson 2 매퍼가 있다." · "RestTemplate, RestClient, WebClient."** `javax`→`jakarta`는 Boot 3.0(2022-11-24, Jakarta EE 10)의 전환이고, Boot 4.0(2025-11-20)은 **Jackson 3를 기본**으로 채택했다(`com.fasterxml.jackson` → `tools.jackson`, 불변 `JsonMapper`). Jackson 2 병행은 마이그레이션용으로 남아 있고 `spring.jackson.use-jackson2-defaults`·deprecated `spring-boot-jackson2` 모듈이 유예 장치다. HTTP 클라이언트는 Boot 4에서 `spring-boot-starter-restclient`(RestClient·RestTemplate)와 `spring-boot-starter-webclient`(WebClient)로 스타터가 분리됐고, RestTemplate은 Framework 7.1에서 `forRemoval=true`(8.0 제거 예정)다. `[사실]`
> 8. **⑥ 빈 로딩·디버깅 — "소스·어노테이션·자동 설정·의존성 버전·프로파일·외부 파일·환경 설정·누가 만들었는지·어떤 포스트프로세서가 건드렸는지 알면 된다. 그게 기능(feature)이다." → JetBrains Spring Debugger가 빈을 보여 준다며 "우리 감사 서비스는 안 로드됐네. 그래서 감사 기록이 깔끔했구나."** `--debug` 조건 평가 리포트, Actuator `beans`·`conditions`·`configprops`, Spring Debugger의 로드/미로드 빈 표시가 공식 수단이다. 조건부 빈이 조용히 빠지면 감사·보안이 실제로 작동하지 않을 수 있으므로, 시작 시 필수 빈 존재를 검증해야 한다. `[사실]`/`[실무 해설]`
>
> **판정: 영상의 농담은 거의 전부 "스프링 부트를 쓰면서 기본값과 문서를 모르는 조직"을 겨눈 것이고, 공식 문서에는 그 농담의 반대편(안전한 기본값·테스트 슬라이스·마이그레이션 경로·측정 수단)이 전부 적혀 있다.** 전날 발행한 「MSA에서 Kotlin Spring 의존성 걷어내기」가 "프레임워크를 걷어낸다"는 쪽 트레이드오프였다면, 이 영상은 "프레임워크에 남아 있으면서 동작을 모른다"는 반대편 트레이드오프다.

표기 규칙: **[풍자/영상]** = 영상 대사·연출에서 확인한 풍자(영문 대사는 YouTube 자막, 타임스탬프는 사용자 전달 요약 표기) · **[사실]** = 공식 문서·1차 저장소·스펙에서 확인한 내용 · **[실무 해설]** = 그 풍자가 가리키는 실제 동작과 실무 대안에 대한 해설·판단 · **[미확인]** = 확인하지 못한 것.

⚠️ 이 글은 2026-12-20 22:00 KST 기준이다. 기준선은 Spring Boot 4.2.1(2026-12-18; BOM 관리 버전 Spring Framework 7.1.1·Hibernate 7.4.18.Final·Jackson 3.1.9·HikariCP 7.1.0·Jakarta Persistence 3.2.0·Tomcat 11.0.30), Spring Framework 7.1.1(2026-12-17), Spring Boot 4.0.0 GA(2025-11-20; Hibernate 7.1.8.Final·Jackson 3.0.2), Spring Boot 3.0.0 GA(2022-11-24), Hibernate ORM 7.4 User Guide, Jakarta Persistence 3.2, Java SE 25, HikariCP README다. 영상은 2026-12-11(UTC) 공개, 5분 57초, JetBrains Spring Debugger 스폰서. **필자는 이 글의 코드를 빌드·실행해 보지 않았고**, 운영 환경에서 부하 테스트를 하지 않았다. 아래 코드는 문서의 API 서명과 규칙을 옮긴 개념 예시다.

---

## 1. 영상이 말한 것 — 6개 축과 타임스탬프

영상은 인터뷰 형식이지만 질문자는 목소리만 나오고, 답하는 쪽은 "Spring Boot Framework, Interview with senior Spring Boot developer Peter Julange"라는 애니메이션 캐릭터다. 채널은 Kai Lentit(@programmersarealsohuman5909, 2026-12-20 검색 기준 구독자 약 41.3만), 설명란에는 "Programmer humor / Java humor / spring / Hibernate / Quarkus / Java beans / java ee" 태그와 JetBrains Spring Debugger 스폰서 링크(`plugins.jetbrains.com/plugin/25302-spring-debugger`)가 있다. `[사실]`

| # | 축 | 타임스탬프(요약 표기) | 영상 대사(영문 원문 요지) |
| --- | --- | --- | --- |
| ① | 무거운 테스트 | 00:01 · 01:51 · 02:14 | "Is it normal for Spring integration tests to start half the application? No. Should be all of the application." · "So here we're testing one string formatter. First we need the application context, Hibernate and the connection pool to load. This is an enterprise string formatter." · "Why was this database loaded in for the button click? It all already knows you will need a database at some point." |
| ② | Hibernate·DB | 00:31 · 03:38 | "I set everything to EAGER. Hibernate? Why tweak it? It works out of the box. I keep Hibernate on the default settings, yes. Raw SQL? Raw SQL is not allowed on these premises. N+1 what?" · "Database independence is very important to us. All the important queries are native PostgreSQL. We let Hibernate update the production schema." |
| ③ | 클린 코드·프록시·싱글톤 | 00:46 · 01:31 · 02:41 | "27 constructor arguments. Single responsibility service. Clean code." · "This application returns our opening hours in BigDecimal. The service doesn't take direct calls. You're speaking to its proxy. You're not that privileged." · "Our singleton stores the current customer. Clean code." |
| ④ | 보안·의존성·메모리·가상 스레드 | 00:56 · 01:31 · 02:20 · 02:55 | "Spring Security is very easy. All 18 filters I wrote in 2 months. Does it work? Yes. Why? That's more of a Spring question." · "Our Maven dependency tree is like what 8,000 lines?" · "Virtual threads let 10,000 requests wait for the same 10 database connections much more efficiently. It's Spring Boot magic." · "The JVM will optimize it, yeah 4.6GB. … It has everything to be compatible with everything that ever happened in the past 20 years." |
| ⑤ | 버전 마이그레이션·HTTP 클라이언트·Jackson | 02:55 · 04:36 · 04:43 | "I think javax to Jakarta took 5 minutes. Persuading the dependency took 48 months." · "RestTemplate, RestTemplate, RestClient, RestTemplate, RestClient, WebClient. It pays to go with popular." · "Spring Boot 4 gave us Jackson 3. We have a Jackson 2 mapper. I'm just one of many people with the same problem. Become one of us, so that we have more people with the same problem." |
| ⑥ | 빈 로딩·디버깅 | 03:52 · 04:07 | "You just need to know the current source, annotations, automatic configuration, dependency versions, profiles, external files, environment settings, who created it, which post-processor touched it. … That is a feature." · "Do you know which beans actually get loaded? The appropriate ones." · "The Spring Debugger in IntelliJ IDEA shows you. What's that one? Our audit service, it doesn't look like it's loaded. Well, that explains the clean audit!" · "The context is still starting. It'll be ready in 12 minutes." |

---

## 2. ① 무거운 테스트 — "엔터프라이즈급 문자열 포매터"

### 2.1 영상이 비꼬는 것

- [00:01] 인터뷰어가 "스프링 통합 테스트가 애플리케이션의 절반만 띄우는 게 정상이냐"고 묻자, "아니오. 애플리케이션 전체가 떠야 한다. 모델, 뷰, 컨트롤러 전부."라고 답한다. `[풍자/영상]`
- [01:51] 화면에는 문자열 포매터 하나를 테스트하는데 `ApplicationContext`, Hibernate, 커넥션 풀이 전부 로딩된다. "이게 엔터프라이즈급 문자열 포매터다." 그러고는 "ah… 1 test passed. 11 seconds." `[풍자/영상]`
- [02:14] 버튼 클릭 하나에 DB까지 로딩된 것을 두고 "언젠가 DB가 필요할 걸 스프링이 미리 아는 것"이라고 합리화한다. `[풍자/영상]`

### 2.2 문서가 말하는 것 — 전체 컨텍스트는 기본값이지만 선택이 아니다

Spring Boot 문서 "Testing Spring Boot Applications"는 이렇게 적는다. `[사실]`

> If you want to focus only on the web layer and not start a complete `ApplicationContext`, consider using `@WebMvcTest` instead.

그리고 "Auto-configured Tests" 절은 테스트 슬라이스를 이렇게 정의한다. `[사실]`

> Spring Boot's auto-configuration system works well for applications but can sometimes be a little too much for tests. It often helps to load only the parts of the configuration that are required to test a "slice" of your application. … Each slice restricts component scan to appropriate components and loads a very restricted set of auto-configuration classes.

구체적으로 문서가 적은 슬라이스는 이렇다. `[사실]`

| 애노테이션 (Boot 4.2 모듈) | 로딩 범위 | 문서에 적힌 제한 |
| --- | --- | --- |
| `@WebMvcTest` (`spring-boot-webmvc-test`) | Spring MVC 인프라 + `@Controller`·`@ControllerAdvice`·`Converter`·`Filter`·`HandlerInterceptor`·`WebMvcConfigurer` 등 | "Regular `@Component` and `@ConfigurationProperties` beans are not scanned." `MockMvc`를 자동 구성 |
| `@DataJpaTest` (`spring-boot-data-jpa-test`) | `@Entity` 클래스 + Spring Data JPA 리포지토리, 임베디드 DB(있으면) | "Regular `@Component` and `@ConfigurationProperties` beans are not scanned." 기본적으로 각 테스트가 트랜잭션이고 끝나면 롤백 |
| `@JsonTest` | JSON 직렬화·역직렬화 | 웹·DB 계층 없음 |
| `@SpringBootTest` | 전체 `ApplicationContext` | 통합 테스트·실서버 기동용 |

한 가지 Boot 4 변화도 있다. 슬라이스 애노테이션이 각각 별도 테스트 모듈로 나뉘었다. 문서는 `@WebMvcTest`를 "`spring-boot-webmvc-test` 모듈"의 것으로, `@DataJpaTest`를 "`spring-boot-data-jpa-test` 모듈"의 것으로 적고, 패키지도 `org.springframework.boot.webmvc.test.autoconfigure`·`org.springframework.boot.data.jpa.test.autoconfigure`다. Boot 3처럼 `spring-boot-test-autoconfigure` 하나만 의존하면 슬라이스 애노테이션이 잡히지 않는다. `[사실]`

그리고 문서가 직접 못 박는 제약이 하나 있다. `[사실]`

> Including multiple "slices" by using several `@…Test` annotations in one test is not supported.

### 2.3 실무 해설 — 무엇을 언제 쓰나

문자열 포매터는 스프링 빈이 필요 없는 순수 함수다. `@SpringBootTest`로 테스트할 이유가 없다. JUnit 테스트 하나로 끝난다. 컨트롤러의 매핑·직렬화·예외 처리는 `@WebMvcTest` + `MockMvc`, 리포지토리 쿼리·엔티티 매핑은 `@DataJpaTest`(필요하면 Testcontainers의 실제 DB로 교체), 여러 계층을 실제로 통과하는 시나리오만 `@SpringBootTest`로 검증하는 것이 문서가 그리는 그림이다. `[실무 해설]`

```java
// Spring Boot 4.2 문서의 @WebMvcTest 설명을 옮긴 개념 예시 (빌드·실행 검증 안 함)
@WebMvcTest(OpeningHoursController.class)
class OpeningHoursControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    OpeningHoursService service;

    @Test
    void returnsTuesdayOpeningHours() throws Exception {
        given(service.openingHours(DayOfWeek.TUESDAY)).willReturn("09:00-18:00");

        mockMvc.perform(get("/opening-hours").param("day", "TUESDAY"))
                .andExpect(status().isOk());
    }
}
```

`@SpringBootTest`가 항상 11초인 것은 아니다. Spring TestContext 프레임워크는 같은 설정의 테스트 클래스 사이에서 컨텍스트를 캐시하므로, 설정이 같은 테스트가 많으면 전체 컨텍스트 비용은 한 번만 낸다. 반대로 `@MockitoBean`이나 프로퍼티를 테스트마다 다르게 주면 캐시 키가 달라져 컨텍스트가 여러 번 뜬다. "문자열 포매터 하나에 11초"는 농담이지만, CI에서 이 비용이 수십 번 반복되는 것은 흔한 일이다. `[실무 해설]`

---

## 3. ② Hibernate — "전부 EAGER, 그러나 기본값은 건드리지 않는다"는 이중 모순

### 3.1 영상이 비꼬는 것

- [00:31] "나는 전부 EAGER로 설정한다. Hibernate? 왜 손대나, 그냥 잘 돌아간다. 기본 설정을 유지한다. Raw SQL? 이 건물에서는 Raw SQL 금지다. N+1? 그게 뭐지?" `[풍자/영상]`
- [03:38] "데이터베이스 독립성은 우리에게 아주 중요하다. 중요한 쿼리는 전부 네이티브 PostgreSQL이다. 우리는 Hibernate가 운영 스키마를 업데이트하게 둔다." `[풍자/영상]`

### 3.2 연관관계의 기본값 — EAGER와 LAZY는 애노테이션마다 다르다

Jakarta Persistence 3.2 스펙이 정의하는 기본 fetch 타입은 이렇다. `[사실]`

| 애노테이션 | 기본 fetch 타입 | 의미 |
| --- | --- | --- |
| `@ManyToOne` | **EAGER** | 연관 엔티티를 로딩 시점에 함께 가져온다 |
| `@OneToOne` | **EAGER** | 같음 |
| `@OneToMany` | **LAZY** | 실제 접근 시점에 가져온다 |
| `@ManyToMany` | **LAZY** | 같음 |
| `@ElementCollection` | **LAZY** | 같음 |
| `@Basic` | **EAGER** | 기본 컬럼(직접 매핑) |

Hibernate 7.4 User Guide §31.6.1 "Fetching associations"는 이 기본값을 이렇게 설명한다. `[사실]`

> EAGER fetching is almost always a bad choice. Prior to Jakarta Persistence, Hibernate used to have all associations as LAZY by default. … Hence, the `@ManyToOne` and the `@OneToOne` associations are now EAGER by default. The EAGER fetching strategy cannot be overwritten on a per query basis, so the association is always going to be retrieved even if you don't need it. Moreover, if you forget to `JOIN FETCH` an EAGER association in a JPQL query, Hibernate will initialize it with a secondary statement, which in turn can lead to N+1 query issues. So, EAGER fetching is to be avoided.

영상의 모순이 여기서 드러난다. "기본 설정을 유지한다"는 말은 이미 `@ManyToOne`·`@OneToOne`을 전부 EAGER로 두는 것과 같고, "전부 EAGER로 설정한다"는 말은 컬렉션까지 EAGER로 바꾸겠다는 것이다. 둘 다 문서가 "피하라"고 적은 방향이다. `[실무 해설]`

올바른 방향은 반대다. 연관관계는 명시적으로 `fetch = FetchType.LAZY`로 두고, 필요한 화면·쿼리에서만 `JOIN FETCH`·`@EntityGraph`·DTO 프로젝션으로 한 번에 가져온다. `[실무 해설]`

```java
// 개념 예시 (빌드·실행 검증 안 함)
@Entity
class Order {

    @ManyToOne(fetch = FetchType.LAZY)          // 기본값은 EAGER → 명시적으로 LAZY
    @JoinColumn(name = "customer_id")
    private Customer customer;

    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY) // 기본값 LAZY
    private List<OrderLine> lines = new ArrayList<>();
}
```

### 3.3 "Raw SQL 금지"라는 스프링 규칙은 없다

"중요한 쿼리는 전부 네이티브 PostgreSQL"이라면서 "Raw SQL은 금지"라는 말은 그 자체로 모순이고, 스프링에 그런 규칙도 없다. Spring Framework 6.1부터는 유창한 JDBC 클라이언트 `JdbcClient`가 공식 API이고, `JdbcTemplate`·네임드 파라미터 `NamedParameterJdbcOperations`도 그대로 있다. Hibernate 안에서도 네이티브 쿼리(`@Query(nativeQuery = true)` 등)를 쓸 수 있고, SQL 매퍼가 필요하면 jOOQ·MyBatis 같은 선택지가 Spring Boot와 함께 쓴다. 어떤 쿼리를 JPA 파생 쿼리·JPQL로 두고 어떤 것을 SQL로 내리는지는 문서가 아니라 팀의 데이터 접근 전략 문제다. `[실무 해설]`

N+1은 "그게 뭐지"로 넘길 수 있는 주제가 아니다. Hibernate 가이드가 말하는 EAGER 연관의 보조 SELECT, LAZY 컬렉션을 루프에서 하나씩 초기화하는 코드 모두 같은 증상(쿼리 1 + N)을 만든다. 탐지는 `spring.jpa.properties.hibernate.generate_statistics=true`와 Hibernate 통계, SQL 로그, APM/트레이스, 테스트의 쿼리 수 단언으로 한다. `[실무 해설]`

### 3.4 운영 스키마를 Hibernate가 update하게 두면 안 되는 이유

Spring Boot "Database Initialization" 문서는 `spring.jpa.hibernate.ddl-auto`의 지원 값이 `none`, `validate`, `update`, `create`, `create-drop`이라고 적고, 기본값은 이렇게 정한다. `[사실]`

> If an embedded database is identified and no schema manager (Flyway or Liquibase) has been detected, `ddl-auto` defaults to `create-drop`. In all other cases, it defaults to `none`.

그리고 같은 문서는 "한 가지 메커니즘으로 스키마를 생성하는 것을 권장한다"며 Flyway·Liquibase를 "higher-level database migration tool"로 안내한다. Hibernate 7.4 가이드 §31.1은 더 직접적이다. `[사실]`

> Although Hibernate provides the `update` option for the `hibernate.hbm2ddl.auto` configuration property, this feature is not suitable for a production environment. An automated schema migration tool (e.g. Flyway, Liquibase) allows you to use any database-specific DDL feature (e.g. Rules, Triggers, Partitioned Tables). … You should always use an automatic schema migration tool and have all the migration scripts stored in the Version Control System.

Hibernate 가이드 §5 "Schema Generation"도 "자동 스키마 생성은 테스트와 프로토타이핑에는 유용하지만, 프로덕션 환경에서는 증분 마이그레이션 스크립트로 스키마를 관리하는 것이 훨씬 유연하다"고 적는다. `[사실]`

실무 기본값은 이렇게 잡는다. `[실무 해설]`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate   # 운영: validate 또는 none. 스키마 변경은 Flyway/Liquibase가 한다
  flyway:
    enabled: true
```

`update`가 위험한 이유는 문서가 말하는 "프로덕션에 적합하지 않음" 이상으로 구체적이다. 컬럼 삭제·타입 축소·제약 조건 변경은 Hibernate가 감지해도 안전하게 마이그레이션하지 못하고, 돌이킬 수 있는(rollback) 스크립트와 리뷰 기록도 남지 않는다. 반대로 `validate`는 엔티티와 실제 스키마가 어긋나면 애플리케이션 기동을 실패시켜, 배포 전에 불일치를 잡아 준다. `[실무 해설]`

---

## 4. ③ "클린 코드" — 생성자 27개, BigDecimal 영업시간, 프록시 특권, 싱글톤 고객 저장

### 4.1 생성자 27개 — "Single responsibility service"

[00:46] 영상의 캐릭터는 "27 constructor arguments. Single responsibility service. Clean code."라고 말한다. `[풍자/영상]`

Spring 문서는 생성자 주입을 권장한다. `[사실]`

> Since you can mix constructor-based and setter-based DI, it is a good rule of thumb to use constructors for mandatory dependencies and setter methods or configuration methods for optional dependencies. … The Spring team generally advocates constructor injection, as it lets you implement application components as immutable objects and ensures that required dependencies are not null.

하지만 "생성자 주입 = SRP"는 아니다. 생성자 주입은 의존성이 필수임을 타입으로 보장하고 불변성을 주는 패턴이고, SRP(단일 책임 원칙)는 "클래스가 바뀌어야 할 이유가 하나여야 한다"는 설계 원칙이다. 협력자가 27개라면 바뀌어야 할 이유도 27가지일 가능성이 높다. 프레임워크는 인자 개수를 제한하지 않으므로, 27개 인자를 받는 서비스를 막아 주는 것은 리뷰와 설계뿐이다. 도메인 경계로 나누고, 필요하면 파사드 뒤에 숨기고, 한 서비스가 읽기·쓰기·알림·정산을 전부 떠안지 않게 하는 것이 답이다. `[실무 해설]`

### 4.2 영업시간을 BigDecimal로 — 타입 선택의 풍자

[01:31] "이 애플리케이션은 영업시간을 BigDecimal로 반환한다." 후반에는 "화요일 영업시간을 BigDecimal로 보여 준다"는 말이 다시 나온다. `[풍자/영상]`

Java SE 25 Javadoc은 `BigDecimal`을 "Immutable, arbitrary-precision signed decimal numbers"로 정의한다. 임의 정밀도의 부호 있는 10진수로, 금액·세율·정밀한 소수 연산처럼 `double`의 이진 부동소수점 오차를 피해야 하는 곳에 쓴다. `[사실]` "화요일 영업시간"은 `DayOfWeek` + `LocalTime`(개점·폐점) 또는 `ZoneId`가 붙은 시간 구간이지 10진수가 아니다. 모든 값을 가장 정밀한 타입으로 표현하겠다는 "시니어 아키텍트의 결정"을 비꼬는 개그다. `[실무 해설]`

### 4.3 "당신은 서비스가 아니라 프록시와 얘기하는 것" — 프록시는 특권이 아니라 메커니즘

[01:31] "서비스는 직접 호출을 받지 않는다. 당신은 그 프록시와 말하고 있는 것이다. 당신은 그렇게 특권이 있지 않다." `[풍자/영상]`

Spring AOP 문서는 프록시를 이렇게 설명한다. `[사실]`

> Spring AOP uses either JDK dynamic proxies or CGLIB to create the proxy for a given target object. JDK dynamic proxies are built into the JDK, whereas CGLIB is a common open-source class definition library (repackaged into `spring-core`).

CGLIB 프록시는 런타임에 만들어지는 대상 타입의 서브클래스라서 `final` 클래스는 프록시할 수 없고 `final`·`private` 메서드는 어드바이스할 수 없다. `[사실]` 그래서 `@Transactional`·`@Async`·`@Cacheable` 같은 애노테이션이 붙어도 호출 경로에 따라 동작이 달라진다. `@Transactional` 문서는 이렇게 못 박는다. `[사실]`

> For both kinds of proxies, only external method calls coming in through the proxy are intercepted. This means that self-invocation (in effect, a method within the target object calling another method of the target object) does not lead to an actual transaction at runtime even if the invoked method is marked with `@Transactional`.

프록시는 트랜잭션·보안·캐시·비동기 같은 횡단 관심사를 요청 경로에 끼워 넣는 장치다. "특권"이 아니라 구현 세부이고, 호출자 입장에서는 대체로 투명하지만 self-invocation, `final`, `equals`/`hashCode`, 스택 트레이스에서 새어 나온다. 프록시가 방해된다면 자기 자신을 주입하거나 리팩터링해 호출을 분리하고, 그래도 싫다면 AspectJ 바이트코드 위빙이나 명시적 `TransactionTemplate`·`JdbcClient`를 선택한다. `[실무 해설]`

### 4.4 싱글톤 빈에 현재 고객을 저장 — 이건 농담이 아니라 보안 사고다

[02:41] "우리 싱글톤은 현재 고객을 저장한다. Clean code." `[풍자/영상]`

Spring Framework 문서 "Bean Scopes"는 이렇게 적는다. `[사실]`

> As a rule, you should use the prototype scope for all stateful beans and the singleton scope for stateless beans.

그리고 같은 문서는 싱글톤을 이렇게 정의한다. "컨테이너에 빈 정의 하나를 만들면, Spring 컨테이너는 그 클래스의 인스턴스를 단 하나만 만든다. 싱글톤 스코프는 Spring의 기본 스코프다." `[사실]` 즉 컴포넌트 스캔이 만든 일반 `@Service`는 전부 싱글톤이고, 요청 A가 필드에 고객 A를 넣고 이어서 요청 B가 고객 B를 넣으면 요청 A의 응답에 고객 B의 정보가 나갈 수 있다. 부하가 몰릴 때만 재현되는 경쟁 조건이고, **고객 간 개인정보 유출**이다. `[실무 해설]`

```java
// 영상의 풍자: 싱글톤 빈이 현재 고객을 필드에 들고 있다 — 모든 요청이 공유한다
@Service
public class OrderService {
    private Customer currentCustomer;          // 경쟁 조건 · 고객 간 정보 섞임

    public void setCurrentCustomer(Customer c) { this.currentCustomer = c; }
    public Receipt placeOrder(Cart cart) { /* currentCustomer 사용 */ return null; }
}

// 상태 없는 싱글톤: 요청 데이터는 파라미터로 받는다
@Service
public class StatelessOrderService {
    public Receipt placeOrder(Customer customer, Cart cart) { /* ... */ return null; }
}
```

요청 범위 상태가 정말 필요하면 `@RequestScope`(스코프 프록시)나 `RequestContextHolder`, 또는 메서드 파라미터·명시적 컨텍스트 객체를 쓴다. `SecurityContextHolder`도 기본은 스레드 단위이고 필터 체인이 요청 끝에 정리한다. 싱글톤 필드에 "현재 고객"을 두는 순간 그 정리도 무력화된다. 가상 스레드를 써도 스레드마다 상태가 생기는 문제는 그대로다. `[실무 해설]`

---

## 5. ④ 보안·의존성·메모리·가상 스레드 — "10개 커넥션을 더 효율적으로 기다린다"

### 5.1 "필터 18개를 두 달 만에" — Spring Security는 필터 체인이다

[00:56] "Spring Security는 아주 쉽다. 18개 필터를 두 달 만에 짰다. 작동하나? 예. 왜? 그건 좀 더 스프링에 물어볼 질문이다." `[풍자/영상]`

Spring Security 문서 "Servlet Architecture"는 구조를 이렇게 설명한다. `[사실]`

> Spring Security's Servlet support is contained within `FilterChainProxy`. `FilterChainProxy` is a special `Filter` provided by Spring Security that allows delegating to many `Filter` instances through `SecurityFilterChain`.

`FilterChainProxy`는 빈이고 보통 `DelegatingFilterProxy`로 감싸진다. `SecurityFilterChain`은 어떤 요청에 어떤 필터가 실행될지 정한다. 필터는 `HttpSecurity`로 선언하고, 순서는 `FilterOrderRegistration`이 관리한다. 문서는 "일반적으로 Spring Security 필터의 순서를 알 필요는 없지만" 알 필요가 있을 때 `FilterOrderRegistration` 코드를 보라고 안내한다. `[사실]`

문서에 실린 DEBUG 로그 예제는 `csrf`·`httpBasic`·`formLogin`·`authorizeHttpRequests`만 설정한 단순한 체인인데, 여기에 찍히는 필터가 15개다(`DisableEncodeUrlFilter`부터 `AuthorizationFilter`까지). 설정과 의존성에 따라 개수는 달라지므로 "18개"가 정확한 수치라는 근거는 없지만, **필터 체인이 길고 순서가 중요하다는 점은 사실이다.** 필터 목록은 DEBUG 로그(`Will secure any request with [...]`)로 확인할 수 있고, Spring Debugger는 컨트롤러 엔드포인트에 필요한 인증·권한을 인라인 힌트로 보여 준다. "왜 되냐고? 스프링에 물어봐라"가 풍자인 이유는, 실제로는 디버그 로그와 Spring Debugger, 문서화된 필터 순서로 확인할 수 있기 때문이다. `[사실]`

### 5.2 Maven 의존성 트리 8,000줄 — 측정하고 줄일 수 있는 영역

[01:31] "pom.xml은 읽기 아주 쉽다. 우리 Maven 의존성 트리는 뭐, 8,000줄쯤 되나?" `[풍자/영상]`

Spring Boot는 `spring-boot-dependencies` BOM으로 관리 의존성 버전을 맞춘다. Boot 4는 "모든 기술에 전용 스타터"로 모듈을 쪼갰고, 예를 들어 `spring-boot-starter-web`은 `spring-boot-starter-webmvc`로 대체됐다. `[사실]` 그렇다고 전이 의존성이 사라지는 것은 아니다. `mvn dependency:tree`로 실제 트리를 보고, `mvn dependency:analyze`로 쓰지 않는 선언 의존성을 찾고, Enforcer 플러그인으로 금지 의존성·버전 수렴을 강제하는 것이 관리 방법이다. "8,000줄"은 농담이지만, 관리하지 않으면 몇 년 안에 실제로 그 길이가 된다. `[실무 해설]`

### 5.3 4.6GB — "JVM이 알아서 최적화해 줄 거다"

[02:55] "JVM이 알아서 최적화해 줄 거다. 그래, 4.6GB. … 왜 이렇게 크냐고? 지난 20년 동안 호환돼야 했던 모든 것과 호환되려면 그래야 한다." 앞부분에는 "Native image는 환상적이다. 7만 시간 빌드 끝에 70밀리초 만에 시작한다"는 말도 나온다. `[풍자/영상]`

JVM의 JIT·GC는 처리량과 지연을 최적화하지만, 애플리케이션이 잡고 있는 힙·메타스페이스·스레드 스택을 마법처럼 줄이지는 않는다. 컨테이너 메모리 한도, `-XX:MaxRAMPercentage`, 힙 덤프·JFR·Actuator 메트릭으로 무엇이 메모리를 쓰는지 측정하고, 필요하면 클래스 데이터 공유(CDS)·AOT 처리·GraalVM 네이티브 이미지를 검토한다. 네이티브 이미지는 기동 시간을 크게 줄일 수 있지만 빌드 비용과 리플렉션 설정이라는 대가가 있고, Spring Boot 4.2는 GraalVM 25 이상을 요구한다. "7만 시간 빌드 후 70ms"는 그 트레이드오프를 과장한 개그다. `[사실]`/`[실무 해설]`

### 5.4 Virtual Threads — 1만 요청이 10개 커넥션을 "더 효율적으로 기다린다"

[02:20] "가상 스레드는 1만 개의 요청이 같은 10개의 DB 커넥션을 훨씬 더 효율적으로 기다리게 해 준다. Spring Boot magic." `[풍자/영상]`

이 문장이 이 영상에서 가장 정확한 농담이다. Spring Boot 문서 "Task Execution and Scheduling"은 이렇게 적는다. `[사실]`

> When virtual threads are enabled (using Java 21+ and `spring.threads.virtual.enabled` set to true) this will be a `SimpleAsyncTaskExecutor` that uses virtual threads.

즉 `spring.threads.virtual.enabled=true`를 켜면 Boot가 자동 구성하는 `AsyncTaskExecutor`가 가상 스레드 기반으로 바뀐다. `[사실]` 그런데 HikariCP README는 `maximumPoolSize`에 대해 이렇게 적는다. `[사실]`

> This property controls the maximum size that the pool is allowed to reach, including both idle and in-use connections. Basically this value will determine the maximum number of actual connections to the database backend. … When the pool reaches this size, and no idle connections are available, calls to `getConnection()` will block for up to `connectionTimeout` milliseconds before timing out. *Default: 10*

Spring 블로그 "Embracing Virtual Threads"(Mark Paluch, 2022-10-11)는 동시성 향상의 전제 조건을 이렇게 꼽는다. `[사실]`

> Higher concurrency can be achieved if the system has additional resources necessary for concurrency. Specifically, these are:
> 1. Available connections in a connection pool
> 2. Sufficient memory to serve the increased load
> 3. Unused CPU time

정리하면 이렇다. `[실무 해설]`

- 가상 스레드는 DB 커넥션을 기다리는 동안 캐리어 플랫폼 스레드를 붙잡지 않고 언마운트된다. 그래서 **기다리는 비용은 줄어든다.** 1만 개의 요청이 10개 커넥션을 기다리는 것은 실제로 더 싸게 기다린다.
- 그러나 **동시에 DB 작업을 수행할 수 있는 수는 여전히 커넥션 10개다.** 평균 커넥션 점유 시간이 10ms라면 이론적 상한은 약 10 / 0.01 = 1,000 쿼리/초다(리틀의 법칙). 가상 스레드를 켜도 이 상한은 그대로다. 쿼리 튜닝, 트랜잭션 범위 축소, 커넥션을 잡은 채 외부 HTTP 호출을 하지 않기, DB가 감당할 수 있는 크기로 풀 조정이 처리량을 바꾼다.
- 풀을 무작정 키우면 좋아지지 않는다. HikariCP 위키 "About Pool Sizing"은 풀 크기를 DB가 감당할 수 있는 동시 작업 수에 맞추라고 조언한다.
- `synchronized` 안에서 블로킹할 때 가상 스레드가 플랫폼 스레드에 고정(pinning)되던 문제는 JDK 21의 제약이었고, **JDK 24의 JEP 491**("Synchronize Virtual Threads without Pinning", Closed/Delivered, Release 24)이 synchronized 메서드·블록에서 블로킹하는 가상 스레드가 플랫폼 스레드를 놓아주도록 바꿨다. Java 25 LTS 환경이라면 이 수정이 들어 있다. 그래도 오래된 JDBC 드라이버·라이브러리는 버전을 확인해야 한다. `[사실]`

---

## 6. ⑤ 버전 마이그레이션 — javax→jakarta 48개월, Jackson 3 vs 2, HTTP 클라이언트 삼파전

### 6.1 javax→jakarta — "5분 걸렸고, 의존성 설득에 48개월"

[02:55] "javax에서 Jakarta로 바꾸는 건 5분 걸린 것 같다. 의존성을 설득하는 데 48개월 걸렸다." `[풍자/영상]`

Spring Boot 3.0.0은 2022-11-24에 나왔고, 3.0 마이그레이션 가이드는 이렇게 적는다. `[사실]`

> Whenever Spring Boot depends on a Jakarta EE specification, Spring Boot 3.0 has upgraded to the version that is included in Jakarta EE 10. … Jakarta EE now uses `jakarta` packages rather than `javax`. … Be especially careful that older Java EE dependencies are no longer directly or transitively used in your build. For example, you should always be using `jakarta.servlet:jakarta.servlet-api` and not `javax.servlet:javax.servlet-api`.

그리고 3.0은 "Java 17 이상을 요구한다. Java 8은 더 이상 지원하지 않는다"고 명시한다. `[사실]` Boot 4.0.0(2025-11-20)은 Jakarta EE 11·Servlet 6.1·Spring Framework 7.x·Jackson 3 세대로 올라갔고(4.0.0 BOM 관리 버전 Hibernate 7.1.8.Final, Jackson 3.0.2), 이 글의 기준선인 Boot 4.2.1은 Spring Framework 7.1.1·Hibernate 7.4.18.Final·Jackson 3.1.9·HikariCP 7.1.0·Jakarta Persistence 3.2.0·Tomcat 11.0.30을 관리한다. Boot 4.2는 Java 17~27 호환에 GraalVM 25 이상을 요구한다. `[사실]`

"5분 대 48개월"은 측정된 통계가 아니라 풍자다. 패키지 이름 치환(`javax.` → `jakarta.`)은 IDE 일괄 치환과 OpenRewrite 레시피로 빠르게 끝나지만, 실제로 시간을 잡아먹는 것은 **클래스패스에서 아직 `javax.*` API를 쓰는 전이 의존성**과 Java 17 요구에 걸리는 오래된 라이브러리다. `[실무 해설]`

### 6.2 HTTP 클라이언트 — RestTemplate·RestClient·WebClient

[04:36] "RestTemplate, RestTemplate, RestClient, RestTemplate, RestClient, WebClient. 인기 있는 걸 고르는 게 이득이다." `[풍자/영상]`

Spring Boot 4.0 마이그레이션 가이드의 스타터 표는 클라이언트를 이렇게 나눈다. `[사실]`

| 용도 | 스타터 (Boot 4) | 테스트 스타터 |
| --- | --- | --- |
| 명령형(동기) `RestClient`·`RestTemplate` | `spring-boot-starter-restclient` | `spring-boot-starter-restclient-test` |
| 리액티브 `WebClient` | `spring-boot-starter-webclient` | `spring-boot-starter-webclient-test` |

상태는 이렇게 정리된다. `[사실]`

- **RestClient** — Spring Framework 6.1에서 추가된 동기 HTTP 클라이언트. Framework 7.1.1 `RestTemplate` Javadoc은 "As of 6.1, `RestClient` offers a more modern API for synchronous HTTP access. For asynchronous and streaming scenarios, consider the reactive `WebClient`"라고 적는다.
- **RestTemplate** — Framework 7.1.1 Javadoc에 `@Deprecated(since="7.1", forRemoval=true)`가 붙어 있다. "as of 7.1, in favor of `RestClient`. For removal in 8.0." 즉 8.0에서 제거 예정이다.
- **WebClient** — 리액티브·비동기·스트리밍용. 이미 WebFlux/리액티브 스택이면 자연스러운 선택이지만, 명령형 서비스에서 단지 "비동기"를 원한다는 이유로 섞으면 디버깅 복잡성만 늘어난다.

"삼파전"은 레거시 코드베이스에서 실제로 벌어지는 일이다. 권장 방향은 신규 동기 코드는 `RestClient`, 리액티브 코드는 `WebClient`, `RestTemplate`은 `RestClient`로 이전하는 것이다. Boot 4.2 테스트 하네스에도 `RestTestClient`·`WebTestClient`가 각각 동기·리액티브 클라이언트용으로 자동 구성된다. `[실무 해설]`

### 6.3 Spring Boot 4와 Jackson 3 — "Boot 4가 Jackson 3를 줬다. 우리는 Jackson 2 매퍼가 있다"

[04:43] "Spring Boot 4가 Jackson 3를 줬다. 우리는 Jackson 2 매퍼가 있다. 나는 같은 문제를 가진 사람들 중 하나일 뿐이다. 우리 편이 되어라. 문제를 가진 사람이 더 많아지게." `[풍자/영상]`

Spring Boot 4.0 마이그레이션 가이드가 적는 변화는 이렇다. `[사실]`

- "Spring Boot now uses Jackson 3 as its preferred JSON library. Jackson 3 uses new group IDs and package names with `com.fasterxml.jackson` becoming `tools.jackson`." (예외: `jackson-annotations`는 기존 group ID·패키지 유지)
- "For libraries that require Jackson 2, dependency management for Jackson 2 remains and a Jackson 2 `ObjectMapper` can be used alongside Boot's auto-configuration for Jackson 3 if needed."
- `spring.jackson.use-jackson2-defaults=true`를 주면 자동 구성된 `JsonMapper`가 "Jackson 2 in Spring Boot 3.x"에 최대한 가까운 기본값을 쓴다.
- Jackson 2를 계속 쓰려면 deprecated `spring-boot-jackson2` 모듈이 유예 장치로 있다. 문서는 "deprecated form and will be removed in a future release"라고 명시한다.
- 자동 구성되는 JSON 매퍼는 이제 `JsonMapper`다. "To replace one of these auto-configured beans, defining an `ObjectMapper` bean is no longer sufficient. Define a `JsonMapper` or `XmlMapper` bean instead."
- 이름이 바뀐 클래스: `Jackson2ObjectMapperBuilderCustomizer` → `JsonMapperBuilderCustomizer`, `@JsonComponent` → `@JacksonComponent`, `@JsonMixin` → `@JacksonMixin`, 프로퍼티 `spring.jackson.read.*`·`write.*` → `spring.jackson.json.read.*`·`write.*`.
- Jackson 2 `JsonParser.Feature` 대응이 없는 `spring.jackson.parser.*` 프로퍼티는 `JsonMapperBuilderCustomizer`로 직접 설정한다.
- Boot 4는 클래스패스에 있는 Jackson 모듈을 자동 감지해 매퍼에 등록한다(끄려면 `spring.jackson.find-and-add-modules=false`).

Spring 블로그 "Introducing Jackson 3 support in Spring"(2025-10-07)은 "Jackson 2는 더 이상 기본이 아니다"라고 정리한다. `[사실]`

> The general principle is that, as of Spring Boot 4.0 and Spring Framework 7.0, the Spring portfolio is: Introducing Jackson 3 support / Deprecating the Jackson 2 support for eventual removal / Switching the default Jackson version (classpath detection, dependencies) to Jackson 3.

> Jackson 3 introduces a lot of changes and enhancements, but from a Spring perspective one of the most important ones to understand and embrace is the switch from a mutable `ObjectMapper` in Jackson 2 to an immutable `JsonMapper` in Jackson 3.

기본값도 바뀌었다. 같은 블로그는 테스트를 깨뜨리기 쉬운 변경으로 `MapperFeature.SORT_PROPERTIES_ALPHABETICALLY`가 `true`가 되고, `WRITE_DATES_AS_TIMESTAMPS`가 `false`가 되어 날짜가 ISO-8601 문자열로 직렬화된다는 점을 꼽는다. `[사실]`

영상의 "우리 같은 사람이 많아지게"라는 농담의 실체는 이렇다. Boot 4 문서는 Jackson 2 병행을 허용하지만, 애플리케이션 코드의 기본 방향은 `JsonMapper`·Jackson 3로 이전이다. 마이그레이션은 "Jackson 3로 전면 전환 → `use-jackson2-defaults`로 기본값만 맞춤 → 임시로 deprecated `spring-boot-jackson2` 사용" 순서로 권한다. `[실무 해설]`

---

## 7. ⑥ 복잡한 빈 로딩과 디버깅 — "그게 기능(feature)이다", "감사 서비스는 안 로드됐네"

### 7.1 영상이 비꼬는 것

- [03:52] "간단하다. 현재 소스, 어노테이션, 자동 설정, 의존성 버전, 프로파일, 외부 파일, 환경 설정, 누가 만들었는지, 어떤 포스트프로세서가 건드렸는지 알면 된다. 전부 다른 동작이다. **그게 기능이다.** 어떤 빈이 실제로 로딩되는지 아나? 알맞은 것들이 로딩된다." `[풍자/영상]`
- [04:07] "IntelliJ IDEA의 Spring Debugger가 보여 준다. 저건 뭐지? 우리 감사 서비스인데, 로드된 것 같지 않다. **그래서 감사 기록이 깔끔했구나!** 컨텍스트는 아직 시작 중이다. 12분이면 준비될 거다." `[풍자/영상]`

### 7.2 문서가 말하는 것 — 자동 설정과 조건 평가 리포트

Spring Boot "Auto-configuration" 문서는 이렇게 설명한다. `[사실]`

> Spring Boot auto-configuration attempts to automatically configure your Spring application based on the jar dependencies that you have added. … At any point, you can start to define your own configuration to replace specific parts of the auto-configuration. … If you need to find out what auto-configuration is currently being applied, and why, start your application with the `--debug` switch. Doing so enables debug logs for a selection of core loggers and logs a conditions report to the console.

빈이 실제로 왜 로드·미로드됐는지 확인하는 공식 수단은 여러 개다. `[사실]`

| 수단 | 무엇을 보여 주나 | 출처 |
| --- | --- | --- |
| `--debug` 실행 | 조건 평가 리포트(positive/negative matches)를 콘솔에 출력 | Spring Boot "Auto-configuration" |
| Actuator `/actuator/beans` | "Displays a complete list of all the Spring beans in your application." | Spring Boot Actuator "Endpoints" |
| Actuator `/actuator/conditions` | "Shows the conditions that were evaluated on configuration and auto-configuration classes and the reasons why they did or did not match." | 같은 문서 |
| Actuator `/actuator/configprops` | 모든 `@ConfigurationProperties` 목록(민감 정보는 정리됨) | 같은 문서 |
| JetBrains Spring Debugger | 디버그 중 Project 뷰에서 각 빈의 런타임 상태(로드=초록, 미로드=투명, mock=노랑), 빈의 `Injected into`·`Depends on`, 실행 중 유효 프로퍼티 값 | JetBrains IDEA 문서 |

Spring 문서는 "외부 설정은 `application.properties`·YAML, 프로파일별 파일, 환경 변수, 명령줄 인자 등 여러 소스의 우선순위로 결정된다"고 적는다. 영상의 "현재 소스, 프로파일, 외부 파일, 환경 설정, 누가 만들었는지, 어떤 포스트프로세서가 건드렸는지"는 이 구조를 나열한 것이다. `BeanPostProcessor`는 컨테이너가 빈 인스턴스를 만들고 의존성을 주입한 뒤 초기화 콜백 전후에 콜백을 받고, `BeanFactoryPostProcessor`는 빈 정의(blueprint)를 바꾼다. `[사실]`

### 7.3 "감사 서비스가 안 로드됐네. 그래서 감사 기록이 깔끔했구나"

이 개그는 실제 사고 시나리오와 정확히 같다. `@Component`가 스캔 범위 밖에 있거나, `@Profile("prod")`가 붙었는데 프로파일 이름이 다르거나, `@ConditionalOnProperty`의 값이 빠졌거나, `@ConditionalOnBean`이 다른 빈이 없어서 백 오프하면, 감사 서비스는 오류 없이 조용히 빠진다. 애플리케이션은 정상 기동하고, 감사 기록은 비어 있으므로 "깔끔"하다. `[실무 해설]`

대응은 간단하다. `[실무 해설]`

- **필수 빈을 시작 시 검증한다.** `ApplicationRunner`/`CommandLineRunner`나 `SmartInitializingSingleton`에서 감사 서비스·보안 필터 체인·주요 리포지토리가 `ApplicationContext`에 있는지 확인하고 없으면 기동을 실패시킨다.
- **보안·감사 관련 조건부 빈은 테스트로 고정한다.** `@SpringBootTest`에서 감사 빈과 `SecurityFilterChain`을 주입해 확인하고, `@WebMvcTest`에서는 인증·권한 규칙에 대한 테스트를 둔다.
- **조건이 의도와 다른지 `--debug`·`/actuator/conditions`로 본다.** `conditions` 엔드포인트는 조건이 맞지 않은 이유까지 보여 준다.
- **감사 이벤트가 필요하면 Actuator `auditevents` 엔드포인트는 `AuditEventRepository` 빈을 요구한다는 점도 기억한다.** 감사 서비스가 빠지면 이 엔드포인트도 함께 비거나 사라진다.

### 7.4 JetBrains Spring Debugger — 영상의 스폰서 도구

JetBrains IDEA 문서 "Spring debugger"는 이 기능이 **Spring Debugger 플러그인**에 의존한다고 적고, "The Spring Debugger plugin is not available in IntelliJ IDEA without the Ultimate subscription"이라고 명시한다. `[사실]` 기능은 이렇다.

- 프로젝트 뷰에서 빈 상태 표시: 초록=로드, 투명=미로드, 노랑=mock.
- 편집기에서 로드된 빈의 런타임 정보(`Injected into`, `Depends on`)를 보여 주고, 주입된 빈이 어느 구현인지·스코프·컨텍스트·프로파일을 인레이 힌트로 표시.
- `.properties`·YAML의 프로퍼티가 런타임에 다른 값으로 덮어쓰이면 실제 값을 인레이 힌트로 표시하고, 재정의한 코드로 이동.
- 디버거 식 평가기에서 로드된 아무 빈의 메서드를 호출하거나 프로퍼티 값을 평가.
- Spring Beans Dependencies 다이어그램, 활성 DB 커넥션·트랜잭션 상태, JPA 엔티티 상태, Spring Security 엔드포인트 보안 힌트.

영상은 이 플러그인의 스폰서를 받아 후반부에 자연스럽게 소개하고, 곧바로 "감사 서비스가 안 로드됐네"라는 개그로 마무리한다. 실제 디버깅에서 미로드 빈을 눈으로 보는 것이 얼마나 중요한지 보여 주는 장면이다. `[사실]`

---

## 8. 그 밖의 한 줄 개그 — 자막에서 건진 나머지

사용자가 전달한 요약에 타임스탬프가 없는 대사도 영상 자막에서 확인했다. `[풍자/영상]`

| 영상 대사(요지) | 실무에서의 실체 |
| --- | --- |
| "Native image는 환상적이다. 7만 시간 빌드 후 70ms 만에 시작한다." | GraalVM 네이티브 이미지는 기동이 빠르지만 빌드 시간·메모리·리플렉션 설정 비용이 있다. Boot 4.2는 GraalVM 25 이상 요구. `[사실]`/`[실무 해설]` |
| "Quarkus가 더 빠르게 시작한다고? 우리 애플리케이션은 어차피 대부분의 시간을 DB를 기다리며 보낸다." | 기동 시간만 최적화해도 DB 대기·쿼리 병목은 그대로다. 가상 스레드 절(5.4)과 같은 교훈. `[실무 해설]` |
| "SOAP 엔드포인트에는 어떻게 연결하나?" | 레거시 SOAP는 여전히 존재한다. Boot 4에도 웹서비스 서버·클라이언트 테스트 슬라이스가 있다. `[사실]` |
| "Lombok? 쓴다. Hibernate가 ID를 할당하면 Lombok이 hashCode를 바꾼다. 이렇게 협업한다. 느슨한 결합." | Hibernate 7.4 가이드 §3.4.7: 생성 ID 기반 `equals`/`hashCode`는 ID가 커밋 시점에 할당되면 `Set`에 넣은 뒤 해시가 바뀌어 `contains`가 실패한다. JPA 엔티티에 `@Data`를 붙이는 전형적 함정. `[사실]` |
| "내부 스타터를 읽어라. 방금 배운 걸 대부분 덮어쓴다. `NoSuchMethodError`." | 사내 플랫폼 스타터가 Boot 자동 설정을 덮어쓰면 학습한 기본값과 실제 동작이 달라진다. 의존성 수렴·버전 정렬이 필요. `[실무 해설]` |
| "가끔 Boot BOM을 덮어써서 팀에게 경각심을 준다." | BOM이 맞춰 주는 버전 정렬을 깨는 행동. `[실무 해설]` |
| "운영에서 어떤 프로파일이 돌고 있나? 그건 좀 사적인 질문이다." | 프로파일은 실행 환경의 일부다. `--debug`·Actuator 또는 시작 로그로 확인 가능해야 한다. `[실무 해설]` |
| "나는 개인주의자다. 유럽 모든 은행과 같은 스타터 팩을 쓴다." | 표준화된 스타터 선택 자체는 나쁘지 않지만, "같이 쓴다"는 이유만으로 의존성을 고르면 안 된다. `[실무 해설]` |
| "요청이 성공한 건 내 메서드가 뭔가를 반환했기 때문이다. 실패한 HTTP 응답은 다른 부서 얘기다." | 조직 경계 풍자. `[풍자/영상]` |
| "컨텍스트가 아직 시작 중이다. 12분이면 준비될 거다." | 기동 시간이 길면 테스트·배포·오토스케일링이 같이 느려진다. 슬라이스 테스트와 측정이 답. `[실무 해설]` |

---

## 9. 전날 글과의 연결 — 걷어내기와 남아 있기, 같은 질문의 양면

2026-12-19에 발행한 「MSA에서 Kotlin Spring 의존성 걷어내기」(`/2026/12/19/msa-removing-kotlin-spring-dependencies/`)는 트랜잭션·MDC·DI·설정·JSON 다섯 영역에서 "Spring을 걷어내면 무엇을 내 몫으로 가져오는가"를 정리하고, 마지막 판정에서 이렇게 적었다. **"걷어내면 해결"이 아니라 "문제의 소유자가 바뀐다."** `[실무 해설]`

이 영상은 그 반대편이다. 스프링 부트에 남아 있으면서 **기본값(EAGER, `ddl-auto`, 싱글톤 스코프, 커넥션 풀 10)을 모르고** 자동 설정과 프록시를 블랙박스로 두면, 전날 글이 걷어내려 했던 복잡성이 그대로 남는다. 두 글을 합치면 결론은 하나다. 프레임워크를 걷어내든 남기든, **프레임워크가 무엇을 자동으로 해 주는지, 어디서 멈추는지 아는 것**이 먼저다. 걷어낸 팀은 그 책임을 자기 코드로 가져오고, 남은 팀은 문서와 기본값을 확인해 프레임워크가 맡은 책임을 제대로 써야 한다. `[실무 해설]`

---

## 10. 판정 표 — 풍자 하나하나를 문서로 대조하면

| # | 영상의 풍자 | 문서·1차 자료로 대조한 현실 | 판정 |
| --- | --- | --- | --- |
| ① | 통합 테스트는 애플리케이션 전체가 떠야 한다 / 문자열 포매터 테스트에 전체 컨텍스트 | `@SpringBootTest`는 전체 컨텍스트. 문서는 `@WebMvcTest`·`@DataJpaTest` 슬라이스를 제공하고 "한 테스트에 여러 슬라이스"는 미지원. 순수 단위 테스트는 스프링 없이 가능 | 과장된 풍자, 방향은 반대 `[사실]`/`[실무 해설]` |
| ② | 전부 EAGER, 기본 설정 유지, Raw SQL 금지, N+1 무시 | `@ManyToOne`·`@OneToOne` 기본 EAGER, 컬렉션 기본 LAZY. Hibernate 가이드: "EAGER 페칭은 거의 항상 나쁜 선택", N+1 경고. Raw SQL 금지는 스프링 규칙이 아님 | 안티패턴을 정확히 짚음 `[사실]` |
| ② | 중요한 쿼리는 네이티브 PostgreSQL, 운영 스키마는 Hibernate update | Hibernate 가이드: `update`는 "프로덕션 환경에 적합하지 않다". Flyway/Liquibase + `validate`/`none` 권장 | 안티패턴 `[사실]` |
| ③ | 생성자 27개 = SRP 클린 코드 | 생성자 주입은 문서 권장이나 27개 인자는 SRP 위반 신호. 프레임워크는 인자 수를 제한하지 않음 | 풍자 `[실무 해설]` |
| ③ | 영업시간을 BigDecimal로 | `BigDecimal`은 임의 정밀도 10진수(금액·정밀 계산용). 영업시간은 `LocalTime`·`DayOfWeek`·`ZoneId`의 영역 | 타입 선택 풍자 `[사실]`/`[실무 해설]` |
| ③ | 서비스가 아니라 프록시와 대화 | Spring AOP 프록시(JDK 동적 프록시·CGLIB). self-invocation·`final` 함정 문서화. 프록시는 특권이 아니라 횡단 관심사 메커니즘 | 풍자, 실제 함정 있음 `[사실]` |
| ③ | 싱글톤 빈이 현재 고객 저장 | Spring 문서: "stateful 빈은 prototype, stateless 빈은 singleton". 싱글톤은 기본 스코프 — 경쟁 조건·개인정보 유출 | 농담이 아니라 사고 `[사실]`/`[실무 해설]` |
| ④ | Spring Security 필터 18개를 두 달 만에, "스프링에 물어봐라" | `FilterChainProxy` → `SecurityFilterChain`, `FilterOrderRegistration`이 순서 관리. 문서 단순 설정 로그 15개. DEBUG 로그·Spring Debugger로 확인 가능 | 과장 + 학습 필요성 풍자 `[사실]` |
| ④ | Maven 의존성 트리 8,000줄 | BOM·스타터 모듈화는 있지만 전이 의존성은 존재. `dependency:tree`·`analyze`·Enforcer로 관리 가능 | 측정 가능한 비판 `[실무 해설]` |
| ④ | 4.6GB, JVM이 최적화 | JVM은 힙·스레드가 잡은 메모리를 줄이지 않음. 측정·한도 설정·CDS/AOT/네이티브 이미지 검토 | 풍자 `[실무 해설]` |
| ④ | 가상 스레드가 1만 요청을 10커넥션에 더 효율적으로 대기 | `spring.threads.virtual.enabled=true`로 가상 스레드 사용. HikariCP `maximumPoolSize` 기본 10, 커넥션 없으면 `connectionTimeout`까지 블록. 가상 스레드는 기다림을 가볍게 할 뿐 처리량 상한은 그대로. JDK 24 JEP 491로 synchronized pinning 사실상 해소 | 정확한 농담 `[사실]` |
| ⑤ | javax→jakarta 5분 vs 의존성 48개월 | Boot 3.0(2022-11-24)이 Jakarta EE 10·`jakarta.*` 전환. 실제 병목은 전이 의존성 | 풍자 `[사실]` |
| ⑤ | Boot 4 Jackson 3 vs Jackson 2 매퍼 | Boot 4.0이 Jackson 3(`tools.jackson`, 불변 `JsonMapper`) 기본. Jackson 2 병행·`use-jackson2-defaults`·deprecated `spring-boot-jackson2` 유예 | 사실 + 마이그레이션 부담 `[사실]` |
| ⑤ | RestTemplate·RestClient·WebClient | Boot 4에서 `starter-restclient`(RestClient·RestTemplate)·`starter-webclient`(WebClient) 분리. RestTemplate은 7.1에서 `forRemoval=true`, 8.0 제거 예정 | 사실 `[사실]` |
| ⑥ | 빈 로딩이 너무 복잡, "그게 기능" | `--debug` 조건 평가 리포트, Actuator `beans`·`conditions`·`configprops`, Spring Debugger로 확인 가능 | 복잡성은 사실, 확인 수단도 있음 `[사실]` |
| ⑥ | 감사 서비스 미로드 → "감사 기록이 깔끔" | 조건부 빈 백 오프 시 오류 없이 빠짐. 시작 시 필수 빈 검증 테스트 필요. Spring Debugger가 미로드 빈 표시(Ultimate 구독) | 실제 사고 시나리오 `[실무 해설]` |

---

## 11. 실무 체크리스트 — 이 영상을 "남의 일"로 넘기지 않으려면

1. **테스트 피라미드:** 순수 함수는 스프링 없이, 컨트롤러는 `@WebMvcTest`, JPA는 `@DataJpaTest`, 전체 흐름만 `@SpringBootTest`. Boot 4에서는 각 슬라이스 테스트 모듈을 의존성에 추가한다. `[사실]`/`[실무 해설]`
2. **연관관계 기본값 확인:** `@ManyToOne`·`@OneToOne`에 `fetch = FetchType.LAZY`를 명시하고, 필요한 곳만 `JOIN FETCH`·`@EntityGraph`·DTO 프로젝션. `[사실]`
3. **스키마 변경은 마이그레이션 도구로:** `spring.jpa.hibernate.ddl-auto=validate`(또는 `none`) + Flyway/Liquibase. `update`는 로컬·테스트 외에는 쓰지 않는다. `[사실]`
4. **싱글톤 빈은 상태 없게:** 요청 데이터는 파라미터로, 요청 범위 상태는 `@RequestScope` 등으로. 필드에 "현재 사용자"를 두지 않는다. `[사실]`
5. **가상 스레드는 풀·쿼리·트랜잭션과 함께:** `spring.threads.virtual.enabled=true`를 켰다면 HikariCP `maximumPoolSize`와 DB가 감당할 동시 작업 수를 함께 본다. 커넥션을 잡은 채 외부 I/O를 하지 않는다. `[실무 해설]`
6. **마이그레이션은 문서 순서대로:** Boot 3 전환은 `javax`→`jakarta` 전이 의존성 제거가 본체. Boot 4는 `JsonMapper`/Jackson 3 전환을 먼저 시도하고, 필요하면 `spring.jackson.use-jackson2-defaults`·deprecated `spring-boot-jackson2`는 임시로만. HTTP 클라이언트는 신규 `RestClient`, 리액티브 `WebClient`, `RestTemplate`은 `RestClient`로 이전. `[사실]`
7. **필수 빈 검증:** 보안·감사 같은 컴플라이언스 빈은 시작 시 존재를 확인하고, 없으면 기동 실패. `--debug`·`/actuator/conditions`·Spring Debugger로 미로드 이유를 본다. `[실무 해설]`

---

## 근거의 한계

- **영상을 직접 시청한 것은 아니다.** YouTube가 제공한 영문 자막과 2026-12-20 21:56 KST에 사용자가 전달한 요약을 대조했다. 타임스탬프는 자막에 없어서 사용자 요약 표기를 그대로 썼고, 영상 자체의 장면·자막 타이밍까지 프레임 단위로 확인하지는 않았다. 영문 대사는 자막 표기(오탈자 포함)를 그대로 옮겼다.
- **영상 길이 표기는 YouTube 페이지의 5:57을 따랐다.** 사용자 전달 요약은 5분 58초로 적혀 있었으나, YouTube·검색 결과 표기는 5분 57초다.
- **조회수·구독자 수는 2026-12-20 검색 스니펫 기준이다.** 변한다.
- **필자는 이 글의 코드를 빌드·실행해 보지 않았다.** 작업 환경에 JDK·빌드 도구가 없었고, 운영 부하 테스트·프로파일링·메모리 측정을 하지 않았다. 모든 코드는 문서의 예제·규칙을 옮긴 개념 예시다. "8,000줄 의존성 트리", "4.6GB", "18개 필터를 두 달", "48개월", "7만 시간 빌드"는 영상 속 대사이지 측정값이 아니다. `[미확인]`
- **버전 기준선은 2026-12-20 22:00 KST다.** Boot 4.2.1(BOM 관리: Framework 7.1.1·Hibernate 7.4.18.Final·Jackson 3.1.9·HikariCP 7.1.0), Hibernate ORM 7.4 User Guide, Jakarta Persistence 3.2, Java SE 25, HikariCP README. 이후 릴리스에서 바뀔 수 있다.
- **Hibernate 7.4 User Guide·Jakarta Persistence 3.2 스펙은 HTML 통합본에서 해당 절을 텍스트로 추출해 확인했다.** 절 번호(§3.4.7, §5, §31.1, §31.6.1)는 통합본의 목차를 따랐다.
- **Spring Security 필터 수(15개)는 문서의 DEBUG 로그 예제 기준이다.** 의존성·설정에 따라 달라지므로 "기본 필터가 정확히 15개"라는 주장이 아니다.

---

## References

**영상·채널·스폰서 도구**

- Kai Lentit, "Interview with a Spring Boot Architect in 2026.", YouTube, 2026-12-11(UTC) 공개, 5:57 — <https://www.youtube.com/watch?v=QSPJ8wAypDo>
- Kai Lentit YouTube 채널 (@programmersarealsohuman5909) — <https://www.youtube.com/channel/UCi8C7TNs2ohrc6hnRQ5Sn2w>
- 영상 설명의 캐릭터 페이지 — <https://www.realsta.cc/spring_boot_architect>
- JetBrains Marketplace, Spring Debugger (plugin 25302) — <https://plugins.jetbrains.com/plugin/25302-spring-debugger>
- JetBrains IDEA Documentation, "Spring debugger" (빈 로드/미로드 표시, 런타임 정보, 프로퍼티 평가, Ultimate 구독 필요) — <https://www.jetbrains.com/help/idea/spring-debugger.html>
- JetBrains Blog, "Demystifying Spring Boot With Spring Debugger" (2025-06-25) — <https://blog.jetbrains.com/idea/2025/06/demystifying-spring-boot-with-spring-debugger/>
- JetBrains IDEA Spring page (Spring Beans Dependencies 다이어그램) — <https://www.jetbrains.com/idea/spring/>

**Spring Boot 4.2 레퍼런스·가이드·릴리스**

- Testing Spring Boot Applications (테스트 슬라이스, `@WebMvcTest`, `@DataJpaTest`, `spring-boot-webmvc-test`·`spring-boot-data-jpa-test` 모듈) — <https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html>
- Database Initialization (`ddl-auto` 기본값, Flyway·Liquibase) — <https://docs.spring.io/spring-boot/how-to/data-initialization.html>
- JSON (Jackson 3 기본, `JsonMapper`, Jackson 2 deprecation) — <https://docs.spring.io/spring-boot/reference/features/json.html>
- Task Execution and Scheduling (`spring.threads.virtual.enabled`, `SimpleAsyncTaskExecutor`) — <https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html>
- Auto-configuration (`--debug` 조건 평가 리포트) — <https://docs.spring.io/spring-boot/reference/using/auto-configuration.html>
- Actuator Endpoints (`beans`, `conditions`, `configprops`, `auditevents`) — <https://docs.spring.io/spring-boot/reference/actuator/endpoints.html>
- System Requirements (Java 17~27, GraalVM 25+, Tomcat 11.0.x) — <https://docs.spring.io/spring-boot/system-requirements.html>
- Externalized Configuration — <https://docs.spring.io/spring-boot/reference/features/external-config.html>
- Spring Boot 4.0 Migration Guide (스타터 표, Jackson 3, `use-jackson2-defaults`, `spring-boot-jackson2`) — <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide>
- Spring Boot 3.0 Migration Guide (Jakarta EE 10, `javax`→`jakarta`, Java 17) — <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide>
- Spring Boot v4.2.1 (2026-12-18) — <https://github.com/spring-projects/spring-boot/releases/tag/v4.2.1> · v4.0.0 (2025-11-20) — <https://github.com/spring-projects/spring-boot/releases/tag/v4.0.0> · v3.0.0 (2022-11-24) — <https://github.com/spring-projects/spring-boot/releases/tag/v3.0.0>
- Maven Central BOM POM: `spring-boot-dependencies` 4.2.1 (Hibernate 7.4.18.Final, Jackson 3.1.9, HikariCP 7.1.0, Jakarta Persistence 3.2.0, Tomcat 11.0.30) — <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.1/spring-boot-dependencies-4.2.1.pom> · 4.0.0 (Hibernate 7.1.8.Final, Jackson 3.0.2) — <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/4.0.0/spring-boot-dependencies-4.0.0.pom>
- Spring Blog, "Modularizing Spring Boot" (2025-10-28) — <https://spring.io/blog/2025/10/28/modularizing-spring-boot/>
- Spring Blog, "Introducing Jackson 3 support in Spring" (2025-10-07, 불변 `JsonMapper`, 기본값 변경, 권장 마이그레이션 순서) — <https://spring.io/blog/2025/10/07/introducing-jackson-3-support-in-spring/>

**Spring Framework 7.1 레퍼런스·Javadoc·릴리스**

- Using `@Transactional` (프록시 모드 self-invocation, 외부 호출만 가로챔) — <https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html>
- Proxying Mechanisms (JDK 동적 프록시·CGLIB, `final` 제약) — <https://docs.spring.io/spring-framework/reference/core/aop/proxying.html>
- Bean Scopes ("stateful 빈은 prototype, stateless 빈은 singleton", 싱글톤 기본 스코프) — <https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html>
- Dependency Injection (생성자 주입 권장, 불변 객체) — <https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html>
- Container Extension Points (`BeanPostProcessor`, `BeanFactoryPostProcessor`) — <https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html>
- `RestTemplate` Javadoc, Spring Framework 7.1.1 (`@Deprecated(since="7.1", forRemoval=true)`, "for removal in 8.0") — <https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/web/client/RestTemplate.html>
- Spring Framework v7.1.1 (2026-12-17) — <https://github.com/spring-projects/spring-framework/releases/tag/v7.1.1>

**Hibernate 7.4 · Jakarta Persistence 3.2 · JDK · HikariCP**

- Hibernate ORM 7.4 User Guide (HTML single) — <https://docs.jboss.org/hibernate/orm/7.4/userguide/html_single/Hibernate_User_Guide.html>
  - §5 Schema Generation ("in a production environment, it's much more flexible to manage the schema using incremental migration scripts")
  - §31.1 Schema management ("`update` … not suitable for a production environment", Flyway·Liquibase)
  - §31.6.1 Fetching associations ("EAGER fetching is almost always a bad choice", `@ManyToOne`·`@OneToOne` EAGER 기본, N+1)
  - §3.4.7 Implementing `equals()` and `hashCode()` (생성 ID와 `Set` 계약 충돌)
- Jakarta Persistence 3.2 Specification (`@ManyToOne` EAGER, `@OneToOne` EAGER, `@OneToMany` LAZY, `@ManyToMany` LAZY, `@ElementCollection` LAZY, `@Basic` EAGER 기본값) — <https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html>
- HikariCP README (`maximumPoolSize` 기본값 10, `connectionTimeout`) — <https://github.com/brettwooldridge/HikariCP>
- HikariCP Wiki, "About Pool Sizing" — <https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing>
- Spring Blog, Mark Paluch, "Embracing Virtual Threads" (2022-10-11, 동시성 향상의 전제 조건) — <https://spring.io/blog/2022/10/11/embracing-virtual-threads/>
- JEP 491: Synchronize Virtual Threads without Pinning (JDK 24, Closed/Delivered) — <https://openjdk.org/jeps/491>
- JEP 444: Virtual Threads (JDK 21) — <https://openjdk.org/jeps/444>
- Java SE 25 Javadoc, `java.math.BigDecimal` ("Immutable, arbitrary-precision signed decimal numbers") — <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html>

**참고 (전날 글)**

- 「MSA에서 Kotlin Spring 의존성 걷어내기」, 2026-12-19 — <https://myoungsoo7.github.io/2026/12/19/msa-removing-kotlin-spring-dependencies/>

**사용자가 전달한 요약**

- 2026-12-20 21:56 KST 대화 메시지의 영상 요약(6개 축, 타임스탬프 표기). 영문 대사는 YouTube 자막과 대조하고, 타임스탬프는 이 요약 표기를 따랐다.
