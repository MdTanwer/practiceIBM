# Spring Boot, Hibernate, Testing & CI/CD — Study Notes Roadmap

This folder covers two major tracks from [interview-roadmap.md](../interview-roadmap.md):
- **Track 3 (Critical):** Spring Boot and Hibernate
- **Track 9 (High):** Testing and CI/CD

---

## Study Notes Index

### Part A — Spring Boot & Hibernate

| # | File | Topics Covered |
| --- | --- | --- |
| 01 | [01-Spring-Core-IoC-and-Dependency-Injection.md](./01-Spring-Core-IoC-and-Dependency-Injection.md) | IoC container, `BeanFactory` vs `ApplicationContext`, Bean lifecycle, scopes & proxies, `@Configuration` (`proxyBeanMethods`), DI patterns, circular dependencies, Spring AOP (JDK vs CGLIB proxies) |
| 02 | [02-Spring-Boot-AutoConfiguration-and-Internals.md](./02-Spring-Boot-AutoConfiguration-and-Internals.md) | `@SpringBootApplication`, auto-configuration loading, `@Conditional*`, starters, configuration precedence, `@ConfigurationProperties` vs `@Value`, Virtual Threads, Actuator, graceful shutdown, native structured logging (3.4/3.5), SSL bundles, Micrometer Observation, Spring AOT |
| 03 | [03-Spring-Transactions-and-Concurrency.md](./03-Spring-Transactions-and-Concurrency.md) | `@Transactional` proxy internals, propagation levels, isolation levels & DB anomalies, rollback rules, `readOnly`, `TransactionTemplate`, connection pool pitfalls, `@TransactionalEventListener` & Outbox pattern |
| 04 | [04-JPA-and-Hibernate-Internals.md](./04-JPA-and-Hibernate-Internals.md) | Persistence Context & entity states, 1st/2nd-level cache, dirty checking & flushing, `LAZY` vs `EAGER`, OSIV anti-pattern, N+1 problem & fixes, `EntityGraph` (`FETCH` vs `LOAD`), relationships & `equals`/`hashCode`, batching, locking, HikariCP, Hibernate 6/7 SQM, `StatelessSession`, `@Immutable`, `@SQLRestriction`, `@SoftDelete`, Bytecode Enhancement |
| 05 | [05-Spring-Boot-REST-APIs-and-Production-Patterns.md](./05-Spring-Boot-REST-APIs-and-Production-Patterns.md) | `DispatcherServlet` lifecycle, `Filter` vs `HandlerInterceptor`, DTO mapping, Bean Validation, `@RestControllerAdvice` & RFC 9457 `ProblemDetail`, pagination, `RestClient` & `ClientHttpRequestFactoryBuilder`, Spring Security 6+ `SecurityFilterChain` & `@PreAuthorize`, Jackson internals, idempotency |

### Part B — Testing & CI/CD

| # | File | Topics Covered |
| --- | --- | --- |
| 06 | [06-Unit-Testing-with-JUnit5-and-Mockito.md](./06-Unit-Testing-with-JUnit5-and-Mockito.md) | JUnit 5 architecture, lifecycle, AssertJ, parameterized & nested tests, parallel execution (`@ResourceLock`), `ApplicationContextRunner`, Mockito (`@Mock`, `@Spy`, `ArgumentCaptor`, strict stubbing), testing domain & service layers without Spring context |
| 07 | [07-Integration-API-and-Contract-Testing.md](./07-Integration-API-and-Contract-Testing.md) | Spring Boot test slices, context caching, `@MockitoBean` & `MockMvcTester` (Spring Boot 3.4+), WireMock, Testcontainers (`@ServiceConnection`, PostgreSQL/Kafka/RabbitMQ/Redis/Keycloak, Flyway, `@Sql`), REST Assured (auth, RBAC, schemas), concurrency/regression tests, cross-browser & contract testing |
| 08 | [08-CICD-GitHub-Actions-Deployment-and-Rollback.md](./08-CICD-GitHub-Actions-Deployment-and-Rollback.md) | CI/CD pipeline stages, GitHub Actions (caching, matrix, reusable workflows, OIDC to AWS, flaky test quarantine), GitOps runtime secrets (ESO/Sealed Secrets), immutable SHA tags vs `:latest`, semantic health vs readiness, Rolling/Blue-Green/Canary (Argo Rollouts), Expand-and-Contract DB migrations, rollback strategies |

### Part C — Real-World Scenarios, Live Coding & Interview Q&A

| # | File | Topics Covered |
| --- | --- | --- |
| 09 | [09-Real-World-Scenarios-and-Interview-QA.md](./09-Real-World-Scenarios-and-Interview-QA.md) | Production troubleshooting scenarios, tricky Spring/Hibernate/CI/CD interview questions, and resume-aligned architecture walkthroughs |
| 10 | [10-Live-Coding-Challenges-Easy-to-Complex.md](./10-Live-Coding-Challenges-Easy-to-Complex.md) | Master Topic List + 10 progressive 4+ YOE live coding challenges (Easy → Complex): Strategy + Spring DI, `@ConfigurationProperties` & Conditional Auto-Config + `ObjectProvider`, REST + Custom Validation + MDC Filter + `ProblemDetail`, Spring AOP & `@Async`, Spring Security 6+ RBAC & IDOR, JPA N+1 + Two-Query Pagination + `@SoftDelete`, `RestClient` + Timeouts + WireMock, `@Transactional` + `REQUIRES_NEW` + `AFTER_COMMIT`, Flash-Sale Concurrency + Locking + Idempotency, Transactional Outbox (`SKIP LOCKED`) + Token Bucket Rate Limiter — each with complete tests |
