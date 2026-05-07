# dynamo-vllm-deepep-v2-efa

NVIDIA Dynamo disaggregated inference + vLLM PR #41183 + DeepEP V2 + AWS EFA.

**Status:** build-in-progress. First image push is pending (see `docker/Dockerfile`).

## Image cascade

```
nvidia/cuda:13.0.0-devel-ubuntu24.04                     (public)
  └── deepep-v2-efa-base:v0.2.5-sm90a                    (base: NCCL patched, EFA, DeepEP V2)
        └── vllm-deepep-v2-efa:fast-4eff12845f68         (vLLM PR #41183 overlay)
              └── dynamo-vllm-deepep-v2-efa:v0.2.5-sm90a (this repo: adds Dynamo SDK + NIXL)
```

Parent base: https://github.com/antonai-work/deepep-v2-efa-base
Parent vLLM: https://github.com/antonai-work/vllm-deepep-v2-efa

## What this adds on top of vLLM-DeepEP-V2

- `ai-dynamo` Python SDK (worker + frontend bindings)
- NIXL (NVIDIA Inference Transfer Library) for Dynamo's KV-cache transfer
- Dynamo Rust CLI for worker registration
- DGD (`DynamoGraphDeployment` CR) manifests for disaggregated prefill/decode on `ml.p5.48xlarge`

## Licensing

MIT. NVIDIA Dynamo itself is under its own license (Apache 2.0 / NVIDIA).
