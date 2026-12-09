# JARVIS – Implementation Roadmap

| Field | Value |
|---|---|
| Version | 0.1 – Draft for review |
| Status | Proposed — PO answered all open questions on 2026-12-09; development starts only after formal architecture approval |
| Jira | Project `JARVIS`: Epics JARVIS-1…10, Stories JARVIS-11…49 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Sequencing principles

1. **Safety rails before power.** Auth, audit, Tool Gateway and approvals exist before any agent can write to an external system.
2. **One agent end-to-end before four agents halfway.** Phase 2 ships one useful agent through the full stack.
3. **Read before write.** Integrations start read-only (R1). Writes (R3) are enabled only after the approval workflow passes its QE gate.
4. **Evals grow with features.** Every phase adds eval datasets for what it ships.
5. **Each phase ends in a demo-able, deployed increment** with exit criteria.

Durations are **indicative** (one developer + AI assistance). They will be re-estimated by Jira governance.

## 2. Phase overview and dependencies

```mermaid
flowchart LR
    P0["Phase 0<br/>Architecture approval<br/>JARVIS-1"] --> P1["Phase 1<br/>Platform foundation<br/>JARVIS-2, 8, 10, 9"]
    P1 --> P2["Phase 2<br/>Orchestration core + chat<br/>+ first agent<br/>JARVIS-3, 7, 5, 8"]
    P2 --> P3["Phase 3<br/>Knowledge, RAG<br/>+ Research agent<br/>JARVIS-5, 4, 9"]
    P2 --> P4["Phase 4<br/>Tool Gateway, approvals,<br/>Jira + GitHub, IT/QE agent<br/>JARVIS-6, 8, 7, 4"]
    P3 --> P5["Phase 5<br/>Executive + Business Ops,<br/>voice/image<br/>JARVIS-4, 7"]
    P4 --> P5
    P5 --> P6["Phase 6<br/>Production readiness<br/>JARVIS-10, 9"]
    P6 --> P7["Phase 7 - not approved<br/>Commercialisation option"]
```

**Explanation.** Phase 0 (this document set) gates everything. Phase 1 builds the foundation: repo, skeleton, DB, auth, audit, CI/CD and AWS environments. Phase 2 delivers the orchestration core and chat UI with one simple agent path. After Phase 2, Phases 3 and 4 can run **in parallel**: knowledge/RAG does not depend on external-write integrations. Phase 5 needs both, because the Executive agent combines memory, Jira/GitHub signals and approvals. Phase 6 hardens for production. Phase 7 is only an option.

| Phase | Indicative duration | Cumulative |
|---|---|---|
| 0 Architecture approval | 1–2 weeks (review cycles) | week 2 |
| 1 Platform foundation | 3–4 weeks | week 6 |
| 2 Orchestration core + chat | 4–5 weeks | week 11 |
| 3 Knowledge & Research (parallel with 4) | 3–4 weeks | week 15 |
| 4 Integrations & IT/QE (parallel with 3) | 4–5 weeks | week 16 |
| 5 Executive & Business Ops | 4–5 weeks | week 21 |
| 6 Production readiness | 2–3 weeks | week 24 |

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
| Deliverables | 12 architecture documents; ADRs moved to Accepted/Rejected; answers to all open questions (**done 2026-12-09**) |
| Acceptance criteria | PO sign-off recorded in JARVIS-17; Phase 1–2 blocking open questions answered (or defaults accepted); ADR statuses updated |
| Risks | Decision delays; scope expansion during review |

### Phase 1 – Platform foundation (Epics JARVIS-2, JARVIS-8 partial, JARVIS-10 partial, JARVIS-9 partial)

| Item | Content |
|---|---|
| Objectives | A secure, deployable empty platform: users can sign in and see projects; CI/CD to staging works |
| Features | Monorepo, NestJS api/worker skeleton, React shell, PostgreSQL + migrations + RLS, Cognito login with MFA, RBAC + project membership, audit module (hash chain), config/feature flags, pg-boss jobs, health checks, OpenTelemetry baseline |
| Jira stories | JARVIS-18, 19, 20 (foundation); JARVIS-38 (authN/authZ); JARVIS-39 (secrets & encryption); JARVIS-41 *(audit part)*; JARVIS-46 (AWS environments: dev + staging); JARVIS-47 (CI/CD to staging); JARVIS-42 (test strategy & CI gates G1–G2) |
| Dependencies | Phase 0 approval; AWS accounts in ap-south-1 (OQ-07 decided); private repo `OnlyAiOne/jarvis-ai-platform` created (OQ-02 decided); provider API terms review (S-05) |
| Architecture prerequisites | ADR-001, 002, 006, 008, 009, 010, 013, 014, 015 accepted |
| Development activities | Scaffold; module boundaries lint; DB schema v1 (tenant, project, user, role, audit, config); OIDC flow; RLS interceptor; OpenTofu modules (VPC, ECS, RDS, S3, CloudFront, Cognito, KMS); GitHub OIDC role |
| Testing activities | Unit + integration (Testcontainers) setup; authZ matrix & RLS isolation tests; gitleaks/Semgrep/Trivy in CI; Playwright login smoke |
| Deliverables | Staging URL with login + empty project list; CI pipeline G1–G2; runbook: deploy & rollback |
| Acceptance criteria | MFA login works; a user sees only member projects (RLS test passes); audit chain verifies; deploy to staging from `main` in < 15 min; G1–G2 enforced |
| Risks | AWS setup effort; IaC learning curve → use small, proven modules |

### Phase 2 – Orchestration core + chat + first agent path (Epics JARVIS-3, JARVIS-7, JARVIS-5 partial)

| Item | Content |
|---|---|
| Objectives | User chats with JARVIS; supervisor classifies, plans and answers with streaming; cost and traces are visible |
| Features | Conversation module; SSE streaming; normalized request contract; Model Gateway (Anthropic + OpenAI + Ollama adapters, routes, budgets, metering); AgentRuntime port + LangGraph adapter; supervisor graph (intake → classify → plan → execute → synthesise); checkpoints in PostgreSQL; guardrails v1; conversation memory + rolling summary; usage view; Run Inspector v1 |
| Jira stories | JARVIS-21, 22, 23, 24; JARVIS-35 (web chat); JARVIS-29 (conversation & task-state memory); JARVIS-41 *(injection defenses v1)* |
| Dependencies | Phase 1; provider API keys; S-05 terms review complete (OQ-05: up to Confidential, Anthropic + OpenAI); $150/month cap configured (OQ-14) |
| Architecture prerequisites | ADR-003, 004, 011 accepted |
| Development activities | Contracts package (zod); routing prompts; fake model provider; SSE resume; budgets; retries/circuit breakers |
| Testing activities | Routing golden set (≥ 200); orchestration unit tests with fake model; resilience tests (kill task mid-stream); G3 AI smoke gate |
| Deliverables | Working chat on staging with general Q&A and routed "agent stubs"; cost dashboard per run |
| Acceptance criteria | Routing accuracy ≥ 95 %; TTFT p95 ≤ 3 s; run resumes after worker restart; budgets stop runs; every model call metered and traced |
| Risks | Prompt tuning time; LangGraph.js API changes → pin versions, isolate behind port |

### Phase 3 – Knowledge, RAG and Research agent (Epics JARVIS-5, JARVIS-4 partial, JARVIS-9 partial)

| Item | Content |
|---|---|
| Objectives | Project knowledge bases with cited answers; Research agent produces source-grounded reports |
| Features | Document upload (pre-signed S3), ClamAV scan, parsing, classification, redaction, chunking, embeddings, hybrid retrieval + rerank, citation verifier, memory items with user confirmation, memory/document management UI, web search/fetch tool (R1) |
| Jira stories | JARVIS-30 (ingestion & retrieval); JARVIS-31 (project-aware access & user controls); JARVIS-28 (Research agent); JARVIS-44 *(RAG + agent evals)* |
| Dependencies | Phase 2; hosted embedding API (OQ-06 decided); Anthropic built-in web search (OQ-13 decided) |
| Architecture prerequisites | ADR-005 accepted; data classification approved (OQ-05) |
| Development activities | Ingestion pipeline in worker; pgvector HNSW; RRF; context packer; citation UI panel |
| Testing activities | RAG datasets (≥ 150 per pilot project); recall/faithfulness/citation metrics; cross-project isolation tests; injection-in-document red-team cases |
| Deliverables | Upload JARVIS/OnlyAI/Cow Bank docs → ask questions with citations; Research reports with sources |
| Acceptance criteria | Recall@8 ≥ 0.85; faithfulness ≥ 0.90; citation precision ≥ 0.95; 0 isolation failures; delete removes chunks ≤ 7 days |
| Risks | Parsing quality of scanned/Tamil documents (OCR) → measure and scope; embedding cost/privacy (OQ-06) |

### Phase 4 – Tool Gateway, approvals, Jira & GitHub, IT/QE agent (Epics JARVIS-6, JARVIS-8, JARVIS-7, JARVIS-4 partial)

| Item | Content |
|---|---|
| Objectives | Safe actions in external systems; IT/QE agent useful for real repos and Jira |
| Features | Tool Gateway (PEP), policy engine (risk tiers), credential broker, approval service + inbox UI with edit/approve/reject, step-up MFA, idempotent execution + reconciliation, Jira connector (R1 then R3), GitHub App connector (R1 then R3 comments), MCP client adapter + tool registry review flow, webhooks (GitHub/Jira) |
| Jira stories | JARVIS-34 (tool gateway & MCP adapter); JARVIS-32 (Jira); JARVIS-33 (GitHub); JARVIS-40 (approval gates); JARVIS-37 (approval UX); JARVIS-26 (IT/QE agent); JARVIS-41 *(tool injection defenses)* |
| Dependencies | Phase 2; GitHub App + Atlassian OAuth app registration; approval rules (OQ-04) |
| Architecture prerequisites | Security architecture accepted; ADR-007 accepted (n8n boundary) |
| Development activities | Connectors with contract tests; sandboxed static-analysis container; IT/QE prompts (repo analysis, test generation, defect analysis, QE metrics) |
| Testing activities | 100 % approval-stop tests; payload-hash tamper tests; duplicate-write tests under crash; indirect injection via Jira/PR text; connector contract tests |
| Deliverables | "Analyse repo X", "Summarise JARVIS bugs", "Generate test cases for story Y", "Create these Jira tasks" (with approval) working on staging against test project `JARVISTEST` |
| Acceptance criteria | 0 unapproved writes in red-team suite; approval → execution hash match 100 %; IT/QE rubric ≥ 4.0/5 |
| Risks | Over-broad tokens → GitHub App per-repo; approval fatigue → clear previews, narrow auto-approve rules later |

### Phase 5 – Executive & Business Ops agents, multimodal input (Epics JARVIS-4, JARVIS-7)

| Item | Content |
|---|---|
| Objectives | Daily value for the PO: briefings, tasks, follow-ups, business reports |
| Features | Executive agent (briefing graph, tasks/follow-ups, decision memos, scheduled 07:00 briefing); Google Workspace connector (calendar/mail read, drafts, Sheets/Drive read); Business Ops agent (Cow Bank/OnlyAI reports from Sheets, Seller Central and the Cow Bank app DB reporting views, all read-only; marketing drafts); sandboxed analytics; voice input via Azure Speech (English + Tamil) and image input; notifications |
| Jira stories | JARVIS-25 (Executive); JARVIS-27 (Business Ops); JARVIS-36 (document, image, voice inputs) |
| Dependencies | Phases 3 + 4; read access to Google Sheets/Drive, Gmail/Calendar, Seller Central and the Cow Bank app DB (OQ-08 decided); Azure Speech key (OQ-12 decided); n8n revisited here (OQ-09) |
| Architecture prerequisites | Data classification for financial data; Google OAuth consent setup |
| Development activities | Scheduled jobs; briefing templates; report generators; Tamil/English handling |
| Testing activities | Fixture-based briefing accuracy tests; financial-report numeric accuracy (exact match vs fixtures); voice transcription WER sample |
| Deliverables | Morning briefing delivered daily; OnlyAI and Cow Bank weekly reports; voice questions |
| Acceptance criteria | Briefing contains all fixture items (recall ≥ 95 %); report numbers 100 % match source; no send/post without approval |
| Risks | Unclear business data sources; Gmail restricted-scope verification; finance numbers hallucinated → compute numbers in code, not LLM |

### Phase 6 – Production readiness (Epics JARVIS-10, JARVIS-9)

| Item | Content |
|---|---|
| Objectives | Go live safely in production |
| Features | Prod account & environment in the **lean go-live configuration** (OQ-15: 1 API task, Single-AZ RDS, fck-nat, no WAF), backups + daily cross-region copy, alarms, canaries, dashboards, cost budgets, runbooks, DR drill; documented upgrade path to Multi-AZ + WAF; legal/privacy review arranged by PO (OQ-11) |
| Jira stories | JARVIS-46 *(prod)*; JARVIS-47 *(prod pipeline + approval)*; JARVIS-48 (monitoring, backup, DR); JARVIS-49 (production readiness & cost controls); JARVIS-43 (API/UI regression automation complete); JARVIS-45 (security, performance, resilience testing) |
| Dependencies | Phases 1–5 |
| Architecture prerequisites | Deployment architecture accepted; DR targets confirmed (OQ-07: region-loss RPO 24 h) |
| Development activities | OpenTofu prod env; alarm and dashboard code; runbooks |
| Testing activities | Load/stress/soak; ZAP full; pentest/threat-model review; failover test; restore drill |
| Deliverables | Production go-live; operations handbook |
| Acceptance criteria | All G1–G6 gates green; NFR-02…15 evidenced (NFR-01 best effort until the full-configuration upgrade); restore drill passed; legal/privacy review done; budgets and alarms active; PO go-live approval |
| Risks | Hidden costs (NAT, logs) → budget alarms; single operator → runbooks + managed services |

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
| JARVIS-4 Specialist AI Agents | 28 → 3; 26 → 4; 25, 27 → 5 | 3, 4, 5 |
| JARVIS-5 Memory & Knowledge Management | 29 → 2; 30, 31 → 3 | 2, 3 |
| JARVIS-6 Integration Framework | 32, 33, 34 | 4 |
| JARVIS-7 User Experience & Voice | 35 → 2; 37 → 4; 36 → 5 | 2, 4, 5 |
| JARVIS-8 Security, Governance & Human Approval | 38, 39 → 1; 41 → 1/2/4 (split); 40 → 4 | 1, 2, 4 |
| JARVIS-9 Quality Engineering & AI Evaluation | 42 → 1; 44 → 2/3; 43, 45 → 6 (built up from phase 2) | 1–6 |
| JARVIS-10 AWS Deployment & Operations | 46, 47 → 1 (dev/staging) and 6 (prod); 48, 49 → 6 | 1, 6 |

All 39 stories are mapped. No existing Epic or Story needs to be recreated.

### 4.2 Gaps found – suggested additions (for ChatGPT / Jira governance to decide)

These are **suggestions only**. This document does not create any Jira issues.

| # | Suggested item | Type | Suggested Epic | Why |
|---|---|---|---|---|
| S-01 | Implement provider-independent Model Gateway (routes, fallback, budgets, metering) | Story | JARVIS-3 | Core architectural component with no explicit story |
| S-02 | Implement usage metering, budgets and cost dashboard | Story | JARVIS-10 or JARVIS-8 | JARVIS-49 covers prod cost controls, but app-level LLM budgets are needed from Phase 2 |
| S-03 | Agent registry & versioned prompt management with eval-gated activation | Story | JARVIS-3 / JARVIS-9 | Needed for safe prompt changes |
| S-04 | Threat model (STRIDE + OWASP LLM) workshop and report | Task | JARVIS-8 | Security by design; precondition for pentest scope |
| S-05 | Data classification policy & Anthropic/OpenAI API terms review (no training, retention) — **Phase 1** | Task | JARVIS-8 | PO approved sending up to Confidential data after this review (OQ-05) |
| S-06 | Data retention, erasure and DPDP compliance jobs | Story | JARVIS-5 / JARVIS-8 | Right-to-erasure and retention not in backlog |
| S-07 | Google Workspace connector (calendar, mail read, drafts, Sheets/Drive read) | Story | JARVIS-6 | Executive agent depends on it; not in backlog |
| S-08 | Amazon Seller Central read-only connector (SP-API reports) | Story | JARVIS-6 | Business Ops agent depends on it (OQ-08) |
| S-19 | Cow Bank app DB read-only connector (read-only user + reporting views) | Story | JARVIS-6 | Confirmed source (OQ-08); needs work on the Cow Bank app side too |
| S-09 | Web search/fetch tool with SSRF protection | Story | JARVIS-6 | Research agent dependency |
| S-10 | Golden datasets creation (routing, per-agent, RAG, red-team) | Task(s) | JARVIS-9 | Evals need curated data; sizeable effort |
| S-11 | Run Inspector / LLM trace viewer | Story | JARVIS-3 / JARVIS-10 | Observability decision ADR-011 |
| S-12 | Scheduled jobs & notifications (briefing at 07:00, approval notifications) | Story | JARVIS-2 / JARVIS-7 | Needed by Executive agent and approvals |
| S-13 | Kill switches (disable agent/tool/all writes) | Story | JARVIS-8 | Operational safety control |
| S-14 | Restore drill and DR game-day | Task | JARVIS-10 | Evidence for NFR-08 |
| S-15 | Runbooks (deploy, rollback, incident, key rotation, break-glass) | Task | JARVIS-10 | Single-operator resilience |
| S-16 | ADR approval session & ADR files under docs/adr | Task | JARVIS-1 | Formalise decisions |
| S-17 | Accessibility (WCAG 2.2 AA) checks | Task | JARVIS-7 / JARVIS-9 | NFR-14 |
| S-18 | Monthly FinOps review (recurring) | Task | JARVIS-10 | Cost control habit |

### 4.3 Dependency notes for Jira

- JARVIS-40 (approval gates) **blocks** any R3 tool in JARVIS-32/33 and agent stories 25/26/27.
- JARVIS-34 (tool gateway) **blocks** JARVIS-32, 33 and MCP use.
- JARVIS-38 (auth) **blocks** practically all user-facing stories.
- JARVIS-30/31 (RAG + access) **block** JARVIS-28 (Research) and parts of 25/27.
- JARVIS-42 (CI gates) should start in Phase 1, not at the end.
- JARVIS-41 is large; suggest splitting into audit (Phase 1), input/output guards (Phase 2), tool-injection defenses (Phase 4).

## 5. Recommended implementation sequence (summary)

1. Approve architecture and answer blocking questions (Phase 0).
2. Foundation: repo, skeleton, DB + RLS, auth + MFA, audit, CI/CD, staging (Phase 1).
3. Chat + orchestrator + Model Gateway + budgets + traces (Phase 2).
4. In parallel: RAG + Research agent (Phase 3) and Tool Gateway + approvals + Jira/GitHub + IT/QE agent (Phase 4).
5. Executive and Business Ops agents, voice/image (Phase 5).
6. Production hardening and go-live (Phase 6).
