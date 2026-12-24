# Test Environment and Test Data

<!-- INSTRUCTION
Purpose: Ensure tests run in a defined, reproducible environment with appropriate data.
What to document:
- Test environments, their configuration and how close they are to production (reference the operations concept, ch. 03).
- How the environment is provisioned (infrastructure as code, same pipeline as production?).
- Tools (test management, automation, defect tracking) including version, and whether tools require
  validation (e.g. tool qualification for regulated contexts).
- Test data: origin, generation, anonymisation of production data, and data protection constraints.
-->

## Test Environments

| Environment | Used for | Deviations from production | Provisioned by |
|-------------|----------|----------------------------|----------------|
| CI (GitHub Actions, `ubuntu-latest`) | lint, unit, integration tests | binary runs directly on the runner, not in the container; no reverse proxy | `.github/workflows/ci.yml`, Go version from `go.mod` (1.27.1) |
| Developer machine | same tests via `make`, container smoke test | as above | local Go 1.27.1, Docker |
| staging | container smoke test before release | smaller host, no production traffic | same Docker setup as production (OC-CALC-001, chapter 03) |

The integration tests build the binary, start it on a free local port and stop it with SIGTERM; they need
no external services.

## Tools

| Purpose | Tool | Version | Validation required |
|---------|------|---------|---------------------|
| Test framework | Go `testing`, `net/http/httptest` | Go 1.27.1 | no – widely used standard library; failures are visible in test output |
| Test execution / CI | GitHub Actions | hosted | no – results are cross-checked by running `make test-all` locally |
| Coverage | `go tool cover` | Go 1.27.1 | no |
| Defect tracking | GitHub Issues | hosted | no |

## Test Data

All test data is synthetic and defined inline in the test tables (numbers such as `10`, `2`, `0.5`,
`math.MaxFloat64`, `NaN`). No production data is used. The service processes no personal data, so there are
no data protection constraints for testing.

## Data Protection

The service does not process any personal data, so there are no data protection constraints for testing.
