# `deploy/openshift/`

OpenShift-specific resources that don't exist on vanilla Kubernetes and
therefore don't belong in the Helm charts used by EKS/GKE.

> Status: **Phase 0 stub**. Real manifests land in Phase 4.

## Contents (target state)

| Resource | Purpose |
|---|---|
| `Route` | North-south ingress on OKD (the `Ingress` controller is used on EKS/GKE instead). |
| `SecurityContextConstraints` | Least-privilege SCCs for each workload; GPU workloads explicitly named, no use of `privileged` or `anyuid`. |
| `OperatorGroup` + `Subscription` | Install OpenShift GitOps (Argo CD), cert-manager Operator, Prometheus Operator, NVIDIA GPU Operator via OLM. |
| `ClusterResourceQuota` | Tenant boundaries across namespaces. |
| `ImageContentSourcePolicy` / `ImageDigestMirrorSet` | Mirror images to in-cluster registry for air-gapped homelab use. |

## How these get applied

The homelab Argo CD instance (installed via OpenShift GitOps Operator) syncs
this directory as a separate `Application` from
[`gitops/clusters/homelab-okd`](../../gitops/clusters/homelab-okd). EKS and
GKE Applications do not reference this tree.

## References

- OKD version pinned in [ADR-0002](../../docs/architecture/adr/0002-use-argocd-for-gitops.md).
- SCC design notes will land as an ADR in Phase 4 before any custom SCC ships.
