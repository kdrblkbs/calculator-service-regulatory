# Incident and Problem Management

<!-- INSTRUCTION
Purpose: Describe how disruptions and security events are detected, handled and learned from.
What to document:
- Incident classification (severity levels with examples) and response time targets.
- Incident process from detection to closure, including communication to users/customers.
- Security incidents and personal data breaches: reporting duties and deadlines to authorities
  (e.g. GDPR Art. 33: 72 h; NIS2: 24 h early warning; vigilance reporting for medical devices).
- Problem management: root cause analysis, post-mortems, feedback into development (link to issue tracker).
-->

## Severity Levels

| Severity | Definition | Example | Response time |
|----------|------------|---------|---------------|
| SEV1 | Service unavailable or returns wrong results | `/healthz` failing; wrong result for a valid request | 30 min (business hours) |
| SEV2 | Service degraded, workaround exists | p95 latency > 1 s; elevated 5xx rate | 2 h |
| SEV3 | Minor impairment | misleading error message | next business day |

A wrong calculation result is always SEV1, because integrity has protection level "high" (chapter 02).

## Incident Process

```mermaid
flowchart LR
    detect[Detect] --> classify[Classify] --> respond[Respond & mitigate] --> resolve[Resolve] --> review[Post-incident review]
```

1. **Detect** – alert from monitoring (chapter 05) or report from a client team.
2. **Classify** – assign severity; open an issue in `kdrblkbs/calculator-service` with label `incident`.
3. **Respond & mitigate** – restart container or roll back to the previous release (chapter 08);
   inform affected client teams for SEV1/SEV2.
4. **Resolve** – fix via the normal or emergency change process.
5. **Post-incident review** – for SEV1/SEV2 within 5 business days; results documented in the issue.

## Regulatory Reporting Duties

| Event type | Authority / recipient | Deadline | Responsible |
|------------|-----------------------|----------|-------------|
| Personal data breach (e.g. reverse proxy access logs leaked) | competent data protection supervisory authority (GDPR Art. 33) | 72 h after becoming aware | Service Owner with data protection officer |
| Security incident affecting clients | client teams | 24 h | Service Owner |

## Problem Management

Recurring incidents or incidents with unknown root cause get a separate issue labelled `problem`. The root
cause analysis must result in either a code change with a regression test referencing the affected
requirement ID, or a documented decision to accept the risk.
