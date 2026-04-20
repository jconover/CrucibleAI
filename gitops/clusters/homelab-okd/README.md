# `gitops/clusters/homelab-okd/`

Cluster-specific overlays and the root Argo CD Application for the homelab
OKD 4.21 cluster.

> Status: **Phase 0 stub**. Root Application lands in Phase 4.

## Profile label

Argo CD identifies this cluster by label:

```
crucibleai.io/profile=homelab-okd
```

All `ApplicationSet` cluster generators key off that label.

## Overlay contents (target state)

- `root-app.yaml` — the one Argo CD Application that pulls in `platform/`,
  `apps/`, `runtimes/`, and the OpenShift-specific resources under
  [`deploy/openshift`](../../../deploy/openshift).
- `values/` — cluster-scoped values overrides: ingress = OpenShift `Route`,
  storage class = lvm-localpv or ODF, Prometheus remote-write = local
  Thanos only.
- `secrets-store.yaml` — points ESO at the homelab HashiCorp Vault.
