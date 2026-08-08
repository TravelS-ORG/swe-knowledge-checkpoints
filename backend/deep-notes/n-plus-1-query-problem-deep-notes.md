# N+1 Query Problem — Explained

## N+1 là gì

Bạn muốn lấy 50 orders kèm user name của mỗi order.

## Cách bị N+1 (1 + 50 = 51 queries):

```sql
-- Query 1: lấy 50 orders
SELECT * FROM orders LIMIT 50;

-- Rồi JPA/Hibernate tự chạy thêm 50 queries (1 per order):
SELECT * FROM users WHERE id = 3;    -- cho order 1
SELECT * FROM users WHERE id = 7;    -- cho order 2
SELECT * FROM users WHERE id = 3;    -- cho order 3 (trùng user, vẫn query!)
SELECT * FROM users WHERE id = 12;   -- cho order 4
...                                  -- 50 lần
```

1 query lấy orders + N queries lấy user = N+1 queries.

## Tại sao xảy ra trong Spring Boot

```java
@Entity
class Order {
    @ManyToOne(fetch = FetchType.LAZY)    // LAZY: chưa load user
    private User user;
}

// Trong service:
List<Order> orders = orderRepository.findAll();    // 1 query

for (Order order : orders) {
    order.getUser().getName();    // MỖI LẦN gọi .getUser() → Hibernate query DB
}
```

`LAZY` = "load sau khi cần". Khi loop → mỗi vòng lặp = 1 query.

## Fix: JOIN FETCH (1 query duy nhất)

```java
@Query("SELECT o FROM Order o JOIN FETCH o.user")
List<Order> findAllWithUser();
```

```sql
-- Chỉ 1 query:
SELECT o.*, u.* FROM orders o JOIN users u ON o.user_id = u.id;
```

1 query thay vì 51.

# 5 Techniques phòng tránh (cơ bản → nâng cao)

## 1. `JOIN FETCH` (JPQL) — Phổ biến nhất

```java
@Query("SELECT o FROM Order o JOIN FETCH o.user")
List<Order> findAllWithUser();
```

Generated SQL:

```sql
SELECT o.*, u.* FROM orders o JOIN users u ON o.user_id = u.id;
```

1 query. Đơn giản, dùng 90% trường hợp.

Hạn chế: `JOIN FETCH` + `Pageable` không hoạt động tốt — Hibernate fetch toàn bộ rồi paginate trong memory (warning: `HHH000104`).

## 2. `@EntityGraph` — Declarative, không cần viết JPQL

```java
@EntityGraph(attributePaths = {"user"})
List<Order> findAll();
```

Spring tự generate `LEFT JOIN FETCH`. Gọn hơn `@Query`, dùng cho derived queries.

```java
@EntityGraph(attributePaths = {"user", "items", "items.product"})
List<Order> findByStatus(String status);
```

Có thể load nhiều relations cùng lúc. Nhưng load quá nhiều → query phức tạp, data trả về lớn.

## 3. `@BatchSize` — Hibernate batch loading

Thay vì N queries từng cái, gom thành vài batch:

```java
@Entity
class Order {
    @ManyToOne(fetch = FetchType.LAZY)
    @BatchSize(size = 25)    // load 25 users 1 lúc
    private User user;
}
```

```sql
-- Không có @BatchSize: 50 queries
SELECT * FROM users WHERE id = 1;
SELECT * FROM users WHERE id = 2;
... (50 lần)

-- Có @BatchSize(25): 2 queries
SELECT * FROM users WHERE id IN (1, 2, 3, ..., 25);
SELECT * FROM users WHERE id IN (26, 27, ..., 50);
```

50 queries → 2 queries. Không cần sửa repository.

Global config thay vì annotation từng entity:

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 25
```

## 4. Projection / DTO Query — Chỉ lấy đúng fields cần

Không load entity, không lazy loading → không có N+1:

```java
interface OrderSummary {
    Long getId();
    String getStatus();
    String getUserName();
}

@Query("""
    SELECT o.id as id, o.status as status, u.name as userName
    FROM Order o JOIN o.user u
""")
List<OrderSummary> findOrderSummaries();
```

```sql
SELECT o.id, o.status, u.name FROM orders o JOIN users u ON o.user_id = u.id;
```

1 query, chỉ lấy 3 columns. Nhanh nhất, ít memory nhất. Dùng cho read-only use cases.

## 5. Native Query — Full control SQL

Khi JPQL không đủ (window functions, DB-specific syntax):

```java
@Query(value = """
    SELECT o.id, o.status, o.created_at, u.name as user_name
    FROM orders o
    JOIN users u ON o.user_id = u.id
    WHERE o.status = :status
    ORDER BY o.created_at DESC
    LIMIT :limit OFFSET :offset
    """, nativeQuery = true)
List<Object[]> findOrdersWithUser(@Param("status") String status,
                                  @Param("limit") int limit,
                                  @Param("offset") int offset);
```

Full control, nhưng manual mapping.

# Cheat Sheet

| Cách | Khi nào | Pros | Cons |
|---|---|---|---|
| `JOIN FETCH` | Default choice | Đơn giản, 1 query | Pagination issue |
| `@EntityGraph` | Derived query, không muốn viết JPQL | Declarative, gọn | Load nhiều → heavy query |
| `@BatchSize` | Nhiều queries existing, không muốn sửa nhiều | Global config, ít sửa code | Vẫn > 1 query |
| Projection/DTO | Read-only, list/report | Ít memory, nhanh nhất | Không trả entity |
| Native Query | Complex SQL, ultimate performance | Full control SQL | Manual mapping, DB-specific |

# Cách detect N+1

```yaml
# application-local.yml
spring:
  jpa:
    show-sql: true
logging:
  level:
    org.hibernate.SQL: DEBUG
```

Thấy console in 50 dòng `SELECT * FROM users WHERE id = ?` → N+1.
