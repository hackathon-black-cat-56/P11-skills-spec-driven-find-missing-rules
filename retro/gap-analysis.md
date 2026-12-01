# Gap Analysis: Questions vs. Answers

## Questions You Asked That Got Answered

| Your Question | Answer # | Coverage |
|---|---|---|
| Q1: "Who reviews the configuration, and who can approve it?" | Answer 1 | ✅ Fully answered - "A second configuration analyst, never the analyst who built it" |
| Q4: "How will the configurations be tested?" | Answer 5 | ✅ Fully answered - "Fabrikam Vision Services accepts a synthetic test eligibility file, and the eight standard test claims pay as expected" |
| Q5: "What are clauses for cancelling a configuration?" | Answer 6 | ✅ Fully answered - "Cancel the request and tell Fabrikam Vision Services to drop the group" |
| Q7: "If Fabrikam Vision Services rejects an eligibility file..." | Answer 5 & 6 | ✅ Partially answered - Testing acceptance and cancellation scenarios covered |

## Answers That Revealed **Hidden Rules** Not Covered by Your Questions

| Answer # | Hidden Rule | Your Questions | Gap |
|---|---|---|---|
| Answer 2 | **Dependent coverage rules**: Dependents covered when group covers them on medical plan, with same age limit | Q3 (Who is affected?) | ⚠️ Partial - You asked *who* but didn't ask the specific *rules* for dependent coverage |
| Answer 3 | **Waiting period handling**: New hires in waiting periods get the rider when medical coverage starts | None | ❌ **Hidden** - You didn't ask about waiting period rules |
| Answer 4 | **Lead time requirement**: 30+ calendar days, month boundary, with exception process | Q2 (When completed?) | ⚠️ Partial - You asked timing but missed the specific calendar rule and approval exception |
| Answer 7 | **Proration rules**: Allowances and frequency limits do NOT prorate; they start fresh | None | ❌ **Hidden** - You didn't ask about mid-year start proration |

## Summary

**4 out of 7 answers** directly matched your questions, but:

- **2 critical rules would have stayed hidden:**
  - Waiting period handling (Answer 3)
  - No proration for mid-year starts (Answer 7)

- **2 answers only partially matched** your questions:
  - Dependent coverage specifics (Answer 2)
  - Lead time details and exception process (Answer 4)

**Lesson for Step 3:** The gaps you find here (waiting periods, proration) represent the kind of rules that surface late in acceptance testing or after go-live. They're critical but easy to miss because they're exceptions to the normal flow.
