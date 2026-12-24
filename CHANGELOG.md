# Changelog

This file documents every notable project change.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
One deviation applies. A version heading parenthesizes the release date.
The format uses `## [1.2.3] (2026-01-01)` instead of a spaced hyphen.
The house style bans that hyphen. `scripts/check_ascii.py` enforces the ban on
this file.
All dates are UTC.
Each date has one entry. Every change still advances the version. A same-day
change renames that day's heading to the new version and merges its items
into the entry. Dates never decrease. Ask the active human when a date is in
doubt.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] (2026-12-24)

### Fixed
- Correct the known limits in `docs/template-drift.md`. The record names
  the `actions/checkout` failure on SHA-256 repositories. The record drops
  three scripts that pass here and one claim about source issues.

### Added
- Adopt the `abuzucom/agents` policy template at release `v2.81.1`, commit
  `322dc78fc36e84cd22af3403ca03009d88ad30d3`. The adoption takes `AGENTS.md`,
  the synchronized tool copies, the supporting policy under
  `docs/agent-policy/`, the skills, the client hook settings, and every gate
  under `hooks/`. It also takes the checkers under `scripts/`, the suite
  under `tests/`, and the template workflows.
- Add the `abuzucom/agents-personas` review callers at release `v1.6.2`,
  commit `9d9b9e719975ee42e0add010fb51ac068f5eeda8`. foucault, euler, and
  Freeman review each pull request after the Convention Sync Check. adorno,
  generay, and havel review under a scan label.
- Add `docs/project-orientation.md` with the repository facts.
- Add `docs/template-drift.md` with the adoption record.
- Add `CONTRIBUTING.md` with the install, test, and lint commands.
- Describe the project and the adopted tooling in `README.md`.
