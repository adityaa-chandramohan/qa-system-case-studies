# QA System Case Studies

A living reference of how I think about testing real-world systems — from reading the system as
a whole, to identifying risk surfaces, to designing layered test strategies that hold up under
production pressure in regulated, high-throughput environments.

Each case study is grounded in real domains I have worked in: banking, healthcare, AI/ML, and
enterprise identity systems. As new AI applications are built and shipped, those will be validated
and documented here too.

---

## Philosophy

Testing a system well starts long before the first test case is written. It starts with
understanding what the system does, who depends on it, what can go wrong, and how severely.
From that foundation you build a strategy — not a checklist.

Key principles that run through every case study:

| Principle | What it means in practice |
|---|---|
| **System-Wide Analysis** | Read the architecture before writing a test. Understand data flows, integration points, and failure modes. |
| **Risk-Based Coverage** | Not all paths are equal. Prioritise coverage by likelihood × impact. |
| **Shift-Left** | Push testing left to design and development. Contract tests, schema validation, and unit-level checks catch issues cheaper. |
| **Observability-First** | Tests are not enough. Define what healthy looks like in production via metrics, traces, and alerts. |
| **Regulatory Awareness** | Compliance requirements shape test scope. HIPAA, PCI-DSS, SOC 2, OSFI — know which ones apply and what they demand. |
| **AI / GenAI Validation** | LLM outputs require a different evaluation lens: faithfulness, hallucination detection, drift, and safety. |

---

## Case Studies

| # | System | Domain | Key Risk Areas |
|---|---|---|---|
| [01](./case-studies/01-banking-core-platform/README.md) | Banking Core Platform | FinTech / OSFI | Transaction integrity, regulatory reporting, data consistency |
| [02](./case-studies/02-ai-rag-pipeline/README.md) | AI / RAG Pipeline | GenAI / ML | Hallucination, context drift, latency, safety |
| [03](./case-studies/03-microservices-api-gateway/README.md) | Microservices API Gateway | Cloud / API | Contract drift, cascading failures, auth bypass |
| [04](./case-studies/04-healthcare-portal/README.md) | Healthcare Patient Portal | Healthcare / HIPAA | PHI exposure, audit trail, availability |
| [05](./case-studies/05-auth-identity-system/README.md) | Auth & Identity System | Security / IAM | Privilege escalation, token leakage, protocol misimplementation |
| [06](./case-studies/06-cloud-native-saas/README.md) | Cloud-Native SaaS Application | Cloud / Multi-Tenant | Cross-tenant isolation, DEK management, blue-green deployment |
| [07](./case-studies/07-hybrid-cloud-strategy/README.md) | Hybrid Cloud Architecture | Cloud / On-Prem | Connectivity failover, data residency, identity federation |
| [08](./case-studies/08-client-server-architectures/README.md) | Client-Server Architectures | Architecture Patterns | Cache consistency, contract drift, offline sync, SQL injection |
| [09](./case-studies/09-streaming-architectures/README.md) | Streaming Application Architectures | Event / Real-Time / IoT / Video | Consumer lag, late data, WebSocket auth, ABR adaptation |

---

## Template

Each case study follows the same structure. If you are contributing a new one, use the
[case study template](./templates/case-study-template.md).

---

## Status

This repository is actively maintained. New case studies are added as new systems are designed,
built, or encountered. AI application case studies will be linked here as they are shipped.

---

*Aditya S. Chandramohan — QA Lead / Test Architect*
*[linkedin.com/in/adityaa-chandramohan](https://linkedin.com/in/adityaa-chandramohan)*
