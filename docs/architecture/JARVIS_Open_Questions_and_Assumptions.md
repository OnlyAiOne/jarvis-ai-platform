# JARVIS – Open Questions, Assumptions, Risks and Architecture Self-Review

| Field | Value |
|---|---|
| Version | 0.3 – Round 1 review remediation |
| Status | OQ-01…16 answered by the PO on 2026-12-09. **OQ-17…22 are new and open.** Awaiting the independent Round 2 review |
| Jira | JARVIS-11, JARVIS-17 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Product Owner decisions on open questions

The Product Owner answered each question individually on **2026-12-09**.

| ID | Question | PO decision (2026-12-09) | Blocks | Related |
|---|---|---|---|---|
| OQ-01 | Is commercialisation (multi-tenant SaaS) a real goal? | **Option only, decide later.** Build tenant-ready (ADR-014); no billing, sign-up or customer admin features in Release 1. Revisit after Release 1 | Phase 7 only | SAD §12 |
| OQ-02 | Where should the JARVIS repository live? | **New private repo `OnlyAiOne/jarvis-ai-platform`**; move this `jarvis-ai-platform/` folder into it | Phase 1 | Component §9 |
| OQ-03 | Read-only access for Cow Bank friends/sponsors? | **Not in Release 1.** `viewer` role reserved for later | Phase 5 | Security §3 |
| OQ-04 | Approval rules | **Proposed defaults.** PO may self-approve R3; R4 needs step-up MFA; expiry 24 h (R3) / 4 h (R4); no delegated approvers | Phase 4 | Security §9 |
| OQ-05 | Which data classes may go to which model providers? | **Up to Confidential** → Anthropic (primary) and OpenAI (fallback), after review of their API terms (S-05). Restricted data is always redacted and never sent | Phase 2 | Data §2, ADR-004 |
| OQ-06 | Embeddings: hosted or self-hosted? | **Hosted embedding API** (consistent with OQ-05) | Phase 3 | ADR-005 |
| OQ-07 | AWS region, account structure, DR target for region loss | **ap-south-1 (Mumbai)**; 4 accounts under AWS Organizations; daily cross-region backup copy; **region-loss RPO 24 h accepted** | Phase 1 | ADR-013, Deployment §9 |
| OQ-08 | Where do Cow Bank and OnlyAI business data live? | **All four sources, read-only:** Google Sheets/Drive, Amazon Seller Central, the Cow Bank app database, Gmail/Calendar | Phase 5 | Integration §4.3, §4.5 |
| OQ-09 | n8n? | **Out of the core; revisit in Phase 5** for internal automations only, through signed and approved webhooks | Phase 5 | ADR-007 |
| OQ-10 | Audit retention | **7 years** in the S3 Object Lock archive (compliance mode, cannot be shortened later), 1 year searchable online | Phase 1 | Security §7 |
| OQ-11 | Legal/privacy review (DPDP Act) | **PO arranges it** before Phase 6 go-live; the architect prepares a data-flow and retention summary for the reviewer | Phase 6 | Security §13 |
| OQ-12 | Voice support | **Voice input via Azure Speech** (English + Tamil); answers shown as text; no spoken replies in Release 1 | Phase 5 | Integration §4.6 |
| OQ-13 | Web search provider | **AI provider's built-in web search/fetch tool** (Anthropic), billed per search | Phase 3 | Integration §4.4 |
| OQ-14 | Monthly LLM budget cap (prod) | **$150/month hard cap**, alerts at 50/80/100 % | Phase 2 | Deployment §8.4 |
| OQ-15 | Production configuration at go-live | **Lean first** (Single-AZ RDS, 1 API task, fck-nat, no WAF; estimated then at ≈ $110–130/month, revised to ≈ $115–160 after the Round 1 review); upgrade to the full configuration when real business use starts. *Proposed change PC-01 (WAF in the pilot) is open as OQ-19* | Phase 6 | Deployment §8.3 |
| OQ-16 | Release 1 users | **PO + up to 10 staff**, each limited to assigned projects | Phase 1 | NFR-03 |

### 1.1 Consequences of the decisions

| Decision | Consequence | Where updated |
|---|---|---|
| OQ-15 lean go-live | Single-AZ RDS and one API task cannot guarantee NFR-01 (99.5 %). An AZ failure or task restart causes downtime until the instance is restored (typically < 1 h). **NFR-01 applies from the upgrade to the full configuration.** Until then the target is "best effort ≈ 99 %" | SAD §4, Deployment §3 |
| OQ-07 region-loss RPO 24 h | NFR-08 (RPO ≤ 15 min) applies to AZ failure and data corruption only. Region loss: RPO ≤ 24 h, RTO ≤ 4 h | SAD §4, Deployment §9 |
| OQ-08 Cow Bank app DB | New read-only connector: a dedicated read-only DB user or read-only reporting API on the Cow Bank app. **The Cow Bank DB is never written by JARVIS** | Integration §4.5 |
| OQ-05 providers | Provider terms review (S-05) becomes a Phase 1 task, before any confidential data is sent | Roadmap §4.2 |

### 1.2 New questions from the Round 1 review (open – Product Owner decision)

These questions came out of the Round 1 remediation. **None of them is decided.** The architect's recommendation is shown, but nothing in the documents treats it as approved.

| ID | Question | Recommendation (not approved) | Needed before | Related |
|---|---|---|---|---|
| OQ-17 | Which disaster-recovery region should receive the daily backup copies? | **ap-south-2 (Hyderabad)**, provided validation V-08 confirms that every service in the recovery runbook is available; otherwise ap-southeast-1 | Phase 6 | ADR-017, Deployment §9.1 |
| OQ-18 | The $150/month AI cap supports ≈ 115–120 requests/day, not the 300/day in A-05. Keep, raise or lower cost per request? Also: staging/eval AI budget | **Keep $150 for the pilot** with the degradation ladder (Deployment §8.5), re-measure after 4 weeks of real use; **staging/eval AI cap $100** | Phase 2 | Deployment §8.4–§8.5, OQ-14 |
| OQ-19 | Proposed change **PC-01**: add a minimal AWS WAF web ACL to the lean pilot (≈ $9–11/month). This changes the "no WAF" element of the approved OQ-15 | **Add WAF to the pilot.** If declined, the pilot stays restricted with the compensating controls in Security §10.2 | Phase 6 | Security §10.2, Deployment §3 |
| OQ-20 | Is a content-free, pseudonymised audit archive kept for 7 years acceptable, with erasure done by deleting the pseudonym mapping? | **Yes**, subject to confirmation by the legal/privacy review the PO arranges (OQ-11) | Phase 1 design; confirmed before Phase 6 | Data §7.1, Security §7 |
| OQ-21 | May production conversations be sampled for online evaluation by a judge model? | **Off by default**; enable per project later only with explicit PO consent and sanitised samples | Phase 6 | Data §9, QE §12 |
| OQ-22 | Confirm that per-user Google OAuth refresh tokens are stored envelope-encrypted in the database (ADR-018), outside the scope of ADR-010 | **Confirm** | Phase 5 | ADR-018, Integration §4.3.1 |

The revised roadmap (sequential phases, ≈ 28 weeks plus ≈ 4 weeks contingency, Roadmap §2) is for PO information and Jira governance; it needs no separate decision.

## 2. Assumptions

| ID | Assumption | Impact if wrong |
|---|---|---|
| A-01 | Jira `ccbchennai.atlassian.net` and GitHub org `OnlyAiOne` are the integration targets | Connector config changes only |
| A-02 | All users are invited; no public sign-up in R1 | Need abuse controls, CAPTCHA, terms |
| A-03 | Business data is in Google Workspace, Amazon Seller Central and the Cow Bank app database (**confirmed by PO, OQ-08**) | – |
| A-04 | English is primary; Tamil desirable | OCR/STT/prompt evals in Tamil add effort |
| A-05 | ≤ 10 users, ~300 requests/day in the first 6 months (**confirmed, OQ-16**) | Cost and sizing scale roughly linearly. *Round 1 note:* at the revised call mix, 300 requests/day costs ≈ $370/month in AI usage, above the $150 cap; the cap supports ≈ 115–120 requests/day (OQ-18) |
| A-06 | One developer + AI coding assistants build the system | Durations in the roadmap |
| A-07 | Provider list prices in this document (late 2026) stay within ±25 % | Cost model shifts |
| A-08 | No payment, trading or money-movement features will ever be delegated to agents | If changed, a new security architecture review is needed |
| A-09 | JARVIS does not process health data or children's data | Extra compliance obligations otherwise |
| A-10 | Self-hosted GPUs are not needed in R1 | ADR-012 re-evaluation |
| A-11 | The Cow Bank app can provide a read-only database user or reporting endpoint | Otherwise export to Sheets as an interim source |
| A-12 | About 4 model calls per request on average (Deployment §8.4) | Cost per request changes proportionally; measured in Phase 2 (V-11) |
| A-13 | The PO and one staff member can label evaluation data (≈ 2–4 hours per week during Phases 2–6) | Datasets grow more slowly; quality thresholds stay provisional longer |

## 3. Decision status of the ADRs

| ADR | Status after PO answers |
|---|---|
| ADR-003 LangGraph.js | **Approved by PO (2026-12-09)**, subject to independent review |
| ADR-007 n8n outside core | **Approved by PO (2026-12-09)** via OQ-09, subject to independent review |
| ADR-010 SSM + Secrets Manager hybrid | **Approved by PO (2026-12-09)**, subject to independent review |
| ADR-013 ap-south-1 | **Approved by PO (2026-12-09)** via OQ-07, subject to independent review |
| ADR-014 tenant-ready pooled model | **Approved by PO (2026-12-09)** via OQ-01, subject to independent review |
| ADR-015 OpenTofu | **Approved by PO (2026-12-09)**, subject to independent review |
| ADR-001, 002, 004, 005, 006, 008, 009, 011, 012 | Proposed – for formal approval at the architecture review |
| ADR-016 Origin protection | **Proposed** (Round 1, F-04) |
| ADR-017 DR region | **Proposed – PO decision OQ-17** (Round 1, F-09) |
| ADR-018 Per-user OAuth credential storage | **Proposed – PO confirmation OQ-22** (Round 1, F-14) |

The Round 1 review changed none of the six approved ADRs. ADR-003 and ADR-014 received implementation conditions; ADR-010 and ADR-013 received scope notes.

## 4. Risk register

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R-01 | Prompt injection triggers unwanted actions or data leaks | High | High | Tool Gateway PEP, approvals with binding hash and execution-time revalidation, taint tracking, untrusted wrapping, plan-then-execute, egress controls, red-team CI gate | Architect / QE |
| R-02 | LLM cost overrun | Medium | Medium | Routing, caching, per-run/daily caps, **$150/month hard cap (OQ-14)**, alerts, usage dashboard | PO / Architect |
| R-03 | Scope creep across four agents | High | Medium | Phased roadmap; phase exit criteria; one agent per phase | PO / Jira governance |
| R-04 | Confidential business data processed by external providers against policy | Medium | High | Data classification, provider allowlist per class, redaction, provider terms review (S-05) | PO |
| R-05 | Agent frameworks change quickly (breaking APIs) | High | Medium | AgentRuntime & ModelGateway ports, pinned versions, contract tests | Architect |
| R-06 | Single person operates production | High | High | Managed services, IaC, runbooks, alarms, simple architecture | PO |
| R-07 | Hallucinated numbers in business/financial reports | Medium | High | Compute numbers in code (sandboxed analytics); LLM only narrates; exact-match tests | Architect / QE |
| R-08 | Cross-project data leakage through RAG/memory | Low | High | RLS in DB, isolation tests as blocking gate | Architect / QE |
| R-09 | Licence non-compliance at commercialisation (n8n, Llama, AGPL tools) | Medium | Medium | Licence register (Deployment §7), OSI-only core, n8n outside core (OQ-09), review before Phase 7 | PO |
| R-10 | Provider outage or model deprecation | Medium | Medium | Fallback routes (OpenAI fallback approved, OQ-05), eval-based model swaps, model IDs in config | Architect |
| R-11 | Approval fatigue leads to rubber-stamping | Medium | High | Clear previews, batching, narrow auto-approve rules with expiry, R4 step-up | PO |
| R-12 | Hidden AWS costs (NAT data, logs, IPv4, endpoints) | Medium | Low | Budget alarms, cost tags, monthly FinOps review | Operator |
| R-13 | Google restricted-scope verification delays Gmail access | Medium | Medium | Internal-only app; Calendar/Sheets first | Architect |
| R-14 | Memory poisoning via injected content | Medium | Medium | Confirm-before-save, provenance on memory items, user review UI | Architect |
| R-15 | Weak eval datasets give false confidence | Medium | High | Human calibration of judges, production feedback loop, dataset growth targets | QE |
| R-16 | Lean go-live (OQ-15) causes downtime on AZ or task failure | Medium | Low–Medium | Documented best-effort SLO; PITR backups; tested restore runbook; upgrade trigger = first business-critical use | PO |
| R-17 | Read access to the Cow Bank app DB exposes more data than needed | Medium | Medium | Dedicated read-only user limited to reporting views; no PII columns in views unless needed | Architect |
| R-18 | AI demand exceeds the $150 cap and the service degrades for users | Medium | Medium | Degradation ladder and alerts (Deployment §8.5); monthly review; PO decision OQ-18 | PO |
| R-19 | LangGraph.js checkpoint behaviour differs from assumptions (duplicate side effects after a crash) | Medium | High | Conditions C1–C8, idempotency + reconciliation, spike V-01, crash tests | Architect / QE |
| R-20 | 7-year audit retention conflicts with erasure duties | Low | Medium | Content-free, pseudonymised archive; legal review (OQ-20) | PO |
| R-21 | Malicious uploaded file exploits a parser | Medium | High | Ingestion sandbox without IAM or network, resource limits, safe failure (Data §5.1) | Architect |
| R-22 | Privileged insider or compromised admin rewrites the audit chain | Low | High | KMS-signed checkpoints and Object Lock archive in the separate security account (Security §7) | PO |

## 5. Architecture self-review

This review was done after all 12 documents were drafted (step 12 of the brief), and updated after the PO decisions.

| # | Check | Result | Notes / actions taken |
|---|---|---|---|
| 1 | Consistency across documents | **Pass with fixes** | Module names, risk tiers (R0–R4), route names, entity names and ADR numbers are the same in all docs. Fixed: network egress wording (Security §10 vs Deployment); the all-top-tier cost figure in ADR-004; NFR-01/NFR-08 caveats after OQ-07/OQ-15. |
| 2 | Every major component appears in the overall architecture | **Pass** | SAD §6 shows web, API, worker, orchestrator, agents, Model Gateway, Tool Gateway, memory/RAG, PostgreSQL, S3, Cognito and all external systems. Guardrails, approval, audit and cost are inside the API (Component §2). ClamAV and the ADOT collector appear in Deployment §2 and §6. |
| 3 | Security boundaries | **Pass** | Six trust boundaries defined (System Context §5). Agents hold no credentials or DB handles. All actions go through the PEP. RLS is the final isolation layer. |
| 4 | Integration dependencies | **Pass** | Dependencies listed (Integration §9, Roadmap §4.3). Business data sources, search and STT confirmed by the PO. |
| 5 | Data ownership and access control | **Pass** | Every table has an owning module (Component §3, Data §7); RLS policy defined (Data §8); retention defined (audit 7 years, OQ-10). |
| 6 | Architectural gaps | **Found, documented** | (a) No story for the Model Gateway, budgets, Google connector, retention jobs, Cow Bank DB connector → suggested S-01…S-19. (b) Restricted data is redacted, so no Restricted processing path is needed in Release 1. (c) Offline/mobile use not covered. (d) Tamil OCR/STT quality unknown → measure in Phase 3/5. |
| 7 | Unresolved decisions | **Reduced** | §3: six ADRs approved by the PO; nine remain Proposed for the formal review. |
| 8 | Technical risks | **Listed** | §4 above (17 risks with mitigation). |
| 9 | AWS deployment approach | **Pass with accepted caveats** | Fargate + RDS + CloudFront is proportionate. Region-loss RPO 24 h and lean go-live accepted by the PO (OQ-07, OQ-15). |
| 10 | Commercialisation without unnecessary complexity | **Pass** | Only cheap enablers are built now (`tenant_id` + RLS, tenant budgets, OSI-licensed core, n8n outside core). Billing, onboarding, per-tenant SSO and silo isolation are deferred (OQ-01). |

**Round 1 remediation self-check (2026-12-09):** the ten consistency checks requested for the remediation are recorded in [the remediation traceability document, §4](JARVIS_Architecture_Remediation_Traceability.md#4-consistency-and-validation-checks).

### 5.1 Items for the independent ChatGPT review

Suggested focus areas for the reviewer:

1. Is LangGraph.js (vs the Python version) mature enough for durable interrupts in production? (ADR-003)
2. Are the AI quality thresholds (QE §4–§6) realistic for the first release?
3. Is the risk-tier model (R0–R4) complete for all tools in Agent §3?
4. Is the cost model missing any line items?
5. Do the Jira suggestions S-01…S-19 duplicate or conflict with existing stories?
6. Is the lean go-live configuration (OQ-15) acceptable given the NFR-01 caveat?

## 6. Technical validations required during implementation

These items cannot be settled on paper. Each has an owner phase and a fallback, and none blocks the architecture review.

| ID | Validation | When | Fallback if it fails |
|---|---|---|---|
| V-01 | LangGraph.js: durability options, PostgreSQL checkpointer behaviour under crash, and its SQL running under RLS (Agent §2.2) | Phase 1 spike | Keep LangGraph for graph logic; move all side-effect execution into the Tool Gateway's idempotent job |
| V-02 | Performance of RLS policies combined with filtered HNSW vector search at 1 M chunks | Phase 3 | Partial indexes per project or a security-definer search function with explicit filters |
| V-03 | CloudFront VPC origin with an internal ALB in `ap-south-1`, including SSE streaming (Security §10.1) | Phase 1 | Prefix list + secret origin header (ADR-016 option B) |
| V-04 | Redaction recall of the Restricted-data detectors on Indian identifiers and mixed English/Tamil text | Phase 2 | Add detectors, raise the classification ceiling of affected projects, block uploads of affected types |
| V-05 | Exact controls of the provider-hosted web search/fetch tools (domain lists, use limits, content limits) | Phase 3 | Use the JARVIS fetch connector for all fetches |
| V-06 | Capability-matrix entries marked "verify" (Integration §7.1) | Phase 2 | Remove the provider from routes that need the capability |
| V-07 | All prices: AWS Pricing Calculator for `ap-south-1`, model and web-search prices, provider-side spend-limit features (Deployment §8) | Before formal approval, then quarterly | Update the cost model and budgets |
| V-08 | Availability in ap-south-2 of every service in the recovery runbook | Before the OQ-17 decision | ap-southeast-1 |
| V-09 | OpenTofu client-side state encryption, S3 lock files and write-only/ephemeral attributes in the pinned OpenTofu and provider versions (Security §6.1) | Phase 1 | DynamoDB locking; secrets set outside OpenTofu by runbook |
| V-10 | Ingestion sandbox limits with real documents; ClamAV memory and start-up time per job (Data §5.1) | Phase 3 | Always-on ClamAV service (≈ $9/month) |
| V-11 | Measured model-call mix and cost per request from the usage tables (Deployment §8.4) | Phase 2, then monthly | Re-tune routes; PO decision on the cap (OQ-18) |
| V-12 | Google OAuth behaviour for an internal/testing app: refresh-token lifetime, rotation and the revocation endpoint (Integration §4.3.1) | Phase 5 | Shorter re-consent cycle |
