# Template 10 · Pattern Decision Table and Anti-pattern List

> Companion chapter(s): Chapter 10. The three tools are in the order you use them. Learn the spectrum first (10.1), then take every step where AI intervenes through the criteria card by card (10.2/10.3), and last, give the design a physical with the anti-pattern list (10.4).
> When to use: Use when someone proposes an agent, fine-tuning, or any design with more than one model step.
> License: Every template in this book may be modified freely and used in your work, no attribution needed.

---

## 10.1 The Pattern Spectrum at a Glance

The first four are ordered from dumbest to smartest by who decides the next step. The further down, the higher the capability ceiling and the harder it is to draw a shape for the error. The last two answer where the knowledge comes from. They are outside this order and combine with any of the first four.

| Pattern | In One Line | The Most Typical Misuse |
|------|-----------|--------------|
| **Rules** | Deterministic logic. Same input, necessarily the same output | Hardcoding a tacit judgment that will drift (Chapter 6, failure mode 4) |
| **Structured extraction + rules** | The LLM does only the unstructured → fixed schema conversion, and everything downstream is deterministic logic | No schema validation, and the extraction output goes into the store as fact |
| **Single-step LLM** | One call completes one judgment or conversion, and the output goes into a human review step | Output with no format limit and no reason attached, leaving the reviewer nothing to review |
| **Agentic workflow** | Multiple steps. First a flow whose steps are fixed in code, then an agent where the model picks its own next step | Put into a step where the errors go outside and nobody backstops them |
| **RAG** (knowledge source) | Retrieval over a trustworthy corpus + generation of an answer with citations | Nobody maintains the corpus itself, or it is used to answer exact-field questions (query the store when a query is what is called for) |
| **Fine-tuning** (knowledge source) | Changing model weights with annotated data | Using it on a problem a prompt could solve |

---

## 10.2 Pattern Decision Cards (Six Patterns × Five Criteria)

**Usage**. The judgment for every cell is in the decision table of [Chapter 10](../chapters/ch10-pattern-selection.md), and the fillable version is in the repo's `decision-table/`. Run it once per AI intervention step, not once per project. Rules, structured extraction + rules, single-step LLM and agentic workflow are the ladder, read in order, and you stop at the first pattern that passes all five. RAG and fine-tuning are knowledge sources, read only when the step needs knowledge the model does not carry. Where a judgment does not hold in your step, that pattern is out. An upgrade admits eval only (Chapter 11). In reverse, if the evidence says upgrade, "never use agents" is just as much a dogma.

The table below lists only what the chapter's table leaves out and what is easy to miss when filling it in.

| Pattern | What to add |
|---|---|
| **Rules** | When it is wrong it stays wrong, but one fix ends it. The default for zero-tolerance steps, exhaustively testable |
| **Structured extraction + rules** | Usable in near-zero-tolerance steps, provided the validation layer really exists. The extraction output is derived data, trustworthy only once it climbs to validated (Chapter 9). The spot check needs an owner on the receiving side, and for as long as that owner is you, this row is your own permanent liability |
| **Single-step LLM** | Pin the output format and require a reason, and verification comes down to "a person checks the reason." Prompts go into version control, against drift from model updates and quiet edits |
| **Agentic workflow** | 99% per step leaving about 36% over 100 steps is the arithmetic with no check between steps, and a check after each step changes it. If any step sends an action outside, the whole chain is reviewed as zero tolerance. The number of steps is settled only at run time, so latency and spend are unpredictable (Chapter 16). "Only the builder can fix it" means, inside a company, that you are locked in |
| **RAG** | "Should have been retrieved and was not" is hard to verify. The corpus decays slowly, so name a maintenance owner and a cadence |
| **Fine-tuning** | A newly found way of failing means retraining, not a patch. Most sites cannot accumulate the annotations, and once accumulated they go out of date. Inference may be cheaper, but ask first whether the training bill is worth it. Taking it over needs a retraining pipeline, an annotation team and a regression eval, none of them optional |

---

## 10.3 Filling-In Process Checklist

- [ ] **When the proposer is your manager or the architecture committee, first get the sponsor's endorsement of "ruling by the table" as a procedure**, not his endorsement of one design. With the procedure endorsed, every step goes row by row through the same table, including the ones you propose yourself, and what is argued in the meeting is a proposal against a table, not you against the proposer. For a peer's proposal you can skip this item.
- [ ] List the AI intervention points first. Which steps in this system does AI intervene in? One line per step (an intervention point = one decision or one conversion, not one feature module).
- [ ] For every step, write down three things before you look at the cards:
  - The step's **error tolerance** (how many times may it be wrong? who sees it when it is, how fast, and can it be recalled?), carrying on from Risk, one of Chapter 7's five questions.
  - The **real position** on the fitness ladder of the data the step consumes (cite the conclusion of the Template 9.2 scorecard directly).
  - Which layer of the **decision rights boundary** the step sits in (sense / advise / act / decide, Template 8.2). For steps at the act layer and above, tolerance is preset to zero tolerance.
- [ ] Work down from the "Rules" card, taking each pattern through the five criteria, and stop at the first pattern that passes all five.
- [ ] When somebody proposes jumping to a pattern further down, **have the proposer fill in the table himself** (what Anchor & Helm did in Chapter 10). A judgment can only be rebutted. It cannot be overruled by rank.
- [ ] A rejected pattern proposal goes into the scope decision log (Template 8), and the revival condition is written as an event. "The eval shows the current pattern cannot clear the threshold" is the standard form.
- [ ] Mark the selection conclusion with its date and its premises. Fill it in again when a premise changes (data fitness improves, the eval goes live, the decision rights boundary moves up). Pattern selection, like fitness, is a state, not a property.

**A filled example (Anchor & Helm, step one, missing-document detection).** Filling a step in to this depth is enough.

| Item | Filled in |
|---|---|
| Precondition: error tolerance | A wrong extraction chases the wrong document or misses a chase; the result lands in the internal queue first, where the reviewer sees it and can change it before any chase goes out, so it can be undone |
| Precondition: data fitness | Document emails have read-only access, so they reach accessible; emails are free text with no fields, so they fail interpretable. The extraction output is derived data and climbs toward validated through spot checks |
| Precondition: decision rights layer | Advise layer, a person decides whether to chase |
| Rules | Error tolerance ✓, verifiability ✓, data requirements ✗ emails have no interpretable fields. Out, the last two cells need no filling |
| Structured extraction + rules | Error tolerance ✓ error fenced into the extraction step, schema validation catches format errors; verifiability ✓ four fields can be validated, a weekly spot check of twenty rows watches for semantic errors; data requirements ✓ emails already connected, plus a spot-check sample set; latency and cost ✓ one call per email, batchable; maintainability ✓ the two engineers own the extraction pipeline, the spot-check owner is named on the handoff list |
| Selected pattern | Structured extraction + rules, a four-field schema (document type, party to act, promised time, source email number), any output outside those fields rejected |
| Rejected proposal | Multi-agent drafting with one-click send (step three), first failing cell is error tolerance, external, cannot be recalled, the backstop is empty. Goes into the scope decision log, revival condition, the advise layer's acceptance data hits target and the eval shows rules plus a single step cannot clear the threshold |
| Selection premises | Set in week 7; review once the Chapter 11 eval exists |

---

## 10.4 Anti-pattern List

Matched to Chapter 10's failure modes and extended. Each entry gives a warning signal (the actual words you can hear at a review) and a corrective action.

| # | Anti-pattern | Warning Signal (Actual Words) | Structural Root Cause | Corrective Action |
|---|--------|------------------|-----------|----------|
| 1 | **Resume-driven architecture** | "This project is a good chance to get fluent in the agent framework" | How new the stack is calibrates an engineer's market value. The project account settles in three months, the resume account settles the same day. The department's annual report also needs a line that says "we shipped agents," and that pressure runs top down, onto the line that runs your schedule and your review, which is harder to push back on than a resume | Proposals go through the decision table, and the criteria recognize neither learning value nor the wording of a report. Schedule the learning separately, off the critical path |
| 2 | **The demo's pattern straight into production** | "The demo already runs, do not tear it down" | A demo selects on how impressive it is, production on whether it can be backstopped. "It already runs" manufactures the illusion of a sunk cost | Go through the table again before production. Demo assets can be reused piece by piece (prompts, schema). The architecture is not inherited |
| 3 | **Uncertainty into a step that cannot be wrong** | "Just let the model work out this amount while it is in there" | Probabilistic behavior is invisible on an architecture diagram. Tolerance is a property of the step, and if it is not drawn nobody aligns on it | Mark the tolerance and the backstop at every AI intervention point on the architecture diagram. Before a generated number enters a deterministic step there has to be a layer of validation or a person in between |
| 4 | **Reverse dogma** | "We had an incident last time, so no LLM goes to production" | An incident sets into a ban, and a ban is cheaper than judging case by case | Replace the ban with the decision table. If eval evidence says upgrade, upgrade, one layer at a time |
| 5 | **Generalizing into a platform, agents ahead of time** | "Build it general-purpose and it will run any process later" | The legitimate raw material for abstraction is repetition (Chapter 8). The generality of LLMs made a platform demo cheap, and production cost did not move | Go back to the thin slice. Platform proposals go into the scope decision log, with the revival condition "after the second slice lands" |
| 6 | **Fine-tuning a prompt problem** | "The results are unstable, a bit of fine-tuning will fix it" | Fine-tuning sounds "more engineering" than editing a prompt, and it justifies a budget | Exhaust prompts and schema constraints first, comparing with the eval. Fine-tuning has to answer "where the annotated data comes from, and who retrains when it drifts" first |
| 7 | **Using RAG as a database** | "Ask it how much this claim paid out and it can answer" | The generative interface hides the fact that an exact field calls for an exact query. A retrieval hit is not the same as a correct fact | Exact fields go through queries and rules. RAG answers only questions whose answer lives in a document, and always with citations |
| 8 | **Chained LLMs in place of deterministic logic that works** | "Have an agent judge whether these two records are the same claim" | Doing deterministic work with a probabilistic component feels "smarter." The right answer to a broken linkage is repairing the join key (Chapter 9) | What can be joined is not generated, what can be looked up is not inferred. Leave the LLM only the conversions deterministic logic genuinely cannot do |
| 9 | **Talking about upgrades with no eval** | "Users say it is not smart enough, let us go multi-step" | "Feelings" are cheap and cannot be rebutted. With no eval in place, the loudest feeling wins | Freeze the upgrade question and build the eval first (Chapter 11). An upgrade proposal has to cite which class of cases the current pattern fails the threshold on |
| 10 | **A backstop in name only** | "There is human review anyway" | Review is treated as a disclaimer rather than a design object. Review with no time, no ability, and no authority is review in name only | Accept it against Chapter 12's three oversight questions. Is there time to look? The ability to judge? The authority to stop it? The reason column and the daily volume are design parameters, not footnotes |

**How to use it**. Before a design review, send this table to the whole team and have each person tick anonymously "which of these we are committing right now." Any entry with two or more votes goes on the review agenda. The value of an anti-pattern is not in naming it afterwards. It is in making it unsayable beforehand.

---

## Code Hooks

The companion repo provides (this repository's `repo/` directory):

- [`templates/pattern-selection/decision-table/`](https://github.com/hallieren/the-last-mile/tree/main/repo/templates/pattern-selection/decision-table/): the decision table in electronic form and the prompt that generates the intervention point list
- [`templates/pattern-selection/schema-check/`](https://github.com/hallieren/the-last-mile/tree/main/repo/templates/pattern-selection/schema-check/): schema validation scaffolding for extraction-type steps (field type / enum value / required field validation + a rejection log)
- [`templates/pattern-selection/spot-check/`](https://github.com/hallieren/the-last-mile/tree/main/repo/templates/pattern-selection/spot-check/): the spot-check log (sampling, ruling, semantic error classification)
