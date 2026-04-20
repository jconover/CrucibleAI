# `gitops/bootstrap/`

Everything required to stand up Argo CD itself on a freshly-provisioned
cluster, plus the repo-wide Argo CD primitives every other Application
relies on.

> Status: **Phase 0 stub**. Real manifests land in Phase 4.

## Contents (target state)

- **Argo CD install**:
  - OKD: `Subscription` for the OpenShift GitOps Operator + `ArgoCD` CR.
  - EKS / GKE: `argo-cd` Helm chart with minimal values; ingress via
    AWS ALB / GKE Gateway; TLS via cert-manager.
- **`AppProject`s**:
  - `platform` — cluster-wide add-ons; elevated RBAC allowed.
  - `apps` — first-party services; namespace-scoped.
  - `runtimes` — model runtimes; namespace-scoped + GPU node affinity.
  - `tenants` — future multi-tenant isolation.
- **RBAC** — Argo CD `ConfigMap` entries mapping OIDC groups to roles;
  no local accounts in the default install.
- **Repo registrations** — this repo (read-only), plus any upstream charts
  we depend on.

## Running the bootstrap

Once per cluster, after `terraform apply` and Ansible node prep complete:

```bash
# OKD
oc apply -k clusters/homelab-okd/bootstrap/

# EKS / GKE
kubectl apply -k clusters/aws-eks/bootstrap/
kubectl apply -k clusters/gcp-gke/bootstrap/
```

After that, every further change flows through Argo CD reconciliation. No
further `kubectl apply` against the cluster from CI or humans.
