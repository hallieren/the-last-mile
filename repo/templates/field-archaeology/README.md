# field-archaeology

Corresponding template: Template 6, Field Archaeology Kit (companion: Chapter 6) ([full appendix](../../../docs/appendices/template-06-field-archaeology.md)).
Purpose: a fillable structured template for the friction log, plus an AI prompt that organizes spoken notes or scratch notes into a structured log.

| File | What it is | How to use |
|------|--------|--------|
| `friction-log.md` | The Template 6.2 fillable friction log (with the four follow-up choices and recording rules) | Print it out for shadowing and jot notes on the spot; fill it in completely within 24 hours |
| `prompt-organize.md` | AI organizing prompt, the three steps transcribe → structure → cluster | Send it along with your transcript to any model |

## What a Good Run Looks Like (Anchor & Helm sample, for comparison)

Sample notes (example taken from the book's Anchor & Helm case, de-identified):

> 08:35, after scanning new claims in the core system, she enters the new claims into the shared-drive Excel and sorts today's order by color. 09:05, the system shows missing documents; they reached the mailbox last week and nobody attached them. She downloads them, attaches them, and turns the row from yellow to green. 09:20, photos missing; she phones the surveyor she knows directly, and for the one she does not know she sends a chase email cc'ing the supervisor and adds 1 to the "Chases" column. 11:20, she flags a claim red in under ten seconds, "you see enough of them and you know."

- Feed it to `prompt-organize.md` together with the official five steps from Chapter 6. Step 2 should give 4 lines, with follow-ups reconcile, reconcile, into the flowchart, probe, matching the filled example in Template 6.2. Line 1 may also be judged "into the flowchart." The Excel carries the function of the formal system, so pick reconcile. The Step 3 probe list holds only line 4.
- If the output contains anything not in the notes (for example, explaining why she flagged it red), it has overstepped. Send it back and rerun.
- Completion standard: every line has a follow-up; every probe entry has either a rule sentence you wrote or a question to ask the person on your return visit; the organized notes are printed for the person to circle mistakes within 48 hours.
