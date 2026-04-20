# `gitops/`

Argo CD configuration that drives every cluster. The rationale for choosing
Argo CD (over Flux) and for keeping manifests in-repo (rather than a
dedicated GitOps repo) is recorded in
[ADR-0002](../docs/architecture/adr/0002-use-argocd-for-gitops.md).

> Status: **Phase 0 stub**. Concrete `Application`s land per-service in
> their owning phase.

## Delivery model

```
GitHub (this repo)
      │ 1. image-tag-bot commits scoped to /gitops/**
      ▼
Argo CD (installed per cluster)
      │ 2. reconciles Applications → cluster
      ▼
Workloads on OKD / EKS / GKE
      │ 3. Argo Rollouts drives canary / blue-green
      ▼
Prometheus AnalysisTemplate  ← 4. auto-rollback on SLO breach
```

CI has *no* direct cluster credentials. The only write path from CI to a
cluster is a bot commit that bumps image tags in this directory. Argo CD
pulls, reconciles, and drives the rollout.

## Pattern: app-of-apps + ApplicationSet

Each cluster has a single **root** Argo Application that lives in
[`clusters/<env>/`](clusters). That root Application points at
[`platform/`](platform), [`apps/`](apps), and [`runtimes/`](runtimes),
which are each themselves Applications (or `ApplicationSet`s) that
generate the leaf Applications.

`ApplicationSet` cluster generators match on the cluster label
`crucibleai.io/profile=<env>`. Adding a cluster means registering it with
Argo CD and labelling it — the generator fans out to every leaf Application
automatically.

## Subdirectories

| Dir | What lives here |
|---|---|
| [`bootstrap/`](bootstrap) | Argo CD itself (install via OperatorHub on OKD / Helm on EKS+GKE), `AppProject` definitions, cluster-scoped RBAC, repo registrations. Bootstrapped once per cluster, manually. |
| [`platform/`](platform) | Umbrella Applications for cluster add-ons: cert-manager, External Secrets Operator, sealed-secrets (homelab), Prometheus stack, Loki, OTel Collector, ingress, NVIDIA GPU Operator, Argo Rollouts controller. |
| [`apps/`](apps) | The first-party services: `control-plane`, `inference-gateway`, `frontend`. |
| [`runtimes/`](runtimes) | `ApplicationSet` that renders one Application per model declared in the control plane's deployment manifests. |
| [`clusters/`](clusters) | Per-cluster overlays + the root Application for each env. |

## Argo Rollouts

The `inference-gateway` and all model runtimes use Argo Rollouts
(not plain Deployments). Each ships an `AnalysisTemplate` that queries the
cluster's Prometheus for:

- `p95` request latency (gateway) or first-token latency (runtime).
- HTTP 5xx rate (gateway) or upstream-error ratio (runtime).

If either exceeds the SLO threshold during the canary step, the rollout
auto-aborts and rolls back. Thresholds are declarative and live alongside
the chart; no runbook entry should ever be "run `kubectl rollout undo`".

## CI bot flow

A scoped GitHub App (`crucibleai-images[bot]`) has `contents: write` only
inside `/gitops/**`. Every green image-build workflow opens a PR that bumps
the image tag for exactly one service; Renovate handles platform add-on
version bumps on a weekly cadence.
