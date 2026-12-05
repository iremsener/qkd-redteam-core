# [Analysis] Security metrics: confidence intervals, decoy-state estimation and key rate

## Problem

Proposal 0001 makes security metrics "derived views over immutable
observations", and the protocol, attack and test issues all need QBER, gain,
yield and CHSH with uncertainty. No issue owns these computations. The legacy
decision rules (`QBER > 11 % + noise`, fixed 15 % decoy deviation) are
heuristics without statistical meaning (Proposal 0002, audit A3, A9).

## Goal

Implement `qkd-core::metrics`: estimators with confidence intervals, decoy-state
parameter estimation, an asymptotic key-rate estimate, and explicit,
configurable alarm policies.

## Technical design

- Intervals (`statrs` for Beta/Poisson/χ² quantiles):
  Clopper–Pearson for proportions (QBER, sifting rate, gain), Garwood for
  Poisson counts, Wilson for display; CHSH S with propagated standard error.
- Decoy-state estimation (weak decoy + vacuum, Ma–Qi–Zhao–Lo 2005):
  inputs Q_μ, Q_ν, Q_0, E_μ, E_ν per basis; outputs Y₁ᴸ, e₁ᵁ, Q₁ᴸ, and an
  anomaly statistic comparing observed decoy gain with the value expected
  from the calibrated channel.
- Asymptotic key rate (GLLP form):
  R ≥ q { −Q_μ f(E_μ) H₂(E_μ) + Q₁ [1 − H₂(e₁)] } with error-correction
  efficiency f configurable (default 1.16). Finite-key analysis is out of
  scope and documented as such.
- Alarm policies are data, not code paths:
  `QberThreshold { max, confidence }`, `ChshBound { min_s, confidence }`,
  `DecoyConsistency { max_deviation_sigma }`. A policy fires when the
  confidence bound (not the point estimate) crosses the threshold. The legacy
  rule is available as `LegacyV01Policy` for compatibility.
- Metrics are computed lazily from `ExperimentResult` observations, so new
  metrics do not require re-running experiments.

## Acceptance criteria

- [ ] Interval functions match reference values (R `binom.test`, SciPy) at
  0, 1, n−1 and n successes.
- [ ] Decoy estimation reproduces a published numerical example within
  rounding.
- [ ] Key rate is zero (not negative) above the error threshold.
- [ ] Clean-channel fixtures do not trigger default policies at α = 1e-6;
  intercept-resend and PNS fixtures do.
- [ ] Every metric in a result carries estimate, interval, method and sample
  size.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#19](019-schemas-units-and-calibration-ingestion.md)

## Labels

`analysis`, `statistics`, `decoy-state`, `blue-team`
