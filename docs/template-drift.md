# Template drift

This file records how `abuzucom/C6JJY` differs from the `abuzucom/agents`
template. The template `DRIFT.md` holds the drift policy.

## Adopted at

The adoption mirrors template release `v2.81.1` at commit
`322dc78fc36e84cd22af3403ca03009d88ad30d3`. The review callers pin
`abuzucom/agents-personas` release `v1.6.2` at commit
`9d9b9e719975ee42e0add010fb51ac068f5eeda8`.

All 125 shared gate files matched the template `shared-files.json` before the
copy.

## Taken

- `AGENTS.md`, `docs/agent-policy/`, and all eight synchronized copies.
  `scripts/sync.py` generated the copies.
- Every skill under `skills/`, `.claude/skills/`, and `.agents/skills/`.
- Every file under `hooks/`.
- Every file under `scripts/` except `scripts/release.py`.
- Every file under `tests/` except the twelve `tests/test_release_*.py`
  suites.
- `.claude/settings.json`, `.codex/config.toml`, `.codex/hooks.json`,
  `.gemini/settings.json`, and `.agents/hooks.json`.
- `broker/pi_broker.py`, `tools/hook-trace/sitecustomize.py`,
  `hook-coverage-baseline.json`, and `shared-files.json`.
- `.gitattributes`, `.editorconfig`, `.claudeignore`,
  `.pre-commit-config.yaml`, `requirements-checkers.txt`,
  `.local-path-allowlist`, and `.compliance-tree-exemptions.json`.
- Every workflow under `.github/workflows/` except `release.yml`.
- `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE.md`,
  `plan/HANDOFF.md.example`, `SECURITY.md.example`, and
  `CONTRIBUTING.md.example`.
- `docs/enforcement-matrix.md`, `docs/gate-internals.md`,
  `docs/gate-threat-model.md`, `docs/pr-security-review.md`, and
  `docs/codeql-triage.md` as exact copies.
- The `Makefile` with an adapted prose file list.

## Declined

- `DRIFT.md`, `adopters/`, `policy-digests.json`, and
  `docs/agent-policy/source-orientation.md`. Each belongs to the template
  repository.
- `scripts/release.py`, `.github/workflows/release.yml`, and the
  `tests/test_release_*.py` suites. The template keeps its own publishing
  tooling.
- `.github/FUNDING.yml`.
- The AgentLint step in `sync-check.yml`. The step runs a third-party
  action.
- The template `README.md`, `CHANGELOG.md`, `LICENSE`, and `SECURITY.md` as
  exact copies. This repository keeps its own files.

## Current drift

- `docs/project-orientation.md` holds this repository's facts.
- `hooks/workflow-scripts.local.txt` holds no entry. The template entries
  name `scripts/release.py`.
- The `Makefile`, the `sync-check.yml` prose lists, and `TARGET_FILES` in
  `scripts/check_agent_prose_gate.py` name this repository's prose files.
- `.gitignore` keeps this repository's entries. The session zone and gate
  staging entries follow.
- `hook-coverage-baseline.json` is the template file, copied without
  regeneration. The adopting session ran as root. The baseline writer
  refuses a root run.
- `.claudeignore` is the template file. No firmware path exists yet.

## Known limits

This repository stores SHA-256 object IDs with 64 characters. Parts of the
template and the review engine accept 40 characters only. These checks fail
here until the sources accept 64 characters:

- Every workflow job fails in `actions/checkout` at the pinned commit
  `11d5960a326750d5838078e36cf38b85af677262`. The action creates a SHA-1
  repository. Git then refuses the SHA-256 remote. No later step runs.
- `scripts/check_test_first.py` rejects a 64-character revision. The
  test-first step in `sync-check.yml` fails.
- `gate-integrity.yml`, `policy-size-report.yml`, `quality-review-pr.yml`,
  and `security-review-pr.yml` reject a 64-character head ID.
- A local run of `scripts/check_compliance_tree.py` failed with a
  64-character tree ID. No test has confirmed the cause.
- The `abuzucom/agents-personas` engine rejects a 64-character base or head
  ID. No persona review completes.

The template files stay byte-identical. The fixes belong in the source
repositories. This repository keeps SHA-256 object IDs.

## Open setup

- `SECURITY.md` is absent. `SECURITY.md.example` needs supported versions
  and response targets from a maintainer.
- The review callers need the `OLLAMA_API_KEY` repository secret.
- Branch protection and required checks live in repository settings.
- The first adoption pull request needs a maintainer approval for the gate
  integrity job.
