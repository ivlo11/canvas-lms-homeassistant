# Tasks

Branch `ci/git-hooks` from `main` once PR 3 (`ci/github-actions`) is merged. Commit only to that branch, and push or open a PR only when asked.

## 1. Shared check script

- [x] 1.1 Add `scripts/checks` with `--staged` and `--all` (D2): map staged paths to checks, run them in order, stop at the first failure and name the failed command; verify `--all` passes on a clean `main`
- [x] 1.2 Read the OpenSpec CLI version from `ci.yml` and use the local `openspec` when it matches, `npx` with the pin otherwise (D4); verify a mismatched local version falls back to `npx`, and that a reworded CI step makes the script fail and name `ci.yml`
- [x] 1.3 Fail with the setup command when `uv`, `npm` or `frontend/node_modules` is missing, and skip actionlint when there are no workflow files (D5); verify each by temporarily hiding the tool or folder

## 2. Hooks

- [x] 2.1 Add `.githooks/pre-commit` (calls `scripts/checks --staged`) and `.githooks/pre-push` (calls `scripts/checks --all`), both executable; verify with `git config core.hooksPath .githooks`
- [x] 2.2 Verify path selection on scratch commits: a docs-only commit runs nothing; a Python lint error, a workflow error, a stale card bundle and an invalid spec each block their commit and name the failing check
- [x] 2.3 Verify a failing `pytest` blocks a push, and that `--no-verify` skips both hooks
- [x] 2.4 Time a commit touching every path and a push, and record both in `docs/ci-cd.md`

## 3. Docs

- [x] 3.1 Add a "Git hooks" section to `docs/ci-cd.md`: how to turn them on and off, what each hook runs, the working-tree caveat (D3), and that end-to-end, hassfest and HACS run only in CI
- [x] 3.2 Point the README's development section to it, with the one-line `git config core.hooksPath .githooks`
- [x] 3.3 Run `openspec validate --all --strict`, `uv run ruff check .` and the card checks; verify all pass

## Workflow follow-up

- Commit on `ci/git-hooks` and open a PR into `main` when asked.
- Archive the change after the PR merges.
