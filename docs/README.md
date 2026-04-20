# `docs/`

Everything readable. Four buckets:

| Dir | Audience | Update cadence |
|---|---|---|
| [`architecture/`](architecture) | Contributors, reviewers, future-you | On every architectural change |
| [`architecture/adr/`](architecture/adr) | Contributors | Immutable once accepted |
| [`runbooks/`](runbooks) | On-call | On every incident; reviewed quarterly |
| [`api/`](api) | API consumers | Auto-regenerated from source; hand-edited prefaces |

## Conventions

- Every service's in-tree README owns local-dev detail; cross-service and
  cross-cutting topics live here so no README duplicates them.
- Diagrams are source-controlled — Mermaid in-Markdown for simple flows,
  `.puml` + rendered `.svg` under `architecture/c4/` for C4 diagrams.
- Runbooks are **not** placeholders. Every on-call procedure either exists
  and has been exercised in a game day, or does not appear here.
