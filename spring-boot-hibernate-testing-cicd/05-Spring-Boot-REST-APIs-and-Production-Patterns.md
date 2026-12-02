# Spring Boot & Hibernate Study Notes — Section 05

## 5. Spring Boot REST APIs & Production Patterns

> **Priority:** Critical

---

### 5.1 Spring MVC Request Lifecycle (`DispatcherServlet`)

Every HTTP request entering a Spring Boot Servlet application flows through this exact pipeline:

```text
Client HTTP Request
  │
  ▼
Tomcat Connector & Thread Pool (or Virtual Thread)
  │
  ▼
Servlet Filter Chain (SecurityFilterChain, Tracing/MDC Filter, CORS, Rate Limiting)
  │
  ▼
DispatcherServlet (Front Controller)
  ├─ 1. HandlerMapping ────────► Finds matching @RestController method + HandlerInterceptors
  ├─ 2. HandlerInterceptor.preHandle()
  ├─ 3. HandlerAdapter ────────► Resolves args (@PathVariable, @RequestParam, @RequestBody via
  │                              HttpMessageConverter/Jackson, @Valid Bean Validation)
  ├─ 4. Controller Method ─────► Service Layer ──► Repository / External Client
  ├─ 5. HttpMessageConverter ──► Serializes return value / ResponseEntity to JSON
  ├─ 6. HandlerInterceptor.postHandle() & afterCompletion()
  └─ (On Exception) ───────────► HandlerExceptionResolver ──► @RestControllerAdvice (ProblemDetail)
  │
  ▼
Servlet Filter Chain (Response path: clear MDC, log status/latency)
  │
  ▼
Client HTTP Response
```

#### `Servlet Filter` vs `HandlerInterceptor` vs `Spring AOP`

| Layer | Runs Inside | Knows Spring Controller Method / Annotations? | Best Used For |
| --- | --- | --- | --- |
| **`OncePerRequestFilter` (Servlet Filter)** | Servlet Container (before `DispatcherServlet`) | No (sees raw `HttpServletRequest`/`Response`) | Auth (`SecurityFilterChain`), Correlation/Trace ID in MDC, CORS, request/response logging, compression |
| **`HandlerInterceptor`** | Spring MVC (`DispatcherServlet`) | **Yes** (`HandlerMethod` + annotations) | Controller-level cross-cutting checks, tenant header verification, per-endpoint timing |
| **Spring AOP (`@Around`)** | Spring Bean Proxy | Full method signature, args, & return object | Service/domain cross-cutting concerns (`@Transactional`, auditing, metrics, custom caching) |

> **Important:** Always extend **`OncePerRequestFilter`** instead of raw `Filter` to prevent duplicate execution on async dispatches or internal error forwards (`/error`), and always clear `ThreadLocal`/`MDC` in a `finally` block so pooled Tomcat threads don't leak correlation IDs or tenant context!

---

### 5.2 REST Controller Design, DTOs & Bean Validation

#### Never Expose JPA `@Entity` Classes Directly in REST APIs!
Why returning/accepting `@Entity` directly is a production anti-pattern:
1. **Mass Assignment Vulnerability:** Attackers inject extra JSON fields (`"role": "ADMIN"`, `"balance": 999999`) directly into entity binding.
2. **Accidental Lazy Loading / Infinite Recursion:** Jackson traverses bidirectional `@OneToMany`/`@ManyToOne` references → `StackOverflowError` or N+1 queries.
3. **API-to-Schema Tight Coupling:** Renaming a database column breaks external API clients.

**Best Practice:** Use immutable **Java `record` DTOs** for Request and Response payloads, mapped via **MapStruct** (compile-time generated, zero reflection overhead) or explicit factory methods.

#### Jakarta Bean Validation (`@Valid` vs `@Validated`)

```java
public record CreateOrderRequest(
    @NotBlank String customerId,
    @NotEmpty @Valid List<OrderItemRequest> items, // @Valid cascades into nested objects!
    @NotNull @Positive BigDecimal totalAmount,
    @Pattern(regexp = "^[A-Z]{3}$") String currency
) {}
```
- **`@Valid`** (Jakarta standard): Triggers validation on `@RequestBody` and cascades into nested fields/lists. Does **not** support validation groups.
- **`@Validated`** (Spring): Supports **validation groups** (e.g., `OnCreate.class` vs `OnUpdate.class`) and enables **method-level validation** on `@Service` / `@Controller` classes (e.g., validating `@RequestParam @Min(1) int page`).

---

### 5.3 Global Exception Handling & RFC 9457 `ProblemDetail`

Spring Boot 3+ has first-class support for **RFC 9457 (`application/problem+json`)** standardized error responses:

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ProblemDetail handleNotFound(OrderNotFoundException ex, HttpServletRequest req) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Order Not Found");
        pd.setType(URI.create("https://api.example.com/errors/order-not-found"));
        pd.setProperty("traceId", MDC.get("traceId"));
        return pd;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception ex) {
        // Log full stack trace internally, NEVER leak SQL/stack traces to clients!
        log.error("Unhandled exception", ex);
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR, "An unexpected error occurred");
        pd.setTitle("Internal Server Error");
        return pd;
    }
}
```

#### HTTP Status Codes Quick Reference
- `200 OK` (GET/PUT/PATCH), `201 Created` (POST + `Location` header), `202 Accepted` (async job queued in Kafka/RabbitMQ), `204 No Content` (DELETE)
- `400 Bad Request` (malformed syntax / validation failure), `401 Unauthorized` (missing/invalid auth), `403 Forbidden` (authenticated, lacks RBAC role/scope), `404 Not Found`, `409 Conflict` (duplicate idempotency key / optimistic lock conflict), `422 Unprocessable Entity` (domain rule violation), `429 Too Many Requests` (`Retry-After` header)
- `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`

---

### 5.4 Pagination: Offset vs Keyset (Cursor) Pagination

| Strategy | SQL Pattern | Pros | Cons |
| --- | --- | --- | --- |
| **Offset Pagination** (`Page<T>` / `Slice<T>`) | `LIMIT 20 OFFSET 100000` | Supports arbitrary page jumps ("Page 50") | Slow at deep offsets (DB scans & discards 100k rows!); duplicate/skipped rows if inserts happen mid-browse; `Page<T>` runs an extra `COUNT(*)` query! |
| **Slice (`Slice<T>`)** | `LIMIT 21 OFFSET N` (fetches `size + 1`) | Skips expensive `COUNT(*)` query while still knowing `hasNext()` | Still degrades at deep offsets |
| **Keyset / Cursor Pagination** | `WHERE (created_at, id) < (:cursorTs, :cursorId) ORDER BY created_at DESC, id DESC LIMIT 20` | **O(log N) constant speed** using composite index even at row 10,000,000; stable under concurrent inserts | Cannot jump directly to arbitrary page numbers |

> **Production Tip:** Always cap `pageSize` (e.g., `max = 100`) and whitelist `sort` property names so an attacker cannot pass `?size=1000000` (OOM!) or sort on an unindexed column (full table scan!).

---

### 5.5 HTTP Clients: `RestClient` vs `WebClient` vs `RestTemplate`

| Client | Programming Model | Status in Spring Boot 3.2+ | Best For |
| --- | --- | --- | --- |
| **`RestTemplate`** | Blocking, template-based | Maintenance mode (legacy) | Older Spring Boot 2 codebases |
| **`RestClient`** | Blocking, fluent modern API | **Recommended for Servlet / Virtual Threads!** | Spring MVC apps (especially with Java 21 Virtual Threads!) |
| **`WebClient`** | Non-blocking Reactive (`Mono`/`Flux` on Netty) | Recommended for Reactive / streaming apps | Spring WebFlux, SSE streaming, scatter-gather fan-out |
| **`@HttpExchange` (HTTP Interface)** | Declarative Java interface backed by `RestClient` or `WebClient` | Modern replacement for OpenFeign | Clean, zero-boilerplate typed service clients |

#### Production Mandatory Configuration for HTTP Clients
NEVER use a bare default client without **timeouts, connection pooling, and resilience**. In **Spring Boot 3.4+**, `ClientHttpRequestFactoryBuilder` provides a unified fluent SPI across Apache HttpClient, Jetty, Reactor Netty, and JDK `HttpClient` (including SSL bundle wiring!):

```java
@Bean
RestClient paymentRestClient(RestClient.Builder builder, PaymentProps props, SslBundles sslBundles) {
    ClientHttpRequestFactorySettings settings = ClientHttpRequestFactorySettings.defaults()
        .withConnectTimeout(props.connectTimeout()) // e.g., 2s
        .withReadTimeout(props.readTimeout())       // e.g., 5s
        .withSslBundle(sslBundles.getBundle("payments-mtls"));

    ClientHttpRequestFactory factory = ClientHttpRequestFactoryBuilder.httpComponents()
        .withConnectionManagerCustomizer(cm -> {
            cm.setMaxConnTotal(100);
            cm.setMaxConnPerRoute(20);
        })
        .build(settings);

    return builder
        .baseUrl(props.baseUrl())
        .requestFactory(factory)
        .build();
}
```
Always pair downstream calls with **Resilience4j** (`@CircuitBreaker`, `@Retry` only on idempotent/transient errors, `@Bulkhead`) and **propagate trace headers** (Micrometer Tracing / OpenTelemetry auto-propagates W3C `traceparent` when using Spring's injected `RestClient.Builder`!).

---

### 5.6 Spring Security 6+ REST API Configuration & Method Security

Spring Security 6+ (default in Spring Boot 3.x / 4.x) completely removed `WebSecurityConfigurerAdapter` in favor of component-based **`SecurityFilterChain`** beans and **`@EnableMethodSecurity`**:

```java
@Configuration
@EnableMethodSecurity // Enables @PreAuthorize, @PostAuthorize, @PreFilter
public class SecurityConfig {

    @Bean
    SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable) // Stateless JWT APIs (enable CSRF for cookie sessions!)
            .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health/**").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .build();
    }
}
```
- **Method-Level RBAC / Ownership Check:**
  ```java
  @PreAuthorize("hasAuthority('SCOPE_partners:write') and (#tenantId == authentication.token.claims['tenant_id'])")
  public PartnerDto onboardPartner(String tenantId, OnboardRequest req) { ... }
  ```
- **Under the Hood:** Evaluated via Spring AOP (`AuthorizationManagerBeforeMethodInterceptor` + `MethodSecurityExpressionHandler`), so the same AOP proxy rules (no self-invocation!) apply.

---

### 5.7 Jackson Serialization Pitfalls & API Best Practices

- **Money & Precision:** Always use **`BigDecimal`** (never `double`/`float`!) and consider serializing monetary amounts as strings or integer minor units (`amountCents`) to avoid JavaScript IEEE-754 precision loss.
- **Dates & Timezones:** Always use `java.time.Instant` / `OffsetDateTime` serialized in **ISO-8601 UTC** (`spring.jackson.serialization.write-dates-as-timestamps=false`).
- **Unknown Properties:** Keep `FAIL_ON_UNKNOWN_PROPERTIES=false` on HTTP clients so adding new fields to a provider's response doesn't break consumers (Tolerant Reader pattern!).
- **Idempotent POST APIs:** Accept an `Idempotency-Key` header on mutating `POST` endpoints (payments, order creation) backed by a unique DB constraint or Redis key to safely handle network retries.
- **API Versioning:** URI versioning (`/api/v1/orders`) is simplest and most cache/gateway-friendly; preserve backward compatibility by only making additive changes within a major version.
