# API Gateway Service — Technical Specification

**Service ID:** SVC-001
**Version:** 1.0.0
**Related Features:** F-01 (User Registration & Account Management), F-02 (Product Search & Filtering), F-03 (Product Listing Page)
**Deployment Model:** Active-Active HA (Kubernetes / EKS)

---

## Purpose

The API Gateway Service (SVC-001) is the **single, centralized ingress point** for all web and mobile client traffic in the e-commerce platform. It enforces authentication, authorization, rate limiting, SSL/TLS termination, WAF protection, request/response transformation, and intelligent routing before forwarding requests to downstream Backend-for-Frontend (BFF) services or the Identity & Auth Service.

The gateway is stateless by design — all mutable state (rate limit counters, circuit breaker state, token blacklists) is externalized to a shared Redis cluster, enabling horizontal scalability and zero-downtime rolling deployments.

---

## Technologies & Runtime Stack

| Concern | Technology |
|---|---|
| Gateway Runtime | Kong / AWS API Gateway / NGINX |
| Application Layer | Node.js / TypeScript / Express.js |
| Authentication | JWT (RS256), OAuth 2.0 / OpenID Connect |
| Transport Security | HTTPS / TLS 1.2+ |
| Rate Limiting State | Redis Cluster (ioredis) |
| WAF | AWS WAF / Cloudflare WAF / NGINX ModSecurity |
| Secrets Management | HashiCorp Vault / AWS Secrets Manager |
| Observability | OpenTelemetry, Datadog, Prometheus + Grafana, ELK Stack, Sentry |
| Container Orchestration | Docker / Kubernetes (EKS) |
| Config Store | PostgreSQL (Kong DB) / AWS API Gateway Config API |
| JWKS | Auth0 / Keycloak JWKS endpoint |

---

## Components

### Presentation Layer

| Component | ID | Technology | Responsibility |
|---|---|---|---|
| REST API Controller | C-GW-01 | Kong / NGINX / AWS API GW | Primary HTTPS entry point for all REST traffic |
| WebSocket Handler | C-GW-02 | WebSocket / NGINX | Persistent WSS connections for real-time stock updates (F-03) |
| Admin API Controller | C-GW-03 | REST / JWT Admin Role | Secured management interface for route and policy configuration |
| Request/Response DTO Layer | C-GW-04 | JSON Schema / OpenAPI | Serialization, deserialization, and schema validation |
| Input Validation & WAF Integration | C-GW-05 | AWS WAF / ModSecurity | OWASP Top 10 protections and request sanitization |

### Business Layer

| Component | ID | Technology | Responsibility |
|---|---|---|---|
| SSL/TLS Termination | C-GW-06 | TLS 1.2+ / AWS ACM / NGINX | Terminates TLS at gateway boundary |
| JWT Validation Component | C-GW-07 | JWT / RS256 / OIDC | Validates JWT tokens on every authenticated request |
| Rate Limiting & Throttling | C-GW-08 | Redis / Sliding Window / Kong | Per-client, per-endpoint rate limiting |
| Routing Engine | C-GW-09 | Kong Router / NGINX Upstream | Path/header/method-based routing to downstream services |
| Request/Response Transformation | C-GW-10 | Kong Plugin / Lua / NGINX | Payload transformation, correlation ID injection |
| CORS Policy Handler | C-GW-11 | CORS / Kong Plugin | CORS enforcement and preflight handling |

### Data Access Layer

| Component | ID | Technology | Responsibility |
|---|---|---|---|
| Rate Limit State Repository | C-GW-12 | Redis Client / Redis Cluster | Sliding window counter read/write |
| Gateway Config Repository | C-GW-13 | PostgreSQL (Kong DB) / AWS Config | Route definitions and plugin configuration persistence |

### Integration Layer

| Component | ID | Technology | Responsibility |
|---|---|---|---|
| Web BFF Proxy Client | C-GW-14 | HTTP/HTTPS / Circuit Breaker | Forwards requests to Web BFF (C-02) |
| Mobile BFF Proxy Client | C-GW-15 | HTTP/HTTPS / Circuit Breaker | Forwards requests to Mobile BFF (C-03) |
| Identity Service Proxy Client | C-GW-16 | HTTP/HTTPS / OAuth 2.0 / OIDC | Forwards auth requests to Identity & Auth Service (C-04) |
| Redis Cache Adapter | C-GW-17 | Redis Client / TLS | Unified Redis adapter for blacklist, OTP TTL, rate limit state |

### Infrastructure Layer

| Component | ID | Technology | Responsibility |
|---|---|---|---|
| Secrets Loader | C-GW-18 | HashiCorp Vault / AWS SM | Loads and rotates JWT keys, Redis credentials, TLS certs |
| Logging & Monitoring | C-GW-19 | OpenTelemetry / Datadog / Prometheus | Structured access logs, metrics, distributed traces |
| Health Check Endpoint | C-GW-20 | HTTP / Kubernetes Probes | Liveness and readiness probes |
| Error Handler Component | C-GW-21 | JSON / Sentry / Correlation IDs | Centralized error formatting and correlation ID injection |

### Application-Layer Classes (Code Model)

| Class | Layer | Pattern | Responsibility |
|---|---|---|---|
| `GatewayRouter` | Presentation | Express Router | Registers routes and wires ordered middleware chain |
| `ProxyController` | Presentation | Thin Controller | Delegates to `GatewayApplicationService`, writes upstream response |
| `GlobalExceptionHandler` | Presentation | Middleware | Maps errors to HTTP status codes, returns `ErrorResponseDTO` |
| `RequestTransformer` | Presentation | Middleware | Normalizes headers, injects correlation IDs, sanitizes query params |
| `ResponseTransformer` | Presentation | Middleware | Strips internal headers, injects gateway response metadata |
| `GatewayApplicationService` | Application | Pipeline Orchestrator | Sequences SSL → correlation ID → JWT → rate limit → circuit breaker → proxy |
| `RoutingService` | Application | Registry | Resolves path + method to `RouteConfig` via `IRouteRegistry` |
| `JWTValidationService` | Application | Template Method | JWKS key fetch → RS256 verify → claims validate → JTI blacklist check |
| `RateLimitService` | Application | Cache-Aside | Checks and increments Redis sliding window counters |
| `CircuitBreakerService` | Application | State Machine | Three-state automaton (CLOSED/OPEN/HALF_OPEN) with Redis-persisted state |
| `SSLTerminationService` | Application | — | TLS 1.2+ termination and optional client cert validation |
| `RequestValidationService` | Application | Specification | JSON schema validation and payload sanitization |
| `InMemoryRouteRegistry` | Infrastructure | Registry | Pre-compiled RegExp route matching (O(n) scan, compiled once) |
| `RedisRateLimitRepository` | Infrastructure | Repository | Atomic INCR + EXPIRE for sliding window counters |
| `RedisCircuitBreakerStateRepository` | Infrastructure | Repository | JSON-serialized circuit state in Redis for cross-instance coordination |
| `RedisTokenBlacklistRepository` | Infrastructure | Repository | O(1) JTI blacklist lookup via Redis SET with TTL |
| `HttpProxyClient` | Infrastructure | Proxy | Upstream forwarding with timeout, connection pooling, retry |
| `JWKSClient` | Infrastructure | Cache-Aside | Fetches and caches JWKS public keys with TTL invalidation |
| `RedisClient` | Infrastructure | Shared Pool | Shared connection pool for all Redis-backed repositories |
| `GatewayConfig` | Infrastructure | Static Factory | `fromEnv()` loads and validates all config at startup |
| `AuthMiddleware` | Cross-Cutting | Chain of Responsibility | Extracts Bearer token, delegates to `JWTValidationService`, attaches `JWTPayload` |
| `RateLimitMiddleware` | Cross-Cutting | Chain of Responsibility | Invokes `RateLimitService`, injects `X-RateLimit-*` headers, returns 429 |
| `CorrelationIdMiddleware` | Cross-Cutting | Context Propagation | Generates/propagates `X-Correlation-ID`, binds to `AsyncLocalStorage` |
| `Logger` | Cross-Cutting | Utility | Structured logging with `AsyncLocalStorage` correlation ID propagation |
| `MetricsCollector` | Cross-Cutting | Observer | Prometheus histograms, rate limit counters, circuit breaker gauges |
| `HealthCheckController` | Cross-Cutting | Health Check Aggregator | Aggregates Redis + upstream health for `/health/live` and `/health/ready` |

---

## Domain Data Structures

### `GatewayRequest` (ValueObject)
Canonical immutable request context carrier enriched through the middleware pipeline.

| Field | Type | Description |
|---|---|---|
| `correlationId` | `string` | UUID v4 generated or propagated from `X-Correlation-ID` |
| `originalPath` | `string` | Inbound request path |
| `method` | `HttpMethod` | HTTP method |
| `headers` | `NormalizedHeaders` | Normalized inbound headers |
| `body` | `unknown` | Deserialized request body |
| `clientIp` | `string` | Client IP address |
| `resolvedRoute` | `RouteConfig` | Resolved route configuration (set by `RoutingService`) |
| `authenticatedUser` | `JWTPayload` | Validated JWT payload (set by `AuthMiddleware`) |

### `RouteConfig` (Entity)

| Field | Type | Description |
|---|---|---|
| `routeId` | `string` | Unique route identifier |
| `pathPattern` | `string` | Path pattern (compiled to RegExp) |
| `method` | `HttpMethod` | HTTP method |
| `upstreamUrl` | `string` | Upstream service base URL |
| `authRequired` | `boolean` | Whether JWT validation is required |
| `rateLimitPolicy` | `RateLimitPolicy` | Embedded rate limit configuration |
| `circuitBreakerEnabled` | `boolean` | Whether circuit breaker is active |
| `timeoutMs` | `number` | Per-route upstream timeout |
| `stripPrefix` | `string` | Path prefix to strip before forwarding |

### `JWTPayload` (ValueObject)

| Field | Type | Description |
|---|---|---|
| `sub` | `string` | Subject (user ID) |
| `iss` | `string` | Issuer |
| `aud` | `string[]` | Audience |
| `exp` | `number` | Expiry (Unix timestamp) |
| `iat` | `number` | Issued at |
| `jti` | `string` | JWT ID (used for blacklist lookup) |
| `roles` | `string[]` | Role claims (`user`, `admin`, `service`) |

### `RateLimitPolicy` (ValueObject)

| Field | Type | Description |
|---|---|---|
| `maxRequests` | `number` | Maximum requests per window |
| `windowSeconds` | `number` | Sliding window duration in seconds |
| `keyStrategy` | `RateLimitKeyStrategy` | `per_ip` or `per_user` |
| `burstAllowance` | `number` | Burst allowance above base limit |

### `CircuitState` (Entity)

| Field | Type | Description |
|---|---|---|
| `targetId` | `string` | Upstream target identifier |
| `state` | `CircuitStateEnum` | `CLOSED`, `OPEN`, or `HALF_OPEN` |
| `failureCount` | `number` | Consecutive failure count |
| `lastFailureTime` | `Date` | Timestamp of last failure |
| `halfOpenAttempts` | `number` | Probe attempts in HALF_OPEN state |

### `RateLimitResult` (DTO)

| Field | Type | Description |
|---|---|---|
| `currentCount` | `number` | Current request count in window |
| `limit` | `number` | Configured limit |
| `remaining` | `number` | Remaining requests |
| `windowResetAt` | `number` | Unix timestamp of window reset |
| `exceeded` | `boolean` | Whether limit is exceeded |
| `retryAfterSeconds` | `number` | Seconds until retry is allowed |

### `ErrorResponseDTO`

| Field | Type | Description |
|---|---|---|
| `error.code` | `string` | Machine-readable error code (e.g., `TOKEN_EXPIRED`) |
| `error.message` | `string` | Human-readable description |
| `error.status` | `number` | HTTP status code |
| `error.correlationId` | `string` | Correlation ID for distributed tracing |
| `error.timestamp` | `string` | ISO 8601 timestamp |
| `error.details` | `ValidationError[]` | Field-level validation errors (400 only) |

---

## API Endpoints

### System Operations

#### `GET /health`
- **Auth:** None
- **Rate Limit:** 60 req/min per IP
- **Purpose:** Returns gateway and dependency health status (Redis, Web BFF, Mobile BFF, Identity Service)
- **Response 200:** `HealthResponse` — `{ status: "healthy"|"degraded"|"unhealthy", dependencies: {...} }`
- **Response 503:** `HealthResponse` — one or more dependencies unhealthy

#### `GET /metrics`
- **Auth:** API Key (`X-API-Key`)
- **Rate Limit:** 30 req/min per API key
- **Purpose:** Prometheus-compatible metrics (request counts, latency histograms, error rates, rate limit counters)
- **Response 200:** `text/plain` Prometheus format
- **Response 401:** Unauthorized

#### `GET /api/v1/info`
- **Auth:** None
- **Caching:** `max-age=300`
- **Purpose:** API metadata — version, environment, supported features (F-01, F-02, F-03)
- **Response 200:** `ApiInfoResponse`

#### `GET /.well-known/openid-configuration`
- **Auth:** None
- **Caching:** `max-age=3600`
- **Purpose:** OIDC provider discovery document (issuer, JWKS URI, token endpoint, supported algorithms)
- **Response 200:** `OidcConfigurationResponse`

---

### Authentication & Registration (F-01)

All auth endpoints proxy to **Identity & Auth Service (C-04)** or **User Account Service (C-05) via BFF**.

#### `POST /api/v1/auth/register/email`
- **Auth:** None | **Rate Limit:** 10 req/min per IP
- **Request:** `EmailRegistrationRequest` — `{ email, password, firstName, lastName, gdprConsent: true, marketingConsent? }`
  - `password`: min 8 chars, must include uppercase, lowercase, digit, special character
  - `gdprConsent`: MUST be `true`; request rejected if `false`
- **Response 201:** `RegistrationResponse` — `{ userId, status: "pending_verification", verificationMethod: "email" }`
- **Response 400:** `ValidationErrorResponse` — field-level errors
- **Response 409:** `ErrorResponse` — `EMAIL_ALREADY_REGISTERED` (deliberately vague to prevent enumeration)
- **Response 503:** Registration service unavailable

#### `POST /api/v1/auth/register/mobile`
- **Auth:** None | **Rate Limit:** 5 req/min per IP
- **Request:** `MobileRegistrationRequest` — `{ mobileNumber (E.164), firstName, lastName, gdprConsent: true, marketingConsent? }`
- **Response 201:** `RegistrationResponse` — `{ userId, status: "pending_verification", verificationMethod: "sms" }`
- **Response 409:** `MOBILE_ALREADY_REGISTERED`

#### `POST /api/v1/auth/verify-otp`
- **Auth:** None | **Rate Limit:** 5 req/min per IP
- **Request:** `OtpVerificationRequest` — `{ identifier, otp (6-digit), purpose: "registration"|"login"|"password_reset" }`
- **OTP TTL:** 5 minutes
- **Response 200:** `AuthTokenResponse` — JWT access + refresh tokens
- **Response 401:** `OTP_EXPIRED` or `OTP_INVALID`

#### `POST /api/v1/auth/verify-email`
- **Auth:** None | **Rate Limit:** 10 req/min per IP
- **Request:** `EmailVerificationRequest` — `{ token (min 32 chars) }`
- **Response 200:** `VerificationResponse` — `{ userId, status: "active" }`
- **Response 401:** `VERIFICATION_LINK_EXPIRED`
- **Response 409:** `EMAIL_ALREADY_VERIFIED`

#### `POST /api/v1/auth/resend-verification`
- **Auth:** None | **Rate Limit:** 3 req/10 min per IP (cooldown)
- **Request:** `ResendVerificationRequest` — `{ identifier, type: "email"|"sms" }`
- **Response 200:** `MessageResponse`
- **Response 429:** Cooldown active

#### `POST /api/v1/auth/login`
- **Auth:** None | **Rate Limit:** 10 req/min per IP
- **Request:** `LoginRequest` — `{ identifier (email or mobile), password, rememberMe? }`
- **Response 200:** `AuthTokenResponse` — access token (15 min TTL), refresh token (7 days; 30 days if `rememberMe: true`)
- **Response 401:** `CREDENTIALS_INVALID`
- **Response 403:** `ACCOUNT_LOCKED` or `ACCOUNT_NOT_VERIFIED`

#### `POST /api/v1/auth/refresh`
- **Auth:** Refresh Token (Bearer) | **Rate Limit:** 20 req/min per user
- **Request:** `TokenRefreshRequest` — `{ refreshToken }`
- **Behavior:** Token rotation — new refresh token issued, previous invalidated
- **Response 200:** `AuthTokenResponse`
- **Response 401:** `TOKEN_INVALID` or `TOKEN_EXPIRED`

#### `POST /api/v1/auth/logout`
- **Auth:** Bearer JWT (required) | **Rate Limit:** 20 req/min per user
- **Request:** `LogoutRequest` — `{ refreshToken? }`
- **Behavior:** Adds JTI to Redis blacklist; invalidates refresh token if provided
- **Response 204:** No content

---

### User Management (F-01)

All user management endpoints proxy to **User Account Service (C-05) via BFF**.

#### `GET /api/v1/users/{userId}/profile`
- **Auth:** Bearer JWT (scope: `profile`) | **Rate Limit:** 60 req/min per user
- **Authorization:** Users MAY only access their own profile unless `admin` role
- **Response 200:** `UserProfileResponse`
- **Response 403:** `INSUFFICIENT_PERMISSIONS`
- **Response 404:** `USER_NOT_FOUND`

#### `PUT /api/v1/users/{userId}/profile`
- **Auth:** Bearer JWT (scope: `write:profile`) | **Rate Limit:** 20 req/min per user
- **Request:** `UpdateProfileRequest` — `{ firstName?, lastName?, displayName?, preferredLanguage?, marketingConsent? }`
- **Response 200:** `UserProfileResponse`
- **Response 400:** `ValidationErrorResponse`

#### `DELETE /api/v1/users/{userId}`
- **Auth:** Bearer JWT (scope: `write:profile`) | **Rate Limit:** 5 req/hour per user
- **Request:** `DeleteAccountRequest` — `{ password (re-auth confirmation), reason? }`
- **Behavior:** GDPR right-to-erasure — permanently deletes or anonymizes all PII
- **Response 204:** No content

---

### Product Search (F-02)

All search endpoints proxy to **Product Search Service (C-06) via BFF**.

#### `GET /api/v1/search`
- **Auth:** None (public) / Bearer JWT (optional, for personalization)
- **Rate Limit:** 100 req/min per IP; 200 req/min per authenticated user
- **Caching:** Redis 60-second TTL for identical query parameters
- **Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `q` | `string` | ✅ | — | Search keyword(s), min 1 char |
| `page` | `integer` | ❌ | 1 | Page number |
| `limit` | `integer` | ❌ | 20 | Items per page (max 100) |
| `sort` | `enum` | ❌ | `relevance` | `relevance`, `price_asc`, `price_desc`, `rating_desc`, `newest` |
| `category` | `string` | ❌ | — | Filter by category ID |
| `min_price` | `number` | ❌ | — | Minimum price filter |
| `max_price` | `number` | ❌ | — | Maximum price filter |
| `min_rating` | `number` | ❌ | — | Minimum rating (1.0–5.0) |
| `in_stock` | `boolean` | ❌ | — | Show only in-stock products |

- **Response 200:** `ProductSearchResponse` — `{ query, data: ProductCard[], pagination: PaginationMeta, facets: { categories, priceRanges, ratings }, message? }`
  - Zero results: HTTP 200 with empty `data` array and descriptive `message` (NOT 404)
- **Response 422:** Empty query submitted
- **Response 503:** Search service unavailable

#### `GET /api/v1/search/suggestions`
- **Auth:** None | **Rate Limit:** 200 req/min per IP
- **Caching:** Redis 30-second TTL
- **Query Parameters:** `q` (min 2 chars, required), `limit` (max 20, default 10)
- **Behavior:** Designed for debounced typeahead (client SHOULD implement 300ms debounce)
- **Response 200:** `SearchSuggestionsResponse` — `{ query, suggestions: [{ text, type: "keyword"|"product"|"category", productId?, categoryId? }] }`

#### `GET /api/v1/categories`
- **Auth:** None | **Rate Limit:** 120 req/min per IP
- **Caching:** Redis 1-hour TTL; ETag-based conditional requests supported
- **Headers:** `If-None-Match` for conditional requests
- **Response 200:** `CategoryTreeResponse` — `{ data: CategoryNode[], updatedAt }` with `ETag` and `Cache-Control: max-age=3600`
- **Response 304:** Not Modified (ETag match)
- **Response 503:** Category data unavailable (client SHOULD fall back to full catalog display)

#### `GET /api/v1/categories/{categoryId}/products`
- **Auth:** None | **Rate Limit:** 100 req/min per IP
- **Caching:** Redis 60-second TTL
- **Path Parameter:** `categoryId` — category ID or SEO-friendly slug
- **Query Parameters:** `page`, `limit`, `sort` (`relevance`, `price_asc`, `price_desc`, `rating_desc`, `newest`), `min_price`, `max_price`, `in_stock`
- **Response 200:** `ProductListResponse` — empty list with `message` if category has no products (NOT 404)
- **Response 404:** Category not found

---

### Product Listing (F-03)

All product listing endpoints proxy to **Product Listing Service (C-07) via BFF**.

#### `GET /api/v1/products`
- **Auth:** None | **Rate Limit:** 100 req/min per IP
- **Caching:** Redis 60-second TTL; ETag support
- **Query Parameters:** `page`, `limit`, `cursor` (base64-encoded, for cursor-based pagination), `sort` (`price_asc`, `price_desc`, `rating_desc`, `newest`, `popularity`), `category`, `in_stock`
- **Response 200:** `ProductListResponse` with `ETag`, `Cache-Control: max-age=60`, `X-Total-Count` headers
- **Note:** Cursor-based pagination SHOULD be preferred over offset-based for large catalogs

#### `GET /api/v1/products/featured`
- **Auth:** None | **Rate Limit:** 120 req/min per IP
- **Caching:** Redis 5-minute TTL
- **Query Parameters:** `limit` (max 50, default 10)
- **Response 200:** `ProductListResponse` with `Cache-Control: max-age=300`

#### `GET /api/v1/products/{productId}`
- **Auth:** None | **Rate Limit:** 200 req/min per IP
- **Caching:** Redis 2-minute TTL; ETag support
- **Path Parameter:** `productId` (UUID)
- **Headers:** `If-None-Match` for conditional requests
- **Response 200:** `ProductDetailResponse` — full product detail including description, images, rating distribution, stock status, attributes
- **Response 304:** Not Modified
- **Response 404:** `PRODUCT_NOT_FOUND`
- **Note:** `thumbnailUrl` is nullable — `null` signals client to display placeholder image; `stockStatus: "out_of_stock"` is included in listings (NOT excluded)

---

### Gateway Management

#### `GET /api/v1/gateway/rate-limit/status`
- **Auth:** Bearer JWT or API Key | **Rate Limit:** 60 req/min per user
- **Response 200:** `RateLimitStatusResponse` — `{ limit, remaining, resetAt, tier: "anonymous"|"authenticated"|"premium"|"admin" }`

#### `GET /api/v1/admin/gateway/config`
- **Auth:** Bearer JWT (admin role required) | **Rate Limit:** 30 req/min per admin user
- **Response 200:** `GatewayConfigResponse` — routes, rate limit policies, global limits, version, lastUpdated
- **Response 403:** `INSUFFICIENT_PERMISSIONS` — admin role required

---

## Authentication & Security

### Authentication Scheme

| Method | Header | TTL | Usage |
|---|---|---|---|
| Bearer JWT (RS256) | `Authorization: Bearer <token>` | 15 min (access), 7/30 days (refresh) | All protected endpoints |
| API Key | `X-API-Key: <key>` | N/A | Internal monitoring, admin endpoints |

### JWT Validation Pipeline (per request)
1. Extract `kid` from JWT header
2. Fetch RS256 public key from `JWKSClient` cache (cache-aside, TTL-based invalidation)
3. Verify RS256 signature
4. Validate standard claims: `exp` (not expired), `iss` (expected issuer), `aud` (expected audience)
5. Check `jti` against Redis token blacklist (`O(1)` SET lookup)
6. Attach `JWTPayload` to `GatewayRequest` context

### OAuth 2.0 Scopes

| Scope | Description |
|---|---|
| `openid` | OIDC identity |
| `profile` | User profile read |
| `email` | Email read |
| `write:profile` | Profile update and account deletion |
| `admin` | Admin operations |

### Rate Limit Tiers

| Tier | Limit | Key Strategy |
|---|---|---|
| Anonymous | 60–200 req/min (endpoint-dependent) | Per IP |
| Authenticated | 20–200 req/min (endpoint-dependent) | Per user ID |
| Auth endpoints | 5–10 req/min | Per IP (brute-force protection) |
| OTP endpoints | 5 req/min + 3 resend/10 min | Per IP |
| Admin | 30 req/min | Per admin user |

### Security Headers (all responses)
- `Strict-Transport-Security`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Content-Security-Policy`
- `X-Request-ID` (gateway-assigned UUID)
- `X-Correlation-ID` (client-provided or gateway-generated)

### WAF Protection
- OWASP Top 10 rule sets enforced via AWS WAF / Cloudflare WAF / NGINX ModSecurity
- SQL injection and XSS patterns blocked at gateway edge
- DDoS protection and IP reputation checks applied

---

## Key Flows

### Flow 1: Authenticated REST Request Pipeline
1. Client sends HTTPS request → AWS ALB distributes to a gateway instance
2. `C-GW-01` (REST API Controller) receives request
3. `C-GW-05` (Input Validation & WAF) applies OWASP protections; WAF filters threats
4. `C-GW-06` (SSL/TLS Termination) decrypts TLS connection
5. `C-GW-04` (DTO Layer) deserializes and schema-validates request body
6. `C-GW-07` (JWT Validation) verifies RS256 signature, validates claims, checks Redis blacklist
7. `C-GW-08` (Rate Limiting) checks Redis sliding window counter; returns 429 if exceeded
8. `C-GW-09` (Routing Engine) resolves `RouteConfig` from `InMemoryRouteRegistry`
9. `C-GW-10` (Transformation) injects correlation ID, reshapes payload
10. `C-GW-11` (CORS Handler) enforces CORS policy
11. `C-GW-14/15/16` (Proxy Client) wraps call in `CircuitBreakerService.execute()`, forwards to upstream
12. `C-GW-19` (Logging & Monitoring) emits access log and metrics
13. `ResponseTransformer` strips internal headers; response returned to client

### Flow 2: User Registration via Email (F-01)
1. Client `POST /api/v1/auth/register/email` with `EmailRegistrationRequest`
2. Gateway validates `gdprConsent: true`; rejects if false
3. Gateway validates email format, password strength, required fields
4. Rate limit check: 10 req/min per IP
5. Gateway proxies to User Account Service (C-05) via Web/Mobile BFF
6. User Account Service creates account with `status: pending_verification`
7. Notification Service dispatches verification email
8. Gateway returns `201 RegistrationResponse` with `userId` and `verificationMethod: "email"`
9. On duplicate email: returns `409` with `EMAIL_ALREADY_REGISTERED` (vague, prevents enumeration)

### Flow 3: OTP Verification (F-01)
1. Client `POST /api/v1/auth/verify-otp` with `{ identifier, otp, purpose }`
2. Rate limit check: 5 req/min per IP
3. Gateway proxies to Identity & Auth Service (C-04)
4. Identity Service validates OTP against Redis-stored value (5-minute TTL)
5. On success: issues RS256-signed JWT access token (15 min) + refresh token (7/30 days)
6. Gateway returns `200 AuthTokenResponse`
7. On failure: `401 OTP_EXPIRED` or `OTP_INVALID`

### Flow 4: Product Search (F-02)
1. Client `GET /api/v1/search?q=wireless+headphones&sort=relevance&page=1`
2. Gateway checks Redis cache for identical query parameters (60-second TTL)
3. Cache hit: returns cached `ProductSearchResponse` immediately
4. Cache miss: rate limit check → JWT validation (optional) → route to Product Search Service (C-06) via BFF
5. Search Service returns results with facets (categories, price ranges, ratings)
6. Gateway caches response, returns `200 ProductSearchResponse`
7. Zero results: returns `200` with empty `data` array and descriptive `message` (NOT 404)

### Flow 5: Real-Time Stock Updates via WebSocket (F-03)
1. Web client initiates WebSocket upgrade to `WSS /ws/v1/stock-updates`
2. `C-GW-02` (WebSocket Handler) validates JWT on upgrade handshake via `C-GW-07`
3. Rate limit applied to connection establishment via `C-GW-08`
4. Persistent WebSocket connection established
5. Inventory update events pushed to connected clients as `InventoryUpdated` messages
6. Client subscribes to specific `productId` stock events

### Flow 6: Token Refresh with Rotation
1. Client `POST /api/v1/auth/refresh` with `{ refreshToken }`
2. Gateway validates refresh token with Identity & Auth Service (C-04)
3. Identity Service issues new access token + new refresh token
4. Previous refresh token added to Redis blacklist
5. Gateway returns `200 AuthTokenResponse` with new token pair
6. On invalid/expired refresh token: `401 TOKEN_INVALID`

### Flow 7: Circuit Breaker Activation
1. Upstream service (e.g., Web BFF) begins returning errors
2. `CircuitBreakerService.recordFailure()` increments Redis failure counter
3. When failure threshold exceeded: `shouldTrip()` returns `true`
4. Circuit transitions `CLOSED → OPEN`; state persisted in Redis (shared across all HA instances)
5. Subsequent requests immediately return `503 SERVICE_UNAVAILABLE` without upstream call
6. After cooldown: circuit transitions to `HALF_OPEN`; single probe request attempted
7. On probe success: circuit transitions `HALF_OPEN → CLOSED`
8. On probe failure: circuit returns to `OPEN`

---

## Dependency Interactions

### Identity & Auth Service (C-04)
- **Protocol:** HTTP/HTTPS, OAuth 2.0 / OIDC
- **Calls:** `POST /auth/register`, `POST /auth/login`, `POST /auth/verify-otp`, `POST /auth/refresh-token`, `POST /auth/logout`, `GET /.well-known/openid-configuration`, `POST /auth/introspect`
- **Error Behavior:** Circuit breaker active; 503 returned to client on open circuit

### Web BFF (C-02)
- **Protocol:** HTTP/HTTPS, connection pooling
- **Calls:** `PROXY GET /web-bff/products`, `PROXY POST /web-bff/auth/register`, `PROXY GET /web-bff/search`, `PROXY GET /web-bff/products/{productId}`, `PROXY GET /web-bff/categories/{categoryId}/products`
- **Resiliency:** Circuit breaker, configurable timeout per route, retry on connection error

### Mobile BFF (C-03)
- **Protocol:** HTTP/HTTPS, connection pooling
- **Calls:** `PROXY GET /mobile-bff/products`, `PROXY POST /mobile-bff/auth/register`, `PROXY GET /mobile-bff/search`, `PROXY POST /mobile-bff/auth/verify-otp`
- **Resiliency:** Circuit breaker, mobile-specific routing headers, payload size optimization

### Redis Cache Layer (C-10)
- **Protocol:** Redis Cluster, TLS
- **Operations:**
  - `INCR rate_limit:{clientId}:{endpoint}` — sliding window counter increment
  - `EXPIRE rate_limit:{clientId}:{endpoint} {window_seconds}` — TTL on first increment
  - `GET rate_limit:{clientId}:{endpoint}` — current counter read
  - `SET token_blacklist:{jti} EX {ttl}` — blacklist JTI on logout
  - `EXISTS token_blacklist:{jti}` — blacklist check on JWT validation
- **Error Behavior:** Redis unavailability causes readiness probe failure; instance removed from ALB rotation

### Secrets Management Service (C-15)
- **Protocol:** HashiCorp Vault API / AWS Secrets Manager API, AppRole Auth
- **Operations:** `GET secret/jwt-public-key`, `GET secret/redis-credentials`, `GET secret/tls-cert-reference`, `RENEW secret lease on rotation`
- **Behavior:** Loaded at startup; supports secret rotation without service restart

### Observability Stack
- **Protocol:** OpenTelemetry, Datadog Agent, Prometheus Exporter, ELK Stack
- **Emitted Metrics:**
  - `gateway.request.count` — total request count
  - `gateway.request.latency.p99` — P99 latency histogram per route/status
  - `gateway.rate_limit.rejected.count` — rate limit rejections per client
  - `gateway.circuit_breaker.state` — circuit state gauge per upstream target
  - `gateway.auth.failure.count` — auth failures per failure reason
- **Emitted Logs:** Structured access logs: `{ method, path, status, latencyMs, clientIp, correlationId }`
- **Distributed Traces:** OpenTelemetry spans propagated to all downstream services

---

## Error Handling Contract

### Standard Error Response Format
All errors MUST return a JSON body conforming to `ErrorResponseDTO`:
```json
{
  "error": {
    "code": "TOKEN_EXPIRED",
    "message": "Your authentication token has expired. Please log in again.",
    "status": 401,
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "550e8400-e29b-41d4-a716-446655440000",
    "path": "/api/v1/users/123/profile"
  }
}
```

### HTTP Status Code Mapping

| Status | Condition | Error Codes |
|---|---|---|
| 400 | Malformed request, validation failure | `VALIDATION_ERROR` |
| 401 | Missing/invalid/expired token or OTP | `TOKEN_MISSING`, `TOKEN_INVALID`, `TOKEN_EXPIRED`, `OTP_INVALID`, `OTP_EXPIRED`, `CREDENTIALS_INVALID` |
| 403 | Insufficient permissions, account locked | `INSUFFICIENT_PERMISSIONS`, `ACCOUNT_NOT_VERIFIED`, `ACCOUNT_SUSPENDED`, `ACCOUNT_LOCKED` |
| 404 | Resource not found | `USER_NOT_FOUND`, `PRODUCT_NOT_FOUND`, `CATEGORY_NOT_FOUND` |
| 409 | Duplicate resource | `EMAIL_ALREADY_REGISTERED`, `MOBILE_ALREADY_REGISTERED`, `EMAIL_ALREADY_VERIFIED` |
| 422 | Semantically invalid (e.g., empty search query) | — |
| 429 | Rate limit exceeded | `RATE_LIMIT_EXCEEDED` — includes `retryAfter`, `limit`, `remaining`, `resetAt` |
| 500 | Unexpected server error | `INTERNAL_SERVER_ERROR` |
| 502 | Upstream unreachable | `UPSTREAM_UNAVAILABLE` |
| 503 | Downstream service temporarily unavailable | `REGISTRATION_SERVICE_UNAVAILABLE`, `SEARCH_SERVICE_UNAVAILABLE`, `NOTIFICATION_SERVICE_UNAVAILABLE` |
| 504 | Upstream timeout (default 30s) | `UPSTREAM_TIMEOUT` |

### Validation Error Format (HTTP 400)
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed.",
    "status": 400,
    "fields": [
      {
        "field": "email",
        "message": "Must be a valid email address.",
        "rejectedValue": "not-an-email",
        "constraint": "format.email"
      }
    ]
  }
}
```
- Sensitive fields (`password`, `otp`) MUST have `rejectedValue` omitted

### Rate Limit Response Headers (all responses)
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 47
X-RateLimit-Reset: 1705312260
Retry-After: 60  (on 429 only)
```

### GDPR Error Handling
- Duplicate email/mobile registration errors MUST use generic messages to prevent user enumeration
- PII fields MUST NOT be included in error `details` or logs
- `rejectedValue` MUST be omitted for all PII fields in validation errors

---

## Health & Readiness

### `GET /health/live`
- **Purpose:** Kubernetes liveness probe
- **Behavior:** Returns `200` if process is alive; `503` if process is in fatal state
- **No dependency checks** (liveness only checks process health)

### `GET /health/ready`
- **Purpose:** Kubernetes readiness probe / AWS ALB health check
- **Behavior:** Checks Redis connectivity (`PING`) and upstream target reachability
- **Response 200:** All dependencies healthy — instance receives traffic
- **Response 503:** One or more dependencies unhealthy — instance removed from ALB rotation
- **Response Body:**
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2024-01-15T10:30:00Z",
  "dependencies": {
    "redis": "healthy",
    "identityService": "healthy",
    "webBff": "healthy",
    "mobileBff": "healthy"
  }
}
```

---

## Observability Requirements

### Structured Access Log Fields (every request)
`method`, `path`, `statusCode`, `latencyMs`, `clientIp`, `correlationId`, `requestId`, `userId` (if authenticated), `upstreamTarget`, `routeId`

### Required Prometheus Metrics
| Metric | Type | Labels |
|---|---|---|
| `gateway_request_duration_ms` | Histogram | `route`, `status_code`, `method` |
| `gateway_rate_limit_rejected_total` | Counter | `client_id`, `endpoint` |
| `gateway_circuit_breaker_state` | Gauge | `target_id`, `state` |
| `gateway_auth_failure_total` | Counter | `reason` |
| `gateway_upstream_latency_ms` | Histogram | `upstream_target` |

### Distributed Tracing
- Every request MUST carry `X-Request-ID` (gateway-assigned UUID v4)
- `X-Correlation-ID` MUST be propagated to all downstream services
- OpenTelemetry spans MUST be emitted for: JWT validation, rate limit check, circuit breaker execution, upstream proxy call
- All error responses MUST include `requestId` for trace reconstruction

---

## Acceptance Criteria

### AC-01: JWT Validation Enforcement
**Given** a request to any protected endpoint without a valid JWT
**When** the request reaches the JWT Validation Component (C-GW-07)
**Then** the gateway SHALL return `401 Unauthorized` with error code `TOKEN_MISSING` or `TOKEN_INVALID` before routing to any downstream service

### AC-02: Rate Limiting Enforcement
**Given** a client exceeds the configured rate limit for an endpoint
**When** the Rate Limiting Component (C-GW-08) checks the Redis sliding window counter
**Then** the gateway SHALL return `429 Too Many Requests` with `Retry-After` header and `RateLimitErrorResponse` body

### AC-03: Token Blacklist on Logout
**Given** a user calls `POST /api/v1/auth/logout` with a valid JWT
**When** the logout is processed
**Then** the JWT's `jti` SHALL be added to the Redis blacklist with TTL equal to the token's remaining validity
**And** subsequent requests with the same token SHALL return `401 TOKEN_INVALID`

### AC-04: Circuit Breaker Activation
**Given** an upstream service (Web BFF, Mobile BFF, or Identity Service) exceeds the failure threshold
**When** `CircuitBreakerService.recordFailure()` is called
**Then** the circuit SHALL transition to `OPEN` state persisted in Redis
**And** subsequent requests SHALL immediately return `503 SERVICE_UNAVAILABLE` without attempting the upstream call
**And** all active-active gateway instances SHALL observe the same circuit state

### AC-05: GDPR Consent Enforcement
**Given** a registration request with `gdprConsent: false` or missing
**When** the request is validated by `RequestValidationService`
**Then** the gateway SHALL return `400 ValidationErrorResponse` and SHALL NOT forward the request to the User Account Service

### AC-06: Zero-Result Search
**Given** a search query that matches no products
**When** `GET /api/v1/search?q=xyznonexistent` is called
**Then** the gateway SHALL return `200 OK` with an empty `data` array and a descriptive `message` field
**And** SHALL NOT return `404 Not Found`

### AC-07: Out-of-Stock Product Visibility
**Given** a product with `stockStatus: "out_of_stock"`
**When** `GET /api/v1/products` or `GET /api/v1/products/{productId}` is called
**Then** the product SHALL be included in the response with `stockStatus: "out_of_stock"`
**And** SHALL NOT be excluded from listings

### AC-08: WebSocket JWT Validation
**Given** a web client initiates a WebSocket upgrade to `WSS /ws/v1/stock-updates`
**When** the WebSocket Handler (C-GW-02) processes the upgrade handshake
**Then** the JWT SHALL be validated before the persistent connection is established
**And** invalid or missing JWT SHALL result in connection rejection with `401`

### AC-09: Secrets Rotation Without Restart
**Given** JWT public signing keys are rotated in HashiCorp Vault / AWS Secrets Manager
**When** the Secrets Loader (C-GW-18) detects a rotation event
**Then** the new public key SHALL be loaded and provided to `JWTValidationService` without requiring a service restart

### AC-10: Health Probe Accuracy
**Given** the Redis cluster becomes unavailable
**When** `GET /health/ready` is called
**Then** the gateway SHALL return `503 Service Unavailable`
**And** the AWS ALB SHALL remove the instance from the active-active rotation

### AC-11: Correlation ID Propagation
**Given** any inbound request (with or without `X-Correlation-ID` header)
**When** the request is processed by `CorrelationIdMiddleware`
**Then** a correlation ID SHALL be present in all downstream service calls, all log statements, and all error responses for the duration of that request

### AC-12: Admin Endpoint Authorization
**Given** a request to `GET /api/v1/admin/gateway/config`
**When** the JWT does not contain the `admin` role claim
**Then** the gateway SHALL return `403 Forbidden` with error code `INSUFFICIENT_PERMISSIONS`