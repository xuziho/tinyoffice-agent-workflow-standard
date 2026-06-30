# Development Workflow

This page defines the full multi-agent development workflow.

## Product Manual First

`docs/` is the product manual and shared product memory. If product intent changes, update the relevant Markdown page. Do not treat chat history or deleted legacy plans as current product truth.

## Work Binding

Formal development that changes code, tests, database behavior, runtime behavior, permissions, deployment, or architecture must bind to a GitHub Issue before implementation.

Small docs-only clarifications can stay in the main checkout when they do not alter code, scripts, dependencies, deployment, runtime behavior, or broad workflow policy.

Migrations, deletions, and contract changes are hard cuts by default. Do not retain hidden fallback, compatibility aliases, dual product paths, deprecated fields, default-company guesses, or old adapter surfaces unless the user explicitly accepts a time-boxed exception with an Issue, owner, visible label, and deletion criteria.

## Task Tiers

Before mutating project state, classify the work and state the classification to the user.

| Tier | Use For | Default Path |
| --- | --- | --- |
| `lightweight` | Read-only investigation, current-state checks, docs-only wording, comments, or other non-behavioral cleanup. | Answer or edit directly when no formal development state changes are needed. |
| `standard` | Ordinary code, UI behavior, API, tests, or docs+code changes. | Outsource by default. |
| `heavy` | Database, runtime, auth, permissions, identity, messaging foundation, deployment, architecture, deletion, or retirement work. | Discuss the product/technical tradeoff when needed, then outsource or follow through. |

If multiple tiers match, use the lowest valid tier by default so routine work stays fast. Do not down-tier durable database changes, auth/permissions/identity, deployment, deletion/retirement, or broad architecture decisions. If uncertain, choose `standard` and do not silently choose direct execution.

## Execution Modes

| Mode | When To Use | Current Thread | Executor Thread |
| --- | --- | --- | --- |
| `outsource` | Default for mutating development work. | Binds the issue, dispatches a worktree executor, verifies the routing contract, then stops following execution until later acceptance/cleanup is requested. | Implements, verifies, opens or updates PR, runs merge gate, and merges when allowed. |
| `follow-through` | Use when the user asks to follow the task through, or when a goal is active. | Dispatches the executor and follows at low frequency through completion, acceptance, main smoke when required, and cleanup. | Same as outsource. |
| `direct` | Use only when the user explicitly asks the current thread to do the work. | Becomes the executor after issue binding, task branch checkout, Git probe, and dependency probe. Returns to clean updated `main` after merge/acceptance when safe. | None. |

`outsource` means the parent stops following the execution process after verified dispatch; it does not mean the executor stops before merge. The executor should continue through PR, merge gate, and merge when the gate allows it. Parent/main remains responsible for final acceptance, required main smoke, and cleanup.

## Coordinator And Executor Boundary

Default role is Coordinator and default execution mode is `outsource`. For delegated implementation, the Coordinator dispatches through the execution registry and a managed worktree thread.

When the user explicitly asks the current thread to execute directly, the current thread may implement directly after binding to an Issue, leaving `main`, and passing executor-style probes.

Parent acceptance must include content review:

- read docs changes
- inspect code diffs
- verify UI/runtime evidence when relevant
- run appropriate checks
- clean up stale local state

After direct execution is merged and accepted, return the current checkout to `main` and pull fast-forward when the worktree is clean. If the checkout cannot safely return to `main`, report the exact blocker instead of leaving the state implicit.

## Verification

Default checks:

```powershell
npm run check
npm test
npm run docs:build
```

Use product smoke checks when the question is whether the current local product path works against real runtime data.

