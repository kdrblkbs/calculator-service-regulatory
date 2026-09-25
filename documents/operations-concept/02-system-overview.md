# System Overview

<!-- INSTRUCTION
Purpose: Give the reader a sufficient understanding of the product to follow the operational chapters.
What to document:
- Intended use / business purpose of the product in one or two paragraphs.
- Users and user groups, expected number of users and usage pattern (e.g. office hours, 24/7).
- Criticality of the system: protection requirements for confidentiality, integrity, availability
  (e.g. normal / high / very high) with a short justification.
- External interfaces and dependencies (third-party services, identity provider, upstream/downstream systems).
- Component inventory: because the product spans multiple Git repositories, list every deployable component,
  its source repository and its owner. This table is the anchor for traceability across repositories.
-->

## Intended Use

calculator-service is a stateless HTTP/JSON service that evaluates the four basic arithmetic operations
(add, subtract, multiply, divide) on two numbers. It is intended to be called by internal applications
that need a central, tested calculation component. It does not store any data.

## Users and Usage Profile

| User group | Approx. number | Usage times | Notes |
|------------|----------------|-------------|-------|
| Internal client applications (machine-to-machine) | < 10 | 24/7 | expected load < 50 requests/s |
| Operations engineers | 1–2 | office hours | health checks, log analysis |

## Protection Requirements

| Objective       | Level  | Justification |
|-----------------|--------|---------------|
| Confidentiality | normal | No personal or confidential data is processed or stored; operands and results are not logged. |
| Integrity       | high   | Clients rely on correct results; a wrong result is not detectable by the client. Addressed by requirements REQ-001–REQ-007 and their tests. |
| Availability    | normal | Clients can retry; an outage of up to 4 hours during business days is tolerable. |

## Component Inventory

| Component | Repository | Artifact type | Owner team | Version in scope |
|-----------|------------|---------------|------------|------------------|
| calculator-service | [kdrblkbs/calculator-service](https://github.com/kdrblkbs/calculator-service) | container image (built from `Dockerfile`, base `gcr.io/distroless/static-debian12:nonroot`) | Demo team | 1.0.0 (`74d2279`) |
| Regulatory documentation | [kdrblkbs/calculator-service-regulatory](https://github.com/kdrblkbs/calculator-service-regulatory) | Markdown | Demo team | this document |

## External Interfaces and Dependencies

| Interface / Dependency | Direction | Protocol | Provider | Criticality |
|------------------------|-----------|----------|----------|-------------|
| `POST /api/v1/calculate` | inbound | HTTP/JSON (TLS terminated at reverse proxy) | – | high |
| `GET /healthz` | inbound | HTTP | – | medium (monitoring only) |
| GitHub (source, CI) | outbound (build time only) | HTTPS | GitHub | low at runtime, high for changes |
| Go toolchain / Go module proxy | build time only | HTTPS | Go project | low (no third-party modules used) |
