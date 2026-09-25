# Backup, Recovery and Business Continuity

<!-- INSTRUCTION
Purpose: Demonstrate that data and service can be restored within agreed limits.
What to document:
- RTO and RPO per component, derived from the availability protection requirement (chapter 02).
- Backup scope, method, frequency, retention and storage location (incl. off-site / immutable copies).
- Restore procedure and how often restores are tested; where test evidence is stored.
- Disaster recovery / business continuity: scenarios (e.g. data centre loss, ransomware),
  fallback and manual workarounds for users.
-->

## Recovery Objectives

| Component | RTO | RPO |
|-----------|-----|-----|
| {{database}} | {{4 h}} | {{15 min}} |
| {{stateless services}} | {{1 h}} | {{n/a}} |

## Backup Concept

| Data | Method | Frequency | Retention | Location |
|------|--------|-----------|-----------|----------|
| {{database}} | {{snapshot + WAL archiving}} | {{continuous / daily}} | {{30 days}} | {{second region, immutable}} |

## Restore Tests

{{Frequency of restore tests, procedure, where evidence is stored.}}

## Disaster Recovery Scenarios

| Scenario | Impact | Recovery strategy | Workaround for users |
|----------|--------|-------------------|----------------------|
| {{Loss of primary region}} | {{service down}} | {{failover to secondary region}} | {{paper-based process}} |
