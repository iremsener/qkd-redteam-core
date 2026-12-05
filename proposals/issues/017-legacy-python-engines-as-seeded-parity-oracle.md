# [Python] Freeze the v0.1 NumPy engines as a seeded legacy layer

## Problem

The v0.1 engines use the global `np.random` state and accept no seed, so no run
can be reproduced and no parity test (#14) can compare them with Rust. They
also contain modelling defects (Proposal 0002, audit A2–A9) that must be
documented before anyone treats their numbers as a reference.

## Goal

Make the existing engines reproducible and clearly labelled, without changing
their default numerical behavior, so they can serve as the legacy
compatibility layer and as a parity oracle where their physics is valid.

## Requirements

- Move the engines to `qkd_redteam_core/legacy/` and re-export the classes from
  `qkd_redteam_core/__init__.py` (imports such as
  `from qkd_redteam_core.bb84_engine import BB84RedTeamEngine` keep working via
  thin modules).
- Add an optional keyword `seed: int | numpy.random.Generator | None = None` to
  every class constructor and to `verify_decoy_pulse_statistics` /
  `simulate_pns_attack`. Internally use `np.random.default_rng(seed)`.
  `None` keeps today's non-deterministic behavior.
- Replace every `np.random.*` call with the instance generator; draw order is
  documented so that a seed fully determines the result.
- Keep result keys, rounding and thresholds unchanged.
- Add a module docstring per engine listing the audit findings that apply.
- Fix the truncated license URL in all headers.
- Add `tests/legacy/` with seeded golden results (JSON) for every class and
  `main.py` scenario.

## Non-goals

- Fixing the physics of the legacy engines. Corrected physics is delivered by
  the Rust engine; the legacy engines stay as they are for compatibility.

## Acceptance criteria

- [ ] Same seed → identical result dicts across runs and platforms (Linux, macOS).
- [ ] `seed=None` keeps the v0.1 behavior (no new required arguments).
- [ ] All existing import paths in the README still work.
- [ ] Golden fixtures exist for BB84, B92, E91 (clean and attacked, 10 and
  50 km), PNS and decoy scenarios.
- [ ] Each audit finding A2–A9 is documented in the docstring of the affected
  engine and in the docs (#16).
- [ ] `main.py` accepts `--seed`.
- [ ] Runs on Python 3.10+ (aligned with #13).

## Dependencies

None. Can start immediately.

## Labels

`python`, `legacy`, `testing`, `good first issue`
