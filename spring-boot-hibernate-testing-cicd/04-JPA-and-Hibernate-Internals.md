# Spring Boot & Hibernate Study Notes — Section 04

## 4. JPA & Hibernate Internals

> **Priority:** Critical

---

### 4.1 JPA vs Hibernate vs Spring Data JPA

```text
┌─────────────────────────────────────────────────────────────────┐
│  Spring Data JPA                                                │
│  (Repository abstraction: JpaRepository, derived queries,       │
│   Specifications, Projections, Auditing — reduces boilerplate)  │
├─────────────────────────────────────────────────────────────────┤
│  Jakarta Persistence API (JPA Specification)                    │
│  (Standard interfaces & annotations: EntityManager, @Entity,    │
│   @OneToMany, JPQL, Criteria API — NO implementation!)          │
├─────────────────────────────────────────────────────────────────┤
│  Hibernate ORM (JPA Provider / Implementation)                  │
│  (Persistence Context, Dirty Checking, Bytecode Proxies,        │
│   SQL Generation, Dialect, 1st/2nd-Level Cache)                 │
├─────────────────────────────────────────────────────────────────┤
│  HikariCP (Connection Pool) ──► JDBC Driver ──► PostgreSQL/MySQL│
└─────────────────────────────────────────────────────────────────┘
```

---

### 4.2 Entity Lifecycle States & The Persistence Context

The **Persistence Context** (backed by Hibernate's `Session` / JPA `EntityManager`) is a **first-level cache** scoped to a single transaction (by default). It guarantees **repeatable reads by identity** (`em.find(Order.class, 1L) == em.find(Order.class, 1L)` is `true` within the same session).

```text
                      new Order()
                          │
                          ▼
                   ┌─────────────┐
                   │  TRANSIENT  │  (Not in DB, not tracked by Persistence Context)
                   └──────┬──────┘
                          │ persist() / save()
                          ▼
                   ┌─────────────┐  detach() / clear() / TX closes   ┌──────────┐
    find()/JPQL ──►│   MANAGED   ├──────────────────────────────────►│ DETACHED │
                   │ (Tracked!)  │◄──────────────────────────────────┤ (Stale)  │
                   └──────┬──────┘            merge()                └──────────┘
                          │ remove() / delete()
                          ▼
                   ┌─────────────┐
                   │   REMOVED   │  (Scheduled for SQL DELETE at flush/commit)
                   └─────────────┘
```

#### Dirty Checking & Transactional Write-Behind
1. When Hibernate loads an entity, it stores **two copies** in the Persistence Context: the live Java object and an immutable `loadedState` array snapshot.
2. When you mutate `order.setStatus(PAID)` inside `@Transactional`, **no `UPDATE` SQL runs immediately** (and you do **NOT** need to call `repo.save(order)`!).
3. At **flush time** (before `commit()`, or before executing a JPQL query over the same table under default `FlushModeType.AUTO`), Hibernate compares every managed entity against its `loadedState` snapshot, detects changed fields, and executes batched `INSERT` / `UPDATE` / `DELETE` SQL in a fixed **ActionQueue order** (`INSERT` → `UPDATE` → collection updates → `DELETE`).

> **Flush Order Trap:** Because Hibernate executes `INSERT`s **before** `DELETE`s in a flush, deleting an entity with a unique constraint (`email = "a@b.com"`) and immediately inserting a new entity with the same unique key in the same transaction causes a `ConstraintViolationException` unless you call `entityManager.flush()` after the delete!

---

### 4.3 `LAZY` vs `EAGER` Fetching & Open-Session-In-View (OSIV)

#### Default Fetch Types in JPA (Memorize for Interviews!)
- **`@OneToMany`, `@ManyToMany`** → **`LAZY`** by default.
- **`@ManyToOne`, `@OneToOne`** → **`EAGER`** by default! **(HUGE performance trap!)**

**Golden Rule:** Explicitly set **`fetch = FetchType.LAZY`** on **ALL** `@ManyToOne` and `@OneToOne` associations! Fetch associations per-query only when a specific use case actually needs them.

#### `LazyInitializationException` & Why OSIV Must Be Disabled

By default, Spring Boot enables **Open Session In View (`spring.jpa.open-in-view=true`)** — it keeps the Hibernate `EntityManager` (and a **HikariCP DB connection!**) open across the *entire* HTTP controller and Jackson JSON serialization lifecycle!

```text
With OSIV = true (Spring Boot Default — DANGEROUS in Production!):
HTTP In ─► Open EntityManager ─► Service TX ─► Controller ─► Jackson serializes lazy fields
                                                             (Fires surprise N+1 SQL queries
                                                              OUTSIDE transaction while holding
                                                              a HikariCP connection!)

With OSIV = false (Production Best Practice!):
HTTP In ─► Controller ─► Service (@Transactional: fetch exact DTO/graph, close TX & release conn)
                     ─► Controller returns immutable DTO ─► Jackson serializes in memory (0 SQL!)
```

```yaml
spring:
  jpa:
    open-in-view: false   # ALWAYS set to false in production microservices!
```
- When `open-in-view=false`, accessing an uninitialized lazy proxy in a controller throws `LazyInitializationException` immediately in dev/tests—forcing you to fetch the exact data cleanly inside the service layer via **DTO projections**, **`JOIN FETCH`**, or **`@EntityGraph`**.

---

### 4.4 The N+1 Query Problem & All 4 Fixes

#### What Is the N+1 Problem?
Loading `N` parent entities (e.g., 100 `Order` rows = **1 SQL query**) and then iterating over a lazy collection (`order.getItems()`) or un-joined `@ManyToOne` (`order.getCustomer()`) fires **1 extra SQL query per parent** (`N` queries) → **101 SQL queries** for one API call!

```sql
-- Query 1:
SELECT * FROM orders LIMIT 100;
-- Queries 2..101 (N queries!):
SELECT * FROM order_items WHERE order_id = 1;
SELECT * FROM order_items WHERE order_id = 2;
...
SELECT * FROM order_items WHERE order_id = 100;
```

#### The 4 Fixes (and When to Use Each)

| Fix | How It Works | Caveat / Gotcha |
| --- | --- | --- |
| **1. `JOIN FETCH` (JPQL)** | `SELECT DISTINCT o FROM Order o JOIN FETCH o.items WHERE o.status = :s` | **NEVER combine `JOIN FETCH` on a `@OneToMany` collection with `Pageable`!** Hibernate logs `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory` and loads the **ENTIRE table into JVM RAM**! Also, fetching 2+ `List` bags throws `MultipleBagFetchException`. |
| **2. `@EntityGraph`** | Declarative `@EntityGraph(attributePaths = {"customer", "items"})` on Spring Data repository methods | **FETCH vs LOAD graph:** `FETCH` (default in Spring Data) makes unspecified attributes `LAZY`; `LOAD` keeps unspecified attributes at their entity mapping default. Same pagination caveat on collections as `JOIN FETCH`. |
| **3. Two-Query Pagination + `@BatchSize` / `IN` clause** | Step 1: Page only parent IDs (`SELECT o.id FROM Order o ... Pageable`). Step 2: `JOIN FETCH` by `WHERE o.id IN (:ids)` (or use `@BatchSize(size = 50)` / `default_batch_fetch_size: 50`) | **Best way to paginate parents with child collections!** Turns N+1 into just 2 fast SQL queries. |
| **4. DTO Projections (Interface / Class / `record`)** | `SELECT new com.app.OrderSummary(o.id, c.name, o.total) FROM Order o JOIN o.customer c` | **Fastest for read APIs!** Skips entity hydration, skips Persistence Context tracking, transfers only required columns. |

---

### 4.5 Entity Relationships, `equals`/`hashCode`, & Key Pitfalls

#### 1. Bidirectional `@OneToMany` / `@ManyToOne`
- Always make the **`@ManyToOne` side the owning side** (contains `@JoinColumn(name = "order_id")`).
- Put `mappedBy = "order"` on `@OneToMany`. Without `mappedBy` (unidirectional `@OneToMany` without `@JoinColumn`), Hibernate creates an unnecessary **join table**!
- Provide helper methods (`addItem(item)` / `removeItem(item)`) to keep both sides of the in-memory object graph synchronized.
- Prefer `@ManyToOne` **unidirectionally** when parent collections can grow large (e.g., 100,000 orders per customer — don't put `List<Order>` on `Customer`!).

#### 2. `@OneToOne` Lazy Loading Trap
- The **non-owning (parent) side** of a bidirectional `@OneToOne(mappedBy = ...)` **cannot be lazily proxied** by default because Hibernate doesn't know whether the FK exists in the child table (should the field be `null` or a proxy?), so it fires an eager `SELECT`!
- **Fix:** Use **`@MapsId`** (shared primary key) or make it unidirectional from the child side holding the FK, or enable bytecode enhancement.

#### 3. Entity `equals()` and `hashCode()` Pitfall
- **NEVER use Lombok `@Data` or `@EqualsAndHashCode` on JPA `@Entity` classes!**
  1. Comparing lazy associations triggers `LazyInitializationException` or N+1 queries.
  2. Using auto-generated `@Id` in `hashCode()` breaks `HashSet`/`HashMap`: before `persist()`, `id` is `null` (hash = 0); after `persist()`, `id` becomes `42` (hash changes → entity is lost inside the `Set`!).
- **Safe Patterns:**
  - Use an immutable **natural business key** (e.g., `UUID` assigned at construction or unique immutable `sku`), OR
  - Constant `hashCode()` (`return getClass().hashCode();`) + `equals()` comparing non-null `id` using `Hibernate.getClass(this)` (proxy-safe!).

---

### 4.6 Caching in Hibernate (1st-Level, 2nd-Level, Query Cache)

| Cache Level | Scope | Enabled by Default? | Notes |
| --- | --- | --- | --- |
| **1st-Level Cache (L1)** | Single `EntityManager` / Transaction | **Yes (always on)** | Prevents duplicate `SELECT` by ID within same TX; clear periodically (`em.flush(); em.clear();`) during bulk jobs to avoid `OutOfMemoryError`! |
| **2nd-Level Cache (L2)** | Shared across `SessionFactory` (or cluster via Redis/Hazelcast/Infinispan) | **No** | Caches entity state by ID (`@Cacheable` + concurrency strategy `READ_ONLY` / `READ_WRITE`); great for rarely changing reference data (countries, currencies, plans) |
| **Query Cache** | Caches query params → list of entity IDs | **No** | Invalidates entire table region on *any* table write — can actually **hurt** performance on write-heavy tables! |

---

### 4.7 Batch Inserts/Updates & ID Generation Traps

#### Why `GenerationType.IDENTITY` Disables Hibernate Batching!
With `IDENTITY` (PostgreSQL `SERIAL` / MySQL `AUTO_INCREMENT`), Hibernate **must execute each `INSERT` immediately** during `persist()` to get the generated primary key back for the Persistence Context—completely disabling JDBC batching!

**Fix for High-Throughput Bulk Writes:**
1. Use **`GenerationType.SEQUENCE`** with `allocationSize = 50` (Hibernate fetches 1 sequence value and allocates 50 IDs in memory using the `pooled` optimizer!).
2. Configure Hibernate batching:
```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc.batch_size: 50
        order_inserts: true
        order_updates: true
        batch_versioned_data: true
```
3. For PostgreSQL, append `?reWriteBatchedInserts=true` to the JDBC URL (rewrites batched inserts into multi-row `INSERT INTO ... VALUES (...), (...), (...)` — 5–10x faster!).
4. Flush and clear (`em.flush(); em.clear();`) every `batch_size` entities to keep heap flat.

---

### 4.8 Optimistic vs Pessimistic Locking

| Feature | Optimistic Locking (`@Version`) | Pessimistic Locking (`LockModeType.PESSIMISTIC_WRITE`) |
| --- | --- | --- |
| **SQL Mechanism** | `UPDATE orders SET ..., version = 2 WHERE id = 1 AND version = 1` (0 rows updated → `OptimisticLockException`) | `SELECT ... FROM inventory WHERE id = 1 FOR UPDATE` (acquires DB row lock) |
| **Contention Profile** | **Low-to-medium contention** (no DB locks held while processing) | **High contention** on hot rows (e.g., flash-sale inventory, wallet balance) |
| **Failure Handling** | Catch `ObjectOptimisticLockingFailureException` & retry (with bounded retries + jitter) | Callers wait until lock releases or `lock_timeout` expires (risk of deadlocks if lock ordering is inconsistent!) |
| **Queue / Worker Pattern** | Not suitable for job claiming | **`FOR UPDATE SKIP LOCKED`** — lets multiple worker pods claim non-overlapping Outbox/Job rows concurrently with zero blocking! |

---

### 4.9 Spring Data JPA & HikariCP Production Essentials

#### Spring Data JPA `save()` Trap (`persist` vs `merge`)
- If `entity.getId() == null`, `SimpleJpaRepository.save()` calls `em.persist()` (1 SQL `INSERT`).
- If you pre-assign a `UUID` in the constructor (`id != null`), `save()` thinks it's a **detached entity** and calls `em.merge()`, firing an **unnecessary extra `SELECT` before every `INSERT`!**
- **Fix:** Implement `Persistable<UUID>` with a `@Transient boolean isNew = true` flag (flipped to `false` in `@PostLoad` / `@PostPersist`), or use `@Version` (null version tells Spring Data it's new!).

#### HikariCP Connection Pool Sizing
- **Myth:** "More connections = higher throughput."
- **Reality:** Too many active DB connections cause massive CPU context switching and lock contention on PostgreSQL.
- **HikariCP Formula:** `connections ≈ (core_count * 2) + effective_spindle_count` — typically **10–20 connections per microservice pod** (remember: `10 pods × 20 connections = 200 DB connections`, which must stay safely below RDS/PostgreSQL `max_connections`!).
- **Key Tuning Properties:**
  - `maximum-pool-size: 10–20`
  - `connection-timeout: 5000` (fail fast instead of stalling 30s!)
  - `max-lifetime: 1800000` (slightly less than DB/proxy idle timeout)
  - `leak-detection-threshold: 10000` (logs stack trace if a connection is held >10s — catches missing TX boundaries or OSIV leaks!)

---

### 4.10 Modern Hibernate 6 / 7 Internals & High-Performance Features

1. **SQM (Semantic Query Model) & ANTLR 4 Query Parser (Hibernate 6+):**
   - Replaced the legacy ANTLR 3 AST parser. Both HQL/JPQL and Criteria queries compile into a unified, strongly-typed **SQM tree** before SQL generation—yielding cleaner SQL, stricter SQL-92 `NULL`/boolean semantics, and standardized JDBC type descriptors across dialects.
2. **`StatelessSession` for High-Throughput Bulk / ETL Jobs:**
   - Command-oriented session with **no Persistence Context (L1 cache)**, **no dirty checking**, **no cascades**, and **no entity listeners**.
   - Requires explicit `.insert()`, `.update()`, `.upsert()`, or `.delete()` calls—ideal for migrating or importing millions of rows with flat heap usage.
3. **`@Immutable`, `@SQLRestriction`, and `@SoftDelete`:**
   - **`@Immutable`** (`org.hibernate.annotations.Immutable`): Marks read-only/append-only entities (audit logs, ledger entries, lookup tables) so Hibernate **skips dirty-checking snapshots** completely.
   - **`@SQLRestriction("deleted = false")`**: Replaces the deprecated **`@Where`** annotation in Hibernate 6.3+ to append a global SQL predicate on queries.
   - **`@SoftDelete`** (Hibernate 6.4+): First-class soft-delete mapping (`deleted` boolean/timestamp column) automatically translating `em.remove()` into `UPDATE ... SET deleted = true` and filtering queries.
4. **Bytecode Enhancement (`hibernate-enhance-maven-plugin`):**
   - Compile-time instrumentation of `@Entity` classes enabling:
     - **Dirty tracking without memory snapshots** (`SelfDirtinessTracker` tracks mutated fields directly instead of deep-cloning `loadedState` arrays).
     - **Attribute-level lazy loading** (`@Basic(fetch = FetchType.LAZY)` on large `BLOB`/`TEXT` columns).
     - **Automatic bidirectional association management**.
5. **Production SQL Diagnostics:**
   - Enable `hibernate.generate_statistics=true` (in staging/perf tests, not permanently in prod) and `hibernate.session.events.log.LOG_QUERIES_SLOWER_THAN_MS=200` (or `datasource-proxy` in tests) to detect N+1 query explosions and slow queries before release.
