# From dashboard to action queue at L2: deliver a next action, not a display

**Load this reference when:** the owner says "I still want a big screen", a dashboard nobody opens is called the deliverable, the override rate is high in one category, you run the weekly override review, or someone asks how an action moves up from suggest to act (L2, production).

Source: chapter 17 (`docs/chapters/ch17-dashboard-to-queue.md`); template 17 (`docs/appendices/template-17-action-queue.md`); `repo/templates/action-queue/schema.sql`, `repo/templates/action-queue/reason-codes.json`.

## Contents

Decisions: the four organizational things · the six-level ladder · columns from the decision rights layers · trail schema · reason codes and override rate · how the act layer moves up · translating the big screen · absorb / transform / keep. Procedures: design the queue · weekly override review. Detectors. Key judgments. Templates. Vendor seat.

## Decisions

### Action queue

**Clear four organizational gates or you delivered "knowing".** Owner (whose information is this), next action (what to do right now), reason (why trust it), capture (where is done or not done recorded, where does the next person pick up). All four are organizational, not informational; a dashboard leaves all four to the viewer, so the viewer chooses not to solve them. The people who look have no power to act, the people who act are not looking. A display cannot be wrong, a suggestion can, which is why dashboards get delivered.

**Place the deliverable on the six-level action integration ladder; stop at the first level with no evidence.**

| Level | Test for standing here | What the next level costs |
|---|---|---|
| 1 visibility | Data aggregated and displayed, someone looks | Just data and charts |
| 2 prioritization | Ranking logic matches users' real trade-offs (chase ≠ risk) | One value judgment: what matters more, who gets to say |
| 3 recommendation | Every row gives a next action and the reason can be challenged | Tacit knowledge; suggestion logic eats front-line judgment |
| 4 task creation | The suggestion lands on a named person, in the work entry point he already uses, with a status and a due date | Organizational ownership: owner negotiation plus workflow embedding |
| 5 decision capture | Accept / override recorded with the reason | The front line's trust, a real name on a decision |
| 6 closed loop | Someone reviews the trail on a cadence and it has actually changed a rule or an eval | An operating cadence that stays alive |

Two reading rules: most dashboards die at level one, most "AI assistants" at level three (suggestions, no owner, no trail); the lower half is reached by writing code, every level of the upper half asks the organization for something. One catch is not a cadence; the queue qualifies for level six only once the review is a fixed mechanism. The three ladders (outcome, data fitness, action integration) never convert.

**Derive the columns from the decision rights layers; the decide layer gets no column.** Sense (item ID, reason stuck, missing item, days waiting, risk signal, status-in-doubt flag): AI summarizes facts. Advise (suggested priority, suggested next action, reason): AI stops here. Act (owner, Human Call): people take over; without confirmation the system takes no action. Decide: no columns; the blank itself is the red line, a "suggested payout" column must not exist. Design points: risk signals trace to a source rule or model version; aging counted in business days, not calendar days; the status-in-doubt flag lights when the source system and the source of truth disagree; the suggested next action starts with a verb and is executable, outbound sending actions produce a draft only; the owner is a named person with the basis for assignment written down, one of SOP clause / job responsibility / supervisor assignment, and a blank owner is a decorated insight, not a suggestion.

**Read three columns as the three oversight questions.** Human Call = authority (if she says no, it counts). Reason = ability (the information for judging right or wrong is in the same row). Risk ranking plus a daily volume cap, rows entering human view derived backward from the review time budget = time. Oversight ends up as three columns on a table; the boxes on the flowchart are only its shadow.

**Cut the trail schema by four rules.** Suggestions and facts in separate tables; the fact table records only the world and what people did. The suggestion table is append-only, never updated; not one word of AI output is written back to a source field. Every suggestion gets one trail row matching the six decision trail fields (input snapshot, rule/model version, suggestion, reason, Human Call with the decider's real name, timestamp). On override, one more field, a reason code, enumerated values plus an optional note, chosen in two seconds; it is the entrance to level six. Once the act layer hands any action to the system, add an append-only action table: which action and arguments, which authorization released it or who confirmed it, the result, whether it was taken back. Without it you can find "the system suggested" and not "the system did." A move up goes action by action: list the actions, run in shadow first (recorded, not sent), set the tier, set a daily cap, demonstrate the take-back before release.

**Enumerate reason codes, ≤ 7 plus other (rule), in the front line's own language.** Sample set and what each feeds: risk judgment differs (the word repeating in the notes is the name of the next rule); priority judgment differs (the ranking logic); information outdated (data lag, feeds the fitness retest); already handled offline (a workflow escape signal, the action happened outside the system); suggested action not feasible (the action set); other (note required; other above 30% (rule) means the values need revision). A free-text box equals forcing the front line to give up writing.

**Move the act layer up one action at a time, and be able to move back down.** What moves it up is not a smarter model, it is whether this step's output can be settled right or wrong on the spot. The per-action climb is suggest / draft / act with approval / act; the first two are still the advise layer, the last two are tiers of the act layer. Start at the lowest step that creates value and decide the next on evidence; one page of evidence can promote an action, hold it, or step it back.
- Tier by what the action can break, not by a blanket rule: a read can be corrected; a reversible write needs a trail and a rollback; an irreversible or outward-facing action (an email already sent) gets the highest bar.
- Approval is bound to content. The person approves the exact content that will go out; content changes, the approval is void, rechecked right before sending. An action whose outcome is unknown is not retried automatically.
- A person who approves every action stops reading (review fatigue). An approval answered yes nearly every time should be a rule, and people see only what is flagged as unclear or dangerous. A review counts only if the reviewer has the source at hand and can check the work. Confirming every row is right for one team in a pilot and the thing to watch as volume grows; the symptom is high daily actives with overrides near zero.
- Reach is set by architecture, not by instructions. "Wait for my approval" written into a prompt does not hold a system back; a deterministic controller holds the credentials and does the commits, the agent only edits files.

**Use the override rate as the instrument the eval cannot be.** Override data is the last net for errors the eval never saw and people push back on. Errors people accept stay invisible to it, so recheck a small random sample of accepted suggestions each week. Split it by suggestion category, never read the overall figure; an overall rate in the teens hid one category at 78% (illustrative), and the reason code distribution located a missed exception line in a rule's implementation in two hours (illustrative). The golden cases held one case of that shape; the ruler was not bent, this material was never put on it. Claims with the wrong shape go into the golden cases. The net has a known hole: overrides show only where people disagreed, and a wrong suggestion accepted as is does not appear. A falling override rate may mean the review got shallower, not the system smarter. So each week a small random sample of accepted suggestions is re-checked by someone other than the person who accepted it.

**Translate a big-screen ask with three questions, then meet the real need with three cheaper things.** "You see the number rise. Then what?" / "How does it get to the person who acts?" / "The alert arrives. How does he know which one to handle first?" The ask takes itself apart into owner, next step, basis, which the queue already has. The real need is to know the system is being managed and to have an answer when the sponsor asks. Give: a rollup view (numbers by team, line and aging, every number clicks through to the queue, an entrance to the queue, never a parallel screen); exception escalation rules (≤ 3 signal categories (rule), e.g. aging past a threshold, an unsafe interception, a lengthening status-in-doubt list, thresholds derived backward from how many the recipient will look at per day); a weekly one-pager on the North Star and process metrics. The tell that it worked: "a big screen I have to watch myself; this one comes to me." "It comes to me" is the whole difference between visibility and task creation. A wish left hanging becomes a second screen competing with the queue for the right to explain.

**Rule on every real workflow step as absorbed, transformed or kept before designing the embedding.** Absorbed = pure information hauling (find, copy, move, watch). Transformed = hauling plus human confirmation; the system does the first half, the person the second. Kept = judgment and relationships (persuade, coordinate, decide), or a step the front line has not yet trusted the system with. Three checks: a judgment absorbed means the decision rights boundary is drawn wrong; the person's second half of every transformed step lands on a queue column (Human Call / review), not in another system; the kept steps are written down explicitly, "what the system does not touch" is the boundary promise to the front line.

**Pull the internal levers on the upper half.** Level four's owner negotiation collapses into a document revision: write "high-priority rows in the queue are handled by the on-duty team lead the same day" into the work standard through the existing standards revision process, signed off by the business side's supervisor, not you; institutional anchoring is the biggest lever in your hands. Level four also adds a scheduling dependency: the work entry point is the portal or the core system owned by the platform team, so ask for the portal slot and the release window one iteration cycle before your launch date (rule). Level six's review hangs on a regular meeting the business side already holds; its owner is whoever chairs that meeting.

## Procedures

**Design the queue (before the pilot starts).**
1. Lay the columns by layer, sense / advise / act, and leave decide with no column.
2. Divide daily rows by review minutes in front of the reviewer; set the daily volume cap and derive escalation thresholds backward.
3. Build the trail as two tables, fact and suggestion, append-only; enumerate reason codes with the front line, ≤ 7 plus other.
4. Rule on every real step absorbed / transformed / kept with the actual user; run the three checks.
5. Write the owner rule into the SOP through the standards process; request the portal slot and release window one iteration cycle early.
6. Answer the big-screen ask with the rollup view, ≤ 3 escalation signals and the weekly one-pager.

**Run the weekly override review (level six, hung on an existing business-side meeting).**
1. Split the override rate by suggestion category; read the reason code distribution and the share of other.
2. Trace back the rule implementation for the highest category.
3. Add rows with the wrong shape to the golden cases; record the date the trail changed a rule or a case.
4. Have someone other than the accepter re-check a small random sample of this week's accepted suggestions.
5. Other above 30% (rule) → revise the code values with the front line.

## Detectors

- Ask "who changed an action last week because of it?"; no name and the deliverable is at level one.
- If the three-question translation cannot fill owner, next action and reason, what you delivered is insight.
- If completing one suggestion touches more than two systems, you are bleeding users; every added switch loses more.
- If the manager gets forty "important alerts" a day (illustrative) and swipes them away, nobody set the recipient's daily budget; add-entry rights are free to the proposer and the recipient pays.
- If override reasons go into a free-text box, the front line has been told to stop writing; an override rate of 78% (illustrative) then says only "not trusted", not which rule is wrong.
- Ask on what date the trail last changed a rule or the golden cases; no date and the ladder stops at level five.

## Key judgments

- "A system's value is not in what it knows. It is in whose next action it changes."
- "Override data is the last net for the errors eval cannot catch and people push back on."

## Templates

- `templates/queue-columns-and-trail.md` (main chain): column structure by layer, trail schema, reason code rules, before/after workflow map.
- `scripts/override_report.py` splits overrides by category and alarms on the other share; `repo/templates/action-queue/schema.sql` and `reason-codes.json` are the trail DDL and the sample enumeration.

## Vendor seat

The action queue applies as is on the vendor side; the trail and the override review belong to the client owner from the first week. A line in a contract is not a working mechanism.
