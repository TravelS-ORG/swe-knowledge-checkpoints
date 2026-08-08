# Batch Job & Chunk Processing — Deep Notes

> Học từ `ms_fc_workbench`: custom batch (không dùng Spring Batch), PostgreSQL COPY, keyset pagination, Kafka dead-letter chain, ShedLock.

---

## 1. Batch Job là gì? Tại sao cần?

**Batch job** là xử lý một lượng lớn data theo **từng nhóm nhỏ** gọi là **batch/chunk**, thay vì xử lý từng record một hoặc load toàn bộ data vào memory.

```text
Xử lý từng record (naive)          Xử lý theo chunk (batch)
-------------------------          -------------------------
for record in 1_000_000:           while hasMore:
    read(record)                       chunk = read(batchSize=1000)
    process(record)                    processed = process(chunk)
    write(record)                      write(processed)
← 1M DB round-trips                ← ít round-trips hơn rất nhiều
```

### Vì sao cần batch?

- **Performance:** 1 bulk insert 1000 rows thường nhanh hơn 1000 insert riêng lẻ.
- **Memory:** không load cả triệu rows vào RAM một lúc.
- **Reliability:** nếu lỗi ở chunk 500, các chunk 1–499 đã xử lý xong không nhất thiết bị ảnh hưởng.
- **Throughput:** Kafka, JDBC, PostgreSQL COPY đều tối ưu tốt hơn khi xử lý theo batch.

Mental model đơn giản:

```text
READ  →  PROCESS  →  WRITE
lấy     map/filter   ghi DB/Kafka/cache
chunk   validate     bulk insert/publish
```

---

## 2. Mô hình Read → Process → Write

Spring Batch chuẩn hóa mô hình này thành 3 interface:

```text
┌────────────┐   chunk    ┌───────────────┐   processed   ┌────────────┐
│ ItemReader │ ────────→  │ ItemProcessor │ ───────────→  │ ItemWriter │
│ đọc data   │            │ transform     │               │ ghi data   │
└────────────┘            └───────────────┘               └────────────┘
       ↑                                                        │
       └────────────── loop until no more data ────────────────┘
```

Trong `ms_fc_workbench`, không dùng Spring Batch trực tiếp, nhưng tự implement pattern tương đương:

| Spring Batch concept | `ms_fc_workbench` equivalent |
|---|---|
| `ItemReader` | Kafka listener / JPA Page query / Cursor query |
| `ItemProcessor` | Service layer: map, filter, transform |
| `ItemWriter` | PostgreSQL COPY (`bulkInsert`) / Kafka producer |
| `Job` | `@Scheduled` + ShedLock / Actuator endpoint |
| `Step` | Method trong Service class |
| `chunk_size` | `applicationConfig.getBatchSize()` + SQL `LIMIT` / Kafka `max.poll.records` |

---

## 3. Ba Pattern Batch trong Codebase

### Pattern A: Kafka Batch → PostgreSQL COPY — Main ingest pipeline

Dùng khi Kafka nhận nhiều transaction events, cần map/filter rồi ghi vào PostgreSQL nhanh nhất có thể.

```text
Kafka Topic (2000 records/poll)
    │ batch = true
    ▼
TransactionDbEventListener
    │ List<ConsumerRecord>  (toàn bộ poll batch = 1 chunk)
    ▼
OdsManagerImpl.manageTransactionEntity()
    │ PROCESS: map → filter
    ▼
TransactionCustomRepositoryImpl.bulkInsert()
    │ WRITE: PostgreSQL COPY
    │ stream CSV vào stdin của PostgreSQL
    ▼
Commit Kafka offset
    │ Acknowledge sau khi write thành công
```

#### Kafka batch listener

```java
// READ: Kafka batch listener
@KafkaListener(
    topics = "${nabserv.kafka.consumer.topic}",
    batch = "true",       // nhận cả batch, không phải từng record
    properties = {
        "max.poll.records=2000",      // chunk size = 2000
        "max.poll.interval.ms=300000" // đủ lâu cho batch lớn
    }
)
public void consumeTransactionEvents(
        List<ConsumerRecord<String, String>> consumerRecords,
        Acknowledgment acknowledgment) {

    // Toàn bộ 2000 records xử lý cùng lúc
    odsManager.manageTransactionEntity(consumerRecords);

    // Commit offset sau khi xử lý/write thành công
    acknowledgment.acknowledge();
}
```

#### PostgreSQL COPY writer

```java
// WRITE: PostgreSQL COPY - nhanh nhất cho bulk insert
public <T> void bulkInsert(List<T> values) {
    entityManager.unwrap(Session.class).doWork(connection -> {
        CopyManager copyManager = new CopyManager(
            (BaseConnection) connection.unwrap(Connection.class)
        );

        // Dùng COPY protocol: stream CSV thẳng vào PostgreSQL
        // Nhanh hơn jdbcTemplate.batchUpdate() vì bypass SQL parser từng row
        String sql = "COPY transactions(col1,col2,...) FROM stdin DELIMITER ',' CSV";
        copyManager.copyIn(sql, new ByteArrayInputStream(csvBytes));
    });
}
```

#### Vì sao PostgreSQL COPY nhanh hơn JDBC batch?

| Tiêu chí | `jdbcTemplate.batchUpdate()` | PostgreSQL COPY |
|---|---|---|
| Protocol | SQL INSERT statements | Binary/stream protocol |
| Parsing | PostgreSQL parse mỗi row | Không parse từng row, direct load |
| Overhead | Cao: prepare, bind, execute × N | Rất thấp |
| Speed | Khoảng ~50K rows/s | Có thể ~500K rows/s, tùy môi trường |
| Use case | Mixed workload | Pure bulk insert |

> Rule: Khi cần insert rất nhiều rows và logic insert đơn giản, PostgreSQL COPY thường là lựa chọn nhanh nhất.

---

### Pattern B: Offset Pagination Reprocess Loop

Dùng khi cần **reprocess data từ DB**, ví dụ bảng `transaction_errors`.

```text
startReprocess()
    │
    ▼
pageNumber = 0
    │
    ▼
Read: findByDateRange(page=N, size=batchSize)
    │
    ├── page.hasContent? → NO → DONE
    │
    └── YES
          │
          ▼
Process: map errors → OdsTransactionEvents
          │
          ▼
Write: publish to Kafka (parallel futures)
          │
          ▼
Write: bulkInsert reprocessed records
          │
          ▼
pageNumber++
          │
          ├── pageNumber % 10 == 0?
          │       └── entityManager.clear()
          │           flush JPA 1st-level cache every 10 pages
          │
          └── loop tiếp
```

#### Code pattern

```java
private RecordCounter processTransactionErrorForDates(
        LocalDate startDate,
        LocalDate endDate) {

    Page<TransactionError> page;
    int pageNumber = 0;
    RecordCounter counter = new RecordCounter();

    do {
        // Clear JPA 1st-level cache mỗi 10 pages
        // Tránh OutOfMemoryError khi process hàng triệu rows
        if (pageNumber % 10 == 0) {
            entityManager.clear();
        }

        // READ
        page = transactionErrorRepository.findByCreatedDateTimeBetween(
            startDate,
            endDate,
            PageRequest.of(pageNumber++, applicationConfig.getReprocessBatchSize())
        );

        if (page.hasContent()) {
            processBatchData(page.getContent(), counter);
        }

    } while (page.hasNext());

    return counter;
}

private void processBatchData(List<TransactionError> errors, RecordCounter counter) {
    // PROCESS: map errors → events
    var events = errors.stream()
        .map(mapper::toOdsEvent)
        .collect(toList());

    // WRITE 1: publish to Kafka parallel
    var futures = events.stream()
        .map(e -> kafkaProducer.send(e))
        .toArray(CompletableFuture[]::new);
    CompletableFuture.allOf(futures).join();

    // WRITE 2: mark as reprocessed
    bulkInsert(toReprocessedEntities(errors));
    counter.increment(errors.size());
}
```

#### Vấn đề của Offset Pagination

Offset pagination dễ viết, nhưng càng về sau càng chậm vì DB phải **skip** nhiều rows trước khi lấy page hiện tại.

```sql
-- Page 0: nhanh
SELECT *
FROM transaction_errors
ORDER BY id
LIMIT 1000 OFFSET 0;

-- Page 500: PostgreSQL phải scan/skip 500,000 rows
SELECT *
FROM transaction_errors
ORDER BY id
LIMIT 1000 OFFSET 500000;
-- càng về sau càng chậm hơn → O(n²) overall
```

Dùng offset pagination khi:

- bảng nhỏ/vừa;
- data không quá nhiều;
- implement đơn giản là ưu tiên;
- không chạy quá thường xuyên.

Không nên dùng offset pagination cho bảng rất lớn hoặc job production chạy lâu.

---

### Pattern C: Keyset / Cursor Pagination — Cho bảng lớn

Dùng khi bảng lớn, cần đọc tuần tự ổn định và nhanh. Thay vì `OFFSET`, giữ lại **cursor cuối cùng** của page trước.

```text
Lần 1:
SELECT ...
WHERE (tx_id, eff_date) > (null, null)
LIMIT 5000
→ trả về 5000 rows, cursor = (last_tx_id, last_eff_date)

Lần 2:
SELECT ...
WHERE (tx_id, eff_date) > ('TX-999', '2024-01-15')
LIMIT 5000
→ luôn nhanh vì dùng INDEX, không scan rows đã qua

Lần N:
trả về < 5000 rows → DONE
```

#### Loop với keyset cursor

```java
private void runBatchWithCursor(String partition) {
    Optional<Pair<String, OffsetDateTime>> cursor = Optional.empty();

    do {
        // READ: trả về chunk + cursor mới
        cursor = getAndDelete(partition, cursor);

        // cursor = Optional.empty() khi page cuối cùng
    } while (cursor.isPresent());
}

private Optional<Pair<String, OffsetDateTime>> getAndDelete(
        String partition,
        Optional<Pair<String, OffsetDateTime>> lastCursor) {

    int batchSize = applicationConfig.getMigrationCacheBatchSize(); // ví dụ 5000

    // READ: keyset query
    List<Transaction> transactions = transactionService
        .findAllInPartition(partition, batchSize, lastCursor);

    if (transactions.isEmpty()) return Optional.empty();

    // PROCESS + WRITE
    processAndDelete(transactions);

    // Sentinel: nếu < batchSize thì đây là page cuối
    if (transactions.size() < batchSize) {
        return Optional.empty();
    }

    // Trả cursor = last item của page
    var last = transactions.get(transactions.size() - 1);
    return Optional.of(Pair.of(
        last.getTransactionId(),
        last.getEffectiveDateTime()
    ));
}
```

#### SQL bên dưới

```sql
SELECT *
FROM :partition t
WHERE t.customer_id = :customerId
  AND (t.transaction_id, t.effective_date_time) > (:lastId, :lastDate)
  -- composite index seek: O(log N), không phụ thuộc page number
ORDER BY t.transaction_id, t.effective_date_time
LIMIT :batchSize;
```

#### Offset vs Keyset

```text
Offset pagination:
Page 1:     █░░░░░░░░░░░░░░░░░░░░  scan 1000
Page 2:     ██░░░░░░░░░░░░░░░░░░░  scan 2000 (skip page 1)
Page 1000:  ████████████████████  scan 1,000,000 → chậm

Keyset pagination:
Page 1:     █░░░░░░░░░░░░░░░░░░░░  index seek 1000
Page 2:      █░░░░░░░░░░░░░░░░░░░  index seek 1000
Page 1000:                 █░░░░  index seek 1000 → vẫn nhanh
```

> Rule: Với bảng lớn, dùng keyset/cursor pagination để tránh `OFFSET` càng chạy càng chậm.

---

## 4. Chunk Size — Cấu hình và tác động

### Application config

```java
// ApplicationConfig.java
@ConfigurationProperties(prefix = "app.config")
public class ApplicationConfig {
    private int reprocessBatchSize;           // default: 10 local, env var prod
    private int reprocessStoredProcBatchSize; // default: 10 local, env var prod
    private int migrationCacheBatchSize;      // default: 5 local, 5000 prod
}
```

### Hibernate batch config

```yaml
# application.yml — Hibernate batch (secondary path)
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 200       # Hibernate gom 200 INSERT/UPDATE thành batch
        order_updates: true     # sort UPDATE theo entity type trước khi batch
        order_inserts: true     # sort INSERT tương tự
```

### Kafka chunk size

```yaml
# Kafka chunk size
nabserv:
  kafka:
    topic-redis-consumer:
      max.poll.records: 2000  # 1 poll = 1 chunk = 2000 records
    topic-db-consumer:
      max.poll.records: 2000
    topic-retry-consumer:
      max.poll.records: 20    # retry topic nhỏ hơn để xử lý cẩn thận hơn
```

### Chọn chunk size như thế nào?

```text
Chunk size nhỏ (10–100):
✅ Ít memory per chunk
✅ Failure chỉ mất 1 chunk nhỏ
❌ Nhiều DB round-trips hơn
❌ Overhead cao

Chunk size lớn (1000–5000):
✅ Ít round-trips → throughput cao
✅ PostgreSQL COPY đặc biệt hiệu quả với batch lớn
❌ 1 failure = mất cả chunk lớn
❌ Có thể memory spike
```

Rule of thumb:

```text
Simple INSERT, ít logic:              1000–5000
Complex processing + external calls:  100–500
Kafka consumer:                       1000–2000, phụ thuộc max.poll.records
Retry/error handling:                 10–50, nhỏ để isolate lỗi
```

### Cách chọn trong thực tế

- Nếu **memory tăng nhanh** → giảm chunk size hoặc clear EntityManager thường hơn.
- Nếu **DB round-trip quá nhiều** → tăng chunk size.
- Nếu **lỗi thường xuyên và khó isolate** → giảm chunk size.
- Nếu dùng **PostgreSQL COPY** → batch lớn thường hiệu quả hơn.
- Nếu có **external API call** → chunk vừa/nhỏ để tránh timeout và dễ retry.

---

## 5. Rollback và Error Handling Techniques

### 5.1 Three-Tier Kafka Dead-Letter Chain

Mục tiêu: không để 1 message lỗi làm kẹt cả consumer mãi mãi.

```text
Main Kafka Topic
  │ consume batch (2000 records)
  │
  ├── SUCCESS → commit offset ✓
  │
  └── FAILURE
        │
        ├── Retriable exception?
        │      YES → ExponentialBackOff retry (max 10 attempts, x1.5 multiplier)
        │             100ms → 150ms → 225ms → ... → ~5.7s
        │
        └── Still failing after 10 attempts?
               → forward to RETRY TOPIC
                    │
                    ├── DataIntegrityViolationException (non-retryable)
                    │      → skip retry immediately
                    │
                    └── Process individually (1 record at a time)
                           │
                           ├── SUCCESS ✓
                           └── FAILURE → save to transaction_errors TABLE
                                          │
                                          └── Manual reprocess via Actuator
                                              POST /actuator/reprocess
```

#### Kafka error handler config

```java
// KafkaConfig.java — Error handler configuration
private DefaultErrorHandler redisTopicErrorHandler() {
    ExponentialBackOff backOff = new ExponentialBackOff(
        applicationConfig.getKafkaConsumerRetryIntervalMs(), // 100ms
        applicationConfig.getKafkaConsumerRetryMultiplier()   // 1.5
    );
    backOff.setMaxAttempts(applicationConfig.getKafkaConsumerRetryAttempt()); // 10

    var errorHandler = new DefaultErrorHandler(
        (consumerRecord, exception) -> {
            // Exhausted all retries → forward to retry topic
            kafkaProducer.sendToRetryTopic(consumerRecord);
        },
        backOff
    );

    // Non-retryable: skip retry, go straight to dead-letter path
    errorHandler.addNotRetryableExceptions(
        DataIntegrityViolationException.class, // duplicate key, constraint violation
        NullPointerException.class,            // bad data
        DateTimeParseException.class           // unparseable date
    );

    return errorHandler;
}
```

### 5.2 Stored Procedure Rollback — DB-level

Stored procedure `update_reprocessed_transactions` xử lý batch `UPDATE + DELETE` theo chunks. Mỗi chunk có `BEGIN/EXCEPTION` để bắt lỗi, nhưng khi `RAISE` lại thì outer transaction rollback.

```sql
-- V1_18__stored_proc_reprocessed_update.sql
CREATE OR REPLACE PROCEDURE update_reprocessed_transactions(
    p_batch_size INTEGER
)
LANGUAGE plpgsql AS $$
DECLARE
    v_ids TEXT[];
BEGIN
    -- Tạo temp table với IDs cần update
    CREATE TEMP TABLE temp_reprocess_ids AS
        SELECT id
        FROM transactions_reprocessed
        WHERE processed = false;

    -- Loop theo chunks
    LOOP
        -- Lấy 1 batch
        SELECT array_agg(id) INTO v_ids
        FROM (
            SELECT id
            FROM temp_reprocess_ids
            LIMIT p_batch_size
        ) sub;

        EXIT WHEN v_ids IS NULL; -- không còn gì để process

        BEGIN
            -- UPDATE
            UPDATE transactions
            SET status = 'REPROCESSED'
            WHERE id = ANY(v_ids);

            -- DELETE khỏi temp table (đánh dấu đã xử lý)
            DELETE FROM temp_reprocess_ids
            WHERE id = ANY(v_ids);

        EXCEPTION WHEN OTHERS THEN
            RAISE NOTICE 'Error in batch: %', SQLERRM;
            RAISE; -- re-raise → outer transaction rollback
        END;
    END LOOP;

    DROP TABLE IF EXISTS temp_reprocess_ids;
END;
$$;
```

Rollback behavior:

- Lỗi trong inner `BEGIN/EXCEPTION` → `RAISE` lại lên outer transaction.
- Outer transaction rollback → tất cả chunks trong **lần gọi procedure đó** bị rollback.
- Các chunks trong **lần gọi trước đã committed** thì không bị ảnh hưởng.

### 5.3 JPA EntityManager Cache Management

Vấn đề: JPA 1st-level cache (`EntityManager`) giữ các entities đã load trong memory. Nếu process 1M rows trong một transaction/job dài, có thể gây `OutOfMemoryError`.

```java
// Giải pháp: clear cache mỗi N pages
int pageNumber = 0;
Page<Transaction> page;

Do {
    if (pageNumber % 10 == 0) {
        entityManager.clear(); // xóa 1st-level cache
        // Lưu ý: sau clear(), entities đã fetch trước đó bị detach
        // Chỉ gọi khi không còn reference tới các entity đó
    }

    page = repo.findPage(PageRequest.of(pageNumber++, batchSize));
    processBatchData(page.getContent());

} while (page.hasNext());
```

Khi nào cần `clear()`:

```text
Không cần: batch size nhỏ (<1000), tổng records ít (<100K)
Cần:       batch size lớn, tổng records nhiều (>100K), long-running job
```

### 5.4 Parallel Processing với Isolation

Dùng khi nhiều partition/date có thể chạy độc lập. Mỗi partition chạy trên 1 `CompletableFuture` trong fixed thread pool.

```java
// Mỗi date partition được migrate trên 1 CompletableFuture
// Thread pool size = 5 để tránh overload DB
ExecutorService executor = Executors.newFixedThreadPool(5);

List<CompletableFuture<Void>> futures = datePartitions.stream()
    .map(partition -> CompletableFuture.runAsync(
        () -> migratePartition(partition),  // isolated per partition
        executor
    ))
    .collect(toList());

CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
// Lỗi ở partition A không nhất thiết affect partition B nếu handle exception đúng
```

Isolation benefit: nếu partition `2024-01-15` fail, các partition khác vẫn tiếp tục. Chỉ cần rerun partition bị fail.

---

## 6. ShedLock — Tránh Duplicate Job Runs

Trong môi trường nhiều pod, `@Scheduled` sẽ chạy trên **tất cả pods cùng lúc**. Nếu cùng job chạy song song, có thể gây duplicate work, race condition hoặc data corruption.

### Config lock provider

```java
// ShedLock.java
@Configuration
@EnableSchedulerLock(defaultLockAtMostFor = "10m")
public class ShedLock {

    @Bean
    public LockProvider lockProvider(DataSource dataSource) {
        // Lock state lưu vào DB table shedlock
        return new JdbcTemplateLockProvider(
            JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(dataSource))
                .withTimeZone(TimeZone.getTimeZone("UTC"))
                .build()
        );
    }
}
```

### Dùng trên scheduled job

```java
// CacheCleanUpScheduler.java
@Scheduled(cron = "0 0 19 * * *") // mỗi ngày lúc 19:00 UTC
@SchedulerLock(
    name = "CacheCleanUpScheduler",
    lockAtMostFor = "12h", // tự release sau 12h, kể cả pod crash
    lockAtLeastFor = "1h"  // giữ lock ít nhất 1h, tránh pod khác re-run ngay
)
public void scheduledTask() {
    // Chỉ 1 pod chạy tại 1 thời điểm
}
```

### ShedLock table

```sql
-- shedlock table (auto-created hoặc tự tạo)
CREATE TABLE shedlock (
    name       VARCHAR(64)  PRIMARY KEY,
    lock_until TIMESTAMP    NOT NULL, -- tự release sau lockAtMostFor
    locked_at  TIMESTAMP    NOT NULL,
    locked_by  VARCHAR(255) NOT NULL  -- pod hostname
);
```

### Flow

```text
Pod A cron fires:
INSERT INTO shedlock ... WHERE name = 'CacheCleanUpScheduler'
→ SUCCESS → Pod A chạy job ✓

Pod B cron fires:
INSERT INTO shedlock ... (row đã exist)
→ FAIL → Pod B skip, không chạy ✕
```

### `lockAtMostFor` vs `lockAtLeastFor`

```text
lockAtMostFor = "12h"
→ Nếu pod crash giữa chừng, không tự release lock
→ Sau 12h, lock tự hết hạn, pod khác có thể chạy
→ Phòng deadlock lock mãi mãi

lockAtLeastFor = "1h"
→ Dù job chạy xong rất nhanh, vẫn giữ lock thêm
→ Tránh pod B immediately re-run sau khi pod A xong
```

---

## 7. Tóm Tắt — Mental Model

```text
                         BATCH JOB ARCHITECTURE
                         ======================

READ                         PROCESS                         WRITE
----                         -------                         -----
┌───────────────┐ batch      ┌───────────────┐              ┌───────────────┐
│ Kafka Listener│──────────→ │ Map/Filter/   │────────────→ │ PostgreSQL    │
│ (2000/poll)   │            │ Transform     │              │ COPY (bulk)   │
└───────────────┘            │ OdsManager    │              │ fastest!      │
                             └───────────────┘              └───────────────┘

┌───────────────┐ page       ┌───────────────┐              ┌───────────────┐
│ JPA Page Query│──────────→ │ Map errors →  │────────────→ │ Kafka Publish │
│ (offset)      │ (N,size)   │ events        │              │ (parallel)    │
└───────────────┘            └───────────────┘              └───────────────┘

┌───────────────┐ cursor     ┌───────────────┐              ┌───────────────┐
│ Keyset Cursor │──────────→ │ Delete stale  │────────────→ │ DB Delete     │
│ Query         │ (id,date)  │ cache         │              │ (bulk)        │
└───────────────┘            └───────────────┘              └───────────────┘

ERROR HANDLING CHAIN:
---------------------
Kafka error → retry x10 (ExponentialBackOff)
            → retry topic (individual processing)
            → transaction_errors table
            → manual reprocess (Actuator)

DUPLICATE JOB PREVENTION:
-------------------------
@Scheduled + ShedLock → only 1 pod runs job at a time
Guava Cache key       → same pod does not start 2nd run while 1st ongoing
```

---

## 8. Quick Reference — Kỹ thuật chọn theo use case

| Use case | Kỹ thuật | Lý do |
|---|---|---|
| Insert hàng triệu rows | PostgreSQL COPY | Nhanh nhất, bypass SQL parser từng row |
| Insert vừa phải với Hibernate | `batch_size: 200` + `order_inserts: true` | Gom INSERT thành batch |
| Đọc bảng lớn theo pages | Keyset/cursor pagination | Tránh `OFFSET` O(n²) |
| Đọc bảng nhỏ/vừa theo pages | Offset pagination / Spring Data Page | Simple, đủ dùng |
| Xử lý lỗi Kafka | 3-tier dead-letter chain | Retry → DLQ → manual reprocess |
| Job không chạy duplicate | ShedLock | DB-level distributed lock |
| Memory khi long batch | `entityManager.clear()` mỗi N pages | Flush JPA 1st-level cache |
| Parallel partitioned job | `CompletableFuture` + fixed thread pool | Isolation per partition |
| Retry topic | chunk nhỏ 10–50 | Dễ isolate lỗi |
| Main Kafka ingest | `max.poll.records` 1000–2000 | Throughput tốt |

---

## 9. Cheat Sheet siêu nhanh

```text
Batch job = read chunk → process chunk → write chunk
Chunk size nhỏ = an toàn hơn, chậm hơn
Chunk size lớn = nhanh hơn, nhưng memory/lỗi nặng hơn

Kafka batch:
@KafkaListener(batch = "true", max.poll.records=2000)
acknowledge() chỉ sau khi xử lý thành công

PostgreSQL COPY:
Dùng cho pure bulk insert, nhanh hơn JDBC batch nhiều

Offset pagination:
Dễ viết, nhưng page càng sau càng chậm
Không hợp bảng rất lớn

Keyset pagination:
Giữ cursor cuối cùng: (lastId, lastDate)
WHERE (id, date) > (:lastId, :lastDate)
Nhanh ổn định nếu có composite index

EntityManager.clear():
Dùng trong long-running JPA batch để tránh memory leak/OOM

ShedLock:
@Scheduled chạy trên nhiều pod → cần distributed lock
lockAtMostFor = tránh lock chết
lockAtLeastFor = tránh re-run quá nhanh

Kafka error handling:
Retry vài lần → retry topic → process từng record → save transaction_errors → manual reprocess
```

