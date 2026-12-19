---
layout: post
title: "MSA에서 Kotlin Spring 의존성 걷어내기 — 트랜잭션·MDC·DI·설정·JSON 지적 5개를 공식 문서로 대조하고, 걷어낸 뒤 남는 책임까지"
date: 2026-12-19 19:15:00 +0900
categories: [backend, kotlin]
tags: [kotlin, spring, msa, kotlinx-serialization, hoplite, koin, composition-root, transactional, mdc, coroutine, reactor, jackson, 의존성제거, 팩트체크]
---

> **요약.** 2026-12-19 19:15 KST, 한 편의 글이 본문만 전달됐다(제목·링크·작성자 표기 없음). 요지는 이렇다. "전사적으로 Kotlin Spring 제거를 마치고 배포를 기다린다. Spring은 편의성 툴링이고, 리플렉션·런타임 프록시·거대한 스타터의 전이 의존성이 부담이라 걷어냈다. 트랜잭션·MDC·DI·설정·JSON 다섯 영역을 Kotlin 고차 함수, HTTP Client·실행 컨텍스트 직접 제어, Composition Root(또는 Koin), Hoplite, kotlinx.serialization으로 바꿨다." 그 다섯 지적을 2026-12-19 기준 최신 문서(Spring Framework 7.1.1, Spring Boot 4.2.1, Kotlin 2.5.0)와 1차 저장소로 하나씩 대조한 결과다.
>
> 1. **`@Transactional`의 Self-invocation 문제는 공식 문서에 그대로 있다.** Spring은 프록시 모드(기본값)에서 "프록시를 통해 들어오는 외부 호출만 가로챈다"고 명시한다. 같은 클래스 안에서 `this`로 부르면 `@Transactional`이 붙어 있어도 실제 트랜잭션이 열리지 않는다. 게다가 Kotlin 클래스는 기본이 `final`이라 `kotlin-spring` 플러그인으로 `@Transactional` 클래스를 `open`하지 않으면 CGLIB 프록시 자체가 만들어지지 않는다. `[사실]`
> 2. **전파 레벨이 예측하기 어렵다는 말도 근거가 있다.** `REQUIRED`는 바깥 트랜잭션에 참여하고, 안쪽에서 rollback-only가 찍히면 바깥 호출자는 `UnexpectedRollbackException`을 받는다. `REQUIRES_NEW`는 커넥션을 하나 더 잡고, `NESTED`는 JDBC 세이브포인트에서만 동작한다. 그리고 suspend 함수를 위한 선언적 트랜잭션은 없다. Spring 문서는 코루틴 트랜잭션을 프로그래밍 방식인 `TransactionalOperator.executeAndAwait`로 안내한다. `[사실]`
> 3. **MDC 유실은 Reactor·코루틴 공통의 문제다.** Reactor 문서는 `ThreadLocal` 값이 반응형 연산자에서 자동으로 복원되지 않는다고 적고, 자동 전파 모드는 성능·정리 비용이 든다고 명시한다. `MDCContext` 문서는 코루틴 안에서 `MDC.put`해도 다음 중단(suspension)에서 사라진다고 못 박는다. 다만 이 문제는 Spring을 걷어내도 사라지지 않는다. 그 도구가 `kotlinx-coroutines-slf4j`와 Micrometer Context Propagation으로 바뀔 뿐이다. `[사실]`/`[추론]`
> 4. **"거대한 스타터" 진단은 Spring Boot 4에서 절반만 맞다.** Boot 4는 자동 구성을 작은 모듈로 쪼개는 modularization을 했고, `spring-boot-starter-web`은 `spring-boot-starter-webmvc`로 대체됐다(deprecated 표시). 4.2.1 POM을 열어 보면 starter-webmvc는 jackson·tomcat·http-converter·webmvc 모듈로 쪼개져 있다. 그래도 전이 의존성이 사라지는 건 아니다. `[사실]`
> 5. **Composition Root 직접 조립은 실재하는 패턴이고 컴파일러가 배선 오류를 잡아 준다.** 다만 컴파일 타임 검증은 조립 코드에 한정된다. 컨테이너가 필요하면 Koin이 선택지인데, Koin은 "리플렉션으로 객체를 만들지 않는다"고 밝히는 대신 조회는 런타임이고, 컴파일 타임 그래프 검증은 별도 Koin Compiler Plugin을 켜야 한다. `[사실]`
> 6. **Hoplite는 설정을 data class로 디코딩하지만 "리플렉션 제로"는 아니다.** `hoplite-core` 빌드 파일은 `kotlin-reflect`에 의존한다. 차이는 리플렉션을 쓰느냐가 아니라, 기동 시 1회 불변 data class로 굳히느냐(설정은 끝) 대 요청 경로에서 프록시·컨텍스트를 거치느냐다. 최신 3.0.11(2026-12-14)은 리플렉션 메타데이터 로딩을 줄이는 변경을 포함한다. `[사실]`
> 7. **Jackson의 non-null·기본값 문제는 설정 몇 개에 따라 갈린다.** non-null 원시 타입에 `null`이 오면 Jackson이 0·false로 삼킨다(README Caveats). non-null 참조 타입에 기본값이 있고 `null`이 오면 `NullIsSameAsDefault`를 켜지 않는 한 `MissingKotlinParameterException`이 난다. `List<String>` 원소로 null이 들어오는 건 `StrictNullChecks`를 켜지 않으면 통과한다. "예외 상황이 종종 발생한다"는 지적은 맞지만 기본값은 "조용히 주입"이 아니라 "어떤 경로는 예외, 어떤 경로는 조용히 기본값"이다. `[사실]`
> 8. **kotlinx.serialization은 문서상 컴파일러 플러그인 기반 무리플렉션이다.** non-nullable 프로퍼티에 `null`이 오면 기본값이 있어도 예외를 던진다고 문서에 명시한다. `sealed` 닫힌 다형성과 `value class` 언박싱을 그대로 다룬다. 대신 `@Serializable`이 없는 클래스, 인터페이스 기반 다형성, Java·서드파티 타입은 커스텀·문맥 serializer나 등록이 필요하다. `[사실]`
>
> **판정: 다섯 영역의 문제 진단은 1차 문서로 확인된다. 그러나 "걷어내면 해결"이 아니라 "문제의 소유자가 바뀐다"가 맞다.** 원문이 말한 전사 배포 실적과 구동 속도 개선은 공개 출처가 없어 `[원문 사례]`/`[미확인]`으로 남긴다.

표기 규칙: **[사실]** = 공식 문서·1차 저장소에서 확인한 내용 · **[원문 사례]** = 전달받은 원문 글의 경험·주장(외부 검증 불가) · **[추론]** = 이 글의 해석·판단 · **[미확인]** = 확인하지 못한 것.

⚠️ 이 글은 2026-12-19 19:15 KST 기준이다. 기준선은 Spring Framework 7.1.1(2026-12-17), Spring Boot 4.2.1(2026-12-18), Kotlin 2.5.0(2026-12-02), kotlinx.serialization 1.13.0(2026-11-11), Hoplite 3.0.11(2026-12-14), Koin 안정 4.2.2(2026-06-15), kotlinx.coroutines 1.11.0(2026-05-08), jackson-module-kotlin 3.3.1(2026-12-14)이다. **필자는 이 코드를 빌드·실행해 보지 않았다**(작업 환경에 JDK·Kotlin 컴파일러가 없었다). 아래 코드는 문서의 API 서명과 예제를 옮긴 개념 예시이고, 실측 수치는 하나도 싣지 않았다.

---

## 1. 원문이 말한 것 — 주장 10개

원문은 2026-12-19 19:15 KST에 본문만 전달됐다. 제목·링크·작성자·소속·작성 시점이 없어, "전사적으로 마쳤다"는 실적도 "구동 속도가 눈에 띄게 개선됐다"는 수치도 외부에서 확인할 방법이 없다. `[미확인]`

| # | 원문의 주장 | 이 글의 분류 |
| --- | --- | --- |
| 1 | 최근 전사적으로 Kotlin Spring 제거를 마치고 배포 대기 중 | `[원문 사례]` (검증 불가) |
| 2 | 레거시 A에서 B로 전환할 때 A의 내부 동작·의존 관계를 완전히 파악하는 과정이 필수 | `[추론]` (일반 명제로는 동의) |
| 3 | Spring은 "편의성 툴링". 리플렉션·런타임 프록시로 암묵적으로 동작해 통제 어려움 | `[사실]` 근거 있음 |
| 4 | 거대한 Starter 구조의 전이 의존성 CVE·숨은 버그 추적·관리 부담 | `[사실]`/`[원문 사례]` |
| 5 | `@Transactional` AOP 프록시: Self-invocation 시 무시, 중첩 전파 레벨 예측 어려움 | `[사실]` |
| 6 | Kotlin 고차 함수 기반 "Atomic 확장 함수"로 명시적 트랜잭션 경계 제어 | `[원문 사례]` (설계는 `[추론]`) |
| 7 | Servlet·WebFlux·Reactor Context·Coroutine 혼재 시 ThreadLocal MDC 유실, 훅·데코레이터 남발 | `[사실]` 현상 |
| 8 | DI: 런타임 클래스패스 스캔·리플렉션 비용 → boot 모듈 Composition Root 직접 조립, 구동 속도 개선, 대안 Koin | 컴파일 검증 `[사실]` · 속도 `[미확인]` |
| 9 | 설정: `@ConfigurationProperties`·프로파일·SpEL 복잡성 → Hoplite로 불변 data class 직접 디코딩 | `[사실]` |
| 10 | JSON: Jackson(`jackson-module-kotlin`)의 non-null에 null 주입·기본값 어긋남 → kotlinx.serialization | `[사실]` (경로별로 갈림) |

2번은 반박할 대상이 아니다. 다른 프레임워크의 추상화 뒤에 무엇이 있는지 알아야 교체도 가능하다는 말에는 동의한다. 다만 그 이해는 **A를 걷어내기로 결정한 뒤에만 생기는 것이 아니다.** 이 글은 그 명제를 전제로, 3~10번을 문서와 대조한다. `[추론]`

---

## 2. "Spring은 편의성 툴링" — 문서가 인정하는 부분과 Boot 4에서 달라진 부분

### 2.1 리플렉션·런타임 프록시 — 맞다

Spring 문서는 숨기지 않는다. AOP 프록시 문서는 이렇게 시작한다. `[사실]`

> Spring AOP uses either JDK dynamic proxies or CGLIB to create the proxy for a given target object. JDK dynamic proxies are built into the JDK, whereas CGLIB is a common open-source class definition library (repackaged into `spring-core`).

같은 문서는 CGLIB 프록시가 "런타임에 생성되는 대상 타입의 서브클래스"이고, `final` 클래스는 프록시할 수 없고 `final`·`private` 메서드는 어드바이스할 수 없다고 적는다. 컴포넌트 스캔 문서는 `@ComponentScan`이 클래스패스에서 후보 컴포넌트를 찾아 `BeanDefinition`으로 등록한다고 설명한다. `@Configuration` 클래스도 기본(`proxyBeanMethods = true`)에서는 CGLIB으로 확장된다. Kotlin 쪽 함정도 문서에 있다. `[사실]`

> While Kotlin's JVM-friendly design is generally frictionless with Spring, this specific Kotlin feature can prevent the application from starting... Spring beans (such as `@Configuration` annotated classes which by default need to be extended at runtime for technical reasons) are normally proxied by CGLIB.

그래서 start.spring.io가 기본으로 켜 주는 `kotlin-spring` 플러그인이 `@Component`·`@Async`·`@Transactional`·`@Cacheable`(메타 애노테이션 포함) 클래스를 컴파일 타임에 `open`으로 바꾼다. 같은 문서에는 "기본값을 가진 생성자 파라미터는 CGLIB 프록시로 확장된 `@Configuration` 클래스에서 지원되지 않아 기동 시 거부된다"는 제약도 있다. `[사실]`

"암묵적으로 동작하는 영역이 적지 않다"는 진단은 문서로 확인된다. 다만 그 암묵적 동작은 공짜가 아니라서 문서화되어 있고, 대부분의 함정은 문서에 적힌 규칙으로 피할 수 있다 — 그리고 걷어낸 뒤에는 같은 규칙을 직접 만들게 된다(5~7장).

### 2.2 스타터 — Spring Boot 4에서는 "거대한 단일 스타터"가 아니다

Spring Boot 문서는 스타터를 이렇게 소개한다. `[사실]`

> The starters contain a lot of the dependencies that you need to get a project up and running quickly and with a consistent, supported set of managed transitive dependencies.

여기까지는 원문의 비판과 같은 방향이다. 그런데 Spring Boot 4는 구조를 바꿨다. 2025-10-28 Spring 블로그 "Modularizing Spring Boot"는 이렇게 밝힌다. `[사실]`

> Instead of a single, monolithic `spring-boot-autoconfigure` jar, we are now splitting functionality into small and more focused modules.

> Every technology supported by Spring Boot now has its own starter, some of which are new in Spring Boot 4.

4.2.1 Maven Central POM을 직접 열어 보면 이렇게 돼 있다. `[사실]`

| POM | 4.2.1에서 실제로 물고 있는 것 |
| --- | --- |
| `spring-boot-starter-web` 4.2.1 | 설명에 "deprecated in favor of spring-boot-starter-webmvc" 표시. 의존: starter-jackson, starter-tomcat, spring-boot-http-converter, spring-boot-webmvc |
| `spring-boot-starter-webmvc` 4.2.1 (대체) | 의존: spring-boot-starter, starter-jackson, starter-tomcat, spring-boot-http-converter, spring-boot-webmvc |
| `spring-boot-webmvc` 4.2.1 | spring-boot-servlet, spring-web 7.1.1, spring-webmvc 7.1.1, spring-boot-http-converter |
| `spring-boot-starter-tomcat` 4.2.1 | spring-boot-starter, spring-boot-starter-tomcat-runtime, spring-boot-tomcat |
| `spring-boot-starter-jackson` 4.2.1 | spring-boot-starter, spring-boot-jackson |
| `spring-boot-starter-data-jpa` 4.2.1 | spring-boot-starter, spring-boot-starter-jdbc, spring-boot-data-jpa, spring-boot-jdbc |

즉 **Boot 4에서 스타터는 하나의 거대한 자동 구성 jar에서 작은 모듈 묶음으로 바뀌었다.** 다만 이 글이 4.2.1 의존성 트리의 jar 개수를 실제로 세어 Boot 3와 비교한 것은 아니므로, "전이 의존성 개수가 줄었다"는 `[미확인]`이다. 전이 의존성 자체는 Boot 4에도 남는다 — starter 하나는 다른 starter·모듈을 물고, 그 의존성들의 버전은 `spring-boot-dependencies` BOM이 정한다. `[사실]`

그래서 원문의 제거 작업이 언제·어느 Boot 버전의 스타터를 대상으로 했는지가 결과를 가른다. 원문은 버전을 밝히지 않았으므로 `[미확인]`이다. `[추론]`

### 2.3 CVE — 진단은 맞지만 면제되는 게 아니다

전이 의존성이 넓다는 건 공격면이 넓다는 뜻이고, 관리 부담이 크다는 지적도 타당하다. `[추론]` 다만 두 가지는 짚어야 한다. `[추론]`

- **Spring을 걷어내도 CVE 추적은 남는다.** 대안 스택에도 HTTP 서버, 커넥션 풀, 직렬화 라이브러리, 로깅 라이브러리 같은 서드파티가 그대로 있다. "Spring의 CVE만큼 다른 라이브러리의 CVE가 적다"는 비교 수치는 이 글에서 확인하지 않았다. `[미확인]`
- **Boot BOM이 해 주던 버전 조정이 함께 사라진다.** Boot 문서는 "각 릴리스가 지원하는 의존성 목록을 큐레이션해 버전을 맞춰 준다"고 적는다. Composition Root로 가면 그 조합을 팀이 직접 골라야 한다. `[사실]`/`[추론]`

---

## 3. 트랜잭션 — `@Transactional` AOP의 문서화된 한계

### 3.1 Self-invocation은 문서에 그대로 있다

Spring Framework 7.1 문서의 "Using `@Transactional`"에는 이 문단이 있다. `[사실]`

> In proxy mode (which is the default), only external method calls coming in through the proxy are intercepted. This means that self-invocation (in effect, a method within the target object calling another method of the target object) does not lead to an actual transaction at runtime even if the invoked method is marked with `@Transactional`.

AOP 프록시 문서도 같은 말을 한다. "self invocation via an explicit or implicit `this` reference will bypass the advice." 그래서 Spring 문서가 제시하는 선택지는 이렇다. self-invocation을 피하도록 리팩터링, 자기 자신을 주입(`self reference`), `AopContext.currentProxy()`(권장 안 함), 또는 AspectJ 모드(바이트코드 위빙, 프록시 자체가 없음). `[사실]`

```kotlin
// Spring 문서의 규칙을 그대로 옮긴 예(컴파일·실행 검증 안 함)
@Service
class OrderService(private val orderRepository: OrderRepository) {

    fun placeOrder(command: PlaceOrder) {
        // this.saveOrder(...) → 프록시를 거치지 않는다.
        // saveOrder에 @Transactional이 붙어 있어도 새 트랜잭션이 열리지 않는다.
        saveOrder(command)
    }

    @Transactional
    fun saveOrder(command: PlaceOrder) {
        orderRepository.save(command.toEntity())
    }
}
```

Spring Data JPA 문서도 이 구조를 전제로 한다. `CrudRepository`에서 상속된 메서드는 `SimpleJpaRepository`의 트랜잭션 설정(읽기는 `readOnly = true`)을 물려받지만, 직접 선언한 쿼리 메서드는 기본적으로 트랜잭션 설정이 붙지 않아 리포지토리 인터페이스에 `@Transactional`을 직접 달아야 한다. "어디서 경계가 열리고 어디서 바깥 트랜잭션에 참여하는가"가 여러 계층에 흩어진다는 지적은 그래서 나온다. `[사실]`

Kotlin 특유의 함정도 하나 더 있다. 문서에 따르면 프록시 객체의 메서드가 checked exception을 던지면 기본적으로 `UndeclaredThrowableException`으로 감싸진다. Kotlin의 모든 예외는 checked로 선언되지 않으므로 기본 롤백 규칙(런타임 예외)에는 유리하지만, Java API가 던지는 checked exception을 그대로 전파하려면 `@Throws`를 붙여야 한다. `[사실]`

### 3.2 전파 레벨 — "예측하기 어렵다"의 실체

Spring 문서가 직접 "이 절은 트랜잭션 전파의 입문서가 아니라 Spring이 관리하는 트랜잭션의 의미론을 다룬다"고 말할 정도로, 전파는 논리적(logical) 트랜잭션과 물리적(physical) 트랜잭션이 어긋나는 지점이다. `[사실]`

| 전파 레벨 | 물리 트랜잭션 | 문서에 적힌 주의점 |
| --- | --- | --- |
| `REQUIRED` (기본) | 없으면 새로 시작, 있으면 참여 | 참여하면 바깥 scope의 격리 수준·타임아웃·readOnly를 **조용히 무시**한다(`validateExistingTransaction=false` 기본). 안쪽에서 rollback-only가 찍히면 바깥 호출자는 `UnexpectedRollbackException`을 받는다 |
| `REQUIRES_NEW` | 항상 새 물리 트랜잭션 | 바깥 트랜잭션이 쥔 커넥션 위에 커넥션을 하나 더 잡는다. "커넥션 풀이 동시 스레드 수보다 최소 1 이상 크지 않으면 쓰지 말라"고 문서가 경고한다(고갈·교착) |
| `NESTED` | 한 물리 트랜잭션 + savepoint | "전형적으로 JDBC savepoint에 매핑되므로 JDBC 리소스 트랜잭션에서만 동작한다" |
| `SUPPORTS`·`NOT_SUPPORTED`·`MANDATORY`·`NEVER` | 상황에 따라 상이 | 존재하지 않는 트랜잭션을 요구(`MANDATORY`)하거나 일시 중단(`NOT_SUPPORTED`)한다 |

롤백 규칙도 기본값이 따로 있다. Spring은 기본 설정에서 **런타임(unchecked) 예외와 `Error`에만** 롤백 표시를 한다. checked exception은 기본적으로 롤백하지 않으므로 `rollbackFor`를 지정해야 한다. `[사실]`

### 3.3 코루틴·리액티브에서 `@Transactional`

Spring Framework의 Kotlin Coroutines 문서는 트랜잭션을 이렇게 안내한다. `[사실]`

> Transactions on Coroutines are supported via the programmatic variant of the Reactive transaction management. For suspending functions, a `TransactionalOperator.executeAndAwait` extension is provided.

즉 **suspend 함수용 선언적 `@Transactional`은 문서화된 경로가 아니다.** 이미 코루틴·WebFlux를 섞어 쓰던 팀이라면 Spring 안에서도 어차피 프로그래밍 방식(`TransactionalOperator.executeAndAwait`, `Flow<T>.transactional`)을 쓰고 있었을 가능성이 크다. `[사실]`/`[추론]`

그리고 "명시적 트랜잭션 경계"는 Spring 밖에서만 가능한 것도 아니다. Spring은 `TransactionTemplate`(명령형 권장)과 `TransactionalOperator`(리액티브 권장)를 공식 프로그래밍 방식으로 제공한다. 다만 문서는 "`TransactionTemplate`을 쓰면 Spring 트랜잭션 인프라·API에 완전히 결합된다"고 분명히 적는다. 결합을 받아들일지가 선택일 뿐, 명시적 경계 자체는 Spring 기능이기도 하다. `[사실]`

### 3.4 Kotlin 고차 함수 트랜잭션 헬퍼 — 무엇을 직접 책임지게 되나

원문은 "Kotlin의 고차 함수를 활용해 적당히 추상화된 Atomic 확장 함수를 직접 구현"한다고 썼다. 문맥상 트랜잭션 경계를 감싸는 고차 확장 함수(예: `transaction { }` 또는 `atomic { }`)를 뜻하는 것으로 읽힌다. `[추론]` Spring 없이 JDBC 커넥션 위에 직접 만들면 가장 단순한 형태는 이렇다. `[추론]`

```kotlin
// 개념 예시. 컴파일·실행 검증하지 않았다.
class Tx(private val dataSource: DataSource) {
    fun <T> atomic(block: (Connection) -> T): T {
        dataSource.connection.use { conn ->
            val previousAutoCommit = conn.autoCommit
            conn.autoCommit = false
            try {
                val result = block(conn)
                conn.commit()
                return result
            } catch (e: Throwable) {
                conn.rollback()
                throw e
            } finally {
                conn.autoCommit = previousAutoCommit
            }
        }
    }
}

// 사용할 때는 경계가 코드에 그대로 보인다
val orderId = tx.atomic { conn ->
    orders.insert(conn, command)
}
```

이 코드는 짧지만, Spring이 대신 해 주던 일을 세어 보면 빈칸이 드러난다. `[추론]`

- **전파(참여·새 트랜잭션·세이브포인트)** — "이미 트랜잭션 안이면 참여, 아니면 시작"을 헬퍼가 알 수 있게 하려면 현재 트랜잭션 상태를 어딘가에 실어 나르는 컨텍스트가 필요하다. Spring의 `TransactionSynchronizationManager`가 하던 일이다.
- **롤백 규칙** — 어떤 예외에서 롤백할지, checked 성격의 예외는 어떻게 다룰지.
- **리소스 바인딩** — Spring은 커넥션을 스레드에 묶어 두지만, 코루틴은 중단 후 다른 스레드에서 재개될 수 있다. `Connection`을 `ThreadLocal`이 아니라 코루틴 컨텍스트에 실어야 하는 이유다.
- **부가 속성** — readOnly 힌트, 격리 수준, 타임아웃, `afterCommit` 콜백.
- **커넥션 풀 크기** — `REQUIRES_NEW` 같은 중첩이 생기면 풀 고갈·교착을 막는 계산은 어느 프레임워크에서든 필요하다.

트랜잭션 전파의 의미론은 Spring 고유의 버그가 아니라 DB·트랜잭션 자체의 의미론이다. 프레임워크를 바꿔도 `REQUIRES_NEW`의 대가와 rollback-only의 함정은 그대로 설계 대상으로 남는다. `[추론]`

---

## 4. 옵저빌리티와 MDC — 문서가 인정하는 문제, 바꿔도 남는 문제

### 4.1 MDC는 스레드에 붙어 있고, 코루틴은 스레드를 옮겨 다닌다

SLF4J MDC는 스레드 단위로 관리되는 컨텍스트다. 코루틴 연동 모듈 `kotlinx-coroutines-slf4j`의 `MDCContext` 문서는 이렇게 적는다. `[사실]`

> Note that you cannot update MDC context from inside the coroutine simply using MDC.put. These updates are going to be lost on the next suspension and reinstalled to the MDC context that was captured or explicitly specified in contextMap when this object was created on the next resumption.

문서의 예제가 그대로 보여 준다. `launch(MDCContext()) { MDC.put("key", "value"); delay(100); println(MDC.get("key")) }`는 `null`을 출력한다. 대신 `withContext(MDCContext(...))`로 컨텍스트를 잡아서 넘겨야 한다. `[사실]`

```kotlin
// kotlinx-coroutines-slf4j의 문서 예제 형태 그대로 (컴파일·실행 검증 안 함)
suspend fun handle(request: Request) =
    withContext(MDCContext(mapOf("traceId" to request.traceId, "orderId" to request.orderId))) {
        orderService.place(request) // 이 블록 안의 로그에는 MDC가 실린다
    }
```

### 4.2 Reactor — 자동 전파는 옵션이고, 공짜가 아니다

Reactor Core 문서 "Context-Propagation Support"의 설명은 원문의 문제의식을 그대로 뒷받침한다. `[사실]`

> Both default and automatic modes have an impact on performance. Accessing `ThreadLocal` variables can impact a reactive pipeline significantly. If the highest scalability and performance is the goal, more verbose approaches for logging and explicit argument passing can be considered instead of relying on `ThreadLocal` state.

그리고 자동 모드("all operators restore `ThreadLocal` state across `Thread` boundaries")를 쓰려면 `Hooks.enableAutomaticContextPropagation()`을 애플리케이션 시작 시 켜야 하고, 교차 오염을 막는 정리가 필요하다. Spring Boot 4.2 문서도 같은 현실을 적는다. `[사실]`

> By default, `ThreadLocal` values are not automatically reinstated in reactive operators. This behavior is controlled with the `spring.reactor.context-propagation` property, which can be set to `auto` to enable automatic propagation.

`@Async` 쪽은 `spring.task.execution.propagate-context` 옵트인 또는 `ContextPropagatingTaskDecorator` 빈 등록이 필요하다. `[사실]`

### 4.3 그래서 "훅·데코레이터 남발"은 진짜다 — 대안도 훅이다

Spring은 `spring.reactor.context-propagation=auto`, `ContextPropagatingTaskDecorator`, Micrometer Context Propagation 같은 장치를 제공하지만, 기본값은 "자동 아님"이고 켜면 비용이 있다. 원문이 말한 "훅·데코레이터를 덕지덕지"는 그래서 과장이 아니다. `[사실]` 다만 주의할 점은, **Spring을 걷어낸 뒤의 해법도 훅이다.** `MDCContext`는 이름 그대로 `ThreadContextElement`(코루틴 컨텍스트 훅)이고, Reactor 문서가 권하는 "더 장황한 방법"은 traceId를 함수 인자로 명시적으로 넘기는 것이다. 프레임워크가 제공하던 자동화를 직접 짜는 쪽으로 소유가 옮겨질 뿐이다. `[추론]`

또 하나. Micrometer Observation/Tracing과 OpenTelemetry는 Spring 소유가 아닌 독립 라이브러리다. Spring을 쓰든 안 쓰든 이 라이브러리들은 쓸 수 있고, 측정·트레이스 자동 계측을 얼마나 묶어 주느냐가 Boot 자동 구성의 몫이었다. `[추론]`

---

## 5. DI — Composition Root와 Koin

### 5.1 Composition Root는 실재하는 패턴이다

Mark Seemann의 2011년 글 "Composition Root"는 정의를 이렇게 준다. `[사실]`

> A Composition Root is a (preferably) unique location in an application where modules are composed together.

> As close as possible to the application's entry point.

핵심은 "애플리케이션 코드는 생성자 주입에만 의존하고, 조립은 진입점 한 곳에서만 한다"는 것이다. Spring의 `@ComponentScan`·자동 구성은 이 조립을 런타임 클래스패스 스캔으로 대신한다. 원문의 "boot 모듈에서 직접 조립"은 이 패턴을 그대로 따른 것이다. `[사실]`

```kotlin
// boot 모듈의 Composition Root (개념 예시. 컴파일·실행 검증 안 함)
fun main() {
    val config: AppConfig = ConfigLoaderBuilder.default()
        .addResourceSource("/application.yml")
        .build()
        .loadConfigOrThrow()

    val dataSource = HikariDataSource(config.db.toHikariConfig())
    val orders = JdbcOrderRepository(dataSource)
    val tx = Tx(dataSource)
    val orderService = OrderService(orders, tx)
    val http = HttpApi(orderService)  // 원문이 말하는 "HTTP Client·실행 컨텍스트 직접 제어" 자리

    http.start()
}
```

컴파일러가 검증해 주는 것은 이 조립 코드의 타입이다. 생성자 인자를 빠뜨리거나 잘못된 타입을 넘기면 컴파일이 안 된다. 클래스패스 스캔·리플렉션 인스턴스화도 없다. `[사실]` 다만 컴파일러가 검증하지 않는 것도 있다. 빈의 생명주기(싱글턴인지 요청마다 새로 만들지), 순환 의존, 조건부 조립(환경별 구현 교체)은 여전히 코드의 몫이다. 그게 꼬이기 시작하면 그때 컨테이너를 찾게 된다. `[추론]`

### 5.2 Koin — "리플렉션 없음"의 정확한 뜻

Koin 공식 문서 "What is Koin?"은 이렇게 밝힌다. `[사실]`

> Runtime container: `startKoin` loads your modules into a container. Each definition is a Kotlin function that builds one type... Koin does not build objects by reflection.

> Compile-time checks (optional): the Koin Compiler Plugin is a Kotlin compiler plugin. It reads your constructors to generate the wiring, then checks at build time that every dependency of the assembled graph is declared. A missing definition becomes a build error instead of a crash.

같은 문서가 비용도 적는다. 컨테이너 조회는 런타임이고, 플러그인 없이 Classic/Constructor DSL을 쓰면 빠진 정의는 실행 시점에야 드러난다. `loadKoinModules()`로 나중에 올리는 모듈은 빌드 타임 그래프에 포함되지 않아 `@Provided`로 표시해야 한다. 컴파일러 플러그인은 Kotlin 컴파일러 내부 API에 의존하므로 Kotlin 버전에 커플링된다. `[사실]`

즉 원문의 "Koin 같은 가벼운 대안"은 타당하지만, "컴파일 타임 검증"을 원한다면 Koin은 기본값이 아니라 플러그인을 켠 선택지다. `[사실]`

### 5.3 "구동 속도가 눈에 띄게 개선" — 실측 없음

클래스패스 스캔과 프록시 생성을 줄이면 기동 비용이 줄어드는 방향 자체는 합리적이다. `[추론]` 하지만 원문에는 측정 조건(Boot 버전, 앱 규모, 측정 방법)이 없고, 이 글도 비교 측정을 하지 않았다. `[미확인]` 기동 시간은 JIT·클래스 로딩·커넥션 풀 초기화 등 다른 요인의 비중이 크고, Spring Boot 4의 모듈화도 같은 방향(기동 스캔 비용 감소)을 노렸다. `[추론]`

---

## 6. 설정 관리 — Hoplite는 "기동 시 1회 디코딩"이다

Spring Boot 문서는 외부 설정 소스의 우선순위를 15단계로 나열하고, `application.properties`/YAML, 프로파일별 파일, 환경 변수, 명령줄 인자, `SPRING_APPLICATION_JSON` 같은 소스를 관리한다. 값은 `@Value`, `Environment`, 또는 `@ConfigurationProperties`로 묶인 구조 객체에 바인딩된다. 원문이 말한 "프로파일·`@ConfigurationProperties`·SpEL의 복잡성"은 이 구조를 가리킨다. `[사실]`

Hoplite README는 자신을 "A boilerplate-free Kotlin config library for loading configuration files as data classes"로 소개한다. 기능은 이렇다. `[사실]`

- **포맷:** YAML, JSON, TOML, HOCON, Java `.properties`(포맷별 모듈 필요)
- **프로퍼티 소스:** 환경 변수, 시스템 프로퍼티, JNDI, 사용자 로컬 설정. 환경 변수 바인딩은 Spring Boot의 relaxed binding 규칙을 맞춰 두었다고 문서가 밝힌다
- **Cascading:** 설정 파일을 층층이 쌓아 앞선 파일을 덮어쓴다
- **에러:** "Any missing values, or values that cannot be converted into the required type will cause the config to fail with detailed error messages." — 어느 파일 몇 행인지까지 보여 준다
- **부가:** Secrets Manager·KeyVault 등 전처리기, 주기적·이벤트 기반 리로드, prefix binding

```kotlin
// Hoplite 문서의 Getting Started 형태 (개념 예시. 컴파일·실행 검증 안 함)
data class DbConfig(val url: String, val user: String, val poolSize: Int = 10)
data class AppConfig(val env: String, val db: DbConfig)

val config = ConfigLoaderBuilder.default()
    .addResourceSource("/application.yml")
    .addResourceSource("/application-prod.yml") // cascading
    .build()
    .loadConfigOrThrow<AppConfig>()
```

여기서 짚을 점. **Hoplite가 리플렉션을 안 쓰는 게 아니다.** `hoplite-core/build.gradle.kts`는 `api(libs.kotlin.reflect)`를 선언한다. 다만 3.0.11 릴리스 노트에 "Look up decoders without loading Kotlin reflection metadata" 변경이 들어가는 등 최근에도 리플렉션 비용을 줄이는 작업을 하고 있고, Hoplite의 리플렉션은 **기동 시 설정을 불변 data class로 디코딩할 때 한 번** 쓰이고 요청 경로에서는 쓰이지 않는다. `[사실]`/`[추론]` Spring과의 차이는 "리플렉션 유무"가 아니라 "설정이 런타임 컨테이너의 일부로 계속 살아 있느냐, 기동 시 값으로 굳느냐"다. `[추론]`

Hoplite로 가면 Spring Boot가 해 주던 것 중 이런 것들은 직접 만들거나 포기한다. `[추론]` IDE용 설정 메타데이터(`spring-boot-configuration-processor` 같은 것), Actuator의 `env`·`configprops` 진단 엔드포인트, `@ConfigurationProperties`의 자동 검증 연동, Kubernetes ConfigMap/Secret을 환경 변수·파일로 주입하는 관례 등이다. 그 자리는 Hoplite와 다른 라이브러리를 직접 조합해 채워야 한다. `[추론]`

---

## 7. JSON — Jackson의 함정은 "어떤 경로에서" 생기는가, kotlinx.serialization은 무엇을 보장하는가

### 7.1 Jackson + `jackson-module-kotlin` — 문서에 적힌 함정들

`jackson-module-kotlin`은 Jackson 3.3.x에 맞춘 3.3.1이 2026-12-14 기준 최신이고, "Releases require that you have included Kotlin stdlib and reflect libraries already"라고 밝힌다. Kotlin 클래스의 생성자 정보를 런타임 리플렉션으로 읽어 바인딩하는 모듈이다. `[사실]` README와 이슈에 적힌 동작은 이렇다.

| 경로 | Jackson의 기본 동작 | 확인한 곳 |
| --- | --- | --- |
| non-null **원시 타입**에 JSON `null` | "unintended default value"로 계속 진행(0, false, 0.0). `DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES`를 켜야 예외 | README Caveats |
| non-null **참조 타입** + 기본값 있는 생성자 파라미터에 `null` | `MissingKotlinParameterException` (기본값을 쓰지 않음). `KotlinFeature.NullIsSameAsDefault`를 켜야 null을 "없음"으로 보고 기본값 사용. 이 기능은 생성자·팩토리 역직렬화에서만 동작 | issue #130, #717 |
| non-null 원소를 가진 컬렉션(`List<String>`) | `KotlinFeature.StrictNullChecks`가 기본 false → 역직렬화 후 컬렉션 안에 null이 들어갈 수 있음. 문서도 "성능 영향이 크다"고 적음 | `KotlinModule.kt` KDoc |
| `ObjectMapper.updateValue` | non-null 필드에 null을 넣을 수 있음(`databind` 동작으로 닫힘) | issue #766 |
| 2.19+ reified `readValue` | non-null reified 타입에 null이 역직렬화되면 `DatabindException`. 단 `ObjectReader.treeToValue`는 검사하지 않음 | README |
| Kotlin `value class` | 2.17+ 지원. `sealed class`는 하위 타입 자동 탐지(단 `@JsonTypeInfo`는 필요) | README |
| 3.x (`tools.jackson.module`) | Jackson 3.3.x용 3.3.1 제공. `FAIL_ON_NULL_FOR_PRIMITIVES`·`StrictNullChecks`·`NullIsSameAsDefault`는 그대로 존재 | README, `KotlinModule.kt` |

정리하면 원문의 "non-null 타입에 null이 주입되거나 기본값 처리가 어긋나는 등"은 **부정확하지 않다.** 다만 실제 양상은 하나가 아니다. non-null 참조 타입의 생성자 경로는 막혀 있고(예외), 열려 있는 곳은 원시 타입, 컬렉션 원소, `updateValue`, `NullIsSameAsDefault`를 켠 뒤 기본값 처리 등이다. "Jackson이 non-null을 무시한다"가 아니라 "설정에 따라 Kotlin 타입 시스템보다 느슨해지는 경로가 남아 있다"가 문서에 맞는 표현이다. `[사실]`/`[추론]`

### 7.2 kotlinx.serialization이 보장하는 것 — 문서가 준 약속

README 첫 줄은 "Kotlin multiplatform / multi-format reflectionless serialization"이고, "Kotlin serialization consists of a compiler plugin, that generates visitor code for serializable classes, runtime library with core serialization API..."라고 적는다. `[사실]` 문서가 명시하는 보장은 이렇다.

- **null 안전성 강제.** "If a JSON object contains a `null` value for a non-nullable property, an exception is thrown even when the property has a default value." `[사실]`
- **기본값.** 기본값이 있는 프로퍼티는 입력에서 빠지면 기본값을 쓰고, 기본 JSON 설정은 기본값과 같은 값을 출력에서 생략한다(`encodeDefaults` 기본 false). `@Required`로 필수 입력으로 되돌릴 수 있다. `[사실]`
- **엄격한 입력.** 기본 `Json`은 일반 `null`을 모두 출력에 포함(`explicitNulls` 기본 true), 모르는 키가 있으면 예외(`ignoreUnknownKeys` 기본 false), 잘못된 타입도 엄격하다. 서드파티 JSON의 `null`을 기본값으로 대체하려면 `coerceInputValues = true`를 켜야 한다. `[사실]`
- **sealed.** `@Serializable sealed class`와 하위 클래스에 `@Serializable`을 붙이면 닫힌 다형성으로 다뤄진다. 기본 판별 키는 `type`이고 값은 하위 클래스의 fully-qualified 이름이라, 리팩터링에 흔들리지 않게 `@SerialName`을 붙이라고 권한다. `[사실]`
- **value class.** `@Serializable @JvmInline value class Color(val rgb: Int)`는 감싸는 객체 없이 underlying 타입으로 직렬화된다. `[사실]`
- **플러그인 버전.** "New versions of the serialization plugin are released in tandem with each new Kotlin compiler version." 컴파일러 플러그인이라 Kotlin 버전과 함께 움직인다. `[사실]`

```kotlin
// 문서 예제 형태 그대로 (개념 예시. 컴파일·실행 검증 안 함)
@Serializable
data class Order(val id: String, val amount: Long, val couponCode: String? = null)

val json = Json { ignoreUnknownKeys = true }

json.decodeFromString<Order>("""{"id":"A-1","amount":1000}""")   // couponCode는 기본값 null
json.decodeFromString<Order>("""{"id":"A-1","amount":1000,"couponCode":null}""")
// {"id":null,"amount":1000} → non-null id에 null이므로 JsonDecodingException (기본 설정)
```

약점도 문서에 있다. `@Serializable`이 없는 클래스는 직렬화할 수 없어 `@Transient`를 붙이거나 커스텀 serializer를 써야 한다. 인터페이스 기반의 열린 다형성은 `SerializersModule`에 `polymorphic { subclass(...) }`로 등록해야 한다. 직렬화는 기본적으로 정적 타입 기준이라 선언 타입에 없는 하위 클래스 프로퍼티는 빠진다. 같은 객체를 두 번 참조해도 두 번 쓰이고 순환 구조는 스택 오버플로가 난다. `serializer(KClass)`·`serializer(Type)` 같은 조회 API는 플랫폼 리플렉션을 쓴다고 문서가 명시하며 "최후의 수단"으로만 쓰라고 권한다. `[사실]`

### 7.3 그래도 "공짜 교체"는 아니다

같은 HTTP API를 Spring(Jackson)에서 kotlinx.serialization으로 옮길 때 기본 동작 차이가 곧 프로토콜 차이가 된다. 기본값 생략, 판별 키 `type`, 모르는 키 거부, null 처리 등이다. 내부 서비스끼리여도 상대가 같은 타입·설정을 쓰는지 확인하지 않으면 조용히 계약이 어긋날 수 있다. `[추론]`

---

## 8. 균형 — 걷어낸 뒤 내 몫이 되는 것

원문은 이득 쪽을 썼다. 같은 문서들을 대조하면서, 걷어낸 쪽에서 새로 책임져야 하는 것도 정리했다. `[추론]`

| 영역 | Spring을 쓸 때 맡아 주던 것 | 걷어낸 뒤 내 몫 |
| --- | --- | --- |
| HTTP·웹 | Spring MVC·WebFlux, 내장 톰캣, 예외 처리·필터 체인 | 서버·라우팅·미들웨어 선택과 버전 관리. 원문은 대체 HTTP 라이브러리 이름을 밝히지 않음 `[미확인]` |
| 보안 | Spring Security 등 생태계 | 인증·인가·CSRF·세션 설계를 직접, 보안 패치도 직접 추적 |
| 트랜잭션 | `@Transactional`, `TransactionTemplate`, `PlatformTransactionManager` | 전파·롤백 규칙·리소스 바인딩·풀 크기를 직접 설계(3.4절) |
| DI | 컴포넌트 스캔·자동 구성·프록시 | Composition Root 조립 코드, 스코프·생명주기. Koin은 런타임 조회 + 선택적 컴파일러 플러그인 |
| 설정 | 외부 설정 우선순위, 프로파일, 바인딩, 진단 엔드포인트 | Hoplite 등 직접 조합, IDE 메타·진단 수단 직접 |
| 직렬화 | Jackson + Kotlin 모듈, Boot BOM의 버전 정렬 | `@Serializable` 전파, Java·서드파티 타입 serializer, 와이어 포맷 호환성 검증 |
| 관측성 | Micrometer Observation/Tracing 자동 구성, context propagation 속성 | 라이브러리 직접 배선. ThreadLocal 전파는 여전히 수동·비용 있음 |
| 의존성·CVE | `spring-boot-dependencies` BOM, 패치 릴리스 | 버전 조합과 CVE 추적을 팀이 직접 |
| 팀·문서 | 방대한 레퍼런스·예제·커뮤니티·테스트 지원 | 내부 규약 문서화, 온보딩 비용 |

이 표는 "걷어내면 안 된다"가 아니다. "걷어낸 팀이 무엇을 자기 것으로 가져가는지 알고 걷어내야 한다"는 뜻이다. `[추론]`

---

## 9. 판정

| 원문의 지적 | 공식 문서·1차 자료 대조 | 판정 |
| --- | --- | --- |
| `@Transactional` self-invocation 무시 | 문서가 "proxy mode에서는 self-invocation이 실제 트랜잭션으로 이어지지 않는다"고 명시. AspectJ 모드·자기 주입 같은 우회도 문서화됨 | 맞음 `[사실]` |
| 중첩 전파 레벨 예측 어려움 | `REQUIRED`의 rollback-only → `UnexpectedRollbackException`, `REQUIRES_NEW`의 커넥션 추가 점유, `NESTED`는 JDBC savepoint 전용. 문서 자체가 "입문서가 아니다"라고 말할 만큼 의미론이 미묘함 | 방향 맞음 `[사실]` |
| Kotlin 고차 함수 트랜잭션 헬퍼로 해결 | 가능하지만 전파·롤백·리소스 바인딩·풀 크기를 직접 구현. Spring에도 `TransactionTemplate`·`TransactionalOperator`·`executeAndAwait`가 있음 | 대안 실재, 비용 이전 `[사실]`/`[추론]` |
| ThreadLocal MDC 유실·훅 남발 | Reactor 문서: 자동 전파는 옵션이고 성능·정리 비용. `MDCContext` 문서: 코루틴 안 `MDC.put`은 다음 중단에서 소실. Boot 문서: 반응형 연산자 ThreadLocal 자동 복원 안 함 | 맞음 `[사실]` |
| Composition Root 직접 조립 | Seemann의 패턴 정의 그대로. 컴파일러는 조립 코드 타입을 검사 | 맞음 `[사실]` |
| 구동 속도 "눈에 띄게" 개선 | 측정 조건·수치 없음. 이 글도 측정하지 않음 | `[미확인]` |
| Koin처럼 가벼운 대안 | Koin은 리플렉션으로 객체를 만들지 않음. 컴파일 타임 그래프 검증은 Koin Compiler Plugin으로 옵트인 | 맞음(조건부) `[사실]` |
| `@ConfigurationProperties`·프로파일·SpEL → Hoplite | Hoplite는 data class 직접 디코딩·환경 변수·cascading·상세 에러 지원. 단 `kotlin-reflect` 의존 | 맞음(비용 이전) `[사실]` |
| Jackson의 non-null·기본값 문제 | 원시 타입·컬렉션·`updateValue` 등 기본값이 느슨한 경로가 문서화됨. 2.19+ reified `readValue`는 점검 | 맞음(경로별) `[사실]` |
| kotlinx.serialization의 무리플렉션·null 안전·sealed·value class | 모두 문서에 명시. `@Serializable` 필수, 인터페이스 다형성 등록, 정적 타입 기준 등 제약도 문서화 | 맞음 `[사실]` |
| "거대한 스타터"의 전이 의존성 | Boot 4 modularization으로 스타터가 잘게 쪼개짐. starter-web은 starter-webmvc로 대체. 전이 의존성은 여전히 존재 | Boot 4 기준 절반만 맞음 `[사실]` |
| 전사 제거·배포 대기 | 공개 출처·회사·시점 없음 | `[원문 사례]`/`[미확인]` |

---

## 10. 걷어내기 전에 확인할 다섯 가지

1. **suspend·reactive 경로가 있는가.** 있다면 Spring에서도 이미 `@Transactional`이 아니라 `executeAndAwait`를 쓰고 있었을 수 있다. 새 트랜잭션 헬퍼는 그 경로의 컨텍스트 전파까지 설계해야 한다. `[추론]`
2. **현재 Boot 버전의 스타터 구성이 어떤가.** Boot 4.2라면 "거대한 스타터" 전제가 약하다. Flyway·Liquibase처럼 이제 별도 스타터가 필요한 것도 생겼다. `[사실]`
3. **무엇을 잃으면 안 되는지 목록으로 적는다.** 보안, 관측성 자동 계측, 테스트 슬라이스, 설정 메타데이터, 진단 엔드포인트. 각 항목에 대안의 이름과 버전을 적지 못한 것은 아직 결정이 아니다. `[추론]`
4. **JSON 계약을 테스트로 고정한다.** 기본값 생략·판별 키·모르는 키 정책을 바꾸는 순간이 가장 조용히 깨지는 지점이다. `[추론]`
5. **CVE 대응 창구를 정한다.** BOM이 하던 버전 조정을 누가, 어떤 주기로 보는지 정한다. `[추론]`

---

## 근거의 한계

- **원문의 출처를 모른다.** 제목·링크·작성자·소속·작성 시점이 없어, "전사 배포 완료"와 "구동 속도 개선"은 검증하지 않았다. 본문 인용은 전달받은 텍스트 그대로다.
- **필자가 직접 빌드·실행해 본 것이 아니다.** 작업 환경에 JDK·Kotlin 컴파일러가 없었다. 모든 Kotlin 코드는 문서의 API 서명과 예제를 옮긴 개념 예시이고, 컴파일러가 컴파일해 준 것도, 실행 결과를 본 것도 아니다.
- **구동 속도 비교 측정이 없다.** "기동 시간 N% 감소" 같은 수치는 어느 출처에도 없고, 이 글이 측정하지도 않았다.
- **CVE 건수 비교가 없다.** Spring 생태계와 대안 스택(서버·풀·직렬화)의 CVE 수를 비교하지 않았다.
- **버전은 2026-12-19 19:15 KST 기준이다.** Spring Framework 7.1.1, Spring Boot 4.2.1, Kotlin 2.5.0, kotlinx.serialization 1.13.0, Hoplite 3.0.11, Koin 4.2.2(안정)·4.3.0-Beta1, kotlinx.coroutines 1.11.0(1.12.0-rc01 프리릴리스), jackson-module-kotlin 3.3.1. 라이브러리 버전은 변한다.
- **Koin과 Hoplite의 내부 동작은 전부 문서와 빌드 파일 기준이다.** 프로파일링으로 리플렉션 비용을 측정하지 않았다. Hoplite가 내부에서 어떤 경로로 `kotlin-reflect`를 쓰는지는 빌드 의존성과 릴리스 노트로만 확인했다.
- **원문이 말한 "Atomic 확장 함수"의 뜻은 원문에 설명이 없다.** 이 글은 문맥상 트랜잭션 경계 고차 함수로 읽었다(`[추론]`).

---

## References

**원문(입력 텍스트)**

- 2026-12-19 19:15 KST 전달받은 본문(제목·링크·작성자 표기 없음, 별도 URL 없음). 첫 문단: "최근 전사적으로 Kotlin Spring을 제거하는 작업을 마치고 배포를 기다리고 있습니다."

**Spring Framework 7.1 레퍼런스·Javadoc**

- Using `@Transactional` (proxy 모드 self-invocation, AspectJ 모드, proxy 종류) — <https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html>
- Transaction Propagation (`REQUIRED`, `REQUIRES_NEW`, `NESTED`) — <https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html>
- Rolling Back a Declarative Transaction (기본 롤백 규칙: 런타임 예외·Error) — <https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html>
- Programmatic Transaction Management (`TransactionTemplate`, `TransactionalOperator`) — <https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html>
- Proxying Mechanisms (JDK 동적 프록시·CGLIB, self-invocation 우회, `AopContext.currentProxy()`) — <https://docs.spring.io/spring-framework/reference/core/aop/proxying.html>
- Coroutines (트랜잭션: `TransactionalOperator.executeAndAwait`, `Flow.transactional`) — <https://docs.spring.io/spring-framework/reference/languages/kotlin/coroutines.html>
- Spring Projects in Kotlin (Final by Default, `kotlin-spring` 플러그인, checked exception `UndeclaredThrowableException`) — <https://docs.spring.io/spring-framework/reference/languages/kotlin/spring-projects-in.html>
- Classpath Scanning and Managed Components — <https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html>
- Spring Framework v7.1.1 릴리스 (2026-12-17) — <https://github.com/spring-projects/spring-framework/releases/tag/v7.1.1>

**Spring Boot 4.2 레퍼런스·POM·릴리스**

- Build Systems — Starters (큐레이션된 전이 의존성) — <https://docs.spring.io/spring-boot/reference/using/build-systems.html>
- Externalized Configuration (PropertySource 15단계 순서, 프로파일별 파일, `@ConfigurationProperties`) — <https://docs.spring.io/spring-boot/reference/features/external-config.html>
- Observability — Context Propagation (`spring.reactor.context-propagation`, `ContextPropagatingTaskDecorator`) — <https://docs.spring.io/spring-boot/reference/actuator/observability.html>
- Spring 블로그, "Modularizing Spring Boot" (2025-10-28) — <https://spring.io/blog/2025/10/28/modularizing-spring-boot/>
- Spring Boot 4.0 Migration Guide (스타터 표, `spring-boot-starter-web` → `spring-boot-starter-webmvc`) — <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide>
- Maven Central POM 4.2.1: `spring-boot-starter-web` <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-web/4.2.1/spring-boot-starter-web-4.2.1.pom> · `spring-boot-starter-webmvc` <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-webmvc/4.2.1/spring-boot-starter-webmvc-4.2.1.pom> · `spring-boot-webmvc` <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-webmvc/4.2.1/spring-boot-webmvc-4.2.1.pom> · `spring-boot-starter-tomcat` <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-tomcat/4.2.1/spring-boot-starter-tomcat-4.2.1.pom> · `spring-boot-starter-jackson` <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-jackson/4.2.1/spring-boot-starter-jackson-4.2.1.pom> · `spring-boot-starter-data-jpa` <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-data-jpa/4.2.1/spring-boot-starter-data-jpa-4.2.1.pom>
- Spring Boot v4.2.1 릴리스 (2026-12-18) — <https://github.com/spring-projects/spring-boot/releases/tag/v4.2.1>
- Spring Data JPA, Transactionality (CRUD 메서드의 기본 트랜잭션, `readOnly`, 선언 쿼리 메서드) — <https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html>

**Kotlin · kotlinx.serialization**

- Serialization 개요 — <https://kotlinlang.org/docs/serialization.html>
- Serialize classes (기본값, nullable, "null for non-nullable → exception even with default", `@EncodeDefault`, `@Required`) — <https://kotlinlang.org/docs/serialization-serialize-classes.html>
- Serialize polymorphic classes (sealed 닫힌 다형성, `type` 판별 키, `@SerialName`) — <https://kotlinlang.org/docs/serialization-polymorphism.html>
- Customize the Json instance (`encodeDefaults`, `explicitNulls`, `ignoreUnknownKeys`, `coerceInputValues`, class discriminator) — <https://kotlinlang.org/docs/serialization-json-configuration.html>
- Serialization and value classes (IR-specific) — <https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/value-classes.md>
- kotlinx.serialization README (compiler plugin·reflectionless, "released in tandem with each new Kotlin compiler version") — <https://github.com/Kotlin/kotlinx.serialization>
- `serializer()` API (리플렉션 조회 overload의 제약) — <https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-core/kotlinx.serialization/serializer.html>
- kotlinx.serialization v1.13.0 릴리스 (2026-11-11) — <https://github.com/Kotlin/kotlinx.serialization/releases/tag/v1.13.0>
- Kotlin-spring compiler plugin — <https://kotlinlang.org/docs/kotlin-spring-plugin.html>
- Kotlin v2.5.0 릴리스 (2026-12-02) — <https://github.com/JetBrains/kotlin/releases/tag/v2.5.0>

**Jackson**

- jackson-module-kotlin README (Caveats: non-null 원시 타입, `StrictNullChecks`, sealed·value class, 2.19+ reified `readValue` 검사) — <https://github.com/FasterXML/jackson-module-kotlin>
- `KotlinModule.kt` KDoc (`StrictNullChecks`, `NullIsSameAsDefault`, `strictNullChecks` 기본 false) — <https://github.com/FasterXML/jackson-module-kotlin/blob/3.x/src/main/kotlin/tools/jackson/module/kotlin/KotlinModule.kt>
- jackson-module-kotlin issue #130 (non-null + 기본값 + JSON null → `MissingKotlinParameterException`) — <https://github.com/FasterXML/jackson-module-kotlin/issues/130>
- jackson-module-kotlin issue #717 (`NullIsSameAsDefault`는 생성자·팩토리 역직렬화에서만) — <https://github.com/FasterXML/jackson-module-kotlin/issues/717>
- jackson-module-kotlin issue #766 (`updateValue`가 non-null 필드에 null을 넣음) — <https://github.com/FasterXML/jackson-module-kotlin/issues/766>
- Maven Central 메타데이터 `tools.jackson.module:jackson-module-kotlin` (최신 3.3.1, 2026-12-14 갱신) — <https://repo1.maven.org/maven2/tools/jackson/module/jackson-module-kotlin/maven-metadata.xml>

**Hoplite**

- sksamuel/hoplite README (formats, property sources, cascading, errors, preprocessors, reloadable) — <https://github.com/sksamuel/hoplite>
- `hoplite-core/build.gradle.kts` (`api(libs.kotlin.reflect)`) — <https://github.com/sksamuel/hoplite/blob/master/hoplite-core/build.gradle.kts>
- Hoplite v3.0.11 릴리스 (2026-12-14, "Look up decoders without loading Kotlin reflection metadata") — <https://github.com/sksamuel/hoplite/releases/tag/v3.0.11>

**Koin**

- What is Koin? (리플렉션으로 객체를 만들지 않음, 선택적 컴파일러 플러그인, 비용·한계) — <https://insert-koin.io/docs/intro/what-is-koin/>
- Koin Compiler Plugin (K2 컴파일러 플러그인, 빌드 타임 그래프 검증, 한계) — <https://insert-koin.io/docs/intro/koin-compiler-plugin/>
- InsertKoinIO/koin 저장소 — <https://github.com/InsertKoinIO/koin> · 릴리스 4.2.2(2026-06-15), 4.3.0-Beta1(2026-11-04)

**Composition Root**

- Mark Seemann, "Composition Root", 2011-07-28 — <https://blog.ploeh.dk/2011/07/28/CompositionRoot/>

**MDC·컨텍스트 전파**

- kotlinx-coroutines-slf4j `MDCContext` API (코루틴 안 `MDC.put`은 다음 중단에서 소실, `withContext(MDCContext(...))`) — <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-slf4j/kotlinx.coroutines.slf4j/-m-d-c-context/index.html>
- Reactor Core Reference, "Context-Propagation Support" (자동 모드, 성능·정리 비용) — <https://projectreactor.io/docs/core/release/reference/advanced-contextPropagation.html>
- Micrometer Context Propagation, "Purpose" — <https://docs.micrometer.io/context-propagation/reference/purpose.html>
- Logback Manual, MDC — <https://logback.qos.ch/manual/mdc.html>
