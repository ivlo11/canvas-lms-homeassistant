# Tasks

Branch `chore/adopt-typed-client` from `main`. Commit only to that branch, and push or open a PR only when asked. Apply only after the client PR from `tighten-enum-value-exceptions` merges into the client's `main`.

## 1. Pin

- [ ] 1.1 Set the client to its `main` merge commit SHA in `pyproject.toml` and the manifest, and run `uv lock` and `uv sync`; verify `tests/test_manifest.py` passes and `uv.lock` names the new commit
- [ ] 1.2 Run the suite before changing `api.py` (D3); verify the teacher tests fail with empty lists and the due date tests with `TypeError`, and record the failing tests

## 2. Typed fields

- [ ] 2.1 Replace `_parse_due` with `_iso(submission.cached_due_date)` in `build_item` and remove the unparseable due date test (D1); verify the due date tests for an extension, no date, and an offset with fractions pass unchanged
- [ ] 2.2 Read `display_name` from each `UserDisplay` in `teacher_names`, drop the `name`-only test case, and update the type hints and docstrings for `CourseEnrollment` (D2); verify `test_course_teachers` and `tests/test_course_sensor.py` pass
- [ ] 2.3 Add a refresh test through fake Canvas with teachers and a student due date; verify the sensor's teachers and the item's `due_at` match, and that the test fails on the previous pin (`uv run --with`)

## 3. Checks

- [ ] 3.1 Run `uv run pytest --cov`, `uv run ruff check . && uv run ruff format --check .`, and `openspec validate --all --strict`; verify all pass
- [ ] 3.2 Against the seeded Docker Canvas, refresh with the observer token; verify course sensors list teacher names and unsubmitted items carry due dates

## Workflow follow-up

- Commit on `chore/adopt-typed-client` and open a PR into `main` when asked.
- Archive the change after review.
