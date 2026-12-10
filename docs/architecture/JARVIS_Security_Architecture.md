# JARVIS – Security Architecture

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-01, R3-02, R3-09); 0.4 – Round 2 review remediation (R2-02, R2-03, R2-06, R2-10); Round 1: F-03, F-04, F-09, F-14, gaps 2, 3 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply |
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
    U["User browser"] -->|"TLS 1.2+"| WAF["CloudFront + AWS WAF<br/>WAF: required in target production;<br/>lean pilot only if PC-01 / OQ-19 is approved"]
    WAF -->|"VPC origin, private"| ALB["Internal ALB - HTTPS only<br/>not reachable from the internet"]
    ALB --> AUTHN["AuthN guard<br/>verify Cognito JWT: iss, aud, exp, signature"]
    AUTHN --> CTX["Principal context<br/>user, tenant, roles, project memberships"]
    CTX --> RBAC["RBAC check<br/>route-level permission"]
    RBAC --> ABAC["Resource check<br/>project membership, ownership, data class"]
    ABAC --> SVC["Module service"]
    SVC --> DBX["DB session vars set<br/>app.tenant_id, app.project_ids"]
    DBX --> RLS[("PostgreSQL RLS<br/>enforced per row")]

    SVC --> ORCH["Orchestrator / Agents<br/>no credentials, no DB handle"]
    ORCH --> PEP["Tool Gateway = Policy Enforcement Point"]
    PEP --> PDP["Policy Decision Point<br/>allowlist, user perms, risk tier, data class,<br/>taint, budget - re-checked at execution"]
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

**Explanation.** Security is layered. **Edge**: the ALB is **internal**, so CloudFront cannot be bypassed (§10). In the target production design, WAF filters bad traffic before the application. In the lean pilot, WAF is present only if the PO approves PC-01 (OQ-19); otherwise the compensating controls in §10.2 apply. **Authentication**: every API call must carry a valid Cognito JWT. **Authorisation** has three layers: RBAC (is this role allowed this route?), resource checks (is the user a member of this project? what data class?), and **RLS in PostgreSQL** as the last line of defence. **Agents sit in a lower trust zone.** They have no credentials and no DB handle. Their actions go through the Tool Gateway (Policy Enforcement Point), which consults the Policy Decision Point and, if needed, the approval workflow. Only then does the credential broker fetch a credential using the ECS task's IAM role. Three KMS keys separate data, secrets and audit, so the blast radius of a key-policy mistake is limited.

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
| Brute force | Cognito advanced security / adaptive auth if cost-justified; application rate limits on auth endpoints; WAF rate-based rules where WAF is enabled (§10.2) |
| Service identities | ECS task IAM roles; GitHub Actions → AWS via OIDC (no long-lived AWS keys) |
| Future commercial | SAML/OIDC federation per customer tenant via Cognito identity providers |

## 5. Data encryption

| Data | At rest | In transit |
|---|---|---|
| RDS PostgreSQL | KMS CMK (data key), encrypted snapshots | TLS required (`rds.force_ssl=1`) |
| S3 documents & artifacts | SSE-KMS with bucket key; Block Public Access; TLS-only bucket policy | TLS |
| S3 audit archive | SSE-KMS (separate CMK), Object Lock | TLS |
| Secrets | SSM SecureString / Secrets Manager with secrets CMK | TLS (VPC endpoints in prod) |
| Per-user OAuth refresh tokens (`oauth_credential`) | Application-level envelope encryption with a data key from the secrets CMK; encryption context `{tenant_id, user_id, connection_id}` ([Data §10](JARVIS_Data_Architecture.md#10-per-user-oauth-credentials-f-14)) | – |
| OpenTofu state | S3 SSE-KMS **plus** OpenTofu client-side state encryption (KMS key provider) | TLS |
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
- **Per-user OAuth credentials** (Google) are stored envelope-encrypted in the `oauth_credential` table, not as one SSM parameter per user. This is a **scope clarification of ADR-010**, which covers platform and provider secrets; it is recorded as ADR-018 (Proposed, OQ-22). Full lifecycle: [Integration §4.3.1](JARVIS_Integration_Architecture.md#431-google-oauth-credential-lifecycle-f-14).
- **Tokens never appear in logs or prompts:** pino redaction paths for `authorization`, `token`, `refresh_token`, `code`, `client_secret`; the output guard and log-content tests scan for token patterns; tool results never include credentials.

### 6.1 Infrastructure-as-Code state (review gap 3)

| Control | Design |
|---|---|
| Backend | S3 bucket per environment account, versioned, Block Public Access, SSE-KMS with a dedicated state CMK; state locking with S3 lock files (OpenTofu ≥ 1.10) or a DynamoDB table |
| Encryption | **OpenTofu client-side state and plan encryption** (AWS KMS key provider), so the state is encrypted before it reaches S3 |
| Access | Only the CI deployment role of that environment (GitHub OIDC) and the break-glass role; humans have no routine read access; CloudTrail data events on the state bucket |
| Secrets not in state | RDS master password managed by RDS in Secrets Manager (`manage_master_user_password`); provider API keys and OAuth client secrets are written to SSM **outside OpenTofu** (runbook) or through write-only/ephemeral attributes where the provider supports them; no `random_password` outputs. A CI check scans `tofu show -json` output for secret patterns |
| Plans | Plan files are encrypted and expire with the CI run; PR comments show a summary without sensitive values |

## 7. Audit logging (JARVIS-41)

| Aspect | Design |
|---|---|
| What is audited | Sign-in/out, failed auth, role changes, project membership, agent runs (start/end), every model call (metadata), every tool call (decision + redacted args + result status), every approval request/decision, config changes (agents, routes, connectors, budgets), document upload/delete, memory create/delete, data export, break-glass use |
| What is never audited | Message text, prompts, document or e-mail content, argument values, credentials (content-minimised, [Data §7.1](JARVIS_Data_Architecture.md#71-audit-retention-pseudonymisation-and-re-identification-f-09-r2-06)) |
| Format | `audit_event` row: `seq, at, tenant_id, actor_type, actor_pseudonym, on_behalf_of_pseudonym, action, resource, outcome, detail (redacted, no values), args_hash (keyed HMAC, key destroyed after the online year), trace_id, prev_hash, hash`. Pseudonymised, **not anonymous**: see the identifier inventory in [Data §7.1](JARVIS_Data_Architecture.md#71-audit-retention-pseudonymisation-and-re-identification-f-09-r2-06) |
| Integrity | `hash = SHA-256(prev_hash ‖ canonical_json(event))`; DB grants are INSERT/SELECT only; hourly job verifies the chain |
| Protection against privileged tampering (review gap 2) | A DB superuser could rewrite the whole chain. Therefore: (1) every hour, the latest `seq` and `hash` are **signed with an asymmetric KMS key** (sign-only, key in the `jarvis-security` account) and written as a checkpoint to an **Object Lock bucket in the `jarvis-security` account**; (2) the nightly export goes to the same account, which production administrators cannot modify; (3) the verify job compares the DB chain with the signed checkpoints and alarms on any difference |
| Archive | Nightly export to S3 with **Object Lock** (compliance mode, **7 years**, confirmed by PO OQ-10; 1 year online) in the `jarvis-security` account |
| AWS layer | CloudTrail (management events, all regions) → S3; GuardDuty findings → alarm |
| Access | Audit UI for admin/auditor; searchable by trace ID, run ID, user, action |

## 8. Prompt injection protection

Prompt injection cannot be fully prevented at the model level. JARVIS therefore **limits what a successful injection can do**.

| # | Control | Layer | Threat addressed (OWASP LLM 2025) |
|---|---|---|---|
| 1 | **Capability control**: agents only *propose*; the Tool Gateway enforces allowlist ∩ user permission ∩ policy | Architecture | LLM01 Prompt Injection, LLM06 Excessive Agency |
| 2 | **Human approval** for every external write (R3) and step-up for irreversible actions (R4); approval binds to user, scope, connector, action, target and payload (§9.3) and is re-validated at execution | Architecture | LLM06 |
| 3 | **Untrusted-content wrapping**: tool results, web pages, documents and emails are inserted inside clearly delimited blocks with an instruction that they are data. Instructions inside them are never followed | Prompt | LLM01 (indirect) |
| 4 | **Plan-then-execute + taint tracking**: the plan is fixed before untrusted content is read. Once untrusted content has entered a run, the run is **tainted**: new steps are re-validated by the supervisor, and R2 writes derived from that content need explicit user confirmation (§9.4) | Orchestration | LLM01 |
| 5 | **Input guard**: heuristics + small-model classifier for jailbreak/injection patterns on user input and on retrieved content; flagged content is quarantined or down-ranked, and the run is labelled | Guardrails | LLM01 |
| 6 | **Output guard**: detect secrets, Restricted data (group D detectors, [Data §2.2](JARVIS_Data_Architecture.md#22-restricted-data-what-is-guaranteed-and-what-is-measured-r2-02)), system prompt leakage; sanitise markdown; **no auto-loading of remote images**; links shown with full domain; link allowlist for clickable links | Guardrails / UI | LLM02 Sensitive Info Disclosure, LLM05 Improper Output Handling |
| 7 | **Egress control**: connectors may only reach allowlisted hosts; JARVIS's own `web.fetch` applies SSRF rules; **provider-hosted** web search/fetch is disabled in runs whose context holds Confidential data; no URL parameters built from private data (exfiltration). See [Integration §4.4](JARVIS_Integration_Architecture.md#44-web-search-and-fetch-research) | Network / gateway | LLM02 |
| 8 | **Memory write confirmation**: long-term memory writes need user confirmation (blocks memory poisoning) | Memory | LLM04 Data and Model Poisoning |
| 9 | **System prompt hygiene**: no secrets in prompts; prompts are not treated as security boundaries | Prompt | LLM07 System Prompt Leakage |
| 10 | **RAG isolation**: RLS on retrieval; per-project indices; source attribution | Data | LLM08 Vector and Embedding Weaknesses |
| 11 | **Budgets & step limits**: per run, per day; loop detection | Orchestration | LLM10 Unbounded Consumption |
| 12 | **MCP tool description pinning & review** | Integration | LLM03 Supply Chain |
| 13 | **Red-team test suite** (promptfoo red-team + curated corpus, garak optional) as a blocking CI gate | QE | All |
| 14 | **Risk can only go up**: the effective risk tier is computed by the policy engine from the registered tool, its arguments and the run's taint state. Agent-supplied fields can never lower it; unknown tools are denied | Policy | LLM06 |
| 15 | **Sanitisation cannot be bypassed** (R2-02, R3-01): the Model Gateway's **text model contract** accepts only sanitised content, provider SDKs are importable only inside the gateway module, and the gateway re-scans every assembled request with the deterministic detectors and blocks on a hit. The data class can only go up. Raw audio uses the separate transcription contract, is not sanitised and is disabled for Release 1 (§11.1). Details and the guaranteed/measured split: [Data §2.2](JARVIS_Data_Architecture.md#22-restricted-data-what-is-guaranteed-and-what-is-measured-r2-02) | Gateway | LLM02 |

## 9. Human approval workflow

### 9.1 State model

```mermaid
stateDiagram-v2
    [*] --> Proposed: agent proposes R3/R4 tool call
    Proposed --> Denied: policy deny
    Proposed --> Pending: policy require_approval
    Proposed --> Executing: policy allow (R0-R1, untainted R2)
    Proposed --> Revalidating: tainted R2 confirmed by user
    Pending --> Approved: approver approves (step-up if R4)
    Pending --> Rejected: approver rejects
    Pending --> Edited: approver edits payload
    Edited --> Approved: new binding hash recorded
    Pending --> Expired: timeout (default 24 h)
    Approved --> Revalidating: resume requested
    Revalidating --> Executing: binding hash, authZ, policy, scope, budget OK
    Revalidating --> Denied: any check fails
    Executing --> Consumed: approval single-use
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
    Consumed --> [*]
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
    TG->>AP: create(request, preview, bindingHash, expiresAt)
    AP->>N: notify approver (in-app + email, no payload secrets)
    TG-->>OR: interrupt -> run paused + checkpointed
    H->>UI: open approval
    UI->>AP: GET preview (exact fields, target system, risk, reason, run trace)
    H->>UI: Approve (step-up MFA if R4)
    UI->>AP: POST decision (Idempotency-Key)
    AP->>AP: verify approver role, not expired, step-up if needed
    AP->>OR: resume(runId, approvalId)
    OR->>TG: re-submit call
    TG->>TG: binding hash == approved hash ?
    TG->>PDP: re-evaluate now (authZ, allowlist, scope, kill switch, budget, policy version)
    PDP-->>TG: allow
    TG->>AP: consume approval (single use)
    TG->>X: execute with idempotency key
    X-->>TG: result
    TG->>AP: mark executed
    TG-->>AG: result
```

**Explanation.** The approval preview shows the **exact** request that will be executed (target, fields, text), why the agent wants it, its risk tier, and a link to the run trace. Approvers can approve, reject, or edit and approve (an edit produces a new binding hash). The run does not hold any resources while it waits. The checkpoint lets it resume hours later. At execution time the gateway re-checks the binding hash **and** re-runs the full policy evaluation (§9.3), so the approved action and the executed action are identical and still permitted. Each approval can be used once. Expired approvals end the step, and the agent tells the user.

Approval rules (**confirmed by the PO on 2026-12-09, OQ-04**; no delegated approvers in Release 1):

| Rule | Default |
|---|---|
| R3 approval | Required; PO can later create narrow auto-approve rules (e.g. "comments on JARVIS Jira issues created by JARVIS") with an expiry date |
| R4 approval | Required + step-up MFA; no auto-approve |
| Bulk actions | > 10 items always need approval, regardless of tier |
| Expiry | 24 h (R3), 4 h (R4) |
| Self-approval | Allowed for PO on R3; R4 requires step-up |
| Out-of-hours | Scheduled jobs can prepare approvals; nothing R3+ executes without a human decision |
| Tainted R2 | R2 writes derived from untrusted content need the requesting user's confirmation (§9.4) |
| Gmail drafts | Drafts are kept inside JARVIS (R2). Pushing a draft into Gmail (R3) and sending (R4) are outside the approved read-only scope (OQ-08) and are **not registered unless the PO approves OQ-23** (§9.4) |

### 9.3 Approval binding and execution-time revalidation (F-03)

**Binding.** An approval is bound to one exact action. The Tool Gateway computes:

```text
binding_hash = SHA-256( canonical_json({
  tenantId, projectId, requesterUserId, runId, stepId,
  toolName, toolVersion, connector, connectionId,
  action, target,            // e.g. Jira project key, repo, recipient list
  args,                      // canonical JSON, after schema validation
  effectiveRiskTier, policyVersion
}) )
```

The approver's identity is recorded in `approval_decision` (not in the hash). An edit by the approver produces a new canonical payload and a new hash. Approvals are **single-use**: on execution the status becomes `consumed`, and the idempotency key (`runId:stepId:toolCallIndex`) prevents a second execution.

**Revalidation at execution time.** An approval can be hours old, so the gateway checks everything again when the run resumes:

| Check at execution | Fails when |
|---|---|
| Binding hash | Any bound field differs from the approved request |
| Approval state | Not `approved`, expired, already consumed, or the approver lacked the role at decision time |
| Requester authorisation | The requester has lost project membership or the permission |
| Agent allowlist | The agent version was retired or the tool was removed from its allowlist |
| Tool registry | Tool disabled, version changed, or MCP description hash changed |
| Scope | Target outside the project's linked Jira projects / repositories / recipients |
| Policy | The current policy version would now deny or require a higher tier |
| Kill switch | Agent, tool, connector or all external writes disabled |
| Budget / rate | Run, daily or monthly budget or the tool's rate limit exceeded |

If any check fails, the call is denied, the approval is marked accordingly, and the user is told why.

**Risk classification cannot be lowered by an agent.** The effective tier is `max(registered tool tier, argument-based tier, taint escalation)`, computed by the policy engine. Examples of argument-based escalation: more than 10 items (bulk) → approval regardless of tier; recipients outside the tenant's domains → R4; a Jira project or repository outside the project scope → deny. Agents supply only the tool name and arguments; any risk field in their output is ignored.

### 9.4 Untrusted content, reversible internal writes and external drafts (F-03)

A run becomes **tainted** as soon as content from an untrusted source enters its context: documents, retrieved chunks, web pages, e-mails, Jira/GitHub text, connector results, MCP results. `agent_run.tainted` and `tool_call.tainted` record this.

| Kind of action | Examples | Tier | Control when the run is **not** tainted | Control when the run **is** tainted |
|---|---|---|---|---|
| Internal read | `docs.search`, `memory.recall` | R0 | Allow, audit | Allow, audit |
| External read | `jira.search`, `mail.read`, `web.search` | R1 | Allow, rate-limit, audit | Allow; provider-hosted web search/fetch disabled if Confidential data is in context (Integration §4.4) |
| Reversible internal write (only inside JARVIS) | `tasks.create`, `kb.add_note`, `mail.draft` (draft stored in JARVIS) | R2 | Allow, audit, visible and undoable by the user | **Explicit confirmation by the requesting user** (inline card showing the exact content; no step-up) |
| Memory write | `memory.propose` | R2 | Always confirmed by the user (Data §4) | Always confirmed by the user |
| Self-notification | `notify.self` | R2 | Allow | Allow (in-app only, no links rendered) |
| External reversible mutation | `mail.create_gmail_draft`, `jira.create_issue`, `jira.comment`, `github.comment` | R3 | Approval (PO may self-approve, OQ-04) | Approval; preview highlights content that came from untrusted sources |
| External irreversible / reaches other people | `mail.send`, `customer.message`, `social.post` | R4 | Approval + step-up MFA | Approval + step-up MFA |

**E-mail drafts.** A draft created *inside Gmail* is an external mutation: it syncs to the user's devices and can be sent with one click. JARVIS therefore keeps drafts inside JARVIS (`mail.draft`, R2). Pushing a draft into Gmail (`mail.create_gmail_draft`) is R3 and needs approval. Sending (`mail.send`) is R4. **Both are write operations outside the read-only scope approved in OQ-08. Neither is registered unless the PO approves OQ-23** ([Integration §4.3](JARVIS_Integration_Architecture.md#43-google-workspace-executive--business-ops-confirmed-in-scope-oq-08)).

The complete per-tool catalogue is in [Agent §7.4](JARVIS_Agent_Architecture.md#74-tool-risk-catalogue-f-08).

## 10. Network security

### 10.1 Public ingress and origin protection (F-04)

**Problem found in review:** an internet-facing ALB can be called directly, bypassing CloudFront and AWS WAF.

**Design (ADR-016, approved by the PO 2026-12-10):**

1. **Preferred: CloudFront VPC origin.** The ALB is **internal** (private subnets, no public IP). CloudFront reaches it through a CloudFront VPC origin, so there is no public endpoint to bypass. The ALB security group allows only the CloudFront VPC-origin service. *Technical validation required:* confirm VPC-origin support for ALB in `ap-south-1` and with SSE streaming before Phase 1 (V-03).
2. **Fallback, if VPC origins cannot be used:** an internet-facing ALB whose security group allows only the AWS-managed **CloudFront origin-facing prefix list**, **plus** a secret origin-verification header (`X-Origin-Verify`). CloudFront adds the header; an ALB listener rule returns 403 without it. The value is stored in Secrets Manager and rotated every 90 days with a dual-value overlap. The prefix list alone is not enough, because any CloudFront distribution shares it.
3. The ALB listener is HTTPS only (ACM certificate); `/healthz` and `/readyz` are not routed through CloudFront.

### 10.2 Restricted pilot versus production exposure

This table separates the **proposed lean-pilot design**, which is still subject to PO decision OQ-19, from the **target production design**. PC-01 is a proposal, not an approved decision. Until the PO decides, the pilot column shows both possibilities.

| Control | Restricted pilot (lean go-live, OQ-15) | Production (unrestricted internet use) |
|---|---|---|
| Who can reach it | PO + up to 10 invited staff (OQ-16); invitation-only Cognito pool, MFA required; no public sign-up | Same, plus any future users |
| Origin protection (§10.1) | **Required** | **Required** |
| AWS WAF | **Proposed change PC-01 (OQ-19):** a minimal web ACL (AWS managed common rule set, IP reputation list, rate-based rule on `/api/*` and auth endpoints), ≈ $9–11/month. If the PO keeps "no WAF", the pilot must stay restricted: CloudFront geo-restriction to India, Cognito invitation-only, application rate limits, and WAF before any wider exposure | **Mandatory** (managed common + known-bad-inputs + IP reputation + rate-based rules; bot control optional) |
| TLS, HSTS, security headers | Required | Required |
| Monitoring | CloudFront/ALB access logs (sampled), auth failure alarms; WAF logs only if PC-01 is approved | Same + WAF logs and alarms |
| Exit criteria to production | Not applicable | WAF on, origin protection verified by a test that calls the ALB directly and expects failure, ZAP full scan clean |

### 10.3 VPC and egress

- **Production:** VPC with public subnets (NAT, and the ALB only in the fallback option) and private subnets (ECS tasks, internal ALB, RDS). RDS is never public.
- **Dev/staging (cost deviation):** ECS tasks may run in public subnets with a public IP to avoid NAT cost. Inbound is still limited to the ALB security group, RDS stays private, and the staging ALB is protected in the same way as in §10.1. See [Deployment §3](JARVIS_Deployment_Architecture.md#3-environments).
- Security groups: ALB → API on the app port only; API/worker → RDS 5432; no inbound to the worker; ingestion sandbox egress only to the S3 gateway endpoint ([Data §5.1](JARVIS_Data_Architecture.md#51-ingestion-sandbox-and-resource-limits-f-12)).
- Egress from tasks via NAT, restricted by a proxy allowlist (Phase 6) or DNS Firewall for known destinations (LLM APIs, Atlassian, GitHub, Google).
- VPC endpoints for S3 (gateway endpoint, free) in all environments. Interface endpoints (SSM, Secrets Manager, ECR, CloudWatch Logs) are **optional in prod**, because each costs about $9.5/month per AZ in `ap-south-1`. Without them, this traffic goes over TLS through NAT (cost trade-off, see [Deployment §8.3](JARVIS_Deployment_Architecture.md#83-production-24--7)).
- No SSH. ECS Exec is disabled in prod (enabled temporarily only, audited).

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

### 11.1 Voice input privacy (R2-03)

**Status: Azure AI Speech is **planned but disabled for Release 1** (feature flag off) pending the PO decision OQ-25 and validation V-14.** Voice input is the one path where content reaches an external provider **before** the text sanitiser can run: raw audio cannot be redacted, and this design does not claim that it is sanitised before transmission. It therefore uses a separate speech transcription contract (Data §2.2, item 5) and is handled as a separate, explicitly consented path. The full flow is in [Integration §4.6](JARVIS_Integration_Architecture.md#46-speech-voice-input).

| Control | Design |
|---|---|
| Classification | Voice **audio** is classed **Confidential by default** and cannot be sanitised. The **transcript** is ordinary user text and goes through the normal sanitisation pipeline ([Data §2.1–§2.2](JARVIS_Data_Architecture.md#21-ingress-sanitisation-classify-and-redact-before-storage-or-model-use-f-01)) |
| Provider approval | OQ-12 approved Azure AI Speech as the voice provider. OQ-05 approved Confidential data only for Anthropic and OpenAI. Sending Confidential audio to Azure therefore needs PO decision **OQ-25** after a terms review (S-05 extended to Azure). **Until then, and until V-14 has passed, voice input stays disabled for Release 1.** Any later enablement is a recorded PO decision |
| Consent and disclosure | Off by default for each user. Before first use, the user sees a notice: audio is processed by Microsoft Azure in India, JARVIS does not store audio, and passwords, card numbers, ID numbers or health details must not be spoken. Consent is recorded (notice version and time) as a user setting plus an audit event, and can be withdrawn at any time. Each recording shows a visible indicator |
| Restricted data | Not supported in voice in Release 1. The notice warns the user. Group D values in the transcript are redacted before the transcript is used, and the user sees the redaction. Restricted data the user speaks anyway does reach the speech provider: this is a **residual risk** (R-24), reduced by the disclosure, the provider terms and the no-logging configuration |
| Storage | Audio is **never stored** by JARVIS: no database, S3, disk or logs. It is relayed in memory and the buffer is discarded when the transcript returns or the request fails |
| Encryption | TLS from browser → CloudFront → internal ALB → API → Azure. No data at rest, because nothing is stored. The Azure key is in SSM (ADR-010) and readable only by the speech adapter's task role |
| Access | Only the authenticated user's own session can stream audio. Microphone permission is requested by the browser and limited by `Permissions-Policy: microphone=(self)` |
| Provider configuration | Azure Speech resource in an India region (Central India, subject to V-14). Audio and transcript logging **off**; no custom-model training with JARVIS data; no data sharing for service improvement where the service offers a setting. The provider's retention and processing terms are confirmed in V-14 and the terms review; they are **not assumed** here |
| Audit | `voice.consent_granted`, `voice.consent_withdrawn`, `voice.transcribed` (duration, language, outcome, error code). Never audio or transcript text |

## 12. Threat model (summary, STRIDE)

| Threat | Example | Primary controls |
|---|---|---|
| Spoofing | Forged webhook, stolen session, direct calls to the load balancer | HMAC, MFA, short tokens, internal ALB behind CloudFront (§10) |
| Tampering | Agent modifies approved payload; audit edited, including by a privileged DB user | Binding hash + execution-time revalidation; hash-chained audit, KMS-signed checkpoints and Object Lock in a separate account |
| Repudiation | "I didn't approve that" | Approval decision with step-up evidence + audit |
| Information disclosure | Cross-project RAG leak; data to LLM provider | RLS, data-class routing, output guard |
| Denial of service | Prompt floods, runaway loops, cost attacks | Application rate limits, budgets, step limits; WAF rate-based rules in production (pilot: OQ-19) |
| Elevation of privilege | Agent uses tool outside allowlist; injected "you are admin" | PEP outside the LLM; permissions from verified principal only |

A full threat-modelling session is a recommended Jira task for Phase 1 (see Roadmap §4).

## 13. Compliance considerations

- **India DPDP Act 2023**: consent, purpose limitation, erasure, breach notification → supported by data classification, retention and erasure jobs (Data §7), and a content-free, pseudonymised audit archive (Data §7.1, to be confirmed by the legal review, OQ-20). The PO arranges a legal/privacy review **before production go-live** (OQ-11). The architect prepares a data-flow and retention summary for the reviewer.
- **GDPR** (if EU users later): same controls + DPA with providers.
- **Provider terms**: verify that commercial API terms exclude training on inputs and allow the intended use (OQ-05). The same review covers **Azure AI Speech** for voice audio, which OQ-05 does not list; until it is complete and the PO decides OQ-25, voice input stays disabled (§11.1).
- **Pseudonymisation is not anonymisation.** The audit archive is treated as personal data while any identifier in it can still be linked to a person ([Data §7.1](JARVIS_Data_Architecture.md#71-audit-retention-pseudonymisation-and-re-identification-f-09-r2-06)). The legal review confirms the approach (OQ-20).
- **SOC 2** (commercial future): audit, change management, access reviews are designed in; formal program deferred.
