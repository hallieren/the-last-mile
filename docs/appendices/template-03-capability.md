# Template 3 · Capability Self-Assessment and F1–F5 Rating

> Companion chapter(s): Chapter 3 (capability self-assessment), Chapter 26 (F1–F5 rating and the growth agreement). Sections 3.0–3.6 are the five-axis radar self-assessment, 3.7 rates you with the anchor table, 3.8 turns the level gap into a plan with the growth agreement, and 3.9 is for engineers who want to enter this kind of work. Archive your scores. Chapter 26 reuses the same coordinate system.
> When to use: For your own growth. A project does not need it. Score 3.0–3.6 every quarter or after a project milestone, and do the 3.7–3.8 rating and growth agreement once a year.
> License: Every template in this book may be modified freely and used in your work, no attribution needed.

---

## 3.0 How to Use This

- **Score on behavioral evidence, not on "I should be able to."** For each axis take the row that most resembles you on your most recent real project.
- **The self-check questions are for calibration.** Three per axis. Fewer than two yes answers, and you drop that axis by one point.
- **Get a coworker to score you blind and compare.** On any axis where the two of you differ by ≥2 points, take theirs.
- **You may let AI prefill the evidence from your project records, but the score has to be yours.**
- **Re-score and archive every quarter (or after every project milestone)**. Radar scores only locate you. The F level is decided by reading the 3.7 anchors line by line.

---

## 3.1 Engineering Depth

Can you tell whether what the agent built is right, and get it running again when it breaks. Data, APIs, debugging, deployment. This axis guards the floor under "AI does it, you review it."

**Anchors**:

| Score | Behavior |
|----|----------|
| 1 | Can modify code someone else built; building from scratch alone is hard |
| 2 | Completes modules alone inside a familiar stack; needs support to cross stacks or go to production |
| 3 | Can take a prototype to a working pilot alone, data integration, deployment, logging, basic monitoring |
| 4 | Can enter a business-side environment on an unfamiliar stack and locate and fix integration problems within two weeks |
| 5 | Can design and land a maintainable integration in a constrained environment (legacy systems, no documentation, strict security requirements) |

**Self-check questions**:

1. Handed an error log from an unfamiliar system, can you locate which layer the problem is in without calling anyone?
2. Was the last time you deployed a service from scratch to reachable, with your own hands, within the past six months?
3. Was the last time a review of yours caught a subtle error in AI-generated code (boundary conditions, concurrency, silent failure) within the past month?

**Shoring-up advice**:

- **1–2**. Do not fly solo on this kind of project yet. Do two complete small projects from scratch to deployment, understanding every line and handling every deployment failure by hand.
- **3**. Volunteer for one job integrating with a legacy system or working under constraints.
- **4–5**. Your risk is unwillingness to let go (Chapter 3's "coder mode"). Cede the builder time you save to the axes on the right.

---

## 3.2 AI Engineering

The engineering capability to manage uncertainty. Eval, error taxonomy, human oversight, drift. Traditional engineering delivers certainty. AI engineering delivers **managed uncertainty**.

**Anchors**:

| Score | Behavior |
|----|----------|
| 1 | Calls model APIs and writes prompts; judges quality by feel |
| 2 | Can build basic retrieval augmentation and tool calling; can read failure cases but has no method for classifying them |
| 3 | Can write an eval for one feature, golden cases, acceptance thresholds, error categories (the method in Chapter 11) |
| 4 | Can design the human-machine division of labor, what goes to the model, what stays with people, how human overrides are recorded and flow back |
| 5 | Can manage uncertainty across a system's whole lifecycle, drift monitoring, rollback strategy, an eval that evolves with the business |

**Self-check questions**:

1. For your most recent LLM feature, can you write "an acceptance threshold plus three error categories," or only "it works pretty well"?
2. In your system, at which step do people override the AI's output? Did you design that on purpose, or did it just grow that way?
3. After launch, when the model's behavior changes (an upgrade, data drift), within how many days will you know? By what means?

**Shoring-up advice**:

- **1–2**. Start from the eval. Write 20 golden cases and one error taxonomy table for any AI feature on your desk (Chapter 11 plus Template 11).
- **3**. Design one complete loop for an existing system, human override into the decision trail → weekly review → rules flowing back.
- **4–5**. Settle the method into a teachable asset (Chapter 23's playbook) and get other people to 3.

---

## 3.3 Business Grasp

Read the business side's process, metrics, and money. What the real workflow looks like, which business number your system moved, who watches that number.

**Anchors**:

| Score | Behavior |
|----|----------|
| 1 | Can follow a description of the request; does not know how the business side makes money or where it bleeds |
| 2 | Knows the official version of the target workflow (the SOP level) |
| 3 | Knows the real workflow, workarounds, exception handling, how the front line gets around the system (the output of Chapter 6's archaeology) |
| 4 | Can convert a system change into business metrics, handling time, leakage rate, cost |
| 5 | Can anticipate the organizational reaction, which department will resist, which metric will trigger gaming, who ends up uncomfortable |

**Self-check questions**:

1. Can you draw the real version of the target workflow (workarounds included) and have front-line users agree "that is exactly it"?
2. Can you name which of the business side's numbers your system moved, and who looks at that number in which monthly meeting?
3. On the business side, who is made uncomfortable by your system doing well? Do you have a name?

**Shoring-up advice**:

- **1–2**. Go to the field. Use Chapter 6's method to shadow one real user for half a day.
- **3**. Convert your current project's North Star metric into an annualized dollar figure, and take it to the sponsor to be corrected in person.
- **4–5**. Spend your business intuition where the leverage is highest, opportunity elimination and intake judgment (Chapters 7 and 25).

---

## 3.4 Narrative

Get every level of the organization the judgment it needs, from the front line's own words to an executive memo, from good news to bad.

**Anchors**:

| Score | Behavior |
|----|----------|
| 1 | Can write clearly what you did (an activity-list report) |
| 2 | Can report by layer, detail for engineers, progress for managers |
| 3 | Answer first. The memo leads with the conclusion and the decision you want, then the evidence (Chapter 13's pyramid structure) |
| 4 | Can deliver bad news, risks, delays, "I recommend stopping." Trust goes up afterward, not down |
| 5 | Can lead the narrative, so the project is told correctly inside the business side (short-term wins, retrospectives, public postings) |

**Self-check questions**:

1. Could the reader of your latest weekly report make a decision without asking a single follow-up question?
2. When did you last volunteer bad news within 24 hours? Did the relationship get better or worse afterward?
3. For an executive, a director, and the front line, do you tell the same project in three versions with different content?

**Shoring-up advice**:

- **1–2**. Force every report into one page, "conclusion plus the decision you want from them plus three pieces of evidence."
- **3**. Practice bad news. The next time a risk appears, volunteer it within 24 hours and attach your defense.
- **4–5**. Lend the narrative capability to the business side. Help the champion and the owner tell this project well inside their own organization (Chapter 21).

---

## 3.5 Field Judgment

Make the right trade-off on incomplete information. Red lines, priorities, the timing of an identity switch, when to say no. This axis is the hardest to build in a hurry.

**Anchors**:

| Score | Behavior |
|----|----------|
| 1 | Executes to plan; on an exception, goes and asks |
| 2 | Can spot an anomaly and escalate, knowing what has to be said today |
| 3 | Can make trade-offs under time pressure, ranking by irreversibility (Chapter 3), with a steady sense of the red lines |
| 4 | Can anticipate risk and move it forward, writing real causes of death in the pre-mortem and turning defenses into work items at kickoff |
| 5 | Can judge whether it should be done at all, deciding before taking it on whether it is worth taking (Chapter 25's intake), and daring to say no with evidence |

**Self-check questions**:

1. Looking back at your last project, can you point to three specific moments where you should have switched identity or said no?
2. In a pre-mortem you wrote, was there an entry that later actually happened, with the defense doing its job?
3. In the past year, did you kill a direction you were part of with your own hands, and argue the reason until the other side accepted it?

**Shoring-up advice**:

- **1–2**. Spend 15 minutes every Friday writing "the three trade-offs I made this week and what they rested on," and after a quarter look back at which were wrong and why.
- **3**. Write a pre-mortem at the start of every new project (Template 4) and check the answers when it ends.
- **4–5**. Teach the judgment out. It is the core proposition of F5 in Chapter 26.

---

## 3.6 Reading the Chart and Acting

**Draw the radar**. Connect the five scores into a five-point radar chart (by hand is fine; the code hook is at the end of this page).

**Three rules for reading the chart** (the same as Chapter 3):

1. **The lowest axis decides how large a project you can own alone**, and the highest axis decides nothing. The five axes multiply, they do not add.
2. **The shape predicts the failure mode**:

| Radar Shape | High-Risk Failure Mode (Chapter 3) |
|----------|--------------------------|
| Engineering depth + AI engineering high, narrative / judgment low | Coder mode |
| Narrative + business grasp high, engineering depth thin | Consultant mode (advice you cannot verify with your own hands) |
| Field judgment low, the rest passable | Firefighter mode (cannot tell "mine to fix" from "mine to teach") |
| All five around 3, no strong suit | Busyness in place of judgment (nothing only you can do) |

3. **The 30-day shoring-up rule**. Work one axis at a time, and pick the lowest. The target has to be verifiable behavior ("the next three weekly reports draw zero follow-up questions"), not an adjective ("improve communication").

**Archive**. Record the date, the scores, and one sentence of evidence for every self-assessment.

**Archive example** (Anchor & Helm, project week 2, the starting archive):

| Axis | Score | One Sentence of Evidence |
|----|----|------------|
| Engineering depth | 2.2 | Built and fixed the queue prototype and the extraction script yourself, restored the broken batch run the same day and added a validation check; nothing deployed to production yet |
| AI engineering | 2.0 | Can read the concern cases in the reviewers' own words, but errors have no taxonomy yet and no eval is written |
| Business grasp | 2.4 | Clear on how the metrics are defined and why the last project died; has seen the real process only at the morning meeting, never followed one claim end to end |
| Narrative | 2.2 | Put the Sam incident in the weekly report the same evening, unprompted; has not yet won a decision with a one-page memo |
| Field judgment | 1.6 | Ranked the four o'clock Wednesday pile correctly; but the marked sheet never said "for scoring only," and you are the one who dropped that boundary |

The lowest axis is field judgment. The 30-day shoring-up action: every Friday spend 15 minutes writing down this week's three trade-offs and the reasons, then after four weeks go back over the 12 entries and mark the ones ranked wrong and why.

---

## 3.7 The F1–F5 Behavior Anchor Table

**Rules**:

1. The cells hold behavior anchors ("have you done it or not"), not adjectives. An axis sits at a level only when every anchor at that level has behavioral evidence with **you as the subject** (having taken part does not count, having carried it does).
2. **Overall level = the lowest of the five axes.** The five axes multiply, they do not add (Chapter 3's rule for reading the chart).
3. Each level absorbs the one before it. Rating at F3 assumes you can still produce the F2 anchors.

### Engineering Depth

| Level | Behavior Anchor |
|----|----------|
| F1 | Completes modules inside an existing codebase and a familiar stack; needs support for deployment and integration; catches the obvious errors in AI output on review |
| F2 | Takes a prototype to production alone, data integration, deployment, monitoring, rollback, the whole loop by one person |
| F3 | Still lands a maintainable integration on an unfamiliar stack and in constrained environments (legacy systems, no documentation, strict security requirements) |
| F4 | Sets the technical baseline for several parallel projects; locates the layer of an architecture problem in someone else's project quickly |
| F5 | The organization's principles for technology choice and its standard for reusable components came from you, and were proven on several real projects |

### AI Engineering

| Level | Behavior Anchor |
|----|----------|
| F1 | Calls models, writes prompts, runs an existing eval; can describe failure cases but has no method for classifying them |
| F2 | Writes the five-part eval spec alone and uses it to rule on a plan; has designed a human oversight and decision trail loop |
| F3 | Maintains evals for several business lines at once; has ruled between conflicting error tolerances with all parties accepting it |
| F4 | The eval method settled into a pattern library asset that other projects reuse; decision trail data aggregated across projects into product-level insight (Chapter 24) |
| F5 | The organization's AI quality standard (error taxonomy, error severity vocabulary, acceptance discipline) was defined by you and stayed in use |

### Business Grasp

| Level | Behavior Anchor |
|----|----------|
| F1 | Follows the request; can repeat back the official process |
| F2 | Dug out the real workflow and the source of truth by hand; converted the North Star metric into money and had the sponsor accept it |
| F3 | Reads the interest structure of several departments at once; has anticipated who would resist and which metric would trigger gaming, and changed the design in advance |
| F4 | Recognizes isomorphic problems across industries (reusing the judgment structure, Chapter 23); can write the evidence for an n≥2 generalization argument |
| F5 | Has judged whether a class of business scenario is worth the organization's investment; the strategic value axis of the intake rubric was calibrated by you |

### Narrative

| Level | Behavior Anchor |
|----|----------|
| F1 | Reports what was done, accurately, leaving out no bad news |
| F2 | Runs the three-memo system alone; volunteers bad news within 24 hours; has traded a one-page memo for a decision |
| F3 | Holds trust on both sides between opposed sponsors; tells the same fact to conflicting parties in versions each can accept, without distorting it |
| F4 | Has designed the narrative for team members and for the business side's champion; the format that translates between the field and the product came from you |
| F5 | Speaks publicly for this method (industry exchanges, open talks); the way the organization tells its own methodology carries your hand |

### Field Judgment

| Level | Behavior Anchor |
|----|----------|
| F1 | Spots anomalies and escalates the same day; can recite the red line list and holds it |
| F2 | Ranks by irreversibility under time pressure; writes real causes of death in a pre-mortem; dares to write a readout that says "stop" |
| F3 | Judgment still holds under conflicting interests. When two decision-makers pull against each other, handles it by written principle instead of picking a side in the moment |
| F4 | Trade-offs at the portfolio level. Has judged, across several projects, which to save, which to kill, whom to send |
| F5 | Has said no to an organization-level opportunity and offered a way out; the kill register and the retrospective discipline were built by you (Chapter 25) |

**A worked rating** (mapped from Chapter 26's Anchor & Helm self-assessment). The evidence on the five axes reads F2 / F2 (close to F3) / F2 / F2 (close to F3) / F2 (barely) → overall level F2. "Close to F3" does not change the rating. It only tells you what the growth agreement should say.

---

## 3.8 The Annual Growth Agreement Template

**How to use this**. Write it at the end of a closeout season or at year end, one page or less. Align it once with one senior person you trust. It must be reconciled six months later.

| Field | What to Fill In |
|----|----------|
| **What you carried this year** | A description of complexity plus behavioral evidence, not a project list ("did three projects" fails) |
| **What complexity you will carry next year** | One sentence, pointing at a specific F-level gap |
| **The gap** | Which axis, and which anchors still have no evidence with you as the subject |
| **Which project fills it** | Whether one is in the existing pipeline; if not, whom you ask for what kind of project |
| **Six-month checkpoint** | Verifiable behavior, not an adjective ("increase influence" fails) |
| **Reconciliation record** (fill in after six months) | What happened; where the agreement was wrong, and why |

**Three rules**:

1. **The checkpoint has to be a behavior**. Did it happen or not, judged at a glance.
2. **If the projects do not match, go negotiate**. Take this page to whoever assigns the work.
3. **The reconciliation is worth more than the filling in**. The fields you got wrong are your judgment blind spots.

**A worked example**. See Chapter 26, "your" Swiftway version.

---

## 3.9 The Bridge for Newcomers: The Last Mile from Engineer to This Role

This section is for engineers who have not done this job and want to enter this kind of work. Score a radar with 3.1–3.6 first. The typical newcomer shape is high on the left and low on the right. Engineering depth and AI engineering have evidence, the three axes on the right do not.

### 3.9.1 How to Word Your Resume

There is one rule, taken from Chapter 0's workflow claim structure. Rewrite each item as "whose action it changed, and which business number it moved," with you as the subject of the verb.

| Background | Radar Strength | Weakest Axes | Rewrite Example (Original → the Deliverer's Language) |
|----------|----------|----------|------|
| Recommendation / search ML engineer | AI engineering | Business grasp, narrative | "Ranking model AUC +2%" → "Co-built the evaluation definition with the business side, converted the model improvement into $X per order of conversion revenue, and drove operations to adjust the strategy on that basis and ship it" |
| Backend engineer | Engineering depth | AI engineering, business grasp | "Refactored the order service, tripled QPS" → "Rebuilt the order path under a no-downtime constraint on a legacy system, aligned the cutover plan with the ops and risk teams, and ran two weeks of gradual rollout with zero incidents" |
| Data engineer | Engineering depth (data side) | Narrative, field judgment | "Built the ETL, X hundred million rows a day" → "Aligned three data sources with conflicting definitions into one source of truth the business side accepted, surfaced N status fields that did not match actual business, and drove the fixes" |
| Pre-sales SA | Business grasp, narrative | Engineering depth, AI engineering | "Led X POCs, win rate Y%" → "Did the data integration and deployment in the POCs with my own hands, and N of them reached production and daily use on the business side (L3 and above)" |

### 3.9.2 Common Interview Questions → Chapter Ammunition Index

Six common questions, each with the chapter numbers and a skeleton answer. Go back to the chapter for the detail.

**1. "A business-side executive does not trust the model's output. What do you do?"** (Chapters 5, 11, 12) Small verifiable promises, an eval set by the business experts the executive trusts, and the human oversight design shown to him explicitly.

**2. "The demo went well and the project will not move. How do you diagnose it?"** (Chapters 1, 17, 20) Locate the rung on the outcome ladder, read resistance as a signal, then check whether the delivery form changes anyone's next action.

**3. "The business side demands 99% accuracy and there is no ground truth. How do you take it?"** (Chapters 4, 11) Take the definition before the number. Co-build golden cases and error categories with their experts, negotiate thresholds by severity, and write them into the charter.

**4. "What would you do in the first week?"** (Chapters 0, 4, 5) A two-hour Field MVP scored by a real user, then the deployment charter and the stakeholder map.

**5. "The data is bad. Do you still do the project?"** (Chapters 9, 25) Locate the rung on the data fitness ladder, run a thin slice where the data is best, and conclude "stop or redirect" if no source of truth can be built.

**6. "How do you prove your project produced business value?"** (Chapters 18, 19) A metric written into the charter before work starts, a baseline comparison after launch, and an impact memo the business-side owner wrote himself.

### 3.9.3 Internal Cross-Department Delivery Is the Main Stage

Internal cross-department delivery is not second best. It is another room for the same exam, and you can sit it inside your company right now. Three steps.

**Step one, pick a cross-department delivery project.** The users are not on your team, the ask is vague, and the data and the users are real. The requester and the user are not the same person, and you can observe it if nobody uses the result.

**Step two, produce the artifacts the way the book does.** A one-page charter before work starts (Template 4). A two-hour Field MVP with real users scoring on four grades (Template 0). Twenty golden cases plus acceptance thresholds before launch (Template 11). A one-page impact memo at closeout, with the business numbers confirmed by the using side.

**Step three, write it into your resume by 3.9.1's rule.** Not "developed an internal tool," but behavioral evidence, ending with "the system stayed in daily use after I stepped out."

---

## Code Hooks

The companion repo provides (this repository's `repo/` directory):

- [`templates/self-assessment/`](https://github.com/hallieren/the-last-mile/tree/main/repo/templates/self-assessment/): the radar chart generation script and team roll-up template for the capability self-assessment sheet (3.0–3.6)
- [`templates/f-levels/`](https://github.com/hallieren/the-last-mile/tree/main/repo/templates/f-levels/): the F-level rating questionnaire and the "historical radar → F level" comparison script, sharing one data format with the radar chart script in [`templates/self-assessment/`](https://github.com/hallieren/the-last-mile/tree/main/repo/templates/self-assessment/), so quarterly self-assessment archives feed straight into the annual growth agreement
