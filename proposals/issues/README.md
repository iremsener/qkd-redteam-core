# Rust–Qiskit Integration Backlog

This directory contains the proposed implementation backlog for moving the QKD
simulation core to Rust, integrating it with Qiskit and laboratory systems, and
shipping the result as an SDK.

Design documents:
[Proposal 0001](../0001-hardware-calibrated-quantum-experiment-model.md) (experiment model) and
[Proposal 0002](../0002-sdk-architecture-and-technology-stack.md) (SDK architecture, technology stack, audit of v0.1).

| Issue | Title | Milestone | Depends on |
|---|---|---|---|
| [#1](001-rust-native-qiskit-integration-epic.md) | Rust-native Qiskit integration | Epic | — |
| [#2](002-decide-rust-qiskit-integration-boundary.md) | Decide the Rust–Qiskit integration boundary | Architecture | — |
| [#3](003-bootstrap-cargo-workspace-and-qiskit-discovery.md) | Bootstrap Cargo workspace and Qiskit discovery | Foundation | #2 |
| [#4](004-safe-qiskit-c-api-wrappers.md) | Implement safe Qiskit C API wrappers | Foundation | #2, #3, #20 |
| [#5](005-hardware-calibrated-quantum-experiment-model.md) | Define a hardware-calibrated experiment model | Core physics | — |
| [#6](006-pluggable-quantum-execution-backend.md) | Introduce a pluggable execution backend | Architecture | #2, #5, #20 |
| [#7](007-bb84-circuit-generation-in-rust.md) | Implement BB84 circuit generation in Rust | Protocols | #5, #6, #18, #20 |
| [#8](008-b92-circuit-generation-in-rust.md) | Implement B92 circuit generation in Rust | Protocols | #5, #6, #18, #20 |
| [#9](009-e91-and-chsh-in-rust.md) | Implement E91 and CHSH evaluation in Rust | Protocols | #5, #6, #18, #20 |
| [#10](010-intercept-resend-attack.md) | Implement circuit-level intercept-resend | Red team | #7, #8 |
| [#11](011-channel-and-detector-noise.md) | Implement channel and detector noise | Physics | #5–#9, #21, #23 |
| [#12](012-pns-and-decoy-state-hybrid-model.md) | Implement PNS and decoy-state hybrid models | Red/blue team | #5, #11, #23, #25 |
| [#13](013-python-bindings-with-pyo3.md) | Expose the Rust engine through PyO3 | Python API | #3 (skeleton); #6–#12, #17, #26 |
| [#14](014-statistical-parity-and-regression-tests.md) | Add statistical parity and regression tests | Quality | #7–#13, #17, #21–#25 |
| [#15](015-rust-python-qiskit-ci.md) | Add Rust, Python, and Qiskit CI | Delivery | #3, #13, #14 |
| [#16](016-rust-qiskit-documentation.md) | Document setup, architecture, and migration | Documentation | #13–#15, #26, #27 |
| [#17](017-legacy-python-engines-as-seeded-parity-oracle.md) | Freeze v0.1 NumPy engines as a seeded legacy layer | Legacy | — |
| [#18](018-deterministic-rng-streams.md) | Deterministic RNG stream derivation | Foundation | #3 |
| [#19](019-schemas-units-and-calibration-ingestion.md) | Versioned schemas, units and calibration ingestion | Foundation | #3, #5 |
| [#20](020-backend-neutral-circuit-ir-and-openqasm3.md) | Backend-neutral circuit IR and OpenQASM 3 export | Foundation | #3, #5 |
| [#21](021-kraus-channels-and-density-matrix-solver.md) | Kraus channels and exact density-matrix solver | Physics | #5, #6, #18, #20 |
| [#22](022-lindblad-and-mcwf-solvers.md) | Lindblad and MCWF solvers | Physics | #18, #21 |
| [#23](023-photonic-event-engine.md) | Photonic event Monte Carlo engine | Physics | #5, #18, #19 |
| [#24](024-qiskit-python-and-aer-adapter.md) | Qiskit Python-API adapter (Sampler, Aer, Runtime) | Qiskit | #2, #6, #11, #13 (skeleton), #20 |
| [#25](025-security-metrics-decoy-estimation-and-confidence-intervals.md) | Security metrics, decoy estimation, confidence intervals | Analysis | #5, #19 |
| [#26](026-sdk-public-api-and-stability-policy.md) | SDK public API, versioning and stability policy | SDK | #2 |
| [#27](027-command-line-runner.md) | Command-line runner | SDK | #6, #19, #25 |
| [#28](028-release-engineering-and-supply-chain.md) | Wheels, publishing and supply-chain checks | Release | #13, #15, #26 |
| [#29](029-performance-baselines.md) | Benchmarks and performance baselines | Performance | #7, #17, #23 |

## Recommended order

Phases can overlap where dependencies allow; #17 and #5 can start immediately.

1. **Decide:** `#2 → #26`, in parallel `#17` and `#5`
2. **Foundation:** `#3 → #18, #19, #20 → #4`, plus the #13 skeleton
3. **Reference physics:** `#6 → #21`
4. **Protocols:** `#7 → #8 → #10 → #9`
5. **Optical and open systems:** `#23 → #11 → #22, #25 → #12`
6. **SDK surface:** `#24 → #13 (full) → #27`
7. **Quality and release:** `#14 → #15 → #29 → #28 → #16`

The previous order (`… → #7 → #10 → #11 → #8 …`) scheduled #10 before #8 even
though #10 depends on #8; the order above fixes that.

## Creating these issues on GitHub

Issue numbers in these files are planning numbers. When the issues are created
on GitHub the real numbers may differ; update the links in one pass after
creation.
