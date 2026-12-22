# 8. Classes

A class bundles data with the functions that belong with it. Each object
made from the class carries its own data, and a method call runs the right
function with that object's data. This lesson builds a counter and a small
account.

## 8.1 Syntax at a glance

```zepa
class Counter:
    fn init(self):
        self.count = 0

    fn inc(self):
        self.count = self.count + 1
```

- `class Counter:` starts the class; its body is indented, like every
  block.
- Methods are `fn` definitions inside the class. The first parameter is
  `self` — the object the method was called on.
- `init` runs when an object is created and sets up its data, here
  `self.count = 0`.
- `self.count` means "the `count` belonging to this object".

Create an object by calling the class name, and call methods with a dot:

```zepa
let counter = Counter()
counter.inc()
say counter.count
```

## 8.2 Step by step: a counter

Here is the full program. It makes two counters to prove each object keeps
its own count:

```zepa
class Counter:
    fn init(self):
        self.count = 0

    fn inc(self):
        self.count = self.count + 1

    fn value(self):
        return self.count

let first = Counter()
let second = Counter()

first.inc()
first.inc()
first.inc()
second.inc()

say first.value()
say second.value()
```

Output:

```text
3
1
```

Creating `first` runs `init`, so its count starts at 0 and three `inc()`
calls raise it to 3; `second` has its own count, raised once. Calling
`first.value()` dispatches to `value` with `self` bound to `first` — the
object decides whose data the method sees. You never pass `self`; the dot
call supplies it.

Methods can take arguments after `self`:

```zepa
class Counter:
    fn init(self):
        self.count = 0

    fn add(self, amount):
        self.count = self.count + amount

let counter = Counter()
counter.add(5)
counter.add(2)
say counter.count
```

Output:

```text
7
```

## 8.3 Guarding data with methods

Outside code asks the object to change, and the method can refuse
nonsense. This account rejects negative deposits:

```zepa
class Account:
    fn init(self, owner):
        self.owner = owner
        self.balance = 0

    fn deposit(self, amount):
        if amount > 0:
            self.balance = self.balance + amount

let account = Account("aye")
account.deposit(100)
account.deposit(-5)
say account.owner
say account.balance
```

Output:

```text
aye
100
```

The negative deposit changed nothing — `deposit` guarded it, unlike a
bare map where any code could write a negative balance. Note `init` takes
an argument: `Account("aye")` passes `"aye"` to `init(self, owner)`.
Print text and numbers separately; `+` joins text with text, and there is
no string interpolation.

Objects work in lists and loops:

```zepa
let counters = [Counter(), Counter(), Counter()]

for counter in counters:
    counter.inc()
    counter.inc()

for counter in counters:
    say counter.value()
```

Output (with the `Counter` class from 8.2 defined above it):

```text
2
2
2
```

## 8.4 Common mistakes

- **Forgetting `self`:** a method written `fn inc():` has no object to act
  on. Every method takes `self` first, even if it only reads data.
- **Forgetting `self.`:** inside a method, `count = count + 1` does not
  touch the object's data. Write `self.count = self.count + 1`.
- **Passing `self` by hand:** call `counter.inc()`, not
  `counter.inc(counter)`. The dot supplies the object.
- **Missing parentheses:** `let c = Counter` stores the class, not an
  object. Creation is a call: `Counter()`. Likewise `counter.value`
  without `()` is the method, not its result.
- **Mixing kinds in `+`:** `"balance: " + self.balance` joins text and
  number. Print separately, or check the spec for a confirmed conversion
  before inventing one — there is no string interpolation to fall back on.

## 8.5 Exercise

Extend `Counter` with a `reset(self)` method that sets the count back to
0, and a `dec(self)` method that subtracts 1 but never lets the count go
below 0 (guard it with `if`). Then run:

```zepa
let counter = Counter()
counter.inc()
counter.inc()
counter.dec()
say counter.value()
counter.reset()
counter.dec()
say counter.value()
```

Expected output:

```text
1
0
```

Finish with `assert(counter.value() == 0, "count stays at zero")` and
confirm the program ends quietly.

## 8.6 Summary

- `class Name:` bundles data and methods; `init(self, ...)` sets up each
  new object.
- Methods take `self` first; `self.field` reads or writes the object's own
  data.
- `Name(args)` creates an object; `object.method(args)` dispatches to the
  method with that object as `self`.
- Each object keeps separate data; methods can guard changes that a bare
  map would allow.
- No string interpolation: print text and numbers as separate values.

[← Previous: 7. Modules](07-modules.md) · [Next: 9. Errors →](09-errors.md)

> **Honesty note:** Zepa v2.11.19 is B4 certified within its
> acceptance-contract scope; the parser, type inference (including some
> class cases), and typed IR are still partial, and the shipped CLI is the
> Rust reference (`self_hosted=false`). Annotate boundaries if the checker
> rejects a class shape you believe is correct.
