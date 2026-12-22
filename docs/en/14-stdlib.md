# 14. The Standard Library

A language is only as useful as the ready-made tools it gives you. In Zepa, those tools live in the standard library, often shortened to
"stdlib": built-in functions you can call without writing them yourself. This lesson explains what the stdlib is, how to read its catalog
honestly, and how to use a few well-known entries well.

> **Honesty note.** Zepa v2.11.19 is B4 acceptance-contract certified, and that certification is scope-limited: it covers the acceptance
> contract that was tested, not every feature a reader might imagine. The shipped CLI is still the Rust reference implementation, with
> `self_hosted=false`. The parser, type inference, and typed IR are partial. Read every claim in this lesson inside those limits.

## Goals

By the end of this lesson you will be able to:

- Explain what a standard library is and why it exists.
- Read a stdlib catalog entry without over-trusting it.
- Use `len()`, `upper()`, `starts_with()`, and `json()` in small programs and predict their output by hand.
- Explain the current catalog count discrepancy in plain words.
- Know which catalog entries are still pending an owner decision.

## Key Terms

| Term | Meaning |
| --- | --- |
| Standard library | Built-in functions shipped with the language |
| Builtin | A function provided by the implementation itself |
| Catalog | The list that records each stdlib entry |
| Docs index | The documentation's own list of entries |
| Pending entry | Documented or discussed, not yet finally decided |
| Scope-limited | Certified only for the tested contract, no wider |

## Step 1: Why a Standard Library Exists

Without a stdlib, every program would re-implement counting, text checks, and data formatting from scratch. That is slow and error-prone. A
stdlib solves the common cases once, tests them once, and lets every program reuse the same behaviour.

Think of it like a toolbox that arrives with the language. You still decide what to build, but you do not forge your own hammer every
morning. The trade-off is trust: you must know what is really in the toolbox, and what is only written on the lid.

## Step 2: Reading the Catalog Honestly

Here is a fact you should know before trusting any count. The stdlib catalog currently records **68** entries, while the docs index lists
**71**. Those numbers do not match, and this lesson will not pretend they do.

The difference is connected to three entries — `upper`, `get`, and `exists` — whose catalog entries are **pending an owner decision**. Until
that decision is made, treat those three as "documented, not yet finally catalogued". If a page elsewhere gives you a single confident
total, ask which list it counted.

This is also why the examples below use only a small, known set of syntax and functions: `fn`, `let`, `say`, `return`, `if` / `else`, `for`
over a list, lists, maps, `json()`, `upper()`, `len()`, and `starts_with()`. Nothing fancier is promised here.

## Step 3: Counting with `len()`

`len()` answers "how many?" for a list. Trace this by hand: the list has three items, so `len()` returns `3`.

```zepa
let tools = ["hammer", "saw", "level"]
say(len(tools))
```

Expected output:

```text
3
```

Now use the result inside a function. The function receives a list, returns its length, and the caller prints that return value. Nothing is
printed inside the function itself.

```zepa
fn count_items(items):
    return len(items)

let names = ["Ana", "Bo", "Cy", "Di"]
say(count_items(names))
```

Expected output:

```text
4
```

## Step 4: Text Checks with `upper()` and `starts_with()`

`upper()` returns an upper-case copy of text. Note the honesty point from Step 2: `upper()` is used in documentation examples, while its
catalog entry is still pending an owner decision.

```zepa
let word = "zepa"
say(upper(word))
```

Expected output:

```text
ZEPA
```

`starts_with()` checks a prefix and is most useful inside `if`. Here the path starts with `"/users"`, so the first branch runs and the
`else` branch is skipped.

```zepa
let path = "/users/list"
if starts_with(path, "/users"):
    say("users area")
else:
    say("other area")
```

Expected output:

```text
users area
```

Change `path` to `"/admin"` in your head and trace again: the check fails, so the output becomes `other area`. Predicting both branches
before running code is the core skill here.

## Step 5: Turning Data into JSON Text with `json()`

Programs often need to hand data to another program as text. `json()` converts a Zepa value, such as a map, into JSON text.

```zepa
let user = {"name": "Ana", "role": "admin"}
say(json(user))
```

Expected output: one line of JSON text carrying the `name` and `role` fields and their values. This lesson does not promise an exact key
order or spacing, so do not write code that depends on the printed layout; depend on the data instead.

## Step 6: Combining the Pieces

A realistic stdlib habit is small functions, each doing one job, composed by the caller. The loop below visits every list item in order and
prints its upper-case form.

```zepa
fn shout_all(words):
    for word in words:
        say(upper(word))

let words = ["read", "trace", "run"]
shout_all(words)
say(len(words))
```

Expected output:

```text
READ
TRACE
RUN
3
```

## Common Mistakes

- **Quoting one catalog total as final.** The catalog says 68 and the docs index says 71; say which list you mean.
- **Assuming `get` and `exists` are settled.** Their catalog entries are pending an owner decision, like `upper`.
- **Depending on JSON layout.** Key order and spacing in printed JSON are not promised in this lesson.
- **Inventing functions.** If a function is not in the known set for this lesson, do not assume Zepa has it.
- **Forgetting scope.** B4 certification is scope-limited, the CLI is the Rust reference (`self_hosted=false`), and parser, type inference,
  and typed IR work is partial.

## Exercises

1. Write a list of five course names and print its length with `len()`. Predict the output before running it.
2. Use `starts_with()` to print `lesson` for a path beginning with `"/lessons"` and `other` otherwise. Trace both cases.
3. Build a map with `title` and `level` fields, print it with `json()`, and note which parts of the output you may rely on.
4. In two sentences, explain the 68-versus-71 discrepancy to a friend, naming the three pending entries.

## Summary

The stdlib is Zepa's built-in toolbox. Its catalog records 68 entries while the docs index lists 71, with `upper`, `get`, and `exists`
pending an owner decision. You used `len()`, `upper()`, `starts_with()`, and `json()` with hand-traced output, inside the honest limits of
v2.11.19: B4 scope-limited certification, Rust reference CLI, and partial parser, type inference, and typed IR.

Next lesson: [15. HTTP, JSON, and SQLite](15-http-json-sqlite.md)
