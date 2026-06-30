# Agent Development Workflow Standard

This repository archives the heavier multi-agent development workflow that was formerly used by TinyOffice.

It is intended for projects that need explicit coordination between a parent planning thread and isolated executor worktree threads. It is no longer the active TinyOffice development workflow.

## When This Standard Fits

Use this workflow when a project needs one or more of these properties:

- multiple agent tasks running in parallel
- strict isolation between planning, implementation, review, and acceptance
- local worktree routing guarantees before code is edited
- a recoverable execution queue for long-running or interrupted agent work
- explicit Issue, PR, merge-gate, main-smoke, and cleanup lifecycle tracking

For smaller single-developer or high-iteration projects, this workflow can be too heavy. Prefer a direct branch-based workflow unless the coordination overhead is justified.

## Core Roles

### Parent / Coordinator

The parent thread owns task classification, issue binding, registry claim, destination worktree creation, executor task-package delivery, routing verification, later acceptance, and cleanup.

The coordinator does not implement delegated code tasks.

### Destination / Executor

The executor thread owns implementation inside its assigned worktree. It creates or switches to the task branch, verifies Git/dependency state, edits files, runs checks, opens or updates a PR, records evidence, and completes the merge gate when allowed.

The executor must not create another child thread, hand off again, or redispatch.

## Workflow Summary

1. Confirm the work is mutating development work.
2. Classify task type, task tier, and execution mode.
3. Bind formal development to a GitHub Issue.
4. Run registry summary and preflight with narrow scopes.
5. Claim the execution and record the returned execution id.
6. Create a managed worktree execution thread from `main`.
7. Send a formal executor task package as the initial prompt.
8. Wait for a real thread id and managed worktree cwd.
9. Verify destination branch, filesystem access, Git metadata, and dependencies.
10. Mark the registry `thread_ready`.
11. In outsource mode, stop with a dispatch report.
12. In follow-through mode, supervise through PR, acceptance, smoke, and cleanup.

## Task Tiers

| Tier | Use For | Default Path |
| --- | --- | --- |
| `lightweight` | Read-only investigation, current-state checks, docs-only wording, comments, non-behavioral cleanup. | Answer or edit directly when no formal development state changes are needed. |
| `standard` | Ordinary code, UI behavior, API, tests, or docs+code changes. | Delegate by default. |
| `heavy` | Database, runtime, auth, permissions, identity, messaging foundation, deployment, architecture, deletion, or retirement work. | Discuss tradeoffs, then delegate or follow through. |

## Execution Modes

| Mode | When To Use | Coordinator | Executor |
| --- | --- | --- | --- |
| `outsource` | Default for mutating development work. | Binds the issue, claims registry work, dispatches a worktree executor, verifies routing, and stops after dispatch. | Implements, verifies, opens or updates PR, runs merge gate, and merges when allowed. |
| `follow-through` | Use when parent supervision through completion is required. | Dispatches, then follows at low frequency through acceptance and cleanup. | Same as outsource. |
| `direct` | Use only when explicitly chosen for the current thread. | Becomes the executor after issue binding, branch checkout, Git probe, and dependency probe. | None. |

## Formal Executor Task Header

Every delegated executor prompt begins with:

```text
You are the destination/executor.
Use the executor workflow Skill.
This is a direct worktree thread created by the coordinator.
Do not create another child thread.
Do not handoff again.
Do not redispatch.
Implement this task in this worktree.
```

Then include the GitHub Issue number, execution id, target branch, scope, entry points, verification expectations, PR requirements, merge-gate requirements, and evidence requirements.

## Files

- `development-workflow.md`: the full development standard.
- `runbooks/delegation.md`: operational worktree dispatch contract.
- `runbooks/execution-registry.md`: registry command model and status lifecycle.

