# Cache Refresh Strategy — Chiến Thuật Refresh Cache

> Dual-source cache (DB + 3rd party), event-driven sync, và drawback khi kết hợp JpaAudit.

## 1. Tổng quan: Tại sao cần Cache Refresh Strategy?

Cache giải quyết vấn đề **performance** (không query DB/3rd party mỗi request), nhưng sinh ra vấn đề **stale data** (data trong cache bị cũ so với nguồn thật).

**Cache Refresh Strategy** = tập hợp các chiến thuật để quyết định:

- Khi nào invalidate / update cache?
- Ai chịu trách nhiệm update?
- Update kiểu gì (xóa rồi refetch, hay update trực tiếp)?

## 2. Các chiến thuật phổ biến

### 2.1 Cache-Aside (Lazy Loading)

```text
Request đến
   |
   v
Cache hit? —YES→ Trả về từ cache
   |
   NO
   |
   v
Query DB / 3rd party
   |
   v
Lưu vào cache
   |
   v
Trả về response
```

```java
public Product getProduct(String id) {
    // 1. Check cache trước
    Product cached = cache.get(id);
    if (cached != null) return cached;

    // 2. Cache miss → query DB
    Product product = productRepo.findById(id).orElseThrow();

    // 3. Populate cache
    cache.put(id, product);
    return product;
}
```

Ưu: Simple, chỉ cache data thực sự được dùng. Nhược: First request luôn bị cache miss (cold start), data stale trong TTL window.

### 2.2 Write-Through

```text
Client —WRITE→ Service —1. Write to DB
                       └2. Write to cache (đồng thời)
```

Cache luôn in-sync với DB. Nhưng write latency tăng vì phải update 2 nơi.

### 2.3 Event-Driven Cache Sync ← Chiến thuật đang dùng

```text
DB change   → Publish event → Cache sync handler → Update cache
3rd party → Publish event ┘
```

Cache không tự hỏi "data có thay đổi không?" mà lắng nghe events từ nguồn. Reactive, không polling.

## 3. Dual-Source Cache Pattern (Pattern Cụ Thể)

### Cấu trúc cache

Cache được tổng hợp từ **2 nguồn độc lập**:

```text
┌──────────────────────────────────────────────┐
│                 CACHE ENTRY                  │
│                                              │
│ [Main Data]              [Status]            │
│     │                       │                │
│ Từ DB                   Từ 3rd Party         │
│ (product info,          (availability,       │
│  pricing, etc.)          live status, etc.)  │
└──────────────────────────────────────────────┘
```

```java
@Data
public class ProductCacheEntry {
    // Phần 1: main data từ DB
    private String productId;
    private String name;
    private BigDecimal price;
    private String category;

    // Phần 2: status từ 3rd party
    private String availabilityStatus;   // "IN_STOCK", "OUT_OF_STOCK"
    private Integer liveQuantity;
    private Instant statusLastUpdated;
}
```

### Khởi tạo cache (Warm-up)

```text
Application starts
   |
   v
Phase 1: Load main data từ DB
   |  SELECT * FROM products WHERE active = true
   |  → populate cache với main data
   v
Phase 2: Enrich với status từ 3rd party
   |  GET /api/inventory/bulk?ids=...
   |  → merge status vào cache entries
   v
Cache READY ✓
```

```java
@Component
public class CacheWarmupService {

    @EventListener(ApplicationReadyEvent.class)
    public void warmupCache() {
        // Phase 1: load từ DB
        List<Product> products = productRepo.findAllActive();
        products.forEach(p -> cache.put(p.getId(), toCacheEntry(p)));

        // Phase 2: enrich từ 3rd party
        List<String> ids = products.stream()
            .map(Product::getId).collect(toList());

        Map<String, InventoryStatus> statusMap = inventoryClient.getBulkStatus(ids);

        statusMap.forEach((id, status) -> {
            ProductCacheEntry entry = cache.get(id);
            if (entry != null) {
                entry.setAvailabilityStatus(status.getStatus());
                entry.setLiveQuantity(status.getQuantity());
                cache.put(id, entry);
            }
        });
    }
}
```

## 4. Event-Driven Sync: Khi Nguồn Thay Đổi

### 4.1 Khi DB thay đổi → Sync cache

```text
DB update (product price changes)
   |
   v
JPA @PostUpdate listener / Outbox pattern
   |
   v
Publish: PRODUCT_UPDATED event (Kafka / internal event)
   |
   v
CacheSyncHandler.onProductUpdated()
   |
   v
Fetch fresh data từ DB → update phần main data trong cache
```

```java
// Cách 1: JPA Entity Listener
@Entity
@EntityListeners(ProductCacheListener.class)
public class Product { ... }

public class ProductCacheListener {
    @PostUpdate
    public void onUpdate(Product product) {
        eventPublisher.publishEvent(new ProductUpdatedEvent(product.getId()));
    }
}

// Cách 2: Outbox Pattern (reliable)
@Transactional
public void updateProduct(String id, UpdateRequest req) {
    Product product = productRepo.findById(id).orElseThrow();
    product.setPrice(req.getPrice());
    productRepo.save(product);

    // Outbox: ghi event vào DB cùng transaction → đảm bảo không mất event
    outboxRepo.save(new OutboxEvent("PRODUCT_UPDATED", id));
}
```

### 4.2 Khi 3rd party thay đổi → Sync cache

3rd party thường push **webhook** hoặc service **poll định kỳ**:

```text
Option A: 3rd party webhook
  3rd party —POST /webhook/inventory-updated→ Our Service
                                                   |
                                                   v
                                           Publish INVENTORY_UPDATED event
                                                   |
                                                   v
                                           Update status trong cache

Option B: Polling (khi 3rd party không có webhook)
  Scheduler (every 30s) — GET /api/inventory/changes?since=lastSync
                                                   |
                                                   v
                                           Publish INVENTORY_UPDATED events
```

### 4.3 Cache Sync Handler

```java
@Component
public class CacheSyncHandler {

    // Lắng nghe DB changes
    @EventListener
    public void onProductUpdated(ProductUpdatedEvent event) {
        Product fresh = productRepo.findById(event.getProductId()).orElse(null);
        if (fresh == null) {
            cache.evict(event.getProductId()); // sản phẩm bị xóa
            return;
        }

        // Chỉ update phần main data, giữ nguyên status từ 3rd party
        ProductCacheEntry existing = cache.getOrCreate(event.getProductId());
        existing.setName(fresh.getName());
        existing.setPrice(fresh.getPrice());
        cache.put(event.getProductId(), existing);
    }

    // Lắng nghe 3rd party changes
    @EventListener
    public void onInventoryUpdated(InventoryUpdatedEvent event) {
        ProductCacheEntry existing = cache.get(event.getProductId());
        if (existing == null) return; // không trong cache, bỏ qua

        // Chỉ update phần status, giữ nguyên main data từ DB
        existing.setAvailabilityStatus(event.getStatus());
        existing.setLiveQuantity(event.getQuantity());
        existing.setStatusLastUpdated(Instant.now());
        cache.put(event.getProductId(), existing);
    }
}
```

## 5. JpaAudit — Tính Năng và Drawback Trong Cache Refresh

### 5.1 JpaAudit là gì?

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig { }

@Entity
@EntityListeners(AuditingEntityListener.class)
public class Product {
    @Id
    private String id;

    private String name;
    private BigDecimal price;

    @CreatedDate
    private Instant createdAt;

    @LastModifiedDate              // ← Tự động update khi entity được save
    private Instant updatedAt;

    @CreatedBy
    private String createdBy;

    @LastModifiedBy                // ← Tự động update khi entity được save
    private String updatedBy;

    @Version                       // ← Optimistic locking version
    private Long version;
}
```

AuditingEntityListener hook vào JPA lifecycle:

- `@PrePersist` → set `createdAt`, `createdBy`
- `@PreUpdate` → set `updatedAt`, `updatedBy`

### 5.2 Drawback: JpaAudit kích hoạt Cache Refresh không mong muốn

Vấn đề 1: **Audit update = Entity change → Ghost Cache Sync**

```text
Scenario: Chỉ update audit metadata (updatedBy), không thay đổi business data
    |
    v
AuditingEntityListener.@PreUpdate fires
→ Hibernate thấy entity DIRTY (updatedAt thay đổi)
→ Hibernate trigger @PostUpdate
    |
    v
ProductCacheListener.@PostUpdate fires
→ Publish PRODUCT_UPDATED event
    |
    v
CacheSyncHandler fetches fresh data từ DB
→ Cache refresh xảy ra dù BUSINESS DATA không thay đổi!
```

Kết quả: Cache bị refresh không cần thiết → tăng load DB, tăng latency cho những request vô tình trigger audit.

Vấn đề 2: **Vòng lặp vô tận (Infinite Loop Risk)**

```text
3rd party webhook đến
    |
    v
CacheSyncHandler.onInventoryUpdated()
→ Update status trong cache
→ Cùng ghi log vào DB (ProductSyncLog entity)
    |
    v
ProductSyncLog được save → JpaAudit sets updatedAt
→ @PostUpdate fires trên ProductSyncLog
→ Publish SYNC_LOG_UPDATED event (nếu listener không phân biệt)
    |
    v
Handler nhầm tưởng đây là product change
→ Trigger cache refresh lần nữa... ← vòng lặp!
```

Vấn đề 3: `@Version` gây version conflict trong concurrent cache sync

```java
// Thread A: User update product price
product.setPrice(newPrice);
productRepo.save(product); // version: 1 → 2

// Thread B: Audit listener (triggered by something else) cũng save product
// product.version vẫn là 1 (stale)
productRepo.save(product); // → OptimisticLockException! version conflict
```

### 5.3 Giải pháp cho JpaAudit Drawback

Giải pháp 1: Phân biệt "business change" vs "audit change"

Chỉ publish cache sync event khi **business fields** thực sự thay đổi:

```java
public class ProductCacheListener {

    @PostUpdate
    public void onUpdate(Product product) {
        // Kiểm tra dirty fields trước khi publish
        EntityManager em = getEntityManager();
        Session session = em.unwrap(Session.class);

        // Lấy danh sách dirty properties
        String[] dirtyProperties = session.getSessionFactory()
            .getClassMetadata(Product.class)
            .getPropertyNames();

        // Chỉ publish nếu business data thay đổi (không phải audit fields)
        Set<String> auditFields = Set.of("updatedAt", "updatedBy", "createdAt", "createdBy");
        boolean businessDataChanged = Arrays.stream(dirtyProperties)
            .anyMatch(prop -> !auditFields.contains(prop));

        if (businessDataChanged) {
            eventPublisher.publishEvent(new ProductUpdatedEvent(product.getId()));
        }
    }
}
```

Giải pháp 2: Dùng Outbox Pattern thay vì JPA Listener

Thay vì dùng `@PostUpdate` (bị ảnh hưởng bởi JpaAudit), ghi event cùng transaction với business change:

```java
@Transactional
public void updateProductPrice(String id, BigDecimal newPrice) {
    Product product = productRepo.findById(id).orElseThrow();
    product.setPrice(newPrice);        // business change
    productRepo.save(product);         // JpaAudit sẽ update updatedAt

    // Chủ động ghi outbox event - chỉ khi business action xảy ra
    outboxRepo.save(OutboxEvent.builder()
        .eventType("PRODUCT_PRICE_UPDATED")
        .aggregateId(id)
        .payload(Map.of("newPrice", newPrice))
        .build());
    // Audit update KHÔNG tạo outbox event → không có ghost sync
}
```

Giải pháp 3: Debounce cache sync

Nếu nhiều events đến liên tục (kể cả ghost events từ audit):

```java
@Component
public class DebouncedCacheSyncHandler {
    private final Map<String, ScheduledFuture<?>> pendingUpdates = new ConcurrentHashMap<>();
    private final ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(4);

    @EventListener
    public void onProductUpdated(ProductUpdatedEvent event) {
        String id = event.getProductId();

        // Hủy sync đang chờ (nếu có)
        ScheduledFuture<?> existing = pendingUpdates.get(id);
        if (existing != null) existing.cancel(false);

        // Schedule sync sau 500ms — nếu có thêm event trong 500ms, reset lại
        ScheduledFuture<?> future = scheduler.schedule(
            () -> doSyncCache(id),
            500, TimeUnit.MILLISECONDS
        );
        pendingUpdates.put(id, future);
    }
}
```

Giải pháp 4: Tách Entity audit khỏi Entity business

```java
// Entity chính — không có JpaAudit
@Entity
public class Product {
    @Id private String id;
    private String name;
    private BigDecimal price;

    @EntityListeners(ProductCacheListener.class) // listener ở đây
}

// Entity audit riêng — JpaAudit ở đây, KHÔNG có cache listener
@Entity
@EntityListeners(AuditingEntityListener.class)
public class ProductAuditLog {
    @Id private Long id;
    private String productId;
    private String changedBy;
    @LastModifiedDate
    private Instant changedAt;
    private String changeDescription;
}
```

## 6. Tóm Tắt

```text
DUAL-SOURCE CACHE ARCHITECTURE

DB (main data)                  3rd Party (status)
      |                                  |
   change                             change
      ↓                                  ↓
Event published                  Event published
(Outbox/Listener)                (Webhook/Polling)
      |_______________________________|
                     ↓
              CacheSyncHandler
                     |
              _______|_______
              |             |
       Update main    Update status
       data portion   portion only
              |_____________|
                     ↓
           Cache Entry (merged)


JpaAudit DRAWBACK
_________________

Business save()
|
├─ JpaAudit: @PreUpdate sets updatedAt, updatedBy
|      └─ Entity becomes DIRTY
|             @PostUpdate fires
|                    ⚠️ Cache sync triggered even if
|                       ONLY audit fields changed!
|
└─ Fix: Use Outbox Pattern OR check dirty business fields
   before publishing cache sync events
```

| Chiến thuật | Dùng khi | Ưu | Nhược |
|---|---|---|---|
| Cache-Aside | Read-heavy, data không thay đổi thường xuyên | Simple | Stale trong TTL, cold start |
| Write-Through | Write cần nhất quán ngay | Always fresh | Write latency tăng |
| Event-Driven Sync | Complex cache từ nhiều nguồn | Reactive, accurate | Phải manage events, risk ghost sync |
| TTL + Refresh-Ahead | Predictable access patterns | Proactive | Wasted refreshes nếu data không được đọc |

Best Practice cho Dual-Source Cache:

1. Dùng **Outbox Pattern** cho DB events (không dùng JPA listener trực tiếp)
2. **Tách biệt** việc update main data vs status trong cache handler
3. **Debounce** events nếu nguồn có thể gửi nhiều events liên tiếp
4. **Monitor** cache hit ratio và số lần refresh — ghost syncs sẽ thấy ở đây
