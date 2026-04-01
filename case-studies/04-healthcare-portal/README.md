# Case Study 04: Healthcare Patient Portal

**Domain:** Healthcare — Patient-Facing Digital Health Platform
**Complexity:** High
**Regulatory Context:** HIPAA (US), PIPEDA (Canada), PHIPA (Ontario), SOC 2 Type II, WCAG 2.1 AA

---

## 1. System Overview

### What it does

A healthcare patient portal is a web and mobile application that allows patients to access their
health records, view lab results, book appointments, message their care team, and manage
prescriptions. It integrates with the Electronic Medical Record (EMR) system and several third-party
health services. The defining characteristic of this system is that all data is Protected Health
Information (PHI) — the consequences of unauthorised access or data corruption are severe, both
for patients and for the organisation's regulatory standing.

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Patients ["Patient-Facing"]
        PWA[Patient Web App: React]
        MOB[Patient Mobile App: React Native]
    end

    subgraph Portal ["Portal Backend"]
        APIGW[API Gateway]
        AUTH[Auth Service: OIDC + MFA]
        PATIENT_SVC[Patient Profile Service]
        RECORDS_SVC[Health Records Service]
        APPT_SVC[Appointment Service]
        MSG_SVC[Secure Messaging Service]
        NOTIF_SVC[Notification Service]
        AUDIT_SVC[Audit Trail Service]
    end

    subgraph Integrations ["Clinical Systems & Integrations"]
        EMR[EMR: Epic / Cerner]
        LAB[Lab Results Interface: HL7 FHIR]
        PHARM[Pharmacy System]
        CONSENT[Consent Management]
    end

    subgraph Infra ["Infrastructure"]
        DB[(PostgreSQL: Encrypted at rest)]
        BLOB[(Blob Store: AES-256 for documents)]
        REDIS[(Redis: Session Cache)]
        MQ[(Message Queue: Azure Service Bus)]
        SECRETS[Azure Key Vault]
    end

    subgraph Compliance ["Compliance & Security"]
        WAF[Web Application Firewall]
        SIEM[SIEM: Azure Sentinel]
        DLP[Data Loss Prevention]
    end

    PWA --> WAF
    MOB --> WAF
    WAF --> APIGW
    APIGW --> AUTH
    APIGW --> PATIENT_SVC
    APIGW --> RECORDS_SVC
    APIGW --> APPT_SVC
    APIGW --> MSG_SVC
    RECORDS_SVC --> EMR
    RECORDS_SVC --> LAB
    APPT_SVC --> EMR
    MSG_SVC --> NOTIF_SVC
    PATIENT_SVC --> CONSENT
    RECORDS_SVC --> BLOB
    AUDIT_SVC --> SIEM
    PATIENT_SVC --> DB
    RECORDS_SVC --> DB
    APPT_SVC --> DB
    MSG_SVC --> DB
    AUTH --> REDIS
    NOTIF_SVC --> MQ
```

#### Data Flow Diagram — Patient Accesses Lab Results

```mermaid
flowchart LR
    Patient([Patient]) --> |"Login + MFA"| AUTH[Auth Service]
    AUTH --> |"OIDC token + session"| Patient
    Patient --> |"GET /records/labs"| APIGW[API Gateway]
    APIGW --> |"Validate token\nCheck patient ID matches token sub"| RECORDS[Health Records Service]
    RECORDS --> |"Patient identity confirmed"| CONSENT[Consent Check]
    CONSENT --> |"Consent on file"| RECORDS
    RECORDS --> |"FHIR query: DiagnosticReport"| EMR[EMR / FHIR Server]
    EMR --> |"Encrypted HL7 FHIR response"| RECORDS
    RECORDS --> |"Decrypt, transform to portal schema"| RECORDS
    RECORDS --> |"PHI response"| Patient
    RECORDS --> |"Audit: who accessed what, when"| AUDIT[Audit Trail Service]
    AUDIT --> |"Immutable log"| SIEM[SIEM]
```

#### Sequence Diagram — Appointment Booking

```mermaid
sequenceDiagram
    participant P as Patient App
    participant GW as API Gateway
    participant AU as Auth Service
    participant AS as Appointment Service
    participant EMR as EMR System
    participant NS as Notification Service
    participant AT as Audit Trail

    P->>GW: POST /appointments {providerId, datetime, reason} + JWT
    GW->>AU: Validate JWT + verify patient ID claim
    AU-->>GW: {valid: true, patientId: "P-4821"}
    GW->>AS: Create appointment (patientId confirmed)
    AS->>EMR: Book slot via FHIR Appointment resource
    EMR-->>AS: {appointmentId: "A-7712", status: booked}
    AS-->>GW: {appointmentId, status, confirmationCode}
    AS->>NS: Send confirmation (email + SMS) to patient
    AS->>AT: Log: patient P-4821 booked appointment A-7712
    GW-->>P: 201 Created {appointmentId, confirmationCode}
```

#### Entity Relationship Diagram

```mermaid
erDiagram
    PATIENT ||--o{ HEALTH_RECORD : "has"
    PATIENT ||--o{ APPOINTMENT : "books"
    PATIENT ||--o{ MESSAGE : "sends/receives"
    PATIENT ||--|| CONSENT : "has active"
    HEALTH_RECORD ||--o{ AUDIT_LOG_ENTRY : "access logged in"
    APPOINTMENT ||--|| PROVIDER : "with"
    AUDIT_LOG_ENTRY ||--|| PATIENT : "concerning"

    PATIENT {
        string patient_id PK
        string first_name
        string last_name
        date dob
        string health_card_number "encrypted"
        string email "encrypted"
        string phone "encrypted"
        string mfa_method "TOTP|SMS|EMAIL"
        bool consent_on_file
    }
    HEALTH_RECORD {
        string record_id PK
        string patient_id FK
        string type "LAB|IMAGING|PRESCRIPTION|VISIT_NOTE"
        string source "EMR|LAB|PHARMACY"
        string content_blob_ref "AES-256 encrypted blob"
        timestamp created_at
        timestamp last_accessed_at
    }
    AUDIT_LOG_ENTRY {
        string log_id PK
        string patient_id FK
        string actor_id "patient or clinician"
        string actor_type "PATIENT|CLINICIAN|ADMIN|SYSTEM"
        string action "READ|DOWNLOAD|UPDATE|DELETE|SHARE"
        string resource_type
        string resource_id
        string ip_address
        timestamp timestamp
    }
    CONSENT {
        string consent_id PK
        string patient_id FK
        string[] consented_purposes
        timestamp consented_at
        timestamp expires_at
        bool withdrawn
    }
```

#### Session Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> UNAUTHENTICATED : Patient visits portal
    UNAUTHENTICATED --> MFA_PENDING : Credentials verified
    MFA_PENDING --> AUTHENTICATED : MFA code correct
    MFA_PENDING --> UNAUTHENTICATED : MFA failed (3 attempts)
    AUTHENTICATED --> SESSION_ACTIVE : Session established
    SESSION_ACTIVE --> SESSION_IDLE : No activity > 10 min
    SESSION_IDLE --> SESSION_ACTIVE : User interaction
    SESSION_IDLE --> SESSION_EXPIRED : Idle > 15 min (HIPAA requirement)
    SESSION_ACTIVE --> SESSION_EXPIRED : Explicit logout / max session time
    SESSION_EXPIRED --> UNAUTHENTICATED : Session cleared
    SESSION_EXPIRED --> [*]
```

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (PWA), React Native (mobile) |
| Backend | Node.js (Express), Python (FHIR integration) |
| Database | PostgreSQL (TDE enabled), Azure Blob Storage (AES-256) |
| Clinical Interface | HL7 FHIR R4 |
| Auth | Azure AD B2C, OIDC, TOTP MFA |
| Infra | Azure (HIPAA-compliant BAA regions) |
| WAF | Azure Front Door + WAF |
| Secrets | Azure Key Vault |
| CI/CD | GitHub Actions, Terraform |

### Key Integration Points

- **EMR (Epic/Cerner via FHIR)**: Source of truth for all clinical data — availability and data fidelity are critical
- **Lab interface (HL7 FHIR DiagnosticReport)**: Results may arrive out of order or with amendments; versioning matters
- **Pharmacy system**: Prescription data is sensitive and must be matched exactly to the patient
- **Consent management**: Every data access must be gated on active, unexpired patient consent

---

## 2. Risk Surface Analysis

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| Patient A sees Patient B's records (broken access control) | Auth / RBAC | Low | Critical | P1 |
| Session not expired after 15 minutes of inactivity (HIPAA violation) | Session Management | Medium | Critical | P1 |
| PHI leaked in error messages or logs | Observability | Medium | High | P1 |
| Lab result displayed without amendment — patient acts on outdated data | Data Freshness | Medium | High | P1 |
| MFA can be bypassed via direct API call (auth not enforced at API layer) | Auth | Low | Critical | P1 |
| Audit log missing for a PHI access event | Audit | Low | High | P1 |
| SQL injection in appointment search filter exposes other patients' records | Injection | Low | Critical | P1 |
| Prescription displayed for wrong patient due to name/DOB collision | Data Matching | Low | Critical | P1 |
| WCAG 2.1 AA violation — portal inaccessible to patients with disabilities | Accessibility | High | High | P2 |
| Notification (email/SMS) sent to wrong patient | PII Handling | Low | High | P2 |

### Threat Model Highlights

- **Horizontal privilege escalation (IDOR)**: A patient who changes their own `patientId` in the
  request URL must not be able to access another patient's records. This is the most common PHI
  breach vector in patient portals. Every API endpoint must validate the token subject matches the
  requested resource owner.
- **Session fixation**: The session ID must be rotated after successful MFA. An attacker who obtains
  a pre-auth session token must not be able to fixate it post-auth.
- **Clinician over-access**: A clinician who is not part of a patient's care team must not be able
  to access that patient's records, even if they have a valid clinician token.

---

## 3. Test Strategy

### Layers & Ownership

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Unit | PHI masking rules, consent logic, FHIR transform | Dev | Jest, pytest |
| Integration | FHIR round-trip (mock EMR), audit log emission | QA / Dev | pytest, HAPI FHIR test server |
| Security | IDOR, session management, injection, auth bypass | Security / QA | Burp Suite, OWASP ZAP, custom scripts |
| Accessibility | WCAG 2.1 AA compliance | QA / Design | axe-core, manual screen reader testing |
| E2E | Patient journeys: login, view labs, book appointment, message | QA | Playwright |
| PHI Leak | Scan logs and API responses for unmasked PHI | QA | Regex-based PII scanner in CI |
| Audit | Verify audit log completeness for all PHI access events | QA / Compliance | Automated audit log assertions |
| Performance | Load under concurrent patient sessions | QA / Platform | k6 |
| Disaster Recovery | Data recovery RTO/RPO validation | Platform / QA | Backup restore drills |

### Coverage Targets

- 100% of PHI-access endpoints have IDOR test cases (every patient ID parameter tested with a different patient's token)
- Session expiry verified at exactly 15 minutes idle (HIPAA minimum)
- Zero PII in any application log (CI scanner blocks merge if found)
- WCAG 2.1 AA: zero Critical or Serious axe violations on all patient-facing pages
- Audit log completeness: 100% of test PHI access events have a corresponding audit log entry

---

## 4. Key Test Scenarios

### Functional

**PHI-01 — Patient can only access their own records (IDOR)**
Given Patient A is authenticated, when they call `GET /records/{patientId}` with Patient B's ID,
the response must be `403 Forbidden`. This test runs for every PHI endpoint with a matrix of
patient identity pairs.

**PHI-02 — Session expires after 15 minutes of inactivity**
Given an authenticated session, when no API call is made for 15 minutes, the next request returns
`401 Unauthorized` and the session is invalidated server-side (not just client-side).

**PHI-03 — Amended lab result supersedes previous version**
Given a lab result that has been amended in the EMR (e.g., corrected reference range), when the
patient views their labs in the portal, the amended version is displayed with a visible amendment
indicator, not the original.

**PHI-04 — Audit log entry created for every record access**
Given a patient accesses their lab results, the audit trail service must have a corresponding entry
within 1 second, containing: patient ID, actor ID, action (READ), resource type (LAB_RESULT),
resource ID, timestamp, and IP address.

**PHI-05 — Consent withdrawal blocks all PHI access**
Given a patient has withdrawn consent for data sharing, when any clinical system queries their
records via the portal, the consent gate must block the request and log the attempted access.

**PHI-06 — MFA cannot be bypassed via direct API call**
Given an unauthenticated session that has passed username/password but not MFA, when a direct
`GET /records/labs` call is made (bypassing the UI flow), the API must return `401 Unauthorized`
— the MFA step must be enforced at the API layer, not just the UI.

### Negative / Edge Cases

- Identical name + DOB as another patient — prescription matching must use health card number, not demographics
- Patient with special characters in name (e.g., O'Brien, José) — no encoding issues in search or display
- Appointment booking for a past date/time — must be rejected with a clear error
- Lab result with no reference range — must display gracefully, not crash
- Patient with no records — must show empty state, not a 500 error

### Non-Functional

**PERF-01** — 500 concurrent authenticated sessions; P99 page load ≤ 3s; error rate < 0.5%.

**ACCESS-01** — All patient-facing pages pass automated axe-core scan (zero Critical/Serious) and
are navigable via keyboard alone.

**SEC-01** — OWASP ZAP baseline scan returns zero High findings against the authenticated portal.

**DR-01** — Database restore from daily backup completes within the 4-hour RTO; restored data is
complete to within the 1-hour RPO.

---

## 5. Observability & Production Validation

### Key Metrics

| Metric | Healthy Threshold |
|---|---|
| Successful login rate | ≥ 98% |
| MFA completion rate | ≥ 95% |
| Audit log emit lag | ≤ 1s (alert if any event missing) |
| PHI error log events | = 0 (any triggers immediate investigation) |
| Session expiry compliance | 100% of idle sessions expired within 16 min |
| FHIR query success rate | ≥ 99% |
| Appointment booking success rate | ≥ 99.5% |

### Alerting Thresholds

- **P1 page**: Any PHI detected in logs (DLP alert); audit log service unavailable; IDOR attempt
  detected (patient ID mismatch in access logs); MFA bypass attempt
- **P2 alert**: Login failure rate > 10% for > 5 minutes; FHIR query errors > 2%; session
  expiry compliance drops below 100%

### Synthetic Monitoring

Synthetic patient sessions run every 10 minutes: login with MFA → view lab results → view upcoming
appointments → log out. Each step is verified and the audit log is checked for completeness.
Failure alerts the on-call engineer.

---

## 6. Lessons & Decisions

**IDOR is the #1 risk in patient portals and must be tested systematically.** Every API endpoint
that accepts a patient identifier must be tested with a token belonging to a different patient.
A matrix-based test approach (N patients × M endpoints) is the only way to be confident. This
cannot be left to manual testing.

**Session management must be tested end-to-end, not just unit-tested.** A unit test on the session
timeout config does not verify that the server-side session is actually invalidated and that a
replayed token is rejected. Test the full lifecycle including token replay after expiry.

**Consent logic is easy to implement wrong.** Consent state changes frequently (withdrawal, renewal,
scope changes). Test the full state machine: consent on file → withdrawal → re-consent. Ensure
that withdrawal is enforced immediately, not at next session.

**WCAG compliance is a functional requirement, not an afterthought.** Healthcare portals serve
patients with disabilities who may rely on screen readers or keyboard navigation for their primary
health access. Catching WCAG violations in CI (axe-core) is far cheaper than remediating post-launch.

---

## 7. References

- [HIPAA Security Rule: Technical Safeguards](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)
- [HL7 FHIR R4 Specification](https://hl7.org/fhir/R4/)
- [PHIPA (Ontario Personal Health Information Protection Act)](https://www.ontario.ca/laws/statute/04p03)
- [OWASP ASVS: Authentication Verification Requirements](https://owasp.org/www-project-application-security-verification-standard/)
- [WCAG 2.1 Guidelines](https://www.w3.org/TR/WCAG21/)
- [axe-core: Accessibility Testing Engine](https://github.com/dequelabs/axe-core)
