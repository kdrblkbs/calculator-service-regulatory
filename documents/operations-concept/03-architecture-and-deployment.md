# Architecture and Deployment

<!-- INSTRUCTION
Purpose: Describe the runtime environment the product is operated in.
What to document:
- Deployment diagram (Mermaid is preferred so it stays diffable in Git) showing components,
  network zones and data flows.
- Environments (dev, test, staging, production) and their purpose; which are regulated.
- Hosting: on-premises / cloud provider, region, data residency constraints.
- Infrastructure as code: where it lives and how environments are provisioned reproducibly.
- Capacity and scaling assumptions (sizing, auto-scaling rules, known limits).
-->

## Deployment View

```mermaid
flowchart LR
    client([Client application]) -->|HTTPS :443| proxy[Reverse proxy<br/>TLS, rate limit]
    subgraph host[Linux VM – Docker]
        proxy -->|HTTP :8080| svc[calculator-service<br/>container, non-root]
        svc -->|JSON logs on stdout| logs[(Docker log driver<br/>→ central log store)]
    end
    probe[External HTTP probe] -->|GET /healthz| proxy
```

The service is a single, stateless Go binary in a distroless container running as a non-root user. It listens
on the port given in `PORT` (default `8080`) and is only reachable through the reverse proxy, which terminates
TLS and applies rate limiting. *(Reference setup – demo assumption.)*

## Environments

| Environment | Purpose | Data | Regulated | Provisioned by |
|-------------|---------|------|-----------|----------------|
| CI | build, lint, unit and integration tests | synthetic test inputs | no | GitHub Actions workflow `.github/workflows/ci.yml` |
| staging | system test, release verification | synthetic | no | same Docker setup as production, separate VM |
| production | live operation | real client requests (no stored data) | yes | Docker on Linux VM |

## Hosting and Data Residency

Assumed: a Linux VM with Docker at an EU-based hosting provider. No data is persisted by the service; the
only data at rest are logs (see chapter 05), which remain in the EU.

## Capacity and Scaling

- Stateless: horizontal scaling by starting additional containers behind the reverse proxy.
- One container (0.5 vCPU, 64 MiB RAM) is sufficient for the expected load (< 50 requests/s).
- Built-in limits: request bodies > 1 KiB are rejected (REQ-011); server read timeout 10 s, write timeout 10 s,
  header read timeout 5 s.
- No load test has been performed yet (see test concept TC-CALC-001, chapter 02).
