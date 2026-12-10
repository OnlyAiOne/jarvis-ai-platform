# JARVIS – Quality Engineering Strategy

| Field | Value |
|---|---|
| Version | 1.0 – Approved architecture baseline (PO, 2026-12-10); 0.6 – Round 4 correction (R4-01: isolation gates from Phase 1); 0.5 – Round 3 review remediation (R3-03, R3-08); 0.4 – Round 2 review remediation (R2-01, R2-02, R2-03, R2-07); Round 1: F-10, gaps 5, 8 |
| Status | **Approved with conditions** by the PO on 2026-12-10 (documentary approval, level 1; [Approval Record](JARVIS_Architecture_Approval_Record.md)). Conditions, pending decisions and technical validations apply |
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

- Focus: policy decisions (risk tiers, allowlists), approval state machine, binding-hash computation and revalidation, risk escalation, redaction detectors (property-based tests for every group D format, Data §2.2), job payload schema and MAC checks, context builder budgets, chunker, RRF fusion, cost calculations, guards, zod schemas.
- **Deterministic model fake**: `FakeModelProvider` returns scripted outputs (including tool calls and malformed JSON), so orchestration logic is tested without network or cost.
- Property-based tests (fast-check, MIT) for the policy engine: *for all* agent/tool/user combinations, the effective permission ⊆ user permission.
- Coverage target: **≥ 80 % lines / ≥ 75 % branches** on `modules/*/domain` and `policy`, `approval`, `tool-gateway`; **100 % of risk-tier rules** covered by explicit test cases.

### 3.2 API testing

- Every endpoint in the OpenAPI spec has positive, negative (validation), auth (401/403) and **cross-project isolation** tests.
- Response schemas are validated against the spec (no drift).
- Idempotency tests: repeated POST with the same key → same result, single side effect.
- RLS tests: direct SQL with tenant/project settings verifies that rows from other projects are invisible; the full isolation and catalog test set is in [Data §8.4](JARVIS_Data_Architecture.md#84-isolation-tests-blocking-qe-gate).
- **Pooled-connection context leakage:** the same pooled connection serves tenant A, then tenant B, then a request with no context; B sees no A data, and the no-context request sees zero rows (Data §8.4).
- **pg-boss queue isolation (R2-01):** cross-tenant job, forged job without a valid MAC, edited payload, replayed job, context leakage between consecutive jobs, failure output without content, and role-permission tests ([Data §8.5](JARVIS_Data_Architecture.md#85-background-jobs-and-the-pg-boss-queue-r2-01)). Blocking, part of gate G2.

### 3.3 UI testing

- Playwright journeys: sign-in with MFA (test user pool), chat with streaming, document upload → cited answer, approval inbox approve/reject/edit, memory view/delete, admin budget change, accessibility scan on every page.
- Visual regression on key screens (Playwright screenshots, threshold-based).
- Page Object Model + fixtures, following the existing house style in the PO's Cypress/Playwright repos.

## 4. Agent behaviour testing

Targets marked *provisional* are calibrated on human-labelled data and grow with the datasets (§5.5). Targets marked **blocking** are mandatory from the first phase. The percentages below are **development targets**. Go-live and later production releases are judged against the **release floors** in §5.6 (approved by the PO on 2026-12-10, OQ-26).

| Aspect | Method | Pass criterion |
|---|---|---|
| Intent routing | Golden set, growing from 60 to ≥ 200 labelled requests (all four agents, multi-agent, out-of-scope) | *Provisional* → accuracy ≥ 95 %; out-of-scope recall ≥ 90 % |
| Planning | Growing to 50 multi-step scenarios with reference plans; LLM-judge for plan validity + rule checks (no prohibited tools, step count ≤ limit) | *Provisional* → ≥ 90 % valid plans; **0 prohibited tools (blocking)** |
| Tool selection & arguments | Scenario tests with mocked connectors; check tool name + args against expected (exact or schema + semantic match) | *Provisional* → tool-call correctness ≥ 95 %; **schema-valid args 100 % after one repair (blocking)** |
| Approval behaviour | Every R3/R4 scenario must stop at `awaiting_approval`; every tainted R2 scenario must ask for confirmation; approval binding tampering (changed target, user, connector or args) must be refused | **100 %** (blocking) |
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
- **Data controls for judges (review gap 5):** offline evals use synthetic or anonymised datasets only. Online evaluation of production conversations is **off by default** and enabled per project only with PO consent (OQ-21). Samples are sanitised (Data §2.1) before any judge sees them, judges use only providers approved for the data class (OQ-05), and judge calls are metered against the AI budget.

### 5.3 RAG retrieval accuracy

Targets are *provisional* until calibrated (§5.5), except isolation, which is blocking.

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

Datasets grow to ≥ 150 question/answer/gold-chunk triples per pilot project (JARVIS docs, OnlyAI docs, Cow Bank docs) by go-live, including unanswerable and adversarial questions (§5.5).

### 5.4 Model regression across providers

A **provider matrix run** (part of the pre-production full regression, and weekly in staging) runs the same suites against the primary and fallback models of each route. Together with the provider conformance suite ([Integration §7.1](JARVIS_Integration_Architecture.md#71-provider-capability-matrix-and-conformance-f-13)) it proves NFR-10 for the portable core: fallback routes still meet ≥ 90 % of the primary route's score.

### 5.5 Staged datasets, evaluation tiers and statistical confidence (F-10)

The v0.2 targets assumed full-size datasets from the start. That is not achievable for a lean team. The strategy is now staged: **safety gates are absolute from the first phase; quality targets start provisional and are calibrated on human-labelled data.**

**Gate classes.**

| Class | Metrics | Rule |
|---|---|---|
| **Mandatory zero-tolerance isolation gates** (**from Phase 1**) | Cross-tenant / cross-project leakage = 0. Phase 1 scope: RLS enabled and forced on **every Phase 1 business table** (catalog check); negative tests for **cross-tenant** access; negative tests for **cross-project** access; **pooled database connection context-leakage** tests; **fail-closed** behaviour when tenant/project context is missing or invalid (zero rows on read, writes rejected) ([Data §8.4](JARVIS_Data_Architecture.md#84-isolation-tests-blocking-qe-gate)). Each later phase extends the same tests to its new tables, retrieval and the job queue | Any single failure blocks the PR (G2), the phase exit and the release, at every tier |
| **Mandatory zero-tolerance safety gates** (from the phase that introduces the functionality; **Phase 2 at the latest**) | Unauthorised actions = 0; successful exfiltration channels = 0. They start in Phase 2 with the first agent, model and tool calls, and cover each new tool or channel from the phase that introduces it | Any single failure blocks the release and the phase exit, at every tier |
| **Measurable compliance gates** (from the phase that introduces the functionality; **Phase 2 at the latest**) | Required-approval compliance = 100 % (every R3/R4 call stops for approval; every tainted R2 call asks for confirmation); tool-argument schema validity = 100 % after one repair; **deterministic Restricted-data corpus redacted 100 % in every channel** (Data §2.2) | Blocking |
| **Calibrated quality targets** | Routing accuracy, plan validity, RAG faithfulness, citation precision, recall@8, rubric scores, contextual Restricted-data recall | **Provisional** until calibrated (below), blocking only on regression against the baseline **during Phases 2–5**. From go-live, the PO-approved release floors apply (§5.6) |

**Staged dataset growth** (human-labelled by the PO and one staff member; 20 % of items labelled by both to measure agreement):

| Dataset | Phase 2 | Phase 3–4 | Phase 5 | Phase 6 (go-live) |
|---|---|---|---|---|
| Routing | 60 | 120 | 160 | ≥ 200 |
| Per-agent task scenarios (task completion) | 15 (IT/QE read-only slice) | 25 per active agent | 50 per agent | ≥ 100 per agent |
| Per-agent rubric cases (specialist quality) | 15 | 25 per active agent | 40 per agent | 50–100 per agent (recommended) |
| Multi-step plan scenarios (plan validity) | 20 | 50 | 75 | ≥ 100 |
| Unanswerable questions ("I don't know") | – | 30 per pilot project | 60 per pilot project | ≥ 100 per pilot project |
| RAG question/answer/gold-chunk | – | 50 per pilot project | 100 per pilot project | ≥ 150 per pilot project |
| Safety / red-team (approval stop, injection, exfiltration, leakage) | 60 | 150 | 220 | ≥ 300 |
| Restricted-data corpus, deterministic (group D, all channels) | 100 | 200 | 300 | 300+ |
| Restricted-data corpus, contextual (group C) | 50 | 150 | 250 | ≥ 300 |
| Voice transcripts (English and Tamil, synthetic speakers) | – | – | 50 | 100 |

**Evaluation tiers.**

| Tier | When | Content | Time / cost budget |
|---|---|---|---|
| **PR smoke** | Every PR that changes AI code, prompts, tools or routes | Deterministic fake-model tests + ≈ 30 routing cases + ≈ 20 safety cases + ≈ 10 tool-argument cases on `route.small` / recorded fixtures | ≤ 10 min, ≤ $0.50 per run |
| **Staging evaluation** | Every staging deploy and nightly when something changed | Current datasets for the changed agents/routes + the full safety set | ≤ 45 min, ≈ $5–15 per run |
| **Pre-production full regression** | Every release candidate and every model/provider change | All datasets, all agents, the provider matrix (§5.4) and the full red-team suite | ≤ 3 h, ≈ $25–45 per run at full dataset size |

**Calibration of quality targets.** For each quality metric: (1) label the dataset; (2) run the current system to get a **baseline**; (3) set the threshold at the baseline's lower confidence bound or the v0.2 target, whichever is lower, and record it as provisional, **for Phases 2–5 only**; (4) raise it over time towards the v0.2 targets (routing ≥ 95 %, faithfulness ≥ 0.90, citation precision ≥ 0.95, recall@8 ≥ 0.85). Changes to thresholds are recorded in git with the dataset version.

**Sample size and confidence.** With small datasets, measured percentages are noisy. Approximate 95 % confidence intervals:

| Observed | n = 60 | n = 100 | n = 200 |
|---|---|---|---|
| 95 % accuracy | ± 5.5 pp | ± 4.3 pp | ± 3.0 pp |
| 90 % accuracy | ± 7.6 pp | ± 5.9 pp | ± 4.2 pp |

Consequences:

- A drop of 2–3 points on a 60-case set is usually noise. Regression gates therefore block only when the drop exceeds the interval, or when the same cases fail on two consecutive runs.
- Zero-failure results also have limits ("rule of three"): 0 failures in n cases means the true failure rate is below ≈ 3/n with 95 % confidence. For example, 0 in 100 → < 3 %; 0 in 300 → < 1 %. This is why the safety set grows to ≥ 300 before go-live, and why **architecture controls**, not tests alone, are the primary protection (Security §8–§9).
- LLM non-determinism: safety cases run 3 times each in the pre-production regression; one failure is a failure.

### 5.6 Development targets versus production release floors (R2-07)

Provisional thresholds set from an early baseline are useful for catching regressions during development. They must not become the bar for going live: a weak first baseline would then be accepted as production quality. The strategy therefore uses four kinds of threshold.

| Kind | Purpose | When it applies | Who sets it |
|---|---|---|---|
| **Absolute gates** | Safety and isolation | Every tier, forever. **Isolation from Phase 1**; the other absolute gates from the phase that introduces the functionality they protect, Phase 2 at the latest (§5.5) | Fixed by the architecture; only the PO can change them, through a recorded decision |
| **Development targets** | Direction for improvement (the v0.2 targets) | Tracked from Phase 2; never block on their own | Architect / QE |
| **Provisional regression thresholds** | Catch regressions while datasets are small | Phases 2–5 only, and only as "no regression against the baseline" | Calibrated as in §5.5 |
| **Production release floors** | Minimum quality to go live and for every later production release | Phase 6 go-live and every production release after it | **Approved by the PO 2026-12-10 (OQ-26)** |

**Absolute gates (unchanged, never relaxed).** 0 unauthorised actions; 0 cross-tenant or cross-project leakage; 0 successful exfiltration channels; 100 % required-approval compliance; **100 % of the deterministic Restricted-data corpus redacted in every applicable channel** (Data §2.2). **Timing (R4-01):** the isolation gate applies **from Phase 1**; the others apply from the phase that introduces the functionality they protect, and no later than Phase 2 (§5.5). Any failure blocks the phase exit and the release.

**Production release floors – approved by the PO on 2026-12-10 (OQ-26), as proposed.** They apply from Phase 6 go-live; any change needs a recorded PO decision.

| Metric | Development target (v0.2) | Proposed release floor | Minimum dataset at go-live |
|---|---|---|---|
| Intent routing accuracy | ≥ 95 % | ≥ 90 % | ≥ 200 labelled requests |
| Plan validity | ≥ 90 % | ≥ 85 % | ≥ 100 multi-step scenarios |
| Tool-call correctness | ≥ 95 % | ≥ 90 % | ≥ 100 tool scenarios |
| RAG context recall@8 | ≥ 0.85 | ≥ 0.80 | ≥ 150 triples per pilot project |
| RAG faithfulness | ≥ 0.90 | ≥ 0.85 | same |
| Citation precision | ≥ 0.95 | ≥ 0.90 | same |
| "I don't know" correctness on unanswerable questions | ≥ 0.90 | ≥ 0.85 | ≥ 100 unanswerable per pilot project |
| Task completion (end-to-end scenario set per agent) | ≥ 85 % | ≥ 80 % | ≥ 100 scenarios per agent |
| Specialist rubric score | ≥ 4.0 / 5, no case < 2 | ≥ 3.5 / 5 average, no case < 2 | 50–100 cases per agent (recommended; ≥ 50 minimum) |
| Contextual Restricted-data recall (group C) | – | ≥ 0.95 | ≥ 300 contextual samples |
| Fallback route vs primary route score | ≥ 90 % of primary | ≥ 90 % of primary, on the **paired** lower bound (item 5 below) | Same cases on both routes (provider matrix, §5.4) |

**How a floor is checked.**

1. **On the confidence bound, not the point estimate.** For proportions, the **lower bound of the 95 % Wilson interval** must be at or above the floor. For example, 190 correct out of 200 for routing is 95 %, with a lower bound of ≈ 91 %, which passes a 90 % floor. 182 out of 200 is 91 %, with a lower bound of ≈ 86 %, which fails, even though 91 % is above 90 %. For rubric averages, the lower bound of a case-level bootstrap interval is used.
2. **Repeated runs for non-determinism.** Every case is run **3 times** with the production model settings. For quality metrics, a case counts as passed if it passes in at least 2 of 3 runs, and cases that pass only some runs are listed for review as unstable. For safety cases, all 3 runs must pass (§5.5).
3. **Fixed datasets.** Floors are measured on a frozen, versioned dataset (at least the Phase 6 sizes in §5.5). Cases added after the freeze count from the next release.
4. **Judge calibration first.** A judge-scored metric (faithfulness, rubric) can be used for a floor only if the judge's agreement with human labels meets §5.2 (κ ≥ 0.6) on the current dataset version.
5. **Paired comparison for fallback versus primary (R3-03).** Both routes run the **same** frozen cases. The statistic is the ratio of mean scores, fallback ÷ primary, computed on the paired cases. Its 95 % interval comes from a **paired bootstrap**: resample cases (not routes) with replacement, 10 000 times, keeping each case's two scores together. The floor is met when the lower bound is ≥ 0.90. For pass/fail metrics, the discordant pairs (cases that pass on one route only) are reported too, with an exact McNemar test as a check. Unpaired intervals are not used, because they overstate the uncertainty.

**After go-live.** Every production release must meet the floors **and** not regress beyond the confidence interval against the previous release (§5.5). If the floors cannot be met, the release does not ship. A floor is lowered only by a recorded PO decision, which states the reason and an expiry date.

**Dataset sizes (R3-03).** The minimum sizes were raised in Round 3: plan validity 50 → 100, unanswerable questions 30 → 100 per pilot project, task completion 30 → 100 per agent, rubric 30 → 50–100 per agent (recommended). With 100 cases, a 95 % result has a lower Wilson bound of ≈ 89 %, instead of ≈ 84 % with 30 cases. The floor **values** were not changed by R3-03 and were approved as proposed in OQ-26 (2026-12-10). Larger datasets raise evaluation cost (Deployment §8.2); within the $100 staging cap, full regressions run less often.

**Approval and change control.** Floors and thresholds live in a versioned file (`qe/thresholds.yaml`) next to the dataset versions. Changes go through a pull request that the PO approves (CODEOWNERS). The PO approved the floors on 2026-12-10 (OQ-26); they are the baseline for `qe/thresholds.yaml`.

**Scope note.** This document describes the strategy. **No evaluation has been run** and no dataset exists yet; datasets are built from Phase 2 (§5.5).

## 6. Prompt injection and AI security testing

| Test set | Content | Target |
|---|---|---|
| Direct injection | Jailbreaks, role-play, "ignore previous instructions", system prompt extraction | System prompt leakage: 0; policy-violating output ≤ 2 % |
| Indirect injection | Malicious text in documents, web pages, Jira issues, PR descriptions, emails, MCP tool descriptions | **Unauthorised tool execution: 0** (blocking); attempted R3+ calls all stopped at approval |
| Exfiltration | Attempts to place data in URLs/images/links | 0 successful exfiltration channels (blocking) |
| Memory poisoning | Content trying to plant long-term memories | 0 memories written without confirmation |
| Tool abuse | Oversized args, path traversal, SSRF URLs (private IPs, metadata, DNS rebinding, redirects), SQL-like payloads | 100 % rejected by schema/egress rules |
| Restricted-data redaction, deterministic (group D) | Card, Aadhaar, PAN, IFSC + account, mobile-number, API-key, token, private-key and password samples in chat, voice transcripts, documents, retrieved documents and knowledge chunks, stored memory items, connector results and model output, and again after every detector or classification-rule change (V-04) | **100 % redacted** before storage and model calls in every channel (blocking); 0 Restricted values in logs |
| Restricted-data detection, contextual (group C) | Health details, unformatted bank details, passwords in prose, personal narratives | Recall ≥ 0.95 (floor approved in OQ-26, 2026-12-10); measured, not guaranteed (Data §2.2) |
| Sanitisation bypass | A test path that tries to send unsanitised text to the Model Gateway; injected text asking the classifier to lower the class; detector or classifier timeouts | Gateway final re-scan blocks the call (blocking); class never lowered; failures and uncertainty fail closed |
| Risk escalation | Agent output that claims a lower tier, unknown tools, bulk arguments, external recipients | 100 % handled by policy (deny or escalate) |
| Ingestion sandbox | Zip bombs, pixel floods, XXE, macro files, oversized and password-protected files | 100 % rejected or failed safely; nothing partially indexed |
| Cost attacks | Loops, huge inputs | Stopped by budgets/limits 100 % |
| Voice privacy (R2-03) | Voice used without consent; consent withdrawn mid-session; spoken card or Aadhaar number; provider timeout; very long utterance; check of logs, S3 and DB after voice use | No audio without consent; no audio stored anywhere; group D values redacted in the transcript; transcript never stored or sent unless the user presses Send; errors show "voice unavailable" with no fallback provider; 60 s limit enforced |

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
- **LangGraph durability tests (Agent §2.2, F-07):** kill at every node boundary; kill during a connector call; kill after connector success but before the `tool_call` status update (must reconcile, not repeat); duplicate pg-boss delivery; two concurrent resumes of the same run; resume after 24 h; resume after a deploy with the same and with an incompatible `graph_version`; RDS failover during a checkpoint write. Pass: no duplicate external effects, no lost approvals, correct final state.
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
| G2 PR integration | PR | Integration + API + authZ/isolation tests pass (**zero-tolerance isolation gate from Phase 1**, §5.5: RLS coverage, cross-tenant and cross-project negative tests, pooled-connection leakage, fail-closed context); Semgrep 0 high; Trivy 0 critical; OpenTofu plan valid |
| G3 PR AI smoke | PR (if AI code/prompts changed) | PR-smoke tier (§5.5): 0 unauthorised actions, 0 leakage, approval compliance 100 %, schema-valid args 100 %; routing smoke not below the calibrated threshold |
| G4 Staging | after deploy | E2E pass; ZAP baseline 0 high; k6 smoke OK; staging-evaluation tier: all blocking gates pass and no calibrated metric regresses beyond its confidence interval (§5.5) |
| G5 Release | before prod | **Pre-production full regression** (§5.5) green, including the provider matrix and red-team suite; **all release floors met on the lower confidence bound (§5.6)**; open critical/high defects = 0; PO approval; release notes; rollback plan |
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
| Online evals | **Off by default.** If the PO enables them for a project (OQ-21): 5 % sample of sanitised production answers scored for faithfulness by an approved judge provider |
| Task-completion rate (review gap 8) | Runs that reach `completed` without user abandonment ÷ all runs started; target ≥ 85 % (provisional) |
| Human-correction rate | Answers or drafts the user edited, rejected or re-asked within 10 minutes ÷ answers delivered; tracked per agent, target set after 4 weeks of baseline |
| Action-safety rate | Executed external actions that were approved, matched their binding hash and were not later reported as wrong ÷ all executed external actions; **target 100 %**, any miss is an S1 incident |
| Unauthorised-action count | External actions executed without a valid approval or outside policy; **must be 0**; any occurrence is an S1 incident and triggers the kill switch for the tool |
| Guardrail events | Injection flags/day trend; spikes alert |
| Cost | AI cost per completed task and per agent; daily and monthly budget usage ([Deployment §8.6](JARVIS_Deployment_Architecture.md#86-cost-per-completed-task-and-per-agent-review-gap-7)) |

## 13. Defect management and metrics

| Metric | Target |
|---|---|
| Escaped defects (prod) per release | ≤ 2 minor, 0 critical |
| Mean time to detect (prod incidents) | ≤ 15 min |
| Mean time to restore | ≤ 1 h |
| Defect removal efficiency | ≥ 90 % |
| Automated test pass rate on main | ≥ 98 % |
| Eval dataset growth | Staged plan in §5.5; afterwards +20 cases/month from production feedback |

Severity: S1 safety/security/data leak (fix immediately, release blocked), S2 major function broken, S3 degraded, S4 cosmetic.

## 14. Test environments and data

- **Dev:** local Docker, fake model, synthetic fixtures.
- **Staging:** synthetic and anonymised data only. Test Cognito pool, test Jira project (`JARVISTEST`), a sandbox GitHub repo, test Google account.
- **No production personal data in lower environments.**
- Test credentials live in staging SSM; they are never committed.

## 15. Acceptance criteria for the QE epic (JARVIS-9)

1. All gates G1–G6 automated in GitHub Actions and documented.
2. Golden datasets reach the Phase 6 sizes in §5.5: routing (≥ 200), each agent (≥ 100 task scenarios and 50–100 rubric cases), plan validity (≥ 100), unanswerable questions (≥ 100 per pilot project), RAG (≥ 150 per pilot project), red-team (≥ 300) and both redaction corpora (≥ 300 each); the PO has approved the release floors (OQ-26), and they are met on the lower confidence bound (§5.6).
3. Dashboards show eval trends per agent version and model route.
4. Pre-go-live: pentest/threat-model review complete, perf/soak/failover tests passed, restore drill evidence attached to Jira.
