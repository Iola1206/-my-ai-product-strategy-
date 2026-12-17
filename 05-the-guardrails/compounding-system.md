# Compounding System Design

| Loop | Input | Output | Compounds? | Status today | Plan |
|---|---|---|---|---|---|
| Recursive Learning | Insurer's authorised underwriter corrects a binder rule and gives the reason | New golden dataset test, which PenSync must pass in CI before each production release | Y (by design) | Missing: designed, not yet live | **Starts with the first pilot.** Drop-down reason and required note on every correction |
| Cross-Domain Transfer | Confirmed lessons on how to read binder wording from one class of business, never the limits or values themselves | The first binder in a new class doesn't start from scratch, so the underwriter makes fewer corrections | Y (by design) | Missing: designed, not yet live | **Starts when a pilot customer adds a second class of business (CoB),** e.g. property, then marine |
| Network Intelligence | Anonymised binder wording patterns, plus facts about a coverholder's system setup where that coverholder has agreed. Never binder terms | Each new insurer starts with proven wording patterns and, for shared coverholders that agree, a known system setup | Y (by design) | Missing: designed, not yet live | **Starts when a second insurer joins.** Needs coverholder consent and contract terms in place first |

**System health: Designed to compound, not yet active.** The loops go live in order: Recursive Learning with the first pilot, Cross-Domain Transfer with a second class of business, and Network Intelligence with a second insurer.

| When | Does a 3-month freeze hurt? | Why |
|---|---|---|
| Today | No | Nothing is being learned yet. The advantage is workflow |
| After a year of real use | Yes, if the loops work as designed | Competitors get better AI models while PenSync's lessons stand still |

### The Broken Loop

**Recursive Learning.** Busy underwriters may fix a rule without giving a reason, so nothing is captured or reused. PenSync repeats the same mistakes, there's no cost saving, and the other two loops have nothing to work with.

**Fix plan**
- When an underwriter corrects a rule, they choose a reason from a drop-down (wrong value, wrong clause, missed endorsement, wrong class mapping) and add a one-sentence note before saving. Approvals stay one click.
- Managers explain why this matters at onboarding, and PenSync shows underwriters where their corrections prevented repeat mistakes.
- Each correction becomes a golden dataset test.
- **Owner:** the insurer's DA oversight manager, who reviews the notes weekly and follows up on any too vague to learn from.

## Context Connectivity

**How knowledge flows today:** the underwriter agrees a change, their manager approves it, it is written up as an endorsement and emailed to the coverholder, and the coverholder updates its own system by hand.

**Where it silos:** in email. The insurer relies on the coverholder replying to say the change was made, and on someone remembering to chase if there is no reply. Even a "done" isn't proof, because the insurer can't see the system itself. If the change is missed or entered wrongly, an existing coverholder keeps writing at the wrong limit, and the insurer may not find out until a bordereaux check, an audit, renewal or a claim.

**With PenSync:** the approved endorsement becomes a confirmed rule, and PenSync checks that the coverholder's system matches it.

*The "today" flow is based on practitioner experience and will be validated with the first pilot customer.*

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
