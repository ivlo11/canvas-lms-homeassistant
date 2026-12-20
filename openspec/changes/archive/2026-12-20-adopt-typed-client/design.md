# Design

## Context

See proposal.md. The integration reads the client's models in `api.py`. Tests build Canvas payloads as dicts in `tests/conftest.py` and parse them with `Course.from_dict` and `Submission.from_dict`, or serve them through fake Canvas. So the typed client is exercised without changing the fixtures' shape.

## Goals / Non-Goals

**Goals:**
- Read `cached_due_date`, `teachers` and `enrollments` as the client types them, with no parsing or dict checks left in the integration.
- Keep every sensor attribute, the card's data and the action's response byte-for-byte the same for payloads Canvas actually sends.

**Non-Goals:**
- Using other newly typed fields. Course `start_at` and `end_at` were already `datetime`.
- Handling payloads Canvas doesn't send, such as a non-ISO due date. `add-problem-repairs` covers validation errors in general.

## Decisions

### D1. No shim for the old client

As in `update-canvas-client`, the integration follows the new client directly. `_iso` already accepts a naive or aware `datetime`, so `due_at=_iso(submission.cached_due_date)` replaces `_parse_due` and keeps the UTC ISO 8601 output.

### D2. Teacher names come from `display_name` only

Canvas's user display JSON always carries `display_name`. The `name` fallback existed only because the field was untyped. A teacher with an empty or missing `display_name` is still skipped, so the "no teacher listed" behavior is unchanged.

### D3. Prove the break before fixing it

Before editing `api.py`, run the suite with the new pin and record which tests fail and how. The teacher tests should come back with empty lists and the due date tests with `TypeError`. This shows the change is needed, and that the tests catch it.

## Risks / Trade-offs

- **[Risk]** A teacher without `display_name` that used to show by `name` now disappears. → Canvas's `user_display_json` always sets `display_name`. The seeded Docker check (task 3.2) confirms names still appear.
- **[Risk]** The pin waits on two client PRs. → This change is applied only after the client PR from `tighten-enum-value-exceptions` merges.
