# Build, Testing & Benchmarks

RustEE maintains parity across Cargo and Bazel on Linux and Windows, enforces toolchain and manifest invariants as automated tests, verifies concurrent data structures under both `loom` and Miri, and rejects wall-clock timing flakiness in favor of virtual clocks and deterministic fake hardware backends.

## Sub-pages

| Page | Coverage |
|---|---|
| [Cargo, Bazel & CI](Internals-Build-And-Testing-Cargo-And-Bazel) | Toolchain pins (`toolchain_pin.rs`), `@euhedral_build//bazel-gen` (`bazel_gen.toml`), the three feature worlds, lockfile repinning (`cargo-bazel-lock.json`), `[package.metadata.bazel]`, Windows 260-character path budget, and CI workflow/PR rules. |
| [Deterministic Testing, Loom & Miri](Internals-Build-And-Testing-Deterministic-Testing) | Sans-IO split-invariance testing, `StepClock`, `FakeDevice` / `FakeLanes` / `StageHarness`, `FakeGpu` / `FakeContext`, `FakePinnedHost`, `win::sim::SimSys`, counting-allocator zero-alloc proofs, Loom models, Miri shards, and GPU test skip rules. |
| [Benchmarks & Profiling](Internals-Build-And-Testing-Benchmarks-And-Profiling) | Running `high_contention_throughput`, `push_path`, and `idle_polls`, core isolation, release LTO/`panic = "unwind"` invariants, target-CPU flags, PGO, and `llvm-bolt` post-link optimization. |
