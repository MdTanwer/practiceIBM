# Kafka & RabbitMQ Study Notes — Section 06

## 6. Kafka & RabbitMQ Production Scenarios & Senior Interview Q&A

> **Must practice for 4+ YOE interviews:** Interviewers test operational maturity through realistic incident & design scenarios. Always structure your answer in 4 beats: **(1) Impact & Evidence to gather → (2) Root Cause → (3) Safe/Reversible Mitigation → (4) Long-Term Prevention**.

---

### 6.1 Quick Incident & Scenario Lookup Matrix

| Production / Interview Scenario | Likely Root Cause & Immediate Action |
| --- | --- |
| **Kafka:** Consumer lag spikes suddenly while brokers look healthy | Check per-partition lag (1 hot partition vs all), rebalance rate, consumer exceptions, GC pauses, and **downstream DB/API latency** before scaling consumers. |
| **Kafka:** Rebalance storm + near-zero throughput after deploy | `max.poll.interval.ms` exceeded by slow batch processing, or pod crash-loop/liveness probe failures. Lower `max.poll.records`, switch to `CooperativeStickyAssignor` / KIP-848, use static membership (`group.instance.id`). |
| **Kafka:** Producers succeed, but consumer receives **zero** records | Wrong topic/group/cluster, `auto.offset.reset=latest` on a new group, `isolation.level=read_committed` waiting on an **uncommitted/open transaction** (LSO stalled!), missing ACLs, or consumer crashed before logging. |
| **Kafka:** One partition lags while others drain normally | **Hot key skew** (celebrity `user_id`), **poison pill** looping on one offset, or partition-specific downstream lock/failure. |
| **Kafka:** Scaling consumers from 6 → 12 makes throughput **worse** | Only 6 partitions (6 idle consumers!), extra rebalance overhead, or 12 consumers saturating a shared DB connection pool/row locks! |
| **Kafka:** Low consumer CPU (~10%), yet lag keeps growing | Blocking synchronous I/O (slow DB/REST calls, downstream rate-limits), lock contention, or overly large `fetch.min.bytes` / small `max.poll.records`. CPU scaling won't help—fix I/O batching or sink capacity! |
| **Kafka:** Broker fails right after producer `ACK` — is data safe? | Only if **`acks=all` + `RF=3` + `min.insync.replicas >= 2` + `unclean.leader.election.enable=false`**. If `acks=1` or `min.insync.replicas=1`, data can be lost! |
| **Kafka:** `RecordTooLargeException` for 5MB image/JSON payloads | **Claim-Check Pattern:** Upload blob to **S3/GCS** and publish only the immutable S3 URI + SHA-256 checksum + metadata to Kafka! |
| **Kafka:** Broker disk hits 95% and rejects writes | Check largest topics/partitions (`kafka-log-dirs`), verify log cleaner didn't crash on compacted topics, check oversized `retention.ms`/`retention.bytes`, temporarily trim safe retention or add storage/brokers (throttled reassignment!). |
| **RabbitMQ:** Publishers suddenly hang / time out on `basicPublish()` | **Memory or Disk Watermark Alarm** triggered (`vm_memory_high_watermark` / `disk_free_limit`): RabbitMQ applies TCP backpressure (`flow` / `blocked` connections) to protect the broker from OOM! |
| **RabbitMQ:** 1 worker OOMs while 5 other workers sit idle | **`prefetch = 0` (unlimited)** pushed thousands of unacked messages into the first connected consumer! Fix by setting explicit `prefetch` (e.g., `10–50`). |
| **RabbitMQ:** Consumer CPU hits 100% and logs repeat the same error 1,000×/sec | Poison message calling `basicNack(requeue=true)` — infinite hot loop! Fix with `requeue=false` + DLX or Quorum Queue `x-delivery-limit`. |

---

### 6.2 Top 12 Deep-Dive Kafka Scenarios

#### Scenario 1: Order Event Pipeline Architecture
**Prompt:** Design an order pipeline where Payment, Fulfillment, and Analytics consume order events independently.
- **Topic & Key:** `orders.events` keyed by stable `order_id` (guarantees per-order sequence within a partition).
- **Consumer Groups:** Separate groups (`payment-cg`, `fulfillment-cg`, `analytics-cg`) so each scales, fails, and replays independently.
- **Durability:** `RF = 3`, `min.insync.replicas = 2`, `unclean.leader.election.enable = false`, producer `acks = all`, `enable.idempotence = true`.
- **Reliability:** Manual offset commit after idempotent DB write; bounded retries + DLT preserving headers/error context; distinguish business declines (e.g., insufficient funds — do NOT retry!) from infra failures (retry!).

#### Scenario 2: Increasing Partitions Without Breaking Per-Key Ordering
**Prompt:** Topic has 6 partitions; traffic will grow 5× and team wants 24 consumers. Can we just run `kafka-topics --alter --partitions 24`?
- **Trap:** Increasing partitions changes `murmur2(key) % N` (`hash(k) % 6 != hash(k) % 24`)! In-flight events for the same `order_id` can land on a new partition and overtake older buffered events!
- **Safe Strategy:**
  - First verify you actually need 24 partitions (check if the bottleneck is DB/API I/O rather than partitions).
  - If strict cross-boundary per-key order matters: create a new versioned topic (`orders.events.v2` with 24 partitions), drain old topic consumers before switching producers (or dual-read with entity version checks), then cut over cleanly.

#### Scenario 3: Celebrity / Hot-Key Partition Skew
**Prompt:** A `user_id`-keyed clickstream has 3 celebrity accounts overwhelming Partition 2 while the other 11 partitions sit at 5% load.
- **Diagnosis:** Confirm via per-partition byte rate, lag divergence, and key-frequency sampling. Adding more consumers will **never** split a single hot partition!
- **Fixes (pick based on ordering needs):**
  1. Key by a **finer sub-entity** (`session_id` or `post_id`) if strict global per-user ordering isn't actually required.
  2. **Salted / Sharded Keys** (`user_id + "#" + (hash(eventId) % K)`) if downstream can reconcile/aggregate across shards.
  3. **Dedicated Hot-Tenant Topic / Isolation** for known VIP/celebrity accounts so noisy neighbors never degrade standard users.

#### Scenario 4: Consumer Group Rebalance Storm
**Prompt:** After a new release, the consumer group rebalances every 5 minutes and throughput drops to zero.
- **Root Causes:**
  1. Batch processing exceeds `max.poll.interval.ms` (e.g., `max.poll.records=500` × `1s/record` = `500s > 300s`).
  2. Pod crash-loops / aggressive Kubernetes liveness probes / long stop-the-world JVM GC pauses missing `session.timeout.ms`.
- **Fix:**
  - Roll back faulty deploy or stop crash-loops first.
  - Reduce `max.poll.records` (e.g., `50` instead of `500`) so worst-case batch duration stays well under `max.poll.interval.ms`.
  - Use **`CooperativeStickyAssignor`** (or Kafka 4.0 KIP-848 `group.protocol=consumer`) + **Static Membership (`group.instance.id`)** so brief rolling pod restarts don't trigger group-wide rebalances.

#### Scenario 5: Poison Pill Blocking a Partition
**Prompt:** One corrupted JSON record at Partition 3, Offset 84210 crashes the consumer on every restart.
- **Wrong Fixes:** Infinite retry (stalls partition forever) or silently swallowing & committing (silent data loss).
- **Right Fix:**
  - Wrap value deserializer with Spring Kafka **`ErrorHandlingDeserializer`** so malformed bytes don't crash inside `poll()`.
  - Configure `DefaultErrorHandler` with `DeadLetterPublishingRecoverer` and mark `DeserializationException` / `JsonProcessingException` as **not retryable** → immediately routes to `orders.events.DLT` with original topic, partition, offset, raw bytes, and exception headers, then advances the offset cleanly!
  - Fix producer/schema bug, repair/replay DLT records idempotently, and alert whenever DLT count > 0.

#### Scenario 6: Consumers Stopped Receiving Messages, Yet Producers Succeed
**Prompt:** Producers get successful `RecordMetadata`, yet your consumer group receives nothing.
- **Systematic Checklist:**
  1. Verify bootstrap cluster, topic name, group ID, and partition assignment (`kafka-consumer-groups --describe`).
  2. Check `auto.offset.reset=latest` (new group started *after* messages were published!).
  3. **Subtle Senior Check:** Check `isolation.level=read_committed`! If a transactional producer opened a transaction and hung/never committed (or crashed before `transaction.timeout.ms`), the **Last Stable Offset (LSO)** freezes and ALL `read_committed` consumers stall on that partition!
  4. Verify ACLs (`READ` on topic + `READ` on consumer group), deserialization exceptions being swallowed, or paused listener containers.

#### Scenario 7: Offline Consumer Missed History (`auto.offset.reset` Trap)
**Prompt:** A consumer was offline for 10 days on a topic with 7-day retention (`retention.ms=7d`). When restarted, records are missing.
- **Explanation:** Once segments expire past `retention.ms`, they are **permanently deleted** from Kafka—`auto.offset.reset=earliest` can only replay what is *still retained* (days 4–10), NOT expired days 1–3!
- **Recovery:** Backfill days 1–3 from the source DB / S3 archive / data lake into a backfill topic or separate backfill consumer group (with idempotent processing). Long-term: set `retention.ms` > max outage + catch-up SLA + safety margin (or enable **Tiered Storage** to S3!).

#### Scenario 8: "Exactly-Once" Pipeline Still Sent Duplicate Emails / Double-Charged Customers
**Prompt:** We enabled Kafka transactions (`transactional.id` + `read_committed`), yet a customer was charged/emailed twice after a pod crash!
- **Explanation:** Kafka Transactions ONLY atomically couple Kafka produce + Kafka offset commits. They **cannot** roll back external side effects (Stripe HTTP API, SMTP server, external DB).
- **Fix:** Treat exactly-once as an **end-to-end property**:
  - Pass deterministic `payment_id` as the payment gateway's **`Idempotency-Key`**.
  - Record processed `event_id` in a DB table (`UNIQUE(event_id)`) atomically with state changes.
  - Commit Kafka offset ONLY after durable DB commit.

#### Scenario 9: Adding New Brokers During a Traffic Spike Made Latency Worse
**Prompt:** Team added 3 brokers during Black Friday and immediately reassigned partitions—latency doubled!
- **Why:** Reassigning partitions triggers massive **inter-broker replication traffic** saturating NIC bandwidth and disk I/O right during peak traffic, and newly assigned leaders may start with cold OS page caches!
- **Fix:** Always apply **replication throttling** (`--throttle` / `leader.replication.throttled.rate` & `follower.replication.throttled.rate`), move partitions in small batches during off-peak hours, and run preferred leader election carefully.

#### Scenario 10: Schema Rollout Broke Legacy Consumers
**Prompt:** Producer team added a required field `taxRegion` (no default) to an Avro/JSON schema and older consumers immediately failed.
- **Containment:** Halt producer rollout / roll back producer, route failing offsets to DLT (never drop).
- **Prevention:** Enforce **Schema Registry CI checks** with `BACKWARD` or `FULL` compatibility (disallow schema auto-registration in prod!), always add new fields as **optional with defaults**, and deploy **consumers before producers** for backward-compatible changes.

#### Scenario 11: Large Messages (`RecordTooLargeException`)
**Prompt:** Producers need to send 10 MB PDF invoices through Kafka.
- **Best Architecture — Claim-Check Pattern:** Upload the 10 MB PDF to **Amazon S3**, then publish a tiny 1 KB Kafka event containing `{invoiceId, s3Uri, sha256Checksum, contentType, sizeBytes}`. Keeps Kafka brokers lean, fast, and cheap to replicate (RF=3)!
- **Only if truly required in Kafka:** Must coordinate 5 settings together: producer `max.request.size`, topic/broker `message.max.bytes`, broker `replica.fetch.max.bytes`, consumer `max.partition.fetch.bytes`, and `fetch.max.bytes`.

#### Scenario 12: GDPR / Right-to-be-Forgotten (PII in Long-Retained Kafka Logs)
**Prompt:** Legal demands deletion of User 123's personal data from a 1-year-retained Kafka topic.
- **Why naive compaction isn't enough:** Regular topics (`cleanup.policy=delete`) are immutable; even compacted topics keep active segments and backups until segments roll and clean.
- **Senior Solution — Crypto-Shredding:** Encrypt PII fields per user with a per-user Data Encryption Key (DEK) stored in a KMS/key-store DB (or store PII only in a DB and publish anonymized `userId` tokens in Kafka). On GDPR erasure, **delete the user's DEK**—all historical retained PII in Kafka and backups becomes permanently unreadable instantly!

---

### 6.3 Top 5 Deep-Dive RabbitMQ Production Scenarios

#### Scenario 13: RabbitMQ Memory/Disk Alarm Blocks All Publishers
- **Symptom:** Checkout/Onboarding APIs suddenly time out waiting for RabbitMQ confirms while RabbitMQ UI shows red memory/disk alarms.
- **Cause:** Slow or dead consumers let queues grow until broker hits `vm_memory_high_watermark` (default 40% RAM) or `disk_free_limit`; RabbitMQ deliberately **blocks all publishing connections** to avoid crashing.
- **Fix:** Scale/fix consumers immediately, inspect DLQs/unacked counts, ensure **Quorum Queues** (or Lazy Queues on Classic) flush payloads to disk early instead of keeping millions of messages in RAM, and set `x-max-length` / `x-max-length-bytes` + alerting well before watermark thresholds!

#### Scenario 14: Unacked Message Leak & Consumer Channel Timeout
- **Symptom:** Messages sit in `Unacked` state, consumers stop receiving new messages, and 30 minutes later messages suddenly redeliver.
- **Cause:** Consumer code catches/swallows an exception (or deadlocks on a DB/HTTP call without timeouts) and forgets to call `basicAck`/`basicNack` in a `try/catch/finally` block, exhausting the `prefetch` window until RabbitMQ's 30-min `consumer_timeout` forcefully closes the channel!
- **Fix:** Use Spring AMQP's container-managed acknowledgement (`AckMode.AUTO` — which actually does **manual broker acks** after the listener returns cleanly, and nacks on exception!) or strict `try/finally` with `MANUAL`, plus explicit HTTP/DB timeouts on all downstream calls.

#### Scenario 15: Infinite Poison-Message Requeue Loop
- **Symptom:** Queue depth stays at `1`, but consumer CPU is 100% and logs print the exact same `NullPointerException` thousands of times per second.
- **Cause:** Default Spring AMQP `defaultRequeueRejected=true` (or manual `basicNack(tag, false, true)`) puts the poison message straight back into the queue endlessly.
- **Fix:** Set `defaultRequeueRejected=false` + configure a **Dead-Letter Exchange (DLX)** (or throw `AmqpRejectAndDontRequeueException` on non-retryable errors), AND set **`x-delivery-limit`** on Quorum Queues as a broker-enforced circuit breaker against infinite redelivery!

#### Scenario 16: Classic Mirrored Queue Split-Brain vs Quorum Queue Failover
- **Question:** *"Why did RabbitMQ 4.0 remove Classic Mirrored Queues in favor of Quorum Queues?"*
- **Answer:** Classic Mirrored Queues used a non-consensus custom replication protocol prone to **split-brain data loss** during network partitions and slow blocking synchronization when a node rejoined. **Quorum Queues** use the **Raft consensus algorithm** (requiring a majority quorum, e.g., 2 of 3 nodes), guaranteeing strong data safety, fast leader election, and built-in poison-message handling (`x-delivery-limit`).

#### Scenario 17: Key Production Metrics to Alert On (Both Kafka & RabbitMQ)
- **Kafka:**
  - *Broker:* `UnderReplicatedPartitions > 0`, `OfflinePartitionsCount > 0`, `ActiveControllerCount != 1`, disk usage > 75%, `RequestHandlerAvgIdlePercent < 30%`.
  - *Consumer:* **Lag time/age** (better than raw record count!), consumer group rebalance rate, **DLT message rate > 0**.
- **RabbitMQ:**
  - *Broker:* Memory/Disk watermark utilization > 70%, file descriptor/socket usage, Raft leader elections.
  - *Queues:* `messages_ready` growth rate, `messages_unacknowledged` stuck high, **DLQ depth > 0**, consumer count == 0 on active queues, publisher `nack`/unroutable return rate.
