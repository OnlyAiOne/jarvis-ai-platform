# JARVIS – Architecture Approval Record

| Field | Value |
|---|---|
| Version | 1.0 |
| Date | 2026-12-10 |
| Decision | **Architecture APPROVED WITH CONDITIONS** – documentary architecture approval (level 1, [Open Questions §6.1](JARVIS_Open_Questions_and_Assumptions.md#61-three-kinds-of-approval)) |
| Approved by | Product Owner (Sureshkumar), 2026-12-10 |
| Independent review | ChatGPT – Rounds 1–4 (findings F-01…F-14, G-1…G-9, R2-01…R2-11, R3-01…R3-10, R4-01…R4-03; see the [traceability matrix](JARVIS_Architecture_Remediation_Traceability_R3.md)). The PO informed the reviewer that these documents are the base architecture |
| Baseline | `docs/architecture/` at commit `95e9650`, plus the decision updates recorded with this document (all architecture documents at version 1.0) |
| Author | Claude (Solution Architect) – records the PO's decisions; does not approve anything |

## 1. What is approved

Level 1 approves **the design on paper**: structure, decisions, controls, and the validations named as conditions. It does **not** state that the design has been proven in real technology (level 2) or that the system may go live (level 3).

| Item | Decision |
|---|---|
| The 12 architecture documents as the **architecture baseline** | Approved with the conditions in §3 |
| ADR-003, 007, 010, 013, 014, 015 | Already approved on 2026-12-09; unchanged. The "subject to independent review" condition is now met |
| ADR-001, 002, 004, 005, 006, 008, 009, 011, 012 | **Accepted** as part of this approval (they were Proposed "until the formal architecture review") |
| **ADR-016** Origin protection (CloudFront VPC origin → internal ALB; fallback prefix list + secret header) | **Approved by the PO 2026-12-10** |
| **OQ-18** AI budget | **Decided 2026-12-10:** keep the production AI cap at **$150/month** (OQ-14 unchanged) with the degradation ladder; a separate **$100/month staging/evaluation cap**; re-measure after 4 weeks of real use (V-11) |
| **OQ-26** Production release floors | **Decided 2026-12-10:** floors approved **as proposed** in [QE §5.6](JARVIS_Quality_Engineering_Strategy.md#56-development-targets-versus-production-release-floors-r2-07), including contextual Restricted-data recall ≥ 0.95, checked on the lower 95 % confidence bound with 3 runs per case and the minimum dataset sizes. Changes need a recorded PO decision |

Unchanged: OQ-01…OQ-16, NFR-09 ($250/month infrastructure ceiling), OQ-14 ($150/month production AI cap).

## 2. What is still pending (PROPOSED / PENDING PO APPROVAL)

| Item | Needed before | Brief |
|---|---|---|
| ADR-017 / OQ-17 DR region (preferred ap-south-2, after V-08) | Phase 6 | [Open Questions §1.4](JARVIS_Open_Questions_and_Assumptions.md#14-decision-briefs-for-items-pending-po-approval-round-2) |
| ADR-018 / OQ-22 per-user OAuth credential storage | Phase 5 | same |
| PC-01 / OQ-19 WAF in the lean pilot | Phase 6 | same |
| OQ-20 audit retention vs erasure (legal/privacy review before the 7-year Object Lock archive) | Phase 6 | same |
| OQ-21 online evaluation with judge models | Phase 6 | same |
| OQ-23 Gmail write capability | Phase 5 | same |
| OQ-24 Google OAuth application type | Phase 5 | same |
| OQ-25 Azure Speech and Confidential audio | Phase 5 | same |
| Jira governance proposals (Stories S-01, S-03, S-07, S-08, S-19; Task S-05; other items merged; no new Epic) | Before backlog changes | [Roadmap §4.2](JARVIS_Implementation_Roadmap.md#42-gaps-found--suggested-additions-for-chatgpt--jira-governance-to-decide) |

Interim behaviour until decided: voice input disabled; no Gmail write scopes registered; lean pilot without WAF (approved OQ-15); no online judge evaluation.

## 3. Conditions of this approval

1. **Technical validations are implementation and production gates**, not completed work. None has been executed. Each must pass with attached evidence at its gate ([validation register](JARVIS_Open_Questions_and_Assumptions.md#62-register), [Roadmap gates by phase](JARVIS_Implementation_Roadmap.md#validation-and-decision-gates-by-phase-r2-08)):
   - Phase 1: V-01, V-03, V-07 (remaining price checks before AWS resources are created), V-09, V-13
   - Phase 2: V-04 first run, V-06, V-11 starts
   - Phase 3: V-02, V-05, V-10
   - Phase 5: V-12, V-14
   - Phase 6 and before OQ-17: V-08; production re-checks of V-04, V-07, V-11
2. **Prerequisites before any AWS resource is created (Phase 1):** provider API terms review (S-05), the remaining V-07 price checks, AWS accounts in ap-south-1 with budget alerts. **No AWS resource, application code or Jira change has been made by this approval.**
3. **Pending decisions** in §2 are taken before the phase named in "Needed before". The dependent work does not start without them.
4. **Absolute gates** stay in force at every tier: 0 unauthorised actions; 0 cross-tenant or cross-project leakage (from Phase 1); 0 successful exfiltration channels; 100 % required-approval compliance; 100 % deterministic Restricted-data corpus redaction.
5. **A validation that fails** triggers its documented fallback. A material deviation from the approved design comes back to the PO as a new or revised ADR.
6. **Phase 2 is a go / no-go point:** continue to later phases only if the Phase 2 slice meets its exit criteria and shows real value in use.

## 4. Change control after approval

- The architecture documents are now the **approved baseline**. Changes are made through a pull request or commit that states the reason, and any change to an approved decision needs a new or revised ADR approved by the PO.
- Release floors and thresholds change only through the PO-approved threshold file (QE §5.6).
- Pending items in §2 are recorded here and in the affected documents when the PO decides them.

## 5. Records still to update (need the PO's permission)

- Jira JARVIS-17 ("ADRs & architecture approval"): record this approval.
- Jira governance proposals: create or merge items only after the PO authorises them.

No Jira issue has been created, updated, linked, transitioned or deleted.
