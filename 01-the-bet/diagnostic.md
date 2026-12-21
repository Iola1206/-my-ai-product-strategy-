# Three-Axis Vulnerability Diagnostic

## Product

**Product:** PenSync, authority alignment for delegated authority. AI reads binder wordings and endorsements into versioned authority rules that a person confirms, checks that each coverholder's own system still enforces them, and helps fix whichever side is wrong (sync the coverholder's system, or route a binder change to the authorised underwriter) before policies are bound outside authority.
**Your Role:** Product lead for the bet (independent; previously a product manager in London Market delegated authority).

**AI value archetype:** mainly Oracle (surfaces hidden misalignment between the binder and the coverholder's system), partly Automator (removes manual re-keying of binder terms).

**Scoring basis:** scored as PenSync would stand at launch (first pilot), using the December 2026 market baseline research. Scale: 1 = pain, 5 = strong (partners attack next).

- **Why Now:** Lloyd's sunset Blueprint Two (March 2026) and moved to step-by-step modernisation and common data standards, so no single central platform will close the binder-to-system gap soon; the FCA is reviewing MGA governance; CBAA is making binder terms machine-readable. Delegated authority is about 45% of Lloyd's premium.
  
- **Cost of the Problem:** an MGA bound Lloyd's underwriters on the wrong basis of cover: over $8m in damages plus about $2m legal costs (Lockton, 2026); a $572,773 judgment against an agency (*Star v. A.M. Skier*, 2009). Neither source names the cause.

---

## Scores

### Contextual Moat — 3/5
*Workflow depth × switching cost. Would users leave in a weekend if a competitor showed up?*

**Score rationale:** PenSync sits between the registered binder and the coverholder's binding workflow. It holds the versioned authority record, every mismatch, and every resolution decision (coverholder fixes, underwriter-agreed endorsements, decisions on affected policies), which becomes audit evidence an insurer won't easily walk away from. It isn't a 4 because, at launch, it's a layer on top of other systems: the coverholder's policy system still does the binding, so an insurer could switch PenSync off without stopping business. The moat deepens as the resolution and audit history builds.

**Named attacker (from partner challenge):** Damco InsureEdge, an MGA platform that markets "real-time binder compliance" inside its own system. Where a carrier and its coverholders share one platform (InsureEdge, Guidewire, Novidea), the platform checks authority natively and PenSync isn't needed. The risk is limited because most carriers' coverholders run on many different systems.

---

### Data Advantage — 2/5
*Proprietary signal that compounds with usage. What do you see that OpenAI doesn't?*

| When | Score | Why |
|---|---|---|
| Today | 1 | No customers, so no data |
| First pilot | 2 | AI corrections and mismatch history start to build, for one insurer |
| If insurers pool data | 3 | Misalignment and breach history across many insurers, which nobody else holds |

The headline score of 2 is the score at launch (first pilot), consistent with the other two axes.

**Score rationale:** what compounds is the record of corrections to AI-extracted rules (which clauses it misreads) and the history of mismatches and resolutions per coverholder, per binder clause and per coverholder system. Over time that could show which coverholders and rules tend to drift. But the binder wordings themselves aren't proprietary, and the LMA's machine-readable binders (CBAA) will make clean binder data available to everyone. Pooling across insurers is untested.

**Named attacker (from partner challenge):** V7 Labs (V7 Go), a document-AI platform already used in the Lloyd's market that reads binders and cross-references bound risks against delegated authority parameters before binding. It is building binder and breach data across many customers now, and adding a misalignment check would be a small step.

---

### Platform Exposure — 3/5
*Encroachment risk × pivot speed. If Apple/Google/OpenAI ships your hero feature native — then what?*

**Score rationale:** the reading step is exposed. ChatGPT or Gemini can already read a binder PDF and list its limits and territories, and CBAA wordings will make that easier. What a frontier platform is unlikely to ship: versioned rules confirmed by a person, connections into many different coverholder systems, the check of which rule version each policy was bound against, the resolution workflow (coverholder approval, underwriter endorsement) and an audit trail a regulator will accept. As a small product, PenSync can change direction quickly. It isn't a 4 because the most visible part of the demo, "AI reads your binder", is what a platform gives away free.

**Named attacker (from partner challenge):** OpenAI, ChatGPT Enterprise: an underwriter uploads the binder and asks for the authority rules, with no new supplier needed. Longer term, the LMA's Computable Binding Authority Agreement (CBAA) reduces the need to read wordings at all.

---

**Total: 8/15.** Realistic long-term ceiling around 12/15 (moat 4 as the trusted authority record, data 4 with pooled history, platform 4 by connecting to market infrastructure rather than competing with it).

## Top Vulnerability
Reading binders is becoming a commodity (ChatGPT plus CBAA), and platforms such as InsureEdge, Guidewire and V7 check authority natively, so PenSync only wins where carriers and coverholders use *different* systems and must own the resolution history before an incumbent does.

**Why the problem is still worth solving: what it costs when business written outside authority isn't caught in time**

| Case | What happened | Cost | How PenSync would catch it earlier |
|---|---|---|---|
| MGA binds Lloyd's underwriters on the wrong basis of cover ([Lockton, 2026](https://global.lockton.com/gb/en/news-insights/5-common-claim-trends-for-mgas-and-how-to-mitigate-them); parties not named) | An E&O policy for US film companies was bound on a loss-occurring basis instead of claims-made. The error surfaced only when a class action was notified. | Over USD 8m in damages plus about USD 2m in legal costs | "Claims-made only" becomes a confirmed rule; a coverholder system allowing loss-occurring cover is flagged before binding, or the policy is referred at binding |
| *Star Insurance Co. v. A.M. Skier Agency* ([E.D. Mich., 2009](https://law.justia.com/cases/federal/district-courts/michigan/miedce/2:2007cv11069/219262/35/)) | An agency bound a workers' compensation policy without following the insurer's guidelines on disclosed aircraft use. A company plane later crashed. | USD 572,773.53 judgment against the agency | "Aircraft exposure = refer" becomes a rule the coverholder's system enforces, so the risk goes to the underwriter instead of being bound |
| Lloyd's market ([Insurance Journal, Oct 2024](https://www.insurancejournal.com/magazines/mag-features/2024/10/21/797417.htm)) | Lloyd's said poor delegated business arrangements were a key cause of worsening loss ratios between 2013 and 2019. | Market-wide deterioration in loss ratios | Continuous alignment checks replace discovery at the bordereau or audit |

Neither case source states what caused the error, so these show the cost of binding outside the rules rather than proof that misaligned system rules were the cause.

## Confidence Level
**M.** The broader problem (business written outside authority, found late) is documented by Lloyd's, the FCA and reported cases. That misaligned coverholder system rules are a common cause is a hypothesis still to test with practitioners.
