# Kafka & RabbitMQ — Study Notes Roadmap

This folder covers **Track 6 (High Priority)** from [interview-roadmap.md](../interview-roadmap.md#6-kafka-and-rabbitmq), synthesized from core Apache Kafka internals, RabbitMQ production architecture, real-world troubleshooting scenarios, and Spring Boot live coding + Testcontainers testing patterns.

---

## Study Notes Index

| # | File | Topics Covered |
| --- | --- | --- |
| 01 | [01-Kafka-Architecture-and-Internals.md](./01-Kafka-Architecture-and-Internals.md) | Append-only log, zero-copy (`sendfile`), OS page cache, topics, partitions vs logs, segments, retention & log compaction (tombstones), brokers, **KRaft vs ZooKeeper**, controller, replication, ISR, High Watermark, unclean leader election, request processing, partition sizing & disk capacity planning |
| 02 | [02-Kafka-Producers-Consumers-Offsets-and-Rebalancing.md](./02-Kafka-Producers-Consumers-Offsets-and-Rebalancing.md) | Producer pipeline, `acks` + `min.insync.replicas`, idempotent producer (`PID`/sequence), batching/compression (`lz4`/`zstd`, `linger.ms`), consumer groups & scaling ceiling, `__consumer_offsets`, `auto.offset.reset`, auto vs manual commits, liveness timers (`heartbeat`/`session.timeout`/`max.poll.interval`), **Rebalancing** (Eager vs `CooperativeStickyAssignor` vs Kafka 4.0 KIP-848, Static Membership), Schema Registry & `BACKWARD`/`FORWARD`/`FULL` compatibility |
| 03 | [03-RabbitMQ-Architecture-Exchanges-Queues-and-Async-Offloading.md](./03-RabbitMQ-Architecture-Exchanges-Queues-and-Async-Offloading.md) | AMQP 0-9-1 model, TCP Connections vs Channels, Exchange types (Direct, Topic, Fanout, Headers), Classic vs **Quorum Queues (Raft)** vs Streams, Publisher Confirms & Returns, manual `ack`/`nack`/`reject`, `prefetch` (`QoS`), DLX + fixed-TTL retry queues (avoiding head-of-line blocking), **Resume Deep-Dive: RabbitMQ Async Email/SMS Offloading (40% latency reduction)** |
| 04 | [04-Delivery-Semantics-Ordering-Idempotency-Retries-and-DLQ.md](./04-Delivery-Semantics-Ordering-Idempotency-Retries-and-DLQ.md) | At-most-once vs at-least-once vs Kafka EOS vs **End-to-End Effectively-Once** (why Kafka TX doesn't cover external DB/SMTP/Stripe!), Transactional Outbox, atomic consumer deduplication, 5 ways ordering breaks in Kafka & RabbitMQ, blocking vs non-blocking retries (`@RetryableTopic` vs `DefaultErrorHandler`), `ErrorHandlingDeserializer`, poison-pill DLT/DLQ handling & replay |
| 05 | [05-Kafka-vs-RabbitMQ-Tradeoffs-and-Decision-Guide.md](./05-Kafka-vs-RabbitMQ-Tradeoffs-and-Decision-Guide.md) | Pull vs Push, log retention/replay vs broker-tracked deletion, routing, ordering, throughput/latency, scaling, AWS equivalents (MSK vs Amazon MQ vs SQS/SNS), when to choose Kafka vs RabbitMQ vs both together, resume justification script |
| 06 | [06-Kafka-and-RabbitMQ-Production-Scenarios-and-Interview-QA.md](./06-Kafka-and-RabbitMQ-Production-Scenarios-and-Interview-QA.md) | Quick incident lookup matrix + **17 senior production scenarios**: lag triage, rebalance storm, poison pill, hot-key skew, partition expansion without breaking order, consumers stopped while producers succeed, offline consumer & expired retention, duplicate charges/emails despite TX, broker add during traffic spike, schema breakage, Claim-Check pattern, GDPR crypto-shredding, RabbitMQ memory/disk alarms, unacked leaks, infinite requeue loops, production alert metrics |
| 07 | [07-Live-Coding-and-Testing-Kafka-and-RabbitMQ.md](./07-Live-Coding-and-Testing-Kafka-and-RabbitMQ.md) | 4 hands-on 4+ YOE Spring Boot coding & testing challenges: Spring Kafka durable producer + manual ack + `ErrorHandlingDeserializer` + DLT; `@RetryableTopic` + DB-backed idempotent consumer; Spring AMQP RabbitMQ Async Email/SMS offloading (Quorum Queues + DLX + Publisher Confirms); Per-key ordering & Transactional Outbox Relay — all tested with **Testcontainers (`@ServiceConnection`) + Awaitility** |

---

## Topic Checklist (Aligned with `interview-roadmap.md` Track 6)

- [x] Kafka: partitions, consumer groups, offsets, rebalancing (including KRaft & KIP-848)
- [x] RabbitMQ: exchanges, queues (Quorum vs Classic), bindings, routing keys, acknowledgements, prefetch
- [x] Async workload offloading (email/SMS notifications off synchronous request path — resume walkthrough)
- [x] Delivery semantics (at-most-once, at-least-once, Kafka EOS, end-to-end effectively-once)
- [x] Retries and Dead-Letter Queues (DLQ / DLT, blocking vs non-blocking, poison pills)
- [x] Ordering and idempotency (producer & consumer sides, Outbox pattern)
- [x] Kafka vs RabbitMQ trade-offs & enterprise decision guide
- [x] Production incident troubleshooting scenarios & Spring Boot live coding + Testcontainers tests
