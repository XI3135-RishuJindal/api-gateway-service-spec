# API Gateway Service (S-API-GW) — Proposal

Purpose and business value
- Central ingress for all client traffic to downstream bounded-context services (e.g., Employees, Org, Attendance, Leave, Integration Hub, Auth).
- Enforces cross-cutting concerns: authentication (JWT), authorization (OAuth2 scopes), per-tenant rate limiting, WAF protection, request normalization, observability (OpenTelemetry), and correlation IDs.
- Improves reliability with consistent timeouts/retries, canary/blue-green traffic shifting, and upstream mTLS.
- Reduces duplicated logic across services and provides a unified entry point for governance, security, and monitoring.

In scope
- Terminate client connections (TLS), normalize requests, and proxy to downstream services over mTLS.
- Validate JWTs and enforce OAuth2 scopes per route.
- Apply per-tenant rate limits.
- Execute WAF rules pre-routing.
- Inject and propagate correlation IDs (X-Correlation-ID) and emit telemetry via OpenTelemetry.
- Support canary and blue-green deployments via traffic-shifting rules.
- Configuration models: ApiRouteConfig, RateLimitPolicy, JwtValidationConfig, WafRule, CorrelationContext.

Out of scope
- Domain/business logic of downstream services (Employees, Org, Attendance, Leave, Integration Hub, Auth).
- Persistent domain data storage (beyond gateway configuration and ephemeral caches).
- UI/Frontend experiences.
- Detailed control-plane/admin APIs for managing configurations (TBD if required by product scope).

Responsibilities (summary)
- Ingress, TLS termination, request normalization.
- WAF filtering and security screening.
- JWT validation and OAuth2 scope enforcement.
- Per-tenant rate limiting and quota enforcement.
- Header-based correlation ID handling and OpenTelemetry trace/metric export.
- Dynamic routing, load balancing, and traffic shifting (blue-green, canary).
- Secure upstream connectivity (mTLS), error mapping, and standard response behavior.

Impacted/depending systems and data stores
- Upstream/infra dependencies:
  - Identity & Access (JWT/OIDC, scopes, JWKS retrieval or introspection as configured)
  - Observability (OpenTelemetry exporters/collectors)
  - Secrets Management (certs, keys, JWKS cache, upstream TLS material)
- Downstream targets (routed via gateway):
  - Employees Service, Org Service, Attendance Service, Leave Service, Integration Hub, Auth Service (and other bounded contexts configured via ApiRouteConfig)
- Data stores
  - No domain data stores. Configuration state for ApiRouteConfig/RateLimitPolicy/JwtValidationConfig/WafRule may reside in gateway configuration backends (details TBD).

Acceptance criteria
- Routing and security pipeline
  - For any configured ApiRouteConfig R that matches an inbound request, the gateway MUST:
    - Normalize the request (URI normalization and header sanitation) and execute WAF rules prior to routing.
    - Validate JWT according to JwtValidationConfig and reject invalid tokens with 401.
    - Enforce OAuth2 scopes for the matched route and reject insufficient scopes with 403.
    - Apply per-tenant rate limits using RateLimitPolicy; excess requests MUST receive 429 with Retry-After when applicable.
    - Inject or propagate X-Correlation-ID and include it in upstream and downstream hops as well as logs/metrics/traces.
    - Route to the configured upstream using mTLS and apply configured timeouts and retry policies.
- Traffic shifting
  - For any ApiRouteConfig with canary/blue-green rules, the gateway MUST distribute traffic according to configured weights and MUST allow weights to be adjusted without downtime.
- Observability
  - The gateway MUST emit traces and metrics compatible with OpenTelemetry for each routed request, including correlation IDs.
- Error behavior
  - The gateway SHOULD map common upstream errors/timeouts to consistent client responses (e.g., 5xx on repeated upstream failures, 504 on timeout) and include correlation ID in error responses when safe.
- Related features
  - This change supports features: F-01, F-02 (details TBD at feature