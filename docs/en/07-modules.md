# 7. Modules

A module is another Zepa file whose functions your main file can use. This
lesson splits a program into a helper file, `util.zp`, and a main file that
imports it with `import "util.zp"`.

## 7.1 Syntax at a glance

A module is an ordinary Zepa file containing function definitions:

```zepa
fn shout(name):
    return upper(name)
```

Another file brings those definitions in with one line at the top:

```zepa
import "util.zp"
```

After the import, call imported functions by name, like local ones. Keep
the module beside the main file while learning, so the name alone finds it.

Caution: whether Zepa accepts an `export` prefix on shared functions is
**not confirmed**, so this lesson does not use it. If your build reports an
unknown name after importing, check the spec before guessing keywords.

## 7.2 Step by step: a two-file program

First, create `util.zp` with two small helpers. `upper(text)` returns the
text in capitals, and `starts_with(text, prefix)` answers whether the text
begins with the prefix:

```zepa
fn shout(name):
    return upper(name)

fn is_zepa(name):
    return starts_with(name, "zepa")
```

Second, create the main file. It imports the module, then uses both
helpers inside a loop over a list of names:

```zepa
import "util.zp"

let names = ["zepa", "aye", "zepa-two"]

for name in names:
    if is_zepa(name):
        say shout(name)
    else:
        say name
```

Output:

```text
ZEPA
aye
ZEPA-TWO
```

`"zepa"` and `"zepa-two"` start with `"zepa"`, so they print shouted; `"aye"`
prints unchanged. The main file never mentions `upper` or `starts_with` —
those details live in the module.

## 7.3 What belongs in a module

Good modules group related helpers:

- Text helpers together: capitalising, prefix checks, trimming names.
- Number helpers together: totals, averages, score grades.
- One topic per file, named after the topic: `util.zp`, `scores.zp`.

Keep the main file as the story — import, gather data, loop, print — and
define a repeated helper once, in one module, so a fix lands everywhere.

Modules can hold data helpers. Here `util.zp` gains a function
that builds a task map, and the main file reads fields back by key:

```zepa
fn make_task(id, title):
    return {"id": id, "title": title}
```

```zepa
import "util.zp"

let task = make_task(7, "write docs")
say task["id"]
say task["title"]
say len(task["title"])
```

Output:

```text
7
write docs
10
```

The map shape is defined in one place; if it changes, only `make_task`
and its readers need attention.

## 7.4 Testing a module on its own

Before trusting a module inside a big program, exercise it from a tiny main
file with `assert(condition, "message")`, which stops with the message if
the condition is false:

```zepa
import "util.zp"

assert(shout("zepa") == "ZEPA", "shout makes capitals")
assert(is_zepa("zepa-two"), "prefix check finds zepa")
assert(not is_zepa("aye"), "prefix check rejects aye")
say "all checks passed"
```

Output:

```text
all checks passed
```

A failing check names the broken helper. Lesson 10 builds on this.

## 7.5 Common mistakes

- **Forgetting the quotes:** write `import "util.zp"`, not `import util`.
  The module is named by a text path.
- **Wrong file name or place:** `import "utils.zp"` will not find
  `util.zp`. Match the spelling exactly and keep files together while
  learning.
- **Importing after use:** put imports at the top, before the code that
  calls the imported functions, so readers see dependencies first.
- **Guessing an `export` prefix:** unconfirmed syntax is a syntax error
  waiting to happen. Use plain `fn` definitions as shown, and check the
  spec if your version behaves differently.
- **One giant module:** a file that does text, numbers, and files helps
  nobody. Split by topic.

## 7.6 Exercise

Create `scores.zp` with a function `grade(score)` that returns `"great"`
for 80 or more, `"pass"` for 50 or more, and `"try again"` otherwise (nest
`if` inside `else`, as in lesson 6). In the main file, import it and print
the grade for each score in `[90, 55, 30]`. Expected output:

```text
great
pass
try again
```

Add one `assert` per boundary: 80, 50, 49.

## 7.7 Summary

- A module is a Zepa file of `fn` definitions; `import "util.zp"` brings
  them into another file.
- Call imported functions by name, like local ones; keep the import at the
  top and the file name exact.
- Group helpers by topic, one topic per file; the main file tells the
  story.
- Test helpers with `assert(condition, "message")` before trusting them.
- An `export` prefix is unconfirmed — do not invent it.

[← Previous: 6. Control Flow](06-control.md) · [Next: 8. Classes →](08-classes.md)

> **Honesty note:** Zepa v2.11.19 is B4 certified within its
> acceptance-contract scope; the parser, type inference (including some
> imported-module cases), and typed IR are still partial, and the shipped
> CLI is the Rust reference (`self_hosted=false`). If an import shape here
> is rejected, annotate boundaries and check the spec for your version.
