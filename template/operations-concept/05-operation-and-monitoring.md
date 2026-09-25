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
| Availability (monthly) | {{99.5 %}} |
| Planned maintenance window | {{Sun 02:00–04:00 CET}} |

## Routine Tasks

| Task | Frequency | Responsible | Runbook |
|------|-----------|-------------|---------|
| Apply OS / base image patches | {{monthly}} | Operations | {{link}} |
| Review security logs | {{weekly}} | Operations | {{link}} |
| Renew TLS certificates | {{automated, checked monthly}} | Operations | {{link}} |

## Monitoring and Alerting

| What | Tool | Threshold | Alert to |
|------|------|-----------|----------|
| {{API error rate}} | {{Prometheus}} | {{> 2 % over 5 min}} | {{on-call}} |
| {{Disk usage}} | {{…}} | {{> 80 %}} | {{operations}} |

## Logging

| Log source | Storage | Retention | Integrity protection |
|------------|---------|-----------|----------------------|
| {{application audit log}} | {{central log store}} | {{10 years}} | {{WORM storage}} |
