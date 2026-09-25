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
| High   | {{requirements-based system test + negative tests + independent review of test cases}} |
| Medium | {{requirements-based system test}} |
| Low    | {{covered by automated regression / exploratory test}} |

## Test Levels

| Level | Objective | Located in | Environment | Automated | Responsible |
|-------|-----------|------------|-------------|-----------|-------------|
| Unit | Verify single units | component repositories | CI | yes | Development |
| Integration | Verify interfaces between components | component / integration repo | CI / test | {{yes}} | Development |
| System | Verify requirements on the assembled release | {{system-test repo}} | staging | {{partially}} | Test team |
| Acceptance | Validate intended use with users | – | staging | no | {{Product owner, key users}} |

## Test Types

| Test type | Level | Tool | Trigger |
|-----------|-------|------|---------|
| Functional | all | {{…}} | every release |
| Regression | system | {{…}} | every release |
| Security (SAST/DAST, dependency scan) | unit / system | {{…}} | every build / release |
| Performance | system | {{k6}} | major releases |
| Backup & restore | system | manual | {{yearly}}, see operations concept ch. 06 |

## Test Design Techniques

{{Techniques used and when.}}

## Automation and Coverage

{{Automation approach, coverage targets (e.g. ≥ 80 % statement coverage for high-risk units).}}
