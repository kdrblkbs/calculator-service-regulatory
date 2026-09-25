# Introduction

<!-- INSTRUCTION
Purpose: Explain why this operations concept exists and what it covers.
What to document:
- Purpose of the document (how the product is operated safely and reliably in production).
- Scope: which components, environments (production, staging, …) and sites are covered – and which are explicitly not.
- Target audience (operations team, support, security officer, auditors).
- Applicable regulatory and normative framework (e.g. ISO/IEC 27001, ISO/IEC 20000-1, BSI IT-Grundschutz,
  IEC 62304 / IEC 82304-1 for medical software, NIS2, contractual SLAs).
- Terms and abbreviations used throughout the document.
-->

## Purpose

This document describes how calculator-service is deployed, operated, monitored, recovered and eventually
decommissioned, so that the service is run reliably and in line with the controls listed below.

> **Demo note:** calculator-service is a demonstration product. The source code, tests and CI described here
> are real; the production environment (host, reverse proxy, monitoring tool) is an assumed reference
> setup and is marked as such where relevant.

## Scope

**In scope:** the calculator-service container, its production and staging environments, the reverse proxy
in front of it, CI/CD, logging and monitoring.

**Out of scope:** API clients consuming the service, the GitHub platform itself (operated by GitHub),
the underlying hypervisor / hosting provider infrastructure.

## Target Audience

Service owner, operations engineers, developers of calculator-service, information security officer, auditors.

## Regulatory and Normative Framework

| Standard / Regulation | Relevant clauses | How this document contributes |
|-----------------------|------------------|-------------------------------|
| ISO/IEC 27001:2022 | A.5.24–A.5.28 incident management, A.8.8 technical vulnerabilities, A.8.13 backup, A.8.15 logging, A.8.16 monitoring, A.8.32 change management | chapters 05–09 |
| ISO/IEC 20000-1:2018 | 8.2 service level management, 8.5 change & release, 8.6 incident management | chapters 05, 07, 08 |
| GDPR | Art. 32 security of processing, Art. 33 breach notification | chapters 07, 09 (reverse proxy access logs contain IP addresses) |

## Terms and Abbreviations

| Term | Definition |
|------|------------|
| RTO  | Recovery Time Objective – maximum tolerable downtime after an incident |
| RPO  | Recovery Point Objective – maximum tolerable data loss measured in time |
| CI   | Continuous Integration (GitHub Actions workflow `ci` in the product repository) |
| SIGTERM | Unix signal used to request a graceful stop of the process |
