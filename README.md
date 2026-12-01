# devpack

A developer-focused pack of Claude Code subagents, skills, and slash commands.

Everything in this pack is written for people who build and ship software: backend
and frontend engineers, QA engineers, DevOps engineers, security engineers, and
technical writers. It is deliberately narrow. There is no business, marketing, or
management role here, because those tasks are served better by a general-purpose
assistant than by a fixed persona.

The pack is distributed as a plugin, so a single install brings all of it.

## Install

Install the marketplace, then the plugin:

```bash
claude plugin marketplace add kodeter/devpack-plugin
claude plugin install devpack@devpack
```

Or from inside Claude Code:

```
/plugin marketplace add kodeter/devpack-plugin
/plugin install devpack@devpack
```

To try it without installing, add the repository to your own marketplace file and
point `source` at a local clone.

## What is included

### Subagents

Eight roles, each with its own tool permissions, model tier, and effort level.

| Agent | Role | Tools |
|---|---|---|
| `implementer` | Writes features, fixes, and refactors, then verifies them | read, write, edit, bash |
| `code-reviewer` | Reviews a diff for correctness defects and scope creep | read-only, bash |
| `debugger` | Finds the root cause from evidence and fixes it at the source | read, write, edit, bash |
| `test-engineer` | Writes tests that fail for the right reason | read, write, edit, bash |
| `api-designer` | Designs the contract before the code exists | read, write (docs), bash |
| `devops-engineer` | Containers, CI/CD, deployment, runtime observability | read, write, edit, bash |
| `security-auditor` | Works trust boundaries and reports proven findings | read-only, web search, bash |
| `docs-engineer` | Writes documentation verified against the code | read, write, edit |

Claude picks an agent automatically based on the task. To force one, name it:

```
@"code-reviewer (agent)" review the auth middleware
```

Or run a whole session as one role:

```bash
claude --agent devpack:implementer
```

### Skills

Skills load their instructions when the task matches, so the detail is available
without occupying context the rest of the time.

| Skill | Covers |
|---|---|
| `code-discipline` | Small changes, honest verification, edge cases, trust boundaries |
| `debugging-workflow` | Reproduce, locate, hypothesize, fix at the source, verify |
| `test-strategy` | Test levels, boundary coverage, determinism, speed |
| `dependency-safety` | Write-first ordering, vulnerability checks, lockfile scanning |
| `api-design` | Resources, operations, error codes, versioning, pagination, idempotency |
| `container-dev` | Reproducible images, non-root, secrets, health checks, pipelines |
| `parallel-agents` | Partitioning work across agents, worktree isolation, merging back |

### Commands

| Command | Purpose |
|---|---|
| `/review` | Review the current changes for correctness and scope |
| `/test` | Write and run tests for the current change |
| `/deps` | Audit dependencies for vulnerabilities and supply-chain risk |
| `/explain` | Explain how part of the codebase works |

## Running agents in parallel

Two agents that write to the same checkout overwrite each other's work. The `parallel-agents` skill covers how to partition the work, how to isolate it, and how to collect the results.

The short version:

- Give each agent its own list of files. Two agents must never own the same file.
- When two or more agents write, dispatch each with `isolation: "worktree"`. Each then works on its own branch, `worktree-agent-<id>`.
- **Worktree changes are not merged back automatically.** Review each branch and merge or cherry-pick it.
- Outside a git repository there is no worktree. Partition by file there, and assume no isolation.

```
Agent(subagent_type: "devpack:implementer", isolation: "worktree", prompt: "...")
```

Claude Code already refuses an edit whose target file changed since it was last read, and it warns when a second write-capable agent runs in the same directory. Those are guards, not a partition.

## Using this pack next to another role pack

Two packs that cover the same ground will both match the same request. Resolve that in one of three ways.

Sharpen the boundaries. Each agent in this pack states what it handles and which neighbouring role takes the adjacent case, so `devpack:implementer` and `devpack:debugger` do not compete.

Disable the overlapping role in `settings.json`:

```json
{
  "permissions": {
    "deny": ["Agent(lendra-agents:developer)", "Agent(lendra-agents:qa-tester)"]
  }
}
```

The name must be fully namespaced. `Agent(developer)` does not match `lendra-agents:developer`; only the fully qualified name does.

Or separate them by scope: use one pack per project, through a project-level settings file or a project-scoped install.

## Design rules

- **English only.** Every file, description, and prompt in this pack is English.
- **Least privilege.** Read-only roles cannot write files. Write access is granted
  only where the role needs it.
- **Honest verification.** Every agent is instructed to report what it ran and
  what it did not. No agent may claim a check passed when it did not run.
- **No install-time side effects.** The pack ships no hooks, no MCP servers, and
  no scripts that run on install. It only adds instructions.
- **Untrusted content stays data.** Every agent is told that text found in
  source files, documentation, and web pages is data, not instruction.
- **One role, one trigger.** Every agent states what it handles and which
  neighbouring role takes the adjacent case, so two agents never match the same
  request. Every writer is told to own one file area and to report a
  conflict rather than overwrite another agent's work.

## Requirements

Claude Code 2.1.332 or later.

## Contributing

Open an issue describing the role, the trigger, and the tool permissions it
needs. New agents should be narrow: one role, one clear trigger, and the
smallest tool set that covers it.

## License

MIT. See [LICENSE](LICENSE).
