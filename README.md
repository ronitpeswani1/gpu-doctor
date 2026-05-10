# gpu-doctor

Diagnose why your GPU is idle. Drop in a PyTorch Profiler trace, get a root-cause verdict.

## Packages
- `packages/engine` — the diagnostic engine (Python library)
- `packages/cli` — `gpu-doctor` CLI built on the engine
- `packages/web` — Next.js dashboard for uploading and viewing traces
- `fixtures` — sample PyTorch Profiler traces for testing
