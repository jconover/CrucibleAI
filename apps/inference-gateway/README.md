# Inference gateway

High-throughput reverse proxy in front of model runtimes. Written in Rust
(Axum + Tower) because this is the one hot path in the platform and perf
regressions cost real money.

> Status: **Phase 0 stub**. Implementation lands in Phase 2.

## Responsibilities

- **Auth**: OIDC JWT validation, API-key fallback for service-to-service.
- **Rate limiting**: Redis-backed token bucket keyed by tenant + model.
- **Token accounting**: per-request prompt/completion token counting; feeds
  cost-per-1K-tokens metrics.
- **Streaming**: SSE and WebSocket passthrough from TGI / vLLM upstreams.
- **Observability**: Prometheus metrics, OpenTelemetry traces, structured
  `tracing` logs.
- **Resilience**: circuit breakers, bounded queues, backpressure to callers.

## Non-responsibilities

- **No model loading.** That is the runtime's job.
- **No persistent state.** Redis holds only rate-limit counters and response
  caches; Mongo is owned by the control plane.

## Performance targets

| Metric | Target | Verified by |
|---|---|---|
| p50 overhead per request | < 1 ms | criterion bench |
| p99 overhead per request | < 5 ms | criterion bench |
| Sustained RPS (1 node, token-stream) | > 10,000 | criterion + `wrk` |
| Memory per 10k concurrent streams | < 2 GiB | `heaptrack` snapshot |

Regressions >5% against baseline block merge.

## Tech stack

- Rust stable (see `rust-toolchain.toml`)
- [axum](https://crates.io/crates/axum) + [tower](https://crates.io/crates/tower)
- [tokio](https://crates.io/crates/tokio) runtime
- [reqwest](https://crates.io/crates/reqwest) for upstream HTTP
- [deadpool-redis](https://crates.io/crates/deadpool-redis)
- [tracing](https://crates.io/crates/tracing) + [tracing-opentelemetry](https://crates.io/crates/tracing-opentelemetry)
- [metrics](https://crates.io/crates/metrics) + `metrics-exporter-prometheus`
- [criterion](https://crates.io/crates/criterion) for benches

## Local development

```bash
cargo fmt --all
cargo clippy --all-targets -- -D warnings
cargo test
cargo bench
```

Against a local TGI on `localhost:8080`:

```bash
cargo run --release -- --upstream http://localhost:8080 --listen 0.0.0.0:4000
```

## Deployment

- Dockerfile: [`Dockerfile`](Dockerfile) (Phase 2). Distroless base.
- Helm chart: [`deploy/helm/inference-gateway`](../../deploy/helm) (Phase 2).
- Argo Rollouts canary strategy with Prometheus `AnalysisTemplate` — see
  [gitops/apps](../../gitops/apps) (Phase 2).

## Troubleshooting

See [`docs/runbooks`](../../docs/runbooks).
