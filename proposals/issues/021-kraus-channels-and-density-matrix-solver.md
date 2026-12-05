# [Physics] Kraus channels and exact density-matrix reference solver

## Problem

Proposal 0001 makes the exact density-matrix solver the reference for every
other solver and for Qiskit parity, but no issue specifies its implementation,
numerical tolerances or linear-algebra stack.

## Goal

Implement density-matrix states, Kraus channel validation and composition, and
an exact backend (`native.density_matrix`) that executes IR circuit batches
with apparatus channels.

## Technical design

- Crate: `qkd-sim::density_matrix`; math on `faer` with `num-complex::Complex64`.
- `DensityMatrix { dim, data: faer::Mat<c64> }` with validation:
  Hermitian (‖ρ − ρ†‖_max ≤ tol), trace one (|tr ρ − 1| ≤ tol), PSD (smallest
  eigenvalue of the Hermitian eigendecomposition ≥ −tol).
- `KrausChannel { dim_in, dim_out, ops: Vec<Mat<c64>> }`; completeness check
  ‖Σ K†K − I‖_max ≤ tol; composition by operator products; Choi matrix
  available for tests.
- Built-in channel constructors from #11: depolarizing, amplitude damping,
  phase damping, thermal relaxation (rejects T2 > 2·T1), unitary rotation.
- Gate application on n ≤ 4 qubits via embedding; measurement probabilities
  from diagonal elements in the computational basis after basis rotation.
- Shots: exact outcome probabilities are sampled with a multinomial draw from
  the `solver.sample` stream (#18); results also expose the exact
  probabilities, which tests prefer.
- Tolerances are part of `SolverSpec::ExactDensityMatrix { absolute_tolerance }`
  and recorded in results.

## Acceptance criteria

- [ ] Identity channel preserves every test state (|0⟩, |1⟩, |±⟩, |Φ⁺⟩, mixed).
- [ ] Amplitude damping matches the closed-form population decay.
- [ ] Kraus composition preserves CPTP (property tests with `proptest` on
  random channels).
- [ ] Trace and positivity hold within the declared tolerance after every op.
- [ ] Thermal relaxation rejects `T2 > 2*T1`.
- [ ] Outcome probabilities for BB84/B92/E91 class circuits match analytical
  values to 1e-12.
- [ ] Matches Qiskit `DensityMatrix.evolve(Kraus(…))` for the fixture set
  (version recorded).
- [ ] Publishes `Capabilities` (#6) including `max_qubits`.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#6](006-pluggable-quantum-execution-backend.md)
- [#18](018-deterministic-rng-streams.md)
- [#20](020-backend-neutral-circuit-ir-and-openqasm3.md)

## Labels

`physics`, `solver`, `rust`, `linear-algebra`
