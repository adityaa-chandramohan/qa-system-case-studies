# Case Study: [System Name]

**Domain:** [e.g. FinTech, Healthcare, AI/ML]
**Complexity:** [Low / Medium / High / Very High]
**Regulatory Context:** [e.g. OSFI B-10, HIPAA, PCI-DSS, SOC 2, N/A]

---

## 1. System Overview

### What it does
<!-- One paragraph: purpose, users, scale -->

### Architecture
<!-- Describe components, data flows, and integration points. A Mermaid diagram is ideal. -->

```mermaid
graph TD
    ...
```

### Tech Stack
| Layer | Technology |
|---|---|
| Frontend | |
| Backend | |
| Database | |
| Messaging | |
| Auth | |
| Infra / Cloud | |

### Key Integration Points
<!-- External systems, third-party APIs, upstream/downstream dependencies -->

---

## 2. Risk Surface Analysis

> The goal here is to identify what can go wrong before writing a single test.

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| ... | ... | H/M/L | H/M/L | P1/P2/P3 |

### Threat Model Highlights
<!-- Summarise the top security/abuse risks specific to this system -->

---

## 3. Test Strategy

### Layers & Ownership

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Unit | Fast, isolated | Dev | pytest / Jest |
| Integration | Service-to-service | QA / Dev | pytest, Testcontainers |
| Contract | API schema drift | QA | Pact, schemathesis |
| E2E / UI | Critical user journeys | QA | Playwright |
| Performance | Throughput & latency | QA / Platform | k6, Locust |
| Security | OWASP, auth vectors | Security / QA | OWASP ZAP, Burp Suite |
| Exploratory | Edge cases, UX | QA | Session-based |

### Coverage Targets
<!-- What metrics matter for this system? -->

---

## 4. Key Test Scenarios

### Functional
<!-- Top 5-10 must-have scenarios. Focus on risk, not happy paths. -->

### Negative / Edge Cases
<!-- What are the tricky boundaries? -->

### Non-Functional
<!-- Performance, security, accessibility scenarios -->

---

## 5. Observability & Production Validation

### Key Metrics
<!-- What does "healthy" look like in production? -->

### Alerting Thresholds
<!-- What should page someone? -->

### Synthetic Monitoring
<!-- Any canary or synthetic tests running against production? -->

---

## 6. Lessons & Decisions

<!-- What trade-offs were made? What would you do differently? What surprised you? -->

---

## 7. References

<!-- Links to relevant standards, tools, or prior art -->
