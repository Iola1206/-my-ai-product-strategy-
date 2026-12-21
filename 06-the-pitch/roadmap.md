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

**Thesis (1 sentence):**
Insurers can't see whether the authority they delegate is actually set up in their coverholders' systems; PenSync checks every coverholder's system against the confirmed binder and flags mismatches before a risk is bound, so the insurer can see the binder is set up right instead of taking an email's word for it.

**The case:**
1. Why now: Delegated authority is about 45% of Lloyd's premium, and Lloyd's moved away from Blueprint Two in March 2026 towards step-by-step modernisation, so no single central platform will close the gap between the binder and the coverholder's system. The FCA is reviewing MGA and coverholder governance, Lloyd's 2026 priorities include DA oversight, and computable binders (CBAA) are making binder terms machine-readable. The cost of getting it wrong is documented: one MGA faced over $8m in damages plus about $2m in legal costs for binding on the wrong basis of cover, though those cases show what a breach costs, not how often it happens.
2. What's defensible: Not the AI. Reading binders is becoming a commodity (Copilot, ChatGPT, CBAA). The moat is three things a general AI tool doesn't have: connections into both the insurer's and the coverholder's systems, a confirmed and versioned record of each binder's rules, and underwriter corrections that make every later check better. PenSync targets the gap competitors leave: bordereaux tools check after binding, and platforms only work where insurer and coverholder share one system. Honest status: the flywheel scores 10/20 at first pilot (target 15/20), and the network loop only starts when a second insurer joins.
3. The economics: 81% gross margin per coverholder ($400 a month revenue, $75 cost). AI is only about $5 of that (about 7%), because AI only reads binders; the daily checks run as ordinary code. Margin under stress: AI costs ×3 → 78.8%; integration upkeep ×2 → 65.8% per coverholder, so the real cost risk is connections, not AI. Break-even at about 119 connected coverholders, about 4% of Lloyd's 3,015. Lloyd's coverholder fees alone are worth about $14.5m a year (our estimate). Pricing is a placeholder until the interviews test it.

**The risks:**
1. Trust / failure modes: The front-page failure is PenSync showing "all clear" while a coverholder binds a $5m risk on a $2.5m binder. The design stops that in four ways: every rule is confirmed by the insurer's underwriter before use; every result names its source clause, and a rule PenSync can't point to in the binder is blocked; anything uncertain or out of date shows "Please confirm" or "Not checked", never "all clear"; and the release is blocked if the golden dataset finds any missed high-severity discrepancy. The opposite failure, blocking legitimate business, has its own target: below 2% false blocks, and binding is never stopped if PenSync is down.
2. Scale / governance: At 10x, what breaks is connection upkeep (a connection for each coverholder system) and underwriter review time, not AI cost. Mitigations: standard connectors for the most common systems, a setup fee for custom ones, and corrections that move more readings to one-click approval. Governance is designed but young: Responsible AI maturity is 9/25 today. Before any pilot: legal review of the risk tier and liability, an incident playbook, a data retention period, and a rule that one insurer's data never benefits another.
3. Competitive: The scenario that forces a kill is someone else closing the same gap first: if V7 Labs starts checking risks against the registered binder before binding, or if the interviews show most coverholders already share a platform with their insurer, the mixed-system gap is too small and we stop. Microsoft Copilot is the nearest threat where coverholders rate in Excel; PenSync's answer is that it checks the current, confirmed binder across systems and keeps the audit record, not just a file.

**The ask:**
$141k over 6 months, released in stages: $11k now for H1 (4 weeks of a product lead: 10 managing agent, 10 coverholder and 5 DA specialist interviews with pricing questions, the Excel prototype step, a "how we test our AI" sheet, the legal review and go-to-market outreach). The remaining $130k (product lead plus one engineer: connector test, 20-binder accuracy test, one pilot, two paid pilot commitments) is released only if H1 passes: at least 3 of 10 DA teams have seen a breach or near miss, and at least 3 of 10 managing agents show willingness to pay around $400. All figures are our estimates on assumed day rates. Nothing else is built until each gate passes: no second class of business, no second insurer and no markets beyond Lloyd's until the pilot and the price are proven.

**Presenter notes:**
- **Opening line:** "Today, when an insurer changes a binder, it gets an email saying it's done. I'm asking for $11k to prove whether it actually is."
- **If you only get 60 seconds:** PenSync checks every coverholder's system against the confirmed binder before a risk is bound, in a market where delegated authority is about 45% of Lloyd's premium and no central fix is coming. The biggest risk is that the problem isn't frequent enough, or coverholders won't let us in, so the first $11k tests exactly that, with a kill criterion. If it passes, we release $130k for one pilot and two paid commitments; if not, we stop.
- **The question they'll ask first:** "Who have you spoken to, and have they seen this happen?" Answer: "Nobody yet, beyond my own years in delegated authority, which is why the first $11k funds 25 interviews: if fewer than 3 in 10 DA teams have seen a breach or near miss, we stop before spending more."

## M1 Baseline vs. Now
*Your 3-sentence AI strategy from Module 1 vs. what you'd say now:*

**M1 baseline:** We bet that coverholders' systems fall out of line with the binder often enough to cause costly breaches, and that delegated authority teams will use a carrier-owned source of truth that checks every coverholder system against the current binder. AI was the overall checker, and the moat was the resolution history. V7 Labs and the platforms were seen as the main threat.

**Now:** The bet is the same, but sharper: prevention before binding, where insurer and coverholder use different systems. PenSync's AI only reads the binder, and an underwriter confirms each rule; PenSync's checker, which is ordinary code rather than AI, then compares the coverholder's system with those rules and flags any mismatch, and the moat is connections into both systems plus underwriter corrections. Microsoft Copilot is the biggest threat, and the plan is managed as evidence gates: prove the problem, the connection, the value and the price before expanding.
