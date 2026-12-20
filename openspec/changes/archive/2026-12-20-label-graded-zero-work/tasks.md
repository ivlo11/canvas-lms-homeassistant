# Tasks

Branch `fix/graded-zero-label` from `main`. Commit only to that branch, and push or open a PR only when asked.

## 1. Classification

- [x] 1.1 Make `is_missing` return Canvas's flag (D1) and update the fake Canvas payloads to carry `missing`; verify tests for missing, graded 0 by a teacher, excused, and a late status of missing and of none
- [x] 1.2 Apply D2 in `is_turned_in`; verify tests for online work never submitted and graded above 0 (not collected), graded 0 (collected), 0 out of 0 (not collected), automatically graded above 0 while Canvas says missing (collected), and excused (collected)
- [x] 1.3 Verify the action returns graded 0 work with `missing: false`, `graded: true` and `score: 0`, and that `missing_count` leaves it out while `unsubmitted_count` includes it

## 2. Card

- [x] 2.1 Show **Graded 0** or **Missing**, never both (D3); verify card tests for graded 0, missing, graded 0 and missing together, and neither
- [x] 2.2 Rebuild the bundle; verify `npm run typecheck`, `npm test` and `npm run check:bundle` pass

## 3. Docs and related changes

- [x] 3.1 Update `docs/actions.md`, `docs/sensors.md` and `docs/courses-card.md`, and replace the "handed in on paper stays listed" limitation in `docs/known-limitations.md` with the three trade-offs in the design
- [x] 3.2 Update the graded 0 scenarios in `add-assignment-events` and `add-problem-repairs`; verify `openspec validate --all` passes

## 4. Check

- [x] 4.1 Run `uv run pytest --cov`, `uv run ruff check .` and `uv run ruff format --check .`
- [x] 4.2 Against the seeded Canvas with the observer token, verify the integration's missing assignments equal `missing_submissions`, and that "Retrieve the Master Sword (Task 3)" is listed as graded 0 and not missing

## Workflow follow-up

- Open a PR into `main` when asked.
- Sync the delta specs and archive the change after review.
