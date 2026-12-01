---
name: deps
description: Audit dependencies for vulnerabilities and supply-chain risk
argument-hint: [optional package name or path]
allowed-tools: Read, Grep, Glob, Bash, WebSearch, TodoWrite
---
Audit the project's dependencies for vulnerabilities and supply-chain risk.

Target: $ARGUMENTS

If a package is named, audit that package. Otherwise audit the project's manifest and lockfile.

Follow these steps:

1. Read the manifest and lockfile. List direct dependencies with their exact resolved versions.
2. For each package, check the vulnerability database for that exact name, ecosystem, and version. Report advisories, severity, and the fixed version. An empty result means no known advisory, not that the package is safe.
3. Reject on sight any package flagged as malicious.
4. Verify each name character by character against the real package, to catch typosquats.
5. Review install scripts and build hooks. Flag anything that downloads and runs remote code, or touches credentials.
6. Flag packages that are very new, have very few downloads, or are unmaintained.
7. Check for unpinned versions anywhere in the tree: a floating range, `latest`, or `*`.

Report as a table: package, version, advisory, severity, fixed version, decision. Then list what you could not check and why.

Do not install, upgrade, or remove anything. Do not run package code.
