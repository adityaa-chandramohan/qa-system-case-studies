# Case Study 07: Hybrid Cloud Architecture

**Domain:** Enterprise Infrastructure — Hybrid Cloud (On-Premises + Public Cloud)
**Complexity:** Very High
**Regulatory Context:** OSFI B-10 (data residency for financial institutions), PIPEDA, internal data sovereignty policies, cloud provider shared responsibility model

---

## 1. System Overview

### What it does

A hybrid cloud architecture extends an organisation's on-premises data centre into one or more
public clouds, enabling workloads to run where they are best suited: sensitive data processing
and regulated workloads on-premises, elastic compute and SaaS consumption in the cloud. The
hybrid model is common in Canadian banking, healthcare, and government where data residency
regulations restrict what can leave the country or the private network.

Testing a hybrid architecture requires understanding two distinct failure domains (on-prem and
cloud), their connectivity layer, and the consistency challenges that arise when workloads span
both. The connectivity layer — the network — is where most production incidents originate.

### Architecture

#### Component Diagram — Hybrid Topology

```mermaid
graph TD
    subgraph OnPrem ["On-Premises Data Centre"]
        CORE[Core Business Applications]
        MAINFRAME[Mainframe: Legacy Processing]
        DB_OP[(Enterprise DB: Oracle RAC)]
        LDAP_OP[LDAP / Active Directory]
        MQ_OP[IBM MQ: On-prem Message Broker]
        ESB[Enterprise Service Bus]
        FW[Firewall / IDS]
    end

    subgraph Connectivity ["Hybrid Connectivity Layer"]
        VPNGW[VPN Gateway / ExpressRoute]
        VNET[Azure Virtual Network]
        DNS_HYB[Private DNS Resolver]
        NSG[Network Security Groups]
    end

    subgraph Cloud ["Azure Public Cloud"]
        APIGW_C[API Gateway: Azure APIM]
        APP_C[Cloud-Native App Services: AKS]
        FUNC[Azure Functions: Event Processing]
        COSMOS_C[(Cosmos DB: Cloud-Only Data)]
        BLOB_C[(Azure Blob: Archival + Analytics)]
        ADF[Azure Data Factory: ETL Pipelines]
        SYNAPSE[Azure Synapse: Analytics]
        AAD[Azure Active Directory: Federated with On-Prem AD]
        MON[Azure Monitor + Sentinel]
    end

    subgraph Users ["End Users"]
        CORP[Corporate Users: On-prem / VPN]
        EXT[External Users: Internet]
    end

    CORP --> FW
    FW --> CORE
    FW --> LDAP_OP
    EXT --> APIGW_C
    CORE --> ESB
    ESB --> MQ_OP
    ESB --> VPNGW
    VPNGW --> VNET
    VNET --> APIGW_C
    VNET --> APP_C
    LDAP_OP -->|"AD Connect sync"| AAD
    DB_OP -->|"ADF replication"| BLOB_C
    BLOB_C --> SYNAPSE
    APP_C --> COSMOS_C
    APP_C --> FUNC
    FUNC --> MQ_OP
    MON --> FW
    MON --> APP_C
```

#### Network Topology — Connectivity Detail

```mermaid
graph LR
    subgraph OnPremNetwork ["On-Prem Network: 10.0.0.0/8"]
        OP_SUBNET[App Subnet: 10.0.1.0/24]
        DB_SUBNET[DB Subnet: 10.0.2.0/24]
        MGMT_SUBNET[Mgmt Subnet: 10.0.3.0/24]
    end

    subgraph ConnLayer ["Hybrid Connectivity"]
        ER[ExpressRoute Circuit: 10Gbps private]
        VPN[VPN Gateway: IPSec backup]
    end

    subgraph AzureVNet ["Azure VNet: 172.16.0.0/12"]
        AKS_SUBNET[AKS Subnet: 172.16.1.0/24]
        PE_SUBNET[Private Endpoints: 172.16.2.0/24]
        GW_SUBNET[Gateway Subnet: 172.16.0.0/27]
    end

    OP_SUBNET <-->|"Primary path"| ER
    OP_SUBNET <-->|"Failover path"| VPN
    ER --> GW_SUBNET
    VPN --> GW_SUBNET
    GW_SUBNET --> AKS_SUBNET
    GW_SUBNET --> PE_SUBNET
    PE_SUBNET -->|"Private Endpoint"| COSMOS[Cosmos DB]
    PE_SUBNET -->|"Private Endpoint"| BLOB[Blob Storage]
    PE_SUBNET -->|"Private Endpoint"| KV[Key Vault]
```

#### Data Flow Diagram — Regulated Data Processing (On-Prem) + Cloud Analytics

```mermaid
flowchart TD
    TXN([Transaction Event]) --> |"Core banking posts event"| MQ_OP[IBM MQ: On-Prem]
    MQ_OP --> |"ESB routes non-PII fields only"| VPNGW[ExpressRoute]
    VPNGW --> |"Stripped event arrives in cloud"| FUNC[Azure Function: Event Processor]
    FUNC --> |"Enrich + validate"| COSMOS_C[(Cosmos DB: Cloud)]
    FUNC --> |"Archive raw"| BLOB_C[(Blob Storage)]
    BLOB_C --> |"ADF pipeline: nightly"| SYNAPSE[(Azure Synapse)]
    SYNAPSE --> |"Aggregated reports"| BI[Power BI: Analytics Dashboard]

    note1([PII and account numbers\nNEVER leave on-prem]) -.-> MQ_OP

    DB_OP[(Oracle RAC: On-Prem)] --> |"ADF: replicate reference data only"| BLOB_C
```

#### Sequence Diagram — Identity Federation (On-Prem AD → Azure AD)

```mermaid
sequenceDiagram
    participant U as Corporate User
    participant APP as Cloud App (AKS)
    participant AAD as Azure AD
    participant ADFS as On-Prem ADFS / AD Connect
    participant LDAP as On-Prem LDAP / AD

    U->>APP: Access cloud application
    APP->>AAD: Redirect to Azure AD login
    AAD->>AAD: Detect federated domain (corp.example.com)
    AAD->>ADFS: Redirect to on-prem ADFS (via federation trust)
    ADFS->>LDAP: Validate credentials + group membership
    LDAP-->>ADFS: Authentication success + claims
    ADFS-->>AAD: SAML assertion with user claims
    AAD-->>APP: Issue OAuth 2.0 token (merged claims)
    APP->>APP: Authorise based on AAD group = cloud role
    APP-->>U: Access granted
```

#### Sequence Diagram — ExpressRoute Failover to VPN

```mermaid
sequenceDiagram
    participant APP as Cloud App
    participant ER as ExpressRoute (Primary)
    participant VPN as VPN Gateway (Backup)
    participant OP as On-Prem Service
    participant MON as Azure Monitor

    APP->>ER: Route request to on-prem service
    ER--xAPP: Circuit failure detected (BGP session down)
    MON->>MON: Alert: ExpressRoute BGP session down
    APP->>VPN: Automatic BGP failover to VPN path (60-90s convergence)
    VPN->>OP: Request reaches on-prem via IPSec tunnel
    OP-->>VPN: Response
    VPN-->>APP: Response (higher latency than ER)
    MON->>OPS: Page on-call: ExpressRoute down, running on VPN backup
    Note over ER,VPN: VPN bandwidth is 1Gbps vs 10Gbps ExpressRoute\nThrottle non-critical traffic during failover
```

#### Data Classification & Residency Flow

```mermaid
flowchart LR
    DATA([All Data]) --> CLASSIFY{Data Classification}
    CLASSIFY --> |"Regulated / PII\nAccount numbers\nSIN / SSN\nHealth records"| ONPREM[Must stay On-Prem]
    CLASSIFY --> |"Internal\nTransaction metadata\nNon-PII events"| HYBRID[Can replicate to Cloud\nwith masking]
    CLASSIFY --> |"Public / Analytics\nAggregated metrics\nAnonymised reports"| CLOUD[Can live in Cloud]
    ONPREM --> DB_OP[(Oracle RAC)]
    HYBRID --> FUNC[Azure Function: Strip PII] --> COSMOS[(Cosmos DB)]
    CLOUD --> SYNAPSE[(Synapse Analytics)]
```

#### Entity Relationship Diagram — Hybrid Data Landscape

```mermaid
erDiagram
    DATA_ASSET ||--|| DATA_CLASSIFICATION : "has"
    DATA_ASSET ||--|| RESIDENCY_POLICY : "governed by"
    DATA_ASSET ||--o{ REPLICATION_JOB : "replicated via"
    REPLICATION_JOB ||--|| DATA_MASKING_RULE : "applies"
    WORKLOAD ||--|| DEPLOYMENT_ZONE : "runs in"
    WORKLOAD ||--o{ DATA_ASSET : "consumes"
    CONNECTIVITY_PATH ||--|{ WORKLOAD : "connects"

    DATA_ASSET {
        string asset_id PK
        string name
        string classification "REGULATED|INTERNAL|PUBLIC"
        string owner
        string primary_location "ON_PREM|CLOUD|BOTH"
        bool pii_present
        bool residency_restricted
    }
    REPLICATION_JOB {
        string job_id PK
        string asset_id FK
        string source_location
        string target_location
        string masking_rule_id FK
        string schedule
        string status "ACTIVE|PAUSED|FAILED"
        timestamp last_run
    }
    CONNECTIVITY_PATH {
        string path_id PK
        string type "EXPRESSROUTE|VPN|INTERNET"
        int bandwidth_gbps
        string status "UP|DOWN|DEGRADED"
        bool is_primary
        string failover_path_id FK
    }
```

### Tech Stack

| Layer | Technology |
|---|---|
| On-Prem Compute | VMware vSphere, IBM Z mainframe |
| On-Prem Database | Oracle RAC, IBM Db2 |
| On-Prem Messaging | IBM MQ, ESB (MuleSoft) |
| Connectivity | Azure ExpressRoute (10Gbps), IPSec VPN (backup) |
| Cloud Compute | Azure AKS, Azure Functions |
| Cloud Database | Azure Cosmos DB, Azure SQL |
| Data Integration | Azure Data Factory, Azure Synapse Analytics |
| Identity | On-prem AD + ADFS → Azure AD Connect (federation) |
| Security | Azure Sentinel, NSGs, Private Endpoints, Azure Firewall |
| IaC | Terraform (cloud), Ansible (on-prem) |
| Monitoring | Azure Monitor + on-prem Nagios / Datadog agent |

### Key Integration Points

- **ExpressRoute**: Private, dedicated circuit between on-prem and Azure — the most critical connectivity dependency
- **AD Connect / ADFS**: Identity federation; any sync lag means cloud apps use stale group memberships
- **IBM MQ ↔ Azure Service Bus bridge**: Message translation layer — format, protocol, and ordering semantics differ
- **ADF replication pipelines**: Data arrives in cloud with latency — analytics queries must reflect this

---

## 2. Risk Surface Analysis

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| ExpressRoute circuit failure — cloud-to-on-prem traffic fails | Connectivity | Low | Critical | P1 |
| PII accidentally replicated to cloud (data masking failure) | Data Residency | Low | Critical | P1 |
| AD sync lag — cloud app uses stale group membership (wrong permissions) | Identity Federation | Medium | High | P1 |
| VPN failover latency too high — workloads time out during ExpressRoute outage | Failover | Medium | High | P1 |
| ADF pipeline fails silently — cloud analytics shows stale data | Data Integration | Medium | High | P2 |
| Clock skew between on-prem and cloud causes token validation failures | Time Sync | Low | Medium | P2 |
| Private endpoint misconfiguration — cloud resource accessible over public internet | Network Security | Low | Critical | P1 |
| Message ordering broken at IBM MQ ↔ Service Bus bridge | Messaging | Medium | Medium | P2 |
| On-prem capacity limits reached — cloud bursting not triggered in time | Scaling | Medium | High | P2 |
| Disaster recovery: on-prem site loss — cloud cannot serve regulated workloads | DR | Low | Critical | P1 |

### Threat Model Highlights

- **Data exfiltration via replication**: The ADF masking logic is the last line of defence before PII leaves the on-prem boundary. A misconfigured transformation rule that passes a column unmasked is a regulatory breach. Test every column of every replicated table.
- **Lateral movement via hybrid network**: An attacker who compromises a cloud workload must not be able to pivot to on-prem systems via the ExpressRoute. NSG rules must restrict east-west traffic to explicitly needed flows only.
- **Clock skew token rejection**: On-prem ADFS and Azure AD clocks must be within 5 minutes of each other. A drift beyond this causes SAML assertion rejections at the `NotBefore` / `NotOnOrAfter` boundary.

---

## 3. Test Strategy

### Layers & Ownership

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Connectivity | ExpressRoute health, VPN failover, latency | Platform / QA | Azure Network Watcher, custom ping scripts |
| Identity | AD sync lag, federation flows, stale group tests | QA / Security | Custom AD query scripts, Playwright |
| Data Residency | PII masking completeness on all replicated tables | Compliance / QA | Column-by-column scan of ADF output |
| Integration | IBM MQ ↔ Service Bus message fidelity, ordering | QA | Custom consumer scripts, message replay tests |
| Failover | ExpressRoute → VPN cutover, latency under failover | Platform / QA | Chaos injection (BGP session termination), k6 |
| E2E | Full hybrid workflow: on-prem transaction → cloud analytics | QA | Playwright + SQL assertions |
| Security | NSG rules, private endpoint isolation, lateral movement | Security / QA | Nmap, Azure Network Watcher, Burp Suite |
| DR | On-prem site loss simulation | Platform / QA | Tabletop + automated failover drills |
| Performance | Throughput under ExpressRoute capacity limits | QA / Platform | iPerf, k6 with bandwidth throttling |

### Coverage Targets

- Every ADF-replicated table column verified non-PII in cloud destination (automated column scan)
- ExpressRoute failover to VPN tested quarterly; VPN failover time ≤ 90 seconds
- AD sync lag tested: group membership change on-prem reflected in cloud within 30 minutes
- Zero public internet routes to private endpoints (verified by network reachability scan)
- Message ordering: 10,000-message sequence tested through IBM MQ ↔ Service Bus bridge with zero out-of-order delivery

---

## 4. Key Test Scenarios

### Functional

**HYB-01 — Data masking: PII never arrives in cloud**
Given an ADF pipeline that replicates transaction data, when the pipeline completes, a column-by-column scan of the cloud destination table must show zero PII fields (account numbers, SINs, names) — only masked or hashed equivalents.

**HYB-02 — Identity federation: cloud app accepts on-prem credentials**
Given a corporate user authenticated against on-prem AD, when they access a cloud application, their group memberships and roles (replicated via AD Connect) are reflected correctly in the cloud app's authorisation decisions.

**HYB-03 — ExpressRoute failover does not drop in-flight requests**
Given ExpressRoute goes down (simulated via BGP session termination), in-flight requests must complete (within existing timeouts) and new requests must route via VPN within 90 seconds. No data loss on the IBM MQ bridge.

**HYB-04 — Cloud workload cannot reach restricted on-prem subnets**
Given a cloud AKS pod, when it attempts to connect to the on-prem database subnet (10.0.2.0/24) directly (not via the API/ESB), the NSG rules must block the connection. Only the ESB endpoint is reachable from cloud.

**HYB-05 — ADF pipeline failure is detected and alerted**
Given an ADF replication pipeline that fails mid-run, Azure Monitor must emit an alert within 5 minutes, the pipeline must not silently mark the run as succeeded, and the target table must not be in a partial state.

### Negative / Edge Cases

- On-prem DB unavailable — ADF pipeline must fail gracefully and retry, not partially write cloud table
- Clock skew > 5 minutes between on-prem ADFS and Azure AD — SAML rejection must produce a meaningful error, not a silent failure
- ExpressRoute and VPN both down simultaneously — system must enter degraded mode and queue on-prem calls; no data loss
- Message with oversized payload sent to IBM MQ bridge — must be dead-lettered, not silently dropped

### Non-Functional

**CONN-01** — ExpressRoute latency: P99 round-trip between on-prem ESB and Azure AKS ≤ 15ms.

**FAIL-01** — VPN failover convergence time ≤ 90 seconds from ExpressRoute failure detection.

**SCALE-01** — Cloud bursting: when on-prem compute reaches 80% capacity, AKS auto-scaler provisions additional nodes within 3 minutes and accepts overflow workload.

---

## 5. Observability & Production Validation

### Key Metrics

| Metric | Healthy Threshold |
|---|---|
| ExpressRoute circuit status | UP (P1 alert if DOWN) |
| ExpressRoute latency (on-prem → Azure) | ≤ 15ms P99 |
| VPN tunnel status | UP (P2 alert — backup path) |
| AD sync lag | ≤ 30 minutes |
| ADF pipeline success rate | ≥ 99.5% |
| PII scan findings on cloud tables | = 0 (any triggers P1) |
| IBM MQ bridge consumer lag | ≤ 60 seconds |

### Alerting Thresholds

- **P1 page**: ExpressRoute circuit down; PII detected in cloud data store; private endpoint accessible from public internet; on-prem site unreachable
- **P2 alert**: VPN tunnel down (backup path in use); AD sync lag > 60 minutes; ADF pipeline failure; ExpressRoute latency > 50ms

### Synthetic Monitoring

A synthetic transaction is posted on-prem every 10 minutes and tracked end-to-end through the MQ bridge, Azure Function processor, and Cosmos DB — with a final assertion that the cloud record exists and contains no PII. A separate connectivity probe pings across the ExpressRoute and VPN every 60 seconds.

---

## 6. Lessons & Decisions

**The connectivity layer is the most common failure mode.** In every hybrid incident post-mortem, the root cause was either the ExpressRoute circuit, the VPN failover not converging in time, or a BGP misconfiguration. Test failover actively and on a schedule — not just in theory.

**Data masking must be tested column-by-column, not table-by-table.** A schema change on the on-prem source table that adds a PII column will bypass masking unless the ADF pipeline is updated. An automated post-pipeline column scanner that checks every column against a PII classifier is the only reliable defence.

**AD sync lag creates a window of privilege.** When a user's group membership is removed on-prem, the cloud app continues to honour the old role until AD Connect syncs. Test this window explicitly: remove group → measure time until cloud app denies access. Define and enforce the acceptable lag SLA.

**Treat the MQ bridge as a protocol translation boundary, not a passthrough.** IBM MQ and Azure Service Bus have different message ordering guarantees, maximum payload sizes, and dead-letter semantics. Test the bridge with boundary conditions: exactly-once delivery, oversized messages, poison message handling.

---

## 7. References

- [Azure ExpressRoute: Overview and Resilience](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction)
- [Azure AD Connect: Identity Synchronisation](https://learn.microsoft.com/en-us/azure/active-directory/hybrid/whatis-azure-ad-connect)
- [OSFI B-10: Technology and Cyber Risk — Cloud and Third-Party](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/technology-cyber-risk-management)
- [Azure Private Endpoint: Network Isolation](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)
- [Azure Data Factory: Data Masking Patterns](https://learn.microsoft.com/en-us/azure/data-factory/data-masking-overview)
- [Azure Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview)
