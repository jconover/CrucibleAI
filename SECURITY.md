# Security Policy

## Reporting a vulnerability

Please report vulnerabilities privately. **Do not open a public GitHub issue.**

- Email: `justin.conover@gmail.com` with subject prefix `[crucibleai-security]`.
- Alternatively, use GitHub Security Advisories on this repository (`Security` → `Report a vulnerability`).

You will receive an acknowledgement within **2 business days**. We aim to issue an initial triage and severity assessment within **5 business days** and a fix or mitigation timeline within **14 calendar days** for High/Critical findings.

Please include:

- Affected component(s) and version / commit SHA.
- Reproduction steps, proof of concept, or the smallest patch that demonstrates the issue.
- Impact assessment (confidentiality / integrity / availability).
- Whether the finding is already public.

## Supported versions

CrucibleAI is pre-1.0. During this period only `main` and the most recent tagged release receive security fixes.

| Version | Supported |
|---|---|
| `main` (HEAD) | yes |
| latest tagged release | yes |
| all other releases | no |

## Disclosure policy

- Coordinated disclosure. We prefer a joint advisory with the reporter.
- CVEs are requested via GitHub's CNA for applicable issues.
- Credit is given in the advisory and release notes unless the reporter requests anonymity.
- Embargo up to 90 days from confirmed triage; shorter for actively exploited issues.

## Scope

In scope: code, container images, Helm charts, Terraform modules, and Ansible roles published from this repository.

Out of scope: third-party dependencies (report upstream and link us), user-operated clusters, and misconfigurations of downstream deployments.

## Security controls baseline

The platform ships with the following controls enabled by default. Regressions in any of these are treated as security defects:

- OIDC / IRSA / Workload Identity for all cloud access. No long-lived static keys.
- Pod Security Standards **restricted** on every workload namespace.
- Default-deny NetworkPolicies plus per-workload egress allowlists.
- OpenShift SCCs scoped to least privilege (no `privileged` except GPU operator).
- Container images built from pinned bases, scanned with Trivy, SBOM emitted with syft.
- Images signed with cosign; Kyverno policies reject unsigned images in production namespaces.
- Secrets via External Secrets Operator (cloud) or Sealed Secrets (homelab). Plaintext secrets in git are a release blocker.
- gitleaks runs in pre-commit and CI.

## Hall of fame

A thank-you list of reporters will live here once there is anything to list.
