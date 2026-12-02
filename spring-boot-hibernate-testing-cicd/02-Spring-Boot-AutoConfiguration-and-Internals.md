# Spring Boot & Hibernate Study Notes — Section 02

## 2. Spring Boot Auto-Configuration & Internals

> **Priority:** Critical

---

### 2.1 How `@SpringBootApplication` Works

`@SpringBootApplication` is a meta-annotation combining three annotations:

1. **`@SpringBootConfiguration`** (specialization of `@Configuration`): Marks the main class as a bean definition source.
2. **`@ComponentScan`**: Scans the current package and all sub-packages for `@Component`, `@Service`, `@Repository`, `@Controller`, `@Configuration`.
   - *Pitfall:* Placing the main class in a deep subpackage (e.g., `com.app.web`) causes Spring to miss beans in `com.app.service` unless `scanBasePackages` is configured.
3. **`@EnableAutoConfiguration`**: Triggers Spring Boot's auto-configuration engine to inspect the classpath, existing beans, and properties, then automatically configure infrastructure (Tomcat, Jackson, HikariCP, Hibernate, Kafka, Security, etc.).

---

### 2.2 Auto-Configuration Internals (Step-by-Step)

```text
SpringApplication.run(App.class, args)
  │
  ├─ 1. Determine WebApplicationType (SERVLET vs REACTIVE vs NONE)
  ├─ 2. Load ApplicationContextInitializers & ApplicationListeners
  ├─ 3. Prepare Environment (profiles, application.yml, env vars, CLI args)
  ├─ 4. Create ApplicationContext (AnnotationConfigServletWebServerApplicationContext)
  ├─ 5. Refresh Context:
  │     ├─ Scan user @Component / @Configuration beans FIRST
  │     ├─ AutoConfigurationImportSelector reads:
  │     │    META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
  │     │    (Replaced legacy spring.factories in Spring Boot 3.x!)
  │     ├─ Filter candidates using spring-autoconfigure-metadata.properties (fast pre-filtering)
  │     ├─ Evaluate @Conditional* annotations on each candidate
  │     └─ Register surviving auto-configured beans (with user beans taking precedence!)
  ├─ 6. Start Embedded Web Server (Tomcat / Jetty / Undertow / Netty)
  └─ 7. Publish ApplicationReadyEvent & execute ApplicationRunner / CommandLineRunner
```

#### Key `@Conditional` Annotations

| Annotation | Meaning | Real Example |
| --- | --- | --- |
| **`@ConditionalOnClass`** | Active only if class is on the classpath | `DataSourceAutoConfiguration` activates if `DataSource.class` & `EmbeddedDatabaseType.class` exist |
| **`@ConditionalOnMissingBean`** | Active only if user did **NOT** define their own bean | Spring Boot provides default `ObjectMapper` or `DataSource` only if you didn't declare one |
| **`@ConditionalOnProperty`** | Active if property matches expected value | `spring.threads.virtual.enabled=true`, feature toggles |
| **`@ConditionalOnBean`** | Active only if another bean already exists | `JpaRepositoriesAutoConfiguration` requires `EntityManagerFactory` |
| **`@ConditionalOnWebApplication`** | Active only in Servlet or Reactive web apps | `DispatcherServletAutoConfiguration` |
| **`@ConditionalOnExpression`** | Active when SpEL expression evaluates to true | Complex multi-property gates |

> **Debugging Auto-Configuration:** Start the app with `--debug` (or `debug=true` in `application.yml`) or hit `/actuator/conditions` to print the **ConditionEvaluationReport** showing every *Positive Match* and *Negative Match* (and exactly *why* an auto-config didn't trigger!).

#### Excluding an Auto-Configuration
- Annotation: `@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})`
- Property: `spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration`

#### Writing a Custom Spring Boot Starter (Common Senior Interview Question!)
1. Create two modules (convention): `my-lib-autoconfigure` (auto-config classes + `@ConfigurationProperties`) and `my-lib-starter` (empty POM pulling in `my-lib-autoconfigure` + core library).
2. Annotate config class with `@AutoConfiguration` (uses `proxyBeanMethods = false` by default) + `@ConditionalOnClass` + `@EnableConfigurationProperties`.
3. Guard each `@Bean` with `@ConditionalOnMissingBean` so consumers can override cleanly.
4. Register the FQN in `src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.

---

### 2.3 Externalized Configuration & Property Precedence

Spring Boot resolves configuration from highest precedence (wins) to lowest:

1. **Command-line arguments** (`--server.port=9090`)
2. **Java System properties** (`-Dserver.port=9090`)
3. **OS Environment variables** (`SERVER_PORT=9090` — relaxed binding maps `SPRING_DATASOURCE_URL` → `spring.datasource.url`)
4. **Profile-specific external config** (`application-{profile}.yml` outside JAR, e.g., Kubernetes ConfigMap mount)
5. **External `application.yml`** outside JAR
6. **Profile-specific packaged config** (`classpath:application-{profile}.yml`)
7. **Packaged `application.yml`** inside JAR
8. **`@PropertySource`** and default properties

#### `@ConfigurationProperties` vs `@Value`

| Feature | `@ConfigurationProperties` | `@Value("${...}")` |
| --- | --- | --- |
| **Type Safety & Grouping** | Strongly typed immutable Java `record` / POJO grouping related configs | Scattered single fields across classes |
| **Relaxed Binding** | Supports `camelCase`, `kebab-case`, `SNAKE_CASE` seamlessly | Exact property key match required |
| **Validation** | Works directly with `@Validated` + Jakarta constraints (`@NotBlank`, `@Min`, `@Positive`) — fails fast at startup! | No declarative JSR-380 validation |
| **SpEL Support** | No (pure configuration data) | Yes (`#{...}`) |
| **IDE Autocomplete** | Generates `spring-configuration-metadata.json` via annotation processor | None |

```java
@Validated
@ConfigurationProperties(prefix = "billing.gateway")
public record BillingGatewayProperties(
    @NotBlank String baseUrl,
    @NotNull Duration connectTimeout,
    @NotNull Duration readTimeout,
    @Min(1) @Max(5) int maxRetries
) {}
```

> **Interview Takeaway:** Always prefer immutable `@ConfigurationProperties` records with `@Validated` for production microservices—misconfigured timeouts or missing secrets fail immediately at container startup instead of throwing `NullPointerException` at 2 AM.

---

### 2.4 Embedded Web Servers & Java 21 Virtual Threads

Spring Boot embeds a web server directly in the fat/executable JAR (via `spring-boot-maven-plugin` / nested JAR loader):
- **Tomcat (Default Servlet container):** Uses a platform thread pool (`server.tomcat.threads.max=200`, `accept-count=100`, `max-connections=8192`).
- **Jetty / Undertow:** Lightweight Servlet alternatives (Undertow supports non-blocking XNIO workers).
- **Netty (Spring WebFlux):** Event-loop non-blocking server (small fixed thread pool = CPU cores).

#### Enabling Java 21+ Virtual Threads in Spring Boot 3.2+
```yaml
spring:
  threads:
    virtual:
      enabled: true
```
- Automatically switches Tomcat's request executor, `@Async` task executor, Kafka listeners, RabbitMQ listeners, and scheduled tasks to **Virtual Threads**.
- **Watch out for Pinning (Java 21–23):** Long I/O inside `synchronized` blocks (e.g., older JDBC drivers or legacy pools) pins the carrier platform thread. Keep drivers updated (PostgreSQL JDBC 42.7+, HikariCP 5.1+, or Java 24+ JEP 491 which removes `synchronized` pinning!) and verify with `-Djdk.tracePinnedThreads=full`.

---

### 2.5 Actuator, Health Probes & Graceful Shutdown (Kubernetes / EKS)

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

management:
  server:
    port: 8081                     # Isolate actuator from public API port!
  endpoint:
    health:
      probes:
        enabled: true              # Enables /actuator/health/liveness & /readiness
      show-details: when_authorized
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
```

#### How Graceful Shutdown Works During EKS Rolling Deployments
> **Spring Boot 3.4+ Note:** `server.shutdown=graceful` is now **enabled by default** (previously `immediate`).

1. Kubernetes sends **`SIGTERM`** and simultaneously removes the Pod IP from Service Endpoints (`kube-proxy` / ALB target group).
2. Optional `preStop` hook (`sleep 5`) absorbs propagation lag so ALB/kube-proxy stops routing new requests before Tomcat stops listening.
3. Spring Boot's **Graceful Shutdown** stops accepting new requests (returns `503` if any sneak in) and waits up to `timeout-per-shutdown-phase` (30s) for in-flight HTTP requests and Kafka/RabbitMQ listeners to finish cleanly.
4. Ensure Kubernetes `terminationGracePeriodSeconds` (e.g., `45s`) > `preStop` (5s) + `timeout-per-shutdown-phase` (30s) so Kubernetes doesn't send `SIGKILL` prematurely!

#### Liveness vs Readiness Probe Trap
- **Liveness (`/actuator/health/liveness`)** must check ONLY internal process health (`livenessState` — e.g., deadlocked/corrupted state). **NEVER include downstream DB or third-party API health in Liveness!** Otherwise a brief PostgreSQL hiccup makes Kubernetes restart-loop *all* your pods simultaneously (cascading outage).
- **Readiness (`/actuator/health/readiness`)** checks whether the pod can serve traffic (`readinessState` + critical local dependencies if appropriate). Failing readiness simply removes the pod from load balancer rotation without killing it.

---

### 2.6 Modern Spring Boot 3.4 / 3.5+ Cloud-Native Capabilities

#### 1. Native Structured Logging (Spring Boot 3.4 / 3.5+)
Eliminates external `logstash-logback-encoder` boilerplate by formatting JSON logs natively for ELK, Loki, and CloudWatch:
```yaml
logging:
  structured:
    format:
      console: ecs   # Supports ecs, logstash, gelf
    json:
      stacktrace:
        max-length: 4096   # Spring Boot 3.5+: cap stacktrace size for log pipelines
```
- **Why interviewers ask:** Emits uniform JSON fields (`@timestamp`, `log.level`, `trace.id`, `span.id`) directly at emission time, avoiding expensive regex parsing in log shippers.

#### 2. Unified SSL Bundles & Certificate Expiry Monitoring (Spring Boot 3.2–3.5+)
Configure PEM/JKS keystores and truststores once under `spring.ssl.bundle.*` and reuse across Tomcat, `RestClient`, Kafka, Redis, RabbitMQ, and MongoDB:
- Supports **hot certificate reload** (`reload-on-update: true`) when Kubernetes cert-manager rotates mounted secrets—zero pod restarts!
- Exposes `/actuator/ssl` and Micrometer metrics (`ssl.chains`, `ssl.chain.expiry`) to alert before certificate expiration.

#### 3. Unified Observability (Micrometer Observation API)
Spring Boot 3+ replaced Spring Cloud Sleuth with **Micrometer Observation (`ObservationRegistry`)** + **Micrometer Tracing** (OpenTelemetry / Brave bridge):
- A single `@Observed` or auto-instrumented observation emits **both metrics and distributed traces**.
- Automatically propagates W3C Trace Context (`traceparent`, `tracestate`) across `RestClient`, `WebClient`, Kafka/RabbitMQ headers, and JDBC DataSource proxies.

---

### 2.7 Spring Boot 3.x / 4.x AOT, GraalVM Native & Spring Boot vs Quarkus

#### What Happens During `./mvnw native:compile` (Spring AOT Pipeline)
1. **BeanFactory Inspection:** Evaluates `@Configuration` and `@Conditional*` conditions at build time.
2. **Static Code Generation:** Generates `BeanRegistrations` and `ApplicationContextInitializers` Java source replacing runtime classpath scanning and reflection.
3. **Reachability Metadata:** Emits GraalVM JSON hints (`reflect-config.json`, `resource-config.json`, `proxy-config.json`) via `RuntimeHintsRegistrar`.
4. **Closed-World Native Compilation:** GraalVM `native-image` performs aggressive dead-code elimination into a standalone OS binary.

| Dimension | Spring Boot (JVM) | Spring Boot (AOT + GraalVM Native) | Quarkus (Build-Time + GraalVM Native) |
| --- | --- | --- | --- |
| **DI / Metadata Processing** | Runtime reflection & classpath scanning | Build-time AOT code generation + reflection hints | Build-time augmentation (ArC CDI) from day 1 |
| **Startup Time** | 2–8 seconds | ~50–150 ms | ~20–80 ms |
| **Memory Footprint (RSS)** | ~250–600 MB | ~50–100 MB | ~30–70 MB |
| **Peak Throughput (Long-Running)** | **Highest** (C2 JIT + PGO optimizations) | Lower than JIT unless GraalVM Enterprise PGO | Lower than JIT unless PGO; great for high-density microservices |
| **Ecosystem & Maturity** | Largest enterprise Java ecosystem | Growing; some 3rd-party libs need custom hints | First-class native extensions across entire stack |

> **Interview Takeaway:** Choose **JVM mode** for long-running, high-throughput, CPU-intensive services where C2 JIT shines; choose **Native Image (Quarkus or Spring AOT)** for scale-to-zero/serverless workloads, ultra-fast autoscaling, or memory-constrained Kubernetes clusters where RSS savings directly slash AWS EKS node bills.
