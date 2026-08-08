# Advanced Techniques trong `ms_fc_workbench` — Deep Notes

> Các kỹ thuật Java/Spring nâng cao thường gặp trong codebase: AOP Aspect, Reflection, custom annotation, Apache Commons CSV, JPA Criteria API dynamic query, Generics, Records, Kafka Error Handler, Reactive Health Indicator, LazyLogUtil, DateUtils timezone edge cases.

---

## 1. AOP — Aspect Oriented Programming với `@LogExecutionTime`

### Vấn đề: Đo thời gian ở nhiều method → code lặp

Nếu làm thủ công, mỗi method cần đo performance đều phải copy cùng một đoạn code:

```java
public void doSomething() {
    long start = System.currentTimeMillis();

    // business logic

    log.info("took {}ms", System.currentTimeMillis() - start);
}
```

Vấn đề:

- Code đo thời gian bị lặp ở nhiều nơi.
- Business logic bị trộn với logging/performance logic.
- Muốn bật/tắt logging phải sửa nhiều chỗ.

### Giải pháp: Custom annotation + Aspect

Ý tưởng:

```text
Method nào cần đo thời gian
        ↓
Gắn @LogExecutionTime
        ↓
Aspect tự intercept method đó
        ↓
Chạy code trước method → đo start time
Chạy method gốc
Chạy code sau method → log elapsed time
```

### Bước 1: Định nghĩa marker annotation

```java
// LogExecutionTime.java
@Retention(RetentionPolicy.RUNTIME)      // giữ annotation ở runtime để AOP đọc được
@Target(ElementType.METHOD)              // chỉ đặt trên method
public @interface LogExecutionTime {
}
```

Giải thích:

| Annotation | Ý nghĩa |
|---|---|
| `@Retention(RetentionPolicy.RUNTIME)` | Annotation còn tồn tại lúc runtime, Aspect có thể đọc được |
| `@Target(ElementType.METHOD)` | Chỉ được gắn trên method |
| `public @interface` | Tạo custom annotation |

### Bước 2: Aspect xử lý logic đo thời gian

```java
// LoggingTimeAspect.java
@Aspect
@Component
@Slf4j
@ConditionalOnProperty(
    name = "toggle.logging.1.enabled",
    havingValue = "true"
)
public class LoggingTimeAspect {

    @Around("@annotation(LogExecutionTime)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long startTime = System.currentTimeMillis();

        Object proceed = joinPoint.proceed();     // chạy method gốc

        long endTime = System.currentTimeMillis();
        log.info(
            "{} executed in {} ms",
            joinPoint.getSignature(),
            endTime - startTime
        );

        return proceed;
    }
}
```

### `@Around` mạnh nhất vì sao?

`@Around` cho phép control toàn bộ vòng đời method:

```text
before method
     ↓
joinPoint.proceed()  → chạy method gốc
     ↓
after method
```

Có thể:

- Chạy code trước `joinPoint.proceed()`.
- Chạy code sau `joinPoint.proceed()`.
- Không gọi `proceed()` để chặn method.
- Modify return value.
- Catch/wrap exception.

### `@ConditionalOnProperty` — bật/tắt Aspect bằng config

Aspect có thể bật/tắt bằng property:

```java
@ConditionalOnProperty(
    name = "toggle.logging.1.enabled",
    havingValue = "true"
)
```

```yaml
# application.yml
toggle:
  logging:
    1:
      enabled: false   # tắt aspect ở prod
```

Mental model:

```text
Property = true  → Spring tạo bean LoggingTimeAspect → Aspect chạy
Property = false → Spring không tạo bean          → Aspect không chạy
```

Use case thực tế:

- Dev/SIT: bật để debug performance.
- Prod: tắt để tránh overhead/log noise.

### Cách dùng

```java
@LogExecutionTime
public void processLargeFile() {
    // logic cần đo thời gian
}
```

---

## 2. Reflection — Generic `bulkInsert` đọc Entity metadata runtime

### Vấn đề

Nếu mỗi entity viết riêng SQL insert:

```text
TransactionsEntity → viết COPY transactions(...)
CustomerEntity     → viết COPY customers(...)
PaymentEntity      → viết COPY payments(...)
```

Sẽ bị lặp code rất nhiều.

Mục tiêu của `bulkInsert(List<T>)`:

```text
Một method dùng được cho nhiều entity khác nhau
Không cần viết SQL riêng cho từng entity
Tự đọc @Table, @Column, fields bằng reflection
Tự generate PostgreSQL COPY command
```

### Toàn bộ flow

```text
bulkInsert(List<TransactionsEntity>)
        ↓
extractEntityInfo(entityClass)
        ├─ reflection: đọc declared fields
        ├─ đọc @Column để lấy column name
        ├─ bỏ field static
        ├─ bỏ field có @Formula / @EmbeddedId / @SkipOnCopy
        ↓
EntityFieldsDescription(columns, fields)
        ↓
convertValuesToString(values, fields)
        ├─ reflection: đọc value từng field
        └─ tạo CSV string
        ↓
getTableName(entityClass)
        ├─ đọc @Entity
        └─ đọc @Table(schema, name)
        ↓
COPY schema.table(col1, col2, ...) FROM stdin CSV
```

---

## 2A. Đọc fields + filter annotation

```java
private static final List<Class<? extends Annotation>> excludedFieldAnnotations =
        List.of(Formula.class, EmbeddedId.class, SkipOnCopy.class);

private EntityFieldsDescription extractEntityInfo(Class<?> entityClass) {
    List<String> columns = new ArrayList<>();
    List<Field> fields = new ArrayList<>();

    Arrays.stream(entityClass.getDeclaredFields())
            .filter(field -> !Modifier.isStatic(field.getModifiers()))   // bỏ static field
            .forEach(field -> {
                boolean isExcluded = excludedFieldAnnotations.stream()
                        .noneMatch(field::isAnnotationPresent);

                if (isExcluded) {
                    String fieldName = field.getName();

                    // Đọc @Column(name = "...") hoặc convert camelCase → snake_case
                    String columnName = extractColumnName(
                            field.getAnnotation(Column.class),
                            fieldName
                    );

                    columns.add(columnName);
                    fields.add(field);
                }
            });

    return new EntityFieldsDescription(columns, fields);
}
```

Điểm học:

| Code | Ý nghĩa |
|---|---|
| `getDeclaredFields()` | Lấy toàn bộ fields declared trong class |
| `Modifier.isStatic()` | Check field static để bỏ qua |
| `isAnnotationPresent()` | Kiểm tra field có annotation nào đó không |
| `field.getAnnotation(Column.class)` | Đọc annotation `@Column` trên field |

---

## 2B. Custom marker annotation `@SkipOnCopy`

### Mục đích

Đánh dấu field **không đưa vào PostgreSQL COPY command**.

```java
// SkipOnCopy.java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface SkipOnCopy {
}
```

### Dùng trong entity

```java
@Entity
@Table(schema = "fc", name = "transactions")
public class TransactionsEntity {

    @Column(name = "transaction_id")
    private String transactionId;       // cột "transaction_id"

    private String remitterPartyId;     // auto convert thành "remitter_party_id"

    @SkipOnCopy
    private String computedField;       // bỏ qua, không insert
}
```

Mental model:

```text
Field bình thường           → đưa vào COPY
Field có @SkipOnCopy        → bỏ qua
Field có @Formula           → bỏ qua vì computed by DB/Hibernate
Field static                → bỏ qua vì không phải data column
```

---

## 2C. Đọc value từ field bằng reflection

```java
private <T> List<Object> getFieldValues(List<Field> fields, T entityValue) {
    List<Object> fieldValues = new ArrayList<>(fields.size());

    for (Field field : fields) {
        try {
            // Apache Commons FieldUtils.readField(field, obj, forceAccess=true)
            // đọc được cả private field mà không cần getter
            Object value = FieldUtils.readField(field, entityValue, true);
            fieldValues.add(value);
        } catch (IllegalAccessException e) {
            throw new ServiceException(
                    "Error while accessing field: " + field.getName(),
                    e
            );
        }
    }

    return fieldValues;
}
```

Điểm học:

```text
forceAccess = true → đọc được private field
Không cần gọi getter
Có thể dùng generic cho mọi entity type
```

Lưu ý: Reflection mạnh nhưng cần cẩn thận vì:

- Chậm hơn direct getter một chút.
- Nếu đổi field name/annotation sai có thể ảnh hưởng runtime.
- Nên dùng cho generic utility, không nên lạm dụng trong business logic thường ngày.

---

## 2D. `camelCase` → `snake_case` bằng regex

```java
// Pattern: tìm chữ HOA đứng sau chữ thường
private final Pattern camelCasePattern = Pattern.compile("(?<=[a-z])[A-Z]");

private String toLowerUnderscoreCase(String camelCaseText) {
    return camelCasePattern.matcher(camelCaseText)
            .replaceAll(match -> "_" + match.group())
            .toLowerCase();
}
```

Ví dụ:

```text
remitterPartyId                  → remitter_party_id
effectiveDateTime                → effective_date_time
workbenchTransactionIdRemitter   → workbench_transaction_id_remitter
```

Giải thích regex:

```text
(?<=[a-z])[A-Z]
```

| Phần | Ý nghĩa |
|---|---|
| `(?<=...)` | Positive lookbehind |
| `[a-z]` | Phía trước là chữ thường |
| `[A-Z]` | Match chữ hoa hiện tại |

Nó không match chữ hoa đầu tiên, nên `PartyId` sẽ thành `_Party_Id`, còn chữ đầu tiên của field không bị thêm `_`.

---

## 2E. Đọc `@Table` annotation — schema + name

```java
private String getTableName(Class<?> entityClass) {
    Table tableAnnotation = extractTableAnnotation(entityClass);
    return extractTablePath(tableAnnotation, entityClass.getSimpleName());
}

private Table extractTableAnnotation(Class<?> entityClass) {
    Table tableAnnotation = entityClass.getAnnotation(Table.class);
    Entity entityAnnotation = entityClass.getAnnotation(Entity.class);

    // Validate: phải là @Entity + @Table
    if (isNull(entityAnnotation)) {
        throw new UnsupportedOperationException(
                "Query can be generated for not Entities"
        );
    }

    if (isNull(tableAnnotation)) {
        throw new UnsupportedOperationException(
                entityClass.getSimpleName() + " not annotated with @Table"
        );
    }

    return tableAnnotation;
}

private String extractTablePath(Table tableAnnotation, String className) {
    var table = tableAnnotation.name();

    if (!StringUtils.hasText(table)) {
        table = toLowerUnderscoreCase(className);   // fallback: dùng class name
    }

    if (StringUtils.hasText(tableAnnotation.schema())) {
        return tableAnnotation.schema() + "." + table;   // ví dụ: fc.transactions
    }

    return table;
}
```

Điểm học: Đây là cách Hibernate/JPA cũng hoạt động bên trong — đọc annotation qua reflection để map object ↔ table.

---

## 3. CSV Generation — Apache Commons CSV

### Tạo CSV đúng chuẩn PostgreSQL COPY

```java
private <T> String convertValuesToString(List<T> values, List<Field> fields) {
    StringBuilder stringBuilder = new StringBuilder();

    // PostgreSQL CSV format: escape đúng chuẩn PostgreSQL COPY
    CSVFormat csvFormat = CSVFormat.POSTGRESQL_CSV.builder().build();

    try (final CSVPrinter printer = new CSVPrinter(stringBuilder, csvFormat)) {
        for (T entityValue : values) {
            printer.printRecord(getFieldValues(fields, entityValue));  // 1 row = 1 record
        }
        printer.flush();
    } catch (IOException e) {
        throw new ServiceException(e.getMessage(), e);
    }

    return stringBuilder.toString();
}
```

### Tại sao dùng `CSVFormat.POSTGRESQL_CSV` thay vì tự nối string?

Sai nếu tự nối thủ công:

```java
value1 + "," + value2
```

Vì nếu value chứa dấu phẩy, quote hoặc newline thì CSV sẽ hỏng:

```text
name = "Nguyen, An"        → có dấu phẩy
note = "line1\nline2"      → có xuống dòng
text = "He said \"hi\""   → có quote
```

`CSVFormat.POSTGRESQL_CSV` xử lý giúp:

- Escape dấu phẩy, quote, newline đúng chuẩn.
- Xử lý `null` đúng format PostgreSQL mong đợi.
- Match chính xác format mà PostgreSQL `COPY` cần.

---

## 4. JPA Criteria API — Dynamic Query Builder

### Vấn đề

Nếu build query bằng string:

```java
String sql = "SELECT * FROM transactions WHERE " + userInput;
```

Rủi ro:

- SQL injection.
- Khó compose nhiều điều kiện động.
- Không type-safe.
- Dễ sai logic khi điều kiện AND/OR phức tạp.

Giải pháp: dùng JPA Criteria API để build query type-safe theo runtime conditions.

---

## 4A. `SearchCriteria` — Model dùng records lồng nhau

```java
// SearchCriteria.java
public record SearchCriteria(List<ConditionClause> conditionClauseList) {

    // Record lồng trong record — nhóm điều kiện OR
    public record ConditionClause(
            String fieldName,
            Object value,
            Operator operator
    ) {}

    public enum Operator {
        GREATER_THAN_OR_EQUAL,
        LESS_THAN_OR_EQUAL,
        EQUAL_IGNORE_CASE,
        EQUAL,
        LIKE,
        IN,
        GREATER_THAN,
        BETWEEN,
        CLAUSE_NOT_TRUE,
        START_WITH,
        CRITERIA_NOT_TRUE,
        IS_NULL,
        IS_NOT_NULL,
        AND_CONJUNCTION,
        EQUAL_WITH_OTHER_COLUMN
    }
}
```

### Cấu trúc logic

```sql
WHERE (cond1 OR cond2) AND (cond3 OR cond4)
```

Model tương ứng:

```text
List<SearchCriteria>                    → nối với nhau bằng AND
└── SearchCriteria
    └── List<ConditionClause>            → nối với nhau bằng OR
        └── ConditionClause(field, value, operator)
```

Mental model:

```text
SearchCriteria list = các group điều kiện
Mỗi SearchCriteria = 1 nhóm OR
Các nhóm OR nối với nhau bằng AND
```

---

## 4B. Builder — dùng switch expression

```java
// TransactionSpecificationBuilder.java
public static Specification<TransactionsEntity> buildSpecification(
        List<SearchCriteria> searchCriteria
) {
    // Lambda: (root, query, builder) -> predicate
    return (root, query, builder) -> createConditionClause(root, builder, searchCriteria);
}

// AND các SearchCriteria với nhau
public static Predicate createConditionClause(
        Root<?> root,
        CriteriaBuilder cb,
        List<SearchCriteria> searchCriteria
) {
    List<Predicate> predicates = new ArrayList<>(searchCriteria.size());

    searchCriteria.stream()
            .filter(Objects::nonNull)
            .forEach(criteria ->
                    predicates.add(
                            createNestedPredicate(root, cb, criteria.conditionClauseList())
                    )
            );

    return cb.and(predicates.toArray(new Predicate[0]));   // AND
}

// OR các ConditionClause trong 1 SearchCriteria
private static Predicate createNestedPredicate(
        Root<?> root,
        CriteriaBuilder cb,
        List<SearchCriteria.ConditionClause> clauses
) {
    List<Predicate> predicates = new ArrayList<>(clauses.size());

    clauses.stream()
            .filter(Objects::nonNull)
            .forEach(clause -> predicates.add(createPredicate(root, cb, clause)));

    return cb.or(predicates.toArray(new Predicate[0]));    // OR
}
```

---

## 4C. `switch expression` map Operator → Predicate

```java
private static Predicate createPredicate(
        Root<?> root,
        CriteriaBuilder cb,
        SearchCriteria.ConditionClause clause
) {
    return switch (clause.operator()) {

        case EQUAL_IGNORE_CASE -> {
            if (clause.value() instanceof String) {
                // UPPER(field) = UPPER(value) → case-insensitive
                yield cb.equal(
                        cb.upper(root.get(clause.fieldName())),
                        clause.value().toString().toUpperCase()
                );
            } else {
                yield cb.equal(root.get(clause.fieldName()), clause.value());
            }
        }

        case EQUAL -> cb.equal(root.get(clause.fieldName()), clause.value());

        case BETWEEN -> {
            Object[] values = ((List<?>) clause.value()).toArray();
            yield cb.between(
                    root.get(clause.fieldName()),
                    (Comparable) values[0],
                    (Comparable) values[1]
            );
        }

        case LIKE -> cb.like(
                cb.upper(root.get(clause.fieldName())),
                "%" + clause.value().toString().toUpperCase() + "%"
        );

        case IN -> {
            if (clause.value() instanceof List<?>) {
                Object[] arr = ((List<?>) clause.value()).toArray();
                yield root.get(clause.fieldName()).in(arr);
            }
            yield null;
        }

        case IS_NULL -> cb.isNull(root.get(clause.fieldName()));
        case IS_NOT_NULL -> cb.isNotNull(root.get(clause.fieldName()));

        // Nested recursion: 1 condition chứa list SearchCriteria khác
        case CRITERIA_NOT_TRUE -> cb.not(
                cb.coalesce(
                        createConditionClause(
                                root,
                                cb,
                                (List<SearchCriteria>) clause.value()
                        ),
                        false
                )
        );

        case EQUAL_WITH_OTHER_COLUMN -> cb.equal(
                cb.coalesce(root.get(clause.fieldName()), "NULL"),
                cb.coalesce(root.get(clause.value().toString()), "NULL")
        );

        default -> null;
    };
}
```

### Điểm nâng cao

| Kỹ thuật | Ý nghĩa |
|---|---|
| `switch expression` + `yield` | Mỗi branch trả về một `Predicate` |
| Recursion | `CRITERIA_NOT_TRUE` gọi lại `createConditionClause` để hỗ trợ điều kiện lồng nhau |
| `cb.coalesce(x, false)` | Xử lý `NULL`: coi `NULL = false` trong SQL 3-valued logic |
| `EQUAL_WITH_OTHER_COLUMN` | So sánh 2 columns, dùng `coalesce` để `null = null` ra TRUE |

---

## 4D. Criteria API với Subquery

Use case: tính `SUM` của một subquery đã `DISTINCT` trước.

```java
// sumTotalRemitterAmount — SUM của DISTINCT subquery
public BigDecimal sumTotalRemitterAmount(List<SearchCriteria> searchCriteria) {
    HibernateCriteriaBuilder cb = entityManager
            .unwrap(Session.class)
            .getCriteriaBuilder();

    JpaCriteriaQuery<BigDecimal> criteriaQuery = cb.createQuery(BigDecimal.class);

    // Subquery: SELECT DISTINCT ABS(remitterAmount), sourceId, ... WHERE conditions
    JpaSubQuery<Tuple> subquery = criteriaQuery.subquery(Tuple.class);
    JpaRoot<TransactionsEntity> subRoot = subquery.from(TransactionsEntity.class);

    subquery
            .multiselect(
                    cb.abs(subRoot.get("remitterAmount")).alias("remitterAmount"),
                    subRoot.get("transactionSourceId").alias("transactionSourceId"),
                    subRoot.get("workbenchTransactionIdRemitter")
                            .alias("workbenchTransactionIdRemitter")
            )
            .distinct(true)   // loại duplicate trước khi SUM
            .where(
                    cb.and(
                            TransactionSpecificationBuilder.createConditionClause(
                                    subRoot,
                                    cb,
                                    searchCriteria
                            )
                    )
            );

    // Main query: SELECT SUM(remitterAmount) FROM (subquery)
    JpaRoot<Tuple> root = criteriaQuery.from(subquery);
    criteriaQuery.select(cb.sum(root.get("remitterAmount")));

    return entityManager.createQuery(criteriaQuery).getSingleResult();
}
```

Tương đương SQL:

```sql
SELECT SUM(remitterAmount)
FROM (
    SELECT DISTINCT
           ABS(remitter_amount) AS remitterAmount,
           transaction_source_id,
           ...
    FROM transactions
    WHERE <conditions>
) sub;
```

Tại sao cần subquery?

```text
Nếu SUM trực tiếp → duplicate rows có thể bị tính nhiều lần
Subquery DISTINCT trước → loại trùng
Main query SUM sau → kết quả đúng hơn
```

---

## 5. Generics — Type-safe reusable code

Generics giúp viết utility dùng lại cho nhiều type mà vẫn type-safe.

### Generic method cho bulk insert

```java
// Generic method: <T> hoạt động với mọi entity type
public <T> void bulkInsert(List<T> values) {
    // ...
}

private <T> String convertValuesToString(List<T> values, List<Field> fields) {
    // ...
}

private <T> List<Object> getFieldValues(List<Field> fields, T entityValue) {
    // ...
}
```

### Generic method với 2 type params

Ví dụ tạo Kafka listener container factory cho mọi key/value type:

```java
private <K, V> ConcurrentKafkaListenerContainerFactory<K, V>
createCustomizedContainerFactory(...) {
    // ...
}

private <K, V> ConsumerFactory<K, V>
createCustomConsumerFactory(ConfigMapper.ConfigMap props) {
    // ...
}
```

### Bounded type

```java
yield cb.between(
        root.get(field),
        (Comparable) values[0],
        (Comparable) values[1]
);
```

`between` cần so sánh được nên value phải là `Comparable`.

### Generic với annotation type

```java
List<Class<? extends Annotation>> excludedFieldAnnotations = List.of(...);
```

Ý nghĩa:

```text
Class<? extends Annotation>
= Class object của bất kỳ annotation nào
= Formula.class, EmbeddedId.class, SkipOnCopy.class đều hợp lệ
```

### Generic `executeWithConnection` với `Function`

```java
public <T> T executeWithConnection(
        String operationName,
        Function<StatefulRedisClusterConnection<String, String>, T> operation
) {
    try (var conn = redisConnectionPool.borrowObject()) {
        return operation.apply(conn);
    } catch (Exception e) {
        throw new ServiceException("Error executing " + operationName, e);
    }
}
```

Cách hiểu:

```text
<T> = return type linh hoạt
Function nhận connection → trả về T
Method lo borrow/close connection
Caller chỉ truyền logic cần chạy
```

Ví dụ dùng:

```java
String result = executeWithConnection(
        "getRedisInfo",
        conn -> conn.sync().info()
);
```

---

## 6. Records — Immutable Data Carriers

Record dùng để tạo DTO/data carrier ngắn gọn, immutable.

```java
// Public record — model tìm kiếm
public record SearchCriteria(List<ConditionClause> conditionClauseList) {
    public record ConditionClause(
            String fieldName,
            Object value,
            Operator operator
    ) {}
}

// Private record trong class — internal DTO
private record EntityFieldsDescription(
        List<String> columns,
        List<Field> fields
) {}

// Record cho Kafka event metadata
public record TransactionEvent(
        String topic,
        int partition,
        long offset,
        long timestamp,
        TimestampType timestampType,
        Metadata metadata,
        ExceptionHandler exceptionHandler,
        OdsTransactionEventData data
) {}
```

Record tự động có:

| Có sẵn | Ghi chú |
|---|---|
| Constructor | Tạo object bằng all fields |
| Getter dạng `field()` | Không phải `getField()` |
| `equals()` | Auto generate |
| `hashCode()` | Auto generate |
| `toString()` | Auto generate |
| Immutable fields | Fields là `final` |

Ví dụ access field:

```java
searchCriteria.conditionClauseList();
transactionEvent.topic();
entityInfo.fields();
```

Lưu ý: Record phù hợp cho DTO/value object, không phù hợp cho entity JPA mutable phức tạp.

---

## 7. Kafka Error Handler — Generics + ObjectProvider + Functional style

### Retry topic error handler

```java
// DefaultErrorHandler với BiConsumer recoverer + ExponentialBackOff
private DefaultErrorHandler redisTopicErrorHandler() {
    ExponentialBackOff backOff = new ExponentialBackOff(
            applicationConfig.getKafkaConsumerRetryIntervalMs(),   // initial 100ms
            applicationConfig.getKafkaConsumerRetryMultiplier()     // x1.5
    );
    backOff.setMaxAttempts(applicationConfig.getKafkaConsumerRetryAttempt()); // 10

    // Recoverer lambda: chạy khi retry hết → forward sang retry topic
    var errorHandler = new DefaultErrorHandler((consumerRecord, e) -> {
        var event = (ConsumerRecord<OdsTransactionEventKey, OdsTransactionEvent>) consumerRecord;

        LazyLogUtil.error(
                log,
                "Non-retryable record txId={}, ex={}",
                event.value().getData().getTransactionId(),
                e
        );

        var transactionRecord = kafkaTopicMapper.mapTransactionRecordAndThrowable(
                event,
                e.getCause() != null ? e.getCause() : e
        );

        kafkaTransactionProducer.sendAndHandleRecord(
                transactionRecord,
                retryTopic,
                true
        );
    }, backOff);

    // Skip retry cho các exception không thể retry được (bad data)
    errorHandler.addNotRetryableExceptions(
            NON_RETRYABLE_EXCEPTION.toArray(new Class[0])
    );

    return errorHandler;
}
```

### Flow xử lý lỗi

```text
Consumer xử lý message
        ↓
Lỗi xảy ra
        ↓
DefaultErrorHandler retry theo ExponentialBackOff
        ↓
Nếu retry hết vẫn fail
        ↓
Recoverer lambda chạy
        ↓
Map record + exception
        ↓
Send sang retry topic / error table
```

### `ObjectProvider<T>` — lazy/optional dependency injection

```java
ObjectProvider<CommonErrorHandler> errorHandler;
ObjectProvider<AfterRollbackProcessor<K, V>> afterRollbackProcessor;
```

Ý nghĩa:

```text
ObjectProvider = dependency có thể có hoặc không có bean
              = lazy resolve khi cần
              = tránh circular dependency
              = phù hợp cho optional bean/configurable bean
```

Ví dụ:

```java
CommonErrorHandler handler = errorHandler.getIfAvailable();
```

### Ghi chú về `retryTopicErrorHandler`

`retryTopicErrorHandler` khác một số handler khác ở cuối chuỗi:

```text
Cuối chuỗi retry → save thẳng vào DB error table
                → setCommitRecovered(true)
                → commit offset sau khi recover
```

Mental model:

```text
Message fail
    → retry vài lần
    → nếu recover được: commit offset
    → nếu không commit: Kafka redeliver lại message
```

---

## 8. Reactive Health Indicator (WebFlux)

### Health check cho Redis cluster

```java
// CustomRedisHealthIndicator.java — health check cho Redis cluster
@Component("redisReactiveHealthIndicator")
public class CustomRedisHealthIndicator implements ReactiveHealthIndicator {

    private final RedisClusterCommandHelper redisClusterCommandHelper;

    @Override
    public Mono<Health> health() {     // trả về Mono reactive, non-blocking
        try {
            return redisClusterCommandHelper.clusterInfo()
                    .map(this::mapClusterInfoToHealth)
                    .doOnError(error ->
                            LazyLogUtil.error(
                                    log,
                                    "Could not retrieve Redis cluster info",
                                    error
                            )
                    )
                    .onErrorResume(e -> Mono.just(Health.down(e).build()));
        } catch (Exception e) {
            return Mono.just(Health.down(e).build());
        }
    }

    private Health mapClusterInfoToHealth(Properties clusterInfo) {
        return "fail".equalsIgnoreCase(clusterInfo.getProperty("cluster_state"))
                ? Health.down().build()
                : Health.up().build();
    }
}
```

Endpoint:

```text
/actuator/health
```

Spring Boot Actuator sẽ gọi indicator này và gom vào health result.

### Reactive operators cần nhớ

| Operator | Ý nghĩa |
|---|---|
| `.map()` | Transform kết quả thành object khác |
| `.doOnError()` | Side effect khi lỗi, ví dụ log, không đổi luồng chính |
| `.onErrorResume()` | Fallback value khi lỗi, thay vì propagate exception |

Mental model:

```text
clusterInfo()
    → nếu OK: map thành Health.up/down
    → nếu lỗi: log lỗi
    → fallback thành Health.down
```

---

## 9. `LazyLogUtil` — Chi tiết implementation

### Vấn đề

Nếu build log message nặng trước khi check log level, có thể tốn CPU dù log level đang tắt.

Ví dụ:

```java
log.debug("payload={}", expensiveToJson(payload));
```

Nếu `DEBUG` đang tắt nhưng `expensiveToJson(payload)` đã chạy rồi → lãng phí.

### Utility check log level trước khi format

```java
// LazyLogUtil.java — check log level TRƯỚC khi format
public final class LazyLogUtil {

    public static void log(
            Logger log,
            Level lvl,
            String message,
            Object... arguments
    ) {
        if (isLoggable(log, lvl)) {     // chỉ log nếu level đang bật
            switch (lvl) {
                case ERROR -> log.error(message, arguments);
                case WARN -> log.warn(message, arguments);
                case INFO -> log.info(message, arguments);
                case DEBUG -> log.debug(message, arguments);
                case TRACE -> log.trace(message, arguments);
            }
        }
    }

    public static boolean isLoggable(Logger log, Level level) {
        return switch (level) {
            case ERROR -> log.isErrorEnabled();
            case WARN -> log.isWarnEnabled();
            case INFO -> log.isInfoEnabled();
            case DEBUG -> log.isDebugEnabled();
            case TRACE -> log.isTraceEnabled();
        };
    }

    // Private constructor — utility class không cho khởi tạo
    private LazyLogUtil() {
        throw new UnsupportedOperationException(
                "This is a utility class and cannot be instantiated"
        );
    }
}
```

### Utility class pattern

```text
final class + private constructor throw exception
```

Ý nghĩa:

- Không cho class bị extend.
- Không cho tạo object bằng `new LazyLogUtil()`.
- Class chỉ chứa static method.

---

## 10. `DateUtils` — Timezone & Precision Edge Cases

### Vấn đề precision giữa Java và PostgreSQL

Java `LocalTime.MAX` có nanosecond precision:

```text
23:59:59.999999999
```

PostgreSQL timestamp thường lưu microsecond precision:

```text
23:59:59.999999
```

Nếu dùng nanosecond `.999999999`, PostgreSQL có thể round up thành ngày hôm sau:

```text
23:59:59.999999999 → 24:00:00 → next day
```

Điều này có thể gây bug khi search theo date range.

### DateUtils dùng microsecond max

```java
@NoArgsConstructor(access = AccessLevel.PRIVATE)   // Lombok: private constructor
public final class DateUtils {

    public static final String TIMEZONE_AU = "Australia/Sydney";

    public static final DateTimeFormatter ODS_DATE_TIME_FORMATTER =
            DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS");

    // EDGE CASE: PostgreSQL timestamp chỉ có microsecond precision
    public static final LocalTime LOCAL_TIME_MAX_MICROSECOND =
            LocalTime.parse("23:59:59.999999", DateTimeFormatter.ISO_LOCAL_TIME);

    public static OffsetDateTime isoLocalDateToAestEndDay(String dateString) {
        if (StringUtils.hasText(dateString)) {
            // KHÔNG dùng LocalTime.MAX (23:59:59.999999999 - nanosecond)
            // Vì PostgreSQL sẽ round UP thành 24:00:00 → sai kết quả search
            LocalDateTime ldt = LocalDate
                    .parse(dateString, DateTimeFormatter.ISO_LOCAL_DATE)
                    .atTime(LOCAL_TIME_MAX_MICROSECOND);  // dùng microsecond precision

            return OffsetDateTime.of(
                    ldt,
                    ZoneId.of(TIMEZONE_AU).getRules().getOffset(ldt)
            );
        }

        return null;
    }
}
```

Bài học quan trọng:

```text
Không dùng LocalTime.MAX cho PostgreSQL date range end-of-day
Dùng 23:59:59.999999 để match microsecond precision
```

---

## 11. Tóm Tắt — Bảng Kỹ Thuật Nâng Cao

| Kỹ thuật | Dùng ở | Điểm học |
|---|---|---|
| AOP `@Around` | `LoggingTimeAspect` | Cross-cutting concern, `ProceedingJoinPoint.proceed()` |
| `@ConditionalOnProperty` | Aspect toggle | Bật/tắt bean bằng config |
| Custom annotation | `@LogExecutionTime`, `@SkipOnCopy` | `@Retention(RUNTIME)` + `@Target` |
| Reflection | `bulkInsert` | `getDeclaredFields()`, `isAnnotationPresent()`, `FieldUtils.readField()` |
| Regex lookbehind | `camelCase → snake_case` | `(?<=[a-z])[A-Z]` |
| Apache Commons CSV | `convertValuesToString` | `CSVFormat.POSTGRESQL_CSV`, tránh escape thủ công |
| JPA Criteria API | `TransactionSpecificationBuilder` | Type-safe dynamic query, `Predicate`, `Root` |
| Switch expression | `createPredicate` | `yield`, exhaustive enum, recursion |
| Criteria Subquery | `sumTotalRemitterAmount` | `JpaSubQuery`, `multiselect`, `distinct` |
| Generics | `<T> bulkInsert`, `<K,V> factory` | Reusable type-safe code |
| Records | `SearchCriteria`, `TransactionEvent` | Immutable, nested, `field()` accessor |
| ExponentialBackOff | `KafkaConfig` | Retry với backoff tăng dần |
| `ObjectProvider` | `KafkaConfig` | Optional/lazy DI |
| `ReactiveHealthIndicator` | `CustomRedisHealthIndicator` | `Mono`, `onErrorResume` fallback |
| Utility class pattern | `LazyLogUtil`, `DateUtils` | `final` + private constructor throw |
| Timezone/precision edge | `DateUtils` | Microsecond vs nanosecond PostgreSQL |

---

## Những thứ có thể tái sử dụng thành utility

```text
1. @LogExecutionTime + Aspect
   → drop vào bất kỳ project nào cần đo performance

2. Generic reflection bulkInsert
   → insert nhanh cho mọi @Entity

3. TransactionSpecificationBuilder
   → dynamic search cho mọi entity nếu generalize root type

4. LazyLogUtil
   → lazy logging toàn app

5. DateUtils
   → timezone/precision handling

6. executeWithConnection<T>
   → connection pool wrapper pattern
```

---

## Mental Model cuối cùng

```text
AOP:
  Tách logic ngang như logging/performance ra khỏi business code.

Reflection:
  Code đọc metadata của class lúc runtime để tự xử lý nhiều entity.

Custom annotation:
  Đánh dấu ý nghĩa trên method/field, sau đó Aspect/reflection đọc annotation đó.

Criteria API:
  Build query động bằng object thay vì nối SQL string.

Generics:
  Viết 1 lần, dùng cho nhiều type, vẫn type-safe.

Records:
  DTO immutable, code ngắn, access bằng field().

Reactive health:
  Health check non-blocking, lỗi thì fallback Health.down.

DateUtils:
  Date/time bug thường nằm ở timezone + precision, không chỉ ở format.
```
