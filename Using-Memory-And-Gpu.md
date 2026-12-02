# Planned Memory and Asynchronous GPU Execution

[`euhedral-memory`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-memory/src/lib.rs) (layer 5) and [`euhedral-gpu`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-gpu/src/lib.rs) (layer 6) pair lock-free residency planning with non-blocking GPU submission, cross-stream markers, frame-driven retirements, runtime kernel compilation, and CUDA Graph capture/replay.

When compiled with `feature = "cuda"`, both crates share the single runtime-loaded CUDA driver ([`cuda::Driver::shared`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-memory/src/cuda/mod.rs), loaded via `dlopen` / `LoadLibrary` with zero build-time CUDA toolkit link dependencies) and the same primary `Arc<Device>` context per GPU ordinal.

## Core Design Principles

1. **Plan once, allocate once, reuse:** Admit an entire session's working set through [`Planner::admit`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-memory/src/admission.rs), back it with [`SlotArena`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-memory/src/arena.rs) or [`ScratchArena`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-memory/src/arena.rs), and lease buffers through lock-free free lists with zero steady-state backend calls.
2. **Ownership or driver serialization instead of locks:** Owned [`Stream`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-gpu/src/api.rs) submitters take `&mut self` inside a `LatticeSource`, while [`Lane`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-gpu/src/api.rs) handles share streams safely across `StageGraph` workers via atomic marker-ring claims and `RetireCell`s.
3. **Host workers never block on GPU progress:** Cross-stream dependencies execute on the device (`await_marker`), completions arrive as frames (`Completions::after_marker`, `retire_into`, `Completions::after_retired`), and context-stalling CUDA frees wait inside [`DeferredCalls`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-memory/src/deferred.rs) until lanes are idle.

## Guides

| Guide | Scope |
|---|---|
| [`Using-Memory-And-Gpu-Memory-Planning`](Using-Memory-And-Gpu-Memory-Planning) | `Planner` budgets, owners, scopes, elastic `GiveBacks`, `admit` reservations, `SlotArena` / `ScratchArena`, `TierPool` & `Mover`, `Reaper`, `DeferredCalls` wiring contracts, `IoMemory` host leases, CUDA backends, and leak checking. |
| [`Using-Memory-And-Gpu-Gpu-Streams-And-Kernels`](Using-Memory-And-Gpu-Gpu-Streams-And-Kernels) | Owned `Stream` vs. shared `Lane` models, `Marker` ordering rules, retirement and sticky `Poison` fault contracts, `Module` loading (`from_source` / `from_image`), `Args` / `Launch` / `TensorMap`, and `Graph` capture/replay (`GraphCache`, `SharedGraphCache`, `GraphHold`). |
| [`Using-Memory-And-Gpu-Device-Lifecycle-And-Testing`](Using-Memory-And-Gpu-Device-Lifecycle-And-Testing) | The required 6-step teardown sequence to release a CUDA primary context cleanly (`primary_context_active == false`), permanent retention edge cases, and deterministic GPU-less testing with `FakeGpu`, `FakeContext`, `FakePinnedHost`, and `StageHarness`. |
