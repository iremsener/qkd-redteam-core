# [Red Team] Implement circuit-level intercept-resend attack

## Goal

Model Eve as an explicit participant who measures and prepares states between
Alice and Bob rather than directly modifying final classical bits.

## Requirements

- Support random, fixed, and externally supplied Eve basis strategies.
- Record Eve's basis, outcome, and forwarded state when audit output is enabled.
- Keep attack randomness isolated in its own deterministic RNG stream.
- Support BB84 and the selected B92 attack convention.
- Expose attack metadata without leaking hidden simulation state by default.

## Technical design

- Intercept-resend in Eve's basis is equivalent to a projective measurement on
  the travelling qubit: the post-measurement state is exactly the state Eve
  resends. The class circuit is therefore
  `Alice prep → H if Eve X basis → measure(eve_clbit) → H if Eve X basis → Bob rotation → measure(bob_clbit)`.
  No classical feed-forward is needed, but the backend must advertise
  `mid_circuit_measurement` (#6); otherwise validation fails.
- BB84 shot classes grow from 8 to 16 (Eve basis). Partial interception uses a
  Bernoulli draw per pulse from the `attack.select` stream; intercepted and
  clean pulses are different classes.
- Expected values used by tests: full interception with random Eve basis gives
  QBER = 25 % on the sifted key in an ideal channel; interception fraction f
  gives 0.25·f.
- Eve information estimate: mutual information I(A;E) per sifted bit computed
  from recorded Eve outcomes after basis reconciliation (Eve learns the bit
  when her basis matched Alice's).
- Audit output (`eve_basis`, `eve_outcome` per pulse) is produced only when
  `audit = true`; it is excluded from the default result so hidden state does
  not leak into security metrics.

## Acceptance criteria

- [ ] Attack-disabled execution is identical to the clean protocol path.
- [ ] Matching Eve bases preserve the expected state in ideal fixtures.
- [ ] Mismatched Eve bases introduce the expected disturbance statistically.
- [ ] BB84 QBER increases into the expected range under full interception.
- [ ] B92 behavior is validated against its documented attack model.
- [ ] Results report interception rate and Eve information estimates.
- [ ] Fixed seeds reproduce Eve's choices and outcomes.
- [ ] Tests use confidence intervals rather than exact random percentages.

## Dependencies

- [#7](007-bb84-circuit-generation-in-rust.md)
- [#8](008-b92-circuit-generation-in-rust.md)

## Labels

`red-team`, `attack`, `rust`, `qiskit`
