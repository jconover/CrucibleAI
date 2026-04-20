# `deploy/kustomize/`

Kustomize overlays that post-process rendered Helm charts with per-cluster
shape-only differences. Use this tree only when a value toggle in the chart
would be the wrong answer (because the thing that changes is *structural*,
not a knob).

> Status: **Phase 0 stub**.

## Why not just chart values?

Helm values express *parameters* a chart author thought about in advance.
Overlays express *resource patches* the chart author shouldn't need to know
about — for example:

- Replacing `Ingress` with `Route` on OpenShift.
- Adding IRSA annotations on EKS that make no sense on OKD.
- Swapping the `StorageClass` to `gp3` on AWS, `pd-balanced` on GCP,
  `lvm-local` on the homelab.
- Adjusting PriorityClasses that only exist on certain clusters.

If the difference is "how many replicas / what image tag / which feature
flag", it belongs in `values.yaml`, not here.

## Layout

```
deploy/kustomize/
└── overlays/
    ├── homelab-okd/
    ├── aws-eks/
    └── gcp-gke/
```

Each overlay's `kustomization.yaml` (Phase 4+) references the Helm-rendered
base via `helmCharts:` or a pre-rendered path that Argo CD populates.

## Cluster selection

Argo CD `ApplicationSet` cluster generator (see
[`gitops/clusters`](../../gitops/clusters)) maps a cluster label
(`crucibleai.io/profile=homelab-okd` etc.) to the matching overlay directory.
Adding a cluster is a one-line change to the generator.
