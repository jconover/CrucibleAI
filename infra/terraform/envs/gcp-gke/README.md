# `envs/gcp-gke`

Terraform for the GCP GKE reference environment.

> Status: **Phase 0 stub**. Wired in Phase 4.

## Cluster profile

- GKE **Standard** 1.30, regional control plane, private cluster.
- `terraform-google-modules/network` for the VPC; two regions, private
  Google access on.
- Node pools:
  - `system` — `e2-standard-4`.
  - `general` — `n2-standard-8`, autoscaling 2–20.
  - `gpu-l4` — `g2-standard-8` with 1× L4, taint `nvidia.com/gpu=present:NoSchedule`.
  - `gpu-a100` — `a2-highgpu-1g`, enabled via variable flag.
- GKE-managed add-ons: GKE Dataplane V2, Image Streaming, Workload Identity,
  GKE Gateway.
- Platform add-ons (managed by Argo CD): NVIDIA GPU Operator,
  External Secrets Operator, cert-manager, Prometheus stack, Argo CD
  bootstrap.

## IAM

- **Workload Identity Federation** for CI (GitHub OIDC → GCP service accounts).
- In-cluster workloads use **Workload Identity** binding KSAs to GSAs.
- Granted roles scoped per-workload; no broad `roles/editor`.

## Remote state

- Backend: GCS (`crucibleai-terraform-state-gcp`) with native state locking.
- Key: `crucibleai/gcp-gke/terraform.tfstate`.

## Cost guardrails

- Cluster autoscaler + `node-auto-provisioning` disabled in favour of
  explicit node pools.
- Spot VMs on general + GPU pools.
- Billing budget with pub/sub alert channel.
