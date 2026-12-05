# [Protocol] Implement B92 circuit generation in Rust

## Goal

Implement B92 with explicit non-orthogonal state preparation, conclusive
measurement handling, sifting, and QBER analysis.

## Requirements

- Represent the two non-orthogonal signal states explicitly.
- Separate conclusive, inconclusive, lost, and invalid detector outcomes.
- Preserve anti-correlation semantics during sifting.
- Avoid treating inconclusive outcomes as ordinary bit errors.

## Technical design

- Convention (to be confirmed in review): bit 0 → |0⟩, bit 1 → |+⟩. Bob picks
  Z or X at random. Outcome |1⟩ in Z is conclusive for bit 1; outcome |−⟩ in X
  is conclusive for bit 0; all other outcomes are inconclusive. Ideal
  conclusive probability is 1/4 per pulse.
- The legacy engine (`b92_engine.py`) uses an anti-correlated labelling where
  Bob's key bit is his basis index; the compatibility adapter maps between the
  two conventions so the legacy result keys keep their meaning.
- Shot classes: `(alice_bit, bob_basis)` → 4 circuits.
- Outcome enum: `Conclusive(bit)`, `Inconclusive`, `Lost`, `Invalid`
  (double click / detector anomaly from #23). Only `Conclusive` enters sifting.
- The legacy hard-coded 50 % projection and the "flip the state choice" noise
  (Proposal 0002, audit A7) are not ported.

## Acceptance criteria

- [ ] State-preparation circuits match the selected B92 convention.
- [ ] Ideal fixtures reproduce expected conclusive probabilities.
- [ ] Only conclusive outcomes enter the sifted key.
- [ ] Anti-correlated Alice/Bob values are interpreted correctly.
- [ ] Loss and detector effects remain distinct from logical errors.
- [ ] Seeded runs are reproducible.
- [ ] Rust and Python outputs agree within declared statistical tolerances.
- [ ] The implementation works with every backend advertising B92 support.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#6](006-pluggable-quantum-execution-backend.md)
- [#18](018-deterministic-rng-streams.md)
- [#20](020-backend-neutral-circuit-ir-and-openqasm3.md)

## Labels

`protocol:b92`, `rust`, `qiskit`
