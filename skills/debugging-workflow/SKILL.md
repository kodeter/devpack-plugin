---
name: debugging-workflow
description: This skill should be used when something is broken and the cause is unknown, including "this test fails", "why does it crash", "debug this error", "it works locally but not in CI", and "it only happens sometimes". Also use when a fix needs to be found rather than guessed.
---
# Debugging Workflow

A repeatable path from symptom to root cause to verified fix.

## Phase 1: Reproduce

Nothing else is reliable until the failure reproduces.

- Find the exact command and exact input that triggers it.
- Capture the full error output, not a summary.
- Note what happens when it does not fail, so the difference is visible.
- For an intermittent failure, record the frequency and the conditions.

If the failure cannot be reproduced, say so. Do not proceed to fixing a symptom that was never observed.

## Phase 2: Locate

- Read the error message and the stack trace.
- Find the deepest frame in project code. Skip framework and dependency frames.
- If there is no stack trace, work from the entry point toward the failure point, checking types at each hop.
- If it used to work, check history before theorizing: `git log -n 5 -- <file>`, `git diff`.

## Phase 3: Hypothesize

- Write one hypothesis in a single sentence: cause, because of evidence.
- Design the cheapest check that would disprove it.
- Run the check before changing any code.

Rule out the cheap causes first:

| Cause | Check |
|---|---|
| Typo in a name | Grep the identifier across the repo |
| Wrong import path | Resolve the module path |
| Null or undefined | Inspect the value at the failing point |
| Stale environment variable | Print the effective configuration |
| Stale cache or build | Clear the cache, rebuild |
| Wrong working directory | Print the resolved path |
| Wrong config file | Print which config was loaded |

## Phase 4: Fix at the source

- Fix the cause in the shared code, not the symptom at the call site.
- Before changing a shared function, grep every caller and update them together.
- Keep the existing error handling and validation of the code being moved or merged.
- Do not silence the error: no empty catch, no ignored return, no blanket cast, no blanket lint suppression.

## Phase 5: Verify

- Reproduce again with the fix in place. The original reproduction must now pass.
- Trace one normal input and one edge input (null, empty, boundary) through the changed path.
- Run the project's own gate: test, type check, build.

## Phase 6: Report

- Root cause in one sentence, with file and line.
- The fix, and why it removes the cause rather than masking the symptom.
- Verification: the reproduction command before and after, with real output.
- What remains unexplained. An unexplained remainder is reported, never smoothed over.

## Stopping conditions

Stop and report when:

- The cause cannot be found after a reasonable effort. Report what was ruled out.
- The fix would require a design decision. Escalate to the design role.
- The reproduction depends on something unavailable. Name what is missing.
