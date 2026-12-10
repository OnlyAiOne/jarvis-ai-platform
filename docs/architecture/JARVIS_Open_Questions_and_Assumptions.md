# JARVIS – Open Questions, Assumptions, Risks and Architecture Self-Review

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-02, R3-05, R3-08, R3-09); 0.4 – Round 2 review remediation |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply. OQ-01…16 answered on 2026-12-09 (unchanged). **OQ-18 and OQ-26 decided on 2026-12-10.** OQ-17 and OQ-19…25 remain open and PENDING PO APPROVAL |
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
| OQ-15 | Production configuration at go-live | **Lean first** (Single-AZ RDS, 1 API task, fck-nat, no WAF; estimated then at ≈ $110–130/month, revised to ≈ $115–160 after the Round 1 review; ≈ $116–148 at Mumbai list prices in Round 2); upgrade to the full configuration when real business use starts. *Proposed change PC-01 (WAF in the pilot) is open as OQ-19* | Phase 6 | Deployment §8.3 |
| OQ-16 | Release 1 users | **PO + up to 10 staff**, each limited to assigned projects | Phase 1 | NFR-03 |

### 1.1 Consequences of the decisions

| Decision | Consequence | Where updated |
|---|---|---|
| OQ-15 lean go-live | Single-AZ RDS and one API task cannot guarantee NFR-01 (99.5 %). An AZ failure or task restart causes downtime until the instance is restored (typically < 1 h). **NFR-01 applies from the upgrade to the full configuration.** Until then the target is "best effort ≈ 99 %" | SAD §4, Deployment §3 |
| OQ-07 region-loss RPO 24 h | NFR-08 (RPO ≤ 15 min) applies to AZ failure and data corruption only. Region loss: RPO ≤ 24 h, RTO ≤ 4 h | SAD §4, Deployment §9 |
| OQ-08 Cow Bank app DB | New read-only connector: a dedicated read-only DB user or read-only reporting API on the Cow Bank app. **The Cow Bank DB is never written by JARVIS** | Integration §4.5 |
| OQ-05 providers | Provider terms review (S-05) becomes a Phase 1 task, before any confidential data is sent | Roadmap §4.2 |
| OQ-08 read-only (clarified in Round 2) | Read-only means read-only OAuth scopes and R1 tools. JARVIS-internal drafts (`mail.draft`) write nothing to Google and stay in scope. Creating Gmail drafts or sending mail are writes **outside** this decision; they are open as OQ-23 and not registered until decided | Integration §4.3, Agent §7.4 |
| OQ-12 + OQ-05 voice (clarified in Round 2; status wording Round 3) | OQ-12 chose Azure AI Speech, but OQ-05 lists only Anthropic and OpenAI for Confidential data. Sending Confidential audio to Azure is therefore open as OQ-25. Azure Speech is **planned but disabled for Release 1** pending OQ-25 and V-14. This is interim safe behaviour, not a change to OQ-12 | Integration §4.6, Security §11.1 |
| OQ-05 Restricted data (clarified in Round 3, R3-02) | "Restricted data is always redacted and never sent" is read as a **policy objective**. It is technically guaranteed only for deterministic formats on text model requests; contextual detection is measured (R-23); raw audio is outside the text boundary (R-24). Uncertainty and failures fail closed. The decision text is unchanged | Data §2.2, SAD NFR-15 |

### 1.2 New questions from the Round 1 review (open – Product Owner decision)

These questions came out of the Round 1 remediation. **None of them is decided.** The architect's recommendation is shown, but nothing in the documents treats it as approved.

| ID | Question | Recommendation (not approved) | Needed before | Related |
|---|---|---|---|---|
| OQ-17 | Which disaster-recovery region should receive the daily backup copies? | **ap-south-2 (Hyderabad)**, provided validation V-08 confirms that every service in the recovery runbook is available; otherwise ap-southeast-1 | Phase 6 | ADR-017, Deployment §9.1 |
| OQ-18 | The $150/month AI cap supports ≈ 120–125 requests/day (Round 2 figures; Round 1: 115–120), not the 300/day in A-05. Keep, raise or lower cost per request? Also: staging/eval AI budget | **DECIDED by the PO 2026-12-10:** keep $150/month for production and a separate $100/month staging/evaluation cap; re-measure after 4 weeks (V-11). *Recommendation was:* **Keep $150 for the pilot** with the degradation ladder (Deployment §8.5), re-measure after 4 weeks of real use; **staging/eval AI cap $100** | Phase 2 | Deployment §8.4–§8.5, OQ-14 |
| OQ-19 | Proposed change **PC-01**: add a minimal AWS WAF web ACL to the lean pilot (≈ $9–11/month). This changes the "no WAF" element of the approved OQ-15 | **Add WAF to the pilot.** If declined, the pilot stays restricted with the compensating controls in Security §10.2 | Phase 6 | Security §10.2, Deployment §3 |
| OQ-20 | Is a content-free, pseudonymised audit archive kept for 7 years acceptable, with erasure done by deleting the pseudonym mapping? The archive stays **personal data while it remains linkable** (identifier inventory in Data §7.1) | **Yes**, subject to confirmation by the legal/privacy review the PO arranges (OQ-11), which answers the five questions in Data §7.1 | Phase 1 design; confirmed before Phase 6 | Data §7.1, Security §7 |
| OQ-21 | May production conversations be sampled for online evaluation by a judge model? | **Off by default**; enable per project later only with explicit PO consent and sanitised samples | Phase 6 | Data §9, QE §12 |
| OQ-22 | Confirm that per-user Google OAuth refresh tokens are stored envelope-encrypted in the database (ADR-018), outside the scope of ADR-010 | **Confirm** | Phase 5 | ADR-018, Integration §4.3.1 |

The revised roadmap (sequential phases, ≈ 28 weeks plus ≈ 4 weeks contingency, Roadmap §2) is for PO information and Jira governance; it needs no separate decision.

### 1.3 New questions from the Round 2 review (open – Product Owner decision)

| ID | Question | Recommendation (not approved) | Needed before | Related |
|---|---|---|---|---|
| OQ-23 | OQ-08 approved Google Workspace **read-only**. Should JARVIS be allowed to **write** to Gmail: create drafts in the user's Gmail (`mail.create_gmail_draft`, R3) and/or send (`mail.send`, R4)? Both need the `gmail.compose` scope, which also permits sending | **Not in Release 1.** Keep drafts inside JARVIS (`mail.draft`); the user copies or downloads them. Revisit after the pilot | Phase 5 | Integration §4.3, Agent §7.4, Security §9.4 |
| OQ-24 | Which Google OAuth app configuration and user population? Internal (one Workspace organisation) or External (personal Google accounts); which users connect Google | **Internal** if the OnlyAI and Cow Bank business accounts are in one Workspace organisation; otherwise External "In production" for the PO's own account only. Never Testing mode in production (7-day tokens) | Phase 5 (after V-12) | Integration §4.3.2, ADR-018 |
| OQ-25 | Voice audio may contain Confidential data, but OQ-05 approves Confidential data only for Anthropic and OpenAI. May Confidential **audio** be processed by Azure AI Speech (approved as the voice provider in OQ-12), with opt-in consent and logging off? | **Yes**, after the provider terms review (S-05 extended to Azure) and V-14; per-user opt-in with the disclosure in Security §11.1. Until then voice stays disabled | Phase 5 | Integration §4.6, Security §11.1 |
| OQ-26 | Approve the proposed **production release floors** for AI quality (QE §5.6), the contextual-redaction recall target (Data §2.2), and the rule that floors are checked on the lower 95 % confidence bound | **DECIDED by the PO 2026-12-10: approved as proposed** (QE §5.6). *Recommendation was:* **Approve as proposed**; review them after 3 months of production use | Phase 2 (floors known before datasets are built); applied at Phase 6 | QE §5.6, NFR-13, NFR-15 |

### 1.4 Decision briefs for items pending PO approval (Round 2)

**None of these items is approved.** Each is **PROPOSED / PENDING PO APPROVAL** until the PO decides it.

| Item | Current proposal | Options considered | Recommended | Benefits and risks | Cost and operations | Dependencies and validation |
|---|---|---|---|---|---|---|
| **PC-01 / OQ-19** WAF in the lean pilot | Add a minimal WAF web ACL to the pilot | (a) Keep "no WAF" (approved OQ-15) with compensating controls; (b) minimal WAF; (c) full production WAF set | (b) | Filters common attacks and rate-limits auth endpoints on an internet-reachable pilot. Risk of (a): attacks reach the application layer; mitigated by invitation-only access, MFA, geo-restriction and app rate limits | ≈ $9–11/month; WAF logs and alarms to watch | Changes an element of approved OQ-15. ADR-016 is independent of it |
| **ADR-016** origin protection – **APPROVED 2026-12-10** | Internal ALB behind a CloudFront VPC origin | A VPC origin; B prefix list + secret header; C app checks only (rejected) | A, fallback B | No direct internet path; B needs header rotation | A $0 extra; B ≈ $0.40/month + rotation runbook | V-03 (Phase 1) |
| **ADR-017 / OQ-17** DR region | ap-south-2 (Hyderabad) | A ap-south-2; B ap-southeast-1; C no copy (contradicts OQ-07) | A if V-08 passes, else B | A keeps backups in India; risk of a missing service. B mature but outside India | ≈ $3–8/month; runbook and annual game day in the chosen region | V-08 before the decision; decision before Phase 6 |
| **ADR-018 / OQ-22** OAuth token storage | Envelope-encrypted DB table with RLS | A DB + envelope encryption; B SSM parameter per user; C Secrets Manager secret per user | A | Per-user isolation and transactional revocation; the crypto code is security-critical | Cents (KMS requests); no per-secret fee | OQ-24 configuration; V-12 (Phase 5) |
| **OQ-18** AI budget level – **DECIDED 2026-12-10** | Keep $150/month for the pilot; staging/eval cap $100 | Keep; raise to ≈ $375; keep and lower cost per request | Keep $150 + degradation ladder; re-measure after 4 weeks | $150 covers ≈ 120–125 requests/day; heavier use degrades service | Monthly review of cost per task | V-11 (measured call mix) |
| **OQ-20** pseudonymised audit archive | Content-free, pseudonymised 7-year archive; erasure deletes the pseudonym mapping | As proposed; shorter archive period (would change OQ-10); full content-free *anonymous* archive (loses accountability) | As proposed, **subject to legal review** | Keeps accountability; pseudonymised data is still personal data while linkable (Data §7.1) | Erasure job; HMAC key destruction; certificate | Legal/privacy review (OQ-11) before Phase 6 |
| **OQ-21** online evaluation | Off by default | Off; on for chosen projects with sanitised samples | Off; enable per project only with consent | Better quality signal vs processing production content | ≈ $7/month at 5 % if enabled | Data §9; judge providers per OQ-05 |
| **OQ-23** Gmail writes | Not in Release 1 | None; drafts only; drafts + send | None in Release 1 | Avoids a write-capable Google grant; drafts must be copied manually | – | Integration §4.3; V-12 if approved |
| **OQ-24** Google OAuth app type | Internal, if possible | Internal; External in production (unverified); External verified; Testing (dev only) | Internal | Internal avoids verification; External unverified has warnings and a 100-user cap; verification of restricted scopes costs money | Verified restricted scopes would add an annual assessment fee | V-12 (Phase 5) |
| **OQ-25** voice audio to Azure | Allow with opt-in after the terms review | Allow; disable voice; self-hosted `whisper.cpp` later | Allow after the terms review | Voice convenience vs unsanitisable audio reaching a provider (R-24) | Azure STT free tier ≈ 5 h/month, then metered | Terms review (S-05), V-14 |
| **OQ-26** release floors – **DECIDED 2026-12-10** | Floors in QE §5.6, checked on the lower confidence bound | Approve; change values; postpone floors | Approve | Prevents a weak baseline from becoming the production bar; may delay go-live if quality is low | Labelling effort (A-13) | Phase 6 dataset sizes (QE §5.5) |

## 2. Assumptions

| ID | Assumption | Impact if wrong |
|---|---|---|
| A-01 | Jira `ccbchennai.atlassian.net` and GitHub org `OnlyAiOne` are the integration targets | Connector config changes only |
| A-02 | All users are invited; no public sign-up in R1 | Need abuse controls, CAPTCHA, terms |
| A-03 | Business data is in Google Workspace, Amazon Seller Central and the Cow Bank app database (**confirmed by PO, OQ-08**) | – |
| A-04 | English is primary; Tamil desirable | OCR/STT/prompt evals in Tamil add effort |
| A-05 | ≤ 10 users, ~300 requests/day in the first 6 months (**confirmed, OQ-16**) | Cost and sizing scale roughly linearly. *Round 2 note:* at the revised call mix and corrected cache prices, 300 requests/day costs ≈ $360/month in AI usage, above the $150 cap; the cap supports ≈ 120–125 requests/day (OQ-18) |
| A-06 | One developer + AI coding assistants build the system | Durations in the roadmap |
| A-07 | Provider list prices in this document stay within ±25 %. Main AWS lines and Anthropic prices were checked on 2026-12-10 (Deployment §8); the rest is V-07 | Cost model shifts |
| A-08 | No payment, trading or money-movement features will ever be delegated to agents | If changed, a new security architecture review is needed |
| A-09 | JARVIS does not process health data or children's data | Extra compliance obligations otherwise |
| A-10 | Self-hosted GPUs are not needed in R1 | ADR-012 re-evaluation |
| A-11 | The Cow Bank app can provide a read-only database user or reporting endpoint | Otherwise export to Sheets as an interim source |
| A-12 | About 4 model calls per request on average (Deployment §8.4) | Cost per request changes proportionally; measured in Phase 2 (V-11) |
| A-13 | The PO and one staff member can label evaluation data (≈ 2–4 hours per week during Phases 2–6) | Datasets grow more slowly; go-live waits until the release floors can be measured (QE §5.6) |
| A-14 | The business data JARVIS reads (OnlyAI, Cow Bank) is in Google accounts the PO controls | OAuth app type changes (OQ-24) |

## 3. Decision status of the ADRs

| ADR | Status after PO answers |
|---|---|
| ADR-003 LangGraph.js | **Approved by PO (2026-12-09)**, subject to independent review |
| ADR-007 n8n outside core | **Approved by PO (2026-12-09)** via OQ-09, subject to independent review |
| ADR-010 SSM + Secrets Manager hybrid | **Approved by PO (2026-12-09)**, subject to independent review |
| ADR-013 ap-south-1 | **Approved by PO (2026-12-09)** via OQ-07, subject to independent review |
| ADR-014 tenant-ready pooled model | **Approved by PO (2026-12-09)** via OQ-01, subject to independent review |
| ADR-015 OpenTofu | **Approved by PO (2026-12-09)**, subject to independent review |
| ADR-001, 002, 004, 005, 006, 008, 009, 011, 012 | **Accepted 2026-12-10** with the documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)) |
| ADR-016 Origin protection | **Approved by PO 2026-12-10** (Round 1, F-04) |
| ADR-017 DR region | **PROPOSED / PENDING PO APPROVAL** – OQ-17 (Round 1, F-09) |
| ADR-018 Per-user OAuth credential storage | **PROPOSED / PENDING PO APPROVAL** – OQ-22 (Round 1, F-14) |

The Round 1 review changed none of the six approved ADRs. ADR-003 and ADR-014 received implementation conditions; ADR-010 and ADR-013 received scope notes. Round 2 changed none of them either; ADR-014 received a clarification that the job queue is a documented exception outside RLS (Data §8.5).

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
| R-13 | Google restricted-scope verification delays Gmail access, or Testing-mode tokens expire weekly | Medium | Medium | Internal user type if possible (OQ-24); never Testing mode in production; Calendar/Sheets first; V-12 | Architect |
| R-14 | Memory poisoning via injected content | Medium | Medium | Confirm-before-save, provenance on memory items, user review UI | Architect |
| R-15 | Weak eval datasets give false confidence | Medium | High | Human calibration of judges, production feedback loop, dataset growth targets | QE |
| R-16 | Lean go-live (OQ-15) causes downtime on AZ or task failure | Medium | Low–Medium | Documented best-effort SLO; PITR backups; tested restore runbook; upgrade trigger = first business-critical use | PO |
| R-17 | Read access to the Cow Bank app DB exposes more data than needed | Medium | Medium | Dedicated read-only user limited to reporting views; no PII columns in views unless needed | Architect |
| R-18 | AI demand exceeds the $150 cap and the service degrades for users | Medium | Medium | Degradation ladder and alerts (Deployment §8.5); monthly review; PO decision OQ-18 | PO |
| R-19 | LangGraph.js checkpoint behaviour differs from assumptions (duplicate side effects after a crash) | Medium | High | Conditions C1–C8, idempotency + reconciliation, spike V-01, crash tests | Architect / QE |
| R-20 | 7-year audit retention conflicts with erasure duties, or the archive is re-identifiable through retained identifiers | Low | Medium | Content-free, pseudonymised archive; identifier inventory, HMAC key destruction, erasure of linked rows (Data §7.1); legal review (OQ-20) | PO |
| R-21 | Malicious uploaded file exploits a parser | Medium | High | Ingestion sandbox without IAM or network, resource limits, safe failure (Data §5.1) | Architect |
| R-22 | Privileged insider or compromised admin rewrites the audit chain | Low | High | KMS-signed checkpoints and Object Lock archive in the separate security account (Security §7) | PO |
| R-23 | Restricted data in a form the deterministic detectors do not cover reaches an approved model provider | Medium | High | Group D detectors at 100 % on the corpus, final re-scan, fail-closed uncertainty band, class only goes up; measured contextual recall (Data §2.2, V-04) | Architect / QE |
| R-24 | A user speaks Restricted data and the audio reaches the speech provider | Low | Medium | Voice disabled for Release 1 pending OQ-25 and V-14; if enabled: opt-in consent and disclosure, no storage, provider logging off, transcript review before sending (Security §11.1) | PO |
| R-25 | Someone with queue access forges or replays jobs, or learns tenant metadata from the queue | Low | Medium | Separate queue role, MAC on payloads, ID-only payloads, worker revalidation, negative tests (Data §8.5, V-13) | Architect |
| R-26 | A weak early baseline becomes the accepted production quality bar | Medium | Medium | PO-approved release floors checked on the lower confidence bound (QE §5.6, OQ-26) | QE / PO |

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

**Round 2 remediation self-check (2026-12-10):** recorded in [the Round 3 traceability matrix](JARVIS_Architecture_Remediation_Traceability_R3.md) and the [Round 3 review summary](JARVIS_Round3_Architecture_Review_Summary.md).

### 5.1 Items for the independent ChatGPT review

Suggested focus areas for the reviewer:

1. Is LangGraph.js (vs the Python version) mature enough for durable interrupts in production? (ADR-003)
2. Are the AI quality thresholds (QE §4–§6) realistic for the first release?
3. Is the risk-tier model (R0–R4) complete for all tools in Agent §3?
4. Is the cost model missing any line items?
5. Do the Jira suggestions S-01…S-19 duplicate or conflict with existing stories?
6. Is the lean go-live configuration (OQ-15) acceptable given the NFR-01 caveat?

## 6. Technical validation register (R2-08)

### 6.1 Three kinds of approval

The Round 1 documents contradicted each other: V-07 was listed as "before formal approval", while the same section said no validation blocks the architecture review. Round 2 reconciles this by separating three things that were mixed together:

| Level | What is approved | Who | Evidence needed |
|---|---|---|---|
| **1. Documentary architecture approval** (Phase 0) | The design on paper: structure, decisions, controls, and the validations named as conditions | PO, after ChatGPT's independent review | The architecture documents. **No technical validation blocks this level.** Validations are conditions of the approval, not prerequisites |
| **2. Technical architecture validation** (Phases 1–5) | That the design works as assumed in the real technology | Owner role of each validation | Test results, logs and configuration evidence (below). A validation that fails triggers its fallback, and a material deviation from the design comes back to the PO |
| **3. Production readiness** (Phase 6) | That the built system may go live | PO go-live approval (Roadmap Phase 6) | All production-gate validations passed; QE gate G5; legal review |

**Approval-impact codes** used below: **IG** = implementation gate (must pass before the dependent build work continues); **DG** = decision gate (must pass before a PO decision); **PG** = production gate (must pass before go-live). V-07 is no longer a prerequisite of documentary approval. Its remaining parts are an implementation gate before AWS spend in Phase 1.

**Status rule.** A validation becomes *Passed* only when its evidence is attached to the validation record (a Jira item once Jira governance creates one; until then a file under `docs/validation/`). Documentation work cannot pass a validation. No test has been executed for any validation.

### 6.2 Register

| ID | Objective | Owner role | Phase | Approval impact | Status |
|---|---|---|---|---|---|
| V-01 | LangGraph.js checkpoint durability and its SQL under RLS | Lead developer | 1 (spike) | IG for Phase 2 orchestration | Not started |
| V-02 | RLS + filtered HNSW vector search performance at 1 M chunks | Lead developer | 3 | IG for Phase 3 RAG; PG | Not started |
| V-03 | CloudFront VPC origin to an internal ALB in `ap-south-1`, with SSE | Cloud/DevOps engineer | 1 | IG for the staging edge | Not started |
| V-04 | Redaction: deterministic corpus 100 %; contextual recall; classifier thresholds; stored memory, retrieved documents and chunks; re-scan after rule changes; no-bypass evidence | QE lead | 2, re-run at 6 | IG for Phase 2 model calls with real data; PG | Not started |
| V-05 | Controls of the provider-hosted web search/fetch tools | Lead developer | 3 | IG for the Research agent | Not started |
| V-06 | Capability-matrix entries marked "verify" | Lead developer | 2 | IG for the routes that need them | Not started |
| V-07 | All prices and provider spend-limit features | Solution architect + PO | Desk check done 2026-12-10 (partial); rest before Phase 1 AWS spend; then quarterly | IG (Phase 1); PG (refresh before go-live) | **In progress** |
| V-08 | Services needed for recovery available in ap-south-2 | Cloud/DevOps engineer | Before OQ-17, at the latest Phase 5 | DG for OQ-17; PG | Not started |
| V-09 | OpenTofu state encryption, S3 locking, write-only attributes | Cloud/DevOps engineer | 1 | IG for IaC | Not started |
| V-10 | Ingestion sandbox limits and ClamAV inside the sandbox | Lead developer + security reviewer | 3 | IG for uploads; PG | Not started |
| V-11 | Measured model-call mix and cost per request | Solution architect | 2, then monthly | DG for revisiting OQ-18; PG | Not started |
| V-12 | Google OAuth configuration and token behaviour (Integration §4.3.2) | Lead developer + security reviewer | 5 (desk part before OQ-24) | DG for OQ-24; IG for the Google connector | Not started |
| V-13 | pg-boss with split queue/app roles, MAC payloads and no runtime migration (Data §8.5) | Lead developer | 1 | IG for worker code | Not started |
| V-14 | Azure AI Speech data handling, India region, Tamil support and no-logging configuration | Security reviewer + PO | Before OQ-25 | DG for OQ-25; IG for voice | Not started |

### 6.3 Validation details

| ID | Preconditions | Test procedure | Acceptance criteria (pass / fail) | Evidence | Fallback if it fails |
|---|---|---|---|---|---|
| V-01 | Phase 1 skeleton, DB with RLS (Data §8) | Pin the LangGraph.js and checkpointer versions. Run a 5-node graph with a fake connector. Kill the worker at every node boundary, during the connector call, and after connector success but before the status update. Resume after a deploy with the same and with a changed `graph_version`. Run the checkpointer as `jarvis_app` with forced RLS | No duplicate external effect; no lost approval; correct final state in all kill points; checkpointer SQL works under RLS with no `BYPASSRLS` | Test report, test code commit, list of pinned versions | Keep LangGraph for graph logic; move all side effects into the Tool Gateway's idempotent job |
| V-02 | Phase 3 RAG schema; synthetic corpus generator | Load 1 M synthetic chunks across 20 projects; run 1,000 filtered hybrid queries under RLS on the production instance size | p95 retrieval ≤ 300 ms; 0 cross-project results | k6/pgbench report, `EXPLAIN ANALYZE` plans | Partial indexes per project or a security-definer search function with explicit filters |
| V-03 | Staging account, ACM certificate | Create a VPC origin to an internal ALB; stream an SSE response for 5 minutes; call the ALB directly from the internet | Stream completes; direct call fails (no route); works in `ap-south-1` | Config export, test log | ADR-016 option B (prefix list + secret header) |
| V-04 | Deterministic and contextual corpora (QE §5.5); sanitiser v1 | Run the sanitiser over both corpora in all channels (chat, transcript, document, **retrieved documents and knowledge chunks, stored memory items**, connector result, model output, final re-scan); calibrate the uncertain band of the classifier. **Re-scan test (R3-08):** seed stored memory and chunks with values that only a new detector or rule finds, change the detector set or classification rules, and check that the re-scan job re-sanitises them and that older-version items are re-checked at retrieval until it finishes. **No-bypass test:** attempt to send unsanitised text to a provider through every code path (direct SDK import, tool result, retrieved chunk, memory, rolling summary) | Deterministic corpus: **100 %** redacted in every channel, including memory and retrieved content. Contextual recall ≥ the target approved in OQ-26. After a rule change, 0 stale items reach a model. Every bypass attempt is blocked (lint failure or gateway re-scan block) | Eval report with dataset version, sanitiser version and rule-set version; re-scan job log; bypass test report and CI lint output | Add detectors; raise affected projects' class ceiling; block affected upload types |
| V-05 | Provider account; pinned tool version | Exercise max-uses, domain allow/block lists and content limits of the provider-hosted tools | Every documented control works as configured | Test log with request/response metadata (no content) | Use the JARVIS fetch connector for all fetches |
| V-06 | Provider accounts | Run the conformance suite (Integration §7.1) against each "verify" entry | Each entry confirmed or corrected in the matrix | Conformance report | Remove the provider from routes that need the capability |
| V-07 | Access to AWS Pricing Calculator and provider consoles | **Done 2026-12-10 (desk check):** Mumbai list prices for Fargate, RDS, ALB, IPv4, VPC endpoints, CloudWatch and WAF from the AWS price list (published 2026-11-25); Anthropic model and web-search prices (Deployment §8). **Remaining:** full Pricing Calculator estimate for both production scenarios; NAT instance, GuardDuty, CloudTrail and KMS request volumes; OpenAI, embedding and Azure Speech prices; provider-side spend limits; **refresh AWS WAF pricing before production**, because WAF pricing may change from 1 February 2027 (R3-05) | Calculator estimate within the Deployment §8.3 ranges, or the cost model updated; spend-limit features confirmed or the backstop redesigned | Saved calculator estimate link/export; dated price extracts | Update the cost model and budgets; any breach of NFR-09 goes to the PO |
| V-08 | AWS account access | Check every service in the recovery runbook in ap-south-2; restore a snapshot copy and start the app stack there once | All services available, or each gap has a documented workaround; restore smoke test passes | Checklist, restore log | ADR-017 option B (ap-southeast-1) |
| V-09 | Pinned OpenTofu and provider versions | Apply a test stack with client-side state encryption and S3 locking; scan `tofu show -json` for secrets | State encrypted before upload; lock works; 0 secrets in state | CI log, scan output | DynamoDB locking; secrets set outside OpenTofu by runbook |
| V-10 | Sandbox task definition; test file set incl. bombs | Run 200 real documents and the hostile set through the sandbox, with ClamAV inside the task | All limits enforced; hostile files fail safely; ClamAV start-up fits the time limit | Test report, timings | Always-on ClamAV service (+ ≈ $8/month, a variant in Deployment §8.3) |
| V-11 | Phase 2 slice in staging with real use | Compute calls per request, tokens and cost per request from `usage_record` over 2 weeks | Cost per request within ±25 % of $0.0333, or the model updated | Usage report | Re-tune routes; PO revisits OQ-18 |
| V-12 | Google Cloud test projects | The 10-step plan in Integration §4.3.2 | All 10 steps pass; Google documentation points confirmed or corrected | Test log, consent-screen screenshots, log scan | Shorter re-consent cycle; postpone Gmail access |
| V-13 | Phase 1 DB roles | Run pg-boss with `jarvis_queue` for fetch/complete and `jarvis_app` for transactional enqueue with the minimal grants; run the §8.5 negative tests | All §8.5 tests pass with the minimal grants; pg-boss runs with automatic migration off | Test report, grant list | Single role with the payload, MAC and revalidation controls; narrower separation recorded as residual risk for PO acceptance |
| V-14 | Azure subscription; terms review (S-05) | Confirm region availability (Central India) for English and Tamil real-time STT; confirm logging off; read Microsoft's data-handling terms for real-time recognition; capture network traffic to confirm no other destinations | Terms acceptable to the PO; no audio or transcript retained by configuration; Tamil supported in the chosen region | Terms review note, configuration export, test log | Keep voice disabled; consider self-hosted `whisper.cpp` |
