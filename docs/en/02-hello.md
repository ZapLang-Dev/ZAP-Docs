# 2. Hello, Zepa

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI is
> the Rust reference (`self_hosted=false`); parser/type/typed IR partial.

In this chapter you will write, run, break, and fix your first programs, and
learn the small set of rules that govern every Zepa file: statements,
indentation, comments, and printing.

## 2.1 The smallest program

Create `main.zp`:

```zepa
say "Hello, Zepa!"
```

Run it:

```bash
zepa run main.zp
```

Output:

```text
Hello, Zepa!
```

Line by line:

- `say` is a built-in statement that prints a value and a newline.
- `"Hello, Zepa!"` is a *text* (string) literal — characters between double
  quotes.
- There is no semicolon and no `main` function wrapper. Top-level statements
  run in order, top to bottom.

## 2.2 Printing more than text

`say` accepts any value, not only text:

```zepa
say 42
say 2 + 3 * 4
say true
say [1, 2, 3]
say {"name": "Zepa", "version": "2.11.19"}
```

Output:

```text
42
14
true
[1, 2, 3]
{"name": "Zepa", "version": "2.11.19"}
```

Things to notice:

- Arithmetic follows the usual precedence: `2 + 3 * 4` is `14`, not `20`.
  Use parentheses when you want a different order: `(2 + 3) * 4` is `20`.
- A *list* is written with square brackets; a *map* (key/value pairs) with
  braces and quoted keys. You will study both in the variables chapter.
- Map keys print in sorted order, so output is deterministic — the same
  program prints the same bytes on every run and platform. That determinism
  is a design goal: it makes tests and diffs trustworthy.

## 2.3 Several statements, and comments

```zepa
# A greeting program.
# Lines starting with # are comments and are ignored.

say "Hello,"
say "Zepa!"
say 1 + 1
```

Output:

```text
Hello,
Zepa!
2
```

- One statement per line is the normal style.
- Blank lines are allowed and ignored; use them to group ideas.
- Comments explain *why*, not *what*. `# print hello` above a `say` adds
  nothing; `# greeting must match the banner text` earns its place.

## 2.4 Indentation means structure

Zepa uses indentation (like Python) to group statements. A line ending in `:`
opens a block; the following lines, indented consistently, belong to it:

```zepa
let hour = 9
if hour < 12:
    say "Good morning"
else:
    say "Good day"
```

Output:

```text
Good morning
```

Rules that will save you pain:

1. Indent with **4 spaces** per level. Do not mix tabs and spaces in one file.
2. Every line in one block uses the *same* indentation.
3. A block must contain at least one statement.
4. Dedent (return to the previous level) to close the block — there is no
   `end` keyword and no closing brace.

## 2.5 Checking without running

`zepa check` validates a project (manifest + sources) and reports problems
without executing the program:

```bash
zepa check
```

For tools and scripts there is a machine-readable form. In a project folder:

```bash
zepa check --json
```

It prints one JSON object describing success or the diagnostic (code, kind,
severity, file, line, column, message). A versioned schema (`schema_version: 1`
with a `diagnostics` array) is the direction of travel; treat the exact shape
as evolving until the CLI chapter says otherwise. Exit code `0` means OK;
non-zero means diagnostics or a usage error — scripts should test the exit
code, not parse the human text.

## 2.6 Breaking it on purpose

Learning a language means meeting its errors early, while programs are tiny.

**Missing quote:**

```zepa
say "Hello
```

The lexer cannot find the end of the text literal and reports a syntax error
with a line/column. Fix: close the quote.

**Unknown name:**

```zepa
say greeting
```

`greeting` was never bound with `let`, so this is an error, not an empty
print. Zepa does not invent values for names you did not define. Fix:

```zepa
let greeting = "Hello"
say greeting
```

**Bad indentation:**

```zepa
if true:
say "inside?"
```

The block after `:` is empty because the next line is not indented. Fix by
indenting the body 4 spaces.

When an error appears, read it in this order: *where* (file, line, column),
*what kind* (syntax, type, runtime), then the message. Most beginner errors
are one of the three above.

## 2.7 A slightly bigger hello

```zepa
let name = "Smith"
let lessons_done = 3
let lessons_total = 5

say "Hello, " + name
say lessons_done
say lessons_total - lessons_done
```

Output:

```text
Hello, Smith
3
2
```

`+` joins two texts, and adds two numbers. Mixing them (`"done: " + 3`) is a
type error — convert explicitly or print separately. The next chapter is all
about `let`, names, and values.

## 2.8 Pitfalls

- **Printing a folder:** `zepa run .` fails; pass the file: `zepa run main.zp`.
- **Smart quotes:** word processors turn `"` into curly quotes, which Zepa
  rejects. Write code in a plain-text editor.
- **Tabs:** a file that mixes tabs and spaces may parse differently than it
  looks. Configure your editor to insert 4 spaces.
- **Expecting `print`:** the statement is `say`. There is no `print` builtin
  to fall back on.

## 2.9 Exercises

1. Print your name, your city, and `2026 - 2000` on three lines.
2. Print a list of three foods and a map with keys `"title"` and `"year"`.
   Run twice; confirm the output is byte-identical.
3. Write the `if/else` greeting with `hour = 20`. Predict the output before
   running.
4. Break the program three ways (quote, unknown name, indentation), read each
   diagnostic, and fix it.

## 2.10 Summary

- Top-level statements run in order; `say` prints any value plus newline.
- `#` comments, blank lines, and 4-space indentation structure the file.
- Lists use `[]`, maps use `{}` with quoted keys; map output is sorted.
- `zepa check` validates without running; `--json` is for tools.

Next: [3. Variables and values](03-variables.md).
