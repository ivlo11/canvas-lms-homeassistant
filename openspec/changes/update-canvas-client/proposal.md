# Proposal

## Why

The integration pins canvas-lms-python-client at `f9baa85`, whose models reject values Canvas returns in the fields the integration reads:
- an assignment graded as "Not graded" (`grading_type` `not_graded`)
- assignments whose submission types include `wiki_page`, `peer_review`, `attendance` or `ams`
- submissions turned in as a discussion post, an external tool, an LTI launch or a peer review (`discussion_topic`, `external_tool`, `basic_lti_launch`, `peer_review`)
- a deleted submission (`workflow_state` `deleted`)

 One such value in any of a student's courses makes every refresh fail and the entry's sensors go unavailable. The client's `fix-response-allowed-values` (PR 5, merged as `a0f096a`) accepts all of them, so the pin can move.

## What Changes

- Pin the client at `a0f096a` in `pyproject.toml`, the manifest and `uv.lock`.
- Take the new client as it is, with no compatibility shims for the old one. The integration isn't published, so a breaking change in the client is fixed in the integration's code, not worked around. The integration uses only `Course`, `Submission`, `User` and four API classes, none renamed, and its 180 tests pass against `a0f096a` unchanged.
- Add tests, through fake Canvas and the client's real validation, for each of those values. Each fails on the old pin.
- Update `add-problem-repairs`, whose plan depends on these values being refused.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `unsubmitted-assignments`: a new requirement that a refresh reads every assignment and submission Canvas returns, whatever its grading type, submission types or state. Today these values fail the refresh.

## Impact

- `pyproject.toml`, `custom_components/canvas_lms_edu/manifest.json`, `uv.lock`.
- Tests in `tests/test_api.py`, and `tests/test_init.py` or `tests/test_sensor.py` for a full refresh.
- No change to `api.py` is expected. `_parse_due` and `teacher_names` stay, because the new client still types `cached_due_date` as a string and `teachers` as plain dicts.
- The `add-problem-repairs` change's plan: its pin follow-up and its manual check 4.1.
- Builds on `main`, independent of PR 3.
