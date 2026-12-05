# [Release] Wheels, publishing and supply-chain checks

## Problem

Moving from a pure-Python setuptools package to a Rust extension changes how
the project is built, published and audited. No issue covers versioned
releases, wheel publishing, license compliance of new dependencies or SBOMs.

## Goal

Publish reproducible, signed releases of the Python package and the Rust
crates with automated dependency and license checks.

## Technical design

- Single version source: `Cargo.toml` workspace version; maturin reads it for
  the Python package; a release script bumps both and the schema versions if
  needed.
- Release workflow (tag `vX.Y.Z`): build wheels and sdist (#15 `wheels.yml`),
  run smoke tests, publish to PyPI with **trusted publishing** (OIDC, no API
  tokens), attach artifacts and the SBOM to the GitHub release, publish crates
  to crates.io in dependency order (`qkd-core` first; `qiskit-sys` only if the
  ADR approves publishing it).
- Optional `_qiskit_capi` wheels: built per supported Qiskit minor and
  published as a separate distribution (e.g. `qkd-redteam-core-qiskit-capi`)
  pinned with `qiskit~=2.N.0`, so the core wheel never pins a Qiskit minor.
- Supply chain: `cargo-deny` (allowed licenses compatible with Apache-2.0,
  advisories, duplicate versions, banned crates), `cargo-audit`, `pip-audit`,
  Dependabot/Renovate for Cargo, pip and Actions, `cargo-cyclonedx` +
  CycloneDX for Python to produce an SBOM, build provenance attestation.
- `NOTICE` updated with third-party notices required by bundled crates.

## Acceptance criteria

- [ ] A dry-run release on TestPyPI installs and passes smoke tests on every
  tier-1 platform.
- [ ] No long-lived publishing secrets exist in the repository.
- [ ] `cargo deny check` and `pip-audit` block releases on violations.
- [ ] An SBOM is attached to every release.
- [ ] Versions of Python package, crates and schemas are consistent and
  checked in CI.

## Dependencies

- [#13](013-python-bindings-with-pyo3.md)
- [#15](015-rust-python-qiskit-ci.md)
- [#26](026-sdk-public-api-and-stability-policy.md)

## Labels

`release`, `packaging`, `security`, `ci`
