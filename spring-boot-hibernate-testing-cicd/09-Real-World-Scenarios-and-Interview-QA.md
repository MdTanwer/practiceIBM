# Spring Boot, Hibernate, Testing & CI/CD — Section 09

## 9. Real-World Scenarios & Senior Interview Q&A

> **Must practice for interviews** — these scenarios combine Spring Boot, Hibernate, Testing, and CI/CD in the exact way senior backend & IBM/Red Hat interviewers probe production readiness.

---

### 9.1 Quick Scenario Lookup Matrix

| Production / Interview Scenario | Root Cause / Concepts to Apply |
| --- | --- |
| `@Transactional` method throws an exception, yet rows are still committed | Checked exception (needs `rollbackFor = Exception.class`), self-invocation bypassing AOP proxy, or `private` method |
| Catching an inner service exception still crashes the outer TX with `UnexpectedRollbackException` | Inner `REQUIRED` TX marked shared physical TX `rollbackOnly`; fix with `REQUIRES_NEW` or `@TransactionalEventListener(AFTER_COMMIT)` |
| HikariCP `Connection is not available` under moderate traffic | Slow external HTTP call inside `@Transactional`, OSIV (`open-in-view=true`), or `REQUIRES_NEW` pool deadlock |
| API returning 50 orders suddenly executes 101 SQL queries & spikes DB CPU | N+1 query problem (`@OneToMany` lazy loop or `@ManyToOne`); fix with two-query pagination, `@EntityGraph`, `@BatchSize`, or DTO projections |
| Paginated endpoint with `JOIN FETCH` on `@OneToMany` causes JVM `OutOfMemoryError` | Hibernate `HHH90003004`: disables SQL `LIMIT/OFFSET` and loads entire table into heap; fix with ID-first two-query pagination |
| Bulk import of 100,000 rows takes 10 minutes in Hibernate | `GenerationType.IDENTITY` disables batching + L1 cache heap bloat; fix with `SEQUENCE` (`allocationSize=50`), `jdbc.batch_size=50`, `reWriteBatchedInserts=true`, periodic `flush()/clear()` |
| Tests pass locally on H2, then crash in prod on PostgreSQL | H2 dialect mismatch (missing `JSONB`, `ON CONFLICT`, `SKIP LOCKED`, Flyway SQL); replace H2 with **Testcontainers PostgreSQL + `@ServiceConnection`** |
| CI test suite slows down from 1 min to 12 mins over time | Spring TestContext cache misses (`@DirtiesContext`, inconsistent `@MockitoBean`), starting new Docker containers per test class; fix with shared `AbstractIntegrationTest` + singleton containers |
| Rolling deployment on AWS EKS causes brief `502`/`500` errors on every release | Missing graceful shutdown / `preStop` delay, `maxUnavailable > 0`, or destructive Flyway migration breaking v1 pods; fix with `server.shutdown=graceful`, `preStop: sleep 5`, Expand-and-Contract DDL |
| Production deploy breaks checkout — need instant recovery without losing orders | Immutable SHA images + `helm rollback` / `kubectl rollout undo` / ArgoCD `git revert` + backward-compatible DB schema (never run destructive down-migrations!) |

---

### 9.2 Deep-Dive Troubleshooting Scenarios

#### Scenario 1: HikariCP Connection Pool Exhaustion Under Load
**Symptom:** During a traffic spike, endpoints fail with `SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 30000ms`, while PostgreSQL CPU is only 20%!

**How to Diagnose & Fix:**
1. Enable `spring.datasource.hikari.leak-detection-threshold=10000` and inspect thread dumps + Micrometer `hikaricp.connections.active` / `hikaricp.connections.pending`.
2. **Common Root Causes Found:**
   - **External HTTP call inside `@Transactional`:** Calling a payment/partner REST API (taking 2–5s) while holding an active JDBC connection. *Fix:* Split with `TransactionTemplate` so DB transactions last milliseconds and HTTP happens outside any TX.
   - **`spring.jpa.open-in-view=true` (OSIV):** Keeping connections open through slow controller logic or streaming JSON responses. *Fix:* Set `spring.jpa.open-in-view=false`.
   - **`Propagation.REQUIRES_NEW` pool deadlock:** Outer TX holds connection #1 while waiting for connection #2. *Fix:* Decouple via Outbox / `@TransactionalEventListener` or size pool safely.

---

#### Scenario 2: Fixing `LazyInitializationException` the Right Way
**Symptom:** After turning off `spring.jpa.open-in-view=false`, `GET /api/v1/orders/{id}` throws `LazyInitializationException: failed to lazily initialize a collection of role Order.items`.

**Bad Fixes (What interviewers watch out for!):**
- Re-enabling `open-in-view=true` (reintroduces connection leaks & surprise N+1 queries).
- Changing `@OneToMany` to `FetchType.EAGER` (loads `items` on *every* query everywhere, causing Cartesian explosions!).

**Right Fixes:**
1. Return an immutable **DTO** mapped **inside** the `@Transactional(readOnly = true)` service method.
2. Fetch only the needed graph in that specific query using `JOIN FETCH` (for single entity or non-paginated queries), `@EntityGraph`, or a direct **JPQL/SQL DTO Projection** (`SELECT new OrderDto(...)`).

---

#### Scenario 3: Handling Concurrent Inventory Updates (`OptimisticLockException` vs `PESSIMISTIC_WRITE`)
**Symptom:** During a flash sale, two customers buy the last item simultaneously; inventory drops to `-1` (Lost Update under `READ_COMMITTED`).

**Solution Trade-offs:**
- **Low/Medium Contention → Optimistic Locking (`@Version`):** Fast, zero DB row lock held across logic. Catch `ObjectOptimisticLockingFailureException` **outside** the `@Transactional` method (retry up to 3 times with jitter via Resilience4j `@Retry` or Spring Retry).
- **High Contention (Single Hot SKU) → Atomic Conditional Update or Pessimistic Lock:**
  ```sql
  UPDATE inventory SET available = available - :qty
  WHERE sku = :sku AND available >= :qty;
  ```
  If affected rows == `0`, reject immediately with `409 Conflict` (Out of Stock) — **zero lost updates, single round-trip, minimal lock duration!**

---

#### Scenario 4: Designing Fast, Reliable CI/CD for 9 Microservices on AWS EKS (Resume Walkthrough!)
**Interview Prompt:** *"Walk me through how you decomposed a legacy billing monolith into 9 Spring Boot microservices on AWS EKS and enabled multiple daily releases safely."*

**Structured Senior Answer:**
1. **Decomposition (Strangler Fig + Bounded Contexts):** Identified billing seams (invoicing, ledger, payments, tax, notifications), extracted one domain at a time behind an API Gateway with dedicated schemas/DBs and async RabbitMQ/Kafka events so services deploy independently.
2. **Test Confidence Before Deploy:**
   - Fast unit tests (JUnit 5 + Mockito) on every push.
   - Component/API tests (Testcontainers PostgreSQL/RabbitMQ + REST Assured + WireMock) verifying real SQL, Flyway migrations, RBAC authorization, and `<100 ms` latency SLAs.
   - Contract checks (OpenAPI / consumer tests) preventing breaking API changes across the 9 services.
3. **Reusable GitHub Actions Pipeline:**
   - Shared reusable workflow across all 9 repos with Maven & BuildKit caching, Trivy CVE scan, and **OIDC IAM role assumption** (no static AWS keys).
   - Immutable Git-SHA Docker images pushed to Amazon ECR.
4. **Zero-Downtime Rollout & Instant Rollback on EKS:**
   - Expand-and-Contract Flyway migrations (never breaking running v1 pods).
   - `server.shutdown=graceful` + `preStop` hook + readiness/liveness probes + `maxUnavailable: 0`.
   - `helm upgrade --atomic` (auto-rolls back on failed readiness) + Prometheus/CloudWatch SLO alerts for rapid rollback if 5xx or P99 spikes.

---

#### Scenario 5: Testing Enterprise RBAC & Partner Onboarding Under 100 ms (Resume Walkthrough!)
**Interview Prompt:** *"How did you validate both RBAC security and `<100 ms` onboarding latency in automated tests?"*

**Structured Senior Answer:**
1. **Security Matrix Testing (REST Assured + Testcontainers):** Parameterized tests exercising every endpoint across roles (`ADMIN`, `PARTNER_ONBOARDER`, `VIEWER`, unauthenticated/expired JWT) asserting `201`/`200` vs `401`/`403` and ensuring zero cross-vendor tenant data leakage.
2. **Latency Guardrails:** Warmed-up REST Assured assertions + Micrometer latency histograms (P95/P99) catching accidental N+1 queries (via Hibernate query count assertions / `datasource-proxy`) before merge!
3. **Offloading Non-Critical Work:** Keeping synchronous onboarding strictly to DB persistence + RBAC provisioning while offloading welcome emails/SMS asynchronously to **RabbitMQ** queues (cutting endpoint response time by ~40%).

---

### 9.3 Rapid-Fire Senior Interview Questions

1. **Why does Spring Boot default to CGLIB proxies instead of JDK Dynamic Proxies?**
   - Because CGLIB proxies work on concrete classes without forcing every `@Service` to define a boilerplate single-implementation interface, and allow injecting by concrete class type.
2. **If you call `repo.save(entity)` inside `@Transactional` and then modify `entity.setName("X")` afterward without calling `save()` again, is `"X"` persisted?**
   - **Yes!** The entity is **Managed** in Hibernate's Persistence Context; dirty checking flushes `"X"` automatically at commit time.
3. **What is the difference between `EntityManager.getReference()` (`repo.getReferenceById()`) and `find()` (`repo.findById()`)?**
   - `getReferenceById()` returns a **lazy Hibernate proxy without hitting the DB** — ideal for setting a `@ManyToOne` foreign key (`order.setCustomer(customerRepo.getReferenceById(custId))`) without wasting a `SELECT` query!
4. **Why shouldn't you use `@Transactional` on a `@SpringBootTest(webEnvironment = RANDOM_PORT)` REST Assured test?**
   - Because REST Assured hits an embedded Tomcat thread that runs in a **different thread and DB transaction** — it cannot see uncommitted data from the test thread, and writes committed by Tomcat won't be rolled back by the test!
5. **How do you prevent a bad database migration from blocking a rollback in production?**
   - Follow **Expand-and-Contract**: always deploy backward-compatible additive schema changes first so app v2 can roll back to v1 cleanly without needing destructive down-migrations.
6. **How do you authenticate GitHub Actions to AWS ECR & EKS securely without rotating static IAM keys?**
   - Configure GitHub as an **OIDC Identity Provider** in AWS IAM with a trust policy scoped to your exact repo/branch/environment, and use `aws-actions/configure-aws-credentials` with `id-token: write` to obtain short-lived STS tokens.
7. **What changed with `@MockBean` and `MockMvc` in Spring Boot 3.4+?**
   - `@MockBean` / `@SpyBean` were deprecated in favor of Spring Framework 6.2+'s **`@MockitoBean`** / **`@MockitoSpyBean`**, and **`MockMvcTester`** was introduced for fluent AssertJ-style web layer assertions.
8. **When would you use Hibernate `StatelessSession` or `@Immutable` instead of a standard `EntityManager`?**
   - Use **`StatelessSession`** for high-volume bulk imports/ETL (no L1 cache, no dirty checking, flat memory) and **`@Immutable`** for append-only/reference entities (audit logs, lookup tables) to eliminate dirty-checking snapshot overhead.
9. **What is the difference between `EntityGraph` `FETCH` and `LOAD` modes?**
   - In **`FETCH`** mode, attributes listed in the graph are fetched eagerly and *all other attributes are treated as LAZY*; in **`LOAD`** mode, listed attributes are fetched eagerly and *all other attributes keep their entity mapping's default fetch type*.
10. **Why can a Kubernetes `RollingUpdate` still cause a production outage even when every pod passes its readiness probe?**
    - Readiness probes only check **infrastructure readiness**, not **semantic health** (e.g., an endpoint returning 500s on real checkout payloads). Use **Canary Progressive Delivery (Argo Rollouts / Flagger)** coupled with Prometheus 5xx/P99 SLO analysis for automated rollback!
11. **Why did pushing a new Docker image tagged `:latest` fail to update running pods on EKS?**
    - Kubernetes nodes cache `:latest` under `imagePullPolicy: IfNotPresent` and don't see a Deployment spec change. Always tag images immutably with **Git Commit SHA** (`:sha-...`) or OCI digest (`@sha256:...`).
