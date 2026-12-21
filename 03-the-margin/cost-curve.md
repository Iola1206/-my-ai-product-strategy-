# Cost Curve & Pricing Strategy
## Packaging decision

| Leader | Filler | Killer | Killer usage % | Bundle or add-on |
|---|---|---|---|---|
| Binder terms loaded straight into the coverholder's system, with every risk checked within authority before it's bound | Plain-English mismatch notes, one-page binder summary, audit pack for coverholder audits and Lloyd's reviews | Back-book review: checking past risk and premium bordereaux against the binder for risks already written outside authority | ~15–25% of customers a year (estimate, to test with practitioners) | Add-on, priced per binder-year reviewed |

**Rationale:** The back-book review is needed only when something triggers it (an audit, remediation, taking over a book, onboarding), and it reads far more data than the daily checks. Usage is well under the 70% threshold, so bundling would make every customer pay for work only some need. If usage proves higher than 70% (for example, if most customers run one at onboarding), include one review in the setup fee and charge for repeat reviews.

## Cost Model

A "user" is **one connected coverholder**. Figures are per coverholder per month.

### Cost curve by feature

Token prices used (USD per 1M tokens, input / output): small $1 / $5, mid $2 / $10, frontier $5 / $25. Check against current list prices.

| Feature | Complexity | Model tier | Cost/req | Volume % | Weighted |
|---|---|---|---|---|---|
| Reading standard binder fields (limits, dates, territories, classes of business) and writing mismatch notes | Simple | Small | $0.01 | 70% | $0.007 |
| Matching binder terms to the coverholder's system where wording or codes differ, and reading endorsements | Medium | Mid | $0.05 | 20% | $0.010 |
| Reading the full binder wording: conditions, exclusions, subjectivities and referral rules | Complex | Frontier | $0.30 | 10% | $0.030 |
| **Blended** | | | | **100%** | **$0.047 per request** |

About 100 AI requests per coverholder a month (roughly 10 binder changes plus about 40 mismatch notes). The daily checks run as code, so they add no AI cost.

### Cost per coverholder

| Cost Category | Per-User/Month | Notes |
|--------------|----------------|-------|
| Inference (primary model) | $3.00 | Frontier model reading full binder wording (10% of requests) |
| Inference (cascading/triage) | $1.70 | Small and mid models (90% of requests) |
| Model infrastructure overhead | $0.30 | Rounds blended cost up to $0.05 per request |
| **Total AI COGS** | **$5.00** | |
| Infrastructure (hosting) | $6.00 | |
| Data/storage | $2.00 | Stored binder terms and audit trail |
| Coverholder integration upkeep | $62.00 | Support and keeping the connection working when the coverholder's system changes (estimate) |
| Human-in-the-loop | $0.00 | The customer's delegated authority team confirms terms and decides mismatches; no PenSync staff time per check |
| **Total COGS** | **$75.00** | |

### Margin Calculator

The stress column triples the inference cost (what PenSync pays the AI provider each time the model runs). Revenue and non-AI cost stay the same.

| Input | Your number | Stress (3×) |
|---|---|---|
| Avg requests/user/month | 100 | 100 |
| Cost per request (blended) | $0.05 | $0.15 (3×) |
| Monthly COGS per user | $75.00 | $85.00 |
| Revenue per user/month | $400 | $400 |
| Gross margin per user | $325.00 | $315.00 |
| Gross margin % | 81.3% | 78.8% |

Monthly COGS per user = inference cost + non-AI cost: $5 + $70 = $75, and under stress $15 + $70 = $85.

**Key finding:** Tripling the inference cost moves gross margin by only 2.5 points, well above the 40% warning line. Inference is about 7% of total cost. PenSync's margin risk is integration, not inference.

## Cascading Strategy
<!-- Cheap model → frontier model routing logic -->

**Triage model:** Small model (e.g. Haiku)
**Frontier model:** Frontier model, the most capable and most expensive (e.g. Opus)
**Routing rule:** Route by where the term sits in the binder. Schedule fields (limits, dates, territories, classes of business) go to the small model. Conditions, exclusions, subjectivities and referral wording go straight to the frontier model. If the small model's answer fails a check (a limit that isn't a number, a date outside the binder period, low confidence), it moves up to the mid model, then the frontier model. Anything still unclear goes to a person to confirm.
**Expected cascade ratio:** 70% / 30% (70% stays on the small model; 20% goes to mid, 10% to frontier)

The safety net is there for accuracy as much as cost: a wrong authority term could let a risk be bound outside authority.

## Pricing Model

**Current pricing:** None. PenSync is a new product.
**Proposed AI pricing:** $400 a month per connected coverholder (access fee, includes the first binder), plus $100 a month for each additional binder with that coverholder.
**Model:** Hybrid: an access fee per coverholder plus a usage fee per binder.

**Why hybrid, not outcome:** PenSync is paid for doing the check on every binder, whether or not it finds a mismatch. Some binders will have mismatches and some won't, but the work is done either way. Charging per mismatch would mean revenue falls as coverholders improve.

**Buyer:** the managing agent. It carries the most risk when a coverholder writes outside authority, and it has the duty to oversee coverholders and keep records of that oversight.

**Strategy: penetrate, then raise on proof.** Start at an accessible price to lower the barrier for cautious managing agents, then raise it once PenSync has evidence of the value it delivers.

**Unit of work:** each connected coverholder, plus each additional binder. Charging per coverholder means PenSync earns every month whatever the volume of business or number of mismatches, because the cost of keeping each coverholder connected is fixed. Extra binders mean more terms to read and check, so they add to the price.

| Coverholder | Full price | With 30% discount | Gross margin at discount |
|---|---|---|---|
| 1 binder | $400 | $280 | 73% |
| 3 binders | $600 | $420 | |
| 6 binders | $900 | $630 | |

### Discounts

| Discount | Who gets it | Amount |
|---|---|---|
| Founding customer discount | The first 3 managing agents to join | 30% off for 6 months, then 10% off for life |
| Network discount | Managing agents using a coverholder already connected to PenSync through other managing agents | Connected through 1 managing agent: 10%. 2: 20%. 3 or more: 30% |

**No stacking:** the customer gets whichever single discount is biggest.

**Why the network discount:** connecting and maintaining a coverholder's system is PenSync's largest cost (about $62 of $75 a month). Once a coverholder is connected, serving another managing agent through the same connection costs very little, so part of that saving is passed on. Margin rises as the network grows (about 88% at the 30% tier), and each new managing agent makes PenSync better value for the others.

**What founding customers give in return:**
- Shared results, measured against a starting point agreed at the beginning of the pilot
- A case study and testimonial, published only with their written approval and anonymised if they prefer
- Willingness to be a reference for prospective customers
- A monthly 30-minute feedback call and an end-of-pilot review

### Sense checks

**Labor test:** a manual check of one binder against the coverholder's system takes an analyst about 2–3 days at $400+ a day ($800–$1,200), and in practice often isn't done in full. PenSync checks continuously for $400 a month, so the price passes the labor test and is probably low, which supports the penetration strategy. The bigger comparison is the cost of a risk written outside authority: claims the syndicate may have to pay, remediation, and notifying Lloyd's. (Analyst time and day rate are estimates to confirm with practitioners.)

**Proof:** each mismatch caught is recorded as a chain: what the mismatch was, the value at stake, and how much earlier it was caught than the bordereau would have shown it (shifting the check left, to before binding). Reported as one headline: "In 6 months, PenSync stopped $
X of exposure being written outside authority, across Y mismatches, each caught an average of Z weeks before the bordereau would have shown it." Value is reported as exposure, not guaranteed loss, using a measure agreed with founding customers at the start.

**Value metrics (to agree with pilot customers):**

| Metric | What we measure |
|---|---|
| Control coverage | % of active binder rules checked against the coverholder's system |
| Detection effectiveness | Genuine discrepancies caught before binding, including near misses |
| Operational efficiency | Analyst hours spent on manual checks and remediation, before vs after |

We don't present the breach cases ($8m+, $572,773) as expected savings: they show what a breach can cost, not how often it happens.

## Stress Tests

Base case: gross margin 81.3% (revenue $400, total cost $75 per coverholder per month).

| Scenario | Impact on Margin | Response |
|----------|-----------------|----------|
| Inference costs 3x | 81.3% → 78.8% (inference cost $5 → $15) | No action needed. A binder is read once and the daily checks run as code, so the AI provider's bill stays small. |
| Heaviest segment doubles | 81.3% → 80.0% (inference cost $5 → $10) | Heavy users here are coverholders with many endorsements. Coverholders with more binders pay $100 for each extra binder, so the heaviest accounts also pay more. |
| Model provider raises prices 50% | 81.3% → 80.6% (inference cost $5 → $7.50) | Route more fields to the small model, and switch provider using the kill-switch actions from Module 2. |
| Integration upkeep doubles | 81.3% → 65.8% per coverholder (total cost $75 → $137); about 69% across the example managing agent, where extra binders cost little to serve (see Board One-Pager) | The real risk. Build standard connectors for the most common coverholder systems, charge a setup fee for custom systems, and start with coverholders already connected for another managing agent. |
**Why two figures when integration upkeep doubles (example):** one coverholder pays $400 and now costs $137 ($75 + $62 extra upkeep), leaving $263, which is **65.8%**. Our example managing agent pays $13,500 a month for 30 coverholders and 15 extra binders. Upkeep doubles only for the 30 connections (30 × $62 = $1,860 more), while the 15 extra binders still cost about $5 each to serve. Costs rise from $2,325 to $4,185, leaving $9,315, which is **69%**. Extra binders add $100 each in revenue for almost no extra cost, which is why a whole managing agent holds up better than a single coverholder.

## Board One-Pager
<!-- Before/After: Old SaaS revenue vs. AI usage revenue for your product -->

PenSync is a new product, so "before" is the default we rejected: PenSync priced the traditional way, per seat. "After" is PenSync's pricing. Same product, same work, two ways of charging.

**Example managing agent (assumptions):** small-to-medium, 30 coverholders, half with a second binder (15 extra binders, 1.5 per coverholder), 4 people in the delegated authority team. Full prices, before discounts. Market context: 3,015 approved coverholders and 57 managing agents at Lloyd's (31 Dec 2025), about 53 coverholders per managing agent on average; about 2.4 binders per coverholder across all managing agents (2016 figures). Seat price of $150 is an assumption to validate.

| | Before: traditional pricing (per seat) | After: PenSync pricing (per coverholder + per binder) |
|---|---|---|
| **Revenue** | 4 seats × $150 = **$600 a month** | 30 × $400 + 15 × $100 = **$13,500 a month** |
| **COGS** | **$2,325 a month** (30 × $75 + 15 × ~$5). Same work, same cost | **$2,325 a month** (variable: grows with coverholders and binders) |
| **Gross profit** | **−$1,725 a month (a loss)** | **$11,175 a month** |
| **Gross margin** | **−288%** | **83%** |

### Net margin shift

**Δ margin %:** −288% → 83% (+371 points)
**Δ gross $:** −$1,725 → $11,175 a month (+$12,900 a month for this managing agent)

**Why margin % moves:** PenSync can't be priced per seat because its cost is driven by the number of coverholders connected and binders checked, not by the number of users. A managing agent's 4 users might oversee 30 or 50 coverholders, each with several binders. Per-seat pricing would lock us out of charging for what drives our cost, so we price per coverholder and per binder.

**Gross $ / NRR wins:** revenue grows automatically as managing agents connect more coverholders and binders. If our example managing agent adds 5 coverholders and 3 extra binders next year, revenue rises from $13,500 to $15,800 a month: NRR (net revenue retention, what existing customers pay now compared with a year ago) of 117%. Under seat pricing it would stay at $600 (NRR 100%), because delegated authority teams rarely add users even when they oversee more coverholders. Note: the network discount lowers the price for coverholders already connected through other managing agents, but PenSync's cost falls too, so margin rises.

**Hedge:** our biggest cost risk is integration, not AI: keeping coverholders' systems connected is over 80% of our cost. If integration upkeep doubled, margin would fall from 83% to 69% across this managing agent (65.8% for a single coverholder, see Stress Tests), still healthy. We protect against it with a separate setup fee priced by system complexity, standard connectors for the most common coverholder systems, and starting with coverholders already connected for another managing agent. AI price rises barely matter (a 50% rise moves margin from 83% to 82%), because inference (what we pay the AI provider each time the model runs) is only about 7% of cost. We route work to the small model first and, being provider-agnostic, can switch provider within 48 hours (the Module 2 kill switch).

### Break-even

**Break-even at:** about 119 connected coverholders, roughly 4 managing agents / insurers the size of our example (30 coverholders each).

**In market terms:** Lloyd's had 3,015 approved coverholders and 57 managing agents at 31 December 2025 ([Lloyd's](https://www.lloyds.com/about-lloyds/what-is-lloyds/lloyds-market)). 119 coverholders is about 4% of Lloyd's coverholders, or 2–3 managing agents of average size (about 53 coverholders each). Lloyd's coverholders are worldwide, so the UK share is smaller.

**How:**

| Fixed monthly cost | Amount |
|---|---|
| Product lead | $11,000 |
| Engineer | $12,000 |
| Customer support (half-time) | $3,000 |
| Sales and account management | $10,000 |
| Security and compliance | about $1,000 |
| Insurance, legal and tools | about $1,500 |
| **Total fixed costs** | **about $38,500** |

| Break-even sum | |
|---|---|
| Profit per coverholder a month | $325 ($400 − $75) |
| Fixed costs ÷ profit per coverholder | $38,500 ÷ $325 |
| **Coverholders needed to break even** | **about 119** |

Connection support for each coverholder is already in the $75.

**All fixed costs are assumptions** to check before a real funding decision.

### Market size (rough estimate)

| Market | Sum | Per year |
|---|---|---|
| Lloyd's coverholders, coverholder fee only | 3,015 × $400 × 12 | about $14.5m |
| Extra binders | Not yet estimated: coverholders often hold binders from several managing agents | Upside |
| UK MGAs outside Lloyd's (350+) and the US MGA market | Not yet estimated | Upside |

**Our estimate**, not sourced market research. The Lloyd's figure alone covers break-even (119 coverholders is about 4% of it) many times over, but it's a focused market, so growth beyond Lloyd's matters.
