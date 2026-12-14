---
layout: post
title: "Spring Batch 6.1 실무 지도 — resourceless가 기본값이 된 6.x에서 저장소·스킵·재시작·확장을 다시 고르는 법"
date: 2026-12-15 01:10:00 +0900
categories: [backend, batch]
tags: [spring-batch, spring-batch-6, spring-boot-4, job-repository, metadata, chunk, tasklet, skip, retry, restart, partitioning, local-chunking, observability, micrometer, migration]
---

> **요약.** 2026년 12월 현재 Spring Batch의 기준선은 **6.1.0**(2026-11-19 GA)이고, Spring Boot 4.2.0이 이 버전을 그대로 물고 온다. 그런데 6.x는 "5.x에 새 기능이 붙은 판"이 아니라 **인프라 기본값과 실패 처리의 의미가 바뀐 판**이다. 여섯 줄로 정리하면 이렇다.
>
> 1. **기본 저장소가 resourceless로 뒤집혔다.** `@EnableBatchProcessing`/`DefaultBatchConfiguration`만 쓰면 메타데이터를 저장하지 않는 `ResourcelessJobRepository`가 온다. 재시작·ExecutionContext 공유·파티셔닝이 필요하면 `@EnableJdbcJobRepository`를 **명시**해야 한다. `[사실]`
> 2. **`@EnableBatchProcessing`은 더 이상 "JDBC 배치 인프라"가 아니다.** 저장소는 `@EnableJdbcJobRepository`·`@EnableMongoJobRepository`로 분리됐고, Boot의 자동 구성은 이 애노테이션이 붙으면 **통째로 물러난다**(스키마 초기화까지). `[사실]`
> 3. **재시도(retry)의 단위와 위치가 바뀌었다.** 6.0의 새 청크 모델은 실패한 호출을 **같은 트랜잭션 안에서 제자리 재시도**하고, `retryLimit(3)`은 "3회 재시도(총 4회 시도)"를 뜻한다. 5.x의 "총 3회 시도"와 정반대 방향이다. `[사실]`
> 4. **DB가 트랜잭션을 죽이는 실패는 retry로 못 살린다.** JPA flush 실패나 PostgreSQL의 aborted transaction은 skip으로 내려야 한다. retry는 "부작용이 없는 실패"에만 쓴다. `[사실]`
> 5. **리스너 예외는 더 이상 skip/retry 대상이 아니다.** 6.x에서 리스너 예외는 `FatalStepExecutionException`으로 스텝을 즉시 실패시킨다. 그리고 `afterChunk`는 커밋 **전**에 불린다. `[사실]`
> 6. **운영 지표는 기본으로 꺼져 있다.** `ObservationRegistry` 빈이 없으면 `spring.batch.*` 지표가 하나도 안 나온다(6.0에서 전역 레지스트리 사용이 제거됐다). `[사실]`

표기 규칙: **[사실]** = 1차·공식 원문에 그대로 적힌 내용 · **[벤더 주장]** = 발표 주체가 스스로 밝힌 내용(독립 재현 못 함) · **[추론]** = 이 글의 해석 · **[미확인]** = 원문으로 확인하지 못한 것.

⚠️ 이 글은 2026-12-15에 Spring Batch 6.1 레퍼런스(6.1.0), 6.0 마이그레이션 가이드, 6.1.0 릴리스 노트, Spring Boot 4.2.0 BOM·자동구성 소스·레퍼런스 문서를 직접 읽고 썼다. **필자는 이 코드를 빌드·실행해 보지 않았다**(작업 환경에 JDK가 없었다). 그래서 아래 코드는 컴파일·실행으로 검증한 것이 아니라 문서의 API 서명과 예제를 옮긴 것이고, "이렇게 동작한다"는 판정은 문서 본문에 적힌 규칙에서 나온 것이다. 실측 수치는 하나도 싣지 않았다.

---

## 1. 숫자부터 고정하자 — 2026년 12월의 버전 지형

| 항목 | 값 | 출처 |
| --- | --- | --- |
| Spring Batch **6.1.0 GA** | 2026-11-19 | GitHub Releases |
| Spring Boot **4.2.0 GA** | 2026-11-19 (같은 날) | GitHub Releases |
| Boot 4.2.0이 관리하는 Spring Batch | **6.1.0** (`spring-batch.version`) | `spring-boot-dependencies-4.2.0.pom` |
| 6.0 라인의 최근 패치 | 6.0.6 (2026-10-22) | GitHub Releases |
| 5.2 라인의 최근 릴리스 | 5.2.6 (2026-06-10) | GitHub Releases |
| 최소 Java | **17+** (6.0에서 최소 버전을 올리지 않았다) | 6.0 마이그레이션 가이드, README |

6.1의 의존성 상향도 함께 봐야 한다. `[사실]`

| 의존성 | 6.1 기준 |
| --- | --- |
| Spring Framework | 7.1 |
| Spring Integration | 7.2 |
| Spring Data | 2026.1.0 |
| Spring LDAP / AMQP / Kafka | 4.1 / 4.2 / 4.2 |
| Micrometer | 1.18 |

Boot 4.2.0의 BOM에서 실제로 확인한 값은 Framework 7.1.0, Micrometer 1.18.0, Spring Batch 6.1.0이다. 즉 **Boot 4.2를 쓰면 Batch 6.1이 자동으로 따라온다.** 반대로 Boot 3.x에 Batch 6.1을 얹는 조합은 성립하지 않는다 — 6.1이 Framework 7.1을 요구하기 때문이다. `[사실]`(의존성 선언) → `[추론]`(조합 불가)

한 가지 더. 6.1.0 릴리스 노트는 첫 줄에 **"이 릴리스는 몇 가지 사소한 breaking change를 도입한다"**고 스스로 적는다. `[사실]` 패치 릴리스가 아니라 마이너이므로, 6.0 → 6.1에도 컴파일이 깨지는 지점이 있다(아래 3장).

---

## 2. 6.x가 조용히 바꾼 것 — 마이그레이션 표

5.x 경험이 있는 사람이 가장 먼저 확인해야 할 항목만 모았다. 전부 1차 문서에 근거가 있다.

| # | 바뀐 것 | 5.x | 6.x | 근거 |
| --- | --- | --- | --- | --- |
| 1 | 기본 JobRepository | `@EnableBatchProcessing`이 JDBC 인프라를 만들었다 | **resourceless가 기본**, JDBC는 `@EnableJdbcJobRepository` | Configuring a JobRepository |
| 2 | `JobExplorer` 빈 | 별도 빈으로 구성 | `JobRepository`가 `JobExplorer`를 상속 → 빈 불필요(구 API deprecated) | 6.0 마이그레이션 가이드 |
| 3 | `JobLauncher` | 런처 빈 주입 | `JobOperator`가 `JobLauncher`를 상속 → `JobLauncher` deprecated | 같은 문서 |
| 4 | `JobOperator` 서명 | `start(String jobName, Properties)` · `restart(long executionId)` | **`start(Job, JobParameters)` · `restart(JobExecution)`** — ID 기반 메서드는 `forRemoval=true`로 deprecated | JobOperator 6.1 Javadoc |
| 5 | 트랜잭션 매니저 | 스텝·`JobOperatorFactoryBean`에 필수 | **선택**(없으면 resourceless 트랜잭션 매니저) | 마이그레이션 가이드 |
| 6 | 청크 모델 | `chunk(size, txManager)` | `chunk(size).transactionManager(tx)` — 새 구현, 구 메서드는 deprecated | 마이그레이션 가이드 |
| 7 | 리스너 예외 | `StepListenerFailedException`으로 감싸 skip/retry 가능 | **fatal** — `FatalStepExecutionException`, 정책 미적용 | 마이그레이션 가이드 |
| 8 | `ChunkListener` 콜백 | `afterChunk`은 커밋 **후** | 세 콜백 모두 청크 트랜잭션 **안** | 마이그레이션 가이드 |
| 9 | `retryLimit` 의미 | 시도 횟수(3 = 3회 시도) | **재시도 횟수(3 = 4회 시도)** | 마이그레이션 가이드 |
| 10 | `JobParameter` | 이름이 `JobParameters` 맵의 키 | **record**, 이름을 스스로 가진다 → 직렬화 형식 변경 | 마이그레이션 가이드 |
| 11 | v5 인스턴스 재시작 | — | **불가**(파라미터 직렬화가 다르다). 이관 전에 성공시키거나 포기해야 한다 | 마이그레이션 가이드 |
| 12 | 메타데이터 시퀀스 | `BATCH_JOB_SEQ` | **`BATCH_JOB_INSTANCE_SEQ`** (마이그레이션 스크립트 제공) | 마이그레이션 가이드 |
| 13 | 패키지 | `org.springframework.batch.item.*` 등 | `org.springframework.batch.infrastructure.*`로 이동, `Job`·`JobExecution`은 `org.springframework.batch.core.job`, 리스너는 `...core.listener` | 마이그레이션 가이드 `Moved APIs` |
| 14 | 관측 | Micrometer 전역 레지스트리 사용 | **`ObservationRegistry` 빈 필수**(전역 사용 제거) | 마이그레이션 가이드, Micrometer support |
| 15 | JSON | Jackson 2 | **Jackson 3** (`Jackson2ExecutionContextStringSerializer`는 deprecated) | 마이그레이션 가이드 |
| 16 | 테스트 유틸 | `JobLauncherTestUtils` | **`JobOperatorTestUtils`**, JUnit 4 미지원 | Unit Testing, 마이그레이션 가이드 |

13번은 실제로 컴파일 오류를 대량으로 만든다. 마이그레이션 가이드의 `Moved APIs` 항목이 근거이고, 6.1 API 문서에서 클래스의 실제 위치를 확인하면 이렇게 되어 있다. `[사실]`

```
// 6.0 이전 (spring-batch-infrastructure 모듈)
org.springframework.batch.item.file.FlatFileItemReader

// 6.x — spring-batch-infrastructure API 전체가 infrastructure 하위로 이동
org.springframework.batch.infrastructure.item.file.FlatFileItemReader
```

> **패키지 이동은 IDE의 "organize imports"로 끝나지 않는다.** `Job`·`JobExecution`·`JobParameters`처럼 이름이 흔한 타입이 패키지를 옮겼기 때문에, import를 자동 정리하면 `java.util`이나 다른 라이브러리의 동명 타입을 잡을 수 있다. 마이그레이션 가이드의 `Moved APIs` 목록을 먼저 읽고 import를 **수동으로** 고치는 편이 빠르다. `[추론]`

---

## 3. Spring Boot 4.2에서의 배선 — 자동 구성이 하는 일과, 하지 않는 일

Boot 4는 배치 자동 구성을 모듈로 쪼갰다. `[사실]`(Boot 저장소 구조)

| 모듈 | 역할 |
| --- | --- |
| `spring-boot-batch` | 배치 공통 자동 구성(인메모리 저장소 기본값) |
| `spring-boot-batch-jdbc` | DataSource가 있을 때 JDBC 저장소 |
| `spring-boot-batch-data-mongodb` | MongoDB 저장소 |

`spring-boot-starter-batch` 4.2.0은 `spring-boot-batch`를 끌어온다. 자동 구성의 조건은 소스에서 직접 확인했다. `[사실]`

```java
// BatchJdbcAutoConfiguration (요약)
@ConditionalOnBean({ DataSource.class, PlatformTransactionManager.class })
@ConditionalOnMissingBean(value = DefaultBatchConfiguration.class, annotation = EnableBatchProcessing.class)
static class SpringBootBatchJdbcConfiguration extends JdbcDefaultBatchConfiguration { … }
```

읽어야 할 지점이 세 개다.

첫째, **DataSource가 있고 `PlatformTransactionManager`가 있으면 JDBC 저장소**가 선택된다. 둘째, 없으면 `BatchAutoConfiguration`이 `DefaultBatchConfiguration`을 상속해 **resourceless 저장소**로 떨어진다. 셋째, 두 자동 구성 모두 **`@EnableBatchProcessing`이 붙어 있으면 물러난다.** `[사실]`

그래서 Boot 4.2에서 자주 나오는 사고가 이것이다. `[추론]`

> "Boot에서 저장소 설정을 바꾸려고 `@EnableBatchProcessing`을 붙였다 → JDBC 저장소와 스키마 초기화가 사라지고 resourceless로 떨어졌다 → 재시작이 안 되고 `BATCH_*` 테이블이 비어 있다."

Boot 문서도 같은 말을 명시한다 — `@EnableBatchProcessing`(또는 `DefaultBatchConfiguration` 상속)을 추가하면 **자동 구성이 물러나고, JDBC·MongoDB 스키마 초기화도 함께 꺼진다**. `[사실]` 저장소 속성을 바꾸고 싶으면 애노테이션이 아니라 **프로퍼티**로 해야 한다.

| 프로퍼티 | 기본값 | 의미 |
| --- | --- | --- |
| `spring.batch.job.enabled` | `true` | 기동 시 Job 실행. Job 빈이 여러 개면 `spring.batch.job.name` 필수 |
| `spring.batch.job.name` | — | 기동 시 실행할 Job 이름 |
| `spring.batch.jdbc.initialize-schema` | **`embedded`** | H2 같은 임베디드 DB에서만 스키마 자동 생성. MySQL·PostgreSQL이면 직접 만들어야 한다 |
| `spring.batch.jdbc.table-prefix` | `BATCH_` | 메타데이터 테이블 접두사 |
| `spring.batch.jdbc.database-type` | DataSource에서 감지 | AOT·AOT 캐시처럼 기동 시 DB 접속이 없어야 할 때 명시 |
| `spring.batch.jdbc.isolation-level-for-create` | (미설정) | JobInstance 생성 시 격리 수준 |
| `spring.batch.data.mongodb.schema.initialize` | `false` | Mongo 컬렉션·인덱스 초기화 |

`spring.batch.jdbc.initialize-schema`의 기본값이 `embedded`라는 점은 운영에서 자주 걸린다. **컨테이너에 띄운 PostgreSQL은 embedded가 아니므로 테이블이 안 생긴다.** 스키마 스크립트를 Flyway·Liquibase에 넣거나 `initialize-schema: always`를 쓰되, 후자는 다중 인스턴스에서 동시 실행 시 경쟁을 만든다. `[사실]`(기본값) → `[추론]`(선택)

최소 구성은 이렇게 된다. 아래는 문서의 API 서명에 맞춰 옮긴 것이고, 실행으로 검증하지 않았다.

```yaml
# application.yml
spring:
  batch:
    job:
      enabled: false        # 스케줄러가 JobOperator로 띄운다면 기동 실행은 끈다
    jdbc:
      initialize-schema: never   # 스키마는 Flyway가 관리
```

```java
@Configuration
class ExpireNotificationJobConfig {

    @Bean
    Job expireNotificationJob(JobRepository jobRepository, Step notifyStep) {
        return new JobBuilder("expireNotificationJob", jobRepository)
                .start(notifyStep)
                .preventRestart()                 // 만료 알림은 재실행 개념이 없다
                .build();
    }

    @Bean
    Step notifyStep(JobRepository jobRepository) {
        return new StepBuilder("notifyStep", jobRepository)
                .tasklet((contribution, chunkContext) -> {
                    // 만료 예정 이용권 조회 → 알림 발송 (자체 페이징)
                    return RepeatStatus.FINISHED;
                })
                .build();
    }
}
```

주목할 점 하나. 6.x에서는 **`.tasklet(...)`에 트랜잭션 매니저를 넘기지 않아도 된다**(선택). 5.x 코드를 그대로 옮기면 `tasklet(tasklet, transactionManager)`가 컴파일은 되지만, 새 코드에서는 생략이 기본형이다. `[사실]`

---

## 4. 메타데이터가 곧 재시작이다 — 6개 테이블과 resourceless의 경계

Spring Batch의 메타데이터는 도메인 객체를 그대로 테이블로 옮긴 것이다. `[사실]`

| 테이블 | 대응하는 도메인 |
| --- | --- |
| `BATCH_JOB_INSTANCE` | `JobInstance` |
| `BATCH_JOB_EXECUTION` | `JobExecution` |
| `BATCH_JOB_EXECUTION_PARAMS` | `JobParameters` |
| `BATCH_STEP_EXECUTION` | `StepExecution` |
| `BATCH_JOB_EXECUTION_CONTEXT` | Job 수준 `ExecutionContext` |
| `BATCH_STEP_EXECUTION_CONTEXT` | Step 수준 `ExecutionContext` |

그리고 재시작의 규칙은 한 줄로 요약된다. `[사실]`

> `JobInstance` = `Job` + **식별하는** `JobParameters`

식별 파라미터가 같으면 같은 인스턴스이고, 그래서 "1월 1일 실행이 실패한 뒤 다음 날 다시 돌린 것"도 여전히 1월 1일 실행이다. 반대로 파라미터가 다르면 새 인스턴스이고, ExecutionContext를 물려받지 않으므로 **처음부터** 시작한다. `[사실]`

여기서 resourceless의 경계가 갈린다. 문서가 직접 적은 제약은 이렇다. `[사실]`

| resourceless가 **못 하는 것** | 이유(문서 표현) |
| --- | --- |
| 재시작 | 메타데이터를 저장하지 않는다 |
| 스텝 간 ExecutionContext 공유 | 실행 컨텍스트를 관여시키지 않는다 |
| 파티셔닝(manager↔worker 메타데이터 공유) | 같은 이유 |
| 동시 실행 | **"thread-safe하지 않으며 동시 환경에서 쓰면 안 된다"** |
| 적합한 경우 | 재시작이 필요 없고, 자체 JVM에서 한 번 도는 Job |

즉 **"Spring Batch를 쓴다"와 "재시작되는 배치를 쓴다"는 다른 결정**이다. `[추론]` 후자를 원하면 JDBC 저장소를 명시해야 한다.

```java
@Configuration
@EnableBatchProcessing
@EnableJdbcJobRepository(
        dataSourceRef = "batchDataSource",
        transactionManagerRef = "batchTransactionManager",
        tablePrefix = "BATCH_",
        isolationLevelForCreate = "SERIALIZABLE")
class BatchInfraConfiguration { }
```

`isolationLevelForCreate`의 기본값은 `SERIALIZABLE`이고, 문서는 `READ_COMMITTED`로도 충분한 경우가 많다고 적는다(두 프로세스가 같은 Job을 동시에 띄우는 경쟁만 막으면 되므로). `[사실]`

---

## 5. Tasklet이냐 Chunk냐 — 판단 기준을 먼저 정한다

| | `TaskletStep` | Chunk 지향 Step |
| --- | --- | --- |
| 실행 단위 | `execute()`가 `FINISHED`를 돌려줄 때까지 반복, **호출마다 트랜잭션** | `commit interval`만큼 읽어 한 번에 쓰고 커밋 |
| 적합한 일 | 저장 프로시저, 스크립트, 단일 SQL 갱신, 외부 API 일괄 호출 | 레코드 단위 변환·적재, 항목 단위 skip/retry가 필요한 일 |
| 재시작 | 직접 멱등하게 만들어야 한다 | 리더 상태(`ItemStream`)와 ExecutionContext로 이어서 처리 |
| 실패 격리 | 전체가 한 덩어리 | 항목 단위 skip, 실패 항목만 골라내기(chunk scan) |

Tasklet의 계약은 단순하다. `execute`가 `FINISHED`를 반환하거나 예외를 던질 때까지 반복 호출되고, 각 호출이 트랜잭션으로 감싸진다. `[사실]`

```java
@Bean
Step cleanupStep(JobRepository jobRepository) {
    return new StepBuilder("cleanupStep", jobRepository)
            .tasklet((contribution, chunkContext) -> {
                // 예: 만료 처리된 이용권 상태 정리
                return RepeatStatus.FINISHED;
            })
            .build();
}
```

Chunk의 동작은 의사 코드로 확인하는 게 가장 정확하다. `[사실]`

```java
List items = new ArrayList();
for (int i = 0; i < commitInterval; i++) {
    Object item = itemReader.read();
    if (item != null) items.add(item);
}
List processed = new ArrayList();
for (Object item : items) {
    Object p = itemProcessor.process(item);
    if (p != null) processed.add(p);   // null 반환 = 필터링(쓰지 않음)
}
itemWriter.write(processed);
```

여기서 실무 판단은 이렇게 갈린다. `[추론]`

1. **항목 단위로 "건너뛰기"가 허용되는가?** 허용되면 chunk, 안 되면 Tasklet(또는 chunk + skip 없이 전체 실패).
2. **재시작 시 이어서 처리해야 하는가?** 해야 하면 chunk(리더가 `ItemStream`으로 위치를 저장).
3. **외부 API를 부르는가?** 호출이 항목당이고 실패가 흔하면 chunk + `retry`, 호출이 페이지 단위면 Tasklet + 자체 페이징이 디버깅하기 쉽다.
4. **금액·잔여 횟수를 깎는가?** 문서가 직접 드는 예가 "금융 데이터는 skip하면 안 된다"이다. skip을 열려면 그 항목이 "빠져도 정합성이 유지되는" 데이터인지부터 답해야 한다. `[사실]`(문서의 판단 기준)

---

## 6. 실패를 다루는 세 장치 — Skip / Retry / Restart

### 6-1. Skip — 한도는 "11번째"에서 터진다

```java
SkipPolicy skipPolicy = new LimitCheckingExceptionHierarchySkipPolicy(
        Set.of(FlatFileParseException.class), 10);

return new StepBuilder("step1", jobRepository)
        .<String, String>chunk(10)
        .reader(flatFileItemReader())
        .writer(itemWriter())
        .faultTolerant()
        .skipPolicy(skipPolicy)
        .build();
```

문서가 명시하는 규칙 세 개가 실무에서 자주 틀린다. `[사실]`

- 읽기·처리·쓰기 **각각 따로 카운트**되지만, **한도는 전체 skip에 공통**으로 적용된다.
- 한도에 도달한 뒤 **다음 예외가 스텝을 실패**시킨다. 즉 `skipLimit=10`이면 **11번째 skip이 예외**다(10번째가 아니다).
- 쓰기 실패는 어느 항목이 원인인지 알 수 없으므로, 청크 트랜잭션을 롤백하고 **scan 모드**로 들어가 항목을 하나씩(트랜잭션 하나씩) 재시도해서 문제 항목만 skip한다.

scan 모드에는 함정이 하나 붙는다. 기본값에서 `ItemProcessor`는 **트랜잭션적**이라, 실패한 청크의 항목마다 다시 호출된다. 이건 안전한 기본값이다 — writer가 출력 객체를 변형했을 수 있기 때문이다(JPA 엔티티는 실패한 flush에서 id를 이미 받아 버린다). `[사실]` 반대로 `processorNonTransactional()`은 **writer가 받은 항목을 변형하지 않을 때만** 켠다. 켜면 두 번째 쓰기가 낡은 객체를 쓰게 되어, 원래 예외와 무관한 예외가 난다. `[사실]`

### 6-2. Retry — 6.x는 "제자리에서" 다시 부른다

```java
RetryPolicy retryPolicy = RetryPolicy.builder()
        .maxRetries(3)                                  // 재시도 3회 = 총 4회 시도
        .includes(Set.of(DeadlockLoserDataAccessException.class))
        .build();

return new StepBuilder("step1", jobRepository)
        .<String, String>chunk(2)
        .transactionManager(transactionManager)
        .reader(itemReader())
        .writer(itemWriter())
        .faultTolerant()
        .retryPolicy(retryPolicy)
        .build();
```

5.x는 실패한 쓰기가 청크 트랜잭션을 롤백하고 **새 트랜잭션으로 청크를 다시 재생**했다(Spring Retry 기반 stateful). 6.x의 새 청크 모델은 Spring Framework 7의 stateless retry를 쓰고, **같은 청크 트랜잭션 안에서 processor/writer를 다시 호출**한다. `[사실]` 여기서 따라오는 결론이 중요하다.

| 상황 | 6.x에서의 올바른 선택 |
| --- | --- |
| JPA flush 실패, PostgreSQL의 aborted transaction처럼 **트랜잭션이 못 쓰게 된** 실패 | retry 불가 → **skip**으로 내린다(롤백 후 항목별 재시도) |
| 실패 시도가 트랜잭션에 **부작용을 남기는** 경우 | retry 금지(되돌리지 않는다) → skip 또는 전부/무(Nothing) 설계 |
| 데드락·타임아웃처럼 **일시적**이고 부작용이 없는 실패 | retry |
| 리더의 `read()` | 리더 구현이 **성공 전에 위치를 전진시키지 않을 때만** retry-safe |

`[사실]`(모두 마이그레이션 가이드·Retry Logic 문서 본문)

그리고 한도 의미가 바뀐 것을 코드 리뷰에서 놓치기 쉽다.

| 표기 | 5.x | 6.x 새 청크 모델 |
| --- | --- | --- |
| `retryLimit(3)` | 최대 **3회 시도**(재시도 2회) | 최대 **4회 시도**(재시도 3회) |
| `retryLimit(1)` | 재시도 없음 | 재시도 1회 |
| XML `retry-limit`, deprecated `chunk(size, tx)` | 5.x 의미 유지 | 5.x 의미 유지 |

`[사실]` 마이그레이션 가이드는 "5.x와 같은 시도 횟수를 유지하려면 한도를 1 줄여라"고 적는다. 또 쓰기 재시도는 **청크 전체가 한도를 공유**하고, 읽기·처리는 항목별로 한도를 갖는다. `[사실]`

### 6-3. Restart — 세 개의 손잡이

```java
@Bean
Step summarizeStep(JobRepository jobRepository) {
    return new StepBuilder("summarizeStep", jobRepository)
            .startLimit(2)                 // 두 번까지만 시작
            .allowStartIfComplete(true)    // COMPLETED여도 재시작 때 다시 실행
            .<Sale, Summary>chunk(500)
            .reader(reader())
            .writer(writer())
            .build();
}
```

- `startLimit`의 기본값은 `Integer.MAX_VALUE`이고, 넘기면 `StartLimitExceededException`이 난다. `[사실]`
- 재시작 때 `COMPLETED` 상태의 스텝은 기본적으로 **건너뛴다**. 항상 실행해야 하는 검증·정리 스텝은 `allowStartIfComplete(true)`.
- Job 수준에서 재시작 자체를 막으려면 `preventRestart()`(XML `restartable="false"`). 막힌 Job을 재시작하면 `JobRestartException`. `[사실]`
- **v5에서 실패한 인스턴스는 v6에서 재시작할 수 없다.** 파라미터 직렬화 형식이 바뀌었기 때문이다. 이관 전에 성공시키거나 포기(abandon)해야 한다. `[사실]`

리스너를 쓰는 팀이라면 두 가지를 더 봐야 한다. `[사실]`

1. 리스너에서 던진 예외는 **skip/retry 대상이 아니다**. `FatalStepExecutionException`으로 스텝이 죽는다. 리스너는 스스로 오류를 처리해야 한다.
2. `ChunkListener.afterChunk`는 **커밋 전**에 불린다. "커밋된 뒤에만 해야 하는 일"(외부 시스템 알림 등)을 여기에 두면, 커밋이 그 뒤에 실패했을 때 알림만 나간 상태가 된다. 그런 일은 `TransactionExecutionListener`나 트랜잭션 매니저 데코레이터로 옮긴다.

---

## 7. 확장 — 여섯 모델, 그리고 "프로세서는 청크 트랜잭션 밖"이라는 함정

문서는 병렬 처리 모델을 여섯 개로 나눈다. `[사실]`

| 모델 | 프로세스 | 병목이 사라지는 지점 | 비용 |
| --- | --- | --- | --- |
| Multi-threaded Step | 1 | **처리(processor)** | processor 스레드 안전, 리더·라이터는 여전히 직렬 |
| Parallel Steps (`split`) | 1 | 서로 다른 책임의 스텝 | 기본 TaskExecutor가 `SyncTaskExecutor`라 **비동기 실행기를 줘야 실제로 병렬** |
| Local Chunking (6.0 신규) | 1 | 처리+쓰기 전체 | 트랜잭션·내결함성을 **직접** 책임져야 한다 |
| Remote Chunking | 다중 | 읽기와 처리가 분리될 때 | durable 미들웨어, manager가 병목이 되면 무의미 |
| Partitioning | 1 또는 다중 | 데이터 분할 | `gridSize`·파티셔너 설계, JDBC 저장소 필수 |
| Remote Step | 다중 | 원격 실행 | 운영 복잡도 |

가장 많이 밟는 함정은 첫 번째다. 멀티스레드 스텝에서 **`ItemProcessor` 호출은 워커 스레드에서 일어나고, 그 호출은 청크 트랜잭션에 참여하지 않는다.** `[사실]` 문서 표현 그대로다 — "Spring 트랜잭션은 스레드에 묶이므로, 워커 스레드에서 도는 processor 호출은 스텝에 설정된 청크 트랜잭션에 참여하지 않는다." 그래서 다음이 따라온다. `[사실]`/`[추론]`

- processor 안에서 DB를 만져야 하면 **자기 트랜잭션을 열어야 한다**(`REQUIRED`). `MANDATORY`는 워커 스레드에 트랜잭션이 없으므로 실패한다.
- 청크 전체를 워커 스레드에서 트랜잭션으로 다루고 싶다면 멀티스레드 스텝이 아니라 **local chunking**을 쓴다.
- 리더·라이터는 메인 스레드에서 직렬로 돌므로 스레드 안전을 걱정할 필요가 없다. 대신 **읽기/쓰기 속도가 상한**이 된다.
- DataSource 풀 크기는 동시 스레드 수 이상이어야 한다.

```java
@Bean
Step loadStep(JobRepository jobRepository, TaskExecutor taskExecutor,
              PlatformTransactionManager transactionManager) {
    return new StepBuilder("loadStep", jobRepository)
            .<Vet, Vet>chunk(100)
            .transactionManager(transactionManager)
            .reader(itemReader())
            .processor(itemProcessor())     // 스레드 안전해야 한다
            .writer(itemWriter())
            .taskExecutor(taskExecutor)
            .build();
}
```

local chunking은 6.0에서 들어온 새 모델이고, 6.1에서 관련 API(`AsyncItemProcessor`·`AsyncItemWriter`·`ChunkTaskExecutorItemWriter`)가 `spring-batch-integration`에서 **`spring-batch-core`로 이동**했다. `[사실]` 다만 대가가 명확하다 — 문서가 직접 적는다: **청크의 트랜잭션 관리와 retry·skip·chunk scan 같은 내결함성은 `ChunkTaskExecutorItemWriter`도 구동 스텝도 하지 않고, 위임한 `ChunkProcessor`의 책임**이다. TaskExecutor의 생명주기조차 자동 관리되지 않는다. `[사실]`

파티셔닝은 재시작과 잘 맞는다. `PartitionStep`은 파티션마다 `step1:partition0` 형태의 스텝 실행을 만들고, **메타데이터가 각 워커가 한 번만 실행되도록 보장**한다. 재시작 시 이미 끝난 파티션은 재실행되지 않지만, 집계된 `StepExecution`에는 그 결과가 포함된다. `[사실]`

```java
@Bean
Step managerStep(JobRepository jobRepository, TaskExecutor taskExecutor) {
    return new StepBuilder("load.manager", jobRepository)
            .partitioner("load", partitioner())
            .step(workerStep())
            .gridSize(10)
            .taskExecutor(taskExecutor)
            .build();
}
```

`gridSize`는 "실행기 포화 방지" 장치다. 파티션 수를 데이터로 정하고 gridSize를 스레드 수에 맞추는 게 보통이다. `[사실]`(의미) / `[추론]`(권장)

6.1에서 remote chunking 쪽은 `RemoteChunkingManagerBuilder`가 새로 들어왔고, **주의할 변경**이 하나 붙었다 — 새 빌더의 트랜잭션 매니저 기본값은 **resourceless**이며, 구 `RemoteChunkingManagerStepBuilderFactory`는 애플리케이션 컨텍스트의 트랜잭션 매니저를 썼다. 매니저 스텝의 리더가 트랜잭션 리소스를 만진다면 **명시적으로 설정**해야 한다. `[사실]`

**가상 스레드는?** 6.1 레퍼런스의 확장·스텝·Job 문서 어디에도 virtual thread 언급이 없다. `[사실]`(문서 부재 확인) `TaskExecutor` 자리에 가상 스레드 실행기를 넣는 것은 API상 가능하지만, Batch가 그 조합을 검증했다는 근거는 이 글에서 찾지 못했다. `[미확인]` 배치 작업은 대부분 DB I/O 대기이고 풀 크기·커넥션이 병목이라, 가상 스레드로 얻을 이득은 "스레드 수를 늘리지 않고 대기를 흡수"하는 경우로 한정된다. `[추론]`

---

## 8. 운영 — 지표는 기본으로 꺼져 있고, 테스트 유틸은 이름이 바뀌었다

### 8-1. Micrometer

지표를 켜려면 `ObservationRegistry` 빈이 필요하다. 없으면 지표가 **하나도** 나오지 않는다. 6.0에서 전역 정적 레지스트리 사용이 제거됐기 때문이다. `[사실]`

```java
@Bean
ObservationRegistry observationRegistry(MeterRegistry meterRegistry) {
    ObservationRegistry registry = ObservationRegistry.create();
    registry.observationConfig()
            .observationHandler(new DefaultMeterObservationHandler(meterRegistry));
    return registry;
}
```

제공되는 지표는 여덟 개다. `[사실]`

| 지표 | 타입 | 태그 |
| --- | --- | --- |
| `spring.batch.job` | TIMER | `name`, `status` |
| `spring.batch.job.active` | LONG_TASK_TIMER | `name` |
| `spring.batch.step` | TIMER | `name`, `job.name`, `status` |
| `spring.batch.step.active` | LONG_TASK_TIMER | `name` |
| `spring.batch.item.read` | TIMER | `job.name`, `step.name`, `status` |
| `spring.batch.item.process` | TIMER | `job.name`, `step.name`, `status` |
| `spring.batch.chunk.write` | TIMER | `job.name`, `step.name`, `status` |
| `spring.batch.job.launch.count` | COUNTER | — |

job·step의 `status` 태그는 **exit status**이고, item 단계의 `status`는 `SUCCESS`/`FAILURE`다. `[사실]` 알림을 걸 때는 `spring.batch.job.active`(LONG_TASK_TIMER)가 좋은 신호다 — 종료되지 않은 Job은 duration이 계속 늘어난다. `[추론]`

`ObservationRegistry` 빈이 여러 개면 `@Primary`가 없을 때 **어느 것도 기본 적용되지 않고 경고만 남는다**. 특정 Job·Step만 관측에서 빼려면 `ObservationRegistry.NOOP`을 명시한다. `[사실]`

트레이싱은 5부터 Observation API로 제공되고, 기본은 꺼져 있다. `TracingObservationHandler`를 등록하면 Job 실행마다 trace, 스텝마다 span이 생긴다. `@EnableBatchProcessing`/`DefaultBatchConfiguration`을 쓰지 않는 구성이라면 `BatchObservabilityBeanPostProcessor`를 등록해야 관측이 붙는다. `[사실]`

JFR은 6부터 지원한다. JVM 옵션 한 줄이면 Job·Step 실행, 항목 읽기·쓰기, 트랜잭션 경계 이벤트가 기록된다. `[사실]`

```bash
java -XX:StartFlightRecording:filename=my-batch-job.jfr,dumponexit=true -jar my-batch-job.jar
```

### 8-2. 테스트

6.x의 테스트 유틸 이름이 바뀌었다. `JobLauncherTestUtils`가 아니라 **`JobOperatorTestUtils`**이고, `JobLauncher`가 deprecated된 흐름과 맞물린다. JUnit 4는 6.0부터 지원하지 않는다. `[사실]`

```java
@SpringBatchTest
@SpringJUnitConfig(ExpireNotificationJobConfig.class)
class ExpireNotificationJobTest {

    @Autowired JobOperatorTestUtils jobOperatorTestUtils;

    @Test
    void 만료_알림_스텝만_실행() {
        // JobExecution execution = jobOperatorTestUtils.startStep("notifyStep");
        // assertThat(execution.getExitStatus().getExitCode()).isEqualTo("COMPLETED");
    }
}
```

`startJob()`은 `JobExecution`을 돌려주므로 exit status로 단언하기 좋고, `startStep(name)`은 스텝 하나만 떼어 검증한다. 스텝 스코프 빈을 직접 테스트할 때는 `StepScopeTestExecutionListener`가 `@SpringBatchTest`에 의해 자동 등록된다. `[사실]`

---

## 9. 예제: "수업 종료 시점 일괄 차감 + 만료 전 알림"을 배치로 옮긴다면

문서만으로는 감이 안 오므로, 배치 요구사항이 전형적으로 나오는 도메인 하나를 골라 설계 판단만 정리한다(특정 서비스의 코드가 아니라 일반적인 이용권 도메인이다).

| 요구사항 | 모델 선택 | 이유 |
| --- | --- | --- |
| 수업 종료 시점에 예약 학생의 이용권 횟수를 **일괄 차감** | chunk (item = 예약 1건) | 항목 단위 검증·skip이 필요하고, 재시작 시 이어서 처리해야 한다 |
| 차감은 **한 번만** | writer의 SQL에 조건을 넣어 멱등화 (`WHERE remaining_sessions > 0 AND status = 'ACTIVE'`) + 처리 이력 테이블 | 재시작·중복 실행이 실제로 발생한다. `[추론]` |
| 잔여 0 또는 기간 만료 → 상태 전이 | chunk 또는 tasklet(단일 UPDATE) | 데이터가 많으면 집합 UPDATE가 낫다. 다만 **감사 로그**가 필요하면 항목 단위 |
| 만료 **전** 알림 | tasklet + 자체 페이징 또는 chunk | 외부 알림 API 호출. 실패는 일시적(429·5xx)이므로 chunk+retry가 자연스럽다 |
| 알림 중복 발송 방지 | (jobName, ticketId, 알림종류) 유니크 키 | skip으로 넘기면 "빠진 알림"이 조용히 생긴다. 발송 자체를 멱등하게 만들어야 한다. `[추론]` |
| 일별 통계 | 파라미터 = 기준일, `JobInstance` = Job+기준일 | 같은 날짜 재실행은 같은 인스턴스 → 재시작 의미가 살아난다 |

설계에서 조심할 지점 세 개만 짚는다.

첫째, **금액·횟수를 깎는 스텝에는 skip을 열지 않는다.** 문서의 판단 기준(금융 데이터는 skip 부적합)이 그대로 적용된다. `[사실]`(기준) / `[추론]`(적용) 대신 "실패한 항목은 남겨 두고 스텝은 실패"시키고, 운영자가 원인을 고친 뒤 재시작한다.

둘째, **알림 발송은 `afterChunk`에 두지 않는다.** 6.x에서 `afterChunk`는 커밋 전이고, 커밋이 그 뒤에 실패하면 알림만 나간 상태가 된다. `[사실]` 알림은 writer나 별도 스텝에서, 자체 멱등 키와 함께 보낸다.

셋째, **기준일 파라미터를 식별 파라미터로** 둔다. 그래야 "오늘 실패 → 내일 아침 재시작"이 같은 인스턴스로 이어지고, ExecutionContext(리더 위치)를 물려받는다. `[사실]`(도메인 규칙) / `[추론]`(적용)

---

## 10. 마무리 — 이관·신규 체크리스트

정리하면 세 문장이다.

첫째, **6.x의 기본값은 "가볍게 한 번 도는 배치"에 맞춰져 있다.** 재시작·ExecutionContext·파티셔닝이 필요하면 저장소를 명시하는 것이 첫 단추이고, Boot에서는 그 수단이 애노테이션이 아니라 프로퍼티다.

둘째, **실패 처리의 문법이 바뀌었다.** retry는 제자리에서 돌고 한도는 재시도 횟수이며, DB 트랜잭션을 죽이는 실패는 skip으로 내려야 한다. 5.x 감각으로 `retryLimit`을 그대로 두면 시도 횟수가 하나 늘어난다.

셋째, **관측은 켜야 보인다.** `ObservationRegistry` 빈이 없으면 지표가 0이고, `@EnableBatchProcessing`을 습관적으로 붙이면 Boot의 JDBC 저장소와 스키마 초기화가 사라진다.

| # | 확인 항목 | 근거 |
| --- | --- | --- |
| 1 | 재시작이 필요한가? 필요하면 `@EnableJdbcJobRepository`를 명시했는가 | resourceless 기본값 |
| 2 | Boot에서 `@EnableBatchProcessing`을 붙여 자동 구성을 껐다가 저장소를 잃지 않았는가 | Boot 자동구성 조건 |
| 3 | `spring.batch.jdbc.initialize-schema`가 `embedded` 기본값인 것을 인지하고, 운영 DB 스키마를 따로 만들었는가 | 프로퍼티 기본값 |
| 4 | Job 빈이 두 개 이상이면 `spring.batch.job.name`을 지정했는가 | Boot 문서 |
| 5 | `retryLimit` 값을 5.x에서 그대로 옮기지 않았는가(1 줄여야 같은 시도 횟수) | 마이그레이션 가이드 |
| 6 | JPA flush·PostgreSQL aborted tx 실패를 retry가 아니라 skip으로 처리했는가 | retry 제자리 재시도 |
| 7 | 리스너 예외를 skip/retry로 기대하는 코드가 없는가 | fatal 예외 |
| 8 | `afterChunk`에서 외부 부수효과(알림·전송)를 일으키지 않는가 | 커밋 전 콜백 |
| 9 | `ItemProcessor`가 스레드 안전하고, DB 접근 시 자체 트랜잭션을 여는가 | 멀티스레드 스텝 계약 |
| 10 | 멀티스레드 스텝의 DataSource 풀이 스레드 수 이상인가 | 같은 문서 |
| 11 | `ObservationRegistry` 빈을 정의했는가(없으면 지표 0) | Micrometer support |
| 12 | 운영 스크립트가 `JobOperator.restart(long)` 같은 ID 기반 API를 쓰지 않는가 | 6.0에서 `forRemoval=true` |
| 13 | v5에서 실패한 인스턴스를 남겨 두고 6.x로 올리지 않았는가 | 파라미터 직렬화 변경 |

이미 2026-11-10에 [Spring Batch 아키텍처와 확장 모델]({% post_url 2026-11-10-spring-batch6-architecture-scaling-models %})과 [실습 리포 정리]({% post_url 2026-11-10-spring-batch5-fastcampus-repo-summary %})를 정리했는데, 그 두 글은 5.x 문법 위에서 쓰였다. 이 글은 그 위에 **6.1 기준의 설정·실패·운영**을 덧대는 역할이다. 다음 글이 "6.1로 올린 뒤 실제로 재시작이 되는지"를 한 번 돌려 본 기록이 되면 좋겠다 — 이번 글은 문서까지만 확인했고, 그 실측은 아직 없다.

---

## References

1. Spring. "Spring Batch Reference — Overview." 6.1.0. <https://docs.spring.io/spring-batch/reference/index.html> — 6.1 문서 구성, 6.1이 최신 문서 버전임
2. Spring. "What's new in Spring Batch 6.1." <https://docs.spring.io/spring-batch/reference/whatsnew.html> — `@JobParameter`, `PageableItemReader`, `ChunkTaskExecutorItemWriter`의 코어 이동, builder staged DSL, Jackson·Avro breaking change
3. Spring. "Configuring a JobRepository." <https://docs.spring.io/spring-batch/reference/job/configuring-repository.html> — resourceless 기본값·제약, `@EnableJdbcJobRepository` 속성, MongoDB 컬렉션 접두사, `SERIALIZABLE` 기본 격리 수준
4. Spring. "Configuring a Job." <https://docs.spring.io/spring-batch/reference/job/configuring-job.html> — `preventRestart()`, `JobRestartException`, `JobParametersValidator`, 리스너
5. Spring. "The Domain Language of Batch." <https://docs.spring.io/spring-batch/reference/domain.html> — `JobInstance` = `Job` + 식별 `JobParameters`, `JobExecution`과 재시작 의미
6. Spring. "TaskletStep." <https://docs.spring.io/spring-batch/reference/step/tasklet.html> — `execute` 반복·호출별 트랜잭션, `TaskletAdapter`
7. Spring. "Chunk-oriented Processing." <https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing.html> — commit interval, processor null = 필터 의사 코드
8. Spring. "Configuring Skip Logic." <https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/configuring-skip.html> — skip 한도 의미("11번째"), chunk scan, `processorNonTransactional()`
9. Spring. "Configuring Retry Logic." <https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/retry-logic.html> — `RetryPolicy.builder().maxRetries()`, 리더 retry 안전성
10. Spring. "Configuring a Step for Restart." <https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/restart.html> — `startLimit` 기본값 `Integer.MAX_VALUE`, `allowStartIfComplete`
11. Spring. "Scaling and Parallel Processing." <https://docs.spring.io/spring-batch/reference/scalability.html> — 여섯 모델, 워커 스레드의 processor가 청크 트랜잭션에 불참, `SyncTaskExecutor` 기본값, local chunking 책임 범위, partitioning과 `gridSize`
12. Spring. "Micrometer support." <https://docs.spring.io/spring-batch/reference/spring-batch-observability/micrometer.html> — 기본 비활성, `ObservationRegistry` 필요, 지표 8종 표, trace/span, `BatchObservabilityBeanPostProcessor`
13. Spring. "Java Flight Recorder (JFR) support." <https://docs.spring.io/spring-batch/reference/spring-batch-observability/jfr.html> — 6부터 지원, JVM 옵션
14. Spring. "Unit Testing." <https://docs.spring.io/spring-batch/reference/testing.html> — `@SpringBatchTest`, `JobOperatorTestUtils`, `startStep`, JUnit 4 미지원
15. Spring. "Meta-Data Schema." <https://docs.spring.io/spring-batch/reference/schema-appendix.html> — 6개 테이블과 도메인 대응, 예제 DDL
16. Spring. "Configuring a JobOperator." <https://docs.spring.io/spring-batch/reference/job/configuring-operator.html> — `TaskExecutorJobOperator`는 `JobRepository`만 필수, 비동기 런처
17. Spring. "JobOperator (6.1 API)." <https://docs.spring.io/spring-batch/reference/6.1/api/org/springframework/batch/core/launch/JobOperator.html> — `start(Job, JobParameters)`·`restart(JobExecution)`·`recover(JobExecution)`, ID 기반 메서드 `forRemoval=true`
18. Spring. "Spring Batch 6.0 Migration Guide." GitHub Wiki, 2026-12-03 갱신. <https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide> — 최소 Java 17 유지, `@EnableBatchProcessing` 분리, 새 청크 모델, 리스너 예외 fatal, `retryLimit` 의미 변화, 파라미터 직렬화·`BATCH_JOB_INSTANCE_SEQ`, `Moved APIs`(패키지 이동)
19. Spring. "Spring Batch 6.1.0" Release. GitHub, 2026-11-19. <https://github.com/spring-projects/spring-batch/releases/tag/v6.1.0> — "minor breaking changes" 고지, 신규 기능·버그 수정 목록
20. GitHub. `spring-projects/spring-batch` Releases API — v6.1.0(2026-11-19), v6.0.6(2026-10-22), v5.2.6(2026-06-10)
21. Spring Boot. `spring-boot-dependencies-4.2.0.pom` — `<spring-batch.version>6.1.0`, `spring-framework.version` 7.1.0, `micrometer.version` 1.18.0. <https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/>
22. Spring Boot. "Spring Batch" (4.2 Reference). <https://docs.spring.io/spring-boot/reference/io/spring-batch.html> — 저장소 세 가지(인메모리·JDBC·MongoDB), `@EnableBatchProcessing`이 자동 구성을 물러나게 함(스키마 초기화 포함), 기동 시 단일 Job 실행 규칙
23. Spring Boot. "Application Properties." <https://docs.spring.io/spring-boot/appendix/application-properties/index.html> — `spring.batch.job.enabled`·`.name`, `spring.batch.jdbc.initialize-schema`(기본 `embedded`), `database-type`, `data.mongodb.schema.initialize`(false)
24. Spring Boot. `spring-boot-batch`, `spring-boot-batch-jdbc` 자동구성 소스 — `@ConditionalOnMissingBean(DefaultBatchConfiguration.class, annotation = EnableBatchProcessing.class)`, `JdbcDefaultBatchConfiguration` 상속. <https://github.com/spring-projects/spring-boot/tree/main/module/spring-boot-batch-jdbc>
25. Spring. "Late Binding of Job and Step Attributes." <https://docs.spring.io/spring-batch/reference/step/late-binding.html> — `@JobParameter`, `@StepScope` 요구, `org.springframework.batch.core.configuration.annotation` 패키지 주의
26. Spring Batch. `README.md` (main). <https://github.com/spring-projects/spring-batch> — "create a new Maven-based Java 17+ project", `spring-batch-core` 6.1.0
