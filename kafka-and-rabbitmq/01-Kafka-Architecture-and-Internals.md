# Kafka & RabbitMQ Study Notes — Section 01

## 1. Apache Kafka Architecture & Storage Internals

> **Priority:** High — Understanding Kafka's append-only log, zero-copy I/O, partitions, replication/ISR, and KRaft architecture is the foundation for every Kafka design and troubleshooting question.

---

### 1.1 What Is Apache Kafka & Why Is It So Fast?

Apache Kafka is a **distributed, durable, append-only commit log** (event streaming platform) where multiple independent producers write records and multiple independent consumer groups read them at their own pace—without deleting messages on consumption.

#### The 4 Reasons Kafka Achieves Millions of Messages/sec
1. **Sequential Disk I/O (Append-Only Log):** Appending sequentially to disk avoids random disk seeks. Modern OS + SSD/HDD sequential throughput rivals memory speed.
2. **OS Page Cache (Not JVM Heap):** Kafka writes/reads through the Linux OS page cache instead of caching records in the JVM heap—avoiding massive JVM GC pauses and preserving warm caches even across broker restarts.
3. **Zero-Copy Transfer (`sendfile` syscall):** When a consumer reads data, the OS copies bytes **directly from the OS Page Cache → NIC socket buffer**, bypassing user-space JVM copies completely:
   ```text
   Traditional Copy (4 copies, 4 context switches):
   Disk ──► OS Page Cache ──► JVM Buffer ──► Socket Buffer ──► NIC

   Kafka Zero-Copy via sendfile() (2 copies, 2 context switches — skips JVM!):
   Disk ──► OS Page Cache ──────────────────────────────────► NIC
   ```
   *(Note: Zero-copy is disabled if TLS encryption runs inside the JVM broker or if message format down-conversion is required.)*
4. **End-to-End Batching & Compression:** Producers batch records per partition (`batch.size`, `linger.ms`), compress batches once (`lz4`/`zstd`/`snappy`), brokers store them compressed on disk, and consumers decompress them—minimizing network syscalls, I/O, and disk footprint.

---

### 1.2 Core Building Blocks: Topics, Partitions, Logs & Segments

```text
Topic: "orders" (3 Partitions)
┌──────────────────────────────────────────────────────────┐
│ Partition 0: [0] [1] [2] [3] [4] [5] ──► (append only)   │  Key "order-101" always lands here
│ Partition 1: [0] [1] [2] [3]         ──► (append only)   │  Key "order-202" always lands here
│ Partition 2: [0] [1] [2] [3] [4]     ──► (append only)   │  Key "order-303" always lands here
└──────────────────────────────────────────────────────────┘
```

- **Topic:** Logical category/stream name (analogous to a DB table or folder), e.g., `orders`, `payments`.
- **Partition:** Logical unit of **parallelism, ordering, and scalability**. A topic is split into $N$ partitions distributed across brokers.
  - **Ordering guarantee:** Strictly ordered **within a single partition ONLY** (never globally across partitions).
  - **Key routing:** When a non-null `key` is supplied, the default partitioner maps `murmur2(key) % numPartitions`, guaranteeing all events for the same entity (e.g., `order_id`) land in the same partition in order.
  - **Null key:** Uses **Sticky Partitioning** (fills one batch for a partition before switching) to maximize batching efficiency rather than naive per-record round-robin.
- **Log vs Partition:**
  - *Partition* = logical subdivision of a topic.
  - *Log* = physical directory on disk (`log.dirs`, e.g., `/var/kafka-logs/orders-0/`) storing that partition's records.
- **Segments:** Each partition log is split into immutable **segment files** (default `log.segment.bytes = 1 GB` or `log.segment.ms = 7 days`):
  - `.log` (actual message data)
  - `.index` (offset → physical byte position sparse index)
  - `.timeindex` (timestamp → offset index for time-based seeks/retention)
  - The currently written segment is the **active segment** (never deleted or compacted until rolled!).

---

### 1.3 Retention & Log Compaction

| Cleanup Policy | Config | How It Works | Use Case |
| --- | --- | --- | --- |
| **Delete** (default) | `cleanup.policy=delete` | Deletes closed segments older than `retention.ms` (default 7 days) or exceeding `retention.bytes` per partition. | Event streams, clickstreams, order events, audit trails. |
| **Compact** | `cleanup.policy=compact` | Background cleaner retains **at least the latest value per key** in closed segments. | CDC state tables, user profiles, `__consumer_offsets`, KTable changelogs. |
| **Compact + Delete** | `cleanup.policy=compact,delete` | Compacts keys AND expires old segments past `retention.ms`. | Bounded-history entity snapshots. |

#### Critical Compaction Nuances (Senior Interview Trap!)
1. **Compaction is asynchronous & eventual—NOT instant:** Consumers may still see **multiple versions of the same key** (especially in the active segment or dirty tail before compaction runs). Downstream consumers must still apply idempotent upsert semantics!
2. **Deletes require Tombstones:** To delete a key in a compacted topic, producers emit a record with **`key = <id>, value = null`** (a **tombstone**). The tombstone stays visible for `delete.retention.ms` (default 24h) so consumers see the delete before the cleaner purges both the key and the tombstone.

---

### 1.4 Brokers, Clusters, KRaft vs ZooKeeper & Replication

#### Cluster Metadata: KRaft (Modern) vs ZooKeeper (Legacy)
- **Legacy (Kafka < 3.3):** Required a separate **Apache ZooKeeper** ensemble to track broker membership, topic configs, ACLs, and elect a single broker as the **Cluster Controller**. Scaling past ~200k partitions caused slow controller failover because all metadata had to be reloaded from ZooKeeper.
- **Modern — KRaft (`Kafka Raft`, production-ready since Kafka 3.3, ZooKeeper completely removed in Kafka 4.0):**
  - Metadata lives inside an internal replicated Raft topic (`__cluster_metadata`) managed by a quorum of **KRaft Controllers** (typically 3 or 5).
  - Benefits: Single system to operate, sub-second controller failover, scales to millions of partitions, no split-brain metadata drift between ZooKeeper and brokers.

#### Replication, Leaders, Followers & ISR
```text
Topic "orders" — Partition 0 (Replication Factor = 3, min.insync.replicas = 2)

  ┌──────────────────┐       replicates       ┌──────────────────┐
  │ Broker 1 (LEADER)├───────────────────────►│ Broker 2 (ISR)   │
  │  All R/W here*   ├───────────────────────►│ Broker 3 (ISR)   │
  └──────────────────┘       replicates       └──────────────────┘
```
- **Replication Factor (RF):** Number of copies of each partition across distinct brokers/racks/AZs (production standard: **RF = 3**, tolerating up to 2 broker failures for data survival; 1 broker failure for writes when `min.insync.replicas=2`).
- **Leader Replica:** Handles all produce requests and (by default) all fetch requests for that partition. *(Note: Follower Fetching from the nearest rack/AZ is supported since Kafka 2.4 via `rack.id` to reduce cross-AZ cloud egress costs!)*
- **In-Sync Replicas (ISR):** The leader plus every follower that has caught up within `replica.lag.time.max.ms` (default 30s).
- **High Watermark (HW):** The offset replicated to **all** replicas in the current ISR. Consumers can **never** read past the High Watermark (prevents reading uncommitted/unreplicated data that could vanish on leader crash!).
- **Unclean Leader Election (`unclean.leader.election.enable`):**
  - Default **`false`** (strongly recommended for financial/order data): If all ISR replicas go down, partition goes offline rather than electing an out-of-sync follower and silently **losing committed data**.
  - `true`: Prioritizes availability over consistency (accepts data loss).

---

### 1.5 Request Processing & Broker Internals

Inside every Kafka broker:
1. **Acceptor Thread:** Accepts incoming TCP connections and hands them to Processor threads.
2. **Processor (Network) Threads:** Read client requests (Produce, Fetch, Metadata) from sockets into a **Request Queue** and send responses back from the **Response Queue**.
3. **I/O (Handler) Threads:** Pull requests from the Request Queue, write/read log segments (using OS page cache), and use a **Purgatory** structure to hold delayed requests (e.g., `acks=all` waiting for followers, or `Fetch` waiting for `fetch.min.bytes` / `fetch.max.wait.ms`) without blocking threads!
4. **Metadata Discovery:** Any broker in `bootstrap.servers` responds to a `Metadata` request with the full map of brokers, partitions, leaders, and ISRs. Clients cache this metadata (`metadata.max.age.ms = 5m`) and refresh immediately on `NotLeaderOrFollowerException`.

---

### 1.6 Partition Sizing & Hardware Guidelines

#### How Many Partitions Should a Topic Have?
There is no magic constant—size from **measured throughput & target parallelism**:
$$\text{Partitions} \ge \max\left(\frac{\text{Target Throughput}}{\text{Single-Partition Producer Throughput}},\ \frac{\text{Target Throughput}}{\text{Single-Consumer Throughput}}\right)$$
- **More partitions give:** Higher throughput, higher max consumer parallelism (max active consumers in a group = partition count), better broker spread.
- **Too many partitions hurt:** Longer leader elections/failover, higher broker RAM & open file descriptors, higher end-to-end latency (smaller producer batches per partition), heavier consumer rebalance cost.
- **Golden Rule for Keyed Topics:** Adding partitions later **changes `hash(key) % N`**, breaking per-key ordering across the resize boundary! Over-provision moderately upfront (e.g., 6, 12, or 24 partitions) rather than resizing order-sensitive topics casually in production.

#### Hardware & Disk Capacity Planning
- **Storage formula (never forget RF + overhead + headroom!):**
  $$\text{Cluster Disk} \ge (\text{Daily Raw Bytes} \times \text{Retention Days} \times \text{RF} \times \text{Compression Factor}) + \text{30–40\% Headroom}$$
  Include index/timeindex files, active uncompacted segments, peak burst margins (2–3×), and broker-failure recovery headroom!
- **RAM:** Allocate modest JVM heap to Kafka brokers (**6–8 GB** is typical) and leave the remaining **OS RAM** (32–64+ GB) for the **Linux Page Cache**!
