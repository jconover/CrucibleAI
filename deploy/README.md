# `deploy/`

Deployment artifacts for the platform. The delivery path is always Argo CD
(see [`gitops/`](../gitops)); the manifests under this directory are the
*source* those Applications reference.

## Layout

| Path | Purpose |
|---|---|
| [`helm/`](helm) | Helm charts — the source of truth for every first-party workload. |
| [`kustomize/`](kustomize) | Per-cluster overlays for shape-only diffs (Routes vs Ingress, IRSA annotations, storage classes) that Helm values can't express cleanly. |
| [`openshift/`](openshift) | OpenShift-only resources (`Route`, `SecurityContextConstraints`, `OperatorGroup`, `Subscription`). |

## Helm-first policy

Every workload has a Helm chart. Chart values accept the knobs that differ
across clusters *and* make sense to parameterize (replica count, resource
limits, feature flags). Anything that differs structurally between clusters
(ingress type, CSI driver, GPU operator flavour) lives in a Kustomize overlay
that post-processes the chart's rendered output via `helm template | kustomize
build`.

Rationale: Helm gives us templating, versioning, and dependency management
(umbrella charts); Kustomize gives us clean cluster-shape overlays without
polluting chart values with per-cluster conditionals. Argo CD runs the
`helm template` → `kustomize build` pipeline natively via `ApplicationSet`
generators — see [`gitops/clusters`](../gitops/clusters).

## Chart list (target state)

| Chart | Owner | Status |
|---|---|---|
| `control-plane` | apps/control-plane | Phase 1 |
| `inference-gateway` | apps/inference-gateway | Phase 2 |
| `frontend` | apps/frontend | Phase 3 |
| `model-runtime-tgi` | services/model-runtimes | Phase 2 |
| `model-runtime-vllm` | services/model-runtimes | Phase 2 |
| `crucibleai-umbrella` | (this dir) | Phase 4 |

## Related ADRs

- [ADR-0002 — Use Argo CD for GitOps](../docs/architecture/adr/0002-use-argocd-for-gitops.md)
