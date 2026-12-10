# JARVIS – Component Architecture

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-01); 0.4 – Round 2 review remediation (R2-01: queue role and job payload rules); Round 1: F-01, F-07 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply |
| Jira | JARVIS-13 (also JARVIS-18…24) |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Architecture style

JARVIS is a **modular monolith** (ADR-001) built with NestJS. One codebase produces **two deployable process types** from the same container image:

| Process | Entry point | Responsibilities | Scaling |
|---|---|---|---|
| `jarvis-api` | `main.api.ts` | HTTP/SSE API, auth, short agent runs (< 60 s), approvals UI API | Horizontal, by CPU and concurrent connections |
| `jarvis-worker` | `main.worker.ts` | Long agent runs, document ingestion, scheduled jobs, connector syncs, eval jobs | Horizontal, by queue depth |
| `jarvis-web` | Static build | React SPA | CloudFront (no servers) |

Modules talk to each other only through their **public service interface** (an `index.ts` barrel) or **domain events**. Lint rules (`eslint-plugin-boundaries`) block deep imports. With this rule, any module can later move into its own service without rewriting its callers.

## 2. Detailed component architecture

```mermaid
flowchart TB
    subgraph WEB["jarvis-web - React SPA"]
        UIChat["Chat workspace"]
        UIApprove["Approval inbox"]
        UIKnow["Knowledge manager"]
        UIAdmin["Admin: agents, connectors, budgets"]
        UIAudit["Audit + usage views"]
    end

    subgraph API["jarvis-api / jarvis-worker - NestJS modular monolith"]
        direction TB
        subgraph Edge["Interface layer"]
            REST["REST controllers<br/>OpenAPI 3.1"]
            SSE["SSE stream gateway"]
            WH["Webhook receivers<br/>GitHub, n8n"]
        end

        subgraph Platform["Platform modules"]
            IAM["identity-access<br/>JWT, RBAC, project membership"]
            TEN["tenancy<br/>tenant, project, settings"]
            AUD["audit<br/>append-only, hash chain"]
            COST["usage-cost<br/>metering, budgets"]
            CFG["config<br/>feature flags, model routes"]
            NOTIF["notification<br/>in-app, email via SES"]
            JOBS["jobs<br/>pg-boss queues + cron"]
        end

        subgraph Conversation["Conversation"]
            CONV["conversation<br/>threads, messages, attachments"]
        end

        subgraph AI["AI core"]
            ORCH["orchestrator<br/>LangGraph.js supervisor"]
            REG["agent-registry<br/>agent defs, prompt versions, tool allowlists"]
            AGT["agents<br/>executive, itqe, bizops, research"]
            MG["model-gateway<br/>routing, fallback, caching, metering"]
            GUARD["guardrails<br/>input/output filters, injection detection"]
        end

        subgraph Knowledge["Knowledge"]
            MEM["memory<br/>short-term, project, user memory"]
            RAG["retrieval<br/>hybrid search, rerank, citations"]
            ING["ingestion<br/>parse, chunk, embed"]
            DOC["documents<br/>S3 upload, scan, versions"]
        end

        subgraph Action["Action control"]
            TG["tool-gateway<br/>registry, policy enforcement point"]
            POL["policy<br/>risk tiers, rules"]
            APR["approval<br/>requests, decisions, expiry"]
            CONN["connectors<br/>jira, github, google, mcp-client, n8n, web"]
            VAULT["credential-broker<br/>SSM / Secrets Manager refs"]
        end
    end

    subgraph Stores["Stores"]
        PG[("PostgreSQL 16<br/>app schema + pgvector + pgboss schema")]
        S3[("S3 documents + audit archive")]
    end

    WEB -->|"HTTPS JSON + SSE"| REST
    WEB --> SSE
    REST --> IAM
    REST --> CONV
    CONV --> ORCH
    ORCH --> REG
    ORCH --> AGT
    ORCH --> GUARD
    AGT --> MG
    AGT --> RAG
    AGT --> MEM
    AGT -->|"tool requests"| TG
    TG --> POL
    TG --> APR
    TG --> CONN
    CONN --> VAULT
    APR --> NOTIF
    MG --> COST
    TG --> AUD
    MG --> AUD
    APR --> AUD
    ING --> DOC
    ING --> RAG
    JOBS --> ORCH
    JOBS --> ING
    WH --> JOBS
    Platform --> PG
    Knowledge --> PG
    DOC --> S3
    AUD --> S3
```

**Explanation.** The SPA talks only to the REST and SSE interface layer. A chat message is stored by `conversation` and passed to the `orchestrator`. The orchestrator loads agent definitions from `agent-registry`, applies `guardrails`, and runs the agents. Agents have three outbound paths: the **model-gateway** for LLM calls, **retrieval/memory** for knowledge (read-only, scoped by project), and the **tool-gateway** for everything else. The tool-gateway is the **policy enforcement point**. It asks `policy` for a decision, asks `approval` for human sign-off when needed, uses `credential-broker` to fetch credentials, calls the `connector`, and writes to `audit`. Every module persists to PostgreSQL. Binaries and the audit archive go to S3. `jobs` (pg-boss) moves long work to the worker.

## 3. Module catalogue

| Module | Owns (tables) | Public API (examples) | Depends on | Jira |
|---|---|---|---|---|
| identity-access | `app_user`, `role`, `user_role`, `project_member` | `currentPrincipal()`, `can(principal, action, resource)` | tenancy | JARVIS-38 |
| tenancy | `tenant`, `project`, `tenant_setting` | `getProject(id)`, `listProjectsFor(user)` | – | JARVIS-20 |
| conversation | `conversation`, `message`, `attachment` | `postMessage()`, `stream(runId)` | orchestrator, documents | JARVIS-35 |
| orchestrator | `agent_run`, `run_step`, `langgraph_checkpoint` | `startRun(request)`, `resumeRun(runId, decision)` | agent-registry, agents, guardrails, jobs | JARVIS-21…24 |
| agent-registry | `agent_definition`, `agent_version`, `prompt_template` | `resolve(agentKey, version?)` | config | JARVIS-14, 25…28 |
| agents | – (stateless logic) | `ExecutiveAgent`, `ItQeAgent`, `BizOpsAgent`, `ResearchAgent` sub-graphs | model-gateway, tool-gateway, retrieval, memory | JARVIS-25…28 |
| model-gateway | `model_route`, `model_call` | Text model contract: `complete()`, `stream()`, `embed()` (sanitised content only). Speech transcription contract: `transcribe()` (raw audio; disabled for Release 1) | usage-cost, config, audit | JARVIS-23, (new) |
| guardrails | `guardrail_event` | `checkInput()`, `checkOutput()`, `wrapUntrusted()` | model-gateway (classifier) | JARVIS-41 |
| memory | `memory_item` | `remember()`, `recall(scope)`, `forget()` | retrieval | JARVIS-29, 31 |
| retrieval | `document_chunk` (vectors) | `search(query, scope, k)` | model-gateway (embed) | JARVIS-30 |
| ingestion | `ingestion_job` | `ingest(documentId)` | documents, retrieval | JARVIS-30 |
| documents | `document`, `document_version` | `createUpload()`, `finalize()`, `delete()` | S3 | JARVIS-36 |
| tool-gateway | `tool_definition`, `tool_call` | `invoke(toolCallRequest)` | policy, approval, connectors, audit | JARVIS-34 |
| policy | `policy_rule` | `evaluate(context) → allow / deny / require_approval` | identity-access | JARVIS-40 |
| approval | `approval_request`, `approval_decision` | `request()`, `decide()`, `expire()` | notification, orchestrator | JARVIS-40, 37 |
| connectors | `integration_connection`, `webhook_event` | `jira.*`, `github.*`, `mcp.*`, `google.*`, `n8n.*`, `web.*` | credential-broker | JARVIS-32…34 |
| credential-broker | `secret_ref` | `getCredential(connectionId)` (in-memory only, never returned to agents) | AWS SSM/SM | JARVIS-39 |
| audit | `audit_event` | `record(event)`; nightly `exportToS3()` | – | JARVIS-41 |
| usage-cost | `usage_record`, `budget` | `meter()`, `checkBudget()` | – | JARVIS-49 |
| notification | `notification` | `notify(user, template, data)` | SES | JARVIS-37 |
| jobs | pg-boss schema (no RLS; separate `jarvis_queue` role; ID-only MAC-signed payloads; worker re-derives tenant/project context, [Data §8.5](JARVIS_Data_Architecture.md#85-background-jobs-and-the-pg-boss-queue-r2-01)) | `enqueue()`, `schedule(cron)` | – | JARVIS-20 |
| config | `feature_flag`, `model_route` | `get(key)` | – | JARVIS-20 |

## 4. Frontend architecture (jarvis-web)

| Concern | Choice | Reason |
|---|---|---|
| Framework | React 19 + Vite + TypeScript (strict) | PO preference, large ecosystem, fast builds |
| Routing | TanStack Router | Type-safe routes |
| Server state | TanStack Query + generated OpenAPI client (`openapi-typescript`) | Contract-first; no hand-written fetch code |
| Streaming | `EventSource`/fetch-stream for SSE | Simpler than WebSockets; works through CloudFront |
| UI kit | Tailwind CSS + shadcn/ui (Radix) | Accessible primitives, no licence cost |
| Markdown | `react-markdown` + `rehype-sanitize`; **no remote images by default** | Blocks data-exfiltration via image URLs (see Security §8) |
| Auth | OIDC Authorization Code + PKCE against Cognito; tokens in memory, refresh via HttpOnly cookie on the API domain | Avoids tokens in localStorage |
| Voice input | Browser MediaRecorder → API → STT provider via the separate speech transcription contract (raw audio, not sanitised) | Provider-independent (OQ-12); **planned, disabled for Release 1** pending OQ-25 and V-14 |
| i18n | `i18next` (English first, Tamil ready) | Tamil users |

Main screens: Chat workspace (project switcher, agent chips, streaming answer, citations panel), Approval inbox, Knowledge manager, Tasks & briefings, Admin (agents, model routes, connectors, budgets), Audit & usage.

## 5. User request processing flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as jarvis-web
    participant A as API (conversation)
    participant I as identity-access
    participant G as guardrails
    participant O as orchestrator
    participant Q as jobs (pg-boss)
    participant K as worker

    U->>W: Type message in project "OnlyAI"
    W->>A: POST /v1/conversations/{id}/messages (JWT)
    A->>I: validate JWT, check project membership
    I-->>A: principal + roles
    A->>G: sanitise(message) in memory: detect + redact Restricted data, classify
    G-->>A: sanitised text, data class, injection flags
    A->>A: persist sanitised message only (never the raw text)
    A->>O: startRun(normalized request with sanitised text)
    O->>O: classify intent (small model)
    alt Estimated run under 60 s
        O-->>A: runId (executes in API process)
    else Long / scheduled / heavy
        O->>Q: enqueue run
        Q->>K: deliver job
        K->>O: execute run
    end
    A-->>W: 202 Accepted {runId}
    W->>A: GET /v1/runs/{runId}/events (SSE)
    O-->>W: events: step.started, token, tool.pending_approval, citation, run.completed
    W-->>U: Streamed answer with citations
```

**Explanation.** The message is sanitised **in memory** before anything is stored or sent to a model: Restricted data is redacted, the data class is set and injection flags are attached ([Data §2.1](JARVIS_Data_Architecture.md#21-ingress-sanitisation-classify-and-redact-before-storage-or-model-use-f-01)). Only the sanitised text is persisted. The API then answers fast with a `runId`. The browser then follows the run over Server-Sent Events. Short runs execute in the API process. Long runs execute in the worker. Both use the same orchestrator code and the same LangGraph checkpoint store, so a run can **pause** (for example, waiting for an approval) and **resume** in either process. The normalised request contract is in [Agent §4](JARVIS_Agent_Architecture.md#4-agent-request-and-response-contracts).

## 6. API design and contracts

### 6.1 Conventions

- REST + JSON, versioned path `/v1`, **OpenAPI 3.1 is the source of truth** (contract-first; generated server DTO validation with `zod` + `nestjs-zod`, generated client for the SPA).
- Streaming over SSE (`text/event-stream`), with event IDs so clients can resume (`Last-Event-ID`).
- Errors follow RFC 9457 Problem Details: `{ type, title, status, detail, instance, traceId, code }`.
- Idempotency: `Idempotency-Key` header on all POSTs that create side effects. Stored for 24 h.
- Pagination: cursor-based (`?cursor=&limit=`).
- Every response carries `traceparent` (W3C Trace Context).
- Rate limits: per user and per tenant (token bucket in PostgreSQL / in-memory per task). `429` with `Retry-After`.

### 6.2 Resource overview

| Method & path | Purpose | Auth | Notes |
|---|---|---|---|
| `GET /v1/me` | Current user, roles, projects | member | |
| `GET /v1/projects` | Projects visible to the user | member | |
| `POST /v1/conversations` | Create conversation in a project | member of project | |
| `POST /v1/conversations/{id}/messages` | Send message → starts a run | member | returns `202 {runId}` |
| `GET /v1/runs/{runId}` | Run status, steps, cost | owner of run / admin | |
| `GET /v1/runs/{runId}/events` | SSE stream | owner of run | resumable |
| `POST /v1/runs/{runId}/cancel` | Cancel run | owner | |
| `GET /v1/approvals?status=pending` | Approval inbox | approver | |
| `POST /v1/approvals/{id}/decision` | Approve / reject (+ optional edit) | approver; **step-up auth for R4** | idempotent |
| `POST /v1/documents` | Create upload (returns S3 pre-signed PUT) | member | size/type limits |
| `POST /v1/documents/{id}/finalize` | Start scan + ingestion | member | |
| `DELETE /v1/documents/{id}` | Delete document + chunks | owner / project admin | hard delete after 7-day soft delete |
| `GET /v1/memories` / `DELETE /v1/memories/{id}` | View / forget memories | owner | |
| `GET /v1/tasks`, `POST /v1/tasks` | Executive tasks & follow-ups | member | |
| `GET /v1/audit-events` | Audit search | admin / auditor | read-only |
| `GET /v1/usage` | Cost & usage | admin | |
| `GET/PUT /v1/admin/agents/*`, `/model-routes/*`, `/connections/*`, `/budgets/*` | Administration | platform_admin | every change audited |
| `POST /v1/webhooks/github`, `/v1/webhooks/n8n` | Inbound webhooks | HMAC signature | queued, never executed inline |
| `GET /healthz`, `/readyz` | Health | none (internal) | not exposed through CloudFront |

### 6.3 Example: send message

```http
POST /v1/conversations/7b0c…/messages
Authorization: Bearer <access token>
Idempotency-Key: 5f1e…
Content-Type: application/json

{
  "content": "Summarise open JARVIS bugs and draft a sprint plan",
  "attachments": ["doc_01H…"],
  "options": { "preferredAgent": null, "allowActions": true }
}
```

```http
HTTP/1.1 202 Accepted
{ "runId": "run_01J…", "conversationId": "7b0c…", "eventsUrl": "/v1/runs/run_01J…/events" }
```

SSE event types: `run.started`, `step.started`, `step.completed`, `token`, `citation`, `tool.requested`, `tool.pending_approval`, `tool.completed`, `run.paused`, `run.completed`, `run.failed`, `cost.update`.

## 7. Error handling and recovery architecture

```mermaid
flowchart TB
    S["Operation fails"] --> C{"Classify error"}
    C -->|"Transient: 429, 5xx, timeout, network"| R["Retry with exponential backoff + jitter<br/>max 3 attempts, respect Retry-After"]
    C -->|"Provider outage / circuit open"| FB["Fallback route<br/>next model / provider in route"]
    C -->|"Validation: bad tool args, schema mismatch"| RP["Repair loop<br/>return error to agent once, ask it to fix"]
    C -->|"Policy denied / approval rejected"| PD["No retry<br/>explain to user, audit"]
    C -->|"Budget exceeded"| BX["Stop run<br/>notify admin, degrade to small model if allowed"]
    C -->|"Permanent: 4xx auth, not found"| PE["No retry<br/>surface actionable message"]
    C -->|"Process crash / deploy"| CK["Resume from last LangGraph checkpoint<br/>pg-boss redelivers job"]

    R -->|"still failing"| CB["Circuit breaker opens<br/>per provider / connector"]
    CB --> FB
    FB -->|"no fallback left"| DG["Graceful degradation<br/>partial answer + what failed"]
    RP -->|"second failure"| DG
    CK -->|"exceeds max attempts"| DLQ["Dead-letter queue<br/>alert + manual replay"]

    DG --> AUD["Audit + metrics + trace"]
    PD --> AUD
    PE --> AUD
    BX --> AUD
    DLQ --> AUD
```

**Explanation.** Every failure is first **classified**, because the right response depends on the class:

| Class | Strategy | Notes |
|---|---|---|
| Transient | Retry ×3, exponential backoff (base 500 ms, factor 2, full jitter), honour `Retry-After` | Applies to model calls and connector reads |
| Outage | Circuit breaker (opens after 5 failures in 60 s, half-open after 30 s) → fallback route | Fallback order is configured per model route |
| Validation | One repair attempt in which the agent sees the validation error | Prevents infinite loops |
| Policy / approval | Never retried | User sees the reason |
| Budget | Hard stop or downgrade, per configuration | Admin is notified |
| Crash | LangGraph checkpoint at each step boundary + pg-boss at-least-once delivery (single runner per run) | A node that was running is executed again after recovery, so tool calls are **idempotent** (idempotency key = `runId:stepId:toolCallIndex`) and unknown outcomes are reconciled; a replay never repeats an external write. Conditions C1–C8: [Agent §2.2](JARVIS_Agent_Architecture.md#22-checkpoint-durability-and-recovery-conditions-f-07) |
| Poison job | Dead-letter queue after 3 deliveries | Alarm + replay command |

**Write safety rule:** writes (R2+) are executed **at most once**. The tool-gateway writes a `tool_call` row with status `executing` *before* it calls the connector and checks for an existing row with the same idempotency key. After a crash, an `executing` row with an unknown outcome is marked `needs_reconciliation`. The connector then reads back the external state (for example, "does the Jira issue with this label exist?") before deciding whether to retry.

Timeouts: model call 120 s (streaming), connector call 30 s, whole interactive run 10 min, background run 60 min. Each run also has a step budget (max 25 graph steps) to stop runaway loops.

## 8. Cross-cutting implementation standards

- **Configuration**: 12-factor; env vars → `config` module; secrets only by reference (`ssm:/jarvis/prod/jira/clientSecret`).
- **Logging**: structured JSON (pino), trace and span IDs on every line, PII redaction middleware, **no prompts or completions in plain logs**. Prompts and completions are stored only in `model_call` rows, with retention rules (Data §7).
- **Validation**: zod schemas at every boundary (HTTP, queue payloads, tool arguments, LLM structured outputs).
- **Time & IDs**: UTC everywhere; ULIDs/UUIDv7 for sortable IDs.
- **Domain events**: an in-process event bus (NestJS EventEmitter). The outbox table pattern is used for events that must survive crashes.

## 9. Planned repository structure (after approval)

This layout is **not created yet**. It is a proposal for JARVIS-18.

```
jarvis-ai-platform/
├── apps/
│   ├── api/                 # NestJS: main.api.ts, main.worker.ts
│   │   └── src/modules/     # one folder per module in §3
│   └── web/                 # React + Vite SPA
├── packages/
│   ├── contracts/           # OpenAPI spec, zod schemas, agent/tool contracts
│   ├── agent-runtime/       # AgentRuntime port + LangGraph adapter
│   ├── model-gateway/       # ModelGateway port + provider adapters
│   └── eslint-config/
├── evals/                   # promptfoo configs, golden datasets, RAG eval sets
├── tests/
│   ├── e2e/                 # Playwright
│   ├── perf/                # k6
│   └── security/            # ZAP config, injection corpus
├── infra/
│   └── tofu/                # OpenTofu: modules/, envs/dev|staging|prod
├── docs/
│   ├── architecture/        # this set
│   ├── adr/                 # one file per ADR once approved
│   └── runbooks/
├── .github/workflows/
├── docker-compose.yml       # local: postgres+pgvector, localstack (s3), ollama
└── pnpm-workspace.yaml      # pnpm + Turborepo monorepo
```
