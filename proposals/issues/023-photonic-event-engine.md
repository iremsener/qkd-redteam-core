# [Physics] Photonic event Monte Carlo engine

## Problem

Sources, fiber loss and detectors with memory (dead time, afterpulsing) cannot
be expressed as gates. Issues #11 and #12 define the models, but no issue
defines the engine that executes them: event representation, time ordering,
per-detector history, parallel chunking and how its outcomes are combined with
circuit-level outcomes.

## Goal

Implement `native.photonic` — a deterministic, chunked event simulator that
executes source → channel → detector pipelines and feeds detection outcomes
into the protocol layer.

## Technical design

- Pulse record (struct-of-arrays for cache efficiency):
  `t_emit, intensity_class, photon_number, basis, bit, transmitted_photons,
  click_mask, click_times, outcome`.
- Pipeline stages, each a pure function over a chunk plus explicit state:
  1. **Source**: ideal single photon, weak coherent (Poisson(μ)), entangled
     pair (pair and multi-pair probabilities), recorded histogram.
  2. **Channel**: per-photon Bernoulli(η) survival (binomial thinning),
     polarization drift/crosstalk as a basis-dependent flip probability derived
     from the unitary, background photons as a Poisson process per gate window.
  3. **Detector**: efficiency, dark counts (Poisson in window), timing jitter
     (Gaussian), dead time and afterpulsing (exponential decay) with
     per-detector state carried across pulses.
  4. **Outcome mapping**: no click → `Lost`; one click → bit; double click →
     random bit assignment (squashing convention, configurable) or `Invalid`.
- History-dependent stages are sequential in time. Parallelism is over
  independent links/runs or over chunks whose boundaries carry detector state
  forward: a chunk is simulated after its predecessor's final state is known
  (pipeline), so results equal the sequential run.
- Memoryless configurations (no dead time/afterpulsing) run chunks fully in
  parallel.
- Hybrid with circuits: for a pulse that reaches Bob, the qubit outcome comes
  from the class probabilities of the circuit backend (exact probabilities from
  #21 or sampled), and the detector stage decides whether and how it clicks.
- Counters per detector: clicks, dark clicks, afterpulses, dead-time losses.

## Acceptance criteria

- [ ] Photon-number frequencies match Poisson(μ) (χ² test, α = 1e-6).
- [ ] Transmitted photon counts match the binomial thinning reference.
- [ ] Detection probability matches `1 − (1 − p_dark)·e^(−μη)` within CI for
  memoryless single-detector fixtures.
- [ ] Dead time reduces count rate as predicted by the non-paralyzable model
  at high rates.
- [ ] Results are identical sequentially and with N threads, with and without
  detector memory.
- [ ] Single-photon, multi-photon, empty, lost and detected events are
  distinguishable in the result.
- [ ] Throughput target (set in #29) is met for 10⁷ pulses.

## Dependencies

- [#5](005-hardware-calibrated-quantum-experiment-model.md)
- [#18](018-deterministic-rng-streams.md)
- [#19](019-schemas-units-and-calibration-ingestion.md)

## Labels

`physics`, `photonics`, `detector`, `simulation`, `rust`
