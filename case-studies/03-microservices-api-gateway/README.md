# Case Study 03: Microservices API Gateway

**Domain:** Cloud-Native / API Platform — Enterprise SaaS
**Complexity:** High
**Regulatory Context:** SOC 2 Type II, GDPR (if EU users), internal data residency policies

---

## 1. System Overview

### What it does

An API gateway is the single entry point for all external and internal consumers in a
microservices architecture. It handles authentication, authorisation, rate limiting, routing,
request transformation, and observability aggregation. It is the most critical infrastructure
component in a distributed system — a misconfiguration or bug here affects every consumer.

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Consumers ["API Consumers"]
        WEB[Web Frontend]
        MOB[Mobile App]
        TPP[Third-Party Partners]
        SVC[Internal Microservices]
    end

    subgraph Gateway ["API Gateway Layer"]
        GW[API Gateway: Kong / Azure APIM]
        AUTH[Auth Plugin: JWT Validation]
        RL[Rate Limiter Plugin]
        TR[Request Transformer]
        CACHE_GW[Response Cache Plugin]
        LOG[Logging & Tracing Plugin]
    end

    subgraph Services ["Upstream Microservices"]
        USER_SVC[User Service]
        ORDER_SVC[Order Service]
        PRODUCT_SVC[Product Service]
        NOTIF_SVC[Notification Service]
        BILLING_SVC[Billing Service]
    end

    subgraph Infra ["Supporting Infrastructure"]
        IDP[Identity Provider: Azure AD / Auth0]
        REDIS[(Redis: Rate Limit + Cache)]
        KAFKA[(Kafka: Event Bus)]
        PROM[Prometheus + Grafana]
        JAEGER[Jaeger: Distributed Tracing]
    end

    WEB --> GW
    MOB --> GW
    TPP --> GW
    SVC --> GW
    GW --> AUTH --> IDP
    GW --> RL --> REDIS
    GW --> CACHE_GW --> REDIS
    GW --> LOG --> PROM
    GW --> LOG --> JAEGER
    GW --> TR
    GW --> USER_SVC
    GW --> ORDER_SVC
    GW --> PRODUCT_SVC
    GW --> NOTIF_SVC
    GW --> BILLING_SVC
    ORDER_SVC --> KAFKA
    BILLING_SVC --> KAFKA
```

#### Data Flow Diagram — API Request Lifecycle

```mermaid
flowchart LR
    Client([API Consumer]) --> |"HTTP request + Bearer token"| GW[API Gateway]
    GW --> |"Extract JWT"| AUTH[JWT Validation]
    AUTH --> |"Verify signature\nCheck expiry\nCheck audience"| IDP[(Identity Provider)]
    IDP --> |"Token valid + claims"| AUTH
    AUTH --> |"Claims: userId, roles, scopes"| GW
    GW --> |"Check rate limit bucket\nconsumer:userId:endpoint"| RL[(Redis Rate Limiter)]
    RL --> |"429 if exceeded"| Client
    RL --> |"Allowed"| GW
    GW --> |"Transform request\nInject correlation-id header"| UPSTREAM[Upstream Service]
    UPSTREAM --> |"Response"| GW
    GW --> |"Transform response\nStrip internal headers\nAdd CORS headers"| Client
    GW --> |"Emit span"| TRACE[Distributed Tracer]
    GW --> |"Emit metrics"| METRICS[Prometheus]
```

#### Sequence Diagram — Authenticated Order Creation

```mermaid
sequenceDiagram
    participant C as Mobile App
    participant GW as API Gateway
    participant IDP as Identity Provider
    participant RL as Rate Limiter (Redis)
    participant OS as Order Service
    participant BS as Billing Service
    participant KF as Kafka

    C->>GW: POST /v1/orders {items, paymentMethod} + Bearer JWT
    GW->>IDP: Introspect / verify JWT
    IDP-->>GW: {valid: true, userId: "u-123", scopes: ["orders:write"]}
    GW->>RL: incr(key="u-123:/v1/orders:POST", window=60s)
    RL-->>GW: count=3, limit=100 → ALLOW
    GW->>OS: POST /internal/orders (+ X-User-Id, X-Correlation-Id headers)
    OS->>BS: POST /internal/billing/reserve {userId, amount}
    BS-->>OS: {reservationId: "R-9921", status: RESERVED}
    OS-->>GW: {orderId: "O-5511", status: CREATED}
    OS->>KF: Publish OrderCreated event
    GW-->>C: 201 Created {orderId, status, estimatedDelivery}
```

#### Service Dependency Graph (for failure impact analysis)

```mermaid
graph LR
    GW[API Gateway] --> US[User Service]
    GW --> OS[Order Service]
    GW --> PS[Product Service]
    GW --> BS[Billing Service]
    GW --> NS[Notification Service]
    OS --> US
    OS --> PS
    OS --> BS
    BS --> US
    NS --> US
    OS --> NS

    style GW fill:#ff6b6b,color:#fff
    style OS fill:#ffa94d,color:#fff
    style BS fill:#ffa94d,color:#fff
```

#### Entity Relationship Diagram

```mermaid
erDiagram
    API_CONSUMER ||--o{ API_REQUEST : "sends"
    API_REQUEST ||--|| RATE_LIMIT_BUCKET : "increments"
    API_REQUEST ||--|| UPSTREAM_ROUTE : "matched to"
    API_REQUEST ||--o| AUTH_TOKEN : "validated by"
    API_REQUEST ||--|| TRACE_SPAN : "emits"
    API_CONSUMER ||--o{ RATE_LIMIT_BUCKET : "has (per endpoint)"

    API_CONSUMER {
        string consumer_id PK
        string name
        string type "INTERNAL|PARTNER|PUBLIC"
        string auth_method "JWT|API_KEY|MTLS"
        int rate_limit_rps
    }
    AUTH_TOKEN {
        string jti PK
        string consumer_id FK
        string[] scopes
        string issuer
        timestamp issued_at
        timestamp expires_at
    }
    UPSTREAM_ROUTE {
        string route_id PK
        string path_pattern
        string method
        string upstream_url
        string[] required_scopes
        int timeout_ms
        bool cache_enabled
    }
    TRACE_SPAN {
        string span_id PK
        string trace_id
        string route_id FK
        int status_code
        int latency_ms
        timestamp timestamp
    }
```

### Tech Stack

| Layer | Technology |
|---|---|
| API Gateway | Kong Gateway / Azure API Management |
| Auth | JWT (RS256), OAuth 2.0, Azure AD |
| Rate Limiting | Redis (sliding window) |
| Caching | Redis |
| Tracing | Jaeger / Azure Application Insights |
| Metrics | Prometheus + Grafana |
| Service Mesh | Istio (mTLS between services) |
| Infra | Azure AKS |
| CI/CD | GitHub Actions, Helm |

### Key Integration Points

- **Identity Provider**: Token introspection endpoint must be fast; its latency directly adds to every request's cost
- **Upstream services**: The gateway must handle upstream timeouts, errors, and circuit-break gracefully
- **Redis**: If Redis is unavailable, rate limiting and caching must degrade gracefully (fail-open or fail-closed depending on policy)
- **Third-party partners**: mTLS certificate management; partner-specific rate limits and scopes

---

## 2. Risk Surface Analysis

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| JWT with expired or invalid signature accepted (misconfigured validation) | Auth | Low | Critical | P1 |
| Auth bypass via path traversal or route confusion | Routing | Low | Critical | P1 |
| Rate limiter fails open when Redis is down — unlimited traffic hits upstream | Rate Limiting | Medium | High | P1 |
| Contract drift: upstream service changes response shape, gateway passes it through | Contract | High | High | P1 |
| Cascading failure: slow upstream causes gateway thread exhaustion | Resilience | Medium | High | P1 |
| Sensitive headers (internal service tokens) leaked to external consumers | Security | Low | High | P1 |
| Scope not enforced — consumer reads data they shouldn't | Authorisation | Low | Critical | P1 |
| Cache poisoning — response for user A served to user B | Caching | Low | High | P1 |
| Correlation ID not propagated — trace lost across service boundary | Observability | High | Medium | P2 |
| Gateway config deployed without review — breaks a route in production | Config Mgmt | Medium | High | P2 |

### Threat Model Highlights

- **JWT algorithm confusion**: An attacker submits a `none` algorithm JWT or switches HS256 to RS256.
  Validate that the gateway enforces algorithm pinning.
- **Path traversal / route shadowing**: `/v1/admin/../users` may match a less-restricted route pattern.
  Test with URL-encoded and double-encoded path variants.
- **Partner token reuse**: A partner token scoped to `orders:read` must not grant `orders:write` on
  any route, even via indirect calls through other services.

---

## 3. Test Strategy

### Layers & Ownership

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Unit | Route matching logic, transformer rules, rate limit algorithm | Dev | Jest / pytest |
| Contract | API schema validation for all upstream services | QA | Pact (consumer-driven), schemathesis |
| Integration | Gateway → upstream round-trip with real routing | QA | pytest, Docker Compose |
| Security | JWT attack vectors, auth bypass, header injection | Security / QA | Burp Suite, custom scripts |
| Rate Limiting | Exhaustion, burst, Redis failure scenarios | QA | k6 with custom thresholds |
| Chaos | Redis unavailable, upstream timeout, IDP down | QA / Platform | Chaos Mesh, Toxiproxy |
| E2E | Full consumer journey through gateway to upstream | QA | Playwright / RestAssured |
| Performance | Throughput under peak load | QA / Platform | k6, Grafana |
| Config Validation | Gateway config schema lint before deploy | QA / DevOps | deck validate (Kong), ARM template linting |

### Coverage Targets

- Every route has a contract test for its upstream request and response shape
- All P1 JWT attack variants (algorithm confusion, expired, wrong audience, wrong issuer) must be tested
- Rate limiter must be tested with Redis available, degraded (slow), and unavailable
- P99 gateway overhead (latency added by gateway vs. direct upstream call) ≤ 20ms
- Zero scope-bypass findings in auth test suite

---

## 4. Key Test Scenarios

### Functional

**GW-01 — Valid JWT routes to correct upstream**
Given a valid JWT with scope `orders:read`, when `GET /v1/orders` is called, the gateway routes
to the Order Service and returns the response.

**GW-02 — Expired JWT is rejected**
Given a JWT with `exp` in the past, when any protected route is called, the gateway returns
`401 Unauthorized` without forwarding to the upstream.

**GW-03 — Insufficient scope is rejected**
Given a JWT with scope `orders:read`, when `POST /v1/orders` (requiring `orders:write`) is called,
the gateway returns `403 Forbidden` without forwarding to the upstream.

**GW-04 — Rate limit is enforced**
Given a consumer configured for 100 req/min on `POST /v1/orders`, when 101 requests are sent
within 60 seconds, the 101st returns `429 Too Many Requests` with a `Retry-After` header.

**GW-05 — Upstream timeout triggers circuit breaker**
Given the Order Service is configured to respond in > 5s (simulated via Toxiproxy), when a request
is forwarded, the gateway applies the circuit breaker after the threshold is met and returns `503`
to the consumer rather than waiting indefinitely.

**GW-06 — Internal headers are stripped from external consumer response**
Given a response from the upstream that includes `X-Internal-Service-Token` and `X-Db-Shard` headers,
when delivered to an external consumer, those headers must not be present in the response.

### Negative / Edge Cases

- `algorithm: none` JWT — must be rejected
- JWT signed with a different key — must be rejected
- Path traversal: `GET /v1/users/../admin/users` — must not bypass RBAC
- Consumer sends a 10MB request body — must be rejected by size limit policy
- Upstream returns 500 — gateway must not retry non-idempotent requests (POST)
- Redis connection pool exhausted — rate limiting falls back to configured policy

### Non-Functional

**PERF-01** — 1,000 RPS sustained for 5 minutes; gateway-added latency P99 ≤ 20ms; error rate < 0.1%.

**SEC-01** — All 15 JWT attack vectors in the security test suite return `401` or `403`; none reach an upstream.

**CHAOS-01** — With Redis unavailable, rate limiting fails per configured policy (fail-closed by default);
no panic or uncaught exception in gateway logs.

---

## 5. Observability & Production Validation

### Key Metrics

| Metric | Healthy Threshold |
|---|---|
| Request success rate (2xx) | ≥ 99.5% |
| P99 gateway latency overhead | ≤ 20ms |
| 401/403 rate | < 2% (spike may indicate attack) |
| 429 rate | < 1% (spike may indicate misconfigured client) |
| Circuit breaker open state | = 0 (any open circuit pages on-call) |
| Upstream error rate (5xx) | < 0.5% |

### Alerting Thresholds

- **P1 page**: Circuit breaker opens on Order or Billing Service; error rate > 1% for > 2 minutes; IDP unreachable
- **P2 alert**: 401 rate > 5% for > 5 minutes; P99 gateway latency > 100ms; Redis connection errors

### Synthetic Monitoring

A synthetic authenticated request to `GET /v1/health` (a low-cost canary route) runs every 30 seconds.
Full canary journeys (auth → order → billing) run every 5 minutes. Both alert on failure.

---

## 6. Lessons & Decisions

**Consumer-driven contract tests catch upstream breakage early.** Schema drift between a service
and its consumers is the most common failure mode in microservices. Running Pact contract tests in
every service's CI pipeline caught three breaking changes before they reached staging.

**Test the gateway's failure behaviour more than its happy path.** The gateway's job under pressure
is to fail gracefully — circuit-break, rate-limit, and shed load without crashing. Most teams
under-test this. Chaos injection (Toxiproxy for latency, network partition for Redis) is essential.

**Header stripping must be explicitly tested.** Gateways that forward all upstream headers to
external consumers are a common security leak. Build a dedicated test that asserts exactly which
headers are present in the consumer response, not just which ones are not.

**Config-as-code with schema validation prevents outages.** Gateway configs (Kong declarative,
APIM policy XML) are code and must be treated as such — linted, reviewed, and tested in a lower
environment before production deploy.

---

## 7. References

- [Kong Gateway: Declarative Configuration](https://docs.konghq.com/deck/)
- [Pact: Consumer-Driven Contract Testing](https://docs.pact.io/)
- [schemathesis: Property-Based API Testing](https://schemathesis.readthedocs.io/)
- [Toxiproxy: Network Condition Simulation](https://github.com/Shopify/toxiproxy)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
