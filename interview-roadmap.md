# Technical Interview Roadmap

## Overview

| # | Topic | Priority | Key Focus Areas |
| --- | --- | --- | --- |
| 1 | [Core Java and JVM](#1-core-java-and-jvm) | **Critical** | Java 8–21+, concurrency, collections, JVM internals, garbage collection, virtual threads |
| 2 | [Microservices and Distributed Systems](#2-microservices-and-distributed-systems) | **Critical** | Service decomposition, monolith migration, communication, event-driven architecture, resilience, consistency, transactions, scalability, observability |
| 3 | [Spring Boot and Hibernate](#3-spring-boot-and-hibernate) | **Critical** | Dependency injection, auto-configuration, transactions, JPA, Hibernate internals, REST APIs |
| 4 | [Quarkus and Reactive Programming](#4-quarkus-and-reactive-programming) | **Critical** | Quarkus architecture, CDI, Arc, build-time augmentation, Vert.x event loop, Mutiny, GraalVM native image, Dev Services, reactive caching |
| 5 | [Multithreading and Concurrency](#5-multithreading-and-concurrency) | **Critical** | Race conditions, synchronization, locks, thread pools, virtual threads, deadlocks, memory model, high-load gRPC concurrency |
| 6 | [Kafka and RabbitMQ](#6-kafka-and-rabbitmq) | **High** | Partitions, consumer groups, offsets, RabbitMQ exchanges/queues, async offloading, delivery semantics, retries, DLQ, ordering, idempotency |
| 7 | [Databases and Redis](#7-databases-and-redis) | **High** | PostgreSQL, MySQL, MongoDB, DynamoDB, Redis, indexing, query optimization, transactions, isolation, caching, SQL vs NoSQL |
| 8 | [Kubernetes, Docker and AWS](#8-kubernetes-docker-and-aws) | **High** | Containerization, EKS, deployments, probes, autoscaling, networking, IAM, S3, CI/CD releases |
| 9 | [Testing and CI/CD](#9-testing-and-cicd) | **High** | JUnit 5, Mockito, Testcontainers, REST Assured, integration & regression testing, cross-browser testing, GitHub Actions, deployment and rollback |
| 10 | [Security and Keycloak](#10-security-and-keycloak) | **High** | OAuth 2.0, OIDC, JWT, RBAC, cryptographic entropy & client secrets, session cookies, template engine security (FreeMarker), secret management |
| 11 | [GraphQL and gRPC](#11-graphql-and-grpc) | **High** | Protocol differences, streaming, schema design, Kotlin GraphQL nullability & Mutiny metadata, HTTP/2, interceptors, Virtual Thread unary calls, error handling |
| 12 | [React, TypeScript and Node.js](#12-react-typescript-and-nodejs) | **Medium** | React fundamentals, hooks, TypeScript & JavaScript, API integration, cross-browser compatibility, asynchronous Node.js, event loop |
| 13 | [AWS](#13-aws) | **High** | IAM, VPC and networking, EC2, EKS and ECS, S3, RDS and DynamoDB, SQS/SNS, Lambda, API Gateway, ALB/Route 53, CloudWatch, Secrets Manager and KMS, IaC |
| 14 | [Kotlin and Coroutines](#14-kotlin-and-coroutines) | **High** | Kotlin fundamentals, null safety, Kotlin metadata & reflection, coroutines, structured concurrency, Mutiny/Quarkus interop, coroutines vs Virtual Threads |
| 15 | [Google Cloud (GCP)](#15-google-cloud-gcp) | **Medium** | GCP fundamentals, IAM, VPC, GKE, Cloud Run, Cloud Storage, Cloud SQL, Pub/Sub, AWS vs GCP comparisons |
| 16 | [Resume Deep-Dive and Open-Source Stories](#16-resume-deep-dive-and-open-source-stories) | **Critical** | Defending resume metrics, architecture decisions, debugging stories, and Quarkus/Keycloak open-source PRs |

---

## 1. Core Java and JVM

> **Priority:** Critical

- Java 8–21+
- Concurrency
- Collections
- JVM internals
- Garbage collection
- Virtual threads

## 2. Microservices and Distributed Systems

> **Priority:** Critical

- Service decomposition
- Legacy monolith-to-microservices migration (e.g., billing system decomposition)
- Communication (synchronous vs asynchronous)
- Event-driven architecture & offloading synchronous request paths
- Resilience
- Consistency
- Transactions
- Scalability
- Observability

> **Detailed roadmap:** See [microservices-roadmap.md](./microservices-roadmap.md)

## 3. Spring Boot and Hibernate

> **Priority:** Critical

- Dependency injection
- Auto-configuration
- Transactions
- JPA
- Hibernate internals
- REST APIs

> **Detailed notes:** See [spring-boot-hibernate-testing-cicd/roadmap.md](./spring-boot-hibernate-testing-cicd/roadmap.md)

## 4. Quarkus and Reactive Programming

> **Priority:** Critical

- Quarkus architecture
- CDI and Arc
- Build-time augmentation
- Vert.x and event loop internals (preventing event-loop blocking)
- Mutiny (`Uni`, `Multi`, reactive pipelines)
- Reactive & Kotlin coroutine caching in Quarkus
- Quarkus Dev Services (container-host resolution and fallback)
- GraalVM native image (memory efficiency, startup time, reflection/build-time constraints vs JVM mode)

## 5. Multithreading and Concurrency

> **Priority:** Critical

- Race conditions (including high-load gRPC unary calls on Virtual Threads)
- Synchronization
- Locks
- Thread pools
- Virtual threads (pinning, scheduling, carrier threads)
- Deadlocks
- Java Memory Model (JMM)
- Event loop vs thread-per-request vs Virtual Threads vs Coroutines

## 6. Kafka and RabbitMQ

> **Priority:** High

- Kafka: partitions, consumer groups, offsets, rebalancing
- RabbitMQ: exchanges, queues, bindings, routing keys, acknowledgements
- Async workload offloading (e.g., email/SMS notifications off the request path)
- Delivery semantics (at-most-once, at-least-once, effectively-once)
- Retries and Dead-Letter Queues (DLQ)
- Ordering and idempotency
- Kafka vs RabbitMQ trade-offs

> **Detailed notes:** See [kafka-and-rabbitmq/roadmap.md](./kafka-and-rabbitmq/roadmap.md)

## 7. Databases and Redis

> **Priority:** High

- Relational databases: PostgreSQL, MySQL
- NoSQL databases: MongoDB (document modeling, aggregation, indexing), DynamoDB (partition/sort keys, GSI/LSI, consistency)
- Redis (data structures, caching patterns, eviction, TTL, distributed locking)
- Indexing and query optimization
- Transactions and isolation levels
- SQL vs NoSQL trade-offs

## 8. Kubernetes, Docker and AWS

> **Priority:** High

- Containerization and Docker multi-stage builds
- AWS EKS
- Deployments, ReplicaSets, Services, Ingress
- Probes (liveness, readiness, startup)
- Autoscaling (HPA, Cluster Autoscaler / Karpenter)
- Networking
- IAM and S3
- Multi-release Docker/Kubernetes delivery pipelines

## 9. Testing and CI/CD

> **Priority:** High

- JUnit 5
- Mockito
- Testcontainers
- REST Assured
- Integration testing and regression testing
- Cross-browser testing
- GitHub Actions and open-source CI workflows (e.g., Quarkus CI validation)
- Deployment strategies and rollback

> **Detailed notes:** See [spring-boot-hibernate-testing-cicd/roadmap.md](./spring-boot-hibernate-testing-cicd/roadmap.md)

## 10. Security and Keycloak

> **Priority:** High

- OAuth 2.0 and OIDC
- JWT (signing, validation, expiration, refresh tokens)
- Enterprise RBAC and low-latency access control
- Password and secret security (cryptographic entropy, 512-bit client-secret generation, `SecureRandom`)
- Session management and cookie security (legacy `KEYCLOAK_SESSION` comparison, constant-time comparison, `HttpOnly`/`Secure`/`SameSite`)
- Template engine security and FreeMarker hardening (path traversal, SSTI, unsafe engine defaults)

## 11. GraphQL and gRPC

> **Priority:** High

- Protocol differences (REST vs GraphQL vs gRPC)
- gRPC: Protobuf, unary and streaming RPCs, HTTP/2, interceptors, error handling, Virtual Thread concurrency and race conditions
- GraphQL: schema design, resolvers, N+1/DataLoader, error handling
- GraphQL schema generation & nullability (preserving non-null list/element constraints, recursive Kotlin metadata propagation across Mutiny wrappers)

## 12. React, TypeScript and Node.js

> **Priority:** Medium

- JavaScript and TypeScript fundamentals (types, generics, async/await)
- React fundamentals and hooks
- Dashboard architecture, API integration, and cross-browser compatibility
- Asynchronous Node.js and the event loop

## 13. AWS

> **Priority:** High

- IAM (roles, policies, least privilege, IRSA)
- VPC and networking (subnets, route tables, NAT/IGW, security groups, NACLs)
- Compute (EC2, Auto Scaling, ECS/Fargate, EKS)
- Storage (S3, lifecycle policies, encryption, EBS/EFS)
- Databases (RDS, Aurora, ElastiCache, DynamoDB)
- Messaging and event-driven services (SQS, SNS, EventBridge, MSK)
- Serverless (Lambda, API Gateway)
- Load balancing and DNS (ALB, NLB, Route 53, CloudFront)
- Observability (CloudWatch logs/metrics/alarms, X-Ray, CloudTrail)
- Security and secrets (Secrets Manager, Parameter Store, KMS, ACM)
- Infrastructure as Code (Terraform, CloudFormation)

## 14. Kotlin and Coroutines

> **Priority:** High

- Kotlin fundamentals (data classes, sealed classes, extension functions, scope functions)
- Null safety and platform types (Java–Kotlin interop)
- Kotlin metadata (`@Metadata`) and reflection for framework/schema generation
- Coroutines (`suspend` functions, dispatchers, structured concurrency, cancellation)
- Integrating Kotlin coroutines with Mutiny and Quarkus (avoiding Vert.x event-loop blocking)
- Kotlin Coroutines vs Java Virtual Threads vs Reactive Streams

## 15. Google Cloud (GCP)

> **Priority:** Medium

- Core architecture (Projects, Regions/Zones, IAM)
- Compute and containers (GKE, Cloud Run, Compute Engine)
- Storage and databases (Cloud Storage, Cloud SQL, Firestore)
- Networking (VPC, Cloud Load Balancing, Firewall rules)
- Messaging and observability (Pub/Sub, Cloud Logging, Cloud Monitoring)
- AWS vs GCP service equivalents

## 16. Resume Deep-Dive and Open-Source Stories

> **Priority:** Critical

Prepare STAR / architecture walkthroughs, benchmarks, root-cause analyses, and trade-offs for every resume highlight:

- **Quarkus + GraalVM Native Image:** How memory consumption was reduced by 87% vs JVM, how it was measured, and native-image trade-offs.
- **Legacy Billing Decomposition:** Breaking a monolith into 9 Spring Boot microservices on AWS EKS and enabling multiple daily CI/CD releases.
- **RabbitMQ Async Offloading:** Moving email/SMS off the synchronous path (40% latency reduction), failure handling, retries, and idempotency.
- **Enterprise Access Management & Testing:** Partner onboarding under 100 ms with RBAC, JUnit 5, Mockito, and REST Assured.
- **Quarkus Coroutine Caching Fix:** Diagnosing and fixing the 2-year-old caching bug that blocked the Vert.x event loop.
- **Quarkus Dev Services Host Handling:** Centralizing container-host resolution and fallback to restore connectivity across 6 services.
- **Keycloak Security Fixes:** 512-bit entropy client-secret generation, legacy `KEYCLOAK_SESSION` cookie comparison bug, and FreeMarker path traversal / unsafe defaults hardening.
- **Kotlin GraphQL Nullability Preservation:** Recursive Kotlin metadata propagation across Mutiny wrappers to preserve non-null list and element constraints.
- **High-Load gRPC Virtual Thread Race Condition:** Root cause of the unary-call race condition, fix design, regression tests, and CI verification.
