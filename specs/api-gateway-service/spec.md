```markdown
# API Gateway Service (SVC-001) — Technical Specification

**Version:** 1.0.0
**Service ID:** SVC-001
**Service Type:** Infrastructure
**Deployment Model:** Active-Active HA (Kubernetes / EKS)
**Related Features:** F-01 (User Registration & Account Management), F-02 (Product Search & Filtering), F-03 (Product Listing Page)

---

## 1. Executive Summary

The API Gateway Service (SVC-001) is the **single, centralized ingress point** for all web and mobile client traffic in the e-commerce platform. It enforces authentication, authorization, rate limiting, SSL/TLS termination, WAF protection, request/response transformation, and intelligent routing to downstream Backend-for-Frontend (BFF) services and the Identity & Auth Service. It is deployed in an active-active HA configuration with all mutable state externalized to Redis, enabling horizontal scalability and zero-downtime rolling deployments.

---

## 2. Architecture Overview

### 2.1 Technology Stack

| Concern | Technology |
|---|---|
| Gateway Runtime | Kong / AWS API Gateway / NGINX |
| Language / Framework | Node.js / TypeScript (Express.js) |
| Authentication | OAuth 2.0 / OIDC, JWT RS256 |
| Rate Limiting State | Redis Cluster (ioredis) |
| WAF | AWS WAF / Cloudflare WAF / NGINX ModSecurity |
| TLS | TLS 1.2+, AWS ACM / Let's Encrypt |
| Secrets Management | HashiCorp Vault / AWS Secrets Manager |
| Observability | OpenTelemetry, Datadog, Prometheus + Grafana, ELK Stack, Sentry |
| Container Orchestration | Docker / Kubernetes (EKS) |
| Config Store | PostgreSQL (Kong DB) / AWS API Gateway Config API |

### 2.2 Layered Architecture

The service is organized into five clean layers:

```
┌─────────────────────────────────────────────────────────────┐
│  PRESENTATION LAYER                                         │
│  GatewayRouter · ProxyController · WebSocket Handler       │
│  Admin API Controller · DTO Layer · Input Validation/WAF   │
├─────────────────────────────────────────────────────────────┤
│  BUSINESS LAYER                                             │
│  SSL/TLS Termination · JWT Validation · Rate Limiting      │
│  Routing Engine · Request/Response Transformation · CORS   │
├─────────────────────────────────────────────────────────────┤
│  DATA ACCESS LAYER                                          │
│  Rate Limit State Repository (Redis) · Config Repository   │
├─────────────────────────────────────────────────────────────┤
│  INTEGRATION LAYER                                          │
│  Web BFF Proxy Client · Mobile BFF Proxy Client            │
│  Identity Service Proxy Client · Redis Cache Adapter       │
├─────────────────────────────────────────────────────────────┤
│  INFRASTRUCTURE LAYER                                       │
│  Secrets Loader · Logging & Monitoring · Health Check      │
│  Error Handler                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Request Processing Pipeline

Every inbound request traverses the following ordered pipeline:

```
Client Request
  → Load Balancer (AWS ALB)
  → REST API Controller (C-GW-01)
  → Input Validation & WAF Integration (C-GW-05)
  → SSL/TLS Termination (C-GW-06)
  → Request/Response DTO Layer (C-GW-04)
  → JWT Validation Component (C-GW-07)  ← Redis blacklist check + JWKS key fetch
  → Rate Limiting & Throttling (C-GW-08) ← Redis sliding window counters
  → Routing Engine (C-GW-09)             ← Config Repository lookup
  → Request/Response Transformation (C-GW-10)
  → CORS Policy Handler (C-GW-11)
  → [Web BFF Proxy | Mobile BFF Proxy | Identity Service Proxy]
  → Upstream Response
  → Response Transformation
  → Client Response
```

---

## 3. Components

### 3.1 Presentation Layer

| ID | Component | Technology | Responsibility |
|---|---|---|---|
| C-GW-01 | REST API Controller | Kong / NGINX / AWS API GW, HTTPS/TLS | Primary HTTPS entry point for all REST traffic (F-01, F-02, F-03) |
| C-GW-02 | WebSocket Handler | WebSocket, NGINX | Persistent WSS connections for real-time stock update push (F-03) |
| C-GW-03 | Admin API Controller | REST, JWT Admin Role, HTTPS/TLS | Secured management interface for dynamic gateway configuration |
| C-GW-04 | Request/Response DTO Layer | JSON Schema, OpenAPI | Schema validation, serialization/deserialization |
| C-GW-05 | Input Validation & WAF Integration | AWS WAF, Cloudflare WAF, NGINX ModSecurity | OWASP Top 10 protections, request sanitization, header validation |

### 3.2 Business Layer

| ID | Component | Technology | Responsibility |
|---|---|---|---|
| C-GW-06 | SSL/TLS Termination | TLS 1.2+, AWS ACM, NGINX | Terminates TLS at gateway boundary; enforces TLS 1.2+ policy |
| C-GW-07 | JWT Validation Component | JWT, RS256, OAuth 2.0/OIDC | Validates JWT signature (RS256), expiry, issuer, audience, JTI blacklist |
| C-GW-08 | Rate Limiting & Throttling | Redis, Sliding Window, Kong | Per-client/per-endpoint rate limits via Redis-backed sliding window |
| C-GW-09 | Routing Engine | Kong Router, NGINX Upstream | Path/header/method-based routing to Web BFF, Mobile BFF, Identity Service |
| C-GW-10 | Request/Response Transformation | Kong Plugin, Lua, NGINX | Header injection (correlation IDs), payload reshaping, response aggregation |
| C-GW-11 | CORS Policy Handler | CORS, HTTP Headers, Kong CORS Plugin | CORS policy enforcement, preflight OPTIONS responses |

### 3.3 Data Access Layer

| ID | Component | Technology | Responsibility |
|---|---|---|---|
| C-GW-12 | Rate Limit State Repository | Redis Client, Redis Cluster, Lua | Atomic INCR/EXPIRE for sliding-window rate limit counters |
| C-GW-13 | Gateway Config Repository | PostgreSQL (Kong DB) / AWS Config API | Route definitions, plugin configurations, rate limit policies |

### 3.4 Integration Layer

| ID | Component | Technology | Responsibility |
|---|---|---|---|
| C-GW-14 | Web BFF Proxy Client | HTTP/HTTPS, Connection Pool, Circuit Breaker | Forwards authenticated requests to Web BFF (C-02) |
| C-GW-15 | Mobile BFF Proxy Client | HTTP/HTTPS, Connection Pool, Circuit Breaker | Forwards authenticated requests to Mobile BFF (C-03) |
| C-GW-16 | Identity Service Proxy Client | HTTP/HTTPS, OAuth 2.0, OIDC | Forwards auth requests to Identity & Auth Service (C-04) |
| C-GW-17 | Redis Cache Adapter | Redis Client, Redis Cluster, TLS | Unified Redis interface for rate limiting, token blacklist, OTP TTL |

### 3.5 Infrastructure Layer

| ID | Component | Technology | Responsibility |
|---|---|---|---|
| C-GW-18 | Secrets Loader | HashiCorp Vault, AWS Secrets Manager | Loads/rotates JWT public keys, Redis credentials, TLS cert references |
| C-GW-19 | Logging & Monitoring | OpenTelemetry, Datadog, Prometheus, ELK, Sentry | Structured access logs, distributed traces, operational metrics |
| C-GW-20 | Health Check Endpoint | HTTP, Kubernetes Probes | Liveness/readiness probes for load balancer and Kubernetes |
| C-GW-21 | Error Handler Component | JSON Error Responses, Correlation IDs, Sentry | Centralized error formatting with correlation IDs; masks internal details |

---

## 4. Domain Model

### 4.1 Core Entities & Value Objects

| Class | Layer | Type | Description |
|---|---|---|---|
| `GatewayRequest` | Domain | ValueObject | Canonical immutable request context carrier; accumulates correlationId, resolvedRoute, authenticatedUser through pipeline |
| `RouteConfig` | Domain | Entity | Registered gateway route with path pattern, upstream URL, auth requirements, rate limit policy, circuit breaker settings, timeout |
| `JWTPayload` | Domain | ValueObject | Decoded/validated JWT payload: sub, iss, aud, exp, iat, jti, roles |
| `RateLimitPolicy` | Domain | ValueObject | Rate limit config: maxRequests, windowSeconds, keyStrategy, burstAllowance |
| `RateLimitKey` | Domain | ValueObject | Composite key: clientId + endpoint + windowStart → Redis key string |
| `CircuitState` | Domain | Entity | Circuit breaker state: CLOSED/OPEN/HALF_OPEN, failureCount, lastFailureTime |
| `UpstreamTarget` | Domain | ValueObject | Upstream service: baseUrl, healthCheckPath, weight, isHealthy |
| `GatewayDomainEvent` | Domain | DomainEvent | Base event: eventId, eventType, correlationId, occurredAt, payload |

### 4.2 Repository Interfaces (Domain Layer — DIP Enforced)

| Interface | Implementation | Backing Store |
|---|---|---|
| `IRouteRegistry` | `InMemoryRouteRegistry` | In-memory Map with pre-compiled RegExp |
| `IRateLimitRepository` | `RedisRateLimitRepository` | Redis Cluster (atomic INCR/EXPIRE) |
| `ICircuitBreakerStateRepository` | `RedisCircuitBreakerStateRepository` | Redis Cluster (JSON serialized) |
| `ITokenBlacklistRepository` | `RedisTokenBlacklistRepository` | Redis Cluster (SET with TTL) |

### 4.3 Key DTOs

| DTO | Direction | Key Fields |
|---|---|---|
| `RateLimitResult` | Internal | currentCount, limit, remaining, windowResetAt, exceeded, retryAfterSeconds |
| `UpstreamRequest` | Outbound | targetUrl, method, headers, body, timeoutMs, correlationId |
| `UpstreamResponse` | Inbound | statusCode, headers, body, latencyMs, targetId |
| `ErrorResponseDTO` | Outbound | errorCode, message, correlationId, timestamp, details[] |
| `HealthStatus` | Internal | component, status (UP/DOWN/DEGRADED), latencyMs, details |
| `GatewayConfig` | Config | port, tlsConfig, jwtConfig, rateLimitConfig, circuitBreakerConfig, redisConfig, upstreamTargets[] |

---

## 5. API Specification

### 5.1 Base URLs

| Environment | URL |
|---|---|
| Production | `https://api.example.com/v1` |
| Staging | `https://staging-api.example.com/v1` |
| Development | `https://dev-api.example.com/v1` |

### 5.2 Authentication & Security

| Mechanism | Details |
|---|---|
| Primary Auth | OAuth 2.0 / OIDC with JWT Bearer tokens (RS256 signed) |
| JWT Algorithm | RS256 — asymmetric; public keys at `/.well-known/jwks.json` |
| Access Token TTL | 15 minutes |
| Refresh Token TTL | 7 days (30 days with `rememberMe: true`) |
| Bearer Header | `Authorization: Bearer <access_token>` |
| API Key Header | `X-API-Key: <api_key>` (internal monitoring/admin only) |
| TLS | TLS 1.2+ enforced; HTTP → HTTPS redirect; HSTS applied |
| WAF | AWS WAF / Cloudflare WAF; OWASP Top 10 rule sets |
| CORS | Restricted to registered web/mobile app domains |
| Security Headers | `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Content-Security-Policy`, `X-Request-ID`, `X-Correlation-ID` |

**OAuth2 Scopes:**

| Scope | Purpose |
|---|---|
| `openid` | OIDC identity |
| `profile` | User profile read |
| `email` | Email read |
| `write:profile` | Profile update |
| `admin` | Admin operations |

**RBAC Roles:** `user` · `admin` · `service`

### 5.3 Rate Limiting

| Tier | Strategy | Limits |
|---|---|---|
| Anonymous | Per IP, sliding window | 60–200 req/min (endpoint-dependent) |
| Authenticated | Per user ID, sliding window | 20–200 req/min (endpoint-dependent) |
| Auth Endpoints | Per IP, strict | 5–10 req/min (brute-force protection) |
| OTP Endpoints | Per IP, strict | 5 req/min; resend: 3 req/10 min |
| Admin | Per admin user | 30 req/min |

**Rate Limit Response Headers:** `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After` (on 429)

### 5.4 Endpoints

#### System Operations

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/health` | None | 60/min per IP | Gateway health check (Redis, BFFs, Identity Service) |
| `GET` | `/metrics` | API Key | 30/min per key | Prometheus-compatible metrics |
| `GET` | `/api/v1/info` | None | 60/min per IP | API metadata and version |
| `GET` | `/.well-known/openid-configuration` | None | 60/min per IP | OIDC discovery document |

#### Authentication (F-01)

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/api/v1/auth/register/email` | None | 10/min per IP | Register via email; triggers email verification |
| `POST` | `/api/v1/auth/register/mobile` | None | 5/min per IP | Register via mobile; triggers OTP via SMS |
| `POST` | `/api/v1/auth/verify-otp` | None | 5/min per IP | Verify 6-digit OTP (5-min TTL) |
| `POST` | `/api/v1/auth/verify-email` | None | 10/min per IP | Verify email via token link |
| `POST` | `/api/v1/auth/resend-verification` | None | 3/10 min per IP | Resend email/OTP verification |
| `POST` | `/api/v1/auth/login` | None | 10/min per IP | Authenticate; returns JWT access + refresh tokens |
| `POST` | `/api/v1/auth/refresh` | Refresh Token | 20/min per user | Rotate access token |
| `POST` | `/api/v1/auth/logout` | Bearer JWT | 20/min per user | Invalidate tokens via Redis blacklist |

#### User Management (F-01)

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/v1/users/{userId}/profile` | Bearer JWT | 60/min per user | Get own user profile |
| `PUT` | `/api/v1/users/{userId}/profile` | Bearer JWT | 20/min per user | Update user profile |
| `DELETE` | `/api/v1/users/{userId}` | Bearer JWT | 5/hour per user | GDPR right-to-erasure account deletion |

#### Product Search (F-02)

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/v1/search` | Optional JWT | 100/min IP; 200/min user | Full-text search with facets, sorting, filtering |
| `GET` | `/api/v1/search/suggestions` | None | 200/min per IP | Autocomplete suggestions (min 2 chars, 30s cache) |
| `GET` | `/api/v1/categories` | None | 120/min per IP | Category hierarchy tree (1-hour cache, ETag) |
| `GET` | `/api/v1/categories/{categoryId}/products` | None | 100/min per IP | Products by category with sorting/filtering |

#### Product Listing (F-03)

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/v1/products` | None | 100/min per IP | Paginated product listing (cursor + page-based) |
| `GET` | `/api/v1/products/featured` | None | 120/min per IP | Featured products (5-min cache) |
| `GET` | `/api/v1/products/{productId}` | None | 200/min per IP | Product detail (2-min cache, ETag) |

#### Gateway Management

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/v1/gateway/rate-limit/status` | Bearer JWT / API Key | 60/min per user | Current rate limit status for client |
| `GET` | `/api/v1/admin/gateway/config` | Bearer JWT (admin) | 30/min per admin | Gateway routing and rate limit config |

### 5.5 Search Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `q` | string | required | Search keyword(s) (min 1 char) |
| `page` | integer | 1 | Page number |
| `limit` | integer | 20 (max 100) | Items per page |
| `sort` | enum | `relevance` | `relevance`, `price_asc`, `price_desc`, `rating_desc`, `newest` |
| `category` | string | — | Filter by category ID |
| `min_price` | number | — | Minimum price filter |
| `max_price` | number | — | Maximum price filter |
| `min_rating` | number | — | Minimum rating (1.0–5.0) |
| `in_stock` | boolean | — | Show only in-stock products |

### 5.6 Product Listing Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `page` | integer | 1 | Page number |
| `limit` | integer | 20 (max 100) | Items per page |
| `cursor` | string | — | Base64-encoded cursor for cursor-based pagination |
| `sort` | enum | `popularity` | `price_asc`, `price_desc`, `rating_desc`, `newest`, `popularity` |
| `category` | string | — | Filter by category ID |
| `in_stock` | boolean | — | Show only in-stock products |

---

## 6. Data Models

### 6.1 Request Models

#### `EmailRegistrationRequest`
```json
{
  "email": "user@example.com",          // string, format:email, required, maxLength:255
  "password": "SecureP@ss1",            // string, format:password, required, min:8, max:128
  "firstName": "Jane",                  // string, required, min:1, max:100
  "lastName": "Doe",                    // string, required, min:1, max:100
  "gdprConsent": true,                  // boolean, required, must be true
  "marketingConsent": false             // boolean, optional, default:false
}
```

#### `MobileRegistrationRequest`
```json
{
  "mobileNumber": "+447911123456",      // string, E.164 format, required
  "firstName": "Jane",                  // string, required
  "lastName": "Doe",                    // string, required
  "gdprConsent": true,                  // boolean, required, must be true
  "marketingConsent": false             // boolean, optional
}
```

#### `OtpVerificationRequest`
```json
{
  "identifier": "+447911123456",        // string, required (mobile or email)
  "otp": "482910",                      // string, pattern:^[0-9]{6}$, required
  "purpose": "registration"             // enum: registration|login|password_reset
}
```

#### `LoginRequest`
```json
{
  "identifier": "user@example.com",     // string, required (email or mobile)
  "password": "SecureP@ss1",            // string, required
  "rememberMe": false                   // boolean, optional, default:false
}
```

#### `TokenRefreshRequest`
```json
{
  "refreshToken": "<opaque_token>"      // string, required
}
```

#### `UpdateProfileRequest`
```json
{
  "firstName": "Jane",                  // string, optional, min:1, max:100
  "lastName": "Doe",                    // string, optional, min:1, max:100
  "displayName": "Jane D.",             // string, optional, max:150
  "preferredLanguage": "en-GB",         // string, optional, pattern:^[a-z]{2}(-[A-Z]{2})?$
  "marketingConsent": true              // boolean, optional
}
```

#### `DeleteAccountRequest`
```json
{
  "password": "SecureP@ss1",            // string, required (re-auth confirmation)
  "reason": "No longer needed"          // string, optional, max:500
}
```

### 6.2 Response Models

#### `AuthTokenResponse`
```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "<opaque_refresh_token>",
  "tokenType": "Bearer",
  "expiresIn": 900,
  "scope": "openid profile email"
}
```

#### `RegistrationResponse`
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "pending_verification",
  "message": "Registration successful. Please verify your email address.",
  "verificationMethod": "email"
}
```

#### `ProductCard` (used in listings and search results)
```json
{
  "productId": "uuid",
  "name": "Wireless Headphones Pro",
  "slug": "wireless-headphones-pro",
  "price": {
    "amount": 79.99,
    "currency": "GBP",
    "originalAmount": 99.99,           // nullable — null if no discount
    "discountPercentage": 20.0         // nullable — null if no discount
  },
  "rating": {
    "average": 4.3,
    "count": 1247
  },
  "stockStatus": "in_stock",           // enum: in_stock|low_stock|out_of_stock|pre_order
  "thumbnailUrl": "https://cdn.example.com/...",  // nullable — null triggers placeholder
  "categoryId": "electronics",
  "categoryName": "Electronics"
}
```

#### `PaginationMeta`
```json
{
  "page": 1,
  "limit": 20,
  "totalItems": 1543,
  "totalPages": 78,
  "hasNextPage": true,
  "hasPreviousPage": false,
  "nextCursor": "base64encodedcursor==",   // nullable
  "previousCursor": null                   // nullable
}
```

#### `ProductSearchResponse`
```json
{
  "query": "wireless headphones",
  "data": [ /* ProductCard[] */ ],
  "pagination": { /* PaginationMeta */ },
  "facets": {
    "categories": [{"id": "electronics", "name": "Electronics", "count": 45}],
    "priceRanges": [{"label": "£0–£50", "min": 0, "max": 50, "count": 12}],
    "ratings": [{"rating": 4.0, "count": 30}]
  },
  "message": null
}
```

#### `HealthResponse`
```json
{
  "status": "healthy",                  // enum: healthy|degraded|unhealthy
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

### 6.3 Error Models

#### `ErrorResponse` (all errors)
```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested resource could not be found.",
    "status": 404,
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "550e8400-e29b-41d4-a716-446655440000",
    "path": "/api/v1/products/nonexistent-id"
  }
}
```

#### `ValidationErrorResponse` (HTTP 400)
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed. Please check the provided fields.",
    "status": 400,
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "uuid",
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

#### `RateLimitErrorResponse` (HTTP 429)
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later.",
    "status": 429,
    "retryAfter": 60,
    "limit": 10,
    "remaining": 0,
    "resetAt": "2024-01-15T10:31:00Z"
  }
}
```

---

## 7. Error Handling Contract

| HTTP Status | Error Code(s) | Scenario |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Malformed request, invalid JSON, missing required fields, schema violation |
| 401 | `TOKEN_MISSING`, `TOKEN_INVALID`, `TOKEN_EXPIRED`, `OTP_INVALID`, `OTP_EXPIRED`, `CREDENTIALS_INVALID` | Auth failures |
| 403 | `INSUFFICIENT_PERMISSIONS`, `ACCOUNT_NOT_VERIFIED`, `ACCOUNT_SUSPENDED`, `ACCOUNT_LOCKED` | Authorization failures |
| 404 | `USER_NOT_FOUND`, `PRODUCT_NOT_FOUND`, `CATEGORY_NOT_FOUND` | Resource not found |
| 409 | `EMAIL_ALREADY_REGISTERED`, `MOBILE_ALREADY_REGISTERED`, `EMAIL_ALREADY_VERIFIED` | Duplicate resource |
| 422 | `EMPTY_SEARCH_QUERY`, `OTP_PURPOSE_MISMATCH` | Semantic validation failure |
| 429 | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded; includes `Retry-After` header |
| 500 | `INTERNAL_SERVER_ERROR` | Unexpected server error; details logged internally |
| 502 | `UPSTREAM_UNAVAILABLE` | Downstream service unreachable |
| 503 | `REGISTRATION_SERVICE_UNAVAILABLE`, `SEARCH_SERVICE_UNAVAILABLE`, `NOTIFICATION_SERVICE_UNAVAILABLE` | Downstream temporarily unavailable; includes `Retry-After` |
| 504 | `UPSTREAM_TIMEOUT` | Downstream exceeded 30s timeout |

**Key Error Handling Rules:**
- All errors return `ErrorResponse` JSON with `code`, `message`, `status`, `timestamp`, `requestId`, `path`
- HTTP 400 additionally includes `fields[]` array with per-field validation details
- Sensitive fields (`password`, `otp`) have `rejectedValue` omitted from validation errors
- Every request receives a unique `X-Request-ID` (UUID) propagated to all downstream services
- Search zero-results → HTTP 200 with empty `data[]` and descriptive `message` field (NOT 404)
- Empty category → HTTP 200 with empty `data[]` and appropriate `message` (NOT 404)
- GDPR: Duplicate email/mobile errors use generic messages to prevent user enumeration
- Circuit breaker open → HTTP 503 immediately without upstream attempt

---

## 8. Key Flows

### 8.1 Email Registration Flow (F-01)
```
Client → POST /api/v1/auth/register/email
  → WAF validation → TLS termination → DTO schema validation
  → Rate limit check (10/min per IP)
  → Route to Identity Service Proxy Client
  → Identity & Auth Service (C-04) → User Account Service (C-05)
  → Notification Service (C-12) dispatches verification email
  ← 201 RegistrationResponse {userId, status: "pending_verification"}
```

### 8.2 JWT-Protected Request Flow
```
Client → GET /api/v1/users/{userId}/profile
  → WAF → TLS → DTO validation
  → JWT Validation: extract Bearer token → JWKS key fetch (cached)
    → RS256 signature verify → claims validate (exp, iss, aud)
    → Redis blacklist check (JTI lookup)
  → Rate limit check (60/min per user)
  → Route to Web BFF Proxy Client → Web BFF (C-02) → User Account Service (C-05)
  ← 200 UserProfileResponse
```

### 8.3 Product Search Flow (F-02)
```
Client → GET /api/v1/search?q=wireless+headphones&sort=relevance&page=1
  → WAF → TLS → DTO validation
  → Optional JWT validation (personalization)
  → Rate limit check (100/min IP or 200/min user)
  → Route to Web/Mobile BFF Proxy Client
  → BFF → Product Search Service (C-06) [Elasticsearch]
  ← 200 ProductSearchResponse {data[], pagination, facets}
  (Redis cache: 60s TTL for identical query params)
```

### 8.4 Real-Time Stock Update Flow (F-03)
```
Client → WSS /ws/v1/stock-updates (WebSocket upgrade)
  → JWT validation on upgrade handshake
  → Rate limit check on connection establishment
  → Persistent WebSocket connection established
  ← InventoryUpdated events pushed to client
```

### 8.5 Token Refresh Flow
```
Client → POST /api/v1/auth/refresh {refreshToken}
  → Rate limit check (20/min per user)
  → Route to Identity Service Proxy Client
  → Identity & Auth Service validates refresh token
  → Token rotation: new access + refresh tokens issued; old refresh token invalidated
  ← 200 AuthTokenResponse {accessToken, refreshToken, expiresIn: 900}
```

### 8.6 Logout / Token Invalidation Flow
```
Client → POST /api/v1/auth/logout (Bearer JWT)
  → JWT validation
  → Route to Identity Service Proxy Client
  → Identity & Auth Service processes logout
  → Redis: SET token_blacklist:{jti} EX {ttl} (access token JTI)
  → Redis: invalidate refresh token
  ← 204 No Content
```

---

## 9. External Dependencies

| Service | ID | Interface | Technology | Purpose |
|---|---|---|---|---|
| Web BFF | C-02 | `iface-gw-web-bff` | HTTP/HTTPS, REST/GraphQL | Receives routed web client requests |
| Mobile BFF | C-03 | `iface-gw-mobile-bff` | HTTP/HTTPS, REST | Receives routed mobile client requests |
| Identity & Auth Service | C-04 | `iface-gw-identity` | HTTP/HTTPS, OAuth 2.0, OIDC | Auth requests, token introspection |
| Redis Cache Layer | C-10 | `iface-gw-redis` | Redis Cluster, TLS | Rate limiting state, token blacklist, OTP TTL |
| Secrets Management | C-15 | `iface-gw-secrets` | HashiCorp Vault / AWS SM | JWT keys, Redis credentials, TLS cert refs |
| WAF | — | AWS WAF / Cloudflare | WAF API | OWASP Top 10 threat filtering |
| Observability Stack | — | `iface-gw-observability` | OpenTelemetry, Datadog, ELK | Logs, metrics, traces |
| Load Balancer | — | AWS ALB | HTTP Health Check | HA traffic distribution |
| TLS Certificate Authority | — | AWS ACM / Let's Encrypt | ACME Protocol | TLS certificate provisioning |

### 9.1 Redis Key Patterns

| Operation | Key Pattern | Command | TTL |
|---|---|---|---|
| Rate limit counter | `rate_limit:{clientId}:{endpoint}` | `INCR` + `EXPIRE` | Window seconds |
| Token blacklist | `token_blacklist:{jti}` | `SET EX` | Token remaining TTL |
| OTP TTL check | `otp:{identifier}:{purpose}` | `EXISTS` | 5 minutes |

---

## 10. Observability

### 10.1 Structured Access Log Fields
```
{method, path, status, latency_ms, client_ip, correlation_id, user_id, upstream_service, upstream_latency_ms}
```

### 10.2 Prometheus Metrics

| Metric | Type | Labels | Purpose |
|---|---|---|---|
| `gateway_request_duration_ms` | Histogram | route, status_code | P50/P95/P99 latency SLA monitoring |
| `gateway_request_total` | Counter | route, method, status | Throughput monitoring |
| `gateway_rate_limit_rejected_total` | Counter | client_id, endpoint | Abuse detection |
| `gateway_circuit_breaker_state` | Gauge | target_id, state | Operational alerting |
| `gateway_auth_failure_total` | Counter | reason | Security monitoring |

### 10.3 Distributed Tracing
- `X-Request-ID`: Gateway-assigned UUID per request; propagated to all downstream services
- `X-Correlation-ID`: Client-provided for end-to-end tracing; bound to AsyncLocalStorage context
- All log statements within a request context carry the same correlation ID via `Logger` + `AsyncLocalStorage`

---

## 11. Health & Readiness

### 11.1 Endpoints

| Endpoint | Type | Checks |
|---|---|---|
| `GET /health/live` | Liveness | Process alive |
| `GET /health/ready` | Readiness | Redis connectivity + upstream BFF reachability |
| `GET /health/status` | Full status | All dependencies with latency |

### 11.2 Readiness Check Logic
```
HealthCheckController.readiness():
  1. Redis PING → HealthStatus {component: "redis", status: UP/DOWN}
  2. HttpProxyClient.healthCheck(webBFF) → HealthStatus
  3. HttpProxyClient.healthCheck(mobileBFF) → HealthStatus
  4. If any DOWN → HTTP 503 {status: "unhealthy", dependencies: {...}}
  5. If all UP → HTTP 200 {status: "healthy", dependencies: {...}}
```

---

## 12. Circuit Breaker

The `CircuitBreakerService` implements a three-state automaton with Redis-persisted state for cross-instance coordination:

| State | Behavior |
|---|---|
| `CLOSED` | Normal operation; failures counted |
| `OPEN` | All requests immediately return HTTP 503; no upstream calls |
| `HALF_OPEN` | Limited probe requests allowed; success → CLOSED, failure → OPEN |

**Configuration:** Failure threshold, reset timeout, and half-open attempt count are configurable per upstream target via `GatewayConfig`.

---

## 13. Caching Strategy

| Endpoint | Cache Layer | TTL | Invalidation |
|---|---|---|---|
| `GET /api/v1/search` | Redis | 60 seconds | Query param hash key |
| `GET /api/v1/search/suggestions` | Redis | 30 seconds | Query param hash key |
| `GET /api/v1/categories` | Redis + ETag | 1 hour | ETag-based conditional requests |
| `GET /api/v1/products` | Redis + ETag | 60 seconds | ETag-based conditional requests |
| `GET /api/v1/products/featured` | Redis | 5 minutes | TTL expiry |
| `GET /api/v1/products/{productId}` | Redis + ETag | 2 minutes | ETag-based conditional requests |
| `GET /.well-known/openid-configuration` | HTTP Cache | 1 hour | `Cache-Control: max-age=3600` |
| JWKS public keys | In-memory (JWKSClient) | TTL-based | Key rotation event |

---

## 14. Security Architecture

### 14.1 Defense-in-Depth Layers

```
Layer 1: WAF (AWS WAF / Cloudflare) — OWASP Top 10, DDoS, IP reputation
Layer 2: TLS 1.2+ Termination — encrypted transport
Layer 3: Input Validation — JSON schema, payload size, header validation
Layer 4: JWT Validation — RS256 signature, claims, JTI blacklist
Layer 5: Rate Limiting — per-IP and per-user sliding window
Layer 6: CORS Policy — origin restriction
Layer 7: RBAC — role-based access control via JWT claims
Layer 8: Secrets Management — no hardcoded credentials; Vault/AWS SM
Layer 9: Response Sanitization — internal headers stripped before client response
```

### 14.2 GDPR Compliance Controls
- `gdprConsent: true` required on all registration requests
- `DELETE /api/v1/users/{userId}` implements right-to-erasure with password re-confirmation
- Duplicate registration errors use generic messages to prevent user enumeration
- PII fields never included in search indexes or cache layers
- `rejectedValue` omitted for sensitive fields in validation errors

### 14.3 Token Security
- Access tokens: RS256-signed JWT, 15-minute TTL, stored in memory (web)
- Refresh tokens: opaque, 7/30-day TTL, stored in HttpOnly secure cookie (web) or secure keychain (mobile)
- Token rotation on every refresh: new refresh token issued, old one invalidated
- Logout: JTI added to Redis blacklist with remaining TTL; checked on every protected request

---

## 15. Deployment & Scalability

### 15.1 Active-Active HA Design
- **Stateless gateway instances**: all mutable state (rate limits, circuit breaker state, token blacklist) externalized to Redis Cluster
- **Horizontal scaling**: add gateway instances without coordination; Redis provides shared state
- **Zero-downtime rolling deployments**: readiness probe ensures traffic only routes to healthy instances
- **Load balancer**: AWS ALB distributes traffic; health probe at `GET /health/ready`

### 15.2 Configuration Management
- `GatewayConfig.fromEnv()`: static factory loads all config from environment variables at startup
- `validate()`: fails fast on missing required configuration before accepting traffic
- Secrets Loader: JWT public keys, Redis credentials, TLS cert references loaded from Vault/AWS SM; supports rotation without restart

### 15.3 Admin API
Dynamic gateway reconfiguration without redeployment via `GET/POST/PUT/DELETE /admin/routes` and `GET/PUT /admin/rate-limits`. Supports operational agility for flash sale scenarios.

---

## 16. Acceptance Criteria

### AC-01: Authentication Enforcement
- [ ] All protected endpoints return HTTP 401 for missing/invalid/expired JWT tokens
- [ ] JWT RS256 signature verified against JWKS public keys on every request
- [ ] Blacklisted JTIs (post-logout) rejected with HTTP 401 `TOKEN_INVALID`
- [ ] Admin endpoints return HTTP 403 for non-admin JWT role claims

### AC-02: Rate Limiting
- [ ] Per-IP rate limits enforced for anonymous endpoints
- [ ] Per-user rate limits enforced for authenticated endpoints
- [ ] HTTP 429 returned with `Retry-After` header and `RateLimitErrorResponse` body on limit breach
- [ ] Rate limit counters consistent across all active-active gateway instances (Redis-backed)
- [ ] Auth endpoints limited to 5–10 req/min per IP

### AC-03: Request Routing
- [ ] Web client requests routed to Web BFF (C-02)
- [ ] Mobile client requests routed to Mobile BFF (C-03)
- [ ] Auth requests routed to Identity & Auth Service (C-04)
- [ ] WebSocket connections established at `WSS /ws/v1/stock-updates` with JWT validation on upgrade

### AC-04: Error Handling
- [ ] All errors return `ErrorResponse` JSON with `code`, `message`, `status`, `timestamp`, `requestId`, `path`
- [ ] HTTP 400 includes `fields[]` array with per-field validation details
- [ ] Search zero-results returns HTTP 200 with empty `data[]` (not 404)
- [ ] Circuit breaker open returns HTTP 503 immediately without upstream call

### AC-05: Observability
- [ ] Every request emits structured access log with `{method, path, status, latency_ms, client_ip, correlation_id}`
- [ ] `X-Request-ID` assigned and propagated to all downstream services
- [ ] Prometheus metrics exposed at `/metrics` (request duration, rate limit hits, circuit breaker state, auth failures)
- [ ] Health check at `/health/ready` returns HTTP 503 when Redis or upstream BFFs are unreachable

### AC-06: Security
- [ ] TLS 1.2+ enforced; HTTP requests redirected to HTTPS
- [ ] WAF blocks OWASP Top 10 attack patterns
- [ ] Internal headers stripped from upstream responses before client delivery
- [ ] GDPR: `gdprConsent: true` required on registration; duplicate errors use generic messages
- [ ] Secrets loaded from Vault/AWS SM; no hardcoded credentials

### AC-07: Performance & HA
- [ ] Gateway instances are stateless; horizontal scaling adds instances without coordination
- [ ] Readiness probe at `/health/ready` prevents traffic to unhealthy instances
- [ ] Redis-backed circuit breaker state shared across all active-active instances
- [ ] JWKS public keys cached in-memory to minimize JWKS endpoint round-trips
- [ ] Route patterns compiled to RegExp at registration time (not per-request)

---

## 17. OpenAPI Specification

The complete OpenAPI 3.0.3 specification is embedded in the `api_specification.openapi_spec` field of the service LLD and covers all 22 endpoints across 7 functional categories with full request/response schemas, security schemes, reusable parameters, and standardized error response components.

**Key OpenAPI Components:**
- `securitySchemes`: `bearerAuth` (JWT RS256), `apiKeyAuth` (X-API-Key)
- `parameters`: `UserId`, `Page`, `Limit`, `SortSearch`, `SortListing`, `CategoryFilter`, `MinPrice`, `MaxPrice`, `MinRating`, `InStock`
- `responses`: `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ValidationError`, `RateLimitError`, `ServiceUnavailableError`
- `schemas`: All request/response/error models defined above

---

*Specification generated from Architecture MCP — SVC-001 API Gateway Service LLD*
*org_id: 95bd4e80-e002-4fe5-ab71-fa85aad9fec8 | project_id: 8265d987-0cd7-449f-9dcd-4738381a9c23*
```