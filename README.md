# CrucibleAI

> Production-grade MLOps / LLMOps platform for deploying and operating LLM and classical ML workloads across OpenShift, EKS, and GKE.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-informational)](https://www.conventionalcommits.org/)
[![Phase](https://img.shields.io/badge/status-phase--0--scaffold-lightgrey)](#roadmap)

CrucibleAI is a Platform Engineering project: it treats LLMs as first-class Kubernetes workloads. The platform provides a typed control plane for model lifecycle, a high-throughput Rust inference gateway, GPU-aware runtimes (Hugging Face TGI, vLLM), GitOps-driven delivery via Argo CD, and end-to-end observability with SLO-gated rollouts.

The reference deployment target is an OKD 4.21 homelab cluster. The same artifacts deploy unchanged to AWS EKS and GCP GKE via per-cluster Kustomize overlays and Argo CD `ApplicationSet` cluster generators.

---

## Architecture

```mermaid
flowchart LR
    subgraph Client
      U[Users / SDK / CLI]
    end

    subgraph Edge[Edge / Ingress]
      GW[Inference Gateway<br/>Rust · Axum · Tower]
    end

    subgraph ControlPlane[Control Plane]
      CP[FastAPI Control Plane]
      MONGO[(MongoDB)]
      REDIS[(Redis)]
    end

    subgraph Runtimes[Model Runtimes GPU]
      TGI[HF TGI]
      VLLM[vLLM]
    end

    subgraph Platform[Platform Services]
      ARGO[Argo CD + Rollouts]
      PROM[Prometheus]
      GRAF[Grafana]
      OTEL[OTel Collector]
    end

    U --> GW
    GW -->|token stream| TGI
    GW -->|token stream| VLLM
    GW -.rate limit.-> REDIS
    GW -.metrics/traces.-> OTEL
    CP --> MONGO
    CP -->|create / patch CRs| ARGO
    ARGO --> GW
    ARGO --> TGI
    ARGO --> VLLM
    PROM --> GRAF
    OTEL --> PROM
```

## Components

| Component | Language | Purpose | Location |
|---|---|---|---|
| Control Plane | Python 3.12 / FastAPI | Model registry, deployment orchestration, auth (OIDC) | [apps/control-plane](apps/control-plane) |
| Inference Gateway | Rust (stable) / Axum + Tower | Auth, rate limiting, token accounting, SSE/WS streaming | [apps/inference-gateway](apps/inference-gateway) |
| Frontend | TypeScript / React 18 / Vite | Catalog, deploy wizard, playground, dashboards | [apps/frontend](apps/frontend) |
| Model Runtimes | Helm / TGI + vLLM | GPU-backed inference StatefulSets | [services/model-runtimes](services/model-runtimes) |
| IaC (Clouds) | Terraform | VPC, GPU node groups/pools, registry, observability | [infra/terraform](infra/terraform) |
| Node Prep | Ansible | NVIDIA drivers, container toolkit, hugepages, warm-pulls | [infra/ansible](infra/ansible) |
| Observability | Prometheus / Grafana / OTel | RED + USE metrics, SLOs, burn-rate alerts | [observability](observability) |
| GitOps | Argo CD + Rollouts | App-of-apps, ApplicationSets, SLO-gated rollouts | [gitops](gitops) |

## Repository layout

```
.
├── apps/                # control-plane, inference-gateway, frontend
├── services/            # model-runtimes (TGI, vLLM Helm values)
├── deploy/              # helm / kustomize / openshift manifests
├── infra/               # terraform + ansible
├── observability/       # prometheus, grafana, exporters
├── gitops/              # argocd bootstrap, apps, runtimes, clusters
├── docs/                # architecture, adr, runbooks, api
└── .github/             # workflows, templates, CODEOWNERS
```

## Quick start

Prerequisites: [Task](https://taskfile.dev), `docker`, `pre-commit`, `uv` (Python), `rustup` (stable), `pnpm` (Node 20), `kubectl`, `helm`, `kind` for local clusters.

```bash
# install git hooks
pre-commit install --install-hooks

# list all platform tasks
task --list

# run every linter in the repo
task lint

# run every test suite
task test
```

Component-level quick starts live in each `apps/*/README.md`.

## Deployment targets

| Target | Purpose | Env |
|---|---|---|
| OKD 4.21 (homelab) | Primary dev cluster with real GPUs | [infra/terraform/envs/homelab-okd](infra/terraform/envs/homelab-okd) |
| AWS EKS | Managed cloud reference, GPU node groups via EKS Managed Nodes | [infra/terraform/envs/aws-eks](infra/terraform/envs/aws-eks) |
| GCP GKE | Managed cloud reference, GPU node pools on GKE Standard | [infra/terraform/envs/gcp-gke](infra/terraform/envs/gcp-gke) |

All three targets receive the same workloads via Argo CD `ApplicationSet`s keyed off cluster labels — see [gitops/README.md](gitops/README.md).

## Observability

- **Metrics**: Prometheus with recording rules and multi-window multi-burn-rate SLO alerts.
- **Dashboards**: Grafana, provisioned from JSON-in-git under [observability/grafana](observability/grafana).
- **Tracing**: OpenTelemetry propagation across control plane → gateway → runtime.
- **Logs**: Structured JSON via `tracing` (Rust) and `structlog` (Python); shipped to the platform log store.
- **Custom exporters**: per-GPU utilization, per-model token throughput, cost-per-1K-tokens — see [observability/exporters](observability/exporters).

## GitOps

CrucibleAI uses **Argo CD** (OpenShift GitOps Operator on OKD; upstream chart on EKS/GKE) with the **app-of-apps** pattern plus `ApplicationSet` cluster generators. A dedicated CI bot updates image tags inside [gitops/](gitops); CI has no direct cluster credentials. Canary and blue/green rollouts are driven by **Argo Rollouts** with `AnalysisTemplate`s that query Prometheus for p95 latency and error rate, auto-rolling back on SLO breach.

Rationale and trade-offs are recorded in [ADR-0002](docs/architecture/adr/0002-use-argocd-for-gitops.md).

## Roadmap

- [x] **Phase 0** — Repo scaffold, tooling, contributor docs, ADR process.
- [ ] **Phase 1** — Control plane MVP (FastAPI + Mongo + OIDC + Helm + OKD deploy).
- [ ] **Phase 2** — Inference gateway in Rust (Axum, Redis rate limiting, criterion >10k rps).
- [ ] **Phase 3** — Frontend (catalog, deploy wizard, playground, auth flow).
- [ ] **Phase 4** — Terraform for homelab-okd → aws-eks → gcp-gke (GPU-ready).
- [ ] **Phase 5** — Ansible node prep, OTel wiring, model-promotion pipeline.
- [ ] **Phase 6** — Runbooks, ADRs, C4 diagrams, demo video.

## Security

CrucibleAI enforces:

- OIDC / IRSA / Workload Identity everywhere — no static cloud keys.
- Pod Security Standards **restricted** on every namespace.
- Default-deny NetworkPolicies; per-workload egress allowlists.
- OpenShift SCCs mapped to least privilege for GPU workloads.
- Secrets via External Secrets Operator (cloud-backed) or Sealed Secrets (homelab).
- SBOMs generated with **syft**, images signed with **cosign**, policy enforced by Kyverno.

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Every substantive change should ship behind Conventional Commits and — for architectural changes — an ADR under [docs/architecture/adr](docs/architecture/adr).

## License

Apache License 2.0 — see [LICENSE](LICENSE).
