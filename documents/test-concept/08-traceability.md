# Traceability

<!-- INSTRUCTION
Purpose: Prove that every requirement and every risk control is verified.
What to document:
- The traceability chain: requirement → risk control (if any) → test case → test result → defect.
- How traceability is established across repositories (e.g. requirement IDs in test case names or tags,
  generated trace matrix from CI).
- Where the generated traceability matrix is stored per release.
Guidance: Prefer generating the matrix automatically; include only a summary or link here.
-->

## Traceability Approach

Each test case refers to requirement IDs in two ways:

- a comment `// REQ-xxx` directly above the test function, and
- for table-driven tests, a sub-test name starting with the requirement ID (e.g. `REQ-005 division by zero`),
  which appears in the `go test -v` output and in the CI log.

A trace can therefore be produced with `grep -rn 'REQ-' --include='*_test.go'` or from the verbose test output.
Generating the matrix automatically in CI is planned. A traceability tool is being evaluated for future releases.

## Traceability Matrix

Release 1.0.0, commit `74d2279`, result from CI run
[36175126365](https://github.com/kdrblkbs/calculator-service/actions/runs/36175126365).

| Requirement | Risk | Unit test(s) | Integration test(s) | Result | Defects |
|-------------|------|--------------|---------------------|--------|---------|
| REQ-001 add | high | `calc.TestEvaluate/REQ-001_*` | `TestCalculateAllOperations/add` | passed | – |
| REQ-002 subtract | high | `calc.TestEvaluate/REQ-002_*` | `TestCalculateAllOperations/subtract` | passed | – |
| REQ-003 multiply | high | `calc.TestEvaluate/REQ-003_*` | `TestCalculateAllOperations/multiply` | passed | – |
| REQ-004 divide | high | `calc.TestEvaluate/REQ-004_*` | `TestCalculateAllOperations/divide` | passed | – |
| REQ-005 division by zero | high | `calc.TestEvaluateDivisionByZero`, `api.TestCalculateErrors/REQ-005_*` | `TestCalculateErrorResponses/REQ-005_*` | passed | – |
| REQ-006 unknown operation | high | `calc.TestEvaluateUnknownOperation`, `api.TestCalculateErrors/REQ-006_*` | `TestCalculateErrorResponses/REQ-006_*` | passed | – |
| REQ-007 non-finite numbers | high | `calc.TestEvaluateNotFinite` | – (see chapter 06) | passed | – |
| REQ-008 JSON API | medium | `api.TestCalculateSuccess`, `api.TestCalculateErrors/REQ-008_*`, `api.TestCalculateMethodNotAllowed` | `TestCalculateAllOperations`, `TestCalculateErrorResponses/REQ-008_*` | passed | – |
| REQ-009 health check | medium | `api.TestHealthz` | `TestMain` (waits for `/healthz` before any test runs) | passed | – |
| REQ-010 request logging | medium | `api.TestRequestLogging` | `TestStructuredRequestLog` | passed | – |
| REQ-011 body size limit | medium | `api.TestCalculateErrors/REQ-011_*` | – | passed | – |
| REQ-012 graceful shutdown | medium | – | `TestGracefulShutdown` | passed | – |

All 12 requirements are covered by at least one passing test.
