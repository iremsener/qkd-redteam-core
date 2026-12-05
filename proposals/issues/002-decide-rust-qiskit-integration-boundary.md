# [RFC] Decide the Rust–Qiskit integration boundary

## Problem

Qiskit offers several possible integration paths: its experimental C API (used
either standalone or from inside a Python extension), the public Python API
reached through PyO3, OpenQASM interchange, and remote execution through
`qiskit-ibm-runtime`. Their feature coverage, deployment requirements, and
stability differ.

## Goal

Select and document the primary Rust–Qiskit boundary before implementation
couples protocol code to an incomplete or unstable interface.

## Known constraints (checked December 2026; re-check when writing the ADR)

- The C API is experimental. An extension built against Qiskit 2.N.0 is only
  guaranteed to run on 2.N.x. `qk_api_version()` reports the loaded version in
  `QISKIT_VERSION_HEX` format.
- Since Qiskit 2.4 the C headers ship in the `qiskit` wheel and are located
  with `qiskit.capi.get_include()`. A Python extension must define
  `QISKIT_PYTHON_EXTENSION` before including `qiskit.h` and call `qk_import()`
  once per compilation unit before any other `qk_*` call.
- A standalone `libqiskit` is only available by building Qiskit from source
  (`make c`, which needs Rust, a C11 compiler and `cbindgen`). The library links
  the Python runtime.
- The C API covers `QkCircuit`, `QkParam`, registers, `QkTarget`, `QkDag`,
  transpiler stages and passes, `QkObs`, and Python conversion functions
  (`qk_circuit_to_python_full`, `qk_circuit_borrow_from_python`,
  `qk_target_borrow_from_python`, …).
- The C API has no simulator, no Sampler/Estimator primitives and no noise
  model. Every execution path except the native Rust solvers goes through
  Python.
- Qiskit 2.6 requires Python ≥ 3.10; `qiskit-aer` 0.18 requires Python ≥ 3.11
  and is in reduced maintenance.

## Candidate modes

Described in detail in
[Proposal 0002 §3](../0002-sdk-architecture-and-technology-stack.md#3-qiskit-integration-modes):

| Mode | Summary |
|---|---|
| M1 Python API | Rust emits a backend-neutral circuit IR (#20); a Python adapter builds `QuantumCircuit` and executes through Sampler, Aer or Runtime; Rust calls it through a PyO3 bridge. |
| M2 C API, extension mode | Optional `_qiskit_capi` module built per Qiskit minor; builds `QkCircuit` natively and converts it to Python. |
| M3 C API, standalone | Rust binaries link a source-built `libqiskit`. |
| M4 OpenQASM 3 | Text interchange emitted by `qkd-qasm`. |

Proposed outcome for the ADR: **M1 primary, M2 opt-in accelerator behind the
`qiskit-capi` Cargo feature, M3 for CI/HPC only, M4 always available.** The
reasoning (tiny circuits plus shot-class batching mean the C API offers
transpilation and a Rust-only construction path, not execution speed) must be
confirmed or rejected by the measurements below.

## Required investigation

- [ ] **PoC 1 (M3):** Rust binary links a source-built `libqiskit`, builds a
  circuit with `H`, `CX` and two measurements, transpiles it against a
  `QkTarget`, prints the instruction count, and frees every object.
- [ ] **PoC 2 (M2):** PyO3 extension compiles a C shim (`cc` crate) that defines
  `QISKIT_PYTHON_EXTENSION`, calls `qk_import()` from the module init function,
  and exports plain functions Rust can call. Builds the same circuit and returns
  it to Python with `qk_circuit_to_python_full`. Record whether `bindgen` can
  bind the extension-mode symbol table directly, or whether the shim is
  required.
- [ ] **PoC 3 (M1):** PyO3 code builds the same circuit through the Python API
  and runs it with `StatevectorSampler` (and Aer if installed).
- [ ] Measure for each PoC: build time, wheel size, cold-start time and time
  per 8-circuit BB84 batch at 10⁴ and 10⁶ shots.
- [ ] Record circuit, transpiler, simulator, noise, and hardware execution
  coverage per mode.
- [ ] Compare Python runtime, dynamic linking, packaging, and cross-platform
  costs (Linux x86_64/aarch64, macOS arm64, Windows x86_64).
- [ ] Define the fallback when the installed Qiskit minor differs from the one
  `_qiskit_capi` was built against (proposed: warn and use M1).

## Decision constraints

- Protocol and physics domain types cannot depend on Qiskit types.
- Experimental ABI changes must be isolated behind an adapter.
- The selected design must support both local simulation and laboratory use.
- Unsupported behavior must be discoverable through backend capabilities.
- The core Python wheel must not depend on one Qiskit minor version.
- Two copies of the Qiskit runtime (standalone library and Python package) must
  never be loaded in one process.

## Acceptance criteria

- [ ] PoCs 1–3 are committed under `rust/spikes/` with build instructions.
- [ ] The alternatives and trade-offs are documented in `docs/adr/0001-qiskit-integration-boundary.md`.
- [ ] The primary integration path and fallback path are selected.
- [ ] Python runtime requirements are explicit (minimum Python per extra).
- [ ] Supported Qiskit versions and upgrade policy are defined (which minors
  M2 is built for; how fast a new minor is adopted; when an old one is dropped).
- [ ] Packaging and dynamic-library risks are documented, including
  `DYLD_LIBRARY_PATH`/`rpath` handling for M3.
- [ ] The decision is reviewed before Issues #3 and #4 are finalized.

## Dependencies

None.

## Labels

`architecture`, `research`, `rust`, `qiskit`
