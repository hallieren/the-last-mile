# 10 · Pick the Pattern: Start with the Dumbest Thing That Works

!!! info "Companion Templates"
    📋 [Chapter Template](../appendices/template-10-pattern-decision.md) · 🗂 [Template Library](../appendices/template-library-index.md)

> **The Challenge.** Does this scenario call for an agent, for RAG, or for a few rules? The whole world is talking agentic (letting the model decide its own next step and call its own tools), and the two claims-ops IT engineers arrive thrilled, carrying a multi-agent design. You know it is the wrong fit, and you cannot produce a reason that does not sound like "conservative."
>
> **What You Will Be Able to Do.** Use the pattern decision table (six patterns × five criteria) to pick the dumbest thing that works for every step where AI intervenes in your system. Turn down over-design without dousing the enthusiasm. Leave "upgrade later" one legitimate channel that admits eval evidence only.

---

## Week 7, Monday, the Multi-agent Proposal at the Standup

The source of truth decision was settled last Friday (Chapter 9). At Monday's standup in week 7, the two claims-ops IT engineers, the same two who brought the general-purpose platform sketch last time (Chapter 8), bring something new. This time it is a demo that runs. The sketch stage is over.

The younger engineer opens his laptop. "Over the weekend we put up a multi-agent frame. A detection agent reads the claim and the emails and works out which documents are missing. A chase agent drafts the chase notice. An escalation agent watches overdue claims, escalates automatically when they run past the deadline, and can even draft a progress text to the customer. The three agents call each other, the drafts line up, and the reviewer just clicks send." He runs three de-identified sample claims. From reading the claim to a draft sitting in the outbox list, nobody touches them, all three drafts read well, the logs look beautiful. "Linda's team only clicks send, plus whatever the agents cannot handle. That is what an AI system means. That ranked queue thing, that is a spreadsheet with suggestions on it."

Concede something first. The demo is real, on three samples it did run end to end, and the two engineers are genuinely capable. They are also this system's future maintainers. The Chapter 22 handoff, to whom? To them. So your position right now is far more delicate than "turning down a design." Turn it down the wrong way and what you lose is two future co-builders' ownership (treating this system as their own, willing to backstop it when it goes wrong), and one architecture option is the smaller loss. Do not turn it down and the reconciliation just finished in Chapter 9 was for nothing, and the Chapter 8 line where humans take over at the act layer shrinks to a send button.

Settle one question here first, who the future maintainer actually is. Inside a company there are three possibilities, and each answer calls for a different way of persuading. The first, the business line's own IT, which is what Anchor & Helm has. The two engineers are appraised inside claims operations, they can hold it and they cannot leave, so their ownership as co-builders is worth the effort of protecting. The second, a Group-wide ops team. They take no part in the design, so co-building is off the table, and all they can hold is something that runs, has a manual, and has an action for every alert. The complexity you pick decides directly whether they can hold it. The third is your own team. This one is the most common and the least said out loud. Here, whose ownership to protect is no longer the question, and the strongest argument turns into a different sentence. Every complex pattern you pick is your own night shift for the next three years.

There is another layer of difficulty, and it is more personal. "That is what an AI system means" pokes at the doubt in your own head. Building a "spreadsheet with suggestions on it," am I falling behind?

## Why This Is Hard: The Criteria Are Misaligned

When engineers argue about patterns, the default criterion is the capability ceiling, the most it can do. And the ceiling is exactly what a demo shows. The real criterion in an enterprise setting is the shape of the error, whether an error can be caught, attributed, and rolled back. How clear the shape is can be tested on the spot, whether the ways it fails can be listed in full in advance, and whether, once it has failed, you can locate which step failed and who backstops it. The two sets of criteria point in two directions. The higher a pattern's capability ceiling, the harder its error shape is to draw.

Enterprises have no demand for "occasionally impressive." They have a hard requirement for "when it is wrong, it can be caught, attributed, and rolled back." Impressive does not settle Tuesday morning's exception claims. A backstop does. This has nothing to do with being conservative. It is a property of the environment. Chapter 7's five questions already asked, at the opportunity level, how many times AI is allowed to be wrong and who backstops it. Pattern selection is the same question pushed down to every single step.

The second layer of difficulty is signal pollution. A pattern's popularity and its applicability are badly decoupled. Heat is driven by demos and narrative, and the more demonstrable a pattern, the hotter it runs. Applicability is decided by error tolerance, and the harder a pattern's error shape is to draw, the narrower its applicability. The same property (autonomy, unpredictability) raises the heat and narrows the applicability at once, so the hottest is precisely the narrowest. Chapter 1's demo inflation has a pattern-selection version here. Demonstrating an agent chain has never been cheaper. The expensive parts of productionizing it, reconciliation, eval, the backstop, the handoff, have not come down with it.

The third layer is the social cost. "No agent" sounds in a meeting room like "cannot use agents." What you need is what you needed when eliminating ideas in Chapter 7, a ruling procedure that does not rest on anyone's position, that lets the evidence speak and lets the proposer reach the conclusion himself.

Inside a company, this procedure can also borrow two things. One is the company's existing technology stack standards and the architecture committee's whitelist. Cite them, and what the other side is negotiating with turns from your technical taste into an institutional document. But you have to name which standard it is. A "the company does not allow it" that cannot name the clause is only a shield. The other is the corpses. The company's previous agent project is most likely still around. Go find out how it really died, who wrote it, who maintains it, whether anyone still uses it, and what criteria it was picked on, and put that into the anti-pattern list in this chapter's template. It becomes evidence in your own company's version.

## Prior Art, and What AI Changed

"Pick the dumbest one" is an old discipline. Gall's law says a complex system that works has always evolved from a simple system that worked. Dan McKinley's "choose boring technology" says boring technology is strong because its failure modes are known. How it breaks and how it gets fixed, someone walked into all of it ahead of you.

AI changed one thing. AI components are all young, with no ten-year record to look up, so "boring" can only be judged structurally. The output can be checked, the errors can be enumerated, the behavior can be reproduced. That is what "dumbest" means in this chapter. The error shape is the clearest, and how weak the capability is, is a separate question.

## The Framework: The Pattern Spectrum and the Decision Table

The spectrum first. There are six candidate forms for AI intervening in one step, and they answer two questions. The first question is who decides the next step, and the answers line up as a four-rung ladder from dumbest to smartest. The further down, the higher the capability ceiling and the harder it is to draw a shape for the error. This order gets used again and again below.

- Rules. Code decides the next step. The ways it fails can be listed in full in advance, and when it fails you know which rule matched wrongly.
- Structured extraction + rules. The model is called once and may only pull the key information out of free text into a fixed format, and rules still decide the next step. A bad format is caught by validation on the spot, most model interfaces can now constrain the output format directly, and what is left is semantic error, which takes spot checks.
- Single-step LLM. The model is called once and gives one judgment, and the person reviewing it decides the next step. Every call can be wrong, and the shape depends on how tightly you pin down the output format.
- Agentic workflow. Multiple steps. There is an order inside this rung. First comes a flow whose steps and order are fixed in code, where a failed step can still be found. Then comes an agent where the model picks its own next step and calls its own tools, where the same input may take a different road and errors compound across steps. In a 2026 talk an engineer at Browserbase ran the numbers. At 99% per step over 100 steps, about 36% survive end to end. That assumes nothing checks between steps, and his fix was fewer model steps and a check after each, not a stronger model. Then look at the tools in its hands. With a tool that can only read, an error is one wrong suggestion. With a tool that can write or send outside, an error is an action that cannot be taken back.

RAG and fine-tuning are not rungs on this ladder. They answer a second question, where the knowledge comes from. RAG (retrieval-augmented generation) looks the material up at call time and hands it to the model. It already contains a model call, so it cannot be dumber than a single-step LLM. Fine-tuning trains annotated data into the model weights. It changes what the model knows, not who decides the next step. Either can be combined with any rung, each at its own cost, and the decision table lists them as its last two rows.

The decision table is this chapter's main kit, six patterns × five criteria, a judgment in every cell and no scores. Scores get averaged. A judgment can only be rebutted (Chapter 7 covered how a weighted average kills elimination).

Where the five criteria come from. Error tolerance carries on from Risk, one of Chapter 7's five questions. Verifiability and data requirements stand on Chapter 9's fitness ladder. Maintainability by the receiving side draws on Chapter 22's handoff. Latency and cost get their own accounting in Chapter 16.

The maintainability column is the one most easily read too lightly inside a company. A team from outside leaves when its term is up, and this column's cost settles in a single payment on the day they go. You do not leave, so the cost spreads by the week into your ordinary days, into extra alerts, extra regression at every model generation change, extra time for every new hire coming up to speed. A cost spread that thin has no due date, so nobody adds it up for you. Before you fill this cell, name the receiving side. If you cannot name one, the receiving side is you.

Read the first four rows top down, and all five cells in a row have to pass. If one cell's judgment does not hold in your step, look at the next row. Stop at the first pattern whose five cells all pass. The last two rows are outside this order. Read them only when the step needs knowledge the model does not carry, and what passes is combined with the rung you stopped at.

| Pattern | Error tolerance | Verifiability | Data requirements | Latency and cost | Maintainability by the receiving side |
|------|-----------|----------|----------|------------|--------------|
| **Rules** | Ways it fails are enumerable, fit for zero-tolerance steps | Reproducible and explainable rule by rule | Fields only need to be interpretable | Milliseconds, near zero | The business line's IT can change it themselves |
| **Structured extraction + rules** | Error is fenced into the extraction step, schema (the fixed field structure the extraction output must satisfy) validation intercepts most of it | Extraction output can be validated and spot-checked | Unstructured source accessible, plus a spot-check sample set | One call per claim, batchable | Rules go to the business side; schema and prompts need a handoff |
| **Single-step LLM** | Wrong on any call, only for steps where a person reviews | Hard; pinning the output format and requiring a reason partly makes up for it | No training data needed, but no eval means no threshold | One hop, controllable | Prompt drift goes unnoticed |
| **Agentic workflow** | Errors compound and amplify across steps; when a tool can write or send outside, the error is an action and cannot be taken back | A flow fixed in code can be located step by step; a path the model picks is hard to locate and hard to reproduce | Every step has to pass fitness and eval on its own | Multiplied by hops, latency unpredictable | Hardest to hand off, debugging often needs the builder himself |
| **RAG** (knowledge source) | Ways it fails are open-ended (missed retrieval, wrong retrieval), needs a human backstop | Verified by checking citations, a rotten corpus rots everything | One genuinely trustworthy corpus | Two hops, retrieval plus generation | What gets maintained is really the corpus, and decay is hidden |
| **Fine-tuning** (knowledge source) | Errors set into the weights, fixing one means retraining | Behavior changes globally, every retrain needs a full regression | Hundreds to thousands of annotations, depending on the task | Training cost paid up front and paid again | The receiving side can hardly take it over at all |

Three rules for using it.

**One, pick per step, not per project.** "Does this project use agents" is a fake question. Inside one system, error tolerance differs wildly from step to step, and the pattern follows the step. In a 2026 talk an engineer from Langfuse described a bank whose model scored about 60% on numerical accuracy. The fix was a calculator tool, with the arithmetic done by deterministic code, not a model swap. In another 2026 talk the lead AI engineer at NatWest said every customer message in their assistant passes a filter and deterministic rules before any model sees it.

**Two, read top down and stop at the first pattern that passes all five criteria.** That is the operational definition of "start with the dumbest thing." The test for "works" is five cells passing, not the most impressive result. A cell passes when its judgment still holds once dropped into your step, and the risk left over has a backstop you can name or a checkpoint. Name neither and the cell does not pass. If rules can solve it, no LLM. If a single step is enough, no agent.

**Three, an upgrade has exactly one legitimate channel, eval data showing that the dumber pattern cannot clear the threshold (Chapter 11).** "It does not feel smart enough" is not a reason to upgrade, and "I want to learn this framework" is even less of one. Start with the dumbest thing, and let the evidence force the upgrade.

## The Complexity You Choose Is Your Own Night Shift

Outside, these three rules are engineering discipline. Inside a company they are also an account in your own name. When a team doing external delivery picks an agentic workflow, the pain is borne by the receiving side from the day of handoff onward. When you pick an agentic workflow, the pain will most likely be borne by you and your team forever, because you cannot leave (Chapter 2's permanent ops). A model generation change means rerunning the regression eval, a framework upgrade means revalidating every step, and when that step fails at two in the morning, the person woken up is you.

Translate "start with the dumbest thing" into a sentence you can say out loud in a meeting. "Every extra notch of complexity we pick is another slice of ops headcount this system takes next year, and that headcount comes out of our team's capacity for new projects." The sentence needs no moral position. It is headcount.

The fifth criterion gets stricter in this situation, not looser. When there is a receiving side, handoff day is a mandatory physical. The five self-sufficiency tests (Chapter 22, the ones mentioned in Chapter 3, which test whether the receiving side can run this system on its own) expose the complexity you picked back then on the spot. When the maintainer is your own team, that physical does not exist, and nobody comes to check whether you can maintain what you wrote yourself. The criterion has to be set by you. Suppose this step is being debugged at midnight three years from now by a colleague who has not been hired yet. Could he possibly handle it alone? No answer, and this cell does not pass, by exactly the same standard as when there is a receiving side.

## At Anchor & Helm: Three Steps, Three Pattern Choices

The queue has two steps where AI intervenes, and the engineers' proposed three-agent chain counts as a third. Take them through the table one at a time.

**Step one, missing-document detection, structured extraction plus rules.** The rules row does not pass in this step. The cell that says "fields only need to be interpretable" does not hold, because emails are free text and have no fields. The first conclusion the decision table produces is an upgrade, from rules to the next row down. The real detail of "waiting for the customer to send documents" lives in the emails (Chapter 9), and this is exactly the job only an LLM can do, understanding a line like "the advance payment receipt will start coming in next Monday." But it is allowed to output only one fixed schema, document type, party to act, promised time, source email number, four fields, and any output outside those fields is rejected.

The rules layer takes the schema and decides how the queue displays and whom to chase. The LLM will still be wrong, but the error is fenced tight inside the extraction step. Schema validation intercepts format errors on the spot, and a weekly spot check of twenty rows watches for semantic errors. In one sentence, put the LLM where its output can be checked.

**Step two, the priority suggestion, rules as the floor and a single-step LLM for the long tail.** Linda's five rules of thumb (Chapter 6) are made explicit as the rules layer, most claims get their suggestion from the rules, and the reason column says outright which rules matched, "report delay + missing photos." The long tail the rules do not reach, signals contradicting each other, a prior claim linkage that looks likely on weak evidence, goes to a single-step LLM, with the output confined to a suggested priority, a reason, and which signals it cited. Either road, every suggestion carries its reason, and the "Human Call" column decides. This arrangement also holds the line Chapter 6 warned about. The rules are made explicit but not hardcoded into if-else that nobody reviews, people keep the decision, and overrides leave a trail. The decision trail is the detector for rule drift.

**Step three, three agents draft, one click sends. Turned down, but let them turn it down themselves.**

At the standup you rule on nothing. You only say, "Interesting design. Block two hours Wednesday afternoon and we will take one table through it. Not judging the design good or bad, filling it in row by row against the criteria. You fill it in."

Wednesday, an empty decision table is drawn on the whiteboard. First row, error tolerance. You ask, "The notice the chase agent drafts, once someone clicks send, who gets it?" "The surveyor, and in some scenarios the customer." You ask next, "If it turns out to be wrong after it is sent, can it be pulled back? And the person clicking send, how does she know the draft is right before she clicks?"

The room goes quiet for a dozen seconds. The older engineer gets there first. Once a notice leaves the company it cannot be recalled, and the ones that go to customers are regulated statements to the outside, the same reason the service chatbot died in the Risk cell in Chapter 7. He writes it into the first row himself. External, cannot be recalled, and the only backstop is the click on send. Whether that click holds, the rows below will tell.

Second row, verifiability. "Three agents passing work between them, one claim comes out with a wrong result. Which step got it wrong? Does the same input still reproduce it?" The logs look beautiful, but those are the logs of three samples that went smoothly. What the logs of a failure path look like, the demo did not answer.

Third row, data requirements. You raise one number and nothing else. "The detection agent and the escalation agent both consume claim status. In last week's reconciliation, 87 of 200 cannot be taken at face value (Chapter 9). Every step of the agent chain acts on face value, so the draft is written from the wrong status. To stop it, the reviewer has to go through the emails and the Excel all over again, and then what did she save? If she does not, clicking send is a formality."

The fourth row never gets filled in. The older engineer puts down his pen. "No need. That backstop in the first row is empty. Dozens of drafts a day, the person clicking send cannot check them all, and that is really letting it act on its own." He pauses. "The maintainability row I will fill in for myself. When the queue breaks at midnight, tracing an agent chain and tracing 'which rule matched wrongly' are two different lives. The two of us are the ones taking over maintenance." The table stops there, and that is allowed. A table may stop at the first cell that does not pass, and the rest need not be filled in. One cell failing puts the design out, and filling in the cells that remain only supplies material for a design already out.

What you add is not consolation. "The design is not wrong. The layer is. The ladder is still that same ladder (Chapter 8). Let the AI's suggestions earn a record of being accepted before you talk about letting it act. On the day we do talk about acting, whether to use agents is for the eval to say."

The scope decision log gains a line, next to Grant's line from Chapter 8. That line governs which layer decision rights stop at. This one governs the implementation. Multi-agent drafting with one-click send, proposed by the two claims-ops IT engineers, reason for refusal, the errors go outside and cannot be recalled, they are hard to locate, and the data does not support it. Revival condition, once the advise layer's acceptance data hits target and the eval shows that rules plus a single step cannot clear the threshold, move up one layer at a time along the decision rights boundary. This week's choice is provisional until the eval of Chapter 11 exists. Wednesday's table needed no eval to turn down the three-agent chain, because the cell it failed, external and unrecallable with an empty backstop, does not depend on accuracy.

Then you point them at the hardest engineering in the whole system, the extraction pipeline. Emails in, schema out, validation, the spot-check tool. "This is the most technically demanding stretch in the system, and it is also what you two will own later. The prompt inside your detection agent, strip off the agent shell around it, and it is version one of the extractor." The two claim it on the spot. The demo was not built for nothing, the enthusiasm was not doused, it only landed somewhere else. This Wednesday afternoon is the starting point of Chapter 15's co-build (building alongside the engineers who will take over).

If the proposer is your manager, or the Group architecture committee, this meeting has to be run a different way. Across a company boundary, "let the evidence speak" is a neutral procedure by nature. Inside a company, the same move can be read as a subordinate using procedure against a superior, and once it is read that way, whichever cell you win counts for nothing. First do one thing that has nothing to do with the design. Take "ruling by the table" to the sponsor (the executive who funds it and makes the call) as a procedure, once, and once is enough. What you want is not his backing for one design. It is his endorsement of the rule, that every step where AI intervenes gets filled in row by row against the same table, that it stops at the first cell that does not pass, and that the rule treats every proposal alike, including the ones you make yourself. With the procedure endorsed, the meeting is not you against him. It is a proposal against a table.

Then hold three things in the meeting. You are not the facilitator. Ask the business-side owner (the person in the business department accountable for this system) or the proposer himself to chair, and you only ask questions, you do not rule. The conclusion goes into the scope decision log, with the reason for refusal and the revival condition, and not a word about whose judgment is faulty. The table stops at the first cell that does not pass, and whichever cell it stopped at is the cell you record, so the conclusion points at that cell's evidence and not at the proposer.

## Failure Modes

**1. Resume-driven architecture.** Somewhere in the selection discussion comes "this project is a good chance to get fluent in the agent framework." An engineer's market value is calibrated by how new his stack is, a project's success or failure settles three months later, and a resume can be updated the same day. The two accounts settle on different cycles, and people rationally settle the faster one first. The newest pattern is worth more than the most suitable pattern, in the labor market, not on the project. Inside a company this account carries on under a different name, whether this project can go into your promotion package, and it still settles faster than the project's success or failure.

And you are not the only one keeping this account. The department's annual report also needs a line that says "we shipped agents," and that pressure runs top down, landing on the line that runs your schedule and your review, which is harder to push back on than one resume.

The defense is procedure, not morals. Every pattern proposal goes through the decision table first, and the criteria do not recognize a resume, nor the wording of an annual report.

**2. The demo's pattern straight into production.** The demo used agents and wowed the room, and once the project is approved "it already runs" carries it forward. Demo and production select on different criteria. A demo is picked for how impressive it is, production for whether it can be backstopped. "It already runs" manufactures the illusion of a sunk cost, and changing pattern looks like going backwards. What this step walks into is exactly the data gap and the ownership gap among Chapter 1's five gaps. A demo's samples are always clean, and a demo's errors are never attributed to anyone. One rule. Build the demo with whatever pattern you like, and any pattern going into production goes through the decision table again.

**3. Putting uncertainty into a step that cannot be wrong.** An LLM-generated amount flows straight into the payout calculation, a generated date straight into a regulatory filing. Probabilistic behavior is invisible on an architecture diagram, where an LLM is only a box and looks the same as a database. Error tolerance is a property of the step, not of the system, and if it is not drawn nobody aligns on it. Once they blur together, the whole system is in fact running to the standard of its loosest step. The defense, mark on the architecture diagram, at every AI intervention point, that step's tolerance and its backstop. For a generated number to enter a deterministic step, there has to be a layer of validation or a person in between.

## Next Monday

1. List the AI intervention points in the system in your hands, mark the current pattern on each step, then ask "why not one notch dumber." For any step where you cannot answer with evidence, drop a notch and try it for a week.
2. Check where every LLM output lands. Is any generated number or fact flowing straight into a step that cannot be wrong (a calculation, a filing, an outbound message)? If so, put a layer of validation or a person in between.
3. Next time somebody proposes an agentic design, do not debate it. Book two hours and have the proposer fill in the decision table in [Template 10](../appendices/template-10-pattern-decision.md) row by row himself.
4. Find where the criterion for "upgrading" is written down in your project. If you cannot produce it, you do not have an eval yet. Go read Chapter 11 first, then talk about upgrading.

**Want an agent to get you started?** In the repo you set up following [Start Here](../index.md), paste this to your coding agent:

```text
In the repo/ directory of the the-last-mile repository, help me with the Chapter 10 Next Monday actions. First, following
templates/pattern-selection/decision-table/prompt-intervention-points.md, list the AI intervention points from the process I
describe, mark each step's current pattern, then for each one ask me "why not one notch dumber." Flag the ones I cannot answer
with evidence. Whether to drop a notch is mine to decide. Then copy decision-table.md to me to fill in row by row. Finally run
python3 templates/pattern-selection/schema-check/check_schema.py and python3 templates/pattern-selection/spot-check/sample_cases.py
with the built-in samples to show what validation and spot-checking look like. If any command errors, stop and show me the output.
Everything I paste is de-identified. If you see what looks like a real name, ID number or phone number, stop and tell me.
```

---

## Chapter Kit

- **Judgment frameworks.** The six-pattern spectrum (four rungs ordered by who decides the next step, rules → structured extraction + rules → single-step LLM → agentic workflow; plus two knowledge sources, RAG and fine-tuning, which combine with any rung); the pattern decision table (six patterns × five criteria, a judgment in every cell and no scores; pick per step, read top down and stop at the first that passes all five, upgrade only on eval)
- **Templates.** [Template 10](../appendices/template-10-pattern-decision.md), the Pattern Decision Table and Anti-pattern List, the full decision table ready to copy, how to use it, anti-pattern warning signals and their corrective actions
- **Key judgments**
  - "Enterprises have no demand for 'occasionally impressive.' They have a hard requirement for 'when it is wrong, it can be caught, attributed, and rolled back.'"
  - "Start with the dumbest thing, and let the evidence force the upgrade. The only legitimate reason to upgrade is eval data showing that the dumber pattern cannot clear the threshold."
  - "A pattern's popularity and its applicability are badly decoupled. The hottest is precisely the one with the narrowest applicability."
  - "Put the LLM where its output can be checked."
