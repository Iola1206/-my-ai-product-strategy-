# PenSync: authority alignment for delegated authority

> We bet that coverholders' systems fall out of line with the binder often enough to cause costly breaches, and that delegated authority teams will use a carrier-owned source of truth that checks every coverholder system against the current binder, and helps fix whichever side is wrong, before policies are bound outside authority.

---

## Strategy at a Glance

| Component | Module | Status | Key Artifact |
|-----------|--------|--------|-------------|
| **The Bet** | M1 | [x] | `01-the-bet/` |
| **The Moat** | M2 | [x] | `02-the-moat/` |
| **The Margin** | M3 | [x] | `03-the-margin/` |
| **The Contract** | M4 | [x] | `04-the-contract/` |
| **The Guardrails** | M5 | [x] | `05-the-guardrails/` |
| **The Pitch** | M6 | [ ] | `06-the-pitch/` |

---

## The Bet (M1)

**What we're building, for whom, why now.**

- **Product:** AI reads binder wordings and endorsements into rules that the insurer's underwriter confirms. Fixed rules (not AI) then check that each coverholder's system still enforces them, and PenSync helps fix whichever side is wrong before policies are bound outside authority.
- **Why Now:** Lloyd's sunset Blueprint Two (March 2026), so no central fix is coming; the FCA is reviewing MGA governance; CBAA is making binder terms machine-readable. Delegated authority is about 45% of Lloyd's premium.
- **Cost of the Problem:** an MGA bound Lloyd's underwriters on the wrong basis of cover: over $8m in damages plus about $2m legal costs (Lockton, 2026); a $572,773 judgment against an agency (*Star Insurance v. A.M. Skier Agency*, 2009). Neither source names the cause.
- **AI Value Archetype:** Oracle (surfaces hidden misalignment between the binder and the coverholder's system), with an Automator element (removes manual re-keying of binder terms).
- **Vulnerability Scores:** Moat 3/5 · Data 2/5 · Platform 3/5 = 8/15 (realistic ceiling about 12/15)
- **Top Risk:** Reading binders is becoming a commodity (ChatGPT, Copilot, CBAA), and platforms such as InsureEdge and Guidewire check authority within their own systems. PenSync wins where carriers and coverholders use *different* systems.
- **Confidence:** M. The cost of breaches is documented; that coverholder system mismatches cause them is not yet tested.
- **Prototype:** https://claude.ai/artifact/QK9fThfpWSKHoMRVyR8bpg
- **Kill Criteria:**
  - Fewer than 3 of 10 DA teams have seen a breach caused by wrong or out-of-date coverholder rules in the last two years
  - AI rule reading stays below 90% accuracy on 20 test binders after two rounds of improvement
  - Most target coverholders share a platform with their carriers
  - Tools such as V7 Labs start checking risks against the registered binder directly
  - Almost no coverholders are willing to switch on sync

→ Details: [`01-the-bet/`](01-the-bet/)

---

## The Moat (M2)

**Why this won't get copied in 6 months.**

- **Data Flywheel Score:** 10/20 at first pilot (target 15/20)
- **Weakest Loop:** Network (2/5). A competitor with more customers (V7 Labs, an MGA platform) could win it first. Preference is also 2/5, but capped on purpose.
- **Top Encroachment Threat:** Microsoft Copilot (Microsoft 365), with OpenAI (ChatGPT Enterprise) close behind. Many coverholders rate in Excel and many insurers already use Microsoft 365.
- **Competitive Position:** most competitors check bordereaux after binding, or work where insurer and coverholder share one platform. PenSync checks before binding, across different systems.
- **Encroachment Defense:** Copilot checks a file; PenSync checks the current, confirmed binder, reaches beyond Excel and keeps the audit record. Pilot with coverholders who hold binders from several managing agents, so the network starts early.
- **Vendor Portability:** Partial. Target: Ready before the first pilot (two providers pass the eval; switching is a configuration change).

→ Details: [`02-the-moat/`](02-the-moat/)

---

## The Margin (M3)

**Will this make money or bleed it?**

- **Gross Margin (current):** None. PenSync is a new product. Priced per seat, it would run at −288% (a loss).
- **Gross Margin (AI-adjusted):** 81.3% per coverholder ($400 revenue, $75 cost); 83% for the example managing agent.
- **Pricing Model:** Hybrid: $400 a month per connected coverholder (includes the first binder), plus $100 a month per extra binder. Paid by the managing agent. Penetrate, then raise on proof.
- **Total AI COGS / unit:** $5.00 per coverholder a month (about 7% of cost). The real cost is connection upkeep ($62).
- **Cascading Strategy:** 70% small model (e.g. Haiku), 20% mid, 10% frontier (e.g. Opus) for complex binder wording. Daily checks run as code, with no AI cost.
- **Net Margin Shift:** −288% → 83% (+371 points); gross profit −$1,725 → $11,175 a month for the example managing agent.
- **Break-even at:** about 119 connected coverholders (about 4% of Lloyd's 3,015), roughly 4 managing agents / insurers of 30 coverholders each.
- **Stress Tests:** inference ×3 → 78.8% margin; AI provider +50% → 80.6%; integration upkeep ×2 → 65.8% per coverholder (69% for the example managing agent). The risk is integration, not AI.
- **Labor Test:** a manual binder check takes an analyst about 2–3 days ($800–$1,200); PenSync checks continuously for $400 a month.

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:** 93% rule-reading accuracy per clause type, zero missed high-severity discrepancies, hallucination below 1%, mismatches flagged within 1 hour (p95).
- **Golden Dataset:** 20 cases now (including adversarial ones), about 150 at v1. Run weekly and before every release; a failed release is blocked.
- **Sales Test:** "Here's how we test our AI: every release must pass 20 real-style binder cases, growing to about 150; a critical or high-severity failure blocks the release until it's fixed and added as a new test, and every underwriter correction becomes a new test."
- **Confidence UX:** Three tiers: confident (shown with its source clause), uncertain ("Please confirm", the underwriter decides), not confident (blocked and sent to the underwriter). Never a false "all clear".
- **HITL Architecture:** A person steps in for any discrepancy, every new binder or endorsement reading (one-click approval when confident), and any reliability alarm. Corrections become golden dataset tests, so more readings reach one-click approval over time; the underwriter still confirms every new rule.
- **Failure Mode Coverage:** Hallucination above 1% rolls back to the last good version. Accuracy below 90% on a clause type moves it to full underwriter review. Out-of-date data shows "Not checked: data out of date".

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales, and what compounds.**

- **Compounding System:** Designed to compound, not yet active. Recursive Learning starts with the first pilot, Cross-Domain Transfer with a second class of business, Network Intelligence with a second insurer (coverholder consent needed). Biggest risk: underwriters correct a rule without giving a reason.
- **Governance Posture:** Responsible AI maturity 9/25 (developing), scored on what exists today. Before the first pilot: adopt the incident playbook, get a legal review of the risk tier, and set a data retention period.
- **Autonomy Boundaries:** Auto: flag a discrepancy, block a risk outside the binder or one it can't check. Human approval: put a rule into use, release a block, fix a coverholder's system. Never: change a binder term, share one insurer's binder terms with another, or underwrite a policyholder's risk.
- **Blocking Rule:** while a high-priority flag is open, PenSync blocks any risk outside the confirmed binder terms, or any it can't check, and refers it to the insurer. Risks clearly within the binder can still be bound.
- **Escalation Triggers:** 50–90% confidence → underwriter confirms; below 50% → underwriter sets the rule; conflicting endorsements → underwriter; high-priority flag not picked up within 1 working day → DA oversight manager.
- **Audit Cadence:** Every change (golden dataset), weekly (correction notes), quarterly (hand re-check of "no discrepancies" results), annually (full policy review).
- **Shadow AI Audit (user-side):** 5 workarounds found: 2 build, 1 partner, 2 ignore. Hidden spend unknown, to measure in the pilot.
- **Agent Boundaries:** The AI Reader suggests rules; only the insurer's authorised underwriter puts one into use. A script, not AI, checks the coverholder's system.
- **Regulatory Exposure:** UK GDPR, FCA rules (through the insurer), EU AI Act if there are EU customers. Risk tier: minimal (own assessment, to be confirmed by legal).

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

_To be completed in Module 6._

→ Details: [`06-the-pitch/`](06-the-pitch/)







# PenSync, authority alignment for delegated authority. AI reads binder wordings and endorsements into versioned authority rules that a person confirms, checks that each coverholder's own system still enforces them, and helps fix whichever side is wrong (sync the coverholder's system, or route a binder change to the authorised underwriter) before policies are bound outside authority.

> We bet that coverholders' systems fall out of line with the binder often enough to cause costly breaches, and that delegated authority teams will use a carrier-owned source of truth that checks every coverholder system against the current binder, and helps fix whichever side is w…

---

## Strategy at a Glance

| Component | Module | Status | Key Artifact |
|-----------|--------|--------|-------------|
| **The Bet** | M1 | [x] | `01-the-bet/` |
| **The Moat** | M2 | [x] | `02-the-moat/` |
| **The Margin** | M3 | [x] | `03-the-margin/` |
| **The Contract** | M4 | [x] | `04-the-contract/` |
| **The Guardrails** | M5 | [x] | `05-the-guardrails/` |
| **The Pitch** | M6 | [x] | `06-the-pitch/` |

---

## The Bet (M1)

**What we're building, for whom, why now.**

- **Product:** PenSync, authority alignment for delegated authority. AI reads binder wordings and endorsements into versioned authority rules that a person confirms, checks that each coverholder's own system still enforces them, and helps fix whichever side is wrong (sync the coverholder's system, or route a binder change to the authorised underwriter) before policies are bound outside authority.
- **AI Value Archetype:** Oracle (surfaces hidden misalignment between the binder and the coverholder's system), with an Automator element (removes manual re-keying of binder terms).
- **Vulnerability Scores:** _(add: Moat _/5 · Data _/5 · Platform _/5)_
- **Top Risk:** Reading binders is becoming a commodity (ChatGPT plus CBAA), and platforms such as InsureEdge, Guidewire and V7 check authority natively, so PenSync only wins where carriers and coverholders use *different* systems and must own the resolution history before an incumbent does.
- **Confidence:** M
- **Prototype:** https://claude.ai/artifact/QK9fThfpWSKHoMRVyR8bpg
- **Kill Criteria:** - Fewer than 3 of 10 delegated authority teams have seen a breach caused by wrong or out-of-date coverholder rules in the last two years. - AI rule extraction stays below 90% accuracy on 20 test binders after two rounds of improvement.…

→ Details: [`01-the-bet/`](01-the-bet/)

---

## The Moat (M2)

**Why this won't get copied in 6 months.**

- **Data Flywheel Score:**
- **Weakest Loop:** Network (2/5), tied with Preference. Network is the one that matters: Preference is capped on purpose, while Network is the loop a competitor with more customers (V7 Labs, an MGA platform) could win first.
- **Top Encroachment Threat:** Microsoft Copilot (Microsoft 365), with OpenAI (ChatGPT Enterprise) close behind. Many coverholders rate in Excel and many insurers already use Microsoft 365, so Copilot is already on their desks (see the 90-Day Encroachment Plan below).
- **Encroachment Defense:** pick pilots for overlap, not size. Start with a managing agent whose coverholders also hold binders from other managing agents, and make the coverholder connection carrier-neutral: one coverholder app…
- **Vendor Portability:** Partial.

→ Details: [`02-the-moat/`](02-the-moat/)

---

## The Margin (M3)

**Will this make money or bleed it?**

- **Gross Margin (current):**
- **Gross Margin (AI-adjusted):**
- **Pricing Model:** Hybrid: an access fee per coverholder plus a usage fee per binder.
- **Pricing Today → Tomorrow:** None. PenSync is a new product. → $400 a month per connected coverholder (access fee, includes the first binder), plus $100 a month for each additional binder with that coverholder.
- **Total AI COGS / unit:** $5.00
- **Cascading Strategy:** Triage: Small model (e.g. Haiku); frontier: Frontier model, the most capable and most expensive (e.g. Opus); ratio 70% / 30% (70% stays on the small model; 20% goes to mid, 10% to frontier)
- **Net Margin Shift:**
- **Break-even at:**

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:** 93% rule-reading accuracy per clause type, plus zero missed high-severity discrepancies
- **Golden Dataset:**
- **Confidence UX:** combine all three: show uncertainty, tiered confidence, and a human-in-loop trigger. Delegated authority is high-stakes: a wrong reading of the binder can let a coverholder write business outside its authority, and the i…
- **HITL Architecture:** | Field | Design | |---|---| | **Trigger: when does a person step in?** | **1. Any discrepancy** between the binder (including endorsements) and the coverholder's system.<br>**2.…
- **Failure Mode Coverage:**

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales, and what compounds.**

- **Compounding System:** | Loop | Input | Output | Compounds? | Status today | Plan | |---|---|---|---|---|---| | Recursive Learning | Insurer's authorised underwriter corrects a binder rule and gives the reason | New golden dataset test, which …
- **Governance Posture:**
- **Autonomy Boundaries:**
- **Escalation Triggers:**
- **Audit Cadence:**
- **Shadow AI Audit (user-side):** 5 workarounds found · 2 build, 1 partner, 2 ignore · **Estimated hidden spend:** unknown, to measure in the pilot build candidates · adjacent spend unknown, to measure in the pilot
- **Agent Boundaries:** | Part | Can | Can't | Who approves | |---|---|---|---| | **Reader** (AI) | Read binder wording and suggest rules | Put a rule into use | Insurer's authorised underwriter | | **Checker** (script) | Compare confirmed rules with the system, r…
- **Regulatory Exposure:**

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

- **Horizon 1 (Now):**
- **Horizon 2 (Next):**
- **Horizon 3 (Bet):**
- **Board Narrative:** **The case:**
- **Ask:** ## M1 Baseline vs. Now
- **Key Strategic Change:**

→ Details: [`06-the-pitch/`](06-the-pitch/)

