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

| System | Access | Granted by | Review |
|--------|--------|------------|--------|
| GitHub repositories (private) | write access for team members only | Service Owner | quarterly |
| Production host | SSH key-based, operations engineers only | Service Owner | quarterly |
| Central log store | operations engineers only | Service Owner | quarterly |

Leavers lose access on their last working day. Changes to `main` are made only through pull requests (team rule;
enforcing it with GitHub branch protection is planned).

**API access:** the calculator API itself has **no authentication**. This is acceptable because it processes
no confidential data (chapter 02) and is only reachable from the internal network through the reverse proxy,
which enforces rate limiting. This assumption must be re-assessed if the service is exposed to the internet.

## Vulnerability and Patch Management

The service has no third-party Go module dependencies; the attack surface consists of the Go standard
library, the distroless base image and the host.

| Severity (CVSS) | Patch deadline |
|-----------------|----------------|
| Critical (≥ 9.0) | 72 h |
| High (7.0–8.9)   | 14 days |
| Medium / Low     | next monthly rebuild |

Sources: Go security announcements, `govulncheck` (to be added to CI), image scanning of the built image
(to be added to CI).

Built-in hardening: container runs as non-root on a distroless image without shell; request size limited to
1 KiB (REQ-011); HTTP timeouts configured; strict JSON parsing rejects unknown fields (REQ-008).

## Secrets and Key Management

The service needs no secrets. The only secret in the setup is the TLS private key of the reverse proxy,
which is managed by the ACME client on the host and readable only by the proxy process.

## Data Protection

- In transit: TLS between clients and reverse proxy; plain HTTP only on the host loopback interface.
- At rest: the service stores nothing. Logs are retained as defined in chapter 05.
- The service does not log operands, results or client IP addresses; the reverse proxy access log is the only
  place with personal data (IP addresses) and has a 30-day retention.
