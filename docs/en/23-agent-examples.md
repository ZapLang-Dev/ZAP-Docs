# 23. Agent Examples

## Step 1: A .zp program an agent can check
```zepa
let notes = ["read", "summarize", "report"]
for note in notes:
    say(upper(note))
say(len(notes))
```
Expected: READ / SUMMARIZE / REPORT / 3. Check it with `zepa check --json` via any SDK client before running.

## Step 2: Agent loop (host side)
1. Agent proposes a tool call. 2. Registry validates schema. 3. Permission checked against grants. 4. Handler runs. 5. Audit entry written. 6. Agent reads result or denial and adapts.

## Step 3: Denial is a feature
When `write_note` returns `permission_denied`, the correct agent behaviour is to ask the user or choose a read-only path — never to retry with a wider grant it grants itself.

## Summary
You can now build a small, audited, deny-by-default agent in JS, Python, Rust, or Go, and check Zepa programs through the same SDKs. Next: read the SDK READMEs and Discussion #36 for updates.
