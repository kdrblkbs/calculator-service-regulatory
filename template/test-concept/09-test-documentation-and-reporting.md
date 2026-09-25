# Test Documentation and Reporting

<!-- INSTRUCTION
Purpose: Define which test evidence is produced and retained.
What to document:
- Test deliverables: test specification, test logs / CI reports, test report, traceability matrix.
- Content of the test summary report (scope executed, results, deviations from this concept,
  open defects, release recommendation).
- Storage location and retention period of test evidence (regulatory retention periods apply,
  e.g. lifetime of the product plus N years).
- Schedule / milestones of the test activities for this release.
-->

## Test Deliverables

| Deliverable | Format | Created by | Stored in |
|-------------|--------|------------|-----------|
| Test specification | {{…}} | Tester | {{…}} |
| Automated test results | JUnit XML / HTML | CI | {{artifact store}} |
| Test summary report | Markdown | Test Manager | documents/ |

## Retention

{{Retention period and storage.}}

## Schedule

| Milestone | Planned date |
|-----------|--------------|
| Test concept approved | {{YYYY-MM-DD}} |
| System test completed | {{YYYY-MM-DD}} |
| Test report approved | {{YYYY-MM-DD}} |
