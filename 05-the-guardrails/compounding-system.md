# Compounding System Design

## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
|------|-------|--------|-----------|--------|
| | | | Y/N | active / broken / missing |
| | | | Y/N | active / broken / missing |
| | | | Y/N | active / broken / missing |

**Broken loop identified by partner:**
**Fix plan:**

## Context Connectivity
<!-- How does knowledge flow across teams and domains? Where does it silo? -->

## Governance Policy

**Policy for:** PenSync v0.1 (prototype / first pilot)
**Status:** Draft. Designed, not yet tested with live users.

This policy works like a binder for the AI: what PenSync may do alone, what it must refer, and who checks it.

### 1. Scope

**Covers:** AI features in PenSync that:
- read binder wordings and endorsements into rules
- compare confirmed rules with coverholder system settings
- flag discrepancies
- propose fixes

**Excludes:**
- Underwriting, pricing and claims decisions
- Interpreting cover for policyholders
- Agreeing binder terms, which stays with the authorised underwriter
- Staff use of other AI tools (covered by the shadow AI audit)

### 2. Autonomy Boundaries

| Decision | Level | Why |
|---|---|---|
| Flag a discrepancy | 🟢 Auto | Flagging is always on |
| Report "no discrepancies" when every rule is confirmed | 🟢 Auto | A fixed check against confirmed rules, not a guess |
| Put a new binder rule into use | 🟡 Human approval | The underwriter confirms every rule, even when AI confidence is above 90% |
| Send a fix to a coverholder's system | 🟡 Human approval | The coverholder must approve changes to its own system |
| Change a binder term | 🔴 Never auto | Needs an endorsement agreed by the authorised underwriter |
| Stop flagging a rule because users dismiss it | 🔴 Never auto | PenSync must not learn to tolerate breaches |

### 3. Escalation Triggers

| # | Trigger | Goes to |
|---|---|---|
| 1 | Confidence of 50-90% on a rule reading | Underwriter, to confirm or correct |
| 2 | Confidence below 50%, or an unreadable page | Underwriter, to set the rule by hand |
| 3 | Two endorsements conflict on the same term | Underwriter |
| 4 | Coverholder system allows more than the binder | Coverholder and insurer's DA team, high priority |
| 5 | High-priority flag not picked up within 1 working day* | DA oversight manager |

Until a rule is confirmed, checks that depend on it show as "Not checked" and no "all clear" is given.

### 4. Audit Cadence

| Cadence* | What we review | Owner |
|---|---|---|
| Continuous | Golden dataset tests on every model or prompt change | PM: Iola |
| Weekly | Corrections and dismissed flags, looking for patterns | DA oversight manager (to be named at pilot) |
| Quarterly | Sample of "no discrepancies" results re-checked by hand | Authorised underwriter (to be named at pilot) |

The quarterly check matters most, because a missed breach raises no flag.

*\* Starting assumptions, to be tested with the first pilot customer.*

### Open Decision

**While a high-priority flag is open, should PenSync block new business or only warn?** Blocking prevents business being written outside authority, but a false alarm could stop a coverholder trading. To be agreed before the first pilot.

**Total tools found:**
**Tools after triage:**
**Estimated hidden spend:**
