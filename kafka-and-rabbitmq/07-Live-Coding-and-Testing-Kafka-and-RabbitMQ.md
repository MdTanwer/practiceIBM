# Kafka & RabbitMQ Study Notes — Section 07

## 7. Live Coding & Testing Challenges: Spring Kafka & Spring AMQP (RabbitMQ)

> **4+ YOE Practical Coding Focus:** Knowing Kafka/RabbitMQ theory isn't enough—interviewers expect you to write clean, fault-tolerant Spring Boot producers/consumers with **poison-pill DLT/DLQ routing, idempotency, retries, and zero-`Thread.sleep()` Testcontainers + Awaitility tests**.

---

### Challenge Roadmap

| # | Difficulty | Stack | What You Build & Test |
| --- | --- | --- | --- |
| **1** | Easy–Medium | Spring Kafka | Durable Producer + Manual-Ack Consumer + `ErrorHandlingDeserializer` + Blocking Retry & DLT (`DefaultErrorHandler`) |
| **2** | Medium | Spring Kafka | Non-Blocking `@RetryableTopic` + DB-Backed Idempotent Payment Consumer (zero duplicate processing on redelivery) |
| **3** | Medium–Hard | Spring AMQP (RabbitMQ) | Async Email/SMS Offloading (Topic Exchange, Quorum Queue, DLX + Retry Queue, Publisher Confirms, Idempotency) |
| **4** | Hard | Spring Kafka + JPA | Per-Key Ordering Verification + Transactional Outbox Relay (`FOR UPDATE SKIP LOCKED`) with Testcontainers + Awaitility |

---

## Challenge 1 (Easy–Medium): Spring Kafka Producer, Manual Ack & Poison-Pill DLT

### Problem Statement
Build an `OrderEventConsumer` reading from `orders.events`:
1. Key every message by `orderId` (per-order ordering) with durable producer settings (`acks=all`, `enable.idempotence=true`, `compression.type=lz4`).
2. Wrap JSON deserialization with `ErrorHandlingDeserializer` so malformed poison pills never crash-loop the partition.
3. Configure `DefaultErrorHandler` + `DeadLetterPublishingRecoverer`:
   - Retry transient failures (`TransientDataAccessException`) **2 times** with `500ms` backoff.
   - Immediately route non-retryable failures (`IllegalArgumentException`, `DeserializationException`) straight to `orders.events.DLT` **with zero retries**.
4. Use **manual offset acknowledgement** (`AckMode.MANUAL_IMMEDIATE`) so offsets commit only after processing succeeds.

### Reference Configuration (`application.yml`)

```yaml
spring:
  kafka:
    producer:
      acks: all
      retries: 2147483647
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        enable.idempotence: true
        linger.ms: 10
        compression.type: lz4
        delivery.timeout.ms: 120000
    consumer:
      group-id: order-processor-cg
      enable-auto-commit: false
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      # Wrap value deserializer to catch poison pills safely!
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.trusted.packages: "com.example.orders.events"
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor
        max.poll.records: 50
        max.poll.interval.ms: 300000
    listener:
      ack-mode: MANUAL_IMMEDIATE
      concurrency: 3 # Must be <= topic partition count!
```

### Reference Java Implementation

```java
public record OrderCreatedEvent(String eventId, String orderId, BigDecimal amount) {}

@Configuration
public class KafkaErrorHandlingConfig {

    @Bean
    public DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> kafkaTemplate) {
        // Routes failed records to <originalTopic>.DLT preserving headers & exception info
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(kafkaTemplate);

        // 2 retries (3 total attempts) with 500ms fixed delay for transient errors
        DefaultErrorHandler errorHandler = new DefaultErrorHandler(recoverer, new FixedBackOff(500L, 2L));

        // Fast-fail poison pills & bad payloads directly to DLT (0 retries!)
        errorHandler.addNotRetryableExceptions(
                IllegalArgumentException.class,
                DeserializationException.class
        );
        return errorHandler;
    }
}

@Service
public class OrderEventProducer {

    private final KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate;

    public OrderEventProducer(KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public CompletableFuture<SendResult<String, OrderCreatedEvent>> publish(OrderCreatedEvent event) {
        // Key = orderId guarantees all events for the same order hit the exact same partition!
        return kafkaTemplate.send("orders.events", event.orderId(), event);
    }
}

@Component
public class OrderEventConsumer {

    private final OrderFulfillmentService fulfillmentService;

    public OrderEventConsumer(OrderFulfillmentService fulfillmentService) {
        this.fulfillmentService = fulfillmentService;
    }

    @KafkaListener(topics = "orders.events", groupId = "order-processor-cg")
    public void onOrderCreated(OrderCreatedEvent event, Acknowledgment ack) {
        if (event.amount() == null || event.amount().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Invalid order amount: " + event.amount());
        }
        fulfillmentService.process(event);
        ack.acknowledge(); // Commit offset ONLY after processing succeeds!
    }
}
```

### Reference Integration Test (Testcontainers Kafka `@ServiceConnection` + Awaitility)

```java
@SpringBootTest
@Testcontainers
class OrderKafkaDltIntegrationTest {

    @Container
    @ServiceConnection // Spring Boot 3.1+: auto-configures spring.kafka.bootstrap-servers!
    static KafkaContainer kafka = new KafkaContainer("apache/kafka-native:3.8.0");

    @Autowired private OrderEventProducer producer;
    @Autowired private KafkaTemplate<String, String> rawStringTemplate;
    @MockitoBean private OrderFulfillmentService fulfillmentService;

    private final CopyOnWriteArrayList<ConsumerRecord<String, String>> dltRecords = new CopyOnWriteArrayList<>();

    @KafkaListener(topics = "orders.events.DLT", groupId = "test-dlt-inspector")
    void captureDlt(ConsumerRecord<String, String> record) {
        dltRecords.add(record);
    }

    @Test
    void invalidPayload_fastFailsToDltWithoutRetries_whileValidEventsContinue() throws Exception {
        // 1. Send poison-pill (negative amount -> IllegalArgumentException -> 0 retries -> DLT)
        producer.publish(new OrderCreatedEvent("evt-bad", "ord-1", new BigDecimal("-5.00"))).get();

        // 2. Send valid event immediately after on the same partition
        OrderCreatedEvent good = new OrderCreatedEvent("evt-good", "ord-1", new BigDecimal("50.00"));
        producer.publish(good).get();

        // NEVER use Thread.sleep() — use Awaitility!
        await().atMost(Duration.ofSeconds(10)).untilAsserted(() -> {
            assertThat(dltRecords).hasSize(1);
            verify(fulfillmentService, times(1)).process(good);
        });
    }
}
```

---

## Challenge 2 (Medium): Non-Blocking `@RetryableTopic` + Idempotent Payment Consumer

### Problem Statement
An email/payment webhook consumer must **never block the main partition** when a single customer's downstream provider is slow or returning `503`.
1. Use Spring Kafka's **`@RetryableTopic`** to set up non-blocking retry topics (`1s → 2s → 4s`, 3 attempts) + DLT handler (`@DltHandler`).
2. Guarantee **idempotency** using a `processed_events(event_id PRIMARY KEY)` table in the same DB transaction so redeliveries never double-charge or double-send.
3. Prove in a test that delivering the exact same `eventId` twice executes the side effect **only once**.

### Reference Implementation

```java
@Entity
@Table(name = "processed_events")
public class ProcessedEvent {
    @Id
    @Column(name = "event_id", nullable = false, updatable = false)
    private String eventId;

    @Column(nullable = false)
    private Instant processedAt;

    protected ProcessedEvent() {}
    public ProcessedEvent(String eventId) {
        this.eventId = eventId;
        this.processedAt = Instant.now();
    }
}

public interface ProcessedEventRepository extends JpaRepository<ProcessedEvent, String> {
    @Modifying
    @Query(value = "INSERT INTO processed_events(event_id, processed_at) VALUES (:id, NOW()) ON CONFLICT (event_id) DO NOTHING",
           nativeQuery = true)
    int tryClaimEvent(@Param("id") String eventId);
}

@Component
public class IdempotentPaymentConsumer {

    private final ProcessedEventRepository processedEventRepo;
    private final PaymentLedgerService ledgerService;

    public IdempotentPaymentConsumer(
            ProcessedEventRepository processedEventRepo,
            PaymentLedgerService ledgerService) {
        this.processedEventRepo = processedEventRepo;
        this.ledgerService = ledgerService;
    }

    @RetryableTopic(
            attempts = "4", // 1 initial + 3 non-blocking retries
            backoff = @Backoff(delay = 1000, multiplier = 2.0, maxDelay = 10000),
            exclude = {IllegalArgumentException.class, DeserializationException.class},
            dltStrategy = DltStrategy.FAIL_ON_ERROR
    )
    @KafkaListener(topics = "payments.captured", groupId = "ledger-cg")
    @Transactional
    public void onPaymentCaptured(PaymentCapturedEvent event) {
        // Atomic deduplication inside the SAME DB transaction as the ledger update!
        int inserted = processedEventRepo.tryClaimEvent(event.eventId());
        if (inserted == 0) {
            return; // Duplicate delivery! Safely skip without re-applying ledger credit.
        }
        ledgerService.recordCredit(event.orderId(), event.amount());
    }

    @DltHandler
    public void handleDlt(
            PaymentCapturedEvent event,
            @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
            @Header(KafkaHeaders.EXCEPTION_MESSAGE) String errorMessage) {
        // Emit alert metric + persist to failed-events ops table for replay!
    }
}
```

> **Ordering Reminder:** Non-blocking `@RetryableTopic` trades away strict per-key ordering (later events on the main topic proceed while an earlier event waits in `payments.captured-retry-0`). If strict ordering is required, use **Challenge 1's blocking `DefaultErrorHandler`** or check entity version numbers!

---

## Challenge 3 (Medium–Hard): RabbitMQ Async Email/SMS Offloading (Spring AMQP + Quorum Queues + DLX)

### Problem Statement (Matches Your Resume Architecture!)
Implement the asynchronous Email/SMS notification offloading pipeline in Spring Boot AMQP:
1. Declare a durable **Topic Exchange** (`notifications.exchange`).
2. Declare **Quorum Queues** (`notifications.email.q`, `notifications.sms.q`) with `x-delivery-limit: 3` and Dead-Letter Exchange (`notifications.dlx`) routing permanently failed messages to `notifications.dlq`.
3. Configure a **fixed-TTL retry queue** (`notifications.email.retry.5s.q`) that dead-letters back to `notifications.exchange` after 5 seconds.
4. Publish with **Publisher Confirms** (`CorrelationData`) and `mandatory=true`.
5. Build an **idempotent** `EmailNotificationConsumer` that:
   - Skips duplicate `notificationId`s cleanly.
   - Fast-fails permanent errors (`InvalidEmailException`) straight to DLQ via `AmqpRejectAndDontRequeueException`.
   - Routes transient SMTP errors to retry.
6. Test end-to-end with **Testcontainers RabbitMQ (`@ServiceConnection`) + Awaitility**.

### Reference Topology & Producer Implementation

```java
@Configuration
public class RabbitNotificationTopology {

    public static final String EXCHANGE = "notifications.exchange";
    public static final String DLX = "notifications.dlx";
    public static final String EMAIL_QUEUE = "notifications.email.q";
    public static final String EMAIL_RETRY_QUEUE = "notifications.email.retry.5s.q";
    public static final String DLQ = "notifications.dlq";

    @Bean
    public TopicExchange notificationsExchange() {
        return ExchangeBuilder.topicExchange(EXCHANGE).durable(true).build();
    }

    @Bean
    public DirectExchange deadLetterExchange() {
        return ExchangeBuilder.directExchange(DLX).durable(true).build();
    }

    @Bean
    public Queue emailQueue() {
        return QueueBuilder.durable(EMAIL_QUEUE)
                .quorum()                                  // Raft-replicated HA queue!
                .deliveryLimit(3)                          // Broker-enforced poison-message cap!
                .deadLetterExchange(DLX)
                .deadLetterRoutingKey("email.dead")
                .build();
    }

    @Bean
    public Queue emailRetryQueue() {
        return QueueBuilder.durable(EMAIL_RETRY_QUEUE)
                .ttl(5_000)                                // Fixed queue TTL (no head-of-line blocking!)
                .deadLetterExchange(EXCHANGE)
                .deadLetterRoutingKey("notify.email.welcome")
                .build();
    }

    @Bean
    public Queue deadLetterQueue() {
        return QueueBuilder.durable(DLQ).quorum().build();
    }

    @Bean
    public Binding emailBinding() {
        return BindingBuilder.bind(emailQueue()).to(notificationsExchange()).with("notify.email.*");
    }

    @Bean
    public Binding dlqBinding() {
        return BindingBuilder.bind(deadLetterQueue()).to(deadLetterExchange()).with("email.dead");
    }

    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

```java
public record NotificationMessage(String notificationId, String to, String template, Map<String, String> params) {}

@Service
public class NotificationPublisher {

    private final RabbitTemplate rabbitTemplate;

    public NotificationPublisher(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void publishEmailAsync(NotificationMessage msg) {
        CorrelationData correlation = new CorrelationData(msg.notificationId());
        rabbitTemplate.convertAndSend(
                RabbitNotificationTopology.EXCHANGE,
                "notify.email." + msg.template(),
                msg,
                correlation
        );
        // Optional sync confirm check when zero-loss publish verification is required:
        // CorrelationData.Confirm confirm = correlation.getFuture().get(3, TimeUnit.SECONDS);
        // if (!confirm.isAck()) throw new IllegalStateException("Broker NACK: " + confirm.getReason());
    }
}

@Component
public class EmailNotificationConsumer {

    private final SentNotificationRepository sentRepo;
    private final SmtpClient smtpClient;

    public EmailNotificationConsumer(SentNotificationRepository sentRepo, SmtpClient smtpClient) {
        this.sentRepo = sentRepo;
        this.smtpClient = smtpClient;
    }

    @RabbitListener(queues = RabbitNotificationTopology.EMAIL_QUEUE)
    public void onEmailMessage(NotificationMessage msg) {
        // 1. Idempotency guard (prevents duplicate emails on broker redelivery)
        if (sentRepo.existsById(msg.notificationId())) {
            return;
        }

        // 2. Permanent validation error -> DO NOT RETRY! Send straight to DLQ via DLX!
        if (msg.to() == null || !msg.to().contains("@")) {
            throw new AmqpRejectAndDontRequeueException("Invalid email address: " + msg.to());
        }

        // 3. Send email & record idempotency marker
        smtpClient.send(msg.to(), msg.template(), msg.params());
        sentRepo.save(new SentNotification(msg.notificationId(), Instant.now()));
    }
}
```

### Reference Integration Test (Testcontainers RabbitMQ `@ServiceConnection` + Awaitility)

```java
@SpringBootTest(properties = {
        "spring.rabbitmq.publisher-confirm-type=correlated",
        "spring.rabbitmq.publisher-returns=true",
        "spring.rabbitmq.template.mandatory=true",
        "spring.rabbitmq.listener.simple.prefetch=20",
        "spring.rabbitmq.listener.simple.default-requeue-rejected=false"
})
@Testcontainers
class RabbitMqNotificationIntegrationTest {

    @Container
    @ServiceConnection // Auto-wires RabbitMQ host, port, username, password!
    static RabbitMQContainer rabbit = new RabbitMQContainer("rabbitmq:4.0-management-alpine");

    @Autowired private NotificationPublisher publisher;
    @Autowired private RabbitTemplate rabbitTemplate;
    @MockitoBean private SmtpClient smtpClient;

    @Test
    void duplicateNotificationId_sendsEmailOnlyOnce() {
        NotificationMessage msg = new NotificationMessage("notif-101", "user@example.com", "welcome", Map.of());

        publisher.publishEmailAsync(msg);
        publisher.publishEmailAsync(msg); // Simulate duplicate publish / redelivery!

        await().atMost(Duration.ofSeconds(5)).untilAsserted(() ->
                verify(smtpClient, times(1)).send("user@example.com", "welcome", Map.of()));
    }

    @Test
    void invalidEmailAddress_routesImmediatelyToDeadLetterQueue() {
        NotificationMessage bad = new NotificationMessage("notif-bad", "not-an-email", "welcome", Map.of());

        publisher.publishEmailAsync(bad);

        await().atMost(Duration.ofSeconds(5)).untilAsserted(() -> {
            Object dlqPayload = rabbitTemplate.receiveAndConvert(RabbitNotificationTopology.DLQ);
            assertThat(dlqPayload).isNotNull();
            verifyNoInteractions(smtpClient);
        });
    }
}
```

---

## Challenge 4 (Hard): Verifying Per-Key Ordering & Transactional Outbox Relay

### Problem Statement
1. Write a test proving that 50 sequential state-change events (`seq = 1..50`) for `"order-999"` published to a multi-partition Kafka topic (e.g., 6 partitions) are **consumed in exact order `1..50`** when keyed by `"order-999"`.
2. Build an `OutboxKafkaRelay` scheduled job that:
   - Locks a batch of unpublished outbox rows with PostgreSQL `FOR UPDATE SKIP LOCKED` inside `@Transactional`.
   - Publishes each row to Kafka keyed by `aggregateId` and waits for broker confirmation (`get(5, TimeUnit.SECONDS)`) before marking `published = true` (guaranteeing at-least-once delivery—if Kafka is down, DB TX rolls back and rows remain unpublished for the next poll!).

### Reference Implementation (`OutboxKafkaRelay` + Ordering Test)

```java
@Component
public class OutboxKafkaRelay {

    private final OutboxEventRepository outboxRepo;
    private final KafkaTemplate<String, String> kafkaTemplate;

    public OutboxKafkaRelay(OutboxEventRepository outboxRepo, KafkaTemplate<String, String> kafkaTemplate) {
        this.outboxRepo = outboxRepo;
        this.kafkaTemplate = kafkaTemplate;
    }

    @Scheduled(fixedDelayString = "${app.outbox.poll-ms:1000}")
    @Transactional
    public void relayBatch() {
        List<OutboxEvent> batch = outboxRepo.lockNextBatch(50); // FOR UPDATE SKIP LOCKED
        for (OutboxEvent event : batch) {
            try {
                // Wait for Kafka broker ACK before marking published!
                kafkaTemplate.send(event.getTopic(), event.getAggregateId(), event.getPayload())
                        .get(5, TimeUnit.SECONDS);
                event.markPublished(Instant.now());
            } catch (Exception ex) {
                // Stop batch & throw so remaining rows stay unpublished for next poll
                throw new IllegalStateException("Kafka relay failed for outbox " + event.getId(), ex);
            }
        }
        outboxRepo.saveAll(batch);
    }
}
```

```java
@Test
void sameKeyAcrossMultiPartitionTopic_preservesStrictSequenceOrder() throws Exception {
    List<Integer> observedSequences = new CopyOnWriteArrayList<>();
    // Listener appends event.sequence() to observedSequences for key "order-999"

    for (int seq = 1; seq <= 50; seq++) {
        kafkaTemplate.send("orders.state", "order-999", new OrderStateEvent("order-999", seq));
    }
    kafkaTemplate.flush();

    await().atMost(Duration.ofSeconds(10)).untilAsserted(() -> {
        assertThat(observedSequences).hasSize(50);
        assertThat(observedSequences).isSorted(); // Strict 1, 2, 3, ..., 50!
    });
}
```

---

### Kafka & RabbitMQ Live-Coding Checklist (4+ YOE Habits)
- [ ] **Kafka Producer:** `acks=all`, `enable.idempotence=true`, meaningful `key` for per-entity order, `compression.type=lz4`, explicit `delivery.timeout.ms`.
- [ ] **Kafka Consumer:** `enable.auto.commit=false`, `ErrorHandlingDeserializer`, `CooperativeStickyAssignor` (or KIP-848), `max.poll.records` sized so worst-case batch < `max.poll.interval.ms`, DLT for non-retryable poison pills.
- [ ] **RabbitMQ:** Quorum Queues (`x-queue-type=quorum`, `x-delivery-limit`), Publisher Confirms + `mandatory=true`, explicit `prefetch`, `default-requeue-rejected=false` + DLX + fixed-TTL retry queues (never per-message variable TTL in one queue!).
- [ ] **End-to-End Reliability:** Transactional Outbox on producer + DB `UNIQUE` idempotency guard on consumer (never claim Kafka transactions protect external DB/HTTP/SMTP calls!).
- [ ] **Testing:** Testcontainers (`@ServiceConnection`) + **Awaitility** (zero `Thread.sleep()`!).
