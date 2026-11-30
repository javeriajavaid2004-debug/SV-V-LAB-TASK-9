
# Task 1: Software Quality Validation Criteria

| Quality Attribute | Validation Criterion | Expected Result |
|---|---|---|
| Functional Correctness | Check whether an interview can be published without interviewee permission. | The system must not publish an interview without approved permission. |
| Security | Check whether private interviews appear in public search results. | Only public and approved interviews should appear in search results. |
| Functional Correctness | Check whether the system accepts incomplete interview information. | The system must reject incomplete records and show validation messages. |
| Performance | Search 1,000 interview records and measure response time. | At least 95% of searches should complete within 2 seconds. |
| Reliability | Perform create, update, search, and retrieve operations 100 times. | All operations should complete without unexpected errors or failures. |
| Maintainability | Check code coverage and run static code analysis. | Code coverage should be at least 80%, with no new critical issues. |
| Usability | Submit an incomplete interview form and check error messages. | Clear messages should identify missing fields and guide the user. |

## Conclusion
These quality criteria help ensure that the Digital Oral History Archive is secure, reliable, user-friendly, and performs efficiently.
