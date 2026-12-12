# Handoff, L3 to L4: transfer capability, not files

**Load this reference when:** you hear "it doesn't run without you"; the handoff will not hand off and alerts still find you; you have to rule on whether you may step out of the daily; nobody will take the system whole.

Source: chapter 22 (`docs/chapters/ch22-handoff.md`); template 22 (`docs/appendices/template-22-handoff.md`); `repo/templates/handoff/checklist.yaml`.

L4 settles when all five Show Me tests pass and the response window closes in writing. It is not a date.

## Contents

Decisions: L3 → L4 handoff. Procedures: may I step out of the daily. Detectors. Key judgments. Templates. Vendor seat.

## Decisions

### L3 → L4, handoff: transfer capability, not files

- "Praise is a diagnosis." "It doesn't run without you" announces that you are the system's single point of failure. Inside a company nobody revokes your access, so stepping out of the daily is an event of responsibility, not a physical event: the five capabilities move off your team.
- Five daily capabilities, and documents cannot carry them: run (someone responds when it fails), configure (someone dares to touch a rule), exceptions (someone judges a situation never seen), evolve (someone keeps feeding the eval), teach (someone trains the next newcomer). "Documents record 'why we decided this back then.' What the system needs every day is 'how to judge this now.'"
- Test each with Show Me, never a signature.

| Capability | Show Me scenario | Pass standard | Rework on failure |
|---|---|---|---|
| Run | Cut one LLM dependency without warning | The receiving side degrades, notifies by the template, recovers, no instruction from you | Rerun the degradation drill, add an incident notice drill |
| Configure | One real change (list, threshold, rule parameter) | The full change, test, release cycle on the business side's gatekeeping rights; the change passes the eval replay | Walk it again as a pair, check permissions and config items |
| Exceptions | Inject a class of situation never seen | The first reaction is the escalation path, not a call to you; the ruling settles into the golden cases or a rule | Draw the escalation tree together, two injection drills, retest |
| Evolve | One small request end to end, plus one minor model version upgrade | Scheduling to rotating release with no commit from you; the upgrade passes the golden cases replay with both signatures | Back to co-build pairing, shrink the request, retest |
| Teach | The business side's own mentor onboards one newcomer | The newcomer handles the queue independently within two weeks (rule); material maintained by the business side | Have the newcomer recount where they got stuck; fix the mentoring path, not the manual |

- Three rules. You are in the room with your hands behind your back. One failure sends the item back for rework, and what gets added is a drill with a retest date, not a document. Only when all five pass does stage four begin, counted from that week, not from the week the North Star was reached. "The value of a test is not in passing. It is in exposing." If it fails during the test period, congratulations.
- Four-stage cadence; each stage answers who chairs the retrospective, who touches production, who answers outside questions, and carries one gate.

| Stage | Chairs the retrospective | Touches production | Answers outside questions | Gate to the next stage |
|---|---|---|---|---|
| 1 Your team leads, business side observes | Your team | Your team | Your team | Co-build agreement in force; gatekeeping rights of the first module handed over |
| 2 Shared lead | Business side chairs, you add | Both, gatekeeping handed over module by module | Business side answers, you backstop | Every module's gatekeeping on the business line side; four consecutive retrospectives (rule) chaired by the business side |
| 3 Business side leads, you advise | Business side | Business side, your team no longer commits | Business side | All five Show Me tests passed |
| 4 Stepping out of the daily | Business side | Business side | Business side | Response window closed in writing; write access read-only; no open rework items |

- "The handoff began on day one of co-build." The repo in the business line, backward staffing, the rotating release and "if you cannot say it, do not merge it" are stage one. What needs scheduling is the three transfers of stage three and the date of stage four.
- Three AI handoff items, absent from every traditional IT checklist: keep the eval updated (who adds golden cases, who approves, who guards per-category thresholds, who versions the annotation guide; "an eval frozen on handoff day means drift goes undetected from then on"); re-verify on model and dependency changes (who runs the golden cases replay, who signs "safe to switch"; "the first model retirement notice is the system's death sentence" otherwise); review decision trail data (who chairs the override review, who analyzes reason codes, who runs the fairness spot check). Platform-level route, once per company instead of once per system. But one system's need is not yet the platform's problem (n = 1): the replay process goes into the candidate register with the trigger written as a second department's system needing replay; when it fires, hand the replay process to the platform team to maintain and keep only the right to set the questions. Prompts, golden cases and the annotation guide each carry a version number and go into the handoff ledger with the code.
- Three mandatory mechanisms, each drawing force from somewhere other than your willpower; missing any one slides you into permanent ops: next year's staffing budget reserves no ops headcount for this system (Finance's line, headcount cut per capability that passes); the date all five tests pass is a line in your quarterly OKRs (your manager's review of you); the PMO's transfer ledger, one line per live system, five capabilities × owner, blanks flagged red, walked through at the quarterly business review. No PMO → hang the ledger on the standing agenda of the sponsor weekly. Only one of the three carries the weight, the budget line.
- The receiving side is three parties. The business side takes configure, exceptions, teach; ops takes first-line incident response and degradation notices inside run; evolve plus the three AI items land on the business line's own engineers. When nobody can take it all (no PMO, no engineers on the business line): hold two of the five tests first, run and exceptions (the business side degrades and notifies without you, and its first reaction to a never-seen case is the escalation path, not your phone). The rest stays with your team, written down as a support line with an end date and a named budget owner. The three AI items still get one line and one real name each, even if that person is on your team; write down who gets the 2 a.m. call. "Writing 'ops' and moving on is not allowed."
- Owner sheet, five rows, one real name per row; one person may hold several rows, each row holds one name; "the team is responsible" or "ops" means nobody is. System owner (budget, priorities, first signature on stop or not), maintenance owner (code, production, gatekeeping, first-line response), then one row per AI item: eval guardian (adds and approves golden cases, guards thresholds, annotation guide versions), AI dependency owner (runs the replay and signs "safe to switch" on a model or dependency change), decision trail review owner (chairs the override review). A row you cannot fill is a cause-of-death candidate; start the ledger's first line with it, blanks red.
- Where the budget sits decides the owner. Move running cost from project funds to the business department's budget line; from then on the owner asks his people "is it worth it" instead of asking you "can you," and you stop sitting in on cost reviews. Money on your project funds means the system is still yours.
- Response window terms, in the responsibility transfer agreement: length 3 months (rule), the period when the new team's confidence is most fragile; scope, only two kinds, P1 incidents and exceptions the escalation tree ran to the end and did not catch; a routine request taken means falling back to stage three; every help request logged and reviewed before closing (which capability it pointed to, whether to add one drill); on expiry, write access read-only, removed from the oncall rotation and the retrospective's standing attendee list; closing needs written confirmation from the business owner and the ops owner, no confirmation means extension by default, and extension by default means permanent ops.
- Capacity debt: every day you stand duty on this system is a day your team cannot give another department next year, and "the week you are on vacation is the system's risk exposure." Make the "only I can do this" list; every line is a handoff debt.

## Procedures

**May I step out of the daily (L3 → L4).**
1. Fill the owner sheet, one real name in each of the five rows (system owner, maintenance owner, the three AI items); ask the PMO for the transfer ledger, or start its first line.
2. "Ops" is a blank. None of the three AI rows present → you are using a traditional IT handoff template. Nobody on the business side can take them → your own team's name, with the date support runs to and whose budget it sits on; hold run and exceptions first.
3. Lay out the cadence sheet and find the stage you are in from the evidence: who chaired the last four retrospectives, which modules' gatekeeping sits on the business side.
4. Build the three mandatory mechanisms: the headcount line, your OKR line, the ledger line. Move the running cost onto the business budget.
5. Book the Show Me you are least sure of this week, scenario and room settled, hands behind your back. Fail → drill plus retest date, never a document.
6. All five passed → stage four counts from that week. Sign the one-page responsibility transfer agreement with the response window terms; write access read-only, off the oncall and attendee lists.
7. Log every request in the window; a routine one taken means back to stage three. Close only on written confirmation from the business owner and the ops owner.

## Detectors

- If your handoff checklist is nouns (manual, accounts, code) and not verbs (can respond, can judge, can evolve), you are sending documents.
- If a test item has a signature and no injected scenario and drill date, Show Me has decayed into a sign-off.
- If the step-out date appears in no plan, or the ledger line has blanks, you are already permanent ops.
- If the first gatekeeping rights are scheduled for the week you get pulled onto the next project, or that line is blank, the handoff started too late and can only hand over a legacy.
- If the transfer agreement lacks any of window length, the two scopes, or who confirms closing in writing, it is the clean break or its internal mirror, the break that never comes.
- Counterexample cells. A deliverables list of manual, accounts, code and recordings is all nouns. "Maintenance owner: the engineering team" is a blank row. "Eval guardian: to be decided after handoff" means the eval starts rotting on handoff day. "Five tests covered by documentation, training and Q&A, deemed passed" swapped out Show Me. "We are right here, come find us anytime" is never exiting.

## Key judgments

- "Documents are the shadow of capability, not the capability."
- "The handoff began on day one of co-build."

## Templates

- `templates/handoff-plan.md` (main chain): plan header, owner sheet (two owners + the three AI items), five Show Me tests with rework column, response window terms.
- `docs/appendices/template-22-handoff.md` §22.2 and §22.3: five tests sheet, cadence sheet; `repo/templates/handoff/checklist.yaml` validates the owner fields and the test state machine.

## Vendor seat

The three mandatory handoff mechanisms are the contract end date, and the responsibility transfer agreement is the exit agreement with the account revocation date; the response window is not a given there and must be written into that agreement. A line in a contract is not a working mechanism.
