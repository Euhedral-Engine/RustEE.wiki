# RustEE Internals

RustEE executes every computation, timer, file/socket completion, memory reclamation order, and GPU retirement as a `Frame` routed across core-pinned workers with zero locks and zero heap allocations on steady-state hot paths. Because Rust has no tracing garbage collector, changing runtime state (`RoutingState`, edge parents, CPU caches, `Lake` generations) reaches workers through per-reader lock-free mailboxes and thread-local views rather than shared atomic locks or epoch barriers, while single-owner state inside frames and `LatticeSource`s relies on structural move ownership (`FrameBox`, `TypedFrame`) and serialized entry (`SourceCell`).

Every change to a workspace crate is mechanically policed by compile-time lints (`clippy.toml`), source-tree scanners (`lock_scanner.rs`, `layering.rs`, `toolchain_pin.rs`), model checkers (`loom`, Miri), and dual Cargo/Bazel build verification.

For the top-level workspace overview, see [`Home`](Home). For application APIs and caller contracts, consult [`Using`](Using); for workload tuning and performance trade-offs, consult [`Optimizing`](Optimizing).

## Sections

| Section | Focus | Start Here |
|---|---|---|
| [Architecture](Internals-Architecture) | Strict 8-layer crate DAG, feature worlds, unsafe-code boundaries, standing refusal/ownership invariants, and Java-port parity rules. | [Internals-Architecture](Internals-Architecture) |
| [Concurrency & Synchronization](Internals-Concurrency) | Hot-path lock ban, `HotScope` and `LifecycleMutex`, `SourceCell` / `ClaimCell` / `DownstreamSlot` / `KeySlot` memory orderings, and the cells-and-views reclamation model. | [Internals-Concurrency](Internals-Concurrency) |
| [Build, Testing & Benchmarks](Internals-Build-And-Testing) | Dual Cargo + Bazel (`bazel-gen`) workflow, deterministic virtual-time/fake-backend harnesses, Loom, Miri shards, GPU skip enforcement, and control-plane benchmarking. | [Internals-Build-And-Testing](Internals-Build-And-Testing) |
| [Crate Deep Dives](Internals-Crates) | Implementation internals, data layouts, state machines, and drop orders for all 10 workspace crates (Layers 0 through 7). | [Internals-Crates](Internals-Crates) |

## Quick Routing by Task

- **Adding a dependency, feature flag, or test target:** read [Layering & Dependencies](Internals-Architecture-Layering-And-Dependencies) and [Cargo, Bazel & CI](Internals-Build-And-Testing-Cargo-And-Bazel), then run `CARGO_BAZEL_REPIN=1 bazel mod deps --lockfile_mode=update` and `bazel run //:gazelle`.
- **Implementing or modifying a `LatticeSource`:** read [Standing Contracts](Internals-Architecture-Standing-Contracts) and [Synchronization Primitives](Internals-Concurrency-Synchronization-Primitives) (`SourceCell`, `DownstreamSlot`, `KeySlot`, `KeyPacing`).
- **Touching synchronization, `#[allow(clippy::disallowed_*)]`, or lifecycle state:** read [Lock Policy & HotScope](Internals-Concurrency-Lock-Policy-And-Hot-Scope) and [Cells & Views](Internals-Concurrency-Cells-And-Views).
- **Modifying device streams, markers, stage graphs, or CUDA memory:** read [`euhedral-graph`](Internals-Crates-Euhedral-Graph), [`euhedral-memory`](Internals-Crates-Euhedral-Memory), and [`euhedral-gpu`](Internals-Crates-Euhedral-Gpu), paying close attention to weak-pool teardown order and `DeferredCalls`.
- **Modifying async I/O or HTTP/1.1-HTTP/3:** read [`euhedral-io`](Internals-Crates-Euhedral-Io) and [`euhedral-net`](Internals-Crates-Euhedral-Net).
