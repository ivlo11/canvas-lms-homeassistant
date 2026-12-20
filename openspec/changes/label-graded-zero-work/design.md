# Design

## Context

`is_missing` in `api.py` reimplements Canvas's `Submission#missing?` without its grader check, a decision from `fix-graded-unsubmitted-assignments`. Canvas's check returns false once a submission has a grader and no late status.

Checked on the seeded Canvas, for the observee's one course:

| Source | Missing |
|---|---|
| `GET /users/:id/missing_submissions` | 35 |
| `missing` on each submission the integration already lists | the same 35 |
| the integration's `is_missing` | 36: the extra one is graded 0 by a teacher |

Canvas's late policy can grade missing work automatically (`MissingPolicyApplicator`). It sets a score, which can be above 0, and no grader, so Canvas still reports that work as missing.

## Goals / Non-Goals

**Goals:**
- Never mark work missing that Canvas doesn't.
- Keep a 0 for work never turned in visible, and distinct from missing.

**Non-Goals:**
- Telling a deliberate 0 for poor work handed in on paper from a 0 for nothing handed in. Canvas records both the same way.

## Decisions

### D1. Missing is Canvas's flag

`is_missing` returns `bool(submission.missing)`. Canvas already applies excused, custom status, late status, due date and submission type.

- *Alternative: keep the local rule and add a score check.* It keeps a copy of Canvas's logic that can drift, for the same result.
- *Alternative: call `missing_submissions`.* See the proposal's out of scope.

### D2. What a grade means for turned in

With no submission time, graded work counts as turned in when any of these holds:
1. The assignment doesn't expect an online submission, as today.
2. Canvas doesn't call it missing, and its score is above 0.
3. Canvas doesn't call it missing, its score is 0, and it's worth 0 points. A 0 out of 0 is not a penalty.

Otherwise it stays in the list. Excused work has no score, so it stays listed and reported as excused, as today.

This brings in the score, which `fix-graded-unsubmitted-assignments` rejected because it guesses intent. Its worry was losing partial credit for work never turned in. In practice, scores above 0 mostly mean the work was handed in another way, and showing those as owed is the worse error.

### D3. The card's label comes from `graded` and `score`

A row shows at most one label:

1. `graded` and `score` is 0: **Graded 0**
2. `missing`: **Missing**

Graded 0 comes first, so work Canvas's policy automatically graded 0 also reads **Graded 0**, even though `missing` stays true for it. The label is an outlined pill in the theme's warning colour with normal text, so it's distinct from the filled red **Missing** pill and readable in light and dark themes.

- *Alternative: a new `graded_zero` field.* It would repeat what two existing fields say.

## Risks / Trade-offs

- [Partial credit a teacher gives for work never turned in leaves the list] → Accepted (D2), and documented.
- [A teacher enters a 0 but hasn't posted it] → Canvas hides the grade but has already cleared `missing`, so the row has no label until the grade is posted. Documented.
- [The card's labels and `missing_count` can differ for work automatically graded 0] → The count follows Canvas. Documented in `docs/sensors.md`.
