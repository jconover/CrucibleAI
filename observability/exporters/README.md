# `observability/exporters/`

Custom Prometheus exporters that aren't covered by upstream projects.

> Status: **Phase 0 stub**. Exporter code lands in Phase 5.

## Planned exporters

### gpu-exporter

A thin wrapper around [`nvidia-dcgm-exporter`](https://github.com/NVIDIA/dcgm-exporter)
that joins GPU metrics with Kubernetes workload context:

- Adds `crucibleai_model`, `crucibleai_runtime`, and `crucibleai_tenant`
  labels sourced from pod labels via the Kubernetes downward API.
- Re-exports a curated subset of DCGM metrics (`DCGM_FI_DEV_GPU_UTIL`,
  `DCGM_FI_DEV_FB_USED`, `DCGM_FI_DEV_POWER_USAGE`, etc.) so downstream
  dashboards don't need to know DCGM IDs.

Runs as a DaemonSet on GPU-taint-tolerant nodes.

### token-exporter

Sidecars the inference gateway; keeps an in-memory counter of prompt and
completion tokens per tenant+model and exposes them at `/metrics`:

- `crucibleai_tokens_total{kind="prompt|completion", tenant, model, runtime}`
- `crucibleai_token_cost_usd_total{tenant, model, runtime}` (derived
  via a configurable price table).
- `crucibleai_first_token_latency_seconds_bucket{model, runtime}` (histogram).

Exposed as a separate process so the gateway's perf profile isn't poisoned
by metric-cardinality decisions.

## Build & deploy

Each exporter ships as its own container with an `apps/<name>/` crate (Rust
for token-exporter, Go for gpu-exporter). SBOM via syft, signed with cosign,
deployed via a Helm chart in [`deploy/helm`](../../deploy/helm) and an Argo
CD Application in [`gitops/platform`](../../gitops/platform).
