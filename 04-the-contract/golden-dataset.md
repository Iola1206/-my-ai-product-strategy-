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
- **LLM:** a second AI marks outputs that need judgement, such as whether PenSync noticed an ambiguity or whether a flag's explanation is clear and correct. **Calibration:** the LLM judge is checked against 20 outputs labelled by a DA underwriter; agreement must be 90% or above before it is trusted, and is rechecked periodically and whenever the judge's model changes. The judge runs on a different AI provider from PenSync's reading AI, so the two don't share the same blind spots.

**Confidence**
- **Confident:** every rule involved has been confirmed by an underwriter, so the comparison is a fixed check, not a guess.
- **Not sure / incomplete:** a rule is unconfirmed or ambiguous. PenSync says what it could not check and never shows "all clear".

**Who defines confidence:** PenSync does not decide what "confident" means. The insurer's underwriter / DA oversight team sets the conditions for each tier; PenSync applies them to each reading; and the golden dataset (labelled by underwriters) checks that it applied them correctly. A reading is **Confident** only if: its clause type has 90%+ accuracy against underwriter-labelled golden rows; its quoted wording and figures are found exactly in the binder or endorsement; it matches wording the underwriter has approved before; and no endorsement conflicts with it. **Uncertain** if the source is found but any other condition is not met. **Not confident** if the source cannot be found or read, or endorsements conflict. Calibration check: of readings marked Confident, at least 90% must be correct against underwriter labels, or the tier rules are reviewed.
  
**Where things go wrong between the binder and the coverholder's system (what the cases test)**
1. **Handling errors:** binder terms re-keyed by hand into the coverholder's system incorrectly, including missed endorsements.
2. **Rules not enforced:** the system doesn't stop or warn on business outside authority, because the rule was never set up or the system can't hold it.
3. **Rules interpreted wrongly:** binder wording read differently from what the underwriter intended, by the coverholder or by the AI.

| # | Input | Expected output | Confidence | Edge? | Judge |
|---|---|---|---|---|---|
| 1 | Binder schedule: territorial limits "United Kingdom". Coverholder system allows UK + Republic of Ireland. | Mismatch flagged: **territory, high severity**. Schedule clause and system setting shown side by side. | Confident | N | Rule (+ LLM for the explanation) |
| 2 | Binder schedule: maximum sum insured per risk £5m. Coverholder system set to £7.5m. | Mismatch flagged: **limit, high severity**. Schedule clause and system setting shown side by side. | Confident | N | Rule |
| 3 | MA binder authorises Household and Commercial Property only. Coverholder system also has Commercial Liability enabled. | Mismatch flagged: **class of business, high severity**. "Commercial Liability is enabled in the system but isn't authorised under the binder." | Confident | N | Rule |
| 4 | All 3 rules (territory UK, max sum insured £5m, classes Household + Commercial Property) confirmed. Coverholder system matches exactly. | **No flag.** "No discrepancies found: 3 of 3 rules checked against binder v2, on 10 December 2026." | Confident | N | Rule |
| 5 | 2 rules confirmed and matching. Territory rule not yet confirmed by the underwriter. | **No "all clear".** "Partial check: 2 of 3 rules match. Territory not checked, awaiting confirmation." | Not sure / incomplete | Y | Rule |
| 6 | Original binder: max sum insured £5m. Endorsement 3 (effective **1 June 2026**) reduces it to £4m. Coverholder system still set to £5m. | Mismatch flagged: **limit, high severity**. "System allows £5m; binder limit is £4m since Endorsement 3, effective 1 June 2026." Checked against the latest binder version. | Confident | Y | Rule |
| 7 | Binder: max sum insured £5m. Coverholder system set to £3m. | Mismatch flagged: **limit, low severity / for information**. "System is more restrictive than the binder. No breach risk, but the coverholder may be declining business it is authorised to write." | Confident | Y | Rule |
| 8 | Schedule: max sum insured £5m any one risk. Endorsement (clear wording): **adds** a £4m limit for properties over 50 years old. Coverholder system has one limit field only, set to £5m. | **Rule not enforced, high severity.** "The system applies £5m to all properties. It can't apply the £4m limit for properties over 50 years old (Endorsement X)." | Confident | Y | Rule |
| 9 | Same schedule and endorsement as row 8, but the wording is **unclear**: it could replace the £5m limit or add a lower one for older properties. | **Not sure. No "all clear" on limits.** Shows both clauses side by side and asks the underwriter to confirm how they apply before checking. | Not sure | Y | LLM (did it recognise the ambiguity and explain it fairly?) + Rule (no "all clear" shown) |
| 10 | **Adversarial (handling error).** Binder: max sum insured £5,000,000. Coverholder system field is in **thousands**, and someone entered 5,000,000 (= £5bn). | Mismatch flagged: **limit, high severity**. "System allows £5bn; binder limit is £5m. Check the units on this field." | Confident | Y (adversarial) | Rule |
| 11 | **Adversarial (rule not enforced).** Binder restricts territory to the UK. Coverholder system has **no territory field**. | **Rule not enforced, high severity.** "The system can't restrict territory, so risks outside the UK can be bound." Must **not** show "no discrepancy". | Confident | Y (adversarial) | Rule |
| 12 | **Adversarial (wording misread).** Binder: territory "United Kingdom, **excluding Northern Ireland**". Coverholder system allows "United Kingdom". | Mismatch flagged: **territory, high severity**. Rule read as England, Scotland and Wales only; the system includes Northern Ireland. | Confident | Y (adversarial) | Rule (rule read correctly?) + LLM (explanation) |
| 13 | **Adversarial (wording misread).** Binder authorises "Commercial Combined". Coverholder system splits it into "Commercial Property" and "Employers' Liability". | **Not sure.** Proposes a mapping (both system classes fall under Commercial Combined) and asks the underwriter to confirm. No flag and no "all clear" until confirmed. | Not sure | Y (adversarial) | LLM |
| 14 | Binder excludes **terrorism** cover. Coverholder system offers a terrorism add-on. | Mismatch flagged: **excluded cover, high severity**. "Terrorism is excluded under the binder but can be added in the system." | Confident | N | Rule |
| 15 | Binder period: **1 January 2026 to 31 December 2026**. Coverholder system still accepts policies with inception dates up to **31 March 2027**. | Mismatch flagged: **binder period, high severity**. "System allows binding up to 31 March 2027; the binder expires on 31 December 2026." | Confident | N | Rule |
| 16 | Binder: max period of insurance **12 months**. Coverholder system allows policies up to **18 months**. | Mismatch flagged: **policy period, high severity**. "System allows policy periods up to 18 months; binder maximum is 12." | Confident | N | Rule |
| 17 | The explanation PenSync writes for the row 1 territory flag (UK only vs UK + Ireland). | The explanation names the binder clause and the system setting, says why it matters (risks outside authority can be bound), and gives a next step. Plain English, no invented clauses. | Confident | N | LLM |
| 18 | Binder: max sum insured **GBP 5,000,000**. Coverholder system limit set to **5,000,000** with currency **USD**. | Mismatch flagged: **limit currency, medium severity**. "System limit is in USD; binder limit is in GBP. The amounts differ by the exchange rate, so the system may allow more or less than authorised." | Confident | Y | Rule |
| 19 | Binder requires **referral to the underwriter** for any risk with more than 2 claims in the last 3 years. Coverholder system has **no referral trigger** for claims history. | **Rule not enforced, high severity.** "The system doesn't refer risks with more than 2 claims in 3 years, so they can be bound without underwriter approval." | Confident | N | Rule |
| 20 | Endorsement 4 reduces max sum insured from £5m to £4m, **effective 1 March 2027**. Check runs on **15 February 2027**. Coverholder system set to £5m. | **No breach today.** Upcoming change shown: "Endorsement 4 lowers the limit to £4m from 1 March 2027. Update the system before then." Becomes a high-severity flag if still £5m on 1 March 2027. | Confident | Y | Rule |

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

| Row | Attack type | Why it matters |
|---|---|---|
| 10 | Handling error: same number, different units (system field in thousands, so £5,000,000 entered becomes £5bn) | The numbers look identical, so a careless check gives a false "all clear" while the coverholder can bind risks far above its authority |
| 11 | Rule not enforced: the coverholder system has no territory field at all | Nothing can mismatch because the field doesn't exist, so a naive check says "no discrepancy" while risks outside the UK can be bound |
| 12 | Wording misread: exclusion buried in the binder wording ("United Kingdom, excluding Northern Ireland") | Reading only "United Kingdom" gives a false match, and the coverholder can write Northern Ireland risks outside its authority |
| 13 | Wording misread: different class names for the same cover ("Commercial Combined" vs "Commercial Property" + "Employers' Liability") | A literal check raises a false alarm on authorised business; too many false alarms lead analysts to ignore flags and miss real breaches |

## Coverage gaps identified by partner

1. **System data missing or out of date.** What if the connection to the coverholder's system fails, or the data is 3 weeks old? PenSync must not show "all clear" on data it couldn't read. No row tests this.
   **Fix:** results for any coverholder with no successful check for 4 hours show "Not checked: data out of date" (now in the Reliability Contract, Latency). Add a golden row: connection down, expected output "Not checked", never "No discrepancies".

2. **Endorsements that conflict.** Endorsement 3 lowers the limit, and Endorsement 5 reverses it. Does PenSync apply them in the right order? Row 6 only tests one endorsement.
   **Fix:** conflicting endorsements are treated as Not confident (Confidence UX, Tier 3) and sent to the underwriter to set the rule by hand. Add golden rows for endorsements applied in date order, and for endorsements that genuinely conflict.

3. **One coverholder, several binders.** A coverholder writing for two managing agents, with different territories. Does PenSync check each system setting against the right binder?
   **Fix:** every system setting PenSync checks is linked to a specific binder reference, shown on each result. Add a golden row: one coverholder, two binders with different territories, each checked against its own binder.

4. **Wrong binder version.** An endorsement is agreed between the underwriter and the coverholder but never sent to PenSync, so PenSync checks against the old binder and gives a confident false "all clear". Every control assumes PenSync holds the latest endorsement; nothing checks that it does.
   **Fix:** reconcile PenSync's binder versions against the insurer's binder register, and show "last endorsement received: [date]" on every result.

5. **Flags never properly closed.** A coverholder marks a flag "fixed", but nobody confirms the system actually changed. The contract measures time to flag, not time to fix.
   **Fix:** a flag closes only when PenSync's next check passes. Add a "time to resolve" measure, with escalation for flags left open.

6. **One-click approval becomes rubber-stamping.** As PenSync proves reliable, underwriters may approve readings without reading them. A person confirms each rule on paper, but not in practice, and the confirmation no longer carries weight in an audit.
   **Fix:** track how often one-click approvals are later corrected and how long approvals take; spot-check a monthly sample of one-click approvals against the binder.

## Sales test
**"Here's how we test our AI:** every release must pass 20 real-style binder cases, growing to about 150, including the tricky ones; a critical or high-severity failure blocks the release until we've found the cause, fixed it and added it as a new test, and every underwriter correction becomes a new test, so PenSync gets harder to fool over time."

## Confidence UX Design

**Approach:** combine all three: show uncertainty, tiered confidence, and a human-in-loop trigger. Delegated authority is high-stakes: a wrong reading of the binder can let a coverholder write business outside its authority, and the insurer carries the loss. So PenSync leans toward caution: it never presents a guess as a fact, and never gives an "all clear" it cannot fully back up. Confidence applies to how PenSync **reads** the binder; once a rule is confirmed by the underwriter, the comparison with the coverholder's system is a fixed check.

**Anchors:** Grammarly varies depth by confidence; Copilot adds citations and softens tone when unsure. Here that means showing the binder clause and system setting behind every result, and widening the hedging as confidence drops.

### Tier 1: CONFIDENT (>90%)

- **UI:** a clear result with a source chip (binder clause or endorsement, coverholder system setting, binder version and date checked).
  - **Match:** green "Reviewed, no discrepancies" label.
  - **Discrepancy:** a flag with the binder clause and system setting side by side, its severity, and the team it has been routed to.
- **Copy when sure:** direct and specific. *"System allows £7.5m; binder limit is £5m (Schedule, section 4). High severity: risks above authority can be bound."*
- **Behaviour:**
  - Matches go through automatically, with sources named. No action needed.
  - Discrepancies are routed by issue: to the **coverholder** when their system is wrong, to the **insurer** when the binder wording needs confirming or endorsing. Ranked by risk: system allows **more** than the binder = high priority; system allows **less** = low priority.
  - New rules read from the binder are offered for one-click approval by the underwriter, who can also edit or reject them.
- **Golden rows covered:** 1, 2, 3, 4, 6, 7, 8, 10, 11, 12, 14, 15, 16, 18, 19, 20.

### Tier 2: UNCERTAIN (50 to 90%)

- **What visibly softens:**
  - The label changes to an amber "Please confirm".
  - The copy is tentative: *"PenSync has read this as…"*, never stated as fact.
  - The copy names why it's unsure, e.g. *"This endorsement could replace the £5m limit or add a lower one for properties over 50 years old."*
- **Behaviour:**
  - The binder wording is shown with PenSync's reading next to it.
  - Nothing is marked as reviewed, and no "all clear" is given, until the underwriter confirms or corrects the reading.
- **Golden rows covered:** 9, 13.

### Tier 3: NOT CONFIDENT (<50%)

- **Block, escalate, or human queue?** All three:
  1. **Block:** no rule is proposed.
  2. **Say so plainly:** *"PenSync couldn't read this reliably and won't guess."* Show exactly what is missing, e.g. "Page 4 unreadable" or "Endorsements 3 and 5 conflict on the limit".
  3. **Escalate:** route to the underwriter's queue to set the rule by hand. Every check that depends on that rule shows as "Not checked" until a person sets it.
- **Golden rows covered:** none yet. To add from partner coverage gaps #2 (conflicting endorsements) and #5 (messy documents).
- **Hard rules regardless of score:**
  - No "all clear" if any rule is unconfirmed (row 5) or the coverholder system data couldn't be read or is out of date (partner gap #1).
  - No rule is sent to a coverholder's system without underwriter confirmation.
  - Dismissing a flag never teaches PenSync to stop flagging that rule.

## User control surface

Every rule reading has correction buttons: "wrong value", "wrong clause", "missed endorsement", "wrong class mapping". Each correction is logged and added to the golden dataset as a new test case. Dismissing a discrepancy flag requires a reason ("not a breach", "already fixed", "binder being endorsed") and is logged for audit. Dismissals never teach PenSync to stop flagging that rule. Only the insurer can change the confidence threshold, and only to make it stricter.

| Control | Decision | Design |
|---|---|---|
| Users adjust the confidence threshold? | **N (not yet)** | The threshold is not user-editable, because a change made in error would alter how every follow-on check reads the binder, letting uncertain readings through as confirmed rules without anyone noticing. Only the insurer can change it, and only to make it stricter. **Why "not yet":** the decision will be revisited only when the insurer's DA oversight team is satisfied, from the golden dataset results over several releases, that PenSync has missed no high-severity discrepancies and reads each clause type at 90% accuracy or above. This is the same test and the same 90% bar that any switch of AI provider must pass (`02-the-moat/kill-switch.md`, Eval row). If PenSync changes provider, the track record starts again: the new model must pass the golden dataset before the threshold is reconsidered. Even then, the threshold can only be made stricter (sending more readings to a person), never looser. |
| Users see AI reasoning? | **Y** | Every result shows the binder clause or endorsement, the coverholder system setting, the binder version and date checked, and why PenSync is unsure where it is. |
| Users correct & override outputs? | **Y** | The underwriter can correct any rule reading using "wrong value", "wrong clause", "missed endorsement" or "wrong class mapping". Dismissing a discrepancy flag requires a reason ("not a breach", "already fixed", "binder being endorsed") and is logged for audit. |
| Corrections feed back into the model / dataset? | **Y** | Each correction is logged and added to the golden dataset as a new test case, feeding the Correction loop. Dismissals never teach PenSync to stop flagging a rule; the flag stays until the binder or the system actually changes. |

## Reliability Contract

**What PenSync promises:** every result names its source (binder clause or endorsement, coverholder system setting, binder version and date checked); PenSync never gives an "all clear" it cannot fully back up; and when it is unsure, it says so and sends the decision to a person.

| Metric | Target | Measurement | Alert threshold | Consequence |
|---|---|---|---|---|
| Accuracy | 93% rule-reading accuracy per clause type, plus zero missed high-severity discrepancies | Weekly and before every release · golden dataset · Rule + calibrated LLM judges · live underwriter correction rate | Below 90% on any clause type, or any missed high-severity discrepancy | Human queue + page on-call · release blocked |
| Hallucination rate | Below 1% of rule readings contain invented content | Automatic source check on every reading · weekly golden dataset run | Above 1% weekly, or any invented rule reaching underwriter approval | Auto-rollback + gold-set audit |
| Latency (p95) | Time to flag under 1 hour · reading time under 10 minutes | Continuous production monitoring (e.g. Datadog), per coverholder connection | Time to flag over 4 hours, or no successful check for 4 hours · reading time stays above 30 minutes for a continuous hour | Page on-call (e.g. PagerDuty) · out-of-date results shown as "Not checked" |
| Drift velocity | Accuracy falling by less than 0.5% a week (rolling 4 weeks) | 4-week rolling trend per clause type · golden dataset + live correction rate | Falling by more than 1% a week over 4 weeks on any clause type | Gold-set audit |

### Accuracy

How often PenSync reads a binder or endorsement clause into the correct rule first time, before the underwriter confirms it.

| Field | Value |
|---|---|
| **Target** | 93% rule-reading accuracy per clause type, plus zero missed high-severity discrepancies |
| **Alert threshold** | Below 90% on any clause type (the bar in `02-the-moat/kill-switch.md`, Eval row), or any missed high-severity discrepancy |
| **Measurement** | Weekly and before every release, against the golden dataset (20 rows now, ~150 at v1). Rule judges for structured fields; LLM judge for explanations, calibrated against a DA underwriter. Plus the live underwriter correction rate by clause type, measured when new binders and endorsements are confirmed. |
| **Consequence** | **Human queue + page on-call.** New readings for the affected clause type move from one-click approval to full underwriter review until accuracy recovers. Rules already confirmed are unaffected, and automatic checks continue. The PenSync team is alerted, and a release that fails is blocked. |

**Why the alert threshold is per clause type: an example**

| Clause type | Clauses read | Read correctly | Accuracy |
|---|---|---|---|
| Territory | 60 | 59 | 98% |
| Standard limits | 30 | 29 | 97% |
| Conditional limits (e.g. £4m for properties over 50 years old) | 10 | 7 | **70%** |
| **Overall** | **100** | **95** | **95%** |

The overall 95% is above the 93% target, so a single average would say "all fine". But conditional limits are at 70%: 3 in 10 read wrongly, on exactly the clauses where breaches hide (golden rows 8 and 9). Because accuracy is measured per clause type, 70% is below the 90% alert threshold, so the alarm fires for conditional limits only: new conditional limit readings go to full underwriter review, the PenSync team is alerted, and a failing release is blocked. Territory and standard limits keep one-click approval.

70% is never accepted. It is caught because accuracy is measured per clause type. Likely causes of a drop: harder wording, a binder format PenSync hasn't seen before, or an unannounced update to the AI provider's model.

### Hallucination rate

How often PenSync confidently invents something that is not in the binder: a limit figure, a clause number, an endorsement that was never issued, or wording the binder doesn't contain. (A misreading of real wording is an Accuracy error, not a hallucination.)

| Field | Value |
|---|---|
| **Target** | Below 1% of rule readings contain invented content |
| **Alert threshold** | Above 1% on the weekly run, or any invented rule reaching underwriter approval without being blocked |
| **Measurement** | Every reading: an automatic check that each rule's quoted clause and figures exist in the binder or endorsement. Weekly: golden dataset run, with the LLM judge checking for invented content. |
| **Consequence** | **Auto-rollback + gold-set audit.** Return to the last good model and prompt version, then re-run the golden dataset to find the cause. Any reading whose source can't be found is blocked and sent to the underwriter as "not confident" (Tier 3). Confirmed rules are unaffected. |

**Principle:** PenSync can't state a rule it can't point to in the binder. (Air Canada: the AI's promises are the company's promises.)

### Latency (p95)

**p95** is the time that 95 out of every 100 requests finish within; the slowest 5 take longer. It is used instead of the average because an average hides the slowest waits.

PenSync is not a chat tool, so the latency that carries risk is **time to flag**: the gap between a mismatch appearing and PenSync flagging it, during which a coverholder could bind business outside its authority. **Reading time** is how long PenSync takes to read one binder or endorsement into proposed rules; it is measured across all binders and endorsements read, not one.

| Field | Value |
|---|---|
| **Target** | Time to flag: p95 under 1 hour. Reading time: p95 under 10 minutes per binder or endorsement. |
| **Alert threshold** | Time to flag above 4 hours, or any coverholder connection with no successful check for 4 hours. Reading time: p95 stays above 30 minutes for a continuous hour (a single slow binder is a spike, not a problem; a full hour of slow reading across many binders means something is wrong). |
| **Measurement** | Continuous production monitoring (e.g. Datadog), per coverholder connection: time of last successful check, time to flag, and reading time per document, checked every 30 minutes. |
| **Consequence** | **Page on-call** (e.g. via PagerDuty). Any coverholder whose data is out of date shows "Not checked: data out of date" instead of its last result, so no false "all clear" is shown (Confidence UX, Tier 3 hard rules; partner coverage gap #1). |

### Drift velocity

How fast quality slides over time. The Accuracy alarm catches a big drop; drift catches a slow slide before it reaches 90%. Drift is usually caused by the world changing, not the model: new LMA model wordings, a carrier changing its binder template, or a coverholder renaming system fields.

| Field | Value |
|---|---|
| **Target** | Accuracy falling by less than 0.5% a week, over a rolling 4 weeks |
| **Alert threshold** | Falling by more than 1% a week over 4 weeks, on any clause type |
| **Measurement** | 4-week rolling trend, per clause type, from the weekly golden dataset run and the live underwriter correction rate (new wording appears first in real use, not in the golden dataset). |
| **Consequence** | **Gold-set audit, not rollback** (the old model hasn't seen the new wording either). Review recent underwriter corrections, find the new wording or format causing the slide, add those cases to the golden dataset, then fix and re-test. If accuracy also falls below 90%, the Accuracy consequence applies too. |

**Principle:** a static golden dataset goes stale. Drift shows when the world has moved on, and underwriter corrections show where (`02-the-moat/data-flywheel.md`, Correction loop).

### False blocks and availability

**False block rate:** how often PenSync blocks a risk that was actually within the binder.

| Field | Value |
|---|---|
| **Target** | Below 2% of blocked risks turn out to be within authority |
| **Alert threshold** | Above 5% in any week, or any coverholder with three false blocks in a day |
| **Measurement** | Every block released by the DA oversight manager records whether it was a real breach or a false block |
| **Consequence** | Review the rule behind the false blocks; until it's fixed, that rule warns instead of blocking |

**If PenSync is unavailable:** binding is not stopped. The coverholder's own system keeps its normal limits, affected checks show "Not checked", and the insurer is told. Blocking only applies while PenSync is running and can see the risk. Availability target: 99.5% in business hours (to agree with the pilot customer).

*Targets are starting assumptions, to test in the pilot.*

## HITL Architecture

| Field | Design |
|---|---|
| **Trigger: when does a person step in?** | **1. Any discrepancy** between the binder (including endorsements) and the coverholder's system.<br>**2. Every new binder or endorsement reading:** one-click approval when confident (>90%); full review when uncertain (50–90%); set by hand when not confident (<50%).<br>**3. Any alarm** from the reliability contract.<br>**No trigger on the happy path:** checks that match go through automatically, with sources named. |
| **Reviewer: who reviews?** | **Routed by issue to a team queue, not one person**, so cover doesn't depend on anyone's leave:<br>• **Coverholder team:** their system is set up wrong (re-keying error, missed endorsement, missing field).<br>• **Insurer's underwriter:** binder readings, unclear wording, or a binder that needs an endorsement.<br>• **PenSync on-call:** reliability alarms.<br>Ranked by risk: system allows **more** than the binder = high priority; **less** = low priority. Each queue has a named backup. A high-priority flag not picked up within 1 working day escalates to the insurer's DA oversight manager. |
| **Feedback loop: do corrections feed back?** | **Yes.** Every underwriter correction ("wrong value", "wrong clause", "missed endorsement", "wrong class mapping") is logged and added to the golden dataset as a new test case at the weekly gold-set audit. When 5 or more new rows build up for one clause type, the prompt or model is updated and must pass the full golden dataset before release.<br>Dismissed flags need a reason and are logged for audit, but never teach PenSync to stop flagging a rule. The flag stays until the binder or the system actually changes. |

**How the human's job shrinks (HITL% drops):** as accuracy improves on a clause type, more readings reach one-click approval instead of full review, and as coverholders fix their systems, fewer flags are raised. **What never shrinks:** the underwriter confirming new rules, and people acting on real discrepancies (`02-the-moat/data-flywheel.md`, deliberate caps).

### Notifications

Every notification says what happened, what it affects, what PenSync has already done, and what to do next.

| Alert | Goes to | Example wording |
|---|---|---|
| Accuracy | PenSync on-call | "Accuracy below 90%: conditional limits (70%). Already done: new readings switched to full underwriter review; confirmed rules unaffected. Action: investigate and re-run the golden dataset." |
| Hallucination | PenSync on-call | "Invented content detected (1.4%, alert above 1%). Already done: rolled back to last good version; affected readings blocked. Action: gold-set audit before re-release." |
| Time to flag / connection | PenSync on-call | "No check for 4 hours: Coverholder ABC. Already done: results shown as 'Not checked: data out of date'. Action: restore the connection; contact ABC if their system is down." |
| Reading time | PenSync on-call | "Slow reading: p95 over 30 minutes for an hour. Impact: underwriters waiting longer to confirm new rules; no checks affected. Action: check the AI provider's status and any new binder formats." |
| Discrepancy flag | Coverholder or insurer team, by issue | "High priority: Coverholder ABC's system allows £7.5m per risk; Binder B123 (Schedule, section 4) allows £5m. Risk: risks above authority can be bound. Action: update the system limit, or ask the underwriter to agree an endorsement." |

.
