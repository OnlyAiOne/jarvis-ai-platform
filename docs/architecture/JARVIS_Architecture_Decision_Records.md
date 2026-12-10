# JARVIS – Architecture Decision Records

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-06 wording of the ADR-014 clarification); 0.4 – Round 2 review remediation |
| Jira | JARVIS-17 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

**Architecture approved with conditions on 2026-12-10** ([Approval Record](JARVIS_Architecture_Approval_Record.md)): ADR-001…016 are now approved or accepted; ADR-017 and ADR-018 remain PROPOSED / PENDING PO APPROVAL. Six ADRs were **approved by the Product Owner on 2026-12-09** (subject to independent review). The Round 1 review did **not** change any approved decision. It added **implementation conditions** to ADR-003 and ADR-014 and **scope notes** to ADR-010 and ADR-013, and three new ADRs (016–018) were proposed. All three are `Proposed` and need PO decisions. The rest remain `Proposed` until the formal architecture review. **Round 2 (2026-12-10):** no approved ADR was changed. ADR-008 and ADR-014 received a clarification about the job queue, which is outside RLS (R2-01); ADR-004's cost figures were updated (R2-11); ADR-016, 017 and 018 received full decision briefs and remain **PROPOSED / PENDING PO APPROVAL**. Only the Product Owner can move an ADR to `Accepted` or `Rejected`. After approval, each ADR moves into its own file under `docs/adr/`.

| ADR | Title | Status |
|---|---|---|
| ADR-001 | Modular monolith vs microservices | **Accepted 2026-12-10** (architecture approval) |
| ADR-002 | NestJS (TypeScript) vs Python backend | **Accepted 2026-12-10** (architecture approval) |
| ADR-003 | OpenAI Agents SDK vs CrewAI vs LangGraph | **Approved by PO 2026-12-09** |
| ADR-004 | Single-model vs multi-model architecture | **Accepted 2026-12-10** (architecture approval) |
| ADR-005 | PostgreSQL pgvector vs separate vector database | **Accepted 2026-12-10** (architecture approval) |
| ADR-006 | ECS Fargate vs Kubernetes | **Accepted 2026-12-10** (architecture approval) |
| ADR-007 | n8n vs custom workflow engine | **Approved by PO 2026-12-09** |
| ADR-008 | Job queue: pg-boss vs SQS vs BullMQ/Redis | **Accepted 2026-12-10** (architecture approval) |
| ADR-009 | Identity provider: Cognito vs Keycloak | **Accepted 2026-12-10** (architecture approval) |
| ADR-010 | Secrets: SSM Parameter Store vs Secrets Manager | **Approved by PO 2026-12-09** |
| ADR-011 | LLM observability: own tables + OTel vs Langfuse vs LangSmith | **Accepted 2026-12-10** (architecture approval) |
| ADR-012 | Cloud vs self-hosted models (hybrid AI) | **Accepted 2026-12-10** (architecture approval) |
| ADR-013 | AWS region and data residency | **Approved by PO 2026-12-09** |
| ADR-014 | Tenancy model for future commercialisation | **Approved by PO 2026-12-09** |
| ADR-015 | Infrastructure as Code: OpenTofu vs Terraform vs CDK | **Approved by PO 2026-12-09** |
| ADR-016 | Origin protection: CloudFront VPC origin vs prefix list + secret header | **Approved by PO 2026-12-10** (Round 1, F-04) |
| ADR-017 | Disaster-recovery region: ap-south-2 vs ap-southeast-1 | **PROPOSED / PENDING PO APPROVAL** – OQ-17 (Round 1, F-09) |
| ADR-018 | Storage of per-user OAuth credentials | **PROPOSED / PENDING PO APPROVAL** – OQ-22 (Round 1, F-14) |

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

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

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

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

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

**Implementation conditions (added after the Round 1 review, F-07; the decision itself is unchanged).** The approval assumes conditions C1–C8 in [Agent §2.2](JARVIS_Agent_Architecture.md#22-checkpoint-durability-and-recovery-conditions-f-07): durable PostgreSQL checkpointer with synchronous durability for side-effect graphs; stable thread/run IDs; one side effect per node and no side effects before `interrupt()`; idempotent external effects with reconciliation; one runner per run; defined recovery and graph-version rules; crash/restart and approval-resume tests. Checkpoints do not by themselves guarantee exactly-once external actions: a node interrupted by a crash runs again. A Phase 1 spike (V-01) must confirm the durability behaviour of the pinned LangGraph.js version; if it fails, the fallback is to keep LangGraph for graph logic and to move side-effect execution fully into the Tool Gateway's own idempotent job, which the design already supports.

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

**Cost implications.** At 300 requests/day (≈ 37,000 model calls/month), putting every call on the top tier would cost ≈ $810/month, compared with ≈ $360 with routing; at the pilot's ≈ 100 requests/day, routing costs ≈ $122/month (Deployment §8.4; figures updated in Round 2 for the corrected cache-read prices, R2-11).

**Recommendation.** **B**, with Anthropic Claude as the primary provider (Haiku 5.5 / Sonnet 5.5 / Opus 5.5 routes) and OpenAI as the fallback. Model IDs live in configuration. Every route change passes the eval gate. Providers are not fully interchangeable: routes declare required capabilities, and provider-specific features need adapters with defined fallbacks ([Integration §7.1](JARVIS_Integration_Architecture.md#71-provider-capability-matrix-and-conformance-f-13)).

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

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

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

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

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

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

**Security implications.** A keeps job payloads inside the encrypted DB. **The pg-boss tables themselves are not under RLS** (documented exception, Round 2 R2-01). They are protected by a separate queue role, ID-only MAC-signed payloads and worker revalidation of the tenant and project context ([Data §8.5](JARVIS_Data_Architecture.md#85-background-jobs-and-the-pg-boss-queue-r2-01)). B and C need separate encryption and access policies.

**Cost implications.** A: $0. B: ≈ $0–2. C: +$12–25/month.

**Recommendation.** **A.** Revisit (B) if job throughput or DB load becomes a bottleneck.

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

---

## ADR-009 – Identity provider: Cognito vs Keycloak

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. Amazon Cognito** | Managed; MFA/passkeys; free tier up to 10k MAU (Essentials/Lite — verify current tiering); federation for future enterprise customers | AWS lock-in for user store (export is limited — passwords not exportable); customisation limits |
| B. Keycloak (Apache-2.0) self-hosted | Full control, portable, rich features | ≈ $20–30/month compute + DB; patching and HA are our job; security-critical component run by one person |
| C. Auth0 / Clerk (COM) | Excellent DX | Paid at scale; data outside AWS |

**Security implications.** A security-critical service is better managed by AWS than by a single operator. The `IdentityProvider` port keeps the app on standard OIDC.

**Recommendation.** **A**, behind standard OIDC so a later move to Keycloak is possible.

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

---

## ADR-010 – Secrets: SSM Parameter Store vs Secrets Manager

| Option | Advantages | Disadvantages |
|---|---|---|
| A. Secrets Manager for all | Rotation, cross-region replication | $0.40/secret/month + API calls |
| B. SSM Parameter Store (SecureString) for all | Free (standard tier), KMS-encrypted, IAM-controlled | No built-in rotation |
| **C. Hybrid**: SSM for API keys/config; Secrets Manager only for auto-rotated DB credentials (RDS-managed master secret) | Rotation where it matters; near-zero cost | Two APIs (hidden behind credential broker) |

**Recommendation.** **C.** Cost ≈ $1–2/month.

**Scope note (Round 1 review, F-14; decision unchanged).** ADR-010 covers platform and provider secrets. Per-user OAuth refresh tokens are handled by ADR-018 (Proposed), which stores them envelope-encrypted in the database. The PO is asked to confirm this scope split (OQ-22).

**Status:** Approved by Product Owner on 2026-12-09, subject to independent ChatGPT review.

---

## ADR-011 – LLM observability

| Option | Licence / class | Advantages | Disadvantages |
|---|---|---|---|
| **A. OpenTelemetry → CloudWatch/X-Ray + JARVIS run tables + Run Inspector UI** | OSS + MCS | No extra service; data stays in our DB; joins with cost/audit | Must build a simple inspector UI |
| B. Langfuse self-hosted | MIT core | Rich LLM tracing, evals, prompt mgmt | v3 needs ClickHouse + Redis + S3 → heavy for MVP |
| C. Langfuse Cloud / LangSmith | COM SaaS | Zero ops | Prompts and business data sent to a third party; cost grows with volume |

**Recommendation.** **A** for Release 1. Revisit B when debugging needs exceed the inspector.

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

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

**Status:** Accepted on 2026-12-10 as part of the PO's documentary architecture approval ([Approval Record](JARVIS_Architecture_Approval_Record.md)).

---

## ADR-013 – AWS region and data residency

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. ap-south-1 (Mumbai)** | Low latency for Chennai users; India data-residency friendly (DPDP) | Some services/models launch later; prices sometimes slightly higher |
| B. us-east-1 | Cheapest; every service and Bedrock model first | Latency (~250 ms RTT); data outside India |
| C. ap-south-2 (Hyderabad) | India, second region for DR | Fewer services |

Note: LLM API calls to Anthropic/OpenAI may be processed outside India regardless of the AWS region, unless regional processing options are used (OQ-05/OQ-07).

**Recommendation.** **A** for primary; DR copy to C (in-country) or ap-southeast-1.

**Scope note (Round 1 review, F-09; decision unchanged).** The primary region and the 24 h region-loss RPO remain as approved. The DR region is now assessed in ADR-017 (Proposed: ap-south-2, subject to service validation), which needs a separate PO decision (OQ-17).

**Status:** Approved by Product Owner on 2026-12-09 (via OQ-07), subject to independent ChatGPT review.

---

## ADR-014 – Tenancy model for future commercialisation

| Option | Advantages | Disadvantages |
|---|---|---|
| A. Single-tenant, no tenant concept | Simplest | Rewrite needed for commercialisation |
| **B. Pooled multi-tenant readiness: `tenant_id` on all rows + RLS; one tenant at launch** | Small extra effort now; enables SaaS later; RLS also gives project isolation | Need discipline and tests for tenant context |
| C. Silo per tenant (DB or account per customer) | Strong isolation for enterprise buyers | Expensive; premature |

**Recommendation.** **B.** Offer C later as a premium tier if customers demand it. Commercial launch itself remains a separate, unapproved decision (OQ-01).

**Implementation conditions (added after the Round 1 review, F-02; the decision itself is unchanged).** `tenant_id` (and `project_id` where relevant) on every tenant-owned table including child tables, with composite foreign keys; `ENABLE` and `FORCE ROW LEVEL SECURITY` with policies per table; an application role that is neither owner nor `BYPASSRLS`; transaction-scoped context that fails closed; documented global tables; isolation and catalog tests as a blocking gate. Details: [Data §8](JARVIS_Data_Architecture.md#8-access-control-in-the-data-tier-f-02).

**Clarification (Round 2, R2-01; the decision is unchanged).** RLS covers every table holding business data. The pg-boss job queue is the one documented exception: it holds no business content, only minimal opaque identifiers and operational metadata (wording corrected in Round 3, R3-06), and every business access a job causes runs under RLS with a context the worker re-derives ([Data §8.5](JARVIS_Data_Architecture.md#85-background-jobs-and-the-pg-boss-queue-r2-01)).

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

---

## ADR-016 – Origin protection for the public entry point (Round 1 review F-04)

**Context.** CloudFront and AWS WAF protect the application only if the load balancer behind them cannot be reached directly. An internet-facing ALB with an open security group allows CloudFront and WAF to be bypassed.

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. CloudFront VPC origin + internal ALB** | No public endpoint at all; no shared secret to rotate; no extra charge | Newer CloudFront feature; region and SSE behaviour must be validated (V-03) |
| B. Internet-facing ALB + CloudFront origin-facing prefix list + secret header | Well-known pattern; works everywhere | The prefix list is shared by all CloudFront customers, so the secret header is essential; header rotation needed; ALB still has public IPs |
| C. Internet-facing ALB, application checks only | Simplest | Bypass possible; WAF ineffective |

**Security implications.** A removes the bypass entirely. B is acceptable as long as the header is secret, rotated and checked by an ALB listener rule. C is rejected.

**Cost implications.** A: $0 extra, and it saves the ALB's public IPv4 addresses (≈ $7/month). B: ≈ $0.40/month for the header secret.

**Recommendation.** **A**, with **B as the fallback** if validation V-03 fails. Applies to staging and production.

**Benefits and risks.** Benefit: no direct path to the application from the internet in any environment. Risk: VPC origins are a newer CloudFront feature; long-lived SSE streams and the Mumbai region must be validated. If B is used, a leaked header value would re-open the bypass until rotation.

**Operational implications.** A: nothing to rotate; the ALB security group allows only the CloudFront VPC-origin service. B: 90-day header rotation with dual-value overlap (runbook). Both: a test that calls the ALB directly and expects failure runs in every environment.

**Relation to WAF.** ADR-016 is about origin protection only. Whether the lean pilot has WAF is a separate proposal (PC-01, OQ-19). ADR-016 is useful with or without WAF.

**Dependencies and validation.** V-03 (Phase 1, before the staging edge is built).

**Decision status:** **Approved by the PO on 2026-12-10** at the documentary architecture approval: option A (CloudFront VPC origin to an internal ALB), fallback B. Implementation gate: V-03.

---

## ADR-017 – Disaster-recovery region (Round 1 review F-09)

**Context.** ADR-013 (approved) fixes `ap-south-1` as the primary region with a region-loss RPO of 24 h, but it left the DR region open ("C (in-country) or ap-southeast-1"). The review recommends assessing ap-south-2. This ADR does **not** change ADR-013.

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. ap-south-2 (Hyderabad)** | Backups stay in India (DPDP-friendly, consistent with ADR-013); different seismic zone from Mumbai | Newer region; every service in the recovery runbook must be verified (V-08) |
| B. ap-southeast-1 (Singapore) | Mature region; all services available | Backups leave India |
| C. No cross-region copy | Cheapest | Contradicts OQ-07 (daily cross-region copy) |

**Security implications.** Backup copies are re-encrypted with a key in the DR region (or a KMS multi-Region key); the DR backup vault uses AWS Backup Vault Lock.

**Cost implications.** ≈ $3–8/month at MVP size for snapshot copy and storage (Deployment §8.3).

**Recommendation.** **A**, provided V-08 confirms service availability; otherwise **B**.

**Benefits and risks.** A: backups stay in India, the simplest DPDP position. Risk: a service needed for recovery may be missing in the newer region, which would force a workaround (for example re-inviting users if Cognito is missing). B: mature, but backups leave India, which the legal review (OQ-11) would need to accept.

**Operational implications.** The recovery runbook targets the chosen region; an annual DR game day restores there (Deployment §9). The DR backup vault uses Vault Lock; copies are kept 35 days.

**Dependencies and validation.** V-08 (service availability) must pass **before** the PO decides OQ-17; the decision is needed before Phase 6.

**Decision status:** **PROPOSED / PENDING PO APPROVAL** (OQ-17). Not approved.

---

## ADR-018 – Storage of per-user OAuth credentials (Round 1 review F-14)

**Context.** ADR-010 (approved) chose SSM Parameter Store + Secrets Manager for platform and provider secrets. Per-user Google OAuth refresh tokens are a different kind of secret: one per user and connection, created and revoked by users at run time, and needing per-user isolation. This ADR clarifies the scope of ADR-010; it does not change it.

| Option | Advantages | Disadvantages |
|---|---|---|
| **A. Database table with application envelope encryption** (KMS data key from the secrets CMK, encryption context `{tenant_id, user_id, connection_id}`), RLS per user | Per-user isolation by RLS and encryption context; transactional with connection state; easy revocation; no per-secret fee | Application code handles envelope encryption (well-known pattern, tested) |
| B. One SSM SecureString parameter per user | Uses ADR-010's store | Parameter sprawl; IAM cannot express "only for this user" inside one task role; harder lifecycle |
| C. One Secrets Manager secret per user | Rotation features | $0.40 per secret per month; same IAM limitation |

**Security implications.** A keeps ciphertext only in the DB; plaintext exists only briefly in the credential broker. A stolen DB backup is useless without KMS access and the right encryption context. KMS decrypt calls are logged in CloudTrail.

**Cost implications.** A: KMS requests only (cents). B: free up to the standard-parameter limit. C: ≈ $4/month for 10 users.

**Recommendation.** **A.** ADR-010 continues to govern platform and provider secrets.

**Benefits and risks.** Benefit: isolation per user by RLS and encryption context, and revocation in the same transaction as the connection state. Risk: the envelope-encryption code is security-critical. It must be covered by unit tests, cross-user tests and the V-12 test plan.

**Operational implications.** KMS automatic key rotation needs no re-encryption of stored ciphertexts. Disconnect, offboarding and erasure delete the ciphertext and revoke at Google (Integration §4.3.1).

**Dependencies and validation.** The Google OAuth app configuration (OQ-24, Integration §4.3.2) and V-12 (Phase 5). Write scopes only if the PO approves OQ-23.

**Decision status:** **PROPOSED / PENDING PO APPROVAL** (OQ-22), because it touches the scope of approved ADR-010. Not approved.
