# 10. Testing

Testing means writing down what *should* happen, in code, so the computer
can check it after every change. In Zepa the building block is `assert`, and
the project command is `zepa test`.

## 10.1 Syntax and commands

| Form | Meaning |
|---|---|
| `assert(condition, "message")` | Continue if `condition` is true; stop with `message` if it is false |
| `zepa test` | Run the project's tests |
| `zepa check` | Check the project without running it |
| `zepa run main.zp` | Run `main.zp` directly, assertions included |

The condition is a boolean expression, usually a comparison. The message
is what you will read when the test fails — write what was expected.

## 10.2 Step by step: your first test

**Step 1 — write a small function and one assertion.**

```zepa
fn add(a, b):
    return a + b

assert(add(2, 3) == 5, "add(2, 3) must be 5")
say "add tests passed"
```

**Step 2 — run it.**

```bash
zepa run main.zp
```

Output:

```text
add tests passed
```

**Step 3 — add edge cases.** One happy-path test is weak. Test zero,
negatives, and the boundaries your function promises to handle:

```zepa
fn add(a, b):
    return a + b

assert(add(2, 3) == 5, "add(2, 3) must be 5")
assert(add(0, 0) == 0, "add(0, 0) must be 0")
assert(add(-4, 4) == 0, "add(-4, 4) must cancel to 0")
assert(add(100, 23) == 123, "add(100, 23) must be 123")
say "add tests passed"
```

**Step 4 — run the project tests** with `zepa test`, after `zepa check`
passes. Checking first separates malformed code from wrong answers.

**Step 5 — break it on purpose.** Change `return a + b` to `return a - b`
and run again: the assertion fails with your message. A test never seen
failing might test nothing. Restore the code afterwards.

## 10.3 Testing more than arithmetic

Assertions work for any boolean claim.

```zepa
fn grade(score):
    if score >= 80:
        return "distinction"
    if score >= 50:
        return "pass"
    return "retry"

assert(grade(80) == "distinction", "80 is the distinction boundary")
assert(grade(79) == "pass", "79 is just below distinction")
assert(grade(50) == "pass", "50 is the pass boundary")
assert(grade(49) == "retry", "49 is just below pass")
say "grade tests passed"
```

Notice the pattern: for every boundary, test the value *on* it and the value
*just below* it. Off-by-one errors live exactly there.

## 10.4 Common mistakes

- **Vague messages:** `assert(x == 5, "failed")` tells you nothing. Name the
  call and the expected value.
- **Testing only the happy path:** if you never test zero, empty, or negative
  inputs, those are exactly the inputs that will break in real use.
- **One giant test:** when a long block fails, you do not know which claim
  broke. Prefer several small assertions with distinct messages.
- **Asserting what the code does instead of what it should do:** copying the
  current (wrong) output into the assertion makes the test pass forever and
  proves nothing. Decide the expected answer first, by hand.
- **Deleting a failing test to go green:** a failing test is information.
  Fix the code, or fix the expectation if the expectation was wrong — and say
  which one you did.

## 10.5 Exercise / checklist

1. Write `fn area(width, height)` and assert `area(6, 7) == 42`,
   `area(0, 9) == 0`, and one case you compute by hand.
2. Write a `grade`-style function with two boundaries; test on and just
   below each boundary.
3. Break one function on purpose, observe the failure message, then restore
   it and confirm `zepa test` passes again.
4. Checklist before sharing code: `zepa check` clean, `zepa test` passing,
   every assertion message names its expectation.

## 10.6 Summary

- `assert(condition, "message")` stops the program when the claim is false.
- `zepa test` runs project tests; `zepa check` first separates malformed code
  from wrong answers.
- Test boundaries on both sides, and watch each test fail once on purpose.
- A passing test proves only the cases you wrote — choose them well.

← Previous: [9. Errors](09-errors.md) · Next: [11. Packages](11-packages.md) →

---

> **Honesty footer — Zepa v2.11.19.** B4 certified within its
> acceptance-contract scope only; parser, type checking, and typed IR are
> still partial. The shipped CLI is the Rust reference implementation
> (`self_hosted=false`), and native binary release assets are pending
> verification — build from source if an asset is unavailable. A
> `zepa check --json` schema v1 is prepared; do not treat it as a shipped,
> stable interface yet.
