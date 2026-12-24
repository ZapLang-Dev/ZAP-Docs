# 22. Safe Execution

## Step 1: Narrow grants
Grant the smallest resource: `fs.read:./data`, never `fs.read:` for everything unless you mean it. Separate read and write tools.

## Step 2: Validate before acting
Schemas catch missing/wrong fields. Handlers should still validate paths and sizes themselves.

## Step 3: Audit and replay
Read `tools.audit` (JS/Python) or `Replay()` (Go) after a run. Denied calls are signal, not noise.

## Step 4: Timeouts, retries, budgets
JS tools accept `timeoutMs` and `retry`; registries cap steps. Keep retries for idempotent tools only.

## Honest limits
Not an OS sandbox; a handler can do anything its host process can. Native `[permissions]` enforcement is pending. For untrusted Zepa code use restricted mode (`ZEPA_UNTRUSTED=1`) where documented, and run in a container/VM for real isolation.

## Exercises
1. Write a grant set for a notes agent (read-only). 2. List what a malicious handler could still do.
