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
| calculator-service (stateless container) | 4 h | n/a – no persistent data |
| Source code and CI configuration | 1 business day | 0 (Git, hosted on GitHub, local clones) |
| Logs | 1 business day | 24 h |

## Backup Concept

calculator-service stores no data, so there is no application data to back up. Recovery means
rebuilding and restarting the container from a known version of the source code.

| Data | Method | Frequency | Retention | Location |
|------|--------|-----------|-----------|----------|
| Source code, history, documentation | Git (GitHub) plus local clones of developers | on every push | unlimited | GitHub, developer workstations |
| Container image | rebuilt reproducibly from the release commit | per release | last 3 images kept on host | production host |
| Central log store | log store snapshots | daily | 30 days | separate storage |

## Restore Tests

A restore of the service is a redeployment from a release commit (see chapter 08). This is exercised with
every release on staging. Once a year, a full rebuild of a fresh host from scratch is performed and the time
needed is recorded as evidence in an issue in `kdrblkbs/calculator-service`.

## Disaster Recovery Scenarios

| Scenario | Impact | Recovery strategy | Workaround for users |
|----------|--------|-------------------|----------------------|
| Container crash | short outage | Docker restart policy `unless-stopped` | client retry |
| Loss of production VM | service down | provision new VM, `docker build` from release commit, start container, switch DNS | clients compute locally or retry later |
| GitHub unavailable | no changes possible, service keeps running | build from local clone if an emergency fix is needed | none needed |
| Compromised host | possible manipulation of results | isolate host, rebuild on new VM from trusted source, incident process (chapter 07) | service suspended until rebuilt |
