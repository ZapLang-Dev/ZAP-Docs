# 4. Functions

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI is
> the Rust reference (`self_hosted=false`); parser/type/typed IR partial.

Functions package a computation under a name so it can be reused, tested, and
read at a glance. This chapter covers defining and calling functions,
parameters and return values, local scope, recursion, and closures.

## 4.1 Defining and calling

```zepa
fn add(a, b):
    return a + b

say add(2, 3)
say add(10, 20)
```

Output:

```text
5
30
```

- `fn name(parameters):` opens the definition; the body is indented.
- `return value` ends the call and hands `value` back to the caller.
- A call `add(2, 3)` binds `a = 2`, `b = 3`, runs the body, and the whole
  call expression *becomes* the returned value — so it can sit inside a
  bigger expression: `say add(2, 3) * 10` prints `50`.

Define functions before the top-level code that calls them; reading a file
top to bottom should meet definitions first, then the program that uses them.

## 4.2 Parameters are local names

```zepa
fn greet(name):
    let message = "Hello, " + name
    return message

let name = "outside"
say greet("Zepa")
say name
```

Output:

```text
Hello, Zepa
outside
```

Parameters and `let` bindings inside a function are local: they shadow outer
names of the same spelling and disappear when the call returns. The outer
`name` is untouched. This isolation is what makes functions safe to reuse —
a function should depend on its parameters, not on whatever globals happen
to exist.

## 4.3 Returning values, and returning early

`return` can appear inside a branch to finish early:

```zepa
fn grade(score):
    if score >= 80:
        return "distinction"
    if score >= 50:
        return "pass"
    return "retry"

say grade(90)
say grade(60)
say grade(20)
```

Output:

```text
distinction
pass
retry
```

Guard clauses like this keep the happy path unindented and readable. Every
path through a value-returning function should return a value of the same
kind; falling off the end without `return` yields `none`, which is a common
source of "why is this empty?" bugs — check for it first.

## 4.4 Functions over collections

The accumulate pattern from chapter 3 becomes reusable:

```zepa
fn total(scores):
    let sum = 0
    for score in scores:
        sum = sum + score
    return sum

fn summary(scores):
    return {"count": len(scores), "total": total(scores)}

say json(summary([10, 20, 30, 40]))
say json(summary([]))
```

Output:

```text
{"count": 4, "total": 100}
{"count": 0, "total": 0}
```

Note the empty-list case works without special-casing: the loop body simply
never runs. Always test the empty input — it is the case authors forget.

Functions can also build new collections instead of mutating:

```zepa
fn add_task(tasks, title):
    let next_id = len(tasks) + 1
    return tasks + [{"id": next_id, "title": title, "done": false}]

let tasks = []
tasks = add_task(tasks, "learn zepa")
tasks = add_task(tasks, "build a sample")
say json(tasks)
```

Output:

```text
[{"done": false, "id": 1, "title": "learn zepa"}, {"done": false, "id": 2, "title": "build a sample"}]
```

## 4.5 Recursion

A function may call itself. Two ingredients are mandatory: a *base case* that
stops, and progress toward it on every call.

```zepa
fn fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

say fib(10)
say fib(15)
```

Output:

```text
55
610
```

And a countdown-style recursion:

```zepa
fn sum_to(n):
    if n == 0:
        return 0
    return n + sum_to(n - 1)

say sum_to(100)
```

Output:

```text
5050
```

Mutual recursion (two functions calling each other) also works:

```zepa
fn is_even(n):
    if n == 0:
        return true
    return is_odd(n - 1)

fn is_odd(n):
    if n == 0:
        return false
    return is_even(n - 1)

say is_even(10)
say is_odd(10)
```

Output:

```text
true
false
```

Deep recursion consumes stack; for very large inputs prefer a loop with an
accumulator. If a recursive function never reaches its base case, it will
fail with a depth/stack error rather than running forever silently — when
that happens, check the base case and the step first.

## 4.6 Closures: functions that remember

A function defined inside another function captures the outer locals:

```zepa
fn make_counter():
    let count = 0
    fn inc():
        count = count + 1
        return count
    return inc

let counter = make_counter()
say counter()
say counter()
say counter()
```

Output:

```text
1
2
3
```

Each `make_counter()` call creates a fresh `count`, and the returned `inc`
keeps it alive between calls. This is the closure pattern: state bundled with
the only function allowed to touch it. A second counter is independent:

```zepa
let a = make_counter()
let b = make_counter()
say a()
say a()
say b()
```

Output:

```text
1
2
1
```

## 4.7 Assertions: checking your own work

`assert(condition, message)` stops the program with the message when the
condition is false — a cheap way to pin expected behavior while developing:

```zepa
fn add(a, b):
    return a + b

assert(add(2, 3) == 5, "add must sum its arguments")
assert(add(0, 0) == 0, "add zero case")
say "all checks passed"
```

Use assertions for invariants ("this list is never empty here"), not for
user-input validation — bad input deserves a real error path (errors
chapter), not a crash.

## 4.8 Pitfalls

- **Forgetting `return`:** the call yields `none`; printing it shows the
  absence, and arithmetic on it errors. Trace which path ran.
- **Wrong argument count:** calling `add(2)` or `add(1, 2, 3)` is an error.
  The diagnostic names the function; count parameters vs arguments.
- **Shadowing confusion:** a local with the same name as an outer variable
  hides it inside the function only. Rename one of them if it confuses you.
- **Recursion without progress:** `fn f(n): return f(n)` never terminates.
  Every recursive call must move toward the base case.
- **Mutating the caller's list by surprise:** prefer returning a new list
  (`tasks + [item]`) so callers decide when to replace their value.

## 4.9 Exercises

1. Write `fn area(width, height)` and `fn perimeter(width, height)`; test
   both with assertions.
2. Write `fn count_done(tasks)` for a list of task maps like section 4.4.
   Test with an empty list.
3. Write `fn factorial(n)` recursively; check `factorial(5)` is `120`.
4. Extend `make_counter` into `make_adder(n)` returning a function that adds
   `n`. Verify two adders are independent.
5. Remove the `return` from a function, observe the failure, and explain it.

## 4.10 Summary

- `fn name(params):` + indented body; `return` hands back a value.
- Parameters and locals are private to the call; outer names are shadowed,
  not modified.
- Guard clauses and empty-input tests make functions robust.
- Recursion needs a base case plus progress; closures capture locals and
  keep state between calls.
- `assert` pins invariants during development.

Next: [5. Types](05-types.md) — letting the checker catch mistakes early.
