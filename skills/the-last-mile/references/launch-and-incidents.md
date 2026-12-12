# Launch and incidents at L2: prove the gain, handle the first error

**Load this reference when:** the system just went live; the sponsor wants the gain proved or the report shows only the best week; an error has reached a person and the question is what to say today; the same incident shape came back.

Source: chapter 18 (`docs/chapters/ch18-launch-and-metrics.md`); template 18 (`docs/appendices/template-18-metric-tree.md`); `repo/templates/metric-tree/metric-tree.md`.

L2 settles when the North Star shows a special cause signal and the first incident was handled by process. It is not a date.

## Contents

Decisions: L2 launch and measure. Procedures: before launch; an error reaches a person. Detectors. Key judgments. Templates. Vendor seat.

## Decisions

### L2, launch and measure: prove the gain, not the trend

Build the metric tree before launch. Three layers, every metric with an owner and an action; "a metric with no owner and no action is only scenery."

| Layer | Question it answers | Typical metrics | Action on deviation, examples |
|---|---|---|---|
| North Star (outcome) | Did the improvement happen | The charter North Star, weekly median on a run chart | Two consecutive points back above the baseline median → go through the process layer for the cause; two points prompt a look, the signal is six consecutive points on one side |
| Process (mechanism) | Why it happened, where the lever is | Queue aging; detection lead time; override rate split by suggestion category, no overall average; status-in-doubt list length | Over the line → claimed and cleared the same day; a sudden change in one category → trace that category's rule implementation and list version; continuous growth → re-check the daily cleanup discipline |
| Balancing (cost) | Did the improvement shift the cost | Complaint rate; reviewer overtime hours; running cost per claim | Rising → check chase scripts and frequency; rising → check the queue's daily volume setting; over the line → a cost review the same day |

- Three rules. One North Star, from the charter, no better-looking one set up after launch. Every metric has an owner and an action, or delete the row. Balancing metrics on the same page as the outcome; "the victims of a shifted cost are usually not in the reporting meeting. Only the metric speaks for them." A balancing metric on a separate page is always "next time."
- Metric row columns: Layer | Metric | Definition and Measurement | Data Source | Baseline | Owner (a named person, not a department) | Owner's Reporting Line | Action on Deviation (who does what). Two to four process metrics, at least two balancing metrics (rule).
- If the owner does not report to you, put the whole tree on the business department's own weekly agenda and write the claiming actions into their team SOP. "An action written into the SOP is their job at review time. An action sitting in your email is only your request." Hang the run chart on the business line's existing review, not a meeting of your own.
- If you cannot write a balancing metric, ask "whom is this improvement most likely to shift its cost onto?"
- The tree proves the North Star moved; value takes three more lines. Where the freed hours went: hours given back count as value only when someone assigns them to other work, the business owner fills this line, not you, and unassigned it is a faster queue, not yet a saving. The outcome is reported net, minus the running cost per claim and the review time the system itself takes up. Usage is a gate, not an outcome; an hour saved on something that is not the bottleneck is worth nothing.
- The override rate shows only where people disagreed; wrong suggestions accepted as is are covered by a weekly random re-check of accepted suggestions.
- Baseline discipline. Built before launch from 8 weeks of history (rule), corrected to the definition reconciliation settled (one batch change of definition, not a claim-by-claim recheck). Run chart kept continuously, every point on it, the median as the one reference line. Improvement claimed only on a special cause signal, six consecutive points on the same side of the median (rule). Common cause is the random rise and fall built into the system; special cause is a structural change. Two points give no trend. Five points on one side is one short; say so. When teams go live in batches, the weeks before a later team goes live are a ready-made comparison on the same chart.
- Launch in batches: by team, then by share of volume, with a switch at hand that returns the queue to the old process in seconds. The read before each batch is the same metrics the kill criteria use.
- Not live yet → start collecting the baseline today. Live with no baseline → record from today and say so in the next report; an honest "no baseline" beats a fabricated comparison.
- Fairness spot check on the monitoring surface: override distribution by customer segment every quarter (rule), first check at the end of the first quarter after launch.
- When a resource commitment is offered on the spot, ask which kind it is: moving people is honored now, adding headcount queues for the annual review.

Write the incident runbook before the incident, like the kill criteria. Levels govern response speed; the four grades govern severity, a separate numbering.

| Level | Definition | Response |
|---|---|---|
| P1 | An unsafe-class error enters human view; being caught by a person does not downgrade it, what caught it was already the last line of defense | Same-day notice drafted within two hours (rule); retrospective within 48 hours (rule); incident case into the golden cases within 24 hours (rule) |
| P2 | Concern-class errors over threshold or in batches | Retrospective the same week (rule); trace rules and data sources |
| P3 | A rising trend in useless-class errors | Folded into the monthly retrospective |

- The ladder is set for pilot volume. At full rollout it is re-set once: a caught error with no real consequence drops a level and goes into the weekly retrospective, with no same-day notice to the whole department.
- The same-day notice has three parts and the order cannot change: (1) the defense held, the interception mechanism worked as designed, then the error; (2) scope of impact, verified facts only, anything unverified is written as "being checked"; (3) root cause under investigation with a retrospective deadline. Drafted by you within two hours, issued the same day by the business owner, distribution drawn by how far the rumor can reach, wider inside a company. No individual named as responsible. The owner may edit; the one line you hold is the order. Move scope ahead of the defense and fact becomes spin. "The notice itself is a reliability deposit"; the promised deadline must be met.
- The four retrospective questions run in one order, model → rule → interaction → data; all four are asked every time, with no stopping at the first layer that looks guilty. Data comes last in the list, not last in likelihood; it is the layer most easily skipped. Repairs do not transfer. Before asking the four, check whether the model version, the prompt or the rule version changed around the incident; if one did, replay the same batch first.

| Layer | Question | Repair |
|---|---|---|
| Model | Input signal sufficient and the model still judged wrong (long tail)? | Switch pattern, add a review gate, or lower the decision rights layer |
| Rule | A rule missing, or the implementation drifted from the annotation guide? | Change the rule, release a new dated version of the annotation guide |
| Interaction | A person saw it but had no time, no basis, or no authority to stop it? | Change the queue design |
| Data | Input, list, or fields wrong (a repair shop list that drifts)? | Fix the data and add operating discipline: an owner and an update cadence |

- Flow-back lands on names: who rules on the category at the retrospective, who adds the golden case and countersigns the incident record. Either name missing, the loop is not closed. Kill criteria are checked by the book and the check recorded even when nothing triggers; "the value of checking is in the act of checking every time." After the repair goes live, replay the golden cases once and attach the result to close the record. A recurrence of the same shape responds one level up, and the runbook itself gets a retrospective.

## Procedures

**Before launch (L1 → L2 week).**
1. Draw the metric tree: one North Star from the charter, 2–4 process metrics, ≥ 2 balancing metrics (rule), owner and action on every row. Put it on the business weekly; write the claiming actions into their SOP.
2. Confirm the 8-week reconciled baseline (rule) and the median line. None → start today and say so.
3. Write the one-page incident runbook: what counts as P1, who the notice goes to, the four questions in order, how the case enters the golden cases, who rules and who countersigns.
4. Drill the same-day notice with one historical wrong output and a stopwatch; lock down whatever runs past two hours (rule).
5. Fill the adoption plan's four rows; count your own team among the owners (> 1 = not ready); find the existing ritual that holds the retrospective (none = do not launch yet).
6. If any number the system produces can appraise an individual, get the governance pledge issued by the business owner this week, with the technical guardrails filed on the data platform.

**An error reaches a person.**
1. Grade it on the four grades, then set the level: unsafe seen = P1 even when caught; concern over threshold or in batches = P2; useless rising = P3.
2. Stand in the front line's work area for ten minutes; you hear the rumor half a day before your reporting line does.
3. Draft the three parts in fixed order within two hours (rule); the business owner issues the same day, no individual named, unverified facts written as "being checked."
4. Retrospective within 48 hours (rule) for P1, the same week for P2: model → rule → interaction → data, all four asked and answered in writing, no stopping at the first layer that looks guilty; repair on the layer found; where the memo promised a downgrade on a missed-risk case, execute it the same week.
5. The case into the golden cases within 24 hours (rule), kept permanently; kill criteria checked and the check recorded even when not triggered.
6. After the repair goes live, replay the golden cases and attach the result to close the record. Same shape recurs → one level up, and the runbook gets its own retrospective.

## Detectors

- If the report shows the best-looking week and not the bounce-backs, you are screenshot reporting; put every point on the run chart, or you will be accused of picking.
- If the plan is "let's get to the bottom of it before we say anything," you are in incident silence; rumor runs faster than fact and always picks the worst version.
- If the celebration has no complaint rate and no overtime hours on the same page, the cost was shifted and comes back with interest in three months.
- If the last incident's repair was a model swap or a prompt change, write the action down and check it against the layer the retrospective ruled on; a data-layer fault repaired at the model layer fixes nothing.

## Key judgments

- "A metric with no owner and no action is only scenery."
- "The first sentence of the incident story is that the defense held."

## Templates

- `docs/appendices/template-18-metric-tree.md`: metric tree with the owner's reporting line column, incident level table, four questions, same-day notice; fill-in at `repo/templates/metric-tree/metric-tree.md`; `scripts/run_chart.py` marks the median and six on one side.

## Vendor seat

The metric tree and the incident order apply as is on the vendor side; the same-day notice is still issued by the client's business owner. A line in a contract is not a working mechanism.
