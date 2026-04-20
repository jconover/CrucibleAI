# `observability/`

Metrics, logs, traces, dashboards, alerts. Everything in git; nothing clicked
into place through the Grafana UI.

> Status: **Phase 0 stub**. Real rules, dashboards, and exporters land in
> Phase 5.

## Stack

- **Metrics**: Prometheus (Operator-managed on every cluster). Thanos for
  long-term storage on the homelab and cross-cluster query. Managed
  Prometheus on GCP, AMP on AWS are optional targets.
- **Logs**: structured JSON via `tracing` (Rust) and `structlog` (Python);
  Loki in the homelab; CloudWatch / Cloud Logging in the cloud envs
  forwarded to a central Loki via Promtail.
- **Traces**: OpenTelemetry SDKs in every service; OTel Collector sidecar
  fans out to Tempo (homelab) / X-Ray / Cloud Trace.
- **Dashboards**: Grafana, provisioned from JSON-in-git under
  [`grafana/dashboards`](grafana/dashboards).
- **Alerts**: Prometheus rule files under [`prometheus/alerts`](prometheus/alerts)
  fire into Alertmanager; routes go to PagerDuty (prod) and Slack (dev).

## Observability conventions

Every service emits:

- **RED** metrics — rate, errors, duration — labelled by service, route,
  upstream.
- **USE** metrics for resources — utilization, saturation, errors —
  especially GPUs (via the token exporter and nvidia-dcgm).
- **Token metrics** (gateway-specific) — prompt tokens, completion tokens,
  tokens/sec, cost-per-1K-tokens, labelled by tenant + model + runtime.
- **OTel trace IDs** logged in structured events so logs and traces can be
  joined without a heavyweight log processor.

## SLOs

SLOs are defined in code and rendered to Prometheus recording rules +
multi-window multi-burn-rate alerts. Target state:

| Service | SLI | Objective |
|---|---|---|
| inference-gateway | Availability (non-5xx ÷ total) | 99.9% / 30d |
| inference-gateway | Latency (p95 overhead) | < 5 ms / 30d |
| control-plane | Availability | 99.5% / 30d |
| model runtimes | First-token latency p95 | < 2 s / 30d (per model) |
| model runtimes | Token throughput p50 | model-specific, declared on deploy |

Burn-rate alerts use the Google SRE workbook shape (1h/5m for fast burn,
6h/30m for slow burn).

## Exporters

See [`exporters/`](exporters) for custom exporters that aren't covered by
upstream projects:

- **GPU exporter** — thin wrapper around nvidia-dcgm-exporter that adds
  model-affinity labels so GPU metrics can be joined against per-model
  throughput.
- **Token exporter** — sidecars the inference gateway; exposes per-tenant
  / per-model token counters and cost derivations.
