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
