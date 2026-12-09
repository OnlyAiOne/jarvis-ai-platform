# JARVIS – Architecture Decision Records

| Field | Value |
|---|---|
| Version | 0.1 – Draft for review |
| Jira | JARVIS-17 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

Six ADRs were **approved by the Product Owner on 2026-12-09** (subject to independent review). The rest remain `Proposed` until the formal architecture review. Only the Product Owner can move an ADR to `Accepted` or `Rejected`. After approval, each ADR moves into its own file under `docs/adr/`.

| ADR | Title | Status |
|---|---|---|
| ADR-001 | Modular monolith vs microservices | Proposed |
| ADR-002 | NestJS (TypeScript) vs Python backend | Proposed |
| ADR-003 | OpenAI Agents SDK vs CrewAI vs LangGraph | **Approved by PO 2026-12-09** |
| ADR-004 | Single-model vs multi-model architecture | Proposed |
| ADR-005 | PostgreSQL pgvector vs separate vector database | Proposed |
| ADR-006 | ECS Fargate vs Kubernetes | Proposed |
| ADR-007 | n8n vs custom workflow engine | **Approved by PO 2026-12-09** |
| ADR-008 | Job queue: pg-boss vs SQS vs BullMQ/Redis | Proposed |
| ADR-009 | Identity provider: Cognito vs Keycloak | Proposed |
| ADR-010 | Secrets: SSM Parameter Store vs Secrets Manager | **Approved by PO 2026-12-09** |
| ADR-011 | LLM observability: own tables + OTel vs Langfuse vs LangSmith | Proposed |
| ADR-012 | Cloud vs self-hosted models (hybrid AI) | Proposed |
| ADR-013 | AWS region and data residency | **Approved by PO 2026-12-09** |
| ADR-014 | Tenancy model for future commercialisation | **Approved by PO 2026-12-09** |
| ADR-015 | Infrastructure as Code: OpenTofu vs Terraform vs CDK | **Approved by PO 2026-12-09** |

---

## ADR-001 – Modular monolith vs microservices

**Context.** JARVIS has about 20 logical modules (Component §3). There is one small development team (PO + AI assistants), low initial load (≤ 10 users), and a strong need for low cost and simple operations. Commercialisation may later need independent scaling.

**Options.**

| Option | Advantages | Disadvantages |
|---|---|---|
| A. Microservices (one service per domain) | Independent deploy/scale; technology freedom; fault isolation | Many deployables, network calls, distributed transactions, tracing complexity; higher AWS cost (more tasks, ALB rules, service discovery); slow for a tiny team |
| **B. Modular monolith, 2 process types (api, worker)** | One codebase and image; in-process calls; one DB transaction; cheap; easy refactoring; boundaries enforced by lint | Shared deploy cadence; a bad module can affect the process; needs discipline to keep boundaries |
| C. Classic layered monolith | Simplest start | Boundaries erode; hard to split later |

**Security implications.** B has fewer network hops and secrets to manage, so the attack surface is smaller. Isolation between modules is logical, not physical. Agents and tools are still isolated by the Tool Gateway pattern, not by process boundaries.

**Cost implications.** B ≈ 3 Fargate tasks in prod. A would need ≥ 8–12 tasks (≈ +$100–200/month) plus more ops time.

**Recommendation.** **B.** Split a module into a service only when a measured trigger occurs: independent scaling needs (e.g. ingestion CPU), a different runtime (Python eval sidecar), or a security boundary (e.g. sandboxed code execution, which already runs as a separate container).

**Status:** Proposed.

---

## ADR-002 – NestJS (TypeScript) vs Python backend

**Context.** The PO prefers NestJS/TypeScript. The AI ecosystem is strongest in Python (evaluation libraries, ML tooling), but TypeScript now has mature LLM SDKs (Anthropic, OpenAI, Vercel AI SDK, LangGraph.js, MCP SDK).

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. NestJS + TypeScript end-to-end** | One language for UI, API, contracts; shared zod types; strong DI/module system; PO and existing team skills (Cypress/Playwright are JS/TS) | Some AI/eval libraries Python-first (Ragas, garak); CrewAI unavailable |
| B. Python (FastAPI) backend + React | Richest AI ecosystem; CrewAI available | Two languages and two type systems; contracts duplicated; less structure than NestJS for large apps |
| C. NestJS core + Python AI microservice | Best of both | Two deployables from day one; network boundary for every LLM call |

**Security implications.** One language means one dependency ecosystem to scan and patch (npm). Adding Python doubles supply-chain surface.

**Cost implications.** A: lowest. C: an extra service (≈ $15–30/month) and more CI.

**Recommendation.** **A.** Python is allowed only as an **optional offline evaluation sidecar** (Ragas/garak) in CI or staging, never in the request path.

**Status:** Proposed.

---

## ADR-003 – Agent orchestration: OpenAI Agents SDK vs CrewAI vs LangGraph

**Context.** JARVIS needs a supervisor + specialist agents, deterministic workflows (briefings), **human-in-the-loop pauses lasting hours**, durable checkpoints (resume after crash/deploy), provider independence, and TypeScript support (ADR-002).

| Criterion | OpenAI Agents SDK | CrewAI | LangGraph (LangGraph.js) |
|---|---|---|---|
| Licence | MIT | MIT (Enterprise = COM) | MIT (LangGraph Platform/LangSmith = COM, not needed) |
| Language | Python + TypeScript | **Python only** | Python + **TypeScript** |
| Model independence | Designed around OpenAI; other providers via adapters | Multi-provider via LiteLLM | Provider-agnostic |
| Control flow | Agent loop + handoffs; lightweight | Role-based crews/flows; more autonomous | **Explicit state graph**; deterministic edges; cycles allowed |
| Durable state / resume | Sessions; limited durable checkpointing | Flows have state; persistence less mature | **Built-in checkpointers (PostgreSQL)**; resume any time |
| Human-in-the-loop | Tool approval hooks | Human input tasks | **First-class `interrupt()` + resume** |
| Testability | Good | Harder (emergent multi-agent chat) | Good (nodes are functions; graph is inspectable) |
| Observability | Built-in tracing (OpenAI-centric) | Telemetry (opt-out needed) | OTel-compatible; LangSmith optional |
| Maturity / churn risk | Newer, evolving fast | Popular, evolving fast | Widely adopted, evolving; JS port slightly behind Python |

**Security implications.** LangGraph's explicit graph makes the allowed transitions reviewable. Interrupts let the Tool Gateway pause safely. CrewAI's autonomous agent conversations are harder to bound. CrewAI's default telemetry must be disabled.

**Cost implications.** All are free. Explicit graphs avoid wasted agent-to-agent chatter, which lowers token spend.

**Recommendation.** **LangGraph.js** behind JARVIS's own `AgentRuntime` port. Agents are written against JARVIS interfaces (`AgentTask`/`AgentResult`, Tool Gateway, Model Gateway), not against LangGraph types, so the framework can be replaced. Re-evaluate in 12 months.

**Status:** Approved by Product Owner on 2026-12-09, subject to independent ChatGPT review.

---

## ADR-004 – Single-model vs multi-model architecture

**Context.** Tasks vary from trivial classification to deep code review. Providers have outages and price changes. The PO wants provider independence.

| Option | Advantages | Disadvantages |
|---|---|---|
| A. Single model for everything | Simple; one prompt style | Overpays for easy tasks; single point of failure; lock-in |
| **B. Multi-model via own Model Gateway with routes** (small / mid / top / embed / local) | Cost routing (small model ≈ 20–40× cheaper than top); fallback on outage; A/B testing; no lock-in | Prompts must be tested per model; more eval work |
| C. Third-party router service | Less code | Another vendor in the data path; data leaves to a router |

**Security implications.** Data-class ceilings per route are enforced centrally (Restricted data never goes to an unapproved provider). More providers means more DPAs to review (OQ-05).

**Cost implications.** At the assumed volume, routing cuts LLM spend from ≈ $1,000+/month (all calls on the top tier: 27,000 calls × $0.040) to ≈ $120–210/month (Deployment §8.4).

**Recommendation.** **B**, with Anthropic Claude as the primary provider (Haiku 5.5 / Sonnet 5.5 / Opus 5.5 routes) and OpenAI as the fallback. Model IDs live in configuration. Every route change passes the eval gate.

**Status:** Proposed.

---

## ADR-005 – PostgreSQL pgvector vs separate vector database

**Context.** Expected knowledge base: thousands to low millions of chunks. Retrieval must respect project isolation and support hybrid (vector + keyword) search.

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. pgvector in the main PostgreSQL** | One DB, one backup, one security model (**RLS applies to vectors**); transactional consistency between docs and chunks; HNSW performance adequate to ~ millions of rows; full-text in the same query | Shares resources with OLTP; very large scale needs tuning or partitioning |
| B. Managed vector DB (Pinecone, etc.) | Scales to billions; managed | Extra vendor, data copy outside AWS account, separate auth model (isolation in app code only), $50–70+/month minimum for production tiers |
| C. Self-hosted Qdrant (Apache-2.0) / Weaviate (BSD-3) | Strong features, OSS | Extra service to run, back up and secure (≈ $20–40/month compute) |
| D. Amazon OpenSearch Serverless | Managed, hybrid search | Minimum capacity cost is high (hundreds of USD/month) |

**Security implications.** A keeps vectors under PostgreSQL RLS. Embeddings can leak information about source text, so keeping them inside the same protected boundary matters.

**Cost implications.** A: $0 extra. B/C/D: +$20 to +$350/month.

**Recommendation.** **A.** Re-evaluate when chunks exceed ~5–10 M, retrieval p95 exceeds 300 ms after tuning, or vector workload starves OLTP. Option C would be the first alternative.

**Status:** Proposed.

---

## ADR-006 – ECS Fargate vs Kubernetes

**Context.** Three small containers in production; a single operator; AWS chosen.

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. ECS Fargate** | No nodes to patch; no control-plane fee; simple IAM per task; native ALB/CloudWatch integration | AWS-specific; fewer ecosystem tools; Fargate per-vCPU cost higher than EC2 |
| B. EKS (Kubernetes) | Portable; huge ecosystem | ≈ $73/month control plane per cluster; upgrades, add-ons, node security; steep ops cost for one person |
| C. ECS on EC2 | Cheaper compute at scale | Node patching and capacity management |
| D. App Runner / Lightsail containers | Simplest | Limited networking/control; SSE and VPC constraints; App Runner closed to new customers in some cases — verify |
| E. Single EC2 + Docker Compose | Cheapest (~$10–15/month) | No HA, manual patching; acceptable only for a hobby setup |

**Security implications.** Fargate isolates tasks at the micro-VM level and removes host patching (a major risk for a single operator).

**Cost implications.** A ≈ $60–70/month compute for prod. B adds ≈ $73/month before running a single workload.

**Recommendation.** **A.** Containers stay OCI-standard and configuration stays 12-factor, so moving to Kubernetes later (e.g. for a commercial on-prem offering) is a deployment change, not a rewrite.

**Status:** Proposed.

---

## ADR-007 – n8n vs custom workflow engine

**Context.** The PO listed n8n for workflow automation. JARVIS needs (1) agent workflows with approvals and checkpoints, (2) scheduled jobs, and (3) simple business automations (sheets, notifications).

| Option | Advantages | Disadvantages |
|---|---|---|
| A. n8n as the core workflow engine | Visual editor; 400+ integrations; fast for simple automations | **Sustainable Use License (source-available)**: internal use is allowed, but embedding in or reselling as a commercial product needs a commercial licence; separate auth/permission model outside JARVIS's Tool Gateway; credentials stored in n8n; weaker fit for LLM-centric HITL graphs |
| **B. Custom: LangGraph (agent workflows) + pg-boss (jobs/cron) in core; n8n optional as an external peer for internal automations** | One permission/audit model; OSI licences; no extra service required | Fewer ready-made integrations; each integration is code |
| C. Temporal (MIT) | Very robust durable workflows | Heavy to operate (cluster + DB); overkill for MVP |
| D. Activepieces (MIT core) | OSI-licensed n8n alternative | Smaller ecosystem; same "second permission model" issue |

**Security implications.** Under A, n8n would hold credentials and run actions outside the Tool Gateway, bypassing policy, approval and audit. Under B, any n8n call is a normal R3 tool call (approved, signed, audited).

**Cost implications.** B: $0. A self-hosted: ≈ $15–30/month compute + ops; n8n Cloud and commercial licences are paid.

**Recommendation.** **B.** n8n may be used **for internal Cow Bank/OnlyAI automations** if the PO wants it (OQ-09), connected only via signed webhooks. It is excluded from any customer-facing/commercial path unless a commercial licence is bought.

**Status:** Approved by Product Owner on 2026-12-09 (via OQ-09), subject to independent ChatGPT review.

---

## ADR-008 – Job queue: pg-boss vs SQS vs BullMQ/Redis

**Context.** Need: background agent runs, ingestion, cron schedules, retries, dead-letter, low volume.

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. pg-boss (MIT) on PostgreSQL** | No new infrastructure; **transactional enqueue** with business data (outbox for free); cron, retries, DLQ built-in | Adds load to the DB; not for very high throughput (fine for < hundreds of jobs/s) |
| B. Amazon SQS + EventBridge Scheduler | Fully managed, scales infinitely, near-free at low volume | No transactional enqueue (needs outbox); more IAM/infra; two systems for state |
| C. BullMQ (MIT) + Redis/Valkey | Fast, rich features | Needs ElastiCache (≈ $12–25+/month) or self-run Redis; another store to secure/back up |

**Security implications.** A keeps job payloads inside the encrypted, RLS-capable DB. B and C need separate encryption and access policies.

**Cost implications.** A: $0. B: ≈ $0–2. C: +$12–25/month.

**Recommendation.** **A.** Revisit (B) if job throughput or DB load becomes a bottleneck.

**Status:** Proposed.

---

## ADR-009 – Identity provider: Cognito vs Keycloak

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. Amazon Cognito** | Managed; MFA/passkeys; free tier up to 10k MAU (Essentials/Lite — verify current tiering); federation for future enterprise customers | AWS lock-in for user store (export is limited — passwords not exportable); customisation limits |
| B. Keycloak (Apache-2.0) self-hosted | Full control, portable, rich features | ≈ $20–30/month compute + DB; patching and HA are our job; security-critical component run by one person |
| C. Auth0 / Clerk (COM) | Excellent DX | Paid at scale; data outside AWS |

**Security implications.** A security-critical service is better managed by AWS than by a single operator. The `IdentityProvider` port keeps the app on standard OIDC.

**Recommendation.** **A**, behind standard OIDC so a later move to Keycloak is possible.

**Status:** Proposed.

---

## ADR-010 – Secrets: SSM Parameter Store vs Secrets Manager

| Option | Advantages | Disadvantages |
|---|---|---|
| A. Secrets Manager for all | Rotation, cross-region replication | $0.40/secret/month + API calls |
| B. SSM Parameter Store (SecureString) for all | Free (standard tier), KMS-encrypted, IAM-controlled | No built-in rotation |
| **C. Hybrid**: SSM for API keys/config; Secrets Manager only for auto-rotated DB credentials (RDS-managed master secret) | Rotation where it matters; near-zero cost | Two APIs (hidden behind credential broker) |

**Recommendation.** **C.** Cost ≈ $1–2/month.

**Status:** Approved by Product Owner on 2026-12-09, subject to independent ChatGPT review.

---

## ADR-011 – LLM observability

| Option | Licence / class | Advantages | Disadvantages |
|---|---|---|---|
| **A. OpenTelemetry → CloudWatch/X-Ray + JARVIS run tables + Run Inspector UI** | OSS + MCS | No extra service; data stays in our DB; joins with cost/audit | Must build a simple inspector UI |
| B. Langfuse self-hosted | MIT core | Rich LLM tracing, evals, prompt mgmt | v3 needs ClickHouse + Redis + S3 → heavy for MVP |
| C. Langfuse Cloud / LangSmith | COM SaaS | Zero ops | Prompts and business data sent to a third party; cost grows with volume |

**Recommendation.** **A** for Release 1. Revisit B when debugging needs exceed the inspector.

**Status:** Proposed.

---

## ADR-012 – Cloud-hosted vs self-hosted models (hybrid AI)

**Context.** See [Deployment §10](JARVIS_Deployment_Architecture.md#10-cloud-hosted-vs-self-hosted-models-and-hybrid-ai).

| Option | Advantages | Disadvantages |
|---|---|---|
| A. Cloud APIs only | Best quality; zero ops; pay per use | Data leaves AWS; provider dependency |
| B. Self-hosted only (vLLM on GPU) | Full data control; fixed cost | ≈ $730+/month per GPU 24×7; lower quality on complex agent tasks; ops burden |
| **C. Hybrid**: cloud APIs in prod; Bedrock or self-hosted for Restricted data if approved; Ollama for dev/offline | Best cost/quality now; privacy path available; dev is free | Multiple prompt variants to evaluate |

**Security implications.** C lets the data-class policy route sensitive content to in-account models.

**Recommendation.** **C**, with re-evaluation triggers (Deployment §10.2).

**Status:** Proposed.

---

## ADR-013 – AWS region and data residency

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. ap-south-1 (Mumbai)** | Low latency for Chennai users; India data-residency friendly (DPDP) | Some services/models launch later; prices sometimes slightly higher |
| B. us-east-1 | Cheapest; every service and Bedrock model first | Latency (~250 ms RTT); data outside India |
| C. ap-south-2 (Hyderabad) | India, second region for DR | Fewer services |

Note: LLM API calls to Anthropic/OpenAI may be processed outside India regardless of the AWS region, unless regional processing options are used (OQ-05/OQ-07).

**Recommendation.** **A** for primary; DR copy to C (in-country) or ap-southeast-1.

**Status:** Approved by Product Owner on 2026-12-09 (via OQ-07), subject to independent ChatGPT review.

---

## ADR-014 – Tenancy model for future commercialisation

| Option | Advantages | Disadvantages |
|---|---|---|
| A. Single-tenant, no tenant concept | Simplest | Rewrite needed for commercialisation |
| **B. Pooled multi-tenant readiness: `tenant_id` on all rows + RLS; one tenant at launch** | Small extra effort now; enables SaaS later; RLS also gives project isolation | Need discipline and tests for tenant context |
| C. Silo per tenant (DB or account per customer) | Strong isolation for enterprise buyers | Expensive; premature |

**Recommendation.** **B.** Offer C later as a premium tier if customers demand it. Commercial launch itself remains a separate, unapproved decision (OQ-01).

**Status:** Approved by Product Owner on 2026-12-09 (via OQ-01), subject to independent ChatGPT review.

---

## ADR-015 – Infrastructure as Code

| Option | Licence | Advantages | Disadvantages |
|---|---|---|---|
| Terraform | BUSL-1.1 (source-available) | Largest ecosystem | Licence restricts competitive hosted use; not OSI |
| **OpenTofu** | MPL-2.0 (OSS, Linux Foundation) | Terraform-compatible; providers/modules reusable; portable beyond AWS | Slightly smaller community than Terraform |
| AWS CDK (TypeScript) | Apache-2.0 | Same language as the app; high-level constructs | AWS-only (CloudFormation); slower deploys |

**Recommendation.** **OpenTofu** (portability, OSI licence). CDK is an acceptable alternative if the PO prefers one language.

**Status:** Approved by Product Owner on 2026-12-09, subject to independent ChatGPT review.
