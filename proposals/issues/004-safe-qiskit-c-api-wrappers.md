# [Rust] Implement safe wrappers for the Qiskit C API

## Goal

Prevent raw C pointers, ownership rules, and error codes from leaking into the
Rust domain and protocol layers, and lower the backend-neutral circuit IR (#20)
into Qiskit objects.

## Requirements

- Introduce RAII wrappers for supported circuit and transpiler objects.
- Convert Qiskit exit codes and null pointers into typed Rust errors.
- Distinguish owned handles from borrowed handles.
- Keep `unsafe` blocks small and confined to the adapter boundary.
- Do not mark wrappers `Send` or `Sync` without verified guarantees.
- Work in both link modes from #3 (`python-extension` and `standalone`) with
  one safe API.

## Technical design

### Layering

```text
qiskit-adapter (safe)        Circuit, Target, TranspileOutput, lower(ir) -> Circuit
        │
qiskit-sys (unsafe)          bindgen output + shim functions (qkd_qk_*)
        │
qkd_qiskit_shim.c            #define QISKIT_PYTHON_EXTENSION (extension mode)
                             #include <Python.h> / <qiskit.h>
                             qkd_qk_import() -> calls qk_import()
                             thin wrappers for every qk_* the adapter uses
```

In extension mode the header exposes `qk_*` through a table populated by
`qk_import()`, which Rust cannot call directly through macros. The shim gives
Rust stable real symbols in both modes; whether it can be removed is answered
by PoC 2 in #2.

### Wrapper types

| Rust type | Wraps | Drop | Notes |
|---|---|---|---|
| `Circuit` | owned `*mut QkCircuit` | `qk_circuit_free` | `NonNull`, `!Send`, `!Sync` via `PhantomData<*const ()>` |
| `Target` | owned `*mut QkTarget` | `qk_target_free` | built from a `TargetSpec` in `qkd-core` (basis gates, coupling) |
| `TranspileOutput` | transpiled circuit + layout | frees both | exposes layout as Rust `Vec<u32>` |
| `CircuitRef<'a>` | borrowed circuit | none | lifetime tied to owner or to the borrowed Python object |
| `PyCircuitHandle<'py>` | result of `qk_circuit_to_python_full` | Python refcount | requires a `Python<'py>` token; extension mode only |

- Construction functions return `Result<_, QiskitError>`; null is never
  exposed.
- `QiskitError` (`thiserror`) variants: `Exit { code: QkExitCode, op: &'static str }`,
  `NullPointer { op }`, `InvalidQubit { index, num_qubits }`,
  `InvalidClbit { … }`, `UnsupportedGate(GateKind)`,
  `VersionMismatch { built: u32, loaded: u32 }`, `NotInitialized`.
- A process-wide `OnceLock` guards `qk_import()`; every safe constructor checks
  it and the version gate first.
- Version gate: compare the major and minor of `QKD_QISKIT_HEADER_VERSION`
  (from `build.rs`) with `qk_api_version()`; a mismatch returns
  `VersionMismatch` before any circuit work.

### IR lowering

`fn lower(ir: &qkd_core::ir::Circuit) -> Result<Circuit, QiskitError>` maps the
IR gate set (`H`, `X`, `Z`, `S`, `Sdg`, `RY(θ)`, `CX`, `Measure`, `Reset`,
`Barrier`) to Qiskit standard gates. An IR op outside the supported set returns
`UnsupportedGate`; the adapter's capabilities list the supported set so
validation (#6) fails before execution.

## Acceptance criteria

- [ ] Every owned Qiskit object is released exactly once through `Drop`.
- [ ] Borrowed objects cannot outlive their owner through safe Rust APIs
  (compile-fail tests with `trybuild`).
- [ ] Invalid qubit, clbit, gate, and parameter inputs return typed errors.
- [ ] Public safe APIs contain no raw pointers.
- [ ] Every `unsafe` block has a `// SAFETY:` comment (enforced by Clippy).
- [ ] Unit tests cover creation, mutation, failure, and destruction paths.
- [ ] ASan and Valgrind runs show no leaks or invalid accesses for the
  smoke-test suite (Linux, standalone mode).
- [ ] The wrapper reports incompatible Qiskit versions before circuit work.
- [ ] IR → `QkCircuit` → Python `QuantumCircuit` round trip produces a circuit
  equal (`==`) to the one the M1 adapter (#24) builds from the same IR.

## Dependencies

- [#2](002-decide-rust-qiskit-integration-boundary.md)
- [#3](003-bootstrap-cargo-workspace-and-qiskit-discovery.md)
- [#20](020-backend-neutral-circuit-ir-and-openqasm3.md)

## Labels

`rust`, `ffi`, `safety`, `qiskit`
