<!-- Thanks for contributing to CrucibleAI. Keep this template intact; strike
sections through with N/A if they do not apply. -->

## Summary

<!-- One paragraph. What does this PR change and why? Link to issue / ADR. -->

Fixes #

## Type of change

- [ ] feat — new capability
- [ ] fix — bug fix
- [ ] refactor — no behavior change
- [ ] perf — performance improvement
- [ ] docs — documentation only
- [ ] test — tests only
- [ ] build / ci / chore — tooling only
- [ ] BREAKING CHANGE

## Scope

- Components touched:
- Clusters affected (homelab-okd / aws-eks / gcp-gke / none):

## Verification

- [ ] `pre-commit run --all-files` passes locally
- [ ] `task lint` passes for every touched component
- [ ] `task test` passes for every touched component
- [ ] New / changed public APIs have tests
- [ ] New / changed user-facing behavior has docs
- [ ] `terraform plan` clean (if IaC touched)
- [ ] Helm chart lint clean (if chart touched)

## Security & ops

- [ ] No new static secrets or plaintext credentials
- [ ] No new privileged SCC / PSP / capability grants
- [ ] NetworkPolicy impact considered
- [ ] New metrics, logs, and traces follow existing conventions
- [ ] Runbook updated if on-call behavior changes

## ADR

- [ ] This change is scoped under an accepted ADR — link:
- [ ] No ADR required
- [ ] New ADR proposed in this PR — path:

## Screenshots / evidence

<!-- Pastebin-safe logs, `kubectl` outputs, Grafana snapshots, curl transcripts. -->

## Rollout & rollback

<!-- Deploy plan + a one-liner that backs the change out if things go sideways. -->
