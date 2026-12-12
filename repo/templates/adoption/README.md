> Companion template from The Last Mile. Modify freely and use at work, no attribution needed.

# templates/adoption

- Corresponding template: Template 21 (Adoption Plan, Super-user Agreement, Operating Cadence Sheet, Chapter 21) ([full appendix](../../../docs/appendices/template-21-adoption-plan.md))
- One-sentence purpose: turn adoption from a feeling into a number, with a weekly report query for daily active use and usage depth by group, plus a one-page auto-draft you can bring straight into the retro.

| File | What it is | How to use |
|------|--------|--------|
| `weekly-usage.sql` | Weekly report query for daily active use plus usage depth (override rate / reason code fill rate / other share) by group, SQLite dialect | Run against the §2.1 decision trail database; swap the roster CTE for your own org roster table |
| `retro_onepager.py` | Retro one-pager script: reason code distribution plus the aging top rows (pending suggestion age), printed as Markdown | `python3 retro_onepager.py [--decisions f] [--suggestions f] [--today YYYY-MM-DD]` |
| `sample/decisions.csv` | Sample CSV export of the decisions table (column names word for word from §2.1; sample data comes from the book's Anchor & Helm case) | Default script input; can also be imported into SQLite to check the SQL |
| `sample/suggestions.csv` | Sample CSV export of the suggestions table (column names word for word from §2.1) | Same as above |

Convention: daily active = the share of a group's rostered users who have a decisions row that day. Reason code values follow the enum in `../action-queue/reason-codes.json` (Anchor & Helm version). Of the three depth metrics, the reason code fill rate and the other share are the detectors for failure mode 2, "going-through-the-motions compliance." The sample CSVs are pure data files, with no license line added, to keep the §2.1 column format clean.

## Check It on the Sample (about 2 minutes)

From this directory:

```bash
python3 retro_onepager.py
sqlite3 :memory: ".mode csv" ".import sample/decisions.csv decisions" ".import sample/suggestions.csv suggestions" \
  ".headers on" ".mode column" ".read weekly-usage.sql"
```

Reference result: the one-pager opens with "13 decisions, 5 overrides (override rate 38%)", and the oldest pending row is s014 at 11 days. The SQL returns 16 rows. The `weekly_depth 2026-W26 Group 2` row reads v1/v2/v3 = 0.25 / 1.0 / 1.0, meaning its only override was coded other, and that is the cell to ask about. With your own data, empty CSV cells import as empty strings, and the SQL already treats them that way. A day when nobody in a group used the system shows up as a missing row in the daily active report, not as 0, so fill those days in as 0 before reading the curve.
