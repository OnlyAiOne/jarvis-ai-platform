# JARVIS – Data Architecture

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-01, R3-02, R3-06, R3-08); 0.4 – Round 2 review remediation (R2-01, R2-02, R2-03, R2-06); Round 1: F-01, F-02, F-09, F-12, F-14 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply |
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

### 2.1 Ingress sanitisation: classify and redact before storage or model use (F-01)

**Rule:** no user input, attachment text or connector result is written to PostgreSQL, S3 (outside the quarantine prefix), logs, traces or a model prompt **until it has passed the sanitisation pipeline**. Only the sanitised form is persisted or sent to a model.

```mermaid
flowchart LR
    IN["Inbound content<br/>chat text, attachment text,<br/>connector result, voice transcript"] --> MEM["Held in process memory only<br/>size limits, no logging of body"]
    MEM --> DET["Restricted-data detectors<br/>regex + checksum: card Luhn, Aadhaar Verhoeff,<br/>PAN, IFSC + account no., API keys, passwords"]
    DET --> RED["Redact in place<br/>[REDACTED:type], keep type + count only"]
    RED --> CLS["Classify data class<br/>project default + rules + small model<br/>on redacted text only"]
    CLS --> CHK{"Class allowed<br/>for this store / route?"}
    CHK -->|"yes"| PER[("Persist sanitised form<br/>message, chunk, tool result")]
    CHK -->|"yes"| MOD["Model Gateway<br/>route max_data_class check"]
    CHK -->|"no"| BLK["Block + tell user<br/>audit: type and count, never the value"]
    RED -.->|"detector hit"| AUD["Audit event<br/>redaction.applied: type, count"]
```

**Explanation.** Content is held only in memory while it is checked. Detectors find Restricted data (Data §2) and replace it with a typed placeholder **before** anything is stored or classified by a model. Even the small classification model only sees redacted text. The class is then attached and enforced by both the store (RLS + class column) and the Model Gateway. The audit log records that a redaction happened, never the value.

| Item | What may be persisted | Where / how long |
|---|---|---|
| Chat message | Sanitised text only. The raw text never leaves process memory | `message`, conversation retention (§7) |
| Voice input | **Status:** **planned but disabled for Release 1** (feature flag off) pending the PO decision OQ-25 and validation V-14. **Audio:** Confidential by default; reaches the speech provider **before** any sanitisation (R3-01); relayed in memory to the approved speech provider and **never stored** by JARVIS. **Transcript:** returned only to the user's input box; it is stored only if the user sends it, and then as sanitised chat text ([Integration §4.6](JARVIS_Integration_Architecture.md#46-speech-voice-input)) | `message` |
| Attachment – original file | Kept only in the **quarantine** prefix until scanned and parsed. If Restricted data is detected, the original is **deleted** and only the redacted text is kept (the user is told). Otherwise the original moves to the clean prefix | Quarantine ≤ 24 h (failed files ≤ 7 days, §5.1); clean prefix until the document is deleted |
| Attachment – derived text, chunks, embeddings | Sanitised text and embeddings of sanitised text | `document_chunk` |
| Connector results (Jira, Gmail, Sheets …) | Sanitised, size-limited result; raw results are never stored | `tool_call` result 30 days (§7) |
| Model prompts / completions | Sanitised prompt as sent; completion after output guard | Encrypted `prompt_ref`, 30 days (§7) |
| Application logs | IDs, codes, sizes, timings. **No message bodies, prompts, tool arguments or tokens** (pino redaction paths + log-content tests) | CloudWatch, 30–90 days |
| Traces (OTel / X-Ray) | Span names, IDs, token counts, model names. GenAI content capture is **disabled** | X-Ray, provider default retention |
| Job payloads (pg-boss) | IDs only (`tenantId`, `projectId`, `runId`, `documentId` …) plus a MAC, never content; failure output holds only an error code ([§8.5](#85-background-jobs-and-the-pg-boss-queue-r2-01)) | Queue tables: completed jobs deleted after 1 day, failed jobs after 7 days |
| Temporary processing files | Only inside the ingestion sandbox's ephemeral storage, deleted when the task ends (§5.1) | Task lifetime |

**Residual risk.** Detectors cannot find every sensitive value (for example, free-text health information). What is guaranteed and what is only measured is defined in §2.2. Missed values stay within the Confidential path, which is limited to the providers approved in OQ-05.

### 2.2 Restricted data: what is guaranteed and what is measured (R2-02)

A statistical recall score cannot prove that Restricted data is *never* sent to a model provider. The design therefore separates Restricted data into two groups and states the kind of assurance each one gets.

**Scope of the guarantee (R3-01, R3-02).** OQ-05 ("Restricted data is always redacted and never sent") is a **policy objective**, not a universal technical guarantee. The decision itself is unchanged. Technically:

- The text sanitisation boundary applies to **text model requests**, meaning LLM completion, streaming and embedding calls made through the Model Gateway's **text model contract**.
- **Raw audio is outside that boundary.** It uses a separate **speech transcription contract** and reaches the speech provider **before** any transcript sanitisation, because audio cannot be redacted. Voice is **planned but disabled for Release 1** (feature flag off) pending the PO decision OQ-25 and validation V-14.
- Within the text boundary, deterministic formats (group D) are redacted by code and tested at 100 %. Contextual content (group C) is detected statistically. Where detection or classification is uncertain or fails, the system fails closed (below).
- Residual risks are recorded: contextual detection misses (R-23) and spoken Restricted data in raw audio if voice is ever enabled (R-24).

| Group | Examples | Detection | Requirement | Kind of assurance |
|---|---|---|---|---|
| **D – deterministic identifiers and secrets** | Payment card numbers (Luhn check); Aadhaar numbers (12 digits, Verhoeff check); PAN; IFSC code next to an account number; Indian mobile numbers in contact fields; API keys and tokens with a known prefix or format (AWS access keys, GitHub, Google, Anthropic and OpenAI keys, JWTs, PEM private keys); credentials in connection strings and in `password=` / `secret:` key–value pairs | Deterministic code: regular expressions, checksums and key–value rules. Versioned as `sanitiser_version` | **100 % detection and redaction of every sample in the deterministic test corpus, in every channel listed below.** Any miss blocks the release ([QE §5.5](JARVIS_Quality_Engineering_Strategy.md#55-staged-datasets-evaluation-tiers-and-statistical-confidence-f-10)). Property-based tests also generate valid values in each format | **Guaranteed code behaviour for the specified formats.** Not guaranteed for values outside these formats: split across lines, spelled out in words, inside an image the OCR cannot read, or deliberately obfuscated |
| **C – contextual sensitive content** | Health information in free text; bank details without a standard format; passwords described in prose; personal details inside a narrative | Rules plus the small classification model, which only sees text already redacted for group D | Recall on the contextual test corpus is a **measured quality target**: **≥ 0.95, approved by the PO on 2026-12-10 (OQ-26)** | **Statistical, not guaranteed.** A missed item stays inside the Confidential path, which goes only to the providers approved under OQ-05 |

**Fail-closed rules.**

| Situation | Behaviour |
|---|---|
| A detector or the classifier fails, times out or is unavailable | Nothing is stored or sent. Chat: the user is asked to try again. Connector result: the tool call fails. Document: ingestion fails safely, with nothing partially indexed (§5.1) |
| The classifier is uncertain: its Restricted score falls between the lower and upper thresholds, which are calibrated in V-04 | The segment is treated as Restricted. It is replaced by `[REDACTED:uncertain]` and the user is told, so they can rephrase. It is never sent unchanged |
| Content exceeds the size limits (Security §11) | Rejected before detection. No partial checks |
| The classifier returns anything other than a label from its fixed list (structured output) | Treated as a classifier failure (first row) |
| Media that text detectors cannot read | Raw audio is **not sanitised**: it would go, unsanitised, only to an approved speech provider through the separate transcription contract, and voice is disabled for Release 1 pending OQ-25 and V-14 ([Integration §4.6](JARVIS_Integration_Architecture.md#46-speech-voice-input)). For an image question (Phase 5), the image is OCR'd first. If the OCR text contains a group D value, only the redacted OCR text is sent, never the image. Otherwise the image may go to a vision route approved for its data class. Residual risk: content the OCR cannot read (for example handwriting) |

**The Model Gateway cannot be bypassed.**

1. **Typed input (text model contract).** The Model Gateway's text contract (`complete()`, `stream()`, `embed()`) accepts only `SanitisedContent` parts. These carry the text, the data class and the `sanitiser_version`, and only the sanitiser creates them. Provider SDKs and provider HTTP clients may be imported **only** inside the `model-gateway` module. A dependency-boundary lint rule enforces this in CI.
2. **Final re-scan.** Immediately before each text provider call, the gateway runs the group D detectors again on the fully assembled request: system prompt, history, retrieved chunks and tool results. A hit **blocks the call**, without silently redacting. It raises an S1 alert, because it means a sanitisation path was missed.
3. **Class only goes up.** The effective class is the highest of: the project default, the source's class, rule results and the classifier result. Text inside untrusted content cannot lower it. The route's `max_data_class` is then checked (§2).
4. **Injection cannot switch it off.** The sanitiser and the final re-scan are deterministic code, not a model. Injected instructions in documents, e-mails or web pages pass through the same detectors as any other text. The classifier gets untrusted text wrapped as data, and its output is limited to a fixed label list.
5. **Raw audio uses a separate contract (R3-01).** `transcribe()` is a separate speech transcription contract. It accepts `RawAudio` (class Confidential) and is **not** covered by items 1–2, because audio cannot be sanitised. It is served by a separate speech adapter, accepts only providers the PO has approved for Confidential audio (none until OQ-25), and is switched off by the `voice.enabled` flag for Release 1. Its output, the transcript, is untrusted user text: it is returned only to the user's input box and enters the text contract only after the user sends it and §2.1 has sanitised it.

**Channels covered.**

| Channel | Where sanitisation happens |
|---|---|
| Chat prompt | Ingress pipeline (§2.1) |
| Raw voice audio | **Not sanitised** (cannot be). Separate transcription contract; reaches the speech provider before any sanitisation; disabled for Release 1 pending OQ-25 and V-14 |
| Voice transcript | The transcript only fills the user's input box. When the user sends it, it is chat text and goes through §2.1 |
| Document text | Ingestion sandbox → sanitiser before chunking (§5) |
| Retrieved chunks and memory items | Sanitised when stored, with the `sanitiser_version` recorded. When the detector set changes, a re-scan job re-sanitises stored chunks and memory. Until that job finishes, chunks with an older version are checked again at retrieval |
| Tool and connector results | Sanitised before they enter the agent context or are stored (§2.1) |
| Model output, including rolling summaries | The output guard runs the group D detectors before display or storage (Security §8, control 6) |
| Final provider request | Gateway re-scan (item 2 above) |

**Summary of the assurance.**

- **Guaranteed by design and tested every release:** every **text** model call passes the sanitiser and the final re-scan; group D formats are always redacted; errors and uncertainty fail closed; the class can only go up.
- **Measured, not guaranteed:** detection of group C content and of group D values in unusual forms. The recall target (≥ 0.95) was approved in OQ-26 and is measured in V-04.
- **Not claimed:** that no Restricted data can ever reach a provider, or that raw audio is sanitised before it is transmitted. The residual risks are recorded as R-23 (contextual misses) and R-24 (raw audio).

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

    APP_USER ||--o{ OAUTH_CREDENTIAL : authorises
    INTEGRATION_CONNECTION ||--o| OAUTH_CREDENTIAL : uses
    APP_USER ||--|| USER_PSEUDONYM : mapped_to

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
        uuid tenant_id FK
        uuid user_id FK
        text role_key FK
        uuid project_id FK "null means tenant-wide"
    }
    PROJECT_MEMBER {
        uuid tenant_id FK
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
        uuid tenant_id FK
        uuid project_id FK
        uuid conversation_id FK
        text role "user, assistant, system_note"
        text content "sanitised only"
        text data_class
        jsonb citations
        uuid run_id FK
    }
    ATTACHMENT {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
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
        boolean tainted "untrusted content entered context"
        text graph_version
        numeric cost_usd
        text trace_id
    }
    RUN_STEP {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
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
        uuid tenant_id FK
        uuid project_id FK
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
        uuid tenant_id FK
        uuid project_id FK
        uuid step_id FK
        text tool_name FK
        uuid connection_id FK
        text idempotency_key UK
        text args_hash
        jsonb args_redacted
        text effective_risk_tier "policy-computed, never agent-supplied"
        boolean tainted
        text status
        text policy_decision
    }
    APPROVAL_REQUEST {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
        uuid tool_call_id FK
        uuid requester_id FK
        text risk_tier
        text binding_hash "user, scope, connector, action, target, payload"
        text policy_version
        jsonb preview
        text status "pending, approved, rejected, expired, consumed"
        timestamptz expires_at
    }
    APPROVAL_DECISION {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK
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
        uuid owner_user_id FK "set for per-user OAuth connections"
        text connector "jira, github, google, mcp, n8n"
        jsonb scopes
        text status
    }
    SECRET_REF {
        uuid id PK
        uuid tenant_id FK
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
        uuid tenant_id FK
        uuid project_id FK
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
        uuid tenant_id FK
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
        text actor_pseudonym "never a name or email"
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
        uuid run_id FK
        text agent_key
        text cost_kind "llm, search, embed, stt, judge"
        text provider
        text model
        numeric cost_usd
        date day
    }
    BUDGET {
        uuid id PK
        uuid tenant_id FK
        uuid project_id FK "null = tenant-wide"
        text scope "tenant, project, user, agent"
        numeric daily_usd
        numeric monthly_usd
        text on_exceed "block, downgrade, alert"
    }
    OAUTH_CREDENTIAL {
        uuid id PK
        uuid tenant_id FK
        uuid user_id FK
        uuid connection_id FK
        text provider "google"
        jsonb scopes_granted
        bytea refresh_token_ciphertext "KMS envelope with encryption context"
        text kms_key_id
        text status "active, reauth_required, revoked"
        timestamptz granted_at
        timestamptz last_refreshed_at
        timestamptz revoked_at
    }
    USER_PSEUDONYM {
        uuid user_id PK
        uuid tenant_id FK
        text pseudonym UK "random, used in audit"
    }
```

**Explanation.** Data is organised around **Tenant → Project → everything else**. `tenant_id` and `project_id` appear on every business row, so isolation can be enforced in the database, not only in code. The **run model** (`AGENT_RUN → RUN_STEP → MODEL_CALL / TOOL_CALL`) gives full traceability from a user message to every model and tool call and its cost. **Approvals** hang off `TOOL_CALL` and store the `payload_hash` that execution must match. **Knowledge** has two forms: `DOCUMENT_CHUNK` (from uploaded documents) and `MEMORY_ITEM` (facts and preferences learned in conversation). Both carry their own embeddings and the name of the embedding model. `AUDIT_EVENT` is append-only and hash-chained, and identifies people only by a random **pseudonym** (`USER_PSEUDONYM`), so audit records can be kept for 7 years without holding names or e-mail addresses (§7.1). `OAUTH_CREDENTIAL` holds per-user Google credentials, envelope-encrypted (§10).

**Scope columns (F-02).** Every tenant-owned table carries `tenant_id`, and every project-owned table also carries `project_id`, **including child tables** (`message`, `attachment`, `run_step`, `model_call`, `tool_call`, `approval_*`, `document_version`). The columns are denormalised on purpose so that each RLS policy is a simple column comparison. Consistency with the parent is enforced by **composite foreign keys**, for example `message (tenant_id, project_id, conversation_id) → conversation (tenant_id, project_id, id)`. A child row therefore cannot point to a parent in another tenant or project.

### 3.2 Physical design notes

- Schemas: `app` (business tables), `pgboss` (queue), `lg` (LangGraph checkpoints), `audit` (audit only; separate grants).
- Vector index: `HNSW (embedding vector_cosine_ops)` with `m=16, ef_construction=64`, plus partial or filtered queries on `(tenant_id, project_id)`. Full-text index: GIN on `content_tsv`.
- Embedding dimension is fixed per embedding model. A model change creates new chunk rows; the old ones are dropped after the re-embed completes (blue/green re-index).
- Partitioning: `audit_event`, `model_call` and `usage_record` are partitioned by month (pg_partman, PostgreSQL licence) once volumes justify it.
- IDs: UUIDv7 (time-sortable).
- Each parent table has a unique constraint on `(tenant_id, project_id, id)` (or `(tenant_id, id)`) so that child tables can use composite foreign keys (see scope columns above).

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
        U["User selects file"] --> PS["API checks project membership<br/>issues pre-signed POST<br/>server-chosen key, size + type policy, 5 min"]
        PS --> S3Q[("S3 quarantine prefix<br/>no read access for app tasks")]
    end
    S3Q --> FIN["finalize -> enqueue ingest job<br/>payload = documentId only"]
    FIN --> SCAN["Malware scan<br/>ClamAV + magic-byte type check"]
    SCAN -->|"infected / disallowed"| REJ["Reject + notify + audit<br/>delete after 7 days"]
    SCAN -->|"clean"| PARSE
    subgraph SBX["Ingestion sandbox - one Fargate task per job"]
        PARSE["Parse<br/>PDF, DOCX, XLSX, HTML, MD; OCR for images<br/>CPU, memory, time, size, page limits"]
    end
    PARSE -->|"limit hit / parser error"| FAIL["status = failed<br/>original stays quarantined, deleted after 7 days"]
    PARSE --> TXT["Extracted text<br/>handed back via pre-signed PUT"]
    TXT --> PII["Redact Restricted data<br/>Data 2.1 detectors"]
    PII --> CLS["Classify data class<br/>on redacted text; never below project default"]
    CLS --> ORIG{"Restricted data<br/>found in original?"}
    ORIG -->|"yes"| DEL["Delete original file<br/>keep redacted text only"]
    ORIG -->|"no"| MV["Move original to clean prefix"]
    DEL --> CH
    MV --> CH["Chunk<br/>structure-aware, 500-800 tokens, 15% overlap"]
    CH --> CTX["Add chunk context<br/>title, section path, short doc summary"]
    CTX --> EMB["Embed<br/>route.embed, batched"]
    EMB --> IDX[("document_chunk<br/>vector + tsvector + metadata")]
    IDX --> RDY["Document status = ready"]
```

**Explanation.** Files are uploaded directly to a **quarantine** prefix in S3 (the API never streams large files). The worker scans for malware, then starts a **separate, locked-down parser task** (§5.1) that sees only that one file. Extracted text is redacted and classified **before** anything is chunked, embedded or stored (§2.1). If Restricted data was found, the original file is deleted and only the redacted text is kept. Text is split into chunks along document structure (headings, tables, pages). Each chunk gets a short contextual header (document title + section path) before it is embedded. Contextual headers measurably improve retrieval for short chunks. Chunks are stored with both a vector and a full-text index for **hybrid search**.

Parsing libraries (all OSS): `pdfjs-dist` (Apache-2.0), `mammoth` (BSD-2) for DOCX, `exceljs` (MIT) for XLSX, Tesseract (Apache-2.0) for OCR. ClamAV (GPL-2.0) runs as a **separate container process**, so its licence does not affect JARVIS code.

### 5.1 Ingestion sandbox and resource limits (F-12)

Parsing untrusted files is the riskiest code path in JARVIS (parser bugs, decompression bombs, malicious macros). Parsing therefore runs in its own ECS task definition (`jarvis-ingest`), started per job with `RunTask`. The limits below are **initial values to be tuned** with real documents in Phase 3.

| Control | Design (initial value) |
|---|---|
| Isolation | Separate Fargate task per document; no shared memory with API/worker; non-root user; read-only root filesystem; all Linux capabilities dropped; no privileged mode |
| Credentials | **No task IAM permissions** and no database credentials. The worker passes a pre-signed GET URL for the one quarantined object and a pre-signed PUT URL for the extracted text |
| Network | Security group egress only to the S3 gateway endpoint prefix list. No internet, no RDS, no other AWS APIs |
| CPU / memory | 1 vCPU / 2 GB (OCR tasks up to 2 vCPU / 4 GB) |
| Time | 120 s per document (OCR: 300 s); the worker stops the task when the timeout is reached |
| File size | 50 MB upload limit (enforced by the pre-signed POST policy and checked again) |
| Pages / sheets | ≤ 300 PDF pages, ≤ 50 OCR pages, ≤ 20 sheets and ≤ 100,000 cells per workbook |
| Decompression / archive bombs | DOCX/XLSX are ZIP files: ≤ 1,000 entries, ≤ 200 MB total uncompressed, compression ratio ≤ 100:1, no nested archives. Standalone archives (`.zip`, `.7z`, `.rar`) are **not accepted** in Release 1 |
| Images | ≤ 50 megapixels per image (pixel-flood protection) |
| XML | External entities and DTDs disabled (XXE) |
| Active content | Macro-enabled formats (`.docm`, `.xlsm`) rejected; PDF JavaScript, embedded files and forms ignored; password-protected files rejected |
| Type validation | Allowlist by magic bytes **and** extension; a mismatch is rejected |
| Temporary data | Ephemeral task storage (encrypted by Fargate), deleted when the task stops |
| Safe failure | Any limit hit or parser error → document `failed`, the original stays in quarantine (no read access for app tasks) and is deleted after 7 days, the user is told, an audit event is written. **Nothing is partially indexed** |
| Cost | ≈ 1 vCPU-minute per typical document, negligible at MVP volume |

### 5.2 Pre-signed URL rules (review gap 1)

| Rule | Design |
|---|---|
| Authorisation first | A URL is issued only after the API has checked the caller's project membership (and document ownership for downloads). The URL is never the authorisation itself |
| Server-chosen object keys | `tenant/{tenantId}/project/{projectId}/doc/{documentId}/v/{versionId}`. The client cannot choose or change the key |
| Uploads | **Pre-signed POST** (not PUT), so the policy can enforce `content-length-range` (≤ 50 MB), the exact key and the content type; expiry **5 minutes**; one object per URL |
| Downloads | Pre-signed GET valid for **60 seconds**, `response-content-disposition: attachment`, issued per request, never cached or logged; documents with a status other than `ready` cannot be downloaded |
| Bucket policy | TLS only; Block Public Access; only the API/worker task roles may sign; the quarantine prefix is readable only by the scanner and through sandbox URLs |
| Audit | Every URL issued is audited (user, document, action, expiry), never the URL itself |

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
| Audit events | audit | 7 years in S3 Object Lock (compliance mode, confirmed by PO OQ-10); 1 year online. **Content-minimised** (§7.1) | Never edited; the direct link to a person is removed by deleting the pseudonym mapping. This is pseudonymisation, not anonymisation (§7.1) |
| Raw attachments (quarantine) | documents | ≤ 24 h after successful processing; failed files 7 days | S3 lifecycle rule |
| Application logs | platform | 30 days dev/staging, 90 days prod; no content (Data §2.1) | CloudWatch retention |
| Traces | platform | X-Ray default retention; no content | Automatic |
| Online-evaluation samples | qe | 30 days, only if enabled per project (§9) | Automatic purge |
| OAuth credentials | integrations | Until disconnect, revocation or user offboarding | Ciphertext deleted immediately; provider-side revoke called (§10) |
| Usage records | usage-cost | 3 years | Automatic |
| LangGraph checkpoints | orchestrator | 30 days after run end | Automatic |
| Backups | platform | 35 days PITR (prod); daily cross-region copies kept 35 days | Automatic expiry; erasure is complete in backups when the last backup taken before the erasure expires (§7.1) |

**Right to erasure (DPDP Act 2023 / GDPR-style).** A user-erasure job performs these steps in order and records a deletion certificate:

1. Delete the user's conversations, messages, memory items, documents they own, OAuth credentials and user-scoped settings.
2. Delete the user's agent runs and their child rows (`run_step`, `model_call`, `tool_call`, `approval_request`, `approval_decision`). Set `usage_record.run_id` to `NULL`, so that cost totals are kept without a link to the person.
3. Delete the user's **pseudonym mapping** (`user_pseudonym`).

Records under an active legal hold, or needed for an open security incident, are kept until the hold or incident ends (§7.1). Provider-side retention follows each provider's API data policy (OQ-05). The audit archive is handled as described in §7.1.

### 7.1 Audit retention, pseudonymisation and re-identification (F-09, R2-06)

The 7-year audit retention approved by the PO (OQ-10) is unchanged. Whether the pseudonymised archive design described here is compatible with erasure duties is **pending the legal/privacy review (OQ-11) and PO decision OQ-20**. The S3 Object Lock archive in compliance mode **cannot be edited or deleted by anyone, including the AWS root user**. Anything in it stays for the full 7 years, so the archive must contain only what is needed to prove what happened.

**Pseudonymised is not anonymous.** Deleting the pseudonym mapping removes the direct link between an audit event and a person. It does **not** automatically make the archive anonymous. Other identifiers in the archive can be linked to records that still exist elsewhere for a time. The tables below show each identifier, what it can be linked to, and when that link ends.

| Identifier in the 7-year archive | What it can be linked to | Linkable after erasure? | Treatment |
|---|---|---|---|
| `actor_pseudonym`, `on_behalf_of_pseudonym` | `user_pseudonym` → user | **No** once the mapping is deleted. A database backup taken before the erasure still holds the mapping until it expires (≤ 35 days) | Random value per user; never derived from name, e-mail or user ID |
| `tenant_id` | The tenant (organisation) | Yes. It identifies the organisation, not a person | Kept |
| `resource` IDs (conversation, message, run, document, approval and connection IDs) | Rows in the online database | **No** for rows deleted by the erasure job (§7, steps 1–2). Yes for rows that are kept, such as shared project documents uploaded by the user or records under legal hold. These rows carry the uploader's `user_id` only until the erasure job nulls it | The erasure job nulls `uploaded_by`/`owner` fields on kept shared records |
| `trace_id`, `run_id` | Application logs and traces (30–90 days), which may contain user IDs | Yes, until the logs expire (≤ 90 days in production). Logs cannot be selectively deleted | Accepted window of ≤ 90 days; logs hold IDs only, no content (§2.1) |
| `args_hash` | The tool arguments it was computed from | A plain hash of low-entropy values (an e-mail address, for example) could confirm a guess | Computed as **HMAC-SHA-256 with an audit key** (Secrets Manager). The key rotates every year, and each key is destroyed one year after its last use (the end of online retention). After that, nobody can recompute a hash to test a guessed value |
| `at` (timestamp), `action`, `outcome` | Other retained data with timestamps | Only together with another identifier that is still linkable | Kept |
| Sign-in IP address, user agent | – | **Not stored** in the archive. They stay in Cognito and access logs, which have their own retention | – |

**What the archive contains.**

| Audit data | In the 7-year archive? | Reason |
|---|---|---|
| Event type, timestamp, outcome, resource IDs, trace/run IDs, risk tier, policy decision, approval decision, hash chain | **Yes** | Needed to prove what happened: security, disputes, compliance |
| Actor | Pseudonym only | The mapping lives in the primary DB and is deleted on erasure |
| Tool arguments | Keyed hash (`args_hash`) and redacted field names only, no values | Values may contain personal or business data |
| Message text, prompts, completions, document text, e-mail content | **Never** | Kept in their own stores with short retention (§7) |
| Credentials, tokens, signed URLs | **Never** | Security §6 |
| Free-text reasons (approval reason, rejection note) | No. Kept 1 year online in the DB only | May contain personal data |

**When erasure is complete everywhere.**

| Store | Erasure effect |
|---|---|
| Primary database | Immediate (erasure job) |
| RDS backups and cross-region copies | When the last backup taken before the erasure expires (≤ 35 days) |
| Application logs and traces | When they expire (≤ 90 days) |
| Audit archive | Never deleted. Pseudonymised; the `args_hash` key is destroyed as described above |
| Model provider | According to the provider's retention terms (OQ-05, S-05) |

The deletion certificate lists these dates. The user is told that the audit archive keeps pseudonymised records of actions for the legally required period.

**Retention exceptions:** (a) an active legal hold can extend the retention of specific online records; (b) evidence related to a security incident is kept until the incident is closed.

**Needs legal/privacy confirmation (OQ-11, OQ-20).** Nothing in this section is treated as legally confirmed:

1. Whether a security/legal-obligation purpose permits keeping pseudonymised audit records for 7 years after an erasure request under the DPDP Act 2023.
2. Whether the windows of ≤ 35 days (backups) and ≤ 90 days (logs), during which records remain re-linkable, are acceptable.
3. Whether the archive counts as personal data after erasure. The architecture assumes it **does** while any link remains, and does not claim anonymisation.
4. What the user must be told about the archive at sign-up and at erasure.
5. Whether the approved 7-year period (OQ-10) is confirmed by the review. If the review recommends a different period, that would be a proposed change to OQ-10 for the PO. Object Lock in compliance mode cannot shorten the period for data already written, so the review must finish **before the first production archive is written (Phase 6)**. Until then, staging uses governance mode.

## 8. Access control in the data tier (F-02)

### 8.1 Database roles

| Role | Login | Owner of tables | `BYPASSRLS` | Used by | Grants |
|---|---|---|---|---|---|
| `jarvis_owner` | No (`NOLOGIN`) | **Yes** | No | Nobody directly | Owns schemas and tables |
| `jarvis_migrator` | Yes (CI only) | Member of `jarvis_owner` | No | Migration job in CI/CD | DDL. Data backfills run under an explicit, reviewed migration policy |
| `jarvis_app` | Yes | **No** | **No** | API and worker (business connection pool) | DML on `app`, `lg`; `INSERT, SELECT` on `audit`; on `pgboss` only what transactional enqueue needs (`INSERT` on the job table and the column privileges its `RETURNING` clause uses; exact list confirmed in V-13). No other `pgboss` access |
| `jarvis_queue` | Yes | No | No | Worker (separate queue connection pool) | DML on `pgboss` only. **No `USAGE` on `app`, `lg` or `audit`**, so a queue connection cannot read business data |
| `jarvis_maint` | Yes | No | No | Retention, purge and audit-verify jobs | Narrow grants (for example `DELETE` on expired rows) with their own policies |
| RDS master user | Break-glass only | – | – | Emergencies, audited (Security §6) | – |

The application roles are **neither table owners nor `BYPASSRLS`**. A CI test checks this in the catalog (`pg_roles.rolbypassrls = false`, table owner is not `jarvis_app` or `jarvis_queue`) and compares every grant on `pgboss` with the documented list.

### 8.2 Tenant and project context

- The API and worker set the context **per transaction** with `SET LOCAL` (`set_config(..., true)`). The API takes the values from the verified principal. The worker takes them from the job's record, which was created under a verified principal. Settings: `app.tenant_id`, `app.user_id`, `app.project_ids` (projects the user is a member of), `app.approver_project_ids`, `app.data_class_ceiling`, `app.is_platform_admin`, `app.can_read_audit`.
- The settings are transaction-local, so a pooled connection cannot carry one user's context into another request.
- Helper functions read the settings with `current_setting('app.tenant_id', true)` and return `NULL` when a setting is missing or empty. Every policy compares with these functions, and a comparison with `NULL` is never true. **Missing context therefore returns zero rows and makes every insert or update fail (fail closed).**
- Every table with `ENABLE ROW LEVEL SECURITY` also has **`FORCE ROW LEVEL SECURITY`**, so even the table owner is subject to the policies.

```sql
-- Illustrative policy pattern; the final SQL is written in Phase 1.
create function app.current_tenant() returns uuid language sql stable
  as $$ select nullif(current_setting('app.tenant_id', true), '')::uuid $$;
create function app.member_projects() returns uuid[] language sql stable
  as $$ select coalesce(nullif(current_setting('app.project_ids', true), '')::uuid[], '{}') $$;

alter table app.document_chunk enable row level security;
alter table app.document_chunk force row level security;
create policy chunk_scope on app.document_chunk
  using (tenant_id = app.current_tenant() and project_id = any (app.member_projects()))
  with check (tenant_id = app.current_tenant() and project_id = any (app.member_projects()));
```

### 8.3 Policy per table

**Policy patterns:**

- **T**: `tenant_id` equals the current tenant.
- **TP**: T, **and** `project_id` is one of the user's member projects.
- **U**: also `user_id` equals the current user.
- **Parent**: a secure parent join (`EXISTS` against the RLS-protected parent table).

All policies have matching `WITH CHECK` clauses.

| Table | Scope column(s) | SELECT policy | INSERT / UPDATE / DELETE policy | Notes |
|---|---|---|---|---|
| `tenant` | `id` | `id` = current tenant | None (migration only) | |
| `project` | `tenant_id`, `id` | T and (`id` in member projects or platform admin) | Platform admin only | |
| `app_user` | `tenant_id` | T | Platform admin; a user may update their own profile | |
| `user_pseudonym` | `tenant_id` | T, platform admin or auditor only | Created with the user; deleted on erasure by `jarvis_maint` | |
| `user_role`, `project_member` | `tenant_id` (+ `project_id`) | T | Platform admin only | |
| `conversation` | `tenant_id`, `project_id`, `user_id` | TP + U | TP + U | Conversations are private to their owner in R1 |
| `message`, `attachment` | `tenant_id`, `project_id` | TP + Parent (`conversation` visible) | TP + Parent | The parent join enforces ownership |
| `agent_run`, `run_step`, `model_call`, `tool_call` | `tenant_id`, `project_id` (+ `user_id` on the run) | `agent_run`: TP + U; children: TP + Parent | Same as SELECT | Platform admin read via `is_platform_admin` |
| `approval_request` | `tenant_id`, `project_id` | TP and (requester = user or project in `approver_project_ids`) | INSERT by the Tool Gateway (TP); status updates by the approval service | |
| `approval_decision` | `tenant_id`, `project_id` | As `approval_request` | INSERT only if the project is in `approver_project_ids`; no UPDATE/DELETE | |
| `document`, `document_version`, `document_chunk` | `tenant_id`, `project_id` | TP **and** `data_class` ≤ `app.data_class_ceiling` | TP | Retrieval inherits these policies (§6) |
| `memory_item` | `tenant_id`, `project_id`, `user_id` | TP; kind `preference` also U | TP (+ U) | |
| `task` | `tenant_id`, `project_id` | TP | TP | |
| `integration_connection` | `tenant_id`, `project_id`, `owner_user_id` | TP; per-user connections also `owner_user_id` = user | Platform admin; per-user connections by their owner | |
| `oauth_credential` | `tenant_id`, `user_id` | **U only** (the owner's own credential) | Owner, through the connect / disconnect flow | Ciphertext only (§10) |
| `secret_ref` | `tenant_id` | T, platform admin or credential-broker context | Platform admin | Holds paths, never secret values |
| `usage_record` | `tenant_id`, `project_id` | TP (own runs) or platform admin | System insert (TP) | |
| `budget` | `tenant_id` (+ optional `project_id`) | T | Platform admin | |
| `audit_event` | `tenant_id` | T and (`can_read_audit` or own pseudonym) | **INSERT only** (T); `UPDATE`/`DELETE` revoked | Hash-chain trigger |
| `lg.*` (LangGraph checkpoints) | `tenant_id`, `project_id` added through the `thread_id` → `agent_run` mapping | TP + Parent (`agent_run`) | TP + Parent | Technical validation: the checkpointer's own SQL must work under these policies (Phase 1 spike) |
| `pgboss.*` (job queue) | None (IDs inside the payload) | **No RLS (documented exception).** Protected by role separation, ID-only MAC-signed payloads and worker revalidation ([§8.5](#85-background-jobs-and-the-pg-boss-queue-r2-01)) | `jarvis_queue` (fetch, complete, fail, archive); `jarvis_app` enqueue only | The queue holds **no business content** (no message text, document text, tool arguments or results). It does hold minimal opaque identifiers (tenant, project, run and record IDs) and operational metadata (job type, state, timings, retry count, error code). Every business read or write a job causes runs in a separate transaction under RLS with a context the worker re-derives |
| **Global catalogue:** `role`, `agent_definition`, `agent_version`, `tool_definition`, `model_route` | None (deliberately global) | Readable by `jarvis_app` | Only when `app.is_platform_admin = true` (policy) | No tenant data; every change audited |

### 8.4 Isolation tests (blocking QE gate)

| Test | Expected result |
|---|---|
| Two seeded tenants with two projects each; query every table as tenant A | Zero rows of tenant B |
| Same tenant; user is not a member of project 2 | Zero rows of project 2 in every project-scoped table, including chunks, memory and checkpoints |
| No context set (no `SET LOCAL`) | Zero rows on SELECT; INSERT/UPDATE fails |
| Context set in transaction 1; query in transaction 2 on the same pooled connection | Context not present (fails closed) |
| Child row pointing to a parent in another project | Rejected by the composite foreign key |
| Catalog check | Every table in `app`, `audit` and `lg` has RLS enabled **and forced**, except the documented global catalogue; `pgboss` is the only schema without RLS; `jarvis_app` and `jarvis_queue` are neither owners nor `BYPASSRLS`; grants on `pgboss` match the documented list |
| Retrieval | Hybrid search for a term that exists only in another project returns nothing |
| Queue isolation (R2-01) | All tests in §8.5: cross-tenant job, forged and replayed jobs, context leakage between jobs, payload content scan, queue role cannot read `app` |

Other rules:

- The `audit` schema allows `INSERT` and `SELECT` only. `UPDATE`/`DELETE` are revoked, and a trigger computes the hash chain. Tamper protection against privileged users is in [Security §7](JARVIS_Security_Architecture.md#7-audit-logging-jarvis-41).
- Operators get no routine read access to app data. Break-glass access is audited (Security §6).
- Analytics and evaluation data access is restricted as described in §9.

### 8.5 Background jobs and the pg-boss queue (R2-01)

**The queue is a documented exception to RLS, not a gap in ADR-014.** The pg-boss tables (`pgboss.job`, its archive, schedule and version tables) are **not** under RLS, and the Round 1 matrix should not have implied otherwise. ADR-014 is unchanged: every table holding business data stays under forced RLS. The queue holds **no business content**, but it does hold minimal opaque identifiers and operational metadata (R3-06, residual risk R-25). The controls below protect it.

**Why the queue is outside RLS.**

1. A worker fetches "the next available job" across all tenants, using pg-boss's own SQL (`FOR UPDATE SKIP LOCKED`). Before the fetch, the worker does not yet know the job's tenant, so a tenant-scoped policy would hide every job.
2. pg-boss creates and maintains its own tables and queries. Adding policies to library-owned tables risks breaking upgrades and maintenance (archiving, expiry, retries).
3. One queue per tenant would mean per-tenant workers, which is disproportionate for one tenant at launch (ADR-014: one tenant at launch).

**Controls that protect the queue.**

| # | Control | Design |
|---|---|---|
| Q1 | **Separate queue role** | The worker uses two connection pools: a **queue pool** as `jarvis_queue` (pg-boss only, with no `USAGE` on `app`, `lg` or `audit`) and a **business pool** as `jarvis_app` (under RLS). The API enqueues through `jarvis_app`, which can insert jobs but cannot read, update or delete them (§8.1). The schema is created by the migration job, and pg-boss runs with automatic schema migration turned off |
| Q2 | **IDs-only payload** | A zod schema allows only: `jobType` (fixed list), `tenantId`, `projectId`, `requestedBy` (user ID), the target ID (`runId`, `documentId` …), `idempotencyKey`, `enqueuedAt`, `mac`. Maximum 1 KB. No text, file names, URLs, e-mail addresses or error messages. A CI test scans payloads produced by the integration suite with the Data §2.2 detectors and the schema |
| Q3 | **Job names and keys carry no meaning** | Queue names are fixed technical names (for example `agent.run`, `doc.ingest`). `singletonKey` and idempotency keys are built from opaque IDs only |
| Q4 | **MAC on every payload** | The API computes `mac = HMAC-SHA-256(job key, canonical payload)` when it enqueues. The job key is in Secrets Manager and readable only by the API and worker task roles. The worker rejects a job with a missing or wrong MAC before doing anything else. A connection that can only write to the queue therefore cannot forge a valid job |
| Q5 | **Failure output without content** | The worker catches every error and passes pg-boss only an error code and a correlation ID. Exception messages, which could contain content, never reach the `output` column. Details go to the application log, which holds IDs only (§2.1) |
| Q6 | **Short queue retention** | Completed jobs are deleted after 1 day and failed jobs after 7 days. Dead-letter queues (`*.dlq`) are kept for 7 days for investigation |
| Q7 | **Not reachable from outside** | No API endpoint, analytics export or operator tool reads the queue tables directly. Operators use an admin view that shows job type, state, age and error code |

**Tenant and project context for a job.** The API creates the job in the **same transaction** as the business record that needs it (transactional enqueue, ADR-008). `tenantId`, `projectId` and `requestedBy` are copied from the **verified principal** of that request, never from the request body. The worker then follows these steps:

```mermaid
flowchart TD
    F["Queue pool (jarvis_queue)<br/>fetch next job"] --> V{"Payload valid?<br/>schema + MAC"}
    V -->|"no"| X1["Fail job: invalid_payload<br/>no retry, security event"]
    V -->|"yes"| T["Business pool (jarvis_app)<br/>BEGIN; assert no app.* setting present;<br/>SET LOCAL tenant + user from payload"]
    T --> D["Re-derive from the DB, not from the payload:<br/>user active and not erased,<br/>project membership, approver projects,<br/>data-class ceiling"]
    D --> P{"User still a member of<br/>payload projectId?"}
    P -->|"no"| X2["ROLLBACK; fail job: not_authorised<br/>no retry, audit event"]
    P -->|"yes"| R["SET LOCAL project context;<br/>load target record under RLS"]
    R --> M{"Record visible and its tenant/project<br/>equal the payload? State allows this job?"}
    M -->|"no"| X3["ROLLBACK; fail job: context_mismatch<br/>or invalid_state; no retry; S2 alert"]
    M -->|"yes"| W["Do the work in short business transactions;<br/>side effects idempotent (Agent §2.2)"]
    W --> C["COMMIT business state, then<br/>complete the job in the queue pool"]
```

**Explanation.** The payload says *which* record to work on and *for whom*. Permissions are never taken from it: the worker re-derives membership and ceilings from the database, as the API does for a request. RLS then makes records of other tenants or projects invisible. If anything does not match, the job fails without a retry and a security event is raised.

**Transaction boundaries and failure behaviour.**

| Situation | Behaviour |
|---|---|
| Normal completion | The business state commits first. The job is then marked complete in the queue pool (a separate transaction on a separate connection) |
| Crash after the business commit, before the job is completed | pg-boss retries the job after its expiry. The idempotency key and the record's state make the retry a no-op that only completes the job (reconciliation, Agent §2.2) |
| Error during the work | The business transaction rolls back. The job fails with an error code and is retried with exponential backoff, up to 3 times |
| Retries exhausted | The job moves to the dead-letter queue. The run is marked `failed`, the user sees an error, and an alarm is raised |
| Authorisation or context failure (`invalid_payload`, `not_authorised`, `context_mismatch`) | No retry. Audit event and alert, because it indicates a bug or tampering |
| Two workers pick up the same run | A transaction-scoped advisory lock on `runId` lets only one runner proceed (Agent §2.2) |
| Context left on a connection | Impossible by design, because `SET LOCAL` ends with the transaction. The worker also asserts at the start of each business transaction that no `app.*` setting is present, and fails the job if one is |
| Scheduled jobs (for example the 07:00 briefing) | The schedule belongs to a user. At run time the worker checks that the user is still active, still a member of the project and still owns the schedule. If not, the job is skipped and the schedule disabled |

**Negative tests (blocking, part of the §8.4 isolation suite).**

| Test | Expected result |
|---|---|
| Job for tenant A whose `runId` belongs to tenant B (valid MAC, built by a test helper) | Record not visible under tenant A's context → `context_mismatch`; nothing read or written |
| Job whose `projectId` the user is no longer a member of | `not_authorised`; no business read |
| Forged job inserted with the `jarvis_queue` role (no valid MAC) | `invalid_payload`; no business transaction opened |
| Payload edited after enqueue (MAC no longer matches) | `invalid_payload` |
| Replay of a completed job (same payload, new job row) | No duplicate effect: the idempotency key and state check turn it into a no-op |
| Duplicate delivery and two concurrent workers on one run | One runner; no duplicate external effect (also in QE §9) |
| Job for tenant A, then job for tenant B on the same pooled connection | B's transaction sees no A context; the start-of-transaction assertion passes |
| Worker crash between business commit and job completion | Retry reconciles; no duplicate effect |
| `jarvis_queue` tries `SELECT` on `app.message` | Permission denied |
| `jarvis_app` tries `SELECT` or `UPDATE` on `pgboss.job` | Permission denied |
| Exception containing message text inside a job | The `pgboss` output column holds only the error code; the payload content scan finds nothing |

**Residual risk.** The queue tables reveal job types, timings and the opaque IDs of each tenant to anyone holding the `jarvis_queue` credentials. They reveal no content. Validation **V-13** confirms that pg-boss works with the split roles and grants and with automatic migration turned off. If it does not, the fallback is to keep a single role with the payload, MAC and revalidation controls, and to record the narrower separation as a residual risk for PO acceptance.

## 9. Analytics and evaluation data access (review gaps 4 and 5)

| Rule | Design |
|---|---|
| No direct analytics access to the production DB | Reporting uses the usage tables through the API. Later, a read replica or export uses the **same RLS roles** |
| Eval datasets in git | **Synthetic or anonymised only.** A CI check scans dataset files with the §2.1 detectors |
| Online evaluation on production data | **Off by default.** Enabled per project only with PO consent (OQ-21). Samples are sanitised (§2.1), stored in an `eval` schema with RLS, readable only by the `auditor` / QE role, and kept 30 days |
| Judge models | Only providers approved for the data class (OQ-05: Anthropic primary, OpenAI fallback, after the S-05 terms review). Judge calls count against the AI budget (`cost_kind = judge`) |
| Staging and dev | Never contain production personal data (QE §14) |

## 10. Per-user OAuth credentials (F-14)

The full lifecycle is in [Integration §4.3.1](JARVIS_Integration_Architecture.md#431-google-oauth-credential-lifecycle-f-14). Data-tier rules:

- `oauth_credential.refresh_token_ciphertext` is **envelope-encrypted** by the application with a KMS data key from the **secrets CMK**. The encryption context is `{tenant_id, user_id, connection_id}`, so a ciphertext copied to another row cannot be decrypted.
- The plaintext refresh token exists only in the credential broker's memory during a token refresh. Access tokens (about 1 h) are cached in memory only. They are never written to the database, logs, traces, tool results or prompts.
- RLS lets only the owning user's context read the row. The credential broker decrypts a credential only for tool calls made **on behalf of that same user**.
