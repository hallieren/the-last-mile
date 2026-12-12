# The running budget at L2: cost, latency, error, degradation

**Load this reference when:** the bill arrived and someone asks "is this number normal"; P95 is over the line; there is no fallback, the LLM went down and the queue went blank; the monitoring is uptime and error codes only (L2, production).

Source: chapter 16 (`docs/chapters/ch16-production-engineering.md`); template 16 (`docs/appendices/template-16-production-readiness.md`).

## Contents

Decisions: the four ledgers · one owner per ledger · minimum observability set · degradation · cost and retry moves · readiness rules. Procedures: stand up the running budget · run a degradation drill. Detectors. Key judgments. Templates. Vendor seat.

## Decisions

### Running budget

**Design the running budget like a feature, before launch.** Traditional "launch it, then hand it to ops" rests on three premises an AI system breaks: cost grows linearly with calls and no marginal cost trends to zero (a stuffed context pays in latency and diluted attention even with provider caching); the latency distribution has a long tail that lands on the business rhythm, P50 looks good and P95 kills you; quality drifts silently with no exception stack and no alert, the first to notice is a front-line hunch. Uptime, error codes and resource usage are blind to all three. The budget holds a place in the architecture, the schedule and a vote at the launch gate.

**Stand up four ledgers, one budget line, one action on breach, one named owner each.**

| Ledger | Records | Budget line | Action on breach |
|---|---|---|---|
| Cost | Cap on cost per item, plus the monthly total | Worked back from business value: what the labor hours one item saves are worth, system cost allowed only a fraction of it. Never from last month's bill | Cost review the same day, not at month end |
| Latency | The P95 cap, not the average, with the peak window on its own line | Worked back from the user's rhythm: from opening the queue to being able to work, how many seconds can they wait | Degrade, or extend precomputation |
| Error | Per-category error rate caps | The eval spec threshold table carried over as is, build nothing new: unsafe 0 (rule), concern ≤ 10% (rule), useless ≤ 20% with the trend not rising (rule), measured by online sampling | Rework; a kill criteria trigger means pause |
| Degradation | A fallback for every AI dependency point | "The drill passed": really pull the dependency and the core process still runs | A dependency point with no fallback does not launch |

**Name exactly one first-line owner per ledger.** The test is whose budget or whose daily actions a breach hits directly; everyone else related is a countersignature. The owner need not be the fixer, but the breach alert lands in one inbox. Two names is the same as no name. Bind each ledger to a fixed moment when its numbers are read; anyone may read them is the same as nobody reads them.

**Write the limits before the bill does.** Rate limits and timeouts each state what happens when hit. Anything that loops gets a cap on steps and tokens per run. Cost is attributed per run to a system and a user, and a run near its budget is steered to finish inside it before being halted. The dashboard is a smoke detector, not a leaderboard. Cost is only readable next to value.

**Make the account separable before opening the cost ledger.** Calls mixed into a shared gateway or one cloud account show nothing at month end. FinOps tagging or a showback line for this system is the precondition, not a bonus. Split usage by system first, then talk about moving it.

**Hand the budget to the business side, or accept permanent ops.** The business side is a real owner only once it takes the budget; whoever holds the budget holds the priorities. If the money stays on your project funds, your cost center feeds it forever and the team that feeds it becomes its ops team. The running budget sheet becomes the budget account at handoff, renamed row by row.

**Build the minimum observability set, three pieces; missing one, a ledger cannot be kept.**

| Piece | What it is | Rule |
|---|---|---|
| End-to-end trace | Any single suggestion replayable: input snapshot, what was retrieved, prompt and model version, which rules hit, final display | A trace is not the decision trail. The six trail fields are an audit commitment, "who decided what"; the trace is engineering replay, "why does this suggestion look this way". One chain, two readings; build both. The record also carries tokens in and out and latency for every call, and each tool call with its arguments and result, so the cost and latency ledgers reach a single suggestion |
| Online eval sampling | Golden cases replayed on a cadence, plus a share of production output spot-checked by human review, booked by the eval spec categories | When people cannot keep up a model screens first, but its verdicts count only once calibrated on a human-annotated sample with disagreement read per category. On the unsafe class the model may only report, never release |
| Drift signals | Sudden-change alerts on the input distribution (mix, amounts, types) and on the override rate | When the override rate moves, the input or the model moved first |

Online eval sampling and drift alerts launch at the same rank as uptime monitoring, not in phase two.

**Degrade by cutting intelligence to protect the process.** Traditional degradation cuts features to protect the core. The dumbest thing that works, the rules layer, is the floor in normal times and the fallback when supply is cut; it is an asset, not scaffolding, and needs an owner, tests and updates as business rules change. "System under maintenance, please try again later" is not a fallback; a fallback runs the core process. "Expensive" is a failure shape alongside down and slow; write the cost-breach degradation (route to a smaller model, lower the sampling frequency, narrow the scope) in advance.

**Take the four cost moves in this order; they do not contribute equally.**

| Order | Move | What it cuts | Magnitude |
|---|---|---|---|
| 1 | Stop recomputing on every refresh (only items with a new event recomputed) and cap retries | The number of calls | Largest |
| 2 | Cache the static part of the prompt: the manual, identical on every call, moves to the front with the item's content after it, and the provider bills the repeated prefix at a discount. Also cache extraction results for stable inputs; anything passing schema validation goes into the cache | Paying again for the largest block in each call, and twice for the same input | Behind the first; not a word of the manual changed and the golden cases were still replayed, changing the call path has to clear the eval, discipline not ceremony |
| 3 | Send the queue precomputed before the morning peak through the provider's batch interface; nobody is waiting on those calls | Unit price of the precompute | Lower unit price |
| 4 | Only then consider retrieval or a smaller model. Moving the manual into retrieval saves more but adds a failure mode, the passage that should have come along is not retrieved, and that miss does not show. Long-tail items routed to a smaller model; the eval decides where the split goes | Price per call on a small share of items | Routing is the smallest, under a tenth of total savings (illustrative); gateway-style routing saves 10–20% of inference cost (illustrative) |

Combined, cost per item fell to 1/6 (illustrative). Set retry discipline by call cost: pulls keep three attempts with doubling intervals (rule); LLM calls get backoff plus a retry budget of at most two attempts per item (rule), over the limit the row goes to the "pending human" column. Latency moves: precompute the queue before the morning peak; make the refresh asynchronous, show the latest result at once with its timestamp, update in the background.

**Pass the readiness gate out loud.** Any "no" on the checklist is either fixed or accepted out loud at the escalation decision meeting with the accepting person written down; passing in silence is not passing. The cost instrument produces numbers daily, split by step; the month-end bill is a confirmation, never news. The degradation trigger is automatic, not somebody switching by hand at night. An alert that has never fired needs one firing manufactured for it; an alarm that does not sound is more dangerous than no alarm. Ownership items: budget account accepted in writing by the business owner; cost booking standard settled (chargeback / showback / not booked); one cross-department first-line owner per ledger; reconciliation cadence set as who, which day of the week, which page.

**Keep the sheets to their rules.** Running budget sheet columns: Ledger / Metric / Budget Line / Alert Line (ahead of the budget line, at 80% (rule)) / Current Value / Action on Breach / Ledger Owner. Not one error ledger row is newly invented; it and the eval spec threshold table reference each other. Current value is updated at each weekly reconciliation; two consecutive weeks blank (rule) means the observability set has a hole. The owner column takes a person, not a department; this sheet is the working ledger of the operating handoff. Degradation register columns: AI Dependency Point / Failure Shape (down / slow / expensive) / Fallback / What the User Sees / Trigger and How / Date Last Drilled / Owner.

## Procedures

**Stand up the running budget (before the launch gate).**
1. Make the account separable, FinOps tag or showback line, and work out cost per item once (last month's bill ÷ items handled); take it to the system owner and ask "do you know this number".
2. Set the four budget lines from value and rhythm, the error rows copied from the eval spec threshold table, the alert line at 80% (rule).
3. Name one first-line owner per ledger by the breach test; write countersignatures separately; set the reading moment (who, which day, which page).
4. Build the trace, the online eval sampling cadence and the drift alerts; manufacture one firing for every alert.
5. Make recomputation incremental and set retry budgets by call cost; open the largest prompt, move the static blocks to the front and cache them; precompute before the peak through batch; retrieval last; re-clear the eval after any call path change.
6. Walk the readiness checklist at the escalation decision meeting; every "no" is fixed or accepted out loud with a name.
7. Write into the sheet's footer that at handoff this page becomes the business line's budget account.

**Run a degradation drill (before launch, every 90 days (rule), and after any model swap or call path change (rule)).** Keep a model retirement calendar next to it: pin a specific model version in the calls, register the retirement date of the version in use with a named owner, and set aside the budget for each change (full golden cases rerun, disagreement review, one more drill). The real margin is the notice period minus your re-verification time.
1. Register the dependency point with its failure shape, fallback, what the user sees, trigger and owner.
2. Really cut the dependency, on production data, with real users present; hang it on the company's annual disaster recovery or business continuity drill by adding one line (which dependency, what it falls back to, who watches).
3. Pass condition one: review carried on through the half hour. Pass condition two: asked afterward "did you notice", most say no.
4. A failed drill blocks changes to that dependency point until the drill is made up; record the date.

## Detectors

- Pull the LLM dependency in test for ten minutes; if the core process is not left, you have no degradation path and the rules layer was deleted as scaffolding.
- If the monitoring list is uptime, error codes and resource usage, an all-green dashboard is the most dangerous thing you own.
- If the month-end bill is the only cost monitoring, the feedback is thirty days late by nature and cost per item is on no engineer's panel.
- Ask any ledger owner "did it break a line last week"; no answer means that ledger is not running. A title in the owner column means nobody reads it.
- Whichever ledger you cannot put a name to is the address of your next incident.

## Key judgments

- "The running budget has to be designed like a feature."
- "Do not delete the dumbest thing that works. It is your degradation path."
- "A system 100% online does not mean it is still saying the right things."

## Templates

- Production readiness checklist, running budget sheet, degradation path register: `docs/appendices/template-16-production-readiness.md` §16.1–16.3.
- The error ledger copies the threshold table of `templates/eval-spec.md` (`docs/appendices/template-11-eval-spec.md`) §11.1.4; a breach pauses through `docs/appendices/template-14-stage-gates.md` kill criteria.

## Vendor seat

The running budget applies as is on the vendor side; the budget account still has to land on the client's business line. A line in a contract is not a working mechanism.
