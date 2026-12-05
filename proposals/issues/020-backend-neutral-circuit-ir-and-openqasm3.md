# [Core] Backend-neutral circuit IR and OpenQASM 3 export

## Problem

Issues #7–#10 ask for "circuit generation in Rust", while #2 forbids protocol
code from depending on Qiskit types. Without an intermediate representation
the protocols would have to call the Qiskit wrappers (#4) directly, which
couples them to the experimental C API and makes the native and Python-Qiskit
backends impossible to share.

## Goal

Define a small circuit IR in `qkd-core` that every protocol emits and every
backend consumes, plus an OpenQASM 3 emitter for interchange and debugging.

## Technical design

- `qkd_core::ir::Circuit { num_qubits, num_clbits, ops: Vec<Op>, metadata }`.
- `Op` set (enough for BB84, B92, E91 and intercept-resend):
  `H, X, Y, Z, S, Sdg, RY(Angle), RZ(Angle), CX, Measure { qubit, clbit },
  Reset, Barrier, Channel(ChannelRef)`.
  `Channel` marks where an apparatus channel from #11 is applied; backends that
  cannot apply it fail validation.
- `Angle` stores an exact rational multiple of π when possible (for snapshot
  stability) and an `f64` otherwise.
- `CircuitBatch = Vec<(Circuit, shots: u64, class_key)>` is the unit submitted
  to backends (shot-class batching, Proposal 0002 §3).
- `qkd-qasm` crate: `fn to_qasm3(&Circuit) -> String` using the `stdgates.inc`
  names; `Channel` ops are emitted as comments or rejected (configurable).
- Snapshot tests with `insta` for every protocol class circuit.
- Round-trip tests in Python: `qiskit.qasm3.loads(to_qasm3(c))` equals the
  circuit built by the M1 adapter (#24) from the same IR (requires the
  `qiskit_qasm3_import` package in the test environment).

## Acceptance criteria

- [ ] IR types are serde-serialisable and covered by the schemas (#19).
- [ ] IR validation rejects out-of-range qubits/clbits and measurements into
  the same clbit twice without a reset.
- [ ] All protocol class circuits have `insta` snapshots of IR and QASM.
- [ ] Emitted QASM parses in Qiskit and produces an equal circuit.
- [ ] `qkd-core` and `qkd-qasm` build without Python or Qiskit.

## Dependencies

- [#3](003-bootstrap-cargo-workspace-and-qiskit-discovery.md)
- [#5](005-hardware-calibrated-quantum-experiment-model.md)

## Labels

`rust`, `core`, `circuit-ir`, `openqasm`
