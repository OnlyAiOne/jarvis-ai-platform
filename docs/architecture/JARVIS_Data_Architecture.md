# JARVIS – Data Architecture

| Field | Value |
|---|---|
| Version | 0.1 – Draft for review |
| Status | Proposed |
| Jira | JARVIS-15, JARVIS-20, JARVIS-29…31 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Data stores

| Store | Technology | Holds | Why |
|---|---|---|---|
| Primary DB | Amazon RDS for PostgreSQL 16 | All relational data, memory, vectors (pgvector), LangGraph checkpoints, job queue (pg-boss), audit | One store = one backup, one security boundary, RLS for isolation (ADR-005, ADR-008) |
| Object store | Amazon S3 (SSE-KMS, versioning, Block Public Access) | Uploaded documents, generated artifacts, audit archive (Object Lock), DB exports | Cheap, durable |
| Local dev | Docker `pgvector/pgvector:pg16`, LocalStack S3 | Same schema | Parity |

No Redis, no separate vector DB, no message broker in Release 1. Rate limits and caches that need sharing use PostgreSQL. Re-evaluation triggers are listed in ADR-005 and ADR-008.

## 2. Data classification

| Class | Examples | Storage rule | May go to an external LLM? |
|---|---|---|---|
| Public | Published website text, public web results | Normal | Yes |
| Internal | Jira issues, code metadata, task lists | Encrypted at rest | Yes, to approved providers |
| Confidential | Business reports, sales numbers, emails, calendar, customer names | Encrypted; project-scoped RLS | Yes, to Anthropic (primary) and OpenAI (fallback) **after their API terms are reviewed** (no training, limited retention). PO decision OQ-05 |
| Restricted | Credentials, bank/payment details, government IDs, health data, personal phone numbers of cow sponsors | Never stored in chat/memory; redacted at input; secrets only in SSM/SM | **No.** Always redacted (OQ-05). No Restricted processing path in Release 1 |

Classification is attached to `document`, `document_chunk`, `memory_item` and `message`. The model-gateway refuses to send content above the route's `max_data_class`.

## 3. Logical data model

### 3.1 Database logical ER diagram

```mermaid
erDiagram
    TENANT ||--o{ PROJECT : owns
    TENANT ||--o{ APP_USER : has
    APP_USER ||--o{ USER_ROLE : granted
    ROLE ||--o{ USER_ROLE : assigned
    PROJECT ||--o{ PROJECT_MEMBER : has
    APP_USER ||--o{ PROJECT_MEMBER : joins

    PROJECT ||--o{ CONVERSATION : contains
    APP_USER ||--o{ CONVERSATION : starts
    CONVERSATION ||--o{ MESSAGE : has
    MESSAGE ||--o{ ATTACHMENT : has
    ATTACHMENT }o--|| DOCUMENT : references

    CONVERSATION ||--o{ AGENT_RUN : triggers
    AGENT_RUN ||--o{ RUN_STEP : has
    AGENT_VERSION ||--o{ RUN_STEP : executes
    AGENT_DEFINITION ||--o{ AGENT_VERSION : versions
    RUN_STEP ||--o{ MODEL_CALL : makes
    RUN_STEP ||--o{ TOOL_CALL : makes
    TOOL_DEFINITION ||--o{ TOOL_CALL : invoked_as
    TOOL_CALL ||--o| APPROVAL_REQUEST : may_need
    APPROVAL_REQUEST ||--o{ APPROVAL_DECISION : receives
    INTEGRATION_CONNECTION ||--o{ TOOL_CALL : used_by
    INTEGRATION_CONNECTION ||--|| SECRET_REF : uses
    MODEL_ROUTE ||--o{ MODEL_CALL : routes

    PROJECT ||--o{ DOCUMENT : stores
    DOCUMENT ||--o{ DOCUMENT_VERSION : versions
    DOCUMENT_VERSION ||--o{ DOCUMENT_CHUNK : split_into
    PROJECT ||--o{ MEMORY_ITEM : remembers
    APP_USER ||--o{ MEMORY_ITEM : about
    PROJECT ||--o{ TASK : tracks
    APP_USER ||--o{ TASK : assigned

    TENANT ||--o{ AUDIT_EVENT : logs
    TENANT ||--o{ USAGE_RECORD : meters
    TENANT ||--o{ BUDGET : limits
    MODEL_CALL ||--|| USAGE_RECORD : produces

    TENANT {
        uuid id PK
        text name
        text plan
        text region
        timestamptz created_at
    }
    PROJECT {
        uuid id PK
        uuid tenant_id FK
        text key "COWBANK, ONLYAI, JARVIS, PERSONAL"
        text name
        text default_data_class
    }
    APP_USER {
        uuid id PK
        uuid tenant_id FK
        text cognito_sub UK
        text email
        text display_name
        text locale
        text status
    }
    ROLE {
        text key PK "platform_admin, tenant_admin, approver, member, viewer, auditor"
    }
    USER_ROLE {
        uuid user_id FK
        text role_key FK
        uuid project_id FK "null means tenant-wide"
    }
    PROJECT_MEMBER {
        uuid project_id FK
        uuid user_id FK
        text project_role "admin, member, viewer"
    }
    CONVERSATION {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        uuid user_id FK
        text title
        text summary
        timestamptz updated_at
    }
    MESSAGE {
        uuid id PK
        uuid conversation_id FK
        text role "user, assistant, system_note"
        text content
        text data_class
        jsonb citations
        uuid run_id FK
    }
    ATTACHMENT {
        uuid id PK
        uuid message_id FK
        uuid document_id FK
    }
    AGENT_DEFINITION {
        text agent_key PK
        text description
        boolean enabled
    }
    AGENT_VERSION {
        uuid id PK
        text agent_key FK
        text version
        text prompt_template_ref
        jsonb tool_allowlist
        text model_route
        jsonb budgets
        text status "draft, active, retired"
    }
    AGENT_RUN {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        uuid user_id FK
        uuid conversation_id FK
        text status
        jsonb plan
        numeric cost_usd
        text trace_id
    }
    RUN_STEP {
        uuid id PK
        uuid run_id FK
        uuid agent_version_id FK
        text node
        text status
        jsonb input
        jsonb output
        int attempt
    }
    MODEL_CALL {
        uuid id PK
        uuid step_id FK
        text provider
        text model
        int input_tokens
        int cached_tokens
        int output_tokens
        numeric cost_usd
        int latency_ms
        text prompt_ref "S3 or encrypted column, retention-limited"
    }
    TOOL_DEFINITION {
        text name PK
        text version
        text risk_tier
        jsonb input_schema
        text connector
    }
    TOOL_CALL {
        uuid id PK
        uuid step_id FK
        text tool_name FK
        uuid connection_id FK
        text idempotency_key UK
        text args_hash
        jsonb args_redacted
        text status
        text policy_decision
    }
    APPROVAL_REQUEST {
        uuid id PK
        uuid tool_call_id FK
        text risk_tier
        text payload_hash
        jsonb preview
        text status "pending, approved, rejected, expired"
        timestamptz expires_at
    }
    APPROVAL_DECISION {
        uuid id PK
        uuid approval_id FK
        uuid approver_id FK
        text decision
        text reason
        boolean step_up_verified
    }
    INTEGRATION_CONNECTION {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        text connector "jira, github, google, mcp, n8n"
        jsonb scopes
        text status
    }
    SECRET_REF {
        uuid id PK
        text store "ssm, secretsmanager"
        text path
        timestamptz rotated_at
    }
    MODEL_ROUTE {
        text key PK
        jsonb chain "ordered provider-model list"
        text max_data_class
    }
    DOCUMENT {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        text title
        text data_class
        text status "uploaded, scanning, ingesting, ready, failed, deleted"
    }
    DOCUMENT_VERSION {
        uuid id PK
        uuid document_id FK
        text s3_key
        text sha256
        text mime_type
    }
    DOCUMENT_CHUNK {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        uuid document_version_id FK
        int ordinal
        text content
        tsvector content_tsv
        vector embedding
        text embedding_model
        jsonb metadata
    }
    MEMORY_ITEM {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        uuid user_id FK
        text kind "fact, preference, decision, summary"
        text content
        vector embedding
        text source_ref
        numeric confidence
        timestamptz expires_at
    }
    TASK {
        uuid id PK
        uuid project_id FK
        uuid assignee_id FK
        text title
        text status
        date due_date
        text source "user, agent, jira"
    }
    AUDIT_EVENT {
        bigint seq PK
        uuid tenant_id FK
        text actor_type "user, agent, system"
        text actor_id
        text action
        text resource
        jsonb detail
        text prev_hash
        text hash
        timestamptz at
    }
    USAGE_RECORD {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        text provider
        text model
        numeric cost_usd
        date day
    }
    BUDGET {
        uuid id PK
        uuid tenant_id FK
        text scope "tenant, project, user, agent"
        numeric daily_usd
        numeric monthly_usd
        text on_exceed "block, downgrade, alert"
    }
```

**Explanation.** Data is organised around **Tenant → Project → everything else**. `tenant_id` and `project_id` appear on every business row, so isolation can be enforced in the database, not only in code. The **run model** (`AGENT_RUN → RUN_STEP → MODEL_CALL / TOOL_CALL`) gives full traceability from a user message to every model and tool call and its cost. **Approvals** hang off `TOOL_CALL` and store the `payload_hash` that execution must match. **Knowledge** has two forms: `DOCUMENT_CHUNK` (from uploaded documents) and `MEMORY_ITEM` (facts and preferences learned in conversation). Both carry their own embeddings and the name of the embedding model. `AUDIT_EVENT` is append-only and hash-chained.

### 3.2 Physical design notes

- Schemas: `app` (business tables), `pgboss` (queue), `lg` (LangGraph checkpoints), `audit` (audit only; separate grants).
- Vector index: `HNSW (embedding vector_cosine_ops)` with `m=16, ef_construction=64`, plus partial or filtered queries on `(tenant_id, project_id)`. Full-text index: GIN on `content_tsv`.
- Embedding dimension is fixed per embedding model. A model change creates new chunk rows; the old ones are dropped after the re-embed completes (blue/green re-index).
- Partitioning: `audit_event`, `model_call` and `usage_record` are partitioned by month (pg_partman, PostgreSQL licence) once volumes justify it.
- IDs: UUIDv7 (time-sortable).

## 4. Memory architecture

| Memory type | What | Where | Lifetime | Written by |
|---|---|---|---|---|
| Working memory | Current run state, plan, step outputs | LangGraph checkpoint (`lg` schema) | Run + 30 days | Orchestrator |
| Short-term conversational | Last N messages + rolling summary | `message`, `conversation.summary` | Conversation lifetime | Conversation module |
| Long-term project memory | Facts, decisions, glossary ("Cow Bank sponsor = …") | `memory_item` kind=fact/decision | Until deleted / expires | Agent proposes → **user confirms** (or auto for low-risk facts, configurable) |
| User memory | Preferences (tone, briefing time, language) | `memory_item` kind=preference, project = PERSONAL | Until deleted | User / agent with confirmation |
| Episodic / task | Tasks, follow-ups, meeting notes | `task`, documents | Until closed + retention | Executive agent |
| Knowledge base | Uploaded docs, research reports | `document`, `document_chunk` | Until deleted | Ingestion |

**Memory write policy:** agents may *propose* a memory. The proposal is shown to the user ("Remember that OnlyAI ships only within India?"), and the default is confirm-before-save. This prevents memory poisoning by injected content (Security §8). The user can view, edit and delete all memories (FR-17).

## 5. RAG ingestion architecture

```mermaid
flowchart LR
    subgraph Upload["Upload"]
        U["User selects file"] --> PS["API issues S3 pre-signed PUT<br/>size + type limits"]
        PS --> S3[("S3 quarantine prefix")]
    end
    S3 --> FIN["finalize -> enqueue ingest job"]
    FIN --> SCAN["Malware scan<br/>ClamAV container"]
    SCAN -->|"infected"| REJ["Reject + notify + audit"]
    SCAN -->|"clean"| MV["Move to clean prefix"]
    MV --> PARSE["Parse<br/>PDF, DOCX, XLSX, HTML, MD; OCR for images"]
    PARSE --> CLS["Classify data class<br/>rules + small model; user can override"]
    CLS --> PII["Redact Restricted data<br/>account numbers, IDs, secrets"]
    PII --> CH["Chunk<br/>structure-aware, 500-800 tokens, 15% overlap"]
    CH --> CTX["Add chunk context<br/>title, section path, short doc summary"]
    CTX --> EMB["Embed<br/>route.embed, batched"]
    EMB --> IDX[("document_chunk<br/>vector + tsvector + metadata")]
    IDX --> RDY["Document status = ready"]
```

**Explanation.** Files are uploaded directly to a **quarantine** prefix in S3 (the API never streams large files). The worker scans for malware, parses the file, classifies its sensitivity, redacts restricted data, and splits it into chunks along document structure (headings, tables, pages). Each chunk gets a short contextual header (document title + section path) before it is embedded. Contextual headers measurably improve retrieval for short chunks. Chunks are stored with both a vector and a full-text index for **hybrid search**.

Parsing libraries (all OSS): `pdfjs-dist` (Apache-2.0), `mammoth` (BSD-2) for DOCX, `exceljs` (MIT) for XLSX, Tesseract (Apache-2.0) for OCR. ClamAV (GPL-2.0) runs as a **separate container process**, so its licence does not affect JARVIS code.

## 6. Memory and RAG retrieval architecture

```mermaid
flowchart TB
    Q["Agent query + scope<br/>tenant, project, user, data-class ceiling"] --> RW["Query rewrite<br/>small model: expand, split"]
    RW --> V["Vector search<br/>pgvector HNSW, top 40"]
    RW --> K["Keyword search<br/>PostgreSQL full-text, top 40"]
    V --> F["Reciprocal rank fusion"]
    K --> F
    RLS["RLS policy<br/>tenant_id + project_id + data_class"] -.->|"applied inside both searches"| V
    RLS -.-> K
    F --> RR["Rerank top 40 -> top 8<br/>small model or cross-encoder"]
    RR --> MEMQ["Add matching memory_items<br/>facts, preferences"]
    MEMQ --> PACK["Context packer<br/>token budget, dedupe, order by relevance"]
    PACK --> CIT["Attach citation ids<br/>doc, version, chunk, page"]
    CIT --> AGT["Agent prompt<br/>retrieved text marked as UNTRUSTED reference"]
    AGT --> ANS["Answer with citations"]
    ANS --> VER["Citation verifier<br/>each claim maps to a cited chunk"]
```

**Explanation.** Retrieval is **hybrid**. Vector search finds paraphrases; keyword search finds exact terms (issue keys, product SKUs, cow tag numbers). Results are fused with reciprocal rank fusion and reranked down to the best ~8 chunks. **Row-Level Security is applied inside the database**, so a bug in application code still cannot return another project's chunks. Retrieved text enters the prompt marked as *reference material, not instructions*. After generation, a citation verifier checks that cited chunk IDs exist and support the claims (the Research agent requires this, FR-14).

RAG quality targets are in [QE Strategy §5.3](JARVIS_Quality_Engineering_Strategy.md#53-rag-retrieval-accuracy).

## 7. Data ownership, retention and deletion

| Data | Owner module | Retention (proposed) | Deletion |
|---|---|---|---|
| Messages, conversations | conversation | Until user deletes; inactive > 24 months archived | Soft delete 7 days → hard delete (cascade to embeddings) |
| Documents + chunks | documents / retrieval | Until deleted | Hard delete S3 versions + chunks within 7 days |
| Memory items | memory | Until deleted or `expires_at` | Immediate |
| Model call prompts/completions | model-gateway | **30 days** (debug + evals), then only metadata | Automatic purge job |
| Tool call args/results | tool-gateway | Redacted args 1 year; raw results 30 days | Automatic |
| Audit events | audit | 7 years in S3 Object Lock (compliance mode, confirmed by PO OQ-10); 1 year online | Never edited |
| Usage records | usage-cost | 3 years | Automatic |
| LangGraph checkpoints | orchestrator | 30 days after run end | Automatic |
| Backups | platform | 35 days PITR (prod) | Automatic |

**Right to erasure (DPDP Act 2023 / GDPR-style):** a user-erasure job deletes the user's personal data and memory items, anonymises `actor_id` in audit events by mapping it to a pseudonym (the audit chain stays valid), and records a deletion certificate. Provider-side retention follows each provider's API data policy (OQ-05).

## 8. Access control in the data tier

- The application connects as `jarvis_app` (no superuser, no DDL). Migrations run as `jarvis_migrator` from CI only.
- **RLS** on all tenant/project tables: `USING (tenant_id = current_setting('app.tenant_id')::uuid AND project_id = ANY (current_setting('app.project_ids')::uuid[]))`. Settings are set per transaction by a NestJS interceptor from the verified principal.
- The `audit` schema allows `INSERT` and `SELECT` only. `UPDATE`/`DELETE` are revoked, and a trigger computes the hash chain.
- Operators get no routine read access to app data; break-glass access is audited (Security §6).
- Analytics/reporting never reads the primary DB directly in later phases; it uses a read replica or exports.
