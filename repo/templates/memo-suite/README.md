> Companion template from The Last Mile. Modify freely and use at work, no attribution needed.

# templates/memo-suite

- Corresponding template: Template 19 (Three-Memo Set, with ADR; Chapters 13, 19) ([full appendix](../../../docs/appendices/template-19-memo-suite.md))
- One-sentence purpose: hand the structural grunt work of the kickoff / decision / impact memos to a tool, the outline to a prompt, the short notice and send timing to scripts, and leave the conclusion in one sentence to a person, always.

| File | What it is | How to use |
|------|--------|--------|
| `prompt-memo-scaffold.md` | Three-memo outline scaffold prompt (the conclusion in one sentence is forced blank) | Hand the whole thing, together with your phase data, to whatever model you use |
| `runchart_signal.py` | Run chart short notice script: detects "N points on one side," prints a one-line "point N" short notice | `python3 runchart_signal.py [csv] [--baseline N] [--run N]` |
| `remind_milestones.py` | Send-timing reminder: works back from "48 hours before the meeting" to the delivery deadline | `python3 remind_milestones.py [csv] [--today YYYY-MM-DD]` |
| `sample/runchart.csv` | §2.2 format sample data (sample data comes from the book's Anchor & Helm case: first-touch handling time, weekly points) | Default input for both scripts |
| `sample/milestones.csv` | Sample milestone calendar (date,meeting,memo) | Default input for `remind_milestones.py` |

Note: kickoff's formal timing is "Monday of the week the phase starts" (19.4). It usually has no meeting, so put the Wednesday of the start week in the calendar and the delivery deadline lands on Monday. The two sample rows match Anchor & Helm's week 18 impact memo and week 19 kickoff; add a decision row in the same format, with the date of the meeting where it gets called. The sample CSVs are pure data files, with no license line added, to keep the §2.2 format clean.

**Reference output (built-in samples, for checking).** `remind_milestones.py` prints an impact delivery deadline of 2026-07-20 (Monday of week 18) and a kickoff delivery deadline of 2026-07-27 (Monday of week 19). `runchart_signal.py` prints "Point 16 (Week 18): the latest 8 consecutive points sit below the baseline median 150.5". The script's "point N" counts from the first CSV row, including the 8 baseline points; the chapter's "sixth point" counts from after the baseline. To reproduce the chapter's week 16 short notice, cut the CSV at "Week 16" and run again: it prints "Point 14 (Week 16): the latest 6 consecutive points". Cut at week 15 and there are only 5, so no notice. For real use, pass today's date to `remind_milestones.py` with `--today`.
