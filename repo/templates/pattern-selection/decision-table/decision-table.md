# Pattern Decision Table (Fillable)

> Companion template from The Last Mile. Modify freely and use at work, no attribution needed.
> Source: Template 10.2/10.3 (companion: Chapter 10). **Fill one of these per AI intervention point, not one per project.** Check each cell against the judgments in the Chapter 10 decision table as you fill this in. A filled example (Anchor & Helm missing-document detection) is at the end of Template 10.3.

## 0. Intervention Point Information

| Item | Fill In |
|----|------|
| Intervention point (one decision or transformation, not a feature module) | ____ |
| System / workflow it belongs to | ____ |
| Filled in by / date | ____ |

## 1. Three Preconditions (10.3: write these three first, then look at the table)

| Item | Conclusion | Basis |
|----|------|------|
| Error tolerance (how many mistakes are allowed? who sees a mistake, how fast, can it be undone?) | ____ | Carries over the Risk question from Chapter 7's five questions |
| Where the data this step consumes actually sits on the fitness ladder | ____ | Cites the Chapter 9 scorecard's conclusion |
| Decision rights boundary layer (sense / advise / act / decide) | ____ | Chapter 8; act and above default to zero tolerance |

## 2. Decision Table (Six Patterns × Five Criteria)

Fill each cell with ✓ or ✗ plus a one-sentence basis. **Go column by column in the 10.1 order, left to right. The first four columns are the ladder, and you stop at the first pattern that clears all five cells.** "Works" means all five cells clear, not the most impressive result. The last two columns are knowledge sources. Fill them only when the step needs knowledge the model does not carry, and they combine with any of the first four.

| Criterion ↓ / Pattern → | Rules | Structured Extraction + Rules | Single-Step LLM | Agentic Workflow | RAG (knowledge source) | Fine-Tuning (knowledge source) |
|---|---|---|---|---|---|---|
| Error Tolerance | | | | | | |
| Verifiability | | | | | | |
| Data Requirements | | | | | | |
| Latency and Cost | | | | | | |
| Maintainability by the Receiving Side | | | | | | |

## 3. Conclusion

| Item | Fill In |
|----|------|
| Selected pattern (the first one that clears all five cells) | ____ |
| Eliminated patterns and each one's first failing criterion | ____ |
| Rejected higher-tier proposals (the proposer fills this in themselves; goes into the Template 8 scope decision log, standard revival-condition wording: "the eval shows the current pattern fails the threshold") | ____ |
| Selection preconditions (refill when any precondition changes: the data's fitness level rises, the eval goes live, the decision rights boundary moves up) | ____ |
