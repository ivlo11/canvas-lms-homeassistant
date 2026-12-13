# Tasks

Branch `chore/update-canvas-client` from `main`. Commit only to that branch, and push or open a PR only when asked.

## 1. Pin

- [x] 1.1 Set the client to `a0f096a70333b003a4feb0adc9e51ed5ec1ddda8` in `pyproject.toml` and the manifest, and run `uv lock` and `uv sync`; verify `tests/test_manifest.py` passes and `uv.lock` names the new commit
- [x] 1.2 Run the whole suite; if anything fails because the client changed, edit the integration to the new name or signature with no shim (D1), and verify the suite passes

## 2. Tests for the added values

- [x] 2.1 Through fake Canvas with raw payloads (D2), add refresh tests for a Not graded assignment the student hasn't turned in (collected) and a turned-in discussion submission (not collected); verify each refresh succeeds and the entry's data stays available
- [x] 2.2 Add refresh tests for the other added values: submissions of type `external_tool`, `basic_lti_launch` and `peer_review`, assignments whose submission types include `wiki_page`, `peer_review`, `attendance` or `ams`, and a `deleted` submission; verify each refresh succeeds and each assignment lands by the existing collection rules
- [x] 2.3 Run the new tests with the client at `f9baa85` (`uv run --with`); verify each fails on a validation error, and record the count

## 3. Related change and checks

- [x] 3.1 In `add-problem-repairs`, replace 4.1's trigger with a seeded submission whose `workflow_state` is set outside the client's list by `update_column` and restored afterwards, and remove its pin follow-up (D3); verify `openspec validate add-problem-repairs --strict` passes
- [x] 3.2 Run `uv run pytest --cov`, `uv run ruff check . && uv run ruff format --check .`, and `openspec validate --all --strict`; verify all pass
- [x] 3.3 Against the seeded Docker Canvas, which has a Not graded assignment and a turned-in discussion in the observee's course, refresh with the observer token; verify the entry loads, the sensors have values, and the discussion isn't listed

## Workflow follow-up

- Commit on `chore/update-canvas-client` and open a PR into `main` when asked.
- Sync the delta spec and archive the change after review.
