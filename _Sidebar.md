**[Home](Home)**

### [Using RustEE](Using)
- [Execution Model, Invariants, and Hashing](Using-Execution-Model)
- [Frames, Sources, and the Lattice](Using-Frames-And-Lattice)
- **[Non-Blocking Dataflow](Using-Dataflow)**
  - [Completions, Sequencing, and Fan-In](Using-Dataflow-Completions-And-Sequencing)
  - [Lakes and Device Lanes](Using-Dataflow-Lakes-And-Lanes)
  - [Per-Quantum Stage Graphs](Using-Dataflow-Stage-Graphs)
- **[Asynchronous I/O and HTTP Networking](Using-Io-And-Networking)**
  - [File, Directory, Socket, and kTLS I/O](Using-Io-And-Networking-Async-Io)
  - [Multi-Protocol HTTP Server and Codecs](Using-Io-And-Networking-Http-Server)
  - [Streaming HTTP Client and Async DNS](Using-Io-And-Networking-Http-Client-And-Dns)
- **[Planned Memory and Asynchronous GPU Execution](Using-Memory-And-Gpu)**
  - [Memory Budgets, Admission, Arenas, and Deferred Frees](Using-Memory-And-Gpu-Memory-Planning)
  - [GPU Streams, Shared Lanes, Kernels, and Graphs](Using-Memory-And-Gpu-Gpu-Streams-And-Kernels)
  - [Device Teardown Order and Deterministic GPU Testing](Using-Memory-And-Gpu-Device-Lifecycle-And-Testing)

### [Optimizing](Optimizing)
- [Cache, SMT, and NUMA Locality vs. Load Distribution](Optimizing-Locality-And-Sharding)
- [Batching vs. Tail Latency and Head-of-Line Blocking](Optimizing-Batching-And-Hol-Blocking)
- [Zero-Allocation Steady State](Optimizing-Zero-Allocation-Steady-State)
- [Kernel, Transport, and Crypto Offloads](Optimizing-Io-And-Network-Offloads)
- [GPU Submission Overhead, Context Stalls, and Tiered DMA](Optimizing-Gpu-And-Memory-Transfers)
- [Worker Idling, Wakeup Latency, and Power](Optimizing-Idling-And-Power)
- [Observability, Benchmarking, and Compiler/PGO/BOLT Tuning](Optimizing-Observability-And-Builds)

### [Internals](Internals)
- **[Architecture](Internals-Architecture)**
  - [Layering & Dependencies](Internals-Architecture-Layering-And-Dependencies)
  - [Standing Contracts](Internals-Architecture-Standing-Contracts)
- **[Concurrency & Synchronization](Internals-Concurrency)**
  - [Lock Policy & HotScope](Internals-Concurrency-Lock-Policy-And-Hot-Scope)
  - [Synchronization Primitives](Internals-Concurrency-Synchronization-Primitives)
  - [Cells & Views](Internals-Concurrency-Cells-And-Views)
- **[Build, Testing & Benchmarks](Internals-Build-And-Testing)**
  - [Cargo, Bazel & CI](Internals-Build-And-Testing-Cargo-And-Bazel)
  - [Deterministic Testing, Loom & Miri](Internals-Build-And-Testing-Deterministic-Testing)
  - [Benchmarks & Profiling](Internals-Build-And-Testing-Benchmarks-And-Profiling)
- **[Crate Deep Dives](Internals-Crates)**
  - [euhedral-hashing](Internals-Crates-Euhedral-Hashing)
  - [euhedral-data-structures](Internals-Crates-Euhedral-Data-Structures)
  - [euhedral-hardware-utils](Internals-Crates-Euhedral-Hardware-Utils)
  - [euhedral-core](Internals-Crates-Euhedral-Core)
  - [euhedral-graph](Internals-Crates-Euhedral-Graph)
  - [euhedral-io](Internals-Crates-Euhedral-Io)
  - [euhedral-memory](Internals-Crates-Euhedral-Memory)
  - [euhedral-net](Internals-Crates-Euhedral-Net)
  - [euhedral-gpu](Internals-Crates-Euhedral-Gpu)
  - [euhedral-benchmarks](Internals-Crates-Euhedral-Benchmarks)
