# JARVIS – S-05 Provider Terms Review Checklist

| Field | Value |
|---|---|
| Version | 1.0 (template, not yet filled in) |
| Date | 2026-12-10 |
| Owner | Product Owner (reviewer and decision) |
| Prepared by | Claude (Solution Architect) |
| Supports | OQ-05 condition ("up to Confidential → Anthropic and OpenAI, **after review of their API terms**"); Phase 1 prerequisite in the [Approval Record](../architecture/JARVIS_Architecture_Approval_Record.md) §3 |
| Must be complete before | Any real Confidential data is sent to a provider (Phase 2). Azure part: before OQ-25 (Phase 5) |
| Status | **Not started** |

> This is a practical business review of published provider terms, not legal advice. The formal legal/privacy review (DPDP Act) is still arranged by the PO before go-live (OQ-11, OQ-20).

## 1. Scope

| Provider | JARVIS use | Highest data class sent | Decision it supports | Needed before |
|---|---|---|---|---|
| **Anthropic** (Claude API) | Primary chat and agent models (Haiku, Sonnet, Opus); built-in **web search** tool (OQ-13) | Confidential (Restricted redacted) | OQ-05 | Phase 2 |
| **OpenAI** (API platform) | Fallback chat models; **likely embedding provider** (see §6) | Confidential | OQ-05, OQ-06 | Phase 2 (embeddings: Phase 3) |
| **Microsoft Azure AI Speech** | Voice input (English, Tamil) – **disabled for Release 1** | Confidential audio (cannot be redacted) | OQ-25, V-14 | Phase 5 (optional now) |

## 2. How to do the review (about 2–3 hours)

1. Sign in to each provider's console with the **business account** JARVIS will use (not a personal account).
2. Open each document in §3, and **save a dated PDF copy** under `docs/governance/evidence/S-05/` (for example `2026-12-15_anthropic_commercial_terms.pdf`). Terms change, so the dated copy is the evidence.
3. For each question in §4, write the finding and the document and section you found it in.
4. Mark each line **OK**, **OK with condition** or **Not OK**.
5. Record the outcome in §7 and sign it off. I then update OQ-05's condition and the Approval Record.

## 3. Documents to read

The addresses below are the known locations of each provider's documents. Check that each page shows the current version and its effective date.

| Provider | Document | Where |
|---|---|---|
| Anthropic | Commercial Terms of Service (API) | https://www.anthropic.com/legal/commercial-terms |
| Anthropic | Usage Policy | https://www.anthropic.com/legal/aup |
| Anthropic | Privacy / data retention for API customers | https://privacy.anthropic.com |
| Anthropic | Data Processing Addendum (DPA) and subprocessors | Linked from the Commercial Terms and the Trust Center: https://trust.anthropic.com |
| Anthropic | Pricing and feature docs (web search, prompt caching) | https://docs.anthropic.com and https://www.anthropic.com/pricing |
| OpenAI | Services Agreement (API / business) | https://openai.com/policies/services-agreement |
| OpenAI | Business data privacy | https://openai.com/enterprise-privacy |
| OpenAI | API data controls and retention | https://platform.openai.com/docs/guides/your-data |
| OpenAI | Usage Policies | https://openai.com/policies/usage-policies |
| OpenAI | Data Processing Addendum | https://openai.com/policies/data-processing-addendum |
| OpenAI | Trust / security portal | https://trust.openai.com |
| Microsoft | Data, privacy and security for Azure AI Speech | https://learn.microsoft.com (search "Azure AI Speech data privacy security") |
| Microsoft | Microsoft Product Terms and DPA | https://www.microsoft.com/licensing/terms |

## 4. Checklist (Anthropic and OpenAI)

Fill in one column per provider. "Acceptable" is what JARVIS needs for OQ-05; a "Not OK" answer goes to §7.

### A. Use of our data

| # | Question | Acceptable | Anthropic | OpenAI |
|---|---|---|---|---|
| A1 | Are API inputs and outputs used to **train** models by default? | No (or an opt-out we can switch on and record) | | |
| A2 | Is there any setting or programme (feedback, safety research) that could make our data eligible for training? How is it switched off? | Off by default, or switchable and recorded | | |
| A3 | Who owns the inputs and outputs? | Customer owns inputs; customer has rights to outputs | | |
| A4 | Is our data treated as **confidential** under the terms? | Yes | | |

### B. Retention and logging

| # | Question | Acceptable | Anthropic | OpenAI |
|---|---|---|---|---|
| B1 | How long are prompts and outputs kept by default? | A stated, limited period (e.g. ≤ 30 days) | | |
| B2 | Is longer retention possible for trust and safety (flagged content)? For how long? | Stated and limited | | |
| B3 | Is **zero data retention** (or reduced retention) available, and for which account types? | Nice to have; record availability | | |
| B4 | Retention for features JARVIS uses: prompt caching, web search, files, batch | Stated; no long-term storage | | |
| B5 | Can we delete stored data (files, logs) on request? | Yes | | |

### C. Location and transfers

| # | Question | Acceptable | Anthropic | OpenAI |
|---|---|---|---|---|
| C1 | Where is the data processed and stored (countries/regions)? | Recorded. Processing outside India is allowed under the DPDP Act unless the country is restricted by the Government; note it for the legal review | | |
| C2 | Is any regional or data-residency option available? | Record availability (not required for Release 1) | | |
| C3 | For web search: is the search query sent to a third-party search provider? | Recorded; only redacted query text is sent (JARVIS Integration §4.4) | | – |

### D. Contract and compliance

| # | Question | Acceptable | Anthropic | OpenAI |
|---|---|---|---|---|
| D1 | Is a **DPA** available, and does it apply automatically or need signing? | Yes; signed or accepted, with a copy saved | | |
| D2 | Is a **subprocessor list** published, with change notices? | Yes | | |
| D3 | **Breach notification** commitment and time limit | Stated (e.g. "without undue delay") | | |
| D4 | Security certifications (SOC 2 Type II, ISO 27001) | At least one current report or certificate | | |
| D5 | Any restriction on **commercial use** or on reselling JARVIS later (Phase 7)? | No blocking restriction; note any conditions | | |

### E. Permitted use for JARVIS

| # | Question | Acceptable | Anthropic | OpenAI |
|---|---|---|---|---|
| E1 | Does the usage policy allow an internal business assistant that **summarises business data** and **drafts content**? | Yes | | |
| E2 | Does it allow **agents that take actions** in other systems with human approval (Jira, GitHub)? Any extra requirements? | Yes; record any human-in-the-loop requirement (JARVIS already has approvals) | | |
| E3 | Rules on processing **personal data of other people** (staff, Cow Bank friends, customers) | Allowed with our own notice and lawful basis; note obligations | | |
| E4 | Disclosure duties (telling users they are talking to AI) | Record; JARVIS UI will say so | | |

### F. Account, keys and spend controls

| # | Question | Acceptable | Anthropic | OpenAI |
|---|---|---|---|---|
| F1 | Can we create **separate workspaces/projects** for dev, staging and production? | Yes | | |
| F2 | Can the console enforce **MFA/SSO** for admins? | Yes | | |
| F3 | Can we set **spend limits** per workspace/project (backstop above the $150 production and $100 staging caps)? | Yes, or record the gap for V-07 | | |
| F4 | API key scoping and rotation | Keys per environment; revocable | | |

## 5. Azure AI Speech (Phase 5, optional now)

Only needed before OQ-25 is decided. Voice stays disabled until then.

| # | Question | Acceptable | Finding |
|---|---|---|---|
| Z1 | Is **real-time** recognition audio or transcript stored by Microsoft? For how long? | Not stored, or stored briefly with a stated limit | |
| Z2 | Can audio and transcript **logging** be switched off for our resource? | Yes | |
| Z3 | Is audio used to improve Microsoft's models? | No | |
| Z4 | Region: is Central India (or another India region) available for English and **Tamil** real-time recognition? | Yes | |
| Z5 | DPA and subprocessors under the Microsoft Product Terms | Applies to our subscription | |

## 6. Gap found while preparing this checklist

**Embedding provider not named.** OQ-06 chose a "hosted embedding API, consistent with OQ-05", but the documents don't name the provider. Anthropic doesn't offer its own embeddings endpoint. So:

- **If OpenAI embeddings are used**, they are covered by this review and by OQ-05. *(Recommended, simplest.)*
- **If another provider is used** (for example Voyage AI, which Anthropic recommends), it is a third provider outside OQ-05 and needs its own terms review and a PO decision.

Please confirm the choice when you sign off §7.

## 7. Outcome and sign-off

| Provider | Result | Conditions or follow-ups | Evidence saved |
|---|---|---|---|
| Anthropic | ☐ OK ☐ OK with conditions ☐ Not OK | | |
| OpenAI | ☐ OK ☐ OK with conditions ☐ Not OK | | |
| Embedding provider | ☐ OpenAI ☐ Other: ________ | | |
| Azure AI Speech (Phase 5) | ☐ Not reviewed yet ☐ OK ☐ Not OK | | |

**If a provider is "Not OK":** limit it to Internal and Public data, keep it as fallback only, or choose another provider. Any of these changes OQ-05 and needs a recorded PO decision.

Reviewed by (PO): ______________________ Date: ____________
