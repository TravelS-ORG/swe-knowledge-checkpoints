# Security, Authentication & Authorization — Deep Dive

> Hiểu bản chất flow, terms, và techniques hiện đại. Mục tiêu: khi impl security không bị vướng vì không hiểu concepts.

## Phần 1: Keywords & Terms — Bản đồ toàn bộ

> Đọc phần này trước. Mỗi keyword sẽ gặp lại khi impl. Không hiểu keyword = vướng khi code.

### Authentication (AuthN) vs Authorization (AuthZ)

```text
Authentication (Xác thực): "Bạn LÀ AI?"
  → Chứng minh danh tính: username + password, fingerprint, OTP, certificate
  → Kết quả: identity (user ID, email)

Authorization (Phân quyền): "Bạn ĐƯỢC PHÉP làm gì?"
  → Đã biết bạn là ai, giờ check bạn có quyền không
  → Kết quả: allow / deny
```

```text
Ví dụ đời thực:
  Bước 1 (AuthN): Bảo vệ check CMND → "À, bạn là Nguyễn Văn A"
  Bước 2 (AuthZ): Check danh sách → "A được vào tầng 1-3, không được vào tầng 4"
```

### Identity & Actors

| Keyword | Nghĩa | Đọc code thấy ở đâu |
|---|---|---|
| Principal | "Ai đang gọi?" — entity đang được xác thực | `SecurityContext.getAuthentication().getPrincipal()` |
| Credentials | Bằng chứng chứng minh identity | Password, JWT token, API key, certificate |
| Subject (sub) | ID duy nhất của user trong token | JWT claim `"sub": "user-123"` |
| Identity | Tập hợp thông tin về 1 user | User ID + name + email + roles |
| Anonymous | Request chưa authenticate | Spring: `AnonymousAuthenticationToken` |

### Token — "Vé" chứng minh đã xác thực

| Keyword | Nghĩa | Đọc code thấy ở đâu |
|---|---|---|
| Access Token | Token ngắn hạn (15-60 phút) dùng gọi API | Header `Authorization: Bearer eyJhbG...` |
| Refresh Token | Token dài hạn (7-30 ngày) dùng xin access token mới | `POST /auth/refresh {refreshToken}` |
| ID Token | Token chứa user identity (OIDC) | JWT với claims: sub, name, email |
| Opaque Token | Token là random string, server phải lookup DB/cache | `"a8f3k2j1-random-string"` |
| JWT (JSON Web Token) | Token tự chứa data (self-contained), verify bằng signature | `header.payload.signature` (Base64) |
| JTI (JWT ID) | ID duy nhất của từng token, dùng cho blacklist/revoke | Claim `"jti": "token-uuid-123"` |
| Bearer | Scheme gửi token: "ai có token này = được phép" | `Authorization: Bearer <token>` |
| Expiry (exp) | Thời điểm token hết hạn | Claim `"exp": 1700000000` (Unix timestamp) |
| Issued At (iat) | Thời điểm token được tạo | Claim `"iat": 1699990000` |
| Issuer (iss) | Ai issue token này | Claim `"iss": "https://keycloak.example.com"` |
| Audience (aud) | Token này dành cho app/service nào | Claim `"aud": "my-api-service"` |

### JWT Structure chi tiết

```text
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMTIzIiwicm9sZSI6ImFkbWluIiwizXhwIjoxNzAwMDAwMDAwfQ.signature
|__________________| |______________________________________________________________| |_________|
       Header                         Payload (Claims)                         Signature
```

```json
Header (algorithm + type):
{"alg": "HS256", "typ": "JWT"}
```

```text
Payload (claims — data về user):
{
    "sub": "user123",        ← Subject: user ID
    "iss": "my-auth-server", ← Issuer: ai tạo token
    "aud": "my-api",         ← Audience: token dùng cho service nào
    "exp": 1700000000,       ← Expiry: hết hạn khi nào
    "iat": 1699990000,       ← Issued At: tạo lúc nào
    "jti": "unique-id",      ← JWT ID: ID của token (dùng cho blacklist)
    "role": "admin",         ← Custom claim: role
    "email": "a@x.com"       ← Custom claim: email
}
```

```text
Signature:
  HMAC-SHA256(base64(header) + "." + base64(payload), SECRET_KEY)
  → Server verify: tính lại signature → so sánh → match = token hợp lệ, chưa bị tamper
```

### OAuth 2.0 Keywords

| Keyword | Nghĩa | Khi nào gặp |
|---|---|---|
| Resource Owner | User — người sở hữu data | "User authorize app đọc data của mình" |
| Client | App muốn access data thay user | App đăng ký với auth server: `client_id`, `client_secret` |
| Authorization Server | Server issue tokens (Keycloak, Auth0) | `/authorize`, `/token` endpoints |
| Resource Server | Server chứa protected API (app của bạn) | Verify token → cho phép access |
| Client ID | ID public của app, ai cũng biết | `client_id=my-web-app` trong request |
| Client Secret | Secret key chỉ backend biết | `client_secret=xxx` — KHÔNG bao giờ expose ra frontend |
| Authorization Code | Code tạm (1 lần dùng, vài phút) đổi lấy token | `/callback?code=AUTH_CODE_XYZ` |
| Redirect URI | URL auth server redirect về sau khi user login | `redirect_uri=https://myapp.com/callback` |
| Scope | Quyền app request | `scope=openid profile email read:orders` |
| Consent | Screen hỏi user "Cho phép app X truy cập Y?" | Google: "PhotoEditor muốn đọc Photos của bạn" |
| Grant Type | Cách xin token | `authorization_code`, `client_credentials`, `refresh_token` |
| PKCE | Proof Key for Code Exchange — bảo vệ Authorization Code cho SPA/mobile | `code_verifier` + `code_challenge` |

### OIDC Keywords (OAuth 2.0 + identity)

| Keyword | Nghĩa | Khi nào gặp |
|---|---|---|
| OpenID Connect (OIDC) | OAuth 2.0 + authentication layer | Scope `openid` → auth server trả ID Token |
| ID Token | JWT chứa identity (sub, name, email) | Dùng xác định user LÀ AI, KHÔNG dùng gọi API |
| UserInfo Endpoint | API lấy thêm user info | `GET /userinfo` với access token |
| Discovery / Well-known | Metadata endpoint: auth server expose URLs | `/.well-known/openid-configuration` → trả issuer, token endpoint, jwks_uri |
| JWKS (JSON Web Key Set) | Public keys để verify JWT signature | Spring tự fetch từ `jwks_uri`, cache, auto-rotate |

### Session & Cookie Keywords

| Keyword | Nghĩa | Khi nào gặp |
|---|---|---|
| Session | Server-side state cho 1 user | `JSESSIONID` cookie → server lookup session store |
| Session ID | Random string identify session | `JSESSIONID=abc123def456` |
| Cookie | Browser tự gửi kèm mỗi request tới cùng domain | `Set-Cookie: token=xxx; HttpOnly; Secure; SameSite=Lax` |
| HttpOnly | JavaScript KHÔNG đọc được cookie | Chống XSS steal cookie |
| Secure | Chỉ gửi cookie qua HTTPS | Chống network sniffing |
| SameSite | Khi nào gửi cookie cho cross-site requests | `Strict` (never), `Lax` (top-level navigation), `None` (always, cần Secure) |
| CSRF Token | Random token verify request đến từ chính site | `<input type="hidden" name="_csrf" value="random-token">` |
| Stateful | Server lưu session state | Session-based auth |
| Stateless | Server KHÔNG lưu state, mọi thứ trong token | JWT-based auth |

### Authorization Keywords

| Keyword | Nghĩa | Khi nào gặp |
|---|---|---|
| Role | Nhóm quyền gắn cho user | `ADMIN`, `USER`, `MANAGER` |
| Permission / Authority | Quyền cụ thể | `user:read`, `order:write`, `admin:delete` |
| RBAC | Role-Based Access Control | User → Roles → Permissions |
| ABAC | Attribute-Based Access Control | Policy: "allow if user.department == resource.department AND time < 18:00" |
| ACL | Access Control List | List of (user, resource, permission) tuples |
| Policy | Rule quyết định allow/deny | "Users with role MANAGER can approve orders > $1000" |
| Principle of Least Privilege | Chỉ cấp quyền TỐI THIỂU cần thiết | User chỉ cần read → đừng cấp write |

### Infrastructure Keywords

| Keyword | Nghĩa | Khi nào gặp |
|---|---|---|
| Identity Provider (IdP) | Hệ thống quản lý identity + authenticate | Keycloak, Auth0, Okta, Google, Azure AD |
| Service Provider (SP) | App cần authenticate users | App của bạn |
| Realm / Tenant | Namespace tách biệt users + config | 1 realm per app trong Keycloak |
| SSO (Single Sign-On) | Login 1 lần, access nhiều apps | Keycloak SSO session |
| SLO (Single Logout) | Logout 1 app → logout tất cả | Keycloak propagate logout |
| Federation | Trust giữa 2 IdPs, users 1 bên login bên kia | Company A trust Company B's Azure AD |
| MFA | Multi-Factor Authentication (≥2 factors) | Password + OTP |
| TOTP | Time-based One-Time Password | Google Authenticator 6 digits |
| mTLS | Mutual TLS — cả client và server verify certificate | Service-to-service auth |
| API Key | Static key identify caller (không phải user) | `X-API-Key: abc123` |
| Secret | Key dùng sign/verify tokens | `jwt.secret=my-256-bit-secret` |
| Public/Private Key | Asymmetric: private key sign, public key verify | RS256 JWT: auth server sign (private), app verify (public) |
| HMAC | Symmetric: cùng secret key sign + verify | HS256 JWT: cả 2 sides dùng cùng secret |

### Auth Flow — Keyword map vào flow

```text
User login:
  1. User gửi CREDENTIALS (email + password)
  2. Server verify → tạo PRINCIPAL (authenticated user)
  3. Server issue ACCESS TOKEN (JWT, chứa CLAIMS: sub, role, exp)
  4. Nếu MFA enabled → yêu cầu TOTP code → verify → issue token
  5. Cùng lúc issue REFRESH TOKEN (dài hạn)

User gọi API:
  6. Client gửi BEARER token trong Authorization header
  7. Server verify SIGNATURE bằng SECRET/PUBLIC KEY
  8. Server check EXPIRY (exp claim)
  9. Server extract CLAIMS → tạo SECURITY CONTEXT (ai đang login)
  10. AUTHORIZATION check: hasRole? hasAuthority? → allow/deny

Token hết hạn:
  11. Access token EXPIRED → 401 Unauthorized
  12. Client dùng REFRESH TOKEN → POST /auth/refresh
  13. Server verify refresh token → issue ACCESS TOKEN mới
  14. Nếu REFRESH TOKEN ROTATION → issue refresh token mới + invalidate cũ

Logout:
  15. Client gửi logout request
  16. Server add JTI vào TOKEN BLACKLIST (Redis, TTL = remaining expiry)
  17. Nếu SSO → propagate SINGLE LOGOUT tới tất cả apps
```

## Phần 2: Authentication Flows — Từ đơn giản → phức tạp

### Flow 1: Session-Based (truyền thống)

```text
Client                    Server                    DB
  |                         |                        |
  | POST /login             |                        |
  | {email, password}       |                        |
  |------------------------>| verify password ------>|
  |                         |<---- user found -------|
  |                         |                        |
  |                         | tạo session (random ID)|
  |                         | lưu session vào memory/Redis
  |                         |                        |
  |<---- Set-Cookie: -------|                        |
  |      JSESSIONID=abc123  |                        |
  |                         |                        |
  | GET /api/orders         |                        |
  | Cookie: JSESSIONID=abc  |                        |
  |------------------------>| lookup session "abc123"|
  |                         | tìm thấy → user = A    |
  |<---- 200 OK ------------|                        |
```

### Flow 2: JWT Token-Based (modern, stateless)

```text
Client                    Server                    DB
  |                         |                        |
  | POST /login             |                        |
  | {email, password}       |                        |
  |------------------------>| verify password ------>|
  |                         |<---- user found -------|
  |                         |                        |
  |                         | tạo JWT token (sign bằng secret)
  |                         | {sub:"user1", role:"admin", exp:1h}
  |                         |
  |<---- {accessToken, -----|
  |       refreshToken}     |
  |                         |
  | GET /api/orders         |
  | Authorization:          |
  | Bearer eyJhbG...        |
  |------------------------>| verify JWT signature
  |                         | check expiry
  |                         | extract claims (user, role)
  |                         | (KHÔNG query DB!)
  |<---- 200 OK ------------|
```

- Server KHÔNG lưu state → stateless → scale dễ (pod nào cũng verify được)
- JWT structure: `header.payload.signature` (Base64)

```text
Header:   {"alg": "HS256", "typ": "JWT"}
Payload:  {"sub": "user123", "role": "admin", "exp": 1700000000}
Signature: HMACSHA256(header + "." + payload, secret)
```

- Server chỉ cần `secret` key để verify — không cần database lookup mỗi request
- Không thể revoke individual JWT (đã sign rồi, valid cho tới khi expire)
  - Fix: Token Blacklist trong Redis (lưu revoked JTI + TTL = remaining expiry)

### Flow 3: Access Token + Refresh Token

```text
Tại sao cần 2 tokens?
  - Access Token: ngắn hạn (15 phút), dùng cho API calls
  - Refresh Token: dài hạn (7 ngày), dùng để xin access token mới

Flow:
  1. Login → nhận access token (15m) + refresh token (7d)
  2. Gọi API bằng access token
  3. Access token hết hạn (15m) → API trả 401
  4. Client dùng refresh token → POST /auth/refresh → nhận access token MỚI
  5. Refresh token hết hạn (7d) → phải login lại

Tại sao không 1 token dài hạn?
  - Token bị steal → attacker dùng được suốt thời gian dài
  - Access token ngắn hạn → bị steal chỉ dùng được 15 phút
  - Refresh token chỉ dùng 1 lần (rotate) → phát hiện reuse = compromised
```

### Refresh Token Rotation

```text
Login:     issue Access_1 + Refresh_1
Request:   dùng Access_1
Refresh:   dùng Refresh_1 → issue Access_2 + Refresh_2 (Refresh_1 bị invalidate)
Refresh:   dùng Refresh_2 → issue Access_3 + Refresh_3 (Refresh_2 bị invalidate)

Attacker steal Refresh_1 → dùng Refresh_1 → server thấy ĐÃ DÙNG RỒI
  → invalidate TẤT CẢ tokens của user → user phải login lại
  → detect breach!
```

## Phần 3: OAuth 2.0

### OAuth 2.0 là gì?

**Không phải authentication protocol.** OAuth 2.0 là **authorization framework** — cho phép app bên thứ 3 access tài nguyên của user mà KHÔNG biết password.

```text
Ví dụ: App "PhotoEditor" muốn đọc ảnh từ Google Photos của bạn
- PhotoEditor KHÔNG biết Google password của bạn
- Bạn authorize PhotoEditor trên Google → Google issue token → PhotoEditor dùng token đọc ảnh
```

### 4 Roles trong OAuth 2.0

```text
Resource Owner:          User (người sở hữu data)
Client:                  App muốn access data (PhotoEditor)
Authorization Server:    Server issue tokens (Google Auth)
Resource Server:         Server chứa data (Google Photos API)
```

### Authorization Code Flow (phổ biến nhất, cho web app)

```text
User          Client (App)         Auth Server (Keycloak/Google)        Resource Server
 |                 |                         |                              |
 |-- Click Login ->|                         |                              |
 |                 |-- Redirect ------------>|                              |
 |                 |   /authorize?           |                              |
 |                 |   client_id=xxx         |                              |
 |                 |   redirect_uri=xxx      |                              |
 |                 |   response_type=code    |                              |
 |                 |   scope=read:photos     |                              |
 |<---------------- Login page --------------|                              |
 |-- Enter username + password ------------->|                              |
 |                 |                         |-- Verify credentials         |
 |<---------------- Redirect back -----------|                              |
 |   /callback?code=AUTH_CODE_XYZ            |                              |
 |                 |                         |                              |
 |                 |-- POST /token --------->|                              |
 |                 |   code=AUTH_CODE_XYZ    |                              |
 |                 |   client_secret=xxx     |-- Verify code                |
 |                 |<-- {access_token, ------|                              |
 |                 |     refresh_token}      |                              |
 |                 |                         |                              |
 |                 |-- GET /api/photos ------------------------------------->|
 |                 |   Authorization: Bearer access_token                    |
 |                 |<-- 200 OK + photos -------------------------------------|
```

Tại sao cần `code` trung gian thay vì trả token thẳng?

- Authorization code trả qua browser URL → ai cũng thấy
- Client dùng code + `client_secret` (backend, không expose) → đổi lấy token
- Token KHÔNG bao giờ đi qua browser URL → an toàn hơn

### Client Credentials Flow (service-to-service)

```text
Không có user, chỉ service gọi service:
Service A → POST /token {client_id, client_secret, grant_type=client_credentials}
Auth Server → {access_token}
Service A → gọi Service B với Bearer token
```

Dùng cho: Backend service gọi backend service, cron job, batch processing.

### PKCE (Proof Key for Code Exchange) — cho SPA / Mobile

```text
SPA và Mobile không thể giữ client_secret (code nhìn thấy được)
PKCE thay thế: client tạo random code_verifier + code_challenge
  1. Send code_challenge khi authorize
  2. Send code_verifier khi exchange code → token
  3. Auth server verify: SHA256(code_verifier) == code_challenge
  → Attacker có code nhưng không có code_verifier → không lấy được token
```

## Phần 4: OpenID Connect (OIDC)

### OIDC = OAuth 2.0 + Authentication layer

OAuth 2.0 chỉ lo authorization. OIDC thêm: "user này LÀ AI?" bằng ID Token.

```text
OAuth 2.0:  Trả access_token (dùng gọi API)
OIDC:       Trả access_token + id_token (chứa user identity)

ID Token (JWT):
{
  "sub": "user123",                   ← user ID
  "name": "Nguyen Van A",             ← tên
  "email": "a@example.com",           ← email
  "iss": "https://keycloak.example.com", ← ai issue
  "aud": "my-app",                    ← issue cho app nào
  "exp": 1700000000                   ← hết hạn
}
```

Scope `openid` → báo Auth Server trả ID Token. Thêm `profile`, `email` → thêm claims.

## Phần 5: SSO (Single Sign-On)

### SSO là gì?

Login 1 lần → access nhiều apps mà không cần login lại.

```text
Không có SSO:
  App A: login → nhập username/password
  App B: login → nhập username/password LẦN NỮA
  App C: login → nhập username/password LẦN NỮA

Có SSO (qua Keycloak):
  App A: login → redirect tới Keycloak → nhập password → redirect back → logged in
  App B: login → redirect tới Keycloak → Keycloak thấy ĐÃ LOGIN → redirect back → logged in (không nhập lại!)
  App C: login → tương tự App B → logged in ngay
```

### Cách hoạt động

```text
User          App A              Keycloak             App B
 |              |                   |                   |
 |-- Open App A>|                   |                   |
 |              |-- Redirect ------>|                   |
 |<------------- Login page --------|                   |
 |-- Enter password --------------->|                   |
 |              |                   |-- Create SSO Session
 |              |                   |   (Cookie trên Keycloak domain)
 |              |<-- code ----------|                   |
 |              |-- Exchange → token|                   |
 |<-- Logged in |                   |                   |
 |              |                   |                   |
 |-- Open App B --------------------------------------->|
 |              |                   |<-- Redirect ------|
 |              |                   | SSO Session exists!|
 |              |                   | (cookie vẫn còn)   |
 |              |                   |-- Issue code ----->|
 |              |                   |                   |<-- token
 |<-- Logged in (không nhập password!)                 |
```

SSO Session sống trên **Keycloak domain** → mọi app redirect tới Keycloak → Keycloak check session cookie → đã login → issue token ngay.

## Phần 6: MFA (Multi-Factor Authentication)

### 3 Factors
