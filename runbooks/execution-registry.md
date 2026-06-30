# Execution Registry

Execution Registry is the local coordination and acceptance queue for delegated agent development work. It is not the runtime database.

## Summary

Use this before dispatching or accepting delegated work:

```powershell
node --import tsx src/cli/agentco.ts execution-registry summary
```

If there is active work, pending main smoke, or blockers, report the relevant summary before dispatching new work.

## Preflight

Run preflight with narrow scopes before creating a child execution thread:

```powershell
node --import tsx src/cli/agentco.ts execution-registry preflight `
  --issue <N> `
  --branch "codex/<topic>" `
  --risk medium `
  --scope "path=<file-or-small-dir>=exclusive"
```

Scopes should match the expected PR. Prefer actual files, scripts, tests, or the smallest directory.

## Claim

After preflight, claim the execution:

```powershell
node --import tsx src/cli/agentco.ts execution-registry claim `
  --issue <N> `
  --title "<short task title>" `
  --branch "codex/<topic>" `
  --risk medium `
  --auto-merge auto `
  --scope "path=<file-or-small-dir>=exclusive"
```

Record the returned execution id in the child task package.

## Status Lifecycle

Common status values:

- `claimed`
- `thread_ready`
- `in_progress`
- `pr_open`
- `merge_blocked`
- `merged_awaiting_main_smoke`
- `accepted`
- `closed`

Use status updates as recoverable evidence for parent acceptance and cleanup.

