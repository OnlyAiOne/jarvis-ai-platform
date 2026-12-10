# JARVIS – Deployment Architecture

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-04, R3-05); 0.4 – Round 2 review remediation (R2-05, R2-10, R2-11); 0.3 – Round 1 review remediation (F-04, F-05, F-06, F-09; gaps 6, 7) |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply — **no AWS resources are created by this document** |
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
    R53 --> CF["CloudFront<br/>+ AWS WAF web ACL<br/>target production: required;<br/>lean pilot: only if PC-01 / OQ-19 approved"]
    CF -->|"/*"| S3W[("S3 - web bucket<br/>OAC, private")]
    CF -->|"/api/* via CloudFront VPC origin"| ALB

    subgraph VPC["VPC 10.20.0.0/16 - ap-south-1, 2 AZs"]
        subgraph PubA["Public subnet AZ-a"]
            NAT["NAT<br/>NAT Gateway or fck-nat"]
        end
        subgraph PrivA["Private app subnets AZ-a / AZ-b"]
            ALB["Internal ALB<br/>HTTPS, ACM cert<br/>no public IP"]
            API1["ECS Fargate task<br/>jarvis-api ARM64"]
            API2["ECS Fargate task<br/>jarvis-api ARM64"]
            WK1["ECS Fargate task<br/>jarvis-worker ARM64"]
            AV["ClamAV scanner<br/>task or worker job"]
            ING["jarvis-ingest sandbox<br/>RunTask per document<br/>no IAM, S3 endpoint only"]
        end
        subgraph PrivD["Private data subnets AZ-a / AZ-b"]
            RDSP[("RDS PostgreSQL 16<br/>primary AZ-a")]
            RDSS[("Standby AZ-b<br/>Multi-AZ")]
        end
        VPCE["VPC endpoints<br/>S3 gateway; SSM, Secrets, ECR, Logs interface - optional"]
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
    WK1 -->|"starts, pre-signed URLs"| ING
    ING --> VPCE
    VPCE --> S3D[("S3 documents<br/>quarantine + clean prefixes<br/>SSE-KMS, versioned")]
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
        BK["AWS Backup<br/>daily cross-region copy"]
    end
    API1 --> COG
    API1 --> CW
    WK1 --> CW
    RDSP --> BK

    subgraph SEC["jarvis-security account"]
        AUDA[("Audit archive<br/>S3 Object Lock, 7 years")]
        SIG["KMS signing key<br/>hourly audit checkpoints"]
        LOGA[("CloudTrail + log archive")]
    end
    WK1 -->|"nightly export + signed checkpoint"| AUDA
    WK1 -.-> SIG
    GD --> LOGA

    BK -->|"proposed DR region ap-south-2, OQ-17"| DRB[("Backup vault in DR region")]
```

**Explanation.** The diagram shows the **target full production configuration**. The lean pilot (§3, OQ-15) differs: one API task, Single-AZ RDS, fck-nat, and WAF only if the PO approves PC-01 (OQ-19). CloudFront is the **only** public entry point for the application. It serves the SPA from a private S3 bucket (Origin Access Control) and forwards `/api/*` through a **CloudFront VPC origin** to an **internal** ALB, so the ALB cannot be called directly from the internet and WAF cannot be bypassed (Security §10.1; fallback design there if VPC origins cannot be used). The API runs as **two Fargate tasks across two AZs** for availability. The worker runs as one or more tasks, scaled by queue depth. Uploaded files are scanned by ClamAV and parsed in a separate **ingestion sandbox** task that has no IAM permissions and can reach only S3 (Data §5.1). **RDS PostgreSQL is Multi-AZ** in production (a synchronous standby gives automatic failover in about 1–2 minutes). Tasks reach S3 and AWS APIs through VPC endpoints; calls to external SaaS and LLM APIs leave through NAT. The audit archive and signed audit checkpoints live in the separate `jarvis-security` account. Backups are copied daily to a second region; the **proposed** DR region is ap-south-2 (Hyderabad), which is still a PO decision (OQ-17, §9).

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
| Origin protection (Security §10.1) | – | internal ALB via CloudFront VPC origin | internal ALB via CloudFront VPC origin |
| WAF | – | off (or IP allowlist only) | on in the full configuration; lean pilot: see PC-01 below |
| Data | synthetic | synthetic + anonymised samples | real |
| LLM | Ollama local + low-cap API key | API keys with staging budget | API keys with prod budget |
| Deploy trigger | – | merge to `main` | manual approval of a staging-verified release |

**PO decision OQ-15 (2026-12-09):** production **goes live in the lean configuration**: 1 API task, Single-AZ db.t4g.small, fck-nat, no WAF, no interface endpoints. It is upgraded to the configuration in the table above (2 API tasks, Multi-AZ RDS, WAF) when real business use starts. Until that upgrade, NFR-01 is best effort (≈ 99 %). The upgrade is a configuration change in OpenTofu, not a redesign.

**Updates after the Round 1 review (not yet approved):**

- The lean cost estimate is revised from ≈ $110–130 to **≈ $115–160/month** (§8.3, Round 1), and re-checked against Mumbai list prices in Round 2: **≈ $116–148** (≈ $125–159 with WAF).
- The lean go-live is now described as a **restricted pilot** (invited users only). The **internal ALB behind a CloudFront VPC origin is required in every environment** (Security §10.1). It costs nothing extra and does not change OQ-15.
- **Proposed change PC-01 (OQ-19):** add a minimal AWS WAF web ACL to the lean pilot (≈ $9–11/month), because the pilot is still reachable from the internet. This would change the approved "no WAF" element of OQ-15, so it needs a PO decision. Until the PO decides, OQ-15 stands as approved, and the compensating controls in Security §10.2 apply.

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

## 8. AWS and AI monthly cost model (F-05, F-06)

**Status of these numbers: planning estimates, partly validated.** All figures are in USD, before taxes, for ARM64 and 730 h/month. Free-tier credits are not counted except the permanent free allowances named in a line.

**Price sources (R2-05, R2-11).**

| Source | Date | Used for |
|---|---|---|
| AWS public price list (`pricing.us-east-1.amazonaws.com`, offer files for `ap-south-1`) | Published 2026-11-25, read 2026-12-10 | Fargate, RDS, ALB, public IPv4, VPC endpoints, CloudWatch logs, metrics, alarms and canaries, WAF |
| Anthropic pricing page (`platform.claude.com/docs/en/about-claude/pricing`) | Read 2026-12-10 | Model input, output, cache-write and cache-read prices; web search price |
| Earlier estimates, not yet re-checked | – | NAT instance, GuardDuty, CloudTrail, KMS requests, S3, Route 53, OpenAI fallback prices, Azure Speech, embedding prices |

The remaining lines, a full AWS Pricing Calculator estimate and the provider-side spend-limit features are part of **validation V-07** (Open Questions §6), which is still in progress.

The model keeps **two separate budgets** (review gap 6):

- **AWS infrastructure budget**: AWS Budgets per account, alerts at 50/80/100 %.
- **AI budget**: LLM, search, embeddings, speech and judge-model calls, enforced inside JARVIS by the budget module (§8.5), with provider-side spend limits as a backstop.

### 8.1 Development

| Item | Monthly |
|---|---|
| Local Docker (Postgres, LocalStack, Ollama) | $0 |
| Shared dev AWS account: S3 (< 5 GB), Cognito dev pool, SSM, CloudWatch minimal, ECR | $3–6 |
| KMS key (1) | $1 |
| AWS Budgets alerts | $0 |
| **Infra subtotal** | **≈ $5–10** |
| AI (dev API key with hard cap; Ollama for most local runs) | $10–30 |

### 8.2 Staging (weekdays, ~176 h/month)

| Item | Calculation | Monthly |
|---|---|---|
| Fargate API 0.5 vCPU / 1 GB ARM | $0.0145/h × 176 h | $2.6 |
| Fargate worker 0.5 vCPU / 1 GB ARM | same | $2.6 |
| RDS db.t4g.micro Single-AZ | $0.021/h × 176 h + 20 GB gp3 ($0.131/GB) | $6.3 |
| ALB (always on; internal, behind CloudFront VPC origin) | $0.0239/h × 730 + LCU | $18–19 |
| Public IPv4 (tasks in public subnets, no NAT) | $0.005/h per IP while tasks run | $2–4 |
| CloudFront, CloudWatch, S3, ECR, KMS, Route 53 | | $6–10 |
| **Infra subtotal** | | **≈ $35–45** |
| AI: evaluation suites and E2E (grows with the datasets, QE §5) | Demand: Phases 2–3 $20–40; full datasets (Phase 6) $80–140, more with the larger Round 3 datasets | **$20–100** with the $100 staging cap (OQ-18, decided 2026-12-10) |
| **Total, capped** | Infra ≈ $35–45 + AI ≤ $100 | **≈ $55–145** |
| *Uncapped scenario (not proposed)* | Infra ≈ $35–45 + AI demand up to $140 | *≈ $55–185* |

**Staging cap (R3-04).** With the $100 cap (OQ-18, decided 2026-12-10), staging costs at most ≈ $145/month, under the infrastructure assumptions above. If full-regression demand exceeds the cap, runs are scheduled less often or the PO raises the cap (OQ-18); the cap is not exceeded automatically. The $185 figure applies only to an uncapped scenario.

*Saving option:* create/destroy the staging ALB with the schedule via OpenTofu (saves ~$12) at the cost of slower start-up.

### 8.3 Production (24 × 7)

Two scenarios: the **lean restricted pilot** approved for go-live (OQ-15) and the **full production configuration** used once real business use starts (§3). Prices are Mumbai on-demand list prices from the AWS price list published 2026-11-25 (§8), multiplied by 730 hours.

**Assumptions for both scenarios.**

| Area | Assumption |
|---|---|
| Compute | Fargate ARM64: $0.02383 per vCPU-hour and $0.00261 per GB-hour. Task counts are the baseline counts of §3. Autoscaling above the baseline is a variant (below) |
| RDS | PostgreSQL db.t4g.small: Single-AZ $0.042/h, Multi-AZ $0.084/h. 50 GB gp3 at $0.131 (Single-AZ) or $0.262 (Multi-AZ) per GB-month. Backup storage up to the database size is free; daily cross-region snapshot copies are kept 35 days |
| Networking | Internal ALB $0.0239/h plus 0.1–0.5 LCU at $0.008/LCU-hour. One fck-nat instance (t4g.nano + 8 GB EBS) with one public IPv4 address ($0.005/h). No interface endpoints. Low data volumes (< 50 GB/month out) |
| Edge | CloudFront within the permanent free allowance (1 TB, 10 M requests). WAF: $5 per web ACL, $1 per rule or managed rule group, $0.60 per million requests. **These WAF prices may change from 1 February 2027** (reported by the Round 3 review, not yet verified here); V-07 refreshes them before production (R3-05) |
| Security and logs | 5 CMKs + 1 asymmetric signing key ($1 each) plus requests; ≈ 5 GB logs/month at $0.67/GB ingest; ≈ 10 custom metrics at $0.30; ≈ 15 alarms at $0.10; one canary every 15 minutes at $0.0017 per run (≈ $5) |
| ClamAV | Runs inside the ingestion sandbox task (Data §5.1), so there is no always-on service. Always-on is a variant (V-10 fallback) |
| Excluded | AI usage (separate budget, §8.4); GitHub (outside AWS); **taxes (AWS invoices in India add GST)**; support plans beyond Basic; Savings Plans discounts; dev and staging (§8.1–§8.2) |

| Item | Lean pilot (OQ-15) | Full configuration | Notes |
|---|---|---|---|
| Fargate API | 1 × 0.5 vCPU / 1 GB: $10.6 | 2 × 0.5 vCPU / 1 GB: $21.2 | ARM64 |
| Fargate worker | 1 × 0.5 vCPU / 1 GB: $10.6 | 1 × 1 vCPU / 2 GB: $21.2 | |
| Ingestion sandbox tasks (Data §5.1) | $0–1 | $0–1 | ≈ 1 vCPU-minute per document, including the ClamAV scan |
| RDS PostgreSQL db.t4g.small + 50 GB gp3 | Single-AZ: $30.7 + $6.6 = **$37.2** | **Multi-AZ**: $61.3 + $13.1 = **$74.4** | Corrected in Round 2: v0.3 had $29–31 and $59–62 |
| Backups beyond free allocation + **daily cross-region copy** | $3–6 | $4–8 | Snapshot copy transfer + storage in the DR region at $0.095/GB-month |
| ALB (internal) | $18–21 | $18–22 | $17.45 hourly + LCU |
| NAT | fck-nat: $4–5 | fck-nat (one instance): $4–5 | NAT Gateway is a variant |
| Public IPv4 | 1 address: $3.7 | 1 address: $3.7 | The internal ALB needs no public IP. v0.3 showed $4–8 for the full configuration, which assumed a second NAT address |
| VPC interface endpoints | $0 | $0 | Variant: ≈ $9.5 per endpoint per AZ ($0.013/h; v0.3 had $7.3) |
| AWS WAF | **$0 as approved, or $9–11 with PC-01 (OQ-19)** | $10–13 | 3–5 rules/managed groups + requests. Current list price, **not a permanent production cost**: pricing may change from 1 Feb 2027; refreshed in V-07 before production |
| CloudFront data transfer + requests | $0–2 | $0–3 | Free allowance |
| Internet data transfer out (outside CloudFront) | $0–1 | $0–1 | First 100 GB/month free across services |
| Cross-AZ data transfer | $0–1 | $0–2 | $0.01/GB each way |
| S3 documents, audit export, state | $2–3 | $2–4 | ≈ 20 GB + requests |
| CloudWatch logs, metrics, alarms, canary | $10–16 | $12–20 | See assumptions |
| X-Ray traces | $0–2 | $0–3 | Sampling; first 100k traces free |
| KMS keys and requests | $5–7 | $5–8 | Data, secrets, audit, state CMKs + signing key |
| Secrets Manager (≈ 4) + SSM | $2 | $2 | SSM standard parameters free |
| GuardDuty + CloudTrail | $5–10 | $5–12 | Depends on event volume |
| `jarvis-security` account (log archive, audit Object Lock bucket, signed checkpoints) | $2–5 | $3–6 | |
| Route 53 zone + queries, domain (≈ $12–15/year), SES | $2–3 | $2–3 | |
| ECR | $1 | $1 | |
| Cognito (Essentials, < 10k MAU) | $0 | $0 | |
| **Infra subtotal** | **≈ $116–148** (≈ $125–159 with WAF, PC-01) | **≈ $189–235** | Before taxes |

**Variants not in the baseline** (each needs a decision when it is proposed):

| Variant | Monthly delta | Effect on the full configuration |
|---|---|---|
| Always-on ClamAV service (0.25 vCPU / 2 GB) | + $8 | ≈ $197–243 |
| Second fck-nat instance for AZ resilience (instance + IPv4) | + $8–9 | ≈ $197–244 |
| Both of the above | + $16–17 | ≈ $205–252: **upper bound above $250** |
| NAT Gateway instead of fck-nat | + $37–40 plus $0.056/GB | ≈ $226–275: **above $250** |
| Interface endpoints for SSM, Secrets Manager, ECR and Logs in 2 AZs | + ≈ $76 | ≈ $265–311: **above $250** |
| One extra API task for a full month (autoscaling 2 → 3) | + $10.6 | ≈ $200–246 |
| One extra worker task for a full month (autoscaling 1 → 2) | + $21.2 | ≈ $210–256: upper bound above $250 |

**NFR-09 check (R2-05).** v0.3 gave ≈ $190–255 for the full configuration, and its upper bound exceeded the NFR-09 ceiling of $250. The arithmetic was correct for those inputs, but the inputs were not consistent: they used non-Mumbai Fargate prices, under-priced RDS, counted a second NAT address, and included the always-on ClamAV service. With Mumbai list prices and the baseline defined above, the full configuration is **≈ $189–235 before taxes, within the $250 ceiling** with about $15 headroom at the upper bound. **NFR-09 is unchanged; no revision is proposed.** The variants marked above would exceed it. Any of them, and sustained autoscaling above the baseline, need PO approval as a change to NFR-09 or as an approved exception before they are enabled. An AWS budget alert at 80 % of $250 warns before the ceiling is reached (§11).

The lean pilot is ≈ $116–148 (≈ $125–159 with WAF), essentially the v0.3 range of ≈ $115–160.

**Tooling outside AWS:** GitHub Actions (private repo) – the Free plan includes 2,000 minutes/month; expected use is ≈ 1,500–2,500 minutes, so $0–10/month for overage or a Pro plan. A self-hosted runner is the free alternative.

### 8.4 AI usage cost model (F-05)

**Why the v0.2 figure was wrong.** v0.2 assumed 3 model calls per request at a blended $0.0077 per call: 9,000 × 3 × $0.0077 ≈ $208/month, which already exceeded the $150 cap, and it then claimed ≈ $120–170 with caching without showing the calculation. It also left out guards, rolling summaries, retries, search and judge calls. The model below replaces it.

**Assumptions** (to be replaced with measured values from the Phase 2 usage tables):

- Prices per 1 M tokens, from the Anthropic pricing page read on 2026-12-10 (§8). **Round 2 correction (R2-11):** v0.3 assumed cache reads at 10 % of the input price for every model. That is true only for Haiku 5.5; Sonnet 5.5 and Opus 5.5 bill cache reads at 5 %.

| Route | Model | Input | Cache write (5-min TTL) | Cache read | Output |
|---|---|---|---|---|---|
| small | Claude Haiku 5.5 (prompts ≤ 100k tokens) | $0.10 | $0.125 | $0.01 (0.1×) | $0.50 |
| mid | Claude Sonnet 5.5 | $2.00 | $2.50 | **$0.10 (0.05×)** | $10.00 |
| top | Claude Opus 5.5 | $4.00 | $5.00 | **$0.20 (0.05×)** | $20.00 |

  Haiku 5.5 prompts above 100k tokens cost $0.50 / $2.50, and the small route never sends prompts that large. Haiku 5.5 uses a newer tokenizer that counts the same text as more tokens than older Haiku models, so the token counts below are estimates to be measured in V-11. OpenAI fallback prices are not used in this model because the fallback carries only a small share of traffic. They are checked in V-07.
- Cached tokens = the stable prefix (system prompt + tool schemas).

| Call type | Route | Calls per request | Fresh input tokens | Cached input tokens | Output tokens | Cost per call | Cost per request |
|---|---|---|---|---|---|---|---|
| Classify (intent, complexity, risk hint) | small | 1.0 | 500 | 1,500 | 150 | $0.00014 | $0.00014 |
| Input + output guards | small | 1.0 | 1,500 | 0 | 50 | $0.00017 | $0.00017 |
| Specialist reasoning incl. tool loop | mid | 1.5 | 4,000 | 4,000 | 700 | $0.01540 | $0.02310 |
| Synthesis (multi-step requests only) | mid | 0.3 | 3,000 | 2,000 | 600 | $0.01220 | $0.00366 |
| Deep review / long report | top | 0.05 | 8,000 | 4,000 | 1,500 | $0.06280 | $0.00314 |
| Rolling summary / memory proposal | small | 0.2 | 3,000 | 0 | 300 | $0.00045 | $0.00009 |
| Fetched web content read by the model | mid | 0.1 | 15,000 | 0 | 0 | $0.03000 | $0.00300 |
| **Model calls per request** | | **≈ 4.15** | | | | | **$0.0333** |

Check: the blended cost per call is $0.0333 / 4.15 ≈ $0.0080, close to v0.2's $0.0077 (v0.3: $0.0340 and $0.0082 before the cache-read correction). The error in v0.2 was the **number of calls per request**, not the price per call.

| Line | Pilot: 100 requests/day (3,000/month) | Target: 300 requests/day (9,000/month) | Basis |
|---|---|---|---|
| Model calls | $100 | $300 | $0.0333 × requests |
| Retries (≈ 5 %) and cache writes (≈ 5 %) | $10 | $30 | Assumption; measured in Phase 2 (cache writes cost 1.25× input for the 5-minute TTL) |
| Web search | $9 | $27 | 10 % of requests × 3 searches × $10 per 1,000 searches (price confirmed 2026-12-10) |
| Embeddings (query + incremental documents) | ≈ $1–2 | ≈ $2 | Hosted embedding model (OQ-06); initial bulk ingestion of ≈ 20 M tokens is a one-off of a few dollars |
| Speech-to-text (Azure) – **optional** | $0 in Release 1 | $0 in Release 1 | Only in a future voice-enabled scenario (OQ-25, V-14). Then ≈ $0–3 / $0–5: free tier covers ≈ 5 audio hours/month |
| Online judge evaluations | $0 (off by default, OQ-21) | $0 (or ≈ $7 if enabled at 5 %) | Data §9 |
| **Total AI (production)** | **≈ $122** (v0.3: ≈ $125) | **≈ $360** (v0.3: ≈ $370) | |

**Reconciliation with the $150 cap (OQ-14).** At this call mix, the $150/month cap supports **about 120–125 requests per day** (v0.3: 115–120). It **does not** support the 300 requests/day assumed in A-05. The options are a Product Owner decision (**OQ-18**):

| Option | Effect |
|---|---|
| A. Keep $150 (recommended for the pilot) | Enough for the expected pilot load (PO + up to 10 staff). The budget controls in §8.5 slow down and finally stop usage if demand grows. Re-measure after 4 weeks of real use |
| B. Raise the cap to ≈ $375 | Covers 300 requests/day at the current mix (≈ $360) with a small margin |
| C. Keep $150 and lower cost per request | More steps on the small model, fewer top-tier calls, tighter context budgets. Must be proven by the eval suite before use |

### 8.5 Budget enforcement and throttling (F-05)

| Control | Default (configurable by the PO) |
|---|---|
| Monthly AI cap (production) | $150 (OQ-14) |
| Daily AI soft cap | 2 × (monthly cap ÷ 30) ≈ $10, so one busy day cannot use a large part of the month |
| Per-run cap | $0.50 (top-tier runs: $1.50, only when the planner flags "hard" or the user asks) |
| Per-user daily cap | $5 |
| Rate limits | 3 concurrent runs per user; 20 requests per 10 minutes per user; 60 runs per hour per tenant |
| Budget check | **Before** every model, search or judge call, using the estimated cost of the call |
| Alerts | 50 %, 80 %, 100 % of the monthly cap and 80 % of the daily cap → in-app + e-mail to the PO |
| At 80 % of the monthly cap | `route.top` needs explicit user confirmation; online evaluations pause |
| At 95 % | Downgrade mode: routes marked `downgradable` use `route.small`; at most 1 web search per request; non-essential scheduled jobs are skipped |
| At 100 % (cap exhausted) | **New runs are refused** with a clear message; runs in progress finish their current step and return a partial answer; scheduled briefings pause; already-approved actions that need no model call can still execute. Only the PO can raise the cap (audited); there is no automatic overspend |
| Provider-side backstop | Spend limits in the Anthropic and OpenAI consoles set slightly above the in-app cap, in case the in-app control fails (verify the available provider features, V-07) |
| Separate budgets | Staging/eval AI budget ($100, OQ-18, decided 2026-12-10) and dev AI budget are separate from production, so evaluation runs never consume production budget |

### 8.6 Cost per completed task and per agent (review gap 7)

| Metric | Definition | Source |
|---|---|---|
| AI cost per completed task | Total AI cost in the period (including failed and abandoned runs) ÷ number of runs with status `completed` | `usage_record` + `agent_run` |
| AI cost per agent | Sum of `usage_record.cost_usd` grouped by `agent_key` (supervisor costs shown separately) | `usage_record` |
| AI cost per completed task, per agent | AI cost per agent ÷ completed runs in which that agent produced the final result | as above |
| Infra cost per active user | AWS cost (Cost Explorer, tag `app=jarvis`) ÷ monthly active users | AWS Cost Explorer |
| Cost mix | Share of `cost_kind` (llm, search, embed, stt, judge) | `usage_record` |

These metrics appear on the "AI quality & cost" dashboard and in the monthly FinOps review (§11).

### 8.7 Summary

| Environment | Infra | AI | Total (indicative) |
|---|---|---|---|
| Dev | $5–10 | $10–30 | **$15–40** |
| Staging | $35–45 | $20–100 (cap $100, OQ-18) | **≈ $55–145** capped; ≈ $55–185 only in an uncapped scenario |
| Production – lean restricted pilot (OQ-15) | ≈ $116–148 (≈ $125–159 with WAF, PC-01) | ≈ $122 at 100 requests/day; **capped at $150** | **≈ $240–310** |
| Production – full configuration (later) | ≈ $189–235 baseline (variants in §8.3) | $150 cap (≈ $360 if 300 requests/day and the cap is raised) | **≈ $340–385** at the cap; ≈ $550–595 if the cap is raised |

## 9. Backup and disaster recovery

| Item | Design | Target |
|---|---|---|
| RDS | Automated backups + PITR (35 days); Multi-AZ for AZ failure (full configuration) | RPO ≤ 5 min (PITR), AZ failover ~1–2 min |
| Cross-region | AWS Backup copies daily snapshots to a second region and keeps them 35 days. **Proposed DR region: ap-south-2 (Hyderabad)**, not yet decided (OQ-17, ADR-017) | Region-loss RPO ≤ 24 h (approved, OQ-07). ≤ 15 min would need a cross-region read replica, +$25–50/month |
| S3 | Versioning; lifecycle; optional Cross-Region Replication for documents to the DR region | – |
| Audit | S3 Object Lock (compliance mode) in the `jarvis-security` account; signed hourly checkpoints | Immutable |
| Config / infra | OpenTofu state in S3 (versioned, locked, client-side encrypted; Security §6.1) | Rebuild environment from code |
| Secrets | Replicated secrets (Secrets Manager) or re-seed from runbook; KMS multi-Region keys or re-encryption on copy | – |
| RTO | Same region: ≤ 1 h; region loss: ≤ 4 h (redeploy IaC in DR region, restore snapshot, switch DNS) | NFR-08 |
| Testing | Quarterly restore drill to staging; annual DR game day in the DR region | Evidence in Jira |

**NFR-08 check:** RPO ≤ 15 min and RTO ≤ 4 h are met for AZ and data-corruption failures (PITR). For a **full region loss**, the design gives RPO ≤ 24 h. **The PO accepted this on 2026-12-09 (OQ-07)**, so no cross-region replica is planned. During lean go-live (Single-AZ RDS), recovery from an AZ failure is a PITR restore into another AZ (RTO ≤ 1 h) instead of automatic failover.

### 9.1 DR region assessment (F-09)

The primary region **ap-south-1 (Mumbai) is unchanged** (ADR-013, approved). The DR region was left open in v0.2 ("e.g. ap-southeast-1"). The review recommends assessing **ap-south-2 (Hyderabad)**.

| Criterion | ap-south-2 (Hyderabad) – proposed | ap-southeast-1 (Singapore) – alternative |
|---|---|---|
| Data residency | **In India** – keeps backups in-country (DPDP-friendly, consistent with ADR-013) | Outside India |
| Distance from primary | Separate seismic zone and power grid from Mumbai; ≈ 600 km | Different country |
| Services needed for recovery | RDS PostgreSQL, AWS Backup cross-region copy, ECS Fargate (ARM64), ECR, KMS, S3, Secrets Manager, CloudWatch, ALB, Cognito | All available |
| Availability of those services | **To be verified** service by service before the decision (V-08). Any gap needs a documented workaround, for example re-inviting users if Cognito is not available | Mature region |
| Cost | Snapshot copy and storage at regional prices; usually close to ap-south-1 (verify) | Similar |
| Cost of the DR copy at MVP size | ≈ $3–8/month (included in §8.3) | Similar |

**Recommendation:** ap-south-2 as the DR region, **provided** V-08 confirms that every service in the recovery runbook is available there. If not, ap-southeast-1. **This is a proposal, not an approved decision.** It is recorded as ADR-017 (Proposed) and OQ-17 for the Product Owner.

## 10. Cloud-hosted vs self-hosted models and hybrid AI

### 10.1 Comparison

| Criterion | Cloud API (Anthropic / OpenAI) | Amazon Bedrock | Self-hosted open-weight (vLLM/Ollama on GPU) |
|---|---|---|---|
| Quality (reasoning, tool use) | Frontier | Frontier (Claude on Bedrock) + open models | Good for 7–70B models; below frontier on complex agentic tasks |
| Cost at JARVIS MVP volume | ≈ $122/month at 100 requests/day; ≈ $360 at 300/day (§8.4) | Similar per-token (partner pricing) | **≈ $730+/month per always-on A10G GPU (g5.xlarge)**; ≈ $3–4k for 4×A10G/L4 to serve ~70B |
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

- **Two separate budgets:** AWS Budgets per account (infrastructure) with alerts at 50/80/100 % (the first 2 budgets are free), and the in-app AI budget (§8.5).
- Proposed AWS budget amounts: dev $15, staging $50, production $160 (lean pilot, including WAF if PC-01 is approved) / **$250 (full configuration, equal to the NFR-09 ceiling)**, with alerts at 50/80/100 %. Budgets are tracked before taxes.
- Cost allocation tags: `app=jarvis`, `env`, `component`.
- Graviton, Fargate right-sizing after 2 weeks of metrics; Savings Plan (Compute) only after 3 months of stable usage.
- Staging scale-to-zero schedule (EventBridge Scheduler → ECS desired count 0, RDS stop).
- Log retention limits; no debug logging in prod by default.
- AI: routing, caching, budgets, per-run limits, throttling and the degradation ladder (§8.5); monthly review of cost per completed task and per agent (§8.6).
- Monthly FinOps review as a Jira recurring task (proposed).
