# My AI Product Strategy - PenSync - Authority alignment for delegated authority

## PenSync, authority alignment for delegated authority. AI reads binder wordings and endorsements into versioned authority rules that a person confirms, checks that each coverholder's own system still enforces them, and helps fix whichever side is wrong (sync the coverholder's system, or route a binder change to the authorised underwriter) before policies are bound outside authority.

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
- **Top Encroachment Threat:** OpenAI (ChatGPT Enterprise), with Microsoft Copilot close behind because many coverholders rate in Excel.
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

- **Compounding System:**
- **Governance Posture:**
- **Autonomy Boundaries:**
- **Escalation Triggers:**
- **Audit Cadence:**
- **Shadow AI Audit (user-side):** 5 workarounds found · 3 build, 0 partner, 2 ignore · **Estimated hidden spend:** unknown, to measure in the pilot build candidates · adjacent spend unknown, to measure in the pilot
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
