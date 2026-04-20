# `deploy/helm/`

Helm charts for every CrucibleAI workload. One chart per service plus one
umbrella chart (`crucibleai-umbrella`) that pulls them together for reference
installs.

> Status: **Phase 0 stub**. Charts land with their owning service's phase.

## Conventions

- Chart API version `v2`.
- Values are strict: unknown keys fail `helm lint` via `values.schema.json`.
- Resources declare `resources.requests` **and** `resources.limits`. No
  unbounded containers.
- Probes (liveness, readiness, startup) are always set; no chart accepts
  `probes: null`.
- `podSecurityContext` and `securityContext` default to Pod Security
  Standards **restricted**: `runAsNonRoot: true`, `readOnlyRootFilesystem:
  true`, all capabilities dropped, seccomp `RuntimeDefault`.
- Every service emits Prometheus metrics; charts ship a `ServiceMonitor`
  that is enabled by default when `prometheus-operator` is installed.
- Every chart has a `NetworkPolicy` subchart or value — default-deny.

## Testing

Each chart has a `tests/` directory consumed by
[`helm unittest`](https://github.com/helm-unittest/helm-unittest). CI runs:

```bash
helm lint deploy/helm/<chart>
helm unittest deploy/helm/<chart>
helm template deploy/helm/<chart> | kubeconform --strict --summary
```
