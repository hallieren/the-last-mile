# 1 · The Last Mile Problem: Why Enterprise AI Dies After the Demo

!!! info "Companion Templates"
    📋 [Chapter Template](../appendices/template-04-deployment-charter.md) (Pre-mortem Memo, 4.3 to 4.6) · 🗂 [Template Library](../appendices/template-library-index.md)

> **The Challenge.** The demo was a hit, and the applause was real. Three months later nobody uses the system. You want to know what killed it, and more, how not to die next time.
>
> **What You Will Be Able to Do.** Diagnose how far any AI project is from production with the five gaps. Run a pre-mortem at kickoff and write the causes of death up front. Redefine "how far this project has to get before it counts" with the outcome ladder.

---

## A Parallel Universe: If Anchor & Helm Had Taken the Second Road

In Chapter 0 you built a Field MVP in two hours. Now watch the you in another universe who took the second road and went straight to a demo. Every step on that road feels right.

**Weeks 1 to 6.** You and two engineers build a claims knowledge chatbot. The first version runs in an afternoon. The rest of the time goes to wiring RAG (retrieval-augmented generation, the model looks things up before answering) to the claims manual and the policy library, polishing the interface, and waiting for a demo day the executives can all make. On demo day the room is full. Grant Whitmore asks it for "the deductible clause for storm damage to a vehicle," and it answers fast and right. Applause. Grant says, "Better than I expected. What is next?"

This is the project's peak.

**Weeks 7 to 10.** Going live means real data. Victor Reyes (Head of IT Security and Architecture) appears in a meeting for the first time and asks three questions. Does customer data leave the boundary? Who audits the model's output? Who is responsible when it is wrong? Nobody can answer. The security review is scheduled six weeks out. Meanwhile, trial accounts go to the claims department. Week 1, 47 logins. Week 2, 12. Linda Marsh's team never logs in. What blocks them is "which claim do I touch first today," which the chatbot cannot answer. The answer is in no document. It is in the core system, the inbox, and Linda's tracker.

**Weeks 11 to 13.** The dashboard Kevin Doyle wanted is still nowhere, because the chatbot architecture holds no claim-level data. The board asks about ROI, Grant asks you for a number, and all you have is "92% answer accuracy." Nobody can turn that into money. The quarterly report calls the project "phase one of the AI transformation, successfully completed," and archives it. Three months later, nobody remembers the login URL.

Not one meeting failed, and nobody called a stop. Enterprise AI projects are rarely shot. They die of comfort.

## Why This Is Hard: The Last Mile Is a Structural Distance

From demo to production, the engineer's instinct is to push harder. Tune the prompt, raise the accuracy, add a permissions module. That instinct is wrong. Five structural gaps separate a demo from a production system, and none can be crossed by "slightly better technology."

| Gap | Demo World | Production World |
|---|---|---|
| **Data gap** | Hand-picked clean data | Real systems that lag, have holes, and disagree on meaning |
| **Workflow gap** | Users adapt to the demo | The system embeds in what users already do |
| **Trust gap** | The audience wants to be impressed | Users fear being held responsible |
| **Ownership gap** | You present, you are responsible | After launch there must be an owner |
| **Value gap** | "It works well" is enough | Must convert into a reportable business number |

The five gaps share one property. At the demo stage, all are invisible. A demo is, by definition, the five gaps papered over for an audience. So no inference runs from "the demo went well" to "this can go to production."

"The last mile" names this distance. The first leg is a contest of capability (model, architecture, engineering). The second is a contest of structure. Most teams lose by running the second leg with the first leg's playbook.

## Prior Art: This Pit Had a Name Fifty Years Ago

Consulting calls this pit **"the report that dies on the shelf."** Peter Block's diagnosis in *Flawless Consulting* is that nobody inside truly committed or owns the change, so no deliverable quality can save it.

What AI changed is the cost of a demo, and that set off demo inflation. A stunning demo now takes an afternoon, so the demo has lost its signal value, yet the organization still treats "the demo was stunning" as evidence of "worth investing in." In McKinsey's 2026 global survey, eight in ten respondents say AI improved their individual productivity, and fewer than four in ten report a positive effect on the company's EBIT (see [Sources](../appendices/sources.md)).

So someone has to stake a professional identity on the last mile. Vendors call this person the FDE (forward deployed engineer, the delivery engineer sent on site). Inside a company the person may be called an AI engineer, or just be whoever got told "you go make it land." This book is written for the latter. Where the method comes from is Chapter 2. The five gaps do not care who employs you; how to read the book from the vendor side is in the [Vendor Crosswalk](../appendices/internal-fde-mapping.md).

> **The deliverer's unit of value is the production outcome, not the demo.**

The concrete scale is what this book calls the **outcome ladder**.

| Level | Name | What Reaching It Means |
|---|---|---|
| L0 | demo | Demo succeeded. The applause is here |
| L1 | pilot | Real users, real data, in use inside a controlled scope |
| L2 | production | In production, with an owner, monitoring, and rollback |
| L3 | adopted | Users' daily actions have actually changed. Taking it away would hurt |
| L4 | self-sufficient | The business side can run, maintain, and improve it on its own |

The deliverer's achievement is settled only at L3/L4.

Grant's applause was at L0. The Anchor & Helm chatbot died between L0 and L1. The two rulers measure different things. The five gaps cut across and ask which are still open now. The ladder runs upward and asks which rung you have reached. Close the gaps one by one, and your position moves up.

## At Anchor & Helm: Write the Cause of Death at the Start of the Project

Back to the real universe. After the Field MVP readout, your first formal memo to Grant is not "what we do next." It is a **pre-mortem** (a post-mortem done in advance, from decision psychologist Gary Klein). Assume the project is dead and work backward to how it died.

Your memo lists five causes of death, each matched to one gap and one defense. Discovery is the stage of finding out how things actually are, the charter is the entry contract you agree with the business side (Chapter 4), and the North Star is the charter's only outcome metric, the one number the whole project recognizes.

> **The Five Most Likely Ways This Project Dies**
> 1. The core system's "claim status" field cannot be trusted, and the queue's suggestions rest on wrong statuses. The defense is data reconciliation during discovery (data gap).
> 2. The system asks reviewers to change their order of work, yet never enters the screen they open every day. The defense is to embed in the existing entry point, not open a new system (workflow gap).
> 3. One wrong suggestion gets followed, a customer complains, and from then on the front line trusts no suggestion. The defense is a reason column beside the Human Call column, and a weekly review of unsafe cases (trust gap).
> 4. The security review does not start until week 10 and blocks the launch. The defense is Victor joining the project team in week 2 (ownership gap).
> 5. Three months in, nobody can say what was saved. The defense is to lock "first-touch handling time for auto exceptions" into the charter as the only North Star (value gap).

Victor read the memo and asked to meet you. He had never seen a system builder write "the security review will block the project" on paper at the start. The blocker (the person in the way) became an ally, starting from this page (Chapter 12 continues the thread).

The pre-mortem's value is turning the five gaps from "a shock at launch" into "work items at kickoff." Whether the predictions come true is secondary.

## Failure Modes

**1. Celebrating the demo as a milestone.** The demo succeeds, so there is a party, an all-hands email, a product roadmap. This treats L0 as the ladder's midpoint, when it is the warm-up before the start. Move the celebration to the day a real user first depends on it to get work done. That is the first signal of L3.

**2. Using demo praise as requirements validation.** "Demo feedback was very positive" goes into the requirements document. Audiences consume amazement, users consume reliability. There is only one way to validate requirements. Real users, real cases, and scoring that forces a position (Chapter 0).

**3. Treating launch as the finish line.** L2 is reached, the team disbands, operations are "handed to IT." But the ladder shows a whole stretch between L2 and L3 (Chapters 19 to 22), and most deaths happen there.

**4. Substituting activity metrics for outcome metrics.** The report says "trained the model, connected the data, ran the training sessions, 92% accuracy." Activity metrics look good and are always positive. Outcome metrics (handling time, leakage rate, which is overpayments and wrong payments as a share of total paid) lag and can get worse, but only they survive the boardroom. When the North Star gets worse, does anyone hurt? A metric nobody hurts over cannot be the North Star.

## Next Monday

Scoring counts only things that already happened, not intentions. The third column runs the parallel-universe chatbot through as a worked example.

| Gap | Evidence the Gap Is Closed | Parallel-Universe Chatbot, Weeks 7 to 10 | Next Step If Open |
|-----|-------------|-------------------------------|-----------------|
| Data | You checked the real system's fields once and know which cannot be taken at face value | useless. Wired only to the policy library, while the answers live in the core system, the inbox, and Excel | Reconcile a sample of real records (Chapter 9) |
| Workflow | You sat beside a user, watched how she works today, and can say which step the system embeds in | unsafe. Logins fell from 47 to 12, and Linda's team never logged in | Go watch real work on site once (Chapter 6) |
| Trust | Real users scored outputs one by one, and someone owns the unsafe cases | useless. Only "92% answer accuracy," no front-line scoring | Have real users grade with the four grades (Chapters 0 and 11) |
| Ownership | The person taking over after launch has a name, and the security reviewer has already sat in a meeting | unsafe. Security review scheduled six weeks out | Meet the security reviewer this week (Chapter 12), and write the owner into the charter (Chapter 4) |
| Value | A business number was written down before the demo, and someone claims the consequences of it getting worse | useless. Accuracy does not convert into money | Agree a North Star with the sponsor (Chapter 4) |

The grades are Chapter 0's four, applied to the quality of evidence. You can write down the event in the second column, pass. Half done, concern. What is written is not wrong but does not show the gap is closed, useless. There are already signs it will blow up at launch, unsafe.

**The judgment rule.** A gap graded unsafe is where you are stuck now. Do the next step in its row first. With no unsafe gap, work down through useless, then concern.

Check your reading against the third column. The parallel universe has two unsafe gaps, workflow and ownership, so both next steps happen this week: meet Victor about the security review, and go watch how Linda's team works. The three useless gaps, data, trust, and value, come after.

1. Pick an AI project you are working on. Write one line of "current evidence" per gap and give it a grade. Gaps graded unsafe, and gaps with no evidence you can write, are cause-of-death candidates.
2. Mark its place on the outcome ladder. If it is at L0 and the next planned step is "improve the results," be alarmed. You are running the second leg with the first leg's playbook.
3. Run a 15 to 30 minute pre-mortem. Assume it died six months from now, and write the most likely way to die for each of the five gaps with a defense for each, starting from the unsafe gaps. Mark any you cannot write as TBD (see [Template 4](../appendices/template-04-deployment-charter.md); for a filled-in version, see the Anchor & Helm memo in the previous section).
4. Send the pre-mortem to your sponsor (the executive who funds it and makes the call). Watch who it draws in. That person is often a key stakeholder (a party with a stake in the outcome) you had not identified.

**Want an agent to get you started?** In the repo you set up following [Start Here](../index.md), paste this to your coding agent:

```text
In the repo/ directory of the the-last-mile repository, help me with the Chapter 1 Next Monday actions. First, in a working directory I choose,
build a five-gap scoring table, five rows for data, workflow, trust, ownership, and value, each with a "current evidence" column
and a "grade" column. Grades may only be pass / concern / unsafe / useless. I will dictate the evidence line by line.
Only record it, do not fill in for me. Then run a pre-mortem in the role set out in
templates/premortem/prompt-premortem.md, walking me backward through one way to die and its defense for each of the five gaps, with follow-up
questions that force concrete scenarios. Finally, write up a draft in the format of premortem-template.md, save it in the same directory, marking any
defense or owner I did not give as [TBD]. Who receives it is my decision.
If any command errors, stop and show me the output.
Everything I paste is de-identified. People appear as code names or job titles, and I swap in real names locally at the end. If you see what looks like a real name, ID number or phone number, stop and tell me.
```

---

## Chapter Kit

- **Judgment frameworks.** The five-gap diagnostic table (data / workflow / trust / ownership / value), with evidence standards, next steps, and the judgment rule; the outcome ladder (L0 demo → L4 self-sufficient)
- **Templates.** The Pre-mortem Memo in [Template 4](../appendices/template-04-deployment-charter.md) (4.3 to 4.6), five ways to die with a defense for each, written at project kickoff
- **Key judgments**
  - "Enterprise AI projects are rarely shot. They die of comfort."
  - "A demo is, by definition, the five gaps papered over for an audience."
  - "The deliverer's unit of value is the production outcome, not the demo; achievement is settled only at L3/L4."
