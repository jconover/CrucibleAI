# Architecture Decision Records

Inspired by Michael Nygard's ADR format and the [MADR 4.0](https://adr.github.io/madr/)
template. We record decisions that are expensive to reverse; reversible
decisions live in commit messages and PR descriptions.

## Lifecycle

```
proposed → accepted → (superseded | deprecated)
            │
            └── rejected (kept for the paper trail)
```

- **proposed** — the ADR is open for review. PRs in this state are welcome
  to iterate on the decision.
- **accepted** — merged. The decision is now a platform-wide commitment.
- **rejected** — merged with `rejected` status so the alternatives-history
  is preserved for future readers.
- **superseded** — a later ADR (linked explicitly) replaces this one. The
  original is *not* edited beyond adding the supersession link.
- **deprecated** — no longer applies (e.g. the component it governed was
  removed) but not actively replaced.

## Numbering & naming

- Monotonic zero-padded four-digit prefix.
- Kebab-case filename: `NNNN-short-kebab-title.md`.
- Meta-ADR `0001-record-architecture-decisions.md` exists so the first
  number is a real decision, not a placeholder.

## Template

Copy [`template.md`](template.md) to the next number and open a PR.

## Index

| # | Title | Status |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted |
| [0002](0002-use-argocd-for-gitops.md) | Use Argo CD for GitOps, monorepo-with-/gitops layout | accepted |
