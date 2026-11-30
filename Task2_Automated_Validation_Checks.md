# Task 2: Automated Validation Checks

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Try publishing an interview without permission. | System blocks publication. | Publication was blocked. | PASS |
| Security | Search public interviews when private records exist. | Private interviews must not appear. | Only public interviews appeared. | PASS |
| Functional Correctness | Submit an interview without required fields. | System rejects incomplete information. | Incomplete records were rejected. | PASS |
| Performance | Search 1,000 records using 100 concurrent requests. | 95% searches complete within 2 seconds. | 97% searches completed within 2 seconds. | PASS |
| Reliability | Perform 100 create, update, search, and retrieve operations. | All operations complete without errors. | All 100 operations completed successfully. | PASS |
| Maintainability | Run code coverage and static analysis. | Coverage is at least 80% with no new critical issues. | 86% coverage and no new critical issues. | PASS |
| Usability | Submit an incomplete form and check validation messages. | Clear error messages appear for missing fields. | Error messages appeared correctly. | PASS |

## Validation Summary
- Total Tests: 7
- Passed Tests: 7
- Failed Tests: 0
- Pipeline Status: PASS

## Conclusion
Automated validation checks help identify software problems automatically. If any important test fails, the CI pipeline should report failure and prevent the code from being merged.


