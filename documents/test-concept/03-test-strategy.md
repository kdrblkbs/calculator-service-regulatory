# Test Strategy

<!-- INSTRUCTION
Purpose: Explain HOW the product is tested and why this approach is adequate.
What to document:
- Risk-based approach: how the test depth is derived from risk classes (link to risk analysis).
- Test levels (unit, integration, system, acceptance) with responsible party, environment, and
  whether tests are automated. Note that in a multi-repository product unit/integration tests usually live in
  the component repositories while system tests run against the assembled release.
- Test types (functional, regression, security, performance, usability, installation/upgrade, DR/restore).
- Test design techniques (equivalence partitioning, boundary values, state transition, exploratory testing …).
- Automation strategy and required coverage metrics.
-->

## Risk-Based Test Approach

| Risk class | Minimum test depth |
|------------|--------------------|
| High   | Unit tests with boundary and negative cases **and** integration test against the running binary |
| Medium | Unit test **or** integration test covering the requirement, including at least one negative case |
| Low    | Covered by lint / static checks or review |

## Test Levels

| Level | Objective | Located in | Environment | Automated | Responsible |
|-------|-----------|------------|-------------|-----------|-------------|
| Unit | Verify arithmetic and error handling | `internal/calc/calc_test.go` | CI, developer machine | yes | Development |
| Unit (component) | Verify HTTP handler in-process: status codes, JSON, logging | `internal/api/api_test.go` | CI, developer machine | yes | Development |
| Integration | Verify the compiled binary as a separate process over real HTTP, incl. startup, log output and SIGTERM handling | `integration/integration_test.go` (build tag `integration`) | CI, developer machine | yes | Development |
| System (smoke) | Verify the container image | manual, see chapter 09 | staging / developer machine | no | Operations |
| Acceptance | – | not performed: the service has no end users; client teams verify their own integration | – | – | – |

## Test Types

| Test type | Level | Tool | Trigger |
|-----------|-------|------|---------|
| Functional | unit, integration | `go test` | every PR and push to `main` (CI) |
| Negative / robustness (invalid JSON, oversized body, NaN/Inf, division by zero) | unit, integration | `go test` | every PR and push to `main` |
| Data race detection | unit, integration | `go test -race` | every PR and push to `main` |
| Static analysis | – | `gofmt`, `go vet` (`make lint`) | every PR and push to `main` |
| Vulnerability scan | – | `govulncheck` | planned, not yet in CI |
| Container smoke test | system | `docker build`, `curl` | every release, manual |
| Restore / redeploy | system | manual | yearly, see OC-CALC-001 chapter 06 |

## Test Design Techniques

- **Equivalence partitioning:** positive, negative, fractional operands; each operation.
- **Boundary values:** zero divisor, multiplication by zero, `math.MaxFloat64` overflow, NaN and ±Inf.
- **Error guessing:** malformed JSON, unknown fields, missing operands, wrong HTTP method, oversized body.
- **Table-driven tests:** each case is a named table row whose name starts with the requirement ID.

## Automation and Coverage

All unit and integration tests are automated and run in the CI workflow `.github/workflows/ci.yml`
(`make lint`, `make test`, `make test-integration`, `make coverage`).

Coverage target: ≥ 90 % statement coverage for `internal/...` (high-risk logic). Achieved for 1.0.0: 100 %.
The target is currently checked by reviewing the CI output; it is not enforced automatically.

## Vulnerability Scan

A vulnerability scan is planned for future releases, but not yet in CI. The tool used will be `govulncheck`.
