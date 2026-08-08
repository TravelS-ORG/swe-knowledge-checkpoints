# Utilities & Patterns trong `ms_fc_workbench`

> Học từ source thực tế: `Stopwatch`, Scheduler + ShedLock, Bulk Redis ops, `CompletableFuture`, Kafka event metadata, `LazyLogUtil`.

---

# 1. Stopwatch (Guava) — Đo thời gian thực thi

## Dùng gì?

```java
import com.google.common.base.Stopwatch;
```

Không nên dùng trực tiếp `System.currentTimeMillis()` cho logging duration vì raw, dài dòng, dễ quên stop, output là `long` khó đọc.

Dùng Guava `Stopwatch` vì:

- code sạch hơn;
- tự format unit như `ms`, `s`, `min`;
- thread-safe enough cho pattern đo trong method;
- đọc log production dễ hơn.

## Pattern trong codebase

### Ví dụ 1: đo thời gian publish Kafka events

```java
// KafkaTransactionProducer.java
public int publishEventsWithException(List<...> records, String topic) {
    Stopwatch timer = Stopwatch.createStarted();    // bắt đầu đếm

    var futures = records.stream()
        .map(r -> sendAndHandleRecord(r, topic, false))
        .toList();

    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

    int successCount = (int) futures.stream()
        .filter(f -> !f.isCompletedExceptionally())
        .count();

    log.info("produceEvent topic={} size={}, success={}, time={}",
        topic, records.size(), successCount, timer.stop());    // stop() = elapsed time

    return successCount;
}
```

Ý nghĩa: khi batch gửi Kafka xong, log được số record gửi, số thành công, và tổng thời gian.

### Ví dụ 2: đo thời gian save cache vào Redis

```java
// CustomerTransactionDateServiceImpl.java
public void saveCustomerTransactionDatesInCache(
        List<String> customerIds,
        List<LocalDate> dates
) {
    Stopwatch timer = Stopwatch.createStarted();

    redisClusterCommandHelper.bulkZadd(...);

    LazyLogUtil.info(log, "saveCustomerTransactionDatesInCache size={}, time={}",
        customerIds.size(), timer.stop());    // tự in "123 ms" hoặc "1.23 s"
}
```

### Ví dụ 3: đo thời gian bulk insert PostgreSQL COPY

```java
// TransactionCustomRepositoryImpl.java — đo thời gian bulkInsert PostgreSQL COPY
public <T> void bulkInsert(List<T> values) {
    Stopwatch timer = Stopwatch.createStarted();

    // ... CopyManager.copyIn(sql, csv) ...

    log.info("Wrote size={} inserts in total={}", inserted, timer.stop());
}
```

## Stopwatch vs `System.currentTimeMillis()`

```java
// ❌ Manual: verbose, dễ quên stop, output là long
long start = System.currentTimeMillis();
doWork();
log.info("took {}ms", System.currentTimeMillis() - start);

// ✅ Stopwatch: clean, auto-format unit
Stopwatch timer = Stopwatch.createStarted();
doWork();
log.info("took {}", timer.stop());    // output: "123 ms", "1.234 s", "2 min"
```

## Các method hay dùng

```java
Stopwatch timer = Stopwatch.createStarted();   // tạo và start luôn
Stopwatch timer = Stopwatch.createUnstarted(); // tạo, chưa start

timer.stop();                                  // dừng + trả về elapsed time qua toString()
timer.elapsed();                               // lấy Duration (Java 8+)
timer.elapsed(TimeUnit.MILLISECONDS);          // lấy số ms
timer.reset();                                 // reset về 0
timer.isRunning();                             // đang chạy không?
```

**Rule nhớ nhanh:** dùng `Stopwatch` khi muốn log performance cho batch job, Redis/Kafka/database operation, hoặc đoạn code có nguy cơ chậm.

---

# 2. Scheduler + ShedLock — Job định kỳ trong môi trường multi-pod

## Vấn đề: `@Scheduled` chạy trên tất cả pods

Trong Kubernetes / multi-pod deployment, mỗi pod đều có cùng code. Nếu có scheduler:

```text
Pod A (10:00 UTC): @Scheduled fires → xóa cache partition
Pod B (10:00 UTC): @Scheduled fires → xóa cache partition CÙNG LÚC
Pod C (10:00 UTC): @Scheduled fires → xóa cache partition CÙNG LÚC
→ duplicate work, race condition, data corruption
```

## Giải pháp: ShedLock

ShedLock dùng DB table làm distributed lock.

Chỉ 1 pod “giành được” lock → chỉ 1 pod chạy job. Các pod còn lại skip.

## Cấu hình lock provider

```java
// ShedLock.java — cấu hình lock provider
@Configuration
@EnableSchedulerLock(defaultLockAtMostFor = "10m")
public class ShedLock {

    @Bean
    public LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(
            JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(dataSource))
                .withTimeZone(TimeZone.getTimeZone("UTC")) // timezone quan trọng!
                .build()
        );
    }
}
```

## Dùng ShedLock trên `@Scheduled`

```java
// CacheCleanUpScheduler.java — dùng ShedLock trên @Scheduled
@Scheduled(cron = "${app.scheduler.cacheCleanUp.cron}")
@SchedulerLock(
    name = "CacheCleanUpScheduler",                              // tên lock trong DB
    lockAtMostFor = "${app.scheduler.cacheCleanUp.lockAtMostFor}", // "12h"
    lockAtLeastFor = "${app.scheduler.cacheCleanUp.lockAtLeastFor}" // "1h"
)
public void scheduledTask() {
    try {
        Stopwatch timer = Stopwatch.createStarted();
        var oldestPartition = transactionService.findOldestPartition();

        log.info("deleting cache in partition={}", oldestPartition);

        // Keyset pagination loop
        var lastCursor = getAndDelete(oldestPartition, Optional.empty());
        while (lastCursor.isPresent()) {
            lastCursor = getAndDelete(oldestPartition, lastCursor);
        }

        log.info("completed deleting cache in partition={}, time={}",
            oldestPartition, timer.stop());
    } catch (Exception e) {
        log.error("Error when scheduling CacheCleanUpScheduler, err={}", e.getMessage());
        // catch tất cả exception để không làm sập scheduler thread
    }
}
```

## `application.yml`

```yaml
app:
  scheduler:
    cacheCleanUp:
      cron: "0 0 19 * * *"   # mỗi ngày 19:00 UTC
      lockAtMostFor: "12h"   # tự release lock sau 12h, phòng pod crash
      lockAtLeastFor: "1h"   # giữ lock ít nhất 1h, tránh re-run ngay
```

## ShedLock hoạt động thế nào?

ShedLock tạo một table để lưu trạng thái lock:

```sql
-- shedlock table tự tạo
CREATE TABLE shedlock (
    name        VARCHAR(64)  PRIMARY KEY, -- "CacheCleanUpScheduler"
    lock_until  TIMESTAMP    NOT NULL,    -- thời điểm lock hết hạn
    locked_at   TIMESTAMP    NOT NULL,    -- khi nào lock được tạo
    locked_by   VARCHAR(255) NOT NULL     -- hostname của pod đang giữ lock
);
```

Luồng hoạt động:

```text
Pod A fires:
INSERT INTO shedlock(name, lock_until, locked_by)
VALUES ('CacheCleanUpScheduler', NOW() + 12h, 'pod-a')
→ SUCCESS → Pod A chạy job ✓

Pod B fires:
INSERT INTO shedlock ... (name = 'CacheCleanUpScheduler' đã tồn tại)
→ CONFLICT → Pod B skip ✗

12h sau hoặc job xong:
lock_until quá hạn
→ Pod tiếp theo INSERT/UPDATE thành công → chạy job
```

## `lockAtMostFor` vs `lockAtLeastFor`

```text
lockAtMostFor = "12h":
→ Nếu pod crash giữa chừng, không tự release lock
→ Sau 12h, lock tự hết hạn → pod khác có thể chạy
→ Phòng deadlock / lock mãi mãi

lockAtLeastFor = "1h":
→ Dù job chạy xong rất nhanh, ví dụ 1 phút
→ Vẫn giữ lock thêm 1h
→ Tránh pod B immediately re-run sau khi pod A xong
```

**Rule nhớ nhanh:** trong multi-pod, `@Scheduled` gần như luôn cần distributed lock nếu job không được phép chạy trùng.

---

# 3. Bulk Operations — Redis & PostgreSQL

## 3A. `bulkZadd` — Batch write vào Redis Sorted Set

Redis Sorted Set dùng để lưu transaction dates của customer:

```text
Key:   "txn_dates:CUST-001"
Score: 19723      (epoch day — dùng làm sort key)
Value: "19723"    (cùng giá trị, để có thể range query theo date)
```

Dùng Sorted Set vì có thể query theo range date nhanh.

## Service build arguments rồi gọi bulk command

```java
// CustomerTransactionDateServiceImpl.java
public void saveCustomerTransactionDatesInCache(
        List<String> customerIds,
        List<LocalDate> dates
) {
    Stopwatch timer = Stopwatch.createStarted();

    // Build args cho từng (customerId, date) pair
    List<ZAddArgs> args = IntStream.range(0, customerIds.size())
        .mapToObj(index -> new RedisClusterCommandHelper.ZAddArgs(
            cacheNamePrefix.concat(customerIds.get(index)),        // key: "txn_dates:CUST-001"
            String.valueOf(dates.get(index).toEpochDay()),         // value: "19723"
            dates.get(index).toEpochDay()                          // score: 19723, dùng cho range
        ))
        .collect(Collectors.toList());

    redisClusterCommandHelper.bulkZadd(args);

    LazyLogUtil.info(log, "saveCustomerTransactionDatesInCache size={}, time={}",
        customerIds.size(), timer.stop());
}
```

## Helper thực thi Redis pipeline

```java
// RedisClusterCommandHelperImpl.java — thực thi bulk command
public void bulkZadd(List<ZAddArgs> args) {
    executeWithConnection("saveCustomerTransactionDates", conn -> {
        try {
            conn.setAutoFlushCommands(false); // TẮT auto-flush để gom command

            List<CompletableFuture<Long>> commands = new ArrayList<>();
            for (ZAddArgs arg : args) {
                // Gửi command vào pipeline, chưa flush ra network
                commands.add(conn.async()
                    .zadd(arg.key(), arg.score(), arg.value())
                    .toCompletableFuture());
            }

            conn.flushCommands(); // GỬI tất cả cùng lúc, 1 round-trip

            // Chờ tất cả responses
            CompletableFuture.allOf(commands.toArray(new CompletableFuture[0])).join();
        } finally {
            conn.setAutoFlushCommands(true); // BẬT lại auto-flush
        }

        return Optional.empty();
    });
}
```

## Tại sao `setAutoFlushCommands(false)`?

```text
Không dùng pipeline (autoFlush=true):
  zadd key1 ... → round-trip 1 → response 1
  zadd key2 ... → round-trip 2 → response 2
  zadd key3 ... → round-trip 3 → response 3
  → N round-trips, N * network latency

Dùng pipeline (autoFlush=false → flushCommands()):
  zadd key1 ... ┐
  zadd key2 ... ├─ gom vào buffer
  zadd key3 ... ┘
  flushCommands() → 1 round-trip → 3 responses
  → 1 round-trip, N * latency giảm còn ~1 * latency
```

**Ý nghĩa enterprise:** batch Redis operations không chỉ nhanh hơn, mà còn giảm tải network và giảm latency spike.

---

## 3B. `bulkZrems` — Batch delete khỏi Redis Sorted Set

Khi xóa transaction date khỏi cache, code cần extract ra các cặp `(customerId, epochDate)` từ transaction.

### Extract customer/date pairs từ transaction

```java
// CacheCleanUpScheduler.java — extract (customerId, epochDate) từ transaction
private List<Pair<String, String>> extractCustomerDates(TransactionsEntity tx) {
    List<Pair<String, String>> result = new ArrayList<>();
    String epochDate = String.valueOf(tx.getEffectiveDateTime().toLocalDate().toEpochDay());

    // 3 loại party: remitter, beneficiary, executing
    if (StringUtils.isNotBlank(tx.getRemitterPartyId())) {
        result.add(Pair.of(tx.getRemitterPartyId(), epochDate));
    }
    if (StringUtils.isNotBlank(tx.getBeneficiaryPartyId())) {
        result.add(Pair.of(tx.getBeneficiaryPartyId(), epochDate));
    }
    if (StringUtils.isNotBlank(tx.getExecutingPartyId())) {
        result.add(Pair.of(tx.getExecutingPartyId(), epochDate));
    }

    return result;
}

// Sau đó gọi deleteCustomerTransactionDatesInCache
customerTransactionDateService.deleteCustomerTransactionDatesInCache(customerDates);
```

Một transaction có thể liên quan nhiều customer/party, nên phải xóa cache cho từng party liên quan.

### Service map sang cache key + epochDate

```java
// CustomerTransactionDateServiceImpl.java
public void deleteCustomerTransactionDatesInCache(List<Pair<String, String>> customerDates) {
    Stopwatch timer = Stopwatch.createStarted();

    // Map sang (cacheKey, epochDate) → gọi bulkZrems
    redisClusterCommandHelper.bulkZrems(
        customerDates.stream()
            .map(pair -> Pair.of(
                getCustomerDateCacheKey(pair.getLeft()), // "txn_dates:CUST-001"
                pair.getRight()                          // "19723"
            ))
            .toList()
    );

    LazyLogUtil.info(log, "deleteCustomerTransactionDatesInCache size={}, time={}",
        customerDates.size(), timer.stop());
}
```

### Helper `bulkZrems` — cùng pattern với `bulkZadd`

```java
// RedisClusterCommandHelperImpl.java — cùng pattern với bulkZadd
public void bulkZrems(List<Pair<String, String>> kv) {
    executeWithConnection("bulkZrems", conn -> {
        try {
            conn.setAutoFlushCommands(false);
            List<CompletableFuture<Long>> commands = new ArrayList<>();

            for (var pair : kv) {
                commands.add(conn.async()
                    .zrem(pair.getLeft(), pair.getRight())
                    .toCompletableFuture());
            }

            conn.flushCommands();
            CompletableFuture.allOf(commands.toArray(new CompletableFuture[0])).join();
        } finally {
            conn.setAutoFlushCommands(true); // luôn restore trong finally
        }

        return Optional.empty();
    });
}
```

## Connection Pool Pattern — `executeWithConnection`

```java
// Mượn connection từ pool, tự trả về sau khi xong
public <T> T executeWithConnection(
        String operationName,
        Function<StatefulRedisClusterConnection<String, String>, T> operation
) {
    try (var conn = redisConnectionPool.borrowObject()) { // try-with-resources
        return operation.apply(conn);                     // execute lambda
    } catch (Exception e) {
        log.error("Error executing operation={}, ex={}", operationName, e.getMessage());
        throw new ServiceException("Error executing " + operationName, e);
    }
    // conn tự trả về pool khi ra khỏi try block
}
```

**Rule nhớ nhanh:** bulk Redis write/delete nên đi qua pipeline + connection pool + `finally` restore config.

---

# 4. `CompletableFuture` — Xử lý Async Parallel

## Pattern 1: Fire all, wait all, count success

Dùng trong `KafkaTransactionProducer`: mỗi record gửi Kafka async, nhận `future`, sau đó chờ tất cả xong rồi đếm success.

```java
public int publishEventsWithException(List<KeyValue<...>> records, String topic) {
    Stopwatch timer = Stopwatch.createStarted();

    // 1. Fire all — mỗi record gửi Kafka async, nhận future
    var futures = records.stream()
        .map(record -> sendAndHandleRecord(record, topic, false))
        .toList();

    // 2. Wait all — block đến khi tất cả futures done
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

    // 3. Count success — filter futures không có exception
    int successCount = (int) futures.stream()
        .filter(f -> !f.isCompletedExceptionally())
        .count();

    log.info("size={}, success={}, time={}", records.size(), successCount, timer.stop());
    return successCount;
}
```

Ý nghĩa:

- không gửi từng record theo kiểu tuần tự;
- tận dụng async Kafka producer;
- cuối batch vẫn biết bao nhiêu record thành công;
- log được tổng thời gian batch.

## `sendAndHandleRecord` — dùng `handle()` thay vì chỉ `thenApply()` hoặc `exceptionally()`

```java
public CompletableFuture<SendResult<..., ...>> sendAndHandleRecord(
        KeyValue<..., ?> transactionRecord,
        String topic,
        boolean handleError
) {
    OdsTransactionEventWithException event = kafkaTopicMapper
        .mapTransactionEventWithException(transactionRecord.getValue());

    return transactionTemplate.send(topic, transactionRecord.getKey(), event)
        .handle((result, ex) -> {        // handle() nhận cả result lẫn exception
            if (ex == null) {
                // SUCCESS path
                log.info("Event sent topic={} txId={}", topic,
                    event.getData().getTransactionId());
                return result;
            }

            // FAILURE path
            LazyLogUtil.error(log, "Exception sending to topic:{}, txId:{}, ex:",
                topic, event.getData().getTransactionId(), ex);

            if (!handleError) {
                // Rethrow → future sẽ complete exceptionally
                throw new ServiceException("Error when send record to kafka", ex);
            }

            // Absorb error → save to DB error table
            transactionService.saveTransactionError(List.of(event), ex);
            return result; // future complete normally, không throw
        });
}
```

## `handle()` vs `thenApply()` vs `exceptionally()`

```java
// thenApply: chỉ chạy khi success, bỏ qua exception
future.thenApply(result -> transform(result));

// exceptionally: chỉ handle exception, pass-through khi success
future.exceptionally(ex -> fallback());

// handle: chạy trong CẢ 2 trường hợp
// result != null nếu success, ex != null nếu failed
future.handle((result, ex) -> {
    if (ex != null) { /* handle error */ }
    else { /* handle success */ }
    return something;
});
```

**Khi nào dùng `handle()`?** Khi business cần log success/failure chung một chỗ, hoặc cần quyết định “throw tiếp” hay “absorb lỗi và lưu error table”.

## Pattern 2: Fixed thread pool, parallel partitions

```java
// Mỗi date partition chạy trên 1 CompletableFuture trong pool 5 threads
ExecutorService executorService = Executors.newFixedThreadPool(5);

List<CompletableFuture<Void>> futures = datePartitions.stream()
    .map(partition -> CompletableFuture.runAsync(
        () -> migratePartition(partition),    // Runnable, không return value
        executorService                       // custom executor (không dùng ForkJoinPool)
    ))
    .collect(toList());

CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
```

### Tại sao dùng fixed thread pool thay vì default ForkJoinPool?

```text
ForkJoinPool.commonPool() (default):
- Shared toàn JVM
- CPU-bound tasks (size = nCPU - 1)
- Không nên dùng cho I/O tasks (blocking)

Executors.newFixedThreadPool(5):
- Isolated, không share với tasks khác
- I/O-bound: 5 threads block trên DB query cùng lúc
- Kiểm soát được concurrency (không bị spike lên N partitions threads)
```

## Pattern 3: Redis pipeline async (RedisClusterCommandHelperImpl)

```java
public void bulkZadd(List<ZAddArgs> args) {
    executeWithConnection("...", conn -> {
        try {
            conn.setAutoFlushCommands(false);

            // Fire tất cả commands → nhận futures (chưa có response)
            List<CompletableFuture<Long>> commands = args.stream()
                .map(arg -> conn.async()
                    .zadd(arg.key(), arg.score(), arg.value())
                    .toCompletableFuture())
                .collect(toList());

            conn.flushCommands();  // send tất cả qua network

            // Block wait all responses
            CompletableFuture.allOf(commands.toArray(new CompletableFuture[]{})).join();

        } finally {
            conn.setAutoFlushCommands(true);   // LUÔN restore trong finally
        }
        return Optional.empty();
    });
}
```

---

# 5. Kafka Event Metadata — ConsumerRecord

## ConsumerRecord chứa gì?

```text
Kafka message = Key + Value + Metadata
                         |
                         ├── topic: "fc-workbench-ods-events"
                         ├── partition: 3          (0-based partition number)
                         ├── offset: 12345         (position trong partition)
                         ├── timestamp: 1704067200 (epoch ms khi message được produce)
                         ├── timestampType: CREATE_TIME hoặc LOG_APPEND_TIME
                         └── headers: [key=value, ...]
```

## KafkaTopicMapper.java — Extract toàn bộ metadata

```java
public KeyValue<OdsTransactionEventKey, TransactionEvent> mapTransactionRecord(
        ConsumerRecord<OdsTransactionEventKey, OdsTransactionEvent> consumerRecord) {

    // Build ExceptionHandler với metadata gốc
    // → dùng khi message fail, cần biết nó đến từ đâu để debug/retry
    ExceptionHandler exceptionHandler = new ExceptionHandler();
    exceptionHandler.setType(getTypeByTopicName(consumerRecord.topic()));
    exceptionHandler.setOriginalTopic(consumerRecord.topic());              // topic gốc
    exceptionHandler.setOriginalOffset(consumerRecord.offset());            // offset gốc
    exceptionHandler.setOriginalPartition(consumerRecord.partition());      // partition gốc
    exceptionHandler.setOriginalTimestamp(consumerRecord.timestamp());      // timestamp gốc
    exceptionHandler.setOriginalCorrelationId(
        consumerRecord.value().getMetadata().getCorrelationId());           // business correlation ID
    exceptionHandler.setOriginalTimestampType(
        consumerRecord.timestampType().toString());                         // "CREATE_TIME"

    // Wrap vào TransactionEvent record (immutable)
    TransactionEvent transactionEvent = new TransactionEvent(
        consumerRecord.topic(),
        consumerRecord.partition(),
        consumerRecord.offset(),
        consumerRecord.timestamp(),
        consumerRecord.timestampType(),
        consumerRecord.value().getMetadata(),   // business metadata (correlationId, etc.)
        exceptionHandler,                       // error tracking metadata
        consumerRecord.value().getData()        // actual transaction data
    );

    return new DefaultKeyValue<>(consumerRecord.key(), transactionEvent);
}
```

## TransactionEvent — Java Record (immutable wrapper)

```java
// TransactionEvent.java
public record TransactionEvent(
    String topic,                       // "fc-workbench-ods-events"
    int partition,                      // 3
    long offset,                        // 12345
    long timestamp,                     // epoch ms
    TimestampType timestampType,        // CREATE_TIME
    Metadata metadata,                  // business metadata (correlationId, source system, ...)
    ExceptionHandler exceptionHandler,  // error tracking (nếu message fail)
    OdsTransactionEventData data        // actual business payload
) {}
```

## Event Routing — getTypeByTopicName

```java
// Kafka event đến từ 2 topics → xử lý khác nhau
private Type getTypeByTopicName(String topicName) {
    if (StringUtils.equalsIgnoreCase(topicName, eventTopic)) {
        return Type.CACHE;    // → chỉ update Redis cache
    } else if (StringUtils.equalsIgnoreCase(topicName, dbEventTopic)) {
        return Type.ODS;      // → persist vào DB qua PostgreSQL COPY
    }
    return null;
}
```

```yaml
# application.yml
nabserv:
  kafka:
    consumer:
      topic: "fc-workbench-ods-events"      # Type.CACHE
      topic-db: "fc-workbench-db-events"    # Type.ODS
```

## Tại sao lưu metadata vào ExceptionHandler?

```text
Message đến từ topic "fc-workbench-ods-events", partition=3, offset=12345

→ Processing fail

→ Forward sang retry topic (không còn original ConsumerRecord)

Lúc này làm sao biết message đó từ đâu? → ExceptionHandler lưu sẵn:
    originalTopic = "fc-workbench-ods-events"
    originalPartition = 3
    originalOffset = 12345

→ Có thể trace, reprocess, debug chính xác message gốc
```

## mapTransactionRecordAndThrowable — Enrich với exception info

```java
// Khi Kafka listener catch exception, thêm stack trace vào ExceptionHandler
public KeyValue<...> mapTransactionRecordAndThrowable(
        ConsumerRecord<...> consumerRecord, Throwable exception) {

    // 1. Map metadata bình thường
    KeyValue<...> transactionRecord = mapTransactionRecord(consumerRecord);

    // 2. Enrich ExceptionHandler với exception details
    ExceptionHandler exceptionHandler = transactionRecord.getValue().exceptionHandler();
    exceptionHandler.setExceptionClass(exception.getClass().getSimpleName());   // "NullPointerException"
    exceptionHandler.setExceptionStacktrace(Arrays.toString(exception.getStackTrace()));

    return transactionRecord;
}
```

---

# 6. LazyLogUtil — Lazy Log Evaluation

## Vấn đề với logging thông thường

```java
// ❌ String.format() hoặc toString() LUÔN được gọi, dù log level là INFO tắt TRACE
log.trace("Event: {}", objectMapper.writeValueAsString(bigObject)); // serialization xảy ra dù TRACE tắt

// ✅ SLF4J standard — {} placeholder chỉ được resolve khi log level enabled
log.info("size={}", list.size()); // list.size() luôn gọi (rẻ, OK)
```

## LazyLogUtil trong codebase

```java
// LazyLogUtil.info — wrap trong Supplier, chỉ evaluate khi log level bật
LazyLogUtil.info(log, "saveCustomerTransactionDatesInCache size={}, time={}",
    customerIds.size(), timer.stop());

LazyLogUtil.error(log, "Exception when sending message to topic:{}, txId:{}, ex:",
    topic, transaction.getTransactionId(), ex);
```

## Khi nào dùng LazyLogUtil vs log trực tiếp?

```text
log.info(msg, arg):     arg evaluated ngay → dùng khi arg rẻ (size(), id)
LazyLogUtil.info(...):  dùng khi arg đắt (serialize object, query DB, timer.stop())
```

---

# 7. filterByValidTransactionDate — Business Filter Pattern

```java
// CustomerTransactionDateServiceImpl.java
public Pair<List<...>, List<...>> filterByValidTransactionDate(List<KeyValue<...>> events) {
    LocalDate endDate = LocalDate.now();
    LocalDate startDate = endDate.minusYears(applicationConfig.getCacheSizeInYears()); // e.g. 3 years

    List<...> validTransactionDates = new ArrayList<>();
    List<...> invalidTransactionDates = new ArrayList<>();

    events.forEach(e ->
        extractTransactionLocalDate(e).ifPresentOrElse(
            transactionDate -> {
                if (isWithinRange(startDate, endDate, transactionDate)) {
                    validTransactionDates.add(e);    // trong [now-3yr, now]
                } else {
                    invalidTransactionDates.add(e);  // quá cũ hoặc tương lai
                }
            },
            () -> invalidTransactionDates.add(e)     // không parse được date
        )
    );

    return Pair.of(validTransactionDates, invalidTransactionDates);
    // Caller quyết định làm gì với valid vs invalid
}

// Safe chaining với Optional (không NullPointerException)
private Optional<LocalDate> extractTransactionLocalDate(KeyValue<...> event) {
    return Optional.ofNullable(event)
        .map(KeyValue::getValue)                       // TransactionEvent
        .map(TransactionEvent::data)                    // OdsTransactionEventData
        .map(OdsTransactionEventData::getEffectiveDateTime) // CharSequence
        .map(CharSequence::toString)
        .map(date -> odsDateToOffsetDateTime(date, TIMEZONE_UTC))
        .map(OffsetDateTime::toLocalDate);
    // Nếu bất kỳ bước nào null → Optional.empty() → không throw NPE
}
```

## Pattern Pair<List, List> cho partition result

```java
// Caller
var partition = customerTransactionDateService.filterByValidTransactionDate(events);
List<...> valid = partition.getLeft();    // process tiếp
List<...> invalid = partition.getRight(); // log, discard, hoặc DLQ
```

---

# 8. Tóm Tắt — Bảng Pattern Nhanh

| Pattern | Class | Dùng cho | Key API |
|---|---|---|---|
| Stopwatch | Guava `Stopwatch` | Đo elapsed time, in vào log | `createStarted()`, `timer.stop()` |
| Scheduler | `@Scheduled` | Cron job | `cron = "0 0 19 * * *"` |
| ShedLock | `@SchedulerLock` | Tránh duplicate job trên nhiều pod | `lockAtMostFor`, `lockAtLeastFor` |
| bulkZadd | Lettuce async | Batch write Redis Sorted Set | `setAutoFlushCommands(false)` → `flushCommands()` |
| bulkZrems | Lettuce async | Batch delete Redis Sorted Set | Cùng pipeline pattern |
| CompletableFuture allOf | JDK | Fire N async tasks, wait all | `allOf(...).join()` |
| CompletableFuture handle | JDK | Handle both success + error | `.handle((result, ex) -> ...)` |
| Fixed thread pool | Executors | Parallel I/O, isolate từ ForkJoinPool | `newFixedThreadPool(5)` |
| ConsumerRecord metadata | Kafka | Traceability khi message fail | `.topic()`, `.partition()`, `.offset()`, `.timestamp()` |
| ExceptionHandler | Custom | Lưu original metadata qua các topics | Carry metadata từ main → retry → DLQ |
| Optional chain | JDK | Safe navigation, tránh NPE | `.map().map().orElse()` |
| Pair<List, List> | Apache Commons | Partition result (valid/invalid) | `Pair.of(left, right)` |

```text
FLOW TỔNG QUAN:

ConsumerRecord (topic + partition + offset + timestamp)
        |
        v
KafkaTopicMapper.mapTransactionRecord()
TransactionEvent (record với full metadata)
        |
        ├── filterByValidTransactionDate() → valid / invalid
        |
        v (valid events)
saveCustomerTransactionDatesInCache()
        |
        ├── Stopwatch.createStarted()
        ├── bulkZadd(args)
        │   ├── setAutoFlushCommands(false)
        │   ├── for each → conn.async().zadd() → CompletableFuture
        │   ├── flushCommands() → 1 round-trip
        │   └── allOf().join()
        └── log "size=N, time=X ms"
```
