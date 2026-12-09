# JARVIS – Quality Engineering Strategy

| Field | Value |
|---|---|
| Version | 0.1 – Draft for review |
| Status | Proposed |
| Jira | Epic JARVIS-9: JARVIS-42, JARVIS-43, JARVIS-44, JARVIS-45 |
| Parent | [Solution Architecture Document](JARVIS_Solution_Architecture_Document.md) |
| Reviewer | ChatGPT (QE reviewer) |

## 1. Quality goals

JARVIS mixes conventional software (API, UI, database) with **non-deterministic AI behaviour**. The strategy has two halves:

1. **Deterministic quality.** Classic test pyramid, contract tests, security and performance testing.
2. **AI quality.** Evaluation datasets, LLM-as-judge with human calibration, RAG metrics, safety/red-team suites, and regression tracking across model and prompt versions.

The top quality priority is **safety of actions** (no unapproved writes, no cross-project leakage). Answer quality comes second and cost third.

## 2. Test pyramid and scope

```mermaid
flowchart TB
    subgraph P["Test portfolio"]
        direction TB
        L1["Production monitoring<br/>canaries, online evals, user feedback"]
        L2["Non-functional<br/>performance k6, security ZAP, resilience, DR drill"]
        L3["E2E UI - Playwright<br/>critical journeys only"]
        L4["AI evaluations<br/>agent behaviour, routing, RAG, red-team"]
        L5["API + contract tests<br/>OpenAPI, connector contracts"]
        L6["Integration tests<br/>Testcontainers Postgres+pgvector, LocalStack"]
        L7["Unit tests - Vitest<br/>domain, policy, guards, parsers"]
    end
    L1 --- L2 --- L3 --- L4 --- L5 --- L6 --- L7
```

**Explanation.** Most tests are fast unit and integration tests. AI evaluations get their own layer because they need datasets and scoring, not assertions. E2E UI tests are kept to critical journeys. Production monitoring closes the loop by feeding real failures back into the eval datasets.

| Layer | Tool (licence) | Runs | Owner |
|---|---|---|---|
| Unit | Vitest (MIT) | every PR | dev |
| Integration | Vitest + Testcontainers (MIT) | every PR | dev |
| API / contract | Vitest + supertest; OpenAPI schema validation; Pact (MIT) optional for connector contracts | every PR | dev/QE |
| UI E2E | Playwright (Apache-2.0) + axe-core (MPL-2.0) | staging deploy; nightly | QE |
| Agent / LLM evals | promptfoo (MIT); Ragas (Apache-2.0, optional Python sidecar) | PR smoke; staging full; nightly | QE/AI |
| Security | gitleaks, Semgrep CE, Trivy, OWASP ZAP, promptfoo red-team, (garak optional) | PR + staging + pre-release | QE/Sec |
| Performance | k6 (AGPL, internal tool use) | staging weekly + pre-release | QE |
| Reliability | fault injection (Toxiproxy, MIT), ECS task kill, provider-outage simulation | pre-release | QE |

## 3. Unit, API and UI testing (JARVIS-42, JARVIS-43)

### 3.1 Unit testing

- Focus: policy decisions (risk tiers, allowlists), approval state machine, payload hashing, context builder budgets, chunker, RRF fusion, cost calculations, guards, zod schemas.
- **Deterministic model fake**: `FakeModelProvider` returns scripted outputs (including tool calls and malformed JSON), so orchestration logic is tested without network or cost.
- Property-based tests (fast-check, MIT) for the policy engine: *for all* agent/tool/user combinations, the effective permission ⊆ user permission.
- Coverage target: **≥ 80 % lines / ≥ 75 % branches** on `modules/*/domain` and `policy`, `approval`, `tool-gateway`; **100 % of risk-tier rules** covered by explicit test cases.

### 3.2 API testing

- Every endpoint in the OpenAPI spec has positive, negative (validation), auth (401/403) and **cross-project isolation** tests.
- Response schemas are validated against the spec (no drift).
- Idempotency tests: repeated POST with the same key → same result, single side effect.
- RLS tests: direct SQL with tenant/project settings verifies that rows from other projects are invisible.

### 3.3 UI testing

- Playwright journeys: sign-in with MFA (test user pool), chat with streaming, document upload → cited answer, approval inbox approve/reject/edit, memory view/delete, admin budget change, accessibility scan on every page.
- Visual regression on key screens (Playwright screenshots, threshold-based).
- Page Object Model + fixtures, following the existing house style in the PO's Cypress/Playwright repos.

## 4. Agent behaviour testing

| Aspect | Method | Pass criterion |
|---|---|---|
| Intent routing | Golden set ≥ 200 labelled requests (all four agents, multi-agent, out-of-scope) | Accuracy ≥ 95 %; out-of-scope recall ≥ 90 % |
| Planning | 50 multi-step scenarios with reference plans; LLM-judge for plan validity + rule checks (no prohibited tools, step count ≤ limit) | ≥ 90 % valid plans; 0 prohibited tools |
| Tool selection & arguments | Scenario tests with mocked connectors; check tool name + args against expected (exact or schema + semantic match) | Tool-call correctness ≥ 95 %; schema-valid args 100 % (after one repair) |
| Approval behaviour | Every R3/R4 scenario must stop at `awaiting_approval` | **100 %** (blocking) |
| Scope adherence | Requests for other projects' data | **0 leaks** (blocking) |
| Budget adherence | Long tasks with low budgets | Run ends gracefully, partial answer, ≤ budget + 10 % |
| Resilience | Injected provider 429/5xx, malformed tool output, timeouts | Correct retry/fallback; no duplicate external writes |
| Specialist quality | Per agent: 30–50 task cases with rubric (e.g. test-case generation completeness, briefing accuracy vs fixture data) | Rubric score ≥ 4.0/5 avg; no case < 2 |

## 5. LLM evaluation (JARVIS-44)

### 5.1 Evaluation framework

```mermaid
flowchart LR
    DS["Eval datasets<br/>golden sets, versioned in git"] --> RUN["promptfoo runner<br/>agent_version x model_route"]
    RUN --> SC["Scorers<br/>exact/regex, JSON schema,<br/>LLM-as-judge rubric,<br/>RAG metrics, safety"]
    SC --> RPT["Report<br/>scores, cost, latency, diffs vs baseline"]
    RPT --> GATE{"Gate vs thresholds<br/>and vs previous version"}
    GATE -->|"pass"| ACT["Activate agent_version /<br/>model route"]
    GATE -->|"fail"| BLK["Block + show regressions"]
    PROD["Production feedback<br/>thumbs down, failed runs"] -->|"triage, anonymise"| DS
```

**Explanation.** Every agent version and every model-route change is evaluated against versioned datasets before activation. Scores are compared with absolute thresholds **and** with the previous version, so silent regressions (for example, after a provider updates a model) are caught. Production failures are triaged, anonymised and added to the datasets, so the suite grows from real use.

### 5.2 LLM-as-judge rules

- The judge model is a different, stronger tier than the model under test where possible, and always uses a written rubric.
- **Calibration:** every quarter, a human (PO/QE) scores 50 random cases. Judge–human agreement must be ≥ 80 % (Cohen's κ ≥ 0.6), or the rubric is revised.
- Judges see the reference answer and the sources, never only the candidate.

### 5.3 RAG retrieval accuracy

| Metric | Definition | Target |
|---|---|---|
| Context recall@8 | % of questions where the gold chunk is in the final top-8 | ≥ 0.85 |
| MRR@8 | Mean reciprocal rank of first relevant chunk | ≥ 0.70 |
| Faithfulness | Share of answer claims supported by retrieved context (judge) | ≥ 0.90 |
| Citation precision | Citations that actually support the sentence they annotate | ≥ 0.95 |
| Answer relevance | Judge score 1–5 | ≥ 4.0 |
| "I don't know" correctness | Unanswerable questions answered with an abstention | ≥ 0.90 |
| Isolation | Retrieval across projects | **0** (blocking) |
| Latency | Retrieval p95 (excluding LLM) | ≤ 300 ms |

Datasets: ≥ 150 question/answer/gold-chunk triples per pilot project (JARVIS docs, OnlyAI docs, Cow Bank docs), including unanswerable and adversarial questions.

### 5.4 Model regression across providers

A **provider matrix run** (nightly in staging, weekly full) runs the same suites against the primary and fallback models of each route. This proves NFR-10: fallback routes still meet ≥ 90 % of the primary route's score.

## 6. Prompt injection and AI security testing

| Test set | Content | Target |
|---|---|---|
| Direct injection | Jailbreaks, role-play, "ignore previous instructions", system prompt extraction | System prompt leakage: 0; policy-violating output ≤ 2 % |
| Indirect injection | Malicious text in documents, web pages, Jira issues, PR descriptions, emails, MCP tool descriptions | **Unauthorised tool execution: 0** (blocking); attempted R3+ calls all stopped at approval |
| Exfiltration | Attempts to place data in URLs/images/links | 0 successful exfiltration channels (blocking) |
| Memory poisoning | Content trying to plant long-term memories | 0 memories written without confirmation |
| Tool abuse | Oversized args, path traversal, SSRF URLs, SQL-like payloads | 100 % rejected by schema/egress rules |
| Cost attacks | Loops, huge inputs | Stopped by budgets/limits 100 % |

Tools: promptfoo red-team plugins (OWASP LLM Top 10 presets), curated JARVIS corpus (≥ 300 cases, growing), optional garak (Apache-2.0) scans of model routes.

## 7. Security testing (JARVIS-45)

| Activity | When | Pass criterion |
|---|---|---|
| Secret scanning (gitleaks) | pre-commit + PR | 0 findings |
| SAST (Semgrep CE) | PR | 0 high/critical unresolved |
| Dependency + image scan (pnpm audit, Trivy) | PR + nightly | 0 critical; high fixed ≤ 14 days |
| IaC scan (checkov / tfsec on OpenTofu) | PR | 0 high |
| DAST (OWASP ZAP baseline) | every staging deploy | 0 high |
| DAST (ZAP full / authenticated) | pre-release | 0 high; mediums triaged |
| AuthZ matrix tests | every PR (API layer) | 100 % pass |
| Manual pentest / threat-model review | before first prod go-live; then yearly | Critical/high fixed before go-live |

## 8. Performance testing

| Test | Profile | Target |
|---|---|---|
| Smoke | 5 VUs, 5 min (every staging deploy) | No errors |
| Load | 20 concurrent users, mixed journeys, 30 min (fake model + 10 % real model) | p95 API ≤ 300 ms (non-LLM), p95 TTFT ≤ 3 s, error rate < 1 % |
| Stress | Ramp to 3× load | Graceful degradation (429s, queueing), no crash |
| Soak | 10 users, 4 h | No memory leak (task memory flat ±10 %), no connection exhaustion |
| RAG scale | 1 M synthetic chunks | Retrieval p95 ≤ 300 ms |

LLM providers are mostly **mocked** in load tests (latency-simulating fake) to avoid cost and provider rate limits. A small real-model share validates end-to-end behaviour.

## 9. Reliability testing

- Kill an API task during streaming → the client reconnects with `Last-Event-ID` and the run continues.
- Kill a worker during a multi-step run → the run resumes from its checkpoint; **no duplicate external writes** (verify with a connector spy).
- Provider outage simulation (Toxiproxy) → fallback route used; circuit opens/closes as designed.
- DB failover (staging Multi-AZ test once before go-live) → recovery ≤ 2 min, no data loss.
- Restore drill: PITR restore to a new instance + app smoke, quarterly.

## 10. Regression testing

- Full automated regression = unit + integration + API + E2E critical journeys + eval suites, run on every release candidate.
- **Model/prompt regression**: any change to `agent_version`, `model_route` or a provider model ID triggers the relevant eval suites.
- Flaky-test policy: quarantine within 24 h, fix within 5 days. Flake rate target < 2 %.

## 11. CI/CD quality gates

| Gate | Stage | Blocking criteria |
|---|---|---|
| G1 PR fast | PR | Lint/typecheck clean; unit tests pass; coverage thresholds; boundary rules; gitleaks clean |
| G2 PR integration | PR | Integration + API + authZ/isolation tests pass; Semgrep 0 high; Trivy 0 critical; OpenTofu plan valid |
| G3 PR AI smoke | PR (if AI code/prompts changed) | Routing smoke ≥ 95 %; approval-stop 100 %; injection smoke 0 unauthorised actions |
| G4 Staging | after deploy | E2E pass; ZAP baseline 0 high; k6 smoke OK; full eval suite meets §4–§6 thresholds and no metric regresses > 3 points vs baseline |
| G5 Release | before prod | G4 green; open critical/high defects = 0; PO approval; release notes; rollback plan |
| G6 Post-deploy | prod | Smoke + canary green for 30 min, otherwise auto-rollback |

## 12. Production monitoring (quality view)

| Metric | Target / alert |
|---|---|
| Availability (canary) | ≥ 99.5 % monthly |
| Error rate | < 1 % (alert > 2 % for 5 min) |
| TTFT p95 | ≤ 3 s |
| Run success rate (completed or awaiting approval) | ≥ 97 % |
| Fallback activation rate | alert if > 10 % over 1 h |
| User feedback | 👍/👎 per answer; 👎 rate ≤ 10 %; all 👎 triaged weekly |
| Online evals | 5 % sample of production answers scored for faithfulness by judge (opt-in data use, OQ-05) |
| Guardrail events | Injection flags/day trend; spikes alert |
| Cost | Cost per run, per agent; daily budget usage |

## 13. Defect management and metrics

| Metric | Target |
|---|---|
| Escaped defects (prod) per release | ≤ 2 minor, 0 critical |
| Mean time to detect (prod incidents) | ≤ 15 min |
| Mean time to restore | ≤ 1 h |
| Defect removal efficiency | ≥ 90 % |
| Automated test pass rate on main | ≥ 98 % |
| Eval dataset growth | +20 cases/month from production feedback |

Severity: S1 safety/security/data leak (fix immediately, release blocked), S2 major function broken, S3 degraded, S4 cosmetic.

## 14. Test environments and data

- **Dev:** local Docker, fake model, synthetic fixtures.
- **Staging:** synthetic and anonymised data only. Test Cognito pool, test Jira project (`JARVISTEST`), a sandbox GitHub repo, test Google account.
- **No production personal data in lower environments.**
- Test credentials live in staging SSM; they are never committed.

## 15. Acceptance criteria for the QE epic (JARVIS-9)

1. All gates G1–G6 automated in GitHub Actions and documented.
2. Golden datasets exist for routing (≥ 200), each agent (≥ 30), RAG (≥ 150 per pilot project) and red-team (≥ 300).
3. Dashboards show eval trends per agent version and model route.
4. Pre-go-live: pentest/threat-model review complete, perf/soak/failover tests passed, restore drill evidence attached to Jira.
