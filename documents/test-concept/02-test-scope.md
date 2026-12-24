# Test Scope and Test Items

<!-- INSTRUCTION
Purpose: Define precisely what is tested and what is not.
What to document:
- Test items: every component (and its repository and version) of the release under test.
  Reuse the component inventory from the operations concept, chapter 02.
- Features to be tested, grouped e.g. by requirement area.
- Features NOT to be tested, each with a justification (e.g. unchanged since last release and covered by
  regression suite, third-party component validated by supplier).
- Quality characteristics in scope (functional suitability, security, performance, usability, …).
-->

## Test Items

| Component | Repository | Version / commit | Changed since last release |
|-----------|------------|------------------|----------------------------|
| `internal/calc` – arithmetic | kdrblkbs/calculator-service | `74d2279` | yes (first release) |
| `internal/api` – HTTP handler, logging | kdrblkbs/calculator-service | `74d2279` | yes (first release) |
| `cmd/calculator` – server, configuration, shutdown | kdrblkbs/calculator-service | `74d2279` | yes (first release) |
| `Dockerfile` – container image | kdrblkbs/calculator-service | `74d2279` | yes (first release) |

## Features to Be Tested

| Feature / requirement area | Requirement IDs | Risk class |
|----------------------------|-----------------|------------|
| Arithmetic operations | REQ-001 – REQ-004 | high (integrity, chapter 02 of OC-CALC-001) |
| Error handling for invalid calculations | REQ-005 – REQ-007 | high |
| HTTP/JSON API and input validation | REQ-008, REQ-011 | medium |
| Operability: health check, logging, graceful shutdown | REQ-009, REQ-010, REQ-012 | medium |

## Features Not to Be Tested

| Feature | Justification |
|---------|---------------|
| Performance / load (service level: p95 < 100 ms) | Not tested for release 1.0.0: expected load is low (< 50 requests/s) and the service does no I/O. Accepted risk; a load test is planned before any increase of expected load. |
| Container image in CI | The image build is not part of CI. It is verified manually for this release (build and smoke test of `/healthz` and `/api/v1/calculate`, 2026-09-25). Adding it to CI is planned. |
| Reverse proxy, TLS, rate limiting | Not part of the product; configured and checked as part of the operations setup. |
| API authentication | Not part of the product; configured and checked as part of the operations setup. | 

## Quality Characteristics in Scope

Functional suitability (correctness, completeness), reliability (graceful shutdown, input validation),
security (input limits, strict parsing), maintainability (lint, coverage).
