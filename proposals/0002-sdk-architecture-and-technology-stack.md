# Proposal 0002: SDK architecture and Rust–Qiskit technology stack

- Status: Draft
- Target: `qkd-redteam-core` 0.2 → 1.0
- Builds on: [Proposal 0001](0001-hardware-calibrated-quantum-experiment-model.md)
- Related issues: [#1 Epic](issues/001-rust-native-qiskit-integration-epic.md),
  [#2 Integration boundary](issues/002-decide-rust-qiskit-integration-boundary.md),
  [#26 SDK public API](issues/026-sdk-public-api-and-stability-policy.md)
- Facts about external projects were checked in December 2026 and must be
  re-checked when Issue #2's ADR is written.

## Summary

Proposal 0001 defines *what* an experiment is. This proposal defines *how the
project ships as an SDK*: crate and package boundaries, the public API at each
layer, the Qiskit integration modes, the third-party technology chosen for each
sub-problem, and the stability policy. It also records the audit of the current
Python engines, because those engines become the legacy compatibility layer and
one of the parity oracles.

## 1. Audit of the current code base (v0.1.0)

The package has five classes (`BB84RedTeamEngine`, `B92RedTeamEngine`,
`E91RedTeamEngine`, `QuantumAttackModels`, `QuantumDefenseModels`), a demo
script (`main.py`), no tests and no CI. The findings below decide what may be
ported, what must be kept only as a legacy preset, and what must not be ported.

| # | Location | Finding | Consequence for the SDK |
|---|---|---|---|
| A1 | all engines | Global `np.random`, no seed or `Generator` argument. | Runs cannot be reproduced; parity tests (#14) are impossible until #17 adds seeding. |
| A2 | `calculate_channel_noise` (all three) | Fiber loss `1 - 10^(-αL/10)` is scaled by `0.15` (`0.10` for E91) and added as a bit-flip rate. At 50 km this yields 14.5 % "noise". | Loss lowers the detection rate, not the QBER. Keep only as the documented `legacy_v0_1` preset (#11); never as a physical model. |
| A3 | `attack_detected` (all three) | Threshold is `11 % + channel noise %`, so the alarm threshold rises with noise (25.5 % at 50 km). | Detection policy must be explicit and separate from noise (#25). Legacy key is preserved only for compatibility. |
| A4 | `e91_engine.py` | Bases are compared by index (`alice_bases == bob_bases`), but the docstring's angle sets differ (Alice 0/45/90, Bob 45/90/135). Index 0 pairs 0° with 45°. | Key pairs are selected incorrectly. The Rust implementation (#9) must select pairs by equal physical angle. Legacy E91 is not a valid parity oracle for QBER. |
| A5 | `e91_engine.py` | CHSH `S` is drawn from a normal distribution (`1.4 ± 0.1` attacked, `2.82 - 2·noise ± 0.05` clean); it is never computed from outcomes. | Must not be ported (#9 acceptance criterion). Parity for `S` is against the analytical `2√2` bound only. |
| A6 | `e91_engine.py` | The attack overwrites `alice_bits`, i.e. Eve changes Alice's local outcome. | Unphysical; the Rust model attacks the channel to Bob only. |
| A7 | `b92_engine.py` | Channel noise flips the *state choice* (\|0⟩ ↔ \|+⟩) and the 50 % conclusive projection is hard-coded. | Port the protocol logic, not the noise. Conclusive probability must come from the measurement (#8). |
| A8 | `attack_models.py` | PNS ignores vacuum, channel transmittance and Eve's need to block single-photon pulses; leakage is the multi-photon fraction of the sifted key. | Re-model in the photonic event engine (#23, #12). |
| A9 | `defense_models.py` | The decoy outcome is fixed by the `attack_active` flag through hard-coded multipliers (`0.95`, `0.40`); `is_decoy` is computed but unused. | Detection is tautological. Must not be ported; decoy estimation is derived from observed per-intensity counts (#25). |
| A10 | all engines | Per-pulse Python loops; values rounded with `round(…, 2)` inside the engine. | Motivates Rust. New results keep full precision; rounding belongs to presentation (#7). |
| A11 | `pyproject.toml` | `requires-python >= 3.8`, setuptools backend. | Qiskit 2.6 needs Python ≥ 3.10 and Aer 0.18 needs ≥ 3.11; the build moves to maturin (#13, #28). |
| A12 | license headers | URL truncated to `http://apache.org`. | Fix to `http://www.apache.org/licenses/LICENSE-2.0` in #17. |

## 2. SDK layers

```text
┌────────────────────────────────────────────────────────────────────────┐
│ Python SDK  (qkd_redteam_core)                                         │
│  legacy/ (v0.1 engines, frozen)   experiment API   backends/qiskit.py  │
└───────────────▲──────────────────────────▲─────────────────▲───────────┘
                │ PyO3 (_native, abi3)     │                 │ Qiskit public
                │                          │                 │ Python API
┌───────────────┴──────────────────────────┴─────────┐       │
│ qkd-python  (cdylib)                               │◄──────┘ PyBackend bridge
└───────▲───────────────▲──────────────▲─────────────┘
        │               │              │ feature "qiskit-capi"
┌───────┴─────┐ ┌───────┴──────┐ ┌─────┴──────────┐   ┌───────────────┐
│qkd-protocols│ │   qkd-sim    │ │ qiskit-adapter │──►│  qiskit-sys   │
│ BB84 B92 E91│ │ density mat. │ │ safe wrappers  │   │ bindgen + shim│
│ attacks,    │ │ MCWF, events │ │ QiskitCapi-    │   └───────────────┘
│ defenses    │ │ fake backend │ │ Backend        │
└──────▲──────┘ └──────▲───────┘ └──────▲─────────┘
       │               │                │
┌──────┴───────────────┴────────────────┴──────────────┐  ┌──────────┐
│ qkd-core: specs, units, calibration, RNG streams,    │◄─│ qkd-qasm │
│ circuit IR, capabilities, ExperimentBackend, results │  └──────────┘
└──────────────────────────────────────────────────────┘
                 ▲
           ┌─────┴────┐
           │ qkd-cli  │
           └──────────┘
```

### Dependency rules (enforced in CI with `cargo-deny` bans and a workspace test)

1. `qkd-core` depends on no other workspace crate, on no Python crate, and on
   no FFI crate.
2. `qkd-protocols` depends only on `qkd-core`. It emits a backend-neutral
   **circuit IR** and **photonic event plans**; it never sees a backend type.
   This is what makes "protocol code does not branch on backend names" (#6)
   checkable at compile time.
3. Backends (`qkd-sim`, `qiskit-adapter`, the Python bridge) implement
   `qkd_core::ExperimentBackend` and depend on `qkd-core` only.
4. `qiskit-sys` is the only crate that contains `extern "C"` declarations or
   links Qiskit.
5. `qkd-python` is the only crate that depends on PyO3.

### Rust workspace

```text
rust/
├── Cargo.toml              # [workspace], [workspace.dependencies], [workspace.lints]
├── rust-toolchain.toml     # pinned stable; MSRV recorded in Cargo.toml
├── deny.toml               # licenses, advisories, bans (layer rules)
└── crates/
    ├── qkd-core/           # domain contracts from Proposal 0001 + circuit IR
    ├── qkd-protocols/      # BB84, B92, E91, intercept-resend, PNS, decoy plans
    ├── qkd-sim/            # exact density matrix, MCWF, photonic events, fake backend
    ├── qkd-qasm/           # OpenQASM 3 emitter for the circuit IR
    ├── qiskit-sys/         # raw bindings + C shim (features: python-extension | standalone)
    ├── qiskit-adapter/     # safe wrappers, IR → QkCircuit lowering, QiskitCapiBackend
    ├── qkd-cli/            # `qkd-redteam` binary
    └── qkd-python/         # PyO3 extension → qkd_redteam_core._native
```

This refines the layout in #3 (`qkd-core`, `qiskit-sys`, `qiskit-adapter`,
`qkd-python`) by moving protocols and solvers out of `qkd-core`, so that a
change in a solver cannot force a rebuild of every consumer and so that the
layer rules above are enforceable.

### Python package

```text
pyproject.toml              # build-backend = "maturin"
python/qkd_redteam_core/
├── __init__.py             # re-exports legacy classes + new API
├── _native.abi3.so         # qkd-python (Qiskit-free)
├── _native.pyi, py.typed   # type stubs
├── experiment.py           # builders: Experiment, Protocol, Apparatus, Calibration
├── results.py              # ExperimentResult views, to_pandas() (optional)
├── backends/
│   ├── __init__.py         # registry, Capabilities
│   ├── native.py           # density-matrix / MCWF / photonic backends from _native
│   └── qiskit.py           # extra "qiskit": IR → QuantumCircuit, Sampler/Aer execution
├── legacy/                 # v0.1 NumPy engines, seeded, frozen (#17)
└── schemas/                # JSON Schemas generated from Rust (#19)
```

Optional extras:

| Extra | Pulls in | Python | Purpose |
|---|---|---|---|
| *(none)* | `numpy` | ≥ 3.10 | Native Rust backends, legacy engines |
| `qiskit` | `qiskit>=2.4` | ≥ 3.10 | IR → `QuantumCircuit`, reference Sampler, transpilation |
| `aer` | `qiskit-aer` | ≥ 3.11 | Noisy circuit simulation through Aer `NoiseModel` |
| `ibm` | `qiskit-ibm-runtime` | ≥ 3.10 | Hardware execution through Sampler V2 |
| `lab` | `h5py` | ≥ 3.10 | Reading raw laboratory data referenced by calibration snapshots |

The core wheel never depends on a specific Qiskit minor version. Code compiled
against the Qiskit C API lives in a separate optional module (see §3).

## 3. Qiskit integration modes

Facts that constrain the design (Qiskit 2.4–2.6, December 2026):

- The C API is **experimental**: an extension built against 2.4.0 is guaranteed
  to run on 2.4.x, but may break on 2.5.0. `qk_api_version()` returns the
  loaded version in `QISKIT_VERSION_HEX` format.
- Since 2.4 the C headers ship inside the `qiskit` wheel
  (`qiskit.capi.get_include()`). A Python extension must define
  `QISKIT_PYTHON_EXTENSION` before including `qiskit.h` and call `qk_import()`
  once before any other `qk_*` call.
- A standalone `libqiskit` is only available by building Qiskit from source
  (`make c` → `dist/c/include/qiskit.h`, `dist/c/lib/libqiskit.{so,dylib}`).
  It still links the Python runtime, so "standalone" is not "Python-free".
- The C API covers circuits, parameters, registers, `QkTarget`, `QkDag`,
  transpiler stages and passes, `QkObs`, and conversions to and from Python
  objects (`qk_circuit_to_python_full`, `qk_circuit_borrow_from_python`, …).
- The C API has **no** simulator, sampler/estimator primitives or noise model.
  Execution therefore always goes through Python (reference Sampler, Aer,
  `qiskit-ibm-runtime`) or through this project's native Rust solvers.
- Aer (0.18.x) is in reduced maintenance and requires Python ≥ 3.11.

| Mode | How | Needs | Best for | Risk |
|---|---|---|---|---|
| **M1 Python API** | Rust emits IR; `qkd_redteam_core.backends.qiskit` builds `QuantumCircuit` with the public Python API and runs Sampler/Aer/Runtime. Called from Rust through the PyO3 `PyBackend` bridge. | `qiskit` (≥ 2.4, any minor) | Default Qiskit path; all execution | Python overhead per circuit (small after batching, see below) |
| **M2 C API, extension mode** | Optional module `_qiskit_capi` builds `QkCircuit` through `qiskit-sys` (C shim + `qk_import`) inside the running interpreter, then hands it over with `qk_circuit_to_python_full`. | `qiskit~=2.N.0` at build and run time | Native transpilation against `QkTarget`; large or parametric circuits | Rebuild per Qiskit minor; macro-based symbol table must be reachable from Rust |
| **M3 C API, standalone** | `qkd-cli`/Rust programs link `libqiskit` built from source. | Qiskit source build, Rust, libpython | HPC pipelines, transpile-only workflows | Heavy build; ABI pinned to one Qiskit commit |
| **M4 OpenQASM 3** | `qkd-qasm` emits text; any consumer parses it. | nothing at build time | Debugging, archival, remote services, cross-SDK checks | No noise or event semantics in the text |

**Recommendation for the ADR in #2.** QKD circuits are 1–2 qubits wide, and
with shot-class batching (below) a BB84 run needs 8 distinct circuits (32 with
intercept-resend) regardless of the pulse count. The C API therefore brings
little execution speed-up for this project; its value is native transpilation
and a Rust-only construction path. Make **M1 the primary path**, keep **M2 as
an opt-in, version-pinned accelerator** behind the `qiskit-capi` feature, use
**M3 only in CI and HPC builds**, and ship **M4 always**. The C API proof of
concept required by #2 stays in scope because M2/M3 must be proven before the
ADR can reject or adopt them.

### Shot-class batching

A pulse's circuit depends only on its discrete class, e.g. for BB84
`(alice_bit, alice_basis, bob_basis[, eve_basis])`. The protocol layer groups
pulses by class, asks the backend for `count(class)` shots per class circuit,
and maps outcomes back to pulse indices with a seeded permutation from the
`solver` RNG stream. Per-shot memory is requested only when audit output is
enabled. This keeps circuit count independent of `num_bits`, and is the main
reason M1 is fast enough.

## 4. Technology decisions

Each row is a default to be confirmed by the issue named in the last column.
Versions are pinned in `Cargo.lock`/`uv.lock`, not in this document.

| Sub-problem | Choice | Alternatives considered | Reason | Issue |
|---|---|---|---|---|
| Complex numbers | `num-complex` (`c64`) | — | De-facto standard; required by `faer`, `ndarray`, `numpy` | #21 |
| Dense linear algebra | `faer` | `nalgebra`, `ndarray-linalg` (needs LAPACK) | Pure Rust, fast dense complex kernels, Hermitian eigendecomposition for PSD checks, no system BLAS | #21 |
| Array boundary to Python | `ndarray` + `numpy` (rust-numpy) | copying `Vec<f64>` | Zero-copy views into NumPy; used only in `qkd-python` | #13 |
| ODE integration (Lindblad) | In-crate adaptive Dormand–Prince 5(4) on vectorised `ρ` | `diffsol`, `ode_solvers` | Few hundred lines, full control of tolerances and reproducibility; external crates evaluated in the spike | #22 |
| Matrix exponential | Padé scaling-and-squaring (in-crate) for time-independent `L` | `expm` crates | Needed only for the exact reference path; validated against `scipy.linalg.expm` fixtures | #22 |
| RNG algorithm | `rand_chacha::ChaCha20Rng` | PCG64 (`rand_pcg`), Philox | Portable, value-stable, 2^64 streams per seed via `set_stream` | #18 |
| Stream derivation | `blake3` keyed hash of `(root_seed, domain label, index…)` → 32-byte ChaCha seed | SplitMix64 | Stable labels, collision-resistant, independent of scheduling | #18 |
| Distributions | `rand_distr` (pinned) | own samplers | Poisson/Binomial/Exponential; algorithm version recorded in results because sampled values can change between `rand_distr` releases | #18 |
| Parallelism | `rayon` with fixed-size chunks and ordered reduction | threads per job | Results independent of worker count: each chunk has its own stream; reduction order is chunk-index order | #18, #23 |
| Serialization | `serde` + `serde_json` | YAML (`serde_yaml` is unmaintained) | JSON is canonical; YAML can be converted in Python if requested | #19 |
| JSON Schema | `schemars` (generated from Rust types), validated in tests with `jsonschema` | hand-written schema | One source of truth for Rust, Python and docs | #19 |
| Units | Newtypes in canonical SI (`Seconds`, `Hertz`, `Probability`, `DecibelPerKm`, …) + a parser for input unit strings | `uom` | `uom` lacks dB/km and complicates PyO3 and serde; newtypes are enough for validation | #19 |
| Laboratory raw data | Referenced by URI + SHA-256, not parsed by core | `hdf5` crate in core | Keeps core free of HDF5; `[lab]` extra reads HDF5 in Python | #19 |
| Statistics | `statrs` (Beta/Poisson/χ² CDFs) | own code | Clopper–Pearson and Wilson intervals, goodness-of-fit in tests | #25 |
| Errors | `thiserror` in libraries, `anyhow` in `qkd-cli` only | — | Typed errors map 1:1 to Python exceptions | #4, #13 |
| Logging | `tracing`; `pyo3-log` bridge to Python `logging` | `log` only | Structured spans per run; visible from Python | #13 |
| C bindings | `bindgen` (build time, allow-listed `qk_*`) + `cc` for a C shim | hand-written `extern` blocks | Header changes are caught at build time; the shim handles `QISKIT_PYTHON_EXTENSION` macros that bindgen cannot call | #4 |
| Header discovery | `QISKIT_INCLUDE`/`QISKIT_LIB` → `python -c "import qiskit.capi; …get_include()"` via `pyo3-build-config` interpreter → error | `pkg-config` | Qiskit ships no `.pc` file | #3 |
| Python bindings | PyO3, `abi3-py310` | `cffi`, `nanobind` (C++) | One wheel per platform for all CPython ≥ 3.10 | #13 |
| Python build | `maturin` (mixed layout, `python-source = "python"`) | setuptools-rust | Native PyO3 support, wheels, sdist, editable installs | #13, #28 |
| CLI | `clap` (derive) | — | `qkd-redteam run spec.json` replaces `main.py` | #27 |
| OpenQASM 3 | In-crate emitter; round-trip tests through `qiskit.qasm3.loads` | `oq3_semantics` parser for Rust-side round trips (optional) | Gate set is tiny; parser only needed in tests | #20 |
| Rust tests | `cargo-nextest`, `proptest`, `approx`, `insta` (circuit/QASM snapshots) | — | Property tests for CPTP/trace invariants; snapshot tests for circuits | #14 |
| Python tests | `pytest`, `hypothesis` | — | Compatibility and statistical tests | #14 |
| Benchmarks | `criterion` (Rust), `pytest-benchmark` (legacy vs Rust) | — | Baselines in #29 | #29 |
| Memory safety | ASan (nightly `-Zsanitizer=address`), Valgrind on Linux; Miri for pure-Rust `unsafe` only | — | Miri cannot cross FFI | #4, #15 |
| Supply chain | `cargo-deny`, `cargo-audit`, `pip-audit`, `cargo-cyclonedx` SBOM, PyPI trusted publishing | — | Apache-2.0 compatible licenses, signed provenance | #28 |
| Docs | rustdoc, MkDocs Material + mkdocstrings, ADRs in `docs/adr/`, `lychee` link check | mdBook | Python users are the primary audience | #16 |

## 5. Public API sketch

### Rust

```rust
use qkd_core::{ExperimentSpec, ExperimentBackend};
use qkd_protocols::bb84;
use qkd_sim::DensityMatrixBackend;

let spec = ExperimentSpec::builder()
    .protocol(bb84::Bb84Spec::default().pulses(100_000))
    .apparatus(presets::fiber_link_km(50.0))
    .execution(ExecutionSpec::exact_density_matrix(1e-10).seed(42))
    .build()?;

let backend = DensityMatrixBackend::default();
let validated = backend.validate(&spec)?;        // ValidationReport, no execution
let result = backend.run(validated)?;            // ExperimentResult
println!("{}", result.metrics().qber()?);       // value + confidence interval
```

### Python

```python
import qkd_redteam_core as qkd

exp = qkd.Experiment.bb84(pulses=100_000, seed=42) \
         .with_fiber(distance_km=50.0) \
         .with_attack(qkd.attacks.InterceptResend(fraction=1.0))

result = exp.run(backend="native.density_matrix")      # or "qiskit.sampler", "qiskit.aer"
print(result.qber, result.qber_ci, result.attack_detected)
result.to_json("run.json")                             # schema-versioned

# v0.1 API keeps working (legacy NumPy engine, DeprecationWarning from 0.3)
qkd.BB84RedTeamEngine(num_bits=1000, distance_km=10, seed=1).run_simulation()
```

## 6. Versioning and stability

| Artifact | Version scheme | Stability promise |
|---|---|---|
| Python package `qkd-redteam-core` | SemVer; 0.x until #26 is accepted | Legacy v0.1 API kept through 0.x; removed only in 1.0 after one deprecation release |
| Rust crates | SemVer, released together | `qkd-core` public types stable from 1.0; `qiskit-sys` always `0.x` |
| JSON Schemas | `schema_version` field, independent SemVer | Readers accept older minor versions; breaking changes bump major |
| Qiskit C API module | built per Qiskit minor (`~=2.N.0`) | Runtime check of `qk_api_version()`; falls back to M1 with a warning |
| Results | carry crate, solver, schema, RNG and Qiskit versions | Re-running with the same versions and seed reproduces results bit-for-bit |

## 7. Delivery phases

| Phase | Issues | Exit criterion |
|---|---|---|
| 0 Decide | #2, #17, #26 | ADR accepted; legacy engines seeded and frozen |
| 1 Foundation | #3, #4, #18, #19, #20 | Workspace builds; spec/IR/schema/RNG in `qkd-core` |
| 2 Reference physics | #5, #6, #21 | Density-matrix backend and fake backend run a validated spec |
| 3 Protocols | #7, #8, #10, #9 | BB84/B92/E91 + intercept-resend on native and Qiskit backends |
| 4 Optical and open systems | #11, #22, #23, #12, #25 | Noise, MCWF, photonic events, PNS/decoy with derived estimates |
| 5 SDK surface | #13, #24, #27 | Python API, Qiskit/Aer adapter, CLI |
| 6 Quality and release | #14, #15, #28, #29, #16 | Parity suite green, wheels published, docs complete |

## 8. Open decisions

- Confirm M1 as primary and M2 as opt-in (ADR in #2).
- Decide whether the legacy engines stay the default implementation of the v0.1
  classes until 1.0 (recommended) or switch to the Rust engine with a
  `legacy_v0_1` preset.
- Choose the first supported Qiskit minor for M2 (recommended: the newest minor
  at the time #4 lands, with one older minor kept in CI).
- Windows support: tier 2 (built and smoke-tested) or tier 3 (best effort).

## References

- [Qiskit C API reference](https://quantum.cloud.ibm.com/docs/api/qiskit-c)
- [Install the Qiskit C API](https://quantum.cloud.ibm.com/docs/en/guides/install-c-api)
- [Build a Python extension with the Qiskit C API](https://quantum.cloud.ibm.com/docs/en/guides/c-extension-for-python)
- [Qiskit 2.4 release notes](https://quantum.cloud.ibm.com/docs/api/qiskit/release-notes/2.4)
- [Qiskit 2.6 release notes](https://quantum.cloud.ibm.com/docs/en/api/qiskit/release-notes/2.6)
- [qiskit on PyPI](https://pypi.org/project/qiskit/), [qiskit-aer on PyPI](https://pypi.org/project/qiskit-aer/)
- [PyO3 user guide](https://pyo3.rs/), [maturin user guide](https://www.maturin.rs/)
