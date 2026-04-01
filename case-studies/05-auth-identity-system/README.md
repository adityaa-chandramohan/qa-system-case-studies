# Case Study 05: Auth & Identity System

**Domain:** Security / Identity & Access Management (IAM)
**Complexity:** Very High
**Regulatory Context:** SOC 2 Type II, OSFI (for financial institutions), NIST SP 800-63B (Digital Identity Guidelines)

---

## 1. System Overview

### What it does

An enterprise Auth & Identity system is the foundation every other system in the organisation
depends on. It handles user authentication (who are you?), authorisation (what can you do?), session
management, federation (SSO across applications), and audit. A flaw here is not isolated — it
propagates across every system that trusts it. This case study maps to the companion repository:
[authentication-modules-test](https://github.com/adityaa-chandramohan/authentication-modules-test).

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Consumers ["Consuming Applications"]
        APP1[Web Application]
        APP2[Mobile App]
        APP3[Internal API / Service]
        APP4[Partner System]
    end

    subgraph IAM ["Identity & Access Management Platform"]
        IDP[Identity Provider: Azure AD / Okta]
        OIDC[OIDC / OAuth 2.0 Server]
        SAML[SAML 2.0 IdP]
        MFA[MFA Orchestrator: TOTP / Push / SMS]
        RBAC[RBAC Policy Engine]
        SESSION[Session Manager]
        TOKEN[Token Service: JWT Signing]
        AUDIT_IAM[IAM Audit Service]
    end

    subgraph DirectoryServices ["Directory & Provisioning"]
        LDAP[LDAP / Active Directory]
        SCIM[SCIM 2.0 Provisioning]
        GROUP[Group & Role Store]
    end

    subgraph Network ["Network-Level Auth"]
        RADIUS[RADIUS / EAP Server]
        TACACS[TACACS+ Server]
    end

    subgraph Infra ["Infrastructure"]
        HSM[Hardware Security Module: Key Storage]
        VAULT[HashiCorp Vault / Azure Key Vault]
        DB_IAM[(Identity DB: Encrypted)]
        REDIS_IAM[(Redis: Token Blacklist + Sessions)]
    end

    APP1 --> OIDC
    APP2 --> OIDC
    APP3 --> OIDC
    APP4 --> SAML
    OIDC --> IDP
    SAML --> IDP
    IDP --> LDAP
    IDP --> MFA
    IDP --> RBAC
    OIDC --> TOKEN
    TOKEN --> HSM
    SESSION --> REDIS_IAM
    RBAC --> GROUP
    LDAP --> DB_IAM
    GROUP --> DB_IAM
    IDP --> AUDIT_IAM
    RADIUS --> LDAP
    TACACS --> LDAP
    SCIM --> GROUP
```

#### Data Flow Diagram — OAuth 2.0 Authorization Code Flow

```mermaid
flowchart TD
    User([User]) --> |"1. Click Login"| APP[Application]
    APP --> |"2. Redirect to /authorize\n(client_id, scope, PKCE code_challenge)"| IDP[Identity Provider]
    IDP --> |"3. Login page"| User
    User --> |"4. Credentials + MFA"| IDP
    IDP --> |"5. Validate + RBAC check"| RBAC[Policy Engine]
    RBAC --> |"6. Scopes granted"| IDP
    IDP --> |"7. Redirect with code\n(PKCE code_challenge verified)"| APP
    APP --> |"8. POST /token\n(code + code_verifier)"| IDP
    IDP --> |"9. Sign JWT"| HSM[HSM / Key Vault]
    HSM --> |"10. Signed tokens"| IDP
    IDP --> |"11. access_token + id_token + refresh_token"| APP
    APP --> |"12. API call with Bearer token"| API[Resource API]
    API --> |"13. Verify JWT signature + claims"| IDP
    IDP --> |"14. Token valid"| API
    API --> |"15. Protected resource"| User
```

#### Sequence Diagram — SAML 2.0 SP-Initiated SSO

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant SP as Service Provider (App)
    participant IDP as Identity Provider

    U->>SP: Access protected resource
    SP->>SP: No active session — generate SAMLRequest
    SP-->>U: Redirect to IdP /sso/saml?SAMLRequest=...&RelayState=...
    U->>IDP: GET /sso/saml?SAMLRequest=...
    IDP->>IDP: Decode + validate SAMLRequest (signature, IssueInstant, Destination)
    IDP-->>U: Login page
    U->>IDP: POST credentials + TOTP
    IDP->>IDP: Authenticate, build SAMLResponse (signed + encrypted)
    IDP-->>U: POST SAMLResponse to SP ACS URL
    U->>SP: POST /saml/acs (SAMLResponse)
    SP->>SP: Validate signature, check conditions (NotBefore, NotOnOrAfter, Audience)
    SP->>SP: Extract NameID + attributes → create local session
    SP-->>U: Redirect to original resource
```

#### Sequence Diagram — Token Refresh & Revocation

```mermaid
sequenceDiagram
    participant APP as Application
    participant IDP as Token Service
    participant REDIS as Token Blacklist (Redis)

    APP->>IDP: POST /token (grant_type=refresh_token, refresh_token=RT-123)
    IDP->>REDIS: Check if RT-123 is in blacklist
    REDIS-->>IDP: Not blacklisted
    IDP->>IDP: Validate refresh token signature, expiry, binding
    IDP->>REDIS: Blacklist RT-123 (token rotation)
    IDP->>IDP: Issue new access_token + refresh_token (RT-456)
    IDP-->>APP: {access_token, refresh_token: RT-456, expires_in: 900}

    Note over APP,IDP: User logs out
    APP->>IDP: POST /revoke (token=RT-456)
    IDP->>REDIS: Add RT-456 to blacklist (TTL = remaining expiry)
    IDP-->>APP: 200 OK
    APP->>IDP: POST /token (grant_type=refresh_token, refresh_token=RT-456)
    IDP->>REDIS: Check if RT-456 is blacklisted
    REDIS-->>IDP: BLACKLISTED
    IDP-->>APP: 401 Unauthorized {error: "invalid_grant"}
```

#### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ SESSION : "has"
    USER ||--o{ AUTH_FACTOR : "enrolled in"
    USER ||--o{ GROUP_MEMBERSHIP : "belongs to"
    GROUP_MEMBERSHIP }o--|| GROUP : "in"
    GROUP ||--o{ ROLE_ASSIGNMENT : "has"
    ROLE_ASSIGNMENT }o--|| ROLE : "assigns"
    ROLE ||--o{ PERMISSION : "grants"
    SESSION ||--o{ ACCESS_TOKEN : "produces"
    SESSION ||--o{ REFRESH_TOKEN : "produces"
    USER ||--o{ AUDIT_EVENT : "generates"
    OAUTH_CLIENT ||--o{ ACCESS_TOKEN : "issued to"

    USER {
        string user_id PK
        string username
        string email "encrypted"
        string password_hash "bcrypt/argon2"
        bool mfa_required
        string status "ACTIVE|LOCKED|DISABLED"
        int failed_login_attempts
        timestamp locked_until
        timestamp last_login
    }
    AUTH_FACTOR {
        string factor_id PK
        string user_id FK
        string type "TOTP|PUSH|SMS|FIDO2|BACKUP_CODE"
        string credential "encrypted"
        bool verified
        timestamp enrolled_at
    }
    ACCESS_TOKEN {
        string jti PK
        string user_id FK
        string client_id FK
        string[] scopes
        string[] roles
        timestamp issued_at
        timestamp expires_at
        bool revoked
    }
    AUDIT_EVENT {
        string event_id PK
        string user_id FK
        string event_type "LOGIN|LOGOUT|MFA_CHALLENGE|MFA_FAIL|TOKEN_ISSUED|PERMISSION_DENIED|ACCOUNT_LOCKED"
        string ip_address
        string user_agent
        string result "SUCCESS|FAILURE"
        timestamp timestamp
    }
```

#### Account Lockout State Diagram

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : Account created
    ACTIVE --> MFA_PENDING : Valid credentials submitted
    MFA_PENDING --> AUTHENTICATED : MFA passed
    MFA_PENDING --> ACTIVE : MFA failed (< 3 attempts)
    MFA_PENDING --> LOCKED : MFA failed 3 times
    ACTIVE --> LOCKED : Password failed 5 times
    LOCKED --> ACTIVE : Auto-unlock after 30 min
    LOCKED --> ACTIVE : Admin unlock
    AUTHENTICATED --> ACTIVE : Logout / session expire
    ACTIVE --> DISABLED : Admin disables account
    DISABLED --> ACTIVE : Admin re-enables
    DISABLED --> [*] : Account deleted
```

### Tech Stack

| Layer | Technology |
|---|---|
| Identity Provider | Azure Active Directory / Okta |
| Protocols | OAuth 2.0, OIDC, SAML 2.0, LDAP/AD |
| Token Format | JWT (RS256 / ES256) |
| MFA | TOTP (RFC 6238), Push (Okta Verify), FIDO2/WebAuthn |
| Network Auth | RADIUS/EAP, TACACS+ |
| Key Management | Azure Key Vault, HSM |
| Session Store | Redis |
| Directory | Active Directory (on-prem) + Azure AD (cloud) |
| Provisioning | SCIM 2.0 |
| Infra | Azure |

### Key Integration Points

- **All downstream applications**: Every app trusts tokens from this system — a key rotation or
  algorithm change requires coordinated rollout
- **Active Directory**: The source of truth for user identity and group membership in most enterprises
- **HSM**: Token signing keys never leave the HSM; any signing operation must go through it
- **RADIUS servers**: Network authentication for VPN, Wi-Fi, and physical access depends on this

---

## 2. Risk Surface Analysis

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| JWT algorithm confusion (e.g. RS256 → HS256 downgrade) | Token Validation | Low | Critical | P1 |
| Token replay — access_token used after logout/revocation | Session Mgmt | Medium | High | P1 |
| MFA bypass via direct /token endpoint call | MFA | Low | Critical | P1 |
| Privilege escalation via group membership manipulation | RBAC | Low | Critical | P1 |
| Refresh token not rotated — theft enables long-lived access | Token Rotation | Low | High | P1 |
| SAML response replayed or manipulated (missing condition checks) | SAML | Low | Critical | P1 |
| Account lockout not enforced — brute force on MFA codes | Brute Force | Medium | High | P1 |
| LDAP injection via username field | Injection | Low | High | P1 |
| Signing key not rotated on compromise (no key rotation process) | Key Mgmt | Low | Critical | P1 |
| SCIM provisioning race condition — user deprovisioned but token still valid | Provisioning | Medium | High | P2 |

### Threat Model Highlights

- **Algorithm confusion attack**: An attacker crafts a JWT with `"alg": "none"` or switches from
  RS256 to HS256 and signs with the public key. Token validation must pin the expected algorithm.
- **SAML signature wrapping**: An attacker wraps a valid signed SAML assertion inside a malicious
  one. Validate the XPath used for signature verification is precise and not susceptible to wrapping.
- **Refresh token theft**: If a refresh token is stolen (e.g., via XSS or compromised client),
  the attacker can obtain new access tokens indefinitely. Token binding and rotation with blacklisting
  are the mitigations — both must be tested.
- **Insider RBAC abuse**: An admin who assigns themselves to a privileged group must trigger an
  alert and require secondary approval. Test that self-assignment is blocked at the API layer.

---

## 3. Test Strategy

### Layers & Ownership

| Layer | Type | Owner | Tooling |
|---|---|---|---|
| Unit | JWT claim validation, PKCE verification, TOTP algorithm | Dev | pytest, JUnit |
| Integration | OAuth flows end-to-end with mock clients | QA / Dev | pytest, custom OAuth client |
| Security | All protocol attack vectors (see below) | Security / QA | Burp Suite, custom scripts, jwt_tool |
| SAML | SAML response validation, signature wrapping, replay | Security / QA | SAMLRaider (Burp plugin), custom scripts |
| RBAC | Scope enforcement, group membership, privilege escalation | QA | Matrix-based permission tests |
| MFA | TOTP window, backup codes, MFA bypass attempts | QA / Security | Custom TOTP client, manual |
| Session | Expiry, revocation, concurrent session limits | QA | pytest, manual |
| Network Auth | RADIUS/EAP handshakes, TACACS+ command auth | QA / Network | FreeRADIUS test client |
| Regression | Full protocol suite after any config or key change | QA | CI-integrated test suite |

### Coverage Targets

- All 12 OAuth 2.0 attack categories from RFC 9700 (OAuth Security BCP) have at least one test case
- All SAML validation conditions tested: NotBefore, NotOnOrAfter, AudienceRestriction, InResponseTo, signature
- MFA bypass via direct token endpoint tested for every grant type
- RBAC matrix: every role × every permission tested for both grant and deny
- Token revocation tested: access_token, refresh_token, and device session independently

---

## 4. Key Test Scenarios

### Functional

**AUTH-01 — Authorization Code + PKCE flow completes correctly**
Given a valid client with PKCE enabled, when the full OAuth 2.0 Authorization Code flow is
completed with a correct `code_verifier`, an `access_token` and `refresh_token` are returned
with the correct scopes and expiry.

**AUTH-02 — PKCE downgrade rejected**
Given a client that sent a `code_challenge` in the /authorize request, when /token is called
without a `code_verifier`, the request is rejected with `invalid_grant`. A client that omits
PKCE entirely must also be rejected if the server requires it.

**AUTH-03 — Refresh token rotation and blacklisting**
Given a valid refresh token RT-1, when it is used to get new tokens, RT-1 is blacklisted and
RT-2 is issued. When RT-1 is submitted again, it returns `401 invalid_grant` — even within
RT-1's original TTL.

**AUTH-04 — MFA cannot be bypassed via direct /token call**
Given a user who has MFA required, when `grant_type=password` is submitted directly to /token
with valid credentials but without MFA, the server must reject with `mfa_required` error.

**AUTH-05 — TOTP window boundary**
Given a TOTP code that is valid at time T, it must be accepted at T-30s and T+30s (one window
either side), but rejected at T-90s or T+90s. Test at exactly the boundary.

**AUTH-06 — Revoked access token rejected by resource server**
Given an access_token that has been revoked (via /revoke endpoint), when it is used against a
resource API, the resource server must reject it with `401` after checking the blacklist.

**AUTH-07 — SAML NotOnOrAfter boundary enforced**
Given a SAML assertion with `NotOnOrAfter` set to a timestamp 1 second in the past, when the
SP validates the assertion, it must reject with an appropriate error. One second in the future
must be accepted.

### Security / Attack Vector Scenarios

**SEC-01 — JWT `alg: none` rejected**
A JWT with `"alg": "none"` and no signature must be rejected by all token validation endpoints.

**SEC-02 — JWT HS256 with public key as secret rejected**
A JWT signed with HS256 using the RS256 public key as the HMAC secret must be rejected.

**SEC-03 — SAML signature wrapping**
A crafted SAML response with a valid signature on a benign assertion wrapped inside a malicious
outer assertion must be rejected — the signature must not validate the outer element.

**SEC-04 — LDAP injection in username**
A login attempt with username `admin)(&(password=*))` must not bypass authentication.
The LDAP query must use parameterised construction, not string concatenation.

**SEC-05 — Account lockout after N failures**
After 5 consecutive failed password attempts, the account must be locked. The 6th attempt
must return `account_locked` even with the correct password. Lockout must be server-side.

### Non-Functional

**PERF-01** — Token endpoint: 500 concurrent /token requests; P99 latency ≤ 200ms; error rate < 0.1%.

**PERF-02** — HSM signing throughput: 1,000 JWT signing operations per second sustained for 60 seconds
without throughput degradation.

**KEY-01** — Key rotation: rotate the signing key pair; all pre-rotation tokens issued before the
rotation are rejected after the old key is removed; post-rotation tokens validate correctly.

---

## 5. Observability & Production Validation

### Key Metrics

| Metric | Healthy Threshold |
|---|---|
| Login success rate | ≥ 98% |
| MFA pass rate | ≥ 96% |
| Token issuance P99 latency | ≤ 200ms |
| Failed login rate | < 2% (spike may indicate brute force) |
| Account lockout rate | < 0.1% (spike may indicate attack) |
| Token revocation blacklist hit rate | < 0.5% (spike may indicate token theft) |
| SAML assertion rejection rate | < 0.1% (spike may indicate replay attack) |

### Alerting Thresholds

- **P1 page**: Any `alg:none` JWT seen in logs; failed login rate > 10% for > 2 minutes (brute force);
  HSM unavailable; signing key not found
- **P2 alert**: MFA pass rate < 90%; account lockout rate > 0.5%; token blacklist miss (revoked token accepted)

### Synthetic Monitoring

A synthetic full OAuth 2.0 Authorization Code + PKCE flow runs every 5 minutes using a dedicated
test client. Token issuance, introspection, refresh, and revocation are all verified. A failure
pages the on-call security engineer immediately.

---

## 6. Lessons & Decisions

**Protocol correctness cannot be inferred — it must be tested against the spec.** The OAuth 2.0
and SAML 2.0 specifications are detailed and have subtle edge cases. The most effective approach
is to build a test suite directly from the spec: enumerate all MUST/MUST NOT requirements and
write a test for each. This surfaced a missing `InResponseTo` check in a SAML implementation
that would have allowed assertion replay.

**MFA enforcement must live at the protocol layer, not the UI.** Multiple implementations enforce
MFA in the front-end flow but not on the token endpoint. Testing by calling the endpoint directly
(bypassing the UI) is essential. Found a `grant_type=password` path that did not check MFA status.

**Token rotation without blacklisting is not revocation.** Issuing a new token does not invalidate
the old one unless the old one is explicitly blacklisted. Test the old token post-rotation to verify
it is actually rejected.

**Key rotation is the highest-risk operation in an IAM system.** It requires coordinated rollout:
announce the new key, allow dual-validation briefly, remove the old key, verify all consumers have
rotated. Automate key rotation testing in a staging environment on a regular schedule.

---

## 7. References

- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)
- [RFC 7519: JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 7636: PKCE for OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc7636)
- [OASIS SAML 2.0 Specification](https://docs.oasis-open.org/security/saml/v2.0/)
- [NIST SP 800-63B: Digital Identity Guidelines — Authentication](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [PortSwigger: JWT Attack Techniques](https://portswigger.net/web-security/jwt)
- [jwt_tool: JWT Testing Tool](https://github.com/ticarpi/jwt_tool)
