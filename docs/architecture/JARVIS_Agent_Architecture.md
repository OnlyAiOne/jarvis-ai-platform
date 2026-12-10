# JARVIS – Agent Architecture

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.4 – Round 2 review remediation (R2-04: Gmail write tools gated by OQ-23); Round 1: F-03, F-07, F-08, F-13 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply |
| Jira | JARVIS-14, JARVIS-21…28 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Design goals

1. **One front door, many specialists.** The user talks to "JARVIS". A supervisor decides which specialist does the work.
2. **Agents are untrusted workers.** An agent can *propose* actions. Only the Tool Gateway can *perform* them.
3. **Deterministic where possible, agentic where useful.** Fixed graphs for known workflows (daily briefing, Jira report). Bounded tool-use loops for open questions.
4. **Framework-replaceable.** All agent logic depends on our `AgentRuntime` port. LangGraph.js is the first adapter (ADR-003).
5. **Observable and testable.** Every node, model call and tool call is a span and a database row. Agents can run against a fake model for deterministic tests.

## 2. AI agent orchestration architecture

```mermaid
flowchart TB
    IN["Normalized request<br/>user, project, message, attachments"] --> SUP

    subgraph SUP["Supervisor graph - LangGraph.js"]
        direction TB
        N1["intake<br/>load context, guard input"] --> N2["classify<br/>intent + complexity + risk hint<br/>small model"]
        N2 --> N3{"route"}
        N3 -->|"direct"| N4["single-agent call"]
        N3 -->|"multi-step"| N5["planner<br/>structured plan JSON"]
        N5 --> N6["executor loop<br/>one step at a time"]
        N6 --> N7{"more steps?"}
        N7 -->|"yes"| N6
        N7 -->|"no"| N8["synthesizer<br/>merge results + citations"]
        N4 --> N8
        N8 --> N9["output guard"]
        N9 --> OUT["Response + artifacts"]
    end

    subgraph SPEC["Specialist agent sub-graphs"]
        EX["Executive"]
        QE["IT and QE"]
        BO["Business Ops"]
        RS["Research"]
    end

    N4 --> SPEC
    N6 --> SPEC

    subgraph SHARED["Shared services - via ports only"]
        MG["Model Gateway"]
        TG["Tool Gateway"]
        RET["Retrieval + Memory<br/>read-only, scoped"]
        CKP[("Checkpoint store<br/>PostgreSQL")]
    end

    SPEC --> MG
    SPEC --> TG
    SPEC --> RET
    SUP --> CKP
    TG -.->|"interrupt: approval needed"| SUP
```

**Explanation.** The **Supervisor** is a LangGraph state machine. `intake` loads the conversation summary, project memory and user preferences, and runs input guards. `classify` uses a small, cheap model with structured output to label intent (which agents), complexity (direct or multi-step) and a risk hint. Simple requests go straight to one specialist. Complex ones go to the **planner**. The planner emits a typed plan (list of steps, each with an agent, a goal, inputs and expected outputs). The **executor** runs one step at a time, so the state is checkpointed at every step boundary (the exact guarantees and their limits are in §2.2). The **synthesizer** merges step outputs into one answer with citations, and the **output guard** checks it before it reaches the user. If the Tool Gateway needs a human approval, it raises a LangGraph **interrupt**. The run is checkpointed and paused, and it resumes when the decision arrives (see [Security §9](JARVIS_Security_Architecture.md#9-human-approval-workflow)).

### 2.1 Why a supervisor + specialists, not a free-form "crew"

| Option | Verdict |
|---|---|
| Free conversation between agents (CrewAI-style role-play) | Hard to bound cost and to test; agents can talk each other into unsafe actions |
| Single mega-agent with all tools | Large prompts and tool lists hurt accuracy; violates least privilege |
| **Supervisor + specialist sub-graphs (chosen)** | Each agent has a small tool allowlist and its own prompt; the supervisor controls the flow; works with checkpoints and interrupts |

Specialists **do not call each other directly**. Collaboration happens only through the plan and shared run state. This keeps the call graph acyclic and auditable.

### 2.2 Checkpoint durability and recovery conditions (F-07)

LangGraph.js remains the approved orchestration framework (ADR-003). Its checkpoints are **not** an exactly-once guarantee for external actions. The following conditions are therefore part of the design and are checked in Phase 2 and Phase 4.

**What a checkpoint does and does not guarantee.** LangGraph saves a checkpoint at the end of each *super-step* (a set of nodes that run together). With synchronous durability, that checkpoint is written before the next super-step starts. It does **not** save anything while a node is still running. If the process dies inside a node, the node runs again from its start after recovery. In a super-step with parallel nodes, nodes that had finished may already be saved as pending writes, but nodes that were still running are executed again. In asynchronous durability mode, the most recent checkpoint can be lost. **Exactly-once external effects therefore come from the Tool Gateway's idempotency and reconciliation design (Component §7), not from the checkpointer.**

| # | Condition | Design |
|---|---|---|
| C1 | Durable checkpointer | PostgreSQL checkpointer (`@langchain/langgraph-checkpoint-postgres`, `lg` schema, RLS per Data §8.3). Synchronous durability for every graph that contains a side-effect node. *Validation V-01: confirm the durability options and their behaviour in the pinned LangGraph.js version* |
| C2 | Stable identifiers | `thread_id = runId` (UUIDv7), created and stored in `agent_run` **before** the graph starts; fixed checkpoint namespaces per specialist sub-graph; `graph_version` stored on the run |
| C3 | Explicit checkpoint boundaries | Reasoning nodes and side-effect nodes are separate. **One external side effect per node.** The approval `interrupt()` sits in its own node with **no side effects before it**, because on resume the interrupted node is executed again from its start |
| C4 | Idempotent side effects | The Tool Gateway writes the `tool_call` row (status `executing`, idempotency key `runId:stepId:toolCallIndex`) before calling the connector. Unknown outcomes become `needs_reconciliation`; the connector reads the external state before any retry |
| C5 | One runner per run | pg-boss `singletonKey = runId` plus a PostgreSQL advisory lock on the run while it executes. A second resume (for example two approval clicks) waits or exits |
| C6 | Recovery and restart | A heartbeat on running runs; runs with a stale heartbeat (> 2 min) are re-queued and resume from the latest checkpoint. A run is resumed only by code with the same `graph_version`; otherwise it is migrated explicitly or ended as `failed` with a message to the user |
| C7 | Resume only through the approval service | `Command({ resume })` is issued only by the approval service after a decision, never by the agent or the client |
| C8 | Tests | Crash/restart and approval-interrupt tests in [QE §9](JARVIS_Quality_Engineering_Strategy.md#9-reliability-testing): kill at each node boundary, kill during a connector call, kill between connector success and the status update, duplicate job delivery, double resume, resume after 24 h, resume after a deploy, database failover during a checkpoint write |

```mermaid
flowchart LR
    A["Approval node<br/>no side effects before interrupt"] -->|"interrupt, checkpoint saved"| P["Run paused"]
    P -->|"approval service resumes"| A2["Approval node re-runs<br/>reads decision"]
    A2 --> E["Execute node<br/>one side effect"]
    E --> T["tool_call row = executing<br/>idempotency key stored first"]
    T --> C["Connector call"]
    C -->|"success"| D["tool_call = succeeded<br/>checkpoint saved"]
    C -->|"crash / unknown"| R["On recovery: needs_reconciliation<br/>read external state"]
    R -->|"already done"| D
    R -->|"not done"| C
```

## 3. Agent responsibilities

| Agent | Responsibilities | Allowed tools (initial) | Max risk tier without approval | Default model tier | Jira |
|---|---|---|---|---|---|
| **Supervisor** | Classify, plan, route, synthesise | none (no external tools) | – | small (classify), mid (plan/synthesise) | JARVIS-22, 23 |
| **Executive** | Daily briefing; task & follow-up management; meeting prep; decision memos (options, pros/cons, recommendation) | `tasks.*`, `calendar.read`, `mail.read`, `mail.draft`, `mail.create_gmail_draft` (R3, **only if the PO approves OQ-23**), `jira.search`, `github.read_pr`, `memory.recall`, `notify.self` | R2 (internal writes: tasks, drafts) | mid | JARVIS-25 |
| **IT & QE** | Repo analysis; Jira monitoring; test strategy & case generation; framework review; defect analysis; QE metrics | `github.read_repo`, `github.read_pr`, `github.read_actions`, `github.comment` (R3), `jira.search`, `jira.read`, `jira.create_issue` (R3), `jira.comment` (R3), `docs.search`, `code.static_analysis` (sandboxed, read-only) | R1 | mid; top for deep reviews | JARVIS-26 |
| **Business Ops** | Cow Bank & OnlyAI reports; financial analysis (read-only); marketing drafts; customer-workflow drafts | `sheets.read`, `drive.read`, `sellercentral.read_reports`, `cowbank.query_view`, `docs.search`, `analytics.compute` (sandboxed), `mail.draft` (`n8n.trigger` R3 only if n8n is approved later, OQ-09) | R2 | mid | JARVIS-27 |
| **Research** | Web & document research; market/tech research; knowledge curation; reports with sources | `web.search`, `web.fetch`, `docs.search`, `kb.add_note` (R2) | R2 | mid; top for long reports | JARVIS-28 |

The complete per-tool classification is in §7.4. "Max risk tier without approval" assumes an untainted run; in tainted runs R2 writes need user confirmation (Security §9.4).

**Explicitly prohibited for all agents:** money movement, purchases, trades, deleting external data, changing permissions or security settings, merging PRs or deploying, sending messages without approval, and accessing projects the requesting user cannot access.

## 4. Agent request and response contracts

All contracts are zod schemas in `packages/contracts` and are versioned (`contractVersion`).

### 4.1 Normalized request (into the supervisor) – JARVIS-21

```ts
interface AgentRequest {
  contractVersion: "1.0";
  requestId: string;            // ULID
  runId: string;
  tenantId: string;
  projectId: string;            // scope for memory, RAG, tools
  principal: { userId: string; roles: string[]; delegated: boolean }; // delegated=true for scheduled jobs
  conversationId: string;
  input: {
    text: string;
    attachments: Array<{ documentId: string; mimeType: string }>;
    locale: string;             // "en-IN", "ta-IN"
  };
  context: {
    conversationSummary?: string;
    recentMessages: Array<{ role: "user" | "assistant"; content: string }>; // trimmed to budget
  };
  constraints: {
    allowActions: boolean;      // user can disable all writes
    maxCostUsd: number;         // per-run budget
    deadlineMs: number;
    dataClassificationCeiling: "public" | "internal" | "confidential" | "restricted";
  };
  traceparent: string;
}
```

### 4.2 Plan (planner output, structured output)

```ts
interface Plan {
  goal: string;
  steps: Array<{
    stepId: string;
    agent: "executive" | "itqe" | "bizops" | "research";
    objective: string;
    inputs: Record<string, unknown>;  // may reference earlier step outputs: "$steps.s1.output.issues"
    expectedOutput: string;           // description used by the synthesizer
    mayRequireApproval: boolean;
  }>;
  assumptions: string[];
}
```

### 4.3 Specialist task and result

```ts
interface AgentTask {
  taskId: string; runId: string; stepId: string;
  agent: AgentKey; agentVersion: string;   // pinned prompt + tool-set version
  objective: string; inputs: Record<string, unknown>;
  scope: { tenantId: string; projectId: string; userId: string };
  budgets: { maxModelCalls: number; maxToolCalls: number; maxCostUsd: number; deadlineMs: number };
}

interface AgentResult {
  taskId: string;
  status: "completed" | "partial" | "failed" | "awaiting_approval";
  output: {
    summary: string;                 // markdown
    data?: Record<string, unknown>;  // typed per agent capability
    artifacts?: Array<{ kind: "report" | "test_cases" | "draft_email" | "plan"; documentId: string }>;
  };
  citations: Array<{ sourceType: "document" | "web" | "jira" | "github"; ref: string; quote?: string }>;
  toolCalls: string[];               // tool_call ids
  confidence: "low" | "medium" | "high";
  usage: { inputTokens: number; outputTokens: number; costUsd: number };
  errors?: Array<{ code: string; message: string; retryable: boolean }>;
}
```

### 4.4 Final response (to the user)

```ts
interface AgentResponse {
  runId: string;
  status: "completed" | "partial" | "failed" | "awaiting_approval" | "cancelled";
  message: string;                    // markdown, sanitized
  citations: Citation[];
  pendingApprovals: Array<{ approvalId: string; summary: string; riskTier: "R3" | "R4" }>;
  artifacts: ArtifactRef[];
  usage: { costUsd: number; models: string[] };
}
```

## 5. Agent definition and versioning

Agents are **data, not code-only**. An `agent_version` row pins:

| Field | Example |
|---|---|
| `agent_key` | `itqe` |
| `version` | `2026.12.1` |
| `system_prompt_template_id` | `prompt_itqe_v7` (stored and reviewed like code) |
| `tool_allowlist` | `["github.read_repo", "jira.search", …]` |
| `model_route` | `route.mid.default` |
| `max_steps`, `max_cost_usd` | `12`, `0.50` |
| `output_schema` | JSON Schema for `AgentResult.output.data` |
| `eval_suite_id` | promptfoo suite that must pass before this version is activated |

Changing a prompt creates a new version. Activation requires a green eval run (QE gate). Rollback means re-activating the previous version.

## 6. Agent communication and execution sequence

```mermaid
sequenceDiagram
    autonumber
    participant SUP as Supervisor
    participant PL as Planner
    participant QE as IT/QE agent
    participant MG as Model Gateway
    participant TG as Tool Gateway
    participant POL as Policy
    participant APR as Approval
    participant J as Jira connector
    participant CK as Checkpoint store

    SUP->>MG: classify(request) [small model, structured output]
    MG-->>SUP: {agents:[itqe], complexity: multi_step}
    SUP->>PL: plan(request)
    PL->>MG: generate plan [mid model]
    MG-->>PL: Plan {s1: list bugs, s2: draft sprint plan, s3: create Jira tasks}
    PL-->>SUP: Plan
    SUP->>CK: checkpoint(after plan)

    SUP->>QE: AgentTask s1
    QE->>TG: jira.search(project=JARVIS, type=Bug)
    TG->>POL: evaluate(agent=itqe, tool=jira.search, R1)
    POL-->>TG: allow
    TG->>J: GET /search (credential injected)
    J-->>TG: issues
    TG-->>QE: result wrapped as UNTRUSTED content
    QE->>MG: analyse issues
    MG-->>QE: summary
    QE-->>SUP: AgentResult s1
    SUP->>CK: checkpoint(s1 done)

    SUP->>QE: AgentTask s3 (create issues)
    QE->>TG: jira.create_issue x3
    TG->>POL: evaluate(R3, external write)
    POL-->>TG: require_approval
    TG->>APR: create approval request (exact payload preview)
    TG-->>SUP: interrupt(awaiting_approval)
    SUP->>CK: checkpoint(paused)
    Note over SUP,APR: Run paused. User notified. No resources held.
    APR-->>SUP: resume(decision=approved, bindingHash)
    SUP->>QE: resume s3
    QE->>TG: jira.create_issue (same idempotency key)
    TG->>TG: verify binding hash + re-evaluate policy, scope, budget
    TG->>J: POST /issue
    J-->>TG: JARVIS-50..52
    TG-->>QE: created
    QE-->>SUP: AgentResult s3
    SUP->>MG: synthesise final answer
    SUP-->>SUP: output guard, persist, stream
```

**Explanation.** The sequence shows the three important guarantees:
1. **Checkpoint at every step boundary.** A crash or deploy repeats at most the node that was running; external effects are protected by idempotency keys and reconciliation (§2.2).
2. **Tool results are wrapped as untrusted content** before the agent sees them (prompt-injection defence, Security §8).
3. **What the human approved is exactly what gets executed.** The approval stores a binding hash over user, project, connector, action, target and arguments. At execution the gateway checks the hash and re-runs authorisation, policy, allowlist, scope, kill switch and budget checks (Security §9.3). The agent cannot change the payload after approval, and an approval can be used only once.

## 7. Tool invocation architecture

```mermaid
flowchart LR
    AG["Agent proposes tool call<br/>name + JSON args"] --> REG["0 Registry lookup<br/>unknown tool = deny"]
    REG --> V["1 Schema validation<br/>zod, strict"]
    V --> AL["2 Allowlist check<br/>agent_version.tool_allowlist"]
    AL --> PZ["3 Authorization + scope<br/>user can do this in project and target?"]
    PZ --> RT["4 Effective risk tier + policy<br/>max of tool tier, args, taint; data class, rate, budget"]
    RT --> D{"decision"}
    D -->|"deny"| DN["Return denial to agent<br/>audit"]
    D -->|"require approval"| AP["Approval workflow<br/>interrupt run"]
    D -->|"require user confirmation<br/>tainted R2"| UC["Inline user confirmation"]
    D -->|"allow"| CR["5 Credential broker<br/>inject short-lived credential"]
    AP -->|"approved"| RV["Revalidate at execution<br/>binding hash, authZ, policy, budget"]
    UC -->|"confirmed"| RV
    RV -->|"ok"| CR
    RV -->|"fails"| DN
    CR --> EX["6 Execute connector<br/>timeout, retry, idempotency key"]
    EX --> SAN["7 Sanitize + size-limit result<br/>wrap as UNTRUSTED"]
    SAN --> AU["8 Audit + metrics"]
    AU --> AG2["Result back to agent"]
```

### 7.1 Tool definition

```ts
interface ToolDefinition {
  name: string;                    // "jira.create_issue"
  version: string;
  description: string;             // shown to the model; reviewed text
  inputSchema: JSONSchema;         // strict, additionalProperties:false
  outputSchema: JSONSchema;
  riskTier: "R0" | "R1" | "R2" | "R3" | "R4";   // registered minimum; policy may only raise it
  sideEffects: "none" | "internal_write" | "external_write" | "external_irreversible";
  reversible: boolean;
  outputProvenance: "trusted" | "untrusted";      // untrusted output taints the run
  recipients: "none" | "self" | "tenant" | "external"; // who can see the effect
  executionScope: string;          // e.g. "project.linkedJiraProjects", "user.ownMailbox"
  taintedPolicy: "allow" | "confirm" | "approval" | "deny";
  dataClassOut: DataClass;         // highest class this tool can return
  egress: string[];                // allowed hosts
  connector: string;               // "jira" | "github" | "mcp:<server>" | ...
  rateLimit: { perMinute: number; perDay: number };
  requiresStepUpAuth: boolean;     // true for R4
}
```

### 7.2 Risk tiers

| Tier | Meaning | Examples | Default policy |
|---|---|---|---|
| R0 | Internal read | `memory.recall`, `docs.search`, `tasks.list` | allow |
| R1 | External read | `jira.search`, `github.read_repo`, `web.fetch`, `calendar.read` | allow (rate-limited, egress allowlist); provider-hosted web search/fetch disabled when Confidential data is in context |
| R2 | Reversible write **inside JARVIS** | `tasks.create`, `mail.draft` (JARVIS draft), `kb.add_note` | allow + audit, visible to user; **user confirmation when the run is tainted** |
| R3 | External write, reversible | `jira.create_issue`, `jira.comment`, `github.comment_on_pr`, `mail.create_gmail_draft`, `n8n.trigger` | **require approval** (PO may whitelist specific low-risk patterns later) |
| R4 | External, irreversible or sensitive | `mail.send`, `social.post`, `customer.message`, bulk updates | **approval + step-up MFA**; never auto-approved |
| — | Prohibited | payments, trades, deletes in external systems, permission changes, deploy/merge | **deny**; not registered as tools |

### 7.3 MCP tools

MCP servers are connected through the `mcp-client` connector. MCP tools are **not** exposed to agents automatically. An admin imports a tool, reviews its description (descriptions are an injection vector), assigns a risk tier and an allowlist, and pins the server version. See [Integration §5](JARVIS_Integration_Architecture.md#5-mcp-architecture).

### 7.4 Tool risk catalogue (F-08)

**Default deny.** A tool that is not in this catalogue (the `tool_definition` registry) cannot be called. Unknown names, unreviewed MCP tools and tools whose definition changed are denied, audited and raise an alert. The effective tier is computed by the policy engine (Security §9.3) and can only be raised by arguments or taint, never lowered.

Legend: **Prov.** = provenance of the tool's output (**U** = untrusted, wrapped and taints the run; **T** = trusted, produced by JARVIS code or confirmed by the user). **Approval** column shows the control when the run is not tainted / tainted.

| Tool | Connector | Tier | Side effect | Reversible | Data class out | Recipient / target | Prov. | Approval (untainted / tainted) | Execution scope | Phase |
|---|---|---|---|---|---|---|---|---|---|---|
| `memory.recall` | memory | R0 | none | – | ≤ ceiling | – | T | none / none | project + user | 2 |
| `docs.search` | retrieval | R0 | none | – | ≤ ceiling | – | U | none / none | project | 3 |
| `tasks.list` | tasks | R0 | none | – | Internal | – | T | none / none | project | 5 |
| `analytics.compute` | sandbox (no network) | R0 | none | – | Confidential | – | T | none / none | project data passed in | 5 |
| `code.static_analysis` | sandbox (no network, no secrets) | R0 | none | – | Internal | – | U | none / none | linked repositories | 4 |
| `jira.search`, `jira.read` | jira | R1 | none | – | Internal | – | U | none / none | Jira projects linked to the JARVIS project | 2 (read-only slice) |
| `github.read_repo`, `github.read_pr`, `github.read_actions` | github | R1 | none | – | Internal | – | U | none / none | repositories in the GitHub App installation and linked to the project | 4 |
| `calendar.read` | google | R1 | none | – | Confidential | – | U | none / none | requesting user's own calendar | 5 |
| `mail.search`, `mail.read` | google | R1 | none | – | Confidential | – | U | none / none | requesting user's own mailbox | 5 |
| `sheets.read`, `drive.read` | google | R1 | none | – | Confidential | – | U | none / none | files/folders selected by the user | 5 |
| `sellercentral.read_reports` | sellercentral | R1 | none | – | Confidential | – | U | none / none | OnlyAI seller account, project ONLYAI | 5 |
| `cowbank.query_view` | cowbank-db | R1 | none | – | Confidential | – | U | none / none | reporting views, project COWBANK | 5 |
| `web.search` | provider-hosted (Anthropic) behind `web.*` | R1 | none (query leaves JARVIS) | – | Public | search provider | U | none / **disabled if Confidential data is in the step's context** | research steps | 3 |
| `web.fetch` | provider-hosted, or JARVIS fetch connector | R1 | none (URL leaves JARVIS) | – | Public | target host | U | none / **disabled if Confidential data is in context**; URL must come from the user or search results | research steps | 3 |
| `notify.self` | notifications | R2 | internal write | yes | Internal | requesting user only | T | none / none | user | 5 |
| `memory.propose` | memory | R2 | internal write | yes | ≤ ceiling | JARVIS | T | **user confirms** / **user confirms** | project + user | 2 |
| `tasks.create`, `tasks.update` | tasks | R2 | internal write | yes | Internal | JARVIS | T | none / **user confirms** | project | 5 |
| `kb.add_note` | documents | R2 | internal write | yes | ≤ ceiling | JARVIS | T | none / **user confirms** | project | 3 |
| `mail.draft` | internal drafts | R2 | internal write | yes | Confidential | JARVIS only | T | none / **user confirms** | user | 5 |
| `mail.create_gmail_draft` | google | R3 | **external write** (outside the read-only scope of OQ-08) | yes (draft can be deleted) | Confidential | user's own Gmail drafts | – | approval (self-approve allowed) | user | **Not registered unless the PO approves OQ-23** (Integration §4.3) |
| `jira.create_issue`, `jira.comment`, `jira.transition_issue`, `jira.link_issues` | jira | R3 | external write | yes (editable) | Internal | linked Jira projects | – | approval | linked Jira projects; > 10 items = bulk rule | 4 |
| `github.comment_on_pr`, `github.create_issue` | github | R3 | external write | yes (editable) | Internal | linked repositories | – | approval | linked repositories | 4 |
| `n8n.trigger` | n8n | R3 | external write | depends on workflow | Internal | allowlisted workflow URL | – | approval | not in Release 1 (OQ-09) | – |
| `mail.send` | google | R4 | sends to people | **no** | Confidential | recipients (outside tenant domains always R4) | – | approval + step-up MFA | user | **Not registered unless the PO approves OQ-23** |
| `customer.message`, `social.post` | – | R4 | reaches the public / customers | **no** | – | – | – | **not registered in Release 1** | – | – |
| Payments, trades, external deletes, permission changes, merge, deploy | – | Prohibited | – | – | – | – | – | **not registered; always denied** | – | – |
| Imported MCP tools | mcp-client | Assigned at review (default R3 until reviewed) | per review | per review | per review | per review | U | per assigned tier | per review | 4+ |

**Audit for all tool calls.** Every call, at every tier and including denials, creates a `tool_call` row and an `audit_event` with: tool name and version, effective tier, policy decision, taint flag, argument hash (no values), outcome, duration and trace ID. Approval-related events are added for R3/R4. R0 calls are audited with the same minimal fields, which is affordable at MVP volume.

## 8. Memory and context management (agent view)

The context window is managed by a **context builder** in every agent, which uses a token budget:

| Slot | Budget (share of model context used) | Source |
|---|---|---|
| System prompt + tool schemas | fixed, cached (prompt caching) | agent_version |
| Project memory (facts, preferences) | ≤ 10 % | `memory_item` scope=project/user |
| Conversation summary + last N turns | ≤ 20 % | conversation (rolling summary) |
| Retrieved knowledge (RAG) | ≤ 40 % | retrieval (top-k after rerank) |
| Step inputs / tool results | ≤ 25 % | run state |
| Reserve for output | rest | – |

Stable content goes first and volatile content last, to maximise prompt-cache hits (Anthropic prompt caching reads are much cheaper than fresh input). Long tool outputs are summarised before being placed in context. Details on memory types and RAG: [Data §4–§6](JARVIS_Data_Architecture.md).

## 9. Model routing per agent

| Route | Use | Primary (proposed) | Fallback | Notes |
|---|---|---|---|---|
| `route.small` | classification, guards, summaries, extraction | Claude Haiku 5.5 | OpenAI small model / Ollama (dev) | Very cheap; high volume |
| `route.mid.default` | specialist reasoning, planning, synthesis | Claude Sonnet 5.5 | OpenAI equivalent | Main workhorse |
| `route.top` | deep code/repo review, long research reports, hard decisions | Claude Opus 5.5 | Claude Sonnet 5.5 | Only when the planner flags "hard" or the user asks |
| `route.embed` | embeddings | see ADR-005 / OQ-06 | – | Model + dimension stored per chunk |
| `route.local` | dev, offline, restricted-data experiments | Ollama (open-weight model) | – | Not used in prod in R1 |

Model IDs and prices change. They are **configuration** (`model_route` table), not code. Exact choices are validated by the eval suite (QE §5). A route may only fall back to a model that supports every capability the route declares (for example strict structured output or server-side web search); see the capability matrix in [Integration §7.1](JARVIS_Integration_Architecture.md#71-provider-capability-matrix-and-conformance-f-13).

## 10. Agent safety controls (summary)

- Least-privilege tool allowlists per agent version; **default deny** for unregistered tools (§7.4).
- Effective risk tier computed by policy; agents cannot lower it. Taint tracking for untrusted content (Security §9.4).
- Approvals bound to user, scope, connector, action, target and payload; re-validated at execution; single-use (Security §9.3).
- Durable checkpoints with idempotent side effects (§2.2).
- Step, tool-call, time and cost budgets per task and run.
- Plan-then-execute: a plan is generated **before** untrusted content is read. Steps added later, after reading tool output, need re-validation by the supervisor (and approval if R3+).
- No agent can widen its own scope (`projectId` is fixed in `AgentTask.scope` and enforced by the gateway, not the prompt).
- Output guard: secret/PII leak detection, policy check, markdown sanitisation, link allowlist.
- Kill switch: admin can disable an agent, a tool or all external writes instantly (feature flag).
