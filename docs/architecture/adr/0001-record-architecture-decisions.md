---
status: accepted
date: 2026-04-20
deciders: ["@jconover"]
consulted: []
informed: []
supersedes: []
superseded_by: ""
tags: ["process", "meta"]
---

# 0001 — Record architecture decisions

## Context and problem statement

CrucibleAI spans several languages, three clusters, and a large surface of
off-the-shelf components (Argo CD, Prometheus, NVIDIA GPU Operator, …).
Decisions about how they combine are hard to reverse: they drive Terraform
topology, Helm chart shape, on-call runbooks, and security posture. We
need a lightweight, durable mechanism to capture *why* we chose each
direction so the next maintainer (or future-us) can reason about the
system without archaeology through commit logs and chat transcripts.

How should CrucibleAI record architectural decisions?

## Decision drivers

- Low friction — an ADR should take minutes to draft, not hours.
- Durable — survives repo rewrites, repo moves, and tool churn.
- Reviewable — fits the same PR flow as code.
- Discoverable — one canonical location, stable numbering, searchable.
- Neutral to tooling — no proprietary wiki, no cloud service lock-in.

## Considered options

1. **Markdown ADRs in-repo under `docs/architecture/adr/`**, MADR 4.0
   template, sequential numbering.
2. **Notion / Confluence pages** linked from the repo.
3. **No formal ADR process**; rely on commit messages and PR descriptions.

## Decision outcome

Chosen option: **Option 1 — MADR-flavoured markdown ADRs in-repo**.

The ADRs travel with the code, get reviewed in the same PR flow,
versioned through git, and render nicely on GitHub without any tooling.
MADR 4.0 is mature, has clear front-matter, and accommodates both short
and long-form decisions.

### Consequences

- Positive: decisions are always one `grep` away from the code that
  implements them. Onboarding a new contributor is reading `docs/`
  top-to-bottom.
- Positive: ADRs become a natural artifact of interviews and demos — the
  platform explains itself.
- Negative: we have to discipline ourselves to actually write them. The
  PR template and CONTRIBUTING guide both remind reviewers to request an
  ADR when an architectural boundary moves.
- Neutral: external discussions (issues, Slack, meetings) still produce
  context that needs to be distilled into an ADR before merge.

## Pros and cons of the options

### Option 1 — Markdown ADRs in-repo
- **Good**: versioned with code, reviewed via PR, renders on GitHub, zero
  tooling lock-in, trivially searchable (`rg`).
- **Bad**: requires discipline to keep writing them; no built-in status
  dashboard (we list status in [README](README.md) and can add a lint
  later if needed).

### Option 2 — Notion / Confluence
- **Good**: rich formatting, comments, embeds.
- **Bad**: off-repo — decisions drift out of sync with code; vendor lock-in;
  review flow diverges from PRs; access control is a separate surface.

### Option 3 — No formal process
- **Good**: zero overhead.
- **Bad**: rediscovery cost on every onboarding; "why did we do it this
  way?" answered by blame-walking a 2-year-old commit.

## Follow-ups

- [ ] Add a pre-commit / CI check that new ADRs include required
      front-matter keys and live under `docs/architecture/adr/`
      (Phase 6 when the tooling pays for itself).

## Links

- Michael Nygard, *Documenting Architecture Decisions* (2011).
- MADR 4.0 — <https://adr.github.io/madr/>.
- `adr-tools` — <https://github.com/npryce/adr-tools>.
