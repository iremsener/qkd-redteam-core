# [Performance] Benchmarks and performance baselines

## Problem

Performance is the stated reason for moving to Rust, and Proposal 0001's
delivery plan ends with "establish performance and accuracy baselines", but no
issue defines the benchmarks, targets or regression policy.

## Goal

Measure the legacy engines and the new backends on fixed workloads, set
targets, and detect regressions.

## Workloads

| Id | Workload | Backends |
|---|---|---|
| W1 | BB84, 10⁶ pulses, ideal channel | legacy, native.density_matrix, qiskit.sampler, qiskit.aer |
| W2 | BB84 + full intercept-resend, 10⁶ pulses | same as W1 |
| W3 | E91 with CHSH, 10⁶ pairs | native, qiskit.sampler |
| W4 | Decoy-state BB84, 10⁷ pulses, memoryless detectors | native.photonic |
| W5 | W4 with dead time and afterpulsing | native.photonic |
| W6 | MCWF, 10⁴ trajectories, 2-level system | native.mcwf |

## Technical design

- Rust: `criterion` benches in each crate; Python: `pytest-benchmark` for
  end-to-end runs including FFI and Qiskit overhead.
- Benchmarks record hardware, thread count, versions and seeds.
- CI runs a reduced set on every PR (relative comparison with the base commit
  on the same runner) and the full set nightly; results are stored as
  artifacts.
- Profiling guide: `cargo flamegraph`, `py-spy` for the Python side.

## Acceptance criteria

- [ ] All workloads are implemented and documented.
- [ ] A baseline report for v0.1 legacy engines is committed.
- [ ] Targets are agreed (initial proposal: W1 ≥ 50× faster than legacy on one
  core; W4 ≥ 10⁷ pulses/s on 8 cores).
- [ ] PR benchmarks flag regressions above 10 % with a warning, above 25 %
  as a failing check.

## Dependencies

- [#7](007-bb84-circuit-generation-in-rust.md)
- [#17](017-legacy-python-engines-as-seeded-parity-oracle.md)
- [#23](023-photonic-event-engine.md)

## Labels

`performance`, `benchmark`, `rust`, `python`
