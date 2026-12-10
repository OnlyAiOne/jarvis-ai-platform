# JARVIS – Solution Architecture Document (SAD)

| Field | Value |
|---|---|
| Document | JARVIS_Solution_Architecture_Document.md |
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-01, R3-02, R3-04, R3-09); 0.4 – Round 2 review remediation (R2-01…R2-11); Round 1: F-01…F-14 |
| Date | 2026-12-10 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply. OQ-01…16 answered and ADR-001…016 approved or accepted; ADR-017/018 and OQ-17, OQ-19…25 remain PENDING PO APPROVAL. Review history: [traceability matrix](JARVIS_Architecture_Remediation_Traceability_R3.md) |
| Author | Claude (Chief Solution Architect) |
| Reviewers | Product Owner (approver), ChatGPT (independent architecture & QE review) |
| Jira | Epic JARVIS-1, Stories JARVIS-11, JARVIS-13, JARVIS-17 |

This is the entry point to the JARVIS architecture set. Each section summarises a topic and links to the detailed document.

---

## 1. Executive summary

JARVIS is a **personal AI operating system**. A user talks to one assistant, and that assistant hands the work to specialist agents (Executive, IT & QE, Business Operations, Research). JARVIS is designed to be **secure, auditable and cheap to run**. It starts as a single-owner platform for the Product Owner, Cow Bank and OnlyAI. It is built so that it *could* become a multi-tenant commercial product later without a rewrite.

The proposed architecture:

1. **Modular monolith** in **TypeScript** (NestJS API + worker process from one codebase) behind a **React/Vite** single-page app.
2. **LangGraph.js** for agent orchestration, wrapped in our own orchestration port so the framework can be replaced.
3. A **Model Gateway** that hides which model provider is used (Anthropic, OpenAI, Amazon Bedrock, self-hosted Ollama/vLLM). It applies routing, fallback and budgets.
4. A **Tool Gateway** as the **only** path from agents to the outside world. Every Jira, GitHub, MCP, email or n8n action passes a policy check, risk tiering, human approval when needed, and audit logging.
5. **PostgreSQL 16 + pgvector** as the single system of record for relational data, memory, vectors and the job queue (pg-boss). There is no separate vector database, Redis or message broker in the MVP.
6. **AWS**: ECS Fargate (ARM/Graviton), RDS PostgreSQL, S3, CloudFront, Cognito, KMS, SSM Parameter Store / Secrets Manager, CloudWatch + OpenTelemetry. Infrastructure is defined in OpenTofu.
7. **Open-source first.** Every core library is OSI-licensed (MIT / Apache-2.0 / PostgreSQL). n8n (source-available) and Terraform (BUSL) are kept **out of the core path** because they restrict commercial use.

Indicative run cost: **≈ US$5–10/month dev, ≈ $35–45 staging, ≈ $116–148 production infrastructure for the lean restricted pilot** (≈ $125–159 with WAF; ≈ $189–235 for the full configuration later, before taxes), plus **AI usage capped at $150/month** in production, which covers ≈ 120–125 requests/day. See §11 and [Deployment §8](JARVIS_Deployment_Architecture.md#8-aws-and-ai-monthly-cost-model-f-05-f-06).

**On 2026-12-10 the Product Owner approved the architecture with conditions** ([Approval Record](JARVIS_Architecture_Approval_Record.md)): the remaining core ADRs were accepted, ADR-016 was approved, and OQ-18 and OQ-26 were decided. Earlier, on 2026-12-09, the Product Owner answered all 16 open questions and approved ADR-003, 007, 010, 013, 014 and 015, subject to independent review. Until the 2026-12-10 approval, the other ADRs stayed **Proposed** until the formal architecture review ([ADRs](JARVIS_Architecture_Decision_Records.md), [decisions](JARVIS_Open_Questions_and_Assumptions.md)).

---

## 2. Scope

### 2.1 In scope (MVP, "Release 1")

- Web chat interface with streaming responses, conversation history, document upload.
- Supervisor orchestrator plus four specialist agents.
- Project-aware memory (Cow Bank, OnlyAI, JARVIS, Personal …) and RAG over uploaded documents.
- Integrations: Jira Cloud, GitHub, an MCP client adapter, and outbound n8n webhooks for internal automations only.
- Human approval for sensitive actions, a full audit trail, cost metering and budgets.
- AWS environments: dev, staging, prod.

### 2.2 Out of scope for Release 1 (candidates for later)

- Multi-tenant self-service sign-up, billing and tenant administration (commercialisation, see §12).
- Native mobile apps (the web app is responsive).
- Autonomous execution of financial transactions, payments or trades. **These are prohibited by design.**
- Self-hosted GPU inference in production.
- Real-time voice conversation (OQ-12 chose voice **input** via speech-to-text only; it is planned but disabled for Release 1 pending OQ-25 and V-14).

---

## 3. Functional requirements

IDs are referenced by the QE strategy and the roadmap.

| ID | Requirement | Agent / Module | Jira |
|---|---|---|---|
| FR-01 | User signs in with MFA and sees only projects they are a member of | IAM | JARVIS-38 |
| FR-02 | User chats in natural language; responses stream token-by-token | Conversation | JARVIS-35 |
| FR-03 | System classifies intent and routes to one or more specialist agents | Orchestrator | JARVIS-22 |
| FR-04 | Multi-step requests are planned, executed step by step and synthesised into one answer | Orchestrator | JARVIS-23 |
| FR-05 | Executive agent produces a daily briefing (tasks, meetings, follow-ups, Jira/GitHub highlights) | Executive | JARVIS-25 |
| FR-06 | Executive agent creates, updates and tracks tasks and follow-ups | Executive | JARVIS-25 |
| FR-07 | IT/QE agent analyses a GitHub repo (structure, tests, CI, risks) | IT/QE | JARVIS-26, 33 |
| FR-08 | IT/QE agent monitors Jira projects (status, blockers, ageing, sprint health) | IT/QE | JARVIS-26, 32 |
| FR-09 | IT/QE agent generates test strategies and test cases from requirements | IT/QE | JARVIS-26 |
| FR-10 | IT/QE agent reviews automation frameworks (Cypress, Playwright, Robot, Pytest) | IT/QE | JARVIS-26 |
| FR-11 | IT/QE agent analyses defects and produces quality metrics reports | IT/QE | JARVIS-26 |
| FR-12 | Business Ops agent produces Cow Bank and OnlyAI operational and financial reports from approved data sources | Business Ops | JARVIS-27 |
| FR-13 | Business Ops agent drafts marketing and customer communications. Drafts stay inside JARVIS; writing drafts to Gmail or sending needs PO decision OQ-23 and then approval | Business Ops | JARVIS-27, 40 |
| FR-14 | Research agent researches the web and documents and returns answers **with cited sources** | Research | JARVIS-28 |
| FR-15 | Users upload documents (PDF, DOCX, XLSX, MD, images) into a project knowledge base | Documents / Memory | JARVIS-30, 36 |
| FR-16 | Retrieval is limited to the projects the user can access | Memory | JARVIS-31 |
| FR-17 | User can view, edit and delete memories and documents ("forget") | Memory | JARVIS-31 |
| FR-18 | Any write to an external system is classified by risk. Higher-risk actions need explicit approval | Policy/Approval | JARVIS-40, 37 |
| FR-19 | Every agent run, model call, tool call and approval is audited and viewable | Audit | JARVIS-41 |
| FR-20 | Admin can register connectors, agents, model routes and budgets | Admin | JARVIS-34 |
| FR-21 | Voice input (speech-to-text; planned, disabled for Release 1 pending OQ-25 and V-14) and image input | UX | JARVIS-36 |
| FR-22 | Scheduled jobs (e.g. 07:00 briefing) run in the background and notify the user | Worker | JARVIS-25 |
| FR-23 | Usage and cost dashboard per project, agent and model | Cost | JARVIS-49 |

## 4. Non-functional requirements

| ID | Category | Requirement (MVP target) | Measured by |
|---|---|---|---|
| NFR-01 | Availability | 99.5 % monthly for the chat API (single region), from the upgrade to the full production configuration. Lean go-live (OQ-15): best effort ≈ 99 % | CloudWatch synthetic canary |
| NFR-02 | Latency | p95 time-to-first-token ≤ 3 s for simple chat; p95 API (non-LLM) ≤ 300 ms | OTel traces |
| NFR-03 | Throughput | 20 concurrent active users, 50 concurrent agent runs without degradation | k6 |
| NFR-04 | Security | OWASP ASVS L2 for the web/API; OWASP Top 10 for LLM Applications controls in place | Security test suite |
| NFR-05 | Authorisation | 0 cross-project data leaks in the automated isolation test suite | QE gate |
| NFR-06 | Auditability | 100 % of tool calls, approvals and model calls audited; audit log tamper-evident | Audit integrity job |
| NFR-07 | Data protection | Encryption at rest (KMS) and in transit (TLS 1.2+) everywhere | AWS Config rules |
| NFR-08 | Recoverability | RPO ≤ 15 min, RTO ≤ 4 h for AZ failure and data corruption; full region loss RPO ≤ 24 h, RTO ≤ 4 h (accepted by PO, OQ-07) | Quarterly restore drill |
| NFR-09 | Cost | Infra ≤ $250/month prod at MVP (before taxes). The full-configuration baseline is ≈ $189–235 at Mumbai list prices; variants that would exceed $250 need PO approval ([Deployment §8.3](JARVIS_Deployment_Architecture.md#83-production-24--7)). AI spend capped by hard budget per day/month, with separate AWS and AI budgets | Budgets + cost module |
| NFR-10 | Provider independence | For the **portable core** (streaming, tool calling, strict structured output), switching a model route between providers needs only configuration. Provider-specific capabilities (server-side web search, native citations, explicit caching) are declared per route and need an adapter with a defined fallback. Every adapter passes the conformance suite | Conformance tests + provider matrix evals ([Integration §7.1](JARVIS_Integration_Architecture.md#71-provider-capability-matrix-and-conformance-f-13)) |
| NFR-11 | Maintainability | Module boundaries enforced by lint rules; ≥ 80 % unit coverage on domain logic | CI |
| NFR-12 | Observability | Every request has a trace ID that links UI → API → agent steps → model/tool calls | Trace sampling |
| NFR-13 | AI quality | **Development targets:** routing accuracy ≥ 95 %, RAG faithfulness ≥ 0.90, citation precision ≥ 0.95 on golden sets. **Go-live and every production release:** the PO-approved release floors, checked on the lower 95 % confidence bound with repeated runs (floors approved by the PO on 2026-12-10, OQ-26, [QE §5.6](JARVIS_Quality_Engineering_Strategy.md#56-development-targets-versus-production-release-floors-r2-07)) | Eval pipeline |
| NFR-14 | Accessibility | WCAG 2.2 AA for the web UI | axe-core in Playwright |
| NFR-15 | Privacy | **Policy objective (OQ-05):** Restricted data is redacted before storage and before any text model call. **Technically guaranteed** only for the deterministic formats (group D) on text model requests: 100 % on the test corpus in every channel, a final re-scan in the Model Gateway, fail-closed on errors and uncertainty. **Measured, not guaranteed** for contextual content (group C), with a recall target of ≥ 0.95 approved in OQ-26 (residual risk R-23). **Raw voice audio is outside the text boundary:** it would reach the speech provider unsanitised, so voice is disabled for Release 1 pending OQ-25 and V-14 (R-24) | Deterministic-corpus gate, contextual recall, bypass tests ([Data §2.2](JARVIS_Data_Architecture.md#22-restricted-data-what-is-guaranteed-and-what-is-measured-r2-02)) |

---

## 5. Architecture principles and how they are applied

| Principle | How JARVIS applies it |
|---|---|
| Security by design | Zero-trust between agents and tools; least privilege per agent; deny by default; threat model per phase |
| Modular architecture | NestJS modules with enforced boundaries; communication through module APIs and domain events |
| Agent-based orchestration | Supervisor graph + specialist agent sub-graphs (LangGraph.js) |
| Human approval for sensitive operations | Risk tiers R0–R4; R3+ needs approval; R4 needs approval + step-up auth; some actions prohibited |
| Provider-independent AI | `ModelGateway` port; providers are adapters; routing is configuration |
| Project-aware memory | Every memory, document and chunk carries `tenant_id` and `project_id`; enforced by PostgreSQL Row-Level Security |
| Reliable audit trails | Append-only `audit_event` table with a hash chain; daily copy to S3 Object Lock |
| API-first | OpenAPI 3.1 contract first; the UI uses only the public API |
| Observability | OpenTelemetry traces, metrics and logs; LLM-specific spans |
| Cost control | Model routing by task difficulty, prompt caching, budgets, Graviton, scale-to-zero staging |
| Testability | Ports and adapters; deterministic fake model provider; golden-set evals |
| Scalability | Stateless API, horizontally scaled; work goes through a queue to workers |
| AWS readiness | Containers, IaC, 12-factor configuration, managed services where they are cheaper than self-run |

---

## 6. High-level solution architecture

```mermaid
flowchart TB
    subgraph Users["Users"]
        PO["Product Owner"]
        Staff["Cow Bank / OnlyAI staff"]
    end

    subgraph Edge["AWS Edge"]
        CF["CloudFront + WAF<br/>WAF in lean pilot pending OQ-19"]
        S3Web["S3 static site<br/>React SPA"]
        ALB["Internal ALB<br/>CloudFront VPC origin only"]
    end

    subgraph App["JARVIS Application - ECS Fargate"]
        API["jarvis-api<br/>NestJS modular monolith"]
        WRK["jarvis-worker<br/>same codebase, job runner"]
    end

    subgraph Core["Inside jarvis-api / jarvis-worker"]
        ORCH["Orchestrator<br/>LangGraph.js"]
        AGENTS["Specialist agents<br/>Executive, IT/QE, BizOps, Research"]
        MG["Model Gateway"]
        TG["Tool Gateway<br/>policy + approval + audit"]
        MEM["Memory & Knowledge<br/>RAG"]
    end

    subgraph Data["Data - private subnets"]
        PG[("RDS PostgreSQL 16<br/>pgvector + pg-boss")]
        S3Docs[("S3 documents<br/>SSE-KMS")]
    end

    subgraph Ext["External"]
        LLM["Model providers<br/>Anthropic, OpenAI, Bedrock"]
        JIRA["Jira Cloud"]
        GH["GitHub"]
        MCP["MCP servers"]
        N8N["n8n - internal automations<br/>not in Release 1, OQ-09"]
        WEB["Web search / fetch"]
    end

    COG["Amazon Cognito"]

    PO --> CF
    Staff --> CF
    CF --> S3Web
    CF --> ALB
    ALB --> API
    API --> COG
    API --> ORCH
    WRK --> ORCH
    ORCH --> AGENTS
    AGENTS --> MG
    AGENTS --> TG
    AGENTS --> MEM
    MG --> LLM
    TG --> JIRA
    TG --> GH
    TG --> MCP
    TG --> N8N
    TG --> WEB
    MEM --> PG
    MEM --> S3Docs
    API --> PG
    WRK --> PG
```

**How to read it.** Users reach JARVIS through CloudFront. CloudFront serves the static React app and forwards `/api/*` to an **internal** load balancer that cannot be reached directly from the internet. The API authenticates the user with Cognito and hands chat requests to the Orchestrator. Long or scheduled work goes to the worker through the pg-boss queue in PostgreSQL. Agents never call external systems directly. Model calls go through the **Model Gateway**. All other actions go through the **Tool Gateway**, which checks permissions, asks for human approval when needed and writes the audit trail. PostgreSQL holds all state, including vectors and the job queue. S3 holds document binaries.

Detailed views: [System Context](JARVIS_System_Context.md), [Components](JARVIS_Component_Architecture.md), [Agents](JARVIS_Agent_Architecture.md), [Deployment](JARVIS_Deployment_Architecture.md).

---

## 7. User request processing flow (summary)

```mermaid
flowchart LR
    A["User message"] --> B["AuthN + project scope check"]
    B --> C["Sanitise in memory<br/>redact Restricted data, classify,<br/>injection flags; persist sanitised only"]
    C --> D["Intent classification<br/>small model"]
    D --> E{"Simple answer?"}
    E -- yes --> F["Single agent, single model call"]
    E -- no --> G["Planner builds step plan"]
    G --> H["Execute steps<br/>agents + tools via Tool Gateway"]
    H --> I{"External write, or R2 write<br/>after untrusted content?"}
    I -- yes --> J["Pause run<br/>approval R3/R4 or<br/>user confirmation tainted R2"]
    J --> K{"Approved?"}
    K -- yes --> RV["Revalidate at execution<br/>binding hash, authZ, policy, budget"]
    RV --> H
    K -- no --> L["Skip action, explain"]
    I -- no --> M["Synthesise answer + citations"]
    F --> M
    L --> M
    M --> N["Output guard<br/>leak + policy check"]
    N --> O["Stream to UI, persist, audit"]
```

The full sequence, with timeouts and retries, is in [Agent Architecture §6](JARVIS_Agent_Architecture.md#6-agent-communication-and-execution-sequence) and [Component Architecture §5](JARVIS_Component_Architecture.md#5-user-request-processing-flow).

---

## 8. Recommended technology stack

Licence classes: **OSS** = OSI open source, **SA** = source-available (restrictions), **COM** = commercial/proprietary, **MCS** = managed cloud service. Full licence analysis: [Deployment §7](JARVIS_Deployment_Architecture.md#7-component-licence-and-cost-register).

| Layer | Proposed | Class | Initial preference → change? | ADR |
|---|---|---|---|---|
| Frontend | React 19, Vite, TypeScript, TanStack Query, Tailwind + shadcn/ui | OSS (MIT) | Kept | – |
| Backend | NestJS 11 (TypeScript), Fastify adapter | OSS (MIT) | Kept | ADR-002 |
| Architecture style | Modular monolith (API + worker processes) | – | Kept | ADR-001 |
| Orchestration | **LangGraph.js** behind an `AgentRuntime` port | OSS (MIT) | Chosen from 3 candidates | ADR-003 |
| Model access | Own `ModelGateway` port + Vercel AI SDK adapters | OSS (Apache-2.0) | Added | ADR-004 |
| Models | Anthropic Claude (Haiku 5.5 / Sonnet 5.5 / Opus 5.5), OpenAI, Bedrock; Ollama for dev | COM / MCS / OSS | Multi-model | ADR-004, ADR-012 |
| Database | PostgreSQL 16 on RDS | OSS on MCS | Kept | ADR-005 |
| Vectors | pgvector (HNSW) | OSS (PostgreSQL licence) | Kept | ADR-005 |
| ORM / migrations | Drizzle ORM + drizzle-kit | OSS (Apache-2.0) | Added | – |
| Job queue / scheduler | **pg-boss** (on PostgreSQL) | OSS (MIT) | Added (instead of SQS/Redis) | ADR-008 |
| Workflow automation | LangGraph + pg-boss in core; **n8n only for internal, non-core automations** | SA (Sustainable Use) | Restricted | ADR-007 |
| Documents | S3 (SSE-KMS) | MCS | Kept | – |
| Auth | Amazon Cognito (OIDC) behind an `IdentityProvider` port | MCS | Kept (Keycloak = fallback) | ADR-009 |
| Secrets | SSM Parameter Store (SecureString) + Secrets Manager only for rotated DB credentials | MCS | Changed (cost) | ADR-010 |
| Compute | ECS Fargate, ARM64 (Graviton) | MCS | Kept | ADR-006 |
| Edge | CloudFront + AWS WAF; internal ALB via CloudFront VPC origin (ADR-016, approved 2026-12-10) | MCS | Added | – |
| Observability | OpenTelemetry → CloudWatch (logs, metrics, X-Ray traces); LLM traces in PostgreSQL | OSS + MCS | Extended | ADR-011 |
| Integrations | Jira Cloud REST, GitHub App, MCP TypeScript SDK | COM / OSS | Kept | – |
| IaC | **OpenTofu** | OSS (MPL-2.0) | Added (not Terraform BUSL) | ADR-015 |
| Testing | Vitest, Playwright, k6, promptfoo, Pact (optional), OWASP ZAP | OSS | Extended | – |
| CI/CD | GitHub Actions + OIDC to AWS | COM (free tier) | Kept | – |

---

## 9. Key architectural decisions (summary)

ADR-003, 007, 010, 013, 014 and 015 were **approved by the PO on 2026-12-09** (subject to independent review). On 2026-12-10, with the architecture approval, ADR-001, 002, 004, 005, 006, 008, 009, 011 and 012 were **accepted** and ADR-016 was **approved**; ADR-017 and ADR-018 remain proposed. Details and alternatives are in the [ADR document](JARVIS_Architecture_Decision_Records.md).

| ADR | Decision (proposed) | Main reason |
|---|---|---|
| ADR-001 | Modular monolith, two process types | One developer team, low ops cost, clear path to split later |
| ADR-002 | NestJS/TypeScript backend; Python only as an optional evaluation sidecar | One language end-to-end, strong typing for contracts |
| ADR-003 | LangGraph.js for orchestration | Deterministic graphs, checkpoints, native human-in-the-loop interrupts |
| ADR-004 | Multi-model via own gateway | Cost routing, resilience, no lock-in |
| ADR-005 | pgvector, no separate vector DB | Volume is small; one database = one security boundary + RLS |
| ADR-006 | ECS Fargate, not Kubernetes | No control-plane fee or cluster operations |
| ADR-007 | Custom workflow (LangGraph + pg-boss) in core; n8n optional for internal use | n8n licence restricts commercial SaaS use |
| ADR-008 | pg-boss queue on PostgreSQL | No extra infrastructure; transactional enqueue |
| ADR-009 | Cognito | Free up to 10k MAU, managed MFA |
| ADR-010 | SSM Parameter Store + limited Secrets Manager | Same security for most secrets at near-zero cost |
| ADR-011 | OTel + CloudWatch + own LLM trace tables | Avoid a heavy self-hosted LLM-observability stack in MVP |
| ADR-012 | Hybrid models: cloud APIs in prod, Ollama for dev/offline | Self-hosted GPU costs ≈ $730+/month per GPU |
| ADR-013 | AWS region ap-south-1 (Mumbai); region-loss RPO 24 h (PO-approved) | Proximity, India DPDP Act alignment |
| ADR-014 | Pooled multi-tenancy readiness: `tenant_id` + RLS from day one, one tenant at launch | Commercialisation option without complexity now |
| ADR-015 | OpenTofu for IaC | OSI licence, Terraform-compatible |
| ADR-016 *(Approved by PO 2026-12-10)* | Internal ALB behind CloudFront VPC origin; fallback prefix list + secret header | Prevents bypassing CloudFront and WAF |
| ADR-017 *(PROPOSED / PENDING PO APPROVAL, OQ-17)* | DR region ap-south-2, subject to service validation | Keeps backups in India |
| ADR-018 *(PROPOSED / PENDING PO APPROVAL, OQ-22)* | Per-user OAuth tokens envelope-encrypted in the DB | Per-user isolation and revocation |

---

## 10. Cross-cutting concerns (where to find them)

| Concern | Document |
|---|---|
| User roles and permissions | [Security §3](JARVIS_Security_Architecture.md#3-user-roles-and-permissions) |
| Agent responsibilities and contracts | [Agent §3–§5](JARVIS_Agent_Architecture.md) |
| Tool invocation | [Agent §7](JARVIS_Agent_Architecture.md#7-tool-invocation-architecture), [Integration §4](JARVIS_Integration_Architecture.md) |
| Memory, context and RAG | [Data §4–§6](JARVIS_Data_Architecture.md) |
| Entities and ER diagram | [Data §3](JARVIS_Data_Architecture.md#3-logical-data-model) |
| API design and contracts | [Component §6](JARVIS_Component_Architecture.md#6-api-design-and-contracts) |
| Encryption, audit, prompt injection | [Security §5–§8](JARVIS_Security_Architecture.md) |
| Human approval workflow | [Security §9](JARVIS_Security_Architecture.md#9-human-approval-workflow) |
| Error handling and retries | [Component §7](JARVIS_Component_Architecture.md#7-error-handling-and-recovery-architecture) |
| Observability | [Deployment §6](JARVIS_Deployment_Architecture.md#6-observability-and-monitoring) |
| Performance, scalability, DR | [Deployment §5, §9](JARVIS_Deployment_Architecture.md) |
| Cost management | [Deployment §8](JARVIS_Deployment_Architecture.md#8-aws-and-ai-monthly-cost-model-f-05-f-06) |
| Round 1 review remediation | [Remediation traceability](JARVIS_Architecture_Remediation_Traceability.md) |
| Round 2 review remediation | [Round 3 traceability matrix](JARVIS_Architecture_Remediation_Traceability_R3.md), [Round 3 review summary](JARVIS_Round3_Architecture_Review_Summary.md) |

---

## 11. Cost summary

| Environment | Infrastructure (indicative) | LLM usage (indicative) |
|---|---|---|
| Development | $5–10 / month (mostly local Docker; Ollama for free local models) | $10–30 (hard cap) |
| Staging | $35–45 / month (runs ~8 h/day on weekdays) | $20–100 under the $100 staging cap (OQ-18, decided 2026-12-10); capped total ≈ $55–145. Uncapped evaluation demand at full dataset size would be $80–140 (total up to ≈ $185) |
| Production (MVP, ≤ 10 users) | **Lean restricted pilot ≈ $116–148 / month** (PO decision OQ-15; ≈ $125–159 if WAF is added, OQ-19); full configuration ≈ $189–235 later, within NFR-09 | ≈ $122 at 100 requests/day; **$150/month hard cap** (OQ-14) covers ≈ 120–125 requests/day; 300/day would cost ≈ $360 (OQ-18) |

The main AWS lines use **Mumbai list prices from the AWS price list published 2026-11-25**, and model prices come from Anthropic's pricing page (read 2026-12-10). The remaining lines are checked in validation V-07 before AWS resources are created. Figures exclude taxes. Model prices come from the providers' published per-token rates. AWS infrastructure and AI usage have **separate budgets**. See [Deployment §8](JARVIS_Deployment_Architecture.md#8-aws-and-ai-monthly-cost-model-f-05-f-06) for line items, the AI call-mix model, budget enforcement, assumptions and the comparison with self-hosted models.

---

## 12. Commercialisation readiness (strategic consideration, not a requirement)

The architecture keeps commercialisation **possible but unbuilt**:

- **Done now (cheap):** `tenant_id` on every row + RLS, tenant-aware config, per-tenant budgets, per-tenant encryption context, OSI-only libraries in the core.
- **Deferred (expensive):** tenant self-sign-up, billing, per-tenant data residency, SSO federation per customer, SOC 2 controls, noisy-neighbour isolation, tenant-dedicated databases.
- **Blockers to remove before any commercial launch:** n8n must not be in the customer-facing path; model-provider terms must allow resale/embedding; a DPDP/GDPR data-processing addendum is needed. See OQ-01 and the risk register.

---

## 13. Top risks (full register in [Open Questions §4](JARVIS_Open_Questions_and_Assumptions.md#4-risk-register))

| # | Risk | Mitigation |
|---|---|---|
| R-01 | Prompt injection causes unwanted tool actions | Tool Gateway policy, approvals, untrusted-content tagging, red-team suite as a CI gate |
| R-02 | LLM cost overrun | Routing to small models, caching, hard daily/monthly budgets, alerts |
| R-03 | Scope creep across four agents | Phased roadmap; one agent per phase with exit criteria |
| R-04 | Sensitive business/financial data sent to providers | Data classification, provider allowlist per class, OQ-05 decision |
| R-05 | Framework churn (agent SDKs change fast) | `AgentRuntime` and `ModelGateway` ports; pinned versions; contract tests |
| R-06 | Single-person operations | Managed services, IaC, runbooks, alarms |

---

## 14. Document map and traceability

| Jira Story | Satisfied by |
|---|---|
| JARVIS-11 Confirm vision, goals, MVP scope | This document §1–§4, Open Questions |
| JARVIS-12 System context & stakeholder diagram | System Context |
| JARVIS-13 Solution & component architecture | This document §6, Component Architecture |
| JARVIS-14 Agent orchestration & contracts | Agent Architecture |
| JARVIS-15 Data, memory & RAG | Data Architecture |
| JARVIS-16 Integration, security & AWS deployment | Integration, Security, Deployment |
| JARVIS-17 ADRs & architecture approval | ADRs, Open Questions, this document |
