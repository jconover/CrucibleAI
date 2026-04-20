# `envs/homelab-okd`

Terraform for the primary dev cluster: a baremetal **OKD 4.21** install in a
homelab with real NVIDIA GPUs.

> Status: **Phase 0 stub**. Wired in Phase 4.

## Cluster profile

- Control plane: 3× master nodes (baremetal).
- Workers: mixed CPU workers and GPU workers (RTX-class and/or A-class).
- Networking: OVN-Kubernetes, MetalLB for LoadBalancer IPs, external-dns
  against the home router's DNS.
- Storage: OpenShift Data Foundation Essentials or lvm-localpv (TBD in ADR).
- Ingress: OpenShift `Route` via the default HAProxy ingress controller.
- Observability: Prometheus Operator + Loki via OpenShift Logging.

## What Terraform owns here

Unlike the cloud envs, Terraform does *not* provision the cluster itself
(that's an Assisted Installer or Agent-based Installer flow). Terraform
here owns the *around-the-cluster* pieces:

- DNS records (wildcard for Routes, per-app overrides).
- External MinIO bucket topology for Thanos / backups.
- OIDC provider wiring (Keycloak) against the cluster.
- Initial `Secret` seeding via External Secrets + HashiCorp Vault (homelab
  instance).

## What Ansible owns here

- Node kickstart, NVIDIA driver install, container toolkit, hugepages,
  CPU governor, model-weight warm-pulls. See [`../../../ansible`](../../../ansible).

## What Argo CD owns here

- Every workload, including the NVIDIA GPU Operator and all platform
  components. See [`gitops/clusters/homelab-okd`](../../../../gitops/clusters/homelab-okd).
