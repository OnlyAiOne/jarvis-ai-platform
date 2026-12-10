# JARVIS – Implementation Roadmap

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.6 – Round 4 corrections (R4-01 Phase 1 isolation gate, R4-02 S-10 mapping); 0.5 – Round 3 review remediation (R3-09, R3-10); 0.4 – Round 2 review remediation (R2-04, R2-07, R2-08); Round 1: F-11, gap 9 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply. OQ-18 and OQ-26 decided 2026-12-10; OQ-17 and OQ-19…25 pending before their phases. Phase 1 starts after its prerequisites (S-05 terms review, remaining V-07 price checks, AWS accounts) |
| Jira | Project `JARVIS`: Epics JARVIS-1…10, Stories JARVIS-11…49 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Sequencing principles

1. **Safety rails before power.** Auth, audit, Tool Gateway and approvals exist before any agent can write to an external system.
2. **One agent end-to-end before four agents halfway.** Phase 2 ships one useful, read-only workflow through every layer, including the Tool Gateway read path.
3. **Read before write.** Integrations start read-only (R1). Writes (R3/R4) are enabled only after the Tool Gateway write path and the approval workflow pass their QE gate in Phase 4.
4. **Evals grow with features.** Every phase adds eval datasets for what it ships.
5. **Each phase ends in a demo-able, deployed increment** with exit criteria.
6. **Sequential phases.** One primary developer builds one phase at a time; AI-assisted preparation for the next phase runs alongside.

## 2. Phase overview and dependencies

```mermaid
flowchart LR
    P0["Phase 0<br/>Architecture approval<br/>JARVIS-1"] --> P1["Phase 1<br/>Platform foundation<br/>JARVIS-2, 8, 10, 9"]
    P1 --> P2["Phase 2<br/>Vertical slice: chat, orchestrator,<br/>Tool Gateway read path,<br/>IT/QE read-only on Jira<br/>JARVIS-3, 7, 5, 6, 8"]
    P2 --> P3["Phase 3<br/>Knowledge, RAG<br/>+ Research agent<br/>JARVIS-5, 4, 9"]
    P3 --> P4["Phase 4<br/>Tool Gateway write path, approvals,<br/>Jira + GitHub writes, IT/QE agent<br/>JARVIS-6, 8, 7, 4"]
    P4 --> P5["Phase 5<br/>Executive + Business Ops,<br/>voice/image<br/>JARVIS-4, 7"]
    P5 --> P6["Phase 6<br/>Production readiness<br/>JARVIS-10, 9"]
    P6 --> P7["Phase 7 - not approved<br/>Commercialisation option"]
    PREP["AI-assisted preparation<br/>datasets, fixtures, runbooks, prompts"] -.->|"ready before each phase starts"| P2
    PREP -.-> P3
    PREP -.-> P4
    PREP -.-> P5
```

**Explanation.** Phases run **one after another**, because one primary developer builds JARVIS (A-06). Phase 0 (this document set) gates everything. Phase 1 builds the foundation: repo, skeleton, DB with RLS, auth, audit, CI/CD and AWS environments. Phase 2 delivers a **real end-to-end vertical slice**: a user asks a useful question, the supervisor routes it to the IT/QE agent, the agent reads Jira through the **read path of the Tool Gateway**, and the answer comes back with citations, cost and a trace. No write tools exist yet, so nothing bypasses the approval controls. Phase 3 adds knowledge and the Research agent. Phase 4 adds the Tool Gateway **write path**, approvals and the first external writes; **no external write tool can be registered before Phase 4's approval gate passes**. Phase 5 builds on both. Phase 6 hardens for production.

**AI-assisted parallel preparation.** While the developer builds one phase, AI assistants (and the PO for labelling) prepare inputs for the next one, without writing production code ahead of time: eval datasets and labels (QE §5.5), recorded connector fixtures, prompt drafts, runbooks and test data. This shortens phases without running two build streams in parallel.

| Phase | Indicative duration | Cumulative |
|---|---|---|
| 0 Architecture approval | 1–2 weeks (review cycles) | week 2 |
| 1 Platform foundation | 3–4 weeks | week 6 |
| 2 Vertical slice | 4–5 weeks | week 11 |
| 3 Knowledge & Research | 3–4 weeks | week 15 |
| 4 Tool Gateway write path, approvals, IT/QE | 4–5 weeks | week 20 |
| 5 Executive & Business Ops | 4–5 weeks | week 25 |
| 6 Production readiness | 2–3 weeks | week 28 |
| Contingency (≈ 15 %) | ≈ 4 weeks | **≈ week 32** |

Durations are for one developer with AI assistance and will be re-estimated by Jira governance.

---

## 3. Phases in detail

### Phase 0 – Architecture & Design approval (Epic JARVIS-1)

| Item | Content |
|---|---|
| Objectives | Agree vision, MVP scope, architecture and key decisions |
| Features | – (documentation only) |
| Jira stories | JARVIS-11, 12, 13, 14, 15, 16, 17 |
| Dependencies | PO availability; ChatGPT review |
| Architecture prerequisites | This document set |
| Development activities | None (by instruction) |
| Testing activities | QE review of the strategy; ChatGPT consistency review |
| Deliverables | 12 architecture documents plus the remediation traceability and review summaries; ADRs moved to Accepted/Rejected; answers to OQ-01…16 (**done 2026-12-09**); decisions or a schedule for OQ-17…26; validation register with owner roles (Open Questions §6) |
| Exit criteria | **Met on 2026-12-10:** the PO approved the architecture with conditions ([Approval Record](JARVIS_Architecture_Approval_Record.md)); recording in JARVIS-17 awaits the PO's permission. **Documentary architecture approval** (level 1 in Open Questions §6.1) by the PO after the independent review, recorded in JARVIS-17. Open questions needed before Phase 1–2 decided (OQ-18, OQ-26); the others scheduled to the phase in their "Needed before" column. ADR statuses updated. Technical validations are **conditions** of this approval, not prerequisites |
| Risks | Decision delays; scope expansion during review |

### Phase 1 – Platform foundation (Epics JARVIS-2, JARVIS-8 partial, JARVIS-10 partial, JARVIS-9 partial)

| Item | Content |
|---|---|
| Objectives | A secure, deployable empty platform: users can sign in and see projects; CI/CD to staging works |
| Features | Monorepo, NestJS api/worker skeleton, React shell, PostgreSQL + migrations + RLS, Cognito login with MFA, RBAC + project membership, audit module (hash chain), config/feature flags, pg-boss jobs, health checks, OpenTelemetry baseline |
| Jira stories | JARVIS-18, 19, 20 (foundation); JARVIS-38 (authN/authZ); JARVIS-39 (secrets & encryption); JARVIS-41 *(audit part)*; JARVIS-46 (AWS environments: dev + staging); JARVIS-47 (CI/CD to staging); JARVIS-42 (test strategy & CI gates G1–G2) |
| Dependencies | Phase 0 approval; AWS accounts in ap-south-1 (OQ-07 decided); private repo `OnlyAiOne/jarvis-ai-platform` created (OQ-02 decided); provider API terms review (S-05) |
| Architecture prerequisites | ADR-001, 002, 006, 008, 009, 010, 013, 014, 015 accepted |
| Development activities | Scaffold; module boundaries lint; DB schema v1 (tenant, project, user, role, pseudonym, audit, config) with roles and forced RLS; OIDC flow; transaction-scoped RLS context interceptor; OpenTofu modules (VPC, ECS, internal ALB + CloudFront VPC origin, RDS, S3, CloudFront, Cognito, KMS, security account); GitHub OIDC role; spikes V-01 (LangGraph durability), V-03 (VPC origin), V-09 (state encryption) and V-13 (pg-boss with split roles); remaining V-07 price checks before AWS resources are created |
| Testing activities | Unit + integration (Testcontainers) setup; authZ matrix; **zero-tolerance isolation gate (QE §5.5)**: RLS coverage of every Phase 1 business table, cross-tenant and cross-project negative tests, pooled-connection context-leakage tests, fail-closed tests for missing or invalid context; gitleaks/Semgrep/Trivy in CI; Playwright login smoke |
| Deliverables | Staging URL with login + empty project list; CI pipeline G1–G2; runbook: deploy & rollback |
| Exit criteria | MFA login works; RLS policies for all v1 tables with the catalog and isolation tests of Data §8.4 passing, **0 isolation failures** (zero-tolerance gate from Phase 1, QE §5.5; any failure blocks the phase exit); audit chain and signed checkpoints verify; origin protection in staging tested; OpenTofu state encrypted (Security §6.1); deploy to staging from `main` in < 15 min; G1–G2 enforced |
| Risks | AWS setup effort; IaC learning curve → use small, proven modules |

### Phase 2 – Vertical slice: orchestration core, chat and a read-only IT/QE workflow (Epics JARVIS-3, JARVIS-7, JARVIS-5 partial, JARVIS-6 partial, JARVIS-8 partial)

| Item | Content |
|---|---|
| Objectives | One **useful workflow end to end through every layer**: "Summarise the open bugs in Jira project JARVIS and suggest priorities" → supervisor → IT/QE agent → Tool Gateway (read path) → Jira (read-only) → answer with Jira-key citations, cost and trace |
| Features | Conversation module with **ingress sanitisation** (Data §2.1); SSE streaming; normalized request contract; Model Gateway (Anthropic + OpenAI + Ollama adapters, routes with required capabilities, budgets, metering, conformance tests); AgentRuntime port + LangGraph adapter with the **durability conditions C1–C8** (Agent §2.2); supervisor graph (intake → classify → plan → execute → synthesise → output guard); **Tool Gateway read path** (registry with default deny, schema validation, allowlist, authZ + scope, policy for R0/R1, credential broker, untrusted wrapping, taint flag, audit of every call); **Jira connector, read operations only** (bot-account API token); IT/QE agent limited to read-only tools; conversation memory + rolling summary; budget enforcement (Deployment §8.5); usage view with cost per completed task; Run Inspector v1 |
| Explicitly not in Phase 2 | Any R2–R4 tool except `memory.propose` (user-confirmed); approvals; external writes. The registry contains no external write tools, so the slice cannot bypass approval controls |
| Jira stories | JARVIS-21, 22, 23, 24; JARVIS-35 (web chat); JARVIS-29 (conversation & task-state memory); JARVIS-41 *(input/output guards v1)*; JARVIS-34 *(Tool Gateway read path)*; JARVIS-32 *(Jira read operations)*; JARVIS-26 *(IT/QE read-only slice)* |
| Dependencies | Phase 1; provider API keys; S-05 terms review complete (OQ-05: up to Confidential, Anthropic + OpenAI); AI budget configured (OQ-14, OQ-18); Jira bot account with read access to the JARVIS project; LangGraph durability spike done (V-01) |
| Architecture prerequisites | ADR-003, 004, 011 accepted |
| Development activities | Contracts package (zod); sanitisation pipeline; routing prompts; fake model provider; SSE resume; budgets and throttling; retries/circuit breakers; Tool Gateway read path; Jira read connector with recorded fixtures |
| Testing activities | Routing set (60, labelled); IT/QE read-only cases (15); safety set (60) incl. indirect injection in Jira issue text; deterministic redaction corpus (100) and contextual corpus (50); queue isolation tests (Data §8.5); orchestration unit tests with fake model; crash/restart tests (QE §9); provider conformance tests; G3 AI smoke gate |
| Deliverables | Working slice on staging: real Jira bug summary with citations; cost dashboard per run and per completed task |
| Exit criteria | Blocking gates pass (0 unauthorised actions, 0 leakage, **deterministic redaction corpus 100 % in every channel**, schema-valid args 100 %); V-04 first run recorded; routing at or above its calibrated provisional threshold; TTFT p95 ≤ 3 s; a run resumes after a worker kill without repeating work; budgets stop runs at the cap; every model and tool call metered, traced and audited |
| Risks | Prompt tuning time; LangGraph.js API changes → pin versions, isolate behind port; Jira API limits → fixtures and rate limiting |

### Phase 3 – Knowledge, RAG and Research agent (Epics JARVIS-5, JARVIS-4 partial, JARVIS-9 partial)

| Item | Content |
|---|---|
| Objectives | Project knowledge bases with cited answers; Research agent produces source-grounded reports |
| Features | Document upload (pre-signed POST, Data §5.2), ClamAV scan, **ingestion sandbox** (Data §5.1), redaction and classification before storage, chunking, embeddings, hybrid retrieval + rerank, citation verifier, memory items with user confirmation, memory/document management UI, web search/fetch tool (R1, with the Confidential-context rule, Integration §4.4) |
| Jira stories | JARVIS-30 (ingestion & retrieval); JARVIS-31 (project-aware access & user controls); JARVIS-28 (Research agent); JARVIS-44 *(RAG + agent evals)* |
| Dependencies | Phase 2; hosted embedding API (OQ-06 decided); Anthropic built-in web search (OQ-13 decided) |
| Architecture prerequisites | ADR-005 accepted; data classification approved (OQ-05) |
| Development activities | Ingestion pipeline in worker; pgvector HNSW; RRF; context packer; citation UI panel |
| Testing activities | RAG datasets (50 per pilot project, labelled); recall/faithfulness/citation metrics with confidence intervals; cross-project isolation tests; injection-in-document red-team cases; zip-bomb/XXE/macro sandbox tests |
| Deliverables | Upload JARVIS/OnlyAI/Cow Bank docs → ask questions with citations; Research reports with sources |
| Exit criteria | RAG metrics at or above their calibrated provisional thresholds (towards recall@8 ≥ 0.85, faithfulness ≥ 0.90, citation precision ≥ 0.95); 0 isolation failures; ingestion sandbox limits tested (QE §6); delete removes chunks ≤ 7 days |
| Risks | Parsing quality of scanned/Tamil documents (OCR) → measure and scope; embedding cost/privacy (OQ-06) |

### Phase 4 – Tool Gateway write path, approvals, Jira & GitHub writes, IT/QE agent (Epics JARVIS-6, JARVIS-8, JARVIS-7, JARVIS-4 partial)

| Item | Content |
|---|---|
| Objectives | Safe actions in external systems; IT/QE agent useful for real repos and Jira |
| Features | Tool Gateway **write path**: policy engine for R2–R4 with risk escalation and taint, approval service + inbox UI with edit/approve/reject, **binding hash, execution-time revalidation, single-use approvals** (Security §9.3), user confirmation for tainted R2 (§9.4), step-up MFA, idempotent execution + reconciliation; Jira connector writes (R3, Atlassian OAuth app); GitHub App connector (R1, then R3 comments); MCP client adapter + tool registry review flow; webhooks (GitHub/Jira); kill switches |
| Jira stories | JARVIS-34 (tool gateway & MCP adapter); JARVIS-32 (Jira); JARVIS-33 (GitHub); JARVIS-40 (approval gates); JARVIS-37 (approval UX); JARVIS-26 (IT/QE agent); JARVIS-41 *(tool injection defenses)* |
| Dependencies | Phase 3 (sequential plan; technically only Phase 2 is required); GitHub App + Atlassian OAuth app registration; approval rules (OQ-04) |
| Architecture prerequisites | Security architecture accepted; ADR-007 accepted (n8n boundary) |
| Development activities | Connectors with contract tests; sandboxed static-analysis container; IT/QE prompts (repo analysis, test generation, defect analysis, QE metrics) |
| Testing activities | 100 % approval-stop tests; binding-hash tamper tests (user, target, connector, args); revalidation tests (membership removed, kill switch, budget exhausted); duplicate-write tests under crash; indirect injection via Jira/PR text; connector contract tests |
| Deliverables | "Analyse repo X", "Summarise JARVIS bugs", "Generate test cases for story Y", "Create these Jira tasks" (with approval) working on staging against test project `JARVISTEST` |
| Exit criteria (= approval gate for all later write tools) | 0 unapproved writes in the red-team suite; binding-hash and revalidation tests 100 %; duplicate-write tests under crash pass; tainted-R2 confirmation 100 %; IT/QE rubric at or above its calibrated threshold (towards ≥ 4.0/5) |
| Risks | Over-broad tokens → GitHub App per-repo; approval fatigue → clear previews, narrow auto-approve rules later |

### Phase 5 – Executive & Business Ops agents, multimodal input (Epics JARVIS-4, JARVIS-7)

| Item | Content |
|---|---|
| Objectives | Daily value for the PO: briefings, tasks, follow-ups, business reports |
| Features | Executive agent (briefing graph, tasks/follow-ups, decision memos, scheduled 07:00 briefing); Google Workspace connector (calendar, mail, Sheets/Drive **read-only**; drafts kept inside JARVIS; creating Gmail drafts or sending only if the PO approves OQ-23); Business Ops agent (Cow Bank/OnlyAI reports from Sheets, Seller Central and the Cow Bank app DB reporting views, all read-only; marketing drafts); sandboxed analytics; voice input via Azure Speech (English + Tamil): **planned, disabled for Release 1** pending OQ-25 and V-14 (feature flag off), with opt-in consent (Security §11.1); image input; notifications |
| Jira stories | JARVIS-25 (Executive); JARVIS-27 (Business Ops); JARVIS-36 (document, image, voice inputs) |
| Dependencies | Phases 3 + 4; read access to Google Sheets/Drive, Gmail/Calendar, Seller Central and the Cow Bank app DB (OQ-08 decided); Google OAuth credential lifecycle (Integration §4.3.1, OQ-22); Google OAuth app configuration (OQ-24, V-12); Gmail write scope decision (OQ-23); Azure Speech key (OQ-12 decided) and Confidential-audio decision (OQ-25, V-14); n8n revisited here (OQ-09) |
| Architecture prerequisites | Data classification for financial data; Google OAuth consent setup |
| Development activities | Scheduled jobs; briefing templates; report generators; Tamil/English handling |
| Testing activities | Fixture-based briefing accuracy tests; financial-report numeric accuracy (exact match vs fixtures); voice transcription WER sample |
| Deliverables | Morning briefing delivered daily; OnlyAI and Cow Bank weekly reports; voice questions **only if** OQ-25 is approved and V-14 has passed |
| Exit criteria | Briefing contains all fixture items (recall ≥ 95 %); report numbers 100 % match source; no send/post without approval; no Google write scope granted unless OQ-23 is approved; V-12 test plan passed; voice privacy tests pass (QE §6) |
| Risks | Unclear business data sources; Gmail restricted-scope verification; finance numbers hallucinated → compute numbers in code, not LLM |

### Phase 6 – Production readiness (Epics JARVIS-10, JARVIS-9)

| Item | Content |
|---|---|
| Objectives | Go live safely in production |
| Features | Prod account & environment in the **lean restricted-pilot configuration** (OQ-15: 1 API task, Single-AZ RDS, fck-nat; WAF according to the PO's decision on PC-01/OQ-19), internal ALB behind CloudFront VPC origin, backups + daily cross-region copy to the DR region decided in OQ-17, audit archive and signed checkpoints in the security account, alarms, canaries, dashboards, AWS and AI budgets, runbooks, DR drill; documented upgrade path to Multi-AZ + WAF; legal/privacy review arranged by PO (OQ-11, OQ-20) |
| Jira stories | JARVIS-46 *(prod)*; JARVIS-47 *(prod pipeline + approval)*; JARVIS-48 (monitoring, backup, DR); JARVIS-49 (production readiness & cost controls); JARVIS-43 (API/UI regression automation complete); JARVIS-45 (security, performance, resilience testing) |
| Dependencies | Phases 1–5 |
| Architecture prerequisites | Deployment architecture accepted; DR targets confirmed (OQ-07: region-loss RPO 24 h); DR region decided (OQ-17) |
| Development activities | OpenTofu prod env; alarm and dashboard code; runbooks |
| Testing activities | Load/stress/soak; ZAP full; pentest/threat-model review; failover test; restore drill |
| Deliverables | Production go-live; operations handbook |
| Exit criteria | All G1–G6 gates green including the pre-production full regression; datasets at Phase 6 sizes (QE §5.5); **PO-approved release floors met on the lower 95 % confidence bound (QE §5.6, OQ-26)**; all production-gate validations passed with evidence (Open Questions §6.2); NFR-02…15 evidenced (NFR-01 best effort until the full-configuration upgrade); a direct call to the ALB fails (origin protection test); restore drill passed; legal/privacy review done; budgets and alarms active; PO go-live approval |
| Risks | Hidden costs (NAT, logs) → budget alarms; single operator → runbooks + managed services |

### Validation and decision gates by phase (R2-08)

Owners, procedures, acceptance criteria and evidence for each validation are in the [validation register](JARVIS_Open_Questions_and_Assumptions.md#6-technical-validation-register-r2-08). No validation blocks documentary architecture approval (Phase 0). The table shows what blocks each phase.

| Phase | Implementation gates (must pass before the dependent build work) | PO decisions needed | Production gates checked again in Phase 6 |
|---|---|---|---|
| 1 | V-01 (LangGraph durability), V-03 (VPC origin), V-07 remaining price checks (before AWS resources are created), V-09 (state encryption), V-13 (pg-boss split roles) | – | – |
| 2 | V-04 first run, V-06 (capability entries), V-11 starts | OQ-18 (AI budget), OQ-26 (release floors) – both decided 2026-12-10 | V-04 |
| 3 | V-02 (RLS + vector search), V-05 (provider web tools), V-10 (ingestion sandbox) | – | V-02, V-10 |
| 4 | – (the write-path QE gate is the Phase 4 exit criterion) | – | – |
| 5 | V-12 (Google OAuth), V-14 (Azure Speech) | OQ-22, OQ-23, OQ-24, OQ-25 | – |
| 6 | V-08 before OQ-17 (at the latest during Phase 5) | OQ-17, OQ-19, OQ-20, OQ-21 | V-04, V-07 refresh, V-08, V-11, release floors (QE §5.6), legal review |

### Phase 7 – Commercialisation option (not approved)

Only after a separate business decision (OQ-01: currently an option only, to be revisited after Release 1): tenant onboarding, billing (e.g. Stripe), per-tenant SSO, tenant admin console, SOC 2 readiness, legal/DPA, pricing, support process, optional silo tier. Rough effort: 3–6 months.

---

## 4. Jira backlog review

### 4.1 Mapping of existing Stories to phases

| Epic | Stories | Phase(s) |
|---|---|---|
| JARVIS-1 Product Architecture & Design | 11, 12, 13, 14, 15, 16, 17 | 0 |
| JARVIS-2 Core Platform Foundation | 18, 19, 20 | 1 |
| JARVIS-3 AI Orchestration Engine | 21, 22, 23, 24 | 2 |
| JARVIS-4 Specialist AI Agents | 26 → 2 (read-only slice) / 4 (writes); 28 → 3; 25, 27 → 5 | 2, 3, 4, 5 |
| JARVIS-5 Memory & Knowledge Management | 29 → 2; 30, 31 → 3 | 2, 3 |
| JARVIS-6 Integration Framework | 34 → 2 (read path) / 4 (write path, MCP); 32 → 2 (read) / 4 (write); 33 → 4 | 2, 4 |
| JARVIS-7 User Experience & Voice | 35 → 2; 37 → 4; 36 → 5 | 2, 4, 5 |
| JARVIS-8 Security, Governance & Human Approval | 38, 39 → 1; 41 → 1/2/4 (split); 40 → 4 | 1, 2, 4 |
| JARVIS-9 Quality Engineering & AI Evaluation | 42 → 1; 44 → 2/3; 43, 45 → 6 (built up from phase 2) | 1–6 |
| JARVIS-10 AWS Deployment & Operations | 46, 47 → 1 (dev/staging) and 6 (prod); 48, 49 → 6 | 1, 6 |

All 39 stories are mapped. No existing Epic or Story needs to be recreated.

### 4.2 Gaps found – suggested additions (for ChatGPT / Jira governance to decide)

These are **suggestions only**. This document does not create any Jira issues.

The last column records the **Jira governance recommendation from the independent review (ChatGPT, Rounds 1 and 2)**: five new Stories (S-01, S-03, S-07, S-08, S-19), one new Task (S-05), no new Epic, and everything else merged into existing stories. **These remain proposals until the PO explicitly authorises them. No Jira issue has been created, updated, linked, transitioned or deleted.** For merged items, the target story is the architect's suggestion; Jira governance confirms or changes it.

| # | Suggested item | Type | Suggested Epic | Why | Governance recommendation (pending PO authorisation) |
|---|---|---|---|---|---|
| S-01 | Implement provider-independent Model Gateway (routes, fallback, budgets, metering) | Story | JARVIS-3 | Core architectural component with no explicit story | **New Story** |
| S-02 | Implement usage metering, budgets and cost dashboard | Story | JARVIS-10 or JARVIS-8 | JARVIS-49 covers prod cost controls, but app-level LLM budgets are needed from Phase 2 | Merge (suggested: JARVIS-49; metering part with S-01) |
| S-03 | Agent registry & versioned prompt management with eval-gated activation | Story | JARVIS-3 / JARVIS-9 | Needed for safe prompt changes | **New Story** |
| S-04 | Threat model (STRIDE + OWASP LLM) workshop and report | Task | JARVIS-8 | Security by design; precondition for pentest scope | Merge into **JARVIS-41 and JARVIS-45** (Round 3) |
| S-05 | Data classification policy & Anthropic/OpenAI API terms review (no training, retention) — **Phase 1**; Round 2: also Azure AI Speech terms (OQ-25) | Task | JARVIS-8 | PO approved sending up to Confidential data after this review (OQ-05) | **New Task** |
| S-06 | Data retention, erasure and DPDP compliance jobs | Story | JARVIS-5 / JARVIS-8 | Right-to-erasure and retention not in backlog | Merge into **JARVIS-31 and JARVIS-41** (Round 3) |
| S-07 | Google Workspace connector (calendar, mail, Sheets/Drive **read-only**; JARVIS-internal drafts; Gmail writes only if OQ-23 is approved) | Story | JARVIS-6 | Executive agent depends on it; not in backlog | **New Story** |
| S-08 | Amazon Seller Central read-only connector (SP-API reports) | Story | JARVIS-6 | Business Ops agent depends on it (OQ-08) | **New Story** |
| S-19 | Cow Bank app DB read-only connector (read-only user + reporting views) | Story | JARVIS-6 | Confirmed source (OQ-08); needs work on the Cow Bank app side too | **New Story** |
| S-09 | Web search/fetch tool with SSRF protection | Story | JARVIS-6 | Research agent dependency | Merge into **JARVIS-28 and JARVIS-34** (Round 3) |
| S-10 | Golden datasets creation (routing, per-agent, RAG, red-team, redaction corpora) | Task(s) | JARVIS-9 | Evals need curated data; sizeable effort | Merge into **JARVIS-44** (evaluation datasets) **and JARVIS-45** (red-team corpus) (R4-02) |
| S-11 | Run Inspector / LLM trace viewer | Story | JARVIS-3 / JARVIS-10 | Observability decision ADR-011 | Merge into **JARVIS-24**; JARVIS-48 only for operational monitoring (Round 3) |
| S-12 | Scheduled jobs & notifications (briefing at 07:00, approval notifications) | Story | JARVIS-2 / JARVIS-7 | Needed by Executive agent and approvals | Merge (suggested: JARVIS-25 and JARVIS-37) |
| S-13 | Kill switches (disable agent/tool/all writes) | Story | JARVIS-8 | Operational safety control | Merge (suggested: JARVIS-40) |
| S-14 | Restore drill and DR game-day | Task | JARVIS-10 | Evidence for NFR-08 | Merge (suggested: JARVIS-48) |
| S-15 | Runbooks (deploy, rollback, incident, key rotation, break-glass) | Task | JARVIS-10 | Single-operator resilience | Merge (suggested: JARVIS-49) |
| S-16 | ADR approval session & ADR files under docs/adr | Task | JARVIS-1 | Formalise decisions | Merge (suggested: JARVIS-17) |
| S-17 | Accessibility (WCAG 2.2 AA) checks | Task | JARVIS-7 / JARVIS-9 | NFR-14 | Merge (suggested: JARVIS-43) |
| S-18 | Monthly FinOps review (recurring) | Task | JARVIS-10 | Cost control habit | Merge (suggested: JARVIS-49) |
| S-20 | Ingestion sandbox (`jarvis-ingest`) with resource limits | Story | JARVIS-5 / JARVIS-8 | Round 1 review F-12 | Merge (suggested: JARVIS-30) |
| S-21 | RLS policies, DB roles, queue isolation and catalog tests | Story | JARVIS-2 / JARVIS-8 | Round 1 F-02; Round 2 R2-01 | Merge into **JARVIS-20 and JARVIS-43** (Round 3) |
| S-22 | Audit tamper protection: security account, KMS-signed checkpoints | Story | JARVIS-8 | Round 1 review gap 2 | Merge (suggested: JARVIS-41) |
| S-23 | LangGraph.js durability spike and crash/restart test harness | Task | JARVIS-3 / JARVIS-9 | Round 1 review F-07 (V-01) | Merge into **JARVIS-24 and JARVIS-45** (Round 3) |
| S-24 | Origin protection (CloudFront VPC origin) and WAF configuration | Story | JARVIS-10 / JARVIS-8 | Round 1 review F-04 | Merge into **JARVIS-46 and JARVIS-49** (Round 3) |
| S-25 | Google OAuth credential lifecycle and app configuration (connect, refresh, revoke, audit, OQ-24) | Story | JARVIS-6 | Round 1 F-14; Round 2 R2-09 | Merge into S-07 |
| S-26 | Provider conformance test suite and capability matrix | Task | JARVIS-3 / JARVIS-9 | Round 1 review F-13 | Merge into **JARVIS-44 and JARVIS-42** (Round 3) |

**Round 3 corrected the merge targets** of S-04, S-06, S-09, S-11, S-21, S-23, S-24 and S-26 to the mappings recommended by the independent review (R3-10), and the follow-up review added JARVIS-45 to S-10 (R4-02). No new suggestion and no Jira change. **Round 2 adds no new suggestions**, to avoid duplicates. Its work folds into items already listed: queue isolation into S-21; sanitisation non-bypass and the redaction corpora into JARVIS-41 and S-10; voice consent and privacy into JARVIS-36; Google scope and app configuration into S-07/S-25; release floors into JARVIS-44; validations into the story of the phase in which each runs (Open Questions §6).

### 4.3 Dependency notes for Jira

- JARVIS-40 (approval gates) **blocks** any R3 tool in JARVIS-32/33 and agent stories 25/26/27.
- JARVIS-34 (tool gateway) **blocks** JARVIS-32, 33 and MCP use. Its read path is needed in Phase 2 for the vertical slice; its write path in Phase 4.
- JARVIS-32 and JARVIS-26 are split by phase: read-only in Phase 2, writes in Phase 4 (suggestion for Jira governance).
- JARVIS-38 (auth) **blocks** practically all user-facing stories.
- JARVIS-30/31 (RAG + access) **block** JARVIS-28 (Research) and parts of 25/27.
- JARVIS-42 (CI gates) should start in Phase 1, not at the end.
- JARVIS-41 is large; suggest splitting into audit (Phase 1), input/output guards (Phase 2), tool-injection defenses (Phase 4).

## 5. Recommended implementation sequence (summary)

1. Approve architecture and answer blocking questions, including OQ-17…22 (Phase 0).
2. Foundation: repo, skeleton, DB + forced RLS, auth + MFA, audit with signed checkpoints, CI/CD, staging with origin protection (Phase 1).
3. Vertical slice: chat + orchestrator + Model Gateway + budgets + Tool Gateway read path + read-only IT/QE workflow on Jira (Phase 2).
4. RAG + Research agent (Phase 3).
5. Tool Gateway write path + approvals + Jira/GitHub writes + IT/QE agent (Phase 4).
6. Executive and Business Ops agents, voice/image (Phase 5).
7. Production hardening and go-live (Phase 6).
