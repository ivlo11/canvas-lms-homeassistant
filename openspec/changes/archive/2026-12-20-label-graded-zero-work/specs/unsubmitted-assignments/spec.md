## RENAMED Requirements

- FROM: `### Requirement: Missing is decided by the integration`
- TO: `### Requirement: Missing follows Canvas`

## MODIFIED Requirements

### Requirement: Unsubmitted assignments are collected per student
For each student of an entry, the integration SHALL collect every assignment in the student's active courses that the student has not turned in. An assignment is turned in when Canvas records a submission time for the student. Without one, graded work also counts as turned in when the assignment does not expect an online submission, or when Canvas does not report it missing and its score is above 0 or it is worth 0 points. Any other assignment is not turned in.

#### Scenario: Student with unsubmitted work in several courses
- **WHEN** a student has unsubmitted assignments in more than one active course
- **THEN** the assignments from every such course are collected for that student

#### Scenario: Submitted or graded work
- **WHEN** a student's submission for an assignment is submitted, pending review, or graded, and Canvas records a submission time
- **THEN** that assignment is not collected

#### Scenario: Online assignment graded without being turned in
- **WHEN** a teacher grades a past-due online assignment worth points 0 and Canvas records no submission time for the student
- **THEN** that assignment is collected

#### Scenario: Online assignment handed in another way
- **WHEN** a teacher grades an online assignment 9 out of 10, Canvas records no submission time, and Canvas does not report it missing
- **THEN** that assignment is not collected

#### Scenario: Partial credit for missing work
- **WHEN** Canvas's late policy automatically gives an online assignment a score above 0 and Canvas still reports it missing
- **THEN** that assignment is collected

#### Scenario: Assignment worth no points
- **WHEN** a teacher grades an online assignment worth 0 points 0, Canvas records no submission time, and Canvas does not report it missing
- **THEN** that assignment is not collected

#### Scenario: On-paper assignment graded
- **WHEN** a teacher grades an on-paper assignment and Canvas records no submission time for the student
- **THEN** that assignment is not collected

#### Scenario: New quiz graded without being taken
- **WHEN** a teacher grades a new quiz worth points 0 and the student never took it
- **THEN** that assignment is collected

#### Scenario: Concluded course
- **WHEN** a student has unsubmitted assignments in a course whose enrolment is no longer active
- **THEN** those assignments are not collected

#### Scenario: More results than one page
- **WHEN** a course has more of the student's submissions than Canvas returns in one page
- **THEN** the assignments from every page are considered, with no duplicates

### Requirement: Missing follows Canvas
The integration SHALL mark a collected assignment missing when, and only when, Canvas reports the student's submission as missing.

#### Scenario: Past due and never turned in
- **WHEN** an online assignment is past the student's due date and not turned in
- **THEN** it is marked missing

#### Scenario: Graded 0 without being turned in
- **WHEN** a teacher grades a past-due online assignment 0, the student never turned it in, and Canvas stops reporting it missing
- **THEN** it is collected, reported as graded with a score of 0, and not marked missing

#### Scenario: Automatically graded by the late policy
- **WHEN** Canvas's late policy grades work the student never turned in and Canvas still reports it missing
- **THEN** it is marked missing

#### Scenario: Not yet due
- **WHEN** an online assignment is not yet past the student's due date
- **THEN** it is not marked missing

#### Scenario: Teacher marks it missing
- **WHEN** a teacher sets the student's late status for an assignment to missing
- **THEN** it is marked missing, whatever its due date

#### Scenario: Teacher clears missing
- **WHEN** a teacher sets the student's late status for a past-due assignment to none
- **THEN** it is not marked missing

#### Scenario: Excused
- **WHEN** a past-due assignment the student did not turn in is excused
- **THEN** it is not marked missing

#### Scenario: Custom grade status
- **WHEN** a teacher sets a custom grade status on the student's submission
- **THEN** it is not marked missing

#### Scenario: Nothing to submit online
- **WHEN** a past-due on-paper assignment has not been graded
- **THEN** it is collected and not marked missing
