# `gitops/runtimes/`

A single `ApplicationSet` that renders one Argo Application per deployed
model. The generator reads from a directory under
[`services/model-runtimes`](../../services/model-runtimes) so "deploy a new
model" is a matter of dropping a values file and merging a PR.

> Status: **Phase 0 stub**. `ApplicationSet` lands in Phase 2+.

## Generator shape (target)

- **Git directory generator** scans `services/model-runtimes/*/models/*.yaml`;
  each file maps to one Application.
- **Cluster generator** matrix-expands so each model lands on every cluster
  whose `crucibleai.io/profile` label allows the model (set in values).
- Chart source chosen per-values (`runtime: tgi` → `deploy/helm/model-runtime-tgi`).

## Rollout strategy

Every model uses **Argo Rollouts canary** with a Prometheus
`AnalysisTemplate`:

- `crucibleai_first_token_latency_seconds{quantile="0.95"}` under SLO.
- `crucibleai_upstream_error_ratio` under SLO.
- `DCGM_FI_DEV_GPU_UTIL` *not* saturated (prevents a bad model from
  starving GPUs under load-based canary).

Promotion is automatic when all three pass for the configured steady-state
window; otherwise the rollout aborts and rolls back.
