# Testing & CI/CD Study Notes — Section 07

## 7. Integration, API & Contract Testing (Testcontainers & REST Assured)

> **Priority:** High

---

### 7.1 Spring Boot Test Slices vs Full Integration Tests

Spring Boot provides **Test Slices** that boot only the exact subset of the `ApplicationContext` you need—far faster than `@SpringBootTest`:

| Annotation | What Loads | What Does NOT Load | Typical Use |
| --- | --- | --- | --- |
| **`@WebMvcTest(OrderController.class)`** | `DispatcherServlet`, Controller, `MockMvc`, Filters, Security, Jackson, `@RestControllerAdvice`, Validation | `@Service`, `@Repository`, JPA, DataSource | Testing HTTP routing, `@Valid`, `400`/`401`/`403` RBAC, `ProblemDetail` error mapping |
| **`@DataJpaTest`** | Hibernate, JPA `@Entity`, Spring Data Repositories, `TestEntityManager`, Flyway | Controllers, Services, Web Server | Testing custom JPQL/native SQL, indexes, unique constraints, entity mappings |
| **`@JsonTest`** | Jackson `ObjectMapper`, custom serializers/deserializers | Everything else | Verifying date formats, `BigDecimal` formatting, backward-compatible deserialization |
| **`@SpringBootTest(webEnvironment = RANDOM_PORT)`** | **Full application** + embedded Tomcat on random port | Nothing excluded | Full Component / Black-Box API tests with **Testcontainers + REST Assured + WireMock** |

#### Spring TestContext Caching & Why `@DirtiesContext` Kills CI Speed
- Spring caches the booted `ApplicationContext` across test classes **if their context configuration key matches** (same active profiles, same `@MockitoBean` declarations, same `@TestPropertySource`).
- Adding a different `@MockitoBean` on every test class or scattering **`@DirtiesContext`** forces Spring to tear down and reboot the entire context (and HikariCP/Hibernate!) over and over—turning a 30-second test suite into a 10-minute build!
- **Best Practice:** Share a single **abstract base integration test class** (`AbstractIntegrationTest`) with unified Testcontainers + WireMock configuration so Spring boots the context **once** for the entire integration suite!

#### Modern Spring Boot 3.4+ Web & Mock Testing Updates (Frequently Asked!)
1. **`@MockitoBean` & `@MockitoSpyBean` (Replaced Deprecated `@MockBean` / `@SpyBean`):**
   - Spring Boot 3.4 deprecated `@MockBean` and `@SpyBean` in favor of Spring Framework 6.2+'s standard **`@MockitoBean`** and **`@MockitoSpyBean`**.
   - *Migration caveat:* `@MockitoBean` is declared on test class fields (or at class level via `@MockitoBean(types = ...)`), not directly on `@Configuration` classes.
2. **`MockMvcTester` (Spring Boot 3.4+ Fluent AssertJ Web Slice Testing):**
   - Modern AssertJ-native replacement for verbose `MockMvc` + Hamcrest `jsonPath` matchers inside `@WebMvcTest`:
   ```java
   @WebMvcTest(OrderController.class)
   class OrderControllerTest {
       @Autowired MockMvcTester mvc;
       @MockitoBean OrderService orderService;

       @Test
       void shouldReturn400ForInvalidPayload() {
           assertThat(mvc.post().uri("/api/v1/orders")
                   .contentType(MediaType.APPLICATION_JSON)
                   .content("""
                       {"customerId": "", "totalAmount": -5}
                       """))
               .hasStatus(HttpStatus.BAD_REQUEST)
               .bodyJson()
               .extractingPath("$.title").isEqualTo("Bad Request");
       }
   }
   ```

---

### 7.2 Testcontainers Deep Dive (Spring Boot 3.1+ `@ServiceConnection`)

**Why NEVER use H2 In-Memory DB for PostgreSQL/MySQL Tests:**
H2 masks real production bugs: PostgreSQL `JSONB`, `ILIKE`, `INSERT ... ON CONFLICT`, `FOR UPDATE SKIP LOCKED`, partial indexes, Flyway vendor-specific DDL, and transaction isolation semantics all behave differently in H2.

#### Modern Spring Boot 3.1+ Setup with `@ServiceConnection`

`@ServiceConnection` automatically discovers the Testcontainer's dynamic host/port/credentials and overrides `spring.datasource.*`, `spring.kafka.*`, `spring.data.redis.*`, or `spring.rabbitmq.*` — **no manual `@DynamicPropertySource` boilerplate needed!**

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
public abstract class AbstractIntegrationTest {

    // Static singleton container: starts ONCE per JVM across all test subclasses!
    @Container
    @ServiceConnection
    static final PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16-alpine");

    @Container
    @ServiceConnection
    static final GenericContainer<?> redis =
        new GenericContainer<>("redis:7-alpine").withExposedPorts(6379);

    @Container
    @ServiceConnection
    static final RabbitMQContainer rabbitmq =
        new RabbitMQContainer("rabbitmq:3.13-management-alpine");

    @LocalServerPort
    protected int port;

    @BeforeEach
    void setupRestAssured() {
        RestAssured.port = port;
    }
}
```

#### Testcontainers Best Practices for Fast, Reliable CI
1. **Singleton Container Pattern:** Start containers once in a `static` initializer (do NOT annotate with `@Container` if sharing across unrelated test classes without a shared superclass, or Testcontainers Ryuk cleans them up cleanly at JVM exit!).
2. **Real Flyway / Liquibase Migrations:** Let Flyway run automatically against the PostgreSQL Testcontainer on startup—proves every migration script is syntactically valid and idempotent on real Postgres!
3. **Test Data Isolation (Fast Cleanup):**
   - Do **not** annotate `@SpringBootTest` tests with `@Transactional` expecting automatic rollback when calling HTTP endpoints via REST Assured! The HTTP request runs on a **Tomcat thread** with its own transaction and **cannot see** uncommitted test-thread data (and commits independently!).
   - Instead, truncate tables between tests via `JdbcTemplate` (`TRUNCATE TABLE orders, outbox RESTART IDENTITY CASCADE`) or `@Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)`, and use unique UUIDs per test so tests stay isolated and flake-free.
4. **Testing External Services:** Use **WireMock** (`wiremock-spring-boot`) for third-party HTTP APIs (simulating `503`, timeouts, malformed payloads) and **Testcontainers** for databases, Kafka, RabbitMQ, Redis, **Keycloak** (`dasniko/testcontainers-keycloak`), and **LocalStack** (S3/SQS/DynamoDB).

---

### 7.3 REST Assured — End-to-End API, Auth & RBAC Testing

**REST Assured** provides a BDD-style (`given().when().then()`) Java DSL for black-box HTTP API testing—ideal for validating status codes, JSON contracts, headers, authentication, RBAC authorization, and SLA latency!

```java
@Test
void shouldEnforceRbacAndOnboardPartnerUnder100ms() {
    // 1. Unauthorized user without role -> 403 Forbidden
    given()
        .auth().oauth2(viewerJwt)
        .contentType(ContentType.JSON)
        .body("""
            {"partnerCode": "LOGI-01", "name": "FastFreight", "region": "APAC"}
            """)
    .when()
        .post("/api/v1/partners")
    .then()
        .statusCode(403);

    // 2. Authorized admin -> 201 Created within latency SLA
    given()
        .auth().oauth2(adminJwt)
        .header("Idempotency-Key", UUID.randomUUID().toString())
        .contentType(ContentType.JSON)
        .body("""
            {"partnerCode": "LOGI-01", "name": "FastFreight", "region": "APAC"}
            """)
    .when()
        .post("/api/v1/partners")
    .then()
        .log().ifValidationFails()
        .statusCode(201)
        .time(lessThan(100L), TimeUnit.MILLISECONDS)
        .header("Location", matchesPattern("/api/v1/partners/.*"))
        .body("partnerCode", equalTo("LOGI-01"))
        .body("status", equalTo("ACTIVE"))
        .body(matchesJsonSchemaInClasspath("schemas/partner-response.json"));
}
```

#### Useful REST Assured Features
- **`RequestSpecification` / `ResponseSpecification`:** Reuse base URI, auth headers, content types, and common assertions across tests.
- **`log().ifValidationFails()`:** Keeps CI logs clean when passing, dumps full request/response headers & body automatically on failure!
- **JSON Schema Validation (`json-schema-validator`):** Catches accidental breaking response structure changes.
- **Query/Path/Multipart Testing:** `.queryParam("page", 0).pathParam("id", id)` and `.multiPart("file", file)`.

---

### 7.4 Testing Concurrency, Race Conditions & Async Consumers

#### 1. Writing Deterministic Concurrency / Race-Condition Regression Tests
Crucial for validating optimistic locking, idempotency keys, inventory deduction, or **high-load Virtual Thread / gRPC race conditions**:

```java
@Test
void shouldHandleConcurrentRequestsWithoutRaceCondition() throws Exception {
    int threads = 32;
    CountDownLatch ready = new CountDownLatch(threads);
    CountDownLatch start = new CountDownLatch(1);
    List<Future<Integer>> futures = new ArrayList<>();

    try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
        for (int i = 0; i < threads; i++) {
            futures.add(executor.submit(() -> {
                ready.countDown();
                start.await(); // Release all 32 virtual threads simultaneously!
                return sendOrderRequest(sameIdempotencyKey);
            }));
        }
        ready.await();
        start.countDown();

        long createdCount = futures.stream()
            .map(this::getUnchecked)
            .filter(status -> status == 201)
            .count();

        // Exactly ONE request creates the order; others return cached/conflict cleanly
        assertThat(createdCount).isEqualTo(1);
    }
}
```

#### 2. Testing Async Messaging (RabbitMQ / Kafka) with Awaitility
Never use `Thread.sleep(3000)`—use **Awaitility** to poll cleanly until the consumer finishes:

```java
rabbitTemplate.convertAndSend("notifications.exchange", "email.welcome", event);

await()
    .atMost(Duration.ofSeconds(5))
    .pollInterval(Duration.ofMillis(100))
    .untilAsserted(() -> {
        assertThat(notificationLogRepo.findByEventId(event.id()))
            .isPresent()
            .get()
            .extracting(NotificationLog::getStatus)
            .isEqualTo(DeliveryStatus.SENT);
    });
```

---

### 7.5 Regression, Contract & Cross-Browser Testing

- **Regression Testing:** Every bug fix (especially concurrency, security, or serialization fixes) MUST include a failing **regression test** that reproduces the exact bug before the fix and runs automatically in CI forever after.
- **Contract Testing (Pact / Spring Cloud Contract / OpenAPI Diff):** Verifies producer–consumer HTTP & Kafka/RabbitMQ event contracts in CI without needing a full multi-service staging environment.
- **Cross-Browser UI Testing (Playwright / Cypress):** For React dashboards, run headless browser tests across **Chromium, Firefox, and WebKit** in CI (matrix job) against mocked or containerized backend APIs to catch CSS/DOM/CORS/cookie incompatibilities before release.
