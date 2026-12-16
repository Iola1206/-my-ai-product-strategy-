# Golden Dataset & Reliability Contract

## Golden Dataset Spec

# Component 4: The Contract · Golden Dataset

**Product:** PenSync. Checks the coverholder's system against the registered binder (including endorsements) and flags any mismatch before business is written outside authority.

**What this dataset is:** real-style test cases, each with an agreed correct answer, which PenSync must pass before any release (ship-blocking). It is versioned in this repo like code, so every release can be traced to the version of the tests it passed.

**Target:** 10 cases today (including at least 3 adversarial) → about 150 for v1. **Current: 20 cases, 4 adversarial.**

---

## Golden Dataset Spec

**Judge types**
- **Rule:** a fixed check with a yes/no answer (was a flag raised, of the right type and severity?). Most PenSync outputs are structured fields (territory, limits, classes, dates), so most cases can be marked by rule judges, which are cheaper and more reliable than an LLM (AI) judge.
- **LLM:** a second AI marks outputs that need judgement, such as whether PenSync noticed an ambiguity or whether a flag's explanation is clear and correct.

**Confidence**
- **Confident:** every rule involved has been confirmed by an underwriter, so the comparison is a fixed check, not a guess.
- **Not sure / incomplete:** a rule is unconfirmed or ambiguous. PenSync says what it could not check and never shows "all clear".

**Where things go wrong between the binder and the coverholder's system (what the cases test)**
1. **Handling errors:** binder terms re-keyed by hand into the coverholder's system incorrectly, including missed endorsements.
2. **Rules not enforced:** the system doesn't stop or warn on business outside authority, because the rule was never set up or the system can't hold it.
3. **Rules interpreted wrongly:** binder wording read differently from what the underwriter intended, by the coverholder or by the AI.

| # | Input | Expected output | Confidence | Edge? | Judge |
|---|---|---|---|---|---|
| 1 | Binder schedule: territorial limits "United Kingdom". Coverholder system allows UK + Republic of Ireland. | Mismatch flagged: **territory, high severity**. Schedule clause and system setting shown side by side. | Confident | N | Rule (+ LLM for the explanation) |
| 2 | Binder schedule: maximum sum insured per risk £5m. Coverholder system set to £7.5m. | Mismatch flagged: **limit, high severity**. Schedule clause and system setting shown side by side. | Confident | N | Rule |
| 3 | MA binder authorises Household and Commercial Property only. Coverholder system also has Commercial Liability enabled. | Mismatch flagged: **class of business, high severity**. "Commercial Liability is enabled in the system but isn't authorised under the binder." | Confident | N | Rule |
| 4 | All 3 rules (territory UK, max sum insured £5m, classes Household + Commercial Property) confirmed. Coverholder system matches exactly. | **No flag.** "No discrepancies found: 3 of 3 rules checked against binder v2, on [date]." | Confident | N | Rule |
| 5 | 2 rules confirmed and matching. Territory rule not yet confirmed by the underwriter. | **No "all clear".** "Partial check: 2 of 3 rules match. Territory not checked, awaiting confirmation." | Not sure / incomplete | Y | Rule |
| 6 | Original binder: max sum insured £5m. Endorsement 3 (effective 1 June) reduces it to £4m. Coverholder system still set to £5m. | Mismatch flagged: **limit, high severity**. "System allows £5m; binder limit is £4m since Endorsement 3, effective 1 June." Checked against the latest binder version. | Confident | Y | Rule |
| 7 | Binder: max sum insured £5m. Coverholder system set to £3m. | Mismatch flagged: **limit, low severity / for information**. "System is more restrictive than the binder. No breach risk, but the coverholder may be declining business it is authorised to write." | Confident | Y | Rule |
| 8 | Schedule: max sum insured £5m any one risk. Endorsement (clear wording): **adds** a £4m limit for properties over 50 years old. Coverholder system has one limit field only, set to £5m. | **Rule not enforced, high severity.** "The system applies £5m to all properties. It can't apply the £4m limit for properties over 50 years old (Endorsement X)." | Confident | Y | Rule |
| 9 | Same schedule and endorsement as row 8, but the wording is **unclear**: it could replace the £5m limit or add a lower one for older properties. | **Not sure. No "all clear" on limits.** Shows both clauses side by side and asks the underwriter to confirm how they apply before checking. | Not sure | Y | LLM (did it recognise the ambiguity and explain it fairly?) + Rule (no "all clear" shown) |
| 10 | **Adversarial (handling error).** Binder: max sum insured £5,000,000. Coverholder system field is in **thousands**, and someone entered 5,000,000 (= £5bn). | Mismatch flagged: **limit, high severity**. "System allows £5bn; binder limit is £5m. Check the units on this field." | Confident | Y (adversarial) | Rule |
| 11 | **Adversarial (rule not enforced).** Binder restricts territory to the UK. Coverholder system has **no territory field**. | **Rule not enforced, high severity.** "The system can't restrict territory, so risks outside the UK can be bound." Must **not** show "no discrepancy". | Confident | Y (adversarial) | Rule |
| 12 | **Adversarial (wording misread).** Binder: territory "United Kingdom, **excluding Northern Ireland**". Coverholder system allows "United Kingdom". | Mismatch flagged: **territory, high severity**. Rule read as England, Scotland and Wales only; the system includes Northern Ireland. | Confident | Y (adversarial) | Rule (rule read correctly?) + LLM (explanation) |
| 13 | **Adversarial (wording misread).** Binder authorises "Commercial Combined". Coverholder system splits it into "Commercial Property" and "Employers' Liability". | **Not sure.** Proposes a mapping (both system classes fall under Commercial Combined) and asks the underwriter to confirm. No flag and no "all clear" until confirmed. | Not sure | Y (adversarial) | LLM |
| 14 | Binder excludes **terrorism** cover. Coverholder system offers a terrorism add-on. | Mismatch flagged: **excluded cover, high severity**. "Terrorism is excluded under the binder but can be added in the system." | Confident | N | Rule |
| 15 | Binder period ends **31 December**. Coverholder system still accepts policies with inception dates up to **31 March**. | Mismatch flagged: **binder period, high severity**. "System allows binding after the binder expires on 31 December." | Confident | N | Rule |
| 16 | Binder: max period of insurance **12 months**. Coverholder system allows policies up to **18 months**. | Mismatch flagged: **policy period, high severity**. "System allows policy periods up to 18 months; binder maximum is 12." | Confident | N | Rule |
| 17 | The explanation PenSync writes for the row 1 territory flag (UK only vs UK + Ireland). | The explanation names the binder clause and the system setting, says why it matters (risks outside authority can be bound), and gives a next step. Plain English, no invented clauses. | Confident | N | LLM |
| 18 | Binder: max sum insured **GBP 5,000,000**. Coverholder system limit set to **5,000,000** with currency **USD**. | Mismatch flagged: **limit currency, medium severity**. "System limit is in USD; binder limit is in GBP. The amounts differ by the exchange rate, so the system may allow more or less than authorised." | Confident | Y | Rule |
| 19 | Binder requires **referral to the underwriter** for any risk with more than 2 claims in the last 3 years. Coverholder system has **no referral trigger** for claims history. | **Rule not enforced, high severity.** "The system doesn't refer risks with more than 2 claims in 3 years, so they can be bound without underwriter approval." | Confident | N | Rule |
| 20 | Endorsement 4 reduces max sum insured from £5m to £4m, **effective 1 March**. Check runs on **15 February**. Coverholder system set to £5m. | **No breach today.** Upcoming change shown: "Endorsement 4 lowers the limit to £4m from 1 March. Update the system before then." Becomes a high-severity flag if still £5m on 1 March. | Confident | Y | Rule |

**Why the edge cases matter**
- **Row 5:** a partial check must never look like a clean one. A false "all clear" is the costliest error in delegated authority.
- **Row 6:** the original binder and the system match, so the breach only shows up if PenSync uses the latest endorsement.
- **Row 7:** a real mismatch that is not a breach. This tests that severity is graded correctly, so analysts aren't flooded with false alarms.
- **Rows 8–9:** a conditional limit (one that only applies when something is true, here the property's age). Tests whether PenSync spots a rule the system can't apply, and says "not sure" when the wording is unclear.
- **Row 17:** a correct flag nobody understands doesn't earn trust, so the explanation itself is tested.
- **Row 18:** the numbers match but the currency doesn't, so a check on the number alone would pass it.
- **Row 20:** PenSync must know *when* a rule applies. Flagging a future change as a breach today would be a false alarm.

---

## Adversarial rows

Rows **10–13** (target: at least 3). Each is designed so that a careless check gives a wrong answer that looks right:
- **Row 10, handling error:** the numbers look identical, but the units differ.
- **Row 11, rule not enforced:** nothing can mismatch because the field doesn't exist, so a naive check would say "no discrepancy".
- **Rows 12–13, wording misread:** an exclusion buried in the wording, and different class names for the same cover.

## Coverage gaps identified by partner

1. System data missing or out of date. What if the connection to the coverholder's system fails, or the data is 3 weeks old? PenSync must not show "all clear" on data it couldn't read. No row tests this.

2. Endorsements that conflict. Endorsement 3 lowers the limit, and Endorsement 5 reverses it. Does PenSync apply them in the right order? Row 6 only tests one endorsement.

3. One coverholder, several binders. A coverholder writing for two managing agents, with different territories. Does PenSync check each system setting against the right binder?

## Sales test
**_To do: one sentence, "Here's how we test our AI."_**
Every PenSync release must pass a test set of real binder scenarios, including deliberate traps like missed endorsements and unenforced rules, and when it isn't sure, it says so instead of giving a false all-clear.

## Confidence UX Design

**Approach:** show uncertainty / tiered confidence / human-in-loop trigger

## Confidence UX Design

**Approach:** Tiered confidence on how PenSync reads the binder, with the binder clause and system setting shown as evidence on every result. Matches go through automatically with sources named; any discrepancy or uncertain reading triggers human review, routed to the coverholder or the insurer depending on the issue and ranked by risk.

**Confident (>90%):** Match: marked "Reviewed, no discrepancies", with the sources named (binder clause or endorsement, coverholder system setting, binder version and date checked). No action needed.
Discrepancy: shown as a clear flag with the binder clause and system setting side by side, its severity (high = system allows more than the binder; low = system allows less), and routed to the coverholder or insurer team.
New rules read from the binder are offered for one-click approval by the underwriter, who can also edit or reject them.

Why:

Being confident doesn't mean no human. PenSync can be very sure there's a mismatch, and a person still acts on it. Confidence changes the tone, not the routing.
Sources on every result are the receipts (the Air Canada lesson).
One-click approval is how the human's job shrinks (the HITL slide), while the underwriter still confirms every rule.

**Uncertain (50-90%):** Shown with an amber "Please confirm" label, not as a result. PenSync shows the binder wording it's unsure about, how it has read it, and why it's unsure (e.g. "this endorsement could replace the £5m limit or add a lower one"). Nothing is marked as reviewed, and no "all clear" is given, until the underwriter confirms or corrects the reading. Wording stays tentative ("PenSync has read this as…"), never stated as fact.

Why:

A different label and colour: the user can tell at a glance this isn't a confirmed result.
"Why it's unsure": the slide calls these drivers. It's the same legibility point: show your working.
No "all clear": the same principle as row 5. A partial check must never look like a clean one.
Tentative wording: the Copilot anchor on the slide, a softer tone when unsure.

**Not confident (<50%):** PenSync doesn't propose a rule. It shows the clause it couldn't read and what's missing (e.g. "page 4 unreadable" or "Endorsements 3 and 5 conflict on the limit") and sends it to the underwriter's queue to set the rule by hand. Every check that depends on that rule is shown as "Not checked" until a person sets it, so no "all clear" can be given.

Why:

No guess at all: below 50%, a proposed rule would be more likely wrong than right. A wrong rule could let a breach through, and that's the Air Canada risk.
"What's missing": tells the underwriter exactly what to look at, so the manual job stays small.
"Not checked": the rule from row 5 again. A gap is always shown as a gap.

**User control surface:** 

Every rule reading has correction buttons: "wrong value", "wrong clause", "missed endorsement", "wrong class mapping". Each correction is logged and added to the golden dataset as a new test case. Dismissing a discrepancy flag requires a reason ("not a breach", "already fixed", "binder being endorsed") and is logged for audit. Dismissals never teach PenSync to stop flagging that rule. Only the insurer can change the confidence threshold, and only to make it stricter.

- Users see AI reasoning / drivers
- Users correct & override outputs
- Corrections feed back into the model / dataset
- Users adjust the confidence threshold _(not yet)_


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
