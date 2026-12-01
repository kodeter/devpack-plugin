---
name: test
description: Write and run tests for the current change
argument-hint: [optional target file, module, or behavior]
allowed-tools: Read, Grep, Glob, Bash, Edit, Write, TodoWrite
---
Write and run tests for the current change.

Target: $ARGUMENTS

If a target is given, test that. Otherwise test the files changed in the current working tree.

Follow these steps:

1. Read the code under test and the test conventions already in the repository. Match the existing framework, fixtures, and assertion style.
2. Identify the contract: inputs, outputs, side effects, error cases.
3. Choose the level deliberately. Pure logic gets a unit test; a boundary with real I/O gets an integration test.
4. Cover the boundaries: null and undefined, empty collection, zero and negative numbers, maximum length, duplicate input, invalid encoding, and the error path.
5. Assert on observable behavior, not on log strings, call order, or private internals.
6. Keep the suite deterministic. No wall-clock timing, no real network, no shared mutable state, no ordering dependency.
7. Run the suite and report the real result.

Report: tests added or changed with the behavior each one pins down, the test command and its actual output, behaviors left uncovered and why, and any flaky test with its suspected source of nondeterminism.

Never weaken an assertion or add a sleep to make a suite pass.
