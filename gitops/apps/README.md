# `gitops/apps/`

Argo CD `Application`s for the three first-party services.

> Status: **Phase 0 stub**. Applications land as each service is built.

| Application | Chart | Rollout strategy | SLO gate |
|---|---|---|---|
| `control-plane` | `deploy/helm/control-plane` | Rolling update | Readiness + smoke job |
| `inference-gateway` | `deploy/helm/inference-gateway` | Argo Rollouts canary: 10 → 30 → 60 → 100 | p95 overhead < 5 ms, 5xx rate < 0.1% |
| `frontend` | `deploy/helm/frontend` | Rolling update | Readiness + Lighthouse CI smoke |

All three reference chart paths in *this* repo; Argo CD renders with
`helm template` and applies via its own service account inside each
cluster. Image tags are updated only by the `crucibleai-images[bot]` PR
flow — see [`../README.md`](../README.md).
