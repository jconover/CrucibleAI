# `gitops/clusters/gcp-gke/`

Cluster-specific overlays and the root Argo CD Application for the GKE
reference environment.

> Status: **Phase 0 stub**. Root Application lands in Phase 4.

## Profile label

```
crucibleai.io/profile=gcp-gke
```

## Overlay contents (target state)

- `root-app.yaml` — root Application referencing `platform/`, `apps/`,
  `runtimes/` filtered to this profile.
- `values/` — cluster-scoped overrides: ingress = GKE Gateway API;
  storage class = `premium-rwo`; Prometheus remote-write optional to
  Managed Prometheus.
- `secrets-store.yaml` — ESO pointed at GCP Secret Manager via Workload
  Identity Federation.
- `workload-identity.yaml` — KSA → GSA bindings for workloads that need
  GCP IAM.
