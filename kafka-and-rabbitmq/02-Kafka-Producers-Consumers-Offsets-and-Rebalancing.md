# Kafka & RabbitMQ Study Notes — Section 02

## 2. Kafka Producers, Consumers, Offsets, Rebalancing & Schema Registry

> **Priority:** High — 70% of Kafka production bugs (data loss, duplicates, rebalance storms, lag spikes, schema breakages) come from misconfigured producer/consumer settings.

---

### 2.1 Producer Send Pipeline & Key Configurations

```text
ProducerRecord(topic, key, value, headers)
  │
  ▼ 1. Interceptors (tracing headers, metrics)
  ▼ 2. Serializers (Object ──► byte[] via JSON / Avro / Protobuf)
  ▼ 3. Partitioner (explicit partition > hash(key)%N > sticky partition)
  ▼ 4. RecordAccumulator (in-memory per-partition batches, bounded by buffer.memory)
  ▼ 5. Sender I/O Thread (compresses batch, sends to partition Leader broker)
  ▼ 6. Broker Ack ──► Callback / RecordMetadata(topic, partition, offset)
```

#### Durability Trio: `acks`, `min.insync.replicas` & `enable.idempotence`

| `acks` | Behavior | Trade-off |
| --- | --- | --- |
| `acks=0` | Fire-and-forget; never waits for broker reply. | Fastest, highest data loss risk (metrics/telemetry only). |
| `acks=1` | Waits for **leader** write only. | Data **lost** if leader crashes before followers replicate! |
| `acks=all` (`-1`) | Waits for **all current ISR** replicas to acknowledge. *(Default in Kafka 3.0+)* | Strongest durability—**MUST** be paired with `min.insync.replicas >= 2` (and `RF = 3`)! |

> **Critical Interview Trap:** `acks=all` alone does NOT guarantee multi-broker durability! If `min.insync.replicas=1` and both followers fall out of ISR, `acks=all` silently degrades to `acks=1`. With **`RF=3`, `min.insync.replicas=2`, `acks=all`**, Kafka tolerates 1 broker failure cleanly and **rejects writes (`NotEnoughReplicasException`)** if 2 brokers fail—choosing consistency/durability over silent data loss.

#### Idempotent Producer (`enable.idempotence=true`)
- **Problem:** Broker writes a batch, but network drops before the producer receives the `ACK`. Producer retries → duplicate record appended to partition!
- **How Kafka solves it:** Each producer gets a **Producer ID (PID)** and assigns a monotonically increasing **sequence number** per partition. The broker tracks the last sequence per `(PID, partition)` and deduplicates retries automatically!
- **Modern Default (Kafka 3.0+):** `enable.idempotence=true`, `acks=all`, `retries=Integer.MAX_VALUE` (bounded by `delivery.timeout.ms`, default 2 min), and `max.in.flight.requests.per.connection <= 5` (Kafka guarantees per-partition ordering up to 5 in-flight requests when idempotence is enabled—you do **NOT** need to crush throughput by setting `max.in.flight=1`!).
- **Scope Limitation:** Producer idempotence ONLY protects a single producer session against network-retry duplicates. It does **NOT** stop duplicates caused by an upstream client calling your REST API twice or an app restarting and re-producing the same event!

#### Throughput vs Latency Tuning

| Config | Default | Effect & Tuning Guidance |
| --- | --- | --- |
| `linger.ms` | `0` (or `5` in Kafka 4.0) | Time producer waits to fill a batch before sending. Setting `5–20ms` drastically boosts throughput & compression ratio at minimal latency cost. |
| `batch.size` | `16 KB` | Max bytes per partition batch. Increase to `32–64 KB` for high-throughput streams. |
| `compression.type` | `none` | Use **`lz4`** (lowest CPU, great speed) or **`zstd`** (best ratio) in production. Avoid `gzip` for latency-sensitive workloads. |
| `buffer.memory` | `32 MB` | Total producer memory pool for queued batches. If full, `.send()` blocks up to `max.block.ms` (default 60s) then throws `TimeoutException`. |
| `delivery.timeout.ms` | `120000` (2m) | Upper bound on total time (batching + retries) to report success/failure for a record. |

---

### 2.2 Consumers, Consumer Groups & Parallelism

```text
Topic "orders" (4 Partitions: P0, P1, P2, P3)

Consumer Group A ("payment-service", 2 instances):
  Consumer A1 ◄── P0, P1
  Consumer A2 ◄── P2, P3

Consumer Group B ("analytics-service", 5 instances):
  Consumer B1 ◄── P0
  Consumer B2 ◄── P1
  Consumer B3 ◄── P2
  Consumer B4 ◄── P3
  Consumer B5 ◄── (IDLE! Consumers > Partitions adds ZERO parallelism!)
```

- **Pub/Sub + Queue in one model:**
  - **Within the same Consumer Group (Queue / Competing Consumers):** Each partition is assigned to **at most ONE consumer** at a time → horizontal scaling without duplicate processing across group members.
  - **Across different Consumer Groups (Pub/Sub Fan-out):** Every group independently receives all messages and tracks its own offsets in the internal compacted topic **`__consumer_offsets`**.
- **Scaling Ceiling:** Maximum active consumers in a single group = **number of partitions**. Adding a 5th consumer to a 4-partition topic leaves it idle!

---

### 2.3 Offsets & Commit Strategies

- **Current (Fetch) Offset:** Next record the consumer will read in memory.
- **Committed Offset:** Last durably checkpointed position stored in `__consumer_offsets` (used after crash or rebalance).
- **`auto.offset.reset`** (applies ONLY when no committed offset exists OR committed offset was purged by retention):
  - `earliest`: Start from oldest retained offset (good for new analytics/replay groups).
  - `latest`: Start from new records only (default; trap if a new group starts after events were already produced!).
  - `none`: Throw `NoOffsetForPartitionException` (strict safety).

#### Auto Commit vs Manual Commit

| Strategy | How It Works | Risk / Verdict |
| --- | --- | --- |
| **Auto Commit** (`enable.auto.commit=true`) | Commits last polled offset every `auto.commit.interval.ms` (5s) on the next `poll()`. | **Dangerous with async processing:** If you hand records to a worker thread pool and call `poll()` again, offsets commit *before* work finishes (**at-most-once / data loss**). Also causes duplicates if consumer crashes before the 5s interval. |
| **Manual Sync** (`commitSync()`) | Explicitly commits **after** DB/business processing completes; blocks and retries transient errors. | Standard for **at-least-once** reliability (Spring Kafka `AckMode.RECORD` or `AckMode.MANUAL_IMMEDIATE`). |
| **Manual Async** (`commitAsync()`) | Non-blocking commit; does **not** retry on failure (to avoid overwriting a newer offset with a stale retry!). | Combine `commitAsync()` in the normal loop + `commitSync()` inside `finally` / `onPartitionsRevoked()`! |

---

### 2.4 Consumer Liveness & Rebalancing (Classic vs Cooperative vs KIP-848)

#### The Two Independent Consumer Timers (Huge Interview Favorite!)
Kafka separates **liveness** (background heartbeat thread) from **processing progress** (poll loop thread):

| Parameter | Default | Role | What Happens If Violated |
| --- | --- | --- | --- |
| `heartbeat.interval.ms` | `3s` | Background thread heartbeat frequency to Group Coordinator. Set to `<= 1/3` of `session.timeout.ms`. | — |
| `session.timeout.ms` | `45s` *(was 10s in old Kafka)* | Max time without a heartbeat before Coordinator declares consumer dead (crash/network partition). | Triggers rebalance; partitions reassigned. |
| `max.poll.interval.ms` | `300s` (5 min) | Max time between two `poll()` calls. Detects **livelocked/stuck processing** even while heartbeats succeed! | Consumer leaves group → **rebalance storm + `CommitFailedException`**! |
| `max.poll.records` | `500` | Max records returned per `poll()`. | If 1 record takes 1s, 500 records = 500s > `max.poll.interval.ms` (300s) → **guaranteed rebalance storm!** Lower `max.poll.records` (e.g., 50)! |

#### Evolution of Kafka Consumer Rebalancing

| Protocol / Strategy | How It Works | Production Impact |
| --- | --- | --- |
| **Eager Rebalance** (`RangeAssignor`, `RoundRobinAssignor`) | **Stop-the-world:** Every consumer revokes ALL partitions before reassignment. | Full group pause during every deploy/scale event! |
| **Incremental Cooperative Rebalance** (`CooperativeStickyAssignor`) | Only the few partitions that actually need to move are revoked; all other partitions keep processing uninterrupted! | Eliminates stop-the-world pauses during rolling Kubernetes deployments. |
| **Static Group Membership** (`group.instance.id`) | Gives each pod/consumer a persistent ID. Brief restarts within `session.timeout.ms` reuse the exact same partition assignment—**zero rebalance!** | Essential for stateful consumers / Kubernetes rolling restarts. |
| **Next-Gen Consumer Protocol (KIP-848, GA in Kafka 4.0)** | Moves assignment logic from client-side Group Leader to the **server-side Group Coordinator**; consumers reconcile partition changes incrementally without global sync barriers. | Faster, simpler, resilient rebalances at massive scale (`group.protocol=consumer`). |

---

### 2.5 Schema Registry & Schema Evolution

Kafka brokers treat keys and values as **opaque `byte[]`**. Without schema governance, a producer adding/renaming a field breaks downstream consumers with deserialization poison pills!

**How Schema Registry (Avro / Protobuf / JSON Schema) works:**
1. Producer registers schema → receives a compact 4-byte integer **Schema ID**.
2. Producer prepends `[magic byte (0x0) + 4-byte Schema ID + serialized payload]` (tiny overhead; no full schema repeated per message).
3. Consumer reads Schema ID, fetches & caches schema from Registry, and deserializes safely.

#### Compatibility Modes (Must Know for Interviews!)

| Mode | Meaning | Safe Changes | Rollout Order |
| --- | --- | --- | --- |
| **BACKWARD** *(default)* | **New consumers** can read **old data** | Add optional field (with default); delete field | Upgrade **Consumers FIRST**, then Producers |
| **FORWARD** | **Old consumers** can read **new data** | Add field (old ignores unknown); delete optional field | Upgrade **Producers FIRST**, then Consumers |
| **FULL** *(best for multi-team topics)* | Both BACKWARD & FORWARD | Add/delete **optional fields with defaults ONLY** | Either order! |
| **TRANSITIVE variants** (`BACKWARD_TRANSITIVE`, `FULL_TRANSITIVE`) | Checks against **all** prior versions, not just the immediately previous version | Safest when topics have long retention/replay | — |

> **Rule of Thumb:** Never rename a field or change a field's data type in place—**expand-and-contract**: (1) add new optional field with default, (2) dual-write or migrate consumers, (3) stop writing old field, (4) remove later.
