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

### Margin calculator results

| Input | Value |
|---|---|
| Avg requests/user/month | 100 |
| Blended cost/request | $0.05 |
| Revenue/user/month | $400 |
| Non-AI COGS/user/month | $70 |

| Result | Value |
|---|---|
| AI COGS/user | $5.00 |
| Total COGS/user | $75.00 |
| Gross margin | **81.3%** ($325.00/user) |

**Key finding:** AI is about 7% of total cost. PenSync's margin risk is integration, not inference.

## Cascading Strategy
<!-- Cheap model → frontier model routing logic -->

**Triage model:**
**Frontier model:**
**Routing rule:**
**Expected cascade ratio:**

## Pricing Model

**Current pricing:**
**Proposed AI pricing:**
**Model:** seat-based / usage-based / outcome-based / hybrid

## Stress Tests

| Scenario | Impact on Margin | Response |
|----------|-----------------|----------|
| Inference costs 3x | | |
| Heaviest segment doubles | | |
| Model provider raises prices 50% | | |

## Board One-Pager
<!-- Before/After: Old SaaS revenue vs. AI usage revenue for your product -->

**Before (traditional SaaS):**
**After (AI-enabled):**
**Net margin shift:**
