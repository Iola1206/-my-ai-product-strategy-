# The Prototype Bet

## What I Built
A one-page clickable prototype of PenSync. A delegated authority manager sees their coverholders and whether each is aligned with the registered binder, clicks "Check alignment", and the AI compares the rules running in the coverholder's system with the binder and its latest endorsement. It returns an alignment report: each mismatch with the binder clause quoted, what the coverholder's system has instead, and the policies bound under the wrong rule. The manager resolves each mismatch by deciding which side is wrong: fix the coverholder's system (synced automatically for coverholders who switch sync on, or flagged for a manual fix if not), send a binder change to the authorised underwriter to agree as an endorsement, or close it as a data error or false alarm. They also decide what happens to policies already written. Once fixed, the coverholder shows as aligned, and every step is recorded in a decision log. All data is synthetic and the approvals are simulated.

## Tool Used
Claude (hosted artifact, with a live AI call for the alignment check).

## Prototype Link
https://claude.ai/artifact/QK9fThfpWSKHoMRVyR8bpg

## AI Value Archetype
Oracle (surfaces hidden misalignment between the binder and the coverholder's system), with an Automator element (removes manual re-keying of binder terms).

## The Bet in One Sentence
We bet that coverholders' systems fall out of line with the binder often enough to cause costly breaches, and that delegated authority teams will use a carrier-owned source of truth that checks every coverholder system against the current binder, and helps fix whichever side is wrong, before policies are bound outside authority.

## Kill Criteria
- Fewer than 3 of 10 delegated authority teams have seen a breach **or a near miss** (caught by a manual check, audit or bordereau review) caused by wrong or out-of-date coverholder rules in the last two years.
- AI rule extraction stays below 90% accuracy on 20 test binders after two rounds of improvement.
- Most target coverholders share a platform with their carriers, so the mixed-system gap is too small to matter.
- Tools such as V7 Labs start checking risks directly against the carrier's registered binder, solving misalignment without PenSync.
- Almost no coverholders are willing to switch on sync (receive rule updates from their insurer, with their own approval), leaving PenSync as an alerting tool only.

## Updated for Module 6 (December 2026)
The prototype now follows the strategy as it stands at the pitch, not the Module 1 idea. Same link. It is a guided four-step demo:

![PenSync prototype, December 2026: binder read and confirmed, a coverholder's Excel sheet compared with the binder, and risks checked before binding](pensync-prototype-dec-2026.png)

The four steps:

1. **Read the binder.** AI reads a sample binder and Endorsement 2 into rules, each with its source clause and a confidence label. The reviewer confirms each rule, corrects it (typed value, reason code and optional note; the AI offers other possible readings), or refers anything unsure to the insurer's authorised underwriter. Confirmed rules can be undone and corrected.
2. **Compare systems.** PenSync's checker, which is ordinary code rather than AI, compares each coverholder's system with the confirmed rules. A connection view shows the insurer's system, PenSync and the coverholder's system side by side. One coverholder is an Excel rating sheet with a planted mismatch (PEN-3), and one shows "Not checked: data out of date".
3. **Check a risk before binding.** Risks are checked against the confirmed binder before they are bound: one can be bound, one is blocked (outside the binder), and one is blocked because PenSync can't check it, then released by the DA manager as a false block. While a rule is with the insurer's underwriter, risks are still bound if they are within authority on every possible reading of that rule.
4. **Act on the result.** Fix whichever side is wrong, or record an all clear as evidence of oversight.

Every step is recorded in the decision log. All data is fictional and the approvals are simulated. The AI reading in step 1 is a saved sample, so the demo works the same for every visitor. The checker is real code.

**What changed from Module 1, and why:** in Module 1, AI did the comparison. Now AI only reads the binder, the underwriter confirms, and ordinary code does the checking, because ordinary code gives the same answer every time and can be tested, which the reliability contract in Module 4 needs. Checking before binding and blocking came from the Guardrails (Module 5).
