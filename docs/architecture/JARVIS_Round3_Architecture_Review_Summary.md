# JARVIS – Round 3 Architecture Review Summary

| Field | Value |
|---|---|
| Version | 1.2 – version reporting corrected (R4-03); 1.1 – wording on checks and validations clarified after the Round 3 review (R3-07) |
| Date | 2026-12-10 |
| Status | **Proposed – not approved.** Prepared for the independent Round 3 review and the Product Owner. **Architecture approval has not been granted, and this document does not grant it** |
| Author | Claude (Solution Architect) |
| Input | Independent Round 2 review (ChatGPT): verdict "Approve with changes", findings R2-01…R2-11 |
| Detail | [Round 3 traceability matrix](JARVIS_Architecture_Remediation_Traceability_R3.md) (every F-, G- and R2-item with evidence) |

## 1. Explicit statement

- **The architecture is not approved.** Only the Product Owner can grant documentary approval (Open Questions §6.1, level 1), after the independent Round 3 review.
- **Only documentation changed.** No application code, AWS resource, OpenTofu/Terraform code, GitHub workflow, deployment or Jira issue was created, changed or deleted.
- **Only static documentation checks were performed** (§8): link and anchor resolution, Mermaid syntax parsing, text searches and git-diff comparisons. These are **not** technical validation and **not** production evidence.
- **No application test, AI evaluation or technical validation (V-01…V-14) has been executed.** Every validation except V-07 is "Not started"; V-07 is "In progress" (partial desk check of published prices). None is marked Passed.
- **No approved PO decision was changed.** ADR-003, 007, 010, 013, 014, 015 and OQ-01…16 are unchanged (traceability §5). Every new item is labelled **PROPOSED / PENDING PO APPROVAL**.

## 2. Changes by finding

| Finding | Status | Main changes (document, section) |
|---|---|---|
| R2-01 RLS and pg-boss | Addressed | Data §8.5 (new, with flowchart), §8.1, §8.3, §8.4, §2.1; ADR-008, ADR-014 (clarification); Component §3; QE §3.2; System Context §5 |
| R2-02 Redaction guarantees | Addressed | Data §2.2 (new); Security §8 (controls 6, 15); QE §3.1, §5.5, §6; SAD NFR-15; Roadmap Phase 2 |
| R2-03 Voice privacy | Partially addressed (OQ-25, V-14) | Integration §4.6 (new sequence diagram); Security §11.1 (new), §13; Data §2.1; QE §6; Roadmap Phase 5 |
| R2-04 Google write scopes | Addressed (OQ-23 open) | Integration §4.3; Agent §3, §7.4; Security §9.2, §9.4; Open Questions §1.1, §1.3; SAD FR-13; System Context §2; Roadmap Phase 5, S-07 |
| R2-05 AWS costs | Addressed (V-07 in progress) | Deployment §8, §8.2, §8.3, §8.4, §8.7, §11; SAD §1, NFR-09, §11 |
| R2-06 Audit retention | Addressed (OQ-20 legal) | Data §7, §7.1; Security §7, §13; Open Questions OQ-20, R-20 |
| R2-07 Release floors | Addressed (OQ-26 values) | QE §4, §5.5, §5.6 (new), §11, §12, §15; SAD NFR-13; Roadmap Phase 6 |
| R2-08 Validation governance | Addressed | Open Questions §6.1–§6.3 (rewritten); Roadmap Phase 0, Phase 1, gates by phase (new) |
| R2-09 Google OAuth app | Addressed (OQ-24 open) | Integration §4.3.1, §4.3.2 (new); ADR-018 |
| R2-10 WAF representation | Addressed | System Context §2, §5; Security §2, §10.2, §12; Deployment §2; SAD §6; ADR-016 |
| R2-11 Cache pricing | Addressed | Deployment §8, §8.4, §8.7; ADR-004; SAD §1, §11 |

Round 1 items: F-04 stays **Partially addressed** (WAF in the pilot, OQ-19) and F-09 stays **Open – PO decision** (OQ-17, OQ-20). All other F- and G-items are Addressed, with remaining validations named in the traceability matrix.

## 3. Cost corrections

| Item | v0.3 | v0.4 (Round 3 pack) | Source |
|---|---|---|---|
| Lean pilot infrastructure | ≈ $115–160 | **≈ $116–148** (≈ $125–159 with WAF) | AWS price list, ap-south-1, published 2026-11-25 |
| Full configuration | ≈ $190–255 (upper bound above NFR-09) | **≈ $189–235**, within NFR-09 ($250) | same |
| RDS | Under-priced | Corrected (+≈ $8 lean, +≈ $13 full) | same |
| Fargate | us-east-1 prices | Mumbai ARM prices | same |
| VPC interface endpoint | $7.3 / AZ | ≈ $9.5 / AZ | same |
| Staging | $35–50 | $35–45 | same |
| Cache reads (Sonnet / Opus 5.5) | 0.1× | **0.05×** (Haiku stays 0.1×) | Anthropic pricing page, read 2026-12-10 |
| AI per request | $0.0340 | $0.0333 | recalculated |
| AI at 100 requests/day | ≈ $125 | ≈ $122 | recalculated |
| AI at 300 requests/day | ≈ $370 | ≈ $360 | recalculated |
| Requests/day covered by the $150 cap | 115–120 | 120–125 | recalculated |
| ADR-004 all-top-tier comparison | ≈ $820 | ≈ $810 | recalculated |

Unchanged: NFR-09 ($250), OQ-14 ($150 AI cap). Taxes (GST) excluded. Remaining lines are checked in V-07 before AWS resources are created.

## 4. QE corrections

- Absolute gates kept: 0 unauthorised actions, 0 cross-tenant/project leakage, 0 exfiltration channels, 100 % required approvals, and now **100 % of the deterministic Restricted-data corpus in every channel** (replaces "recall ≥ 0.98").
- Provisional regression thresholds apply **only in Phases 2–5**; go-live and later production releases use the **release floors** (QE §5.6), proposed and pending OQ-26.
- Floors checked on the lower 95 % confidence bound, 3 runs per case, frozen datasets with minimum sizes, calibrated judges, PO-approved threshold file.
- New tests: pooled-connection context leakage, queue isolation (11 negative tests), sanitisation bypass, contextual redaction, voice privacy; unauthorised-action count added as a metric.
- **No test has been executed; no dataset exists yet.**

## 5. Outstanding PO decisions (all PROPOSED / PENDING PO APPROVAL)

| Item | Decision | Needed before | Brief |
|---|---|---|---|
| OQ-17 / ADR-017 | DR region and audit archive approach | Phase 6 (V-08 first) | Open Questions §1.4 |
| OQ-18 | AI budget level vs expected volume | Phase 2 | §1.4 |
| OQ-19 / PC-01 | WAF in the lean pilot | Phase 6 | §1.4 |
| OQ-20 | Audit retention vs erasure (legal) | Phase 6 | §1.4 |
| OQ-21 | Online evaluation with judge models | Phase 6 | §1.4 |
| OQ-22 / ADR-018 | Per-user OAuth credential storage | Phase 5 | §1.4 |
| OQ-23 | Gmail draft creation / sending | Phase 5 | §1.4 |
| OQ-24 | Google OAuth app type | Phase 5 | §1.4 |
| OQ-25 | Confidential audio to Azure AI Speech | Phase 5 | §1.4 |
| OQ-26 | Production release floor values | Phase 2 | §1.4 |
| ADR-016 | Origin protection (VPC origin) | Phase 1 | ADRs |
| Jira governance | S-01, S-03, S-07, S-08, S-19 (Stories), S-05 (Task), others merged, no Epic | Before backlog changes | Roadmap §4.2 |

## 6. Outstanding technical validations

V-01…V-14, register in [Open Questions §6.2](JARVIS_Open_Questions_and_Assumptions.md#62-register). All Not started except V-07 (In progress). Implementation gates: V-01, V-03, V-07 remainder, V-09, V-13 (Phase 1); V-04, V-06, V-11 (Phase 2); V-02, V-05, V-10 (Phase 3); V-12, V-14 (Phase 5); V-08 (before OQ-17). Production gates rechecked in Phase 6. **None blocks documentary approval.**

## 7. Residual risks

| Risk | Summary | Owner of the response |
|---|---|---|
| R-23 | Contextual Restricted data missed by the classifier reaches approved providers | V-04, OQ-26 |
| R-24 | Spoken Restricted data reaches the speech provider | OQ-25, V-14 |
| R-25 | Queue metadata visible to holders of the queue credentials | V-13 |
| R-26 | Release floors not yet approved; go-live may slip | OQ-26 |
| R-20 | Re-linking within backup/log windows; legal position unconfirmed | OQ-20, legal review |
| R-13 | Google OAuth policy details unconfirmed | V-12 |
| F-04 residual | No WAF in the lean pilot unless approved | OQ-19 |

## 8. Static documentation checks performed (2026-12-10)

These checks examine the **documents only**. "Passed" below means the document check found no problem. It is not a test result, an evaluation result or the outcome of any technical validation.

| Documentation check | Result |
|---|---|
| Every relative link and anchor in `docs/architecture` resolves (scripted check) | Passed (0 broken) |
| All Mermaid diagrams parse with Mermaid 11 | Passed (29 diagrams, 0 errors); one voice sequence diagram fixed during the check |
| Stale figures (0.98 recall, $0.0340, ≈ $370, 115–120, $190–255, $7.3, "Read + drafts", "Before formal approval") | Remaining only as explicitly labelled "v0.3" history |
| OQ-01…16 rows unchanged (git diff) | Only OQ-15's informational cost figure changed; decision text unchanged |
| Approved ADR status lines unchanged (git diff) | Unchanged; only ADR-016/017/018 status lines changed, to PROPOSED / PENDING PO APPROVAL |
| WAF shown as conditional in all four diagrams with a WAF node | Done |
| No validation marked Passed; no test claimed as executed | Confirmed |
| Jira suggestions do not duplicate JARVIS-11…49 | Round 2 adds no new suggestion; merged items name existing stories |
| Version lines | **Corrected (R4-03):** the documents are not all at the same version; see the table below, checked against the actual headers |

### 8.1 Document versions (checked against the headers, R4-03)

| Document | In the Round 3 review pack (commit `302d63f`) | After Round 3 remediation (commit `7dbb356`) | Current (Round 4 corrections) |
|---|---|---|---|
| Solution Architecture Document | 0.4 | 0.5 | 0.5 |
| System Context | 0.4 | 0.5 | 0.5 |
| Component Architecture | 0.4 | 0.5 | 0.5 |
| Agent Architecture | 0.4 | 0.4 (not affected) | 0.4 |
| Data Architecture | 0.4 | 0.5 | 0.5 |
| Integration Architecture | 0.4 | 0.5 | 0.5 |
| Security Architecture | 0.4 | 0.5 | 0.5 |
| Deployment Architecture | 0.4 | 0.5 | 0.5 |
| Quality Engineering Strategy | 0.4 | 0.5 | **0.6** (R4-01) |
| Architecture Decision Records | 0.4 | 0.5 | 0.5 |
| Implementation Roadmap | 0.4 | 0.5 | **0.6** (R4-01, R4-02) |
| Open Questions and Assumptions | 0.4 | 0.5 | 0.5 |
| Round 3 Review Summary (this document) | 1.0 | 1.1 | **1.2** (R4-03) |
| Round 3 Traceability Matrix | 1.0 | 1.1 | **1.2** (R4 record) |
| Round 1 Traceability Matrix (historical) | 1.0 | 1.0 | 1.0 |

## 9. Recommended verdict for the Round 3 review

The architect's recommendation (not a decision): **Approve with conditions** for documentary approval (level 1), with these conditions: the Phase 1/2 decisions (OQ-18, OQ-26, ADR-016) are taken before the dependent build work, each validation passes at its gate with evidence, and voice and Gmail writes stay disabled until OQ-23/OQ-25 are decided. The final verdict belongs to the independent reviewer and the PO.