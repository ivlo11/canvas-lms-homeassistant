# Proposal

## Why

The integration's checks run only in CI, so a commit with a lint error, a stale card bundle, an invalid spec or a broken workflow is caught only after it's pushed, by a failed pull request. Nothing runs before a commit or a push. Most of these checks take about a second each, so they can run locally on every commit, and the slower Python tests can run before a push.

## What Changes

- Tracked git hooks in `.githooks/`, turned on once per clone with `git config core.hooksPath .githooks`.
- A **pre-commit** hook that runs only the checks for the paths a commit touches:
  - Python files or `pyproject.toml`: `ruff check` and `ruff format --check`
  - workflow files: `actionlint`
  - `frontend/`: the card's typecheck, tests and bundle freshness check
  - `openspec/`: `openspec validate --all --strict`
- A **pre-push** hook that runs all of those plus `pytest`, the CI checks that need no Docker.
- The end-to-end tests, hassfest and HACS validation stay in CI only: they need Docker and take minutes.
- `git commit --no-verify` and `git push --no-verify` skip the hooks when needed.
- `docs/ci-cd.md` and the README's development section explain how to turn the hooks on, what each runs, and how to skip them.

## Capabilities

### New Capabilities

None. The hooks are developer tooling and change no behavior of the integration, so the change sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- New: `.githooks/pre-commit`, `.githooks/pre-push`, and a shared script they call.
- Docs: `docs/ci-cd.md` and the README.
- No new dependencies. The hooks use tools the project already installs: uv's dev group (`ruff`, `pytest`, `actionlint-py`), the card's npm packages, and the OpenSpec CLI.
- Depends on the CI pull request (`ci/github-actions`, PR 3), which adds `actionlint-py` and `docs/ci-cd.md`.
