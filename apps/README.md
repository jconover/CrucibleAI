# `apps/`

The three first-party services that make up the CrucibleAI platform.

| App | Language | Purpose |
|---|---|---|
| [control-plane](control-plane) | Python 3.12 / FastAPI | Model registry, deployment orchestration, OIDC-backed auth. |
| [inference-gateway](inference-gateway) | Rust (stable) / Axum + Tower | Reverse proxy in front of model runtimes: auth, rate limiting, token accounting, streaming. |
| [frontend](frontend) | TypeScript / React 18 / Vite | Operator UI — catalog, deploy wizard, playground, dashboards. |

Each app has its own README, Taskfile, and CI lane. Cross-cutting concerns
(auth, metrics naming, logging conventions) are documented once in
[docs/architecture](../docs/architecture) so services stay consistent.

## Relationships

- The **frontend** talks only to the **control-plane** HTTP API (for CRUD /
  orchestration) and to the **inference-gateway** (for the playground).
- The **control-plane** reconciles Kubernetes resources (Deployments,
  StatefulSets, Services, Argo `Application`s) — it never proxies inference
  requests.
- The **inference-gateway** is the only service on the hot path. Every
  optimization (connection pooling, caching, streaming) goes there.

## Local dev

Each app's README has the canonical setup. From the repo root:

```bash
task control-plane:test
task gateway:test
task frontend:test
```
