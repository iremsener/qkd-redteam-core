# [Python] Expose the Rust engine through PyO3 and maturin

## Goal

Make the Rust engine available to Python users while preserving the current
package's public behavior during migration.

## Compatibility targets

- `BB84RedTeamEngine`
- `B92RedTeamEngine`
- `E91RedTeamEngine`
- `QuantumAttackModels`
- `QuantumDefenseModels`

## Delivery in two steps

1. **Skeleton (lands with #3):** maturin build, `_native` module exposing
   `version()`, `ExperimentSpec` from/to JSON and `validate()`. This unblocks
   #24 and #27 before the protocols are finished.
2. **Full API (after #7–#12):** typed builders, backends, results and legacy
   shims.

## Technical design

### Build and packaging

- `pyproject.toml` switches to `build-backend = "maturin"`; mixed layout with
  `python-source = "python"` and `module-name = "qkd_redteam_core._native"`.
  The package directory moves from `qkd_redteam_core/` to
  `python/qkd_redteam_core/` (`git mv`); import paths do not change.
- PyO3 with `abi3-py310`: one wheel per platform serves CPython ≥ 3.10.
  `requires-python` becomes `>=3.10` (breaking for 3.8/3.9 users; announced in
  the 0.2.0 release notes).
- PyO3 `extension-module` feature: the extension does not link libpython.
- Optional `_qiskit_capi` module (M2 from #2) is a separate extension built
  only with the `qiskit-capi` feature; the core wheel never imports it
  unconditionally.
- `_native.pyi` stubs and `py.typed` are shipped and checked with `mypy --strict`
  and `stubtest` in CI.

### Runtime behavior

- Long-running calls release the GIL (`Python::allow_threads`, renamed
  `detach` in recent PyO3 releases; use whichever the pinned PyO3 provides).
- Cancellation: `KeyboardInterrupt` is honoured by polling
  `Python::check_signals` between chunks and setting the `RunControl` token
  (#6).
- NumPy interop through `numpy` (rust-numpy) + `ndarray`: per-pulse arrays are
  returned as read-only views over Rust-owned buffers where layout permits;
  otherwise one documented copy.
- Logging: `tracing` → `log` → `pyo3-log` → Python `logging` logger
  `qkd_redteam_core`.

### Exceptions

```text
QkdError(Exception)
├── ValidationError        # carries the ValidationReport as .report
├── CapabilityError        # unsupported model/backend combination
├── BackendError
│   └── InterruptedError   # carries .partial_result
├── QiskitVersionError     # C API built/loaded version mismatch
└── SchemaError            # JSON schema / units
```

Rust panics are caught by PyO3 and surface as `pyo3_runtime.PanicException`;
the test suite asserts that no public API path can panic on user input.

### Legacy compatibility

- The v0.1 classes keep their constructor defaults and result keys.
- Recommended (see Proposal 0002 §8): the v0.1 classes keep running the
  **legacy NumPy engine** (#17) through 0.x, so existing numbers do not change
  silently. A `DeprecationWarning` in 0.3 points to `qkd_redteam_core.Experiment`.
- A new optional `seed` argument is added to every legacy class (from #17).

## Acceptance criteria

- [ ] The Rust extension builds through maturin on supported Python versions.
- [ ] Existing public classes remain importable or have documented shims.
- [ ] Existing constructor defaults remain compatible unless explicitly deprecated.
- [ ] Existing result keys are preserved during the transition.
- [ ] New typed configuration APIs are exposed without breaking simple usage.
- [ ] Rust errors map to the exception hierarchy above.
- [ ] Rust panics cannot cross the Python FFI boundary.
- [ ] NumPy conversion avoids copies where ownership and layout permit it.
- [ ] The GIL is released during simulation; `Ctrl+C` interrupts a long run.
- [ ] Type stubs pass `stubtest`.
- [ ] Editable installation (`maturin develop` / `pip install -e .`) and wheel
  installation both pass smoke tests.

## Dependencies

- [#3](003-bootstrap-cargo-workspace-and-qiskit-discovery.md) (skeleton)
- [#6](006-pluggable-quantum-execution-backend.md)
- [#7](007-bb84-circuit-generation-in-rust.md)
- [#8](008-b92-circuit-generation-in-rust.md)
- [#9](009-e91-and-chsh-in-rust.md)
- [#10](010-intercept-resend-attack.md)
- [#11](011-channel-and-detector-noise.md)
- [#12](012-pns-and-decoy-state-hybrid-model.md)
- [#17](017-legacy-python-engines-as-seeded-parity-oracle.md)
- [#26](026-sdk-public-api-and-stability-policy.md)

## Labels

`python`, `pyo3`, `maturin`, `compatibility`
