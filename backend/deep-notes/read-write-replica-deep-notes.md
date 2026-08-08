# Read-Write Replica — Explained

## Tại sao cần replica?

1 database server có giới hạn:

- CPU: parse + execute queries
- Disk I/O: đọc/ghi data
- Connections: PostgreSQL handle ~500 concurrent connections tốt

Traffic tăng → DB quá tải → queries chậm → app chậm → user bỏ đi.

Thực tế: hầu hết app đọc nhiều hơn ghi rất nhiều. E-commerce: 95% requests là xem product, 5% là đặt hàng. → Tách read và write ra.

---

## Cách hoạt động

```text
        WRITE                                      READ
 (INSERT/UPDATE/DELETE)              (một phần, nếu cần strong consistency)
          │
          ▼
App gửi write ───────────────▶ ┌────────────────────────┐
                               │    Master (Primary)    │
                               │                        │
                               │  - Nhận ALL writes     │
                               │  - Ghi WAL log         │
                               └────────────────────────┘
                                          │
                                          │ Replication (async)
                                          │ Master gửi WAL changes → Replicas
                                          ▼
                  ┌───────────────────────┴───────────────────────┐
                  ▼                                               ▼
        ┌────────────────────┐                         ┌────────────────────┐
        │ Replica 1 (Read)   │                         │ Replica 2 (Read)   │
        │                    │                         │                    │
        │ - Nhận READ only   │                         │ - Nhận READ only   │
        │ - Copy data từ     │                         │ - Copy data từ     │
        │   Master           │                         │   Master           │
        └────────────────────┘                         └────────────────────┘
                  ▲                                               ▲
                  └───────────────── App gửi read ────────────────┘
```

**Master (Primary):** Nhận tất cả writes (INSERT, UPDATE, DELETE). Là "source of truth."

**Replica (Read Replica):** Bản copy của Master. Chỉ nhận reads (SELECT). Có thể có 1, 2, 5, 10 replicas tùy traffic.

**Replication:** Master ghi data → gửi changes (WAL log) tới replicas → replicas apply changes. Thường asynchronous (có delay vài ms → vài giây).

---

## Replication Lag — Vấn đề cốt lõi

```text
Thời điểm 0ms:  User update name = "John" → Master ghi xong
Thời điểm 0ms:  Master gửi WAL tới Replica (async)
Thời điểm 5ms:  Replica chưa nhận xong WAL
Thời điểm 5ms:  User reload page → đọc từ Replica → vẫn thấy tên cũ!
Thời điểm 50ms: Replica nhận + apply WAL xong → tên = "John"
Thời điểm 51ms: User reload → thấy "John" ✓
```

Trong 50ms đó, Replica trả data cũ (**stale**). Đây gọi là **replication lag**.

---

## Read-after-write consistency

User vừa ghi → đọc lại ngay → phải thấy data mới. Nếu đọc từ Replica → có thể thấy data cũ.

**Solutions:**

1. **Đọc từ Master cho chính user vừa ghi** (trong vài giây đầu)
2. **Sticky session:** route user tới Master trong N giây sau write
3. **Đọc từ Master cho critical operations** (view balance sau transfer)
4. **Synchronous replication:** Master chờ Replica confirm → chậm hơn nhưng consistent

---

## Spring Boot Implementation

### Config multi-datasource

```yaml
# application.yml
spring:
  datasource:
    master:
      url: jdbc:postgresql://master-db:5432/myapp
      username: app_user
      password: ${DB_PASSWORD}
    read-replica:
      url: jdbc:postgresql://replica-db:5432/myapp
      username: app_ro_user
      password: ${DB_RO_PASSWORD}
```

### DataSource config

```java
@Configuration
public class DataSourceConfig {

    @Bean
    @Primary
    @ConfigurationProperties(prefix = "spring.datasource.master")
    public DataSource masterDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    @ConfigurationProperties(prefix = "spring.datasource.read-replica")
    public DataSource readReplicaDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    public DataSource routingDataSource(
            @Qualifier("masterDataSource") DataSource master,
            @Qualifier("readReplicaDataSource") DataSource replica) {

        ReadWriteRoutingDataSource routing = new ReadWriteRoutingDataSource();
        Map<Object, Object> sources = new HashMap<>();
        sources.put("master", master);
        sources.put("replica", replica);
        routing.setTargetDataSources(sources);
        routing.setDefaultTargetDataSource(master);  // default = master (safe)
        return routing;
    }
}
```

### Routing logic — dựa trên `@Transactional(readOnly)`

```java
public class ReadWriteRoutingDataSource extends AbstractRoutingDataSource {

    @Override
    protected Object determineCurrentLookupKey() {
        // readOnly = true  → route tới replica
        // readOnly = false (hoặc không có) → route tới master
        boolean isReadOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        return isReadOnly ? "replica" : "master";
    }
}
```

### Service layer — quyết định đọc từ đâu

```java
@Service
public class OrderService {

    // WRITE → tự động đi Master
    @Transactional
    public Order createOrder(CreateOrderRequest request) {
        Order order = new Order(request);
        return orderRepository.save(order);      // → Master
    }

    // READ → đi Replica (readOnly = true)
    @Transactional(readOnly = true)
    public List<Order> getOrders(Pageable pageable) {
        return orderRepository.findAll(pageable); // → Replica
    }

    // READ sau WRITE → phải đi Master (read-after-write consistency)
    @Transactional
    public Order createAndReturn(CreateOrderRequest request) {
        Order order = orderRepository.save(request.toEntity());   // → Master (write)
        return orderRepository.findById(order.getId());           // → Master (cùng transaction)
    }
}
```

---

## Quy tắc & Convention

### Rule 1: `@Transactional(readOnly = true)` cho mọi read method

```java
// GOOD: đánh dấu rõ ràng
@Transactional(readOnly = true)
public UserResponse getUserById(Long id) { ... }

@Transactional(readOnly = true)
public Page<OrderResponse> searchOrders(SearchCriteria criteria, Pageable pageable) { ... }

// WRITE: không có readOnly (default = false)
@Transactional
public void updateUser(Long id, UpdateUserRequest request) { ... }
```

Benefits ngoài routing:

- Hibernate skip dirty checking (performance boost)
- Hibernate set FlushMode = MANUAL (không flush changes)
- JDBC connection có thể set read-only flag → DB optimize

### Rule 2: Write → Master, Read → Replica

```text
Method có INSERT/UPDATE/DELETE   → @Transactional           → Master
Method chỉ SELECT                → @Transactional(readOnly) → Replica
```

### Rule 3: Read-after-write phải đi Master

```java
// User vừa update profile → redirect tới profile page → phải thấy data mới
@Transactional
public UserResponse updateAndReturn(Long id, UpdateUserRequest request) {
    User user = userRepository.findById(id).orElseThrow();
    user.setName(request.getName());
    userRepository.save(user);        // write Master
    return toResponse(user);          // read cùng transaction → cùng Master → thấy data mới
}
```

### Rule 4: Không mix read-write trong 1 readOnly transaction

```java
// BAD: readOnly = true nhưng có write → lỗi hoặc silently not persisted
@Transactional(readOnly = true)
public void doSomething() {
    User user = userRepository.findById(1L);
    user.setName("New Name");
    userRepository.save(user);    // Hibernate skip flush → data KHÔNG lưu!
}
```

### Rule 5: Chấp nhận eventual consistency cho reads

```java
// Dashboard, listing, search → Replica ok (stale vài giây chấp nhận được)
@Transactional(readOnly = true)
public Page<ProductResponse> searchProducts(String keyword, Pageable pageable) {
    return productRepository.search(keyword, pageable);   // → Replica, có thể stale
}

// Balance check, payment verification → Master (phải chính xác)
@Transactional
public BalanceResponse getBalance(Long accountId) {
    return accountRepository.getBalance(accountId);       // → Master, real-time
}
```

---

## Use Cases thực tế

### E-commerce

```text
Master:  Đặt hàng, thanh toán, update inventory, update profile
Replica: Xem product catalog, search, order history, dashboard, reports

Ratio: ~5% write, ~95% read → 1 Master + 3 Replicas
```

### Social Media

```text
Master:  Post status, comment, like, follow
Replica: News feed, profile view, search users, trending

Ratio: ~10% write, ~90% read → 1 Master + 5 Replicas
```

### Banking

```text
Master:  Transfer, deposit, withdrawal
Replica: View balance (CẨN THẬN: sau transfer phải đọc Master),
         Transaction history (stale vài giây ok),
         Reports, analytics

Special: Balance sau transfer → đọc Master (read-after-write)
```

---

## AWS RDS Setup

```text
RDS Primary (ap-southeast-1a):
  Endpoint: mydb.xxx.ap-southeast-1.rds.amazonaws.com
  Role: Writer (master)

RDS Read Replica (ap-southeast-1b):
  Endpoint: mydb-replica.xxx.ap-southeast-1.rds.amazonaws.com
  Role: Reader (replica)
  Replication: Async từ Primary
```

```yaml
# application-prod.yml
spring:
  datasource:
    master:
      url: jdbc:postgresql://mydb.xxx.ap-southeast-1.rds.amazonaws.com:5432/myapp
    read-replica:
      url: jdbc:postgresql://mydb-replica.xxx.ap-southeast-1.rds.amazonaws.com:5432/myapp
```

RDS tự quản lý replication. Bạn chỉ cần config 2 endpoints + routing logic.

---

## Monitoring

- Replication lag: `SELECT now() - pg_last_xact_replay_timestamp() AS lag;` trên Replica
- AWS CloudWatch: `ReplicaLag` metric cho RDS Read Replica
- Alert nếu lag > 5 giây → có thể ảnh hưởng user experience
- Lag tăng đột biến thường do: Master write spike, Replica CPU full, network issue

---

## Cheat Sheet

```text
@Transactional(readOnly = true)  → Replica  (SELECT)
@Transactional                   → Master   (INSERT/UPDATE/DELETE + SELECT)
Read-after-write                 → Master   (đọc ngay sau ghi, cùng transaction)
Dashboard / Search / Listing     → Replica  (stale vài giây ok)
Balance / Payment / Inventory    → Master   (phải chính xác real-time)
```
