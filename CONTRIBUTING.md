# Contributing to CrucibleAI

Thanks for taking the time to contribute. CrucibleAI is built as a production-grade reference platform; contributions are expected to meet the bar a Staff Platform Engineer would set during code review.

## Code of conduct

Be respectful, assume good faith, and keep discussions technical. Harassment or discriminatory behavior is not tolerated.

## Ways to contribute

- **Bug reports** — file an issue using the *Bug report* template. Include a minimal reproduction and the cluster target.
- **Feature requests** — file an issue using the *Feature request* template. Scope, non-goals, and user impact are required.
- **Architecture changes** — open an *ADR proposal* issue first. Substantive design changes land as ADRs under [docs/architecture/adr](docs/architecture/adr) **before** code.
- **Pull requests** — see below.

## Local development

Prerequisites:

| Tool | Version | Why |
|---|---|---|
| [Task](https://taskfile.dev) | 3.x | top-level task runner |
| [uv](https://docs.astral.sh/uv/) | latest | Python packaging (control plane) |
| Rust | stable (rustup) | gateway |
| Node | 20 LTS (nvm / `.nvmrc`) | frontend |
| pnpm | 9.x | frontend package manager |
| Docker | latest | local services |
| pre-commit | latest | git hooks |
| kubectl | 1.30+ | cluster ops |
| helm | 3.14+ | chart work |
| kind or minikube | latest | optional local cluster |

Bootstrap once after cloning:

```bash
pre-commit install --install-hooks
task --list
```

Per-component setup lives in each `apps/*/README.md` and `infra/*/README.md`.

## Commit style

We use [Conventional Commits](https://www.conventionalcommits.org/). The `commitizen` pre-commit hook enforces the format on `commit-msg`.

```
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

Allowed types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore`, `revert`.

Examples:

- `feat(control-plane): add model registry CRUD`
- `fix(gateway): avoid dropping SSE frame on upstream reset`
- `docs(adr): record choice of Argo CD for GitOps (ADR-0002)`

One logical change per commit. Large changes land as a stack of small, reviewable commits — not a single 5k-line drop.

## Pull requests

Before opening a PR:

1. `pre-commit run --all-files` is clean.
2. `task lint` and `task test` pass for any component you touched.
3. Any new public API has tests *and* docs.
4. Breaking changes are called out with `BREAKING CHANGE:` in the commit footer.
5. If the change adds or modifies an architectural boundary, an ADR is attached.

PR template checklist is enforced — do not delete sections, strike them through with `N/A` if they do not apply.

## Testing expectations

| Component | Tooling | Bar |
|---|---|---|
| control-plane | pytest, coverage, testcontainers-python | ≥80% line coverage |
| inference-gateway | `cargo test`, `cargo bench` (criterion) | perf regressions >5% block merge |
| frontend | Vitest + Playwright | critical flows covered |
| IaC | `terraform plan` in CI against real providers | plans must be clean |
| Ansible | `ansible-lint`, molecule (Phase 5+) | roles are idempotent |

Never skip hooks (`--no-verify`) to bypass a failing gate. Fix the underlying issue.

## ADR workflow

1. Open an *ADR proposal* issue to outline the question.
2. Copy [docs/architecture/adr/template.md](docs/architecture/adr/template.md) to the next `NNNN-short-kebab.md`.
3. Open a PR. Status starts as `proposed`.
4. After review, status becomes `accepted` (or `rejected`, kept for history).
5. ADRs are immutable once accepted; supersede with a new ADR that links the old one.

## Security issues

Do **not** file security issues in the public tracker. Follow [SECURITY.md](SECURITY.md).

## License

By contributing you agree your work is licensed under the [Apache License 2.0](LICENSE).
