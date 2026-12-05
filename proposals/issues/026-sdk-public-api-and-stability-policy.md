# [SDK] Public API surface, versioning and stability policy

## Problem

The backlog describes internals but never defines what the SDK promises to
users: which Rust and Python names are public, which Python versions,
platforms and Qiskit minors are supported, how schemas evolve, and how the
v0.1 API is retired.

## Goal

Agree on and document the SDK contract described in
[Proposal 0002 §5–§6](../0002-sdk-architecture-and-technology-stack.md#5-public-api-sketch),
and enforce it with tooling.

## Decisions to record (ADR `docs/adr/0002-sdk-stability.md`)

- Public Rust API: re-exports in each crate's `lib.rs`; everything else
  `pub(crate)`. `#[non_exhaustive]` on public enums and config structs.
- Public Python API: names in `qkd_redteam_core.__all__`,
  `qkd_redteam_core.backends`, `qkd_redteam_core.attacks`,
  `qkd_redteam_core.results`; `_native` and `legacy` internals are private.
- Python support: CPython ≥ 3.10 (core), ≥ 3.11 for `[aer]`; dropped versions
  follow upstream end-of-life plus one minor release.
- Platform tiers: tier 1 Linux x86_64/aarch64 and macOS arm64 (built + full
  tests); tier 2 macOS x86_64 and Windows x86_64 (built + smoke tests).
- Qiskit support: M1 supports every Qiskit 2.x minor released in the last
  12 months; M2 is built for the newest minor and the previous one.
- Deprecation: one minor release with `DeprecationWarning` (Python) or
  `#[deprecated]` (Rust) before removal; v0.1 classes removed no earlier than
  1.0.
- Schema evolution rules from #19.
- Error codes (validation, capability) are part of the public contract.

## Tooling

- `cargo-semver-checks` in CI for released crates.
- Python API snapshot test (`griffe` check or a committed list of public
  names and signatures).
- `CHANGELOG.md` following Keep a Changelog; release notes list deprecations.

## Acceptance criteria

- [ ] ADR accepted.
- [ ] Public names are enumerated and snapshot-tested in Rust and Python.
- [ ] `cargo-semver-checks` and the Python API check run in CI.
- [ ] Support matrix is published in the docs (#16).
- [ ] The v0.1 → new API deprecation timeline is published.

## Dependencies

- [#2](002-decide-rust-qiskit-integration-boundary.md)

## Labels

`sdk`, `api`, `architecture`, `documentation`
