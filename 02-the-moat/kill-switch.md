# Kill Switch Audit

**Product:** PenSync. **Primary vendor:** Anthropic (Claude). The Module 1 prototype makes a live call to Claude for the alignment check.

**Where the AI sits:** PenSync uses a large language model (LLM) for two jobs: reading binder wordings and endorsements into structured rules, and explaining mismatches in plain English. Comparing confirmed rules with the coverholder's system is ordinary code, not AI. So the model runs when a binder or endorsement changes, not on every policy or every check. This design decision is the main reason a vendor shock is survivable.

## Vendor Dependency Assessment

| Dimension | Current State | Risk Level | 48-Hour Action |
|-----------|--------------|------------|---------------|
| **Provider** | One provider (Claude), called directly from the prototype. No second provider tested, no contract or data-residency terms agreed. | H | Run the same extraction on a second frontier provider (OpenAI or Google Gemini) and one open-weight model that can be hosted in the UK, using 5 synthetic binders. Record accuracy, cost and speed for each. |
| **Abstraction** | Prompts and the output format live inside the prototype page. | H | Move every model call behind one function with a provider-neutral interface. Move prompts into one versioned file and define the output as a fixed JSON schema (rule, clause reference, clause type, confidence), so any provider must return the same structure. |
| **Routing** | None. Every clause goes to the same model. | M | Route by task: CBAA machine-readable binders skip the LLM entirely. Simple fields (dates, limits, currencies) use a cheap small model or plain parsing. Only complex wording (referral triggers, exclusions, conditions) goes to the strongest model. |
| **Eval** | No automated eval. Accuracy is judged by eye on synthetic data. | H | Build the first eval: the 20 test binders from the Module 1 kill criteria with hand-confirmed rules, scored for accuracy by clause type. Any provider or prompt change must reach at least 90% before release. This becomes the Module 4 golden dataset. |

## Portability Score
**Partial.**
- **Why not Locked:** the AI task (wording to structured rules) is generic, every frontier model can do it, and the checks themselves don't use AI. A switch is days of engineering work, not a rebuild.
- **Why not Ready:** there's no abstraction layer and no eval yet, so we can't *prove* a switch is safe. In a breach-prevention product, an unproven switch is as risky as no switch.
- **Target:** Ready before the first pilot. Two providers pass the eval, one of them can be hosted in the UK, and switching is a configuration change.

## Path to 48-hour swap readiness

| When | Action | Done when |
|---|---|---|
| **This week** | **Build the one door.** Move every AI call in the prototype behind a single function, put the prompts in one versioned file, and fix the output as a JSON schema (rule, clause reference, clause type, confidence). | No code outside that function calls a provider directly. |
| **This month** | **Build the test.** Create the 20-binder test set from the Module 1 kill criteria, with rules confirmed by hand, and score Claude against it by clause type. Then run the same set on a second provider (OpenAI or Google Gemini). | Both providers have an accuracy score per clause type, and the 90% bar is checked automatically. |
| **This quarter** | **Make switching a setting.** Add routing (machine-readable CBAA binders skip the AI, simple fields go to a cheap model, complex wording to the strongest), add an open-weight model that can be hosted in the UK, and rehearse a full switch. | A rehearsed switch to the backup provider passes the test set in under 48 hours. Portability moves from Partial to Ready, before the first pilot. |

## If Anthropic doubles pricing tomorrow:
**Impact is small by design.** Extraction runs once per binder or endorsement, not per policy, so the AI is a small share of cost per insurer (to be quantified in Module 3's cost curve).

**48-hour response:**
1. Run the eval on the second provider. If it scores within 2 points of Claude, switch the default by configuration.
2. Turn on routing: CBAA binders and simple fields stop using the expensive model.
3. Cache confirmed rules. A binder is never read twice unless it changes.
4. Pricing to insurers stays per coverholder connected, not per AI call (Module 3), so a model price shock lands on PenSync's margin, not on the customer's bill, and is fixed within days.

## If Anthropic ships a competing product:
**Scenario:** Anthropic (or OpenAI) ships an insurance agent that reads binders and lists authority rules, sold straight to managing agents.

**What they can't replicate quickly:**
- **Connections into coverholder systems:** adapters for many different coverholder rating sheets, policy admin systems and broker platforms, and the coverholder's own approval to receive rule updates. These are relationships and integration work, not model capability.
- **The confirmed, versioned rule record:** each rule confirmed by a named person, tied to the binder clause and endorsement, with a record of which version each policy was bound under.
- **The resolution workflow and audit trail:** who decided which side was wrong, the underwriter-agreed endorsement, and what happened to policies already bound. This is evidence for the LMA coverholder audit, Lloyd's oversight and the FCA.
- **Correction and drift history:** the misread rate by clause type and drift patterns by coverholder and system, built through the data flywheel.
- **Neutrality:** a carrier-neutral layer that coverholders can connect once for all their insurers. A model vendor has no reason to build insurance-specific integrations for each system.

**What they would take:** the reading step (15-20% of value, see the threat assessment in `data-flywheel.md`). The response is to treat their model as one more supplier behind the abstraction layer and ship that same week, not to fight it.
