# [Test] Add statistical parity and deterministic regression tests

## Goal

Verify the Rust implementation against analytical results, the current Python
engine, Qiskit reference behavior, and selected laboratory fixtures.

## Test categories

- Deterministic domain and validation tests
- Analytical channel fixtures
- Seeded structural circuit tests
- Statistical protocol and attack tests
- Rust/Python compatibility tests
- Rust/Qiskit parity tests
- Calibration and laboratory-data tests

## Oracles and where each is valid

The legacy engines are only a valid oracle where their physics is correct
(audit in [Proposal 0002 §1](../0002-sdk-architecture-and-technology-stack.md#1-audit-of-the-current-code-base-v010)).

| Quantity | Analytical | Legacy (#17) | Qiskit (#24) |
|---|---|---|---|
| BB84 QBER, ideal channel | 0 | ✅ | ✅ |
| BB84 QBER, full intercept-resend | 0.25 | ✅ | ✅ |
| BB84 sifting rate | 0.5 | ✅ | ✅ |
| B92 conclusive rate, ideal | 0.25 | ✅ (after convention mapping) | ✅ |
| E91 QBER | 0 (ideal) | ❌ audit A4 | ✅ |
| E91 CHSH S | 2√2 | ❌ audit A5 | ✅ |
| Any distance-dependent QBER | model-specific | only for `legacy_v0_1` preset | — |
| PNS leakage, decoy anomaly | model-specific | ❌ audit A8, A9 | — |
| Amplitude damping / identity | closed form | — | ✅ (`Kraus`, Aer) |
| MCWF average | exact Lindblad (#22) | — | — |

## Statistical test policy

- All statistical tests run with fixed seeds, so they are deterministic; the
  tolerance is still derived from a confidence interval so that a seed or
  algorithm change only fails when the change is statistically meaningful.
- Default per-assertion significance α = 10⁻⁶ (Clopper–Pearson for
  proportions, Garwood for counts, χ² goodness-of-fit for distributions, from
  #25); suite-wide false-failure rate documented with a Bonferroni bound.
- Sample sizes are chosen so the interval half-width is below the tolerance
  stated in each test; the test prints both.
- A failure message includes seed, sample count, expected value, observed
  value and interval.
- No automatic retries. A flaky test is fixed or quarantined with an issue
  link; quarantined tests still run and report.

## Tooling

| Layer | Tools |
|---|---|
| Rust unit/integration | `cargo-nextest`, `approx`, `proptest` (CPTP, trace, positivity invariants), `insta` (IR and OpenQASM snapshots), `trybuild` (FFI lifetime compile-fail tests) |
| Python | `pytest`, `hypothesis`, `pytest-benchmark` (#29) |
| Cross-language | Golden JSON fixtures in `tests/fixtures/` validated against the schemas (#19) and consumed by both Rust and Python tests |
| Coverage | `cargo-llvm-cov`, `coverage.py` |

## Acceptance criteria

- [ ] Fixed-seed tests reproduce identical logical inputs and RNG streams.
- [ ] Identity and amplitude-damping channels match analytical references.
- [ ] MCWF averages converge to exact Lindblad fixtures within tolerance.
- [ ] QBER, yield, CHSH, leakage, and detector statistics are covered.
- [ ] Statistical assertions use declared confidence levels and sample sizes.
- [ ] Python/Rust differences have documented tolerances and rationale; legacy
  comparisons are restricted to the ✅ cells above.
- [ ] Qiskit parity fixtures record the Qiskit (and Aer) version used.
- [ ] Failed statistical tests report seed, sample count, and observed interval.
- [ ] A policy limits flaky retries and prohibits hiding unstable tests.
- [ ] Results are identical with 1 and N worker threads (#18).

## Dependencies

- [#7](007-bb84-circuit-generation-in-rust.md) through
  [#13](013-python-bindings-with-pyo3.md)
- [#17](017-legacy-python-engines-as-seeded-parity-oracle.md)
- [#21](021-kraus-channels-and-density-matrix-solver.md),
  [#22](022-lindblad-and-mcwf-solvers.md),
  [#23](023-photonic-event-engine.md)
- [#24](024-qiskit-python-and-aer-adapter.md)
- [#25](025-security-metrics-decoy-estimation-and-confidence-intervals.md)

## Labels

`testing`, `regression`, `statistics`, `qiskit`
