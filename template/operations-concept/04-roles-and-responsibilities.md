# Roles and Responsibilities

<!-- INSTRUCTION
Purpose: Make clear who is accountable for which operational task.
What to document:
- Operational roles (e.g. service owner, operations engineer, on-call, security officer, DPO, external provider).
- A RACI matrix for the key operational activities described in this document.
- Support model: support levels (1st/2nd/3rd level), service hours, escalation path and contact channels.
Guidance: Name roles, not persons. Keep the mapping of persons to roles in a separate, access-controlled register
and reference it here.
-->

## Roles

| Role | Description | Staffed by |
|------|-------------|------------|
| Service Owner | Accountable for the service and its SLAs | {{team / org unit}} |
| Operations Engineer | Runs day-to-day operations | {{team}} |
| Security Officer | Oversees information security | {{org unit}} |

## RACI Matrix

| Activity | Service Owner | Operations | Development | Security Officer |
|----------|---------------|------------|-------------|------------------|
| Deploy release to production | A | R | C | I |
| Incident handling | A | R | C | I |
| Access reviews | A | R | – | C |
| Backup restore test | I | R | – | I |

## Support Model

| Level | Responsibility | Service hours | Contact |
|-------|----------------|---------------|---------|
| 1st | {{ticket intake, known errors}} | {{Mon–Fri 08–18}} | {{channel}} |
| 2nd | {{operations analysis}} | {{…}} | {{…}} |
| 3rd | {{development / vendor}} | {{…}} | {{…}} |
