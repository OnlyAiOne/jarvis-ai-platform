# JARVIS – Deployment Architecture

| Field | Value |
|---|---|
| Version | 0.1 – Draft for review |
| Status | Proposed — **no AWS resources are created by this document** |
| Jira | JARVIS-16, JARVIS-46, JARVIS-47, JARVIS-48, JARVIS-49 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Deployment principles

- **Managed over self-run** where the managed service is cheap. **Self-run open source** where the managed service is expensive relative to the value.
- **Everything as code** (OpenTofu, ADR-015). No click-ops in staging or prod.
- **Separate AWS accounts** per environment under AWS Organizations (free): `jarvis-dev`, `jarvis-staging`, `jarvis-prod`, plus `jarvis-security` (log archive, CloudTrail). This limits blast radius and makes cost visible.
- **Immutable container images**, promoted (not rebuilt) from staging to prod.
- **ARM64 / Graviton** everywhere (≈ 20 % cheaper Fargate, cheaper RDS t4g).
- **Region:** `ap-south-1` (Mumbai), approved by the PO on 2026-12-09 (ADR-013, OQ-07).

## 2. AWS deployment architecture (production)

```mermaid
flowchart TB
    U["Users"] --> R53["Route 53<br/>jarvis.example domain"]
    R53 --> CF["CloudFront<br/>+ AWS WAF web ACL"]
    CF -->|"/*"| S3W[("S3 - web bucket<br/>OAC, private")]
    CF -->|"/api/*"| ALB

    subgraph VPC["VPC 10.20.0.0/16 - ap-south-1, 2 AZs"]
        subgraph PubA["Public subnet AZ-a"]
            ALB["Application Load Balancer<br/>HTTPS, ACM cert"]
            NAT["NAT<br/>NAT Gateway or fck-nat"]
        end
        subgraph PrivA["Private app subnets AZ-a / AZ-b"]
            API1["ECS Fargate task<br/>jarvis-api ARM64"]
            API2["ECS Fargate task<br/>jarvis-api ARM64"]
            WK1["ECS Fargate task<br/>jarvis-worker ARM64"]
            AV["ECS Fargate task<br/>clamav sidecar service"]
        end
        subgraph PrivD["Private data subnets AZ-a / AZ-b"]
            RDSP[("RDS PostgreSQL 16<br/>primary AZ-a")]
            RDSS[("Standby AZ-b<br/>Multi-AZ")]
        end
        VPCE["VPC endpoints<br/>S3 gateway; SSM, Secrets, ECR, Logs interface"]
    end

    ALB --> API1
    ALB --> API2
    API1 --> RDSP
    API2 --> RDSP
    WK1 --> RDSP
    RDSP -.->|"sync replication"| RDSS
    API1 --> VPCE
    WK1 --> VPCE
    WK1 --> AV
    VPCE --> S3D[("S3 documents<br/>SSE-KMS, versioned")]
    VPCE --> SSM["SSM Parameter Store /<br/>Secrets Manager"]
    API1 --> NAT
    WK1 --> NAT
    NAT --> EXT["LLM APIs, Jira, GitHub, Google"]

    subgraph Shared["Regional services"]
        COG["Cognito user pool"]
        KMS["KMS CMKs"]
        CW["CloudWatch logs, metrics, alarms, X-Ray"]
        ECR["ECR - images"]
        SES["SES"]
        GD["GuardDuty + CloudTrail"]
        BK["AWS Backup<br/>cross-region copy"]
    end
    API1 --> COG
    API1 --> CW
    WK1 --> CW
    RDSP --> BK
    S3D -.->|"replication, optional"| DRB[("S3 in DR region")]
```

**Explanation.** CloudFront is the single public entry point. It serves the SPA from a private S3 bucket (Origin Access Control) and forwards `/api/*` to an ALB, protected by WAF. The API runs as **two Fargate tasks across two AZs** for availability. The worker runs as one or more tasks, scaled by queue depth. A ClamAV service scans uploads. **RDS PostgreSQL is Multi-AZ** in production (a synchronous standby gives automatic failover in about 1–2 minutes). Tasks reach S3 and AWS APIs through VPC endpoints. Calls to external SaaS and LLM APIs leave through NAT. Backups are copied to a second region for disaster recovery.

## 3. Environments

| Aspect | Dev | Staging | Production |
|---|---|---|---|
| Purpose | Developer work, unit/integration tests | Pre-prod, E2E, evals, perf tests, UAT | Real use |
| Where it runs | **Local Docker Compose** (Postgres+pgvector, LocalStack S3, Ollama) + small shared AWS account for S3/Cognito tests | AWS `jarvis-staging` | AWS `jarvis-prod` |
| API tasks | local | 1 × 0.5 vCPU / 1 GB | 2 × 0.5 vCPU / 1 GB (autoscale 2–4) |
| Worker tasks | local | 1 × 0.5 vCPU / 1 GB | 1 × 1 vCPU / 2 GB (autoscale 1–3) |
| Schedule | – | **Weekdays ~8 h/day** (scheduled scale-to-zero, RDS stopped off-hours) | 24 × 7 |
| RDS | local container | db.t4g.micro, Single-AZ, 20 GB | db.t4g.small, **Multi-AZ**, 50 GB gp3, PITR 35 days |
| Networking | – | Tasks in public subnets with public IP (no NAT); inbound only from ALB SG | Private subnets + NAT + VPC endpoints |
| WAF | – | off (or IP allowlist only) | on |
| Data | synthetic | synthetic + anonymised samples | real |
| LLM | Ollama local + low-cap API key | API keys with staging budget | API keys with prod budget |
| Deploy trigger | – | merge to `main` | manual approval of a staging-verified release |

**PO decision OQ-15 (2026-12-09):** production **goes live in the lean configuration**: 1 API task, Single-AZ db.t4g.small, fck-nat, no WAF, no interface endpoints (≈ $110–130/month). It is upgraded to the configuration in the table above (2 API tasks, Multi-AZ RDS, WAF) when real business use starts. Until that upgrade, NFR-01 is best effort (≈ 99 %). The upgrade is a configuration change in OpenTofu, not a redesign.

## 4. CI/CD architecture

```mermaid
flowchart LR
    DEV["Developer / Claude<br/>feature branch"] --> PR["Pull request"]
    PR --> CI1["CI: lint, typecheck,<br/>unit tests Vitest,<br/>boundary rules"]
    CI1 --> CI2["CI: integration tests<br/>Testcontainers Postgres+pgvector"]
    CI2 --> CI3["CI: security<br/>gitleaks, Semgrep, pnpm audit,<br/>OpenTofu plan + checkov/tfsec"]
    CI3 --> CI4["CI: agent evals - smoke<br/>promptfoo with fake + cheap model"]
    CI4 --> REV["Code review<br/>human + ChatGPT review"]
    REV --> MRG["Merge to main"]
    MRG --> BLD["Build ARM64 image<br/>SBOM, Trivy scan, push to ECR<br/>tag = git SHA"]
    BLD --> MIG["DB migration job<br/>staging, expand-only"]
    MIG --> STG["Deploy to staging<br/>ECS rolling update"]
    STG --> E2E["E2E Playwright, API tests,<br/>full eval suite, ZAP baseline,<br/>k6 smoke"]
    E2E --> GATE{"Quality gates pass?"}
    GATE -- no --> FIX["Block release<br/>open defect"]
    GATE -- yes --> APP["Manual approval<br/>Product Owner"]
    APP --> PMIG["Prod migration<br/>expand-only"]
    PMIG --> PROD["Deploy to prod<br/>ECS rolling, circuit breaker + auto-rollback"]
    PROD --> SMK["Post-deploy smoke + canary<br/>CloudWatch Synthetics"]
    SMK -->|"alarm"| RB["Automatic rollback<br/>previous task definition"]
```

**Explanation.** Pull requests run fast checks first (lint, types, unit), then integration tests against a real PostgreSQL with pgvector in Testcontainers, then security scans, then a small agent-evaluation smoke suite. After review and merge, one image is built **once**, scanned, signed with its SBOM, and deployed to staging. Staging runs the full E2E suite, the complete agent and RAG eval suite, a ZAP baseline scan and a k6 smoke test. Only a green staging build can be promoted, and the Product Owner approves the production release manually. ECS deployment circuit breakers roll back automatically if new tasks fail health checks. Synthetic canaries roll back on alarm.

| Item | Choice |
|---|---|
| CI | GitHub Actions (free minutes for private repos: 2,000 min/month on Free plan; self-hosted runner is a free alternative) |
| AWS auth | GitHub OIDC → IAM role per environment (no static keys) |
| Migrations | drizzle-kit, **expand → migrate → contract** pattern so rollback of the app never needs a DB rollback |
| Release | Semantic versioning, Conventional Commits, changelog generated |
| Infra | OpenTofu plan on PR (commented), apply on merge (staging) / on approval (prod) |
| Feature flags | DB-backed flags in `config` module (no paid flag service) |

## 5. Performance and scalability

| Dimension | Approach |
|---|---|
| API | Stateless; ECS Service Auto Scaling on CPU 60 % and ALB request count; SSE connections limited per task (e.g. 500) |
| Worker | Scale on pg-boss queue depth (custom CloudWatch metric) |
| LLM latency | Streaming; small model for classify/guards; parallel tool calls where independent; prompt caching |
| DB | Connection pooling in app (pg pool ≤ 10 per task); RDS Proxy only if connection count demands it (cost); read replica in later phases |
| Vector search | HNSW index; filtered by project; target p95 < 150 ms at ≤ 1 M chunks. Re-evaluate the dedicated vector DB beyond ~5–10 M chunks or p95 > 300 ms (ADR-005) |
| Caching | CloudFront for static assets; in-process LRU for config; provider prompt caching |
| Limits | Per-user concurrency (3 active runs), per-tenant rate limits, budgets |
| Growth path | Split worker by queue (ingestion vs agent runs) → separate services; add Valkey (BSD) cache if needed; move to Aurora Serverless v2 only if load is spiky and justifies the cost |

## 6. Observability and monitoring

| Signal | Tooling | Details |
|---|---|---|
| Traces | OpenTelemetry SDK → ADOT collector sidecar → AWS X-Ray | Span per HTTP request, graph node, model call (gen_ai semantic conventions), tool call, DB query |
| Metrics | OTel / EMF → CloudWatch | Requests, latency, errors, run duration, steps per run, tokens, cost/run, approvals pending, queue depth, RAG hit rate |
| Logs | pino JSON → CloudWatch Logs (retention 30 days dev/staging, 90 days prod) | PII-redacted; no prompt bodies |
| LLM traces | `agent_run`/`run_step`/`model_call`/`tool_call` tables + Run Inspector UI | Prompt/completion stored 30 days (encrypted) for debugging and evals |
| Dashboards | CloudWatch dashboards: Platform health, AI quality & cost, Security | Free tier covers 3 dashboards |
| Alarms → SNS → email/phone | 5xx rate > 2 % (5 min), p95 latency > SLO, queue age > 5 min, DLQ > 0, RDS CPU > 80 %, storage < 20 %, daily LLM spend > 80 % budget, auth failures spike, GuardDuty high finding, audit chain verify fail |
| Synthetics | CloudWatch Synthetics canary: login + "ping" chat every 15 min (prod) | |
| Optional upgrade | Langfuse (MIT core) self-hosted or cloud for richer LLM tracing **if** the in-house Run Inspector is not enough (ADR-011) | |

## 7. Component licence and cost register

Class: **OSS** = OSI-approved open source · **SA** = source-available · **COM** = commercial/proprietary · **MCS** = managed cloud service.
Licence information reflects the projects' published licences as of late 2026. **Re-verify before approval**, because some projects have changed licences in the past.

| Component | Class | Licence | Commercial-use restriction | Cost | Free alternative |
|---|---|---|---|---|---|
| React, Vite, TanStack, Tailwind, shadcn/ui | OSS | MIT | None | $0 | – |
| TypeScript | OSS | Apache-2.0 | None | $0 | – |
| NestJS | OSS | MIT | None | $0 | – |
| LangGraph.js / LangChain.js | OSS | MIT | None (LangSmith/LangGraph Platform are COM, **not used**) | $0 | – |
| OpenAI Agents SDK | OSS | MIT | None | $0 | evaluated, not selected |
| CrewAI | OSS | MIT | None (CrewAI Enterprise is COM) | $0 | evaluated, not selected |
| Vercel AI SDK | OSS | Apache-2.0 | None | $0 | LiteLLM (MIT) |
| Anthropic / OpenAI SDKs | OSS | MIT | Use bound by API terms | $0 | – |
| PostgreSQL 16 | OSS | PostgreSQL | None | via RDS | self-managed on EC2 |
| pgvector | OSS | PostgreSQL | None | $0 | – |
| pg-boss | OSS | MIT | None | $0 | – |
| Drizzle ORM | OSS | Apache-2.0 | None | $0 | Kysely (MIT) |
| ClamAV | OSS | GPL-2.0 | Run as separate process → no copyleft impact on JARVIS | compute only | – |
| Tesseract, pdfjs, mammoth, exceljs | OSS | Apache-2.0 / BSD / MIT | None | $0 | – |
| OpenTelemetry, ADOT | OSS | Apache-2.0 | None | $0 | – |
| OpenTofu | OSS | MPL-2.0 | None | $0 | AWS CDK (Apache-2.0) |
| Terraform | SA | BUSL-1.1 | Restricts competing hosted offerings | – | **replaced by OpenTofu** |
| n8n | SA | Sustainable Use License + n8n Enterprise | Internal use OK; **not** for embedding/reselling in a commercial product without a commercial licence | $0 self-host (compute) / paid cloud | Activepieces (MIT core), Temporal (MIT), pg-boss |
| Langfuse (optional) | OSS (core) | MIT (+ `ee` dirs commercial) | Enterprise features paid | $0 self-host (heavy: ClickHouse, Redis) / cloud tiers | own tables (chosen) |
| Ollama | OSS | MIT | None | $0 | vLLM (Apache-2.0), llama.cpp (MIT) |
| Open-weight models | varies | e.g. Apache-2.0 (Mistral 7B, many Qwen), Llama Community License (SA-like: acceptable-use + > 700 M MAU clause), Gemma Terms | Check per model | compute | – |
| Vitest, Playwright | OSS | MIT / Apache-2.0 | None | $0 | – |
| k6 | OSS | AGPL-3.0 | Used as an internal test tool, not distributed → no impact | $0 (Grafana Cloud k6 is paid, not needed) | Artillery (MPL-2.0) |
| promptfoo | OSS | MIT | None | $0 | Ragas (Apache-2.0, Python) |
| OWASP ZAP, Trivy, gitleaks | OSS | Apache-2.0 / Apache-2.0 / MIT | None | $0 | – |
| Semgrep CE | OSS | LGPL-2.1 (engine); rules licence varies | Pro rules are paid | $0 | CodeQL (free for public repos) |
| SearXNG (optional) | OSS | AGPL-3.0 | Run unmodified as separate service | compute | – |
| GitHub Actions | COM | – | – | Free tier | self-hosted runner |
| Jira Cloud | COM | – | – | Free up to 10 users | – |
| Anthropic API, OpenAI API | COM | API terms | Check no-training, resale terms (OQ-05) | usage-based | Ollama/vLLM |
| Azure AI Speech (optional) | COM / MCS | – | – | usage-based (free tier available) | whisper.cpp (MIT) |
| AWS: ECS Fargate, RDS, S3, CloudFront, ALB, Cognito, KMS, SSM, Secrets Manager, CloudWatch, WAF, GuardDuty, SES, Backup, Bedrock | MCS | AWS terms | – | see §8 | see ADRs |

**Paid-service justification (required by the open-source-first rule):**

| Paid service | Business justification | Free / cheaper alternative considered |
|---|---|---|
| RDS PostgreSQL | Automated backups, PITR, Multi-AZ failover, patching. A single operator cannot safely run a DB | PostgreSQL on EC2 (≈ 40 % cheaper, but manual HA/backup) |
| ECS Fargate | No servers to patch; per-second billing | ECS on EC2 / a single EC2 with Docker Compose (cheaper, more ops, no HA) |
| ALB | TLS termination, health checks, multi-task routing | CloudFront → single task (no HA); API Gateway HTTP API + VPC link (cheap at low volume, worse for SSE) |
| Cognito | Free ≤ 10k MAU; managed MFA/passkeys | Keycloak (Apache-2.0) self-hosted ≈ $20–30/month compute + ops |
| Secrets Manager | Automatic RDS credential rotation | SSM Parameter Store (free; used for everything else) |
| WAF | Managed OWASP + bot rules in front of a public AI endpoint | Rate limiting in app only (weaker) |
| NAT Gateway | Managed, HA egress | fck-nat (MIT) on t4g.nano ≈ $3–4/month (single instance; acceptable for MVP) |
| GuardDuty | Threat detection with no agents | CloudTrail + manual review |
| LLM APIs | Frontier-quality reasoning; no GPU ops | Self-hosted open-weight models (§10) |

## 8. AWS monthly cost model

**Assumptions:** list prices (USD, on-demand) approximated for late 2026, ARM64, 730 h/month, ≤ 10 users, ~300 chat requests/day, ~5 GB documents. Prices in `ap-south-1` can differ from `us-east-1`. **Validate with the AWS Pricing Calculator before approval.** These are planning estimates, not quotes. Free-tier credits are not counted.

### 8.1 Development

| Item | Monthly |
|---|---|
| Local Docker (Postgres, LocalStack, Ollama) | $0 |
| Shared dev AWS account: S3 (< 5 GB), Cognito dev pool, SSM, CloudWatch minimal, ECR | $3–6 |
| KMS key (1) | $1 |
| AWS Budgets alerts | $0 |
| **Infra subtotal** | **≈ $5–10** |
| LLM (dev API key with hard cap; Ollama for most local runs) | $10–30 |

### 8.2 Staging (weekdays, ~176 h/month)

| Item | Calculation | Monthly |
|---|---|---|
| Fargate API 0.5 vCPU / 1 GB ARM | ~$0.0198/h × 176 h | $3.5 |
| Fargate worker 0.5 vCPU / 1 GB ARM | same | $3.5 |
| RDS db.t4g.micro Single-AZ | ~$0.016/h × 176 h + 20 GB gp3 | $5 |
| ALB (always on) | ~$0.0225/h × 730 + LCU | $18 |
| Public IPv4 (tasks + ALB) | $0.005/h per IP | $5 |
| CloudWatch, S3, ECR, KMS, Route 53 | | $6–10 |
| **Infra subtotal** | | **≈ $35–50** |
| LLM (eval suites, E2E) | | $20–60 |

*Saving option:* create/destroy the staging ALB with the schedule via OpenTofu (saves ~$12) at the cost of slower start-up.

### 8.3 Production (24 × 7)

| Item | Calculation | Monthly |
|---|---|---|
| Fargate API 2 × 0.5 vCPU / 1 GB ARM | 2 × ~$14.4 | $29 |
| Fargate worker 1 × 1 vCPU / 2 GB ARM | ~$28.8 | $29 |
| Fargate ClamAV 0.25 vCPU / 1 GB (or scan in worker) | | $0–9 |
| RDS db.t4g.small **Multi-AZ** + 50 GB gp3 | ~$47 + ~$12 | $59 |
| Backups beyond free allocation + cross-region copy | | $3–6 |
| ALB | | $19 |
| NAT: fck-nat t4g.nano **or** NAT Gateway | $4–5 **or** ~$33 + data | $5–37 |
| Public IPv4 (ALB ×2, NAT) | | $8–11 |
| VPC interface endpoints (SSM, Secrets, ECR api/dkr, Logs) × 1 AZ | ~$7.3 each | $0–37 *(optional; via NAT is cheaper at low volume)* |
| WAF (1 ACL + ~5 rules + requests) | | $11 |
| CloudFront + S3 web | always-free tier mostly | $1 |
| S3 documents + audit archive | ~20 GB + requests | $2 |
| CloudWatch (logs ~5 GB, metrics, 10 alarms, 1 canary) | | $12–18 |
| KMS (3 CMKs) | | $3 |
| Secrets Manager (≈ 3) + SSM | | $1.5 |
| GuardDuty, CloudTrail | | $5–10 |
| Cognito (Essentials, < 10k MAU) | free tier | $0 |
| Route 53 zone + queries, SES | | $1–2 |
| ECR | | $1 |
| **Infra subtotal (recommended config)** | | **≈ $170–240** |
| **Lean config** (single-AZ RDS, 1 API task, fck-nat, no WAF, no interface endpoints) | | **≈ $110–130** |

### 8.4 LLM usage cost model (production)

Assumptions: 300 user requests/day ≈ 9,000/month; average 3 model calls per request (classify, reason, synthesise); average call 6,000 input tokens (incl. RAG context) and 800 output tokens; routing mix 70 % small / 25 % mid / 5 % top. Prices are Anthropic first-party list prices (per 1 M tokens) at the time of writing: Haiku 5.5 $0.10 in / $0.50 out; Sonnet 5.5 $2 / $10; Opus 5.5 $4 / $20.

| Route | Cost per call | Share | Weighted |
|---|---|---|---|
| small (Haiku 5.5) | 6k × $0.10/M + 0.8k × $0.50/M = $0.0010 | 70 % | $0.0007 |
| mid (Sonnet 5.5) | 6k × $2/M + 0.8k × $10/M = $0.020 | 25 % | $0.0050 |
| top (Opus 5.5) | 6k × $4/M + 0.8k × $20/M = $0.040 | 5 % | $0.0020 |
| **Blended per call** | | | **$0.0077** |

Monthly: 9,000 requests × 3 calls × $0.0077 ≈ **$208** without caching. With prompt caching on stable prefixes (system prompt + tool schemas typically 30–50 % of input) the estimate drops to **≈ $120–170**. With lighter use (100 requests/day) it is ≈ $70. **Embeddings** are negligible (≈ 5 M tokens of documents ≈ cents with a hosted small embedding model). **Web search** tool calls are billed separately by the provider.

Cost controls: hard monthly cap per tenant (**$150 prod, approved by PO, OQ-14**; configurable), daily cap, per-run cap ($0.50 default), alerts at 50/80/100 %, downgrade-to-small-model on cap if configured.

### 8.5 Summary

| Environment | Infra | LLM | Total (indicative) |
|---|---|---|---|
| Dev | $5–10 | $10–30 | **$15–40** |
| Staging | $35–50 | $20–60 | **$55–110** |
| Production – go-live (lean, OQ-15) | $110–130 | $70–150 (cap $150) | **≈ $180–280** |
| Production – full configuration (later) | $170–240 | $70–150 (cap $150) | **≈ $240–390** |

## 9. Backup and disaster recovery

| Item | Design | Target |
|---|---|---|
| RDS | Automated backups + PITR (35 days); Multi-AZ for AZ failure | RPO ≤ 5 min (PITR), AZ failover ~1–2 min |
| Cross-region | AWS Backup copies daily snapshots to a second region (e.g. ap-southeast-1) | Region-loss RPO ≤ 24 h (≤ 15 min would need cross-region read replica, +$25–50/month — OQ-07) |
| S3 | Versioning; lifecycle; optional Cross-Region Replication for documents | – |
| Audit | S3 Object Lock (compliance mode) | Immutable |
| Config / infra | OpenTofu state in S3 (versioned, locked) | Rebuild env from code |
| Secrets | Replicated secrets (Secrets Manager) or re-seed from runbook | – |
| RTO | Same region: ≤ 1 h; region loss: ≤ 4 h (redeploy IaC in DR region, restore snapshot, switch DNS) | NFR-08 |
| Testing | Quarterly restore drill to staging; annual DR game day | Evidence in Jira |

**NFR-08 check:** RPO ≤ 15 min and RTO ≤ 4 h are met for AZ and data-corruption failures (PITR). For a **full region loss**, the design gives RPO ≤ 24 h. **The PO accepted this on 2026-12-09 (OQ-07)**, so no cross-region replica is planned. During lean go-live (Single-AZ RDS), recovery from an AZ failure is a PITR restore into another AZ (RTO ≤ 1 h) instead of automatic failover.

## 10. Cloud-hosted vs self-hosted models and hybrid AI

### 10.1 Comparison

| Criterion | Cloud API (Anthropic / OpenAI) | Amazon Bedrock | Self-hosted open-weight (vLLM/Ollama on GPU) |
|---|---|---|---|
| Quality (reasoning, tool use) | Frontier | Frontier (Claude on Bedrock) + open models | Good for 7–70B models; below frontier on complex agentic tasks |
| Cost at JARVIS MVP volume | ≈ $70–250/month usage | Similar per-token (partner pricing) | **≈ $730+/month per always-on A10G GPU (g5.xlarge)**; ≈ $3–4k for 4×A10G/L4 to serve ~70B |
| Cost at very high volume | Linear with tokens | Linear | Fixed; cheaper per token once utilisation is high |
| Data residency / privacy | Data leaves AWS; provider retention terms apply | Stays in AWS account/region (model availability per region varies) | Full control |
| Operations | None | None | GPU capacity, drivers, model updates, scaling, security patches |
| Scalability | Provider rate limits | AWS quotas | You buy capacity |
| Lock-in | Low via Model Gateway | Low | None |
| Security | Provider SOC 2/ISO; API keys | IAM, VPC endpoints, CloudTrail | Your responsibility |

### 10.2 Recommended hybrid architecture (ADR-012, Proposed)

```mermaid
flowchart LR
    REQ["Model request<br/>route + data class"] --> MG["Model Gateway router"]
    MG -->|"Public / Internal / Confidential<br/>prod default"| API["Cloud API<br/>Anthropic primary, OpenAI fallback"]
    MG -->|"Restricted, if PO approves"| BR["Bedrock in-region<br/>or self-hosted"]
    MG -->|"dev, offline, cheap bulk tasks"| LOC["Ollama local<br/>open-weight model"]
    MG -->|"embeddings"| EMB["Hosted embedding API<br/>or self-hosted embed model"]
```

- **Release 1:** cloud APIs in staging/prod; Ollama for local dev and CI fake/cheap runs; no GPU in AWS.
- **Re-evaluate self-hosting when** any of these is true: sustained LLM spend > ~$1,000/month for tasks an open model passes in evals; a hard data-residency requirement for Restricted data; or a commercial customer requires on-prem/self-hosted.
- The eval suite (QE §5) decides whether an open-weight model is "good enough" per route. The decision is not based on opinion.

## 11. Cost management practices

- AWS Budgets per account with alerts at 50/80/100 % (free for the first 2 budgets).
- Cost allocation tags: `app=jarvis`, `env`, `component`.
- Graviton, Fargate right-sizing after 2 weeks of metrics; Savings Plan (Compute) only after 3 months of stable usage.
- Staging scale-to-zero schedule (EventBridge Scheduler → ECS desired count 0, RDS stop).
- Log retention limits; no debug logging in prod by default.
- LLM: routing, caching, budgets, per-run limits, monthly review of cost per agent/route in the usage dashboard.
- Monthly FinOps review as a Jira recurring task (proposed).
