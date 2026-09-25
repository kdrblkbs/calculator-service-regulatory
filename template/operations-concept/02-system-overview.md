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

{{Short description of what the product does and for whom.}}

## Users and Usage Profile

| User group | Approx. number | Usage times | Notes |
|------------|----------------|-------------|-------|
| {{e.g. clinicians}} | {{500}} | {{24/7}} | {{peak 07:00–09:00}} |

## Protection Requirements

| Objective       | Level | Justification |
|-----------------|-------|---------------|
| Confidentiality | {{high}} | {{processes personal data}} |
| Integrity       | {{high}} | {{wrong data may lead to wrong decisions}} |
| Availability    | {{normal}} | {{manual fallback process exists}} |

## Component Inventory

| Component | Repository | Artifact type | Owner team | Version in scope |
|-----------|------------|---------------|------------|------------------|
| {{frontend}} | {{git@…/product-frontend.git}} | {{container image}} | {{team}} | {{1.4.0}} |
| {{backend-api}} | {{git@…/product-backend.git}} | {{container image}} | {{team}} | {{2.1.3}} |
| {{infrastructure}} | {{git@…/product-infra.git}} | {{Terraform / Helm}} | {{team}} | {{tag}} |

## External Interfaces and Dependencies

| Interface / Dependency | Direction | Protocol | Provider | Criticality |
|------------------------|-----------|----------|----------|-------------|
| {{Identity provider}} | {{inbound auth}} | {{OIDC}} | {{vendor}} | {{high}} |
