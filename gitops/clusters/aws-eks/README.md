# `gitops/clusters/aws-eks/`

Cluster-specific overlays and the root Argo CD Application for the EKS
reference environment.

> Status: **Phase 0 stub**. Root Application lands in Phase 4.

## Profile label

```
crucibleai.io/profile=aws-eks
```

## Overlay contents (target state)

- `root-app.yaml` — root Application referencing `platform/`, `apps/`,
  `runtimes/` filtered to this profile.
- `values/` — cluster-scoped overrides: ingress = AWS Load Balancer
  Controller + `IngressClass: alb`; storage class = `gp3`; Prometheus
  remote-write optional to AMP.
- `secrets-store.yaml` — ESO pointed at AWS Secrets Manager via IRSA.
- `pod-identity.yaml` — EKS Pod Identity associations for workloads that
  need AWS IAM.
