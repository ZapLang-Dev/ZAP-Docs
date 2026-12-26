# 9. Errors

Files go missing and input makes no sense. Good programs decide in advance
what happens then. This lesson covers `raise`, `try` / `except`, `assert`,
and reading and writing JSON data safely.

## 9.1 Syntax at a glance

```zepa
try:
    risky_work()
except err:
    say err
```

- Code in the `try:` block runs normally.
- If an error is raised inside it, execution jumps to `except err:` and
  `err` holds the error, here a message you can print with `say err`.
- If nothing goes wrong, the `except` block is skipped entirely.

Raise an error with a message:

```zepa
raise "age must not be negative"
```

An uncaught `raise` stops the program; `try` gives the caller a chance to
react instead.

## 9.2 Step by step: validate, raise, catch

A function that refuses nonsense input:

```zepa
fn check_age(age):
    if age < 0:
        raise "age must not be negative"
    return age
```

Call it inside `try`, good value first, then bad:

```zepa
try:
    say check_age(20)
    say check_age(-1)
    say "never reached"
except err:
    say "caught an error"
    say err

say "program continues"
```

Output:

```text
20
caught an error
age must not be negative
program continues
```

`check_age(20)` prints 20. `check_age(-1)` raises, so the rest of the
`try` block is skipped and control jumps to `except`, where `err` carries
the message. Afterwards the program continues: catching is recovery, not
just reporting. (If your build adds wording around the printed error,
check the exact format once on your version.)

## 9.3 assert: checking your own assumptions

`assert(condition, "message")` checks facts that should always hold. If
false, the program stops with your message:

```zepa
let scores = [10, 20, 30]
assert(len(scores) == 3, "expected three scores")
assert(scores[0] == 10, "first score is 10")
say "checks passed"
```

Output:

```text
checks passed
```

Use `assert` for programmer mistakes and `raise` / `try` for expected
trouble like bad input or a missing file. An assert firing means *fix the
code*; a caught error means *handle the situation*.

## 9.4 Realistic example: JSON in a file

`json(value)` makes JSON text, `from_json(text)` parses it back,
`write_text(path, text)` writes a file, `read_text(path)` reads one:

```zepa
let task = {"id": 7, "title": "write docs"}
write_text("task.json", json(task))

let loaded = from_json(read_text("task.json"))
say loaded["id"]
say loaded["title"]
```

Output:

```text
7
write docs
```

The map becomes JSON text in `task.json`; reading and parsing it rebuilds
the map, indexed by key as before. Now the error-aware version:

```zepa
try:
    let text = read_text("missing.json")
    let data = from_json(text)
    say data["id"]
except err:
    say "could not load task"
    say err
```

If the file is missing, `read_text` raises and the parse never runs; if
the JSON is malformed, `from_json` raises into the same `except`. One
`try` around the whole load, one place deciding what failure means.

Check the shape after loading, before trusting keys from outside data:

```zepa
let task = {"id": 7, "title": "write docs"}
assert(task["id"] == 7, "task id round-trips")
say upper(task["title"])
```

Output:

```text
WRITE DOCS
```

## 9.5 Common mistakes

- **Raising without catching:** uncaught `raise` stops the program. Raise
  where detected; catch where you can react.
- **Swallowing errors:** an empty `except` hides bugs. At least `say err`.
- **Using `assert` for user input:** asserts are for your own assumptions.
  Bad input deserves `raise` plus a handler that explains and recovers.
- **Indexing blindly:** `loaded["id"]` assumes the key exists. Check the
  shape of outside data, or wrap access in `try`.
- **Inventing error types:** this lesson's confirmed surface is
  `raise "message"` and `except err:`. Do not assume named exception
  classes or multiple `except` clauses until the spec confirms them.

## 9.6 Exercise

Write `load_title(path)` that reads a file, parses it with `from_json`,
and returns the `"title"` field. Call it inside `try` for `"task.json"`
(created in 9.4) and print the title; then call it for `"nope.json"` and
print `"no title"` from the `except` block instead of crashing. Expected
output, assuming `task.json` holds the task from 9.4:

```text
write docs
no title
```

Assert the title equals `"write docs"` before printing.

## 9.7 Summary

- `raise "message"` signals a problem; uncaught, it stops the program.
- `try:` / `except err:` catches the error, binds it to `err`, and lets
  the program recover and continue.
- `assert(condition, "message")` guards your own assumptions; firing
  means fix the code.
- `json` / `from_json`, `read_text` / `write_text` round-trip data through
  files; wrap loads in `try`, check shape before indexing.

[← Previous: 8. Classes](08-classes.md) · [Next: 10. Testing →](10-testing.md)


> **Master/v2.13.0:** `try` also catches runtime/builtin errors (for example `from_json` on bad input, division by zero) and binds the message to `err`; resource-limit errors still propagate. In released v2.12.0 only `raise` is caught.

> **Honesty note:** Zepa v2.12.0 is B4 certified within its
> acceptance-contract scope; the parser, type inference, typed IR, and
> diagnostics are still partial, and the shipped CLI is the Rust reference
> (`self_hosted=false`). Error message formatting may vary by build —
> verify once on your version before depending on exact wording.
