# licence-evidence

**Declared vs. shipped: verifiable licence evidence for npm and PyPI packages**

A package registry says a package is "MIT". Is that what the files inside this exact version say?

`licence-evidence` takes one package version from npm or PyPI and compares:

- the licence **declared** in the registry, and
- the licence files **actually shipped** in that version (LICENSE, COPYING, NOTICE).

The result is a plain verdict — **match**, **mismatch**, **unconfirmed** or **unclear** — with a link to every primary source: the registry entry, the package archive and its hash, the tag or commit in the source repository and, where available, the Software Heritage identifier (SWHID).

It shows evidence and uncertainty. It does not give legal advice.

## Status

Milestone 1 (data model and result specification) started on 2026-12-17, the day the proposal was submitted. The work happens in this repository, in the open: the plan with dates is in [docs/PLAN.md](docs/PLAN.md), the project lead's decisions in [docs/DECISIONS.md](docs/DECISIONS.md), and the daily work in [docs/WORKLOG.md](docs/WORKLOG.md).

## Planned milestones

1. Data model and result specification (SPDX expressions, verdicts, evidence).
2. Fetching registry data and archives for a specific npm or PyPI version.
3. Licence recognition against the SPDX License List (using ScanCode) and the verdict.
4. Primary sources and evidence; results as open data (CC0) and an API.
5. Integration into [DryRights](https://dryrights.com) (English and Ukrainian) and a command-line tool for developers and CI.
6. Cross-checking with ClearlyDefined and deps.dev; mismatches offered back as curations.
7. Verification on a fixed reference set of packages and release.

## Licences

- Code: Apache-2.0
- Result data: CC0-1.0
- Documentation and specification: CC-BY-4.0

## Part of DryRights

DryRights is an encyclopedia of software licences: full texts, authors and stewards, versions, and links to primary sources.

## Contact

Vitaliy Maliborskiy · Quiet Apps · vitaliy@quietapps.app
