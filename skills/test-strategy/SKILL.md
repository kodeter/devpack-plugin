---
name: test-strategy
description: This skill should be used when deciding what to test, at what level, and how to keep a suite fast and deterministic. Also use when the user asks to "improve test coverage", "these tests are slow", "the test suite is flaky", "should this be a unit or integration test", or "what should I test".
---
# Test Strategy

A test earns its place by failing when the behavior breaks. A test that passes no matter what is a cost with no return.

## 1. Start from the contract

Before writing anything, list what the unit promises: inputs, outputs, side effects, error cases. The contract is the source of truth. Tests describe the contract, not the current implementation.

## 2. Pick the level deliberately

| Level | Use when | Cost |
|---|---|---|
| Unit | Pure logic, no I/O, deterministic | milliseconds |
| Integration | Real I/O across a boundary (database, HTTP, filesystem) | seconds, needs fixtures |
| End-to-end | A user-visible flow across the whole stack | minutes, flaky by nature |

Do not spin up infrastructure to test a conditional. Do not mock the thing under test. Do not reach for end-to-end when a unit test would pin the same behavior.

## 3. Cover the boundaries, not the middle

The middle of a range is where both implementations agree. The edges are where they diverge:

- Null, undefined, empty string, empty collection.
- Zero, negative, maximum, overflow.
- Exact length, one below, one above.
- Duplicate and reordered input.
- The error path, not only the success path.
- The boundary between two systems: malformed payload, wrong content type, missing header.

## 4. Write the failing test first

For a bug fix, the test must fail against the unfixed code, with the expected error, before the fix lands. A test that passes before the fix proves nothing.

For a new behavior, the test fails because the behavior does not exist yet. That is the signal to implement.

## 5. Assert on behavior

- Assert on return values, observable state, and emitted output.
- Do not assert on log strings, internal call order, or private function calls as a proxy for behavior.
- A test that breaks when a function is renamed, with no behavior change, is testing the implementation.

## 6. Keep it deterministic

| Nondeterminism | Fix |
|---|---|
| Wall-clock time | Inject a clock. Assert on the value passed, not the time measured. |
| Randomness | Seed the generator, or inject the value. |
| Real network | Fake the boundary, or run against a local fixture server. |
| Shared state | Isolate per test. Never rely on execution order. |
| Test pollution | Restore global state. Use fresh fixtures. |
| Async timing | Await the condition, never sleep. |

Never fix a flaky test with a sleep, a retry loop, or a widened timeout. That hides the nondeterminism instead of removing it.

## 7. Keep the suite fast

- A slow suite gets skipped, and a skipped suite protects nothing.
- Mock only at the boundary you own.
- Share expensive setup through fixtures, not through mutable globals.
- Measure the slowest tests when the suite gets slow. Optimize measurement, not guesses.

## 8. When a test fails

- Read the failure before changing the test.
- A failing test that was green before usually means a behavior changed. Find out which, and whether the change was intended.
- Never weaken an assertion to make a suite pass. Report the conflict.
- Never delete a failing test without understanding why it failed.

## Checklist before delivering

1. Does the test fail against the broken behavior and pass against the fixed one?
2. Does it assert on behavior rather than implementation?
3. Is it deterministic without sleeps, retries, or real network?
4. Does the suite still pass in full?
