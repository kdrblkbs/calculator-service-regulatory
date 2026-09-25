# Security and Access Management

<!-- INSTRUCTION
Purpose: Describe the operational security controls.
What to document:
- Access management: how operational access is granted, reviewed and revoked (joiner/mover/leaver),
  privileged access, break-glass accounts.
- Authentication (MFA, SSO) for operators and end users.
- Vulnerability and patch management: scanning of images/dependencies, patch SLAs per severity.
- Secrets and key management.
- Data protection measures: encryption at rest and in transit, data retention and deletion.
-->

## Access Management

{{Process for granting, reviewing (e.g. quarterly) and revoking access.}}

## Vulnerability and Patch Management

| Severity (CVSS) | Patch deadline |
|-----------------|----------------|
| Critical (≥ 9.0) | {{72 h}} |
| High (7.0–8.9)   | {{14 days}} |
| Medium / Low     | {{next regular release}} |

## Secrets and Key Management

{{Tooling, rotation intervals, access control.}}

## Data Protection

{{Encryption, retention periods, deletion concept.}}
