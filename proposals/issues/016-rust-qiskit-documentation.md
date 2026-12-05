# [Docs] Document Rust/Qiskit setup, architecture, and migration

## Goal

Provide enough documentation for contributors, Python users, and laboratory
operators to install, validate, and safely extend the Rust-backed engine.

## Required documentation

- Rust toolchain and Qiskit installation
- Qiskit C API/library discovery (extension mode and standalone build)
- Workspace and adapter architecture, including the crate layer rules
- Experiment and calibration schemas (generated reference from #19)
- BB84, B92, and E91 examples
- Noise, MCWF, and photonic simulation modes
- Laboratory calibration ingestion
- Python API migration guide (v0.1 → new API)
- Backend capability and limitation matrix
- Troubleshooting and supported-version policy
- Architecture decision records (`docs/adr/`), starting with the #2 decision
- CLI reference (#27)
- Physics notes: what is and is not modelled, and the legacy model's known
  defects (Proposal 0002 audit)

## Tooling

- MkDocs Material + `mkdocstrings[python]` for the user guide and Python API
  reference; rustdoc for crates (published to docs.rs on release).
- The capability matrix is generated from each backend's `Capabilities` JSON
  (#6), and the schema reference from the generated JSON Schemas (#19), so the
  docs cannot drift from the code.
- Python examples in the docs run as tests (`pytest --doctest-glob` or
  `pytest-examples`); Rust examples run as doc tests.
- `lychee` for links and `markdownlint` for style (#15).

## Acceptance criteria

- [ ] A new contributor can build and run the project from a clean environment
  on Linux and macOS by following the docs only.
- [ ] Examples cover clean and attacked scenarios for every protocol.
- [ ] Solver selection guidance explains accuracy/performance trade-offs.
- [ ] Circuit-shot, MCWF, and photonic Monte Carlo are clearly distinguished.
- [ ] Experimental Qiskit C API risks are documented (per-minor ABI, rebuild
  policy, fallback to the Python path).
- [ ] Calibration examples use no sensitive laboratory identifiers.
- [ ] Python migration examples show old and new APIs side by side.
- [ ] Documentation links and code snippets are checked in CI.
- [ ] Known unsupported combinations are listed explicitly.
- [ ] The README describes the project accurately (the Rust engine is not
  "pure Python"; legacy results are labelled as approximations).

## Dependencies

- [#13](013-python-bindings-with-pyo3.md)
- [#14](014-statistical-parity-and-regression-tests.md)
- [#15](015-rust-python-qiskit-ci.md)
- [#26](026-sdk-public-api-and-stability-policy.md)
- [#27](027-command-line-runner.md)

## Labels

`documentation`, `rust`, `qiskit`
