---
name: review
description: Review the current changes for correctness and scope
argument-hint: [optional path or diff range]
allowed-tools: Read, Grep, Glob, Bash, TodoWrite
---
Review the current changes for correctness and scope.

Scope: $ARGUMENTS

If a path or range is given, review that. Otherwise review the working tree diff (`git diff` and `git diff --staged`), or the most recent branch diff against the base branch.

Follow these steps:

1. Read the diff, then read the surrounding code the diff touches. A diff alone hides context.
2. Trace behavior for each change: what input reaches it, what output leaves it, what state changes.
3. Check for correctness defects: wrong boundary condition, unhandled error path, off-by-one, resource not released, concurrent access, silent failure, wrong assumption about a caller.
4. Check scope: extra abstraction, unused option, speculative generality, unrelated edits.
5. Verify each candidate finding before reporting it. A finding without a concrete failure scenario is a guess.

Report findings most severe first. For each: severity, location as `file:line`, the concrete failure scenario, and the minimal fix. Then state what was checked and found clean, and what was not checked at all.

Do not rewrite the code. Do not report style preferences as findings.
