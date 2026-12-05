# [Architecture] Introduce a pluggable quantum execution backend

## Problem

Circuit construction, numerical simulation, and hardware execution have
different capabilities. Tying protocols directly to Qiskit Aer or one local
solver would prevent laboratory and future backend integration.

## Goal

Define a capability-aware execution boundary that accepts validated experiment
specifications and returns backend-neutral observations.

## Required backends

- Deterministic test backend (`FakeBackend`, scripted outcomes)
- Exact density-matrix reference backend (#21)
- Qiskit-compatible circuit backend (M1 via #24; M2 via #4)
- Extension points for MCWF (#22), photonic events (#23), and laboratory hardware

## Technical design

All types live in `qkd-core::backend`.

```rust
pub struct Capabilities {
    pub backend_id: String,              // "native.density_matrix", "qiskit.aer", …
    pub backend_version: String,
    pub solvers: Vec<SolverKind>,        // CircuitShots, ExactDensityMatrix, …
    pub ir_ops: Vec<IrOpKind>,           // gate set the backend executes
    pub max_qubits: u32,
    pub channel_models: Vec<ChannelKind>,
    pub detector_features: DetectorFeatures, // dead_time, afterpulsing, pnr, …
    pub mid_circuit_measurement: bool,
    pub per_shot_memory: bool,
    pub seedable: bool,
    pub remote: bool,                    // hardware / cloud
}

pub struct ValidatedExperiment { /* private: spec + report; only `validate` creates it */ }

pub trait ExperimentBackend {
    fn capabilities(&self) -> &Capabilities;
    fn validate(&self, spec: &ExperimentSpec) -> Result<ValidatedExperiment, ValidationReport>;
    fn run(&self, exp: &ValidatedExperiment, ctl: &RunControl) -> Result<ExperimentResult, BackendError>;
}

pub struct RunControl {
    pub cancel: CancellationToken,       // Arc<AtomicBool> checked between chunks
    pub deadline: Option<Instant>,
    pub progress: Option<Box<dyn Fn(Progress) + Send + Sync>>,
}
```

- `ValidatedExperiment` is a typestate: `run` cannot be called with an
  unvalidated spec. Proposal 0001's `run(&ExperimentSpec)` signature is
  replaced by this.
- `ValidationReport` lists every issue with a JSON pointer into the spec, a
  severity (`Error`, `Approximation`, `Warning`) and a stable code
  (e.g. `CAP_DETECTOR_DEAD_TIME_UNSUPPORTED`).
- **Shot-class batching**: the protocol layer submits
  `Vec<(ir::Circuit, shots)>`; the backend returns counts (and optional
  per-shot memory) per circuit. Mapping counts back to pulses is done in
  `qkd-protocols`, not in the backend.
- **Remote backends** (IBM Runtime, laboratory): `run` blocks; an additional
  `submit` → `JobHandle { id, status(), result() }` is defined but optional in
  `Capabilities` so CLI and Python can poll without an async runtime in
  `qkd-core`.
- **Cancellation, timeout and partial results**: on cancel or deadline the
  backend returns `BackendError::Interrupted { partial: Option<ExperimentResult> }`
  with completed chunk counts; partial results are marked `complete = false` and
  derived metrics refuse to compute unless explicitly allowed.
- **Python-implemented backends**: `qkd-python` provides `PyBackend`, an
  `ExperimentBackend` that forwards to a Python object implementing the same
  three methods. This is how M1 (#24) plugs in without Rust knowing Qiskit.
- A backend registry (`BackendRegistry`) maps ids to factories; Python and the
  CLI select backends by id, protocols never do.

## Acceptance criteria

- [ ] An `ExperimentBackend` interface accepts a validated experiment.
- [ ] Backends publish machine-readable capabilities and limits
  (serialised to JSON; the docs capability matrix in #16 is generated from it).
- [ ] Inputs include solver settings, sample counts, seed, and physical model.
- [ ] Outputs preserve raw counts/events and execution metadata.
- [ ] Unsupported model/backend combinations fail before execution with a
  stable error code.
- [ ] Protocol code does not branch on concrete backend names (enforced by the
  crate layer rule: `qkd-protocols` cannot name a backend type).
- [ ] A deterministic fake backend verifies orchestration and error handling.
- [ ] Cancellation, timeout, and partial-result behavior are implemented,
  tested with the fake backend, and documented.
- [ ] A Python object can act as a backend through `PyBackend`.

## Dependencies

- [#2](002-decide-rust-qiskit-integration-boundary.md)
- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#20](020-backend-neutral-circuit-ir-and-openqasm3.md)

## Labels

`architecture`, `backend`, `simulation`, `rust`
