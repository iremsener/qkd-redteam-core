# [Protocol] Implement BB84 circuit generation in Rust

## Goal

Implement BB84 state preparation, measurement, sifting, and result analysis in
Rust using the protocol-neutral experiment and backend contracts.

## Requirements

- Generate Alice bits and Z/X bases from deterministic RNG streams.
- Prepare the corresponding quantum states.
- Generate Bob bases and apply the required basis rotations.
- Measure, reconcile bases, and sift the raw key.
- Calculate raw errors, QBER, yield, and detection decision.
- Preserve observations needed for later finite-key analysis.

## Technical design

- Lives in `qkd-protocols::bb84`; depends only on `qkd-core`. It emits IR
  circuits (#20), never Qiskit objects. Qiskit lowering happens in the backend
  (#4 for M2, #24 for M1), so this issue no longer depends on #4.
- RNG streams (#18): `alice.bits`, `alice.bases`, `bob.bases`, `solver.assign`.
- **Shot-class batching**: pulses are grouped by
  `(alice_bit, alice_basis, bob_basis)` → 8 circuits. Each class circuit is
  `prep (X if bit) → H if alice X basis → [channel] → H if bob X basis → measure`.
  The backend runs `count(class)` shots per circuit; outcomes are assigned to
  the pulses of the class with a seeded permutation.
- Result struct `Bb84Observations { per_class_counts, sifted_len, errors,
  detected, lost }` is immutable; `qber`, `yield`, `gain` are derived views (#25)
  with Clopper–Pearson intervals.
- The legacy result dict (`distance_km`, `channel_noise_percentage`,
  `sifted_key_length`, `qber_percentage`, `attack_detected`) is produced by an
  adapter in `qkd-python`, which is the only place rounding happens.

## Acceptance criteria

- [ ] Ideal matching-basis fixtures return the expected bits.
- [ ] Mismatched bases show the expected statistical distribution.
- [ ] Identical root seeds reproduce inputs and outputs.
- [ ] Sifting excludes all non-matching bases.
- [ ] QBER is calculated from raw error counts without premature rounding.
- [ ] The implementation runs with both fake and selected Qiskit backends.
- [ ] Small circuits have stable snapshot or structural tests.
- [ ] Results remain compatible with the existing Python result contract.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#6](006-pluggable-quantum-execution-backend.md)
- [#18](018-deterministic-rng-streams.md)
- [#20](020-backend-neutral-circuit-ir-and-openqasm3.md)

## Labels

`protocol:bb84`, `rust`, `qiskit`
