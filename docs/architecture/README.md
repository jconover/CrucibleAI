# `docs/architecture/`

High-level architecture: C4 diagrams, cross-cutting design notes, and the
ADR log.

## Subdirs

- [`c4/`](c4) — Level 1 (System Context), Level 2 (Container), and
  Level 3 (Component) diagrams. Mermaid-rendered where possible;
  PlantUML where the C4 DSL buys us more. Rendered SVG committed alongside
  source so PRs show visual diffs.
- [`adr/`](adr) — every architectural decision in chronological order.
  Start with [`adr/README.md`](adr/README.md).

## When to add a diagram

- A new top-level component lands (Level 2).
- An existing component grows a non-obvious internal boundary (Level 3).
- A new cross-service interaction changes the request shape (System
  Context update).

## When to add an ADR

See [CONTRIBUTING.md](../../CONTRIBUTING.md#adr-workflow). Rule of thumb:
if reversing the decision would cost more than a sprint, it needs an ADR.
