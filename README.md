# JARVIS – Enterprise Personal AI Operating System

> **Status: Architecture approved with conditions by the Product Owner on 2026-12-10** ([Approval Record](docs/architecture/JARVIS_Architecture_Approval_Record.md)). No application code yet.
> Phase 1 starts after its prerequisites (provider terms review, remaining price checks, AWS accounts).

JARVIS is an AI operating system that works as a personal digital workforce. Users get one interface and work with several specialist AI agents through it:

| Agent | Scope |
|---|---|
| Executive | Daily briefings, tasks, meetings, decisions, follow-ups |
| IT & Quality Engineering | GitHub, Jira, test strategy, automation review, defects, QE metrics |
| Business Operations | Cow Bank and OnlyAI operations, reporting, finance, marketing |
| Research & Knowledge | Technology and market research, document analysis, knowledge base |

## Repository layout (prepared)

```
jarvis-ai-platform/
├── README.md                     ← this file
└── docs/
    └── architecture/             ← architecture set for review (12 documents)
```

The planned layout for the application (created only after approval) is in
[JARVIS_Component_Architecture.md §9](docs/architecture/JARVIS_Component_Architecture.md#9-planned-repository-structure-after-approval).

## Architecture documents

| # | Document | Purpose |
|---|---|---|
| 1 | [Solution Architecture Document](docs/architecture/JARVIS_Solution_Architecture_Document.md) | Entry point: vision, requirements, overall design, stack, costs, risks |
| 2 | [System Context](docs/architecture/JARVIS_System_Context.md) | Actors, external systems, trust boundaries |
| 3 | [Component Architecture](docs/architecture/JARVIS_Component_Architecture.md) | Modules, APIs, request flow, error handling |
| 4 | [Agent Architecture](docs/architecture/JARVIS_Agent_Architecture.md) | Orchestration, agent contracts, tool invocation |
| 5 | [Data Architecture](docs/architecture/JARVIS_Data_Architecture.md) | Entities, memory, RAG, retention |
| 6 | [Integration Architecture](docs/architecture/JARVIS_Integration_Architecture.md) | Jira, GitHub, MCP, n8n, model providers |
| 7 | [Security Architecture](docs/architecture/JARVIS_Security_Architecture.md) | AuthN/Z, encryption, audit, prompt injection, approvals |
| 8 | [Deployment Architecture](docs/architecture/JARVIS_Deployment_Architecture.md) | AWS, CI/CD, DR, cost model |
| 9 | [Quality Engineering Strategy](docs/architecture/JARVIS_Quality_Engineering_Strategy.md) | Testing, LLM evals, quality gates, metrics |
| 10 | [Architecture Decision Records](docs/architecture/JARVIS_Architecture_Decision_Records.md) | 18 ADRs: 6 approved 2026-12-09; ADR-016 approved and 9 accepted 2026-12-10; ADR-017, 018 PROPOSED / PENDING PO APPROVAL |
| 11 | [Implementation Roadmap](docs/architecture/JARVIS_Implementation_Roadmap.md) | Phases mapped to Jira JARVIS-1 … JARVIS-49 |
| 12 | [Open Questions & Assumptions](docs/architecture/JARVIS_Open_Questions_and_Assumptions.md) | PO decisions (OQ-01…16 answered 2026-12-09; OQ-17…26 open), risks, technical validation register V-01…V-14, self-review |
| 13 | [Remediation Traceability](docs/architecture/JARVIS_Architecture_Remediation_Traceability.md) | Round 1 review findings F-01…F-14 and gaps G-1…G-9 traced to changes (historical) |
| 14 | [Remediation Traceability – Round 3 pack](docs/architecture/JARVIS_Architecture_Remediation_Traceability_R3.md) | Every F-, G- and Round 2 R2-01…R2-11 item with evidence, status and validation |
| 15 | [Round 3 Review Summary](docs/architecture/JARVIS_Round3_Architecture_Review_Summary.md) | Changes, cost and QE corrections, pending PO decisions and validations, residual risks, consistency checks. **Not approved** |
| 16 | [Architecture Approval Record](docs/architecture/JARVIS_Architecture_Approval_Record.md) | PO approval with conditions (2026-12-10), decisions, pending items, conditions |

## Governance

- **Product Owner:** final decision-maker on every ADR and open question.
- **Independent reviewer:** ChatGPT (architecture advisor, Jira governance, QE review).
- **Jira:** project `JARVIS` (10 Epics, 39 Stories). These documents do not create Jira issues. Suggested additions are listed for the Jira governance lead to decide.
