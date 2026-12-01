---
name: explain
description: Explain how part of the codebase works
argument-hint: [file, symbol, or question]
allowed-tools: Read, Grep, Glob, Bash, TodoWrite
---
Explain how part of the codebase works.

Target: $ARGUMENTS

Follow these steps:

1. Identify the subject. If the target is ambiguous, locate the likely candidates first and name them.
2. Read the implementation, its callers, and its tests. A single file without its callers gives a misleading answer.
3. Trace the flow: entry point, data transformations, exit point.
4. Note the non-obvious parts: invariants, side effects, error paths, assumptions the code relies on.

Report:
- What the code does, in two or three sentences.
- The flow, from input to output, with `file:line` references.
- Contracts and invariants a caller depends on.
- Edge cases and failure behavior.
- Anything you could not determine from the code.

Do not modify any file.
