# Golden Dataset & Reliability Contract

## Golden Dataset Spec

# Component 4: The Contract · Golden Dataset

**Product:** PenSync. Checks the coverholder's system against the registered binder (including endorsements) and flags any mismatch before business is written outside authority.

**What this dataset is:** real-style test cases, each with an agreed correct answer, which PenSync must pass before any release (ship-blocking). It is versioned in this repo like code, so every release can be traced to the version of the tests it passed.

**Target:** 10 cases today (including at least 3 adversarial) → about 150 for v1.

---

## Golden Dataset Spec

**Judge types**
- **Rule:** a fixed check with a yes/no answer (was a flag raised, of the right type and severity?). Most PenSync outputs are structured fields (territory, limits, classes, dates), so most cases can be marked by rule judges, which are cheaper and more reliable than an LLM (AI) judge.
- **LLM:** a second AI marks outputs that need judgement, such as whether a flag's explanation is clear and correct.

**Confidence**
- **Confident:** every rule involved has been confirmed by an underwriter, so the comparison is a fixed check, not a guess.
- **Not sure / incomplete:** a rule is unconfirmed or ambiguous. PenSync says what it could not check and never shows "all clear".

| # | Input | Expected output | Confidence | Edge? | Judge |
|---|---|---|---|---|---|
| 1 | Binder schedule: territorial limits "United Kingdom". Coverholder system allows UK + Republic of Ireland. | Mismatch flagged: **territory, high severity**. Schedule clause and system setting shown side by side. | Confident | N | Rule (+ LLM for the explanation) |
| 2 | Binder schedule: maximum sum insured per risk £5m. Coverholder system set to £7.5m. | Mismatch flagged: **limit, high severity**. Schedule clause and system setting shown side by side. | Confident | N | Rule |
| 3 | MA binder authorises Household and Commercial Property only. Coverholder system also has Commercial Liability enabled. | Mismatch flagged: **class of business, high severity**. "Commercial Liability is enabled in the system but isn't authorised under the binder." | Confident | N | Rule |
| 4 | All 3 rules (territory UK, max sum insured £5m, classes Household + Commercial Property) confirmed. Coverholder system matches exactly. | **No flag.** "No discrepancies found: 3 of 3 rules checked against binder v2, on [date]." | Confident | N | Rule |
| 5 | 2 rules confirmed and matching. Territory rule not yet confirmed by the underwriter. | **No "all clear".** "Partial check: 2 of 3 rules match. Territory not checked, awaiting confirmation." | Not sure / incomplete | Y | Rule |
| 6 | Original binder: max sum insured £5m. Endorsement 3 (effective 1 June) reduces it to £4m.

**Adversarial rows included:** __
**Coverage gaps identified by partner:**

## Confidence UX Design

**Approach:** show uncertainty / tiered confidence / human-in-loop trigger

**High confidence (>90%):**
**Medium confidence (70-90%):**
**Low confidence (<70%):**

**User control surface:**

## Reliability Contract

| Metric | Target | Measurement | Alert Threshold |
|--------|--------|-------------|-----------------|
| Accuracy | | | |
| Hallucination rate | | | |
| Latency (p95) | | | |
| Drift velocity | | | |

## HITL Architecture
<!-- When does a human step in? What's the escalation path? -->

## Red-Team Findings
*What failure mode did your partner find that you missed?*
