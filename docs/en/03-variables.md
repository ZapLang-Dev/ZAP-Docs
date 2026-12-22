# 3. Variables and Values

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI is
> the Rust reference (`self_hosted=false`); parser/type/typed IR partial.

Programs compute with *values* and remember them under *names*. This chapter
covers binding with `let`, reassignment, the core value kinds, lists and
maps, and the scope rules that decide where a name is visible.

## 3.1 Binding a name with `let`

```zepa
let name = "Zepa"
let count = 1
say name
say count
```

Output:

```text
Zepa
1
```

`let name = value` evaluates the right-hand side and binds it to `name`.
From then on, `name` stands for that value wherever it appears.

Naming rules of thumb:

- Use lowercase words with underscores: `lessons_done`, `total_price`.
- Names are case-sensitive: `count` and `Count` are different names.
- Pick names that say what the value *means*, not its kind: `price` beats
  `number1`.

## 3.2 Reassignment

A bound name can be given a new value with plain `=`:

```zepa
let count = 1
count = count + 1
count = count + 1
say count
```

Output:

```text
3
```

Read `count = count + 1` as: compute `count + 1` using the *old* value, then
store the result back under `count`. It is an update, not an equation.

You cannot reassign a name that was never bound, and you cannot use a name
before its `let`. Both are errors, caught before or at run time with a
location — Zepa never silently creates a variable for you.

## 3.3 The core value kinds

```zepa
let whole = 42              # number (integer-valued)
let price = 9.5             # number (fractional)
let title = "Zepa"           # text
let ready = true            # bool: true or false
let nothing = none          # none: the absence of a value
let scores = [10, 20, 30]   # list
let user = {"name": "Aye", "age": 30}   # map
```

- **number** — arithmetic with `+ - * / %` and comparisons `< <= > >= == !=`.
  Division and remainder follow the runtime's numeric semantics; when exact
  fractional formatting matters, test it — do not assume another language's
  printing rules.
- **text** — double-quoted. Join with `+`. Useful builtins: `len(text)`,
  `starts_with(text, prefix)`, `ends_with(text, suffix)`,
  `substring(text, start, length)`, `upper(text)`.
- **bool** — `true` / `false`, combined with `and`, `or`, `not`.
- **none** — a real value meaning "nothing here". Compare with `== none`.
- **list** — ordered, index from `0`: `scores[0]` is `10`, `len(scores)` is `3`.
- **map** — key/value pairs; read with the key: `user["name"]` is `"Aye"`.

```zepa
let title = "Zepa"
say len(title)
say starts_with(title, "Z")
say upper(title)

let scores = [10, 20, 30]
say scores[0] + scores[2]
say len(scores)
```

Output:

```text
3
true
ZEPA
40
3
```

## 3.4 Working with lists

Lists grow by concatenation — build a new list rather than mutating in place
when you want the old one preserved:

```zepa
let tasks = []
tasks = tasks + ["learn zepa"]
tasks = tasks + ["build a sample"]
say len(tasks)
say tasks[1]
```

Output:

```text
2
build a sample
```

Indexing past the end is an error, not `none`:

```zepa
let xs = [1, 2]
say xs[5]    # error: index out of range
```

Guard with `len` when the size is not known in advance:

```zepa
let xs = [1, 2]
let i = 5
if i < len(xs):
    say xs[i]
else:
    say "no such item"
```

Nested lists work as you would expect: `grid[1][0]` reads row 1, column 0 of
a list of lists.

## 3.5 Working with maps

```zepa
let user = {"name": "Aye", "age": 30}
say user["name"]
say user["age"] + 1
say json(user)
```

Output:

```text
Aye
31
{"age": 30, "name": "Aye"}
```

- `json(value)` renders a value as compact JSON text with **sorted keys** —
  deterministic output you can diff, store, or send.
- Reading a missing key is an error. If a key may be absent, design the data
  so the key is always present (with `none` when empty), instead of probing.
- Maps are how Zepa represents records and JSON objects; a list of maps is
  the usual shape for tabular data:

```zepa
let tasks = [
    {"id": 1, "title": "learn zepa", "done": true},
    {"id": 2, "title": "build a sample", "done": false}
]
say tasks[0]["title"]
say tasks[1]["done"]
```

## 3.6 Scope: where a name lives

A name bound inside a block or function is local to it:

```zepa
let total = 10
if total > 5:
    let label = "big"
    say label
say total
# say label    # error: label is not visible out here
```

Top-level names are visible to later top-level code. Function parameters and
locals are covered in the next chapter; the rule is the same — inner code can
read outer names, outer code cannot see inner names. When in doubt, bind the
value in the smallest scope that needs it.

## 3.7 A worked example: score summary

```zepa
let scores = [10, 20, 30, 40]
let total = 0
for score in scores:
    total = total + score
let summary = {"count": len(scores), "total": total}
say json(summary)
```

Output:

```text
{"count": 4, "total": 100}
```

Step by step: start `total` at `0`; the `for` loop visits each element and
adds it; finally build a map and print it as JSON. This accumulate-in-a-loop
pattern appears in almost every real program.

## 3.8 Pitfalls

- **Using before binding:** `say x` before `let x = ...` is an error.
- **Confusing `=` and `==`:** `=` assigns; `==` compares. `if count = 3:`
  is not a comparison.
- **Index from 1:** the first element is `xs[0]`, the last is
  `xs[len(xs) - 1]`.
- **Missing map key:** reading `user["email"]` when the key is absent errors;
  it does not return `none`.
- **Text + number:** `"total: " + 100` is a type error. Print separately or
  build a map and use `json`.

## 3.9 Exercises

1. Bind `width = 6` and `height = 7`; print the area and the perimeter.
2. Make a list of three prices; print the first, the last, and `len`.
3. Make a map for a book (`title`, `author`, `year`); print it with `json`.
   Predict the key order before running.
4. Sum `[5, 15, 25]` with a `for` loop and an accumulator, like section 3.7.
5. Trigger each pitfall in 3.8 once, read the diagnostic, and fix it.

## 3.10 Summary

- `let` binds; `=` reassigns an existing name; names must exist before use.
- Core kinds: number, text, bool, none, list, map.
- Lists index from 0; out-of-range and missing-key reads are errors.
- `json(value)` gives deterministic, sorted-key output.
- Inner scopes see outer names, not the reverse.

Next: [4. Functions](04-functions.md).
