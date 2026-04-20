---
status: accepted
date: 2026-04-20
deciders: ["@jconover"]
consulted: []
informed: []
supersedes: []
superseded_by: ""
tags: ["gitops", "delivery", "argocd", "multi-cluster"]
---

# 0002 — Use Argo CD for GitOps, with a `/gitops` directory in this monorepo

## Context and problem statement

CrucibleAI targets three clusters (OKD 4.21 homelab, AWS EKS, GCP GKE)
that all run the same workloads with small cluster-shape differences.
Every workload — the control plane, inference gateway, frontend, model
runtimes — needs a delivery path that:

- is **declarative**, reviewable, and auditable;
- is **multi-cluster** with near-zero additional config per new cluster;
- can drive **progressive delivery** with automatic rollback gated on
  Prometheus SLOs (required for the inference gateway and every model
  runtime);
- keeps **CI out of cluster credentials** — production cluster writes
  should not be a GitHub Actions permission.

Two orthogonal choices need resolving:

1. Which GitOps controller? **Argo CD** vs **Flux**.
2. Where does GitOps state live? **In this monorepo under `/gitops`** vs
   **in a dedicated GitOps repo**.

## Decision drivers

- **OKD first-class support.** The homelab is the primary dev cluster; the
  controller must be installable and supported through the OpenShift
  ecosystem, not shoehorned in.
- **One-line cluster add.** Registering a new cluster should fan out every
  existing Application to it automatically.
- **SLO-gated rollouts.** Canary promotion must be driven by Prometheus
  queries with automatic rollback on breach — not by a human clicking
  "approve" in a UI.
- **Operator UX.** On-call engineers need to *see* what's deployed and
  reconcile conflicts without `kubectl` spelunking.
- **Review coupling.** A PR that adds a feature to the control plane
  should land atomically with the manifest change that deploys it — or at
  minimum, in an obviously-linked PR.
- **Small team.** Solo-maintained today; shouldn't require a platform
  team to keep the GitOps story working.

## Considered options

### Controller

1. **Argo CD** (+ Argo Rollouts + ApplicationSets).
2. **Flux** (+ Flagger for progressive delivery).

### Repository layout

A. **Monorepo with `/gitops/` directory** in this repo.
B. **Separate dedicated GitOps repo** (e.g. `crucibleai-gitops`).

## Decision outcome

**Chosen controller: Argo CD.**
**Chosen layout: Monorepo with `/gitops/`.**

### Rationale — Argo CD over Flux

- **OpenShift GitOps Operator** is Red Hat's first-party Argo CD
  distribution. On OKD it installs through OperatorHub with supported
  upgrade paths and sensible OpenShift defaults (SCCs, Routes, OIDC
  wiring to the cluster's authentication operator). Flux on OKD is
  perfectly workable but lives outside the operator ecosystem and we
  would own the drift.
- **ApplicationSet + cluster generator** expresses "every Application
  runs on every matching cluster" declaratively. Adding a new cluster is
  labelling it `crucibleai.io/profile=<env>` and letting the generator
  fan out. Flux's equivalent pattern needs per-cluster `Kustomization`
  roots plus Helm releases; it works, but it's more moving parts.
- **Argo Rollouts** is purpose-built for analysis-driven progressive
  delivery. Its `AnalysisTemplate` CRD directly queries Prometheus and
  aborts-and-rolls-back on failure — exactly what the inference gateway
  and each model runtime need. Flagger (Flux's counterpart) is capable
  but is tightly coupled to a service mesh for its canary model; we
  don't want to require Linkerd / Istio on every cluster just to do
  canary deploys.
- **Operator UX.** Argo CD's UI — showing sync status, live vs desired
  diffs, resource trees, and the commit SHA responsible for each
  change — is a category leader. For a portfolio project that will be
  demoed, and for on-call where clarity matters, that matters.
- **OIDC / RBAC.** Argo CD's policy CSV maps cleanly to Keycloak groups
  we already use for the control plane.
- **Community size.** Argo CD has the larger ecosystem, more extensions
  (Image Updater, Rollouts, Workflows), and a larger pool of contributors
  to learn from.

Trade-offs accepted:

- Argo CD is heavier: more CRDs (Application, ApplicationSet,
  AppProject, AnalysisTemplate, Rollout), a web UI, more pods. We
  explicitly want this: the control plane and UX are a feature, not a
  cost, for this project.
- Flux's multi-tenant isolation (per-`Kustomization` ServiceAccount
  impersonation) is arguably cleaner. Argo CD's equivalent is `AppProject`
  scoping plus cluster-side RBAC. Acceptable at our scale; revisit via
  ADR if we ever host non-first-party workloads.

### Rationale — Monorepo `/gitops` over a separate repo

- **Atomic review.** A feature change frequently requires code + Helm
  values + Application change. In a monorepo those arrive as one PR; a
  split repo forces a two-PR dance and some way to keep them linked
  (comments, Dependabot for internal charts, etc).
- **Onboarding surface.** One checkout; one `task --list`; one set of
  CODEOWNERS. The project documents itself.
- **CODEOWNERS still gives us review lanes.** `/gitops/**` can require a
  platform-code-owner review even when the parent PR is owned by a
  service-code-owner — so the "no cluster writes from CI" property still
  holds.
- **Bot-scoped writes.** The image-tag bot has `contents: write` **only**
  for `/gitops/**` via a GitHub App path filter, so CI's write scope is
  just as narrow as it would be with a separate repo.
- **History stays clean.** Bot commits to `/gitops/**` are trivial to
  grep out (`git log -- ':!gitops'`) and trivial to keep out of product
  changelogs.

Trade-offs accepted:

- **Blast radius.** A bad push to a shared repo could in principle affect
  a cluster via Argo CD's auto-sync. Mitigations: branch protection on
  `main`, required reviews, `AppProject` scoping that limits what any
  single Application can mutate, and `syncPolicy.automated.prune=false`
  on Applications whose accidental deletion would be catastrophic (we
  want Argo to flag the drift, not delete `kube-prometheus-stack`).
- **Repo size.** Manageable at our scope. If cluster-generated manifests
  ever become enormous (e.g. per-tenant overlays in the tens of thousands),
  we can extract them; the `/gitops` boundary is designed to be
  extractable without touching product code.

### Consequences

- **Positive**: one controller, one repo, one review flow, one way to
  stand up a new cluster. Progressive delivery is native; operators can
  see what's deployed.
- **Positive**: OKD homelab benefits from first-party operator support
  (OpenShift GitOps).
- **Negative**: Argo CD's operational footprint is larger than Flux's —
  memory, CPU, CRD count. Acceptable.
- **Negative**: every contributor has to learn Argo CD idioms. The
  [`gitops/README.md`](../../../gitops/README.md) aims to short-circuit
  that; we will add a runbook in Phase 6.

## Pros and cons of the options

### Option 1 — Argo CD
- **Good**: OpenShift GitOps Operator; ApplicationSets; Argo Rollouts
  with Prometheus analysis; excellent UI; large community; OIDC/RBAC
  story; no mesh requirement for canary.
- **Bad**: heavier controller; more CRDs to learn; multi-tenant story
  via `AppProject` is OK but not as clean as Flux's impersonation.

### Option 2 — Flux
- **Good**: lightweight; per-Kustomization impersonation; first-class
  OCI artifact support; great CLI.
- **Bad**: no first-party OKD distribution; Flagger canary tightly
  coupled to a service mesh; weaker operator UX out of the box; fewer
  portfolio-signalling integrations.

### Option A — Monorepo `/gitops/`
- **Good**: atomic PRs; single checkout; CODEOWNERS lanes; bot-scoped
  writes via path filters; easy onboarding.
- **Bad**: blast-radius concerns on a bad push; mitigations in place.

### Option B — Separate GitOps repo
- **Good**: hard separation of code vs deployment state; explicit write
  boundary; audit simplicity.
- **Bad**: two PRs per feature; drift risk between repos; more moving
  parts for a solo maintainer; bot scoping already gives us the same
  write-boundary property in-repo.

## Follow-ups

- [ ] ADR — secret management: External Secrets Operator (cloud) +
      Sealed Secrets (homelab) vs ESO everywhere with a homelab Vault
      backend. (Phase 5)
- [ ] ADR — promotion strategy between dev and prod profiles. (Phase 5)
- [ ] Runbook — "Argo CD is out of sync / degraded". (Phase 6)

## Links

- Argo CD — <https://argo-cd.readthedocs.io/>
- Argo Rollouts + Prometheus Analysis — <https://argoproj.github.io/argo-rollouts/features/analysis/>
- ApplicationSet cluster generator — <https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster/>
- OpenShift GitOps Operator — <https://docs.openshift.com/gitops/>
- Flux + Flagger — <https://fluxcd.io/flagger/>
