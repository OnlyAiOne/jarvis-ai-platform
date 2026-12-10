# JARVIS – Integration Architecture

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-01, R3-09); 0.4 – Round 2 review remediation (R2-03, R2-04, R2-09); Round 1: F-08, F-13, F-14 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply |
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

**Approved scope.** The PO approved Google Workspace as a business data source **read-only** (OQ-08). The Round 1 documents listed Gmail draft composition as if it belonged to that scope. It does not: creating a draft in Gmail writes to the user's mailbox. Every Google operation is therefore classified below as read-only or write-capable. Write-capable operations outside the approved scope are **not registered** until the PO decides **OQ-23**.

| Operation (tool) | Read / write | Google OAuth scope it needs | Tier | Within the approved read-only scope (OQ-08)? | Release 1 status |
|---|---|---|---|---|---|
| `calendar.read` (list events) | Read | `calendar.events.readonly` | R1 | **Yes** | Planned for Phase 5 |
| `mail.search`, `mail.read` | Read | `gmail.readonly` | R1 | **Yes** | Planned for Phase 5 |
| `sheets.read`, `drive.read` (user-selected files and folders) | Read | `spreadsheets.readonly` and `drive.readonly` (see the least-privilege note below) | R1 | **Yes** | Planned for Phase 5 |
| `mail.draft`: draft **kept inside JARVIS**; the user copies or downloads it | No Google write | None | R2 (internal, reversible) | **Yes**: nothing is written to Google | Planned for Phase 5 |
| `mail.create_gmail_draft`: push a draft into the user's Gmail drafts folder | **Write** | `gmail.compose` | R3 | **No.** It expands the approved scope | **Not registered.** Needs PO decision OQ-23 |
| `mail.send` | **Write**: reaches other people | `gmail.send` or `gmail.compose` | R4 | **No** | **Not registered.** Needs PO decision OQ-23 |
| Calendar event create or update, Sheets or Drive write | Write | Write scopes | – | No | Not offered in Release 1 |

**Why `gmail.compose` matters.** Google's `gmail.compose` scope allows creating drafts **and sending mail**. If the PO approves draft creation in Gmail, the OAuth grant technically permits sending, even though JARVIS registers no send tool. The Tool Gateway is then the only control preventing a send. This is why OQ-23 treats draft creation and sending as one write-scope decision.

**If the PO approves OQ-23 (draft creation only):**

| Item | Design |
|---|---|
| OAuth | `gmail.compose`, requested **incrementally** only when the user first chooses "Save to Gmail drafts", with a consent text that says the permission also allows sending |
| Tool Gateway | `mail.create_gmail_draft` registered as R3: approval for every draft (the PO may self-approve, OQ-04); recipients and body shown in the preview; untrusted content highlighted; at most 1 draft per approval; rate limit 20 per user per day. `mail.send` stays unregistered unless the PO separately enables it |
| Audit events | `tool.requested`, `approval.requested`, `approval.decided`, `tool.executed` (Gmail draft ID, recipient domains only, `args_hash`), `tool.failed` |
| Kill switch | Disabling the tool, or revoking the incremental scope, stops further drafts |

**Least privilege for Drive and Sheets.** Two scope options exist. (a) `drive.readonly` + `spreadsheets.readonly`: read-only at the scope level, but they cover all of the user's files; the connector restricts calls in code to the file and folder IDs the user selected. (b) `drive.file` with the Google Picker: access only to files the user picks, but the scope itself is write-capable. **Recommendation: (a)**, because it keeps the OAuth grant read-only, as OQ-08 requires. (b) would need a PO decision, because the grant would be write-capable.

**Verification note.** Gmail and Drive read scopes are classed by Google as **restricted** scopes, and Calendar and Sheets read as **sensitive** (to be confirmed in V-12). What this means for the OAuth app type is in §4.3.2.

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
| Consent | OAuth 2.0 authorisation code flow with PKCE and a `state` value bound to the user's session. Google Cloud project configured as decided in OQ-24 (§4.3.2; recommended: Internal user type). Scopes are requested **incrementally** and only from the §4.3 table: Calendar read, Gmail read, Sheets/Drive read-only for selected files. `gmail.compose` is requested only if the PO approves OQ-23. Granted scopes are stored in `oauth_credential.scopes_granted` and shown to the user |
| Storage | Refresh token envelope-encrypted (KMS data key from the secrets CMK, encryption context `{tenant_id, user_id, connection_id}`) in `oauth_credential`; ciphertext only in the DB ([Data §10](JARVIS_Data_Architecture.md#10-per-user-oauth-credentials-f-14)). Recorded as ADR-018 (Proposed, OQ-22) because it clarifies the scope of ADR-010 |
| Use | The credential broker decrypts the refresh token, obtains an access token (≈ 1 h) and keeps it in memory only. Tokens are injected into the Google connector at call time. They never appear in prompts, tool results, logs, traces or error messages |
| Refresh and rotation | Refresh on demand when the access token expires. If Google returns a new refresh token, the stored ciphertext is replaced in the same transaction. `invalid_grant` → status `reauth_required`, the user is notified, and Google tools for that user are denied until reconnection. Unused credentials (no use for 90 days) prompt the user to confirm or disconnect |
| Isolation | One credential per user and connection. A Google tool call always uses the credential of the **requesting user** (for scheduled jobs: the user who owns the schedule, `delegated = true`). Credentials are never shared between users or projects; RLS allows only the owner to read the row |
| Disconnect and revocation | User "Disconnect": call Google's token revocation endpoint, delete the ciphertext, mark `revoked`. User offboarding and erasure revoke all of the user's credentials. Admin kill switch can revoke a connector for everyone. If revocation at Google fails, the ciphertext is still deleted and the failure is shown to the user so they can remove access in their Google account |
| Audit events | `oauth.connect_started`, `oauth.connected` (scopes), `oauth.scope_added`, `oauth.refresh_failed`, `oauth.reauth_required`, `oauth.disconnected`, `oauth.revoked` (actor and reason), `oauth.revocation_failed`. KMS decrypt calls are logged in CloudTrail. No token values are ever audited |
| Tests | Token redaction tests on logs and errors; cross-user access tests (user A's tool call must never use user B's credential); revoke-then-call test; `invalid_grant` handling. Full plan: V-12 in §4.3.2 |

#### 4.3.2 Google OAuth app configuration (R2-09)

The Round 1 text mixed up two different Google settings: the **user type** (Internal or External) and the **publishing status** (Testing or In production). They behave very differently. The descriptions below are Google's documented behaviour as understood at the time of writing. **V-12 confirms each point against Google's current documentation and a real test project before the PO decides OQ-24.**

| Configuration | Who can authorise | Verification | Refresh tokens | Fit for JARVIS |
|---|---|---|---|---|
| **A. Internal** user type | Only accounts in the **same Google Workspace or Cloud Identity organisation** that owns the Google Cloud project | No Google app verification needed | Normal lifetime (see the expiry causes below) | **Best fit**, if all users and the business mailboxes and files are in one Workspace organisation |
| **B. External, Testing** | Up to 100 listed test users, with any Google account | None; users see an "unverified app" screen | **Expire after 7 days** when the app requests more than basic scopes, so every user must reconnect weekly | **Not suitable for production.** Development and staging only |
| **C. External, In production, unverified** | Any Google account, with an "unverified app" warning and a lifetime cap of 100 users for sensitive and restricted scopes | None, but the warning stays | Normal lifetime | Possible for a very small group using personal Google accounts; the warning screen and Google's policy for restricted scopes must be checked in V-12 |
| **D. External, In production, verified** | Any Google account | Brand and scope verification. **Restricted scopes (Gmail, Drive read) also need an annual third-party security assessment, which costs money** | Normal lifetime | Disproportionate for Release 1 (PO + up to 10 staff, OQ-16) |

**User populations.** Release 1 serves the PO and up to 10 staff (OQ-16). The data JARVIS must read lives in the Google accounts used for OnlyAI and Cow Bank business (OQ-08). The architect does not know whether these are Google Workspace accounts in one organisation or personal `@gmail.com` accounts. **This decides the configuration and is PO decision OQ-24.**

**Recommendation (not approved).** **A (Internal)** if the business accounts are in one Workspace organisation. Otherwise **C** for the PO's own business account only during Release 1, with Gmail access postponed if V-12 shows that Google's policy does not allow it without verification. **B** is used only in development and staging.

**Consent-screen configuration.** App name "JARVIS (private)", support e-mail and developer contact set to the PO's business addresses, a privacy-policy page describing Data §7, and **only** the scopes in the §4.3 table, requested incrementally.

**Why a refresh token can stop working** (all handled by the `reauth_required` state in §4.3.1). Behaviour is confirmed in V-12.

| Cause | Handling |
|---|---|
| The user revokes access in their Google account | `invalid_grant` → `reauth_required`; the user is notified |
| The app is External and in **Testing** status (7-day expiry) | Not used in production (configuration B) |
| The token is unused for about 6 months | 90-day usage reminder in §4.3.1; reconnect if it expires |
| The user changes their password, for tokens that include Gmail scopes | `reauth_required` |
| The per-account limit of live refresh tokens for one client is exceeded | One credential per user and connection; the old token is revoked when a new one is stored |
| A Workspace admin restricts or removes access to the app | `reauth_required`; the admin is shown the reason |

**Token protection, rotation, revocation and deletion** are unchanged from §4.3.1 and Data §10: envelope encryption with an encryption context, a new refresh token replacing the old ciphertext in one transaction, revocation at Google on disconnect, deletion of the ciphertext on disconnect, offboarding or erasure, and an admin kill switch.

**Disconnection and reauthorisation.** Disconnect = revoke at Google, delete the ciphertext, mark `revoked`, deny Google tools for that user. Reauthorisation = the same consent flow with `access_type=offline` and `include_granted_scopes=true`; `prompt=consent` is used only when no refresh token was returned. Scopes the user did not grant again are removed from `scopes_granted`, and tools needing them are denied.

**V-12 test plan.**

| # | Step | Pass criterion |
|---|---|---|
| 1 | Create Google Cloud test projects for the candidate configurations (A, and B or C) | Consent screens show only the §4.3 scopes |
| 2 | Connect a test account; record `scopes_granted` | Only the requested scopes are granted; the refresh token is stored only as ciphertext |
| 3 | Configuration B: wait more than 7 days, then call a tool | `invalid_grant` → `reauth_required`; no tool call with a stale token |
| 4 | Revoke access in the Google account, then call a tool | `reauth_required` within one call; the user is notified |
| 5 | Disconnect in JARVIS | Revocation endpoint returns success; ciphertext deleted; the token no longer works at Google |
| 6 | Change the account password (Gmail scope present) | Token invalidated → `reauth_required` |
| 7 | Reconnect with incremental scope (if OQ-23 is approved: `gmail.compose`) | New scope recorded; old token replaced, not duplicated |
| 8 | Cross-user test: user A's tool call while only user B is connected | Denied; B's credential never used |
| 9 | Log, trace and error scan during steps 1–8 | No token values anywhere |
| 10 | Read Google's current documentation on user types, verification, restricted-scope rules and refresh-token expiry | Each point in this section confirmed or corrected; result recorded as evidence |

**Evidence:** test log, screenshots of the consent screens and Google settings, and the log-scan result, attached to the V-12 record (Open Questions §6).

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
| Google Sheets / Drive | Google connector (§4.3) | OAuth read-only scopes (`spreadsheets.readonly`, `drive.readonly`); calls limited in code to the files and folders the user selected |
| Amazon Seller Central (OnlyAI) | `sellercentral` connector | SP-API (Login with Amazon OAuth); orders, inventory and settlement **reports** only |
| Cow Bank app database | `cowbank-db` connector | Dedicated **read-only** PostgreSQL/MySQL user that can see only purpose-built **reporting views** (no raw PII columns unless needed). Reached over a private network path or a read-only reporting API. JARVIS never writes to it. If neither is possible, an interim scheduled export to Sheets is used (A-11) |
| Gmail / Calendar | Google connector (§4.3) | Read-only. Drafts stay inside JARVIS (`mail.draft`). Creating Gmail drafts or sending needs PO decision OQ-23 |

Numbers in reports are computed by code (SQL/sandboxed analytics), never by the LLM (risk R-07).

### 4.6 Speech (voice input)

**Status: **planned but disabled for Release 1** (feature flag off) pending the PO decision OQ-25 and validation V-14.** Speech-to-text runs behind the separate **speech transcription contract** `transcribe()`, which is not part of the text model contract and is not covered by text sanitisation (Data §2.2, item 5). **Decision (PO, OQ-12): Azure AI Speech** (the PO's existing account), English and Tamil, **voice input only**. Answers are shown as text, and spoken replies (TTS) are out of scope for Release 1. Because of the port, a self-hosted `whisper.cpp` (MIT) can be added later for privacy. The Azure key is stored in SSM like the other provider keys.

**Audio processing and transcript processing are separate (R2-03).** Security controls are in [Security §11.1](JARVIS_Security_Architecture.md#111-voice-input-privacy-r2-03). Raw audio reaches Azure **before** any transcript sanitisation. Voice stays disabled for Release 1 until the PO decides OQ-25 (Confidential audio to Azure) and V-14 has passed.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as jarvis-web
    participant A as API speech relay
    participant Z as Azure AI Speech
    participant C as Chat path - Data 2.1
    U->>W: Press and hold mic - consent already recorded
    W->>A: Audio stream over TLS (max 60 s)
    A->>A: Check consent, budget, rate limit, buffer in memory only
    A->>Z: Real-time recognition, logging off
    Z-->>A: Transcript
    A->>A: Discard audio buffer, redact group D values in transcript
    A-->>W: Transcript (not stored)
    W->>U: Transcript placed in the input box for review and editing
    U->>W: Press Send (or discard)
    W->>C: Text message - normal sanitisation, classification, storage
```

**Explanation.** The **audio** goes to Azure and nowhere else: JARVIS holds it only in memory while it is relayed and never stores it. The **transcript** is not stored or sent to an LLM when it returns. It is placed in the user's input box, where the user can correct it or remove anything sensitive. Only when the user presses Send does it enter the normal chat path, where it is sanitised, classified and stored like any typed message.

| Item | Design |
|---|---|
| Audio classification | Confidential by default; cannot be sanitised; sent only to the approved speech provider |
| Transcript classification | Ordinary user text: Data §2.1–§2.2 apply after the user sends it |
| Consent and disclosure | Per-user opt-in with a notice (Security §11.1); withdrawal turns the microphone button off |
| Provider retention and processing | Azure resource in an India region; audio and transcript logging off; no training with JARVIS data. Microsoft's retention terms for real-time recognition are confirmed in the terms review and **V-14**, not assumed here |
| Stored, transient or discarded | Audio: transient, discarded after the request. Transcript: discarded unless the user sends it |
| Encryption and access | TLS on every hop; key in SSM, readable only by the speech adapter; only the user's own session |
| Restricted data | Not supported in voice. Warned in the notice; group D values in the transcript are redacted and shown as redacted |
| Limits | Maximum 60 s per utterance; 30 utterances per user per hour; STT cost metered (`cost_kind = stt`) |
| Errors | Timeout (15 s), quota or provider error → the user sees "Voice is unavailable, please type". Any partial transcript is discarded. No silent retry with another provider |
| Fallback | **No automatic fallback** to another speech provider, because none is approved for Confidential audio. Typing is always available. A self-hosted `whisper.cpp` fallback would need a separate decision |
| Audit | `voice.consent_granted`, `voice.consent_withdrawn`, `voice.transcribed` (duration, language, outcome); never audio or text |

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
| Port | Two contracts. **Text model contract:** `ModelGateway.complete / stream / embed` with a provider-neutral message format (role, content parts, tools, structured-output schema); accepts only `SanitisedContent`. **Speech transcription contract:** `transcribe(RawAudio)`; raw audio, not sanitised, separate adapter and provider allowlist; disabled for Release 1 (OQ-25, V-14) |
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
| Over-privileged tokens | GitHub App per-repo permissions; Google read-only scopes only, with write scopes only after OQ-23 (§4.3); separate connections per project |
| SSRF via web.fetch / MCP | JARVIS fetch connector: URL validation, private/metadata IP blocking, checked-IP connection (DNS rebinding), re-checked redirects, size limits (§4.4); MCP sidecars egress-limited |
| Data exfiltration via provider-hosted search/fetch | Disabled when Confidential data is in context; fetch only user-supplied or search-result URLs; domain blocklist (§4.4) |
| OAuth token theft or misuse | Envelope encryption with encryption context, per-user isolation, memory-only access tokens, revocation on disconnect (§4.3.1) |
| Webhook spoofing | HMAC verification, timestamp tolerance 5 min, replay cache (delivery ID) |
| Injection via external content | Untrusted wrapping, plan-then-execute, approvals for writes (Security §8) |
| Supply chain (MCP servers, SDKs) | Pinned versions/digests, Dependabot/Renovate, SBOM, review before upgrade |
| Rate-limit bans | Client-side rate limiting below provider limits; backoff |
| Voice audio reaching the speech provider unsanitised | Per-user consent and disclosure, no storage, logging off at the provider, transcript reviewed by the user before sending (§4.6, Security §11.1) |

## 9. Integration dependencies

| Integration | Needed by phase | Prerequisites |
|---|---|---|
| Model providers | Phase 1–2 | Provider accounts, API keys in SSM, provider terms review (S-05); data decision made (OQ-05: up to Confidential, Anthropic + OpenAI) |
| Jira | Phase 2 (read-only, vertical slice); Phase 4 (writes) | Bot account API token (read) for Phase 2; Atlassian OAuth app and approval workflow (JARVIS-40) before writes |
| GitHub | Phase 4 | GitHub App created in `OnlyAiOne` org; repo selection |
| Google Workspace | Phase 5 | OAuth app configuration decided (OQ-24) and validated (V-12); `oauth_credential` table and credential broker (§4.3.1); write scopes only if OQ-23 is approved |
| Seller Central | Phase 5 | SP-API developer registration |
| Cow Bank app DB | Phase 5 | Read-only DB user + reporting views on the Cow Bank app; network path |
| Azure Speech | Phase 5 – **planned, disabled for Release 1** | Azure key in SSM; terms review and V-14 done; PO decision OQ-25 (Confidential audio to Azure). Until both, the `voice.enabled` flag stays off |
| MCP | Phase 4 | Tool Gateway + registry (JARVIS-34) |
| n8n | Not in R1; revisit Phase 5 (OQ-09) | Signed webhooks; internal automations only |
| Web search | Phase 3 | Anthropic built-in web search tool enabled for the API key (OQ-13) |
