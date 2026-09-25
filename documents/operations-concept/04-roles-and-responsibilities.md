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
| Service Owner | Accountable for the service, its SLAs and this document | Demo team lead |
| Operations Engineer | Deployment, monitoring, incident response | Demo team |
| Developer | Implementation, tests, bug fixes in calculator-service | Demo team |
| Security Officer | Oversees information security, reviews incidents with security impact | Demo team lead |

> **Demo note:** in this demo all roles are held by one person. In a real setup, at least the
> developer and the approver of production changes must be different people (separation of duties).

## RACI Matrix

| Activity | Service Owner | Operations | Development | Security Officer |
|----------|---------------|------------|-------------|------------------|
| Approve and merge changes (PR) | A | I | R | C |
| Deploy release to production | A | R | C | I |
| Incident handling | A | R | C | I |
| Vulnerability remediation | A | R | R | C |
| Access reviews (GitHub, host) | A | R | – | C |
| Update this document | A/R | C | C | C |

## Support Model

| Level | Responsibility | Service hours | Contact |
|-------|----------------|---------------|---------|
| 1st | Receive incident reports from client teams, check `/healthz` and logs | Mon–Fri 08:00–18:00 CET | issue in `kdrblkbs/calculator-service` |
| 2nd | Operations analysis, restart / rollback | Mon–Fri 08:00–18:00 CET | on-call operations engineer |
| 3rd | Code-level analysis and fixes | Mon–Fri 08:00–18:00 CET | development |
