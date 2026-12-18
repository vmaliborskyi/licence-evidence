# Decision log — licence-evidence

How the work is run: Vitaliy Maliborskiy (project lead) sets direction and
makes the decisions. Implementation, research and drafting are done with AI
assistance (Claude, Anthropic), as disclosed in the NLnet proposal
(2027-01-202, CodeSupply). The lead's instructions are given in Ukrainian;
they are recorded here in English, close to his words, so the reasoning
behind the work stays visible.

Each entry: the instruction or question, what was decided, and where it
shows in the repository.

---

## D1 · 2026-12-17 · npm and PyPI first

**Lead:** npm and PyPI are the first ecosystems; Maven, crates and Dart pub
come later.

**Done:** milestones 2–7 are scoped to npm and PyPI (README, proposal).

## D2 · 2026-12-17 · Python as the implementation language

**Lead:** asked Claude to choose the language and record the reasons.

**Done:** Python. Reasons: the DryRights licence encyclopedia
(dryrights.com) is already Python/FastAPI, so the module plugs in directly;
the most mature open licence-detection tools (ScanCode toolkit,
license-expression) are Python; PyPI is one of the two first ecosystems; the
command-line tool installs with pipx. The TypeScript content service of
DryRights will call the module through its API.

## D3 · 2026-12-17 · Licences

**Lead:** asked Claude to choose and record the reasons.

**Done:** code and command-line tool Apache-2.0; result data CC0-1.0;
documentation and specification CC-BY-4.0. Reasons: CodeSupply wants open
metadata and tools to be used as widely as possible (CI pipelines, other
FOSS tools, companies); a copyleft licence would discourage embedding in
other pipelines; Apache-2.0 carries an explicit patent licence and is
compatible with the AGPL code of DryRights and with ScanCode.

## D4 · 2026-12-17 · Name and spelling

**Lead:** title "Declared vs. shipped: verifiable licence evidence for npm
and PyPI packages"; British spelling (licence).

## D5 · 2026-12-17 · Show the state honestly

**Lead:** DryRights is in active daily development; this module is a new
stage of that work. Each milestone report comes with a snapshot of the state
(release, tests, demo) that shows what was promised. An intermediate state of
the site or a red CI run is not hidden: the open process explains it.

---

Further decisions are added as the work goes.
