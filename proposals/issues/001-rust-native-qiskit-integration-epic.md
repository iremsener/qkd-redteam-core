# [EPIC] Rust-native Qiskit integration

## Goal

Move the performance-sensitive QKD simulation core to Rust while preserving the
current Python API and integrating circuit construction, transpilation, and
execution with Qiskit-compatible backends — delivered as an SDK with a stable
Rust API, a Python package, a CLI and versioned schemas.

Design documents:

- [Proposal 0001 — Hardware-calibrated quantum experiment model](../0001-hardware-calibrated-quantum-experiment-model.md)
- [Proposal 0002 — SDK architecture and Rust–Qiskit technology stack](../0002-sdk-architecture-and-technology-stack.md)

## Scope

- Rust workspace and core domain model
- Backend-neutral circuit IR, RNG streams, schemas and units
- Safe Qiskit integration boundary (Python API primary, C API opt-in)
- BB84, B92, and E91 implementations
- Physical channel, source, detector, attack, and defense models
- Exact, MCWF and photonic-event solvers
- Security metrics with confidence intervals and decoy-state estimation
- Python bindings, CLI and backward compatibility
- Verification, CI, packaging, release, performance and documentation

## SDK deliverables

| Deliverable | Form |
|---|---|
| `qkd-redteam-core` | Python wheel (abi3, CPython ≥ 3.10) with extras `qiskit`, `aer`, `ibm`, `lab` |
| `qkd-core`, `qkd-protocols`, `qkd-sim`, `qkd-qasm` | Rust crates |
| `qkd-redteam` | CLI binary and Python console script |
| JSON Schemas | Experiment, calibration and result schemas, versioned |
| Docs | User guide, API reference, capability matrix, ADRs |

## Success criteria

- Rust can construct and execute BB84, B92, and E91 experiments.
- Qiskit-specific types remain outside the protocol domain core.
- Existing Python entry points continue to work or have documented shims.
- Simulation runs are reproducible from a root seed, independent of thread count.
- Noise and detector models can consume laboratory calibration snapshots.
- Rust, Python, and Qiskit compatibility tests pass in CI.
- Releases are published from CI with trusted publishing and an SBOM.

## Child issues

| Phase | Issues |
|---|---|
| 0 Decide | [#2 Integration boundary](002-decide-rust-qiskit-integration-boundary.md), [#17 Legacy engines as seeded oracle](017-legacy-python-engines-as-seeded-parity-oracle.md), [#26 SDK API and stability](026-sdk-public-api-and-stability-policy.md) |
| 1 Foundation | [#3 Cargo workspace](003-bootstrap-cargo-workspace-and-qiskit-discovery.md), [#18 RNG streams](018-deterministic-rng-streams.md), [#19 Schemas, units, calibration](019-schemas-units-and-calibration-ingestion.md), [#20 Circuit IR and OpenQASM 3](020-backend-neutral-circuit-ir-and-openqasm3.md), [#4 Safe C API wrappers](004-safe-qiskit-c-api-wrappers.md) |
| 2 Reference physics | [#5 Experiment and physics model](005-hardware-calibrated-quantum-experiment-model.md), [#6 Execution backend](006-pluggable-quantum-execution-backend.md), [#21 Kraus and density matrix](021-kraus-channels-and-density-matrix-solver.md) |
| 3 Protocols | [#7 BB84](007-bb84-circuit-generation-in-rust.md), [#8 B92](008-b92-circuit-generation-in-rust.md), [#10 Intercept-resend](010-intercept-resend-attack.md), [#9 E91](009-e91-and-chsh-in-rust.md) |
| 4 Optical and open systems | [#11 Noise](011-channel-and-detector-noise.md), [#22 Lindblad and MCWF](022-lindblad-and-mcwf-solvers.md), [#23 Photonic event engine](023-photonic-event-engine.md), [#25 Security metrics](025-security-metrics-decoy-estimation-and-confidence-intervals.md), [#12 PNS and decoy state](012-pns-and-decoy-state-hybrid-model.md) |
| 5 SDK surface | [#13 Python bindings](013-python-bindings-with-pyo3.md), [#24 Qiskit Python/Aer adapter](024-qiskit-python-and-aer-adapter.md), [#27 CLI](027-command-line-runner.md) |
| 6 Quality and release | [#14 Parity tests](014-statistical-parity-and-regression-tests.md), [#15 CI](015-rust-python-qiskit-ci.md), [#28 Release and supply chain](028-release-engineering-and-supply-chain.md), [#29 Performance](029-performance-baselines.md), [#16 Documentation](016-rust-qiskit-documentation.md) |

## Labels

`epic`, `rust`, `qiskit`, `qkd`, `sdk`
