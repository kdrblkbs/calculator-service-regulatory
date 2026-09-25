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
| SEV1 | Service unavailable or data integrity at risk | {{production down}} | {{15 min}} |
| SEV2 | Major function impaired, workaround exists | {{…}} | {{1 h}} |
| SEV3 | Minor impairment | {{…}} | {{next business day}} |

## Incident Process

```mermaid
flowchart LR
    detect[Detect] --> classify[Classify] --> respond[Respond & mitigate] --> resolve[Resolve] --> review[Post-incident review]
```

{{Describe each step, tools and communication channels.}}

## Regulatory Reporting Duties

| Event type | Authority / recipient | Deadline | Responsible |
|------------|-----------------------|----------|-------------|
| {{Personal data breach}} | {{supervisory authority}} | {{72 h}} | {{DPO}} |

## Problem Management

{{How root causes are analysed and fed back into development.}}
