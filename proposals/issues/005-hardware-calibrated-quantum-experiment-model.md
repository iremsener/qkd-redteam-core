# [RFC/Core Physics] Define a hardware-calibrated stochastic quantum experiment model

## Problem

The current Python engines reduce distance-dependent channel noise to a single
bit-flip probability. This abstraction cannot accurately represent:

- Kraus/CPTP quantum channels;
- Lindblad open-system dynamics;
- Monte Carlo wave-function (MCWF) trajectories;
- photon loss and photon-number statistics;
- detector efficiency, dark counts, timing jitter, afterpulsing, and dead time;
- measured laboratory calibration data.

Three distinct stochastic processes must not be combined under one generic
`MonteCarloConfig`:

1. circuit-shot sampling of measurement outcomes;
2. MCWF quantum trajectories for Lindblad dynamics;
3. photonic event Monte Carlo for sources, channels, and detectors.

## Goal

Define a versioned experiment contract that separates protocol intent,
physical apparatus, calibration data, numerical solver, and execution backend.
The contract must be implementable in Rust and portable across Qiskit,
local simulators, and physical laboratory backends.

## Scope

- BB84, B92, and E91 experiment definitions
- Kraus/CPTP channels
- Lindblad/GKSL dynamics
- MCWF/quantum trajectory execution
- shot-based circuit execution
- photonic event Monte Carlo
- source, fiber, and detector models
- laboratory calibration snapshots
- reproducibility and uncertainty reporting
- Qiskit and Qiskit Aer adapters

## Non-goals

- Implement every production solver in this issue
- Reimplement Qiskit or QuTiP
- Provide formal QKD security proofs
- Complete finite-key security analysis
- Implement vendor-specific laboratory drivers

## Deliverables

- `ExperimentSpec` and `ExperimentResult` domain contracts
- A versioned JSON Schema for configuration and results
- A calibration snapshot format with units, uncertainty, and provenance
- Capability contracts for execution backends
- Validation rules for supported physical models
- Reference fixtures for simulated and laboratory-derived configurations
- The design described in
  [`proposals/0001-hardware-calibrated-quantum-experiment-model.md`](../0001-hardware-calibrated-quantum-experiment-model.md)
- Crate placement and third-party technology described in
  [`proposals/0002-sdk-architecture-and-technology-stack.md`](../0002-sdk-architecture-and-technology-stack.md)

## Required physical models

### Sources

- Ideal single-photon source
- Weak coherent pulse source with Poisson photon-number sampling
- Entangled-pair source
- Recorded laboratory source data

### Channels

- Unitary polarization rotation
- Depolarizing channel
- Phase and amplitude damping
- Thermal relaxation
- User-defined Kraus operators
- Lindblad Hamiltonian and collapse operators
- Fiber attenuation and erasure
- Polarization drift and crosstalk
- Background photons

Photon loss must not be represented as a bit flip. It must be modeled either as
an explicit vacuum state or as a photonic loss/erasure event.

### Detectors

- Detection efficiency
- Dark-count rate
- Timing jitter and detection window
- Dead time and recovery
- Afterpulse probability
- Basis-dependent efficiency
- Saturation
- Number-resolving and non-resolving modes

## Validation requirements

- Kraus matrix dimensions are consistent.
- CPTP models satisfy `sum(K_i^dagger K_i) ~= I` within configured tolerances.
- Density matrices are Hermitian, positive semidefinite, and trace one.
- Lindblad Hamiltonian and collapse operators have compatible dimensions.
- Thermal relaxation parameters satisfy `T2 <= 2*T1`.
- Probabilities remain in `[0, 1]`.
- Durations and rates are non-negative.
- History-dependent detector effects cannot use a memoryless solver silently.
- Unsupported model/backend combinations return explicit capability errors.
- Every approximation is included in result metadata.

## Result requirements

Results must include, where applicable:

- raw counts or event summary;
- sifted-key length, gain, yield, and QBER;
- CHSH correlators and S value;
- photon-loss and dark-count contributions;
- detection probability and leakage estimate;
- decoy-state statistics;
- solver name and version;
- RNG algorithm, root seed, and derived stream identifiers;
- trajectory, shot, or pulse count;
- confidence intervals and standard errors;
- calibration snapshot identifier;
- approximation and warning lists;
- execution duration.

## Reproducibility requirements

Independent deterministic RNG streams must be derived from one root seed for:

- source generation;
- channel evolution;
- detector events;
- basis selection;
- attack behavior;
- solver sampling.

Parallel execution must not change results because of thread scheduling.

## Acceptance criteria

- [ ] The proposal is reviewed and accepted before production solver work starts.
- [ ] Rust domain types compile without Python or Qiskit dependencies.
- [ ] `ExperimentSpec` and `ExperimentResult` have versioned JSON Schemas.
- [ ] Solver, physics model, calibration, and backend modules are independent.
- [ ] Kraus completeness and CPTP validation are implemented.
- [ ] Lindblad operator and dimension validation are implemented.
- [ ] Exact density-matrix and MCWF solvers share one result contract.
- [ ] Photonic event simulation is distinct from circuit-shot sampling.
- [ ] Fiber and detector loss are not reduced to bit flips.
- [ ] Fixed seeds produce repeatable results under parallel execution.
- [ ] Amplitude-damping output matches an analytical reference case.
- [ ] MCWF averages converge to the exact Lindblad reference within a declared tolerance.
- [ ] Supported models can be mapped to a Qiskit Aer `NoiseModel`.
- [ ] An anonymized laboratory calibration fixture is included.
- [ ] Unsupported models fail with explicit, test-covered errors.

## Follow-up issues

The follow-ups originally listed here are now tracked as separate issues:

| Follow-up | Issue |
|---|---|
| Versioned experiment and calibration schemas | [#19](019-schemas-units-and-calibration-ingestion.md) |
| Kraus channel validation and composition | [#21](021-kraus-channels-and-density-matrix-solver.md) |
| Exact density-matrix reference solver | [#21](021-kraus-channels-and-density-matrix-solver.md) |
| Lindblad dynamics and MCWF trajectory solver | [#22](022-lindblad-and-mcwf-solvers.md) |
| Weak-coherent source and fiber-loss event models | [#23](023-photonic-event-engine.md), [#11](011-channel-and-detector-noise.md) |
| History-dependent single-photon detector model | [#23](023-photonic-event-engine.md), [#11](011-channel-and-detector-noise.md) |
| Mapping supported models to Qiskit Aer noise models | [#24](024-qiskit-python-and-aer-adapter.md) |
| Laboratory calibration ingestion and validation | [#19](019-schemas-units-and-calibration-ingestion.md) |
| Analytical, Qiskit parity and laboratory validation tests | [#14](014-statistical-parity-and-regression-tests.md) |
| Deterministic RNG stream derivation | [#18](018-deterministic-rng-streams.md) |
| Backend-neutral circuit IR consumed by all backends | [#20](020-backend-neutral-circuit-ir-and-openqasm3.md) |

## Proposed answers to the open questions in Proposal 0001

These are defaults for review, not decisions:

| Question | Proposed default | Rationale |
|---|---|---|
| Qubits only, or qudits? | Store operators with a dynamic dimension `d`; validate and test only `d = 2` and `d = 4` in the first release. | Avoids a later type change; keeps the test surface small. |
| Explicit vacuum-state evolution in the first release? | No. Represent loss as an erasure flag on the event (`Lost`) in the photonic engine; add a `d = 3` (vacuum, H, V) mode later. | Erasure is enough for gain, yield and QBER; vacuum evolution only matters for interference effects. |
| Confidence intervals for low counts | Clopper–Pearson (exact) for proportions; Garwood (exact Poisson) for counts; Wilson allowed for display. | Exact intervals stay valid at zero or near-zero counts, which are common for decoy and vacuum intensities. |
| Authoritative calibration format | JSON validated by the generated JSON Schema; raw data referenced by URI + SHA-256 (HDF5 allowed as raw data). | One canonical machine-checked format; raw data stays immutable and outside the core. |
| Non-Markovian evolution | Out of scope until 1.0; the solver enum leaves room for it. | No first-release protocol needs it. |
| First laboratory fixture | Decide with the laboratory partner; the fixture must be anonymised and licensed for redistribution. | Blocks only the laboratory validation part of #14. |

## References

- [Qiskit Kraus representation](https://eu-de.quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.quantum_info.Kraus)
- [Qiskit Aer noise models](https://qiskit.github.io/qiskit-aer/tutorials/3_building_noise_models.html)
- [Qiskit Aer thermal relaxation constraints](https://qiskit.github.io/qiskit-aer/stubs/qiskit_aer.noise.thermal_relaxation_error.html)
- [Monte Carlo wave-function method in quantum optics](https://opg.optica.org/josab/abstract.cfm?uri=josab-10-3-524)
- [QuTiP Lindblad solver formulation](https://github.com/qutip/qutip/blob/master/doc/guide/dynamics/dynamics-master.rst)
- [NIST quantum network detector metrology](https://www.nist.gov/pml/productsservices/quantum-networks-nist/quantum-network-metrology)
