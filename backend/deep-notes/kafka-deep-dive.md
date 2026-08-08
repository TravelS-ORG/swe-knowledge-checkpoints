# Kafka — Deep Dive

> Kafka là gì, tại sao cần, partition/consumer hoạt động thế nào, và cách áp dụng thực tế: outbox, cache invalidation, event sourcing, traffic buffering, saga.

---

## Phần 1: Kafka là gì? Giải quyết vấn đề gì?

### Không có Kafka — service gọi nhau trực tiếp

```text
Order Service ──POST /deduct──> Inventory Service
      │
      ├──POST /send────> Email Service
      │
      └──POST /track───> Analytics Service
```

**Vấn đề:**

- **Coupling:** `Order Service` phải biết URL + API contract của nhiều service khác.
- **Failure cascade:** `Inventory Service` down → `Order Service` phải retry/fail → user thấy lỗi.
- **Thêm service mới:** thêm `Loyalty Service` → phải sửa code `Order Service`.
- **Traffic spike:** Black Friday → `Order Service` gửi 10K requests/s → `Inventory Service` overload.

### Có Kafka — decouple qua message queue

```text
Order Service ──publish──> [Kafka Topic: order-events]
                              │
                              ├──subscribe──> Inventory Service
                              ├──subscribe──> Email Service
                              ├──subscribe──> Analytics Service
                              └──subscribe──> Loyalty Service  (mới, không sửa Order Service)
```

**Kafka giải quyết:**

- **Decouple:** `Order Service` chỉ publish event, không cần biết ai consume.
- **Buffer:** Kafka giữ messages, consumers xử lý theo tốc độ riêng.
- **Replay:** messages lưu trên disk, consumer mới có thể đọc lại từ đầu.
- **Scale:** nhiều partitions → nhiều consumers xử lý song song.

---

## Phần 2: Kiến trúc Kafka

```text
                  Kafka Cluster
┌──────────────────────────────────────────────┐
│                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐│
│  │ Broker 0 │    │ Broker 1 │    │ Broker 2 ││
│  │ P0 (L)   │    │ P1 (L)   │    │ P2 (L)   ││
│  │ P1 (R)   │    │ P2 (R)   │    │ P0 (R)   ││
│  └──────────┘    └──────────┘    └──────────┘│
│                                              │
│  Topic "order-events" = P0 + P1 + P2         │
│  L = Leader, R = Replica                     │
└──────────────────────────────────────────────┘
```

### Concepts cốt lõi

| Concept | Nghĩa | Ví dụ |
|---|---|---|
| **Broker** | 1 Kafka server instance | Cluster thường có 3–5 brokers |
| **Topic** | Tên “kênh” chứa messages | `order-events`, `payment-completed`, `user-registered` |
| **Partition** | Chia topic thành N phần, mỗi phần là 1 ordered log | Topic 3 partitions = 3 logs song song |
| **Offset** | Vị trí của message trong partition, tăng dần và không lặp | Partition 0: offset 0, 1, 2, 3... |
| **Producer** | App gửi message vào topic | `OrderService` publish `OrderCreated` |
| **Consumer** | App đọc message từ topic | `InventoryService` consume `OrderCreated` |
| **Consumer Group** | Nhóm consumers chia nhau partitions | Group `inventory`: 3 consumers chia 3 partitions |
| **Replication** | Mỗi partition có nhiều bản copy trên nhiều brokers | Replication factor 3 = 1 leader + 2 replicas |
| **Leader** | Broker handle read/write cho 1 partition | Leader fail → replica lên thay |

---

## Phần 3: Partition — Tại sao chia? Chia thế nào?

### Tại sao cần partition?

```text
Không chia partition (1 partition):
  Tất cả messages → 1 log → 1 consumer xử lý tuần tự
  10K messages/s nhưng consumer xử lý 1K/s → queue tích tụ → lag tăng

Chia 10 partitions:
  Messages phân bổ vào 10 partitions → 10 consumers xử lý song song
  Mỗi consumer xử lý 1K/s → tổng 10K/s → vừa đủ
```

**Partition = đơn vị parallelism.** Muốn xử lý nhanh hơn thì thêm partitions + thêm consumers.

### Partition key — quyết định message vào partition nào

```text
Producer gửi message với key:
  key = "user-123" → hash("user-123") % 3 partitions = Partition 1
  key = "user-456" → hash("user-456") % 3 partitions = Partition 0
  key = "user-123" → hash("user-123") % 3 partitions = Partition 1  (cùng partition)

Không có key:
  Round-robin → P0, P1, P2, P0, P1, P2...  (phân bổ đều)
```

**Cùng key → cùng partition → guaranteed ordering cho key đó.**

### Khi nào cần partition key?

```text
CẦN ordering:
  Payment events cho cùng user → key = userId
    Created → Processing → Completed  (phải đúng thứ tự)

  Order lifecycle → key = orderId
    OrderCreated → OrderPaid → OrderShipped  (phải đúng thứ tự)

KHÔNG cần ordering:
  Email notifications → không cần key, round-robin để throughput cao hơn
  Log events          → không cần key
  Analytics events    → không cần key
```

### Bao nhiêu partitions là đủ?

```text
Rule of thumb:
  Partitions >= max số consumers bạn muốn chạy song song

Ví dụ:
  10K messages/s, mỗi consumer xử lý 2K/s
  → cần ít nhất 10K / 2K = 5 consumers
  → cần ít nhất 5 partitions
  → thường set 2–3x: 10–15 partitions để có room to grow
```

**Lưu ý:**

- Quá ít partitions → bottleneck, không scale được.
- Quá nhiều partitions → overhead: mỗi partition cần file handles, memory, metadata.
- Không nên giảm partitions sau khi tạo topic vì ordering/key mapping có thể bị ảnh hưởng.
- Production phổ biến: khoảng 6–12 partitions/topic, tùy throughput.

---

## Phần 4: Consumer Group — Chia nhau xử lý

```text
Topic "order-events" có 3 partitions: P0, P1, P2

Consumer Group "inventory-service" (3 instances):
  Consumer A ← P0  (nhận messages từ P0)
  Consumer B ← P1  (nhận messages từ P1)
  Consumer C ← P2  (nhận messages từ P2)

Consumer Group "email-service" (2 instances):
  Consumer X ← P0, P1  (nhận messages từ P0 + P1)
  Consumer Y ← P2      (nhận messages từ P2)

Consumer Group "analytics-service" (1 instance):
  Consumer Z ← P0, P1, P2  (nhận tất cả)
```

### Rules

- 1 partition chỉ được assign cho **1 consumer trong cùng group** tại một thời điểm.
- 1 consumer có thể nhận **nhiều partitions**.
- Consumers nhiều hơn partitions → consumers dư bị **idle**.
- Mỗi consumer group nhận **đầy đủ tất cả messages** một cách độc lập.

```text
3 partitions, 3 consumers → tối ưu, mỗi consumer 1 partition
3 partitions, 5 consumers → 2 consumers idle, lãng phí
3 partitions, 1 consumer  → 1 consumer nhận hết, chậm nhưng vẫn hoạt động
```

### Rebalancing — khi consumer join/leave

```text
Ban đầu: 3 consumers (A, B, C) chia 3 partitions (P0, P1, P2)
  A ← P0,  B ← P1,  C ← P2

Consumer C crash:
  Kafka detect heartbeat timeout → REBALANCE
  A ← P0, P2   B ← P1
  (A nhận thêm P2 từ C)

Consumer D join:
  REBALANCE
  A ← P0,  B ← P1,  D ← P2
```

Rebalance có thể làm consumer tạm dừng processing. Cách giảm ảnh hưởng:

- Không restart tất cả consumers cùng lúc; nên rolling restart.
- Dùng static membership: `consumer.group.instance.id` để giảm rebalance không cần thiết.

---

## Phần 5: Producer — Gửi messages

### Cấu hình quan trọng

```java
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);

        props.put(ProducerConfig.ACKS_CONFIG, "all");                  // safest
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);     // no duplicates
        props.put(ProducerConfig.RETRIES_CONFIG, 3);

        return new DefaultKafkaProducerFactory<>(props);
    }
}
```

### `acks` — durability level

```text
acks=0:
  Fire and forget. Producer không chờ broker confirm.
  Nhanh nhất, nhưng có thể mất data.

acks=1:
  Leader broker confirm ghi xong.
  Nếu leader crash trước khi replicate → có thể mất data.

acks=all:
  Leader + tất cả in-sync replicas confirm.
  Chậm nhất, nhưng an toàn nhất.
```

**Gợi ý dùng:**

```text
Payment events: acks=all  (không chấp nhận mất)
Log events:     acks=1    (mất vài log có thể chấp nhận)
Metrics:        acks=0    (speed > reliability)
```

### Gửi message trong Spring Boot

```java
@Service
@RequiredArgsConstructor
public class OrderEventPublisher {

    private final KafkaTemplate<String, Object> kafkaTemplate;

    public void publishOrderCreated(Order order) {
        OrderCreatedEvent event = new OrderCreatedEvent(
                order.getId(),
                order.getUserId(),
                order.getTotalAmount(),
                LocalDateTime.now()
        );

        kafkaTemplate.send(
                "order-events",           // topic
                order.getId().toString(), // key: ordering per order
                event                     // value: auto-serialize to JSON
        );
    }
}
```

**Điểm quan trọng:** key là `orderId` nên tất cả events của cùng một order sẽ vào cùng partition và giữ đúng thứ tự.

---

## Phần 6: Consumer — Nhận và xử lý

### Basic consumer

```java
@Service
@Slf4j
public class InventoryEventConsumer {

    @KafkaListener(
            topics = "order-events",
            groupId = "inventory-service",
            containerFactory = "kafkaListenerContainerFactory"
    )
    public void handleOrderCreated(OrderCreatedEvent event) {
        log.info("Received order: {}", event.getOrderId());
        inventoryService.deductStock(event.getOrderId(), event.getItems());
    }
}
```

### Commit strategies — Khi nào đánh dấu “đã xử lý xong”?

```text
Auto-commit (default, risky):
  Consumer poll messages → Kafka auto-commit offset sau N ms
  Nếu consumer crash SAU commit nhưng TRƯỚC xử lý xong
  → MESSAGE MẤT vì Kafka nghĩ message đã done.

Manual commit (safe):
  Consumer poll → xử lý xong → commit offset
  Nếu crash trước commit → Kafka redeliver → xử lý lại
  → at-least-once delivery
  → cần idempotent consumer để xử lý lặp không gây sai dữ liệu.
```

### Manual commit config

```yaml
spring:
  kafka:
    consumer:
      enable-auto-commit: false       # manual commit
      auto-offset-reset: earliest     # consumer mới đọc từ đầu nếu chưa có offset
    listener:
      ack-mode: MANUAL_IMMEDIATE      # commit ngay sau xử lý
```

```java
@KafkaListener(topics = "order-events", groupId = "inventory-service")
public void handle(OrderCreatedEvent event, Acknowledgment ack) {
    try {
        inventoryService.deductStock(event);
        ack.acknowledge();             // commit SAU KHI xử lý xong
    } catch (Exception e) {
        // KHÔNG ack → Kafka sẽ redeliver
        log.error("Failed to process: {}", event, e);
    }
}
```

---

## Phần 7: Error Handling & Retry

### Message fail thì sao?

```text
Lần 1: consume → process → lỗi DB timeout
Lần 2: retry   → process → lỗi DB vẫn timeout
Lần 3: retry   → process → lỗi
→ Chuyển message sang DLT (Dead Letter Topic) → dừng retry
→ Ops team xem DLT → fix issue → reprocess manually
```

### Spring Kafka Retry

```java
@Configuration
public class KafkaConfig {

    @Bean
    public DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> template) {
        DeadLetterPublishingRecoverer recoverer =
                new DeadLetterPublishingRecoverer(template); // gửi sang DLT

        DefaultErrorHandler handler = new DefaultErrorHandler(
                recoverer,
                new FixedBackOff(1000L, 3) // retry 3 lần, mỗi lần cách 1s
        );

        // Không retry các lỗi không thể fix bằng retry
        handler.addNotRetryableExceptions(
                ValidationException.class,
                JsonParseException.class
        );

        return handler;
    }
}
```

### Non-blocking retry với `@RetryableTopic`

```java
@RetryableTopic(
        attempts = "4",
        backoff = @Backoff(delay = 1000, multiplier = 2), // 1s, 2s, 4s
        dltStrategy = DltStrategy.FAIL_ON_ERROR
)
@KafkaListener(topics = "order-events", groupId = "inventory-service")
public void handle(OrderCreatedEvent event) {
    inventoryService.deductStock(event);
}

@DltHandler
public void handleDlt(OrderCreatedEvent event) {
    log.error("DLT: Failed after all retries: {}", event);
    alertService.notifyOps("Order processing failed", event);
}
```

Spring tự tạo retry topics như:

```text
order-events-retry-0
order-events-retry-1
order-events-dlt
```

Flow:

```text
Message fail → chuyển sang retry topic → delay → retry
→ fail tiếp → next retry topic → ... → DLT
```

Consumer chính không bị block, vẫn tiếp tục xử lý messages khác.

---

## Phần 8: Kafka Use Cases thực tế

### Use Case 1: Outbox Pattern — Tránh dual-write

#### Vấn đề dual-write

```java
orderRepository.save(order);          // Step 1: write DB
kafkaTemplate.send("order-events", event); // Step 2: publish Kafka
```

```text
Nếu step 1 OK nhưng step 2 fail:
  DB có data nhưng event mất.

Nếu step 2 OK nhưng step 1 rollback:
  Event đã gửi nhưng DB không có data.
```

#### Outbox pattern fix

```java
@Transactional // 1 transaction duy nhất
public Order createOrder(CreateOrderRequest request) {
    Order order = orderRepository.save(request.toEntity());

    // Ghi event vào outbox TABLE, cùng DB, cùng transaction
    OutboxEvent event = new OutboxEvent(
            "OrderCreated",
            order.getId().toString(),
            toJson(new OrderCreatedEvent(order))
    );

    outboxRepository.save(event); // CÙNG transaction với order

    return order;
}
```

```text
Nếu DB fail:
  cả order + event đều rollback.

Nếu DB success:
  cả order + event đều committed.
```

`outbox_events` table:

```text
| id | event_type   | aggregate_id | payload              | published |
|----|--------------|--------------|----------------------|-----------|
| 1  | OrderCreated | order-123    | {"orderId":123,...} | false     |
```

Background worker hoặc Debezium CDC publish lên Kafka:

```text
Option A: Polling worker
  @Scheduled(fixedDelay = 1000)
  SELECT * FROM outbox_events WHERE published = false LIMIT 100
  → publish từng event lên Kafka
  → UPDATE SET published = true

Option B: Debezium CDC
  Debezium đọc DB WAL (Write-Ahead Log)
  → detect INSERT vào outbox_events
  → tự publish lên Kafka
  → không cần polling
```

---

### Use Case 2: Cache Invalidation qua Kafka

```text
Product Service:
  1. UPDATE product SET price = 200
  2. Publish ProductUpdated(id=1, price=200) → Kafka topic "product-events"

Search Service (consumer):
  1. Receive ProductUpdated → re-index product in Elasticsearch

Cart Service (consumer):
  1. Receive ProductUpdated → recalculate cart totals

API Service (consumer):
  1. Receive ProductUpdated → delete Redis cache key "product:1"
  2. Delete Caffeine local cache "product:1"
```

Mỗi service quản lý cache riêng, nhưng được đồng bộ qua event. `Product Service` không cần biết những service nào cần invalidate cache.

---

### Use Case 3: Event Sourcing

Thay vì chỉ lưu current state:

```text
accounts table:
| id | balance |
| 1  | 500     |
```

Lưu events trong Kafka topic `account-events`:

```text
offset 0: AccountCreated(id=1, initialBalance=0)
offset 1: Deposited(id=1, amount=1000)
offset 2: Withdrawn(id=1, amount=300)
offset 3: Deposited(id=1, amount=200)
offset 4: Withdrawn(id=1, amount=400)
```

```text
Rebuild state:
  0 + 1000 - 300 + 200 - 400 = 500

Audit trail miễn phí:
  Biết chính xác mọi thay đổi.

Time travel:
  Balance tại offset 2 = 0 + 1000 - 300 = 700
```

---

### Use Case 4: Request Buffering khi traffic spike

```text
Normal:
  API → Service → DB
  1K requests/s, DB handle OK

Flash sale:
  API → Service → DB
  50K requests/s, DB die!
```

Với Kafka:

```text
Flash sale:
  API → Kafka topic → Consumer → DB

API rất nhanh vì chỉ publish vào Kafka.
Kafka buffer 50K messages.
Consumer xử lý theo tốc độ DB chịu được, ví dụ 5K/s.
Mất 10 giây để drain hết queue, nhưng không ai crash.

User nhận:
  "Order received, processing..."  (async)
Thay vì:
  "500 Internal Server Error"      (sync, DB overload)
```

---

### Use Case 5: Saga / Distributed Transaction

```text
Topic: order-saga

Step 1: OrderService     → publish OrderCreated
Step 2: PaymentService   consume → charge card      → publish PaymentCompleted
Step 3: InventoryService consume → deduct stock     → publish StockReserved
Step 4: ShippingService  consume → create shipment  → publish ShipmentCreated
Step 5: OrderService     consume → update order status = CONFIRMED
```

Nếu step 3 fail vì hết hàng:

```text
InventoryService → publish StockReservationFailed
PaymentService   consume → refund card → publish PaymentRefunded
OrderService     consume → update order status = CANCELLED
```

Saga dùng **compensating actions** thay vì transaction DB truyền thống qua nhiều service.

---

## Phần 9: Spring Boot Config tổng hợp

```yaml
spring:
  kafka:
    bootstrap-servers: kafka-1:9092,kafka-2:9092,kafka-3:9092

    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
      properties:
        enable.idempotence: true
        max.in.flight.requests.per.connection: 5

    consumer:
      group-id: my-service
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      auto-offset-reset: earliest          # consumer mới đọc từ đầu topic nếu chưa có offset
      enable-auto-commit: false            # manual commit
      properties:
        spring.json.trusted.packages: "com.myapp.event"

    listener:
      ack-mode: MANUAL_IMMEDIATE
      concurrency: 3                       # 3 consumer threads per instance
```

---

## Phần 10: Cheat Sheet

### Khi nào dùng Kafka

```text
✓ Decouple services trong event-driven microservices
✓ Buffer traffic spikes: flash sale, peak hours
✓ Event sourcing / audit log / replay events
✓ Stream processing: real-time analytics, CDC
✓ Cache invalidation across services
✓ Saga / distributed transactions

✗ Simple request-response dùng HTTP/gRPC là đủ
✗ Low-latency RPC cần latency ~ms đến <10ms
✗ Small project 1–2 services, Kafka có thể overkill
```

### Partition key cheat sheet

```text
Order events        → key = orderId        (ordering per order)
Payment events      → key = transactionId  (ordering per transaction)
User events         → key = userId         (ordering per user)
Notification events → key = null           (round-robin, max throughput)
Log/metrics         → key = null           (round-robin)
```

### Delivery guarantees

```text
At-most-once:
  acks=0, auto-commit
  → fast, may lose

At-least-once:
  acks=all, manual commit
  → safe, may duplicate

Exactly-once:
  idempotent producer + transactions
  → safest, slowest, phức tạp hơn

Thực tế phổ biến:
  at-least-once + idempotent consumer
  → consumer check "đã xử lý event này chưa?" trước khi process
```

### Mental model nhanh

```text
Producer → Topic → Partition → Consumer Group → Consumer

Key quyết định partition.
Partition quyết định parallelism.
Consumer group quyết định service nào nhận message.
Offset quyết định message đã đọc tới đâu.
Manual commit giúp không mất message.
Idempotent consumer giúp xử lý duplicate an toàn.
DLT giúp không block pipeline vì message lỗi.
```
