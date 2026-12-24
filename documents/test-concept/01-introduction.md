# Introduction

<!-- INSTRUCTION
Purpose: State why and against what the product is tested.
What to document:
- Purpose of the test concept (planning of verification and validation activities for a release).
- Applicable regulatory and normative framework, e.g. ISO/IEC/IEEE 29119-3 (test documentation),
  IEC 62304 §5.5–5.7 (unit, integration and system testing of medical device software), ISO 13485 §7.3.6/7.3.7
  (design verification / validation), ISO/IEC 25010 (quality characteristics).
- Test basis: which requirement specifications, risk analysis and architecture documents the tests are derived from.
- Terms and abbreviations.
-->

## Purpose

This test concept defines how calculator-service 1.0.0 is verified against its software requirements:
what is tested, on which test levels, in which environment, and which criteria must be met before the
release may go live (see operations concept OC-CALC-001, chapter 08 "Release Approval").

## Regulatory and Normative Framework

| Standard / Regulation | Relevant clauses | Addressed in chapter |
|-----------------------|----------------------|----------------------|
| ISO/IEC/IEEE 29119-3:2021 | Test plan | all |
| ISO/IEC 27001:2022 | A.8.29 security testing in development and acceptance, A.8.33 test information | 03, 04 |
| ISO/IEC 25010:2023 | quality characteristics | 02 |

## Test Basis

| Document | ID / Version | Location |
|----------|--------------|----------|
| Software requirements | REQ-001 – REQ-012 at `74d2279` | [REQUIREMENTS.md](https://github.com/kdrblkbs/calculator-service/blob/74d2279/REQUIREMENTS.md) |
| API description | README at `74d2279` | [README.md](https://github.com/kdrblkbs/calculator-service/blob/74d2279/README.md) |
| Operations concept | OC-CALC-001 v1.0 | [documents/operations-concept/](../operations-concept/) |

## Terms and Abbreviations

| Term | Definition |
|------|------------|
| SUT | System under test – calculator-service |
| Build tag `integration` | Go build constraint; integration tests only compile and run with `-tags integration` |
| `httptest` | Go standard library package for testing HTTP handlers in-process | 

## Regulatory and Normative Framework

| Standard / Regulation | Relevant clauses | Addressed in chapter |
|-----------------------|------------------|----------------------|
| ISO/IEC/IEEE 29119-3:2021 | Test plan | all |
| ISO/IEC 27001:2022 | A.8.29 security testing in development and acceptance, A.8.33 test information | 03, 04 |
| ISO/IEC 25010:2023 | quality characteristics | 02 |

## Test Basis

| Document | ID / Version | Location |
|----------|--------------|----------|
| Software requirements | REQ-001 – REQ-012 at `74d2279` | [REQUIREMENTS.md](https://github.com/kdrblkbs/calculator-service/blob/74d2279/REQUIREMENTS.md) |
| API description | README at `74d2279` | [README.md](https://github.com/kdrblkbs/calculator-service/blob/74d2279/README.md) |
| Operations concept | OC-CALC-001 v1.0 | [documents/operations-concept/](../operations-concept/) |

## Terms and Abbreviations

| Term | Definition |
|------|------------|
| SUT | System under test – calculator-service |
| Build tag `integration` | Go build constraint; integration tests only compile and run with `-tags integration` |
| `httptest` | Go standard library package for testing HTTP handlers in-process |
