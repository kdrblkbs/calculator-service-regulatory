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
| {{CI}} | {{unit, integration}} | {{ephemeral containers}} | {{pipeline}} |
| {{staging}} | {{system, acceptance}} | {{smaller sizing}} | {{infra repo, tag}} |

## Tools

| Purpose | Tool | Version | Validation required |
|---------|------|---------|---------------------|
| Test management | {{…}} | {{…}} | {{yes/no, justification}} |
| Defect tracking | {{…}} | {{…}} | {{…}} |

## Test Data

{{Origin of test data, anonymisation, synthetic data generation, data protection measures.}}
