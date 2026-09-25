# Change and Release Management

<!-- INSTRUCTION
Purpose: Show that changes to production are controlled, tested and traceable.
What to document:
- Change categories (standard / normal / emergency) and their approval requirements.
- Release process across the component repositories: how versions are tagged, which combination of
  component versions forms a product release, and how that combination is recorded (e.g. release manifest).
- Deployment method (CI/CD pipeline, manual steps), rollback procedure.
- Link to the test concept: which test evidence is required before a release is approved.
- Configuration management: where configuration lives and how it is versioned.
-->

## Change Categories

| Category | Description | Approval |
|----------|-------------|----------|
| Standard | Pre-approved, low risk (e.g. patch within maintenance window) | {{none, logged}} |
| Normal | Planned change | {{service owner}} |
| Emergency | Fix for SEV1/SEV2 incident | {{on-call lead, retrospective review}} |

## Release Composition

| Product release | Component | Repository | Version / tag |
|-----------------|-----------|------------|---------------|
| {{2026.3}} | {{backend-api}} | {{product-backend}} | {{v2.1.3}} |

## Deployment and Rollback

{{Pipeline description, deployment strategy (e.g. blue/green), rollback procedure.}}

## Release Approval

{{Required evidence before go-live, reference to the test concept exit criteria.}}
