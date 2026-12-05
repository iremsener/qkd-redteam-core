# [Protocol] Implement E91 and CHSH evaluation in Rust

## Goal

Implement entangled-pair preparation, basis selection, key extraction, and CHSH
correlation analysis without substituting a synthetic random S value.

## Requirements

- Prepare a documented Bell state.
- Represent Alice and Bob measurement settings as physical angles/operators.
- Separate key-generation samples from Bell-test samples.
- Compute correlators from observed joint outcomes.
- Derive the CHSH S value from those correlators.

## Technical design

- State: |Φ⁺⟩ = (|00⟩ + |11⟩)/√2 prepared as `H(0); CX(0,1)`.
- Angles are Bloch-sphere angles φ in the X–Z plane. Measuring at φ is
  `RY(−φ)` followed by a Z measurement. For |Φ⁺⟩ the correlator is
  E(φa, φb) = cos(φa − φb).
- Alice: a1 = 0, a2 = π/4, a3 = π/2. Bob: b1 = π/4, b2 = π/2, b3 = 3π/4.
- Key pairs are the setting pairs with **equal angles**: (a2, b1) and (a3, b2).
  The legacy engine compares setting *indices*, which pairs 0 with π/4
  (Proposal 0002, audit A4); this must not be ported.
- CHSH: S = E(a1,b1) − E(a1,b3) + E(a3,b1) + E(a3,b3); ideal S = 2√2.
  Each E is estimated from the four joint-outcome counts of that setting pair:
  E = (N₌ − N≠)/(N₌ + N≠). The standard error of S is propagated from the four
  binomial estimates.
- Shot classes: the 9 setting pairs → 9 circuits.
- Intercept-resend (#10) acts on Bob's qubit only; Alice's local outcome is
  never modified (audit A6).

## Acceptance criteria

- [ ] Bell-state preparation is verified by a reference state test.
- [ ] Measurement-angle conventions are documented and unit tested.
- [ ] CHSH correlators are calculated from raw counts.
- [ ] Ideal simulation approaches the expected quantum bound statistically.
- [ ] Separable or attacked fixtures remain at or below the classical bound.
- [ ] QBER and CHSH decisions include sample counts and uncertainty.
- [ ] No random value is injected directly as the CHSH result.
- [ ] The protocol runs through the common backend interface.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#6](006-pluggable-quantum-execution-backend.md)
- [#18](018-deterministic-rng-streams.md)
- [#20](020-backend-neutral-circuit-ir-and-openqasm3.md)

## Labels

`protocol:e91`, `rust`, `qiskit`, `chsh`
