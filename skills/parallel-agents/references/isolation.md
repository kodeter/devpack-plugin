# Worktree isolation, in detail

Facts verified against Claude Code 2.1.332 and the official documentation at code.claude.com/docs/en/worktrees.md and /en/sub-agents.md.

## Where the field goes

`isolation` is a subagent frontmatter field. It is also a parameter of the Agent tool, where it overrides the frontmatter value.

```markdown
---
name: implementer
description: ...
isolation: worktree
---
```

```
Agent(subagent_type: "devpack:implementer", isolation: "worktree", prompt: "...")
```

Setting it in the frontmatter makes that agent always isolated. That is a poor default for a general-purpose pack: worktree changes are not merged back, so a user who expects an edit in their working copy finds it stranded on a branch instead. Prefer setting it at dispatch time, where the choice is explicit.

## Lifecycle

1. The agent is spawned with a worktree under `.claude/worktrees/agent-<id>`, on a new branch `worktree-agent-<id>`.
2. The base ref follows `worktree.baseRef`: `"fresh"` (default) branches from the repository's default branch on the remote, `"head"` branches from the current local `HEAD`. Use `"head"` when the agents need unpushed work.
3. Bash commands inside the agent are checked against the worktree path. A command that resolves to the main checkout fails, including via a symlink, a `..` segment, or a computed path.
4. When the agent finishes, Claude Code inspects the worktree with git. A clean `git status` with no new commits may be removed immediately. Changed files, untracked files, or new commits keep it until the periodic sweep.
5. The sweep removes worktrees older than `cleanupPeriodDays`, except where the worktree still holds work, holds a submodule with changes, is linked to a live `--worktree` session, or was created outside `.claude/worktrees/`.

## Merging back

There is no automatic merge. After the agents finish:

```bash
git worktree list                       # find each worktree and branch
git log worktree-agent-<id>             # what the agent committed
git diff <base>..worktree-agent-<id>    # what actually changed
git merge worktree-agent-<id>           # or cherry-pick the commits
git worktree remove .claude/worktrees/agent-<id>
git branch -d worktree-agent-<id>
```

A locked worktree refuses removal. Unlock it first with `git worktree unlock <path>`.

## Outside a git repository

There is no worktree. The agent runs in the shared directory with no isolation, and nothing fails loudly. Two writers in a non-git project will overwrite each other. Partition the work by file, and keep each agent's file list small.

## Background sessions

`worktree.bgIsolation` in settings controls background *sessions*, not subagents dispatched with an explicit isolation.

| Setting | Effect |
|---|---|
| `"worktree"` (default) | A background session moves into its own worktree before editing files. |
| `"none"` | A background session edits the working copy in place. |

An explicit `isolation: "worktree"` on a dispatched subagent still applies under either setting.

## Existing protections

Claude Code already refuses an Edit whose target file changed since it was last read:

> File content has changed since it was last read. This commonly happens when a linter or formatter run via Bash rewrites the file. Call Read on this file to refresh, then retry the edit.

This protects against a lost update on a single file. It does not protect against two agents making different edits to the same file and one of them being lost on a whole-file `Write`, nor against two agents editing different parts of one file where the second write is based on a stale read.

When two or more write-capable agents run in the same directory, Claude Code attaches this note to the second one:

> Note: another write-capable agent is already running in this same working directory, and parallel agents sharing a checkout can overwrite each other's work. For parallel code-writing agents, dispatch each with isolation: "worktree".

It is a warning, not a block.
