# JARVIS – Integration Architecture

| Field | Value |
|---|---|
| Version | 0.3 – Round 1 review remediation (F-08, F-13, F-14) |
| Status | Proposed – not approved |
| Jira | JARVIS-16, JARVIS-32, JARVIS-33, JARVIS-34 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Principles

1. **One controlled path.** Agents reach external systems only via the Tool Gateway → Connector → external API. No agent holds a credential.
2. **Adapter pattern.** Each external system is a connector that implements the `Connector` port. Swapping GitHub for GitLab means writing a new adapter, not changing agents.
3. **Least-privilege credentials** per connection (per project where possible), stored by reference, fetched at call time, never logged, never in prompts.
4. **Read by default, write with approval** (risk tiers, [Agent §7.2](JARVIS_Agent_Architecture.md#72-risk-tiers)).
5. **Inbound is asynchronous.** Webhooks are verified, stored, queued and processed by the worker. They never trigger tool actions directly.
6. **Everything external is untrusted content.** Responses are size-limited, sanitised and wrapped before an LLM sees them.

## 2. Integration architecture diagram

```mermaid
flowchart LR
    subgraph JARVIS["JARVIS application"]
        AG["Agents"] --> TG["Tool Gateway<br/>PEP: policy, approval, audit"]
        TG --> CB["Credential Broker"]
        TG --> CJ["Jira connector"]
        TG --> CG["GitHub connector"]
        TG --> CGO["Google connector"]
        TG --> CMCP["MCP client connector"]
        TG --> CN8["n8n connector"]
        TG --> CWEB["Web search/fetch connector"]
        TG --> CAMZ["Seller Central connector<br/>Phase 5, read-only"]
        TG --> CCB["Cow Bank DB connector<br/>Phase 5, read-only views"]
        AG --> MGW["Model Gateway"]
        MGW --> PA["Anthropic adapter"]
        MGW --> PO["OpenAI adapter"]
        MGW --> PB["Bedrock adapter"]
        MGW --> PL["Ollama / vLLM adapter"]
        WH["Webhook receiver<br/>verify HMAC, store, enqueue"] --> Q[("pg-boss queue")]
        Q --> WK["Worker handlers"]
    end

    CB --> SSM[("SSM Parameter Store /<br/>Secrets Manager")]
    CJ -->|"OAuth 2.0 3LO, REST v3"| JIRA["Jira Cloud"]
    CG -->|"GitHub App installation token"| GH["GitHub REST / GraphQL"]
    CGO -->|"OAuth 2.0 per user, minimal scopes"| GWS["Google Calendar, Gmail, Sheets, Drive"]
    CMCP -->|"Streamable HTTP / stdio sidecar"| MCPS["Allowlisted MCP servers"]
    CN8 -->|"HMAC-signed webhook"| N8N["n8n"]
    CWEB -->|"provider-hosted tool or<br/>JARVIS fetch with SSRF rules"| SRCH["Web search / pages"]
    CAMZ -->|"SP-API LWA"| AMZ["Amazon Seller Central"]
    CCB -->|"read-only DB user"| CBDB[("Cow Bank app DB<br/>reporting views")]
    PA --> ANT["Anthropic API"]
    PO --> OAI["OpenAI API"]
    PB --> BR["Amazon Bedrock<br/>VPC endpoint"]
    PL --> OLL["Ollama - dev"]

    GH -->|"webhooks: PR, workflow_run"| WH
    JIRA -->|"webhooks: issue updated"| WH
    N8N -->|"callback"| WH
```

**Explanation.** On the left, agents call the Tool Gateway (actions and data) and the Model Gateway (LLM calls). The Tool Gateway applies policy and fetches a short-lived credential from the Credential Broker, which reads SSM or Secrets Manager. It then calls the right connector. Each connector speaks one external API with its own auth method. Inbound events (GitHub, Jira, n8n callbacks) arrive at a webhook receiver, which verifies the signature, stores the raw event, and puts a job on the queue. The worker processes the event, for example by refreshing an IT/QE dashboard or notifying the user. **Webhooks never execute agent tool calls directly**, which blocks injection through crafted webhook payloads.

## 3. Connector contract

```ts
interface Connector {
  key: string;                                  // "jira"
  health(): Promise<HealthStatus>;
  operations: Record<string, ConnectorOperation>; // "search", "create_issue", ...
}

interface ConnectorOperation<I, O> {
  inputSchema: ZodSchema<I>;
  outputSchema: ZodSchema<O>;
  sideEffects: "none" | "internal_write" | "external_write" | "external_irreversible";
  idempotent: boolean;                          // if false, gateway must use reconcile-before-retry
  execute(input: I, ctx: { credential: Credential; idempotencyKey: string; signal: AbortSignal }): Promise<O>;
  reconcile?(input: I, ctx): Promise<"done" | "not_done" | "unknown">;
}
```

Every connector has: timeout (30 s default), retry policy (reads only, or writes with idempotency/reconcile), circuit breaker, rate limiter (per connection, below the provider's limit), response size cap (e.g. 200 KB → summarised), and contract tests against recorded fixtures.

## 4. Integration catalogue

### 4.1 Jira Cloud (JARVIS-32)

| Item | Design |
|---|---|
| Auth | **OAuth 2.0 (3LO)** app with scopes `read:jira-work`, `write:jira-work` (write only if R3 tools enabled). Fallback for MVP: scoped API token of a dedicated "jarvis-bot" Atlassian account |
| Operations | R1: `search` (JQL), `get_issue`, `list_sprints`, `get_board`; R3: `create_issue`, `add_comment`, `transition_issue`, `link_issues` |
| Not offered | delete issue, change permissions, bulk edit > 10 issues |
| Inbound | Jira webhook (issue created/updated) → queue → refresh IT/QE metrics cache |
| Limits | Respect Jira rate limits; JQL limited to projects linked to the JARVIS project scope |
| Data class | Internal |
| Governance note | JARVIS will **not** create Jira items for its own backlog without explicit PO/ChatGPT governance direction |

### 4.2 GitHub (JARVIS-33)

| Item | Design |
|---|---|
| Auth | **GitHub App** installed on selected repos only (`OnlyAiOne/*` as approved). Permissions: Contents read, Pull requests read/write (write only for comments), Actions read, Issues read/write (optional), Metadata read. Installation tokens expire after 1 h |
| Why GitHub App, not a PAT | Fine-grained per repo, short-lived tokens, not tied to a person, auditable |
| Operations | R1: `read_repo_tree`, `read_file`, `list_prs`, `read_pr_diff`, `list_workflow_runs`, `read_check_logs`; R3: `comment_on_pr`, `create_issue` |
| Not offered | push, merge, approve PR, change settings/secrets, trigger deploys |
| Repo analysis | Large repos: the worker clones read-only into an ephemeral task volume, runs static analysis (e.g. `cloc`, ESLint/Semgrep in read-only mode) inside a sandboxed container **without network and secrets**, and only summaries go to the LLM |
| Inbound | Webhooks `pull_request`, `workflow_run`, `check_suite` → HMAC verify (`X-Hub-Signature-256`) → queue |

### 4.3 Google Workspace (Executive & Business Ops; confirmed in scope, OQ-08)

| Item | Design |
|---|---|
| Auth | OAuth 2.0 per user (Calendar read, Gmail read + draft compose, Sheets/Drive read-only). Refresh token envelope-encrypted in the `oauth_credential` table (lifecycle in §4.3.1) |
| Operations | R1: `calendar.list_events`, `mail.search`, `mail.read`, `sheets.read_range`, `drive.read`; R3: `mail.create_gmail_draft` (drafts are first kept inside JARVIS as R2 `mail.draft`); R4: `mail.send` (approval + step-up) |
| Note | Gmail restricted scopes require Google OAuth verification for external users. Internal-only use (≤ 100 test users) avoids the security assessment in R1 |

#### 4.3.1 Google OAuth credential lifecycle (F-14)

```mermaid
stateDiagram-v2
    [*] --> NotConnected
    NotConnected --> Consenting: user clicks Connect Google
    Consenting --> Active: consent granted, PKCE + state verified, refresh token encrypted and stored
    Consenting --> NotConnected: consent denied or state mismatch
    Active --> Active: access token refreshed (memory only)
    Active --> Active: incremental scope added with new consent
    Active --> ReauthRequired: invalid_grant, token expired or revoked at Google
    ReauthRequired --> Consenting: user reconnects
    Active --> Revoked: user disconnects, offboarding, admin or kill switch
    ReauthRequired --> Revoked: user disconnects or offboarding
    Revoked --> [*]
```

| Stage | Design |
|---|---|
| Consent | OAuth 2.0 authorisation code flow with PKCE and a `state` value bound to the user's session. Google Cloud project with an **internal / testing** consent screen (≤ 100 test users, risk R-13). Scopes are requested **incrementally**: Calendar read, Gmail read, Gmail compose (drafts only), Sheets/Drive read-only for selected files. Granted scopes are stored in `oauth_credential.scopes_granted` and shown to the user |
| Storage | Refresh token envelope-encrypted (KMS data key from the secrets CMK, encryption context `{tenant_id, user_id, connection_id}`) in `oauth_credential`; ciphertext only in the DB ([Data §10](JARVIS_Data_Architecture.md#10-per-user-oauth-credentials-f-14)). Recorded as ADR-018 (Proposed, OQ-22) because it clarifies the scope of ADR-010 |
| Use | The credential broker decrypts the refresh token, obtains an access token (≈ 1 h) and keeps it in memory only. Tokens are injected into the Google connector at call time. They never appear in prompts, tool results, logs, traces or error messages |
| Refresh and rotation | Refresh on demand when the access token expires. If Google returns a new refresh token, the stored ciphertext is replaced in the same transaction. `invalid_grant` → status `reauth_required`, the user is notified, and Google tools for that user are denied until reconnection. Unused credentials (no use for 90 days) prompt the user to confirm or disconnect |
| Isolation | One credential per user and connection. A Google tool call always uses the credential of the **requesting user** (for scheduled jobs: the user who owns the schedule, `delegated = true`). Credentials are never shared between users or projects; RLS allows only the owner to read the row |
| Disconnect and revocation | User "Disconnect": call Google's token revocation endpoint, delete the ciphertext, mark `revoked`. User offboarding and erasure revoke all of the user's credentials. Admin kill switch can revoke a connector for everyone. If revocation at Google fails, the ciphertext is still deleted and the failure is shown to the user so they can remove access in their Google account |
| Audit events | `oauth.connect_started`, `oauth.connected` (scopes), `oauth.scope_added`, `oauth.refresh_failed`, `oauth.reauth_required`, `oauth.disconnected`, `oauth.revoked` (actor and reason), `oauth.revocation_failed`. KMS decrypt calls are logged in CloudTrail. No token values are ever audited |
| Tests | Token redaction tests on logs and errors; cross-user access tests (user A's tool call must never use user B's credential); revoke-then-call test; `invalid_grant` handling |

### 4.4 Web search and fetch (Research)

| Item | Design |
|---|---|
| Options | Provider-hosted search (e.g. Anthropic web search server tool) **or** a search API (Brave Search API, Tavily, SerpAPI, Parallel). Self-hosted SearXNG (AGPL-3.0, separate container) as a free alternative |
| Decision (PO, OQ-13) | Use the model provider's built-in web search/fetch (Anthropic) behind the `web.*` tool interface. Because of the interface, SearXNG or a search API can replace it later without changing agents |

**Provider-hosted search and fetch (F-08).** With the provider's server-side tools, the search and the page download happen on the provider's infrastructure, not in the JARVIS VPC. SSRF against JARVIS's own network is therefore not possible through these tools, but two risks remain: **data leaving JARVIS** in search queries or fetched URLs, and **prompt injection** from page content.

| Control | Design |
|---|---|
| Context rule | Provider-hosted `web.search` / `web.fetch` are enabled only in research steps whose context contains **no Confidential data**. A research step that needs project data is split: the web step runs without it, and results are combined afterwards by the synthesizer |
| Fetch targets | Only URLs supplied by the user or returned by a previous search in the same run; never URLs built by the model from other data |
| Provider tool limits | Use the provider's controls where available: maximum searches/fetches per request, maximum content size per fetch, allowed/blocked domain lists (blocked: URL shorteners, paste sites, known exfiltration endpoints). *Validation V-05: confirm the exact parameters of the pinned provider tool version* |
| Untrusted content | All results are wrapped as untrusted content and taint the run (Security §9.4) |
| Cost | Each search is billed per use by the provider; counted as `cost_kind = search` in the AI budget (Deployment §8.4) |
| Audit | Every search query and fetched URL is recorded in `tool_call` (query text sanitised by the output guard) |

**JARVIS-operated fetch connector** (used when the provider tool is unavailable, for the fallback provider, or for future self-hosted search). Controls against SSRF:

| Control | Design |
|---|---|
| URL validation | `https` only, port 443 only, no user-info (`user:pass@`), IDN converted to punycode, maximum URL length 2,048 |
| Address checks | Resolve DNS, reject private, loopback, link-local, carrier-grade NAT, multicast and metadata ranges (IPv4 and IPv6, including `169.254.169.254` and `fd00::/8`); **connect to the IP that was checked** (DNS-rebinding protection) |
| Redirects | At most 3; each redirect target is checked again with the same rules |
| Response limits | 10 s timeout; 2 MB raw download, 200 KB text after HTML→text; content-type allowlist (HTML, plain text, PDF); compressed responses limited by decompressed size |
| Request hygiene | No cookies, no credentials, fixed generic User-Agent, no request body |
| Network | Runs in the worker; egress via NAT; the fetch connector has no access to AWS credentials beyond its task role, which has no permissions relevant to fetching |
| Content handling | Scripts and styles stripped; result wrapped as untrusted |

### 4.5 Amazon Seller Central / Cow Bank data (Business Ops, Phase 5)

The PO confirmed four business data sources (OQ-08). **All are read-only in Release 1. All financial data is classed Confidential.**

| Source | Connector | Access design |
|---|---|---|
| Google Sheets / Drive | Google connector (§4.3) | OAuth, `sheets.read` / `drive.readonly` limited to selected files or folders |
| Amazon Seller Central (OnlyAI) | `sellercentral` connector | SP-API (Login with Amazon OAuth); orders, inventory and settlement **reports** only |
| Cow Bank app database | `cowbank-db` connector | Dedicated **read-only** PostgreSQL/MySQL user that can see only purpose-built **reporting views** (no raw PII columns unless needed). Reached over a private network path or a read-only reporting API. JARVIS never writes to it. If neither is possible, an interim scheduled export to Sheets is used (A-11) |
| Gmail / Calendar | Google connector (§4.3) | Read + drafts; sending is R4 |

Numbers in reports are computed by code (SQL/sandboxed analytics), never by the LLM (risk R-07).

### 4.6 Speech (voice input)

Speech-to-text behind the Model Gateway `transcribe()` port. **Decision (PO, OQ-12): Azure AI Speech** (the PO's existing account), English and Tamil, **voice input only**. Answers are shown as text. Spoken replies (TTS) are out of scope for Release 1. Because of the port, a self-hosted `whisper.cpp` (MIT) can be added later for privacy. The Azure key is stored in SSM like the other provider keys.

## 5. MCP architecture

```mermaid
flowchart LR
    AG["Agent"] --> TG["Tool Gateway"]
    TG --> REGI["MCP tool registry<br/>imported + reviewed tools only"]
    REGI --> MC["MCP client<br/>TypeScript SDK"]
    MC -->|"Streamable HTTP + OAuth"| RS["Remote MCP server<br/>e.g. Atlassian, GitHub"]
    MC -->|"stdio"| SC["Sidecar MCP server<br/>container, no secrets, egress-limited"]
```

| Control | Design |
|---|---|
| Server allowlist | Admin registers servers by URL + version/digest; unknown servers are blocked |
| Tool import | Tools are discovered, then **reviewed** (description text, schema, side effects) and given a risk tier before an agent can use them |
| Description pinning | The reviewed description hash is stored; if the server changes a tool description (a "rug-pull"), the tool is disabled until re-reviewed |
| Credentials | Held by the gateway / MCP client, never passed through the model |
| Sandboxing | Local (stdio) MCP servers run as separate containers with read-only FS and an egress allowlist |
| JARVIS as MCP server (future) | Exposing JARVIS tools to other clients is out of scope for R1 |

## 6. n8n integration (ADR-007)

| Aspect | Decision |
|---|---|
| Role | Optional **peer** automation tool for internal, non-core workflows (e.g. "when an OnlyAI order arrives, append to sheet") |
| Hosting | **Not in Release 1** (PO decision OQ-09). Revisit in Phase 5: self-hosted Community Edition on a small Fargate task, or n8n Cloud, for internal automations only |
| JARVIS → n8n | `n8n.trigger(workflowKey, payload)` tool (R3, approval) → HMAC-signed webhook to an allowlisted workflow URL |
| n8n → JARVIS | Callback webhook → HMAC verify → queue → result stored as a tool result or notification |
| Licence boundary | n8n's Sustainable Use License allows internal business use. It does **not** allow offering n8n as part of a commercial hosted product for customers without an n8n commercial/embed licence. n8n is therefore never on the customer-facing path |
| Free alternatives | Activepieces (MIT core), Windmill (AGPL), Temporal (MIT), or JARVIS-native jobs (pg-boss) |

## 7. Model provider integration

| Aspect | Design |
|---|---|
| Port | `ModelGateway.complete / stream / embed / transcribe` with a provider-neutral message format (role, content parts, tools, structured-output schema) |
| Adapters | Vercel AI SDK (Apache-2.0) providers for Anthropic, OpenAI, Bedrock and Ollama. A provider-native SDK adapter (e.g. `@anthropic-ai/sdk`) is used where we need provider-specific features (prompt caching, server tools, citations). Capabilities and their fallbacks: §7.1 |
| Routing | `model_route.chain` = ordered list of `{provider, model, maxDataClass, timeout}` plus the route's **required capabilities**; fallback on outage/refusal only to models that meet them; per-route budgets |
| Caching | Provider prompt caching for stable prefixes; JARVIS response cache only for deterministic, non-personal calls (e.g. classification of identical text) |
| Data handling | Provider allowlist per data class; Anthropic `inference_geo` / regional endpoints where available; no-training settings verified per provider (OQ-05) |
| Metering | Every call writes a `model_call` + `usage_record` with input, cached and output tokens and cost; budget checked **before** the call |
| Alternative | LiteLLM proxy (MIT core) as a separate service if multiple apps share models later |

### 7.1 Provider capability matrix and conformance (F-13)

Providers are **not fully interchangeable**. The Model Gateway separates a **portable core**, which can be switched by configuration, from **provider-specific capabilities**, which need adapter code and a defined fallback.

| Capability | Needed for | Anthropic (primary) | OpenAI (fallback) | Amazon Bedrock (Claude) | Ollama (local / dev) | Portable by configuration? |
|---|---|---|---|---|---|---|
| Streaming text | Chat | Native | Native | Native | Native | **Yes** |
| Tool / function calling | All agents | Native | Native | Native (Converse API) | Depends on model | **Yes** for the providers marked native |
| Parallel tool calls | Efficiency | Native | Native | Verify (V-06) | Model-dependent | Optional; JARVIS works without it |
| Strict structured output (JSON Schema) | Classify, plan, contracts | Native | Native | Verify (V-06) | JSON-schema format, model-dependent | **Yes**, with one repair attempt as the common fallback |
| Server-side web search / fetch | Research | Native server tools | Native (different API and result format) | Not assumed | None | **No** – adapter per provider; fallback = JARVIS `web.*` connector (§4.4) |
| Citations with source spans | Research, RAG | Native citation features | Annotations on web results only | Verify (V-06) | None | **No** – JARVIS's own citation verifier (Data §6) is the portable baseline |
| Prompt caching | Cost | Explicit cache breakpoints | Automatic prefix caching | Supported for some models (verify) | Not applicable | **No** – cost differs; behaviour is the same |
| Context window | Long reports | Large; model-dependent | Large; model-dependent | Model-dependent | Small to medium | Route declares a minimum; fallback must meet it |
| Vision (image input) | Image questions (Phase 5) | Native | Native | Native | Some models | Route declares it |
| Embeddings | RAG | **No first-party embeddings** | Native | Native (Titan, Cohere) | Native (local models) | Separate `route.embed`; changing the model requires re-embedding (Data §3.2) |
| Batch API | Evals, bulk jobs | Native | Native | Native | – | Optional |
| Data controls (no training, retention, region) | OQ-05 | Per API terms | Per API terms | Stays in AWS account / region | Local | Checked in the S-05 terms review |

**Rules.**

1. Every route declares its **required capabilities** (for example `{structuredOutput: strict, tools: true, minContext: 100k}`). The router skips any fallback model that does not meet them, and the configuration UI refuses such a route.
2. **Configuration-only switching** applies to the portable core: streaming, tool calling, strict structured output with repair, and the same message format.
3. **Provider-specific features** (server-side web search, native citations, explicit cache breakpoints) are used only through capability flags in the adapter. Each has a defined behaviour when it is missing, for example "use the JARVIS web connector" or "rely on the JARVIS citation verifier".
4. Claims of provider independence (NFR-10) apply to the portable core only.

**Provider conformance test suite** (runs in CI against recorded fixtures, and weekly against live APIs in staging, for every adapter):

| Test | Expected behaviour |
|---|---|
| Streaming | Token events, final message and usage arrive in the gateway's neutral format; abort stops billing |
| Tool-call round trip | Tool request → tool result → final answer, including multiple tools in one turn |
| Structured output | Schema-valid JSON for the contract schemas; one repair attempt on failure; refusal mapped to a typed error |
| Error mapping | 429, 5xx, overload, timeout and context-length errors mapped to the gateway's error classes (Component §7) |
| Usage and cost | Input, cached and output tokens reported and costed correctly |
| Stop reasons | `max_tokens`, refusal and tool-use stop reasons handled |
| Data-class guard | A request above the route's `max_data_class` never reaches the adapter |
| Quality parity | The route's eval suite scores the fallback at ≥ 90 % of the primary (QE §5.4) |

## 8. Integration security summary

| Threat | Control |
|---|---|
| Credential leakage to the LLM | Credentials injected by the connector at execution time only; never in prompts, logs or tool results |
| Over-privileged tokens | GitHub App per-repo permissions; OAuth minimal scopes; separate connections per project |
| SSRF via web.fetch / MCP | JARVIS fetch connector: URL validation, private/metadata IP blocking, checked-IP connection (DNS rebinding), re-checked redirects, size limits (§4.4); MCP sidecars egress-limited |
| Data exfiltration via provider-hosted search/fetch | Disabled when Confidential data is in context; fetch only user-supplied or search-result URLs; domain blocklist (§4.4) |
| OAuth token theft or misuse | Envelope encryption with encryption context, per-user isolation, memory-only access tokens, revocation on disconnect (§4.3.1) |
| Webhook spoofing | HMAC verification, timestamp tolerance 5 min, replay cache (delivery ID) |
| Injection via external content | Untrusted wrapping, plan-then-execute, approvals for writes (Security §8) |
| Supply chain (MCP servers, SDKs) | Pinned versions/digests, Dependabot/Renovate, SBOM, review before upgrade |
| Rate-limit bans | Client-side rate limiting below provider limits; backoff |

## 9. Integration dependencies

| Integration | Needed by phase | Prerequisites |
|---|---|---|
| Model providers | Phase 1–2 | Provider accounts, API keys in SSM, provider terms review (S-05); data decision made (OQ-05: up to Confidential, Anthropic + OpenAI) |
| Jira | Phase 2 (read-only, vertical slice); Phase 4 (writes) | Bot account API token (read) for Phase 2; Atlassian OAuth app and approval workflow (JARVIS-40) before writes |
| GitHub | Phase 4 | GitHub App created in `OnlyAiOne` org; repo selection |
| Google Workspace | Phase 5 | OAuth consent screen (internal app); `oauth_credential` table and credential broker (§4.3.1) |
| Seller Central | Phase 5 | SP-API developer registration |
| Cow Bank app DB | Phase 5 | Read-only DB user + reporting views on the Cow Bank app; network path |
| Azure Speech | Phase 5 | Azure key in SSM |
| MCP | Phase 4 | Tool Gateway + registry (JARVIS-34) |
| n8n | Not in R1; revisit Phase 5 (OQ-09) | Signed webhooks; internal automations only |
| Web search | Phase 3 | Anthropic built-in web search tool enabled for the API key (OQ-13) |
