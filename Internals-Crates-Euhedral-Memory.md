# `euhedral-memory` (Layer 5)

[`euhedral-memory`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-memory/src/lib.rs) sits at Layer 5, building on `euhedral-core`, `euhedral-graph`, `euhedral-hardware-utils`, `euhedral-data-structures`, and `euhedral-hashing` (plus runtime `libc`/`windows-sys` dynamic loading under feature `cuda`). It cleanly separates **policy-free accounting and residency planning** (`Planner`, `admit`, `SlotArena`, `ScratchArena`, `TierPool`, `Mover` -- none of which touches an allocator or blocks) from **physical allocation backends and driver call deferral** (`Backend`, `Reaper`, `cuda::*`, `DeferredCalls`, `FakePinnedHost`) and **host-accessible DMA/I/O memory loans** (`IoMemory`, `HostSlotLease`, `HostAllocation`).

## Sub-pages

| Page | Coverage |
|---|---|
| [Planner, Admission, Arenas & Tiers](Internals-Crates-Euhedral-Memory-Planner-Admission-And-Tiers) | Lock-free `Planner` (`LocationSpec`, generation-tagged `OwnerId`, `Scope`, RAII `Claim`, `Elastic` & `GiveBacks`), `admit` & `PlanItem::tiered` (`Reservation`), `SlotArena`/`ScratchArena`, and `TierPool`/`Mover` async copies (`Moves` pump key frame, dual-claim move invariant). |
| [Backends, CUDA Driver & `DeferredCalls`](Internals-Crates-Euhedral-Memory-Backends-Cuda-And-Deferral) | `Backend` & single-consumer `Reaper`, shared runtime-loaded `cuda::Driver` & primary-context `Device`, `DeviceMemory` / `StreamPool` / `Vmm` / `PinnedHost`, CUDA context-stall measurements & `DeferredCalls` (`WeakDeferral`, `Bounds`, OOM `Ticket::run_through`), `FakePinnedHost`, and `IoMemory` host wrappers. |
