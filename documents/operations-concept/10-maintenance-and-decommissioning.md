# Maintenance and Decommissioning

<!-- INSTRUCTION
Purpose: Cover the end of the lifecycle and long-term maintenance.
What to document:
- Lifecycle of the product and its dependencies (end-of-life dates of runtime, OS, database).
- Planned maintenance activities beyond routine tasks (e.g. major upgrades).
- Decommissioning: data migration or export, secure deletion, archiving obligations and retention periods,
  notification of users.
-->

## Dependency Lifecycle

| Dependency | Version | End of support | Planned action |
|------------|---------|----------------|----------------|
| Go toolchain | 1.27.1 | when Go 1.29 is released (Go supports the two latest major releases) | upgrade to each new Go major release within 3 months |
| Base image `gcr.io/distroless/static-debian12` | Debian 12 | follows Debian 12 security support | switch to the next Debian based distroless image when available |
| GitHub Actions `actions/checkout`, `actions/setup-go` | v4, v5 | vendor-defined | update on deprecation notices |

## Decommissioning

1. Announce the shutdown to all client teams at least 3 months in advance.
2. Stop and remove the container and image; remove the reverse proxy route and DNS entry.
3. No application data needs to be migrated or deleted (stateless service).
4. Logs are deleted automatically at the end of their retention period (chapter 05).
5. Archive the GitHub repositories (read-only) to keep source, test evidence and this documentation.
