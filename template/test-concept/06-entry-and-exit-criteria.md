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

- [ ] Test concept approved
- [ ] Release candidate built and versions of all components recorded
- [ ] Test environment provisioned and smoke test passed
- [ ] {{…}}

## Exit Criteria

- [ ] 100 % of planned test cases for high-risk requirements executed and passed
- [ ] No open defects of severity critical or major
- [ ] All open minor defects assessed and accepted as known anomalies
- [ ] Coverage targets from chapter 03 reached
- [ ] {{…}}

## Suspension and Resumption

| Suspend when | Resume when |
|--------------|-------------|
| {{Blocker defect prevents > 20 % of test cases}} | {{fix deployed and smoke test passed}} |
