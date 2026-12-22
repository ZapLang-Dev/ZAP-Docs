# 5. Types

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI is
> the Rust reference (`self_hosted=false`); type inference is **partial** —
> this chapter teaches the annotated surface that is checked today and marks
> where inference is still limited.

Every value has a *kind* — number, text, bool, list, map, and so on. The
type checker uses those kinds to reject programs that would otherwise fail
at run time, *before* the program runs. This chapter shows how to annotate,
what the checker infers, how to read a type diagnostic, and where the
current limits are.

## 5.1 Why types

Compare two failures:

```zepa
let total = 10 + "5"
```

Without checking, this fails when the line executes — perhaps deep inside a
long run. With checking, `zepa check` reports it immediately, with a location,
before anything runs. Types move errors earlier, when they are cheapest.

## 5.2 Annotating variables

Write the kind after the name, separated by `:`:

```zepa
let value: number = 1 + 2
let title: text = "Zepa"
let ready: bool = true
say value
say title
say ready
```

The checker verifies the right-hand side matches the annotation. This is
rejected:

```zepa
let value: number = "two"   # type error: text is not a number
```

Annotations are documentation that cannot drift: if the code changes so the
annotation becomes false, the check fails instead of the comment lying.

## 5.3 Annotating functions

Parameters and the return kind can both be annotated; `->` introduces the
return kind:

```zepa
fn double(value: number) -> number:
    return value * 2

fn quad(value: number) -> number:
    return double(double(value))

let result: number = quad(3) + 2
say result
```

Output:

```text
14
```

With annotations in place, mistakes at call sites are caught:

```zepa
fn need_number(value: number) -> number:
    return value + 1

let answer: number = need_number("bad")   # type error at the call
```

and so are mistakes in how a result is used:

```zepa
fn double(value: number) -> number:
    return value * 2

let label: text = double(3)   # type error: number is not text
```

Annotate function boundaries first — parameters and returns are where
misunderstandings between caller and callee live. Locals inside a short
function often need no annotation.

## 5.4 Collection types

`list<T>` means a list whose elements are all `T`; `map<K, V>` means keys of
kind `K` and values of kind `V`:

```zepa
let values: list<number> = [10, 20, 30]
let second: number = values[1]

let grid: list<list<number>> = [[1, 2], [7, 8]]
let cell: number = grid[1][0]

let scores: map<text, number> = {"zepa": 42}
let score: number = scores["zepa"]

say second
say cell
say score
```

Output:

```text
20
7
42
```

Element kinds propagate through indexing, so these are rejected:

```zepa
let values: list<number> = [1, 2]
let first: text = values[0]          # type error

let scores: map<text, number> = {"zepa": 42}
let label: text = scores["zepa"]      # type error
```

A list literal with mixed kinds where a uniform kind is annotated is also an
error. If you genuinely need heterogeneous data, model it as a map (a record)
instead of a mixed list — the shape will be clearer to readers and checker
alike.

## 5.5 Option and result

Two kinds represent "maybe" and "either" explicitly:

```zepa
let maybe: option<number> = some(7)
let outcome: result<number> = ok(1)
```

- `option<T>` is either `some(value)` or the empty option. Helpers include
  `option_is_some(...)` and `option_is_none(...)`.
- `result<T>` is either `ok(value)` or an error value built with `err(...)`;
  `is_error(...)` tests which one you hold.

The annotation is checked against the constructor argument:

```zepa
let maybe: option<number> = some("zepa")   # type error: text in option<number>
```

Prefer `option`/`result` over `none`-or-value and sentinel numbers: the kind
itself tells the caller "this may be absent / may have failed", and the
checker keeps the payload kind honest.

## 5.6 Conditional expressions

An `if ... then ... else ...` expression produces a value, and both branches
must agree in kind:

```zepa
let value: number = if true then 1 else 2
say value
```

Output:

```text
1
```

If one branch were text and the other number, the annotation check would
reject it. (Statement-form `if:` blocks from chapter 2 remain the tool when
you need several statements per branch.)

## 5.7 Generics, briefly

Some functions work for any kind. The identity function is the classic
example — whatever goes in comes out, with the same kind:

```zepa
let numeric: number = identity(1)
let textual: text = identity("zepa")
```

The checker tracks the kind through the call: `identity(1)` is a number,
`identity("zepa")` is text, and assigning either to the wrong annotation is
an error. Generic *constraints* (for example "any kind that can be compared")
are still limited — see 5.9.

## 5.8 Reading a type diagnostic

Run the checker on a project:

```bash
zepa check
```

A type failure reports, in human form, the location and message; in machine
form (`zepa check --json`) the same information as JSON with a stable code
(`ZEPA-TYPE-001`), kind `TypeError`, severity, file, line, and column. Read
diagnostics in this order:

1. **Location** — which line/column. The error is usually there or on the
   line that produced the value used there.
2. **Expected vs actual** — the annotation/boundary kind vs the value's kind.
3. **Fix at the source** — correct the value or the annotation, whichever is
   wrong. Do not silence the checker by deleting annotations wholesale; that
   trades an early, located error for a late, unlocated one.

Exit codes: `0` when the check passes, non-zero when diagnostics exist.
Scripts and CI should gate on the exit code.

## 5.9 Current limits (honest boundary)

Type inference in v2.11.19 is partial and corpus-bounded:

- Annotated boundaries (variables, parameters, returns, collections,
  option/result) are checked as shown above.
- Unannotated code is checked where inference reaches, but some shapes —
  notably certain closure, class, and imported-module cases, and generic
  constraints — are not yet fully inferred or may be rejected even when a
  human can see they are correct.
- When the checker rejects something you believe is correct, first add
  annotations at the boundary; if it still rejects, you may have hit a known
  limit. Simplify the shape (extract a named function, annotate the
  collection) rather than fighting it, and check the spec chapter for the
  current status.

This is the compiler-maturity work in progress: parser, inference, typed IR,
and diagnostics parity are being generalized step by step, each behind a
conformance gate. The annotations you write today remain valid as inference
improves.

## 5.10 Pitfalls

- **Annotating everything:** noise hides signal. Annotate boundaries;
  let short-lived locals speak for themselves.
- **Deleting the annotation to "fix" an error:** the error moves to run time.
  Fix the value or admit the annotation was wrong — consciously.
- **Mixed lists:** `[1, "two"]` where `list<number>` is expected fails.
  Use a map/record for heterogeneous data.
- **Trusting `none`:** a `none`-or-value return forces every caller to
  remember to check. `option<T>` puts that duty in the kind.
- **Assuming full inference:** if an unannotated program is rejected,
  annotate before concluding the program is wrong (see 5.9).

## 5.11 Exercises

1. Annotate `fn area(width: number, height: number) -> number` and call it
   with a text argument. Read the diagnostic; fix the call.
2. Declare `let prices: list<number> = [5, 15, 25]` and a `total` function
   with annotated parameter and return. Check with `zepa check`.
3. Model a user as `map<text, text>` — then try storing an age number in it.
   What does the checker say, and how would you model age honestly?
4. Write a function returning `option<number>` that returns `some(...)` for
   a found score and the empty option otherwise. Test both paths with
   `option_is_some` / `option_is_none`.
5. Take a program from chapter 4 and add boundary annotations until
   `zepa check` passes with no diagnostics.

## 5.12 Summary

- Annotations (`let x: number`, `fn f(a: number) -> number`) are checked
  documentation; violations are `TypeError` diagnostics with locations.
- `list<T>`, `map<K, V>`, `option<T>`, `result<T>` carry element/payload
  kinds through indexing and constructors.
- Conditional expressions must agree in kind across branches.
- Inference is partial in v2.11.19: annotate boundaries, simplify shapes
  that hit limits, and gate scripts on the `zepa check` exit code.

Next: control flow in depth (chapter 6), then modules, classes, and errors.
