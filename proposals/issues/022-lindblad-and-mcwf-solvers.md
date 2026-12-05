# [Physics] Lindblad master-equation and MCWF trajectory solvers

## Problem

Proposal 0001 specifies Lindblad (GKSL) dynamics with an exact reference and a
Monte Carlo wave-function solver, plus convergence reporting. No issue covers
the numerical method, its validation or its reproducibility.

## Goal

Implement `native.lindblad` (exact) and `native.mcwf` (trajectories) backends
sharing one result contract.

## Technical design

- Inputs: Hamiltonian `H` (time-independent in v1; time-dependent as a
  `fn(t) -> H` extension point), collapse operators `C_j`, duration, output
  times. Dimension checks against the state.
- **Exact path:** vectorise ρ (column stacking) and build the Liouvillian
  `L = −i(I⊗H − Hᵀ⊗I) + Σ_j (C̄_j⊗C_j − ½ I⊗C_j†C_j − ½ (C_j†C_j)ᵀ⊗I)`.
  For time-independent problems use `exp(L t)` (Padé scaling-and-squaring,
  in-crate); otherwise an adaptive Dormand–Prince 5(4) integrator with
  `rtol`/`atol` from `SolverSpec`. Validated against `scipy.linalg.expm` and
  QuTiP `mesolve` fixtures generated offline and committed as JSON.
- **MCWF path:** effective Hamiltonian `H_eff = H − (i/2) Σ C_j†C_j`; waiting-
  time algorithm (integrate until the norm drops below a uniform draw, then
  choose the jump by rate). Each trajectory uses
  `chunk_stream("mcwf/trajectory", k)` (#18); trajectories run in parallel
  with `rayon` and are averaged in index order.
- Reported: requested/completed trajectories, jump counts per `C_j`, mean,
  standard error, confidence-interval method and level, early-stop criterion
  (target standard error), RNG stream ids.
- Candidate crates (`diffsol`, `ode_solvers`) are evaluated in a short spike;
  the in-crate integrator is the default unless a crate wins on accuracy and
  maintenance.

## Acceptance criteria

- [ ] Amplitude damping via `C = √γ σ₋` matches the closed form.
- [ ] Driven two-level system (Rabi + decay) matches the committed QuTiP fixture
  within 1e-8 (exact path).
- [ ] MCWF mean converges to the exact result: |mean − exact| ≤ 4·SE for
  10⁴ trajectories on the fixture set.
- [ ] Results are identical with 1 and N threads.
- [ ] Dimension mismatches and non-finite operators fail validation.
- [ ] Exact and MCWF backends return the same `ExperimentResult` shape.

## Dependencies

- [#18](018-deterministic-rng-streams.md)
- [#21](021-kraus-channels-and-density-matrix-solver.md)

## Labels

`physics`, `solver`, `lindblad`, `mcwf`, `rust`
