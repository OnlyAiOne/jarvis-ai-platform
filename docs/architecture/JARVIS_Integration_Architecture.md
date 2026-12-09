# JARVIS – Integration Architecture

| Field | Value |
|---|---|
| Version | 0.1 – Draft for review |
| Status | Proposed |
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
    CGO -->|"OAuth 2.0, minimal scopes"| GWS["Google Calendar, Gmail, Sheets"]
    CMCP -->|"Streamable HTTP / stdio sidecar"| MCPS["Allowlisted MCP servers"]
    CN8 -->|"HMAC-signed webhook"| N8N["n8n"]
    CWEB -->|"API key"| SRCH["Search API"]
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
| Auth | OAuth 2.0 per user (Calendar read, Gmail read + draft compose, Sheets read). Refresh token encrypted in Secrets Manager / SSM SecureString |
| Operations | R1: `calendar.list_events`, `mail.search`, `mail.read`, `sheets.read_range`; R2: `mail.create_draft`; R4: `mail.send` (approval + step-up) |
| Note | Gmail restricted scopes require Google OAuth verification for external users. Internal-only use (≤ 100 test users) avoids the security assessment in R1 |

### 4.4 Web search and fetch (Research)

| Item | Design |
|---|---|
| Options | Provider-hosted search (e.g. Anthropic web search server tool) **or** a search API (Brave Search API, Tavily, SerpAPI, Parallel). Self-hosted SearXNG (AGPL-3.0, separate container) as a free alternative |
| Decision (PO, OQ-13) | Use the model provider's built-in web search/fetch (Anthropic) behind the `web.*` tool interface. Because of the interface, SearXNG or a search API can replace it later without changing agents |
| Fetch safety | URL allowlist/denylist, no private IP ranges (SSRF protection), max size, HTML → text, strip scripts, untrusted wrapping |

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
| Adapters | Vercel AI SDK (Apache-2.0) providers for Anthropic, OpenAI, Bedrock and Ollama. A provider-native SDK adapter (e.g. `@anthropic-ai/sdk`) is used where we need provider-specific features (prompt caching, refusal fallbacks, citations) |
| Routing | `model_route.chain` = ordered list of `{provider, model, maxDataClass, timeout}`; fallback on outage/refusal; per-route budgets |
| Caching | Provider prompt caching for stable prefixes; JARVIS response cache only for deterministic, non-personal calls (e.g. classification of identical text) |
| Data handling | Provider allowlist per data class; Anthropic `inference_geo` / regional endpoints where available; no-training settings verified per provider (OQ-05) |
| Metering | Every call writes a `model_call` + `usage_record` with input, cached and output tokens and cost; budget checked **before** the call |
| Alternative | LiteLLM proxy (MIT core) as a separate service if multiple apps share models later |

## 8. Integration security summary

| Threat | Control |
|---|---|
| Credential leakage to the LLM | Credentials injected by the connector at execution time only; never in prompts, logs or tool results |
| Over-privileged tokens | GitHub App per-repo permissions; OAuth minimal scopes; separate connections per project |
| SSRF via web.fetch / MCP | Egress allowlist, block RFC1918/link-local/metadata IPs, DNS-rebinding protection |
| Webhook spoofing | HMAC verification, timestamp tolerance 5 min, replay cache (delivery ID) |
| Injection via external content | Untrusted wrapping, plan-then-execute, approvals for writes (Security §8) |
| Supply chain (MCP servers, SDKs) | Pinned versions/digests, Dependabot/Renovate, SBOM, review before upgrade |
| Rate-limit bans | Client-side rate limiting below provider limits; backoff |

## 9. Integration dependencies

| Integration | Needed by phase | Prerequisites |
|---|---|---|
| Model providers | Phase 1–2 | Provider accounts, API keys in SSM, provider terms review (S-05); data decision made (OQ-05: up to Confidential, Anthropic + OpenAI) |
| Jira | Phase 4 | Atlassian OAuth app or bot account; approval workflow (JARVIS-40) |
| GitHub | Phase 4 | GitHub App created in `OnlyAiOne` org; repo selection |
| Google Workspace | Phase 5 | OAuth consent screen (internal app) |
| Seller Central | Phase 5 | SP-API developer registration |
| Cow Bank app DB | Phase 5 | Read-only DB user + reporting views on the Cow Bank app; network path |
| Azure Speech | Phase 5 | Azure key in SSM |
| MCP | Phase 4 | Tool Gateway + registry (JARVIS-34) |
| n8n | Not in R1; revisit Phase 5 (OQ-09) | Signed webhooks; internal automations only |
| Web search | Phase 3 | Anthropic built-in web search tool enabled for the API key (OQ-13) |
