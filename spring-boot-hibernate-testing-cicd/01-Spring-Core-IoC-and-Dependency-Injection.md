# Spring Boot & Hibernate Study Notes — Section 01

## 1. Spring Core, IoC Container & Dependency Injection

> **Priority:** Critical

---

### 1.1 Inversion of Control (IoC) and Dependency Injection (DI)

#### 1. What is IoC vs DI?

- **Inversion of Control (IoC)** is the broader architectural principle where the framework—not your application code—controls object creation, wiring, lifecycle, and execution flow ("Don't call us, we'll call you").
- **Dependency Injection (DI)** is the specific design pattern Spring uses to implement IoC: instead of a class instantiating its collaborators with `new`, the IoC container **injects** them from the outside.

```text
Without DI (Tightly Coupled):
OrderService ──new──► StripePaymentGateway ──new──► PostgresOrderRepository
(Hard to unit test, hard to swap implementations, hidden dependencies)

With Spring IoC / DI (Loosely Coupled):
                 ┌───────────────────────────┐
                 │    Spring IoC Container   │
                 │   (ApplicationContext)    │
                 └──────┬─────────────┬──────┘
                        │ injects     │ injects
                        ▼             ▼
                 ┌──────────────┐  ┌────────────────────┐
                 │ OrderService ├─►│ PaymentGateway     │ (Interface)
                 └──────────────┘  │  ▲                 │
                                   │  └─ StripeGateway  │ (Bean)
                                   │  └─ MockGateway    │ (Test)
                                   └────────────────────┘
```

#### 2. `BeanFactory` vs `ApplicationContext`

| Feature | `BeanFactory` | `ApplicationContext` (extends `BeanFactory`) |
| --- | --- | --- |
| **Instantiation Timing** | **Lazy** — creates singleton beans only when `getBean()` is called | **Eager** — pre-instantiates all non-lazy singletons at startup (fail-fast!) |
| **BeanPostProcessors / AOP** | Must be registered programmatically | Automatically detected and registered |
| **Events (`ApplicationEventPublisher`)** | Not supported | Supported (`@EventListener`, `@TransactionalEventListener`) |
| **Environment & Profiles** | Not built-in | Full `Environment`, `@Profile`, property sources |
| **Internationalization (i18n)** | Not supported | `MessageSource` support |
| **Usage** | Memory-constrained / internal low-level container | Standard container in all Spring & Spring Boot applications |

> **Interview Takeaway:** Eager singleton initialization in `ApplicationContext` is a deliberate fail-fast design: misconfigured beans, missing properties, or broken wiring fail immediately at startup rather than on the first production request.

---

### 1.2 Dependency Injection Types & Best Practices

#### 1. Constructor vs Setter vs Field Injection

| Type | How It Works | Verdict |
| --- | --- | --- |
| **Constructor Injection** | Dependencies passed via constructor (single constructor doesn't need `@Autowired`) | **Recommended (Default)** — enables `final` immutable fields, guarantees fully initialized objects, trivial plain-Java unit testing without reflection, immediately surfaces circular dependencies |
| **Setter Injection** | Dependencies passed via `@Autowired` setter methods | Use only for **optional** or reconfigurable dependencies |
| **Field Injection** | `@Autowired private PaymentClient client;` | **Anti-pattern** — hides coupling (easy to accumulate 15 dependencies), prevents `final` immutability, forces reflection or Spring context in unit tests, masks design flaws |

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;

    // Single constructor (Spring 4.3+): @Autowired is optional
    public OrderService(OrderRepository orderRepository, PaymentGateway paymentGateway) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
    }
}
```

> **Important:** Since **Spring 4.3**, if a Spring-managed bean class has **only one constructor**, `@Autowired` is not required—Spring automatically uses it for dependency injection (which also pairs cleanly with Lombok's `@RequiredArgsConstructor`).
> - **Multiple constructors:** You **must** annotate the target constructor with `@Autowired` so Spring knows which one to invoke; otherwise Spring falls back to a no-arg constructor (if present) or fails at startup.
> - **JUnit 5 test classes:** Constructor injection in Spring tests is *not* implicit by default—you still need `@Autowired` on the test constructor unless `@TestConstructor(autowireMode = AutowireMode.ALL)` (or `spring.test.constructor.autowire.mode=all`) is configured.

#### 2. Resolving Multiple Beans of the Same Type

When multiple beans implement `NotificationSender` (`EmailSender`, `SmsSender`):
1. **`@Primary`**: Marks one implementation as the default fallback when no qualifier is specified.
2. **`@Qualifier("smsSender")`**: Explicitly selects a specific bean by name or custom qualifier annotation (takes precedence over `@Primary`).
3. **Injecting `List<NotificationSender>` or `Map<String, NotificationSender>`**: Spring injects **all** matching beans (strategy pattern!). Ordering can be controlled via `@Order`.

```java
@Service
public class NotificationDispatcher {
    private final Map<String, NotificationSender> senders;

    // Key = bean name ("emailSender", "smsSender")
    public NotificationDispatcher(Map<String, NotificationSender> senders) {
        this.senders = senders;
    }
}
```

#### 3. Circular Dependencies

`ServiceA → ServiceB → ServiceA`
- With **constructor injection**, Spring fails fast at startup with `BeanCurrentlyInCreationException` (Spring Boot 2.6+ disables circular references by default!).
- With **setter/field injection**, Spring *historically* broke singleton cycles via its **3-level singleton cache** (`singletonObjects`, `earlySingletonObjects`, `singletonFactories`), exposing an early/uninitialized reference.
- **Right Fix (Architecture):** Extract shared logic into a third service (`ServiceC`), decouple via Spring events (`ApplicationEventPublisher`), or rethink domain boundaries. Avoid masking it with `spring.main.allow-circular-references=true` or `@Lazy` unless strictly unavoidable.

---

### 1.3 Bean Lifecycle (End-to-End)

Understanding the exact lifecycle explains how `@Value`, `@Autowired`, `@PostConstruct`, `@Transactional`, and `@Async` actually work under the hood.

```text
1. Scan & Load BeanDefinitions (@ComponentScan, @Configuration, AutoConfiguration)
       │
       ▼
2. BeanFactoryPostProcessor runs (e.g., ConfigurationClassPostProcessor, PropertySourcesPlaceholderConfigurer)
   ──► Modifies BeanDefinitions BEFORE any bean is instantiated!
       │
       ▼
3. Instantiation (Constructor call / @Bean factory method)
       │
       ▼
4. Populate Properties (Dependency Injection: @Autowired, @Value)
       │
       ▼
5. Aware Callbacks (BeanNameAware, BeanFactoryAware, ApplicationContextAware)
       │
       ▼
6. BeanPostProcessor.postProcessBeforeInitialization()
   ──► CommonAnnotationBeanPostProcessor invokes @PostConstruct!
       │
       ▼
7. Initialization Callbacks
   ──► InitializingBean.afterPropertiesSet() → custom @Bean(initMethod = "...")
       │
       ▼
8. BeanPostProcessor.postProcessAfterInitialization()
   ──► AnnotationAwareAspectJAutoProxyCreator wraps the bean in an AOP PROXY
       (@Transactional, @Async, @Cacheable, @Secured)!
       │
       ▼
9. Bean is Ready in Singleton Cache (Serving requests)
       │
       ▼  (Application shutdown / SIGTERM)
10. Destruction Callbacks
   ──► @PreDestroy → DisposableBean.destroy() → custom @Bean(destroyMethod = "...")
```

> **Critical Interview Trap:** `@PostConstruct` runs **before** AOP proxies are created in `postProcessAfterInitialization()`! Therefore, putting `@Transactional` on a `@PostConstruct` method **will NOT start a transaction**. Use `ApplicationReadyEvent` (`@EventListener(ApplicationReadyEvent.class)`) or `TransactionTemplate` instead.

---

### 1.4 Bean Scopes & Scoped Proxy Pitfalls

| Scope | Lifecycle | Thread Safety |
| --- | --- | --- |
| **`singleton`** (default) | One instance **per Spring IoC container** (not per JVM!) | Must be **stateless** (shared across all HTTP threads!) |
| **`prototype`** | New instance every time it is requested from the container | Safe per caller; **Spring does NOT call `@PreDestroy`!** |
| **`request`** (Web) | One instance per HTTP request | Isolated per request thread |
| **`session`** (Web) | One instance per HTTP session | Shared across concurrent requests in same session |
| **`application`** (Web) | One instance per `ServletContext` | Must be thread-safe |

#### The Singleton-Injecting-Prototype (or Request) Trap

If a `singleton` bean directly injects a `prototype` or `request`-scoped bean, injection happens **only once at startup**—so the prototype behaves like a singleton!

**Solutions:**
1. **`ObjectProvider<MyPrototype>`** (cleanest, zero reflection): Call `provider.getObject()` each time you need a fresh instance.
2. **`@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)`**: Injects a CGLIB proxy that looks up the active request's real instance on every method call.
3. **`@Lookup` method injection**: Spring overrides the method via CGLIB to fetch from the container.

---

### 1.5 `@Component` vs `@Bean` and `@Configuration(proxyBeanMethods)`

| Aspect | `@Component` (`@Service`, `@Repository`, `@Controller`) | `@Bean` inside `@Configuration` |
| --- | --- | --- |
| **Target** | Class-level (auto-detected via `@ComponentScan`) | Method-level (explicit factory method) |
| **Best For** | Your own application classes | **Third-party classes** (e.g., `ObjectMapper`, `RestClient`, `DataSource`) or conditional/complex creation logic |
| **Special Semantics** | `@Repository` enables JPA/JDBC exception translation (`PersistenceExceptionTranslationPostProcessor`) | Full programmatic control over constructor args and wiring |

#### `@Configuration` Full Mode vs Lite Mode (`proxyBeanMethods`)

```java
@Configuration(proxyBeanMethods = true) // Default: Full Mode (CGLIB subclassed)
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }

    @Bean
    public JdbcTemplate jdbcTemplate() {
        // Intercepted by CGLIB proxy: returns the SINGLETON DataSource bean,
        // NOT a second HikariDataSource instance!
        return new JdbcTemplate(dataSource());
    }
}
```
- When **`proxyBeanMethods = true`** (default): Spring generates a CGLIB subclass of `AppConfig` so inter-`@Bean` method calls (`dataSource()`) return the managed singleton from the container.
- When **`proxyBeanMethods = false`** (Lite mode, used heavily in Spring Boot auto-configurations): No CGLIB proxy is generated → faster startup & lower memory, **provided** you pass dependencies as method parameters (`jdbcTemplate(DataSource ds)`) instead of calling `dataSource()` directly.

---

### 1.6 Spring AOP Internals (JDK Dynamic Proxy vs CGLIB)

Spring implements `@Transactional`, `@Async`, `@Cacheable`, `@Retryable`, and security annotations using **Runtime Proxies** (Spring AOP), **not** bytecode weaving (unless you explicitly enable full AspectJ).

```text
Caller ──► [ AOP Proxy (CGLIB / JDK) ] ──► Before Advice (e.g., Begin TX)
                                       ──► Target Bean Method
                                       ──► After/Throw Advice (Commit / Rollback)
```

| Feature | JDK Dynamic Proxy | CGLIB Proxy (Default in Spring Boot 2+) |
| --- | --- | --- |
| **Mechanism** | Implements target's **interfaces** via `java.lang.reflect.Proxy` | Generates a runtime **subclass** extending the target class |
| **Requirement** | Target must implement an interface | Class cannot be `final`; intercepted methods cannot be `final` or `private` |
| **Spring Boot Default** | Used if `spring.aop.proxy-target-class=false` and interface exists | **Default (`proxy-target-class=true`)** — works even without interfaces |

#### The #1 Spring AOP Pitfall: Self-Invocation

```java
@Service
public class InvoiceService {

    public void processBatch(List<Invoice> invoices) {
        for (Invoice inv : invoices) {
            // BUG: calls `this.saveInvoice(inv)` directly on target object!
            // Bypasses the AOP proxy -> @Transactional / @Async / @Cacheable is IGNORED!
            saveInvoice(inv);
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveInvoice(Invoice inv) { ... }
}
```

**Why it fails:** Inside `processBatch`, `this` refers to the raw target instance, **not** the proxy wrapping it.

**Clean Fixes:**
1. **Extract `saveInvoice` to a separate bean** (`InvoicePersistenceService`) — best design (follows SRP).
2. Use **`TransactionTemplate`** programmatically for fine-grained transaction boundaries.
3. (Last resort) Inject `ObjectProvider<InvoiceService>` or enable AspectJ compile-time/load-time weaving.

> **Interview Takeaway:** Spring AOP proxies can **only** intercept external calls arriving through the proxy on **non-private, non-final** methods (and for `@Transactional`, `public` methods by default).
