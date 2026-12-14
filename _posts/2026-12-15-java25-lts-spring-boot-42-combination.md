---
layout: post
title: "Java 25 LTS × Spring Boot 4.2 실전 조합 — 정식이 된 JEP 5개, 세 릴리스째 프리뷰인 구조적 동시성, 그리고 Spring이 조용히 바꾼 6가지"
date: 2026-12-15 00:40:00 +0900
categories: [java, spring]
tags: [java25, jdk25, lts, jep, spring-boot-4, spring-framework-7, scoped-values, module-import-declarations, structured-concurrency, virtual-threads, restclient, resttemplate, migration]
---

> **요약.** 2026년 12월 현재 "자바 + 스프링"의 안전한 기본값은 **Java 25 LTS + Spring Boot 4.2.0**이다. 그런데 이 조합에서 실제로 무엇을 쓸 수 있고 무엇이 안 되는지는 JDK 25의 JEP 목록과 Spring의 릴리스 노트를 나란히 놓아야 보인다. 여섯 줄로 정리하면 이렇다.
>
> 1. **버전 매트릭스는 넉넉하다.** Spring Boot 4.2.0은 2026-11-19 GA이고, **Java 17 이상 ~ Java 27까지** 호환을 선언한다. 즉 Java 25는 "지원되는 LTS"이지 "최대치"가 아니다. `[사실]`
> 2. **JDK 25에서 프로덕션 코드에 바로 쓸 수 있는 언어 기능은 다섯 개다.** Scoped Values(506), Module Import Declarations(511), Compact Source Files(512), Flexible Constructor Bodies(513), Compact Object Headers(519). `[사실]`
> 3. **그중 Spring 코드에 실질적 이득이 있는 것은 두 개다.** `import module`(511)은 classpath 애플리케이션에서도 쓸 수 있어 import 블록이 줄고, flexible constructor bodies(513)는 super 호출 전 검증을 허용한다. 나머지 셋은 각각 "Spring이 아직 안 쓴다"(506), "Boot 앱 진입점으로는 못 쓴다"(512), "JVM 옵션 한 줄"(519)이다. `[사실]`/`[추론]`
> 4. **구조적 동시성은 JDK 25·26·27 세 릴리스 연속 프리뷰다.** 5차(505)→6차(525)→7차(533). ScopedValue는 정식인데 그 짝인 `StructuredTaskScope`가 프리뷰라, **"정식 기능만으로 구조적 동시성을 쓰는" 조합은 아직 없다.** `[사실]`
> 5. **Spring 쪽 위험은 언어 기능이 아니라 릴리스 노트에 있다.** Framework 7.1이 `RestTemplate`을 **forRemoval=true**로 표시했고, **5xx 응답이 이제 관측(observation) 오류로 기록**되어 `http.server.requests`의 `error` 태그가 바뀐다. 알림 룰이 조용히 깨지는 지점이다. `[사실]`
> 6. **그래서 올리는 순서는 "런타임 → 컴파일 옵션 → 알림" 순이다.** Java 25는 그대로 받고, JVM 플래그는 측정 후에, 알림·대시보드는 Spring 업그레이드와 같은 스프린트에 손봐야 한다. `[추론]`

표기 규칙: **[사실]** = 1차·공식 원문에 그대로 적힌 내용 · **[벤더 주장]** = 발표 주체가 스스로 밝힌 내용(독립 재현·문서 확인 못 함) · **[추론]** = 이 글의 해석 · **[미확인]** = 원문으로 확인하지 못한 것.

⚠️ 이 글은 2026-12-15에 OpenJDK JEP 문서들(505·506·511·512·513·519·534)과 JDK 25/26/27 프로젝트 페이지, Spring Boot 4.0/4.2 릴리스 노트·4.0 마이그레이션 가이드, Spring Framework 7.1 릴리스 노트·`RestTemplate` Javadoc, Boot 4.2 레퍼런스(시스템 요구사항·설정 프로퍼티)를 직접 읽고 쓴 것이다. **필자는 이 조합으로 코드를 빌드·실행해 보지 않았다** — 아래 "컴파일된다/안 된다"는 판정은 JEP 본문과 Javadoc에 적힌 규칙에서 나온 것이고, 실측 수치는 인용한 벤치마크 값 그대로다.

---

## 1. 지금 이 조합이 기본값인 이유 — 버전 지형

먼저 숫자부터 고정하자. 이 글이 "최신"이라고 부르는 것의 실체다.

| 항목 | 값 | 출처 |
| --- | --- | --- |
| JDK 25 GA | 2025-09-16, **LTS**(대부분 벤더) | OpenJDK JDK 25 페이지 |
| JDK 26 GA | 2026-03-17 | OpenJDK JDK 26 페이지 |
| JDK 27 GA | 2026-09-15 | OpenJDK JDK 27 페이지 |
| Spring Boot 4.2.0 GA | 2026-11-19 | GitHub Releases |
| 같은 날 배포된 패치 | 4.1.3, 4.0.10 | GitHub Releases |
| 3.5 라인 마지막 릴리스 | 3.5.16 (2026-06-25) | GitHub Releases |
| Boot 4.2 요구사항 | **Java 17 이상, Java 27까지 호환**, Spring Framework 7.1.0 이상 | Boot 4.2 레퍼런스 시스템 요구사항 |
| 빌드 도구 | Maven 3.6.3+, Gradle 8.14+ / 9.x | 같은 문서 |
| 서블릿 컨테이너 | Tomcat 11.0.x, Jetty 12.1.x (Servlet 6.1) | 같은 문서 |
| 네이티브 이미지 | GraalVM 25 이상 | 같은 문서 |

읽는 법이 두 가지다.

첫째, **"Java 25 + Boot 4.2"는 매트릭스의 가운데다.** Boot 4.2는 Java 17을 최소선으로 두고 Java 27까지 호환을 선언했다. Java 25가 LTS라는 점을 감안하면 "최신 LTS + 최신 마이너"라는 가장 무난한 조합이 성립한다. `[사실]`

둘째, **3.5 라인은 이미 지났다.** Boot의 지원 정책은 "마이너 버전은 최소 12개월"이다. 3.5.0이 2025년 5월에 나왔고 마지막 릴리스가 2026-06-25의 3.5.16이라는 두 사실을 겹치면, **3.5 라인의 OSS 지원은 2026년 여름에 끝난 것으로 계산된다.** `[사실]`(정책·릴리스 날짜) → `[추론]`(지원 종료 시점)

Boot 4.0이 묶어 온 의존성도 같이 봐야 한다. 서블릿 스택의 밑단이 통째로 올라갔다 — **Tomcat 11.0, Hibernate 7.2, HikariCP 7.0, Jackson 3.0, Jakarta Persistence 3.2, Jakarta Servlet 6.1**. `[사실]` Jackson 3는 패키지가 `com.fasterxml.jackson`에서 **`tools.jackson`으로** 바뀌었다. `[사실]` 이건 언어 기능이 아니라 이름 공간 변경이라, 컴파일은 되는데 런타임에 클래스가 안 잡히는 형태로 늦게 터진다.

---

## 2. Java 25에서 '정식'이 된 것 — Spring 코드에서 만나는 지점

JDK 25의 JEP는 18개인데, 그중 이 글에서 다루는 것은 **Spring 애플리케이션 코드에 실제로 닿는 다섯 개**다. 나머지는 GC·JFR·AOT·암호 API처럼 별도 주제다.

| JEP | 제목 | 상태 | Spring 접점 |
| --- | --- | --- | --- |
| 506 | Scoped Values | 정식 | 요청 컨텍스트 홀더와 같은 자리를 노리는 API. **Spring은 아직 안 쓴다** |
| 511 | Module Import Declarations | 정식 | import 블록 축약. classpath 코드에서도 사용 가능 |
| 512 | Compact Source Files and Instance Main Methods | 정식 | `void main()`, `IO.println`. **Boot 진입점으로는 부적합** |
| 513 | Flexible Constructor Bodies | 정식 | `super(...)` 앞 검증 코드. 도메인·예외 계층에서 바로 이득 |
| 519 | Compact Object Headers | 정식(제품 기능) | JVM 플래그 한 줄. JDK 27에서 기본값이 된다 |

### 2-1. Scoped Values (JEP 506) — 정식이 됐지만 Spring은 아직 안 쓴다

JEP 506은 JDK 25에서 확정됐다. API는 이렇게 생겼다. `[사실]`

```java
static final ScopedValue<UserInfo> USER = ScopedValue.newInstance();

ScopedValue.where(USER, userInfo).run(() -> {
    // 이 블록 안, 그리고 이 블록이 호출하는 모든 메서드에서 USER.get() 가능
    handleRequest();
});
```

ThreadLocal과 갈라지는 지점은 세 가지다. `set`이 없다는 것(한 번 쓰고 끝), 수명이 **블록 구조로** 정해진다는 것, 그리고 `StructuredTaskScope`로 만든 자식 스레드에 **복사 없이** 상속된다는 것. JEP 506의 non-goal에 "ThreadLocal을 없애거나 deprecate하지 않는다"가 명시돼 있다. `[사실]`

그런데 Spring 쪽에서 이 API는 아직 쓰이지 않는다. 확인 가능한 근거는 이렇다.

- Framework 7.1 릴리스 노트에도, Boot 4.2 릴리스 노트에도 ScopedValue 전환 항목이 없다. `[사실]`
- Spring Framework 메인테이너는 2025-10-29 이슈(#32837)에서 이렇게 적었다 — **"thread local과 scoped value 사이에는 호환·전환의 명확한 경로가 없다"**(micrometer `context-propagation` #419 연관). 같은 답변에서 `HandlerInterceptor` 계약은 "스코프로 감싸는 구조가 아니라서 영원히 지원하지 않을 것"이라고도 했다. `[사실]`(메인테이너 발언)
- 실제로 Spring의 컨텍스트 홀더는 여전히 ThreadLocal 계열이다. `RequestContextHolder`는 자식 스레드용 `InheritableThreadLocal`을 언급하고, `SecurityContextHolder`의 기본 전략은 `MODE_THREADLOCAL`이다. `[사실]`(각 Javadoc)

실무 판단은 이렇게 정리된다. `[추론]`

1. **앱 코드에서 ScopedValue를 도입할 이유가 지금은 없다.** 진짜 이득은 "프레임워크가 요청 컨텍스트를 ScopedValue로 넘겨줄 때" 나오는데, 그 프레임워크가 Spring이다.
2. **`ScopedValue` + `StructuredTaskScope` 조합은 아직 프로덕션이 아니다.** 뒤에서 보듯 STS는 프리뷰다.
3. 그래서 "Java 25로 올리면 ThreadLocal 문제가 해결된다"는 기대는 **틀렸다**. 가상 스레드에서 컨텍스트 전파가 필요하면 여전히 별도 장치(전용 데코레이터·전파 라이브러리)를 봐야 한다. 이 부분의 구체적 구성은 이 글에서 검증하지 않았다. `[미확인]`

### 2-2. Module Import Declarations (JEP 511) — classpath 코드에서도 된다

`import module M;`은 M이 export하는 패키지 전부와, M을 읽음으로써 읽히는 모듈들의 export 패키지까지 **on-demand로** 가져온다. JEP 본문이 직접 밝히는 두 수치가 유용하다. `[사실]`

- `import module java.base` = **54개의 on-demand 패키지 import**와 같은 효과
- `import module java.sql` = `java.sql.*` + `javax.sql.*` + `java.sql`의 간접 export까지

Spring 개발자에게 결정적인 문장은 이거다. **"`import module`은 그 소스 파일이 명시적 모듈의 정의 일부인지와 무관하게 쓸 수 있다."** `[사실]` 즉 Boot 애플리케이션처럼 **classpath 기반(unnamed module)인 코드에서도** `import module java.base;`가 동작한다. 모듈 시스템으로 프로젝트를 바꿀 필요가 없다.

함정은 이름 충돌이다. 모듈 단위 import는 패키지 여러 개를 한꺼번에 가져오므로 단순 이름이 겹칠 수 있고, **그 이름을 쓰는 순간 컴파일 오류**가 난다. JEP에 실린 세 가지 예가 그대로 실무 시나리오다. `[사실]`

| 조합 | 충돌하는 단순 이름 |
| --- | --- |
| `java.base` + `java.desktop` | `List` (`java.util.List` vs `java.awt.List`) |
| `java.base` + `java.desktop` | `Element` |
| `java.base` + `java.sql` | **`Date`** (`java.util.Date` vs `java.sql.Date`) |

해결책은 **더 구체적인 import로 가리는(shadow) 것**이다. 단일 타입 import가 가장 세고, 그다음이 on-demand(`import java.sql.*`), 가장 약한 것이 모듈 import다. 그래서 JEP는 import 그룹을 "모듈 → 패키지 → 단일 타입" 순으로 배치하라고 권한다. `[사실]`

JDBC를 쓰는 Spring 프로젝트라면 `import module java.base;`와 `import module java.sql;`를 같이 쓰는 순간 `Date` 충돌이 난다. 결국 `import java.sql.Date;`(또는 반대쪽)를 한 줄 남겨야 한다. `[추론]` 그 한 줄이면 import 블록이 20~30줄에서 3줄로 줄어드는 건 실질적 이득이다.

### 2-3. Compact Source Files (JEP 512) — Boot 앱에는 못 쓴다

JDK 25의 `main`은 이렇게 쓸 수 있다. `[사실]`

```java
void main() {
    IO.println("Hello, World!");
}
```

`public`도 `static`도 `String[] args`도 없다. `IO`는 `java.lang`으로 옮겨져 모든 소스 파일에 암묵 import된다. 실행은 `java Hello.java` 또는 `javac` 후 `java Hello`. 런처의 선택 규칙도 JEP에 명시돼 있다 — `String[]` 인자를 가진 `main`이 있으면 그것을, 없으면 인자 없는 `main`을 고르고, 인스턴스 `main`이면 **인자 없는 non-private 생성자로 객체를 만든 뒤** 호출한다. `[사실]`

Boot 애플리케이션 쪽은 다르다. compact source file이 만드는 암묵 클래스는 **`final` 톱레벨 클래스이고 unnamed package 소속**이며, 컴파일러가 붙이는 클래스 이름은 **구현 의존이라 소스에서 참조할 수 없다**. `[사실]` 실행 가능 jar는 빌드 플러그인이 Main-Class를 지정해 `java -jar`로 띄우는 구조이므로, 이름이 없고 참조도 안 되는 클래스를 진입점으로 삼을 수 없다. `[추론]`

결론: **compact source file은 스크립트·프로토타입용이고, Spring Boot 애플리케이션의 진입점 문법이 아니다.** "Java 25면 `void main()`으로 Spring 앱을 띄운다"는 기사가 보이면 그건 틀린 것이다. `[추론]`

### 2-4. Flexible Constructor Bodies (JEP 513) — `super()` 앞에서 검증한다

지금까지 생성자의 첫 문장은 `super(...)` 또는 `this(...)`여야 했다. JEP 513은 그 앞에 문장을 허용한다. 단, **만들어지는 중인 객체를 읽거나 그 메서드를 호출할 수는 없다** — 자기 필드 초기화와 안전한 계산은 허용된다. `[사실]`

JEP가 드는 예가 실무에서 그대로 마주치는 두 경우다.

```java
class Employee extends Person {
    Employee(String name, int age, String officeId) {
        // (1) super 호출 전에 검증 — 실패하면 super 호출 비용을 안 쓴다
        if (age < 18 || age > 67) {
            throw new IllegalArgumentException("employee age: " + age);
        }
        // (2) super 호출 전에 내 필드 초기화 —
        //     superclass 생성자가 override 메서드를 호출해도 null이 보이지 않는다
        this.officeId = officeId;
        super(name, age);
    }
}
```

(2)가 JEP의 핵심 논거다. superclass 생성자가 override된 메서드를 호출하면, 지금까지는 subclass 필드가 아직 `null`인 상태로 그 메서드가 실행됐다(JEP의 예제는 `Office: null`을 출력한다). `[사실]` 도메인 객체가 상속 계층을 갖는 Spring 코드라면 — 예: 공통 `BaseEntity`를 두고 하위에서 검증하는 구조 — 이 기능은 **업그레이드만으로 바로 쓸 수 있는 실질 이득**이다. `[추론]`

### 2-5. Compact Object Headers (JEP 519) — 25에서는 옵션, 27에서는 기본

JDK 24에서 실험 기능이던 compact object headers가 JDK 25에서 **제품 기능**이 됐다. `-XX:+UnlockExperimentalVMOptions` 없이 `-XX:+UseCompactObjectHeaders`만 주면 된다. 다만 **기본값은 아니다**(JEP 519의 non-goal). `[사실]`

성능 근거는 SPECjbb2015 기준 **힙 22% 감소, CPU 8% 감소**, GC 횟수 15% 감소(G1·Parallel 양쪽), 병렬 JSON 파서 10% 단축이다. `[벤더 주장]`(OpenJDK JEP에 실린 벤치마크 값 — 필자가 재현하지 않았다)

그리고 JDK 27에서 JEP 534가 이걸 **기본값**으로 만든다. 객체 헤더가 64비트 아키텍처에서 96비트 → 64비트로 줄어든다. `[사실]` 실무적으로 이건 두 가지를 뜻한다.

- **Java 25로 올릴 때**: 켜려면 JVM 옵션 한 줄. 컨테이너 메모리 limit을 힙 크기에 맞춰 잡아 뒀다면, 켠 뒤 **힙 사용량이 줄어 여유가 생기고** OOM 여유율 계산이 달라진다. `[추론]`
- **Java 27로 올릴 때**: 옵션 없이 자동 적용된다. 힙 사이징을 25 기준으로 굳혀 뒀다면 27에서 한 번 더 재측정해야 한다. `[추론]`

---

## 3. 아직 못 쓰는 것 — 프리뷰·인큐베이터·실험

JDK 25의 JEP 18개 중 **제목에 프리뷰·인큐베이터가 붙은 것만 네다섯 개**이고, 그것들은 프로덕션 코드에 넣을 수 없다. 세 릴리스(25·26·27)를 나란히 놓으면 상태가 얼마나 천천히 움직이는지 보인다.

| 기능 | JDK 25 | JDK 26 | JDK 27 |
| --- | --- | --- | --- |
| 구조적 동시성 | 505 **5차 프리뷰** | 525 **6차 프리뷰** | 533 **7차 프리뷰** |
| Primitive Types in Patterns | 507 3차 프리뷰 | 530 4차 프리뷰 | 532 5차 프리뷰 |
| Lazy Constants / Stable Values | 502 Stable Values 프리뷰 | 526 2차 프리뷰 | 531 3차 프리뷰 |
| PEM Encodings | 470 프리뷰 | 524 2차 프리뷰 | 538 3차 프리뷰 |
| Vector API | 508 10차 인큐베이터 | 529 11차 인큐베이터 | 537 12차 인큐베이터 |
| JFR 신규 | 509 CPU-Time(실험)·518 Cooperative Sampling·520 Method Timing | — | 536 In-Process Redaction |

출처: OpenJDK JDK 25·26·27 프로젝트 페이지의 JEP 목록. `[사실]`

### 3-1. `--enable-preview`가 프로덕션에서 안 되는 이유

프리뷰 API를 쓰려면 **컴파일과 실행 양쪽 모두** `--enable-preview`가 필요하고, 그렇게 만들어진 클래스 파일은 **같은 릴리스의 JDK에서만** 로드된다. 그래서 다음이 한꺼번에 걸린다. `[사실]`(플래그·클래스 파일 제약)

- CI는 `--enable-preview`로 빌드하고 운영 이미지는 플래그 없이 뜨면 기동 실패한다.
- 마이너 업그레이드(25.0.1 → 25.0.2)는 괜찮지만, 26으로 올리는 순간 프리뷰 API 시그니처가 바뀌어 재컴파일 없이는 못 쓴다. 실제로 STS API는 25에서 바뀌었다(아래).
- Lombok·애노테이션 프로세서·IDE 컴파일러가 프리뷰 문법을 못 따라오는 조합이 남아 있다. `[미확인]`(이번 검증 범위 밖)

**그래서 프리뷰 기능은 "Boot 4.2 + Java 25" 프로덕션 스택의 선택지가 아니다.** 실험 브랜치에서만 쓰고, 운영 의존성에 들어가지 않게 빌드 설정으로 분리해야 한다. `[추론]`

### 3-2. ScopedValue는 정식인데, 그 짝은 프리뷰다 — 그리고 문서 사이에 시차가 있다

JDK 25의 `StructuredTaskScope`는 **정적 팩토리 `open()` + `Joiner`** 구조로 바뀌었다. JEP 505는 "이제 public 생성자가 아니라 정적 팩토리로 열고, 인자 없는 `open()`이 일반적인 경우를 덮으며, 다른 정책은 `Joiner`로 준다"고 적는다. `[사실]`

그런데 정식이 된 JEP 506(Scoped Values)의 본문 예제는 아직 이 형태다.

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {   // JEP 506 본문 예제
    ...
}
```

JDK 25의 `StructuredTaskScope` Javadoc에는 `ShutdownOnFailure`·`ShutdownOnSuccess`가 없고 `open(Joiner)`·`Joiner` 팩토리만 있다. `[사실]`(Javadoc 확인) 즉 **JDK 25 기준으로 JEP 506 본문 예제는 그대로 컴파일되지 않는다.** `[추론]` 두 JEP가 같은 릴리스에 들어가면서 문서 갱신이 어긋난 사례이고, 실무적으로는 "블로그·교재의 ScopedValue 예제를 그대로 붙이면 왜 안 되는지"의 답이 된다.

이 시차가 실무에 주는 결론은 하나다. **ScopedValue의 진짜 값어치는 자식 스레드 상속인데, 그 상속을 보장하는 `StructuredTaskScope`가 프리뷰인 동안은 그 값어치를 프로덕션에서 못 쓴다.** JEP 506도 상속 메커니즘으로 `StructuredTaskScope.fork`를 지목한다. `[사실]` 그리고 `ForkJoinPool` 같은 기존 스레드 관리 클래스는 **ScopedValue 상속을 지원하지 않는다** — 자식이 부모 스코프를 벗어나기 전에 끝난다는 보장이 없기 때문이다. `[사실]`

---

## 4. Spring이 조용히 바꾼 것 — 알림이 안 울리는 변화 6개

언어 기능보다 위험한 건 Spring 쪽이다. 컴파일은 통과하고, 테스트도 대부분 통과하고, **운영 지표만 달라지는** 변화들이다. 모두 Framework 7.1 / Boot 4.2 릴리스 노트에 적힌 사실이다.

### 4-1. `RestTemplate`은 이제 `forRemoval=true`다

Spring Framework 7.1의 `RestTemplate` Javadoc은 `@Deprecated(since="7.1", forRemoval=true)`다. `[사실]` 경로는 이렇다.

| 시점 | 상태 |
| --- | --- |
| 2025-09-30 | Spring 공식 블로그가 "`RestTemplate`을 deprecate한다"고 **선언** (Road to GA 시리즈). 다만 이때 `RestTemplate`은 아직 `@Deprecated`가 아니었다 `[사실]` |
| Framework 7.0 | 7.0.x Javadoc에 `@Deprecated` 없음. API 버저닝·`HttpMessageConverters`·HTTP Interface 그룹·`RestTestClient`는 `RestClient` 계열에만 들어갔다 `[사실]` |
| Framework 7.1 | `@Deprecated(since="7.1", forRemoval=true)`. Boot 4.2가 지원 인프라까지 deprecate `[사실]` |

Boot 4.2가 deprecate한 목록이 구체적이다 — `RestTemplateAutoConfiguration`, `RestTemplateObservationAutoConfiguration`, `RestTemplateBuilder`, `RestTemplateBuilderConfigurer`, `RestTemplateCustomizer`, `TestRestTemplate`. `[사실]` 대응은 `RestClient.Builder`, `RestClientCustomizer`, `@AutoConfigureRestTestClient`가 받는 `RestTestClient`다. `[사실]`

왜 이게 실무에서 급한가. deprecate 이유 자체가 "신규 기능을 `RestTemplate`에 넣을 수 없다"이기 때문이다. 블로그가 든 이유는 (1) 오버로드가 넘치는 template API, (2) API 버저닝 미지원, (3) `ListenableFuture` 기반 비동기, (4) SSE 같은 스트리밍 부적합이다. `[사실]` 즉 **API 버전 관리나 SSE가 필요해지는 순간 `RestTemplate`에는 답이 없다.** 그리고 Boot 4.0은 HTTP 클라이언트 스타터를 `spring-boot-starter-restclient`(blocking)와 `spring-boot-starter-webclient`(reactive)로 분리했다. `[사실]` "웹 서버인데 HTTP 클라이언트도 쓴다"는 상황을 의존성 선언만으로 표현하라는 방향이다.

### 4-2. 5xx가 이제 관측 오류로 기록된다 — 알림 룰을 봐야 한다

Framework 7.1의 breaking change 중 가장 조용한 것. `ResponseEntityExceptionHandler`, `ResponseStatusExceptionResolver`, `DefaultHandlerExceptionResolver`가 5xx로 변환한 예외가 **HTTP server observation의 error로 기록**된다. `[사실]` 결과는 이렇다.

- `http.server.requests` 메트릭의 `error` 키가 `none`이 아니라 **예외 이름**이 된다. `[사실]`
- trace의 server span이 **실패로 표시**되고 예외를 실어 보낸다. `[사실]`
- 4xx는 기록되지 않는다. `[사실]`

즉 "`error` 태그가 `none`이 아닌 것"을 실패로 세는 대시보드나 알림이 있었다면, **업그레이드하는 순간 서버 오류 건수가 튄다.** 해당 요청은 원래부터 `outcome=SERVER_ERROR`로 집계되고 있었고, 이제 예외까지 붙는 것이다. 되돌리려면 특정 예외를 무시하는 `ObservationConvention`을 넣어야 한다. `[사실]` 이 항목은 **업그레이드 커밋과 같은 스프린트에 알림 룰 검토를 넣어야 하는** 대표 사례다. `[추론]`

### 4-3. `ProblemDetail.instance`는 더 이상 자동으로 채워지지 않는다

이전에는 요청 경로가 `instance`에 들어갔다. RFC 9457에서 `instance`는 "문제가 발생한 특정 발생 건을 가리키는 URI 식별자"라, 평범한 요청 경로는 그 정의를 만족하지 않는다. 그래서 7.1은 자동 설정을 멈췄다. `[사실]` 클라이언트가 `instance`를 읽어 화면에 표시하거나 로그 상관키로 쓰고 있었다면, 이제 비어 있다. 직접 설정하거나 `ErrorResponse.Interceptor`로 채워야 한다. `[사실]`

### 4-4. 서버 애플리케이션에서 JAXB 컨버터 자동 감지가 빠졌다

`jakarta.xml.bind:jakarta.xml.bind-api`가 클래스패스에 흔히 깔려 있고, 그 때문에 `HttpMessageConverters`가 XML 컨버터를 자동 감지해 **XML을 안 쓰는 애플리케이션에서도 CPU를 먹고 있었다**. 7.1은 **서버 애플리케이션에서 JAXB 컨버터 자동 감지를 끊었다**(`RestTemplate`·`RestClient`는 여전히 감지 — 클라이언트 쪽은 부담이 작다). `[사실]` 되살리는 방법도 릴리스 노트에 있다 — `WebMvcConfigurer#configureMessageConverters(HttpMessageConverters.ServerBuilder)`에서 `withXmlConverter(...)`. `[사실]`

실무적으로는 "XML 응답을 내려주던 API가 갑자기 406/500"으로 나타난다. `[추론]`

### 4-5. `0` 타임아웃은 '무한대'로 통일됐다

7.1은 connect·read·block 타임아웃에서 **`0`을 일관되게 "타임아웃 없음"으로** 처리하고, **음수와 1ms 미만 값은 거부**한다. 이전에는 같은 `0`이 팩토리마다 다르게 동작했다 — `ReactorClientHttpRequestFactory`는 read 타임아웃 `0`을 거부했고, `JettyClientHttpRequestFactory`는 `Duration.ZERO`에서 모든 요청을 실패시켰다. `[사실]`

관련해서 Boot 4.2의 프로퍼티 이름도 확인해 두자. HTTP 클라이언트 전역 설정은 `spring.http.clients.connect-timeout`, `spring.http.clients.read-timeout`, `spring.http.clients.imperative.factory`, `spring.http.clients.redirects`, `spring.http.clients.ssl.bundle`, 그리고 HTTP Service Client 정의는 `spring.http.serviceclient.*`다. `[사실]`(Boot 4.2 설정 프로퍼티 부록)

부수적으로 같은 릴리스에서 `RestClient.Builder#configureMessageConverters`의 의미도 바뀌었다. 이전에는 호출하는 순간 기본 컨버터 자동 등록이 꺼졌는데(직접 등록한 것만 남음), 7.1부터는 **항상 기본 컨버터에서 출발**한다. 최소 구성이 필요하면 `disableDefaults()`를 명시해야 한다. `[사실]`

### 4-6. Boot 4.2 배포 함정 — forwarded headers와 빌드팩

운영 배포에서 바로 물리는 두 가지.

**(1) forwarded headers 통합.** 설정이 `server.request.header.forwarded.*`로 모였고 `server.forward-headers-strategy`는 deprecate됐다. **둘 다 설정하면 기동이 실패한다.** `[사실]` 그리고 동작이 바뀐 지점이 셋이다. `[사실]`

- Framework 7.1부터 `ForwardedHeaderFilter`/`ForwardedHeaderTransformer`는 표준 `Forwarded` 헤더와 `X-Forwarded-*` 중 **하나를 골라야 한다.** Boot 기본값은 `X-Forwarded-*`이고, RFC 7239를 쓰려면 `server.request.header.forwarded.naming=rfc-7239`.
- **`X-Forwarded-Prefix`는 기본적으로 무시된다.** 프록시가 이 헤더로 context path를 넘기고 있었다면 `use-prefix: true`를 켜야 한다.
- 그런데 **Tomcat은 `rfc-7239`도 `use-prefix`도 지원하지 않는다**(Jetty는 `use-prefix` 미지원). 이 경우 `framework` 전략으로 내려가야 한다.

**(2) 빌드팩 기본 빌더 교체 + Spring Cloud Bindings 비호환.** Maven/Gradle 플러그인의 기본 빌더가 `paketobuildpacks/builder-noble-java-tiny`에서 **`paketobuildpacks/ubuntu-resolute-builder`**로 바뀌어 이미지 베이스가 Ubuntu 24.04 → 26.04가 된다. `[사실]` 더 급한 건, Paketo Spring Boot 빌드팩이 자동으로 켜는 **Spring Cloud Bindings가 Boot 4.2와 호환되지 않아** `org.springframework.boot.env.EnvironmentPostProcessor` 클래스를 못 찾고 기동에 실패한다는 점이다. 임시 조치는 빌드 시 `BP_SPRING_CLOUD_BINDINGS_DISABLED=true`. `[사실]`

"코드는 멀쩡한데 이미지가 안 뜬다"의 전형이고, 릴리스 노트의 한 줄을 안 읽으면 반나절을 쓴다. `[추론]`

### 4-7. (참고) Boot 4.0에서 이미 바뀐 것들

4.2로 오는 길에 이미 지나온 변경도 한 번에 봐 두는 게 좋다. 모두 4.0 마이그레이션 가이드에 있는 사실이다. `[사실]`

| 항목 | 변경 |
| --- | --- |
| 모듈화 | 모든 모듈 `spring-boot-<tech>`, 스타터 `spring-boot-starter-<tech>`, 테스트 모듈 `spring-boot-<tech>-test` |
| Undertow | Servlet 6.1 미호환 → **지원 제거** |
| 각인 실행 스크립트 | "fully executable jar" 지원 제거 (`java -jar`는 그대로) |
| Spock 통합 | Groovy 5 미지원으로 제거 |
| 프로퍼티 이전 | `spring-boot-properties-migrator`를 임시 의존성으로 추가해 진단 |
| 테스트 스타터 | `spring-security-test`의 `@WithMockUser` 등은 `spring-boot-starter-security-test` 필요 |

Boot 4.0의 신기능 중 실무 체감이 큰 것은 **HTTP Service Client 자동 구성**(`@HttpExchange` 인터페이스에 구현 자동 생성)과 **API Versioning 자동 구성**(`spring.mvc.apiversion.*`)이다. `[사실]` 둘 다 `RestClient` 계열에서만 자연스럽게 동작한다 — `RestTemplate`을 쓰는 한 이 기능들을 못 쓴다. `[추론]`

---

## 5. 올리기 전 체크리스트

| # | 확인 | 근거 |
| --- | --- | --- |
| 1 | 3.5.x 최신(3.5.16)에서 먼저 빌드되는지 | 4.0 마이그레이션 가이드의 1단계 |
| 2 | `spring-boot-properties-migrator`를 임시로 넣고 기동 로그 확인 | 4.0 가이드 |
| 3 | 3.x에서 deprecate된 API 호출 제거 (4.0/4.2에서 삭제됨) | 4.0·4.2 릴리스 노트 |
| 4 | `RestTemplate`·`TestRestTemplate` 사용처 목록화 → `RestClient`·`RestTestClient` | 7.1 Javadoc `forRemoval=true`, Boot 4.2 노트 |
| 5 | `http.server.requests`의 `error` 태그를 쓰는 알림·대시보드 점검 | 7.1 breaking change |
| 6 | XML 응답 API가 있는지 (JAXB 컨버터 자동 감지 중단) | 7.1 breaking change |
| 7 | `ProblemDetail.instance` 소비처 확인 | 7.1 breaking change |
| 8 | HTTP 클라이언트 타임아웃에 `0`·음수·서브ms가 들어가는지 | 7.1 breaking change |
| 9 | `server.forward-headers-strategy`와 `server.request.header.forwarded.*` 동시 설정 여부 | Boot 4.2 노트 |
| 10 | 컨테이너 이미지 빌드가 Paketo 기본 빌더를 쓰는지, Cloud Bindings 끄기 | Boot 4.2 노트 |
| 11 | JDK 25로 빌드·실행 (`--release 25`), 프리뷰 미사용 확인 | JEP 505/507/502/470 |
| 12 | `-XX:+UseCompactObjectHeaders` 켤지 — 켜면 힙 사용량 재측정 | JEP 519 (27에서는 기본) |
| 13 | `spring.threads.virtual.enabled` (기본 false) 유지 여부 결정 | Boot 4.2 설정 프로퍼티 부록 |

13번은 따로 강조할 만하다. Boot 4.2에서도 이 프로퍼티는 **기본 `false`**다. `[사실]` 즉 Java 25로 올린다고 가상 스레드가 자동으로 켜지지 않는다. "Java 25 + Boot 4.2 = 가상 스레드"라는 등식은 성립하지 않고, 켜는 순간 커넥션 풀·ThreadLocal·pinning 가정을 다시 봐야 한다. `[추론]`

---

## 6. 마무리

정리하면 세 문장이다.

첫째, **2026년 12월의 "자바 + 스프링" 조합은 이미 Java 25 LTS × Boot 4.2.0으로 수렴했다.** Boot 4.2는 Java 17~27을 지원하므로 Java 25는 안전한 중간값이고, 위험은 런타임이 아니라 Spring의 breaking change 목록에 있다. `[사실]`/`[추론]`

둘째, **Java 25의 언어 기능은 "지금 쓸 수 있는 것"과 "정식이지만 짝이 없는 것"으로 갈린다.** `import module`과 flexible constructor bodies는 바로 쓸 수 있고, ScopedValue는 정식이지만 그 값을 끌어내는 구조적 동시성이 5·6·7차 프리뷰로 남아 있다. `[사실]`

셋째, **가장 조용한 위험은 관측 지표다.** 5xx가 observation error로 기록되기 시작하면 코드는 그대로인데 알림이 울린다. 업그레이드 PR에 알림 룰 검토를 같이 넣는 것이 이 조합을 안전하게 넘기는 방법이다. `[추론]`

JDK 27이 나온 지 석 달이 지났고 compact object headers는 27에서 기본값이 된다. 다음 글이 "25 → 27 힙 재측정"이 될지, "구조적 동시성이 8차 프리뷰에서 정식이 되는지"가 될지는 OpenJDK 일정이 정할 것이다.

---

## References

1. OpenJDK. "JDK 25." 2025-09-16 GA, LTS. <https://openjdk.org/projects/jdk/25/> — JEP 18개 목록·일정
2. OpenJDK. "JDK 26." 2026-03-17 GA. <https://openjdk.org/projects/jdk/26/> — 500·504·516·517·522·524·525·526·529·530
3. OpenJDK. "JDK 27." 2026-09-15 GA. <https://openjdk.org/projects/jdk/27/> — 523·527·531·532·533·534·536·537·538
4. A. Haley, A. Dinn. "JEP 506: Scoped Values." JDK 25, Closed/Delivered. <https://openjdk.org/jeps/506> — `ScopedValue.where(...).run(...)`, `orElse` null 금지, non-goal, STS 상속
5. J. Laskey, G. Bierman. "JEP 511: Module Import Declarations." JDK 25. <https://openjdk.org/jeps/511> — 54개 패키지, classpath 사용 가능, 모호성 해소 규칙
6. R. Pressler, J. Laskey, G. Bierman. "JEP 512: Compact Source Files and Instance Main Methods." JDK 25. <https://openjdk.org/jeps/512> — 암묵 클래스는 unnamed package의 final 톱레벨, `IO` 클래스, 런처 선택 규칙
7. A. Cobbs, G. Bierman. "JEP 513: Flexible Constructor Bodies." JDK 25. <https://openjdk.org/jeps/513> — `super()` 앞 문장, `Office: null` 예제
8. R. Kennke. "JEP 519: Compact Object Headers." JDK 25. <https://openjdk.org/jeps/519> — 실험→제품 기능, 기본값 아님, SPECjbb2015 수치
9. R. Kennke. "JEP 534: Compact Object Headers by Default." JDK 27. <https://openjdk.org/jeps/534> — 96→64비트, 기본값 전환
10. A. Bateman, V. Klang, R. Pressler. "JEP 505: Structured Concurrency (Fifth Preview)." JDK 25. <https://openjdk.org/jeps/505> — `open()` 팩토리 + `Joiner` 전환
11. Oracle. "StructuredTaskScope (Java SE 25 API)." <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/StructuredTaskScope.html> — `open(Joiner)`, `Joiner`, `ShutdownOnFailure` 부재
12. Spring. "System Requirements." Spring Boot 4.2 레퍼런스. <https://docs.spring.io/spring-boot/system-requirements.html> — Java 17~27, Framework 7.1+, Gradle, Tomcat/Jetty, GraalVM
13. Spring. "Spring Boot 4.2 Release Notes." GitHub Wiki, 2026-11-20 갱신. <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes> — RestTemplate 인프라 deprecate, forwarded headers, Tomcat 프로퍼티 이동, Buildpacks, Cloud Bindings
14. Spring. "Spring Boot 4.0 Release Notes." GitHub Wiki. <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes> — HTTP Service Client, API Versioning, 의존성 목록(Tomcat 11.0·HikariCP 7.0·Jackson 3.0·Hibernate 7.2)
15. Spring. "Spring Boot 4.0 Migration Guide." GitHub Wiki, 2026-12-10 갱신. <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide> — 모듈·스타터 명명 규칙, Undertow 제거, properties migrator
16. Spring. "Spring Framework 7.1 Release Notes." GitHub Wiki, 2026-12-10 갱신. <https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes> — 5xx observation, ProblemDetail, JAXB 감지, multipart 한도, 0 타임아웃, RestClient.Builder 기본 컨버터
17. Spring. "RestTemplate (Spring Framework 7.1.x API)." <https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/web/client/RestTemplate.html> — `@Deprecated(since="7.1", forRemoval=true)`. 같은 클래스의 7.0.x Javadoc(<https://docs.spring.io/spring-framework/docs/7.0.x/javadoc-api/org/springframework/web/client/RestTemplate.html>)에는 `@Deprecated`가 없음 — 대조 확인
18. B. Clozel. "The state of HTTP clients in Spring." Spring Blog, 2025-09-30. <https://spring.io/blog/2025/09/30/the-state-of-http-clients-in-spring> — RestTemplate deprecate 선언과 이유, RestClient 계열 신기능, `spring-boot-starter-restclient`/`webclient`
19. Spring. "Spring Boot 4.2 — Application Properties." <https://docs.spring.io/spring-boot/4.2/appendix/application-properties/index.html> — `spring.threads.virtual.enabled`(false), `spring.http.clients.*`
20. FasterXML. "Jackson Release 3.0." GitHub Wiki. <https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.0> — `com.fasterxml.jackson` → `tools.jackson`
21. Spring. "Spring Boot — Supported Versions." GitHub Wiki. <https://github.com/spring-projects/spring-boot/wiki/Supported-Versions> — 메이저 3년·마이너 12개월 지원 정책
22. GitHub. `spring-projects/spring-boot` Releases API — v4.2.0·v4.1.3·v4.0.10 (2026-11-19), v3.5.16 (2026-06-25). <https://github.com/spring-projects/spring-boot/releases>
23. Spring. "Have HandlerInterceptor being ScopedValue friendly #32837." GitHub Issue, 2024-05-16 개설, 메인테이너 답변 2025-10-29. <https://github.com/spring-projects/spring-framework/issues/32837> — "thread local과 scoped value 사이 전환 경로 없음"
24. Spring. "RequestContextHolder (7.1.x API)." <https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/web/context/request/RequestContextHolder.html> — 자식 스레드용 `InheritableThreadLocal`
25. Spring Security. "SecurityContextHolder (API)." <https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/core/context/SecurityContextHolder.html> — 기본 전략 `MODE_THREADLOCAL`
