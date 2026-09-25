# Operation and Monitoring

<!-- INSTRUCTION
Purpose: Describe regular operation of the system.
What to document:
- Service levels: availability target, maintenance windows, response and resolution times.
- Routine operational tasks and their frequency (e.g. certificate renewal, log review, patching).
- Monitoring: what is monitored (infrastructure, application health, business KPIs), with which tooling,
  thresholds and who gets alerted.
- Logging: which logs are kept, where, retention period, and protection against tampering.
- Links to runbooks for standard procedures.
-->

## Service Levels

| Metric | Target |
|--------|--------|
| Availability (monthly, business hours) | 99.0 % |
| Response time (p95, `POST /api/v1/calculate`) | < 100 ms |
| Planned maintenance window | Sun 02:00–04:00 CET |

## Routine Tasks

| Task | Frequency | Responsible | Runbook |
|------|-----------|-------------|---------|
| Rebuild image to pick up base image and Go security patches | monthly and on critical CVE | Operations | chapter 08 "Deployment and Rollback" |
| Review error logs (status ≥ 500) and rejected requests | weekly | Operations | filter JSON logs by `"status"` |
| Renew TLS certificate on reverse proxy | automated (ACME), checked monthly | Operations | reverse proxy documentation |
| Review Go version end-of-life | quarterly | Development | chapter 10 |

## Monitoring and Alerting

The service provides a liveness endpoint (`GET /healthz`, REQ-009) and one structured JSON log line per
request on stdout (REQ-010) with the fields `method`, `path`, `status` and `duration_ms`. It does not
expose metrics; the following monitoring is derived from these two sources.

| What | Tool | Threshold | Alert to |
|------|------|-----------|----------|
| Liveness | external HTTP probe on `/healthz` every 30 s | 3 consecutive failures | on-call operations engineer |
| Server errors | log query on `status >= 500` | > 1 % of requests in 5 min | operations |
| Latency | log query on `duration_ms` | p95 > 100 ms over 15 min | operations |
| Container restarts | Docker events | any restart | operations |

## Logging

| Log source | Storage | Retention | Integrity protection |
|------------|---------|-----------|----------------------|
| calculator-service request log (stdout, JSON) | central log store via Docker log driver | 90 days | append-only log store, access restricted to operations |
| Reverse proxy access log (contains client IP addresses) | central log store | 30 days (personal data minimisation) | as above |
| CI logs | GitHub Actions | 90 days (GitHub default) | managed by GitHub |

The service does not log request bodies, operands or results.
