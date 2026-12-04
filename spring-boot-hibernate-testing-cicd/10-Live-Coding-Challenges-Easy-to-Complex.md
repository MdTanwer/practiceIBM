# Spring Boot, Hibernate & Testing — Section 10

## 10. Live Coding Challenges (10 Problems: Easy → Complex) for 4+ YOE Java Backend Interviews

> **How to use this guide:** Attempt each challenge **before** reading the reference code. Build the production classes **and** the tests yourself, narrate your design trade-offs out loud (as in a live interview), then compare against the **Concept Clarity**, **4 YOE Traps**, **Reference Code**, **Test Suite**, and **Follow-Up Questions**.

---

### Master Topic List & Concept Coverage Map

Every core Spring Boot, Hibernate/JPA, Security, Concurrency, and Testing concept expected at **4+ years of experience** is covered across these 10 challenges:

| Concept Area | Specific Topics Covered | Practiced In |
| --- | --- | --- |
| **1. Spring Core & IoC** | Constructor DI (Spring 4.3+ no `@Autowired`), Strategy Pattern (`List<T>`/`Map`), `@Primary` vs `@Qualifier`, Singleton-injecting-Prototype (`ObjectProvider`), Bean Lifecycle (`@PostConstruct` vs `ApplicationReadyEvent`) | [Challenge 1](#challenge-1-easy-pluggable-discount-pricing-engine), [Challenge 2](#challenge-2-easy-type-safe-config-conditional-auto-configuration--scoped-bean-pitfall) |
| **2. Spring Boot Internals & Config** | `@ConfigurationProperties` (`record` + `@Validated` fail-fast) vs `@Value`, `@ConditionalOnProperty`, `@ConditionalOnMissingBean`, `@Profile`, custom starter/auto-config patterns | [Challenge 2](#challenge-2-easy-type-safe-config-conditional-auto-configuration--scoped-bean-pitfall) |
| **3. REST APIs, Validation & Filters** | Immutable DTO `record`s vs Entities, nested `@Valid`, custom `ConstraintValidator`, `@RestControllerAdvice` + RFC 9457 `ProblemDetail`, `OncePerRequestFilter` + SLF4J `MDC` correlation ID | [Challenge 3](#challenge-3-easymedium-order-rest-api-custom-validation-mdc-filter--problemdetail) |
| **4. Spring AOP & `@Async`** | Runtime proxies (CGLIB vs JDK Dynamic Proxy), custom `@Aspect` (`@Around`), self-invocation & `private`/`final` pitfalls, custom `ThreadPoolTaskExecutor` for `@Async` | [Challenge 4](#challenge-4-medium-custom-spring-aop-aspect--async-execution-pitfalls) |
| **5. Spring Security 6+ & RBAC** | Stateless `SecurityFilterChain` lambda DSL, `401 Unauthorized` vs `403 Forbidden`, `@EnableMethodSecurity`, `@PreAuthorize` ownership check (IDOR prevention) | [Challenge 5](#challenge-5-medium-spring-security-6-stateless-rbac--idor-prevention) |
| **6. JPA & Hibernate Internals** | `open-in-view=false` (OSIV), `LAZY` vs `EAGER`, Hibernate-safe `equals`/`hashCode`, N+1 fixes (`JOIN FETCH`, `@EntityGraph`), Two-Query ID-first pagination (avoiding `HHH90003004`), `@Transactional(readOnly = true)`, `@SoftDelete` | [Challenge 6](#challenge-6-medium-jpahibernate-n1-bug-hunt-two-query-pagination--soft-delete) |
| **7. External HTTP & Resilience** | Modern `RestClient`, explicit connect/read timeouts, propagating correlation headers, retrying `5xx`/timeouts while never retrying `4xx` | [Challenge 7](#challenge-7-mediumhard-resilient-external-http-client-restclient--timeouts--wiremock) |
| **8. Transactions & Domain Events** | Checked-exception `rollbackFor`, AOP proxy self-invocation bug, `Propagation.REQUIRES_NEW` (and HikariCP pool deadlock risk), `@TransactionalEventListener(AFTER_COMMIT)`, `TransactionTemplate` | [Challenge 8](#challenge-8-mediumhard-transactional-deep-dive-rollback-requires_new--after_commit-events), [Challenge 10](#challenge-10-complex-resilient-payment-transactional-outbox-skip-locked--rate-limiter) |
| **9. Concurrency, Locking & Idempotency** | Lost Updates, `@Version` optimistic locking + retry vs Atomic Conditional `UPDATE` vs `PESSIMISTIC_WRITE`, DB `UNIQUE` idempotency keys, thread-safe Token Bucket (`ConcurrentHashMap.compute`) | [Challenge 9](#challenge-9-hard-flash-sale-inventory-reservation-concurrency-locking--idempotency), [Challenge 10](#challenge-10-complex-resilient-payment-transactional-outbox-skip-locked--rate-limiter) |
| **10. Distributed Microservices Patterns** | Avoiding HTTP inside `@Transactional`, Transactional Outbox Pattern, PostgreSQL `FOR UPDATE SKIP LOCKED` for multi-pod workers, deterministic `Clock` injection | [Challenge 10](#challenge-10-complex-resilient-payment-transactional-outbox-skip-locked--rate-limiter) |
| **11. Testing Mastery (Full Pyramid)** | JUnit 5 + `@ParameterizedTest` + AssertJ, Mockito (`@Mock`, `ArgumentCaptor`), `ApplicationContextRunner`, `@WebMvcTest` + `MockMvcTester` + `@MockitoBean`, `spring-security-test` (`@WithMockUser`), `@DataJpaTest` + `flush/clear` + Hibernate `Statistics`, WireMock, `@SpringBootTest` TX tests, Multi-threaded `ExecutorService` + `CountDownLatch`, Testcontainers `@ServiceConnection` | All 10 Challenges |

---

### Challenge Progression Roadmap

| # | Difficulty | Time Box | Challenge Name | Primary Test Type |
| --- | --- | --- | --- | --- |
| **1** | Easy | 20 min | Pluggable Discount Pricing Engine | Pure JUnit 5 + `@ParameterizedTest` + Mockito |
| **2** | Easy | 20 min | Type-Safe Config, Conditional Beans & Scoped Bean Pitfall | `ApplicationContextRunner` + Prototype Test |
| **3** | Easy–Medium | 30 min | Order REST API, Custom Validation, MDC Filter & `ProblemDetail` | `@WebMvcTest` + `MockMvcTester` + `@MockitoBean` |
| **4** | Medium | 25 min | Custom Spring AOP Aspect & `@Async` Pitfalls | Proxy / AOP Interception & Async Tests |
| **5** | Medium | 25 min | Spring Security 6+ Stateless RBAC & IDOR Prevention | `@WebMvcTest` + `@WithMockUser` Security Tests |
| **6** | Medium | 30 min | JPA/Hibernate N+1 Bug Hunt, Two-Query Pagination & Soft Delete | `@DataJpaTest` + Hibernate `Statistics` SQL Count |
| **7** | Medium–Hard | 30 min | Resilient External HTTP Client (`RestClient` + Timeouts + Retries) | WireMock Stubbing (`200`, `503` retry, `400`, timeout) |
| **8** | Medium–Hard | 35 min | `@Transactional` Deep Dive: Rollback, `REQUIRES_NEW` & `AFTER_COMMIT` | `@SpringBootTest` Real TX Boundary Test |
| **9** | Hard | 40 min | Flash-Sale Inventory Reservation (Locking + Idempotency) | Multi-threaded `ExecutorService` + `CountDownLatch` |
| **10** | Complex | 45 min | Resilient Payment + Transactional Outbox (`SKIP LOCKED`) + Rate Limiter | Deterministic `Clock` + Concurrency + Testcontainers |

---

## Challenge 1 (Easy): Pluggable Discount Pricing Engine

> **Time box:** 20 min | **Concepts:** Spring Constructor DI (no `@Autowired`), Strategy Pattern (`List<T>`/`Map`), `BigDecimal`, pure unit tests

### Concept Clarity
- Since **Spring 4.3**, if a bean has a **single constructor**, `@Autowired` is optional.
- Injecting `List<DiscountStrategy>` (or `Map<String, DiscountStrategy>`) lets Spring automatically discover all implementations—adding a new discount type later requires **zero changes** to `PricingService` (Open/Closed Principle).
- Always use `BigDecimal` (constructed from `String` or `BigDecimal.valueOf`, never `new BigDecimal(double)`) and compare values with `.compareTo()` (not `.equals()`, which also compares scale).

### Problem Statement
Build `PricingService.calculateFinalPrice(BigDecimal baseAmount, DiscountType type, BigDecimal discountValue)`:
1. `NONE`: 0% discount.
2. `PERCENTAGE`: `discountValue`% off, must be in `[0, 50]` (else `InvalidDiscountException`).
3. `FLAT`: subtract `discountValue` (`>= 0`, else `InvalidDiscountException`); floor final price at `0.00`.
4. `VIP`: 20% off if `baseAmount >= 100.00`, else 5% off.
5. Reject `null`/negative `baseAmount` (`IllegalArgumentException`) and unknown type (`UnsupportedDiscountTypeException`). Round final price to 2 decimal places (`RoundingMode.HALF_UP`).

### 4 YOE Traps Interviewers Watch For
- Using `double`/`float` for money or `if/else` chains inside `PricingService`.
- Using `@Autowired` field injection (breaks `final` immutability and forces reflection in unit tests).
- Booting `@SpringBootTest` just to unit test pure business logic.

### Reference Implementation

```java
public enum DiscountType { NONE, PERCENTAGE, FLAT, VIP }

public class InvalidDiscountException extends RuntimeException {
    public InvalidDiscountException(String message) { super(message); }
}

public class UnsupportedDiscountTypeException extends RuntimeException {
    public UnsupportedDiscountTypeException(String message) { super(message); }
}

public interface DiscountStrategy {
    DiscountType supportedType();
    BigDecimal apply(BigDecimal baseAmount, BigDecimal discountValue);
}

@Component
public class NoneDiscountStrategy implements DiscountStrategy {
    @Override public DiscountType supportedType() { return DiscountType.NONE; }
    @Override public BigDecimal apply(BigDecimal baseAmount, BigDecimal discountValue) { return baseAmount; }
}

@Component
public class PercentageDiscountStrategy implements DiscountStrategy {
    private static final BigDecimal MAX_PERCENT = new BigDecimal("50");
    private static final BigDecimal HUNDRED = new BigDecimal("100");

    @Override public DiscountType supportedType() { return DiscountType.PERCENTAGE; }

    @Override
    public BigDecimal apply(BigDecimal baseAmount, BigDecimal discountValue) {
        if (discountValue == null
                || discountValue.compareTo(BigDecimal.ZERO) < 0
                || discountValue.compareTo(MAX_PERCENT) > 0) {
            throw new InvalidDiscountException("Percentage discount must be between 0 and 50");
        }
        BigDecimal multiplier = HUNDRED.subtract(discountValue)
                .divide(HUNDRED, 6, RoundingMode.HALF_UP);
        return baseAmount.multiply(multiplier);
    }
}

@Component
public class FlatDiscountStrategy implements DiscountStrategy {
    @Override public DiscountType supportedType() { return DiscountType.FLAT; }

    @Override
    public BigDecimal apply(BigDecimal baseAmount, BigDecimal discountValue) {
        if (discountValue == null || discountValue.compareTo(BigDecimal.ZERO) < 0) {
            throw new InvalidDiscountException("Flat discount cannot be null or negative");
        }
        return baseAmount.subtract(discountValue).max(BigDecimal.ZERO);
    }
}

@Component
public class VipDiscountStrategy implements DiscountStrategy {
    private static final BigDecimal THRESHOLD = new BigDecimal("100.00");
    private static final BigDecimal HIGH_RATE = new BigDecimal("0.80");
    private static final BigDecimal LOW_RATE = new BigDecimal("0.95");

    @Override public DiscountType supportedType() { return DiscountType.VIP; }

    @Override
    public BigDecimal apply(BigDecimal baseAmount, BigDecimal discountValue) {
        BigDecimal rate = baseAmount.compareTo(THRESHOLD) >= 0 ? HIGH_RATE : LOW_RATE;
        return baseAmount.multiply(rate);
    }
}

@Service
public class PricingService {

    private final Map<DiscountType, DiscountStrategy> strategies;

    // Single constructor (Spring 4.3+): @Autowired is NOT required
    public PricingService(List<DiscountStrategy> strategyList) {
        this.strategies = strategyList.stream()
                .collect(Collectors.toUnmodifiableMap(
                        DiscountStrategy::supportedType,
                        Function.identity()
                ));
    }

    public BigDecimal calculateFinalPrice(
            BigDecimal baseAmount, DiscountType discountType, BigDecimal discountValue) {
        if (baseAmount == null || baseAmount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Base amount must be non-null and >= 0");
        }
        DiscountStrategy strategy = discountType == null ? null : strategies.get(discountType);
        if (strategy == null) {
            throw new UnsupportedDiscountTypeException("Unsupported discount type: " + discountType);
        }
        return strategy.apply(baseAmount, discountValue).setScale(2, RoundingMode.HALF_UP);
    }
}
```

### Reference Unit Tests (JUnit 5 + AssertJ + Mockito)

```java
class DiscountStrategiesTest {

    private final PercentageDiscountStrategy percentage = new PercentageDiscountStrategy();
    private final FlatDiscountStrategy flat = new FlatDiscountStrategy();
    private final VipDiscountStrategy vip = new VipDiscountStrategy();

    @ParameterizedTest(name = "base={0}, pct={1} => expected={2}")
    @CsvSource({
            "100.00, 10, 90.00",
            "33.33,  10, 30.00",
            "200.00, 50, 100.00",
            "50.00,   0, 50.00"
    })
    void percentageStrategy_validValues(String base, String pct, String expected) {
        BigDecimal result = percentage.apply(new BigDecimal(base), new BigDecimal(pct))
                .setScale(2, RoundingMode.HALF_UP);
        assertThat(result).isEqualByComparingTo(expected);
    }

    @ParameterizedTest
    @ValueSource(strings = {"-0.01", "50.01", "100"})
    void percentageStrategy_invalidValues_throws(String invalidPct) {
        assertThatThrownBy(() -> percentage.apply(new BigDecimal("100.00"), new BigDecimal(invalidPct)))
                .isInstanceOf(InvalidDiscountException.class);
    }

    @Test
    void flatStrategy_discountExceedsBase_floorsAtZero() {
        assertThat(flat.apply(new BigDecimal("15.00"), new BigDecimal("25.00")))
                .isEqualByComparingTo("0.00");
    }

    @ParameterizedTest
    @CsvSource({"99.99, 94.99", "100.00, 80.00", "250.00, 200.00"})
    void vipStrategy_appliesTieredDiscount(String base, String expected) {
        BigDecimal result = vip.apply(new BigDecimal(base), null).setScale(2, RoundingMode.HALF_UP);
        assertThat(result).isEqualByComparingTo(expected);
    }
}

@ExtendWith(MockitoExtension.class)
class PricingServiceTest {

    @Mock private DiscountStrategy mockPercentStrategy;
    private PricingService pricingService;

    @BeforeEach
    void setUp() {
        when(mockPercentStrategy.supportedType()).thenReturn(DiscountType.PERCENTAGE);
        pricingService = new PricingService(List.of(mockPercentStrategy));
    }

    @Test
    void delegatesAndRoundsHalfUpToExactScale() {
        when(mockPercentStrategy.apply(new BigDecimal("33.33"), new BigDecimal("10")))
                .thenReturn(new BigDecimal("29.997"));

        BigDecimal result = pricingService.calculateFinalPrice(
                new BigDecimal("33.33"), DiscountType.PERCENTAGE, new BigDecimal("10"));

        assertThat(result).isEqualTo(new BigDecimal("30.00")); // checks BOTH value & scale
        verify(mockPercentStrategy).apply(new BigDecimal("33.33"), new BigDecimal("10"));
    }

    @Test
    void negativeBaseAmount_throwsWithoutCallingStrategy() {
        assertThatThrownBy(() -> pricingService.calculateFinalPrice(
                new BigDecimal("-1.00"), DiscountType.PERCENTAGE, BigDecimal.TEN))
                .isInstanceOf(IllegalArgumentException.class);
        verify(mockPercentStrategy, never()).apply(any(), any());
    }
}
```

### Follow-Up Questions
1. *What if two beans declare the same `DiscountType`?* → `Collectors.toUnmodifiableMap` fails fast at startup (`IllegalStateException`), preventing silent bugs.
2. *When would you use `@Qualifier` vs `@Primary` instead of `List<T>`?* → When injecting a single collaborator with a default fallback (`@Primary`) and explicit overrides (`@Qualifier`).

---

## Challenge 2 (Easy): Type-Safe Config, Conditional Auto-Configuration & Scoped Bean Pitfall

> **Time box:** 20 min | **Concepts:** `@ConfigurationProperties` + `@Validated`, `@ConditionalOnProperty`, `@ConditionalOnMissingBean`, `ObjectProvider` (prototype-in-singleton), `ApplicationContextRunner`

### Concept Clarity
- **`@ConfigurationProperties` vs `@Value`:** `@ConfigurationProperties` binds a strongly typed, immutable `record` with Bean Validation (`@Validated`) so misconfigured properties **fail fast at startup** instead of crashing in production.
- **How Spring Boot Auto-Configuration works:** Uses `@ConditionalOnProperty` (feature toggle) and `@ConditionalOnMissingBean` (back off whenever the application defines its own custom bean).
- **Singleton-injecting-Prototype trap:** If a `@Service` (singleton) directly injects a `@Scope("prototype")` bean via constructor, Spring injects it **only once at startup**—it behaves like a singleton! Fix cleanly using `ObjectProvider<T>` (zero reflection, zero CGLIB proxy overhead).

### Problem Statement
1. Bind `app.notification.*` (`provider` = `console` or `smtp`, `maxRetries` between `1` and `5`, `timeout` non-null `Duration`) into a validated immutable `@ConfigurationProperties` record.
2. Auto-configure a `NotificationSender` bean:
   - Default to `ConsoleNotificationSender` when `app.notification.provider=console` (or property omitted via `matchIfMissing = true`).
   - Switch to `SmtpNotificationSender` when `app.notification.provider=smtp`.
   - Always back off (`@ConditionalOnMissingBean`) if the user registers their own `NotificationSender` bean.
3. Build a singleton `ReportExportService` that needs a fresh stateful `ExportContext` (`@Scope("prototype")`) per invocation without leaking state between requests.
4. Test the conditional wiring & validation with **`ApplicationContextRunner`** (runs in ~50ms, no Tomcat startup!).

### 4 YOE Traps Interviewers Watch For
- Injecting `ExportContext` directly into `ReportExportService` constructor (turns prototype into a shared mutable singleton — race condition!).
- Forgetting `@Validated` on `@ConfigurationProperties` or using mutable setters when immutable `record` binding works out of the box in Spring Boot 3+.
- Putting `@Transactional` on `@PostConstruct` (remember: `@PostConstruct` runs **before** AOP proxies are created — use `@EventListener(ApplicationReadyEvent.class)` instead!).

### Reference Implementation

```java
@Validated
@ConfigurationProperties(prefix = "app.notification")
public record NotificationProperties(
        @NotBlank String provider,
        @Min(1) @Max(5) int maxRetries,
        @NotNull Duration timeout
) {}

public interface NotificationSender {
    String send(String recipient, String message);
}

public class ConsoleNotificationSender implements NotificationSender {
    @Override public String send(String recipient, String message) {
        return "CONSOLE:" + recipient;
    }
}

public class SmtpNotificationSender implements NotificationSender {
    private final NotificationProperties props;
    public SmtpNotificationSender(NotificationProperties props) { this.props = props; }
    @Override public String send(String recipient, String message) {
        return "SMTP(retries=" + props.maxRetries() + "):" + recipient;
    }
}

@Configuration(proxyBeanMethods = false) // Lite mode: faster startup, no CGLIB subclass needed!
@EnableConfigurationProperties(NotificationProperties.class)
public class NotificationAutoConfig {

    @Bean
    @ConditionalOnMissingBean(NotificationSender.class)
    @ConditionalOnProperty(prefix = "app.notification", name = "provider",
            havingValue = "smtp")
    public NotificationSender smtpNotificationSender(NotificationProperties props) {
        return new SmtpNotificationSender(props);
    }

    @Bean
    @ConditionalOnMissingBean(NotificationSender.class)
    @ConditionalOnProperty(prefix = "app.notification", name = "provider",
            havingValue = "console", matchIfMissing = true)
    public NotificationSender consoleNotificationSender() {
        return new ConsoleNotificationSender();
    }
}
```

```java
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class ExportContext {
    private final UUID executionId = UUID.randomUUID();
    public UUID getExecutionId() { return executionId; }
}

@Service
public class ReportExportService {

    private final ObjectProvider<ExportContext> exportContextProvider;

    public ReportExportService(ObjectProvider<ExportContext> exportContextProvider) {
        this.exportContextProvider = exportContextProvider;
    }

    public UUID runExport() {
        // Fetches a brand-new prototype instance on EVERY call!
        ExportContext ctx = exportContextProvider.getObject();
        return ctx.getExecutionId();
    }
}
```

### Reference Tests (`ApplicationContextRunner` + Prototype Proof)

```java
class NotificationAutoConfigTest {

    private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
            .withUserConfiguration(NotificationAutoConfig.class);

    @Test
    void defaultsToConsoleSenderWhenPropertyMissing() {
        contextRunner
                .withPropertyValues(
                        "app.notification.provider=console",
                        "app.notification.max-retries=3",
                        "app.notification.timeout=2s")
                .run(ctx -> {
                    assertThat(ctx).hasSingleBean(NotificationSender.class);
                    assertThat(ctx.getBean(NotificationSender.class))
                            .isInstanceOf(ConsoleNotificationSender.class);
                });
    }

    @Test
    void switchesToSmtpWhenConfigured() {
        contextRunner
                .withPropertyValues(
                        "app.notification.provider=smtp",
                        "app.notification.max-retries=4",
                        "app.notification.timeout=5s")
                .run(ctx -> assertThat(ctx.getBean(NotificationSender.class))
                        .isInstanceOf(SmtpNotificationSender.class));
    }

    @Test
    void backsOffWhenUserDefinesCustomNotificationSender() {
        contextRunner
                .withUserConfiguration(CustomSenderConfig.class)
                .withPropertyValues(
                        "app.notification.provider=smtp",
                        "app.notification.max-retries=2",
                        "app.notification.timeout=1s")
                .run(ctx -> {
                    assertThat(ctx).hasSingleBean(NotificationSender.class);
                    assertThat(ctx.getBean(NotificationSender.class).send("a@b.com", "hi"))
                            .isEqualTo("CUSTOM:a@b.com");
                });
    }

    @Test
    void invalidRetries_failsFastAtContextStartup() {
        contextRunner
                .withPropertyValues(
                        "app.notification.provider=smtp",
                        "app.notification.max-retries=99", // violates @Max(5)!
                        "app.notification.timeout=1s")
                .run(ctx -> assertThat(ctx).hasFailed());
    }

    @Test
    void prototypeBeanViaObjectProvider_createsFreshInstanceEachCall() {
        new ApplicationContextRunner()
                .withBean(ExportContext.class, bd -> bd.setScope(ConfigurableBeanFactory.SCOPE_PROTOTYPE))
                .withBean(ReportExportService.class)
                .run(ctx -> {
                    ReportExportService svc = ctx.getBean(ReportExportService.class);
                    assertThat(svc.runExport()).isNotEqualTo(svc.runExport());
                });
    }

    @Configuration
    static class CustomSenderConfig {
        @Bean
        NotificationSender customSender() {
            return (recipient, msg) -> "CUSTOM:" + recipient;
        }
    }
}
```

### Follow-Up Questions
1. *Why `proxyBeanMethods = false` on `@Configuration`?* → Skips CGLIB subclassing of the config class (faster startup, lower memory), which is safe as long as `@Bean` methods receive dependencies via parameters rather than calling each other directly.
2. *Does Spring call `@PreDestroy` on `prototype` beans?* → **No!** Spring hands off prototype lifecycle to the caller; the caller is responsible for cleanup.

---

## Challenge 3 (Easy–Medium): Order REST API, Custom Validation, MDC Filter & `ProblemDetail`

> **Time box:** 30 min | **Concepts:** REST status codes, DTOs, custom `ConstraintValidator`, `OncePerRequestFilter` + SLF4J `MDC`, `@RestControllerAdvice` + RFC 9457 `ProblemDetail`, `@WebMvcTest`

### Concept Clarity
- **`Filter` vs `HandlerInterceptor`:** A `OncePerRequestFilter` runs at the Servlet level **before** `DispatcherServlet` and Spring Security—ideal for `X-Correlation-Id` / `MDC` logging so even `401`/`404` responses carry the trace ID (always `MDC.clear()` in `finally` to prevent thread-pool pollution!).
- **RFC 9457 `ProblemDetail`:** Native to Spring 6 / Spring Boot 3+, gives consistent machine-readable error responses (`type`, `title`, `status`, `detail`, plus custom `errors` map).
- **`@WebMvcTest` + `MockMvcTester` + `@MockitoBean`:** Tests routing, JSON serialization, `@Valid`, custom validators, filters, and `@RestControllerAdvice` without starting JPA or the full application context.

### Problem Statement
1. `POST /api/v1/orders` — validates `customerId`, non-empty `items` (`sku`, `quantity >= 1`), and `currency` using a **custom annotation `@SupportedCurrency`** (`USD`, `EUR`, `INR`). Returns **`201 Created`** + `Location` header.
2. `PATCH /api/v1/orders/{id}/cancel` — returns `404` if missing, **`409 Conflict`** if already `SHIPPED`, formatted as RFC 9457 `ProblemDetail`.
3. Add a `CorrelationIdFilter` (`OncePerRequestFilter`) that reads incoming `X-Correlation-Id` (or generates a UUID), puts it into `MDC`, echoes it in the response header, and cleans up `MDC` in `finally`.
4. Write a `@WebMvcTest` verifying all happy, validation, conflict, and correlation-ID paths.

### Reference Implementation

```java
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = SupportedCurrencyValidator.class)
public @interface SupportedCurrency {
    String message() default "Unsupported currency (allowed: USD, EUR, INR)";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class SupportedCurrencyValidator implements ConstraintValidator<SupportedCurrency, String> {
    private static final Set<String> ALLOWED = Set.of("USD", "EUR", "INR");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value != null && ALLOWED.contains(value.toUpperCase());
    }
}

public record CreateOrderRequest(
        @NotBlank String customerId,
        @SupportedCurrency String currency,
        @NotEmpty List<@Valid OrderItemRequest> items
) {}

public record OrderItemRequest(@NotBlank String sku, @Min(1) int quantity) {}
public record OrderResponse(UUID id, String customerId, String currency, OrderStatus status) {}
public enum OrderStatus { PENDING, SHIPPED, CANCELLED }
```

```java
@Component
public class CorrelationIdFilter extends OncePerRequestFilter {
    public static final String HEADER = "X-Correlation-Id";
    public static final String MDC_KEY = "correlationId";

    @Override
    protected void doFilterInternal(
            HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String cid = Optional.ofNullable(request.getHeader(HEADER))
                .filter(s -> !s.isBlank())
                .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put(MDC_KEY, cid);
        response.setHeader(HEADER, cid);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.remove(MDC_KEY); // CRITICAL: prevent leaking into reused Tomcat threads!
        }
    }
}
```

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService orderService;
    public OrderController(OrderService orderService) { this.orderService = orderService; }

    @PostMapping
    public ResponseEntity<OrderResponse> create(
            @Valid @RequestBody CreateOrderRequest request,
            UriComponentsBuilder uriBuilder) {
        OrderResponse created = orderService.createOrder(request);
        URI location = uriBuilder.path("/api/v1/orders/{id}").buildAndExpand(created.id()).toUri();
        return ResponseEntity.created(location).body(created);
    }

    @PatchMapping("/{id}/cancel")
    public OrderResponse cancel(@PathVariable UUID id) {
        return orderService.cancelOrder(id);
    }
}

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ProblemDetail handleNotFound(OrderNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Order Not Found");
        return pd;
    }

    @ExceptionHandler(IllegalOrderStateException.class)
    public ProblemDetail handleConflict(IllegalOrderStateException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
        pd.setTitle("Invalid Order State");
        return pd;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setTitle("Validation Error");
        Map<String, String> errors = ex.getBindingResult().getFieldErrors().stream()
                .collect(Collectors.toMap(
                        FieldError::getField,
                        fe -> Objects.requireNonNullElse(fe.getDefaultMessage(), "invalid"),
                        (a, b) -> a
                ));
        pd.setProperty("errors", errors);
        return pd;
    }
}
```

### Reference Tests (`@WebMvcTest` + `MockMvcTester` + `@MockitoBean`)

```java
@WebMvcTest(OrderController.class)
@Import({GlobalExceptionHandler.class, CorrelationIdFilter.class})
class OrderControllerWebMvcTest {

    @Autowired private MockMvcTester mvc;
    @MockitoBean private OrderService orderService;

    @Test
    void createOrder_validPayload_returns201LocationAndCorrelationId() {
        UUID id = UUID.randomUUID();
        when(orderService.createOrder(any()))
                .thenReturn(new OrderResponse(id, "cust-1", "USD", OrderStatus.PENDING));

        assertThat(mvc.post().uri("/api/v1/orders")
                .header("X-Correlation-Id", "trace-abc-123")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                        {"customerId":"cust-1","currency":"USD","items":[{"sku":"SKU-1","quantity":2}]}
                        """))
                .hasStatus(HttpStatus.CREATED)
                .headers()
                .containsValue("Location", "http://localhost/api/v1/orders/" + id)
                .containsValue("X-Correlation-Id", "trace-abc-123");
    }

    @Test
    void createOrder_unsupportedCurrencyAndInvalidNestedItem_returns400ProblemDetail() {
        assertThat(mvc.post().uri("/api/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                        {"customerId":"cust-1","currency":"XYZ","items":[{"sku":"SKU-1","quantity":0}]}
                        """))
                .hasStatus(HttpStatus.BAD_REQUEST)
                .bodyJson()
                .extractingPath("$.errors.currency").asString().contains("Unsupported currency");

        verifyNoInteractions(orderService);
    }

    @Test
    void cancelOrder_shippedOrder_returns409ProblemDetail() {
        UUID id = UUID.randomUUID();
        when(orderService.cancelOrder(id))
                .thenThrow(new IllegalOrderStateException("Already shipped"));

        assertThat(mvc.patch().uri("/api/v1/orders/{id}/cancel", id))
                .hasStatus(HttpStatus.CONFLICT)
                .bodyJson()
                .extractingPath("$.title").isEqualTo("Invalid Order State");
    }
}
```

### Follow-Up Questions
1. *Why `OncePerRequestFilter` instead of plain `jakarta.servlet.Filter`?* → Guarantees the filter executes only once per HTTP request even across internal servlet forwards/error dispatches.
2. *What happens to `MDC` when you offload work to `@Async`?* → `MDC` is `ThreadLocal`-based, so it does **not** cross threads automatically unless you configure a `TaskDecorator` on `ThreadPoolTaskExecutor` (or use Micrometer Context Propagation).

---

## Challenge 4 (Medium): Custom Spring AOP Aspect & `@Async` Execution Pitfalls

> **Time box:** 25 min | **Concepts:** Spring AOP (`@Aspect`, `@Around`), CGLIB vs JDK proxies, self-invocation pitfall, `@Async` custom `ThreadPoolTaskExecutor` + `TaskDecorator`

### Concept Clarity
- Spring AOP works via **runtime proxies** (CGLIB subclass by default in Spring Boot).
- A proxy can ONLY intercept **external calls** on **non-private, non-final** methods! Calling `this.method()` bypasses the proxy completely—affecting `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`, and custom `@Aspect`s alike.
- Enabling `@EnableAsync` without configuring a `ThreadPoolTaskExecutor` falls back to `SimpleAsyncTaskExecutor` (spawns unbounded threads!) unless Virtual Threads are enabled. Always define a bounded pool + `TaskDecorator` to propagate `MDC`!

### Problem Statement
1. Create a custom annotation `@TrackLatency(metricName = "...")` and a Spring AOP `@Aspect` that measures execution time (even when an exception is thrown!) and records it to a `LatencyRecorder` collaborator.
2. Configure a bounded `ThreadPoolTaskExecutor` bean for `@Async` that propagates `MDC` context to worker threads.
3. Write tests proving:
   - Calling an annotated method **through the Spring proxy** triggers the aspect and records latency (both on normal return and exception).
   - Calling an annotated method via **self-invocation** (`this.inner()`) does **NOT** trigger the aspect (demonstrating deep proxy understanding).
   - `@Async` runs on a different thread name prefix (`async-worker-`) with `MDC` preserved.

### Reference Implementation

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface TrackLatency {
    String value();
}

public interface LatencyRecorder {
    void record(String metricName, long durationNanos, boolean success);
}

@Aspect
@Component
public class LatencyTrackingAspect {

    private final LatencyRecorder recorder;

    public LatencyTrackingAspect(LatencyRecorder recorder) {
        this.recorder = recorder;
    }

    @Around("@annotation(trackLatency)")
    public Object measure(ProceedingJoinPoint pjp, TrackLatency trackLatency) throws Throwable {
        long start = System.nanoTime();
        boolean success = false;
        try {
            Object result = pjp.proceed();
            success = true;
            return result;
        } finally {
            recorder.record(trackLatency.value(), System.nanoTime() - start, success);
        }
    }
}

@Service
public class ReportGeneratorService {

    @TrackLatency("report.generate")
    public String generateReport(boolean fail) {
        if (fail) throw new IllegalStateException("DB unreachable");
        return "PDF_BYTES";
    }

    // Demonstrates the classic AOP self-invocation pitfall!
    public String generateViaSelfInvocation() {
        return this.generateReport(false); // bypasses CGLIB proxy!
    }
}

@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("appAsyncExecutor")
    public ThreadPoolTaskExecutor appAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-worker-");
        // Propagate SLF4J MDC across thread boundary!
        executor.setTaskDecorator(runnable -> {
            Map<String, String> contextMap = MDC.getCopyOfContextMap();
            return () -> {
                if (contextMap != null) MDC.setContextMap(contextMap);
                try {
                    runnable.run();
                } finally {
                    MDC.clear();
                }
            };
        });
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(15);
        executor.initialize();
        return executor;
    }
}
```

### Reference Tests (Fast Proxy AOP Test + Async MDC Propagation Test)

```java
@ExtendWith(MockitoExtension.class)
class LatencyTrackingAspectTest {

    @Mock private LatencyRecorder recorder;
    private ReportGeneratorService proxiedService;

    @BeforeEach
    void setUp() {
        // AspectJProxyFactory tests Spring AOP proxies in <10ms WITHOUT @SpringBootTest!
        AspectJProxyFactory factory = new AspectJProxyFactory(new ReportGeneratorService());
        factory.addAspect(new LatencyTrackingAspect(recorder));
        proxiedService = factory.getProxy();
    }

    @Test
    void externalCall_recordsSuccessLatency() {
        assertThat(proxiedService.generateReport(false)).isEqualTo("PDF_BYTES");
        verify(recorder).record(eq("report.generate"), anyLong(), eq(true));
    }

    @Test
    void externalCallThrowingException_stillRecordsFailureLatency() {
        assertThatThrownBy(() -> proxiedService.generateReport(true))
                .isInstanceOf(IllegalStateException.class);
        verify(recorder).record(eq("report.generate"), anyLong(), eq(false));
    }

    @Test
    void selfInvocation_bypassesSpringAopProxy() {
        assertThat(proxiedService.generateViaSelfInvocation()).isEqualTo("PDF_BYTES");
        // Proves why self-invocation breaks @TrackLatency / @Transactional / @Async!
        verifyNoInteractions(recorder);
    }
}

class AsyncMdcPropagationTest {

    @Test
    void asyncExecutor_propagatesMdcToWorkerThread() throws Exception {
        ThreadPoolTaskExecutor executor = new AsyncConfig().appAsyncExecutor();
        try {
            MDC.put("correlationId", "req-777");
            CompletableFuture<String> future = CompletableFuture.supplyAsync(
                    () -> Thread.currentThread().getName() + ":" + MDC.get("correlationId"),
                    executor);
            String result = future.get(2, TimeUnit.SECONDS);
            assertThat(result).startsWith("async-worker-").endsWith(":req-777");
        } finally {
            MDC.clear();
            executor.shutdown();
        }
    }
}
```

### Follow-Up Questions
1. *What happens to uncaught exceptions in a `void @Async` method?* → They are swallowed unless you register an `AsyncUncaughtExceptionHandler` via `AsyncConfigurer` (or return `CompletableFuture<T>`).
2. *Why use `AspectJProxyFactory` in unit tests?* → Lets you verify real Spring AOP pointcuts and proxy behavior in milliseconds without loading the full Spring context.

---

## Challenge 5 (Medium): Spring Security 6+ Stateless RBAC & IDOR Prevention

> **Time box:** 25 min | **Concepts:** Spring Security 6+ `SecurityFilterChain`, stateless REST security, `401` vs `403`, `@EnableMethodSecurity`, `@PreAuthorize` ownership check (preventing IDOR)

### Concept Clarity
- **Authentication (`401 Unauthorized`) vs Authorization (`403 Forbidden`):** Unauthenticated requests get `401`; authenticated users lacking required roles/ownership get `403`.
- **Preventing IDOR (Insecure Direct Object Reference):** Checking `hasRole('USER')` is NOT enough for `GET /api/v1/users/{username}/invoices`—User A could pass User B's username! Use `@PreAuthorize("hasRole('ADMIN') or #username == authentication.name")`.
- **Spring Security 6+ rules:** `WebSecurityConfigurerAdapter` is removed; configure a `@Bean SecurityFilterChain` using lambda DSL, `SessionCreationPolicy.STATELESS`, and `@EnableMethodSecurity`.

### Problem Statement
Configure security for an API with three routes:
1. `GET /actuator/health` → Public (`permitAll`).
2. `GET /api/v1/users/{username}/profile` → Accessible ONLY to `ADMIN` or the user whose `authentication.name` matches `{username}` (prevents IDOR!).
3. `DELETE /api/v1/admin/users/{username}` → Accessible ONLY to `ADMIN`.
4. Any other endpoint → Requires authentication (`401` if anonymous).
5. Write `@WebMvcTest` security tests covering anonymous (`401`), wrong-user (`403`), own-user (`200`), and admin (`200`).

### Reference Implementation

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity // Enables @PreAuthorize / @PostAuthorize!
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(AbstractHttpConfigurer::disable) // Safe for stateless JWT/Bearer REST APIs
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health").permitAll()
                        .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated()
                )
                .httpBasic(Customizer.withDefaults()) // or .oauth2ResourceServer(oauth2 -> oauth2.jwt(...))
                .build();
    }
}

@RestController
public class UserProfileController {

    @GetMapping("/actuator/health")
    public Map<String, String> health() {
        return Map.of("status", "UP");
    }

    @PreAuthorize("hasRole('ADMIN') or #username == authentication.name")
    @GetMapping("/api/v1/users/{username}/profile")
    public Map<String, String> getProfile(@PathVariable String username) {
        return Map.of("username", username, "tier", "GOLD");
    }

    @DeleteMapping("/api/v1/admin/users/{username}")
    public ResponseEntity<Void> deleteUser(@PathVariable String username) {
        return ResponseEntity.noContent().build();
    }
}
```

### Reference Security Tests (`@WebMvcTest` + `spring-security-test`)

```java
@WebMvcTest(UserProfileController.class)
@Import(SecurityConfig.class)
class UserProfileSecurityTest {

    @Autowired private MockMvcTester mvc;

    @Test
    void healthEndpoint_isPublic() {
        assertThat(mvc.get().uri("/actuator/health"))
                .hasStatusOk();
    }

    @Test
    void profileEndpoint_unauthenticated_returns401() {
        assertThat(mvc.get().uri("/api/v1/users/alice/profile"))
                .hasStatus(HttpStatus.UNAUTHORIZED);
    }

    @Test
    @WithMockUser(username = "alice", roles = "USER")
    void profileEndpoint_ownUser_returns200() {
        assertThat(mvc.get().uri("/api/v1/users/alice/profile"))
                .hasStatusOk()
                .bodyJson().extractingPath("$.username").isEqualTo("alice");
    }

    @Test
    @WithMockUser(username = "bob", roles = "USER")
    void profileEndpoint_otherUsersProfile_blockedWith403IdorProtection() {
        assertThat(mvc.get().uri("/api/v1/users/alice/profile"))
                .hasStatus(HttpStatus.FORBIDDEN);
    }

    @Test
    @WithMockUser(username = "admin", roles = "ADMIN")
    void profileAndAdminDelete_asAdmin_allowed() {
        assertThat(mvc.get().uri("/api/v1/users/alice/profile")).hasStatusOk();
        assertThat(mvc.delete().uri("/api/v1/admin/users/alice")).hasStatus(HttpStatus.NO_CONTENT);
    }

    @Test
    @WithMockUser(username = "alice", roles = "USER")
    void adminDelete_asRegularUser_returns403() {
        assertThat(mvc.delete().uri("/api/v1/admin/users/bob"))
                .hasStatus(HttpStatus.FORBIDDEN);
    }
}
```

### Follow-Up Questions
1. *Why must you compile with `-parameters` (default in Spring Boot Maven parent) for `#username` in `@PreAuthorize`?* → SpEL resolves `#username` via parameter name metadata; without `-parameters`, you must write `@P("username")` or `#p0`.
2. *Why is `csrf().disable()` safe ONLY for Bearer-token stateless APIs and NOT cookie-based sessions?* → Browsers automatically attach session cookies on cross-site requests (CSRF risk), whereas `Authorization: Bearer <jwt>` headers are not auto-attached.

---

## Challenge 6 (Medium): JPA/Hibernate N+1 Bug Hunt, Two-Query Pagination & Soft Delete

> **Time box:** 30 min | **Concepts:** OSIV (`open-in-view=false`), `LAZY` vs `EAGER`, `equals`/`hashCode`, N+1 fixes, Two-Query Pagination (`HHH90003004`), `@SoftDelete`, `@DataJpaTest` SQL count assertions

### Concept Clarity
- **`@ManyToOne` defaults to `FetchType.EAGER`!** Always explicitly mark it `FetchType.LAZY`.
- **Never paginate a collection `JOIN FETCH` directly:** Hibernate logs `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory`, drops SQL `LIMIT/OFFSET`, and loads the **entire table into JVM heap** → `OutOfMemoryError`!
- **Fix:** Two-Query ID-first pattern: (1) `SELECT o.id ...` with `Pageable` (real SQL `LIMIT/OFFSET`), then (2) `JOIN FETCH` `WHERE o.id IN (:ids)`.
- **`@DataJpaTest` trap:** Always call `tem.flush(); tem.clear();` before executing the query under test—otherwise Hibernate returns cached L1 entities with 0 SQL queries!

### Problem Statement
Given a broken `OrderEntity` (using Lombok `@Data`, default `@ManyToOne` eager fetch, and `LazyInitializationException` with `open-in-view=false`):
1. Fix the entity mapping (`FetchType.LAZY`, `SEQUENCE` generator with `allocationSize = 50` for batching, Hibernate-safe `equals`/`hashCode`, `@SoftDelete` so `delete()` marks rows deleted instead of physical `DELETE`).
2. Implement **single-order fetch** (`@EntityGraph`) and **paginated orders fetch** (Two-Query ID-first pattern) inside `@Transactional(readOnly = true)`.
3. Write a `@DataJpaTest` asserting exact SQL count via Hibernate `Statistics` AND verifying soft-deleted orders are excluded from queries.

### Reference Implementation

```java
@Entity
@Table(name = "orders")
@SoftDelete // Hibernate 6.4+: transparently uses a boolean `deleted` column!
public class OrderEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
    @SequenceGenerator(name = "order_seq", sequenceName = "order_seq", allocationSize = 50)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "customer_id", nullable = false)
    private CustomerEntity customer;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItemEntity> items = new ArrayList<>();

    protected OrderEntity() {}
    public OrderEntity(CustomerEntity customer) { this.customer = customer; }

    public void addItem(OrderItemEntity item) {
        items.add(item);
        item.setOrder(this);
    }

    // Safe across transient, managed, detached, and Hibernate proxy instances
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof OrderEntity other)) return false;
        return id != null && id.equals(other.getId());
    }

    @Override
    public int hashCode() { return getClass().hashCode(); }

    public Long getId() { return id; }
    public CustomerEntity getCustomer() { return customer; }
    public List<OrderItemEntity> getItems() { return items; }
}

public interface OrderRepository extends JpaRepository<OrderEntity, Long> {

    @EntityGraph(attributePaths = {"customer", "items"})
    Optional<OrderEntity> findWithDetailsById(Long id);

    // Step 1: Real SQL LIMIT/OFFSET on IDs only
    @Query("SELECT o.id FROM OrderEntity o ORDER BY o.id DESC")
    Page<Long> findOrderIds(Pageable pageable);

    // Step 2: Hydrate ONLY those page IDs in 1 SQL query (zero HHH90003004!)
    @Query("""
            SELECT DISTINCT o FROM OrderEntity o
            JOIN FETCH o.customer
            LEFT JOIN FETCH o.items
            WHERE o.id IN :ids
            ORDER BY o.id DESC
            """)
    List<OrderEntity> findAllWithDetailsByIdIn(@Param("ids") List<Long> ids);
}

@Service
public class OrderQueryService {

    private final OrderRepository orderRepository;
    public OrderQueryService(OrderRepository orderRepository) { this.orderRepository = orderRepository; }

    @Transactional(readOnly = true) // Skips dirty-checking snapshots & flush overhead
    public Page<OrderSummaryDto> getOrdersPage(Pageable pageable) {
        Page<Long> idPage = orderRepository.findOrderIds(pageable);
        if (idPage.isEmpty()) return Page.empty(pageable);

        List<OrderSummaryDto> content = orderRepository.findAllWithDetailsByIdIn(idPage.getContent())
                .stream()
                .map(OrderSummaryDto::from)
                .toList();
        return new PageImpl<>(content, pageable, idPage.getTotalElements());
    }
}
```

### Reference `@DataJpaTest` (SQL Query Count + Soft Delete Proof)

```java
@DataJpaTest(properties = {
        "spring.jpa.properties.hibernate.generate_statistics=true",
        "spring.jpa.open-in-view=false"
})
class OrderRepositoryJpaTest {

    @Autowired private TestEntityManager tem;
    @Autowired private OrderRepository orderRepository;

    @Test
    void twoQueryPagination_executesBoundedSqlAndAvoidsNPlusOne() {
        CustomerEntity customer = tem.persist(new CustomerEntity("Alice"));
        for (int i = 0; i < 10; i++) {
            OrderEntity order = new OrderEntity(customer);
            order.addItem(new OrderItemEntity("SKU-" + i, 2));
            order.addItem(new OrderItemEntity("SKU-B-" + i, 1));
            tem.persist(order);
        }
        tem.flush();
        tem.clear(); // CRITICAL: evict L1 cache so Hibernate actually hits DB!

        Statistics stats = tem.getEntityManager().getEntityManagerFactory()
                .unwrap(SessionFactory.class).getStatistics();
        stats.clear();

        Page<Long> idPage = orderRepository.findOrderIds(PageRequest.of(0, 5));
        List<OrderEntity> orders = orderRepository.findAllWithDetailsByIdIn(idPage.getContent());

        orders.forEach(o -> {
            assertThat(o.getCustomer().getName()).isEqualTo("Alice");
            assertThat(o.getItems()).hasSize(2);
        });

        // Page IDs + count query + 1 JOIN FETCH = at most 3 queries (NOT 11+ N+1 queries!)
        assertThat(stats.getPrepareStatementCount()).isLessThanOrEqualTo(3);
    }

    @Test
    void softDelete_marksRowDeletedAndHidesFromFinders() {
        CustomerEntity customer = tem.persist(new CustomerEntity("Bob"));
        OrderEntity saved = orderRepository.saveAndFlush(new OrderEntity(customer));

        orderRepository.delete(saved);
        tem.flush();
        tem.clear();

        assertThat(orderRepository.findById(saved.getId())).isEmpty();
        // Verify row still physically exists in DB with deleted = true!
        Object rawDeleted = tem.getEntityManager()
                .createNativeQuery("SELECT deleted FROM orders WHERE id = :id")
                .setParameter("id", saved.getId())
                .getSingleResult();
        assertThat(Boolean.TRUE.equals(rawDeleted)).isTrue();
    }
}
```

### Follow-Up Questions
1. *Why did we switch from `GenerationType.IDENTITY` to `SEQUENCE`?* → `IDENTITY` forces Hibernate to execute each `INSERT` immediately to learn the generated ID, completely disabling JDBC batching (`hibernate.jdbc.batch_size`).
2. *What happens if you `JOIN FETCH` two `List` associations simultaneously?* → `MultipleBagFetchException`. Fix by splitting into two queries in the same persistence context or using `Set` / `@BatchSize`.

---

## Challenge 7 (Medium–Hard): Resilient External HTTP Client (`RestClient` + Timeouts + WireMock)

> **Time box:** 30 min | **Concepts:** Spring `RestClient`, explicit connect/read timeouts, propagating `X-Correlation-Id`, selective retry (`5xx`/timeout yes, `4xx` no), WireMock testing

### Concept Clarity
- **Never use default infinite HTTP timeouts!** One hung downstream microservice exhausts all Tomcat/carrier threads and causes cascading failure. Always configure explicit **connect** + **read** timeouts on `RestClient`.
- **Retry policy discipline:** Retry ONLY transient failures (`5xx`, connection/read timeouts) on **idempotent** operations (with backoff). **Never** retry `400 Bad Request` / `404 Not Found` (wasting downstream capacity).
- **WireMock** spins up a real local HTTP server in tests so you test actual HTTP serialization, headers, status codes, timeouts, and retry counts—not fake `RestClient` mocks!

### Problem Statement
Build `FraudCheckClient` using Spring's `RestClient`:
1. Calls `POST /v1/fraud/check` on an external fraud service with JSON `{orderId, amount}` and propagates `X-Correlation-Id` from `MDC`.
2. Configured with `connectTimeout = 500ms` and `readTimeout = 1000ms`.
3. Retries up to **3 total attempts** ONLY on `5xx` or `ResourceAccessException` (timeout/IO error); **immediately fails** without retry on `4xx`.
4. Write a **WireMock** test covering: (a) `200 OK`, (b) `503` twice then `200 OK` (verifying 3 requests), (c) `400` fails immediately (verifying 1 request), and (d) read timeout fails cleanly.

### Reference Implementation

```java
public record FraudCheckRequest(UUID orderId, BigDecimal amount) {}
public record FraudCheckResponse(boolean approved, String riskScore) {}

public class FraudClientException extends RuntimeException {
    private final boolean retryable;
    public FraudClientException(String message, boolean retryable, Throwable cause) {
        super(message, cause);
        this.retryable = retryable;
    }
    public boolean isRetryable() { return retryable; }
}

@Configuration
public class FraudClientConfig {

    @Bean
    public RestClient fraudRestClient(
            @Value("${app.fraud.base-url}") String baseUrl,
            @Value("${app.fraud.connect-timeout:500ms}") Duration connectTimeout,
            @Value("${app.fraud.read-timeout:1000ms}") Duration readTimeout) {

        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(connectTimeout);
        factory.setReadTimeout(readTimeout);

        return RestClient.builder()
                .baseUrl(baseUrl)
                .requestFactory(factory)
                .requestInterceptor((request, body, execution) -> {
                    String cid = MDC.get("correlationId");
                    if (cid != null) request.getHeaders().set("X-Correlation-Id", cid);
                    return execution.execute(request, body);
                })
                .build();
    }
}

@Service
public class FraudCheckClient {

    private static final int MAX_ATTEMPTS = 3;
    private final RestClient restClient;

    public FraudCheckClient(RestClient fraudRestClient) {
        this.restClient = fraudRestClient;
    }

    public FraudCheckResponse check(UUID orderId, BigDecimal amount) {
        FraudCheckRequest payload = new FraudCheckRequest(orderId, amount);
        RuntimeException lastError = null;

        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            try {
                return restClient.post()
                        .uri("/v1/fraud/check")
                        .contentType(MediaType.APPLICATION_JSON)
                        .body(payload)
                        .retrieve()
                        .body(FraudCheckResponse.class);
            } catch (HttpClientErrorException ex) {
                // 4xx -> client/validation error: DO NOT RETRY!
                throw new FraudClientException("Fraud service rejected request: " + ex.getStatusCode(), false, ex);
            } catch (HttpServerErrorException | ResourceAccessException ex) {
                // 5xx or timeout/network IO -> transient: retry up to MAX_ATTEMPTS
                lastError = new FraudClientException("Transient fraud service failure", true, ex);
            }
        }
        throw lastError;
    }
}
```

### Reference WireMock Test Suite

```java
@WireMockTest
class FraudCheckClientWireMockTest {

    private FraudCheckClient client;

    @BeforeEach
    void setUp(WireMockRuntimeInfo wm) {
        RestClient rc = new FraudClientConfig()
                .fraudRestClient(wm.getHttpBaseUrl(), Duration.ofMillis(300), Duration.ofMillis(400));
        client = new FraudCheckClient(rc);
    }

    @Test
    void transient503_retriesAndSucceedsOnThirdAttempt() {
        stubFor(post("/v1/fraud/check").inScenario("flaky")
                .whenScenarioStateIs(Scenario.STARTED)
                .willReturn(serviceUnavailable())
                .willSetStateTo("attempt-2"));

        stubFor(post("/v1/fraud/check").inScenario("flaky")
                .whenScenarioStateIs("attempt-2")
                .willReturn(serviceUnavailable())
                .willSetStateTo("attempt-3"));

        stubFor(post("/v1/fraud/check").inScenario("flaky")
                .whenScenarioStateIs("attempt-3")
                .willReturn(okJson("""
                        {"approved":true,"riskScore":"LOW"}
                        """)));

        MDC.put("correlationId", "cid-42");
        try {
            FraudCheckResponse response = client.check(UUID.randomUUID(), new BigDecimal("99.00"));
            assertThat(response.approved()).isTrue();
            verify(3, postRequestedFor(urlEqualTo("/v1/fraud/check"))
                    .withHeader("X-Correlation-Id", equalTo("cid-42")));
        } finally {
            MDC.clear();
        }
    }

    @Test
    void clientError400_failsImmediatelyWithoutRetry() {
        stubFor(post("/v1/fraud/check").willReturn(badRequest()));

        assertThatThrownBy(() -> client.check(UUID.randomUUID(), BigDecimal.TEN))
                .isInstanceOf(FraudClientException.class)
                .extracting("retryable").isEqualTo(false);

        verify(1, postRequestedFor(urlEqualTo("/v1/fraud/check")));
    }

    @Test
    void readTimeout_exceeds400msAndRetriesBeforeFailing() {
        stubFor(post("/v1/fraud/check").willReturn(okJson("{}").withFixedDelay(800)));

        assertThatThrownBy(() -> client.check(UUID.randomUUID(), BigDecimal.TEN))
                .isInstanceOf(FraudClientException.class)
                .extracting("retryable").isEqualTo(true);

        verify(3, postRequestedFor(urlEqualTo("/v1/fraud/check")));
    }
}
```

### Follow-Up Questions
1. *In production, what would you add around this retry loop?* → Exponential backoff + jitter (to avoid thundering herds) and a **Circuit Breaker** (Resilience4j `@CircuitBreaker` + `@Retry`, with Retry inside CircuitBreaker or vice versa depending on failure-counting semantics).
2. *Why test with WireMock instead of mocking `RestClient`?* → Mocking `RestClient`'s fluent builder chain is brittle and never tests JSON mapping, HTTP headers, status handlers, or real socket timeouts.

---

## Challenge 8 (Medium–Hard): `@Transactional` Deep Dive: Rollback, `REQUIRES_NEW` & `AFTER_COMMIT` Events

> **Time box:** 35 min | **Concepts:** Checked-exception `rollbackFor`, proxy self-invocation, `Propagation.REQUIRES_NEW`, `@TransactionalEventListener(AFTER_COMMIT)`, real TX testing

### Concept Clarity
- **Default rollback rule:** `@Transactional` rolls back ONLY on `RuntimeException` and `Error` — **NOT checked `Exception`s**! You must declare `rollbackFor = InsufficientFundsException.class` (or `Exception.class`).
- **Self-invocation trap:** Calling `this.recordAudit(...)` inside `TransferService` bypasses Spring's AOP proxy, so `Propagation.REQUIRES_NEW` is silently ignored! Extract `AuditLogService` into a separate bean.
- **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`:** Ensures side effects (emails, Kafka publish) fire **ONLY if the DB transaction actually commits**—never sending "Transfer Successful" emails for rolled-back transfers!
- **Testing trap:** **NEVER** annotate the `@SpringBootTest` class/method with `@Transactional` when testing transaction boundaries (`REQUIRES_NEW`, rollback, `AFTER_COMMIT`)—otherwise the test itself holds an uncommitted outer TX and `AFTER_COMMIT` listeners won't even fire!

### Problem Statement
Build `TransferService.transfer(fromId, toId, amount)`:
1. Debits `fromAccount` and credits `toAccount` atomically; throws **checked** `InsufficientFundsException` on low balance and **must roll back** all account changes.
2. Persists an `AuditLog` (`SUCCESS` or `FAILED`) via a separate bean (`REQUIRES_NEW`) so failed attempts remain audited even when the transfer rolls back.
3. Publishes a `TransferCompletedEvent`; a listener sends a notification **only after DB commit** (`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`).
4. Write a `@SpringBootTest` verifying both the rollback + surviving audit log + non-firing notification AND the commit + firing notification!

### Reference Implementation

```java
public class InsufficientFundsException extends Exception { // Checked!
    public InsufficientFundsException(String message) { super(message); }
}

public record TransferCompletedEvent(Long fromId, Long toId, BigDecimal amount) {}

@Service
public class AuditLogService { // Separate bean so AOP proxy intercepts REQUIRES_NEW!

    private final AuditLogRepository auditLogRepository;
    public AuditLogService(AuditLogRepository auditLogRepository) { this.auditLogRepository = auditLogRepository; }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void record(Long fromId, Long toId, BigDecimal amount, String status, String reason) {
        auditLogRepository.save(new AuditLog(fromId, toId, amount, status, reason));
    }
}

@Component
public class TransferNotificationListener {

    private final NotificationClient notificationClient;
    public TransferNotificationListener(NotificationClient notificationClient) {
        this.notificationClient = notificationClient;
    }

    // Runs ONLY if the DB transaction commits! Never fires on rollback!
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onTransferCompleted(TransferCompletedEvent event) {
        notificationClient.notifyTransfer(event.fromId(), event.toId(), event.amount());
    }
}

@Service
public class TransferService {

    private final AccountRepository accountRepository;
    private final AuditLogService auditLogService;
    private final ApplicationEventPublisher eventPublisher;

    public TransferService(
            AccountRepository accountRepository,
            AuditLogService auditLogService,
            ApplicationEventPublisher eventPublisher) {
        this.accountRepository = accountRepository;
        this.auditLogService = auditLogService;
        this.eventPublisher = eventPublisher;
    }

    @Transactional(rollbackFor = InsufficientFundsException.class)
    public void transfer(Long fromId, Long toId, BigDecimal amount) throws InsufficientFundsException {
        Account from = accountRepository.findById(fromId).orElseThrow();
        Account to = accountRepository.findById(toId).orElseThrow();

        // Credit first to clearly prove checked-exception rollback reverses prior writes!
        to.credit(amount);
        accountRepository.save(to);

        // Publish event — queued until AFTER_COMMIT!
        eventPublisher.publishEvent(new TransferCompletedEvent(fromId, toId, amount));

        if (from.getBalance().compareTo(amount) < 0) {
            auditLogService.record(fromId, toId, amount, "FAILED", "Insufficient funds");
            throw new InsufficientFundsException("Account " + fromId + " has insufficient funds");
        }

        from.debit(amount);
        accountRepository.save(from);
        auditLogService.record(fromId, toId, amount, "SUCCESS", null);
    }
}
```

### Reference Integration Test (NO `@Transactional` on the Test!)

```java
@SpringBootTest
class TransferServiceTransactionTest {

    @Autowired private TransferService transferService;
    @Autowired private AccountRepository accountRepository;
    @Autowired private AuditLogRepository auditLogRepository;
    @MockitoBean private NotificationClient notificationClient;

    @AfterEach
    void cleanup() {
        auditLogRepository.deleteAll();
        accountRepository.deleteAll();
    }

    @Test
    void insufficientFunds_rollsBackAccounts_persistsAudit_andDoesNotSendNotification() {
        Account from = accountRepository.save(new Account(new BigDecimal("50.00")));
        Account to = accountRepository.save(new Account(new BigDecimal("100.00")));

        assertThatThrownBy(() -> transferService.transfer(from.getId(), to.getId(), new BigDecimal("80.00")))
                .isInstanceOf(InsufficientFundsException.class);

        // 1. Checked-exception rollback verified
        assertThat(accountRepository.findById(from.getId()).orElseThrow().getBalance())
                .isEqualByComparingTo("50.00");
        assertThat(accountRepository.findById(to.getId()).orElseThrow().getBalance())
                .isEqualByComparingTo("100.00");

        // 2. REQUIRES_NEW audit log survived outer rollback
        assertThat(auditLogRepository.findAll())
                .hasSize(1)
                .first().extracting(AuditLog::getStatus).isEqualTo("FAILED");

        // 3. AFTER_COMMIT listener did NOT fire on rollback!
        verifyNoInteractions(notificationClient);
    }

    @Test
    void sufficientFunds_commitsAccounts_andFiresAfterCommitNotification() throws Exception {
        Account from = accountRepository.save(new Account(new BigDecimal("200.00")));
        Account to = accountRepository.save(new Account(new BigDecimal("100.00")));

        transferService.transfer(from.getId(), to.getId(), new BigDecimal("80.00"));

        assertThat(accountRepository.findById(from.getId()).orElseThrow().getBalance())
                .isEqualByComparingTo("120.00");
        assertThat(accountRepository.findById(to.getId()).orElseThrow().getBalance())
                .isEqualByComparingTo("180.00");
        verify(notificationClient).notifyTransfer(from.getId(), to.getId(), new BigDecimal("80.00"));
    }
}
```

### Follow-Up Questions
1. *What is the HikariCP risk of `REQUIRES_NEW`?* → Outer TX holds Connection #1 while waiting for Connection #2. Under load with small pools, this causes **connection pool deadlock**! Alternative: catch failure outside TX or use an Outbox table.
2. *If your `@TransactionalEventListener(AFTER_COMMIT)` writes to the database, why won't changes persist with plain `@Transactional`?* → The previous TX is already completed/bound to the thread; DB writes inside `AFTER_COMMIT` require `@Transactional(propagation = Propagation.REQUIRES_NEW)`.

---

## Challenge 9 (Hard): Flash-Sale Inventory Reservation (Concurrency, Locking & Idempotency)

> **Time box:** 40 min | **Concepts:** Lost Updates, `@Version` optimistic locking vs Atomic Conditional `UPDATE` vs `PESSIMISTIC_WRITE`, Idempotency Keys, Multi-threaded `ExecutorService` + `CountDownLatch` test

### Concept Clarity
Under default `READ_COMMITTED` isolation, naive `read → check → decrement → save` suffers from **Lost Updates** (overselling into negative stock).

| Strategy | Mechanism | When to Pick |
| --- | --- | --- |
| **Optimistic Locking (`@Version`) + Retry** | `UPDATE ... SET version = version + 1 WHERE id = ? AND version = ?`. Retry on `ObjectOptimisticLockingFailureException` **outside** `@Transactional`. | Low/medium contention (most requests touch different rows). |
| **Atomic Conditional `UPDATE`** | Single SQL: `UPDATE inventory SET available = available - :qty WHERE sku = :sku AND available >= :qty`. | **Hot-SKU flash sales** — zero lost updates, 1 round-trip, minimal lock duration! |
| **Pessimistic Lock (`PESSIMISTIC_WRITE`)** | `SELECT ... FOR UPDATE` holds row lock until commit. | Complex multi-table invariants that can't be expressed in one `UPDATE`. |

### Problem Statement
A flash sale has **5 units** of `SKU-PS5`. **20 concurrent buyers** try to reserve 1 unit simultaneously, and clients may retry with the same `idempotencyKey`.
1. Prevent overselling (`available >= 0` always).
2. Exactly **5 succeed** and **15 fail** with `OutOfStockException`.
3. Duplicate `idempotencyKey` retries return the existing reservation without double-decrementing stock.
4. Prove thread-safety using `ExecutorService` + `CountDownLatch` (no `Thread.sleep()`!).

### Reference Implementation

```java
@Entity
@Table(name = "inventory")
public class Inventory {
    @Id private String sku;
    @Column(nullable = false) private int available;
    @Version private long version; // Optimistic lock protection for non-bulk updates

    protected Inventory() {}
    public Inventory(String sku, int available) { this.sku = sku; this.available = available; }
    public String getSku() { return sku; }
    public int getAvailable() { return available; }
}

@Entity
@Table(name = "reservations", uniqueConstraints = @UniqueConstraint(columnNames = "idempotency_key"))
public class Reservation {
    @Id @GeneratedValue(strategy = GenerationType.UUID) private UUID id;
    @Column(name = "idempotency_key", nullable = false, unique = true) private String idempotencyKey;
    private String sku;
    private int quantity;

    protected Reservation() {}
    public Reservation(String idempotencyKey, String sku, int quantity) {
        this.idempotencyKey = idempotencyKey;
        this.sku = sku;
        this.quantity = quantity;
    }
    public UUID getId() { return id; }
}

public interface InventoryRepository extends JpaRepository<Inventory, String> {

    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
            UPDATE Inventory i
            SET i.available = i.available - :qty
            WHERE i.sku = :sku AND i.available >= :qty
            """)
    int decrementIfAvailable(@Param("sku") String sku, @Param("qty") int qty);
}

public interface ReservationRepository extends JpaRepository<Reservation, UUID> {
    Optional<Reservation> findByIdempotencyKey(String idempotencyKey);
}

@Service
public class InventoryReservationService {

    private final InventoryRepository inventoryRepository;
    private final ReservationRepository reservationRepository;

    public InventoryReservationService(
            InventoryRepository inventoryRepository,
            ReservationRepository reservationRepository) {
        this.inventoryRepository = inventoryRepository;
        this.reservationRepository = reservationRepository;
    }

    @Transactional
    public Reservation reserve(String idempotencyKey, String sku, int qty) {
        if (qty <= 0) throw new IllegalArgumentException("Quantity must be > 0");

        // 1. Fast-path idempotency check
        Optional<Reservation> existing = reservationRepository.findByIdempotencyKey(idempotencyKey);
        if (existing.isPresent()) return existing.get();

        // 2. Claim DB unique key FIRST (guards concurrent duplicate retries)
        Reservation reservation = reservationRepository.saveAndFlush(
                new Reservation(idempotencyKey, sku, qty));

        // 3. Atomic conditional decrement (zero lost updates!)
        int updated = inventoryRepository.decrementIfAvailable(sku, qty);
        if (updated == 0) {
            throw new OutOfStockException("Insufficient stock for SKU: " + sku);
        }
        return reservation;
    }
}
```

> **Concurrency edge case:** If two identical requests with the *exact same* `idempotencyKey` arrive simultaneously, the DB `UNIQUE` constraint throws `DataIntegrityViolationException` on the 2nd thread. Wrap `reserve(...)` in a thin non-transactional facade that catches `DataIntegrityViolationException` and returns `reservationRepository.findByIdempotencyKey(idempotencyKey).orElseThrow()`.

### Reference Multi-Threaded Concurrency Test

```java
@SpringBootTest
class InventoryReservationConcurrencyTest {

    @Autowired private InventoryReservationService reservationService;
    @Autowired private InventoryRepository inventoryRepository;
    @Autowired private ReservationRepository reservationRepository;

    @AfterEach
    void tearDown() {
        reservationRepository.deleteAll();
        inventoryRepository.deleteAll();
    }

    @Test
    void flashSale_20ConcurrentBuyersFor5Items_exactly5SucceedZeroOversell() throws Exception {
        inventoryRepository.save(new Inventory("SKU-PS5", 5));

        int threads = 20;
        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch ready = new CountDownLatch(threads);
        CountDownLatch start = new CountDownLatch(1);
        AtomicInteger successes = new AtomicInteger();
        AtomicInteger outOfStock = new AtomicInteger();

        try {
            List<Future<?>> futures = new ArrayList<>();
            for (int i = 0; i < threads; i++) {
                String key = "buyer-" + i;
                futures.add(pool.submit(() -> {
                    ready.countDown();
                    try {
                        start.await(); // Synchronize all 20 threads to collide at once!
                        reservationService.reserve(key, "SKU-PS5", 1);
                        successes.incrementAndGet();
                    } catch (OutOfStockException e) {
                        outOfStock.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                }));
            }
            ready.await();
            start.countDown();
            for (Future<?> f : futures) f.get(10, TimeUnit.SECONDS);
        } finally {
            pool.shutdownNow();
        }

        assertThat(successes.get()).isEqualTo(5);
        assertThat(outOfStock.get()).isEqualTo(15);
        assertThat(inventoryRepository.findById("SKU-PS5").orElseThrow().getAvailable()).isZero();
        assertThat(reservationRepository.count()).isEqualTo(5);
    }

    @Test
    void duplicateIdempotencyKey_returnsExistingReservationWithoutDoubleDecrement() {
        inventoryRepository.save(new Inventory("SKU-PS5", 5));

        Reservation first = reservationService.reserve("idem-123", "SKU-PS5", 2);
        Reservation retry = reservationService.reserve("idem-123", "SKU-PS5", 2);

        assertThat(retry.getId()).isEqualTo(first.getId());
        assertThat(inventoryRepository.findById("SKU-PS5").orElseThrow().getAvailable()).isEqualTo(3);
    }
}
```

### Follow-Up Questions
1. *Why put `clearAutomatically = true` on `@Modifying`?* → Bulk JPQL `UPDATE` bypasses Hibernate's L1 cache; without clearing, subsequent `findById` in the same TX would see the stale `available` count!
2. *Why can't you put `@Transactional` on the concurrency test method?* → Uncommitted rows inserted by the test thread are invisible to worker threads in `ExecutorService`!

---

## Challenge 10 (Complex): Resilient Payment, Transactional Outbox (`SKIP LOCKED`) & Rate Limiter

> **Time box:** 45 min | **Concepts:** `TransactionTemplate` (never hold DB connections across HTTP), Transactional Outbox Pattern, PostgreSQL `FOR UPDATE SKIP LOCKED`, Thread-Safe Token Bucket (`ConcurrentHashMap.compute` + `Clock`), Testcontainers `@ServiceConnection`

### Concept Clarity
- **The Dual-Write Problem:** Saving a `Payment` to PostgreSQL and then calling `kafkaTemplate.send(...)` is NOT atomic—if the pod crashes or Kafka is down after commit, downstream billing/shipping never receives the event! **Solution:** Write `Payment` + `OutboxEvent` in the **same DB transaction**, and let a background relay publish outbox rows with `FOR UPDATE SKIP LOCKED` (safe across multiple Kubernetes replicas).
- **HikariCP Starvation Prevention:** Never wrap a slow external HTTP payment gateway call inside `@Transactional`! Use `TransactionTemplate` to split into **TX 1 (PENDING, ~2ms)** → **HTTP Call (no DB connection held!)** → **TX 2 (CAPTURED + OutboxEvent, ~2ms)**.
- **Testcontainers + `@ServiceConnection` (Spring Boot 3.1+):** Automatically configures `spring.datasource.*` against real PostgreSQL—so native SQL like `FOR UPDATE SKIP LOCKED` is tested on the real engine, not H2!

### Problem Statement
1. **Part A:** Build a thread-safe per-client **Token Bucket Rate Limiter** (`ConcurrentHashMap.compute` for per-client atomicity, injectable `Clock` for zero-sleep deterministic tests).
2. **Part B:** Build `PaymentOrchestratorService` using `TransactionTemplate` (zero HTTP inside TX), idempotency key, and atomic `Payment` + `OutboxEvent` persistence.
3. **Part C:** Implement `OutboxEventRepository.lockNextBatch(int batchSize)` using PostgreSQL `FOR UPDATE SKIP LOCKED`.
4. **Tests:** Deterministic `MutableClock` + 50-thread burst test for the rate limiter, plus `@SpringBootTest` + Testcontainers PostgreSQL (`@ServiceConnection`) proving outbox atomicity and idempotency.

### Reference Implementation

#### Part A: Thread-Safe Per-Client Token Bucket Rate Limiter
```java
public class TokenBucketRateLimiter {

    private final int capacity;
    private final double refillTokensPerNano;
    private final Clock clock;
    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();

    public TokenBucketRateLimiter(int capacity, double refillTokensPerSecond, Clock clock) {
        if (capacity <= 0 || refillTokensPerSecond <= 0) {
            throw new IllegalArgumentException("Capacity and refill rate must be positive");
        }
        this.capacity = capacity;
        this.refillTokensPerNano = refillTokensPerSecond / 1_000_000_000.0;
        this.clock = Objects.requireNonNull(clock);
    }

    public boolean tryAcquire(String clientId) {
        Instant now = clock.instant();
        long nowNanos = now.getEpochSecond() * 1_000_000_000L + now.getNano();
        AtomicBoolean allowed = new AtomicBoolean(false);

        // ConcurrentHashMap.compute is atomic per-key without a global lock!
        buckets.compute(clientId, (key, bucket) -> {
            if (bucket == null) bucket = new Bucket(capacity, nowNanos);
            bucket.refill(nowNanos, capacity, refillTokensPerNano);
            if (bucket.tokens >= 1.0) {
                bucket.tokens -= 1.0;
                allowed.set(true);
            }
            return bucket;
        });
        return allowed.get();
    }

    private static final class Bucket {
        double tokens;
        long lastRefillNanos;

        Bucket(double tokens, long lastRefillNanos) {
            this.tokens = tokens;
            this.lastRefillNanos = lastRefillNanos;
        }

        void refill(long nowNanos, int capacity, double refillPerNano) {
            long elapsed = Math.max(0, nowNanos - lastRefillNanos);
            if (elapsed > 0) {
                tokens = Math.min(capacity, tokens + elapsed * refillPerNano);
                lastRefillNanos = nowNanos;
            }
        }
    }
}
```

#### Part B & C: `PaymentOrchestratorService` + `SKIP LOCKED` Outbox Repository
```java
@Service
public class PaymentOrchestratorService {

    private final PaymentRepository paymentRepository;
    private final OutboxEventRepository outboxRepository;
    private final PaymentGatewayClient gatewayClient;
    private final TransactionTemplate txTemplate;
    private final ObjectMapper objectMapper;

    public PaymentOrchestratorService(
            PaymentRepository paymentRepository,
            OutboxEventRepository outboxRepository,
            PaymentGatewayClient gatewayClient,
            TransactionTemplate txTemplate,
            ObjectMapper objectMapper) {
        this.paymentRepository = paymentRepository;
        this.outboxRepository = outboxRepository;
        this.gatewayClient = gatewayClient;
        this.txTemplate = txTemplate;
        this.objectMapper = objectMapper;
    }

    // NO @Transactional here! DB connections are NEVER held during external HTTP I/O.
    public PaymentResult charge(String idempotencyKey, UUID orderId, BigDecimal amount) {
        // TX 1 (ms): Idempotency lookup or persist PENDING
        Payment payment = txTemplate.execute(status ->
                paymentRepository.findByIdempotencyKey(idempotencyKey)
                        .orElseGet(() -> paymentRepository.save(
                                Payment.pending(idempotencyKey, orderId, amount)))
        );

        if (payment.getStatus() == PaymentStatus.CAPTURED) {
            return PaymentResult.from(payment);
        }

        // External HTTP Call (outside any DB transaction; passes idempotencyKey downstream too!)
        GatewayResponse gatewayResponse = gatewayClient.charge(idempotencyKey, amount);

        // TX 2 (ms): Atomically mark CAPTURED + write OutboxEvent
        return txTemplate.execute(status -> {
            Payment managed = paymentRepository.findById(payment.getId()).orElseThrow();
            if (gatewayResponse.approved()) {
                managed.markCaptured(gatewayResponse.transactionRef());
                outboxRepository.save(OutboxEvent.of(
                        "PAYMENT",
                        managed.getId().toString(),
                        "PaymentCaptured",
                        serialize(new PaymentCapturedEvent(managed.getId(), orderId, amount))
                ));
            } else {
                managed.markFailed(gatewayResponse.failureReason());
            }
            return PaymentResult.from(paymentRepository.save(managed));
        });
    }

    private String serialize(Object event) {
        try {
            return objectMapper.writeValueAsString(event);
        } catch (JsonProcessingException e) {
            throw new IllegalStateException("Outbox serialization error", e);
        }
    }
}

public interface OutboxEventRepository extends JpaRepository<OutboxEvent, UUID> {

    @Query(value = """
            SELECT * FROM outbox_events
            WHERE published = false
            ORDER BY created_at ASC
            LIMIT :batchSize
            FOR UPDATE SKIP LOCKED
            """, nativeQuery = true)
    List<OutboxEvent> lockNextBatch(@Param("batchSize") int batchSize);
}
```

### Reference Tests (Deterministic Rate Limiter + Testcontainers PostgreSQL Outbox Test)

```java
class TokenBucketRateLimiterTest {

    static class MutableClock extends Clock {
        private Instant current;
        MutableClock(Instant start) { this.current = start; }
        void advanceSeconds(long seconds) { this.current = this.current.plusSeconds(seconds); }
        @Override public ZoneId getZone() { return ZoneOffset.UTC; }
        @Override public Clock withZone(ZoneId zone) { return this; }
        @Override public Instant instant() { return current; }
    }

    @Test
    void enforcesPerClientCapacityAndRefillsDeterministically() {
        MutableClock clock = new MutableClock(Instant.parse("2026-01-01T00:00:00Z"));
        TokenBucketRateLimiter limiter = new TokenBucketRateLimiter(2, 1.0, clock);

        assertThat(limiter.tryAcquire("client-A")).isTrue();
        assertThat(limiter.tryAcquire("client-A")).isTrue();
        assertThat(limiter.tryAcquire("client-A")).isFalse();
        assertThat(limiter.tryAcquire("client-B")).isTrue(); // isolated per client

        clock.advanceSeconds(1); // ZERO Thread.sleep()!
        assertThat(limiter.tryAcquire("client-A")).isTrue();
        assertThat(limiter.tryAcquire("client-A")).isFalse();
    }

    @Test
    void concurrentBurst_50ThreadsForCapacity10_allowsExactly10() throws Exception {
        Clock fixedClock = Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneOffset.UTC);
        TokenBucketRateLimiter limiter = new TokenBucketRateLimiter(10, 1.0, fixedClock);

        int threads = 50;
        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch ready = new CountDownLatch(threads);
        CountDownLatch start = new CountDownLatch(1);
        AtomicInteger allowed = new AtomicInteger();

        try {
            List<Future<?>> futures = new ArrayList<>();
            for (int i = 0; i < threads; i++) {
                futures.add(pool.submit(() -> {
                    ready.countDown();
                    try {
                        start.await();
                        if (limiter.tryAcquire("hot-client")) allowed.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                }));
            }
            ready.await();
            start.countDown();
            for (Future<?> f : futures) f.get(5, TimeUnit.SECONDS);
        } finally {
            pool.shutdownNow();
        }
        assertThat(allowed.get()).isEqualTo(10);
    }
}

@SpringBootTest
@Testcontainers
class PaymentOrchestratorOutboxIntegrationTest {

    @Container
    @ServiceConnection // Spring Boot 3.1+: auto-wires datasource URL/user/password!
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired private PaymentOrchestratorService service;
    @Autowired private OutboxEventRepository outboxRepository;
    @MockitoBean private PaymentGatewayClient gatewayClient;

    @AfterEach
    void cleanup() { outboxRepository.deleteAll(); }

    @Test
    void approvedPayment_persistsCapturedAndOutboxAtomically_andRetryIsIdempotent() {
        when(gatewayClient.charge("pay-key-1", new BigDecimal("49.99")))
                .thenReturn(GatewayResponse.ok("gw-tx-999"));

        UUID orderId = UUID.randomUUID();
        PaymentResult first = service.charge("pay-key-1", orderId, new BigDecimal("49.99"));
        PaymentResult retry = service.charge("pay-key-1", orderId, new BigDecimal("49.99"));

        assertThat(first.status()).isEqualTo(PaymentStatus.CAPTURED);
        assertThat(retry.paymentId()).isEqualTo(first.paymentId());
        verify(gatewayClient, times(1)).charge("pay-key-1", new BigDecimal("49.99"));
        assertThat(outboxRepository.lockNextBatch(10))
                .hasSize(1)
                .first().extracting(OutboxEvent::getEventType).isEqualTo("PaymentCaptured");
    }
}
```

### Follow-Up Questions
1. *What if the JVM crashes AFTER `gatewayClient.charge()` succeeds but BEFORE TX 2 commits?* → The row stays `PENDING`. When the client retries with the same `idempotencyKey`, we forward that same key to the payment gateway (Stripe/Adyen idempotency), which returns the original `gw-tx-999` without double-charging, and TX 2 completes cleanly.
2. *How do you scale the Token Bucket rate limiter across 10 pods in AWS EKS?* → Move state to **Redis + an atomic Lua script** (or Bucket4j + Redis) so all pods share one distributed bucket per client.

---

## Live Coding Interview Self-Check (4+ YOE Habit Checklist)

Before wrapping up any live-coding exercise, double-check:
- [ ] **Constructor DI only** (no field `@Autowired`; single constructor needs no `@Autowired` since Spring 4.3).
- [ ] **Type-safe primitives:** `BigDecimal` for money, `Instant`/`Clock` for time, immutable `record`s for DTOs & `@ConfigurationProperties`.
- [ ] **Strict web/persistence boundaries:** Never return JPA `@Entity` from controllers; `spring.jpa.open-in-view=false`; `FetchType.LAZY` on `@ManyToOne`.
- [ ] **Proxy & Transaction hygiene:** Never call external HTTP inside `@Transactional`; watch checked exceptions (`rollbackFor`) and self-invocation; use `AFTER_COMMIT` or Outbox for side effects.
- [ ] **Right test tool for the layer:**
  - Business logic → Plain JUnit 5 + Mockito (0ms Spring startup)
  - Conditional auto-config → `ApplicationContextRunner`
  - Controller / Validation / Security / Filters → `@WebMvcTest` + `MockMvcTester` + `@MockitoBean` + `@WithMockUser`
  - Repositories / N+1 → `@DataJpaTest` + `flush()`/`clear()` + Hibernate `Statistics`
  - External HTTP → WireMock
  - Transactions / Concurrency / Native SQL → `@SpringBootTest` (NO `@Transactional` on test!) + Testcontainers `@ServiceConnection` + `CountDownLatch`
- [ ] **Zero `Thread.sleep()` in tests:** Use injected `Clock`, `CountDownLatch`, or Awaitility.
