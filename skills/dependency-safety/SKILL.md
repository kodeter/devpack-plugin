---
name: dependency-safety
description: This skill should be used when adding, upgrading, or removing a dependency, or when auditing a manifest or lockfile. Also use when the user asks to "add this library", "is this package safe", "check for CVEs", "update our dependencies", or "why is this install failing". Also use before running a package install.
---
# Dependency Safety

Adding a dependency adds permanent attack surface. Treat every new package as untrusted code that will run with the project's privileges.

## Order of operations

Write first, verify second, install last.

1. Write the code and declare the dependency in the manifest.
2. Check the package against a vulnerability database.
3. Resolve the full dependency tree without executing package code.
4. Review the code that was written for injection and supply-chain risk.
5. Install from the lockfile with install scripts disabled.
6. Run the project's own checks.

Do not install or execute package code before steps 2 through 4 are complete.

## Phase 1: Prefer what already exists

Before adding anything:

1. Check the standard library. It is already reviewed, already installed, and already in the lockfile.
2. Check the existing dependencies. A second use of an installed package costs nothing.
3. Then consider a new package.

Adding a dependency for a few lines of code is the wrong trade. Write the few lines.

## Phase 2: Check the package

For every new package and version:

- Query the vulnerability database for that exact name, ecosystem, and version. An empty result means no known advisory, not that the package is safe.
- Reject any package flagged as malicious, on sight, with no exception.
- Verify the name character by character against the real package. `reqeusts`, `colourama`, and `lodashs` are all real typosquats.
- Check that the package is established: registry page, linked repository, release history, maintainer count, download volume. Be suspicious of very new packages with very few downloads.
- Read the install scripts. A `postinstall` that downloads and runs remote code is a red flag.
- Pin an exact version. Never use a floating range, `latest`, or `*`.

If a known critical or high vulnerability has no fixed version, do not use the package. Find an alternative or implement the functionality.

## Phase 3: Resolve the full tree

Direct dependencies are only part of the exposure. Transitive packages become visible only once a lockfile exists.

- Produce the lockfile without executing any package build or install script.
- Scan the entire lockfile, transitive packages included.
- Review every transitive package that declares an install script, is very new, or has very low download counts.
- If the tree cannot be resolved or scanned, say so and ask before continuing. Do not assume it is safe.

## Phase 4: Review the code

Audit the new code statically, before it runs:

- No hardcoded keys, tokens, or passwords. Secrets come from environment variables.
- No string-built SQL or shell commands. Use parameterized queries and argument arrays.
- No `eval`, `new Function`, unsafe deserialization of untrusted data, or unsafe YAML loading.
- No unescaped user input rendered into HTML.
- No path traversal: validate and normalize user-supplied paths.
- No SSRF: validate user-supplied URLs and block internal and metadata addresses.
- Server-side authorization on every privileged action. No client-side-only checks.
- Secure password hashing. Secure randomness. TLS verification left on.
- Validation at trust boundaries. Errors that do not leak stack traces or internal detail.
- No obfuscated or encoded payloads that get executed. No hidden network calls to unknown hosts. No data exfiltration. No persistence mechanisms.

Also review any Dockerfile, compose file, CI config, and build script that was changed.

## Phase 5: Install

- Install from the lockfile with install scripts disabled.
- If the install must change the lockfile, stop and report. Do not fall back to an unpinned install.
- If a package genuinely needs its install script, list it, ask, and run it isolated.
- Scan the resulting lockfile again after install.

## Phase 6: Report

- Direct and notable transitive packages with exact versions and scan results.
- Packages rejected or replaced, and the reason.
- Code review findings that were fixed.
- Anything still risky that needs a decision.

## Limits to state honestly

A vulnerability database only knows about reported issues. A clean scan lowers the risk; it does not prove a package is safe. Supply-chain review and the post-install scan are what close the gap.
