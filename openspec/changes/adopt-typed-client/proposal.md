# Proposal

## Why

Two client changes, `type-timestamps-and-nested-objects` and `tighten-enum-value-exceptions`, type the fields the integration works around today. Moving the pin without changing the code would break in two ways:

- `teacher_names` keeps only dict entries, so with `Course.teachers` typed as `UserDisplay` every course would show no teachers. Nothing would fail to flag it.
- `_parse_due` passes `cached_due_date` to `datetime.fromisoformat`. With the field typed as `datetime`, that call raises `TypeError`, which `_parse_due` doesn't catch, and the refresh fails.

The integration isn't published, so the fix is to read the typed fields, not to shim them.

## What Changes

- Pin canvas-lms-python-client at the merge commit of `tighten-enum-value-exceptions` in `pyproject.toml`, the manifest and `uv.lock`. That commit includes `type-timestamps-and-nested-objects`.
- Remove `_parse_due`. `build_item` formats `submission.cached_due_date` with the existing `_iso`, as it already does for the course dates.
- `teacher_names` reads `display_name` from each `UserDisplay` and skips teachers without one. The fallback to a `name` key goes, since `UserDisplay` has no such field and Canvas always sends `display_name`.
- `student_enrollment` reads `CourseEnrollment`. Its `type` is still `student`, so the logic stays the same; only the type hints and docstrings change.
- Tests:
  - The unparseable due date test goes, because the client now refuses a non-timestamp before the integration sees it.
  - The teacher test drops its `name`-only case.
  - A new test checks that teachers and due dates come through a refresh through fake Canvas with the typed client.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. Sensors, the card and the action expose the same teacher names and due dates. `skip_specs` is set.

## Impact

- `custom_components/canvas_lms_edu/api.py`, `pyproject.toml`, `custom_components/canvas_lms_edu/manifest.json`, `uv.lock`
- `tests/test_api.py`, `tests/test_course_sensor.py`
- Waits for the client PR from `tighten-enum-value-exceptions` to merge into `main`.
- Independent of `add-problem-repairs`. If that change lands first, a submission the client refuses is still handled per course there.
