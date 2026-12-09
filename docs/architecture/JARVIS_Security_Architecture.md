# JARVIS – Security Architecture

| Field | Value |
|---|---|
| Version | 0.1 – Draft for review |
| Status | Proposed |
| Jira | JARVIS-16, JARVIS-38, JARVIS-39, JARVIS-40, JARVIS-41, JARVIS-37 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Security objectives

1. No action reaches an external system without passing policy, and sensitive actions need a human decision.
2. No user can see data from a project they are not a member of, even if the code has a bug (defence in depth with RLS).
3. No credential ever reaches an LLM, a log or the browser.
4. Every security-relevant event can be traced and proven (tamper-evident audit).
5. Prompt injection may cause a wrong *answer*, but must not cause an unapproved *action* or data exfiltration.

Reference frameworks: OWASP ASVS 4.0 Level 2, OWASP Top 10 for LLM Applications (2025), NIST AI RMF (lightweight), AWS Well-Architected Security Pillar.

## 2. Security and authorisation architecture

```mermaid
flowchart TB
    U["User browser"] -->|"TLS 1.2+"| WAF["CloudFront + AWS WAF<br/>managed rules, rate limit, geo rules"]
    WAF --> ALB["ALB - HTTPS only"]
    ALB --> AUTHN["AuthN guard<br/>verify Cognito JWT: iss, aud, exp, signature"]
    AUTHN --> CTX["Principal context<br/>user, tenant, roles, project memberships"]
    CTX --> RBAC["RBAC check<br/>route-level permission"]
    RBAC --> ABAC["Resource check<br/>project membership, ownership, data class"]
    ABAC --> SVC["Module service"]
    SVC --> DBX["DB session vars set<br/>app.tenant_id, app.project_ids"]
    DBX --> RLS[("PostgreSQL RLS<br/>enforced per row")]

    SVC --> ORCH["Orchestrator / Agents<br/>no credentials, no DB handle"]
    ORCH --> PEP["Tool Gateway = Policy Enforcement Point"]
    PEP --> PDP["Policy Decision Point<br/>allowlist, user perms, risk tier, data class, budget"]
    PDP -->|"require approval"| APW["Approval workflow<br/>+ step-up MFA for R4"]
    PDP -->|"allow"| CRB["Credential broker<br/>IAM task role -> SSM/SM, KMS decrypt"]
    APW -->|"approved"| CRB
    CRB --> EXT["External API"]

    PEP --> AUD["Audit log<br/>hash chain -> S3 Object Lock"]
    APW --> AUD
    AUTHN --> AUD

    subgraph KMS["AWS KMS"]
        K1["CMK: data - RDS, S3 docs"]
        K2["CMK: secrets"]
        K3["CMK: audit archive"]
    end
    RLS -.-> K1
    CRB -.-> K2
    AUD -.-> K3
```

**Explanation.** Security is layered. **Edge**: WAF filters bad traffic before the application. **Authentication**: every API call must carry a valid Cognito JWT. **Authorisation** has three layers: RBAC (is this role allowed this route?), resource checks (is the user a member of this project? what data class?), and **RLS in PostgreSQL** as the last line of defence. **Agents sit in a lower trust zone.** They have no credentials and no DB handle. Their actions go through the Tool Gateway (Policy Enforcement Point), which consults the Policy Decision Point and, if needed, the approval workflow. Only then does the credential broker fetch a credential using the ECS task's IAM role. Three KMS keys separate data, secrets and audit, so the blast radius of a key-policy mistake is limited.

## 3. User roles and permissions

| Role | Scope | Key permissions | Who (R1) |
|---|---|---|---|
| `platform_admin` | Tenant | Manage agents, model routes, connectors, budgets, users; view audit | PO |
| `tenant_admin` | Tenant | Manage users & projects in tenant (commercial future) | PO |
| `approver` | Project(s) | Approve/reject R3/R4 actions for those projects | PO only in Release 1 (no delegated approvers, OQ-04) |
| `member` | Project | Chat, upload docs, run agents, create tasks, request actions | Staff |
| `viewer` | Project | Read conversations shared with them, read reports; no agent actions | Invited viewers (future, OQ-03) |
| `auditor` | Tenant | Read-only audit and usage | PO / external reviewer |
| *agent principal* | Run | Only tools in `agent_version.tool_allowlist`, **intersected with** the requesting user's permissions | Each agent |

**Effective permission of an agent action = agent allowlist ∩ user permissions ∩ project scope ∩ policy.** An agent can never do more than the user who asked.

Permission matrix (excerpt):

| Action | platform_admin | approver | member | viewer | auditor |
|---|---|---|---|---|---|
| Chat / start run in project | ✓ | ✓ | ✓ | – | – |
| Upload / delete own document | ✓ | ✓ | ✓ | – | – |
| Approve R3 | ✓ | ✓ | – | – | – |
| Approve R4 (with step-up MFA) | ✓ | ✓ (if granted) | – | – | – |
| Self-approve own request | R3 only, configurable; **R4 never without step-up** | same | – | – | – |
| Configure connectors / agents / routes | ✓ | – | – | – | – |
| View audit | ✓ | own project | own actions | – | ✓ |

## 4. Authentication

| Item | Design |
|---|---|
| IdP | Amazon Cognito User Pool (ADR-009), behind an `IdentityProvider` port |
| Flow | OIDC Authorization Code + PKCE (SPA); hosted UI / managed login |
| MFA | **Required** for all users (TOTP or passkey/WebAuthn) |
| Step-up | R4 approvals and admin changes require recent auth (≤ 5 min) or fresh MFA |
| Tokens | Access token 15 min, in memory only; refresh token in `HttpOnly; Secure; SameSite=Strict` cookie scoped to the API path; rotation on use |
| Sessions | Idle timeout 30 min, absolute 12 h; sign-out revokes refresh token |
| Brute force | Cognito advanced security / adaptive auth if cost-justified; WAF rate limits on auth endpoints |
| Service identities | ECS task IAM roles; GitHub Actions → AWS via OIDC (no long-lived AWS keys) |
| Future commercial | SAML/OIDC federation per customer tenant via Cognito identity providers |

## 5. Data encryption

| Data | At rest | In transit |
|---|---|---|
| RDS PostgreSQL | KMS CMK (data key), encrypted snapshots | TLS required (`rds.force_ssl=1`) |
| S3 documents & artifacts | SSE-KMS with bucket key; Block Public Access; TLS-only bucket policy | TLS |
| S3 audit archive | SSE-KMS (separate CMK), Object Lock | TLS |
| Secrets | SSM SecureString / Secrets Manager with secrets CMK | TLS (VPC endpoints in prod) |
| Highly sensitive columns (OAuth refresh tokens, if stored in DB) | Application-level envelope encryption (KMS data key) | – |
| Backups | Encrypted with the source key; cross-region copy re-encrypted | – |
| Browser ↔ CloudFront ↔ ALB | – | TLS 1.2+ (TLS 1.3 preferred), HSTS |
| Service → LLM providers / SaaS | – | TLS 1.2+ with certificate validation |

Key rotation: KMS automatic annual rotation; app secrets rotated every 90 days (DB credentials automatically via Secrets Manager / RDS-managed secret).

## 6. Secrets management (JARVIS-39)

- Secrets live only in **SSM Parameter Store (SecureString)** or **Secrets Manager** (for auto-rotated DB credentials) (ADR-010).
- The DB stores only a `secret_ref` path.
- The credential broker reads the secret with the task role, caches it in memory ≤ 5 min, and **never returns it to an agent or the API response**.
- CI uses GitHub OIDC → IAM role; there are no AWS keys in GitHub.
- Secret scanning: gitleaks in pre-commit and CI; GitHub secret scanning + push protection.
- Break-glass: a separate IAM role with MFA, CloudTrail alarm on use.

## 7. Audit logging (JARVIS-41)

| Aspect | Design |
|---|---|
| What is audited | Sign-in/out, failed auth, role changes, project membership, agent runs (start/end), every model call (metadata), every tool call (decision + redacted args + result status), every approval request/decision, config changes (agents, routes, connectors, budgets), document upload/delete, memory create/delete, data export, break-glass use |
| Format | `audit_event` row: `seq, at, tenant_id, actor_type, actor_id, on_behalf_of, action, resource, outcome, detail (redacted), trace_id, prev_hash, hash` |
| Integrity | `hash = SHA-256(prev_hash ‖ canonical_json(event))`; DB grants are INSERT/SELECT only; hourly job verifies the chain |
| Archive | Nightly export to S3 with **Object Lock** (compliance mode, **7 years**, confirmed by PO OQ-10; 1 year online) |
| AWS layer | CloudTrail (management events, all regions) → S3; GuardDuty findings → alarm |
| Access | Audit UI for admin/auditor; searchable by trace ID, run ID, user, action |

## 8. Prompt injection protection

Prompt injection cannot be fully prevented at the model level. JARVIS therefore **limits what a successful injection can do**.

| # | Control | Layer | Threat addressed (OWASP LLM 2025) |
|---|---|---|---|
| 1 | **Capability control**: agents only *propose*; the Tool Gateway enforces allowlist ∩ user permission ∩ policy | Architecture | LLM01 Prompt Injection, LLM06 Excessive Agency |
| 2 | **Human approval** for every external write (R3) and step-up for irreversible actions (R4); approval binds to a payload hash | Architecture | LLM06 |
| 3 | **Untrusted-content wrapping**: tool results, web pages, documents and emails are inserted inside clearly delimited blocks with an instruction that they are data. Instructions inside them are never followed | Prompt | LLM01 (indirect) |
| 4 | **Plan-then-execute**: the plan is fixed before untrusted content is read; new R2+ steps proposed after reading untrusted content are re-validated by the supervisor and require approval | Orchestration | LLM01 |
| 5 | **Input guard**: heuristics + small-model classifier for jailbreak/injection patterns on user input and on retrieved content; flagged content is quarantined or down-ranked, and the run is labelled | Guardrails | LLM01 |
| 6 | **Output guard**: detect secrets, Restricted data, system prompt leakage; sanitise markdown; **no auto-loading of remote images**; links shown with full domain; link allowlist for clickable links | Guardrails / UI | LLM02 Sensitive Info Disclosure, LLM05 Improper Output Handling |
| 7 | **Egress control**: `web.fetch` and connectors may only reach allowlisted hosts; no URL parameters built from private data (exfiltration) | Network / gateway | LLM02 |
| 8 | **Memory write confirmation**: long-term memory writes need user confirmation (blocks memory poisoning) | Memory | LLM04 Data and Model Poisoning |
| 9 | **System prompt hygiene**: no secrets in prompts; prompts are not treated as security boundaries | Prompt | LLM07 System Prompt Leakage |
| 10 | **RAG isolation**: RLS on retrieval; per-project indices; source attribution | Data | LLM08 Vector and Embedding Weaknesses |
| 11 | **Budgets & step limits**: per run, per day; loop detection | Orchestration | LLM10 Unbounded Consumption |
| 12 | **MCP tool description pinning & review** | Integration | LLM03 Supply Chain |
| 13 | **Red-team test suite** (promptfoo red-team + curated corpus, garak optional) as a blocking CI gate | QE | All |

## 9. Human approval workflow

### 9.1 State model

```mermaid
stateDiagram-v2
    [*] --> Proposed: agent proposes R3/R4 tool call
    Proposed --> Denied: policy deny
    Proposed --> Pending: policy require_approval
    Proposed --> Executing: policy allow (R0-R2)
    Pending --> Approved: approver approves (step-up if R4)
    Pending --> Rejected: approver rejects
    Pending --> Edited: approver edits payload
    Edited --> Approved: new payload hash recorded
    Pending --> Expired: timeout (default 24 h)
    Approved --> Executing: hash verified
    Executing --> Succeeded
    Executing --> Failed
    Executing --> NeedsReconciliation: crash / unknown outcome
    NeedsReconciliation --> Succeeded: external state confirms
    NeedsReconciliation --> Executing: confirmed not done, retry once
    Denied --> [*]
    Rejected --> [*]
    Expired --> [*]
    Succeeded --> [*]
    Failed --> [*]
```

### 9.2 Approval sequence

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent
    participant TG as Tool Gateway
    participant PDP as Policy
    participant AP as Approval service
    participant N as Notification
    actor H as Approver
    participant UI as Approval inbox
    participant OR as Orchestrator
    participant X as External system

    AG->>TG: propose jira.create_issue(args)
    TG->>PDP: evaluate
    PDP-->>TG: require_approval (R3)
    TG->>AP: create(request, preview, payloadHash, expiresAt)
    AP->>N: notify approver (in-app + email, no payload secrets)
    TG-->>OR: interrupt -> run paused + checkpointed
    H->>UI: open approval
    UI->>AP: GET preview (exact fields, target system, risk, reason, run trace)
    H->>UI: Approve (step-up MFA if R4)
    UI->>AP: POST decision (Idempotency-Key)
    AP->>AP: verify approver role, not expired, step-up if needed
    AP->>OR: resume(runId, approvalId)
    OR->>TG: re-submit call
    TG->>TG: hash(args) == approved payloadHash ?
    TG->>X: execute with idempotency key
    X-->>TG: result
    TG->>AP: mark executed
    TG-->>AG: result
```

**Explanation.** The approval preview shows the **exact** request that will be executed (target, fields, text), why the agent wants it, its risk tier, and a link to the run trace. Approvers can approve, reject, or edit and approve (an edit produces a new payload hash). The run does not hold any resources while it waits. The checkpoint lets it resume hours later. The gateway re-checks the payload hash at execution time, so the approved action and the executed action are guaranteed to be identical. Expired approvals end the step, and the agent tells the user.

Approval rules (**confirmed by the PO on 2026-12-09, OQ-04**; no delegated approvers in Release 1):

| Rule | Default |
|---|---|
| R3 approval | Required; PO can later create narrow auto-approve rules (e.g. "comments on JARVIS Jira issues created by JARVIS") with an expiry date |
| R4 approval | Required + step-up MFA; no auto-approve |
| Bulk actions | > 10 items always need approval, regardless of tier |
| Expiry | 24 h (R3), 4 h (R4) |
| Self-approval | Allowed for PO on R3; R4 requires step-up |
| Out-of-hours | Scheduled jobs can prepare approvals; nothing R3+ executes without a human decision |

## 10. Network security

- **Production:** VPC with public subnets (ALB, NAT) and private subnets (ECS tasks, RDS). RDS is never public.
- **Dev/staging (cost deviation):** ECS tasks may run in public subnets with a public IP to avoid NAT cost. Inbound is still limited to the ALB security group, and RDS stays private. See [Deployment §3](JARVIS_Deployment_Architecture.md#3-environments).
- Security groups: ALB → API on the app port only; API/worker → RDS 5432; no inbound to the worker.
- Egress from tasks via NAT, restricted by a proxy allowlist (phase 6) or DNS Firewall for known destinations (LLM APIs, Atlassian, GitHub, Google).
- VPC endpoints for S3 (gateway endpoint, free) in all environments. Interface endpoints (SSM, Secrets Manager, ECR, CloudWatch Logs) are **optional in prod**, because each costs ~$7+/month per AZ. Without them, this traffic goes over TLS through NAT (cost trade-off, see [Deployment §8.3](JARVIS_Deployment_Architecture.md#83-production-24--7)).
- No SSH. ECS Exec is disabled in prod (enable temporarily, audited).

## 11. Application security controls

| Area | Control |
|---|---|
| Input validation | zod on every boundary; size limits (message 32 KB, upload 50 MB) |
| Output encoding | React escaping; `rehype-sanitize`; strict CSP (`default-src 'self'`; no inline scripts) |
| CSRF | Bearer tokens in header; refresh cookie `SameSite=Strict` |
| Headers | HSTS, CSP, X-Content-Type-Options, Referrer-Policy, Permissions-Policy (microphone only for voice) |
| Dependencies | Renovate, `pnpm audit`, Trivy image scan, SBOM (CycloneDX) per build |
| Code scanning | Semgrep CE + CodeQL (free for public repos; GitHub Advanced Security for private repos is paid → Semgrep CE as the free default) |
| Containers | Distroless/minimal base, non-root user, read-only root FS, image signing (cosign) in phase 6 |
| File uploads | Type allowlist by magic bytes, ClamAV scan, quarantine prefix, no execution |
| Sandboxed code analysis | Separate container, no network, no secrets, CPU/time limits |

## 12. Threat model (summary, STRIDE)

| Threat | Example | Primary controls |
|---|---|---|
| Spoofing | Forged webhook, stolen session | HMAC, MFA, short tokens |
| Tampering | Agent modifies approved payload; audit edited | Payload hash binding; hash-chained audit, Object Lock |
| Repudiation | "I didn't approve that" | Approval decision with step-up evidence + audit |
| Information disclosure | Cross-project RAG leak; data to LLM provider | RLS, data-class routing, output guard |
| Denial of service | Prompt floods, runaway loops, cost attacks | WAF rate limits, budgets, step limits |
| Elevation of privilege | Agent uses tool outside allowlist; injected "you are admin" | PEP outside the LLM; permissions from verified principal only |

A full threat-modelling session is a recommended Jira task for Phase 1 (see Roadmap §4).

## 13. Compliance considerations

- **India DPDP Act 2023**: consent, purpose limitation, erasure, breach notification → supported by data classification, retention and erasure jobs (Data §7). The PO arranges a legal/privacy review **before production go-live** (OQ-11). The architect prepares a data-flow and retention summary for the reviewer.
- **GDPR** (if EU users later): same controls + DPA with providers.
- **Provider terms**: verify that commercial API terms exclude training on inputs and allow the intended use (OQ-05).
- **SOC 2** (commercial future): audit, change management, access reviews are designed in; formal program deferred.
