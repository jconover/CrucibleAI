---
# Front matter is consumed by tooling; keep keys stable.
status: proposed            # proposed | accepted | rejected | superseded | deprecated
date: YYYY-MM-DD
deciders: ["@jconover"]
consulted: []
informed: []
supersedes: []              # e.g. ["0007-old-decision.md"]
superseded_by: ""           # filled in when a later ADR supersedes this one
tags: []
---

# NNNN — <decision title>

## Context and problem statement

<!-- What problem are we solving? What forces are in play? 3–6 sentences.
End with the concrete question the ADR answers. -->

## Decision drivers

- <driver 1 — e.g. "must work on OKD, EKS, GKE unchanged">
- <driver 2>

## Considered options

1. **<Option A>** — one-line summary.
2. **<Option B>** — one-line summary.
3. **<Option C>** — one-line summary.

## Decision outcome

Chosen option: **<Option X>**, because <1–3 sentence rationale tying the
decision back to the drivers>.

### Consequences

- Positive: <what gets easier / faster / cheaper>.
- Negative: <what gets harder / slower / more expensive>.
- Neutral: <what changes but doesn't clearly win or lose>.

## Pros and cons of the options

### Option A
- **Good**: …
- **Bad**: …

### Option B
- **Good**: …
- **Bad**: …

### Option C
- **Good**: …
- **Bad**: …

## Follow-ups

- [ ] <link issue or ADR that falls out of this one>

## Links

- <references, prior art, RFCs, upstream issues>
