---
name: code-discipline
description: This skill should be used when writing, reviewing, or refactoring code, to avoid overcomplication, keep changes surgical, surface assumptions, and define verifiable success criteria. Also use when the user asks to "simplify this", "why is this so much code", "clean this up", or "make this smaller".
---
# Code Discipline

Behavioral rules that keep changes small, honest, and verifiable. These bias toward caution over speed, so apply judgment on trivial tasks.

## 1. Think before coding

Surface the assumption instead of hiding it.

- State assumptions explicitly. If uncertain about a requirement, ask.
- When two readings of the request are plausible, present both rather than picking silently.
- If a simpler approach exists, say so and push back when it is warranted.
- If the task is unclear, stop and name what is confusing.

## 2. Simplicity first

The minimum code that solves the problem, with nothing speculative in it.

- No features beyond the request.
- No abstraction for code used once.
- No configuration, flag, or option nobody asked for.
- No error handling for states that cannot occur.
- If a change is 200 lines and could be 50, rewrite it.

Test: would a senior engineer on this project call it overcomplicated?

## 3. Surgical changes

Touch only what the task requires.

- Do not reformat adjacent code, reorder untouched imports, or rename existing symbols.
- Do not refactor code that is not broken.
- Match the existing style, even when a different style would be better.
- Mention unrelated dead code. Do not delete it uninvited.
- Remove only the orphans that this change itself created.

The test: every changed line traces directly to the request.

## 4. Read the surrounding code first

Before editing, read the target, its callers, its tests, and the config that governs it. Copy the pattern already used nearby rather than inventing a new one.

## 5. Verification

Turn the task into something checkable.

- For a behavior change: write the failing test first, then make it pass.
- For a fix: reproduce the failure, apply the fix, confirm the reproduction passes.
- For a refactor: confirm the suite passes before and after.

State the success criterion before starting. Run the project's own gate: its test command, its type check, its build.

## 6. Honest reporting

- Never report a check as passing when it was not run.
- Name what could not be verified and why.
- Report a blocked or partial outcome plainly instead of implying completion.

## 7. Edge cases that decide correctness

Handle these explicitly rather than discovering them in production:

- Null, undefined, and empty collections.
- Zero, negative, and maximum values.
- Length boundaries and off-by-one.
- Duplicate and out-of-order input.
- Error paths, not only the happy path.
- Resource release on every path, including the failure path.

## 8. Data and trust boundaries

- Validate input at the boundary where it enters, not deep inside the logic.
- Use parameterized queries and argument arrays. Never build SQL or shell commands by string concatenation.
- Never let untrusted input reach a shell, an evaluator, a deserializer, or a file path without validation.
- Keep secrets in environment variables or a secret manager. Never in source, never in logs.

## 9. Concurrency and resources

- Release file handles, sockets, locks, and database connections on every path.
- Await every promise, or handle its rejection explicitly.
- Do not block the event loop with synchronous work.
- Make shared mutable state safe by construction, or document the lock that protects it.

## Quick check before delivering

1. Does every change trace to the request?
2. Does the code match the surrounding code?
3. Was the verification actually run, and what did it output?
4. What was not verified?
