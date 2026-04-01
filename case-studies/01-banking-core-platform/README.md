# Case Study 01: Banking Core Platform

**Domain:** FinTech — Retail & Commercial Banking
**Complexity:** Very High
**Regulatory Context:** OSFI B-10 (Technology & Cyber Risk), FINTRAC (AML/ATF), PCI-DSS, SOC 2 Type II

---

## 1. System Overview

### What it does

A core banking platform is the system of record for all financial transactions — deposits,
withdrawals, transfers, loan servicing, and account lifecycle events. It is the source of truth
that downstream systems (mobile banking, reporting, regulatory filings, fraud detection) all
depend on. At a top-5 Canadian bank, these platforms process millions of transactions daily,
with strict SLAs and zero tolerance for data inconsistency.

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Channels ["Channel Layer"]
        MB[Mobile Banking App]
        IB[Internet Banking]
        BR[Branch Teller System]
        ATM[ATM Network]
    end

    subgraph Core ["Core Banking Platform"]
        API[API Gateway / BFF]
        TXN[Transaction Engine]
        ACCT[Account Management Service]
        LEDGER[General Ledger Service]
        NOTIFY[Notification Service]
        SCHED[Scheduler / Batch Engine]
    end

    subgraph Downstream ["Downstream Systems"]
        FRAUD[Fraud Detection Engine]
        REPORT[Regulatory Reporting Service]
        AUDIT[Immutable Audit Log Store]
        DW[Data Warehouse / Analytics]
    end

    subgraph External ["External Rails & Third Parties"]
        INTERAC[Interac Network]
        SWIFT[SWIFT / Fedwire]
        FINTRAC[FINTRAC Reporting]
        CREDIT[Credit Bureaus]
    end

    MB --> API
    IB --> API
    BR --> API
    ATM --> API
    API --> TXN
    TXN --> ACCT
    TXN --> LEDGER
    TXN --> NOTIFY
    TXN -->|async Kafka| FRAUD
    TXN --> AUDIT
    SCHED --> LEDGER
    LEDGER --> REPORT
    LEDGER --> DW
    REPORT --> FINTRAC
    TXN --> INTERAC
    TXN --> SWIFT
    ACCT --> CREDIT
```

#### Data Flow Diagram — Domestic Transfer

```mermaid
flowchart LR
    Customer([Customer]) --> |"Initiate transfer\n(amount, beneficiary, idempotency key)"| APIGW[API Gateway]
    APIGW --> |"Validate JWT, rate-limit"| AUTH[Auth Service]
    AUTH --> |"Token valid"| APIGW
    APIGW --> |"Authorised request"| TXN[Transaction Engine]
    TXN --> |"Check balance"| ACCT[Account Service]
    ACCT --> |"Balance OK"| TXN
    TXN --> |"Async fraud check"| FRAUD[Fraud Engine]
    FRAUD --> |"Score + decision"| TXN
    TXN --> |"Debit source / Credit dest"| LEDGER[General Ledger]
    LEDGER --> |"Entry pair created"| TXN
    TXN --> |"Publish txn event"| KAFKA[(Kafka)]
    KAFKA --> AUDIT[Audit Log]
    KAFKA --> NOTIFY[Notification Service]
    KAFKA --> DW[Data Warehouse]
    TXN --> |"200 OK + txn reference"| Customer
```

#### Sequence Diagram — Transfer with Fraud Check

```mermaid
sequenceDiagram
    participant C as Customer App
    participant GW as API Gateway
    participant TX as Transaction Engine
    participant AC as Account Service
    participant FR as Fraud Engine
    participant LG as General Ledger
    participant KF as Kafka

    C->>GW: POST /transfers {amount, to, idempotencyKey}
    GW->>GW: Validate JWT + rate limit
    GW->>TX: Forward request
    TX->>TX: Check idempotency cache
    TX->>AC: GET /accounts/{id}/balance
    AC-->>TX: {balance: 5000, currency: CAD}
    TX->>FR: POST /fraud/evaluate (async, 500ms timeout)
    FR-->>TX: {score: 12, decision: APPROVE}
    TX->>LG: POST /ledger/entries [{debit: src}, {credit: dest}]
    LG-->>TX: {entryId: "L-99182", balanced: true}
    TX->>KF: Publish TransactionPosted event
    TX-->>GW: {txnId: "T-44201", status: POSTED}
    GW-->>C: 200 OK {txnId, status, timestamp}
    KF--)AC: Update account balance replica
    KF--)Audit: Persist immutable audit entry
    KF--)Notify: Send push notification
```

#### Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : "owns"
    ACCOUNT ||--o{ TRANSACTION : "has"
    TRANSACTION ||--|| LEDGER_ENTRY_PAIR : "generates"
    LEDGER_ENTRY_PAIR ||--|{ LEDGER_ENTRY : "contains (2)"
    TRANSACTION ||--o| FRAUD_EVALUATION : "triggers"
    TRANSACTION ||--o| PAYMENT_RAIL_MESSAGE : "routes via"
    ACCOUNT {
        string account_id PK
        string customer_id FK
        string type "CHEQUING|SAVINGS|LOAN"
        decimal balance
        string currency
        string status "ACTIVE|FROZEN|CLOSED"
        timestamp opened_at
    }
    TRANSACTION {
        string txn_id PK
        string source_account_id FK
        string dest_account_id FK
        decimal amount
        string currency
        string status "PENDING|POSTED|FAILED|REVERSED"
        string idempotency_key
        timestamp initiated_at
        timestamp posted_at
    }
    LEDGER_ENTRY {
        string entry_id PK
        string pair_id FK
        string account_id FK
        string type "DEBIT|CREDIT"
        decimal amount
        string currency
        timestamp created_at
    }
    FRAUD_EVALUATION {
        string eval_id PK
        string txn_id FK
        int score
        string decision "APPROVE|REVIEW|DECLINE"
        int latency_ms
        timestamp evaluated_at
    }
```

#### Account Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> PENDING_KYC : Application submitted
    PENDING_KYC --> ACTIVE : KYC passed
    PENDING_KYC --> REJECTED : KYC failed
    ACTIVE --> FROZEN : Suspicious activity / manual hold
    ACTIVE --> DORMANT : No activity > 2 years
    FROZEN --> ACTIVE : Hold released by compliance
    FROZEN --> CLOSED : Account closed under hold
    DORMANT --> ACTIVE : Customer initiates transaction
    DORMANT --> CLOSED : Escheatment process
    ACTIVE --> CLOSED : Customer request / regulatory closure
    CLOSED --> [*]
```

### Tech Stack

| Layer | Technology |
|---|---|
| API Gateway | Kong / Azure API Management |
| Core Services | Java (Spring Boot), IBM MQ |
| Database | IBM Db2, Oracle RAC |
| Caching | Redis |
| Messaging | IBM MQ, Apache Kafka |
| Auth | Azure AD, SAML 2.0, OAuth 2.0 |
| Infra | Azure (primary), on-premise (legacy core) |
| CI/CD | Azure DevOps, Jenkins |

### Key Integration Points

- **Interac / SWIFT / Fedwire** — real-time payment rails with strict message format requirements
- **FINTRAC reporting** — suspicious transaction reports must be filed within regulatory deadlines
- **Credit bureaus** (Equifax, TransUnion) — for lending decision flows
- **Fraud engine** — async event stream; decisions must not block transaction posting
- **General Ledger** — double-entry bookkeeping; every debit must have a matching credit

---

## 2. Risk Surface Analysis

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| Double-posting a transaction due to retry logic | Transaction Engine | Medium | Critical | P1 |
| Ledger imbalance (debits ≠ credits) | General Ledger | Low | Critical | P1 |
| Race condition on concurrent account updates | Account Service | Medium | High | P1 |
| Payment routed to wrong rail (e.g. Interac vs. SWIFT) | Payment Routing | Low | High | P1 |
| FINTRAC report missing or malformed | Regulatory Reporting | Low | Critical | P1 |
| Stale Redis cache serving incorrect balance | Caching | Medium | High | P2 |
| Fraud decision timeout causing transaction block/pass incorrectly | Fraud Integration | Medium | High | P2 |
| Token replay attack on payment authorisation | Auth / Security | Low | Critical | P1 |
| Downstream consumer missing Kafka message | Event Streaming | Medium | Medium | P2 |
| PII leakage in error logs or API responses | Observability | Medium | High | P1 |

### Threat Model Highlights

- **Account takeover**: An attacker with a stolen session token must not be able to initiate
  transfers. Multi-factor step-up auth at transaction time is critical to test.
- **Insider threat**: Privileged users (branch staff, admins) must not be able to access
  accounts outside their authorised portfolio without triggering audit alerts.
- **Replay attacks**: Payment authorisation tokens must be single-use and time-bounded.
- **Injection via payment references**: Free-text memo fields are a common injection vector
  in legacy cores. Validate sanitisation thoroughly.

---

## 3. Test Strategy

### Layers & Ownership

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Unit | Business rule logic (interest calc, fee calc, routing rules) | Dev | JUnit 5, Mockito |
| Integration | Service-to-service with real DB | QA / Dev | pytest, Testcontainers, IBM Db2 container |
| Contract | API schema and message format (IBM MQ, Kafka) | QA | Pact, JSON Schema, Avro schema registry |
| E2E | Critical journeys: deposit, transfer, loan drawdown | QA | Playwright (UI), RestAssured (API) |
| Data Integrity | Ledger balance assertions post-transaction | QA | Custom SQL assertions, reconciliation scripts |
| Performance | Peak-load simulation (month-end, RRSP season) | QA / Platform | Apache JMeter, k6, Grafana |
| Security | OWASP Top 10, auth vectors, token replay | Security / QA | OWASP ZAP, Burp Suite, custom scripts |
| Disaster Recovery | Failover scenarios, data replication lag | Platform / QA | Chaos engineering (Chaos Monkey, Azure Chaos Studio) |
| Regulatory | FINTRAC report completeness and format | Compliance / QA | Custom validators against FINTRAC schema |

### Coverage Targets

- Unit test coverage: ≥ 80% on business logic services
- All P1 risks must have at least one automated test case
- Ledger reconciliation job must run on every test environment deployment
- Performance: P99 latency ≤ 800ms for domestic transfers under 2× peak load
- Zero PII in any log output (automated log scanning in CI)

---

## 4. Key Test Scenarios

### Functional

**TXN-01 — Successful domestic transfer**
Given two valid accounts with sufficient balance, when a transfer is initiated, then the source
account balance decreases and the destination account balance increases by exactly the transfer
amount, and a matching ledger entry pair exists.

**TXN-02 — Idempotent retry does not double-post**
Given a transfer request with a unique idempotency key, when the same request is submitted twice
(simulating a timeout/retry), then the transfer is posted exactly once and the second request
returns the cached result.

**TXN-03 — Insufficient funds returns correct error, no partial state**
Given an account with balance $100, when a transfer of $150 is attempted, then the transaction
is declined, no ledger entries are created, and the account balance is unchanged.

**TXN-04 — Concurrent transfers on the same account**
Given 10 concurrent transfer requests on the same account (total exceeding balance), then only
the requests that can be fully funded succeed, with no overdraft and no lost updates.

**TXN-05 — Payment rail routing**
Given a transfer to a US beneficiary above $10,000, when posted, then the payment is routed via
SWIFT (not Interac) and a corresponding FINTRAC large cash transaction report is generated.

**TXN-06 — Fraud engine timeout fallback**
Given the fraud service is unreachable (simulated via chaos injection), when a transfer is
initiated, then the system applies the configured fallback policy (hold for review / auto-approve
below threshold) without blocking the primary transaction flow indefinitely.

### Negative / Edge Cases

- Transfer exactly at balance limit (boundary: $0 remaining after)
- Transfer of $0.01 (minimum denomination)
- Account in frozen / restricted state — all write operations must be blocked
- Memo field containing SQL injection payload — must be sanitised and stored safely
- Transaction at exactly midnight crossing a business day boundary — date-stamp must be consistent
- Kafka consumer lag exceeds 60 seconds — downstream systems must not serve stale state

### Non-Functional

**PERF-01** — Sustain 5,000 concurrent domestic transfers for 10 minutes; P99 ≤ 800ms, error rate < 0.1%.

**PERF-02** — Month-end batch (interest posting) completes within the 2-hour maintenance window
without degrading concurrent transaction throughput by more than 20%.

**SEC-01** — OWASP ZAP baseline scan against all public API endpoints returns zero High or Critical findings.

**SEC-02** — Replay a captured payment authorisation token after expiry; must be rejected with HTTP 401.

**SEC-03** — Audit log entry is created for every privileged admin action, including read access to
account PII — verify log is immutable and cannot be deleted via the application API.

---

## 5. Observability & Production Validation

### Key Metrics

| Metric | Healthy Threshold |
|---|---|
| Transaction success rate | ≥ 99.95% |
| P99 transfer latency | ≤ 800ms |
| Ledger reconciliation delta | = 0 (any non-zero triggers immediate alert) |
| Fraud service availability | ≥ 99.9% |
| Kafka consumer lag (downstream) | < 30s |
| Failed FINTRAC submissions | = 0 |

### Alerting Thresholds

- **P1 page**: Any ledger imbalance detected; error rate > 0.5% for > 2 minutes; fraud service down > 30s
- **P2 alert**: P99 latency > 1s for > 5 minutes; Kafka consumer lag > 60s; cache miss rate > 40%

### Synthetic Monitoring

A synthetic canary transaction (small internal transfer between test accounts) runs every 5 minutes
in production to verify the full happy path: auth → API → transaction engine → ledger → notification.
A failed canary pages on-call immediately.

---

## 6. Lessons & Decisions

**Idempotency is non-negotiable.** In distributed payment systems, retries are normal. Every
mutation endpoint must accept an idempotency key and return a cached response for duplicates.
Testing without this assumption leads to double-posting in production.

**Ledger reconciliation as a first-class test.** The most valuable test we ran was a post-deployment
reconciliation job that compared ledger totals against account balance aggregates. It caught a bug
where a failed transaction was partially writing a ledger debit without a corresponding credit.
No unit test would have caught this; it required a system-level assertion.

**Chaos testing revealed the fraud service timeout gap.** Load tests showed the system was silently
blocking transactions when the fraud engine was slow, because the timeout was not correctly configured.
Without chaos injection, this would only have been discovered in production during an outage.

**PII scanning in CI caught log leakage.** A regex-based PII scanner added to the CI pipeline
caught three cases where account numbers were being logged at DEBUG level in error paths. These
were caught before they reached any environment with real data.

---

## 7. References

- [OSFI B-10: Technology and Cyber Risk Management](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/technology-cyber-risk-management)
- [FINTRAC Reporting Requirements](https://www.fintrac-canafe.gc.ca/guidance-directives/overview-apercu/Guide2/2-eng)
- [OWASP Testing Guide — Financial Services](https://owasp.org/www-project-testing-guide/)
- [PCI-DSS v4.0 Requirements](https://www.pcisecuritystandards.org/)
- [Martin Fowler — Testing Strategies in a Microservices Architecture](https://martinfowler.com/articles/microservice-testing/)
