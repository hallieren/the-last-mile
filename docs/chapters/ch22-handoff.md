# 22 · Make the Business Side Self-Sufficient: Stepping Out of the Daily Transfers Capability, Not Files

!!! info "Companion Templates"
    📋 [Chapter Template](../appendices/template-22-handoff.md) · 🗂 [Template Library](../appendices/template-library-index.md)

> **The Challenge.** The project is winding down. How do you step out of the daily so that the system does not die three months after you leave?
>
> **What You Will Be Able to Do.** Use the five self-sufficiency tests to judge whether the receiving side can hold the system. Withdraw gradually over the four stages of the handoff cadence, instead of moving documents in the last week. Land each of the three AI-specific handoff items on a named owner.

---

## Wednesday of Week 18, a Compliment That Should Alarm You

Wednesday of week 18, the annual budget and headcount review, two days after the impact memo went out (Chapter 19). This meeting is not a celebration. Finance and the PMO spend the first twenty minutes on the Group's new policy. Starting next year, support for every live system must not be tied to specific people, and the ops headcount the Digital Center has sitting on each subsidiary's systems will be counted one by one. Owen Hartley's response is to widen the scope and keep headcount as is. Each side argues its case, then both look at the same page, the run chart (the week-by-week line of the North Star) stopped at -22% where the pilot ended, and then both look at Grant Whitmore.

Grant finishes the page and says the sentence that makes most team leads in the room feel their headcount is safe.

> "You are not going anywhere. This system does not run without you."

Everyone in the room laughs, Owen included. What he hears is that the team is needed and next year's headcount will be easy to get. You do not laugh. Praise is also a diagnosis. It announces that your success so far hides a failure. You have become the system's single point of failure. It also turns what Finance just asked for into a paradox. The system cannot do without you, and people must be replaceable. Those two sentences cannot both hold, and the key that unlocks them is not in the headcount table.

Take stock of what this system lives on every day. Who guards the unsafe line (the grade among the four where acting on the suggestion causes harm)? Who watches for list drift? When cost breaks the line, who decides what to cut? Who has the say on switching model versions? The answer to every one of them right now is the same word. You.

The signals of adoption are there, and taking it away would hurt (Chapter 21), but the L2 account is not settled yet, the North Star is still eight points short. And the ruler Chapter 1 set up has one more rung. L4, self-sufficient, the business side can run, maintain, and improve it on its own. The deliverer's achievement settles only here.

You say to Grant, "Right now it really cannot run without us, and that is the last defect this system has left. Give me a quarter to make it run without us, then decide what to keep funding. Finance wants 'replaceable people.' We will give a more thorough version. The capability grows in claims operations' own people." Grant approves two things, expanding the team to go deeper, and a handoff plan. The review's resolution gains a line. Next year, the Digital Center's ops headcount on this system is cut according to the results of the five self-sufficiency tests. Pass all five, headcount goes to zero. Whichever fails, its headcount stays, and every one that stays is booked on the Digital Center's headcount. What it hangs on is the five-test table below, not a date (Chapter 14's rule, this time Finance wrote it into the resolution on its own). Kevin Doyle picks up the second half. "Grant, I will lead the handoff on our end."

## Why This Is Hard: Documents Are the Shadow of Capability, Not the Capability

The usual picture of a handoff is "write documents and run training." But the system lives on five daily capabilities growing in the business side's people, and documents cannot hold it up. Run, so someone can respond when it fails. Configure, so someone dares to touch a rule that needs adjusting. Exceptions, so someone can judge a situation never seen before. Evolve, so someone keeps feeding the eval. Teach, so someone can train the next newcomer. Documents record "why we decided this back then." What the system needs every day is "how to judge this now." Judgment cannot be written into a document. It can only be practiced into people. This is the mirror image of Chapter 6. Back then you dug the judgment out of Linda Marsh's head and put it into the system. Now you have to put the judgment that keeps the system alive back into the business side's people.

The other layer is your own team's economics. Staying on is comfortable. The business side has no worries, Owen's headcount is easy to ask for, you are needed. Dependency is an asset in the service business and a liability for the deliverer. Inside a company it has a more precise name, capacity debt. Every extra day you stand duty on this system is a day of capacity the Digital Center cannot give another department next year, and the headcount won at the review gets eaten by this debt one system at a time.

This is the paradox you face. You cannot leave, and you must be able to leave. You are in this company, and no day comes when someone revokes your access. So your stepping out of the daily is an event of responsibility, not a physical event. The five capabilities transfer from your team to the business side and ops, and you turn to the next project. The day you could leave never arrives on its own, the handoff can always be put off a little longer, and no date forces anyone to start it. The force to start has to be built by hand, and the three mandatory mechanisms below exist for that. The budget one carries the weight.

## Prior Art, and What AI Changed

The handoff cadence borrows the gradual release of responsibility from teaching theory (Pearson & Gallagher, paraphrased). I do, you watch. We do it together. You do, I watch. You do. The whole value of scaffolding is in taking it down, and scaffolding left up ends up bearing load in place of the wall.

What did AI change? The handoff checklist gains three items, and the vocabulary of a traditional IT handoff does not have them.

1. **The capability to keep the eval updated.** Who adds golden cases, who approves them? Who guards the thresholds? Who manages annotation guide versions? The eval is a living operating asset (Chapter 11). An eval frozen on handoff day means drift (the silent shift in input distribution or suggestion quality) goes undetected from then on.
2. **The capability to re-verify on model and dependency changes.** When the model provider upgrades a model version or retires an endpoint, who runs the golden cases replay, who signs "safe to switch"? Prompts, golden cases and the annotation guide each carry a version number and go into the handoff ledger together with the code. Miss this one and the first model retirement notice is the system's death sentence.
3. **The capability to review decision trail data.** Who chairs the override review? Who analyzes the reason code distribution? The closed loop, the last level (Chapter 17), is fed by it.

Inside a company these three have one more way out, and teams delivering externally do not have it. The three AI items go platform-level when continuous eval updating, re-verification on model and dependency changes, and decision trail review become company-wide shared capabilities, and permanent ops drops from one copy per system to one copy per company. But one system's need is not yet the platform's problem (Chapter 24's rule, a need is reported only after it has appeared in two departments). So Anchor & Helm's golden cases replay process goes into the candidate register for now, n=1, with the trigger written as a second department's system needing replay. When the trigger fires, pull the process out of Anchor & Helm's repo and hand it to the Group platform team to maintain, while your team keeps only the right to set the questions, deciding what the golden cases should test.

## The Framework: The Five Self-Sufficiency Tests and the Four-Stage Cadence

The five self-sufficiency tests. Can the receiving side hold the system's five daily capabilities? The test for each is Show Me, not a signature. (Template at [Template 22.2](../appendices/template-22-handoff.md))

| Capability | What It Covers | Show Me (Anchor & Helm Version) |
|------|------|--------------------|
| **Run** | Daily operation and first-line incident response | Cut the LLM dependency without warning, and the receiving side degrades, notifies, and recovers on its own (Chapter 16's degradation drill, run by the receiving side this time) |
| **Configure** | Adjusting rules and thresholds | The monthly repair shop list update + one rule parameter through the full change, test, release cycle |
| **Exceptions** | Handling and escalating situations never seen before | Inject a new class of situation and watch whether the first reaction is the judgment path or a call for help |
| **Evolve** | Eval updates + small change development + change re-verification | A new request from proposal to rotating release with you nowhere in it; a minor model version upgrade passes the golden cases replay |
| **Teach** | Training the next newcomer | A new reviewer is onboarded by the business side's own mentor, and you only look at the result |

Three rules. Show Me means you are in the room with your hands behind your back. One failure sends it back for rework, and what gets added is a drill, not a document. Only when all five pass does stage four begin.

The four-stage handoff cadence, the engineering of scaffolding withdrawn gradually. Each stage sets responsibility with three questions, who chairs the retrospective, who touches production, who answers outside questions, plus one gate for entering the next stage. (Template at [Template 22.3](../appendices/template-22-handoff.md))

| Stage | Who Chairs the Retrospective | Who Touches Production | Who Answers Outside Questions | Condition for the Next Stage |
|------|--------------|----------|--------------|--------------------|
| 1 Your team leads (business side observes) | Your team | Your team | Your team | Co-build agreement in force, gatekeeping rights of the first module handed over (Chapter 15) |
| 2 Shared lead | Business side chairs, your team adds | Both, gatekeeping rights handed over module by module | Business side answers, your team backstops | Gatekeeping rights of every module on the business line side, four consecutive retrospectives chaired by the business side |
| 3 Business side leads (your team advises) | Business side | Business side (your team no longer commits) | Business side | All five self-sufficiency tests passed ([Template 22.2](../appendices/template-22-handoff.md)) |
| 4 Stepping out of the daily | Business side | Business side | Business side | Response window closed with written confirmation, write access reduced to read-only, no open rework items |

Laying out this table in week 20, you discover something. Stage one finished long ago, and stage two is already more than half done. Linda has chaired the retrospective since week 19 (Chapter 21), and gatekeeping rights over the extraction pipeline were handed over in week 1 of the pilot (Chapter 15). That is by design, not coincidence. The handoff began on day one of co-build. The repo belongs to the business line, backward staffing, the rotating release, "If you cannot say it, do not merge it." The four clauses of the co-build agreement (building with the business line's engineers) are development management and the first stage of handoff at once. All that really needs scheduling is the three transfers of stage three, and the date of stage four.

The date of stage four is the softest cell in an internal handoff, and three mechanisms force it. One, next year's staffing budget reserves no ops headcount for this system. Two, completing the handoff goes into your own quarterly goals, and the date all five tests pass is a line in your OKRs. Three, the PMO keeps an AI system transfer ledger, one line per live system, which of the five capabilities belongs to whom, blanks flagged red, walked through at the quarterly business review. The three draw their force from different places. The first is Finance's budget line, the second is Owen's review of you, the third is the PMO's standing meeting, and none of them relies on your willpower. The first carries the weight. While the money still sits on your project funds, the other two will get put off. In a company with no PMO, the third hangs on the standing agenda of the sponsor weekly, with the same effect. At Anchor & Helm this time, the first was written into the resolution at that review. The other two you have to go write, and go ask for, yourself.

The internal receiving side is not one party but three, and the five capabilities land separately. The business side takes configure, exceptions, and teach. Whether a rule changes, how a never-seen claim is judged, who mentors the newcomer, these are judgments, and they can only grow in claims operations' own people. Ops takes the first-line incident response and degradation notices inside run. That is what they already do, one more system is all. Evolve, together with the three AI items, lands directly on the two claims-ops IT engineers Anchor & Helm has.

**Where you are stuck.** Read the signals, not the calendar.

| Signal You See | Where You Are Stuck | Next Step |
|------|------|------|
| Running cost is still booked on your project funds | The system owner is not in place | Move the budget into the business side's line first (Anchor & Helm, week 22) |
| The owner sheet has a blank row, or says "the team" or "ops" | Who takes which item is not settled | Ask the system owner, face to face, for one real name |
| Your team still holds gatekeeping rights on some module | Stage two is not finished | Put lead-writer rights for the remaining modules into the next rotating release |
| Some of the five capabilities were never shown, or only signed off | Stage three is not finished | Book one Show Me, starting with the one you are least sure of |
| When something breaks, the business side's first call is to you | The exceptions test has not passed | Draw the escalation tree, run two injection drills (Anchor & Helm, week 25) |
| You still have write access, and the response window has no closing terms | Stage four is not finished | Write the one-page responsibility transfer agreement, drop write access to read-only |

### When Nobody Can Take It All

Most business units cannot take all of this, with no PMO and no engineers of their own. Then the three AI items fall through the word "ops" into the traditional ops ticketing system, and the traditional ops checklist has no line for golden cases replay. When the model retirement notice arrives they run it through change management as a dependency upgrade, testing whether the endpoint responds, not whether the suggestions are right.

Hold two of the five tests first, run and exceptions. The business side degrades and notifies without you, and its first reaction to a never-seen claim is the escalation path, not your phone. The rest stays with your team, written down as a support line with an end date and a named budget owner. The three AI items still get one line and one real name each, even if that person is on your team. Writing "ops" and moving on is not allowed.

## At Anchor & Helm: Eleven Weeks of Gradual Withdrawal, as It Happened

The eleven weeks run from week 18, when Grant approved the handoff plan, to the last retrospective in week 29. The table was laid out in week 20, and the transfers start in week 22.

**Week 22, where the budget sits.** With the new budget cycle, running cost moves from project funds into claims operations' department budget. That is exactly what the small print in the footer of Chapter 16's four-ledger page recorded, and this week it is honored. At the budget meeting Finance asks Kevin "why is this number this much," and he answers from the four ledgers. From this week on you no longer sit in on cost reviews. The system owner is now in place. Whoever holds the budget holds the priorities. Once the money is in claims operations' budget line, Kevin asks his own people "is it worth it" when he schedules, instead of asking you "can you."

**Week 23, the eval guardian.** Linda takes on three things, approving new golden cases, the weekly review, and annotation guide version control. She asks a good question. "When I approve or reject, what is the standard?" Your answer is the same standard as claim 2093 back then (the disagreement that blew up at the annotation session in Chapter 11). Write the disagreement down, find someone with decision rights to rule, put it in writing (Chapter 11). The first version number she signs onto the annotation guide is the moment the eval turns from a project artifact into her operating asset.

**Week 24, the last module.** After the team expanded, the release rhythm went from biweekly to weekly. At this rotating release, lead-writer rights for the merged view are handed over, and the line on the staffing sheet that says "lead-writer rights handed over before handoff" (Chapter 15, who leads the writing of the merged view's code moves from your team to the business line) is honored. The older engineer presents, and not one of the three explain-it questions is skipped. With that, gatekeeping rights for every module sit on the business line side, and stage two is done.

**Week 25, the "exceptions" test fails.** Run and configure pass without trouble. Then a class of claim nobody had seen arrives. A rainstorm, and dozens of interrelated auto damage claims pour into the queue at once, the missing documents identical, the risk signals tangled together, and the queue ranks them as independent claims, getting messier with every pass. The claims operations team's first reaction is to call you. You take the call, help work through it, and then write on the test sheet, failed. The problem is not that they cannot judge. It is that "call you" is their only escalation path. Two weeks of rework. Together you draw the escalation tree, what to check first (the decision trail and drift signals), who judges (Linda), who it escalates to beyond scope (Kevin, with that class of claims paused and routed to manual handling if needed), then two injection drills. Your phone number is deleted from the flowchart. Retest in week 27, another constructed class of new situation injected. The younger engineer checks the trail, Linda rules to route to manual, the incident case goes into the golden cases the same day. The phone does not ring.

**Week 26, the North Star is reached.** Evolve and teach pass in the same week. One small request goes from Kevin's scheduling to the rotating release without a single commit from you. A reviewer who joined in the week 19 expansion is onboarded by a veteran from Linda's team. The same week, the run chart's weekly median reaches -31%. -18% (pilot week 5) → -22% (end of pilot) → -31% (now), six consecutive points below the baseline median. Chapter 18's test, and this time it is not you saying it, it is Kevin writing it into his own impact memo. The charter's North Star of -30% is met. The last item of the graduation criteria is filled in the same week, the reassessment date set in week 18 comes due and settles, the system runs under production rules from this week, and L2 is settled. The revival condition for home property, "the first extension after the pilot North Star hits target" (Chapter 8), formally holds and goes on the agenda. That is the next chapter's story.

All five pass in week 27, and by the last of the three rules, stage four counts from that week, not from week 26 when the North Star was reached.

| Capability | First Test | Result | Passed |
|------|------|------|------|
| Run | Week 25 | Passed | Week 25 |
| Configure | Week 25 | Passed | Week 25 |
| Exceptions | Week 25 | Failed, two weeks of rework | Retest passed in week 27 |
| Evolve | Week 26 | Passed | Week 26 |
| Teach | Week 26 | Passed | Week 26 |

**Week 29, Tuesday, the ladder moves up a rung.** The older engineer brings a proposal. Claims that hit a rule and carry no long-tail signal (signals the rules cannot cover, which need the LLM's judgment) get assigned by the queue straight into a reviewer's personal list, with no wait for manual confirmation. Chapter 8 said "evidence" comes in two forms, and he has both ready. The human acceptance record, the assignment suggestions for this class of claim have run above 99% acceptance for eight consecutive weeks, with overrides near zero. An acceptance rate that high can also mean nobody is judging (Chapter 21), so it was first checked against a re-checked sample of those claims before it counted as evidence (Chapter 17). The machine verification loop, this path runs on the rules layer, a hit is reproducible, the errors are enumerable, a wrong assignment is reassigned in one click, and the trail covers the whole way. Before the proposal this path had already run recorded and not sent for two weeks, matching the reviewers' actual assignments item by item.

The review follows that ladder. The three oversight questions are run through again. The scope decision log gains a line, written for this one action, automatic assignment, with the daily cap set by each person's list capacity and reassignment as the take-back, demonstrated once in the meeting. Kevin signs. The unsafe row of the kill criteria is rewritten the same day, one claim of this class and it stops. The sentence written in week 9 in Chapter 14 is honored today.

You ask only one question the whole way. What about the long-tail claims? The answer is right. Claims the LLM backstops all stay on the advise layer. No automated outbound messages, no payout decisions, both red lines untouched. The ladder on the whiteboard climbs a rung for real for the first time, and the proposer is not you.

**Week 29, Friday, the last retrospective.** Linda chairs. On the agenda, a ruling on one override disagreement, two new golden cases, the monthly list update, one small request to schedule, and Kevin sets the priority. You sit in the seat nearest the door, the seat the claims-ops IT engineer sat in four months ago, and say nothing the whole time. There is no farewell ceremony. The meeting ends, the system keeps running, and that is the acceptance.

After the meeting you hand Kevin a one-page responsibility transfer agreement. One page. Your write access drops to read-only, you are removed from the system's oncall (on-duty) rotation and from the standing attendee list of the retrospective, and a three-month response window is kept, taking only P1 incidents and exceptions the escalation tree ran to the end and did not catch. Closing the window needs written confirmation from the business owner and the ops owner. No confirmation means extension by default, and extension by default means permanent ops. P1 is the top level of the incident scale, and unsafe is P1. Outcome ladder L4 reached. "Able to step out of the daily" opens two doors, distilling the Anchor & Helm approach into a reusable playbook (an operating manual you can follow step by step, Chapter 23), and your own next, bigger field (Chapter 26).

## Failure Modes

**1. Handoff = sending documents.** Handoff week produces a fifty-page ops manual, two training sessions, photos for the record. Documents are visible, acceptable, reportable. Capability is none of the three. A project acceptance checklist can always list "documents" and never "judgment," and writing documents is far cheaper than training people, so under closeout pressure the cheap one wins. The test, look at the ratio of nouns (documents, accounts, code) to verbs (can respond, can judge, can evolve) on your handoff checklist.

**2. Turning the capability tests into sign-offs.** Every box on the checklist ticked, both sides signed, ceremony complete. Three weeks later, at the first real failure, the business side's first reaction is still to call. A real test is expensive for both sides. The business side has to put in people and time and risk the embarrassment of "flopping the demo." A signature is cheap for both. The business side saves the effort, you get scheduled onto the next project a day earlier, Owen frees a person a day earlier. The two comforts stack, and "Show Me" decays into "we all understand it now." Anchor & Helm's failure in week 25 was precisely the test doing its job. The value of a test is not in passing. It is in exposing. The test, whether every item on the test sheet has a drill date and an injected scenario after it. An item with only a signature and no scenario is a sign-off.

**3. Your team becomes permanent ops.** Two years after the project "ended," you are still handling its alerts. Project stacks on project, the Digital Center becomes the ops department for every AI system in the company, and capacity for new projects is zero. The owner is permanently missing, and the system dies the day you resign. The test, check the calendar and the transfer ledger. If the date for stepping out of the daily has never appeared in any plan, or this system's line still has blanks, you are already in the trap.

**4. Starting the handoff too late.** "Knowledge transfer" starts the month before you are pulled onto the next project, there is only time to send documents, and it decays into failure mode 1. It is important and not urgent, so it always gives way, until only the last four weeks are left. The right answer was written in Chapter 15. Co-build is the handoff that starts on day one. A handoff that starts in the "handoff period" can only ever hand over a legacy. The test, check in which week the first gatekeeping rights were handed over. If that line is blank, or it is scheduled for the week you get pulled onto the next project, you are already late.

**5. The clean break.** Zero response after the handoff ceremony, "go to ops from now on." Three weeks later a small failure that ten minutes could have fixed is not caught by the new team, confidence collapses, the front line drifts back to the old process, and the system is abandoned. Inside a company the opposite is more common. You are still here, everyone assumes you will take it, so ops schedules no oncall, the business side draws no escalation tree, and your phone number stays in everyone's contacts. Neither version writes response down as a responsibility with an owner, a duration, and a scope, and both end the same way. The response window is part of the handoff design, and the last stretch of gradual withdrawal is still gradual, not a jump off a cliff. The test, whether the responsibility transfer agreement states the length of the response window, which two kinds of things it takes, and who confirms its closing in writing. Missing any one, and it is the clean break, or its internal version, the break that never comes.

!!! note "Vendor View"
    The vendor side's exit is a physical event. The response window expires, external collaborator accounts are revoked, access goes to zero, people leave, and the date is set by the contract, so nobody can extend it by default. Your exit is an event of responsibility. You are always on the premises, so the responsibility transfer agreement has to do for you what the contract does there.

## Next Monday

1. Make an "only I can do this" list. What in this project can nobody but you do? Every line is a single point of failure, and a handoff debt.
2. Fill in the owner sheet ([Template 22.1](../appendices/template-22-handoff.md)), one real name in each of the five rows. System owner (budget and priorities, usually the business owner), maintenance owner (the person who responds in daily operation), then one row for each of the three AI items, eval guardian (who adds golden cases, who approves them), AI dependency owner (who re-verifies and signs when the model changes), decision trail review owner (who chairs the review). A row you cannot fill is a cause-of-death candidate for the system. If none of the last three can be filled, you are still using a traditional IT handoff template. While you are at it, ask the PMO whether the company has an AI system transfer ledger. If not, use this sheet to start its first line, and leave the blanks flagged red.
3. Pick the one of the five capabilities you are least sure of, and put its Show Me on the calendar this week, with the scenario to inject and who is in the room settled. While it runs, keep your hands behind your back. If it fails, congratulations. You found it during the test period, not after stepping out of the daily.

**Want an agent to get you started?** In the repo you set up following [Start Here](../index.md), paste this to your coding agent:

```text
In the repo/ directory of the the-last-mile repository, help me with the Chapter 22 Next Monday actions. First run python3 templates/handoff/check_handoff.py
with the built-in sample to show me the five self-sufficiency tests check output, then open checklist.yaml and explain each item. Then build two sheets. The "only I can do this" list
I dictate and you record. The five rows of the owner sheet (system owner, maintenance owner, eval guardian, AI dependency owner, decision trail review owner)
get real names from me. Do not guess names for me. The last three rows are the three AI items, ask me about them one by one. Write the names into a copy of checklist.yaml
called my-handoff.yaml, set all five capability statuses to pending, delete the two Anchor & Helm rework lines, leave any row I cannot fill blank,
then run python3 templates/handoff/check_handoff.py my-handoff.yaml. Each empty-name alarm is a row to flag red. Which one gets the Show Me booking is my pick.
If any command errors, stop and show me the output.
Everything I paste is de-identified. People appear as code names or job titles, and I swap in real names locally at the end. If you see what looks like a real name, ID number or phone number, stop and tell me.
```

---

## Chapter Kit

- **Judgment frameworks.** The five self-sufficiency tests (run / configure / exceptions / evolve / teach, test method = Show Me); the four-stage handoff cadence (your team leads → shared lead → business side leads → stepping out of the daily, each stage sets who chairs the retrospective / who touches production / who answers outside questions); the three AI handoff items (continuous eval updating / re-verification on model and dependency changes / decision trail review)
- **Templates.** [Template 22](../appendices/template-22-handoff.md), Handoff Plan, Five Self-Sufficiency Tests, Handoff Cadence Sheet
- **Key judgments**
  - "Dependency is an asset in the service business and a liability for the deliverer."
  - "Documents are the shadow of capability, not the capability."
  - "The handoff began on day one of co-build."
  - "The best exit. The meeting ends, the system keeps running, and you said nothing the whole time."
