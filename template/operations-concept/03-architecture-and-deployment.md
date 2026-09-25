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
    user([User]) -->|HTTPS| lb[Load Balancer]
    lb --> fe[Frontend]
    fe --> api[Backend API]
    api --> db[(Database)]
    api --> idp[Identity Provider]
```

{{Replace the example diagram with the actual deployment view.}}

## Environments

| Environment | Purpose | Data | Regulated | Provisioned by |
|-------------|---------|------|-----------|----------------|
| {{dev}}     | {{development}} | {{synthetic}} | {{no}} | {{infra repo, tag}} |
| {{prod}}    | {{live operation}} | {{real}} | {{yes}} | {{infra repo, tag}} |

## Hosting and Data Residency

{{Provider, region, data centre certifications, data residency constraints.}}

## Capacity and Scaling

{{Sizing assumptions, scaling rules, known limits.}}
