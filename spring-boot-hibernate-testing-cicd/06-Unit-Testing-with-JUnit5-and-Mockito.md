# Testing & CI/CD Study Notes — Section 06

## 6. Unit Testing with JUnit 5 & Mockito

> **Priority:** High

---

### 6.1 JUnit 5 Architecture

JUnit 5 is composed of **3 distinct sub-projects**:

```text
┌─────────────────────────────────────────────────────────────┐
│  JUnit 5 = JUnit Platform + JUnit Jupiter + JUnit Vintage   │
├─────────────────────────────────────────────────────────────┤
│  • JUnit Platform: Test discovery & Launcher API used by    │
│    IDEs, Maven Surefire, and Gradle                         │
│  • JUnit Jupiter:  Modern programming & Extension model     │
│    (@Test, @ExtendWith, @ParameterizedTest, @Nested)        │
│  • JUnit Vintage:  TestEngine to run legacy JUnit 3/4 tests │
└─────────────────────────────────────────────────────────────┘
```

#### Key JUnit 5 Lifecycle & Features

| Annotation | Behavior |
| --- | --- |
| **`@BeforeAll` / `@AfterAll`** | Runs once per test class (`static` by default, unless `@TestInstance(Lifecycle.PER_CLASS)` is used) |
| **`@BeforeEach` / `@AfterEach`** | Runs before/after **every** test method — JUnit creates a fresh test class instance per method by default (`PER_METHOD`) to prevent shared mutable state! |
| **`@DisplayName`** | Human-readable test names in CI/IDE reports |
| **`@Nested`** | Groups related test scenarios hierarchically (e.g., `WhenOrderIsPending`, `WhenOrderIsCancelled`) |
| **`@ParameterizedTest`** | Runs the same test logic across many inputs via `@ValueSource`, `@CsvSource`, `@EnumSource`, `@MethodSource` |
| **`@Tag("unit")` / `@Tag("integration")`** | Separates fast unit tests (Maven Surefire) from slow integration tests (Maven Failsafe / CI stage) |
| **`@ExtendWith(...)`** | Replaces JUnit 4's rigid `@RunWith`/`@Rule` — allows composing **multiple** extensions (`MockitoExtension`, `SpringExtension`, custom extensions) |

---

### 6.2 Writing Clean Unit Tests (AAA / Given-When-Then + AssertJ)

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Captor
    private ArgumentCaptor<Order> orderCaptor;

    @InjectMocks
    private OrderService orderService;

    @ParameterizedTest
    @ValueSource(strings = {"0.00", "-10.50"})
    @DisplayName("Should reject orders with zero or negative totals")
    void shouldRejectInvalidAmount(String amount) {
        var req = new CreateOrderRequest("cust-1", new BigDecimal(amount), "USD");

        assertThatThrownBy(() -> orderService.placeOrder(req))
            .isInstanceOf(InvalidOrderException.class)
            .hasMessageContaining("positive");

        verifyNoInteractions(orderRepository, paymentGateway);
    }

    @Test
    @DisplayName("Should persist order and charge gateway when request is valid")
    void shouldPersistAndChargeValidOrder() {
        // Given
        var req = new CreateOrderRequest("cust-1", new BigDecimal("99.99"), "USD");
        when(orderRepository.save(any(Order.class))).thenAnswer(inv -> inv.getArgument(0));
        when(paymentGateway.charge("cust-1", new BigDecimal("99.99")))
            .thenReturn(PaymentResult.approved("tx-42"));

        // When
        OrderReceipt receipt = orderService.placeOrder(req);

        // Then (AssertJ fluent assertions)
        assertThat(receipt.status()).isEqualTo(OrderStatus.PAID);
        assertThat(receipt.transactionId()).isEqualTo("tx-42");

        verify(orderRepository).save(orderCaptor.capture());
        assertThat(orderCaptor.getValue().getCustomerId()).isEqualTo("cust-1");
    }
}
```

#### Why Prefer AssertJ over Raw JUnit `assertEquals`?
- Fluent, readable, strongly typed (`assertThat(orders).hasSize(3).extracting(Order::getStatus).containsExactly(...)`).
- Rich `assertThatThrownBy(...)` and `assertThatCode(...).doesNotThrowAnyException()`.
- `assertAll(...)` (JUnit 5) or `SoftAssertions` (AssertJ) reports **all** failing assertions in one run instead of stopping at the first failure.

---

### 6.3 Mockito Deep Dive & Internals

#### `@Mock` vs `@Spy` vs `@InjectMocks`

| Annotation | What It Creates | When to Use |
| --- | --- | --- |
| **`@Mock`** | Complete ByteBuddy dummy proxy — all methods return defaults (`null`, `0`, `false`, empty collections) unless stubbed | Collaborators/external dependencies (repositories, HTTP clients, brokers) |
| **`@Spy`** | Wraps a **real object** — calls real methods unless specifically stubbed | Partial mocking of a real collaborator (use sparingly; often signals the class has too many responsibilities!) |
| **`@InjectMocks`** | Instantiates the **System Under Test (SUT)** and injects `@Mock`/`@Spy` fields via constructor (preferred), setter, or field injection | The class you are actually testing |

#### Subtle Mockito Pitfalls Every Senior Engineer Should Know

1. **`when(spy.method())` vs `doReturn(...).when(spy).method()`:**
   - On a **`@Spy`**, `when(spy.foo()).thenReturn(x)` **actually executes the real `foo()` method first** before recording the stub (causing side effects or `NullPointerException`)!
   - Always use **`doReturn(x).when(spy).foo()`** (or `doThrow(...)` for `void` methods) on spies.

2. **Strict Stubbing (`@ExtendWith(MockitoExtension.class)` default):**
   - Throws `UnnecessaryStubbingException` if you stub a method that is never called, and `PotentialStubbingProblem` if called with mismatched arguments.
   - **Never disable strictness blindly**—unused stubs expose dead tests or broken assumptions!

3. **Argument Matchers Rule:**
   - If you use **any** matcher (`any()`, `eq()`, `argThat()`), **every** parameter in that stub/verify call must use a matcher:
     - Wrong: `when(client.fetch("id-1", any())).thenReturn(...)` → `InvalidUseOfMatchersException`
     - Right: `when(client.fetch(eq("id-1"), any())).thenReturn(...)`

4. **Mocking `static` / `final` Methods:**
   - Mockito 5 uses `mockito-inline` (ByteBuddy agent) by default, allowing `final` classes/methods and `MockedStatic<T>` (inside `try-with-resources`).
   - **Design Guideline:** Don't mock `Instant.now()` or `UUID.randomUUID()` with `MockedStatic`! Inject **`java.time.Clock`** (`Clock.fixed(...)` in tests) and an `IdGenerator` interface instead—much cleaner and zero bytecode fragility!

---

### 6.4 Unit Testing Anti-Patterns to Avoid

| Anti-Pattern | Why It Hurts | Better Approach |
| --- | --- | --- |
| **Booting `@SpringBootTest` for unit tests** | Turns a 5 ms test into a 5,000 ms test | Test services/domain logic in plain JUnit 5 + Mockito with constructor injection |
| **Testing private methods via reflection** | Couples tests to internal refactoring | Test public behavior; if a private method is complex enough to need isolated tests, extract a collaborator class |
| **Over-mocking (mocking Value Objects / DTOs / `List`)** | Creates brittle tests that pass even when real behavior is broken | Instantiate real domain objects, DTOs, and `record`s; mock only I/O boundaries |
| **Asserting exact mock call order on non-critical calls** | Any harmless refactor breaks 20 tests | Verify **observable outcomes** (return values, captured state, critical side effects like `publishEvent`) rather than every internal getter call |
| **Flaky `Thread.sleep()` in async tests** | Wastes CI minutes and randomly fails under load | Use **Awaitility** (`await().atMost(2, SECONDS).untilAsserted(...)`) or deterministic `CountDownLatch` / `CompletableFuture` |
| **Chasing 100% line coverage blindly** | Leads to meaningless getter/setter tests with zero assertions | Aim for high **branch & behavior coverage** on business rules, edge cases, and failure paths (use **JaCoCo** gates + optional **PITest** mutation testing on critical billing/security modules) |

---

### 6.5 JUnit 5 Parallel Execution & Testing Custom Auto-Configurations

#### 1. JUnit 5 Parallel Execution (Speeding Up Unit Suites Safely)
Configure in `src/test/resources/junit-platform.properties`:
```properties
junit.jupiter.execution.parallel.enabled=true
junit.jupiter.execution.parallel.mode.default=same_thread
junit.jupiter.execution.parallel.mode.classes.default=concurrent
```
- Use `@Execution(ExecutionMode.CONCURRENT)` on stateless unit test classes.
- Use **`@ResourceLock("SYSTEM_PROPERTIES")`** (or `SAME_THREAD`) for any test touching shared state (environment/system properties, shared files, single DB schema) so parallel execution never introduces flaky races.

#### 2. Testing Custom Spring Boot Auto-Configurations (`ApplicationContextRunner`)
If you build a custom starter or `@Conditional*` bean, **never boot `@SpringBootTest`** just to verify conditional wiring—use **`ApplicationContextRunner`** (runs in ~50 ms!):
```java
private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
    .withConfiguration(AutoConfigurations.of(BillingClientAutoConfiguration.class));

@Test
void shouldBackOffWhenUserDefinesCustomBillingClient() {
    contextRunner
        .withUserConfiguration(CustomClientConfig.class)
        .run(context -> {
            assertThat(context).hasSingleBean(BillingClient.class);
            assertThat(context.getBean(BillingClient.class)).isInstanceOf(CustomBillingClient.class);
        });
}
```
