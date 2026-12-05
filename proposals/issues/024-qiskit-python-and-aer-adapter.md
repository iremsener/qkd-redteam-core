# [Qiskit] Python-API execution adapter (Sampler, Aer, IBM Runtime)

## Problem

The Qiskit C API has no simulator, primitives or noise model, so every
Qiskit-based execution must go through Python. The backlog had no issue for
this path (mode M1 in Proposal 0002), even though it is the proposed primary
Qiskit integration and the only route to Aer and hardware.

## Goal

Implement `qkd_redteam_core.backends.qiskit`: Python backends that consume IR
circuit batches (#20), execute them with Qiskit, and plug into the Rust
orchestration through the `PyBackend` bridge (#6).

## Technical design

- Backend ids: `qiskit.sampler` (`StatevectorSampler`, exact reference, no
  noise), `qiskit.aer` (`AerSimulator` + `NoiseModel`), `qiskit.runtime`
  (`qiskit_ibm_runtime.SamplerV2` on a selected device).
- IR → `QuantumCircuit` with the public Python API only (no private modules),
  so any supported Qiskit 2.x minor works.
- Noise mapping (table in #11): depolarizing, amplitude/phase damping, thermal
  relaxation, Kraus and readout errors become an Aer `NoiseModel`. Optical
  models (loss, dark counts, dead time, afterpulsing) are rejected with a
  capability error, or — when the user selects the hybrid mode — run in the
  photonic engine (#23) while Aer handles only the gate-level part.
- Seeds: `seed_simulator` for Aer and `seed` for `StatevectorSampler` are
  derived from the `solver.sample` stream (#18) per circuit class.
- Transpilation: `generate_preset_pass_manager` against the target backend;
  with the `qiskit-capi` feature, `_qiskit_capi` (#4) may transpile instead.
  The transpiled circuit's depth and gate counts are recorded.
- Runtime: credentials come from the user's Qiskit configuration only; the SDK
  never stores or logs tokens. Jobs map to `JobHandle` (#6). Results record
  device name, calibration timestamp and job id.
- Documentation states that running BB84 on superconducting qubits checks
  protocol logic and gate noise, not optical QKD hardware.
- Optional dependency extras: `qiskit`, `aer` (Python ≥ 3.11), `ibm`.

## Acceptance criteria

- [ ] `qiskit.sampler` reproduces the exact probabilities of #21 within CI for
  all protocol class circuits.
- [ ] `qiskit.aer` with mapped noise matches the native density-matrix backend
  for each channel in the #11 table (fixture set, versions recorded).
- [ ] Unsupported optical models fail validation with a stable error code.
- [ ] Same seed → identical counts on Aer.
- [ ] Works with the oldest and newest supported Qiskit minors (#15).
- [ ] Importing `qkd_redteam_core` does not import Qiskit unless a Qiskit
  backend is requested.
- [ ] A mocked Runtime test verifies job submission, polling and error mapping
  without network access.

## Dependencies

- [#2](002-decide-rust-qiskit-integration-boundary.md)
- [#6](006-pluggable-quantum-execution-backend.md)
- [#11](011-channel-and-detector-noise.md)
- [#13](013-python-bindings-with-pyo3.md) (skeleton step)
- [#20](020-backend-neutral-circuit-ir-and-openqasm3.md)

## Labels

`qiskit`, `python`, `backend`, `aer`
