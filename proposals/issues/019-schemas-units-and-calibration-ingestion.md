# [Core] Versioned schemas, units and calibration ingestion

## Problem

Issue #5 requires versioned JSON Schemas for `ExperimentSpec`,
`ExperimentResult` and calibration snapshots, unit-checked values and
provenance, but no issue owns the implementation or the ingestion path.

## Goal

Implement serialisation, schema generation, unit handling and calibration
snapshot loading in `qkd-core`, with one source of truth for Rust, Python and
documentation.

## Technical design

- `serde` + `serde_json` on all spec, calibration and result types.
  `#[serde(deny_unknown_fields)]` on inputs so typos fail.
- JSON Schemas generated with `schemars` by `cargo xtask schemas` into
  `schemas/v{major}/…json` and packaged into the Python wheel
  (`qkd_redteam_core/schemas/`). CI fails if generated files are stale.
- Every document has `schema_version` (SemVer, independent of the crate
  version). Readers accept the same major and any older minor; migrations
  between majors are explicit functions with tests.
- Units: canonical SI newtypes (`Seconds`, `Hertz`, `Probability`, `Decibel`,
  `DecibelPerKm`, `Meters`, `PhotonNumber`) with validating constructors
  (finite, non-negative, `Probability ∈ [0, 1]`).
  Input accepts `{ "value": 0.2, "unit": "dB/km" }` or a plain number in the
  canonical unit; a small unit table converts `ns`, `µs`, `ms`, `kHz`, `MHz`,
  `GHz`, `km`, `%`. Incompatible dimensions are rejected with a JSON pointer.
- `CalibratedValue { value, standard_uncertainty, unit, measured_at, valid_until,
  method, instrument_id }` from Proposal 0001; timestamps are RFC 3339
  (`time` crate).
- `CalibrationSnapshot` carries `raw_data: [{ uri, sha256, media_type }]`.
  Core verifies checksums when a local file is given and never parses raw
  formats; the Python `[lab]` extra reads HDF5 with `h5py`.
- Validation warns when `measured_at`/`valid_until` do not cover the
  experiment time and records the snapshot id in every result.
- Python validates documents with the packaged schemas through `_native`
  (no `jsonschema` dependency at runtime; `jsonschema` is used in tests to
  cross-check).

## Acceptance criteria

- [ ] Spec, result and calibration types round-trip through JSON without loss.
- [ ] Generated schemas are committed, packaged and checked for staleness in CI.
- [ ] Unknown fields, wrong units, negative durations and out-of-range
  probabilities are rejected with JSON-pointer locations.
- [ ] Unit conversions are tested for every supported input unit.
- [ ] An anonymised calibration fixture loads, validates and verifies its
  checksum.
- [ ] Expired calibration produces a warning recorded in the result.
- [ ] A schema minor bump keeps old fixtures readable (test).

## Dependencies

- [#3](003-bootstrap-cargo-workspace-and-qiskit-discovery.md)
- [#5](005-hardware-calibrated-quantum-experiment-model.md)

## Labels

`rust`, `core`, `schema`, `calibration`
