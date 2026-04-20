# `infra/terraform/`

Terraform root. Provisions the three reference environments plus the shared
modules they compose.

> Status: **Phase 0 stub**. First real env (`homelab-okd`) lands in Phase 4.

## Required versions

Pinned in [`.terraform-version`](.terraform-version) and enforced per module
via `required_version` / `required_providers` blocks.

- Terraform ≥ 1.8
- AWS provider ≥ 5.50
- Google provider ≥ 5.30
- Kubernetes / Helm providers ≥ 2.30 / 2.14
- Kubectl provider (`alekc/kubectl`) for post-apply resource patches

## Modules

| Module | Purpose |
|---|---|
| [`modules/vpc`](modules/vpc) | VPC, subnets (public / private / intra), NAT, flow logs. Cloud-agnostic wrapper around `terraform-aws-modules/vpc` and `terraform-google-modules/network`. |
| [`modules/gpu-nodegroup`](modules/gpu-nodegroup) | Managed GPU node group / pool with taints, labels, and autoscaling; handles driver-install bootstrap. |
| [`modules/observability`](modules/observability) | Prometheus remote-write targets, Grafana Cloud / Managed Prometheus wiring, log sinks. |
| [`modules/registry`](modules/registry) | ECR / Artifact Registry / OKD internal registry bootstrap + replication rules. |

## Envs

| Env | Purpose |
|---|---|
| [`envs/homelab-okd`](envs/homelab-okd) | Baremetal OKD 4.21 homelab — primary dev target. |
| [`envs/aws-eks`](envs/aws-eks) | EKS 1.30 reference. |
| [`envs/gcp-gke`](envs/gcp-gke) | GKE Standard 1.30 reference. |

## Workflow

```bash
# from an env directory
terraform init -backend-config=backend.hcl
terraform fmt -check -recursive
terraform validate
tflint --recursive
terraform plan -out=plan.bin
terraform apply plan.bin
```

CI runs `fmt`, `validate`, `tflint`, and `plan` on every PR; `apply` is
manual on protected environments.

## Related ADRs

- ADR-0002 — GitOps choice (Argo CD) drives the list of cluster add-ons
  Terraform is *not* responsible for.
