# Spring Boot & Hibernate Study Notes — Section 03

## 3. Spring Transactions & Concurrency

> **Priority:** Critical

---

### 3.1 How `@Transactional` Works Under the Hood

Spring manages declarative transactions via **AOP Proxies** and **`ThreadLocal` connection binding**:

```text
Caller
  │
  ▼
┌──────────────────────────────────────────────────────────┐
│  AOP Proxy (OrderService$$SpringCGLIB)                   │
│   └─ TransactionInterceptor                              │
│        ├─ 1. PlatformTransactionManager.getTransaction() │
│        │      (e.g., JpaTransactionManager)              │
│        ├─ 2. Borrows JDBC Connection from HikariCP       │
│        ├─ 3. Binds Connection/EntityManager to current   │
│        │      Thread via TransactionSynchronizationMgr   │
│        ├─ 4. Sets autoCommit = false                     │
│        ├─ 5. Invokes target OrderService.placeOrder()    │
│        │      └─ Repositories reuse SAME ThreadLocal     │
│        │         Connection / EntityManager              │
│        └─ 6. Commit (normal exit) OR Rollback (Runtime   │
│               Exception / Error), then release conn      │
└──────────────────────────────────────────────────────────┘
```

#### Core Abstractions
- **`PlatformTransactionManager`** (blocking): Implementations include `JpaTransactionManager` (JPA/Hibernate), `DataSourceTransactionManager` (plain JDBC/MyBatis), `JtaTransactionManager` (XA 2PC).
- **`ReactiveTransactionManager`** (WebFlux/R2DBC): Binds transaction context to Reactor `Context` instead of `ThreadLocal`.
- **`TransactionSynchronizationManager`**: Holds active resources (`ThreadLocal<Map<Object, Object>>`), transaction name, isolation level, read-only flag, and post-commit callbacks.

> **Important Consequence of `ThreadLocal`:** Spawning a new thread (`@Async`, `CompletableFuture.supplyAsync`, `ExecutorService`) inside a `@Transactional` method **does NOT inherit the parent transaction!** The child thread gets a completely separate DB connection and cannot see uncommitted writes from the parent transaction.

---

### 3.2 Transaction Propagation Levels

Defines what happens when a `@Transactional` method is called by **another** `@Transactional` method.

| Propagation | Active TX Exists? | No Active TX Exists? | Common Use Case |
| --- | --- | --- | --- |
| **`REQUIRED`** *(Default)* | Joins existing TX | Creates a new TX | Standard service methods |
| **`REQUIRES_NEW`** | **Suspends** outer TX, borrows a **2nd DB connection**, starts independent TX | Creates a new TX | Audit logs, failure/dead-letter recording that MUST commit even if outer TX rolls back |
| **`NESTED`** | Creates a JDBC **`SAVEPOINT`** inside existing TX (partial rollback!) | Creates a new TX | Optional sub-steps (Supported by JDBC/DataSource; **NOT supported by `JpaTransactionManager`!**) |
| **`MANDATORY`** | Joins existing TX | Throws `IllegalTransactionStateException` | Low-level methods that must NEVER execute outside a caller's TX |
| **`SUPPORTS`** | Joins existing TX | Runs non-transactionally | Read-only helper methods |
| **`NOT_SUPPORTED`** | Suspends outer TX, runs non-transactionally | Runs non-transactionally | Non-DB operations (Wait: still holds outer DB connection open!) |
| **`NEVER`** | Throws `IllegalTransactionStateException` | Runs non-transactionally | Guarding methods that must never run inside a TX (e.g., slow remote HTTP calls) |

#### Pool Exhaustion Deadlock with `REQUIRES_NEW`!
Suppose HikariCP `maximum-pool-size = 10`, and 10 concurrent requests enter `outer()` (`REQUIRED`) — all 10 connections are now held! Each thread then calls `inner()` (`REQUIRES_NEW`), which suspends its outer connection (WITHOUT returning it to the pool!) and tries to borrow an **11th** connection.
- Result: **Classic Connection Pool Deadlock**! All 10 threads block until `connection-timeout` (30s) expires and fail with `SQLTransientConnectionException: Connection is not available`.
- **Rule of Thumb:** If using `REQUIRES_NEW`, ensure `poolSize > (maxConcurrentOuterThreads * 2)`—or better yet, decouple via asynchronous events (`@TransactionalEventListener(phase = AFTER_COMMIT)`).

---

### 3.3 Isolation Levels & Database Anomalies

#### Concurrency Anomalies
1. **Dirty Read:** Reading uncommitted changes made by another transaction that later rolls back.
2. **Non-Repeatable Read:** Reading the same row twice within one transaction and getting **different column values** because another committed TX updated it in between.
3. **Phantom Read:** Re-executing the same range `WHERE` query within one transaction and seeing **new/deleted rows** committed by another TX.
4. **Lost Update:** Two transactions read `balance = 100`, both compute `100 - 20 = 80`, and the second write silently overwrites the first!

#### SQL Isolation Levels

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Notes (PostgreSQL / MySQL InnoDB) |
| --- | --- | --- | --- | --- |
| **`READ_UNCOMMITTED`** | Possible | Possible | Possible | PostgreSQL treats this as `READ_COMMITTED` |
| **`READ_COMMITTED`** | Prevented | Possible | Possible | **PostgreSQL default** (each statement sees latest committed snapshot) |
| **`REPEATABLE_READ`** | Prevented | Prevented | Prevented in PG MVCC & InnoDB gap locks | **MySQL InnoDB default**; PostgreSQL uses Snapshot Isolation (may throw serialization error on concurrent update to same row) |
| **`SERIALIZABLE`** | Prevented | Prevented | Prevented | Strictest; PostgreSQL uses SSI (Serializable Snapshot Isolation) — **requires application-level retry on `SQLState 40001`!** |

> **Interview Takeaway:** Standard `READ_COMMITTED` does **NOT** prevent **Lost Updates** (e.g., two concurrent orders decrementing inventory from 1 to 0). Always combine `READ_COMMITTED` with **Optimistic Locking (`@Version`)**, **Pessimistic Locking (`SELECT ... FOR UPDATE`)**, or **Atomic SQL updates** (`UPDATE inventory SET qty = qty - :n WHERE id = :id AND qty >= :n`).

---

### 3.4 Rollback Rules & The `UnexpectedRollbackException` Trap

#### Default Rollback Behavior
- **Unchecked exceptions (`RuntimeException`, `Error`)**: **Automatically roll back** the transaction.
- **Checked exceptions (`Exception`, e.g., `IOException`, custom `PaymentException extends Exception`)**: **DO NOT roll back by default!** They **COMMIT** the transaction!
- **Fix:** Explicitly specify `@Transactional(rollbackFor = Exception.class)` (or extend `RuntimeException` for domain exceptions).

#### The `UnexpectedRollbackException` Trap (Very Popular Interview Question!)

```java
@Service
public class OrderService {
    @Transactional // Outer TX
    public void placeOrder(Order order) {
        orderRepo.save(order);
        try {
            // Inner method has @Transactional (REQUIRED -> joins SAME physical TX!)
            loyaltyService.addPoints(order.getCustomerId()); // Throws RuntimeException!
        } catch (RuntimeException e) {
            log.warn("Loyalty failed, ignoring so order still succeeds", e);
        }
    } // <-- BOOM! Throws UnexpectedRollbackException: Transaction silently rolled back
      //     because it has been marked as rollback-only!
}
```

**Why did this happen?**
1. `loyaltyService.addPoints()` joined the **same physical transaction** (`REQUIRED`).
2. When it threw a `RuntimeException`, its AOP `TransactionInterceptor` caught the exception and called `status.setRollbackOnly()` on the shared transaction before rethrowing.
3. Even though `OrderService` caught and swallowed the exception, when `placeOrder()` exits and Spring tries to `commit()`, it sees `rollbackOnly == true`, rolls back, and throws **`UnexpectedRollbackException`**!

**Fixes:**
- Make `loyaltyService` use `Propagation.REQUIRES_NEW` (mind connection pool sizing!), OR
- Publish an async event / Outbox message after order commits (`@TransactionalEventListener(phase = AFTER_COMMIT)`), OR
- Configure `noRollbackFor = LoyaltyException.class` on the inner method.

---

### 3.5 `@Transactional(readOnly = true)` Optimizations

Never skip `readOnly = true` on read-only service methods (`find*`, `get*`, `search*`). It unlocks **4 real performance wins**:
1. **Hibernate Dirty Checking Disabled:** Sets `FlushMode.MANUAL` and skips creating deep in-memory **loaded-state snapshots** for every loaded entity → cuts heap allocation and CPU during large reads!
2. **JDBC Driver Hint:** Calls `connection.setReadOnly(true)`, enabling databases/drivers to optimize internal transaction bookkeeping.
3. **Read-Replica Routing:** Works with custom `AbstractRoutingDataSource` (checking `TransactionSynchronizationManager.isCurrentTransactionReadOnly()`) to automatically route reads to PostgreSQL/RDS Read Replicas!
4. **Safety Guardrail:** Prevents accidental entity mutation writes during read queries.

---

### 3.6 The 7 Most Common `@Transactional` Pitfalls

| # | Pitfall | Why It Breaks | Correct Fix |
| --- | --- | --- | --- |
| 1 | **Self-invocation** (`this.innerTx()`) | Bypasses CGLIB/JDK AOP proxy | Extract to separate bean or use `TransactionTemplate` |
| 2 | **`private` / `final` method** | CGLIB cannot override `private`/`final` methods | Make method `public` (and non-`final`) |
| 3 | **Checked exception thrown** | Spring commits by default on checked exceptions | Add `rollbackFor = Exception.class` or throw unchecked exception |
| 4 | **Swallowing exception inside `REQUIRED`** | Marks shared TX `rollbackOnly` → `UnexpectedRollbackException` | Use `REQUIRES_NEW`, `noRollbackFor`, or post-commit event |
| 5 | **External HTTP / RabbitMQ / Kafka call inside `@Transactional`** | Holds precious HikariCP connection open during slow network I/O (pool exhaustion!) + dual-write inconsistency | Keep transactions short & DB-only; call HTTP outside TX or use **Transactional Outbox** |
| 6 | **`@Transactional` on `@PostConstruct`** | `@PostConstruct` runs before AOP proxy creation | Use `@EventListener(ApplicationReadyEvent.class)` or `TransactionTemplate` |
| 7 | **Catching `DataIntegrityViolationException` inside `@Transactional`** | DB constraint failure often happens at **flush/commit time** (after your method finishes!), and Postgres aborts the entire TX block anyway | Catch outside the transactional boundary or call `saveAndFlush()` + handle in separate TX |

---

### 3.7 Programmatic Transactions (`TransactionTemplate`) & `@TransactionalEventListener`

#### When to Use `TransactionTemplate`
When a method mixes **slow external I/O** (e.g., Stripe HTTP call, S3 upload) with **fast DB writes**:

```java
public Receipt checkout(CheckoutRequest req) {
    // 1. Fast DB TX #1: Reserve order as PENDING (connection released immediately!)
    Order order = txTemplate.execute(status -> orderRepo.save(Order.pending(req)));

    // 2. Slow external HTTP call (NO DB connection held!)
    PaymentResult result = paymentClient.charge(order.getId(), req.amount());

    // 3. Fast DB TX #2: Update order status + write Outbox event
    return txTemplate.execute(status -> {
        order.markPaid(result.txId());
        outboxRepo.save(OutboxEvent.orderPaid(order));
        return Receipt.from(order);
    });
}
```

#### `@TransactionalEventListener`
Fires an event handler **only after** the publishing transaction finishes a specific phase (`AFTER_COMMIT`, `AFTER_ROLLBACK`, `BEFORE_COMMIT`, `AFTER_COMPLETION`):

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderCreated(OrderCreatedEvent event) {
    // Runs ONLY if DB commit succeeded (never sends phantom emails on rollback!)
    // Note: If you need to write to DB here, you MUST add @Transactional(propagation = REQUIRES_NEW)
    // because the original transaction is already committed!
    notificationPublisher.publishEmailJob(event);
}
```
> **Reliability Caveat:** `@TransactionalEventListener(AFTER_COMMIT)` avoids phantom events on rollback, **but** if the JVM crashes right between DB commit and broker publish, the event is lost. For guaranteed delivery (payments/billing), write to an **Outbox table** inside the same DB transaction and relay via Debezium CDC or a polling worker!
