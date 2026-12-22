# 16. Security

Security is not a feature you add at the end. It is a set of habits: run untrusted code with restrictions, keep
secrets out of source files, and never let user input rewrite your queries. This lesson teaches those habits for
Zepa, and separates what exists today from what is only proposed.

> **Honesty note.** Zepa v2.11.19 is B4 acceptance-contract certified, scope-limited to the tested contract. The
> shipped CLI is the Rust reference implementation (`self_hosted=false`), and the parser, type inference, and typed
> IR are partial. A security claim is only as good as its scope, so read on with that discipline.

## Goals

By the end of this lesson you will be able to:

- Explain what untrusted code is and why it needs restrictions.
- Use the existing restricted mode, `ZEPA_UNTRUSTED=1`.
- Describe the proposed `[permissions]` manifest accurately, without claiming it is enforced.
- Keep secrets out of Zepa source code.
- Apply parameterized-only thinking to database queries.

## Key Terms

| Term | Meaning |
| --- | --- |
| Untrusted code | Code you did not write or cannot vouch for |
| Restricted mode | A mode that limits what a program may do |
| `ZEPA_UNTRUSTED=1` | The switch that enables Zepa's restricted mode |
| Manifest | A file declaring what a program asks to do |
| `[permissions]` | The proposed manifest section for permissions |
| Secret | A password, token, or key that must stay private |
| Injection | Input that escapes its place and changes a command |

## Step 1: Start from the Threat

Ask one question about every program: "What happens if this code is hostile, or simply careless?" A lesson snippet
from a friend, a plugin, a generated script — each could try to read files, reach the network, or print things it
should not.

Security work is answering that question before running the code, not after. The rest of this lesson is three
practical answers: restrict untrusted runs, declare permissions honestly, and keep secrets and queries safe by
construction.

## Step 2: Restricted Mode Exists Today

Zepa has a restricted mode for untrusted code, switched on with the environment variable `ZEPA_UNTRUSTED=1`. This one
**exists**: it is part of the current implementation, not a roadmap item.

```bash
ZEPA_UNTRUSTED=1 zepa run lesson.zepa
```

Use it whenever you run code you did not write yourself: examples from the internet, student submissions, generated
snippets. The habit costs one prefix on the command and buys a much smaller blast radius if the code misbehaves.

Notice what this lesson does not claim: it does not list an exact catalogue of blocked operations, because you
should read that from the current release documentation for your version, not from a lesson that may age. The
durable rule is simpler — untrusted code runs restricted, every time, no exceptions for "it looks harmless".

## Step 3: The `[permissions]` Manifest Is Proposed

You may see a `[permissions]` section discussed for a project manifest: a place where a program declares what it
wants to do, so a runner could check those requests before granting them.

Here is the accurate status: the `[permissions]` manifest is **proposed and prepared, not yet enforced**. Writing
one does not currently restrict anything, and the absence of one does not currently grant or deny anything. Treat
it as a design being prepared, useful for planning, useless as a lock.

```toml
# Proposed shape only -- not yet enforced.
[permissions]
```

The mistake to avoid is security theatre: pointing at a manifest and feeling safe. Until enforcement exists and is
documented as enforced, your real protection for untrusted code is restricted mode, `ZEPA_UNTRUSTED=1`, from Step 2.

## Step 4: Never Embed Secrets

A secret written into source code is a secret shared with everyone who ever sees the file: teammates, backups,
screenshots, and version history, where deleting the line later does not unshare it. So the rule has no exceptions:
**never embed secrets** — no passwords, tokens, or keys — in Zepa source.

This is the wrong shape, shown only so you recognise it:

```zepa
# WRONG: a real secret must never sit in source like this.
let label = "api-key-goes-here"
say(upper(label))
```

Expected output:

```text
API-KEY-GOES-HERE
```

The output is harmless because the value is a placeholder. With a real key, that same line would leak it to every
reader. Keep secrets in the environment or a proper secret store, pass them to the program at run time, and rotate
any secret that has ever been committed or pasted into chat.

## Step 5: Injection, and the Parameterized Answer

Injection is what happens when input escapes its intended place. Lesson 15 covered the database form: SQL built by
gluing text together lets a crafted value rewrite the query. The defence is parameterized queries, where values
travel separately from the SQL text — and in Zepa's approach, parameterized only.

The same thinking applies everywhere input meets a command: keep the instruction fixed, pass the data separately,
and validate shape early. A small Zepa-side habit is checking a prefix before acting on a path:

```zepa
fn handle(path):
    if starts_with(path, "/public"):
        return "allowed area"
    else:
        return "refused"

say(handle("/public/intro"))
say(handle("/private/keys"))
```

Expected output:

```text
allowed area
refused
```

A prefix check is not a complete security system, and this lesson does not claim it is. It is one honest layer:
decide explicitly what is allowed, and refuse everything else by default, exactly as the `else` branch does.

## Step 6: A Pre-Run Checklist

Before running or sharing a Zepa program, walk this list:

1. Did I write this code? If not, run it with `ZEPA_UNTRUSTED=1` restricted mode.
2. Does the source contain any secret? Remove it, and rotate it if it was ever shared.
3. Are database queries parameterized, with no glued values?
4. Am I relying on `[permissions]`? Stop — it is proposed and prepared, not yet enforced.
5. Am I inside the proven scope? B4 certification is scope-limited, the CLI is the Rust reference
   (`self_hosted=false`), and parser, type inference, and typed IR are partial.

## Common Mistakes

- **Running strangers' code unrestricted.** `ZEPA_UNTRUSTED=1` exists; use it every time the code is not yours.
- **Trusting the manifest.** `[permissions]` is proposed and prepared, not yet enforced. It locks nothing today.
- **Embedding a secret "temporarily".** Temporary secrets in source have a way of becoming permanent and public.
- **Gluing SQL.** Parameterized only, as in Lesson 15, with Zepa-side SQL execution still not proven.
- **Over-claiming safety.** Scope-limited certification plus partial parser, type inference, and typed IR means you
  should verify, not assume.

## Exercises

1. Run a harmless program of your own twice, once normally and once with `ZEPA_UNTRUSTED=1`, and note the command
   difference.
2. Search one of your projects for anything that looks like a secret in source. Describe how you would remove and
   rotate it.
3. Extend the `handle` function with a second allowed prefix, keeping the refuse-by-default `else`. Trace three
   paths.
4. Explain to a friend why a `[permissions]` section, today, is documentation of intent rather than protection.

## Summary

Zepa's restricted mode, `ZEPA_UNTRUSTED=1`, exists today and is your tool for untrusted code. The `[permissions]`
manifest is proposed and prepared but not yet enforced, so never lean on it. Never embed secrets in source, keep
queries parameterized only, refuse by default, and remember the scope: v2.11.19, B4 scope-limited, Rust reference
CLI (`self_hosted=false`).

Next lesson: [17. Frequently Asked Questions](17-faq.md)
