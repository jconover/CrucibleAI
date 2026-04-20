# Model runtimes

Helm chart values and deployment patterns for the model-serving runtimes
CrucibleAI supports.

> Status: **Phase 0 stub**. Real values + Helm sub-charts land in Phase 2+.

## Supported runtimes

| Runtime | Use case | Notes |
|---|---|---|
| [Hugging Face TGI](tgi) | Default for transformer LLMs, continuous batching, token streaming. | Tensor-parallel across GPUs on a single node; multi-node via sharded layers. |
| [vLLM](vllm) | Throughput-first serving with PagedAttention. | Better token/s on high-concurrency workloads; first-class OpenAI-compatible API. |

Which runtime to pick for a given model is captured per-model in the deploy
wizard and stored on the `DeploymentManifest` in the control plane.

## Layout

```
services/model-runtimes/
├── tgi/
│   ├── Chart.yaml          # (Phase 2)
│   ├── values.yaml         # shared defaults
│   └── models/             # one values file per model (tgi-llama3-8b.yaml, …)
└── vllm/
    ├── Chart.yaml          # (Phase 2)
    ├── values.yaml
    └── models/
```

## GPU scheduling

- Workloads request `nvidia.com/gpu` resources and land on nodes labelled
  `accelerator=nvidia-<family>` (`a100`, `a10g`, `l4`, `h100`, …).
- `tolerations` on `nvidia.com/gpu=present:NoSchedule` are set by default so
  non-GPU workloads never land on GPU nodes.
- A **CPU-only fallback model** (e.g. `TinyLlama-1.1B-Chat-GGUF` via llama.cpp)
  runs in CI so functional tests do not require GPUs.

## Operational notes

- Models pull from a private OCI-backed registry (Phase 4). Node prep
  warm-pulls weights during Ansible (`model-warmup` role) to cut cold-start
  time on first-pod scheduling.
- Rollouts use Argo Rollouts with a Prometheus `AnalysisTemplate` — p95
  latency and error rate gate promotion. See [gitops/runtimes](../../gitops/runtimes).
