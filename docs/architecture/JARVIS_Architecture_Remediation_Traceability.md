# JARVIS – Architecture Remediation Traceability (Round 1 review)

| Field | Value |
|---|---|
| Version | 1.0 – Remediation of the Round 1 independent review |
| Date | 2026-12-10 |
| Status | **Proposed – not approved.** Ready for the Product Owner's review and the independent Round 2 review |
| Author | Claude (Solution Architect, architecture documentation owner) |
| Reviewers | Product Owner (approver), ChatGPT (independent architecture, QE and Jira governance review) |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Purpose and rules

This document traces every Round 1 review finding (F-01 to F-14) and every additional gap (G-1 to G-9) to the documentation changes made. **Only documentation was changed.** No application code, AWS resource, database, integration or Jira issue was created or modified, and nothing was committed or pushed.

Statuses:

- **Addressed**: the required change is in the documents. Remaining validations or decisions are named, but they do not block the review.
- **Partially addressed**: some of the required change is done, and the rest is named.
- **Open – Product Owner decision**: the documents describe the options and a recommendation, but the deciding element needs the PO.
- **Open – technical validation required**: the documents cannot settle it; a validation (V-xx, [Open Questions §6](JARVIS_Open_Questions_and_Assumptions.md#6-technical-validations-required-during-implementation)) will.

Priorities were assigned by the architect to order the work. ChatGPT may re-rate them in Round 2.

## 2. Remediation traceability matrix

### 2.1 Review findings F-01 to F-14

| Finding | Priority | Affected document/section | Change made | Evidence/updated section | Status |
|---|---|---|---|---|---|
| **F-01** Input classification and redaction | High | Doc 5 §2, §5; Doc 3 §5 | New ingress sanitisation pipeline: content held in memory, Restricted data redacted, then classified **before** storage or any model call. Persistence rules for messages, voice, raw attachments, derived text, connector results, prompts, logs, traces, job payloads and temp files. Raw originals with Restricted data are deleted. Data-flow and request-flow diagrams updated; NFR-15 reworded; redaction recall became a blocking QE gate | [Data §2.1](JARVIS_Data_Architecture.md#21-ingress-sanitisation-classify-and-redact-before-storage-or-model-use-f-01) (new diagram), [Data §5](JARVIS_Data_Architecture.md#5-rag-ingestion-architecture), [Data §7](JARVIS_Data_Architecture.md#7-data-ownership-retention-and-deletion), [Component §5](JARVIS_Component_Architecture.md#5-user-request-processing-flow), [SAD §4, §7](JARVIS_Solution_Architecture_Document.md#7-user-request-processing-flow-summary), [QE §6](JARVIS_Quality_Engineering_Strategy.md#6-prompt-injection-and-ai-security-testing) | Addressed (detector recall to be measured: V-04) |
| **F-02** PostgreSQL Row-Level Security | High | Doc 5 §3, §8 | `tenant_id`/`project_id` added to every child table with composite foreign keys. Database roles defined: the app role is neither owner nor `BYPASSRLS`. `ENABLE` + `FORCE` RLS everywhere. Transaction-scoped `SET LOCAL` context that fails closed. Policy per table for all 31 entities, including deliberately global tables, parent-join policies and the `lg`/`pgboss` schemas. Isolation and catalog tests made a blocking gate. ADR-014 implementation conditions added | [Data §3.1 ERD](JARVIS_Data_Architecture.md#31-database-logical-er-diagram), [Data §8.1–§8.4](JARVIS_Data_Architecture.md#8-access-control-in-the-data-tier-f-02), [ADR-014](JARVIS_Architecture_Decision_Records.md#adr-014--tenancy-model-for-future-commercialisation), [QE §3.2](JARVIS_Quality_Engineering_Strategy.md#32-api-testing) | Addressed (checkpointer under RLS: V-01; performance: V-02) |
| **F-03** Agent actions and approval security | High | Doc 7 §8–§9; Doc 4 §7, §10 | R0–R4 reviewed. **Taint tracking**: R2 writes derived from untrusted content need user confirmation. Approval **binding hash** over user, tenant/project, connector, action, target and payload. **Execution-time revalidation** of authZ, allowlist, registry, scope, policy, kill switch and budget. Single-use approvals. Risk computed by policy and can only go up. Reversible internal writes separated from external mutations; Gmail drafts kept in JARVIS (R2) and pushing a draft to Gmail is R3 | [Security §8, §9.1–§9.4](JARVIS_Security_Architecture.md#93-approval-binding-and-execution-time-revalidation-f-03), [Agent §7, §7.2, §10](JARVIS_Agent_Architecture.md#7-tool-invocation-architecture) | Addressed |
| **F-04** Public AWS ingress security | High | Doc 8 §2–§3; Doc 7 §10 | Internal ALB behind a **CloudFront VPC origin** (no direct internet path), with a fallback of prefix list + secret origin header. Restricted pilot vs production controls distinguished. WAF mandatory for production. Adding WAF to the lean pilot is proposed as change **PC-01**. Deployment, security, system-context and SAD diagrams updated. New ADR-016 | [Security §10.1–§10.2](JARVIS_Security_Architecture.md#101-public-ingress-and-origin-protection-f-04), [Deployment §2–§3](JARVIS_Deployment_Architecture.md#2-aws-deployment-architecture-production), [ADR-016](JARVIS_Architecture_Decision_Records.md#adr-016--origin-protection-for-the-public-entry-point-round-1-review-f-04), [System Context §5](JARVIS_System_Context.md#5-trust-boundaries) | Partially addressed: origin protection done (V-03); **WAF in the pilot is open – PO decision OQ-19** |
| **F-05** AI cost model reconciliation | High | Doc 8 §8; Doc 1 §11 | Model recalculated by call type. **≈ 4.15 calls per request** (not 3) at $0.0340 per request, which gives a blended $0.0082 per call. Retries, cache writes, search, embeddings, speech and judge calls added. Result: ≈ $125/month at 100 requests/day and ≈ $370 at 300/day. The $150 cap covers ≈ 115–120 requests/day. Budgets, throttling, alerts and the degradation ladder up to a hard stop defined. Inconsistent v0.2 figures removed (Deployment, SAD, ADR-004) | [Deployment §8.4–§8.5](JARVIS_Deployment_Architecture.md#84-ai-usage-cost-model-f-05), [SAD §11](JARVIS_Solution_Architecture_Document.md#11-cost-summary), [ADR-004](JARVIS_Architecture_Decision_Records.md#adr-004--single-model-vs-multi-model-architecture) | Addressed (cap level is a PO choice: OQ-18; actual mix measured in V-11) |
| **F-06** AWS cost-estimation completeness | Medium | Doc 8 §8.1–§8.5 | All 14 named items assessed: CloudFront transfer, NAT processing, cross-AZ and internet transfer, backup + cross-region copy, security account, WAF requests, KMS requests, logs and traces, eval/judge calls, speech, search and embeddings, retries, GitHub Actions, DNS and domain. Lean-pilot and full-production scenarios. Every figure marked as an assumption to validate. Lean infra revised to ≈ $115–160 (from $110–130), full to ≈ $190–255 (up to $330) | [Deployment §8, §8.3, §8.7](JARVIS_Deployment_Architecture.md#83-production-24--7) | Addressed (prices to be validated: V-07) |
| **F-07** LangGraph.js checkpoint durability | High | Doc 10 ADR-003; Doc 4 §2, §6; Doc 3 §7 | ADR-003 kept. Implementation conditions C1–C8 added: durable PostgreSQL checkpointer, stable thread/run IDs, explicit boundaries (one side effect per node, nothing before `interrupt()`), idempotent effects with reconciliation, one runner per run, recovery and graph-version rules, crash and approval-resume tests. Documented that checkpoints, even synchronous ones, do not persist mid-node work and are not an exactly-once guarantee. New recovery diagram | [Agent §2.2](JARVIS_Agent_Architecture.md#22-checkpoint-durability-and-recovery-conditions-f-07), [ADR-003](JARVIS_Architecture_Decision_Records.md#adr-003--agent-orchestration-openai-agents-sdk-vs-crewai-vs-langgraph), [Component §7](JARVIS_Component_Architecture.md#7-error-handling-and-recovery-architecture), [QE §9](JARVIS_Quality_Engineering_Strategy.md#9-reliability-testing) | Addressed (behaviour of the pinned version: V-01) |
| **F-08** Complete tool-risk catalogue | High | Doc 4 §3, §7; Doc 6 §4.4, §7 | Per-tool catalogue: tier, side effect, reversibility, data class, recipient, provenance, approval (untainted/tainted), execution scope and phase, including prohibited and MCP tools. Default deny. Audit for every tool call. Controls for provider-hosted search/fetch (no Confidential context, URL origin rule, provider limits). SSRF controls for the JARVIS fetch connector: URL validation, private IPs, DNS rebinding, redirects, size limits | [Agent §7.1, §7.4](JARVIS_Agent_Architecture.md#74-tool-risk-catalogue-f-08), [Integration §4.4, §8](JARVIS_Integration_Architecture.md#44-web-search-and-fetch-research) | Addressed (provider tool parameters: V-05) |
| **F-09** Audit retention, privacy and DR | High | Doc 5 §7; Doc 7 §7, §13; Doc 10 ADR-013 | 7-year retention kept, with a **content-free, pseudonymised** archive: what is and is not stored, erasure by deleting the pseudonym mapping, retention exceptions, legal review required. ap-south-2 assessed as the DR region (ADR-017, Proposed). Primary region ap-south-1 unchanged (ADR-013 scope note only) | [Data §7.1](JARVIS_Data_Architecture.md#71-audit-retention-versus-data-minimisation-f-09), [Security §7, §13](JARVIS_Security_Architecture.md#7-audit-logging-jarvis-41), [Deployment §9.1](JARVIS_Deployment_Architecture.md#91-dr-region-assessment-f-09), [ADR-017](JARVIS_Architecture_Decision_Records.md#adr-017--disaster-recovery-region-round-1-review-f-09) | **Open – Product Owner decision** (DR region OQ-17 after V-08; audit approach OQ-20 with legal review) |
| **F-10** Quality Engineering strategy | Medium | Doc 9 §4–§6, §11–§12 | Staged dataset growth per phase. Three tiers: PR smoke, staging evaluation, pre-production full regression. Mandatory zero-tolerance gates (unauthorised actions, leakage, exfiltration) and measurable compliance gates (approval compliance, schema-valid arguments, redaction recall). Quality targets made provisional and calibrated on human-labelled data. Confidence intervals and the rule of three explained. Labelling effort sized for a lean team (A-13) | [QE §4, §5.5, §11, §15](JARVIS_Quality_Engineering_Strategy.md#55-staged-datasets-evaluation-tiers-and-statistical-confidence-f-10) | Addressed |
| **F-11** Implementation roadmap | Medium | Doc 11 §2–§3 | Phases made sequential for one developer, with AI-assisted preparation alongside. Phase 2 is now a genuine read-only vertical slice: chat → supervisor → IT/QE agent → Tool Gateway read path → Jira → cited answer. No write tools before Phase 4's approval gate. Exit criteria and dependencies clarified. Durations ≈ 28 weeks + ≈ 4 weeks contingency. Story mapping and dependency notes updated | [Roadmap §1–§3, §4.1, §4.3, §5](JARVIS_Implementation_Roadmap.md#2-phase-overview-and-dependencies) | Addressed |
| **F-12** Secure document ingestion | High | Doc 5 §5; Doc 6 §8 | Separate ingestion sandbox task per document: no IAM, no DB, S3 endpoint only. CPU, memory, time, size, page, archive, decompression, pixel and XML limits. Active content rejected. Read-only filesystem and dropped capabilities. Quarantine and safe failure with nothing partially indexed. Ingestion diagram updated | [Data §5, §5.1](JARVIS_Data_Architecture.md#51-ingestion-sandbox-and-resource-limits-f-12), [Deployment §2](JARVIS_Deployment_Architecture.md#2-aws-deployment-architecture-production), [Security §10.3](JARVIS_Security_Architecture.md#103-vpc-and-egress) | Addressed (limits tuned with real documents: V-10) |
| **F-13** Model-provider portability | Medium | Doc 6 §7; Doc 1 NFR-10 | Capability matrix (streaming, tool calling, structured output, server tools, citations, caching, context, vision, embeddings, batch, data controls). Portable core separated from provider-specific features with defined fallbacks. Routes declare required capabilities. Provider conformance test suite. NFR-10 reworded so it does not claim full interchangeability | [Integration §7, §7.1](JARVIS_Integration_Architecture.md#71-provider-capability-matrix-and-conformance-f-13), [SAD §4 NFR-10](JARVIS_Solution_Architecture_Document.md#4-non-functional-requirements), [Agent §9](JARVIS_Agent_Architecture.md#9-model-routing-per-agent) | Addressed ("verify" entries: V-06) |
| **F-14** Google OAuth credential lifecycle | High | Doc 6 §4.3; Doc 5 §3; Doc 7 §6 | `oauth_credential` entity with envelope encryption and encryption context. Consent with PKCE and incremental scopes. Refresh and rotation, `reauth_required`, per-user isolation, disconnect, revocation and offboarding. Audit events. Tokens never in logs or prompts. Lifecycle state diagram. Storage choice recorded as ADR-018 | [Integration §4.3.1](JARVIS_Integration_Architecture.md#431-google-oauth-credential-lifecycle-f-14), [Data §10](JARVIS_Data_Architecture.md#10-per-user-oauth-credentials-f-14), [Security §5–§6](JARVIS_Security_Architecture.md#6-secrets-management-jarvis-39), [ADR-018](JARVIS_Architecture_Decision_Records.md#adr-018--storage-of-per-user-oauth-credentials-round-1-review-f-14) | Addressed (PO to confirm the ADR-010 scope split: OQ-22; behaviour: V-12) |

### 2.2 Additional gaps G-1 to G-9

| Finding | Priority | Affected document/section | Change made | Evidence/updated section | Status |
|---|---|---|---|---|---|
| **G-1** Pre-signed URLs | Medium | Doc 5 | AuthZ before issue, server-chosen keys, pre-signed POST with size/type policy (5 min), downloads 60 s, bucket policy, audit | [Data §5.2](JARVIS_Data_Architecture.md#52-pre-signed-url-rules-review-gap-1) | Addressed |
| **G-2** Audit tampering by privileged actors | High | Doc 7 §7 | Hourly KMS-signed checkpoints and the Object Lock archive in the separate `jarvis-security` account; verify job compares the chain with the checkpoints | [Security §7](JARVIS_Security_Architecture.md#7-audit-logging-jarvis-41), [Deployment §2](JARVIS_Deployment_Architecture.md#2-aws-deployment-architecture-production) | Addressed |
| **G-3** OpenTofu state | Medium | Doc 7 §6 | Encrypted S3 backend + client-side state encryption, restricted access, no secrets in state, CI scan of state output | [Security §6.1](JARVIS_Security_Architecture.md#61-infrastructure-as-code-state-review-gap-3) | Addressed (tool versions: V-09) |
| **G-4** Analytics and evaluation data access | Medium | Doc 5 | No direct analytics access to the production DB; datasets synthetic/anonymised with a CI scan; `eval` schema with RLS and 30-day retention | [Data §9](JARVIS_Data_Architecture.md#9-analytics-and-evaluation-data-access-review-gaps-4-and-5) | Addressed |
| **G-5** Online evaluation and judge models | Medium | Doc 5, Doc 9 | Off by default; per-project PO consent; sanitised samples; approved providers only; metered | [Data §9](JARVIS_Data_Architecture.md#9-analytics-and-evaluation-data-access-review-gaps-4-and-5), [QE §5.2, §12](JARVIS_Quality_Engineering_Strategy.md#52-llm-as-judge-rules) | Addressed (enabling it is OQ-21) |
| **G-6** Separate AWS and AI budgets | Medium | Doc 8, Doc 1 | Two budgets with separate amounts and alerts; staging/eval AI budget separate from production | [Deployment §8, §8.5, §11](JARVIS_Deployment_Architecture.md#85-budget-enforcement-and-throttling-f-05), [SAD NFR-09](JARVIS_Solution_Architecture_Document.md#4-non-functional-requirements) | Addressed |
| **G-7** Cost per completed task and per agent | Low | Doc 8, Doc 5 | Metric definitions; `usage_record` gained `run_id`, `agent_key`, `cost_kind` | [Deployment §8.6](JARVIS_Deployment_Architecture.md#86-cost-per-completed-task-and-per-agent-review-gap-7), [Data §3.1](JARVIS_Data_Architecture.md#31-database-logical-er-diagram) | Addressed |
| **G-8** Operational quality metrics | Low | Doc 9 §12 | Task-completion rate, human-correction rate and action-safety rate added with definitions and targets | [QE §12](JARVIS_Quality_Engineering_Strategy.md#12-production-monitoring-quality-view) | Addressed |
| **G-9** Useful Phase 2 slice without bypassing approvals | High | Doc 11 | Read-only IT/QE Jira workflow through the Tool Gateway read path; no write tools registered in Phase 2 | [Roadmap Phase 2](JARVIS_Implementation_Roadmap.md#phase-2--vertical-slice-orchestration-core-chat-and-a-read-only-itqe-workflow-epics-jarvis-3-jarvis-7-jarvis-5-partial-jarvis-6-partial-jarvis-8-partial) | Addressed |

## 3. Approved decisions: what changed and what did not

| Decision | Round 1 effect |
|---|---|
| ADR-003 LangGraph.js | **Unchanged.** Implementation conditions C1–C8 added |
| ADR-007 n8n outside the core | **Unchanged** |
| ADR-010 Hybrid secrets | **Unchanged.** Scope note: per-user OAuth tokens handled by ADR-018 (Proposed, OQ-22) |
| ADR-013 ap-south-1, RPO 24 h | **Unchanged.** Scope note: DR region assessed in ADR-017 (Proposed, OQ-17) |
| ADR-014 Pooled tenancy with RLS | **Unchanged.** Implementation conditions added (Data §8) |
| ADR-015 OpenTofu | **Unchanged.** State-security controls added (Security §6.1) |
| PO decisions OQ-01…16 | **Unchanged.** One proposed change: **PC-01** (WAF in the lean pilot) would modify OQ-15 and is open as OQ-19. The OQ-15 cost figure was re-estimated (informational) |

New ADRs, all **Proposed**: ADR-016 (origin protection), ADR-017 (DR region), ADR-018 (per-user OAuth credential storage).

## 4. Consistency and validation checks

| # | Check | Result | Evidence / notes |
|---|---|---|---|
| 1 | All 12 documents consistent | **Pass** | All docs at v0.3. Stale terms removed across documents ("payload hash" → binding hash; v0.2 cost figures; "Phases 3 and 4 in parallel"; public ALB) |
| 2 | Mermaid diagrams: syntax and logic | **Pass** | 27 diagrams parsed with Mermaid 11 (`mermaid.parse`) in a local check: 27 OK, 0 errors. The checker was confirmed to reject deliberately broken diagrams. Diagrams were reviewed against the text (§5) |
| 3 | Data model and RLS policies agree | **Pass** | All 31 ERD entities have a row in Data §8.3. Every tenant/project table carries the scope columns its policy uses. BUDGET gained `project_id` during this check |
| 4 | Approval rules and tool-risk classifications agree | **Pass** | Agent §7.2 and §7.4, Security §9 and §9.4, Integration §4.3 and Agent §3 use the same tiers. `mail.create_gmail_draft` is R3 everywhere; tainted R2 requires confirmation everywhere |
| 5 | AWS network diagrams reflect security controls | **Pass** | Internal ALB + VPC origin in Deployment §2, Security §2, SAD §6 and System Context TB-2→TB-3. Ingestion sandbox and security account shown |
| 6 | Cost calculations mathematically consistent | **Pass** | Per-call costs recomputed: 4.15 calls → $0.0340 per request; 3,000 × $0.0340 = $102; 9,000 × $0.0340 = $306; totals ≈ $125 / ≈ $370; cap ÷ cost per request ≈ 115–120/day; summary ranges add up (§8.7). ADR-004 all-top-tier figure recomputed (≈ $820) |
| 7 | Roadmap reflects real dependencies | **Pass** | Tool Gateway read path before the Phase 2 slice; write path and approvals before any write tool (Phase 4); Google OAuth before Phase 5; DR region decision before Phase 6 |
| 8 | Approved ADRs intact | **Pass** | See §3; only conditions and scope notes were added |
| 9 | No unresolved decision shown as approved | **Pass** | ADR-016/017/018, PC-01, OQ-17…22 are all marked Proposed/Open in every place they appear |
| 10 | Assumptions needing PO confirmation identified | **Pass** | OQ-17…22 ([Open Questions §1.2](JARVIS_Open_Questions_and_Assumptions.md#12-new-questions-from-the-round-1-review-open--product-owner-decision)); new assumptions A-12, A-13; A-05 annotated |

Limitations of these checks: the Mermaid check validates syntax, not visual layout; cost figures are internally consistent but still unvalidated against live price lists (V-07); cross-document consistency was checked by targeted searches and review, not by a formal model.

## 5. Architecture diagram inventory (after Round 1)

| # | Document | Section | Type | Round 1 |
|---|---|---|---|---|
| 1 | SAD | §6 High-level solution architecture | flowchart | Updated (internal ALB) |
| 2 | SAD | §7 User request processing flow | flowchart | Updated (sanitisation, taint, revalidation) |
| 3 | System Context | §2 Enterprise system context | flowchart | Unchanged |
| 4 | System Context | §5 Trust boundaries | flowchart | Unchanged (boundary table updated) |
| 5 | Component | §2 Detailed component architecture | flowchart | Unchanged |
| 6 | Component | §5 User request processing | sequence | Updated (sanitise before persist) |
| 7 | Component | §7 Error handling and recovery | flowchart | Unchanged (table updated) |
| 8 | Agent | §2 Orchestration architecture | flowchart | Unchanged |
| 9 | Agent | §2.2 Checkpoint durability and recovery | flowchart | **New** |
| 10 | Agent | §6 Execution sequence | sequence | Updated (binding hash, revalidation) |
| 11 | Agent | §7 Tool invocation | flowchart | Updated (registry, taint, revalidation) |
| 12 | Data | §2.1 Ingress sanitisation | flowchart | **New** |
| 13 | Data | §3.1 Logical ER diagram | ER | Updated (scope columns, OAuth, pseudonym) |
| 14 | Data | §5 RAG ingestion | flowchart | Updated (sandbox, redaction before storage) |
| 15 | Data | §6 Retrieval | flowchart | Unchanged |
| 16 | Integration | §2 Integration architecture | flowchart | Updated (labels) |
| 17 | Integration | §4.3.1 Google OAuth lifecycle | state | **New** |
| 18 | Integration | §5 MCP architecture | flowchart | Unchanged |
| 19 | Security | §2 Security and authorisation | flowchart | Updated (internal ALB, revalidation) |
| 20 | Security | §9.1 Approval state model | state | Updated (revalidating, consumed, tainted R2) |
| 21 | Security | §9.2 Approval sequence | sequence | Updated (revalidation, single use) |
| 22 | Deployment | §2 AWS deployment | flowchart | Updated (VPC origin, sandbox, security account, DR) |
| 23 | Deployment | §4 CI/CD | flowchart | Unchanged |
| 24 | Deployment | §10.2 Hybrid AI | flowchart | Unchanged |
| 25 | QE | §2 Test portfolio | flowchart | Unchanged |
| 26 | QE | §5.1 Evaluation framework | flowchart | Unchanged |
| 27 | Roadmap | §2 Phase overview | flowchart | Updated (sequential phases, preparation track) |

## 6. Files changed in this remediation

All under `docs/architecture/`: the 12 existing documents (each now v0.3) and this new file. Outside that folder, only `README.md` was updated (document list). No other repository files were changed.

## 7. Recommendation

**Ready for the independent Round 2 review**, with these open items carried into it:

- PO decisions OQ-17 to OQ-22 (including proposed change PC-01).
- Technical validations V-01 to V-12, scheduled in the phases named in [Open Questions §6](JARVIS_Open_Questions_and_Assumptions.md#6-technical-validations-required-during-implementation).

The architecture is **not approved**. Formal approval follows the Product Owner's review and ChatGPT's Round 2 review.
