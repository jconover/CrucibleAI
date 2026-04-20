# Control plane

FastAPI service that owns the model lifecycle: registry CRUD, deployment
manifests, rollout orchestration via the Kubernetes API, and experiment
metadata. Backed by MongoDB; fronted by OIDC (Keycloak-compatible).

> Status: **Phase 0 stub**. Implementation lands in Phase 1.

## Responsibilities

- Model registry (name, version, framework, artifact location, metadata).
- Deployment manifests (target cluster, runtime, scaling profile).
- Rollout orchestration — creates/updates Argo CD `Application` CRs in the
  GitOps repo tree via a bot-committed PR flow.
- Experiment tracking hooks (link runs to deployed models).
- Audit log of every platform mutation.

## Non-responsibilities

- **No hot path.** Inference never flows through the control plane.
- **No cloud credentials in-process.** All cloud API access goes through
  IRSA / Workload Identity; on OKD via projected service account tokens.

## Tech stack

- Python 3.12 (see `.python-version`)
- [uv](https://docs.astral.sh/uv/) for dependency management
- FastAPI + Pydantic v2
- Motor (async MongoDB driver)
- `kubernetes-asyncio` client
- `structlog` + OpenTelemetry SDK
- pytest + testcontainers-python for integration tests

## Local development

```bash
# one-time
uv sync

# run the API (Phase 1)
uv run uvicorn crucible_control_plane.main:app --reload

# tests
uv run pytest

# lint (ruff + mypy)
task control-plane:lint
```

Dependencies (Mongo, Redis, Keycloak, OTel collector) start via
`docker compose -f deploy/compose/dev.yaml up` — wired in Phase 1.

## Configuration

12-factor. All config via environment variables, documented in
`src/crucible_control_plane/settings.py` (Phase 1).

## Deployment

- Dockerfile: [`Dockerfile`](Dockerfile) (Phase 1).
- Helm chart: [`deploy/helm/control-plane`](../../deploy/helm) (Phase 1).
- Argo CD Application: [`gitops/apps/control-plane`](../../gitops/apps) (Phase 1).

## API

OpenAPI served at `/openapi.json`, docs at `/docs` (FastAPI default).
Published copy will land under [`docs/api`](../../docs/api) during Phase 6.

## Troubleshooting

See [`docs/runbooks`](../../docs/runbooks).
