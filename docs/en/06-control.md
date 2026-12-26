# 6. Control Flow

Control flow is how a program *decides* and *repeats*: run a block only if
a condition holds, once per item, or until something changes. This lesson
covers `if` / `else`, `and`, `or`, `not`, `for`, `while`, `break`, and
`continue`.

## 6.1 Syntax at a glance

Every block header ends with `:`; the body is indented under it.

```zepa
if condition:
    say "yes"
else:
    say "no"

for item in list_or_range:
    say item

while condition:
    say "again"
```

A condition is `true` or `false`, usually a comparison such as
`score >= 50` or `name == "zepa"`. Combine conditions with `and` (both
hold), `or` (at least one holds), and `not` (flip the value).

## 6.2 Choosing with if / else

Store a score, test it, print one of two messages. Change `score` and run
again to see the other branch.

```zepa
let score = 72

if score >= 50:
    say "pass"
else:
    say "try again"
```

Output:

```text
pass
```

For three or more outcomes, nest an `if` inside the `else` block. Indent
the inner block one more level:

```zepa
let score = 72

if score >= 80:
    say "great"
else:
    if score >= 50:
        say "pass"
    else:
        say "try again"
```

Output:

```text
pass
```

The first true condition wins; the rest are skipped. `elif` chains work on master (v2.13.0, not yet released); in released v2.12.0 use this nested form.

Logic words test two things at once:

```zepa
let age = 20
let has_ticket = true

if age >= 18 and has_ticket:
    say "enter"
else:
    say "wait"

if not has_ticket:
    say "buy a ticket first"
```

Output:

```text
enter
```

The second `if` prints nothing, because `not has_ticket` is `false`.

## 6.3 Repeating with for

`for x in range(n):` repeats with `x` counting `0, 1, 2, ...` up to but not
including `n`. This example adds the numbers 0 to 4:

```zepa
let total = 0

for i in range(5):
    total = total + i

say total
```

Output:

```text
10
```

`total` becomes 0, 1, 3, 6, then 10. Write the update out as
`total = total + i`; do not assume a `+=` shorthand.

`for` also walks a list, item by item:

```zepa
let names = ["aye", "bo", "chit"]

for name in names:
    say upper(name)
```

Output:

```text
AYE
BO
CHIT
```

## 6.4 Repeating with while, break, and continue

Use `while` when the repeat count is not known in advance. The condition
is checked before every repeat, so something inside must eventually make
it false:

```zepa
let count = 3

while count > 0:
    say count
    count = count - 1

say "go"
```

Output:

```text
3
2
1
go
```

Inside any loop, `continue` skips to the next repeat, and `break` leaves
the loop immediately. This searches a list and stops at the first match:

```zepa
let scores = [40, 55, 90, 61]

for score in scores:
    if score < 50:
        continue
    say score
    if score >= 90:
        break
```

Output:

```text
55
90
```

40 is skipped, 55 and 90 print, then `break` ends the loop before 61.

## 6.5 Common mistakes

- **Missing colon:** `if score >= 50` without `:` is a syntax error. Every
  `if`, `else`, `for`, and `while` header ends with `:`.
- **Wrong indentation:** a line flush with `if` is outside the block and
  always runs.
- **`=` instead of `==`:** `=` stores a value; `==` compares. Write
  `if name == "zepa":`, never `if name = "zepa":`.
- **Infinite `while`:** if nothing inside changes the condition, the loop
  never ends. Check that each repeat moves toward making it false.
- **Invented keywords:** no `match` or string interpolation in confirmed
  syntax. `elif` is master/v2.13.0 only; nest `if` on v2.12.0.

## 6.6 Exercise

Write a program that prints the numbers 1 to 10, but prints `"skip"` instead
of any number below 3, and stops after printing 7. Use `for`, `continue`,
and `break`. Expected output:

```text
skip
skip
3
4
5
6
7
```

Hint: loop over `range(10)` and add 1.

## 6.7 Summary

- `if condition:` / `else:` choose a block; nest `if` inside `else` for a
  ladder of outcomes.
- `and`, `or`, `not` combine conditions; `==` compares, `=` stores.
- `for x in range(n):` counts from 0; `for item in list:` walks items.
- `while condition:` repeats until the condition turns false — make sure
  something inside changes it.
- `continue` skips one repeat; `break` leaves the loop at once.

[← Previous: 5. Types](05-types.md) · [Next: 7. Modules →](07-modules.md)

> **Honesty note:** Zepa v2.12.0 is B4 certified within its
> acceptance-contract scope; the parser, type inference, and typed IR are
> still partial, and the shipped CLI is the Rust reference
> (`self_hosted=false`). `elif` landed on master for v2.13.0
> (unreleased); other syntax not shown here is unconfirmed.
