# Case Study 06: Cloud-Native SaaS Application

**Domain:** Cloud-Native / Multi-Tenant SaaS — Enterprise Productivity Platform
**Complexity:** Very High
**Regulatory Context:** SOC 2 Type II, GDPR, ISO 27001, Cloud Provider Shared Responsibility Model

---

## 1. System Overview

### What it does

A cloud-native SaaS platform serves multiple enterprise customers (tenants) from a shared
infrastructure while guaranteeing complete data isolation, independent scaling, and per-tenant
SLAs. The platform is subscription-based and must support zero-downtime deployments, automatic
failover, and elastic scaling — all while maintaining audit trails and compliance posture across
every tenant's data.

Testing a multi-tenant SaaS is fundamentally different from testing a single-tenant application:
a bug that leaks data across tenant boundaries or degrades one tenant's SLA is a critical incident
regardless of the technical root cause.

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Internet ["Public Internet"]
        TenantA([Tenant A Users])
        TenantB([Tenant B Users])
        TenantC([Tenant C Users])
    end

    subgraph Edge ["Edge / Ingress"]
        AFD[Azure Front Door: WAF + Global LB]
        APIM[Azure API Management: Tenant Routing]
    end

    subgraph ControlPlane ["Control Plane"]
        AUTH[Auth Service: Azure AD B2C + Tenant Resolution]
        TENANT_SVC[Tenant Management Service]
        BILLING[Billing & Subscription Service]
        PROV[Provisioning Service]
        AUDIT_CP[Audit Service]
    end

    subgraph DataPlane ["Data Plane (Tenant-Scoped)"]
        APP_SVC[Application Service: AKS]
        WORKER[Background Worker: AKS]
        NOTIF[Notification Service]
    end

    subgraph Storage ["Storage — Isolated per Tenant"]
        COSMOS[(Cosmos DB: partitionKey = tenantId)]
        BLOB[(Azure Blob: Container per tenant)]
        REDIS[(Redis: Namespace per tenant)]
        SB[(Service Bus: Topic per tenant)]
    end

    subgraph Infra ["Platform Infrastructure"]
        KV[Key Vault: Per-tenant DEK]
        MON[Azure Monitor + App Insights]
        PIPE[GitHub Actions + ArgoCD]
    end

    TenantA --> AFD
    TenantB --> AFD
    TenantC --> AFD
    AFD --> APIM
    APIM --> AUTH
    AUTH --> TENANT_SVC
    APIM --> APP_SVC
    APP_SVC --> COSMOS
    APP_SVC --> BLOB
    APP_SVC --> REDIS
    APP_SVC --> SB
    SB --> WORKER
    WORKER --> COSMOS
    WORKER --> NOTIF
    TENANT_SVC --> PROV
    PROV --> KV
    PROV --> COSMOS
    APP_SVC --> AUDIT_CP
    AUDIT_CP --> MON
```

#### Data Flow Diagram — Multi-Tenant Request Routing

```mermaid
flowchart LR
    User([Tenant User]) --> |"HTTPS + subdomain:\ntenantA.app.io"| AFD[Azure Front Door]
    AFD --> |"WAF inspect\nRoute by subdomain"| APIM[API Management]
    APIM --> |"Extract tenant from\nsubdomain or JWT claim"| AUTH[Auth Service]
    AUTH --> |"Resolve tenantId\nValidate subscription active"| TR[Tenant Resolver]
    TR --> |"tenantId: T-001\nDEK reference"| APIM
    APIM --> |"Inject X-Tenant-Id header"| APP[App Service Pod]
    APP --> |"Cosmos query:\nPARTITION KEY = T-001"| DB[(Cosmos DB)]
    DB --> |"Tenant-scoped results only"| APP
    APP --> |"Decrypt with tenant DEK"| KV[Key Vault]
    APP --> |"Response"| User
    APP --> |"Audit event"| AUDIT[Audit Service]
```

#### Sequence Diagram — Tenant Provisioning

```mermaid
sequenceDiagram
    participant ADM as Admin / Signup
    participant TS as Tenant Management Service
    participant PS as Provisioning Service
    participant KV as Key Vault
    participant DB as Cosmos DB
    participant BLOB as Blob Storage
    participant IDP as Azure AD B2C

    ADM->>TS: POST /tenants {name, plan, adminEmail, region}
    TS->>TS: Validate plan, check name uniqueness
    TS->>PS: Provision tenant T-001
    PS->>KV: Generate Data Encryption Key (DEK) for T-001
    KV-->>PS: DEK reference (never stored plaintext)
    PS->>DB: Create tenant partition (partitionKey: T-001)
    PS->>DB: Seed default config, roles, quota limits
    PS->>BLOB: Create private container: t-001-documents
    PS->>IDP: Create tenant directory + admin user
    IDP-->>PS: {adminUserId, tempPassword}
    PS-->>TS: Provisioning complete
    TS->>TS: Set tenant status: ACTIVE
    TS-->>ADM: {tenantId: T-001, adminPortalUrl, tempCredentials}
```

#### Sequence Diagram — Blue-Green Deployment with Canary Traffic Shift

```mermaid
sequenceDiagram
    participant OPS as DevOps Pipeline
    participant ARGO as ArgoCD
    participant GRN as Green (current v2.0)
    participant BLU as Blue (new v2.1)
    participant AFD as Azure Front Door
    participant MON as Monitoring

    OPS->>ARGO: Deploy v2.1.0 to Blue cluster namespace
    ARGO->>BLU: Apply manifests, wait for readiness probe
    BLU-->>ARGO: All pods healthy
    OPS->>MON: Run synthetic smoke tests against Blue (0% real traffic)
    MON-->>OPS: All synthetic checks pass
    OPS->>AFD: Shift 5% traffic → Blue (canary)
    MON->>MON: Observe error rate + latency: Blue vs Green (15 min)
    MON-->>OPS: Blue metrics within threshold
    OPS->>AFD: Shift 50% → Blue
    OPS->>AFD: Shift 100% → Blue
    OPS->>GRN: Scale down Green (keep warm 30 min for rollback)
    Note over GRN,BLU: Rollback: shift 100% back to Green in < 60s if needed
```

#### Entity Relationship Diagram

```mermaid
erDiagram
    TENANT ||--o{ TENANT_USER : "has"
    TENANT ||--o{ SUBSCRIPTION : "has"
    TENANT ||--|| TENANT_CONFIG : "has"
    TENANT ||--o{ RESOURCE : "owns"
    TENANT_USER ||--o{ SESSION : "has"
    TENANT_USER ||--o{ AUDIT_EVENT : "generates"
    SUBSCRIPTION ||--|| PLAN : "is on"
    RESOURCE ||--o{ AUDIT_EVENT : "referenced in"

    TENANT {
        string tenant_id PK
        string name
        string subdomain
        string region
        string status "PROVISIONING|ACTIVE|SUSPENDED|DEPROVISIONED"
        string dek_reference "Key Vault ref only"
        timestamp created_at
    }
    SUBSCRIPTION {
        string sub_id PK
        string tenant_id FK
        string plan_id FK
        string status "TRIAL|ACTIVE|PAST_DUE|CANCELLED"
        int seat_limit
        timestamp trial_ends_at
        timestamp next_billing_at
    }
    TENANT_USER {
        string user_id PK
        string tenant_id FK
        string email "encrypted with tenant DEK"
        string role "OWNER|ADMIN|MEMBER|VIEWER"
        bool mfa_required
        timestamp last_login
    }
    RESOURCE {
        string resource_id PK
        string tenant_id FK "Cosmos partition key"
        string type
        string data_ref "encrypted blob ref"
        timestamp created_at
    }
    AUDIT_EVENT {
        string event_id PK
        string tenant_id FK
        string user_id FK
        string action
        string resource_id FK
        string ip_address
        timestamp timestamp
    }
```

#### Tenant Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> PROVISIONING : Signup / admin creates tenant
    PROVISIONING --> TRIAL : Provisioning complete
    TRIAL --> ACTIVE : Payment method added
    TRIAL --> EXPIRED : Trial ends without conversion
    ACTIVE --> PAST_DUE : Payment fails
    PAST_DUE --> ACTIVE : Payment recovered
    PAST_DUE --> SUSPENDED : 7 days past due
    SUSPENDED --> ACTIVE : Payment resolved
    SUSPENDED --> DEPROVISIONED : 30 days suspended
    EXPIRED --> DEPROVISIONED : Grace period lapsed
    ACTIVE --> SUSPENDED : Admin-requested suspension
    DEPROVISIONED --> [*] : Data purged after 90-day retention
```

#### Infrastructure / Deployment Diagram

```mermaid
graph TD
    subgraph Primary ["Azure: Canada Central (Primary)"]
        AFD_P[Front Door Origin: Primary]
        AKS_P[AKS: Blue + Green namespaces]
        COSMOS_P[(Cosmos DB: Multi-region write)]
        REDIS_P[(Redis: Primary)]
        KV_P[Key Vault: Primary]
        SB_P[(Service Bus)]
    end

    subgraph DR ["Azure: East US (DR)"]
        AFD_DR[Front Door Origin: DR]
        AKS_DR[AKS: Standby]
        COSMOS_DR[(Cosmos DB: Read replica)]
        KV_DR[Key Vault: DR replica]
    end

    subgraph CICD ["CI/CD"]
        GH[GitHub Actions: Build + Test]
        ARGO[ArgoCD: GitOps]
        REG[Azure Container Registry]
    end

    AFD_P --> AKS_P
    AFD_DR --> AKS_DR
    AKS_P --> COSMOS_P
    AKS_P --> REDIS_P
    AKS_P --> KV_P
    AKS_P --> SB_P
    COSMOS_P -->|"Geo-replication"| COSMOS_DR
    GH --> REG --> ARGO
    ARGO --> AKS_P
    ARGO --> AKS_DR
```

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React SPA, Azure Static Web Apps |
| Backend | Node.js (Express), Python (workers) |
| Orchestration | Azure Kubernetes Service (AKS) |
| Database | Azure Cosmos DB (partition by tenantId) |
| Blob Storage | Azure Blob (container per tenant) |
| Caching | Azure Cache for Redis (namespace per tenant) |
| Messaging | Azure Service Bus (topic per tenant) |
| Auth | Azure AD B2C, JWT (RS256) |
| Encryption | Azure Key Vault (per-tenant DEK, envelope encryption) |
| Edge | Azure Front Door + WAF |
| IaC | Terraform |
| CI/CD | GitHub Actions + ArgoCD |
| Observability | Azure Monitor, App Insights, Grafana |

### Key Integration Points

- **Azure AD B2C**: Tenant resolution at auth time — JWT must carry the `tenantId` claim
- **Cosmos DB partition key**: All queries must include `partitionKey = tenantId` — missing filter = cross-tenant data leak
- **Key Vault DEK**: Each tenant's data encrypted with a unique DEK; key rotation must not break existing data
- **Azure Front Door**: Routes by subdomain; misconfiguration exposes wrong tenant's data

---

## 2. Risk Surface Analysis

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| Cross-tenant data leak — missing partition key in Cosmos query | Data Isolation | Low | Critical | P1 |
| Tenant A's blob accessible by Tenant B via SAS misconfiguration | Storage Isolation | Low | Critical | P1 |
| DEK lost or corrupted — tenant data permanently unreadable | Key Management | Low | Critical | P1 |
| Subscription expired but access continues (stale auth cache) | Billing / Auth | Medium | High | P1 |
| Blue-green serves mixed versions to same tenant session | Deployment | Low | High | P1 |
| Noisy neighbour exhausts shared AKS node resources | Multi-tenancy | Medium | High | P2 |
| Cosmos RU exhaustion — one tenant consumes shared throughput | Database | Medium | Medium | P2 |
| GDPR deletion request — data not purged from all stores | Compliance | Low | Critical | P1 |
| Auto-scaling lag — spike not served before scale-out | Scaling | Medium | High | P2 |
| Audit log gap during deployment cutover | Observability | Low | High | P2 |

### Threat Model Highlights

- **Tenant ID spoofing**: `X-Tenant-Id` header must be injected by the trusted API gateway — never trusted from the client
- **SAS token scope creep**: Blob SAS tokens scoped to one tenant's container must not grant access to sibling containers
- **Cross-partition Cosmos query**: Any query omitting `partitionKey` fans out across all tenants — detected and blocked by static analysis in CI

---

## 3. Test Strategy

### Layers & Ownership

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Unit | Tenant resolver, partition key builder, DEK wrapper | Dev | Jest, pytest |
| Integration | Cosmos queries with partition key assertions | QA / Dev | pytest, Cosmos emulator |
| Tenant Isolation | Cross-tenant data access matrix (N tenants × M endpoints) | QA | Custom pytest matrix |
| Contract | API schema per plan (feature flags differ by plan tier) | QA | Pact, schemathesis |
| E2E | Full journey: signup → provision → use → billing | QA | Playwright |
| Deployment | Blue-green canary validation and rollback | QA / DevOps | Synthetic tests in pipeline |
| Performance | 50 tenants × 100 concurrent users | QA / Platform | k6 per-tenant scenario groups |
| Chaos | Node eviction, Cosmos throttle, Key Vault outage | QA / Platform | Chaos Mesh, Azure Chaos Studio |
| Compliance | GDPR deletion completeness across all stores | Compliance / QA | Custom deletion audit script |
| Security | Tenant header spoofing, SAS scope, blob access | Security / QA | Burp Suite, custom scripts |

### Coverage Targets

- Tenant isolation matrix: every data endpoint × different-tenant token → must never return another tenant's data
- Zero Cosmos queries without partition key (enforced by static analysis in CI)
- GDPR: all 5 stores (Cosmos, Blob, Redis, Service Bus DLQ, Audit) verified purged within SLA
- Noisy-neighbour: one tenant at 10× load must not degrade another tenant's P99 by > 10%

---

## 4. Key Test Scenarios

### Functional

**SAAS-01 — Cross-tenant isolation (IDOR)**
Tenant A token + Tenant B resource IDs → must return `403` or empty result, never Tenant B's data. Runs for every data endpoint.

**SAAS-02 — Provisioning creates isolated, complete resources**
New tenant has its own Cosmos partition, Blob container, DEK, AD directory, and default roles — none overlapping with existing tenants.

**SAAS-03 — Expired subscription blocks API access**
JWT is valid but subscription is expired → `402 Payment Required`. Subscription check must not be cached longer than 60 seconds.

**SAAS-04 — Blue-green rollback within 60 seconds**
When canary error rate exceeds threshold, 100% of traffic shifts back to stable version within 60 seconds with no in-flight requests lost.

**SAAS-05 — GDPR erasure is complete across all stores**
Within 30 days of deletion request, automated audit script confirms no tenant data in any of the 5 stores.

### Negative / Edge Cases

- Provision request for tenant name already taken — idempotent, no duplicate resources
- Key Vault unavailable — `503` with no key reference leaked in error body
- Cosmos throttled (429) — retry with backoff, no raw Cosmos error surfaced to tenant
- Tenant at seat limit tries to add a new user — rejected with clear upgrade prompt
- Special characters / NoSQL injection in tenant name — sanitised before storage

### Non-Functional

**PERF-01** — 50 tenants × 100 concurrent users; each tenant P99 ≤ 500ms; cross-tenant latency delta ≤ 10%.

**SCALE-01** — New tenant provisioned and first API call succeeds within 60 seconds of signup.

**DR-01** — Regional failover: RTO ≤ 15 minutes, RPO ≤ 5 minutes (Cosmos geo-replication lag).

---

## 5. Observability & Production Validation

### Key Metrics

| Metric | Healthy Threshold |
|---|---|
| API success rate (per tenant) | ≥ 99.9% |
| P99 latency (per tenant) | ≤ 500ms |
| Provisioning completion time | ≤ 60s |
| Cosmos cross-partition queries | = 0 (any triggers alert) |
| Key Vault operation errors | = 0 |
| Canary error rate before traffic shift | < 0.1% |
| GDPR deletion SLA compliance | 100% within 30 days |

### Alerting Thresholds

- **P1 page**: Cross-tenant data access in audit logs; Key Vault unavailable; Cosmos missing partition key in production; regional failover triggered
- **P2 alert**: Any tenant P99 > 1s for > 5 min; provisioning time > 120s; subscription cache stale > 5 min

### Synthetic Monitoring

Per-tenant synthetic users run every 5 minutes: login → create resource → read resource → delete. A dedicated cross-tenant probe runs hourly using two synthetic tenant tokens against the same resource IDs, asserting isolation.

---

## 6. Lessons & Decisions

**Partition key discipline is the most critical code invariant.** A missing partition key in a Cosmos DB query fans out across all tenants. A static analysis rule enforcing partition key in all queries, running in CI, is the only scalable prevention. Caught two violations before staging.

**Per-tenant DEK means per-tenant key rotation.** When rotating encryption keys, re-encrypt each tenant's data independently. Test rotation on a single tenant, verify reads/writes, then roll out. A rotation that leaves data encrypted with a deleted key is unrecoverable.

**Blue-green is only safe if synthetics run before traffic shifts.** The value of blue-green is the observation window. Automate synthetic coverage on Blue before any traffic moves — otherwise it's just a risky deploy with an extra cluster.

**Noisy-neighbour must be tested under load.** Kubernetes resource limits and Cosmos RU caps protect tenants from each other only if limits are set correctly and validated under realistic multi-tenant load.

---

## 7. References

- [Azure Well-Architected Framework: Multi-tenancy](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview)
- [Cosmos DB: Partitioning and Horizontal Scaling](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview)
- [Azure Key Vault: Envelope Encryption](https://learn.microsoft.com/en-us/azure/security/fundamentals/encryption-atrest)
- [GDPR Article 17: Right to Erasure](https://gdpr-info.eu/art-17-gdpr/)
- [Azure Chaos Studio](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview)
