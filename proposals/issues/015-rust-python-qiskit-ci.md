# [CI] Add Rust, Python, and Qiskit compatibility workflows

## Goal

Continuously verify source quality, FFI safety, package compatibility, and
reproducible builds across the supported platform matrix.

## Required jobs

- Rust format, Clippy, and unit tests
- Python lint and test suite
- Rust/Python integration tests
- Qiskit compatibility matrix
- FFI sanitizer or Valgrind checks
- Source distribution and wheel smoke tests
- Documentation link and Markdown checks

## Workflow plan (GitHub Actions)

| Workflow | Trigger | Jobs |
|---|---|---|
| `rust.yml` | PR, push | `fmt --check`; `clippy --workspace --all-targets -D warnings`; `nextest` on stable and MSRV; `cargo deny check`; `cargo doc -D warnings` |
| `python.yml` | PR, push | `ruff` lint/format; `mypy --strict` + `stubtest`; `maturin develop` + `pytest` on Python 3.10–3.14 |
| `qiskit.yml` | PR (subset), nightly (full) | M1 tests against the oldest and newest supported Qiskit minors; Aer job on Python ≥ 3.11; M2 `_qiskit_capi` build and tests per supported minor |
| `qiskit-standalone.yml` | nightly, manual | Clone the pinned Qiskit tag, `make c` (cached by tag), build `qiskit-sys --features standalone`, run M3 smoke tests |
| `sanitizers.yml` | nightly, PRs touching `qiskit-sys`/`qiskit-adapter` | ASan (nightly toolchain, `-Zsanitizer=address`) and Valgrind on Linux; Miri on pure-Rust crates |
| `wheels.yml` | tags, manual | `PyO3/maturin-action` for manylinux x86_64/aarch64, macOS arm64/x86_64, Windows x86_64; install each wheel in a clean venv and run a smoke test; sdist build and install |
| `docs.yml` | PR, push | `mkdocs build --strict`, `lychee` link check, `markdownlint`, doctest of code snippets |

Common building blocks: `actions/checkout`, `dtolnay/rust-toolchain`,
`Swatinem/rust-cache` (key includes `Cargo.lock`, toolchain, target and feature
set), `astral-sh/setup-uv` with lock-file-keyed cache, `taiki-e/install-action`
for `cargo-nextest`, `cargo-deny`, `cargo-llvm-cov`.

## Acceptance criteria

- [ ] `cargo fmt --check`, Clippy, and Rust tests pass in CI on stable and MSRV.
- [ ] Python tests run on every supported Python version.
- [ ] Minimum and current supported Qiskit versions are tested (M1), and every
  Qiskit minor that `_qiskit_capi` is built for (M2).
- [ ] Linux and macOS builds are verified; Windows status follows the tier
  decided in #26.
- [ ] FFI leak and undefined-behavior checks run on Linux.
- [ ] Built wheels install into clean environments and execute a smoke test.
- [ ] Dependency and compiler caches are keyed safely (no cache shared between
  untrusted PRs and release builds).
- [ ] Workflows contain no credentials or laboratory secrets; release
  publishing uses PyPI trusted publishing (#28).
- [ ] Actions are pinned by commit SHA; `permissions:` are least-privilege.
- [ ] Required checks and release-blocking failures are documented.

## Dependencies

- [#3](003-bootstrap-cargo-workspace-and-qiskit-discovery.md)
- [#13](013-python-bindings-with-pyo3.md)
- [#14](014-statistical-parity-and-regression-tests.md)

## Labels

`ci`, `rust`, `python`, `qiskit`, `packaging`
