# [SDK] Command-line runner for experiment specs

## Problem

`main.py` is the only way to run scenarios without writing code. It hard-codes
distances, thresholds and sample sizes and cannot run on laboratory machines
without a Python environment.

## Goal

Ship a `qkd-redteam` binary (Rust, `clap`) that validates and runs experiment
specs, and reproduce the `main.py` demo from bundled example specs.

## Technical design

```text
qkd-redteam validate spec.json            # prints the ValidationReport
qkd-redteam run spec.json -o result.json  # runs on the backend named in the spec
qkd-redteam run spec.json --backend native.photonic --seed 42 --threads 8
qkd-redteam backends                      # lists backends and capabilities (JSON or table)
qkd-redteam schema experiment|result|calibration   # prints the JSON Schema
qkd-redteam demo                          # runs examples/demo/*.json (replaces main.py)
qkd-redteam metrics result.json --policy policy.json   # recomputes derived metrics
```

- Output formats: JSON (default for files), human table for terminals.
- Exit codes: 0 success, 2 validation error, 3 capability error, 4 backend
  error, 5 security policy fired (opt-in via `--fail-on-alarm`, useful in CI).
- `Ctrl+C` maps to the cancellation token (#6) and writes a partial result
  marked incomplete.
- Distributed as a Python console script too (`[project.scripts]` calling the
  same Rust entry point through `_native`), so `pip install` users get it.

## Acceptance criteria

- [ ] All commands above work on Linux and macOS.
- [ ] `qkd-redteam demo` covers every scenario in `main.py`.
- [ ] Exit codes are documented and tested.
- [ ] `--seed` and `--threads` produce bit-identical results across thread counts.
- [ ] Qiskit-backed backends are listed only when available at runtime.

## Dependencies

- [#6](006-pluggable-quantum-execution-backend.md)
- [#19](019-schemas-units-and-calibration-ingestion.md)
- [#25](025-security-metrics-decoy-estimation-and-confidence-intervals.md)

## Labels

`sdk`, `cli`, `rust`
