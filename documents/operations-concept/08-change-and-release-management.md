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
| Standard | Rebuild of the image for base image / Go patch releases without code change | none, logged in the deployment issue |
| Normal | Any change to code, tests, Dockerfile or CI | PR review and merge by the Service Owner; CI must pass |
| Emergency | Fix for SEV1/SEV2 incident | Operations may deploy after CI passes; PR review within 2 business days |

## Release Composition

calculator-service consists of a single repository. A release is a commit on `main` tagged `vX.Y.Z`.

| Product release | Component | Repository | Version / tag |
|-----------------|-----------|------------|---------------|
| 1.0.0 | calculator-service | kdrblkbs/calculator-service | `74d2279` (tag `v1.0.0` to be created on go-live) |

## Deployment and Rollback

All changes reach `main` only through pull requests. The CI workflow runs lint, unit tests and integration
tests on every PR and on every push to `main`.

Deployment (manual, performed by Operations):

```sh
git fetch --tags && git checkout vX.Y.Z
docker build -t calculator-service:vX.Y.Z .
docker stop calculator && docker rm calculator
docker run -d --name calculator --restart unless-stopped -p 127.0.0.1:8080:8080 calculator-service:vX.Y.Z
curl -fsS localhost:8080/healthz
```

On `docker stop` the service receives SIGTERM and finishes in-flight requests before exiting (REQ-012), so
deployments do not drop requests that have already been accepted.

**Rollback:** start the previous image tag (the last 3 images are kept on the host) with the same
`docker run` command.

## Release Approval

A release may be deployed to production only when the exit criteria of the test concept TC-CALC-001
(chapter 06) are met, in particular: CI green on the release commit and no open critical/major defects.
