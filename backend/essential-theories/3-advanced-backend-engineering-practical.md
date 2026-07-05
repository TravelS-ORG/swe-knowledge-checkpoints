# Advanced Backend Engineering — Practical Guide

> Kiến thức triển khai backend ở scale lớn. Focus vào use case thực tế, cách big tech giải quyết vấn đề high traffic, distributed systems, và các production patterns đã được chứng minh. 10 Topics, 62 sub-sections.

## Roadmap

```text
Nhóm A — Server & Connection (hiểu app server vận hành thế nào)
├── Topic 1: Servlet & Web Server Internals
├── Topic 2: Connection & Resource Management
└── Topic 3: Security Patterns in Backend

Nhóm B — Data & Caching (xử lý data ở scale lớn)
├── Topic 4: Caching Architecture & Patterns
├── Topic 5: Database at Scale
└── Topic 6: Pagination & Data Fetching

Nhóm C — Async & Event-Driven (xử lý bất đồng bộ)
├── Topic 7: Message Queue & Kafka Deep Dive
└── Topic 8: Event-Driven Architecture & Patterns

Nhóm D — Traffic & Reliability (chịu tải & chống lỗi)
├── Topic 9: Load Balancing & Traffic Management
└── Topic 10: Resilience, Observability & Production Readiness
```

---

# TOPIC 1: Servlet & Web Server Internals

> Request từ client tới response trả về — chuyện gì xảy ra bên trong server?

## 1.1 — Servlet Lifecycle & Container

- Servlet là gì — Java class handle HTTP request, managed by servlet container (Tomcat, Jetty, Undertow)
- Lifecycle — `init()` → `service()` → `destroy()`, container tạo servlet instance 1 lần, reuse cho mọi request
- Thread-per-request model — Tomcat tạo 1 thread per request từ thread pool, servlet instance shared giữa threads → phải thread-safe
- `ServletContext` — Application-wide shared state, 1 per web app, init params, attributes
- `ServletConfig` — Config cho 1 servlet cụ thể, init params
- `HttpServletRequest` / `HttpServletResponse` — Wrapper cho raw HTTP, getParameter, getHeader, getInputStream, setStatus, getWriter
- Use case: Tại sao Spring `@Controller` không cần biết về Servlet? → DispatcherServlet abstract toàn bộ, nhưng khi debug deep issue phải hiểu layer này

## 1.2 — Filter & Interceptor

- Servlet Filter — `doFilter()`, chain pattern, chạy TRƯỚC và SAU servlet
- Filter ordering — Thứ tự trong `FilterRegistrationBean` hoặc `@Order` matters, security filter phải chạy trước business filter
- Spring Interceptor — `HandlerInterceptor`, `preHandle()` / `postHandle()` / `afterCompletion()`, chạy trong Spring context (có access tới beans)
- Filter vs Interceptor — Filter: servlet-level (mọi request), Interceptor: Spring-level (chỉ request tới controller)
- Use case: Authentication (Filter) → Logging request/response (Filter) → Permission check (Interceptor) → Rate limit check (Filter) → CORS (Filter)

## 1.3 — DispatcherServlet & Request Routing

- Front Controller pattern — Mọi request đi qua 1 servlet duy nhất (DispatcherServlet)
- Handler Mapping — URL → Controller method, `@RequestMapping`, `@GetMapping`, path variables, patterns
- Handler Adapter — Gọi controller method, resolve arguments (`@RequestBody`, `@PathVariable`, `@RequestParam`)
- View Resolver — Trả về response (JSON via `HttpMessageConverter`, hoặc HTML via template engine)
- Exception Handler — `@ExceptionHandler`, `@ControllerAdvice`, global error handling
- Use case: Request flow chi tiết: Client → Tomcat thread pool → Filter chain → DispatcherServlet → HandlerMapping → HandlerInterceptor.preHandle → Controller → Interceptor.postHandle → ViewResolver → Filter chain (reverse) → Response

## 1.4 — Embedded Server Tuning

- Tomcat thread pool — `server.tomcat.threads.max` (default 200), `min-spare` (default 10), khi nào 200 threads không đủ
- Accept count — `server.tomcat.accept-count` (default 100), queue cho connections chờ thread, vượt quá → connection refused
- Connection timeout — `server.tomcat.connection-timeout`, thời gian chờ client gửi request sau khi connect
- Keep-alive — HTTP persistent connection, reuse TCP connection cho nhiều requests, `server.tomcat.keep-alive-timeout`
- Max connections — Giới hạn concurrent connections, khác với max threads
- Async processing — `@Async`, `DeferredResult`, `Callable` — giải phóng Tomcat thread trong khi chờ I/O
- Use case: API có 50ms avg latency, 200 threads, max throughput lý thuyết = 200 / 0.05 = 4000 RPS. Nếu 1 downstream service chậm → threads bị block → throughput sụt → cần async hoặc circuit breaker

## 1.5 — Protocols Beyond REST

- HTTP/2 — Multiplexing (nhiều request trên 1 TCP connection), server push, binary framing, header compression (HPACK)
- WebSocket — Full-duplex persistent connection, dùng cho real-time (chat, live dashboard, notifications)
- Server-Sent Events (SSE) — Server push one-way, đơn giản hơn WebSocket, dùng cho live feed, stock prices
- gRPC — HTTP/2 + Protocol Buffers, strongly typed contract, bidirectional streaming, nhanh hơn REST cho service-to-service
- Use case: Microservice A → B dùng gRPC (low latency, type-safe). Client → API Gateway dùng REST/GraphQL. Real-time notifications dùng WebSocket hoặc SSE.

## 1.6 — REST vs GraphQL — Deep Comparison

- REST:
  - Multiple endpoints: `GET /users/1`, `GET /users/1/orders`, `GET /orders/1/items`
  - Server quyết định response shape, client nhận toàn bộ
  - Over-fetching: `GET /users/1` trả 20 fields nhưng mobile chỉ cần `name` + `avatar`
  - Under-fetching: Cần user + orders + items → 3 API calls riêng lẻ
  - Caching dễ: HTTP cache per URL, CDN cache, `ETag`, `Cache-Control`
  - Versioning: `/api/v1/users`, `/api/v2/users`

- GraphQL:
  - 1 endpoint duy nhất: `POST /graphql`
  - Client chọn EXACT fields cần:

```graphql
query {
  user(id: 1) {
    name
    avatar
    orders(last: 5) {
      id
      totalAmount
      items { productName, quantity }
    }
  }
}
```

  - 1 request lấy được data từ nhiều "resources" (user + orders + items)
  - Giải quyết over-fetching + under-fetching
  - N+1 problem — Query `users { orders { ... } }` → 1 query users + N queries orders. Cần DataLoader để batch
  - Caching khó — 1 endpoint POST, mỗi query khác nhau → HTTP cache không dùng được, cần app-level cache
  - Complexity — Client tự do query → server phải limit depth, complexity, rate limit per query cost

- Khi nào dùng gì:

| Tiêu chí | REST | GraphQL |
|---|---|---|
| Simple CRUD, ít entity | Tốt hơn (đơn giản) | Overkill |
| Nhiều client (web, mobile, TV) cần data khác nhau | Phải tạo nhiều endpoints | Tốt hơn (client tự chọn) |
| Real-time (subscription) | WebSocket riêng | Built-in subscriptions |
| Caching | Dễ (HTTP cache, CDN) | Khó (app-level) |
| File upload | Dễ (`multipart/form-data`) | Phức tạp |
| Microservice-to-microservice | REST hoặc gRPC | Không phù hợp |
| Public API | REST (standard, dễ document) | Tùy (GitHub, Shopify dùng GraphQL) |

- Use case: E-commerce mobile app cần product name + price + 1 image. Web dashboard cần product + 20 images + reviews + inventory. REST: 2 endpoints khác nhau hoặc over-fetch. GraphQL: 1 endpoint, mỗi client query đúng data cần.

---

# TOPIC 2: Connection & Resource Management

> Mọi external call (DB, Redis, HTTP, message queue) đều qua connection. Quản lý sai = bottleneck.

## 2.1 — TCP Connection Lifecycle

- 3-way handshake — SYN → SYN-ACK → ACK, tốn ~1 RTT (round-trip time)
- 4-way teardown — FIN → ACK → FIN → ACK, TIME_WAIT state (2x MSL, default 60s)
- TIME_WAIT accumulation — Server đóng nhiều connections → hàng ngàn sockets ở TIME_WAIT → port exhaustion
- CLOSE_WAIT leak — App không close connection properly → connection leak → eventually hết file descriptors
- `SO_KEEPALIVE` — TCP keepalive probe, detect dead connections, khác HTTP keep-alive
- Use case: High-traffic server có 10K connections đóng/mở mỗi giây → TIME_WAIT tích tụ → `net.ipv4.tcp_tw_reuse` hoặc connection pooling

## 2.2 — Connection Pooling Patterns

- Tại sao pool — Tạo connection tốn kém (TCP handshake + auth + TLS), pool giữ sẵn connections reuse
- Pool sizing formula — Optimal pool size ≈ number of CPU cores * 2 (cho DB, theo HikariCP author)
- Pool metrics — Active connections, idle connections, pending requests, connection wait time
- Pool exhaustion — Hết connection → request phải chờ → timeout → error cascade
- Leak detection — HikariCP `leakDetectionThreshold`, connection không được return về pool
- Multi-pool strategy — Read pool (lớn, tới read replica) + Write pool (nhỏ, tới master)
- Use case: App có 20 instances × 20 connections mỗi pool = 400 connections tới DB. PostgreSQL `max_connections` default 100 → cần PgBouncer hoặc giảm pool size

## 2.3 — Database Connection at Scale

- PgBouncer — Connection pooler đứng trước PostgreSQL, modes: session / transaction / statement pooling
- Transaction pooling — Connection chỉ bind cho 1 transaction, release ngay sau COMMIT → hiệu quả nhất
- Read-write splitting — Route SELECT tới read replica, INSERT/UPDATE/DELETE tới master, Spring `@Transactional(readOnly = true)`
- Connection per service — Mỗi microservice có pool riêng, tổng connections = sum tất cả services × instances
- Use case: 5 services × 10 instances × 20 connections = 1000 connections. PostgreSQL chỉ handle ~500 concurrent connections tốt → PgBouncer transaction pooling giảm xuống ~100 actual connections

## 2.4 — HTTP Client Connection Management

- HTTP connection pooling — `HttpClient`, `RestTemplate`, `WebClient` đều pool connections
- Connection per route — Giới hạn connections tới 1 host (Apache HttpClient: 5 per route default)
- Idle connection eviction — Connections idle quá lâu → close, tránh stale connections
- DNS caching — JVM cache DNS resolution, `networkaddress.cache.ttl`, vấn đề khi IP thay đổi (load balancer, failover)
- Timeout layers — Connect timeout (TCP handshake), Socket timeout (waiting for response), Connection request timeout (waiting for pool)
- Use case: Service A gọi Service B qua load balancer. DNS TTL = 300s nhưng LB IP đổi khi scale → requests fail trong 5 phút. Fix: giảm DNS TTL hoặc dùng service discovery

## 2.5 — Resource Limits & File Descriptors

- File descriptors — Mỗi connection = 1 fd, mỗi file mở = 1 fd, Linux default `ulimit -n 1024` → quá thấp cho server
- Tuning — `ulimit -n 65535`, `/etc/security/limits.conf`, systemd `LimitNOFILE`
- Ephemeral port range — Client side port (32768-60999 Linux), hết port → cannot connect
- Max open files per process — Process level limit, container level limit, OS level limit
- Use case: High traffic server: 10K concurrent connections + 100 open files + log files = cần ít nhất 15K file descriptors

---

# TOPIC 3: Security Patterns in Backend

> Security không phải feature riêng — nó phải được bake vào mọi layer.

## 3.1 — Authentication Patterns

- Session-based — Server lưu session, client gửi session ID cookie, sticky session problem khi scale
- Token-based (JWT) — Stateless, self-contained, server không lưu state, nhưng khó revoke individual token
- Token blacklist — Revoke JWT bằng cách lưu jti vào Redis với TTL = token expiry, trade-off stateless vs revocability
- Refresh token rotation — Refresh token dùng 1 lần, mỗi lần issue access token mới + refresh token mới, detect reuse = compromised
- OAuth2 flows — Authorization Code (web app), Client Credentials (service-to-service), PKCE (mobile/SPA)
- Use case: Microservices: API Gateway validate JWT → forward request với user context header. Service-to-service: Client Credentials grant, short-lived token

## 3.2 — Authorization Patterns

- RBAC — Role-Based Access Control, user → roles → permissions, đơn giản nhưng role explosion
- ABAC — Attribute-Based Access Control, policy dựa trên attributes (user, resource, environment, action)
- Permission-based — Fine-grained: `user:read`, `order:write`, `admin:delete`, gán permissions vào roles
- Row-level security — User chỉ thấy data thuộc về mình, DB-level (PostgreSQL RLS) hoặc app-level (WHERE clause)
- API-level authorization — Middleware/filter check permission trước khi vào controller
- Use case: Multi-tenant SaaS: mỗi request phải filter data theo `tenant_id`, quên → data leak giữa tenants

## 3.3 — API Security

- Input validation — Validate mọi input từ client, `@Valid`, whitelist > blacklist
- SQL Injection — Parameterized queries, PreparedStatement, JPA tự handle nhưng native query phải cẩn thận
- XSS — Sanitize output, Content-Security-Policy header, `HttpOnly` cookie
- CSRF — Same-site cookies, CSRF token cho form submission, không cần cho API thuần (stateless + Authorization header)
- Rate limiting — Per-user, per-IP, per-endpoint, Token bucket algorithm, response `429` + `Retry-After` header
- API key vs Bearer token — API key cho identify caller, Bearer token cho authenticate user
- Use case: Public API: Rate limit 100 req/min per API key. Internal API: mTLS giữa services, không cần API key

## 3.4 — Transport & Data Security

- mTLS — Mutual TLS, cả client và server verify certificate lẫn nhau, dùng cho service-to-service
- Encryption at rest — Encrypt data trong DB, disk encryption, application-level field encryption (PII fields)
- Encryption in transit — TLS cho mọi connection (DB, Redis, HTTP, message queue)
- Secrets rotation — Tự động rotate passwords/keys, app phải handle re-connect khi credentials đổi
- PII handling — Mask/hash PII trong logs, audit trail cho data access, GDPR compliance
- Use case: Payment service: encrypt card number at rest (AES-256), mTLS với payment gateway, mask card in logs (****1234), audit log mọi access

## 3.5 — Security Headers & CORS

- CORS deep dive — Preflight (`OPTIONS`), `Access-Control-Allow-Origin`, `Access-Control-Allow-Credentials`, wildcard (`*`) không dùng được với credentials
- Security headers — `Strict-Transport-Security` (HSTS), `X-Content-Type-Options`, `X-Frame-Options`, `Content-Security-Policy`
- Cookie security — `Secure` (HTTPS only), `HttpOnly` (no JS access), `SameSite=Strict/Lax/None`, `Domain`, `Path`
- Use case: SPA (React) ở app.example.com gọi API ở api.example.com → cần CORS config. Cookie auth: `SameSite=Lax`, `Secure`, `HttpOnly`

---

# TOPIC 4: Caching Architecture & Patterns

> Cache đúng chỗ = 10x–100x performance. Cache sai = data inconsistency, bugs khó debug.

## 4.1 — Multi-Layer Caching

- Browser cache — `Cache-Control`, `ETag`, `Last-Modified`, `304 Not Modified`
- CDN cache — Edge locations, cache static + API responses, Vary header, cache key, purge/invalidate
- API Gateway cache — Cache responses at gateway level, short TTL, bypass cho authenticated requests
- Application cache — In-process (Caffeine, Guava) vs Distributed (Redis, Memcached)
- Database cache — Query cache (PostgreSQL: shared_buffers), buffer pool
- Use case: E-commerce product page: CDN cache HTML (5min) → Gateway cache API (1min) → App cache product details (30s) → DB buffer pool. User thấy stale data tối đa 5 phút.

## 4.2 — Caching Strategies

- Cache-Aside (Lazy Loading) — App check cache → miss → query DB → put cache. Đơn giản nhất, stale data possible
- Read-Through — Cache tự query DB khi miss, app chỉ nói chuyện với cache
- Write-Through — App write cache → cache write DB (sync), data luôn consistent nhưng write chậm
- Write-Behind (Write-Back) — App write cache → cache async write DB, fast write nhưng risk data loss nếu cache crash
- Refresh-Ahead — Cache tự refresh trước khi expire, giảm cache miss nhưng phức tạp
- Use case: User profile: Cache-Aside (read >> write). Leaderboard: Write-Behind + periodic flush to DB. Inventory count: Write-Through (consistency critical)

## 4.3 — Cache Invalidation & Consistency

- TTL-based — Set expire time, đơn giản nhưng stale window = TTL
- Event-based — Data thay đổi → publish event → invalidate cache, near real-time consistency
- Versioning — Cache key chứa version, data đổi → version tăng → old key tự expire
- Cache-DB inconsistency — Write DB thành công nhưng invalidate cache thất bại → stale data
- Delete vs Update cache — Delete cache sau khi write DB (safe hơn), KHÔNG update cache (race condition)
- Use case: Order service update order status → publish event → cache service nhận event → delete cached order. Nếu event lost → TTL 30s backup invalidation

## 4.4 — Cache Problems at Scale

- Cache Stampede (Thundering Herd) — Hot key expire → 1000 requests cùng lúc query DB → DB overload
  - Solution: Mutex lock (chỉ 1 request query DB, còn lại chờ), Probabilistic early expiry, Pre-warm before expire
- Cache Penetration — Query key không tồn tại → luôn miss → luôn hit DB
  - Solution: Cache null values (short TTL), Bloom filter trước cache
- Cache Avalanche — Nhiều keys expire cùng lúc → massive DB load
  - Solution: Random TTL jitter (base TTL + random offset), staggered expiry
- Hot Key — 1 key bị read quá nhiều → 1 Redis node quá tải
  - Solution: Local cache (Caffeine) + distributed cache (Redis), replicate hot key across multiple nodes
- Big Key — 1 key chứa value quá lớn (>10KB) → network bottleneck, slow operations
  - Solution: Split value, compress, hoặc redesign data structure
- Use case: Flash sale: 100K users cùng xem 1 product → hot key. Solution: Caffeine local cache (50ms TTL) + Redis. 99% requests serve từ local cache.

## 4.5 — Cache Data Flow — Handling Missing & Stale Data

- Read path — Check L1 (local) → Check L2 (Redis) → Query DB → Populate L2 → Populate L1 → Return
- Write path — Write DB → Delete L2 cache → L1 auto-expire (short TTL). KHÔNG update cache trực tiếp
- Race condition khi đọc/ghi cùng lúc — Thread A đọc DB (old value) → Thread B ghi DB + delete cache → Thread A put old value vào cache → STALE
  - Solution: Delayed double-delete (delete cache → write DB → sleep 500ms → delete cache lần 2)
- Cache warm-up — App start → pre-load hot data vào cache, tránh cache miss storm lúc deploy
- Graceful degradation — Cache down → fallback query DB trực tiếp, circuit breaker cho cache, KHÔNG crash app
- Use case: Deploy new version: old pods stop → new pods start → cache cold → 1000 requests hit DB. Solution: readiness probe delay + cache warm-up script chạy trước khi pod nhận traffic

## 4.6 — Cache Invalidation via Pub-Sub

- Vấn đề — Service A update data → xóa cache → nhưng Service B cũng cache data đó → Service B vẫn trả stale data
- Solution: Event-based invalidation — Service A update → publish event lên message queue → mọi service subscribe → nhận event → xóa/update local cache

```text
Service A (write):
  1. UPDATE product SET price = 200 WHERE id = 1
  2. Publish event: ProductUpdated(id=1, newPrice=200) → Kafka topic "product-events"

Service B, C, D (read):
  1. Subscribe "product-events"
  2. Nhận ProductUpdated(id=1) → delete local cache key "product:1"
  3. Next request → cache MISS → query DB/API → fresh data
```

- Local cache (Caffeine) invalidation — Mỗi pod có Caffeine cache riêng. Pod A update → publish event → Pod B, C nhận event → invalidate local cache

```text
Pod A: update DB → delete Redis cache → publish event "cache-invalidate:product:1"
Pod B: receive event → caffeine.invalidate("product:1")
Pod C: receive event → caffeine.invalidate("product:1")
```

- Redis Pub-Sub — Lightweight cho cache invalidation giữa pods cùng service:
  - `PUBLISH cache-invalidate "product:1"` → tất cả subscribers nhận message → invalidate local cache
  - Không persist messages (miss nếu pod down) → cần TTL làm backup
- Kafka/RabbitMQ — Cho cross-service invalidation:
  - Persist messages, consumer groups, replay nếu cần
  - Dùng khi invalidation quan trọng (financial data, inventory)
- Combination pattern (phổ biến nhất):

```text
Write path:
  1. Write DB
  2. Delete Redis cache (L2)           ← immediate
  3. Publish event to Kafka            ← async
  4. Other services consume → delete their cache  ← eventual

Backup: TTL trên mọi cache layer       ← safety net cho missed events
```

- Use case: E-commerce: Seller update product price → publish `PriceChanged` event → Product service invalidate cache → Search service re-index → Cart service recalculate. Mỗi service manage cache riêng, decouple qua events.

---

# TOPIC 5: Database at Scale

> Database thường là bottleneck đầu tiên khi traffic tăng.

## 5.1 — Read Replica & Replication

- Master-Replica setup — Master handle writes, replicas handle reads, async replication
- Replication lag — Replica nhận data chậm hơn master vài ms-vài giây, read-after-write inconsistency
- Read-after-write consistency — User ghi data → đọc lại ngay → phải đọc từ master, không phải replica
- Failover — Master down → promote replica thành master, automatic vs manual, split-brain risk
- Use case: User update profile → redirect tới profile page → phải đọc từ master (dùng sticky session hoặc explicit routing). Sau 5s có thể đọc từ replica.

## 5.2 — Sharding & Partitioning

- Table Partitioning — Chia 1 table thành nhiều physical partitions trong cùng DB, transparent cho app
  - Range partition (by date), List partition (by region), Hash partition (by user_id)
- Database Sharding — Chia data ra nhiều DB instances, app phải biết data ở shard nào
- Shard key selection — Chọn key phân bố đều (user_id tốt, country_code xấu nếu traffic không đều)
- Hot shard — 1 shard nhận nhiều traffic hơn → overload, rebalancing shard
- Cross-shard queries — JOIN giữa 2 shards rất expensive, phải denormalize hoặc query 2 shard + merge ở app
- Consistent hashing — Add/remove shard chỉ ảnh hưởng 1/N data thay vì reshuffle toàn bộ
- Use case: Chat app: shard by `conversation_id`. User service: shard by `user_id`. Order service: shard by `user_id` (không phải `order_id`, vì query thường theo user)

## 5.3 — Query Performance

- N+1 query problem — ORM lazy load: 1 query cho list + N queries cho mỗi item. Fix: `JOIN FETCH`, `@EntityGraph`, `@BatchSize`
- Slow query identification — `log_min_duration_statement` (PostgreSQL), slow query log, `EXPLAIN ANALYZE`
- Index strategy — B-tree (default), partial index (WHERE clause), covering index (include columns), GIN (full-text search, JSONB)
- Query plan reading — Seq Scan (bad cho big table), Index Scan, Bitmap Index Scan, Nested Loop vs Hash Join
- Bulk operations — Batch INSERT (`VALUES (...), (...), (...)`) thay vì loop, COPY command, `spring.jpa.properties.hibernate.jdbc.batch_size`
- Use case: Dashboard load: 1 query lấy 50 orders + 50 queries lấy customer cho mỗi order = 51 queries (N+1). Fix: `JOIN FETCH` = 1 query

## 5.4 — Data Consistency Patterns

- Strong consistency — Read luôn thấy write mới nhất, single DB dễ, distributed DB khó
- Eventual consistency — Data sẽ consistent "eventually" (vài ms tới vài giây), acceptable cho nhiều use case
- Optimistic locking — Version field (`@Version`), conflict detected at write time, retry on `OptimisticLockException`
- Pessimistic locking — `SELECT ... FOR UPDATE`, lock row khi read, block concurrent writes
- Distributed transactions — 2PC: coordinator → prepare all → commit all. Blocking, slow. Tránh nếu có thể
- Saga pattern — Chuỗi local transactions + compensating actions, choreography (event-based) vs orchestration (coordinator)
- Use case: Payment: debit account A → credit account B. Single DB: `@Transactional`. Cross-service: Saga (debit → event → credit, nếu credit fail → compensate refund)

## 5.5 — Distributed Locking

- Vấn đề — `synchronized` và `ReentrantLock` chỉ lock trong 1 JVM. Khi có 3 pods cùng chạy → 3 JVM riêng → lock thường không chặn được

```text
Pod A: deduct inventory (stock = 1)    ← cả 3 pods đọc stock = 1
Pod B: deduct inventory (stock = 1)    ← cùng lúc
Pod C: deduct inventory (stock = 1)    ← oversell!
```

- Redis-based Distributed Lock — Dùng Redis làm "trọng tài" vì mọi pod connect cùng 1 Redis:

```text
// Acquire lock: SET key NX EX (chỉ set nếu key chưa tồn tại + TTL)
SET "lock:inventory:product-1" "pod-a-uuid" NX EX 30
// NX = chỉ set nếu chưa có (Not eXists)
// EX 30 = hết hạn sau 30 giây (tránh lock forever nếu pod crash)

// Nếu return OK → acquired lock → process → release
// Nếu return nil → lock đã bị pod khác giữ → retry hoặc fail

// Release lock: chỉ xóa nếu value = pod-a-uuid (tránh xóa lock của pod khác)
if redis.get("lock:inventory:product-1") == "pod-a-uuid" then
    redis.del("lock:inventory:product-1")
```

- TTL quan trọng — Pod acquire lock → crash → không release → lock bị giữ forever. TTL = safety net, lock tự hết hạn
- Vấn đề TTL — TTL = 30s nhưng processing mất 35s → lock hết hạn → Pod B acquire → 2 pods cùng process → conflict. Solution: lock renewal (extend TTL khi đang process)
- Redlock Algorithm (Redis author đề xuất) — Lock trên N Redis instances (ví dụ 5), acquire majority (3/5) → lock thành công. Chống single Redis failure. Controversial: có tranh cãi về correctness
- Redisson (Java library) — High-level abstraction cho distributed lock:

```java
RLock lock = redisson.getLock("lock:inventory:product-1");
try {
    if (lock.tryLock(5, 30, TimeUnit.SECONDS)) {  // wait 5s, hold 30s
        // critical section: deduct inventory
    }
} finally {
    lock.unlock();
}
```

  - Auto-renewal (watchdog): Redisson tự extend TTL khi thread đang hold lock
  - Reentrant: cùng thread acquire lại lần 2 → OK (counter tăng)
  - Fair lock: queue-based, FIFO ordering
- Database-based lock — `SELECT ... FOR UPDATE` hoặc dedicated lock table. Đơn giản nhưng tạo DB bottleneck
- Khi nào cần distributed lock:
  - Inventory deduction (tránh oversell)
  - Scheduled job (chỉ 1 pod chạy cron, không phải tất cả)
  - Payment processing (tránh charge 2 lần)
  - Rate limiting per-user across pods
- Khi nào KHÔNG cần — Nếu idempotent operations đủ (ví dụ: `SET balance = 100` thay vì `SET balance = balance - 10`), hoặc dùng optimistic locking (`@Version`)
- Use case: Flash sale 1000 items, 10K users, 3 pods. Mỗi pod nhận request → `tryLock("lock:product-1")` → check stock > 0 → deduct → release lock. Không lock → oversell.

## 5.6 — Database Migration & Schema Evolution

- Zero-downtime migration — Expand-and-contract pattern: add new column → deploy code dùng cả old+new → migrate data → drop old column
- Backward compatible changes — Add column (OK), rename column (BREAKING), drop column (BREAKING)
- Large table migration — Add index `CONCURRENTLY` (PostgreSQL, không lock table), backfill data in batches
- Feature flags — Deploy code hỗ trợ old + new schema, toggle feature flag khi data migration xong
- Use case: Rename column `name` → `full_name`: 1) Add `full_name` column. 2) Deploy code write cả hai. 3) Backfill old rows. 4) Deploy code read `full_name` only. 5) Drop `name`.

---

# TOPIC 6: Pagination & Data Fetching

> Pagination sai = performance disaster. API trả 1 triệu rows = server chết.

## 6.1 — Offset-Based Pagination

- `LIMIT` + `OFFSET` — Đơn giản, `?page=3&size=20` → `OFFSET 40 LIMIT 20`
- Performance problem — `OFFSET 1000000` vẫn phải scan 1M rows rồi bỏ, càng về sau càng chậm
- Count query — `SELECT COUNT(*)` riêng để biết total pages, tốn thêm 1 query, có thể cache count
- Inconsistency — Page 1 query xong, data insert → page 2 có thể trùng hoặc skip items
- Use case: Admin dashboard, internal tools (ít data, cần jump tới page N). KHÔNG dùng cho user-facing infinite scroll

## 6.2 — Cursor-Based Pagination (Keyset)

- Dùng last item's ID/timestamp làm cursor — `WHERE id > :lastId ORDER BY id LIMIT 20`
- Performance — Luôn O(1) vì dùng index scan, không phụ thuộc vào "page number"
- Encoding cursor — Base64 encode cursor value, client không cần biết internal structure
- Limitation — Không thể jump tới "page 5", chỉ forward/backward, sort phải có index
- Composite cursor — Sort by `created_at, id` → cursor = `(created_at, id)` tuple
- Use case: Social feed (infinite scroll), chat history, activity log. Twitter, Facebook feed đều dùng cursor-based.

## 6.3 — Pagination in Distributed Systems

- Aggregation across services — Service A có users, Service B có orders. "List users with their latest order" → query 2 services → merge → paginate ở API Gateway
- Fan-out pagination — Query N shards, mỗi shard trả top K, merge + sort + take top K globally
- Over-fetching — Query mỗi shard `LIMIT page_size x 2` để đảm bảo đủ data sau merge
- Use case: Search results across 10 shards: query mỗi shard top 20 → merge 200 results → sort → return top 20

## 6.4 — Efficient Data Fetching

- Projection — `SELECT` chỉ columns cần thiết, DTO projection trong JPA (interface-based hoặc class-based)
- Lazy vs Eager loading — Default lazy cho `@OneToMany`, eager cho `@ManyToOne`. Hiểu khi nào override
- Batch fetching — `@BatchSize(size=25)`, fetch related entities in batches thay vì 1-by-1
- Data loader pattern — Batch + cache requests trong 1 execution cycle, giải quyết N+1 cho GraphQL
- API response shaping — Cho client chọn fields: `?fields=id,name,email` hoặc GraphQL
- Use case: Mobile app cần 5 fields, web cần 20 fields → cùng API nhưng dùng field selection → giảm bandwidth cho mobile

---

# TOPIC 7: Message Queue & Kafka Deep Dive

> Async communication là xương sống của microservices. Kafka là de-facto standard cho event streaming.

## 7.1 — Message Queue Fundamentals

- Point-to-point (Queue) — 1 message → 1 consumer, task distribution, RabbitMQ default
- Pub-Sub (Topic) — 1 message → N subscribers, event broadcasting, Kafka default
- Delivery guarantees — At-most-once (fire and forget), At-least-once (ack after process, may duplicate), Exactly-once (hardest)
- Message ordering — Queue: FIFO (mostly). Kafka: ordering per partition only
- Dead Letter Queue (DLQ) — Messages fail N times → move to DLQ → manual review/reprocess
- Backpressure — Consumer slower than producer → queue grows → memory/disk limit → producer phải slow down hoặc drop
- Use case: Order placed → publish event → inventory service (deduct stock) + email service (send confirmation) + analytics (track). Mỗi service consume independently.

## 7.2 — Kafka Architecture

- Broker — Kafka server, cluster có nhiều brokers, data replicated across brokers
- Topic — Logical channel cho messages, chia thành partitions
- Partition — Ordered, immutable sequence of records, unit of parallelism
- Offset — Position of record trong partition, consumer track offset (committed offset)
- Replication — Mỗi partition có leader + N replicas, ISR (In-Sync Replicas), leader fail → replica takeover
- ZooKeeper / KRaft — ZooKeeper quản lý metadata (legacy), KRaft mode (Kafka 3.x+, self-managed metadata)
- Use case: Topic `orders` có 12 partitions, 3 brokers → mỗi broker host 4 partitions. Replication factor = 3 → mỗi partition có 2 replicas.

## 7.3 — Kafka Consumer & Threading

- Consumer Group — N consumers trong 1 group chia nhau partitions, 1 partition → chỉ 1 consumer trong group
- Partition assignment — Range, RoundRobin, Sticky, CooperativeSticky assignor
- Max parallelism = số partitions — 12 partitions → tối đa 12 consumers trong 1 group. Consumer thứ 13 idle.
- Consumer thread model — 1 consumer = 1 thread poll + process. Multi-thread processing: poll → submit to thread pool → manual commit
- Commit strategies — Auto-commit (risky, may lose messages), Manual sync commit (safe, slow), Manual async commit (fast, may duplicate on failure)
- Rebalancing — Consumer join/leave group → partition reassignment → pause processing → resume. Minimize bằng static membership
- Use case: Order processing: 12 partitions → 12 consumer instances (1 per pod). Peak traffic: mỗi consumer poll batch 500 records → process in thread pool (10 threads) → manual commit

## 7.4 — Kafka Producer & Partition Strategy

- Partition key — Messages with same key → same partition → guaranteed ordering
- Default partitioner — Key present: `hash(key) % num_partitions`. No key: round-robin
- Custom partitioner — Route messages theo business logic (ví dụ: priority messages → partition 0)
- Producer acks — `acks=0` (fire and forget), `acks=1` (leader wrote), `acks=all` (all ISR wrote, safest)
- Batching — `batch.size` + `linger.ms`, batch messages trước khi send → giảm network calls → tăng throughput
- Idempotent producer — `enable.idempotence=true`, producer retry không tạo duplicate messages
- Use case: Payment events: key = `transaction_id`, acks=all, idempotent=true. Log events: key = null (round-robin), acks=1 (acceptable loss)

## 7.5 — Kafka Error Handling & Retry

- Retry topic pattern — Message fail → retry topic (with delay) → retry N times → DLQ
- Non-blocking retry — Spring Kafka `@RetryableTopic`, tạo retry topics tự động (`topic-retry-0`, `topic-retry-1`, `topic-dlt`)
- Blocking vs Non-blocking retry — Blocking: consumer dừng poll, ảnh hưởng throughput. Non-blocking: retry topic, consumer tiếp tục poll
- Poison pill — 1 message luôn fail → block partition (nếu blocking retry), phải skip hoặc move to DLQ
- Error handler — `SeekToCurrentErrorHandler` (retry in-place), `DeadLetterPublishingRecoverer` (move to DLQ)
- Use case: Email service consume `notification` topic. Send email fail (SMTP down) → retry 3 times with backoff (1s, 5s, 30s) → DLQ. Ops team review DLQ and re-publish khi SMTP up.

## 7.6 — RabbitMQ vs Kafka — When to Use

- Kafka — Event log, high throughput (millions/sec), replay messages, long retention, event sourcing
- RabbitMQ — Task queue, complex routing (exchanges), low latency, message-level ack, traditional messaging
- Kafka + RabbitMQ combo — Kafka cho event backbone, RabbitMQ cho specific task queues
- Use case: Audit log, analytics, CDC → Kafka. Email sending, PDF generation, notification dispatch → RabbitMQ

---

# TOPIC 8: Event-Driven Architecture & Patterns

> Events decouple services, nhưng đi kèm complexity. Phải hiểu patterns để tránh data chaos.

## 8.1 — Event Types

- Domain Event — Something happened in business domain: `OrderPlaced`, `PaymentCompleted`, `UserRegistered`
- Integration Event — Event published cho external services consume, versioned, backward compatible
- Command — Request to do something: `PlaceOrder`, `SendEmail`. 1 sender → 1 handler
- Event vs Command — Event: past tense, multiple consumers, producer không biết ai consume. Command: imperative, 1 consumer, sender expects handling
- Use case: `OrderPlaced` (event) → Inventory service (deduct stock) + Notification service (send email). `SendEmail` (command) → Email service only.

## 8.2 — Event Sourcing

- Store events, not state — Thay vì `balance = 100`, lưu: `Deposited(50)`, `Deposited(80)`, `Withdrawn(30)` → replay = 100
- Event Store — Append-only log, events immutable, Kafka hoặc specialized DB (EventStoreDB)
- Projections — Build read model từ events, multiple projections cho different views
- Snapshots — Periodically save current state, replay only từ snapshot → giảm rebuild time
- Temporal queries — "Account balance tại thời điểm 2024-01-15?" → replay events tới thời điểm đó
- Use case: Banking: mọi transaction là event, audit trail miễn phí, có thể reconstruct balance tại bất kỳ thời điểm nào

## 8.3 — CQRS (Command Query Responsibility Segregation)

- Write model — Optimized cho writes, normalized, domain logic, strong consistency
- Read model — Optimized cho reads, denormalized, multiple views, eventual consistency
- Sync read model — Event handler listen domain events → update read model (projection)
- Separate databases — Write dùng PostgreSQL (relational, ACID). Read dùng Elasticsearch (search), Redis (cache), MongoDB (flexible views)
- Use case: E-commerce: Write model (Order aggregate, normalized). Read model: product search (Elasticsearch), order history (MongoDB), dashboard (materialized view in PostgreSQL)

## 8.4 — Saga Pattern in Practice

- Choreography — Services communicate qua events, không có central coordinator
  - `OrderService` → `OrderCreated` → `PaymentService` → `PaymentCompleted` → `InventoryService` → `StockReserved` → `OrderService` → `OrderConfirmed`
  - Compensating: `PaymentFailed` → `OrderService` → `OrderCancelled`
- Orchestration — Central coordinator (Saga orchestrator) gọi từng service theo thứ tự
  - Orchestrator: create order → call payment → call inventory → confirm order. Fail → compensate in reverse
- Choreography vs Orchestration — Choreography: simple, decoupled, hard to debug. Orchestration: centralized logic, easier to monitor, single point of failure
- Use case: 3-step booking: Reserve flight → Reserve hotel → Charge payment. Nếu payment fail → cancel hotel → cancel flight. Dùng orchestration vì logic phức tạp.

## 8.5 — Outbox Pattern & Dual-Write Problem

- Dual-write problem — Write DB + publish event: DB success but event publish fail → inconsistency
- Outbox pattern — Write business data + event vào cùng DB transaction (outbox table). Background worker poll outbox → publish event
- CDC (Change Data Capture) — Debezium đọc DB WAL (Write-Ahead Log) → publish changes lên Kafka. Không cần polling.
- Transactional outbox + CDC — Safest: `@Transactional` ghi order + outbox → Debezium capture outbox changes → Kafka
- Use case: Order service: `BEGIN TRANSACTION` → `INSERT order` → `INSERT outbox_event(OrderCreated)` → `COMMIT`. Debezium → Kafka. Inventory service consume event.

## 8.6 — Idempotency in Event Processing

- Tại sao cần — At-least-once delivery → consumer có thể nhận duplicate messages
- Idempotency key — `event_id` hoặc `message_id`, lưu processed IDs, check trước khi process
- Natural idempotency — `SET balance = 100` (idempotent) vs `SET balance = balance + 10` (NOT idempotent)
- Deduplication table — `INSERT INTO processed_events(event_id) ON CONFLICT DO NOTHING`, check affected rows
- Idempotent operations — Upsert thay vì insert, conditional update (`UPDATE ... WHERE version = :expected`)
- Use case: Payment consumer nhận `PaymentRequested` event. Duplicate event → check `payment_id` trong processed table → already exists → skip. Tránh charge customer 2 lần.

---

# TOPIC 9: Load Balancing & Traffic Management

> Traffic không tự phân bổ đều. Load balancer quyết định app có scale được không.

## 9.1 — Load Balancing Fundamentals

- Layer 4 (Transport) — Route dựa trên IP + Port, nhanh, không hiểu HTTP content (TCP/UDP level)
- Layer 7 (Application) — Route dựa trên URL path, headers, cookies, HTTP-aware, flexible nhưng chậm hơn L4
- DNS-based — Route ở DNS level (Route 53 weighted routing), simple nhưng TTL caching → slow failover
- Client-side — Client biết danh sách servers, tự chọn (gRPC, service mesh), không cần central LB
- Use case: CDN (DNS-based, geolocation) → ALB (L7, path-based routing: `/api/*` → backend, `/static/*` → S3) → Internal: client-side LB (gRPC)

## 9.2 — Load Balancing Algorithms

- Round Robin — Đơn giản, chia đều, không consider server capacity hoặc current load
- Weighted Round Robin — Server mạnh hơn nhận nhiều traffic hơn (weight 3 vs weight 1)
- Least Connections — Route tới server có ít active connections nhất, tốt cho long-lived connections
- IP Hash — Cùng IP luôn tới cùng server, pseudo-sticky, vấn đề khi server add/remove
- Consistent Hashing — Minimize disruption khi add/remove servers, dùng cho cache routing
- Random — Surprisingly effective cho large cluster, O(1), no state needed
- Use case: API servers (stateless): Round Robin. WebSocket server: Least Connections. Cache cluster: Consistent Hashing.

## 9.3 — Scaling Strategies

- Horizontal scaling — Thêm instances, cần stateless app, load balancer phân traffic
- Vertical scaling — Nâng cấp hardware (CPU, RAM), giới hạn vật lý, downtime khi upgrade
- Auto-scaling — Scale based on metrics: CPU > 70%, request queue > 100, custom metrics
- Scale-up delay — Từ trigger tới instance ready: VM (2-5 min), Container (10-30s), serverless (ms)
- Cool-down period — Sau scale-up, chờ N phút trước khi scale-down, tránh flapping
- Pre-scaling — Schedule scale-up trước peak hours (ví dụ 8AM mỗi ngày)
- Use case: E-commerce flash sale 9PM: pre-scale lên 50 pods lúc 8:45PM → HPA auto-scale nếu vượt → scale-down lúc 11PM

## 9.4 — Traffic Patterns & Handling

- Graceful shutdown — Nhận SIGTERM → stop accepting new requests → drain in-flight requests → shutdown
- Connection draining — Load balancer chờ existing connections xong trước khi remove instance (deregistration delay)
- Blue-Green deployment — 2 environments (blue = current, green = new), switch traffic 100% at once
- Canary deployment — Route 5% traffic → new version, monitor → gradually increase → 100%
- Feature flags — Same deployment, toggle features per-user/percentage, LaunchDarkly, Unleash
- Use case: Critical payment service: Canary deploy (1% traffic → monitor error rate 30 min → 10% → 50% → 100%). Rollback: switch traffic back to old version.

## 9.5 — Rate Limiting & Throttling

- Token Bucket — Bucket chứa N tokens, mỗi request lấy 1 token, refill rate = R tokens/second
- Sliding Window — Count requests trong window (ví dụ: last 60 seconds), chính xác hơn fixed window
- Fixed Window — Count requests per minute/hour, simple nhưng burst ở ranh giới window
- Leaky Bucket — Queue requests, process ở fixed rate, smooth traffic nhưng delay under burst
- Distributed rate limiting — Redis `INCR` + `EXPIRE`, Lua script atomic, share state across instances
- Response — `429 Too Many Requests` + `Retry-After` header + `X-RateLimit-Remaining` header
- Use case: Public API: 100 requests/min per API key (sliding window). Internal: 10K requests/min per service (token bucket). Login endpoint: 5 attempts/min per IP (fixed window, prevent brute force)

---

# TOPIC 10: Resilience, Observability & Production Readiness

> Production không phải "deploy xong là xong". Phải chuẩn bị cho failure, monitor, và recover.

## 10.1 — Resilience Patterns

- Circuit Breaker — Closed (normal) → Open (fail fast) → Half-Open (test), Resilience4j `@CircuitBreaker`
  - Config: failure rate threshold (50%), wait duration in open (30s), sliding window size (10 calls)
- Retry with Backoff — Exponential backoff + jitter: retry sau 1s, 2s, 4s + random(0-1s). Tránh retry storm
- Timeout — Set timeout MỌI external call. Connect timeout (2s) + Read timeout (5s) + Overall timeout (10s)
- Bulkhead — Isolate thread pool per dependency. Service A chậm → chỉ A's thread pool hết → B, C không ảnh hưởng
- Fallback — Circuit open → return cached data / default response / degraded feature
- Use case: Payment gateway timeout: Retry 3 times (1s, 2s, 4s) → Circuit open → Fallback: "Payment processing, please check back later" → Background job retry

## 10.2 — Observability: Logging

- Structured logging — JSON format: `{"timestamp":"...", "level":"INFO", "traceId":"abc123", "message":"Order created", "orderId":"456"}`
- Log levels — ERROR (action needed), WARN (unexpected but handled), INFO (business events), DEBUG (dev details)
- Correlation ID / Trace ID — Propagate qua services, filter logs cho 1 request across hệ thống
- Log aggregation — ELK (Elasticsearch + Logstash + Kibana), Loki + Grafana, centralized search
- What to log — Business events (order created, payment failed), errors with context, external call latency. NOT: PII, passwords, full request body
- Log sampling — High traffic: log 10% INFO, 100% ERROR. Tránh log storage cost explosion
- Use case: User report "payment failed" → support team search by `userId` → find trace ID → filter all logs across 5 services → identify root cause in 2 minutes

## 10.3 — Observability: Metrics

- RED method (request-driven) — Rate (req/s), Errors (error rate %), Duration (latency histogram)
- USE method (resource-driven) — Utilization (CPU %), Saturation (queue depth), Errors (error count)
- Key metrics — p50/p95/p99 latency, error rate, throughput (RPS), saturation (thread pool usage, connection pool usage)
- Prometheus + Grafana — Prometheus scrape metrics endpoint (`/actuator/prometheus`), Grafana visualize dashboards
- Custom metrics — Micrometer `Counter`, `Gauge`, `Timer`, `DistributionSummary`
- SLI / SLO / SLA — SLI: "99.5% requests < 200ms". SLO: "target 99.9% availability". SLA: "contract: 99.5% uptime, penalty if breached"
- Use case: Dashboard: request rate trending up → thread pool utilization 90% → p99 latency spike from 100ms to 2s → alert fires → auto-scale triggered

## 10.4 — Observability: Distributed Tracing

- Trace — End-to-end journey of 1 request across services, unique Trace ID
- Span — 1 unit of work within a trace (1 service call, 1 DB query), parent-child relationship
- Context propagation — Trace ID + Span ID propagate via HTTP headers (`traceparent`), message queue headers
- OpenTelemetry — Vendor-neutral standard, auto-instrument (Spring Boot, JDBC, HTTP client), export to Jaeger/Zipkin/Datadog
- Sampling — Head-based (decide at start: sample 10%), Tail-based (decide after: sample all errors + slow requests)
- Use case: API request: Gateway (50ms) → Auth Service (20ms) → Order Service (30ms) → DB query (15ms) → Kafka publish (5ms). Total: 120ms. Tracing shows DB query on Order Service is slow → optimize query

## 10.5 — Health Checks & Graceful Operations

- Liveness probe — "Is app alive?" Check: process running, not deadlocked. Fail → Kubernetes restart pod
- Readiness probe — "Can app serve traffic?" Check: DB connected, cache connected, warmup done. Fail → remove from load balancer
- Startup probe — "Has app finished starting?" Dùng cho slow-starting apps, tránh liveness probe kill app đang start
- Graceful shutdown — SIGTERM → stop accepting new requests → complete in-flight requests (30s grace period) → SIGKILL
- Dependency health — `/actuator/health` check DB, Redis, Kafka connections. Show status per dependency
- Use case: Deploy new version: new pod starts → startup probe passes → readiness probe passes (DB + cache connected + warm-up done) → load balancer routes traffic. Old pod: SIGTERM → drain connections (30s) → shutdown.

## 10.6 — Kubernetes & Container Operations

- Pod — 1+ containers, shared network, ephemeral (có thể bị kill bất kỳ lúc nào)
- Deployment — Declarative desired state, rolling update (1 pod at a time), rollback
- Service — Stable DNS name cho pods, ClusterIP (internal), LoadBalancer (external)
- HPA (Horizontal Pod Autoscaler) — Scale pods theo CPU, memory, custom metrics (request queue depth)
- Resource requests/limits — Request: guaranteed resources. Limit: max allowed. OOMKilled khi vượt memory limit
- Pod Disruption Budget (PDB) — "Always keep at least 2 pods running", prevent disruptive operations
- Use case: Payment service: 3 replicas min, PDB minAvailable=2, HPA max=20 based on CPU, memory limit 512Mi, readiness probe on `/actuator/health`, graceful shutdown 30s

## 10.7 — Capacity Planning & Load Testing

- Load testing types — Smoke (sanity), Load (expected traffic), Stress (find breaking point), Soak (long duration, find memory leaks), Spike (sudden traffic burst)
- Tools — k6 (JS scripting, modern), Gatling (Scala, good reporting), JMeter (Java, GUI, legacy)
- Metrics to capture — Throughput (RPS), Latency (p50/p95/p99), Error rate, Resource utilization (CPU, memory, connections)
- Capacity formula — Required instances = (Peak RPS × Avg latency) / Threads per instance. Add 30% headroom
- Chaos Engineering — Inject failures: kill pods, add latency, block network, fill disk. Tools: Chaos Monkey, Litmus, Gremlin
- Game day — Simulate production incidents in staging, practice incident response, find gaps in monitoring/alerting
- Use case: Black Friday prep: load test at 3× normal traffic → find DB connection pool exhaustion at 2.5× → increase pool + add PgBouncer → re-test → passes at 4× → ready
