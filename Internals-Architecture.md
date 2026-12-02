# Architecture

RustEE's ten workspace crates form a strict, acyclic eight-layer dependency hierarchy enforced across normal, dev, build, and target-specific dependencies. Lower layers provide pure hashing, cache-line-padded lock-free queues, plain zero-allocation collections, and OS topology/affinity primitives; [`euhedral-core`](Internals-Crates-Euhedral-Core) builds the frame execution lattice on top of them; and higher layers express dataflow graphs, kernel-ring I/O, planned host/device memory, sans-IO HTTP/1.1-HTTP/3 networking, and backend-neutral GPU execution purely as `Frame`s and `LatticeSource`s without spawning helper threads or blocking workers.

## Sub-pages

| Page | Coverage |
|---|---|
| [Layering & Dependencies](Internals-Architecture-Layering-And-Dependencies) | Exact layer assignments (0-7), [`layering.rs`](https://github.com/Euhedral-Engine/RustEE/blob/main/euhedral-gpu/tests/layering.rs) enforcement, feature-world unification rules, external dependency constraints, and `unsafe` boundaries. |
| [Standing Contracts](Internals-Architecture-Standing-Contracts) | Core runtime invariants, zero-policy rule, intact-value refusal semantics, blocking-call rules, drop/teardown contracts, and upstream Java correspondence with documented Rust deviations. |
