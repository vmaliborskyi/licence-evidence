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

## D6 · 2026-12-18 · Where the code lives and when it is published

**Lead:** the code lives in his own git all the time; GitHub gets it once a
week, "the same as for the other grant: Friday, 16:00 — and we have power
cuts, so that has to be taken into account."

**Done:** the working repository is mirrored to the lead's Forgejo
(git.life-on.com.ua/vitalii/licence-evidence) by a safety push that runs in
the evening, in the morning and after a reboot, so a power cut does not lose
a day. Every Friday around 16:00 the week's commits are published to GitHub
as a fast-forward; if a power cut prevents it, Saturday or Sunday is used.
The publication step refuses to publish details of any vulnerability that
is not yet fixed or disclosed with the maintainers.

## D7 · 2026-12-18 · Even pace over six months

**Lead:** "We should more or less keep to the schedule: we could do the
whole grant in a week, but we are paid for seven months [six for this
project] — take that into account." He approved the plan with its dates.

**Done:** `docs/PLAN.md` — dated milestones and milestone 1 by week.

## D8 · 2026-12-18 · Full pace from now, both grants

**Lead:** "It is right to run both at full pace now; there is no point in
waiting for the NLnet decision. We are working on our own product anyway, we
are not putting anything off — and if there is a chance to get some extra
money for it, that is great. So we start now at full pace, in the mode the
grant provides for; the hours are worked from now on."

**Done:** both NLnet projects (licence-evidence, CodeSupply 2027-01-202, and
ownkey-backup, Restack 2027-01-203) follow their approved plans at the
planned rate of about 25 hours a week each from 2026-12-18, without waiting
for the selection results. The plans and dates stay as approved; the work
log records the real hours.

---

Further decisions are added as the work goes.
