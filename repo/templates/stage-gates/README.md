# stage-gates

- Corresponding template: Template 14, Stage Gate Checklist and Pilot Kill Criteria (companion: Chapter 14) ([full appendix](../../../docs/appendices/template-14-stage-gates.md))
- Purpose: auto-check Template 14.2 Gate one (eval over the line) before the escalation decision meeting, and track kill-criteria red lines weekly during the pilot
- File list:

| File | What it is | How to use |
|------|--------|--------|
| `gate_check.py` | Eval-over-the-line auto-check script | Reads the §2.4 replay report plus threshold JSON, outputs a per-item ✓/✗ checklist for 14.2 Gate one plus an overall verdict; exit code 1 if not cleared |
| `kill-criteria-weekly-report.md` | Kill criteria weekly report template | Copy one at each Friday review and check the 14.3 entry table row by row; row 1 is prefilled from the Anchor & Helm sample |
| `sample/replay.csv` | Replay report sample (Sample data comes from the book's Anchor & Helm case) | Same format as `../eval-spec/`'s output (CONVENTIONS §2.4) |
| `sample/thresholds.json` | Threshold table sample | `{"unsafe": 0, "concern": 0.10, "useless": 0.20}` |

Interface note: `gate_check.py`'s input is in the exact same format as `../eval-spec/threshold_report.py` (CONVENTIONS §2.4): eval-spec produces the report, stage-gates makes the escalation ruling. Three Gate one items (flat trend, matching version, readings from the held-out part) cannot be judged from a single replay, so the script lists them as pending manual confirmation. Gate two (willingness to use it daily) and Gate three (owner in place) are decided at the meeting, per Template 14.2, and are not automated.

Reference output: run with no arguments on the built-in sample and you should see three ✓ items (unsafe 0/10, concern 10%, useless 10%), three pending manual items, and exit code 0. To check whether a one-sentence kill criterion can be ruled on, compare it with these two. Passes, "unsafe errors reach 2 or more in a single week, the pilot pauses and goes back for rework." Sent back, "evaluate whether to continue if results are unsatisfactory," which has no number and no observable event.
