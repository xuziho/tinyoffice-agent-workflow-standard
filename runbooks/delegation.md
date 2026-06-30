# Worktree Delegation

This page is the operational runbook for creating a managed worktree execution thread.

## Roles

Parent/main thread coordinates. It may inspect workflow docs, run registry checks, create and verify the execution thread, send the task package, and later accept/clean up. It must not edit code behavior files for the delegated task.

Destination worktree thread executes. It may edit, test, commit, push, open PRs, and update evidence only after it verifies its cwd, branch, filesystem access, Git metadata write path, and dependencies.

The default role is parent/coordinator. A thread becomes destination/executor only when the formal task package explicitly says `You are the destination/executor`.

Executor threads must not create another child thread, handoff again, redispatch, or use a subagent as execution owner.

## Delegated Execution Modes

`outsource` is the default delegated mode. The coordinator dispatches the task, verifies the destination worktree thread, records `thread_ready`, and stops with a dispatched report. The executor remains responsible for implementation, verification, PR, merge gate, and merging when allowed. Parent/main later performs final acceptance, required main smoke, and cleanup when the user returns or when the task is recovered.

`follow-through` is delegated execution with parent follow-up. Use it when the parent should supervise through PR evidence, acceptance, main smoke, and cleanup.

In both modes, do not read child implementation logs as a substitute for PR diff, registry status, test output, and user-visible evidence.

## Direct Worktree Routing Contract

There is one valid creation path for new delegated execution:

1. Coordinator runs registry summary, preflight, and claim.
2. Coordinator confirms the task is bound to a GitHub Issue.
3. Coordinator creates a managed worktree thread from `main` or the current working-tree state.
4. The initial prompt is the formal executor task package.
5. A queued worktree id only means setup was queued. It is not success.
6. Coordinator waits until thread tools expose a real thread id and cwd.
7. Coordinator verifies the thread can be read and can receive follow-up messages.
8. Executor creates or switches to the assigned branch inside its own managed worktree.
9. Executor performs the Git metadata probe and dependency probe when needed.
10. Coordinator records `thread_ready`.
11. In `outsource` mode, Coordinator stops with a dispatched report.
12. In `follow-through` mode, Coordinator follows at low frequency through completion, acceptance, and cleanup.

## Formal Task Package Header

Every task package sent as the initial prompt to a worktree thread must begin with:

```text
You are the destination/executor.
Use the executor workflow Skill.
This is a direct worktree thread created by the coordinator.
Do not create another child thread.
Do not handoff again.
Do not redispatch.
Implement this task in this worktree.
```

Then include the GitHub Issue number, registry execution id, target branch, scope, docs/code entry points, verification expectations, PR/merge-gate requirements, and evidence requirements.

