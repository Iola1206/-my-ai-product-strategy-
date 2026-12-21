# Data Flywheel Map

> Score each loop 1-5. Your weakest loop is where competitors attack first.
> The four loops below are the M2 starting point - adapt if your product has 2 or 6 loops instead of 4.

**Product:** PenSync, authority alignment for delegated authority (see [`01-the-bet/`](../01-the-bet/)).
**Scoring basis:** as PenSync would stand at first pilot (one insurer, its coverholders), the same basis as the Module 1 diagnostic. Today, with no customers, every loop is literally 1.

## Flywheel Loops

| Loop | What It Measures | Score 1 | Score 5 | Score (first pilot) | Target (2-3 years) |
|------|------------------|---------|---------|-------|-------|
| **Correction** | Do users fix AI outputs? Is that signal captured and reused? | No capture | Automated retraining | 3/5 | 4/5 (capped: a person approves every change) |
| **Preference** | Does the product learn individual / team preferences over time? | Stateless | Deep personalization | 2/5 | 3/5 (capped: never learns to tolerate breaches) |
| **Domain Context** | Does usage in one area improve quality in adjacent areas? | Siloed | Cross-domain transfer | 3/5 | 4/5 |
| **Network** | Does each new user / team make the product better for everyone? | Isolated | Strong network effects | 2/5 | 4/5 |

**Deliberate caps:** Correction stops at 4 and Preference at 3 on purpose. In delegated authority, a wrong rule causes a breach, so a person must test and approve every change (no automated retraining), and PenSync may learn how to *present* alerts but never *whether* something counts as a breach. If users keep overriding the same flag, PenSync escalates it to the authorised underwriter (fix the coverholder's system, or agree an endorsement) instead of learning to stay quiet.

### Correction Loop - 3/5
**What you capture today:** two kinds of correction, both made by a named person as part of the job, not as extra feedback work.
1. *Rule confirmation:* for every rule the AI extracts from a binder or endorsement, the DA analyst accepts, edits or rejects it. PenSync stores the AI version, the confirmed version, the clause it came from and the clause type (limit, territory, class, referral trigger, mandate of lead security, and so on).
2. *Mismatch resolution:* for every flagged mismatch, the manager records which side was wrong (coverholder system, binder, or neither) and why: real misalignment, data error or false alarm. They also record what happened to policies already bound.

**How it compounds:** confirmed rules become the golden dataset and regression evals (Module 4). Every model or prompt change must beat the last version on it before release. Frequent misreads by clause type become new prompt examples and parsing rules, so the misread rate falls clause type by clause type. False-alarm reasons tune the mismatch checks. **Not a 4:** retraining is deliberately never automatic. A wrong authority rule causes a breach, so every change is reviewed by a person and tested against the eval set first.

### Preference Loop - 2/5
**What you capture today:** settings for each insurer: how material a mismatch must be before it alerts, which clause types the insurer allows to sync automatically and which always need a person, and who each change goes to (DA manager, authorised underwriter, compliance). For each coverholder, PenSync stores how its system's fields map to binder terms.

**How it compounds:** repeated decisions show each insurer's real tolerance. If an insurer always closes a type of mismatch as immaterial, PenSync suggests lowering its priority, and a person confirms the change. Alerts get quieter and more trusted. **Deliberately capped:** the binder is the contract. PenSync must never "learn" to accept business written outside authority because a team keeps waving it through. Learned preferences can only change how prominent an alert is, never whether something counts as a breach.

### Domain Context Loop - 3/5
**What you capture today:** rules, misreads and mismatches tagged by clause type, class of business, territory and wording family (including the LMA's standard binding authority wordings).

**How it compounds:** binders share structure across classes. A clause type learnt on property binders (territorial limits, maximum sum insured, referral triggers) carries over to casualty and specialty binders. As the market adopts the LMA's 400+ revised CBAA wordings and the DA Core Data Record, more binders share standard clauses, so learning on one transfers to all. Mismatch history then gives each coverholder and class a drift profile, so checks run more often where drift is likely (for example, straight after an endorsement or a coverholder system upgrade).

### Network Loop - 2/5
**What you capture today:** one insurer and its coverholders. Each connection into a coverholder's system (a rating spreadsheet, a policy admin system or a broker platform) is built as a reusable adapter for that system type.

**How it compounds (the two-sided effect):**
- *Coverholder side:* a Lloyd's coverholder may hold binders from several managing agents ([Lloyd's](https://www.lloyds.com/market-resources/delegated-authorities/coverholders/welcome)); how many typically do is still to test with practitioners. Once it has connected and switched on sync for one insurer, connecting it for the next insurer costs almost nothing. Each insurer that joins makes PenSync cheaper and faster for every other insurer that shares coverholders.
- *System side:* each adapter built for one coverholder system works for every other coverholder on that system, whichever insurer brought it in.
- *Market side (later, with consent):* anonymised drift and breach patterns by clause type and coverholder system, benchmarked across insurers. Nobody holds this today.

**Why only 2:** at first pilot there's one insurer, so the coverholder-side effect hasn't started, and pooling across insurers is untested (Module 1 kill criteria and open questions).

**Total Flywheel Score: 10/20 at first pilot (target 15/20)**
**Weakest Loop:** Network (2/5), tied with Preference. Network is the one that matters: Preference is capped on purpose, while Network is the loop a competitor with more customers (V7 Labs, an MGA platform) could win first.
**Fix for weakest loop:** pick pilots for overlap, not size. Start with a managing agent whose coverholders also hold binders from other managing agents, and make the coverholder connection carrier-neutral: one coverholder approval and one adapter serve every insurer it writes for. **Leading metric:** share of connected coverholders linked to 2 or more insurers (target 30% by the third insurer). **Lagging metric:** time and cost to onboard a coverholder that's already connected compared with a new one.

---

## Competitive Position

**Axis 1 (horizontal): when the authority check happens.** After binding (bordereaux, audit), or before binding (in the coverholder's system).
**Axis 2 (vertical): which systems it works across.** One platform shared by carrier and coverholder, or carriers and coverholders on different systems.

| | **One shared platform** | **Different systems** |
|---|---|---|
| **Before binding** | Guidewire, Novidea, Damco InsureEdge ("real-time binder compliance") | **PenSync** (checks the coverholder's live configuration against the confirmed binder). V7 Labs nearby: checks individual risks against DA parameters at the document level |
| **After binding** | Platform bordereaux modules | Brisc, Scrub AI, FurtherAI, Pinion Sarrus (clean and reconcile bordereaux after the fact) |

ChatGPT and Copilot aren't on the grid: they read binders but don't check systems or hold a record.

**Placement:** PenSync takes the top-right square. It prevents breaches before binding, across different systems, at the level of system configuration rather than individual risks. **Positioning line:** *"Your bordereaux tool tells you what went wrong last month. PenSync makes sure your coverholder's system can't get it wrong tomorrow."* **What would close the square:** V7 Labs moving from checking documents to checking coverholder system configuration, or the platforms opening to coverholders on other systems via the DA Core Data Record.

---

## Encroachment Threat Assessment

### 1. Platform Encroachment
**Attacker:** Microsoft Copilot (Microsoft 365), with OpenAI (ChatGPT Enterprise) close behind. Many coverholders rate in Excel and many insurers already use Microsoft 365, so Copilot is already on their desks (see the 90-Day Encroachment Plan below).

**Vector:** reading the binder becomes free. An underwriter or DA analyst uploads the binder and endorsements and gets the authority rules as a checklist, with no new supplier. CBAA's machine-readable wordings make this easier still.

**Time-to-threat:** now. It already works well enough for one-off use.

**% of value at risk (estimate):** 15-20%. *Judgement, not sourced.* Reasoning: reading binders is one of five or so jobs PenSync does (read, confirm, connect to coverholder systems, check continuously, resolve and record), and the easiest to copy. A free assistant takes that one step, not the rest.

### 2. Vertical Competitor
**Attacker:** V7 Labs (V7 Go).

**Vector:** already used in the Lloyd's market to read binders and check bound risks against delegated authority parameters before binding. Adding "compare the coverholder's system rules with the binder" is a small step, and it already has customers across many insurers, so its network loop starts ahead of PenSync's.

**Time-to-threat:** 6-12 months.

**% of value at risk (estimate):** 40-50%. *Judgement, not sourced.* Reasoning: it sells to the same buyer (the DA team), checks against the same binder, and would collect the same correction data, so if it added a system-alignment check it would contest most of PenSync's value. Not all, because it would still need connections into each coverholder's system. Note: what we know of V7's DA work comes mainly from its own marketing content.

**What data they have that we don't:** binders already read and checked for many Lloyd's market customers, plus their users' corrections, so their extraction accuracy and breach patterns start ahead of ours. What they don't have: coverholders' live system rules and the resolution history of mismatches.

### 3. Adjacent Expansion
**Attacker:** MGA platforms (Guidewire, Novidea, Damco InsureEdge), helped by CBAA and the DA Core Data Record. Also Charles Taylor InsureTech, whose Tide and Authority Hub already hold bordereaux and binder data.

**Vector:** take in machine-readable binder terms natively and enforce them in their own rating and issuance, then offer connectors or a coverholder portal to bring coverholders on other systems in.

**Time-to-threat:** 12-24 months. CBAA final wordings and the data model are due in 2026, and adoption across the market will take longer.

**% of value at risk (estimate):** 30-40%, meaning the share of insurer-coverholder pairs that might end up on one shared platform within 2-3 years. *Judgement: no published figure exists.* Evidence that it's a minority:

- Lloyd's had 57 managing agents but over 3,000 approved coverholders at the end of 2025 ([Lloyd's](https://www.lloyds.com/about-lloyds/what-is-lloyds/the-lloyds-market); coverholder count as cited by [V7 Labs](https://www.v7labs.com/blog/delegated-authority-insurance) from the Lloyd's 2025 Annual Report), spread across many countries, so each managing agent deals with dozens of coverholders.
- A Lloyd's coverholder may hold binding authority agreements with several different managing agents ([Lloyd's coverholder guidance](https://www.lloyds.com/market-resources/delegated-authorities/coverholders/welcome)), so it can't run each insurer's platform.
- Delegated business still flows through bordereaux files, inboxes and spreadsheets with manual reconciliation ([Deloitte](https://www.deloitte.com/ca/en/Industries/insurance/perspectives/intake-commercial-insurance-scaling-people-fixing-problem.html)), which suggests mixed systems are the norm.
**To test:** ask DA managers what share of their coverholders use the same system as them (also a Module 1 kill criterion).
**Their distribution advantage:** they're already installed as the policy admin or bordereaux system at the carriers and MGAs, with procurement, security approval and data already in place. Authority checking becomes one more module sold to an existing customer, with no new supplier to approve.

---

## 90-Day Encroachment Plan

*Your partner played the Big Tech attacker. What was their plan to kill you?*
*(Breakout run December 2026. The most dangerous plan came from Microsoft, because it's already installed on both sides of the binder: insurers and coverholders.)*

**Attacker:** Microsoft, Head of Product for Microsoft 365 Copilot in financial services.
**Attack vector (target the weakest loop):** Network. PenSync needs several insurers sharing coverholders before its network compounds. Microsoft doesn't need a network: binders sit in SharePoint, coverholders' rating sheets are in Excel, and underwriters work in Outlook and Teams, on both sides.
**Weeks 1-4 - what they ship:** a "Delegated Authority agent" in Copilot. It extracts authority rules from a binder in SharePoint, highlights every cell in a coverholder's Excel rating sheet that breaks them, and sends each mismatch to the underwriter in Teams. No new supplier, no security review, included in the existing licence.
**Weeks 5-8 - how they poach users:** go to the coverholders directly with a "binder check" button in Excel that runs before binding. Both sides of PenSync's network are now on Microsoft without agreeing to connect to anything. Demos at the LMA and with large brokers spread it by word of mouth.
**Weeks 9-12 - why users don't come back:** the check runs inside Excel and Teams, so it becomes how work is done. The mismatch history sits in the customer's own SharePoint, and PenSync's business case has to beat "zero extra cost", so the pilot never starts and the network never forms.
**Your defense:**
1. **Copilot checks a file; PenSync checks the truth.** Copilot reads whatever document it's pointed at and can't tell whether it's the current binder, whether a later endorsement changed it, or whether a person confirmed the rules. PenSync holds one confirmed, versioned set of authority rules, updated the moment an endorsement is agreed, so every check on either side runs against the current binder.
2. **Reach beyond spreadsheets.** Many coverholders rate and bind in their own policy admin systems or broker platforms, not Excel. PenSync connects to those; a file-based assistant can't.
3. **Provable, not just convenient.** PenSync records which rule version applied to each bound policy and how every mismatch was resolved, in one place. That's the evidence the LMA coverholder audit, Lloyd's oversight and the FCA ask for; mismatch messages scattered across Teams and SharePoint aren't.
4. **Don't compete on convenience or reading.** Accept rules extracted by Copilot or ChatGPT as an input, and connect first to coverholders shared by several insurers so the network starts before the habit forms.

**Honest verdict:** the attack exposes a real crack. Where both sides already live in Microsoft 365 and the coverholder rates in Excel, Copilot is a serious threat. PenSync's moat holds where binders change often, where coverholders run other systems, and where proof matters to auditors and regulators.

---

## Notes on the estimates

**The three "% of value at risk" figures are judgements, not sourced numbers.** No one publishes how many insurer-coverholder pairs share one platform, so the 30-40% for adjacent expansion is an estimate. The evidence found (December 2026) supports "a minority":

- **One coverholder, several insurers.** Lloyd's guidance says an approved coverholder may enter into multiple binding authority agreements with different managing agents ([Lloyd's](https://www.lloyds.com/market-resources/delegated-authorities/coverholders/welcome)). A coverholder can't run every insurer's platform at once. How many coverholders typically do this is still to test.
- **Few insurers, many coverholders.** There were 57 managing agents at Lloyd's at 31 December 2025 ([Lloyd's](https://www.lloyds.com/about-lloyds/what-is-lloyds/the-lloyds-market)), and 3,015 approved coverholders, as cited by [V7 Labs](https://www.v7labs.com/blog/delegated-authority-insurance) from the Lloyd's 2025 Annual Report. That's dozens of coverholders per managing agent, across many countries.
- **Mixed systems are the norm today.** Deloitte describes delegated business as still flowing through bordereaux files, inboxes, spreadsheets and manual reconciliation ([Deloitte](https://www.deloitte.com/ca/en/Industries/insurance/perspectives/intake-commercial-insurance-scaling-people-fixing-problem.html)). V7 Labs describes DA managers receiving bordereaux exported from each coverholder's own system, with column headings that vary from one to the next.
- **The gap.** A 2026 Vertafore survey of US specialty insurance professionals found 70% use a policy administration system in daily work ([Vertafore](https://www.vertafore.com/sites/default/files/documents/mga-workforce-report-whitepaper-2026.pdf)). That shows most MGAs have *a* system, not whether it's the *same* system as their insurer's, which is the figure nobody publishes.

**How to say it in class:** *"No one publishes this figure, so it's my estimate. Coverholders far outnumber managing agents, often hold binders from several of them, and delegated business still runs on spreadsheets and email, so shared platforms look like a minority. It's my top question to test with practitioners."*

**To test with practitioners:** what share of a managing agent's coverholders use the same system as the managing agent, and how many coverholders hold binders from more than one managing agent.
