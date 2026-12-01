# Role routing

Which agent handles which task, and what to do when two role packs are installed together.

## Within this pack

| The request | The agent | The neighbouring role that would be wrong |
|---|---|---|
| Implement a feature, fix a known bug, refactor | `devpack:implementer` | — |
| Find why something is broken | `devpack:debugger` | `implementer` when the cause is already known |
| Review a diff for defects and scope | `devpack:code-reviewer` | `security-auditor` for a security audit |
| Write or repair tests | `devpack:test-engineer` | `debugger` for a product bug, not a missing test |
| Design an interface before it is built | `devpack:api-designer` | `implementer` once the contract is fixed |
| Containers, CI, deployment, runtime | `devpack:devops-engineer` | `implementer` for application logic |
| Security review and threat modelling | `devpack:security-auditor` | `code-reviewer` for general quality |
| Write or correct documentation | `devpack:docs-engineer` | `implementer` for the code the docs describe |

Each agent description states both what it handles and which neighbouring role takes the adjacent case, so the router can pick one instead of two.

## Alongside another role pack

A second pack that covers the same ground creates a real conflict: both agents match the same request, and the two descriptions compete for the router's attention. Two ways to resolve it.

### Option 1: disable the overlapping role

In `settings.json`:

```json
{
  "permissions": {
    "deny": ["Agent(lendra-agents:developer)", "Agent(lendra-agents:qa-tester)"]
  }
}
```

The name must be fully namespaced. `Agent(developer)` does not match `lendra-agents:developer`.

Verify it takes effect: spawn the denied agent and expect:

```
Agent type 'lendra-agents:developer' has been denied by permission rule 'Agent(lendra-agents:developer)'.
```

### Option 2: sharpen the descriptions

Each agent description states the boundary explicitly. This keeps both packs usable and lets the router choose. Prefer this when the two packs differ in depth rather than in kind.

### Option 3: separate them by scope

Use one pack for one kind of work in a given project, through a project-level `settings.json` deny list or a project-scoped plugin install.

## Choosing between packs that overlap

| The packs differ in | Use |
|---|---|
| Depth (one is a checklist, one is a full workflow) | The deeper one, and disable the other |
| Scope (one covers backend, one covers frontend) | Both, with sharpened descriptions |
| Tool permissions (one can write, one cannot) | Both, and prefer the read-only one for review tasks |
| Model tier (one is cheap, one is expensive) | Both, and let the router pick by task size |

## A note on naming

`Agent(...)` deny rules match the agent's `name` field as it is registered, which includes the plugin namespace. Confirm the exact identifier first: the init event of a session lists every registered agent under its fully qualified name.
