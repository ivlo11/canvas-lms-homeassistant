## ADDED Requirements

### Requirement: Every assignment and submission Canvas returns is read
A refresh SHALL read every assignment and submission Canvas returns for a student, whatever the assignment's grading type or submission types, and whatever the submission's type or state. Such a value SHALL NOT fail the refresh or make the entry's data unavailable. Each assignment SHALL still be collected or left out by the rules for unsubmitted assignments.

#### Scenario: Not graded assignment
- **GIVEN** a student's course has a published assignment graded as "Not graded", with nothing to submit, that the student hasn't turned in
- **WHEN** the entry refreshes
- **THEN** the refresh succeeds and the assignment is collected

#### Scenario: Turned-in discussion
- **GIVEN** a student has posted to a graded discussion, so Canvas records a discussion submission with a submission time
- **WHEN** the entry refreshes
- **THEN** the refresh succeeds and the discussion is not collected

#### Scenario: Other submission types
- **GIVEN** a student's submissions include work turned in through an external tool, an LTI launch or a peer review, and an assignment whose submission types include a page, a peer review, attendance or ams
- **WHEN** the entry refreshes
- **THEN** the refresh succeeds and each assignment is collected or left out by whether the student turned it in

#### Scenario: Deleted submission
- **GIVEN** Canvas returns a submission whose state is deleted
- **WHEN** the entry refreshes
- **THEN** the refresh succeeds
