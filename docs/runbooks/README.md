# `docs/runbooks/`

Operational runbooks for on-call engineers.

> Status: **Phase 0 stub**. Runbooks land in Phase 6 once there's a real
> system to operate. **Only real, exercised procedures go in this
> directory.** A blank or TODO-style runbook is worse than no runbook —
> it trains on-call to ignore them.

## Planned runbooks (target state)

| Runbook | Trigger |
|---|---|
| `model-deploy-failure.md` | An Argo Rollout aborts via Prometheus analysis. |
| `gpu-node-failure.md` | GPU node goes `NotReady` or reports DCGM hardware errors. |
| `capacity-planning.md` | Forecasted utilization breaches the warning threshold. |
| `argocd-out-of-sync.md` | An Application is `OutOfSync` or `Degraded`. |
| `gateway-overload.md` | Gateway burn-rate alert fires (fast or slow window). |
| `mongo-failover.md` | Control-plane Mongo primary unavailable. |
| `secret-rotation.md` | Scheduled or incident-driven credential rotation. |
| `incident-triage.md` | Generic first-30-minutes for any paging alert. |

## Runbook conventions

Each runbook has the same skeleton, enforced by a markdown lint rule in
Phase 6:

1. **When this runbook applies** — exact alert / symptom.
2. **Impact** — user-visible, SLO, cost.
3. **First 5 minutes** — what to check and where.
4. **Mitigation** — the steps with copy-pasteable commands.
5. **Verification** — how to know you fixed it.
6. **Escalation** — who to ping and when.
7. **Post-incident** — what to capture for the retro.
