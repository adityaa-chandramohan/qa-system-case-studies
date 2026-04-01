# Case Study 08: Client-Server Architectures

**Domain:** Application Architecture — N-Tier, Thick Client, Thin Client, REST & gRPC APIs
**Complexity:** High
**Regulatory Context:** Varies by deployment — this case study covers architecture patterns and their testing implications rather than a single regulatory context

---

## 1. System Overview

### What it does

Client-server is the foundational architecture pattern underlying almost every enterprise
application. Understanding its variants — 2-tier, 3-tier, N-tier, thick client, thin client,
and API-driven — is essential for designing the right test strategy. Each variant has distinct
failure modes, trust boundaries, and coverage requirements.

This case study maps the major client-server patterns, diagrams each one, and identifies
what changes about the testing approach as the architecture evolves.

---

## 2. Architecture Patterns

### Pattern A — 2-Tier (Classic Client-Server)

The client contains business logic and communicates directly with a database server. Common in
legacy enterprise software (desktop ERP, thick-client banking terminals).

```mermaid
graph LR
    subgraph ClientTier ["Client Tier (Thick Client)"]
        UI[Desktop Application]
        BL[Business Logic Layer]
        DAL[Data Access Layer]
    end

    subgraph ServerTier ["Server Tier"]
        DB[(Database Server:\nOracle / SQL Server)]
    end

    UI --> BL --> DAL
    DAL -->|"Direct DB connection\nSQL over ODBC/JDBC"| DB
```

**Testing implications:**
- Business logic is in the client binary — difficult to test in isolation; requires the full client to be installed
- Database is directly exposed to the client — SQL injection surface is maximised
- No API layer to intercept — network traffic testing requires client-side hooks or a proxy
- Deployment means pushing a new client binary — test compatibility across OS versions and patch levels

---

### Pattern B — 3-Tier (Presentation / Logic / Data)

Introduces an application server tier that separates business logic from both the UI and the
database. The dominant pattern for web applications.

```mermaid
graph LR
    subgraph Presentation ["Presentation Tier"]
        WEB[Web Browser / Mobile App]
    end

    subgraph Application ["Application Tier"]
        APP[Application Server:\nNode.js / Java / .NET]
        CACHE[Cache: Redis]
        SESS[Session Store]
    end

    subgraph Data ["Data Tier"]
        DB[(Primary DB:\nPostgreSQL / SQL Server)]
        DB_RO[(Read Replica)]
        BLOB[(Blob / Object Store)]
    end

    WEB -->|"HTTP/S REST or GraphQL"| APP
    APP --> CACHE
    APP --> SESS
    APP -->|"Write path"| DB
    APP -->|"Read path"| DB_RO
    APP --> BLOB
```

**Component interaction sequence:**

```mermaid
sequenceDiagram
    participant C as Browser / Client
    participant APP as Application Server
    participant CACHE as Redis Cache
    participant DB as Database

    C->>APP: GET /api/products?category=electronics
    APP->>CACHE: GET cache:products:electronics
    CACHE-->>APP: cache miss
    APP->>DB: SELECT * FROM products WHERE category='electronics'
    DB-->>APP: [100 rows]
    APP->>CACHE: SET cache:products:electronics TTL=60s
    APP-->>C: 200 OK [{...}]

    Note over C,DB: Next request within 60s
    C->>APP: GET /api/products?category=electronics
    APP->>CACHE: GET cache:products:electronics
    CACHE-->>APP: cache hit
    APP-->>C: 200 OK [{...}] (no DB query)
```

**Testing implications:**
- Business logic is server-side and testable via API — the standard test pyramid applies well here
- Cache invalidation is a common failure mode: stale reads after write operations
- Session management must be tested: concurrent sessions, session fixation, expiry
- Read replica lag can cause "write then read" test failures — test must account for replication delay

---

### Pattern C — N-Tier / Layered (Enterprise)

Extends 3-tier with additional horizontal layers: API gateway, service layer, domain layer, data
access layer. Common in enterprise Java and .NET applications.

```mermaid
graph TD
    subgraph Tier1 ["Tier 1: Presentation"]
        WEB[Web UI / SPA]
        MOB[Mobile App]
    end

    subgraph Tier2 ["Tier 2: API Gateway"]
        APIGW[API Gateway: Auth, Rate Limit, Routing]
    end

    subgraph Tier3 ["Tier 3: Application Services"]
        SVC_A[Service A: Order Management]
        SVC_B[Service B: Inventory]
        SVC_C[Service C: Billing]
    end

    subgraph Tier4 ["Tier 4: Domain / Business Logic"]
        DOMAIN[Domain Models + Business Rules]
        WORKFLOW[Workflow Engine]
    end

    subgraph Tier5 ["Tier 5: Data Access"]
        REPO[Repository Layer: ORM / DAL]
    end

    subgraph Tier6 ["Tier 6: Data"]
        DB[(RDBMS)]
        CACHE[(Cache)]
        SEARCH[(Search Index)]
    end

    WEB --> APIGW
    MOB --> APIGW
    APIGW --> SVC_A
    APIGW --> SVC_B
    APIGW --> SVC_C
    SVC_A --> DOMAIN
    SVC_B --> DOMAIN
    SVC_C --> DOMAIN
    DOMAIN --> WORKFLOW
    DOMAIN --> REPO
    REPO --> DB
    REPO --> CACHE
    REPO --> SEARCH
```

**Testing implications:**
- Each layer is a testable unit — unit tests can target Domain and Repository layers independently
- Integration tests focus on layer boundaries: Service → Domain, Domain → Repository, Repository → DB
- The API Gateway is a critical integration point — must be tested for auth, rate limiting, and routing in combination
- Workflow engine introduces long-running state — tests must drive workflows through all states, including failure and compensation

---

### Pattern D — Thin Client / Server-Side Rendering

All business logic and rendering on the server; the client is a dumb terminal (browser renders HTML sent by server). Common in government portals, legacy enterprise intranet, and accessibility-first contexts.

```mermaid
graph LR
    subgraph Client ["Client (Thin)"]
        BROWSER[Browser: renders HTML only\nNo JS business logic]
    end

    subgraph Server ["Server (Fat)"]
        TEMPL[Template Engine: Razor / Thymeleaf / Jinja]
        CTRL[Controller / Request Handler]
        BL_S[Business Logic]
        DATA[Data Access]
    end

    subgraph Storage ["Storage"]
        DB2[(Database)]
        SESS2[(Session Store)]
    end

    BROWSER -->|"HTTP GET/POST (forms)"| CTRL
    CTRL --> BL_S --> DATA --> DB2
    CTRL --> TEMPL -->|"Rendered HTML"| BROWSER
    CTRL --> SESS2
```

**Testing implications:**
- UI tests interact with server-rendered HTML — page reloads are full round-trips, slower to automate
- State is server-side (session) — parallel test execution must isolate sessions carefully
- Accessibility testing is especially important: thin client UIs are often used in accessibility-mandated contexts
- No client-side API calls to intercept — all interactions go through standard HTTP form submits

---

### Pattern E — API-First / Decoupled (Modern SPA + REST/gRPC)

The server exposes a versioned API; the client is a fully decoupled SPA or mobile app that consumes it. The dominant pattern for modern cloud-native applications.

```mermaid
graph TD
    subgraph Clients ["Clients (Decoupled)"]
        SPA[React / Angular SPA]
        MOB2[React Native / Flutter Mobile]
        CLI[CLI / SDK Consumer]
        TPP[Third-Party Integration]
    end

    subgraph API ["API Layer"]
        REST[REST API: OpenAPI 3.0]
        GRPC[gRPC: Protobuf]
        GQL[GraphQL API]
        WS[WebSocket: Real-time channel]
    end

    subgraph Backend ["Backend Services"]
        SVC1[Service 1]
        SVC2[Service 2]
        SVC3[Service 3]
    end

    SPA -->|"REST + WebSocket"| REST
    SPA --> WS
    MOB2 -->|"REST"| REST
    MOB2 -->|"gRPC"| GRPC
    CLI -->|"gRPC"| GRPC
    TPP -->|"REST"| REST
    REST --> SVC1
    GRPC --> SVC2
    GQL --> SVC3
```

**API versioning and compatibility sequence:**

```mermaid
sequenceDiagram
    participant C as API Consumer (v1 client)
    participant GW as API Gateway
    participant V1 as Service v1 Handler
    participant V2 as Service v2 Handler

    C->>GW: GET /api/v1/orders/123
    GW->>V1: Route to v1 handler
    V1-->>GW: {orderId, status, total} (v1 schema)
    GW-->>C: {orderId, status, total}

    Note over C,V2: New client starts using v2
    C->>GW: GET /api/v2/orders/123
    GW->>V2: Route to v2 handler
    V2-->>GW: {orderId, status, total, lineItems, taxBreakdown} (v2 schema)
    GW-->>C: {orderId, status, total, lineItems, taxBreakdown}

    Note over V1,V2: v1 and v2 coexist during migration window
```

**gRPC vs REST comparison — sequence for unary + streaming:**

```mermaid
sequenceDiagram
    participant C as gRPC Client
    participant S as gRPC Server

    Note over C,S: Unary RPC (request-response)
    C->>S: GetOrder(OrderRequest{id: "123"})
    S-->>C: OrderResponse{...}

    Note over C,S: Server-streaming RPC (one request, many responses)
    C->>S: StreamOrderUpdates(OrderRequest{id: "123"})
    S-->>C: OrderUpdate{status: PROCESSING}
    S-->>C: OrderUpdate{status: SHIPPED}
    S-->>C: OrderUpdate{status: DELIVERED}
    S-->>C: EOF (stream closed)

    Note over C,S: Bidirectional streaming (chat-like)
    C->>S: stream open
    C->>S: Message{...}
    S-->>C: Message{...}
    C->>S: Message{...}
    S-->>C: Message{...}
    C->>S: stream close
```

**Testing implications:**
- The API contract is the primary test surface — consumer-driven contract tests (Pact) are essential
- API versioning must be tested: old clients must continue to work during migration windows
- gRPC adds complexity: Protobuf schema evolution (field addition is safe; removal breaks), streaming modes (unary, server-streaming, bidirectional) each have different error behaviours
- GraphQL introduces N+1 query problems — test query complexity limits and depth limits

---

### Pattern F — Thick Client (Desktop / Electron) with Backend API

The client contains significant local state and business logic but communicates with a backend API for data persistence and server-authoritative operations. Common in developer tools, IDEs, and enterprise desktop apps.

```mermaid
graph LR
    subgraph ThickClient ["Thick Client (Electron / WPF / Qt)"]
        UI2[UI Layer]
        LOCAL_BL[Local Business Logic]
        LOCAL_STORE[(Local SQLite / LevelDB)]
        SYNC[Sync Engine]
        OFFLINE[Offline Queue]
    end

    subgraph Backend ["Backend API"]
        API2[REST / WebSocket API]
        DB3[(Cloud Database)]
        PUSH[Push Notification Service]
    end

    UI2 --> LOCAL_BL
    LOCAL_BL --> LOCAL_STORE
    LOCAL_BL --> SYNC
    SYNC -->|"Online: sync changes"| API2
    SYNC --> OFFLINE
    OFFLINE -->|"Reconnect: flush queue"| API2
    API2 --> DB3
    PUSH -->|"Real-time push"| SYNC
```

**Offline-to-online sync sequence:**

```mermaid
sequenceDiagram
    participant C as Thick Client
    participant LOCAL as Local Store
    participant QUEUE as Offline Queue
    participant API as Backend API
    participant DB as Cloud DB

    Note over C,DB: Client goes offline
    C->>LOCAL: Write change (mutation A)
    LOCAL-->>C: Saved locally
    C->>QUEUE: Enqueue mutation A (timestamped, idempotency key)

    Note over C,DB: Client reconnects
    C->>API: POST /sync (mutation A + idempotency key)
    API->>DB: Apply mutation A
    DB-->>API: Success
    API-->>C: {synced: true, serverVersion: 42}
    C->>LOCAL: Update local record with server version
    C->>QUEUE: Dequeue mutation A

    Note over C,DB: Conflict: server has newer version
    C->>API: POST /sync (mutation B, baseVersion: 40)
    API->>DB: Check current version = 42 > baseVersion 40
    DB-->>API: Conflict detected
    API-->>C: 409 Conflict {serverVersion: 42, serverData: {...}}
    C->>C: Resolve conflict (last-write-wins or merge)
```

**Testing implications:**
- Offline behaviour is a primary test surface: queue mutations, reconnect, flush — verify no data loss
- Conflict resolution must be tested exhaustively: concurrent edits from two clients on the same record
- Client binary versioning: old client versions must continue to work against current API (forward compatibility)
- Local storage corruption: test recovery from corrupted local SQLite — must not propagate corrupt data to cloud
- Auto-update mechanism: verify the client updates cleanly and state is preserved across versions

---

## 3. Architecture Comparison

```mermaid
graph TD
    subgraph Legend ["Pattern Decision Guide"]
        Q1{Data sovereignty\nor offline required?}
        Q1 -->|Yes| THICK[Thick Client pattern F]
        Q1 -->|No| Q2{Legacy or\naccessibility-first?}
        Q2 -->|Yes| THIN[Thin Client pattern D]
        Q2 -->|No| Q3{Microservices or\nenterprise monolith?}
        Q3 -->|Microservices| APIFIRST[API-First pattern E]
        Q3 -->|Enterprise monolith| Q4{Single tier\nor layered?}
        Q4 -->|Simple| TWOTIER[2-Tier pattern A]
        Q4 -->|Layered| NTIER[N-Tier patterns B / C]
    end
```

| Pattern | Business Logic Location | API Surface | Key Test Risk | Best Test Layer |
|---|---|---|---|---|
| 2-Tier | Client | Direct DB | SQL injection, client binary compatibility | Integration, security scan |
| 3-Tier (Web) | Server | HTTP REST | Cache staleness, session management | API + integration |
| N-Tier | Server (layered) | HTTP REST | Layer boundary contracts, workflow state | Unit + integration per layer |
| Thin Client | Server | HTTP forms | Accessibility, session isolation | UI (Playwright), accessibility |
| API-First | Server | REST / gRPC / GraphQL | Contract drift, API versioning | Contract (Pact), API tests |
| Thick Client | Client + Server | REST / WebSocket | Offline sync, conflict resolution, auto-update | Client integration, sync tests |

---

## 4. Cross-Pattern Risk Surface Analysis

### Risk Register

| Risk | Pattern | Likelihood | Impact | Priority |
|---|---|---|---|---|
| SQL injection — client sends unparameterised queries | 2-Tier | High | Critical | P1 |
| Cache serving stale data after write — user sees old state | 3-Tier | High | High | P1 |
| Session fixation — attacker fixes session before auth | 3-Tier, Thin Client | Low | High | P1 |
| API contract drift — server changes break old client | API-First | High | High | P1 |
| gRPC proto field removal breaks client deserialization | API-First (gRPC) | Medium | High | P1 |
| Offline queue processes mutations in wrong order | Thick Client | Medium | High | P1 |
| Conflict resolution silently discards data | Thick Client | Low | High | P1 |
| Workflow compensation not triggered on failure | N-Tier | Low | High | P1 |
| Client binary auto-update corrupts local state | Thick Client | Low | High | P2 |
| GraphQL N+1 causes DB exhaustion | API-First | High | Medium | P2 |

---

## 5. Test Strategy by Pattern

### 3-Tier (the most common pattern)

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Unit | Business logic, service layer | Dev | Jest, pytest, JUnit |
| Integration | Service → DB, cache → DB consistency | QA / Dev | pytest, Testcontainers |
| Cache | Stale read after write, TTL boundary, eviction | QA | Custom timing tests |
| Session | Expiry, fixation, concurrent sessions | QA / Security | pytest, Burp Suite |
| API | Schema validation, versioning | QA | schemathesis, Pact |
| E2E | Critical user journeys | QA | Playwright |
| Security | OWASP Top 10 | Security / QA | OWASP ZAP, Burp Suite |
| Performance | Throughput, cache hit rate | QA / Platform | k6 |

### API-First (REST + gRPC)

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Contract | Consumer-driven contract tests | QA | Pact, buf (Protobuf linting) |
| Schema | OpenAPI / Protobuf schema validation | QA | schemathesis, buf breaking |
| Version compat | Old client vs new server | QA | Pact provider verification |
| gRPC streaming | All streaming modes (unary, server, bidi) | QA | grpcurl, custom client |
| GraphQL | Depth limits, complexity limits, N+1 | QA | graphql-query-complexity |
| Security | Auth on every endpoint, scope enforcement | Security / QA | Custom scripts |

### Thick Client

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Local logic | Unit tests on client business logic | Dev | Jest (Electron), NUnit |
| Offline queue | Enqueue → reconnect → flush lifecycle | QA | Wiremock (simulated offline) |
| Conflict resolution | Concurrent edit matrix | QA | Custom client test harness |
| Auto-update | Version migration, state preservation | QA | Automated update test |
| Binary compat | Old version against current API | QA | Client version matrix |

---

## 6. Key Test Scenarios

### 3-Tier — Cache Consistency

**CS-01 — Write invalidates cache correctly**
Given a product's price is updated via `PUT /products/123`, when `GET /products/123` is called
immediately after, the response must reflect the new price — not the cached pre-update value.

**CS-02 — Cache TTL boundary**
Given a cache entry with a 60-second TTL, when the entry is read at exactly 60 seconds, it must
be re-fetched from the database, not served from cache. At 59 seconds it must be served from cache.

### API-First — Contract Drift

**CS-03 — Protobuf field removal breaks consumer**
Given a Protobuf message that removes a required field (e.g., `order_id`), when an old consumer
deserialises the response, it must receive an appropriate error — not silently fail with a zero
value. `buf breaking` must catch this in CI before deployment.

**CS-04 — REST API backward compatibility**
Given a v1 consumer calling `GET /api/v1/orders/123`, when the server has deployed v2 changes
that add new fields to the response, the v1 consumer must still function correctly (additive
changes are safe; field removals or type changes are breaking).

### Thick Client — Offline Sync

**CS-05 — Offline mutations flushed in order on reconnect**
Given a client that performs mutations A, B, C while offline (in that order), when the client
reconnects, the mutations must be applied to the server in order A → B → C, not reordered.

**CS-06 — Conflict: server wins**
Given the client edits record X offline (baseVersion: 5), and the server has advanced record X
to version 7 while the client was offline, when the client syncs, the server's version 7 is
returned as a conflict, and the client presents the conflict for resolution — no silent discard.

---

## 7. Observability & Production Considerations

### Key Metrics by Pattern

| Pattern | Critical Metric | Healthy Threshold |
|---|---|---|
| 3-Tier | Cache hit rate | ≥ 80% (misses hit DB) |
| 3-Tier | DB connection pool utilisation | ≤ 70% |
| API-First | API error rate (5xx) | < 0.1% |
| API-First | gRPC stream error rate | < 0.5% |
| Thick Client | Sync queue depth | ≤ 100 pending mutations |
| Thick Client | Conflict rate | < 1% of syncs |
| N-Tier | Workflow completion rate | ≥ 99.9% |
| N-Tier | Compensation (rollback) success rate | 100% |

---

## 8. Lessons & Decisions

**Cache invalidation is the hardest problem in 3-tier testing.** "There are only two hard things in Computer Science: cache invalidation and naming things." Write an explicit test for every write path that also verifies the cache is invalidated or updated. Don't assume it — assert it.

**Proto field removal is a breaking change disguised as a deletion.** Protobuf is binary-serialised; removing a field number causes existing consumers to fail silently or with confusing errors. Use `buf breaking` in CI to enforce backward compatibility on all proto changes.

**Offline-first sync is a distributed systems problem.** The offline queue is eventually consistent by design. The conflict resolution strategy (last-write-wins, merge, or user-prompted) must be agreed upfront and tested exhaustively. Silent data loss in conflict resolution is the most common thick-client production bug.

**GraphQL without query depth limits is a DoS vector.** A deeply nested GraphQL query can trigger an N+1 cascade that exhausts the database. Set and test depth and complexity limits at the gateway level — not just in documentation.

---

## 9. References

- [Martin Fowler: Patterns of Enterprise Application Architecture](https://martinfowler.com/eaaCatalog/)
- [Pact: Consumer-Driven Contract Testing](https://docs.pact.io/)
- [buf: Protobuf Schema Linting and Breaking Change Detection](https://buf.build/docs/breaking/)
- [schemathesis: Property-Based API Testing](https://schemathesis.readthedocs.io/)
- [OWASP: Testing for SQL Injection](https://owasp.org/www-project-web-security-testing-guide/)
- [GraphQL: Query Complexity Limits](https://www.apollographql.com/docs/router/configuration/operations/)
