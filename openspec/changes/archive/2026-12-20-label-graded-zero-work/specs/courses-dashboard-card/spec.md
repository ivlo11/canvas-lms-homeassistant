## MODIFIED Requirements

### Requirement: Each assignment shows its details
Each assignment in the class view SHALL show its name, the student's due date, and points possible, SHALL label assignments graded 0 as graded 0, SHALL label other assignments the integration marks as missing as missing, and SHALL link to the assignment in Canvas.

#### Scenario: Assignment with all details
- **WHEN** an assignment has a name, a due date, and points possible
- **THEN** the row shows all three, with the due date in the viewer's locale and time zone

#### Scenario: Assignment with no due date or points
- **WHEN** an assignment has no due date or no points possible
- **THEN** the row shows the assignment without that value

#### Scenario: Missing assignment
- **WHEN** the integration marks an assignment as missing and it was not graded 0
- **THEN** the row is labelled **Missing**

#### Scenario: Missing assignment graded 0
- **WHEN** an assignment was graded 0 without being turned in, whether or not the integration marks it missing
- **THEN** the row is shown, labelled **Graded 0**, and not labelled **Missing**

#### Scenario: Opening an assignment
- **WHEN** the viewer selects an assignment
- **THEN** the assignment's Canvas page opens in a new tab
