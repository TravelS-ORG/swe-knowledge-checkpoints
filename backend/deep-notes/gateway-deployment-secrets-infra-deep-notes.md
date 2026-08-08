# Gateway, Deployment & Secrets — Infra Deep Notes

> Tổng hợp: Akamai (Edge/CDN), Kong API Gateway, Nginx/HAProxy, Canary Deployment, LaunchDarkly Feature Flags, HashiCorp Vault Secrets.  
> Mục tiêu: hiểu request đi qua đâu, mỗi layer làm gì, deploy/release khác nhau thế nào, và secrets được quản lý an toàn ra sao.

---

## 0. Bức tranh tổng thể — request đi qua đâu?

```text
User (browser/mobile)
        |
        v
+-----------------------+
| AKAMAI Edge / CDN     |  <- lớp ngoài cùng, gần user nhất
| - CDN cache static    |     WAF, DDoS protection, TLS termination
| - WAF / DDoS          |
+-----------------------+
        |
        v
+-----------------------+
| KONG API Gateway      |  <- external gateway của NAB
| - Auth / JWT          |     routing, rate-limit, plugins
| - Rate limit          |
| - Routing             |
+-----------------------+
        |
        v
+-----------------------+
| NGINX / HAProxy       |  <- reverse proxy / internal load balancer
| Load Balancer         |     HAProxy = internal gateway/load balancer
+-----------------------+
        |
        v
+-----------------------+          +-----------------------+
| Microservice          | <------> | LaunchDarkly          |
| ms_fc_workbench       |          | feature flags         |
|                       |          | runtime toggle        |
| đọc secrets           |
+-----------------------+          +-----------------------+
        |
        v
+-----------------------+
| HashiCorp Vault       |
| secrets: db password, |
| API keys, certs       |
+-----------------------+

Canary Deployment = chiến lược roll out version mới ở tầng microservice / load balancer.
```

**NAB standard trong note:**

| Area | Standard |
|---|---|
| External API Gateway | Kong |
| Internal API Gateway / LB | HAProxy |
| Secrets | HashiCorp Vault, migrate khỏi AWS Secrets Manager / SSM |

---

## Phân biệt 3 khái niệm hay nhầm

```text
Deploy   : đưa code lên server / Kubernetes.
Release  : cho user thấy tính năng.
Gateway  : cửa ngõ traffic đi vào hệ thống.

Canary deploy code + LaunchDarkly release feature = tách biệt 2 loại rủi ro:
- Rủi ro code mới bị lỗi runtime.
- Rủi ro feature mới gây ảnh hưởng business/user.
```

Ví dụ dễ nhớ:

```text
Deploy v2: code v2 đã nằm trên server.
Release feature: bật flag để user thật sự dùng chức năng mới.

=> Có thể deploy code trước, nhưng feature vẫn OFF.
=> Khi sẵn sàng mới bật flag cho 5% user, 25%, 50%, 100%.
```

---

## Layered security — defense in depth

```text
Akamai WAF/DDoS  ->  Kong auth/rate-limit  ->  Nginx/HAProxy TLS/LB  ->  App  ->  Vault secrets
(edge)              (gateway)                 (proxy)                  (logic)  (data/secrets)

Mỗi lớp là 1 rào chắn. Nếu 1 lớp thủng, vẫn còn lớp sau.
```

Ví dụ:

| Layer | Bảo vệ gì? |
|---|---|
| Akamai | Chặn DDoS, bot, WAF, cache static content |
| Kong | Auth, JWT/OAuth2, rate limit, routing, logging |
| Nginx/HAProxy | Load balancing, health check, TLS/internal routing |
| App | Business validation, authorization, input validation |
| Vault | Không hardcode secrets, cấp secret runtime, audit access |

---

# 1. Akamai — Edge Platform / CDN

## Akamai là gì?

Akamai là **CDN + Edge Security Platform**. Nó nằm giữa user và hệ thống backend, chạy trên nhiều edge locations gần user.

```text
Không có Akamai:
User (Sydney) ---------------------> Origin Server (US)
                  ~200ms latency, mọi request đi tới origin

Có Akamai:
User (Sydney) -> Akamai Edge (Sydney) -> Origin Server (US, chỉ khi cache miss)
                 ~5ms cache hit          dynamic content mới đi tiếp
```

## Akamai giải quyết vấn đề gì?

| Chức năng | Mô tả |
|---|---|
| CDN caching | Cache static assets: JS, CSS, images ở edge gần user |
| WAF | Chặn SQL injection, XSS, OWASP Top 10 |
| DDoS protection | Hấp thụ traffic lớn ở edge, tránh đẩy hết vào origin |
| TLS termination | Xử lý HTTPS handshake ở edge |
| Bot management | Phân biệt bot tốt/xấu |
| Rate limiting | Giới hạn request ở tầng edge |

## Vị trí trong flow

```text
Akamai = lớp NGOÀI CÙNG, trước cả Kong.

Static content:
User -> Akamai -> trả từ cache, không tới backend.

Dynamic API:
User -> Akamai -> Kong -> Nginx/HAProxy -> Microservice.
```

**Mental model:** Akamai giống “cổng ngoài thành phố”, xử lý traffic lớn và request nguy hiểm trước khi vào hệ thống chính.

---

# 2. Kong — API Gateway External

## Kong là gì?

Kong là **API Gateway**, tức là “cửa ngõ” duy nhất cho API request đi vào hệ thống. Thay vì client gọi thẳng từng microservice, client gọi Kong, rồi Kong route request đến service phù hợp.

```text
Không có gateway:
Client -> Service A  (auth riêng, rate limit riêng)
Client -> Service B  (auth riêng, rate limit riêng)
Client -> Service C  (auth riêng, rate limit riêng)
=> Mỗi service tự làm auth/logging/rate-limit -> code lặp, không nhất quán.

Có Kong Gateway:
Client -> Kong -> Service A
              -> Service B
              -> Service C
Kong lo tập trung: auth, rate limit, logging, routing, plugins.
```

## Concepts của Kong

| Concept | Nghĩa |
|---|---|
| Service | Upstream backend / microservice thật sự |
| Route | Rule map request path/host/method vào Service |
| Plugin | Chức năng gắn thêm: auth, rate limit, logging, CORS, transform header/body |
| Consumer | Client gọi API, thường có credential/API key/JWT |
| Upstream | Nhóm target để load balance |

## Ví dụ cấu hình declarative — `kong.yml`

```yaml
services:
  - name: fc-workbench-service
    url: http://ms-fc-workbench.internal:8080    # upstream microservice
    routes:
      - name: transactions-route
        paths:
          - /api/v1/transactions
        methods: [GET, POST]
    plugins:
      - name: rate-limiting
        config:
          minute: 100                            # max 100 req/phút
          policy: local
      - name: jwt                                # JWT auth
      - name: cors
      - name: request-transformer
        config:
          add:
            headers:
              - "X-Gateway: kong"
```

## Kong plugins phổ biến

| Plugin | Chức năng |
|---|---|
| `jwt` / `oauth2` | Authentication |
| `rate-limiting` | Giới hạn tốc độ request |
| `acl` | Authorization theo consumer group |
| `cors` | Cross-origin |
| `request-transformer` / `response-transformer` | Sửa header/body |
| `prometheus` | Metrics |
| `correlation-id` | Trace request qua nhiều service |

## Kong vs Nginx

```text
Nginx:
- Reverse proxy / web server thuần.
- Cấu hình bằng file.
- Mạnh về HTTP/static content/load balancing cơ bản.
- Ít API-aware hơn Kong.

Kong:
- Built on top of Nginx/OpenResty + Lua.
- Có plugin ecosystem.
- Có Admin API, consumer management, DB-backed config.
- Kong = Nginx + API management layer.
```

**Mental model:** Kong là “cổng API thông minh”, biết auth, biết consumer, biết plugin, biết route request đến đúng service.

---

# 3. Nginx / HAProxy — Reverse Proxy & Load Balancer

## Nginx làm gì trong kiến trúc?

```text
Reverse Proxy  : nhận request từ client/gateway -> forward tới backend, giấu backend thật.
Load Balancer  : phân phối request tới nhiều instance backend.
Static Server  : serve static files trực tiếp.
TLS termination: xử lý HTTPS.
```

Trong note: **NAB dùng HAProxy làm internal gateway/load balancer**. Nginx thường mạnh về reverse proxy/static content, còn HAProxy mạnh về load balancing và health check.

## Ví dụ cấu hình Nginx

```nginx
# Reverse proxy + load balancing
upstream fc_workbench_backend {
    least_conn;                          # thuật toán: ít connection nhất
    server 10.0.1.10:8080 weight=3;      # instance 1 nhận nhiều hơn
    server 10.0.1.11:8080 weight=1;      # instance 2
    server 10.0.1.12:8080 backup;        # chỉ dùng khi server kia down
}

server {
    listen 443 ssl;
    server_name api.nab.com.au;

    ssl_certificate     /etc/nginx/certs/nab.crt;
    ssl_certificate_key /etc/nginx/certs/nab.key;

    location /api/v1/transactions {
        proxy_pass http://fc_workbench_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Health check / timeout
        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    # Serve static trực tiếp, không tới backend
    location /static/ {
        root /var/www;
        expires 7d;
    }
}
```

## Load balancing algorithms

| Algorithm | Cách hoạt động |
|---|---|
| `round-robin` | Lần lượt từng server, thường là default |
| `least_conn` | Gửi tới server có ít connection nhất |
| `ip_hash` | Cùng IP → cùng server, dùng cho session stickiness |
| `weight` | Server mạnh nhận nhiều request hơn |

## Nginx vs HAProxy

```text
Nginx   : web server + reverse proxy + load balancer, mạnh về HTTP/static content.
HAProxy : chuyên load balancer, mạnh về TCP/HTTP, health check tốt hơn.

NAB chọn HAProxy làm internal gateway/load balancer.
```

---

# 4. Canary Deployment — chiến lược roll out an toàn

## Vấn đề: deploy version mới có thể có bug

```text
Big Bang deploy nguy hiểm:
v1 (100% traffic) ----replace----> v2 (100% traffic)
Nếu v2 có bug -> TẤT CẢ user bị ảnh hưởng ngay.
```

## Canary: roll out từ từ, quan sát metric

```text
Bước 1: v1 (95%) + v2 (5%)      <- chỉ 5% user thấy v2
        monitor: error rate, latency, CPU, memory, business metrics

Bước 2: v1 (75%) + v2 (25%)     <- nếu ổn thì tăng dần

Bước 3: v1 (50%) + v2 (50%)

Bước 4: v2 (100%)               <- full rollout

Nếu bất kỳ bước nào lỗi -> rollback về v1 ngay.
Chỉ một phần nhỏ user bị ảnh hưởng.
```

> “Canary” = chim hoàng yến thợ mỏ mang xuống hầm. Nếu khí độc lan rộng, chim bị ảnh hưởng trước → cảnh báo sớm.

## So sánh deployment strategies

| Strategy | Cách làm | Ưu | Nhược |
|---|---|---|---|
| Recreate | Tắt v1, bật v2 | Đơn giản | Downtime |
| Rolling | Thay từng instance | Không downtime | v1 + v2 chạy lẫn lộn |
| Blue-Green | 2 môi trường song song, switch 1 phát | Rollback tức thì | Tốn 2x tài nguyên |
| Canary | Roll out % traffic tăng dần | An toàn nhất, phát hiện sớm | Phức tạp, cần monitoring tốt |

## Canary + LaunchDarkly

Canary thường kết hợp với feature flag:

```text
Deploy code v2 cho tất cả instance, nhưng feature flag vẫn OFF.
Sau đó bật feature cho:
- internal staff
- beta users
- 5% user
- 25% user
- 100% user
```

Lợi ích: **deploy** code và **release** feature được tách riêng.

## Canary trên Kubernetes — ví dụ Argo Rollouts

```yaml
# Sử dụng Argo Rollouts hoặc service mesh
apiVersion: argoproj.io/v1alpha1
kind: Rollout
spec:
  strategy:
    canary:
      steps:
        - setWeight: 5        # 5% traffic -> v2
        - pause: {duration: 10m}   # chờ + quan sát
        - setWeight: 25
        - pause: {duration: 10m}
        - setWeight: 50
        - pause: {duration: 10m}
        - setWeight: 100      # full rollout
```

---

# 5. LaunchDarkly — Feature Flags / Feature Management

## Feature flag là gì?

Feature flag cho phép bật/tắt tính năng **không cần deploy lại code**. Code đã nằm sẵn trong app, dashboard quyết định user nào được dùng feature đó.

```java
// Không có feature flag
public void processTransaction(Transaction tx) {
    newFraudCheckLogic(tx);   // muốn tắt -> phải sửa code + deploy lại
}

// Có LaunchDarkly feature flag
public void processTransaction(Transaction tx) {
    if (ldClient.boolVariation("new-fraud-check", userContext, false)) {
        newFraudCheckLogic(tx);     // bật/tắt từ dashboard, không cần deploy
    } else {
        oldFraudCheckLogic(tx);
    }
}
```

## LaunchDarkly giải quyết vấn đề gì?

| Vấn đề | LaunchDarkly giải quyết |
|---|---|
| Tách deploy khỏi release | Deploy code với flag OFF, bật flag khi sẵn sàng |
| Canary ở tầng feature | Bật flag cho 5% user → tăng dần |
| Kill switch | Feature lỗi → tắt ngay, không cần rollback deploy |
| A/B testing | Variant A cho nhóm 1, variant B cho nhóm 2 |
| Targeting | Bật cho user cụ thể: internal staff, beta users, quốc gia, group |

## Ví dụ Java SDK

```java
// Khởi tạo client
LDClient ldClient = new LDClient("sdk-key-xxx");

// User context / targeting attributes
LDContext context = LDContext.builder("user-123")
    .set("email", "user@example.com")
    .set("group", "beta")
    .set("country", "AU")
    .build();

// Boolean flag
boolean showNewUi = ldClient.boolVariation("new-ui", context, false);

// String flag / multivariate
String algorithm = ldClient.stringVariation("fraud-algo", context, "v1");

// Number flag
int batchSize = ldClient.intVariation("batch-size", context, 100);
```

> Lưu ý: Server-side SDK key chỉ dùng ở backend. Không expose server SDK key ra frontend.

## Targeting rules trên dashboard

```text
Flag: "new-fraud-check"
├─ Rule 1: IF group == "beta"      -> true (100%)
├─ Rule 2: IF country == "AU"      -> true (25%), false (75%)  <- canary
└─ Default: false
```

## Feature flag vs Config

```text
Config (application.yml): đọc lúc startup, đổi config thường cần restart app.
Feature Flag: đổi runtime, streaming update, không restart.
              Có targeting, % rollout, audit log.
```

**Mental model:** LaunchDarkly là “công tắc runtime” cho feature, không phải nơi lưu secret.

---

# 6. HashiCorp Vault — Secrets Management

## Vault là gì?

HashiCorp Vault là nơi lưu trữ secrets tập trung và mã hóa, ví dụ:

- Database password
- API keys
- Certificates
- Encryption keys
- Dynamic credentials

Thay vì hardcode secret trong code/config, app authenticate với Vault, rồi Vault cấp secret tại runtime.

## Vấn đề: secrets nằm rải rác, không an toàn

```text
Không có Vault:
❌ Password hardcode trong application.yml -> commit lên Git -> lộ.
❌ Secret trong env var -> ai có access server đều có thể thấy.
❌ Không rotate được dễ dàng.
❌ Không audit được ai đọc secret nào.

Có Vault:
✅ Secret lưu tập trung, mã hóa at-rest.
✅ App authenticate -> Vault cấp secret runtime.
✅ Dynamic secret: tạo DB credential tạm thời, tự expire.
✅ Audit log: ai đọc secret nào, khi nào.
✅ Rotate secret không cần đổi code.
```

---

## Cấu hình thực tế trong `ms_fc_workbench`

### Vault chạy như container trong `manifest.yaml` local/test

```yaml
# manifest.yaml — Vault image từ internal Artifactory, không phải Docker Hub public
- imageName: "cd.artifactory.aus.thenational.com/vault"
  imageTag: "1.16.3-ubi8-minimal"
  entryPoint:
    - "/bin/sh"
    - "/opt/hostos/docker-vault-test-entrypoint.sh"
  env:
    - key: "VAULT_ADDR"
      value: "http://127.0.0.1:8200"      # Vault API endpoint
    - key: "VAULT_TOKEN"
      value: "root"                       # dev token, chỉ local/test
    - key: "VAULT_DEV_ROOT_TOKEN_ID"
      value: "root"
```

### Khởi tạo secrets — `docker-vault-init-test.sh`

```sh
#!/bin/sh
sleep 5s
vault login root
vault secrets list

# vault kv put <path> key=value key2=value2
vault kv put secret/app/ms-remediation-engine/test/postgres \
    db.username=tx_admin db.password=pwlocal

vault kv put secret/nabserv_secrets \
    artifactory.password=secret
```

> Trong production không dùng root token kiểu local/test. Production dùng Kubernetes auth, AppRole, AWS IAM role, hoặc auth method phù hợp.

### App đọc secret trong `application.yml` + Jasypt encryption

```yaml
jasypt:
  encryptor:
    algorithm: PBEWITHSHA256AND256BITAES-CBC-BC
    providerName: BC
    password: ${services.vault.jasypt.encryptor.password}   # Vault cấp key giải mã

services:
  vault:
    jasypt:
      encryptor:
        password: ${jasypt_encryptor_password}              # inject từ Vault
```

Ý tưởng:

```text
Vault cung cấp secret/key runtime.
Jasypt dùng key đó để decrypt các encrypted property trong config.
App không cần hardcode decrypt password trong repo.
```

---

## Vault concepts

```text
Secret Engine : loại secret store
- kv          : key-value tĩnh, ví dụ db password cố định
- database    : dynamic secrets, tạo DB credential tạm thời, tự expire
- pki         : cấp certificate
- transit     : encryption-as-a-service, mã hóa nhưng không lưu key ở app

Auth Method   : cách app xác thực với Vault
- token       : token tĩnh, thường dùng dev/local
- kubernetes  : pod dùng ServiceAccount token
- approle     : role_id + secret_id, app-to-app
- aws         : IAM role

Policy        : quyền — path nào được read/write
Lease / TTL   : secret có thời hạn, tự revoke/renew
```

## Static vs Dynamic Secrets

```text
Static secret (kv):
    vault kv put secret/db password=abc123
    -> password cố định, phải rotate thủ công

Dynamic secret (database engine):
    App request -> Vault TẠO DB user mới với TTL 1h
    -> user tự động bị xóa sau 1h
    -> mỗi app instance có credential riêng, tự expire
    -> nếu lộ, chỉ có hại trong TTL ngắn
```

**Static secret** dễ dùng nhưng rotation thủ công. **Dynamic secret** an toàn hơn cho DB/service credential vì credential có TTL.

---

## Vault flow trong production Kubernetes

```text
1. Pod khởi động với Kubernetes ServiceAccount token
        |
        v
2. Pod authenticate với Vault bằng Kubernetes auth method
        |
        v
3. Vault verify token với K8s API -> trả về Vault token
        |
        v
4. Pod dùng Vault token đọc secret theo policy được phép
        |
        v
5. Inject secret vào app: env var / file / Spring Cloud Vault
        |
        v
6. Secret có TTL -> app tự renew hoặc re-fetch
```

## Spring Cloud Vault — Spring Boot tích hợp

```yaml
# bootstrap.yml
spring:
  cloud:
    vault:
      uri: https://vault.nab.internal:8200
      authentication: KUBERNETES
      kubernetes:
        role: fc-workbench-role
      kv:
        enabled: true
        backend: secret
        default-context: app/ms-fc-workbench
```

```java
// Secret từ Vault inject vào @Value như config thường
@Value("${db.password}")   // đọc từ Vault path secret/app/ms-fc-workbench
private String dbPassword;
```

## Vault best practices

- Không commit Vault token, root token, DB password, API key vào Git.
- Local/test có thể dùng token đơn giản, nhưng production nên dùng Kubernetes auth/AppRole/IAM.
- Dùng policy tối thiểu: app chỉ đọc path cần thiết.
- Ưu tiên dynamic secrets cho DB credential nếu hệ thống hỗ trợ.
- Bật audit log để trace ai đọc secret nào.
- Rotate static secrets định kỳ.
- Không log secret value.

---

# 7. Tóm tắt — bảng so sánh vai trò

| Công cụ | Tầng | Vai trò chính | NAB standard |
|---|---|---|---|
| Akamai | Edge / ngoài cùng | CDN, WAF, DDoS, TLS | ✓ |
| Kong | API Gateway external | Auth, rate-limit, routing, plugins | ✓ external |
| Nginx | Reverse proxy / LB | Load balance, static, TLS | HAProxy internal thay thế |
| HAProxy | Internal gateway / LB | Load balance, health check, TCP/HTTP | ✓ internal |
| Canary | Deployment strategy | Roll out % traffic an toàn | ✓ |
| LaunchDarkly | Feature management | Toggle feature runtime, targeting | ✓ |
| Vault | Secrets | Lưu/cấp secret, dynamic creds | ✓ migrate khỏi AWS SM/SSM |

---

# Cách chúng phối hợp trong 1 deployment

```text
DEPLOY version mới của ms_fc_workbench:

1. Code v2 deploy lên Kubernetes theo CANARY
   5% -> 25% -> 50% -> 100%

2. Feature mới trong v2 được bọc bằng LaunchDarkly flag
   Ban đầu flag OFF.

3. v2 đọc secrets như DB password từ Vault qua Kubernetes auth.

4. Traffic vào hệ thống:
   User -> Akamai edge/cache/WAF
        -> Kong auth/rate-limit/routing
        -> Nginx/HAProxy load balance
        -> Pod v1/v2 của ms_fc_workbench

5. Monitor metrics:
   - Error rate
   - Latency
   - CPU/memory
   - Business metrics
   - Gateway rate limit / 4xx / 5xx

6. Nếu OK:
   - tăng canary traffic %
   - bật LaunchDarkly flag cho 5% user, rồi tăng dần

7. Nếu lỗi:
   - tắt LaunchDarkly flag ngay nếu lỗi do feature
   - rollback canary về v1 nếu lỗi do code/platform
```

---

# Cheat Sheet — nhớ nhanh

```text
Akamai      = ngoài cùng, cache + WAF + DDoS.
Kong        = API gateway, auth/rate-limit/routing/plugins.
Nginx       = reverse proxy, static content, load balancing.
HAProxy     = internal load balancer/gateway, health check mạnh.
Canary      = deploy v2 cho % traffic nhỏ trước.
LaunchDarkly= bật/tắt feature runtime, không deploy lại.
Vault       = secrets runtime, không hardcode password/key.
```

## Khi nào dùng gì?

| Use case | Dùng gì? |
|---|---|
| Static assets nhanh hơn, giảm tải origin | Akamai CDN |
| Chặn bot/DDoS/WAF ở ngoài cùng | Akamai |
| API auth/rate-limit tập trung | Kong |
| Route `/api/v1/...` tới service đúng | Kong route |
| Load balance giữa nhiều pod/backend | Nginx/HAProxy |
| Deploy version mới an toàn | Canary |
| Bật feature cho beta users | LaunchDarkly targeting |
| Tắt feature lỗi ngay lập tức | LaunchDarkly kill switch |
| Lưu DB password/API key an toàn | Vault KV |
| DB credential tự hết hạn | Vault database dynamic secrets |

---

# Common mistakes

```text
❌ Hardcode password trong application.yml.
✅ Dùng Vault / secret injection.

❌ Nghĩ deploy = release.
✅ Deploy code và release feature nên tách nhau bằng feature flag.

❌ Cho mọi service tự làm auth/rate-limit.
✅ Đưa cross-cutting concerns lên Kong.

❌ Big Bang deploy v2 cho 100% traffic.
✅ Canary rollout + monitoring.

❌ Expose server-side LaunchDarkly SDK key ra frontend.
✅ Backend dùng server SDK key; frontend dùng client-side ID nếu cần.

❌ Root Vault token dùng ở production.
✅ Production dùng Kubernetes auth/AppRole/IAM + policy tối thiểu.

❌ Nghĩ CDN cache được mọi thứ.
✅ Static content cache tốt; dynamic API thường phải forward xuống gateway/backend.
```

---

# Mental model cuối cùng

```text
User request đi từ NGOÀI vào TRONG:

Akamai      : chặn nguy hiểm lớn + cache gần user
Kong        : kiểm soát API request
HAProxy     : chia traffic nội bộ tới service/pod
Microservice: xử lý business logic
Vault       : cấp secret an toàn cho service
LaunchDarkly: quyết định feature nào được bật runtime
Canary      : quyết định version code nào nhận bao nhiêu traffic

=> Gateway bảo vệ đường vào.
=> Canary bảo vệ quá trình deploy.
=> LaunchDarkly bảo vệ quá trình release feature.
=> Vault bảo vệ secrets.
```
