# cobuild

- **Corresponding template**: Template 15 (Co-build Agreement and Knowledge Transfer Cadence) ([full appendix](../../../docs/appendices/template-15-cobuild.md))
- **One-sentence purpose**: Turn Clause One (code ownership), Clause Two (backward staffing), and Clause Three (the three explain-it questions) of the co-build agreement into three configs and templates you can drop straight into a repo.
- **File list**:

| File | What it is | How to use |
|------|--------|--------|
| `ownership-checklist.md` | Code-ownership-to-the-receiving-side checklist + the module backward staffing table (with performance accountability, gatekeeper, and handoff condition) | Fill in when signing the agreement; fill "who maintains it after handoff" first, then work backward to "who leads the writing" |
| `collaborator-access.yaml` | Sample cross-org collaborator access config (platform-neutral, comments give a mapping for each platform) | Implement item by item against whatever platform you use; your team members exit after handoff |
| `pull-request-template.md` | PR template: the three explain-it questions column + what a person verified, whether a test or golden case came with the change, and the explainer signature | Drop into your platform's PR template slot; the gatekeeper checks all three questions before merging |

## Reference Output (What the Chapter 15 Agent Prompt Returns)

Sample data, made up using Anchor & Helm's module names, not what happened at Anchor & Helm. Four weeks of commits, grouped by which team each committer belongs to.

| Module | Current CODEOWNERS | Maintains it after handoff | Leads the writing now (last four weeks) | Columns agree? |
|------|----------------|-------------|------------------------|-----------|
| Extraction pipeline | Digital Center | Claims-ops IT | Digital Center 5, Claims-ops IT 1 | No, reassign lead writer this week |
| Queue core | Digital Center | Claims-ops IT (longer term) | Digital Center 4 | No, pair and write the handoff condition |
| Merged view | Digital Center | Claims-ops IT | Digital Center 3, Claims-ops IT 1 | No, hand over lead-writer rights before handoff |
| Rules and de-identification as configuration | Claims-ops IT | Claims-ops IT | Claims-ops IT 2 | Yes |

Completion standard: every module row has a verdict. Each row that disagrees has a convergence plan in the last column of section 2 of `ownership-checklist.md`. The PR template has the three explain-it questions and the "what a person verified" fields.
