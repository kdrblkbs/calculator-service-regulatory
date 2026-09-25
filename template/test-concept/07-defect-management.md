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

{{Tool, project, mandatory fields (steps to reproduce, version, environment, severity).}}

## Severity Classification

| Severity | Definition |
|----------|------------|
| Critical | Safety, security or data integrity affected; no workaround |
| Major    | Main function impaired; workaround exists |
| Minor    | Cosmetic or low impact |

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

## Known Anomalies

{{How remaining defects are assessed and documented in the release notes / test report.}}
