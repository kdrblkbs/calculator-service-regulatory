# Entry, Exit and Suspension Criteria

<!-- INSTRUCTION
Purpose: Make the start and end of testing objective decisions.
What to document:
- Entry criteria per test level (e.g. build available, test environment ready, test concept approved).
- Exit criteria (e.g. all planned high-risk test cases passed, no open critical defects,
  coverage target reached, residual anomalies assessed).
- Suspension and resumption criteria.
Guidance: Exit criteria are the release gate referenced by the operations concept (ch. 08 Release Approval).
-->

## Entry Criteria

- [x] Requirements REQ-001 – REQ-012 documented in `REQUIREMENTS.md`
- [x] Release candidate commit identified: `74d2279`
- [x] CI workflow available and able to build the service
- [ ] Test concept approved before formal test execution *(not met for 1.0.0 – see demo note in chapter 00)*

## Exit Criteria

Status for release 1.0.0 as of 2026-01-15:

- [x] All automated tests passed on the release commit – CI run
      [36175126365](https://github.com/kdrblkbs/calculator-service/actions/runs/36175126365) (push to `main`, `74d2279`)
- [x] Every requirement REQ-001 – REQ-012 is covered by at least one passing test (chapter 08)
- [x] High-risk requirements (REQ-001 – REQ-007) covered on unit **and** integration level, except REQ-007
      (unit only – accepted, as the check is purely internal logic of `calc.Evaluate` and the HTTP mapping to
      422 is covered by REQ-005/REQ-006 integration tests)
- [x] Statement coverage of `internal/...` ≥ 90 % (achieved: 100 %)
- [x] `make lint` passes (gofmt, go vet)
- [x] No open defects of severity critical or major
- [x] Container smoke test passed (manual, 2026-09-25)

## Suspension and Resumption

| Suspend when | Resume when |
|--------------|-------------|
| CI cannot build the service or the test environment is broken | CI build is green again |
| A critical defect makes further testing of a feature meaningless | fix merged and the affected tests re-run |
