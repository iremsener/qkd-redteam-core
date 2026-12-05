# [Red/Blue Team] Implement PNS and decoy-state hybrid optical models

## Problem

Photon-number-splitting attacks depend on multi-photon emissions and cannot be
represented faithfully as ordinary qubit gates. Decoy-state detection likewise
depends on source intensity and yield statistics.

## Goal

Implement PNS and decoy-state analysis in the photonic event layer while
combining their observations with circuit-level protocol results.

## Requirements

- Sample weak coherent pulses from a Poisson photon-number distribution.
- Preserve pulse class, photon count, basis, and detection metadata.
- Model Eve's configurable multi-photon selection strategy.
- Keep signal, decoy, and optional vacuum intensities distinct.
- Calculate per-intensity gains, yields, error rates, and anomaly metrics.

## Technical design

- Runs in the photonic event engine (#23). Each pulse records
  `intensity_class ∈ {signal μ, decoy ν, vacuum}`, photon number n ~ Poisson,
  basis, bit, and detection outcome.
- Eve's PNS strategy (configurable): for n ≥ 2 she keeps one photon in a
  quantum memory and forwards n − 1 through a lossless channel; for n = 1 she
  blocks a fraction of pulses chosen so Bob's **signal** gain matches the
  expected gain of the honest lossy channel. Because she cannot tell signal
  from decoy pulses, the decoy gain deviates; that deviation is what the
  defence detects.
- Leakage is the fraction of sifted bits whose pulse had n ≥ 2 and was split
  by Eve, computed from event metadata.
- Decoy analysis (gains Q_μ, Q_ν, error rates E_μ, E_ν, single-photon yield
  lower bound Y₁ᴸ, error upper bound e₁ᵁ) is implemented in #25, not here.
- The legacy `defense_models.py` hard-coded yield multipliers and
  `attack_models.py` vacuum-free normalisation are not ported (audit A8, A9).

## Acceptance criteria

- [ ] Photon-number frequencies converge to the configured Poisson model.
- [ ] Single-photon, multi-photon, empty, lost, and detected events are distinct.
- [ ] PNS can increase leakage without requiring an artificial QBER increase.
- [ ] Signal and decoy observations are analyzed independently.
- [ ] Clean-channel fixtures remain within configured statistical thresholds.
- [ ] Attack fixtures produce a measurable yield anomaly.
- [ ] Results identify every approximation used by the optical model.
- [ ] Documentation states that this is not a gate-only Qiskit simulation.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#11](011-channel-and-detector-noise.md)
- [#23](023-photonic-event-engine.md)
- [#25](025-security-metrics-decoy-estimation-and-confidence-intervals.md)

## Labels

`red-team`, `blue-team`, `pns`, `decoy-state`, `physics`
