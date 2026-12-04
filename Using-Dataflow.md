# Non-Blocking Dataflow (`euhedral-graph`)

[`euhedral-graph`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-graph/src/lib.rs) adds stage graphs, completions, in-order resequencing, work-unit admission and device timelines on top of [`euhedral-core`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-core/src/lib.rs). It spawns no thread, blocks no worker and takes no lock on the hot path. It does not re-export `euhedral-core` types (`Frame`, `LatticeSource`, `ControlPlaneLattice`).

## Execution Events: Submission vs. Completion

Every asynchronous step returns at once. Downstream work starts on one of two events:

| Event Kind | Mechanism | When to Use |
|---|---|---|
| **Submission** | The predecessor submits device work and records a [`Marker`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-graph/src/lanes.rs); the successor waits behind that marker on the device (`await_marker`). | Device pipelines where the successor only enqueues device commands. |
| **Completion** | [`Completions`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-graph/src/completions.rs) (or `AsyncIo`) sees readiness without blocking and emits the continuation frame. | Host stages that read results, timers, readiness tokens or quantum retirement. |

## Guides

| Guide | Scope |
|---|---|
| [`Using-Dataflow-Completions-And-Sequencing`](Using-Dataflow-Completions-And-Sequencing) | `Completions` (`after_marker`, `at` timers, `Ready`, `Pending`, `after_retired`, chain ordering, `LanePool` teardown order), `Sequencer` in-order conclusion, and lock-free atomic fan-in. |
| [`Using-Dataflow-Lakes-And-Lanes`](Using-Dataflow-Lakes-And-Lanes) | `Lake` work-unit admission (`UnitGuard`) and `LanePool` / `LaneSource` / `LaneWork` device timelines. |
| [`Using-Dataflow-Stage-Graphs`](Using-Dataflow-Stage-Graphs) | `StageGraph<Q, L>` specs, edges, `QuantumRef`, gates, retries, retirement and shutdown order. |
| [`Using-Dataflow-Work-Pool`](Using-Dataflow-Work-Pool) | `WorkPool`: partitions, waiting frames, readiness callback, thread-safe offers and close. |
