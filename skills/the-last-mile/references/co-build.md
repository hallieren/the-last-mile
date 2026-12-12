# Co-build at L2: the receiving side writes the code it will keep

**Load this reference when:** your team writes all the code and the receiving side watches; "no one can be spared" for co-build; AI-generated code nobody on the receiving side can explain; you are still the merge gatekeeper months in (L2, production).

Source: chapter 15 (`docs/chapters/ch15-cobuild.md`); template 15 (`docs/appendices/template-15-cobuild.md`); `repo/templates/cobuild/*.md`.

## Contents

Decisions: identity not skill · the four clauses · the explain-it questions · restraint when code is cheap · three shapes of receiving side · signing, cost, permissions, enforcement · rotating release and health numbers. Procedures: sign the co-build agreement · run a rotating release. Detectors. Key judgments. Templates. Vendor seat.

## Decisions

### Co-build

**Treat silence from the co-build engineers as identity, not skill, and design their place to win.** Assigned tasks done and not one step further is the rational strategy of someone whose appraisal sits on the business line while the project sits under your name, and who fears he is training his own replacement. Three things must be designed, none happens on its own: code ownership (an asset in their name), skill growth (capability they take with them), internal visibility (their supervisor sees their names). What gets replaced is writing code to a spec; what cannot be replaced is the person who knows why the code is written this way and where to start when it breaks at midnight, so put their place to win on the latter.

**Owner says no one can be spared → offer the backward-staffing trade, not an exemption.** The hours spent typing code fell, so "no one can be spared" is no longer a reason for your team to do everything; the weeks that are approved buy the receiving side's understanding and the reviews, not typing. Put the receiving side's weekly hours in writing and name the day-job reshuffle (whose existing work gives up the hours, in which week); no written answer, do not sign the co-build agreement. What co-build transfers is the ability to understand and evolve code; the code keeps getting cheaper, the people who can evolve it more expensive.

**Sign the four clauses on one page, both sides, in force before the pilot starts.**

| # | Clause | Rule | What it prevents |
|---|---|---|---|
| 1 | Code ownership goes to the receiving side | From day one all code sits in modules under the receiving side's name. Ownership counts only when it lands in three places, CODEOWNERS, merge rights, the oncall rotation. CI and release run on their existing process, no second one built. You commit as a collaborator | The "your project" story; changing the owner only on handoff day |
| 2 | Backward staffing | Split work by "whoever maintains it after handoff leads the writing now", not "who is faster now". Leading the writing is not writing alone: the lead writer is accountable, can explain it and decides merges; the other side pairs and reviews | All core work to your team, the receiving side left with chores |
| 3 | If you cannot say it, do not merge it | AI-generated code is reviewed by the maintaining side and explained by the submitter face to face through the three explain-it questions. Binds both sides: code you generated with an agent is explained to them too | Black boxes that run and nobody can change |
| 4 | Biweekly rotating release | Every two weeks (rule), 30–45 minutes (rule), a receiving-side engineer, not you, demonstrates progress to the receiving-side owner; first one inside the pilot's second week (rule) | Co-build engineers invisible inside the organization |

Red line under clause one: the day the AI team holds gatekeeping rights for the long run is the day permanent ops begins. There is no option of "develop on our side first and migrate at handoff".

**Test the explanation, not the code, and test it by behavior.** An agent can write the answers to the three questions for anyone. So the receiver changes one thing in the code on the spot (a retry ceiling from three to two), shows which test or golden case run goes red, and says what breaks; no test covering it means sent back. At midnight the pager still goes to a person, and what tells him where to look and what "correct" means is the tests and golden cases. A rejection does not mean the code failed, it means the explanation failed. Before resubmitting, the submitter must have had his hands on it (rewriting, simplifying, adding a test for each point all count); "memorize it and say it again" is not accepted. Run the three questions on your own next PR first.

| Question | Passing answer | Failing signal |
|---|---|---|
| Why is it written this way? | He states the alternatives and why he did not pick them | "That is how it came out" / "It runs" / "That is how the agent wrote it" |
| Where can it go wrong, and how would you find out? | He points to the specific failure path and the matching log, alert or backstop | "It should not go wrong" / "The tests all passed" |
| If it has to change, where do you start? | He states the change point and how far it reaches | A long scroll through the code hunting for the entry point |

**Hold back when code is cheap.** A business-side request can be met in an hour with an agent, and that is the trap: quick prompts and patches pile into a black box, and every hack goes into production. Before shipping ask whether the 2 a.m. call in six months comes to you. Small, reversible and owned by a named person, ship it. Anything the receiving side will maintain goes through the co-build path. When something breaks, improve the rules file and tests that produced the code, not only the code.

**Name the shape of the receiving side before signing; the clauses change with it.**

| Receiving side | Who the counterpart is | How the four clauses change |
|---|---|---|
| One team, your team keeps the system | The business side's operations staff | Clauses one and two spin free. Three and four apply to the operations staff, and what gets explained is rules, thresholds and exception handling, not code |
| A platform team | They keep general capability, not your business modules | Clause two's "whoever owns it later" is answered "not us". Settle before signing which modules go to the platform and which stay on the business line. Cannot settle it, do not sign |
| The business line's own IT | Appraised on the business line | All four as written |

**Time the signing, the graduation date, the cost and the permissions.**

| Predicate | Ruling | Action |
|---|---|---|
| The pilot has been called and has not started | The only signing window. Later, the do-it-all habit has formed; earlier, the staffing sheet has no factual basis | Sign this week |
| Signing day | Nobody inside a company sets the handoff date for you | Write the expected graduation date on the agreement, the week all five self-sufficiency tests (Show Me) pass. An apprenticeship with an expiry date |
| "Whose account does their time come out of?" | A project has no ledger inside a company; the answer must land in two things | The owner commits weekly hours in writing as their supervisor, a commitment clause of the same rank as the user commitment, chargeback where it exists; plus one line in each engineer's quarterly objectives, lead writing and gatekeeping on these modules |
| "Who carries their own day job?" | Booking the time settles the account, not the work; evenings are not an answer | The owner reshuffles in writing: their schedule gives up the matching hours, who takes them and in which week goes into the same agreement. The rotating release lets him see every two weeks what the reshuffle buys, so it does not slide back |
| Repo write access will not clear the security gate | What gives way is never ownership | Fallback ladder: read-only on the whole repo, write access only on the modules named in the agreement, the merge pressed by someone from the receiving side. If restricted write is still refused, commit on a restricted branch inside the same repo; CODEOWNERS and CI stay on the receiving side, so handoff day still has no "changing the owner" |
| The first rejection under clause three has happened | Hand over enforcement, not just work | From that week merges on that module are gatekept by the receiving side's senior engineer; you are no longer its gatekeeper |
| No account to revoke, no exit date (internal) | Headcount and the ledger do what account revocation does outside | Two substitutes, used from signing day, not handoff day: next year's staffing budget reserves no ops headcount for this system; the PMO transfer ledger's owner column for these modules carries a real name from the receiving side |

**Use the three internal shortcuts as actions.** Open a PR against the company-wide PR template adding two fields, what a person verified and how, and whether the change came with a test or a golden case (change it once, every project benefits). Put both engineers on the internal tech talk series as the rotating release stage. Ask the owner to write the rotating release demo into a line of their quarterly appraisal, so visibility walks out of the meeting room into the appraisal form. Once an agent writes most of the code, add two things: cap each PR at what the maintaining side can explain in one sitting, and manage the files that direct the agent (project rules file, prompt templates, tool configuration) as code, in the repo, with CODEOWNERS and review. The agent can open a PR, cannot merge its own, and cannot reach release credentials.

**Fill the backward staffing sheet in the rule's order.** Columns: Module / Maintainer After Handoff / Where the Maintainer Is Appraised / Lead Writer / Pairing-Review Side / Current Gatekeeping Rights and Transfer Condition. Fill the second column first, then work backward to the lead writer. A row where maintainer and appraisal disagree is a hidden accountability vacuum and needs a written convergence plan. A module beyond the receiving side today still reads "maintainer, the receiving side (longer term)"; the pairing on that row is the convergence path. Every row states its transfer condition, e.g. "handed over after two consecutive reviews of that module with no rejection" (rule); before handoff day gatekeeping on every row sits with the receiving side.

**Run the rotating release to its agenda, and read three health numbers every beat.** 0:00–0:05 reconcile last beat's commitments with reasons for anything unfinished; 0:05–0:20 demonstration on real data, "what it can do" and "what a wrong one looks like and how it gets caught", a release that shows only successes does not pass; 0:20–0:30 owner Q&A, your team adds only when named and never answers for them; 0:30–0:40 the presenter states the goal for the next two weeks; 0:40–0:45 cadence sheet update. Every beat marks one transfer action (gatekeeping rights of a module handed over; a production issue handled alone; lead-writer rights rotated; the receiving side leads the technical retrospective); progress is read from items of power handed over, not training sessions held. Health numbers: the receiving side's share of commits (must rise); modules where your team holds gatekeeping rights (must fall); questions at the release your team answers for them (must trend to zero). Any one running the wrong way two beats running (rule) sends you to Detectors.

## Procedures

**Sign the co-build agreement (the days after the pilot is called, before it starts).**
1. Name the shape of the receiving side; for a platform team, settle which modules go where first or do not sign.
2. Fill the backward staffing sheet, "maintainer after handoff" first; write a convergence plan on every row where maintainer, appraisal or lead writer disagree.
3. Fill clause one's checklist: CODEOWNERS, merge rights, oncall, CI and release on their existing process, collaborator accounts for your team, an exception list item by item with reasons.
4. Get the owner's two cost answers in writing, weekly hours with the accounting method (booked to the project / chargeback / quarterly objectives, pick one) and the reshuffle of their day job.
5. Write the expected graduation date, the week all five Show Me tests pass.
6. Book the first rotating release inside the pilot's second week and put the release demo into the engineers' quarterly appraisal line.
7. Change CODEOWNERS this week if it all sits with you; the later, the more expensive.

**Run a rotating release (every two weeks (rule)).**
1. Presenter is a receiving-side engineer in rotation; standing audience is the receiving-side owner (required) plus all co-build members.
2. Follow the five-segment agenda; a demonstration with no wrong output shown does not pass.
3. Sit in the audience; add only when named; never answer for them.
4. Record this beat's transfer action on the cadence sheet and update the three health numbers.
5. At the last beat, the receiving side demonstrates the whole system to the owner and the handoff checklist has no new items.

## Detectors

- If the co-build engineers' share of commits has been zero two weeks running (rule), you are already doing it all; on handoff day the code is complete and the capability is zero.
- If the core modules are "too critical, we take those first" and they get documents, test data and page styles, you are using them as cheap labor and confirming their deepest fear.
- If "tests passed, merge it" is the bar, black boxes are accumulating; CI verifies running, not understanding; the first change request after handoff freezes the system.
- If three months in you are still the merge gatekeeper on every module and you answer the owner's questions at the rotating release, co-build has turned into custody.
- "The code isn't wrong, why not merge it?": the code passes, the explanation does not; explaining means changing it in front of someone, and at midnight the pager still goes to a person.
- If the modules' CODEOWNERS, oncall and merge rights all sit with you, every week you wait raises the price of changing them.

## Key judgments

- "What stops co-build is identity, not skill. Give the co-build engineers a place where they can win."
- "If you cannot say it, do not merge it."
- "The test for staffing is 'whoever owns it later,' not 'whoever is faster now.'"

## Templates

- Co-build agreement header, clause one checklist, backward staffing sheet, explain-it table (clause three), rotating release agenda, cadence sheet: `docs/appendices/template-15-cobuild.md` §15.1–15.2; drop-in files in `repo/templates/cobuild/` (ownership checklist, PR template with the AI-share and explainer fields, collaborator access sample).

## Vendor seat

Clause one is physical on the vendor side: code in the client's repo, an external collaborator account revoked on the exit date, so headcount and the transfer ledger inside do what account revocation does outside. A line in a contract is not a working mechanism.
