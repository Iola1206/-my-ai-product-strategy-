# Compounding System Design

## Feedback Loops
| Loop | Input | Output | Compounds? | Status today | Plan |
|---|---|---|---|---|---|
| Recursive Learning | Insurer's authorised underwriter corrects a binder rule and gives the reason | New golden dataset test, which PenSync must pass in CI before each production release | Y (by design) | Missing: designed, not yet live | **Starts with the first pilot.** Drop-down reason and required note on every correction |
| Cross-Domain Transfer | Confirmed lessons on how to read binder wording from one class of business, never the limits or values themselves | The first binder in a new class doesn't start from scratch, so the underwriter makes fewer corrections | Y (by design) | Missing: designed, not yet live | **Starts when a pilot customer adds a second class of business (CoB),** e.g. property, then marine |
| Network Intelligence | Anonymised binder wording patterns, plus facts about a coverholder's system setup where that coverholder has agreed. Never binder terms | Each new insurer starts with proven wording patterns and, for shared coverholders that agree, a known system setup | Y (by design) | Missing: designed, not yet live | **Starts when a second insurer joins.** Needs coverholder consent and contract terms in place first |

**System health: Designed to compound, not yet active.** The loops go live in order: Recursive Learning with the first pilot, Cross-Domain Transfer with a second class of business, and Network Intelligence with a second insurer.

Today, PenSync wins because it checks that a coverholder's system matches the binder before business is bound. Once real underwriters start correcting it, it will also win because each check builds on the last: it learns from corrections, carries that learning across classes of business, and shares patterns between insurers.

### Freeze Test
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

This policy works like a binder for the AI: what PenSync may do alone, what it must refer, and who checks it. "DA" means delegated authority.

### 1. Scope

**Covers:** PenSync's AI features and the automated checks that use them:
- read binder wordings and endorsements into rules
- compare confirmed rules with coverholder system settings
- flag discrepancies and block risks outside the binder
- draft fixes, and pass flag details to the user's email tool for chaser emails

**Excludes:**
- Underwriting, pricing and claims decisions
- Interpreting cover for policyholders
- Agreeing binder terms, which stays with the insurer's authorised underwriter
- Cleaning bordereaux
- Staff use of other AI tools (covered by each firm's own IT security policy)

### 2. Autonomy Boundaries

| Decision | Level | Why |
|---|---|---|
| Flag a discrepancy | 🟢 Auto | Flagging is always on |
| Report "no discrepancies" when every rule is confirmed | 🟢 Auto | A fixed check, not a guess |
| Block a risk that is outside the binder or can't be checked | 🟢 Auto | Stops business being written outside authority |
| Release a block | 🟡 Human approval | Insurer's DA oversight manager, with a logged reason |
| Put a new binder rule into use | 🟡 Human approval | The insurer's authorised underwriter confirms, even when AI confidence is above 90% |
| Apply a fix to a coverholder's system | 🟡 Human approval | The coverholder approves changes to its own system |
| Send a chaser email | 🟡 Human approval | Sent by whichever party it is written for |
| Share facts about a coverholder's system with another insurer | 🟡 Human approval | Only with the coverholder's consent, and where contracts allow it |
| Share one insurer's binder terms with another | 🔴 Never | Confidential |
| Change a binder term | 🔴 Never auto | Needs an agreed endorsement |
| Stop flagging a rule because users dismiss it | 🔴 Never auto | PenSync must not learn to tolerate breaches |
| Accept, decline or price an individual policyholder's risk | 🔴 Never | That is underwriting, which stays with people. Needs legal advice before any change |

### Blocking Rule

While a high-priority flag is open, PenSync blocks any risk outside the confirmed binder terms. If it can't tell whether a risk is inside or outside, it blocks that risk and refers it to the insurer. Risks clearly within the binder can still be bound.

**Depends on:** PenSync seeing each risk's details, such as the sum insured, before it is bound. Where it can only see system settings, all new business under that binder is blocked until the flag is resolved.

### 3. Escalation Triggers

| # | Trigger | Goes to |
|---|---|---|
| 1 | Confidence of 50-90% on a rule reading | Authorised underwriter, to confirm or correct |
| 2 | Confidence below 50%, or an unreadable page | Authorised underwriter, to set the rule by hand |
| 3 | Two endorsements conflict on the same term | Authorised underwriter |
| 4 | Coverholder system allows more than the binder | Coverholder and insurer's DA team, high priority |
| 5 | High-priority flag not picked up within 1 working day* | Insurer's DA oversight manager |

Until a rule is confirmed, checks that depend on it show as "Not checked" and no "all clear" is given.

### 4. Audit Cadence

| Cadence* | What we review | Owner |
|---|---|---|
| Every change | Golden dataset tests on every model or prompt change | PM: Iola |
| Weekly | Correction notes, dismissed flags, and a sample of very fast approvals | Insurer's DA oversight manager (to be named at pilot) |
| Quarterly | Sample of "no discrepancies" results re-checked by hand | Insurer's authorised underwriter (to be named at pilot) |
| Annually | Full review of this policy with legal and security | PM: Iola |

*\* Starting assumptions, to be tested with the first pilot customer.*

### 5. Regulatory Exposure

**Regimes that apply:** EU AI Act (if there are EU customers or use), FCA rules (through the insurer), UK GDPR.

**Risk tier:** Minimal. This is our own assessment, to be confirmed by legal. PenSync checks binder terms against coverholder systems. It does not accept, decline or price individual policyholders' risks, or deal directly with policyholders.

| Rules | How they apply |
|---|---|
| EU AI Act | In insurance, the high-risk category covers risk assessment and pricing for life and health cover, which PenSync does not do. Relevant if PenSync has EU customers or use |
| FCA | No separate AI rules are planned, so existing ones apply. The insurer stays accountable, and PenSync supplies evidence |
| UK GDPR | Applies where binders or risk records contain personal data |

**Would change the tier:** PenSync checks system settings against the binder. It does not decide whether to accept or price an individual policyholder's risk. If it ever did, for example under a binder covering health or personal accident, it could become high-risk under the EU AI Act and would need legal advice first.

**Controls (planned for the first pilot):**
- Human approval of every binder rule
- Every decision and system access logged
- Only approved systems used
- Insurers' binder terms kept separate
- Coverholder consent before sharing facts about its system.
- **Data rights:** each insurer's binders, rules and corrections belong to that insurer and are never used to benefit another insurer. Only anonymised wording patterns can be shared, and only where contracts allow it.
- **Third parties:** PenSync shares binder or coverholder data only with services the insurer has approved in its contract. This includes the AI provider used to read binders. That provider's Data Processing Agreement must forbid training on the data and limit how long it is kept. The insurer is told before PenSync changes AI provider.

**Open item:** how long PenSync keeps binder terms after an insurer leaves. To be set by contract and legal advice on retention.

Sources: [EIOPA on AI in insurance](https://www.eiopa.europa.eu/eiopa-publishes-opinion-ai-governance-and-risk-management-2025-08-06_en) · [FCA approach to AI](https://www.fca.org.uk/firms/innovation/ai-approach)

## Agent Topology

| Part | Can | Can't | Who approves |
|---|---|---|---|
| **Reader** (AI) | Read binder wording and suggest rules | Put a rule into use | Insurer's authorised underwriter |
| **Checker** (script) | Compare confirmed rules with the system, raise flags, block risks | Change a rule or release its own block | Insurer's DA oversight manager releases blocks |
| **Drafter** (AI): system fixes | Draft a fix | Apply it | Coverholder |
| **Email link** (partner tool) | Pass flag details to the user's email tool to draft a chaser | Send anything | Whichever party the email is from |

**Memory:** short-term memory lasts for one binder check only. Long-term memory holds each insurer's confirmed rules, kept separate per insurer. Shared memory across insurers holds anonymised wording patterns only, plus coverholder system facts with consent. It never holds binder terms.

**Chain:** if the Reader fails its golden dataset tests, its new rules are not used, and checks that depend on them show "Not checked".

**Rate limits:** each part has a cap on how often it can call another system, to limit damage if something goes wrong.

**Limits on every part:** uses only approved systems, logs every access, and never sends binder data to an unapproved service.

## Peer Challenge

**Broken loop identified by partner:** Recursive Learning. The partner audit agreed with our own assessment: the other two loops depend on it. The fix plan in The Broken Loop section stands.

**Gaps found and fixed:**
- **Samsung risk (data leaving the company):** no rule covered the AI provider that reads binders. Fixed with a third-party control in the Governance Policy.
- **Air Canada risk (a promise we can't keep):** no plan for when PenSync misses a breach. Fixed with the incident playbook below.

## Responsible AI Maturity

**Scored on what exists today (prototype), not on what is designed.**

| Area | Score (1-5) | Evidence |
|---|---|---|
| Compliance | 2 | Rules and risk tier identified (own assessment). No legal review yet |
| Transparency | 2 | Clause shown beside each rule, confidence levels and reasons: designed, not live |
| Fairness | 1 | No bias risks written down or tested |
| Privacy | 2 | Consent and data separation designed. Retention period not yet set |
| Accountability | 2 | Owners and escalation triggers named. No incident playbook before this review |
| **Total** | **9 / 25** | Developing |

**Before the first pilot:**
1. **Accountability:** adopt the incident playbook below.
2. **Compliance:** legal review of the risk tier and the pilot contract.
3. **Privacy:** set a retention period in the pilot contract, e.g. data deleted within 30 days of the contract ending unless the law requires longer (period to be confirmed by legal).

**Soon after:** add golden dataset cases with unusual coverholder wording formats, so smaller coverholders aren't flagged unfairly.

### Incident Playbook: PenSync misses a breach

| When | What happens | Who |
|---|---|---|
| Same day | Tell the insurer, listing the risks and binder affected | PenSync PM: Iola |
| Same day | Check other binders with the same wording or rule; mark those checks "under review" | PenSync PM: Iola |
| Insurer's decision | What happens to the affected risks | Insurer's DA oversight manager |
| Within 5 working days* | Find the root cause and fix it | PenSync PM: Iola |
| Before the fix goes live | Add the case to the golden dataset; the fix must pass it | PenSync PM: Iola |
| After | Tell the insurer and coverholder what changed | PenSync PM: Iola |

PenSync's results always say what was checked, against which binder version and when, so a result is never a blanket "all clear".

*\* Starting assumption, to be agreed with the pilot customer.*

## Shadow AI Audit

**Status:** Assumptions to test. PenSync has no live users yet, so frequency is a guess and spend is unknown.

| # | Workaround | Signal | Frequency | Relevance to PenSync | Decision |
|---|---|---|---|---|---|
| 1 | Pasting a binder and its endorsements into ChatGPT to ask "what changed?" | Capability gap | High (guess) | High | **Build** |
| 2 | Using Copilot in Excel to compare the coverholder's settings with the binder limits | Capability gap | High (guess) | High | **Build** |
| 3 | Using AI to clean up bordereaux columns | Workflow gap | High (guess) | Low | **Ignore + monitor** |
| 4 | Using AI to draft emails chasing a coverholder | Workflow gap | High (guess) | Medium | **Partner** |
| 5 | Pasting a coverholder audit report into ChatGPT to find the main findings and any binder breaches | Workflow gap | Medium (guess) | Low | **Ignore + monitor** |

**Total tools found:** 5 · **Tools after triage:** 2 build, 1 partner, 2 ignore · **Estimated hidden spend:** unknown, to measure in the pilot

**Dominant signal:** workflow gap (3 of 5), with capability gap close behind (2 of 5). Both Build rows for PenSync's core job are capability gaps: nothing does this job for DA teams today.

### Action Plan

**Build**
1. First: show what changed in the binder, and compare the coverholder's settings with it. Together these are PenSync's core job.
2. Later: an oversight dashboard of PenSync's own results, showing binders checked, discrepancies found, and blocks raised and resolved, per coverholder. Anything after a risk is bound stays out of scope.

**Partner**
- **Chaser emails:** connect to the email tool the insurer or coverholder already uses, such as Outlook. PenSync passes the flag details (binder clause, system setting, severity) so the email can be drafted there. A person always sends it. Building our own email drafter isn't core to PenSync.

**Ignore + monitor**
- **Cleaning bordereaux:** bordereaux come after a risk is bound, and PenSync works before. Specialist tools already do this. PenSync should mean fewer authority errors in the bordereaux, but it won't fix data entry mistakes.
- **Summarising audit reports:** audit findings cover breaches after risks are bound, so this is outside PenSync's scope.
- **Linking bordereaux to claims systems:** outside PenSync's scope.
- **Look again if:** customers who buy the back-book review add-on can't supply clean bordereaux. Partnering would then be the first option.

**Scope in one line:** PenSync works before a risk is bound. Anything after, such as bordereaux, audits or claims, is out of scope.

### Roadmap Brief

The likely pattern is people using general AI tools to work out what a binder says and whether the coverholder's system matches it. That is the gap PenSync fills, with evidence and an audit trail a chatbot doesn't keep.

**To test in the pilot:** ask five DA practitioners which of these they do today, how often, and with which tool.
