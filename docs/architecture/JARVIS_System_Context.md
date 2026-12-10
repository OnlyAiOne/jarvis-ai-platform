# JARVIS – System Context

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.5 – Round 3 review remediation (R3-09); 0.4 – Round 2 review remediation (R2-04, R2-10; queue role in TB-3 → TB-5); Round 1: F-04 trust boundary |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply |
| Jira | JARVIS-12 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |

## 1. Purpose

This document defines the boundary of JARVIS: who uses it, which external systems it depends on, and where the trust boundaries are. Every later security and integration decision follows from this boundary.

## 2. Enterprise system context diagram

```mermaid
flowchart TB
    subgraph People["People"]
        PO["Product Owner<br/>owner + approver"]
        STAFF["Cow Bank / OnlyAI staff<br/>members"]
        FRIENDS["Invited viewers<br/>read-only, future"]
        OPS["Platform operator<br/>same person as PO in MVP"]
    end

    JARVIS["JARVIS AI Platform<br/>web app + API + agents"]

    subgraph AIProviders["AI model providers"]
        ANT["Anthropic API<br/>Claude"]
        OAI["OpenAI API"]
        BED["Amazon Bedrock<br/>optional"]
        OLL["Ollama / vLLM<br/>self-hosted, dev"]
    end

    subgraph Work["Work and engineering systems"]
        JIRA["Jira Cloud<br/>ccbchennai.atlassian.net"]
        GH["GitHub<br/>OnlyAiOne org"]
        MCPS["MCP servers<br/>allowlisted"]
    end

    subgraph Business["Business systems - confirmed, read-only"]
        GWS["Google Workspace<br/>Calendar, Gmail, Sheets, Drive"]
        AMZ["Amazon Seller Central<br/>OnlyAI"]
        CB["Cow Bank app database<br/>reporting views"]
    end

    subgraph Automation["Automation"]
        N8N["n8n<br/>internal automations"]
    end

    subgraph Knowledge["External knowledge"]
        WEB["Web search + fetch APIs"]
    end

    subgraph Platform["AWS platform services"]
        COG["Cognito - identity"]
        SES["SES - email notifications"]
        CW["CloudWatch - monitoring"]
    end

    PO -->|"chat, approve, administer"| JARVIS
    STAFF -->|"chat within assigned projects"| JARVIS
    FRIENDS -.->|"future"| JARVIS
    OPS -->|"deploy, monitor"| Platform

    JARVIS -->|"prompts, no secrets"| AIProviders
    JARVIS -->|"read issues, create/update with approval"| JIRA
    JARVIS -->|"read repos, PRs, CI; comments with approval"| GH
    JARVIS -->|"tool calls via gateway"| MCPS
    JARVIS -->|"read-only: calendar, mail, sheets, drive"| GWS
    JARVIS -->|"read reports"| AMZ
    JARVIS -->|"read operational data"| CB
    JARVIS -->|"signed webhooks"| N8N
    N8N -->|"callbacks"| JARVIS
    JARVIS -->|"search, fetch"| WEB
    JARVIS --> COG
    JARVIS --> SES
    JARVIS --> CW
```

**Explanation.** JARVIS is one system with three groups of people around it. The Product Owner owns the platform and approves sensitive actions. Staff use the projects they are assigned to. Invited viewers are a possible future group (see OQ-03). JARVIS depends on model providers for reasoning, on work systems (Jira, GitHub, MCP) and business systems (Google Workspace, Amazon Seller Central, Cow Bank records) for data and actions, and on AWS services for identity, email and monitoring. The PO confirmed the business systems on 2026-12-09 (OQ-08). All are read-only in Release 1. n8n is shown as a *peer* system that JARVIS calls through signed webhooks. It is not an internal component (ADR-007).

## 3. Actors

| Actor | Description | Typical goals | Trust level |
|---|---|---|---|
| Product Owner (PO) | Owner of JARVIS, Cow Bank, OnlyAI | Briefings, decisions, approvals, configuration | Highest; holds `platform_admin` + `approver` |
| Staff member | Cow Bank / OnlyAI team member | Project Q&A, reports, drafts | Member of specific projects only |
| Invited viewer (future, not in R1 per OQ-03) | Friend/partner of Cow Bank (see Cow Bank purpose) | View summaries | Read-only, specific project |
| Platform operator | Runs AWS, CI/CD | Deploy, monitor, restore | Separate AWS IAM identity; no app-data access by default |
| AI agent (non-human) | Executive, IT/QE, BizOps, Research | Perform delegated work | **Untrusted by default**; acts only through gateways with scoped permissions |
| Scheduler (non-human) | pg-boss cron | Trigger briefings, syncs | Runs as the owning user's delegated identity, same limits |

## 4. External systems

| System | Direction | Data exchanged | Auth method | Classification of data sent | Criticality |
|---|---|---|---|---|---|
| Anthropic API | Out | Prompts, context chunks, tool schemas | API key (SSM) | Up to *Confidential* (OQ-05) | High |
| OpenAI API | Out | Prompts / embeddings | API key | Up to *Confidential* (OQ-05) | Medium (fallback) |
| Amazon Bedrock | Out (in-VPC endpoint) | Prompts | IAM role | Not used in Release 1 (Restricted data is redacted, OQ-05) | Optional, future |
| Jira Cloud | Out/In | Issues, comments, sprints | OAuth 2.0 (3LO) or scoped API token | Internal | High for IT/QE |
| GitHub | Out/In (webhooks) | Repos, PRs, Actions runs | GitHub App (fine-grained, per-repo) | Internal/Confidential | High for IT/QE |
| MCP servers | Out | Tool calls | Per-server credentials | Depends on server | Medium |
| Google Workspace | Out | Calendar events, emails (read), Sheets | OAuth 2.0, minimal scopes | Confidential | High for Executive |
| Amazon Seller Central | Out | Sales/inventory reports | SP-API (LWA OAuth) | Confidential | Medium |
| Cow Bank app database | Out (read) | Reporting views (cows, sponsors, finances) | Read-only DB user | Confidential | Medium |
| Azure AI Speech | Out | Voice audio → text. **Planned; disabled for Release 1** pending OQ-25 and V-14. Raw audio is not sanitised | API key (SSM) | Confidential (spoken content) | Low |
| n8n | Out/In | Workflow triggers & results | HMAC-signed webhooks | Internal | Low |
| Web search/fetch | Out | Queries, URLs | API key | Public (queries must not contain Restricted data) | Medium |
| Cognito | In/Out | Identity tokens | OIDC | – | Critical |
| SES | Out | Notification emails | IAM | Internal | Low |

## 5. Trust boundaries

```mermaid
flowchart LR
    subgraph TB1["TB-1 Internet / user device"]
        U["Browser"]
    end
    subgraph TB2["TB-2 AWS edge"]
        E["CloudFront<br/>+ WAF: target production;<br/>lean pilot pending OQ-19"]
    end
    subgraph TB3["TB-3 JARVIS application VPC"]
        A["API / Worker"]
        subgraph TB4["TB-4 Agent sandbox - logical"]
            AG["Agents + LLM output"]
        end
        G["Tool Gateway / Model Gateway"]
    end
    subgraph TB5["TB-5 Data tier"]
        D[("PostgreSQL / S3")]
    end
    subgraph TB6["TB-6 Third parties"]
        X["LLM providers, Jira, GitHub, MCP, Google"]
    end
    U --> E --> A
    A --> AG
    AG -->|"requests only"| G
    G --> X
    A --> D
    G --> D
```

| Boundary | Rule |
|---|---|
| TB-1 → TB-2 | TLS only. **Target production:** WAF managed rules and rate-based rules. **Lean pilot:** WAF only if the PO approves PC-01 (OQ-19); otherwise invitation-only access, geo-restriction and application rate limits (Security §10.2) |
| TB-2 → TB-3 | Only `/api/*` reaches the **internal** ALB, through a CloudFront VPC origin (no direct internet path, Security §10.1); JWT validation on every request |
| TB-3 → TB-4 | **Agent output is untrusted.** Agents hold no credentials and no DB handle. They produce *requests* (tool calls) that the gateway checks |
| TB-4 → Gateways | Every tool call is checked against: agent allowlist, user permission, project scope, risk tier, approval state, rate limit |
| TB-3 → TB-5 | Business data via the app role under RLS; the job queue via a separate queue role with no access to business tables (Data §8.5); S3 via task role restricted to prefixes |
| Gateways → TB-6 | Credentials injected by the gateway at call time; egress allowlist; responses are tagged *untrusted content* before they return to an agent |

## 6. Stakeholders and concerns

| Stakeholder | Main concerns | Addressed in |
|---|---|---|
| Product Owner | Value, cost, control, safety of actions | SAD, Roadmap, Security §9, Deployment §8 |
| ChatGPT (reviewer) | Consistency, completeness, testability | All docs; QE Strategy; Self-review in Open Questions §5 |
| Staff users | Ease of use, correct answers, privacy | Component §4, Data §6, Security §3 |
| Cow Bank friends/investors (future) | Transparency, data privacy | OQ-03, Security §3 |
| Future customers (commercial) | Isolation, compliance, SLA | SAD §12, ADR-014 |

## 7. Context-level assumptions

- A-01: Jira site `ccbchennai.atlassian.net` and GitHub org `OnlyAiOne` are the initial integration targets.
- A-02: All users are known people invited by the PO; there is no public sign-up in Release 1.
- A-03: Business data for Cow Bank and OnlyAI lives in Google Workspace, Amazon Seller Central and the Cow Bank app database (**confirmed by PO**, OQ-08).
- A-04: English is the primary language. Tamil support for voice/text is desirable (OQ-12).
