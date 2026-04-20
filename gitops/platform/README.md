# `gitops/platform/`

Argo CD `Application`s for cluster add-ons that the platform depends on but
doesn't own (upstream projects).

> Status: **Phase 0 stub**. Applications land in Phase 4–5.

## Planned Applications

| Application | Source | Purpose |
|---|---|---|
| `cert-manager` | upstream Helm chart | Issuers for Let's Encrypt + private CA; cluster-wide. |
| `external-secrets` | upstream Helm chart | ESO with per-cluster `ClusterSecretStore` (AWS Secrets Manager, GCP Secret Manager, Vault). |
| `sealed-secrets` | upstream Helm chart | Homelab-only fallback when ESO isn't wired to a cloud store. |
| `kube-prometheus-stack` | upstream Helm chart | Prometheus Operator, Alertmanager, node-exporter, kube-state-metrics, Grafana. |
| `loki-stack` | upstream Helm chart | Loki + Promtail (homelab); cloud envs ship logs via upstream forwarders. |
| `opentelemetry-collector` | upstream Helm chart | DaemonSet + Deployment collectors; routes to Tempo / X-Ray / Cloud Trace. |
| `ingress-nginx` | upstream Helm chart | EKS + GKE only; OKD uses the built-in HAProxy ingress. |
| `gpu-operator` | NVIDIA Helm chart | Installed on EKS + GKE + OKD (via NFD); pinned to a tested driver version. |
| `argo-rollouts` | upstream Helm chart | Controller + the `AnalysisTemplate` CRDs used by gateway / runtimes. |
| `kyverno` | upstream Helm chart | Policy enforcement: signed images, restricted PSS, required labels. |
