# Three-Horizon Roadmap & Board Pitch

## Roadmap
![PenSync three-horizon roadmap: every initiative linked to a strategy component](pensync-roadmap.png)

PenSync is managed as a sequence of **evidence gates**, not a feature roadmap: each horizon has to prove something before the next is funded. PenSync must not become technically mature before it has proved the problem is commercially meaningful. Horizons are stretched from the course defaults because insurers buy slowly; the roadmap is still reviewed monthly.

**Critical evidence chain:** PEN-1 prove the problem → PEN-9 prove the connection → PEN-10 prove the value in a live pilot → PEN-11 prove willingness to pay.

### Horizon 1 — Ship (0–4 weeks)
*High confidence. Uses what exists today. Earns the right to fund H2. "Ship" means the work can start now, not that its hypothesis is already proven.*

| Initiative | Strategy Component | Why it ships now | Confidence |
|---|---|---|---|
| PEN-1 Practitioner interviews: 10 managing agent DA teams, 10 coverholders, 5 DA technology specialists; ask them to show the current process | Bet | Cheap and fast; tests kill criterion 1; everything else depends on it | H |
| PEN-2 Pricing questions in the interviews ($400 per coverholder vs a platform fee) | Margin | Rides on PEN-1 at no extra cost; first willingness-to-pay signal | H |
| PEN-3 Prototype: read a sample coverholder Excel rating sheet and flag a planted mismatch | Bet | Extends the existing prototype; shows the full chain to interviewees | H |
| PEN-18 Go-to-market: outreach to DA practitioners on LinkedIn and one channel partner conversation (e.g. a DA consultancy) | Bet | Builds the route to buyers and recruits interviewees for PEN-1 | M |
| PEN-4 Legal review: risk tier, liability for misses and wrong blocks, data rights, retention | Guardrails | Must start now to be ready before any pilot contract | M |
| PEN-5 Adopt the incident playbook | Guardrails | Already written; adopting it is a decision, not a build | H |
| PEN-13 Structured reason codes for underwriter corrections | Guardrails | Small design change; needed from day one of the pilot so the learning loop works | H |
| PEN-6 Provider switch layer; two AI providers pass the golden dataset | Moat | Uses the existing golden dataset; kill switch "Ready" before the pilot | M |
| PEN-19 Run the 20-case golden dataset on the prototype and share the results as a one-page "how we test our AI" sheet for the interviews | Contract | Uses what exists today; turns the sales test into something to show buyers in PEN-1 | H |

**H1 kill criteria:**
- **PEN-1:** fewer than 3 of 10 DA teams can show a breach or near miss caused by wrong coverholder rules in the last two years → stop and reassess the bet
- **PEN-2:** fewer than 3 of 10 managing agents show credible willingness to pay around $400 per coverholder → revisit the pricing model
- **PEN-3:** the prototype can't reliably find the planted mismatch and show the source clause and system setting → redesign the workflow

### Horizon 2 — Validate (3–6 months)
*Medium confidence. Each bet has a named hypothesis and a kill criterion. Starts only if H1 passes. Run PEN-9 and PEN-7 first; start the pilot only when both pass.*

| Initiative | Strategy Component | Hypothesis | Kill Criteria | Confidence |
|---|---|---|---|---|
| PEN-9 Connector test on the two most common coverholder systems | Moat | PenSync can read coverholder authority settings at an affordable cost | If we can't read either system by week 6, or one connector costs more than 2× the $62 upkeep, we stop | L |
| PEN-7 20-binder accuracy test on real or expert-labelled binders | Contract | AI reads real binders accurately enough for one-click approval | If accuracy is below 90% after two rounds by week 8, we stop | M |
| PEN-8 Grow the golden dataset to about 150 cases, with independent expert review | Contract | Expert-labelled cases can define "good" reliably | If expert reviewers agree on fewer than 90% of labels by week 10, we rethink the clause types | M |
| PEN-10 Pilot: one managing agent on property, with coverholders shared across managing agents | Bet | Real mismatches or near misses exist and PenSync catches them before binding | If no genuine mismatch or near miss is caught in the first 8 weeks, we stop | M |
| PEN-11 Two paid pilot commitments | Margin | Managing agents will pay about $400 per coverholder | If we don't have one paid commitment by week 12, we re-price or stop | L |
| PEN-12 False-block and availability monitoring (below 2% false blocks, 99.5% availability) | Contract | Blocking helps more than it disrupts | If false blocks stay above 5% for 4 weeks, blocking becomes warn-only | M |

**Note:** growing the golden dataset to 150 cases (PEN-8) does not replace checking accuracy against real, expert-labelled binders (PEN-7). Both are needed.

### Horizon 3 — Explore (6–12 months)
*Low confidence. Small experiments. Each needs something to be true first.*

**Vision:** PenSync becomes the authority-alignment layer for delegated authority: across classes of business, insurers and markets, every coverholder's system provably matches its binder before a risk is bound.

| Initiative | Strategy Component | What must be true first | Confidence |
|---|---|---|---|
| PEN-14 Second class of business (e.g. marine cargo): Cross-Domain Transfer loop | Guardrails | The property pilot works, accuracy holds at 93%, and the new class's wording is in the golden dataset | M |
| PEN-15 Second insurer joins: Network Intelligence loop | Moat | Pilot results to show, coverholder consent to share system facts, contracts in place, and no confidential insurer information exposed | L |
| PEN-17 Beyond Lloyd's: UK MGAs and the US MGA market | Margin | Lloyd's unit economics proven; demand and integration costs confirmed in the new markets | L |
| PEN-16 Read binder terms from CBAA data (parked as a watch item) | Moat | The market actually uses CBAA data, and it improves reliability or cost over reading PDFs | L |

**Conditional links:** PEN-16 only strengthens the moat if CBAA data makes cross-system checking more reliable or cheaper; supporting another document format is not a moat. PEN-17 only strengthens the margin if the new markets have proven demand and affordable integration; market size alone is not evidence.

**Unmapped:** none. Every initiative supports a strategy component.

**If budget is cut:** protect PEN-15 (second insurer), because the network loop is the moat. Park PEN-16 until the market adopts CBAA, and don't spend on it before the connector test (PEN-9).

---

## AI Evaluation

The strategy was evaluated with the course AI Bet Evaluator in Claude and ChatGPT (December 2026), then improved and re-assessed.

| Dimension | Claude | ChatGPT | After fixes |
|---|---|---|---|
| Bet Validation | 2 | 2 | 2 |
| Capability | 2 | 3 | 2–3 |
| Impact | 3 | 3 | 3+ |
| Defensibility | 3 | 3 | 3 |
| Pricing | 3 | 3 | 3 |
| Trust & Reliability | 4 | 4 | 4+ |
| Governance & Scale | 3 | 3 | 3+ |
| Gap Identification | 2 | 2 | 2 |
| **Overall** | **3** | **3** | **3** |

**Both agreed:** fund a validation phase, not a full build. Trust & Reliability is the strongest area; customer evidence is the weakest.

**Biggest risk:** the problem may be real in theory but not frequent or costly enough in practice, or coverholders may not let PenSync into their systems.

**Fixed after evaluation:** softer Blueprint Two wording; precise positioning against V7 Labs; near misses added to kill criterion 1; market size, value metrics, false-block and availability targets, and data rights added.

**Can only be fixed with evidence:** customer validation, willingness to pay and real connections. These are H1 and H2 above.

---

## Board Pitch

*Audience: external board / investors.*

[View PenSync Pitch slides](https://htmlpreview.github.io/?https://github.com/Iola1206/-my-ai-product-strategy-/blob/main/06-the-pitch/pensync-board-pitch.html)

**Thesis (1 sentence):**
Insurers delegating authority through Lloyd's can't see whether each coverholder's system actually matches the binder, and PenSync checks every coverholder's system against the confirmed binder before a risk is bound, so breaches are caught before they happen instead of being found in the bordereaux months later.

**The case:**
1. Why now: In March 2026 Lloyd's dropped Blueprint Two, its single central platform, in favour of step-by-step modernisation and common data standards, so no central fix will close the gap between the binder and the coverholder's system. In the same period the FCA has been reviewing MGA governance, and CBAA is making binder terms machine-readable. Delegated authority is about 45% of Lloyd's premium, and the cost of a breach is documented: one MGA faced over $8m in damages plus about $2m in legal costs for binding on the wrong basis of cover. Honest caveat: those cases show what a breach costs, not how often a system mismatch causes one. That is what the first stage tests.
2. What's defensible: Not the AI. Reading binders is becoming a commodity (Copilot, ChatGPT, CBAA). The moat is the data flywheel from M2: connections into systems the insurer and coverholder don't share, a confirmed record of each binder's rules, and underwriter corrections that make each later check better. Competitors leave a gap: bordereaux tools (Brisc, Scrub AI, FurtherAI) check after binding; platforms (Guidewire, Novidea, InsureEdge) only work where both sides share one system; V7 Labs checks individual risks, not the coverholder's system setup. Today the flywheel scores 10/20 (target 15/20), and the network loop only starts when a second insurer joins. Could a platform copy the code in 6 months? Yes. It could not copy the connections or the correction history in that time.
3. The economics: 81% gross margin per coverholder ($400 a month revenue, $75 cost). AI is $5 of that, about 7%, because AI only reads binders and the daily checks run as ordinary code. If inference cost triples, the margin is 78.8%. The heaviest cost is connection upkeep ($62); if it doubles, the margin falls to 65.8%, still healthy. The real cost risk is integration, not AI. Break-even is about 119 connected coverholders, about 4% of Lloyd's 3,015. Lloyd's coverholder fees alone are worth about $14.5m a year (our estimate). Gap: the $400 price hasn't been tested with buyers yet, and we have no comparable company benchmarks.

**The risks:**
1. Trust / failure modes: The front-page failure is PenSync showing "all clear" while a coverholder binds a risk outside its authority. The design stops that: an underwriter confirms every rule before use; each result shows its source clause; anything uncertain or out of date shows "Please confirm" or "Not checked", never "all clear"; and any missed high-severity discrepancy in the 20-case test set blocks the release. The reverse failure, blocking legitimate business, has a target below 2% false blocks, and binding is never stopped if PenSync is down.
2. Scale / governance: At 10x, connection upkeep and underwriter review time break first, not AI cost. Corrections move more readings to one-click approval, but every new rule still needs an underwriter. Governance is young: Responsible AI maturity is 9/25. Before any pilot: a legal review of risk tier and liability, an adopted incident playbook, a data retention period, and a firm rule that one insurer's data never benefits another.
3. Competitive: The kill scenario is the gap closing without us: V7 Labs starts checking risks against the registered binder directly, or interviews show most coverholders already share a platform with their insurer. In either case we stop. Microsoft Copilot is the nearest threat where coverholders rate in Excel; it checks a file, while PenSync checks the current, confirmed binder across systems and keeps the audit record.

**The ask:**
$141k over 6 months, in stages, with 1 product lead now and 1 engineer added in H2. $11k now buys 4 weeks of evidence: 25 practitioner interviews with pricing questions, the Excel prototype, a one-page "how we test our AI" sheet, the legal review and go-to-market outreach. The other $130k is released only if H1 passes: at least 3 of 10 DA teams have seen a breach or near miss, and at least 3 of 10 managing agents show willingness to pay around $400. It funds the connector test, the accuracy test on real binders, one pilot and two paid pilot commitments, with a go/no-go review at 4 weeks. Paused until the pilot and price are proven: a second class of business, a second insurer and markets beyond Lloyd's. Gap: the strategy doesn't say what else in the portfolio this displaces.

**Presenter notes:**
- **Opening line:** "When an insurer changes a binder today, it gets an email saying the coverholder's system is updated, and nobody checks. I'm asking for $11k to prove whether that's costing the market money."
- **If you only get 60 seconds:** PenSync checks every coverholder's system against the confirmed binder before a risk is bound, in a market where delegated authority is about 45% of Lloyd's premium and no central fix is coming. The biggest risk is that mismatches don't cause breaches often enough to pay for, which is exactly what the first 4 weeks test, with a kill criterion. $11k now, and $130k more only if 3 of 10 DA teams have seen the problem and 3 of 10 will pay.
- **The question they'll ask first:** "How often does this actually happen, and who told you?" Answer: "We don't know yet: breach costs are documented but the cause isn't, so the first $11k buys 25 interviews, and if fewer than 3 in 10 DA teams have seen a breach or near miss, we stop."

## M1 Baseline vs. Now
*Your 3-sentence AI strategy from Module 1 vs. what you'd say now:*

**M1 baseline:** We bet that coverholders' systems fall out of line with the binder often enough to cause costly breaches, and that delegated authority teams will use a carrier-owned source of truth that checks every coverholder system against the current binder. AI was the overall checker, and the moat was the resolution history. V7 Labs and the platforms were seen as the main threat.

**Now:** The bet is the same, but sharper: prevention before binding, where insurer and coverholder use different systems. PenSync's AI only reads the binder, and an underwriter confirms each rule; PenSync's checker, which is ordinary code rather than AI, then compares the coverholder's system with those rules and flags any mismatch, and the moat is connections into both systems plus underwriter corrections. Microsoft Copilot is the biggest threat, and the plan is managed as evidence gates: prove the problem, the connection, the value and the price before expanding.
