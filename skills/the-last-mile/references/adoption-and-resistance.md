# Adoption and resistance, L2 to L3: from usable to missed when it is gone

**Load this reference when:** the same few people are the only users; a usage curve drops; someone calls it a surveillance tool in a meeting; a team goes silent; "training done, it's rolled out".

Source: chapters 20, 21 (`docs/chapters/ch20-resistance-as-signal.md`, `docs/chapters/ch21-adoption-engineering.md`); templates 20, 21 (`docs/appendices/template-20-resistance-decoder.md`, `docs/appendices/template-21-adoption-plan.md`).

L3 settles when taking it away would hurt; between L2 and L3 lies nothing but organizational engineering. Your achievement is counted only at L3/L4.

## Contents

Decisions: L2 → L3 resistance; L2 → L3 adoption. Procedures: challenged in public; decoding silence; a usage curve drops. Detectors. Key judgments. Templates. Vendor seat.

## Decisions

### L2 → L3, resistance: decode it before you answer it

- The radius rule: the system's radius of visibility minus its radius of consultation is your resistance band. Whoever's work the system turned into data without a conversation owes you a constraint interview, and it arrives on its own in the ugliest form it can.
- Rule on the form with the decoder, then confirm the cause in an interview anchored on one instance.

| Form | Common real cause | First response |
|---|---|---|
| Delay, rescheduling, "too busy lately" | Interest, this is all cost to him | Go back and consult; find the fight he is already in and help him win once first |
| A barrage of detail, endless technical challenges | Fear disguised as professionalism (occasionally he really does know) | Name it, "I sense there is another worry behind the detail. Can you say more?", and go through the detail seriously |
| Sniping at a meeting, a challenge in public | Pride, turned into data, skipped over, compared | Do not defend, name the emotion first, book the conversation into the field, one on one |
| Data withheld, a process forever "in progress" | Information gap plus risk | Go back and consult, plus a governance pledge |
| Agreed in principle, nothing moves | Interest or fear, politeness is the disguise | Narrow it to one concrete action and one concrete date, watch where it sticks |
| Silence, no objection and no use | The deepest kind, the conversation was given up on or he was never invited | Go to them and shadow; force a check of the design-defect hypothesis |

- The four real causes: interest (what does he lose), fear (how will the data be used, what replaces him), pride (is he the last to know), information gap (does he know what you are up to). One piece of resistance often comes in layers.
- Three rules of use. Form and cause do not map one to one; the table gives candidates, the interview gives the diagnosis. Name first, decode second, redesign third. Keep alive the hypothesis that he is right; some resistance points at a place you got wrong.
- In the room, do two things and no more. Name it: "That worry is fair. This system really can be used to appraise people. I am not going to pretend it cannot. Let us talk about how we make sure it is not used that way." Book the field: "I want to come sit half a day this week and go through your cases from the top." Never defend the intent; "the system does not mean it that way" cannot answer a fear of capability, because the system really has it.
- The decoding interview does not sample. Take the few cases with the longest waiting time, "the mechanism hides in the extremes," and probe in three layers: replay what he did first on that case, compare it against a similar case that did not go overdue, ask under what conditions he can afford to wait. Test for having dug to the bottom: the answer lands on a piece of design you can change (a "waiting on external" status, attribution to the step not the person). "Their attitude is the problem" means you have not got there.
- Scripts are functions, not lines. Admit the capability, do not defend the intent; name it then shut up; hand back the pride ("you know this step better than I do, where is it wrong?"); anchor on an instance ("was there a specific case last week that made this number feel unfair?"); separate visibility from other causes ("if these numbers were pulled tomorrow, would your worry go away? What would be left?"); turn fear into a scenario ("in the worst case, who uses this data, and how?"); get the acceptance condition stated ("under what conditions would this feel like it is helping you rather than watching you?"); close with a date and a way out, "if we recorded it in the wrong place, we change the system, not the wording"; make him a co-author ("which pledge do you think is missing?"). Banned: "The system does not mean it that way." / "The data does not lie." / "This is a company-level decision." / "Do not get emotional." Every one defends intent and dodges capability.
- Answer the fear of capability with a written governance pledge, never a verbal one; a verbal pledge expires when its author changes post.

| Pledge | Landing mechanism | What a violation looks like |
|---|---|---|
| 1. Data improves the process, never appraises individuals | The appraisal metric list may not cite any individual number the system produces; entered into the policy document | Someone's waiting time or override records show up in a performance review conversation |
| 2. The team concerned sees its own data first | Any material with a team's numbers goes to that team's lead N working days (rule) before the meeting | A team sees numbers about itself for the first time in a meeting room |
| 3. Aggregate display before individual detail | The upward-facing view goes no finer than the step and the team; individual detail lives only in the team's own view | A table ranking individuals circulates outside the team |
| Technical guardrails, the hard means | Splitting a table by person disabled at the warehouse layer; the individual dimension de-identified in the shared layer; a pull needing individual detail goes through approval and leaves a trail (who, which day, why, what) | Someone goes around approval and one query ranks the data by person |

- Issuer discipline: "a governance pledge can only be issued by the person with the power to violate it. Your signature does not count." Issuing elements, missing any one voids it: issuer (the business owner, not the project team); how it takes effect (in writing, to every team covered, entered into policy, reissued when the system extends to a new team); issuer change (the successor reissues within 30 days (rule), no reissue → flagged red on the transfer ledger and walked through at the quarterly business review); appeal path (the issuer or an independent third party, union representative or HR, written reply within N working days (rule), appeals do not go through the project team).
- If the owner will not sign, that is an answer, not a communication failure. Ask which of the three he is stuck on; stuck on the first usually means he is himself appraised on these numbers. Land pledges 2 and 3, tell the front line honestly which one you did not get, and make no promise on his behalf.
- Give the pledge a recheck action: every later request for numbers split by person goes back to it. "A policy pledge with no recheck is only the written version of a verbal one."
- If the challenge names your department's track record ("the last system was yours too"), decode the history along with it. Take the old debt on first, not by apologizing but with a difference that can be checked: which of the five capabilities belongs to whom, whose annual goals name this system, which escalation tree gets walked. Refuse the debt and every later promise is discounted automatically.

### L2 → L3, adoption: from usable to missed when it is gone

- Rule with the social model, not the product model. Training settles whether they know how; adoption is settled by who is using it (peer environment), whether the users are doing well (visible winners), and whether not using it costs anything (institutions). "Organizations do not adopt tools. Habits adopt tools."
- Fill the four mechanisms in this order before launch: network first, cadence fixed, wins amplified, institutions last.

| # | Mechanism | What it is | What it prevents |
|---|---|---|---|
| 1 | Super-user network | A front-line seed user with influence, given privileges and identity. Pick by influence, not by title | Adoption resting on the project side's pitch; nobody to carry the feeding period |
| 2 | Operating cadence | A 30-minute queue retrospective every week (rule): reason code distribution, aging rows, one improvement. Embed it in a ritual that already exists | A new ritual cannot win a calendar slot and dies in three weeks |
| 3 | Short-term win announcement | One win worth telling inside the first month (rule), in business language, announced by the business owner. The winner is the business team | The improvement goes unnoticed, or the credit goes to "AI" |
| 4 | Institutional anchoring | Onboarding material covers queue operation; the SOP references the system. Lock the habit in with the cost of leaving it | Held up by enthusiasm; the curve goes to zero when the person leaves |

- Super-user pick test: "a hard case comes in, who does everyone get up and go ask?" Write three names; if all three are team leads, pick again. Agreement, one page, walked through with the business owner in the room. Selection, all must hold: influence test; actual user, not his supervisor; dares to say unsafe ("someone who only says nice things cannot feed a good system"); voluntary ("an appointed champion is not a champion"). Privileges: first use, new features and rule versions two weeks (rule) before everyone else and his view can veto the release cadence; direct channel to the development board skipping tickets, every suggestion answered inside two weeks (rule), a fixed response capacity block reserved in your schedule before you say it, "a bad check can be written only once"; chairing the queue retrospective. Identity: a formal name granted by the business owner in front of everyone, naming rights sit with the business side; contributions credited by name in public, "promoting the system = promoting your own work"; the super-user takes the training instructor role. Obligations: the feeding-period commitment, keep using it at its dumbest and fill reason codes seriously; the hours go into his workload, his supervisor confirms in writing how many hours a week or it goes into his quarterly OKRs, no free rides. Exit, written in advance: voluntary any time, ask once to stay, no pressure; four straight weeks (rule) of not using or not attending voids the status automatically; red line, using data visibility to appraise or pressure colleagues means immediate removal.
- The feeding period runs on design and reward, not goodwill. Seed users keep using the system at its dumbest and keep feeding it real judgment, and "the reward is paid before the system gets smart": their name on the rules the reason column cites, so the more it is used the more it looks like their work.
- Operating cadence sheet, one row per tier: weekly queue retrospective (30 min) chaired by the super-user, in the tail of the business owner's existing weekly; biweekly rotating release chaired by the co-build engineers; monthly metrics and win announcement chaired by the business owner, in the one-page slot of the monthly business review. Columns: Frequency | Ritual | Agenda (time-boxed) | Chair | Embedded in an Existing Meeting. Creating a new ritual takes a written explanation of why no existing ritual can hold it. Two red lines: the retrospective crowded out twice in a row is an adoption warning, handled like a drop in daily actives; the subject of the monthly announcement is the business team, the project side has no name on this page. Handoff marker: the day all three tiers are chaired by the business side, the cadence handoff is complete.
- Plan for two moments on the curve. Week one: a user's first five interactions decide whether they come back, so the super-user sits beside each newcomer for the first cases and the retrospective says what the queue does not do (stating what is out of scope raises trust). Around month three: the new habit becomes the baseline and users come back with frustrations; read that drop in the diagnosis order, and read the trail for where users are stuck before adding a feature.
- Measures. Daily actives = the share of users who took a Human Call action that day. Depth of use = override rate, reason code fill rate, share of "other" codes.
- "An order changes login behavior, not decision behavior." The front line invents the cheapest compliance, accepts everything, picks "other" without looking, and the trail poisons the golden cases. High daily actives with override rate near zero and the "other" share shooting up means nobody is judging; do not read it as a perfect system.
- Announcement rule: the subject is the business team (the department that uses the system, not your platform or data team), the measure a business number, the system's name in the last paragraph or nowhere. Confirm the business owner will say it in his own voice.
- Adoption plan, one row per mechanism, columns Mechanism | Goal (verifiable) | Action | Owner | When; no row blank, "a mechanism with no owner is not a mechanism, it is a wish." Three checks: your own team appears among the four owners more than once → adoption is still growing on you and the handoff will go wrong; no mechanism yet has a hook in the business side's existing institutions → do not launch yet; the first thing you check when daily actives drop is the unsafe trail, then the manager's attendance, then features.
- Institutional anchoring is the one lever that needs nobody to remember it. Write the change as revision text (add a queue operation section to onboarding; every "check the core system" in the SOP becomes "check the queue") and hand it to the process owner with the wording; file the SOP revision yourself where the process system lets you, and budget the review gate it adds.

## Procedures

**Challenged in public.**
1. Name it. Admit the capability, never defend the intent, then stop talking.
2. Book the field: half a day this week, one on one, from the top of a real case. Nothing more in the room.
3. Interview on the extremes with three-layer probing until the answer lands on a design you can change. Ship the design change first.
4. Draft the pledge, the business owner issues it in writing to every team covered, appeal path at the bottom. Not signed → ask which pledge he is stuck on, land 2 and 3, tell the front line which one you did not get.
5. Verify: the person concerned comes to the retrospective with his own numbers. A former opponent is the most convincing spokesman; name him the next super-user.

**Decoding silence.**
1. Find a count that can be falsified: daily actives, decision trail, override records. Any one at zero over a long stretch turns an impression into a diagnosis.
2. Go to them and ask "walk me through one of your recent cases from the top," never "why are you not using it." Watch which step he routes around the queue at.
3. Keep the design-defect check alive; the silence may mean the thing has no use in his workflow.

**A usage curve drops.**
1. Pull that team's scores and override records for the two weeks the curve turned. An unsafe that landed or concern over threshold → the problem is the system and the incident story; run the incident procedure.
2. Count the team manager's attendance at the last four retrospectives (rule). Zero → the fix sits with the owner, not the system; attendance goes into the team lead's job description (that governs whether a lead shows up; no team member is told "you must use it"). When the curve returns, check that override rate and the "other" share have not moved, so what came back is judgment and not just logins. Then ask whether people are getting the job done elsewhere, in a general AI assistant: read the share of the "already handled offline" reason code and watch a desk for ten minutes. Do not ban it first; the queue being slower at that step is a product problem, customer data in an unapproved tool is a compliance problem, handled separately.
3. Only then look at features: reason code distribution, aging rows.
4. When the fix belongs to a manager on another reporting line: let the number walk into the owner's view on its own (per-team daily actives and attendance in that department's own monthly operating data); failing that, the super-user raises it at the retrospective as a peer; only then lay the two sheets side by side, data only, no conclusion.
5. Test institutional anchoring: ask a recent joiner how a case of this kind is handled; the old SOP recited = the fourth mechanism is still owed.

## Detectors

- If you proved the numbers right line by line, you won the argument and lost the system.
- If you asked the sponsor to lean on people, power changed behavior and not willingness; the resistance has gone underground into silence, and the person you leaned on is next project's dependency.
- If the weekly report says "feedback from all teams is good" and nobody objected, read the daily actives; the deepest resistance says nothing.
- If your answer to every challenge is one more training, force "if he is right, which piece of the design is wrong?"
- If you sign the pledge yourself, it binds nobody. If it has no recheck, it is the written version of a verbal one.
- If adoption is judged by the training sign-in sheet, look at daily actives in weeks two and three after the training instead.
- If daily actives are high, override rate near zero and "other" codes climbing, nobody is judging; the system is eating poisoned fuel.
- If every super-user is a team lead, you picked by title and insulted the real opinion leader for free.
- If the announcement's subject is the system, the credit was stolen and the network is about to fall apart.
- If a recent joiner recites the old SOP, the first three mechanisms will walk out with the people.

## Key judgments

- "Resistance is data. Suppress the resistance and you delete the data."
- "You win the argument and lose the system."
- "The deepest resistance says nothing, it just does not use the thing."
- "An adoption problem is mostly a problem of the manager's attention. The fix sits with the owner, not with the system."

## Templates

- `docs/appendices/template-20-resistance-decoder.md`: decoder with a worked row, hard conversation scripts by function, governance pledge with issuing elements.
- `docs/appendices/template-21-adoption-plan.md`: adoption plan, super-user agreement, operating cadence sheet; `repo/templates/adoption/` computes daily actives and depth of use.

## Vendor seat

Adoption engineering and the pledge apply as is, and the client owner issuing the pledge comes naturally from the neutral seat. A line in a contract is not a working mechanism.
