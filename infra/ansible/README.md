# `infra/ansible/`

Node preparation for baremetal and VM-based clusters. Focused on the
homelab OKD target; role contents are generic enough to run against any
RHEL-family or Debian-family node if needed.

> Status: **Phase 0 stub**. Roles land in Phase 5.

## Roles

| Role | Purpose |
|---|---|
| [`roles/gpu-driver`](roles/gpu-driver) | Install + pin NVIDIA drivers (datacenter branch) and match kernel modules; reboot-aware; verifies `nvidia-smi` post-run. |
| [`roles/container-toolkit`](roles/container-toolkit) | NVIDIA Container Toolkit, CRI-O / containerd config, `nvidia` runtime registration. |
| [`roles/node-prep`](roles/node-prep) | Kernel tuning (hugepages, `transparent_hugepage`, `sysctl`, `ulimit`), NUMA alignment hints, network tuning (jumbo frames where applicable), security baseline (SELinux enforcing, auditd rules, SSH hardening). |
| [`roles/model-warmup`](roles/model-warmup) | Pre-pulls model weights into a local cache so first-pod cold start is bounded by container start, not weight download. |

All roles are **idempotent**; reruns should report zero changed tasks on a
converged host.

## Playbooks

`playbooks/` (Phase 5) wires role combinations:

- `site.yml` — the full node-prep pipeline.
- `gpu-only.yml` — driver + container toolkit on an existing node.
- `rotate-weights.yml` — refresh `model-warmup` cache.

## Inventory

`inventory/` holds a dynamic-inventory plugin (Phase 5) that fetches node
lists from the OKD cluster via `kubectl get nodes` + a static overrides
layer in `group_vars/`.

## Testing

- `ansible-lint` on every commit (pre-commit).
- `molecule` scenarios per role (Docker driver for CI, libvirt driver for
  the homelab) — Phase 5.
- `site.yml` is exercised nightly against a throwaway VM pool.
