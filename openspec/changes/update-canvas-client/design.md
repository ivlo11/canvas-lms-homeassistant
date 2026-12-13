# Design

## Context

The client is pinned by full commit SHA in two places: the dev group in `pyproject.toml` and `requirements` in the manifest. `tests/test_manifest.py` fails if they differ. The pin is a commit on the client's `main`.

The integration reads `User`, `Course` and `Submission` (with the embedded `Assignment` and the course's `Enrollment` list) through `UsersApi`, `UserObserveesApi`, `CoursesApi` and `SubmissionsApiApi`. Fake Canvas in `tests/conftest.py` builds every model with `from_dict`, so the client's validators run in the tests.

Between `f9baa85` and `a0f096a`, the validators on those models gained these values:

| Field | Added values |
|---|---|
| `Assignment.grading_type` | `not_graded` |
| `Assignment.submission_types` | `ams`, `attendance`, `peer_review`, `wiki_page` |
| `Submission.submission_type` | `basic_lti_launch`, `discussion_topic`, `external_tool`, `peer_review` |
| `Submission.workflow_state` | `deleted` |

No validator the integration meets lost a value. The numbers it reads (`points_possible`, `score`, `seconds_late` and the enrolment scores) already accepted floats. Run against `a0f096a` with no code change, all 180 tests pass.

## Goals / Non-Goals

**Goals:**
- Pin `a0f096a` and prove each added value now reads.
- Leave nothing in the integration that exists only to suit the old client.

**Non-Goals:**
- New behavior for any of these values. A Not graded assignment, a discussion and the rest go through the existing rules for what's collected and what's missing.
- Typing `cached_due_date` or `teachers`. The client still types them as a string and plain dicts, so `_parse_due` and `teacher_names` stay. Fixing those belongs in the fork's docs, as a separate change.

## Decisions

### D1. Adopt the client as it is

The integration is unpublished, so where the client changes, the integration changes with it. There are no adapters, version checks or fallbacks for the old client. Today no code change is needed. If applying the change finds one, for example a renamed class or a changed method signature, the integration's code is edited to the new name or signature.

### D2. Tests use raw Canvas payloads

Each added value gets a test that feeds a raw payload through fake Canvas, so `from_dict` validates it as the real client would, and that runs a full refresh. Each test checks that the refresh succeeds, that the entry's data stays available, and where the assignment lands (collected or not). The tests are confirmed to fail on `f9baa85`, which shows they cover the fix.

- *Alternative: unit tests on `build_item` with `model_construct`.* They skip validation, which is the thing being fixed.

### D3. Keep `add-problem-repairs` consistent

That change makes a refresh survive data the client refuses. Its manual check 4.1 triggers that with a turned-in discussion or a Not graded assignment, which the new client accepts. 4.1 instead sets one seeded submission's `workflow_state` to a value outside the client's list with `update_column` in a Rails runner script, then restores it. Its follow-up note about this pin is removed. Its own tests already build refused values through fake Canvas, so they're unaffected.

## Risks / Trade-offs

- [A later client regeneration narrows a list the integration depends on] → The client's own sweep never removes a value Canvas returns, and these tests would fail on such a pin.
- [`deleted` submissions now reach the integration] → The integration already skips a deleted submission, so it isn't collected. Canvas lists submissions for active assignments, so a deleted one is unexpected; the spec only requires that the refresh succeed, and the change adds no special handling.

## Migration Plan

Nothing to migrate. Installations pick up the new client when Home Assistant installs the manifest's requirement on the next restart. To roll back, revert the pin.
