# Kafka & RabbitMQ Study Notes — Section 03

## 3. RabbitMQ Architecture, Exchanges, Queues & Async Workload Offloading

> **Priority:** High — RabbitMQ is a classic **"Smart Broker, Dumb Consumer"** AMQP 0-9-1 broker ideal for task queues, flexible routing, and offloading slow work (like email/SMS notifications) off synchronous HTTP request paths.

---

### 3.1 AMQP 0-9-1 Core Model: Producer → Exchange → Binding → Queue → Consumer

In RabbitMQ, **producers NEVER publish directly to queues**. They publish to an **Exchange**, which routes copies of the message into zero, one, or many **Queues** based on **Bindings** and **Routing Keys**.

```text
                ┌──────────────────────────────┐
                │          RabbitMQ            │
  Producer ────►│   Exchange (Topic/Direct)    │
  (routingKey:  │     │                 │      │
   "notify.sms")│  binding:          binding:  │
                │  "notify.email"    "notify.#"│
                │     │                 │      │
                │     ▼                 ▼      │
                │ [email.queue]   [audit.queue]│
                │     │                 │      │
                └─────┼─────────────────┼──────┘
                      ▼                 ▼
               Email Worker Pool   Audit Worker
```

#### Connections vs Channels (Critical Interview Detail!)
- **TCP Connection:** Heavyweight, long-lived socket between your Spring Boot app and RabbitMQ. Creating a TCP connection per thread/request kills performance!
- **Channel:** Lightweight virtual multiplexed session **inside** one TCP connection (each thread gets its own Channel; **Channels are NOT thread-safe**—never share a single Channel across threads!). Spring AMQP's `CachingConnectionFactory` pools Channels over a shared Connection automatically.

---

### 3.2 Exchange Types (Know All 4!)

| Exchange Type | Routing Logic | Example Use Case |
| --- | --- | --- |
| **Direct** | Exact match: `message.routingKey == binding.routingKey` | Point-to-point task queues (`order.created` → `billing.queue`), Dead-Letter Exchanges (DLX). |
| **Topic** | Wildcard pattern matching on dot-separated keys: **`*`** = exactly 1 word, **`#`** = 0 or more words | Multi-channel notifications (`notify.email.welcome`, `notify.sms.otp` matched by `notify.email.*`, `notify.sms.*`, `notify.#`). |
| **Fanout** | Broadcasts to **all** bound queues (ignores routing key completely) | Cache invalidation across pods, broadcasting domain events to multiple independent services. |
| **Headers** | Matches on AMQP message headers (`x-match=all` or `any`), ignores routing key | Complex multi-attribute routing when routing key strings aren't expressive enough (higher CPU overhead). |

> **Default Exchange (`""`):** RabbitMQ automatically binds every queue to the nameless direct exchange with `routingKey == queueName`.
> **Unroutable Messages:** If no queue binding matches, RabbitMQ **silently drops** the message unless you set `mandatory=true` (returns message via `ReturnCallback`) or configure an **Alternate Exchange (`alternate-exchange`)** to capture unroutable messages!

---

### 3.3 Queue Types: Classic vs Quorum Queues vs Streams

| Queue Type | Architecture & HA | When to Use |
| --- | --- | --- |
| **Classic Queue** | Single-node queue *(Classic Mirrored Queues were deprecated in 3.x and **removed in RabbitMQ 4.0!**)* | Transient/non-critical queues, temporary RPC reply queues where data loss on broker crash is acceptable. |
| **Quorum Queue** *(Production Default for HA)* | **Raft consensus replicated** across 3 or 5 nodes (`x-queue-type: quorum`). Strong durability, automatic leader election, built-in **poison-message delivery limit (`x-delivery-limit`)**! | **All production critical workloads** (billing, payments, email/SMS offloading, orders). |
| **RabbitMQ Streams** | Append-only, non-destructive persistent log (Kafka-like replay & high throughput inside RabbitMQ). | Large fan-out, replayable event streams when you want to stay inside RabbitMQ. |

---

### 3.4 Durability, Publisher Confirms, Consumer Acks & Prefetch (`QoS`)

#### 1. End-to-End Message Durability (All 3 Must Be Set!)
To survive a broker restart, you need **all three**:
1. **Durable Exchange** (`durable = true`)
2. **Durable Queue** (`durable = true`, or Quorum Queue which is always durable)
3. **Persistent Message** (`deliveryMode = 2` / `MessageDeliveryMode.PERSISTENT` — default in Spring `RabbitTemplate`)

#### 2. Publisher Confirms (At-Least-Once Publishing)
Without confirms, `basicPublish()` is fire-and-forget—if the broker crashes or hits a memory alarm, the message is silently lost!
- Enable **Publisher Confirms** (`spring.rabbitmq.publisher-confirm-type=correlated`) + **Publisher Returns** (`spring.rabbitmq.publisher-returns=true`, `mandatory=true`).
- Broker sends async `ACK` once the message is written to disk / replicated to Raft Quorum (or `NACK` on failure).
- *(Avoid AMQP `txSelect` transactions on the publisher side—they are ~100× slower than Publisher Confirms!)*

#### 3. Consumer Acknowledgements (`autoAck = false` Always in Prod!)
- **Auto-Ack (`autoAck = true`):** Broker deletes the message the moment it hits the TCP socket → if consumer crashes mid-processing, **message is permanently lost (at-most-once)**!
- **Manual Ack (`autoAck = false`):** Broker keeps the message in `unacked` state until the consumer responds:
  - `basicAck(deliveryTag, multiple=false)` → Processing succeeded; broker removes message permanently.
  - `basicNack(deliveryTag, multiple=false, requeue=true/false)` → Rejects one or multiple messages.
  - `basicReject(deliveryTag, requeue=true/false)` → Rejects a single message.
- **Poison Message Requeue Trap:** Calling `basicNack(..., requeue=true)` on a permanently malformed message puts it **right back at the head of the queue** → **infinite hot loop** burning 100% CPU! Always use `requeue=false` with a **Dead-Letter Exchange (DLX)** or bounded retries (`x-delivery-limit` on Quorum Queues / Spring `RetryOperationsInterceptor` + `RepublishMessageRecoverer`).
- **Consumer Timeout (`consumer_timeout`, default 30 min):** If a consumer holds an unacked message longer than 30 min (e.g., hung HTTP call), RabbitMQ closes the channel and redelivers the message to another consumer.

#### 4. Prefetch Count (`basicQos` / `prefetch`) — Fair Dispatch & Memory Safety
- RabbitMQ **pushes** messages to consumers. With unlimited prefetch (`0`), RabbitMQ floods one consumer's JVM heap with thousands of unacked messages—causing **OOM** and **uneven load** (if one worker is slow, other workers sit idle while messages pile up in the slow worker's buffer!).
- **Production Best Practice:** Set explicit prefetch (e.g., `spring.rabbitmq.listener.simple.prefetch=10` to `50` for fast I/O workers, or `1` for very slow heavy jobs) so RabbitMQ dispatches fairly across pods!

---

### 3.5 Retries & Dead-Letter Exchange (DLX) Pattern in RabbitMQ

RabbitMQ does not have a built-in native delayed-retry queue out of the box (unless using the delayed-message plugin), so the industry-standard pattern uses **TTL + DLX ("Parking Lot / Retry Loop")**:

```text
[app.exchange] ──► [notifications.email.q] ──(fail, nack requeue=false)──► [dlx.retry.exchange]
                        ▲                                                         │
                        │  (message expires after TTL=10s,                        ▼
                        │   auto-republished via DLX!)          [notifications.email.retry.10s.q]
                        └─────────────────────────────────────── (x-message-ttl: 10000,
                                                                  x-dead-letter-exchange: app.exchange)

After maxRetries (checked via `x-death` header count or Quorum Queue `x-delivery-limit`):
  ──► Route to [notifications.email.dlq] (Dead-Letter Queue for alerting, inspection & manual replay!)
```

> **TTL Head-of-Line Blocking Trap:** Never set **per-message TTL** with different durations in the **same** retry queue! RabbitMQ only checks expiration at the **head** of a Classic queue, so a 1-hour message at the head blocks a 5-second message behind it! Instead, create **separate fixed-TTL retry queues** (`retry.10s.q`, `retry.60s.q`, `retry.5m.q`).

---

### 3.6 Resume Deep-Dive: RabbitMQ Async Workload Offloading (Email/SMS → 40% Latency Reduction)

> **Interview Question You WILL Get:** *"Your resume mentions offloading email/SMS notifications to RabbitMQ and reducing API latency by 40%. Walk me through the exact before/after architecture, how you prevented message loss, handled SMTP/Twilio outages, and ensured users didn't receive duplicate emails/SMS."*

#### Before (Synchronous — High Latency & Fragile)
```text
Client ──POST /onboarding──► API Service ──► DB Commit (40ms)
                                         ──► SMTP Email API (250ms)
                                         ──► Twilio SMS API (220ms)
                             ◄── 201 Created (~510ms! Fails if Twilio is slow/down!)
```
- Every user request paid the p95/p99 latency of external SMTP/SMS providers and failed whenever a notification provider timed out.

#### After (Asynchronous Offloading with RabbitMQ)
```text
Client ──POST /onboarding──► API Service ──► DB Commit + Outbox/Publish (50ms)
                                                   │ (routingKey: notify.email / notify.sms)
                             ◄── 202/201 (~80–120ms: 40%+ latency reduction!)
                                                   ▼
                                        [notifications.topic] (Topic Exchange)
                                          ├──► [email.quorum.q] ──► Email Workers (prefetch=20) ──► SMTP
                                          └──► [sms.quorum.q]   ──► SMS Workers   (prefetch=20) ──► Twilio
                                                     │ (on transient 5xx/timeout: retry.30s.q -> retry.5m.q)
                                                     ▼ (on 4xx invalid address or max retries exceeded)
                                               [notifications.dlq] ──► Alert + Replay Dashboard
```

#### The 5 Production Guarantees to Highlight in Your Answer
1. **Zero Lost Notifications (Dual-Write Safety):** Either publish **after DB commit** using `@TransactionalEventListener(AFTER_COMMIT)` + Publisher Confirms (acceptable if rare JVM crash loss is tolerable) OR write a **`notification_outbox` row inside the same DB transaction** (zero loss even if RabbitMQ is temporarily unreachable!).
2. **Isolation of Email vs SMS Failure Domains:** Separate bindings (`notify.email.*` → `email.quorum.q`, `notify.sms.*` → `sms.quorum.q`). If Twilio is down for 10 minutes, SMS messages queue safely in `sms.quorum.q` while Email continues flowing at full speed!
3. **Smart Retry vs Fast-Fail to DLQ:**
   - **Transient failures** (SMTP 421, Twilio 503/429 rate-limit, timeout) → bounded exponential retry queues (`10s → 60s → 5m`) up to 3–5 attempts.
   - **Permanent failures** (invalid email format, unsubscribed phone number, deserialization error) → throw `AmqpRejectAndDontRequeueException` → straight to **DLQ** without wasting retries!
4. **Idempotency (No Duplicate Emails/SMS on Redelivery):**
   - Every message carries a deterministic **`notificationId` / `eventId`** (e.g., `WELCOME_EMAIL:<userId>`).
   - Worker checks/inserts `notificationId` into a `sent_notifications` table (`UNIQUE(notification_id)`) or Redis `SETNX` with TTL before calling SMTP/Twilio, recording `PENDING → SENT`.
5. **Backpressure & Observability:**
   - Explicit `prefetch` prevents worker OOM; HPA scales workers on queue depth (`rabbitmq_queue_messages_ready`); alerts fire on DLQ count > 0 and oldest unacked message age!
