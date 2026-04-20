# `envs/aws-eks`

Terraform for the AWS EKS reference environment.

> Status: **Phase 0 stub**. Wired in Phase 4.

## Cluster profile

- EKS 1.30, private API endpoint (bastion-only access).
- Three AZs; `terraform-aws-modules/vpc/aws` for the VPC.
- Managed node groups:
  - `system` — `m7i.large`, on-demand, taints for system workloads.
  - `general` — `m7i.2xlarge`, on-demand + spot mix.
  - `gpu-g5` — `g5.2xlarge` (A10G), spot, taint `nvidia.com/gpu=present:NoSchedule`.
  - `gpu-p4d` — `p4d.24xlarge` (A100), reserved, enabled via variable flag.
- Add-ons (managed by EKS, not Argo): VPC CNI, CoreDNS, kube-proxy,
  EBS CSI driver, Pod Identity Agent.
- Platform add-ons (managed by Argo CD): NVIDIA GPU Operator,
  ingress-nginx or AWS Load Balancer Controller, External Secrets Operator,
  cert-manager, Prometheus stack, Argo CD itself (bootstrap via
  `gitops/bootstrap`).

## IAM

- Cluster access via AWS SSO + EKS API auth (`aws-auth` ConfigMap deprecated
  — uses access entries).
- Workload IAM via **IRSA / Pod Identity**.
- CI federated via GitHub OIDC → one assumable role per environment.

## Remote state

- Backend: S3 (`crucibleai-terraform-state-aws`) + DynamoDB lock table.
- Key: `crucibleai/aws-eks/terraform.tfstate`.

## Cost guardrails

- `karpenter` for scale-to-zero on non-`system` node groups.
- Spot interruption handler pinned on GPU node groups.
- Budget alarm at 80% of monthly forecast wires to Slack via SNS.
