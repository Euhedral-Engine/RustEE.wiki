# Non-Blocking Dataflow (`euhedral-graph`)

[`euhedral-graph`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-graph/src/lib.rs) layers DAG scheduling, completion polling, out-of-order resequencing, work-unit admission, and device timelines directly onto [`euhedral-core`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-core/src/lib.rs). Nothing in `euhedral-graph` spawns a thread, blocks a worker, or holds a lock on per-stage or per-completion paths. Note that `euhedral-graph` re-exports its own public types at the crate root but does **not** re-export `euhedral-core` types (`Frame`, `LatticeSource`, `ControlPlaneLattice`).

## Execution Events: Submission vs. Completion

Every asynchronous step returns immediately upon submission. Downstream work triggers on one of two events:

| Event Kind | Mechanism | When to Use |
|---|---|---|
| **Submission** | Predecessor submits device work and records a [`Marker`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-graph/src/lanes.rs); successor orders itself behind that marker on the device (`await_marker`) without host involvement. | GPU/DMA pipelines where the successor only enqueues device commands and does not inspect host-side results. |
| **Completion** | A worker runs the poll key frame of [`Completions`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-graph/src/completions.rs) (or `AsyncIo`), observes readiness without blocking, and emits the continuation `FrameBox` onto the lattice. | Host stages that inspect results, timers, host readiness tokens, or terminal quantum retirement. |

## Guides

| Guide | Scope |
|---|---|
| [`Using-Dataflow-Completions-And-Sequencing`](Using-Dataflow-Completions-And-Sequencing) | `Completions` (`after_marker`, `at` timers, `Ready`, `Pending`, `after_retired`, chain ordering, `LanePool` teardown order), `Sequencer` in-order conclusion, and lock-free atomic fan-in. |
| [`Using-Dataflow-Lakes-And-Lanes`](Using-Dataflow-Lakes-And-Lanes) | `Lake` work-unit admission (`UnitGuard`, busy periods, idle detach) and `LanePool` / `LaneSource` / `LaneWork` device timeline execution. |
| [`Using-Dataflow-Stage-Graphs`](Using-Dataflow-Stage-Graphs) | `StageGraph<Q, L>` specs, submission/completion/external edges, `QuantumRef` pinning, gates (`pass_gate`, `cx.hold()`), retries, abandonment, retirement contracts, and shutdown order. |
