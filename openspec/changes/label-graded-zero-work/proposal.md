# Proposal

## Why

The integration marks work missing that Canvas doesn't. It keeps an online assignment missing after a teacher grades it, so that a 0 for work never turned in stays visible to a parent. The same rule catches work handed in on paper or in class and graded normally: a 9 out of 10 with no online submission shows as **Missing**. And a 0 that's already in the gradebook looks the same as work that can still be turned in.

## What Changes

- **Missing** follows Canvas: an assignment is missing when Canvas's own `missing` flag says so. Once a teacher grades the work, Canvas clears the flag.
- Online work graded 0 without being turned in stays in the list, and the courses card labels it **Graded 0** instead of **Missing**.
- Online work graded above 0 without an online submission counts as turned in and leaves the list, unless Canvas still calls it missing, as it does when its automatic missing-work policy gives partial credit.
- A course grade sensor's `missing_count` counts what Canvas calls missing. Work a teacher graded 0 stays in `unsubmitted_count` only.
- In the action's response, work a teacher graded 0 has `missing: false`, `graded: true` and `score: 0`.

### Out of scope

- A new action field or sensor count for graded 0 work. `graded` and `score` already identify it.
- Switching to Canvas's `missing_submissions` endpoint. It applies the same rule but returns no score or graded state, covers only missing work, and needs an extra request.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `unsubmitted-assignments`: what counts as turned in once graded, and missing follows Canvas.
- `assignment-list-action`: work graded 0 is returned as graded with a score of 0, and not missing.
- `course-grades`: the missing count leaves out work a teacher graded 0.
- `courses-dashboard-card`: the **Graded 0** label.

## Impact

- `api.py`: `is_turned_in` and `is_missing`.
- The card source, styles, tests and committed bundle.
- `docs/actions.md`, `docs/sensors.md`, `docs/courses-card.md` and `docs/known-limitations.md`.
- Open changes that rely on the old meaning of missing: `add-assignment-events` and `add-problem-repairs`.
- No client change: `Submission.missing` is already typed. No extra Canvas requests.
