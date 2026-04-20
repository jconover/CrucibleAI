# `docs/api/`

Published API references. Regenerated from source on every release; hand-
written prefaces explain invariants, versioning, and deprecation policy.

> Status: **Phase 0 stub**. Generators wired per-service in their owning
> phase.

## Surfaces

| Source | Generator | Output |
|---|---|---|
| Control plane — FastAPI | built-in OpenAPI (`/openapi.json`) + [Redoc](https://redocly.com/) static build | `control-plane/` |
| Inference gateway — Rust | [`cargo doc`](https://doc.rust-lang.org/cargo/commands/cargo-doc.html) + [`utoipa`](https://crates.io/crates/utoipa) for the HTTP surface | `inference-gateway/` |
| Frontend — Storybook + TypeDoc | `pnpm build-storybook` + `typedoc` | `frontend/` |

## Versioning

- Control plane HTTP API: semantic versioning on the URL (`/v1`, `/v2`).
  Breaking changes land as a new major URL and must ship with a migration
  guide here.
- Gateway HTTP/streaming API: stays compatible with upstream TGI / vLLM
  OpenAI-compatible schemas wherever feasible; additions only.
- Deprecations: six-month window minimum; deprecation warnings emitted as
  response headers *and* `OTel` attributes so usage shows up in traces.
