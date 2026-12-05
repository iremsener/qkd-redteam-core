# [Rust] Bootstrap Cargo workspace and Qiskit build discovery

## Goal

Create the Rust workspace and a reproducible build path for the selected Qiskit
integration without changing the public Python API.

## Proposed layout

Refined from the original four-crate layout; rationale in
[Proposal 0002 §2](../0002-sdk-architecture-and-technology-stack.md#2-sdk-layers).

```text
rust/
├── Cargo.toml              # [workspace], [workspace.package], [workspace.dependencies], [workspace.lints]
├── Cargo.lock              # committed
├── rust-toolchain.toml     # pinned stable channel + rustfmt, clippy
├── deny.toml               # cargo-deny: licenses, advisories, layer bans
├── .cargo/config.toml      # aliases (xtask), target-specific rustflags
└── crates/
    ├── qkd-core/           # no Python, no FFI
    ├── qkd-protocols/      # depends on qkd-core only
    ├── qkd-sim/            # depends on qkd-core only
    ├── qkd-qasm/           # depends on qkd-core only
    ├── qiskit-sys/         # raw FFI, build.rs, C shim
    ├── qiskit-adapter/     # safe wrappers; depends on qkd-core + qiskit-sys
    ├── qkd-cli/            # binary
    └── qkd-python/         # PyO3 cdylib (built by maturin from the repo root)
```

Only the skeletons and a smoke test are created here. Module content arrives
with #18–#23.

## Requirements

- Keep raw FFI declarations inside `qiskit-sys`.
- Keep domain logic in `qkd-core` free of Python and Qiskit dependencies.
- Discover Qiskit headers and libraries from documented configuration.
- Support `QISKIT_INCLUDE` and `QISKIT_LIB` overrides.
- Pin supported toolchain and dependency versions.

## Technical design

### Workspace settings

- `edition = "2024"`, `rust-version` (MSRV) declared once in
  `[workspace.package]`. Proposed MSRV: 1.89 (the MSRV Qiskit 2.6 needs to
  build from source, so M3 CI uses one toolchain).
- Shared dependency versions in `[workspace.dependencies]`; crates use
  `dep = { workspace = true }`.
- `[workspace.lints]`: `unsafe_code = "deny"` everywhere except `qiskit-sys`
  and `qiskit-adapter` (`unsafe_op_in_unsafe_fn = "deny"`,
  `clippy::undocumented_unsafe_blocks = "deny"` there).
- `qiskit-sys` sets `links = "qiskit"` so only one crate in a build graph can
  link the library.

### Feature flags

| Crate | Feature | Effect |
|---|---|---|
| `qiskit-sys` | `python-extension` | Build the C shim with `QISKIT_PYTHON_EXTENSION`; headers from `qiskit.capi.get_include()`; no link to `libqiskit` |
| `qiskit-sys` | `standalone` | Link `libqiskit` from `QISKIT_LIB`; mutually exclusive with `python-extension` (`compile_error!`) |
| `qiskit-sys` | `pregenerated` | Use checked-in bindings for the pinned Qiskit minor instead of running `bindgen` (no libclang needed) |
| `qkd-python` | `qiskit-capi` | Build the optional `_qiskit_capi` module (M2) |
| `qkd-sim` | `parallel` (default) | `rayon` parallelism |

### Header and library discovery in `qiskit-sys/build.rs`

1. `QISKIT_INCLUDE` / `QISKIT_LIB` environment variables (always win).
2. `python-extension`: run the interpreter selected by `pyo3-build-config`
   (`PYO3_PYTHON` or the active venv) with
   `import qiskit.capi; print(qiskit.capi.get_include())`.
3. `standalone`: `QISKIT_ROOT/dist/c/{include,lib}` when `QISKIT_ROOT` is set.
4. Otherwise fail with a message listing the three options and the docs link.

`build.rs` emits `cargo:rerun-if-env-changed` for every variable it reads and
`cargo:rustc-env=QKD_QISKIT_HEADER_VERSION=<hex>` parsed from
`QISKIT_VERSION_HEX`, so the runtime check in #4 can compare it with
`qk_api_version()`.

### Build tooling

- `bindgen` with an allow-list (`qk_.*`, `Qk.*`, `QISKIT_.*`), `libclang`
  required unless `pregenerated` is on.
- `cc` compiles the shim (`qiskit-sys/shim/qkd_qiskit_shim.c`).
- A `cargo xtask` crate (or `just` recipes with documented plain-command
  equivalents) for: `regen-bindings`, `build-qiskit-c` (clones a pinned Qiskit
  tag and runs `make c`), `schemas`, `ci-local`.

## Acceptance criteria

- [ ] `cargo build --workspace` succeeds on Linux and macOS without Qiskit
  installed (Qiskit-dependent crates are excluded by default features).
- [ ] `cargo build -p qiskit-sys --features python-extension` succeeds with
  `qiskit>=2.4` installed in the active environment.
- [ ] `cargo build -p qiskit-sys --features standalone` succeeds with a
  source-built `libqiskit` (CI job from #15).
- [ ] `cargo test --workspace` executes an initial smoke test.
- [ ] Missing Qiskit artifacts produce an actionable build error.
- [ ] Runtime Qiskit ABI/version compatibility is checked (header version vs
  `qk_api_version()`).
- [ ] `cargo deny check` enforces the layer rules (e.g. `qkd-core` may not
  depend on `pyo3` or `qiskit-sys`).
- [ ] Build artifacts and Cargo output (`rust/target/`, `*.so`, `*.pyd`,
  `*.dylib`, `.maturin/`) are ignored by Git.
- [ ] The workspace layout is documented in the root README.

## Dependencies

- [#2](002-decide-rust-qiskit-integration-boundary.md)

## Labels

`rust`, `build`, `qiskit`
