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
| Test specification | Go test code (table-driven, named by requirement ID) | Developer | `internal/**/*_test.go`, `integration/` in kdrblkbs/calculator-service |
| Automated test results | `go test` output in CI log | CI | GitHub Actions run logs |
| Coverage report | `go tool cover -func` output in CI log | CI | GitHub Actions run logs |
| Manual smoke test record | short record in the release PR / issue | Operations | kdrblkbs/calculator-service |
| Traceability matrix | Markdown | Test Manager | chapter 08 of this document |
| Test summary report | Markdown | Test Manager | `documents/` in this repository (from release 1.1.0 on) |

## Test Summary for Release 1.0.0

- Test items: calculator-service `74d2279`.
- Executed: 13 top-level test functions (9 unit, 4 integration) plus the health check in the integration `TestMain`;
  all passed in CI run [36175126365](https://github.com/kdrblkbs/calculator-service/actions/runs/36175126365)
  and in PR run [36174925395](https://github.com/kdrblkbs/calculator-service/actions/runs/36174925395).
- Coverage of `internal/...`: 100 % of statements.
- Manual container smoke test: image built, `/healthz` and `POST /api/v1/calculate` (`1 / 4 = 0.25`) answered
  correctly (2026-09-25).
- Deviations from this concept: test concept approved after test execution; no independent review
  (demo setup).
- Open defects: none.
- **Recommendation: release 1.0.0 may go live.**

## Retention

GitHub Actions keeps run logs for 90 days by default. Because this is shorter than the lifetime of the
release, the test output of each release must be downloaded from the CI run and attached to the GitHub
release `vX.Y.Z` (planned together with the release tag). Test code and this document are kept for the
lifetime of the product in Git.

## Schedule

| Milestone | Date |
|-----------|------|
| Tests implemented and passing (PR #1 in calculator-service) | 2026-09-25 |
| Test concept approved | 2026-09-25 |
| Release 1.0.0 approved | 2026-09-25 |
