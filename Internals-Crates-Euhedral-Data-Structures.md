# `euhedral-data-structures` (Layer 1)

[`euhedral-data-structures`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-data-structures/src/lib.rs) sits at Layer 1, depending only on `euhedral-hashing` (for `mix32` in `U32SlotMap`) and optionally `loom` under `--cfg loom`. It provides the foundational memory-padded atomics, safe role-typed lock-free chunked queues, single-owner zero-allocation collections, and synchronization cells (`ClaimCell`, `Owned`, `TakeAllStack`, `LifecycleMutex`, `LifecycleRwLock`, `HotScope`) used by every higher crate in the workspace.

## Sub-pages

| Page | Coverage |
|---|---|
| [Padded Atomics & Lock-Free Queues](Internals-Crates-Euhedral-Data-Structures-Atomics-And-Queues) | `CachePadded<T>` 128-byte alignment, Java memory-mode mappings, `AtomicDouble` bit-level CAS, striped adders, `Core` 6-block padded layout, `TaggedSlot` vs. `PointerSlot` / `CompactPointer`, role handles (`Single` / `Multi`), `ChunkPool`, `PartitionedQueue`, and `PlainQueue`. |
| [Plain Hot-Path Collections](Internals-Crates-Euhedral-Data-Structures-Collections) | Single-owner (`&mut self`) zero-steady-state-allocation structures: `IndexedHeap<K>`, `Slab<T>`, intrusive `ListHead` / `ListLink` / `SlotStore`, `IndexPool`, and `U32SlotMap`. |
| Synchronization Cells (`sync`) | Covered in detail in [Lock Policy & HotScope](Internals-Concurrency-Lock-Policy-And-Hot-Scope) (`LifecycleMutex`, `LifecycleRwLock`, `HotScope`) and [Synchronization Primitives](Internals-Concurrency-Synchronization-Primitives) (`ClaimCell`, `ClaimGuard`, `Owned`, `TakeAllStack`). |
