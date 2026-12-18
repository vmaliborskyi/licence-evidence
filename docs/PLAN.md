# Work plan — NLnet CodeSupply, licence-evidence

Proposal 2027-01-202, submitted 2026-12-17. Seven milestones, 650 hours,
about 25 hours a week over six months. Dates approved by the project lead on
2026-12-18 (decision D7). The plan keeps an even pace on purpose: each
milestone gets the time it was budgeted for, so analysis, review and testing
are not squeezed.

| # | Milestone | Hours | Weeks | Planned dates |
|---|---|---|---|---|
| 1 | Data model and result specification; reference set of packages | 90 | 3.5 | 2026-12-17 – 2027-01-10 |
| 2 | Registry data for a specific npm or PyPI version: declared licence, package archive with hash, licence files | 120 | 5 | 2027-01-11 – 2027-02-14 |
| 3 | Licence recognition against the SPDX License List (with existing open tools), normalisation, verdict with explanation | 130 | 5 | 2027-02-15 – 2027-03-21 |
| 4 | Primary sources and evidence (tag or commit, SWHID, rights-holder contact); results as open data (CC0) and an API | 100 | 4 | 2027-03-22 – 2027-04-18 |
| 5 | Integration into DryRights (English and Ukrainian) and a command-line tool for developers and CI | 110 | 4.5 | 2027-04-19 – 2027-05-23 |
| 6 | Cross-checking with ClearlyDefined and deps.dev; mismatches offered as curations; documentation | 60 | 2.5 | 2027-05-24 – 2027-06-06 |
| 7 | Verification on the reference set, release, report | 40 | 1.5 | 2027-06-07 – 2027-06-17 |
| | **Total** | **650** | **26** | |

## Milestone 1 by week

| Week | Dates | Work |
|---|---|---|
| 1 | 2026-12-17 – 12-21 | Proposal submitted; working repository, decision log and work log; this plan. |
| 2 | 2026-12-22 – 12-28 | Inventory of what DryRights already has (licence data of the encyclopedia, the licence package); survey of tools (ScanCode toolkit, license-expression, SPDX License List — versions, licences, maintenance); first draft of the data model. |
| 3 | 2026-12-29 – 2027-01-04 | Result specification: SPDX expression, the four verdicts (match, mismatch, unconfirmed, unclear), evidence with links; JSON Schema. |
| 4 | 2027-01-05 – 01-10 | Reference set of packages (several for each verdict, npm and PyPI, pinned versions with hashes); `docs/MILESTONE-1.md`. |

Later milestones get the same week-by-week breakdown when they start.

## How progress is shown

- `docs/WORKLOG.md` — what was done each day and where the evidence is;
  hours are entered by the project lead.
- `docs/DECISIONS.md` — the lead's instructions and decisions.
- Weekly publication to GitHub on Fridays around 16:00 (Saturday or Sunday
  if a power cut moves it); every commit keeps its real date.
- Each milestone ends with a short report (`docs/MILESTONE-N.md`): what was
  delivered, how to check it, and the evidence.
