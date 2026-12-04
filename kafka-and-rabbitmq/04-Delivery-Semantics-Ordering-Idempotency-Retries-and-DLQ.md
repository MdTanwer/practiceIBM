# Kafka & RabbitMQ Study Notes — Section 04

## 4. Delivery Semantics, Ordering, Idempotency, Retries & Dead-Letter Queues

> **Priority:** High — Senior backend interviews almost always probe the gap between theoretical "exactly-once" and real-world **end-to-end effectively-once** systems.

---

### 4.1 Delivery Semantics: At-Most-Once vs At-Least-Once vs Effectively-Once

| Semantic | Mechanism | Crash Failure Mode | Typical Use Case |
| --- | --- | --- | --- |
| **At-Most-Once** | Commit offset / `autoAck` **BEFORE** processing (or `acks=0`). | Crash after commit/ack → **message lost**, never duplicated. | Non-critical telemetry, clickstream metrics, real-time logs. |
| **At-Least-Once** *(Industry Standard)* | Process + persist to DB **FIRST**, then manually commit offset / `basicAck`. | Crash after DB write, before commit/ack → **message redelivered (duplicate!)**. | Orders, billing, notifications, inventory (paired with **idempotent consumers**!). |
| **Exactly-Once (Kafka EOS)** | Transactional Producer (`transactional.id`) + `sendOffsetsToTransaction()` + Consumer `isolation.level=read_committed`. | Atomic **Kafka-to-Kafka ONLY** (`consume → transform → produce`). | Kafka Streams / Flink pipelines reading from Kafka and writing back to Kafka. |
| **Effectively-Once (End-to-End)** | **At-Least-Once delivery + Idempotent Consumer** (DB unique constraint / processed-event table / downstream idempotency key) + **Transactional Outbox** on the producer side. | Safe across **DBs, REST APIs, Stripe, SMTP/Twilio**, and Kafka/RabbitMQ! | **Payments, ledger entries, order state transitions, notifications.** |

> **Critical Senior Insight (Interview Trap!):** *"If I enable Kafka Transactions (`transactional.id` + `read_committed`), will my customer never receive a duplicate email or duplicate Stripe charge?"*
> **NO!** Kafka transactions ONLY atomically span Kafka topics + `__consumer_offsets`. They **cannot** roll back an external SMTP call, Stripe charge, or PostgreSQL commit! For external side effects, you MUST build **end-to-end idempotency** (e.g., forwarding `payment_id` as Stripe's `Idempotency-Key` + recording outcomes in a durable DB table with a `UNIQUE` constraint).

---

### 4.2 Closing the Dual-Write & Offset-Commit Failure Windows

#### Window 1 (Producer Side): Saving to DB + Publishing to Kafka/RabbitMQ
```text
BAD (Dual Write — NOT Atomic!):
  1. orderRepo.save(order)  ──► DB commits
  2. [POD CRASHES / BROKER TIMEOUT!]
  3. kafkaTemplate.send(...) ──► NEVER HAPPENS! Order exists, event lost forever!

GOOD (Transactional Outbox Pattern):
  Single DB @Transactional:
    1. orderRepo.save(order)
    2. outboxRepo.save(new OutboxEvent("OrderCreated", payload))
  Separate Relay (Debezium CDC OR Poller with FOR UPDATE SKIP LOCKED):
    3. Reads unpublished outbox rows ──► Publishes to Kafka/RabbitMQ ──► Marks published
```

#### Window 2 (Consumer Side): Writing to DB + Committing Offset / Acking
```text
At-Least-Once + Idempotent Consumer (Atomic Deduplication):
  1. Receive event(eventId = "evt-901", ...)
  2. Begin DB @Transactional:
       a. INSERT INTO processed_events(event_id) VALUES ('evt-901')  -- PK/UNIQUE!
          (If DuplicateKeyException / 0 rows on ON CONFLICT DO NOTHING -> ALREADY PROCESSED! Skip!)
       b. Apply business state change (e.g., credit ledger / update order)
     Commit DB Transaction
  3. Commit Kafka offset (ack.acknowledge()) OR RabbitMQ basicAck(deliveryTag)
```
- If the consumer crashes between Step 2 and Step 3, the broker redelivers `evt-901`.
- On retry, Step 2a hits the `UNIQUE` constraint, detects it was already processed, skips the side effect safely, and executes Step 3!

---

### 4.3 Ordering Guarantees & Why Messages Arrive Out of Order

#### Kafka Ordering Rules
- **Guaranteed ONLY within a single partition** (messages with the same `key` go to the same partition via `murmur2(key) % numPartitions`).
- **5 Ways Per-Key Ordering Breaks in Production:**
  1. **Null or inconsistent keys** across producers (e.g., `orderId` on one service vs `customerId` on another).
  2. **Increasing partition count** on a live topic → `hash(key) % 6 != hash(key) % 12`, so new events for an active `order-101` jump to a different partition and overtake older buffered events!
  3. **Async worker pools inside the consumer** → Poll thread hands records `[offset 10, offset 11]` to a thread pool; thread 2 finishes offset 11 before thread 1 finishes offset 10! *(Fix: shard in-memory work queues by key, or process synchronously per partition).*
  4. **Non-blocking Retry Topics (`@RetryableTopic`)** → Offset 10 fails and moves to `orders-retry-10s`, while offset 11 (`OrderCancelled`) succeeds immediately on the main topic! *(Fix: carry an entity `version`/`sequenceNumber` and enforce monotonic state transitions downstream!)*
  5. **Multiple producers without causal ordering** or retries with `enable.idempotence=false` & `max.in.flight > 1`.

#### RabbitMQ Ordering Rules
- RabbitMQ preserves FIFO order for a single publisher → single exchange → single queue → **single active consumer (`prefetch=1`, no requeue)**.
- **Ordering breaks immediately** with multiple competing consumers on one queue, `basicNack(requeue=true)` (requeues at head/tail out of sequence), or TTL retry queues.
- **Workarounds if strict per-entity ordering is needed in RabbitMQ:** Consistent Hash Exchange (`x-consistent-hash`) sharding keys to dedicated queues with `x-single-active-consumer: true`, **or use Kafka instead!**

---

### 4.4 Retry Strategies & Dead-Letter Queues (Blocking vs Non-Blocking)

| Pattern | How It Works | Ordering | Throughput Impact | Best For |
| --- | --- | --- | --- | --- |
| **Blocking In-Consumer Retry** (`DefaultErrorHandler` + `FixedBackOff` / `ExponentialBackOff`) | Pauses the partition briefly, retries the same record in-place N times, then sends to **DLT** (`DeadLetterPublishingRecoverer`). | **Preserved** (strict per-partition) | Blocks that partition during retries (keep total retry time **well below `max.poll.interval.ms`**!). | Strict ordering (ledger, account state) & quick transient blips (100ms–2s). |
| **Non-Blocking Retry Topics** (Spring Kafka `@RetryableTopic` or RabbitMQ TTL+DLX retry queues) | Immediately routes failed record to `orders-retry-0` (10s) → `orders-retry-1` (60s) → `orders-dlt`; main consumer moves on! | **Relaxed** (later events for same key can overtake!) | **High throughput** — one slow/failing key never stalls the entire partition! | Notifications (email/SMS), webhook calls, independent tasks. |
| **Fast-Fail to DLT/DLQ** | Non-retryable exceptions (`DeserializationException`, `JsonProcessingException`, `IllegalArgumentException`, HTTP `400`) skip retries completely and land directly in DLT/DLQ! | Preserved | Zero wasted retries | Poison pills, schema mismatches, bad client input. |

#### Handling Poison Pills Safely (Never Block Forever, Never Drop Silently!)
1. **Deserialization Poison Pill (Kafka):** Wrap your value deserializer in Spring Kafka's **`ErrorHandlingDeserializer`**! Without it, a malformed JSON/Avro record throws inside `poll()` *before* your listener or `DefaultErrorHandler` even sees it—causing an **infinite crash loop** on the exact same offset!
2. **DLT / DLQ Metadata to Preserve:** Always keep original `topic`/`queue`, `partition`, `offset`, `key`, `headers` (`X-Correlation-Id`), raw payload bytes, exception class + stacktrace, and timestamp.
3. **Replay Strategy:** Fix the bug or patch the payload, then run a controlled, idempotent replay tool (either shifting back to main topic or consuming DLT with a dedicated replay consumer)—and **alert immediately** whenever DLT/DLQ depth rises above 0!
