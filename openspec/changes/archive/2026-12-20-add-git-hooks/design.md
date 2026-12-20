# Design

## Context

CI (`.github/workflows/ci.yml`, from PR 3) runs every check. There is no hook framework and no root `package.json`; Python tools come from uv's dev group and the card's tools from `frontend/package.json`. Measured locally on the current tree:

| Check | Time |
|---|---|
| `uv run ruff check .` and `ruff format --check .` | under 0.5 s |
| `uv run actionlint` | under 0.5 s |
| `npm run typecheck`, `npm test`, `npm run check:bundle` in `frontend/` | about 2 s together |
| `openspec validate --all --strict` | under 0.5 s |
| `uv run pytest` | about 13 s |
| end-to-end, hassfest, HACS | minutes, and they need Docker |

## Goals / Non-Goals

**Goals:**
- Commits stay fast: a commit that touches only docs runs nothing, and one that touches everything runs in a few seconds.
- The hooks run the same commands as CI, so a local pass predicts a CI pass for those jobs.
- No new dependency.

**Non-Goals:**
- Running the end-to-end tests, hassfest or HACS locally.
- Changing CI. It keeps its own steps; making CI call the shared script can come later.
- Enforcing hooks: they're opt-in per clone, and CI stays the gate.

## Decisions

### D1. Plain hook scripts in `.githooks/`, turned on with `core.hooksPath`

`.githooks/pre-commit` and `.githooks/pre-push` are short shell scripts, tracked in the repo. Each clone turns them on once with `git config core.hooksPath .githooks`.

- *Alternative: the pre-commit framework.* It would be one more dev dependency and a YAML config, and it runs each tool in its own environment unless every hook is a `local` hook calling `uv run`. Its main advantage, stashing unstaged changes so only the staged version is checked, isn't needed for checks this small (see D3).
- *Alternative: lefthook.* A separate binary to install, outside uv and npm.
- *Alternative: husky.* Needs a root `package.json`; the repo's npm projects are `frontend/` and `e2e/`.

### D2. One shared script picks the checks

`scripts/checks` takes `--staged`, which runs only the checks for the staged paths, or `--all`, which runs everything plus `pytest`. The pre-commit hook calls `scripts/checks --staged`, and the pre-push hook calls `scripts/checks --all`. You can also run the script by hand before committing.

Each staged path selects its checks:

| Paths | Checks |
|---|---|
| `*.py`, `pyproject.toml` | `uv run ruff check .`, `uv run ruff format --check .` |
| `.github/workflows/*` | `uv run actionlint` |
| `frontend/**`, `custom_components/canvas_lms_edu/frontend/*` (the built bundle) | `npm run typecheck`, `npm test`, `npm run check:bundle` in `frontend/` |
| `openspec/**` | `openspec validate --all --strict --no-interactive` |

Checks run in that order and stop at the first failure. The failure output names the command so it can be rerun.

### D3. Check the working tree, not the staged snapshot

The script runs each check on the files as they are in the working tree. With a partly staged file, a commit could pass on changes that aren't in it, or fail on changes that aren't. The checks are quick to rerun, and CI checks what's actually committed, so this is accepted rather than stashing unstaged changes, which can lose work if a hook is interrupted.

### D4. The OpenSpec CLI matches CI's pin

CI runs `npx --yes @fission-ai/openspec@<version>`. The script reads that version from `ci.yml` and uses the local `openspec` when its version matches, or `npx` with the pinned version otherwise. Validation then never differs between local runs and CI because of the CLI version.

### D5. Missing tools fail with the fix

If `uv`, `npm` or the card's `node_modules` are missing, the script fails and prints the setup command (`uv sync`, or `npm ci` in `frontend/`), rather than skipping the check. A clone with no workflow files skips actionlint, which otherwise exits 3 when it finds none.

## Risks / Trade-offs

- [Hooks are opt-in, so a clone without them gets no checks] → The README's development section and `docs/ci-cd.md` give the one-line command, and CI still checks every pull request.
- [Partly staged files can pass locally and fail in CI (D3)] → CI catches it, and the docs say so.
- [The `ci.yml` parsing in D4 breaks if the OpenSpec step is reworded] → The script fails with a message naming `ci.yml` rather than validating with an unpinned CLI.
- [`pytest` makes each push about 13 s longer] → `git push --no-verify` skips it when needed.

## Migration Plan

Nothing to migrate. To turn the hooks off, run `git config --unset core.hooksPath`.

The change builds on PR 3, which adds `actionlint-py` and `docs/ci-cd.md`. Branch from `main` once PR 3 is merged.
