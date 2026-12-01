## ADDED Requirements

### Requirement: Setup lead time
A vision rider MUST take effect on the first day of a month at least 30 calendar
days after its configuration is approved, unless the product owner and
underwriting approve an exception.

#### Scenario: Short-notice start needs approval
- **GIVEN** a configuration approved on 2025-06-10
- **WHEN** the group asks to start on 2025-07-01
- **THEN** the setup is held until the product owner and underwriting approve the exception

### Requirement: Configuration review by second analyst
A vision rider configuration MUST be reviewed and approved by a second
configuration analyst, never by the analyst who built it.

#### Scenario: Second analyst approves configuration
- **GIVEN** a configuration built by analyst Alice
- **WHEN** analyst Bob reviews the configuration
- **THEN** the configuration is approved for processing

#### Scenario: Original analyst cannot approve own work
- **GIVEN** a configuration built by analyst Alice
- **WHEN** analyst Alice attempts to approve the configuration
- **THEN** the approval is blocked and the configuration remains pending

### Requirement: Dependent coverage eligibility
Dependent coverage on a vision rider SHALL apply when the group covers dependents
on its medical plan, with the same age limit as that medical plan.

#### Scenario: Dependent covered with same age limit as medical plan
- **GIVEN** a group covers dependents on its medical plan up to age 26
- **WHEN** the vision rider is configured with dependent coverage
- **THEN** dependents are eligible up to age 26 on the vision rider

#### Scenario: Dependent age limit exceeds medical plan limit
- **GIVEN** a group covers dependents on its medical plan up to age 26
- **WHEN** the vision rider is configured to cover dependents up to age 30
- **THEN** the configuration is rejected and must be corrected to match the medical plan limit

### Requirement: Waiting period alignment
A new hire in a waiting period MUST receive vision rider coverage when their
medical coverage starts.

#### Scenario: New hire gains coverage on medical start date
- **GIVEN** a new hire enters the system on 2025-07-01 with a 30-day waiting period
- **WHEN** their medical coverage starts on 2025-08-01
- **THEN** vision rider coverage becomes effective on 2025-08-01

### Requirement: Pre-go-live validation
Before go-live, Fabrikam Vision Services MUST accept a synthetic test eligibility
file, and the eight standard test claims MUST pay as expected.

#### Scenario: Test claims pay correctly
- **GIVEN** a synthetic test eligibility file submitted to Fabrikam Vision Services
- **WHEN** the eight standard test claims are processed
- **THEN** all eight claims pay as expected

#### Scenario: Fabrikam rejects the eligibility file
- **GIVEN** a synthetic test eligibility file submitted to Fabrikam Vision Services
- **WHEN** Fabrikam Vision Services rejects the file due to format errors
- **THEN** go-live is blocked until the file is corrected and resubmitted

### Requirement: Coverage end cancellation
If a group's coverage ends before go-live, the vision rider request MUST be
cancelled and Fabrikam Vision Services MUST be notified to drop the group.

#### Scenario: Group coverage ends before go-live
- **GIVEN** a group scheduled for go-live on 2025-09-01
- **WHEN** the group's coverage ends on 2025-08-15
- **THEN** the vision rider request is cancelled and Fabrikam Vision Services is notified to drop the group

### Requirement: No proration for mid-year starts
When a vision rider starts mid-year, allowances and frequency limits MUST NOT
be prorated; they SHALL start fresh on the rider's effective date.

#### Scenario: Allowances reset on mid-year effective date
- **GIVEN** a group effective date of 2025-06-01 for the vision rider
- **WHEN** the vision rider takes effect on 2025-06-01
- **THEN** annual allowances and frequency limits are reset and do not carry forward from prior months

#### Scenario: Proration not applied for late-year start
- **GIVEN** a vision rider effective 2025-11-01 (late in the calendar year)
- **WHEN** eligible members use vision services
- **THEN** the full annual allowance and frequency limits apply, not a prorated amount

### Requirement: Administrator readiness
Before go-live, administrators MUST successfully complete a test run of the vision
rider configuration workflow, demonstrating they can build a configuration, route
it for review, and monitor the approval process.

#### Scenario: Administrator completes test configuration workflow
- **GIVEN** an administrator assigned to the vision rider go-live
- **WHEN** the administrator builds a test configuration, submits it for review by a second analyst, and the second analyst approves it
- **THEN** the administrator has demonstrated readiness and may proceed to production configuration