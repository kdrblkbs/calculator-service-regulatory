# Defect Management

<!-- INSTRUCTION
Purpose: Describe how anomalies found during testing are recorded and resolved.
What to document:
- Where defects are recorded (issue tracker; in a multi-repository setup: which repository/project).
- Severity classification and its definitions.
- Defect lifecycle (states and transitions) and who may close a defect.
- How residual/known anomalies are evaluated for release (e.g. IEC 62304 §5.8.2 known residual anomalies).
-->

## Defect Recording

Defects are recorded as GitHub Issues in [kdrblkbs/calculator-service](https://github.com/kdrblkbs/calculator-service/issues)
with the label `bug` and a severity label. Mandatory content: affected version / commit, steps to reproduce
(ideally a `curl` command or failing test), expected and actual result, affected requirement ID.

A failing CI run on a PR is not recorded as a defect; it blocks the merge instead. A failing CI run on `main`
is always recorded as a defect.

## Severity Classification

| Severity | Definition |
|----------|------------|
| Critical | Wrong calculation result, crash, or security impact; no workaround |
| Major    | Main function impaired, e.g. wrong HTTP status code or missing error message; workaround exists |
| Minor    | Cosmetic or low impact, e.g. wording of an error message |

## Defect Lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Analysed
    Analysed --> InProgress
    Analysed --> Rejected
    InProgress --> Resolved
    Resolved --> Verified
    Resolved --> InProgress: retest failed
    Verified --> Closed
    Rejected --> Closed
```

On GitHub, `Resolved` corresponds to a merged PR that references the issue; `Verified` means a regression
test that reproduces the defect was added and passes in CI. Only the Test Manager closes defect issues.

## Known Anomalies

For release 1.0.0 there are no open defects. Known limitations (not defects):

- Results are IEEE 754 double-precision floating-point numbers, e.g. `0.1 + 0.2` returns
  `0.30000000000000004`. This is documented behaviour; clients needing decimal precision must not use the service.
- The API has no authentication (see OC-CALC-001, chapter 09).
- API authentication is not implemented (see OC-CALC-001, chapter 09).
