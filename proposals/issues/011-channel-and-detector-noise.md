# [Physics] Implement configurable channel and detector noise

## Goal

Replace the scalar distance-based bit-flip approximation with composable,
calibrated channel and detector models supported by the experiment schema.

## Initial models

- Fiber attenuation in dB/km
- Unitary polarization drift
- Depolarizing, amplitude-damping, and phase-damping channels
- Thermal relaxation from `T1`, `T2`, and elapsed time
- Detection efficiency and readout confusion
- Dark counts and background photons
- Timing jitter, dead time, and afterpulsing

## Technical design

- Gate-level channels (depolarizing, damping, thermal relaxation, Kraus,
  unitary drift) are applied by the density-matrix backend (#21) and mapped to
  Aer by #24:

  | Domain model | Native backend | Aer mapping (#24) |
  |---|---|---|
  | Depolarizing(p) | Kraus | `depolarizing_error(p, n)` |
  | Amplitude damping(γ) | Kraus | `amplitude_damping_error(γ)` |
  | Phase damping(λ) | Kraus | `phase_damping_error(λ)` |
  | Thermal relaxation(T1, T2, t) | Kraus | `thermal_relaxation_error(T1, T2, t)` |
  | Kraus(K) | Kraus | `kraus_error(K)` |
  | Polarization drift(θ) | unitary | gate inserted into the circuit |
  | Readout confusion | classical post-processing | `ReadoutError` |

- Optical effects (fiber attenuation, background photons, efficiency, dark
  counts, jitter, dead time, afterpulsing) are applied by the photonic event
  engine (#23). They are never expressed as bit flips.
- Fiber transmittance: η_f = 10^(−α·L/10) with α in dB/km; total
  η = η_f · η_det · η_optics.
- The legacy preset `legacy_v0_1` reproduces
  `min(0.01 + 0.15·(1 − 10^(−0.2·L/10)), 0.5)` (0.10 for E91) as a bit-flip
  channel. It is flagged in results as approximation
  `LEGACY_LOSS_AS_BITFLIP` (Proposal 0002, audit A2).

## Acceptance criteria

- [ ] Channel components compose in declared physical order.
- [ ] Loss/erasure remains distinct from bit flips and readout errors.
- [ ] Kraus channels pass CPTP validation.
- [ ] Invalid thermal parameters such as `T2 > 2*T1` are rejected.
- [ ] Detector history is preserved when dead time or afterpulsing is enabled.
- [ ] Laboratory calibration values retain units and uncertainties.
- [ ] Unsupported backend features return explicit capability errors.
- [ ] The legacy `0.2 dB/km` behavior is available as a documented preset.
- [ ] Analytical fixtures validate each initial channel independently.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#6](006-pluggable-quantum-execution-backend.md)
- [#7](007-bb84-circuit-generation-in-rust.md)
- [#8](008-b92-circuit-generation-in-rust.md)
- [#9](009-e91-and-chsh-in-rust.md)
- [#21](021-kraus-channels-and-density-matrix-solver.md)
- [#23](023-photonic-event-engine.md)

## Labels

`physics`, `noise`, `detector`, `simulation`
