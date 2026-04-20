# `infra/`

Infrastructure as code. Two halves:

- [`terraform/`](terraform) — provisions clusters and the cloud plumbing
  that sits around them (networking, node groups/pools, registries,
  observability buckets, OIDC providers).
- [`ansible/`](ansible) — prepares bare-metal and VM nodes for GPU
  workloads (drivers, container toolkit, kernel tuning, warm-pulls of
  model weights).

## Target matrix

| Env | Provider | Cluster type | GPU story | State backend |
|---|---|---|---|---|
| `homelab-okd` | libvirt / baremetal | OKD 4.21 | NVIDIA GPU Operator + Ansible-installed drivers on baremetal nodes | local encrypted backend |
| `aws-eks` | AWS | EKS 1.30 | Managed GPU node groups (`g5`, `p4d`, `p5`) | S3 + DynamoDB lock |
| `gcp-gke` | GCP | GKE Standard 1.30 | GPU node pools (`a2`, `g2`) | GCS + native lock |

## Identity & auth

- CI/CD uses **OIDC federation** to cloud providers — AWS IAM role assumption
  via GitHub OIDC, GCP Workload Identity Federation. No long-lived access
  keys anywhere.
- In-cluster workloads use **IRSA** (EKS), **Workload Identity** (GKE), or
  projected service account tokens (OKD with OIDC).

## Layout conventions

- Reusable logic lives in `terraform/modules/`. Env dirs are thin wrappers
  that compose modules and set env-specific variables.
- Remote state keys: `crucibleai/<env>/terraform.tfstate`.
- Every module has an `examples/` subdir that runs in CI via
  `terraform plan`.
- Every Ansible role is idempotent and covered by molecule scenarios (Phase 5).

## Related ADRs

Upcoming (Phase 4):

- ADR-000N — Terraform state backend strategy (per-env vs workspace).
- ADR-000N — OIDC federation topology (one role per env vs per-component).
