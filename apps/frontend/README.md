# Frontend

Operator UI for CrucibleAI. React 18 + TypeScript + Vite, styled with
TailwindCSS and shadcn/ui. Auth against the same Keycloak-compatible OIDC
provider the control plane uses.

> Status: **Phase 0 stub**. Implementation lands in Phase 3.

## Screens

- **Model catalog** — browse registered models, filter by framework / size /
  modality.
- **Deploy wizard** — target cluster, runtime (TGI / vLLM), scaling profile,
  canary strategy; emits a control-plane API call.
- **Playground** — live inference against deployed models; SSE streaming from
  the gateway; token-by-token display with cost ticker.
- **Observability embeds** — Grafana-iframed dashboards for latency, throughput,
  GPU utilization, cost-per-1K-tokens.
- **Audit log** — platform mutations with diff view.

## Tech stack

- Node 20 LTS (see `.nvmrc`)
- pnpm 9.x (workspaces-ready)
- Vite 5, React 18, TypeScript 5.x (strict)
- TailwindCSS + shadcn/ui components
- TanStack Query for server state, Zustand for local state
- React Router
- Vitest + React Testing Library
- Playwright for e2e
- Storybook (Phase 3+)

## Local development

```bash
pnpm install
pnpm dev          # vite dev server on :5173
pnpm test         # vitest
pnpm test:e2e     # playwright (headless)
pnpm lint         # eslint + typecheck
pnpm build
```

Set `VITE_API_BASE` / `VITE_GATEWAY_BASE` / `VITE_OIDC_ISSUER` in `.env.local`
(see `.env.example`, landing in Phase 3).

## Deployment

Built as a static bundle and served by nginx behind the same Ingress /
OpenShift Route as the control plane. Helm chart at
[`deploy/helm/frontend`](../../deploy/helm) (Phase 3).

## Troubleshooting

See [`docs/runbooks`](../../docs/runbooks).
