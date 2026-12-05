# [Core] Deterministic RNG stream derivation

## Problem

Proposal 0001 requires independent, reproducible random streams for source,
channel, detector, basis selection, attack and solver, and results that do not
depend on scheduling or worker count. No issue implements this yet, and every
protocol and solver issue depends on it.

## Goal

Provide one `qkd_core::rng` module that derives every random stream from a
root seed and a stable domain label, and that supports deterministic parallel
execution.

## Technical design

- Generator: `rand_chacha::ChaCha20Rng` (portable, value-stable across
  platforms, seekable).
- Derivation: `seed_32 = BLAKE3::keyed_hash(KEY_V1, root_seed ‖ label ‖ indices)`,
  where `label` is a stable ASCII path such as `"bb84/alice.bases"` or
  `"photonic/detector/0/dark"`, and `indices` identify the chunk.
  `KEY_V1` is a constant; changing the scheme bumps `rng_scheme_version`.
- API:

  ```rust
  pub struct RngTree { root: u64, scheme: RngScheme }
  impl RngTree {
      pub fn stream(&self, label: &StreamLabel) -> ChaCha20Rng;
      pub fn chunk_stream(&self, label: &StreamLabel, chunk: u64) -> ChaCha20Rng;
  }
  ```

- Labels are defined as constants in one module and listed in the docs; tests
  fail if two constants collide.
- Parallel work uses fixed chunk sizes (e.g. 2¹⁶ pulses). Chunk `k` always uses
  `chunk_stream(label, k)`; results are reduced in chunk-index order, so the
  outcome is independent of `rayon`'s scheduling and thread count, including
  floating-point sums.
- Distributions come from `rand_distr`, pinned. Because sampled values may
  change between `rand_distr` releases, results record
  `rng = { algorithm: "chacha20", scheme_version, rand_distr_version }`.
- Python: `seed` arguments accept `int`; the derived stream identifiers are
  reported in results but generators are never exposed across FFI.

## Acceptance criteria

- [ ] Same root seed and label → identical sequences on Linux, macOS and Windows
  (fixture of the first 16 outputs per label committed).
- [ ] Different labels or chunks → streams pass a basic independence check
  (no shared prefix; correlation test in CI on 10⁶ samples).
- [ ] A protocol run gives bit-identical results with 1, 2 and 8 threads.
- [ ] Changing the number of pulses in one stream does not shift another
  stream (e.g. adding attack draws leaves Alice's bits unchanged).
- [ ] Result metadata contains RNG algorithm, scheme version and stream labels.

## Dependencies

- [#3](003-bootstrap-cargo-workspace-and-qiskit-discovery.md)

## Labels

`rust`, `core`, `reproducibility`
