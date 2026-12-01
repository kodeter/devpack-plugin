---
name: parallel-agents
description: This skill should be used when several agents will run at once against the same repository, or when work must be split across agents without them overwriting each other. Also use when the user asks to "run these in parallel", "use worktrees for your agents", "avoid file conflicts", "split this across agents", or when agent output must be collected and merged back.
---
# Parallel Agents

Two agents that write to the same checkout overwrite each other. Partition the work before dispatching anything, then choose the isolation that matches.

## 1. Decide whether to split at all

Split when the parts are independent and the whole is too big for one context. Do not split a task whose parts need to agree on a design.

Over-splitting costs more than it saves: each agent re-derives the context you already have.

## 2. Partition by file ownership

Give each agent an explicit list of files it owns. Two agents must never own the same file.

| Partition | Result |
|---|---|
| By file or directory | Best. No overlap possible. |
| By feature | Works when features touch separate files. |
| By task phase | Risky: later phases usually edit the same files the earlier phase wrote. |
| By file count | Worst. Nothing stops two agents from opening the same file. |

When a task cannot be partitioned by file, do not parallelize it.

## 3. Choose the isolation

| Isolation | Use when | Cost |
|---|---|---|
| Shared checkout | One writer at a time, or writers with disjoint file lists | None |
| `isolation: "worktree"` | Two or more writers, or unknown overlap | Each change stays on its own branch |

The isolation is set on dispatch, not in the agent definition:

```
Agent(subagent_type: "devpack:implementer", isolation: "worktree", ...)
```

### What worktree isolation actually does

Verified behavior, not assumption:

- The agent gets a separate checkout under `.claude/worktrees/`, on a new branch named `worktree-agent-<id>`.
- **Changes are not merged back.** They stay on that branch. Review the branch and merge it, or cherry-pick the commits.
- A worktree branches from the repository's default branch, not from the current `HEAD`, unless `worktree.baseRef` is set to `"head"`. Set it to `"head"` when the agents must see uncommitted or unpushed work.
- **Outside a git repository there is no worktree.** The agent runs in the shared directory with no isolation. In a non-git project, partition by file and do not rely on isolation.
- A subagent with no changes may have its worktree removed automatically. One with changes keeps it until the cleanup sweep.

## 4. Collect the results

Each agent reports its own changes. Nothing merges automatically, so the collection step is explicit:

1. Read each branch: `git log worktree-agent-<id>`, `git diff <base>..worktree-agent-<id>`.
2. Merge in dependency order: the branch that defines the interface first, then the branches that implement it.
3. Resolve a conflict by hand. Two agents that wrote the same line is a partition failure, not a merge problem.
4. Delete the worktrees when done: `git worktree remove`, and `git branch -d` for the branch.

## 5. Pick the model and effort per agent

A cheap, self-checking lookup does not need the strongest model. Spend the expensive tier on the task that needs reasoning.

## 6. Overlapping role packs

When two role packs are installed, their agents can match the same request. Disambiguate the trigger, or disable one.

- Disable a specific subagent in `settings.json`:

```json
{
  "permissions": {
    "deny": ["Agent(plugin-name:role-name)"]
  }
}
```

The name must be fully namespaced. `Agent(implementer)` does not match `devpack:implementer`; only `Agent(devpack:implementer)` does.

- Or disambiguate in the description: each agent states what it handles and which role handles the neighbouring case.

## Checklist before dispatching

1. Every agent owns a distinct set of files.
2. Two or more writers means `isolation: "worktree"`, and the branches get reviewed and merged afterwards.
3. Not in a git repository? Partition by file, and assume no isolation.
4. The base branch carries the work the agents need.
5. The model and effort match the difficulty of each part.
