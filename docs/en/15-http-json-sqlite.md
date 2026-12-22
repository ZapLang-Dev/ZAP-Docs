# 15. HTTP, JSON, and SQLite

Sooner or later a program must talk to the outside world: answer a web request, exchange data as JSON, or store records in a database. This
lesson explains how Zepa approaches those three jobs today — and, just as carefully, what Zepa does **not** do yet. Knowing the boundary will
save you from building on a promise nobody made.

> **Honesty note.** Zepa v2.11.19 is B4 acceptance-contract certified, scope-limited to the tested contract. The shipped CLI is the Rust
> reference implementation (`self_hosted=false`), and the parser, type inference, and typed IR are partial. HTTP and database support below
> must be read with that in mind.

## Goals

By the end of this lesson you will be able to:

- Describe Zepa's HTTP model: a router contract plus a host adapter, with no real socket in Zepa yet.
- Route a request path to a handler using only known syntax.
- Return data as JSON text with `json()`.
- Explain parameterized SQLite queries and why they matter.
- State plainly that Zepa-side SQL execution is not proven.

## Key Terms

| Term | Meaning |
| --- | --- |
| HTTP | The request/response protocol of the web |
| Router | Code that maps a path to a handler |
| Router contract | The agreed shape between router and host |
| Host adapter | Host-side code that connects Zepa to the outside |
| Socket | A real network endpoint a program listens on |
| JSON | A text format for structured data |
| SQLite | A small database stored in a single file |
| Parameterized query | SQL with placeholders, values sent separately |

## Step 1: The Honest HTTP Picture

Many languages open a network socket, listen on a port, and answer requests directly. **Zepa does not do that yet.** There is no real socket
in Zepa today, and this lesson will not show you a fake `listen` call to pretend otherwise.

Instead, Zepa's HTTP support is a **router contract** plus a **host adapter**. Your Zepa code decides, for a given request path, what the
response should be. The host adapter — code on the host side, outside your Zepa program — is responsible for the actual network side and for
handing requests in and responses out according to the contract.

That split has a real benefit: routing logic is plain, testable Zepa code. You can trace it by hand, exactly like the examples below, without
any server running.

## Step 2: Routing by Path

A router is mostly prefix checks. `starts_with()` plus `if` / `else` is enough to build a small, honest one.

```zepa
fn route(path):
    if starts_with(path, "/users"):
        return "users handler"
    else:
        return "not found"

say(route("/users/list"))
say(route("/admin"))
```

Expected output:

```text
users handler
not found
```

Trace it: `"/users/list"` starts with `"/users"`, so the first `return` runs. `"/admin"` does not, so the `else` branch returns `"not
found"`. Order matters in bigger routers: check specific prefixes before general ones, or a general check will swallow paths meant for a
specific handler.

## Step 3: Answering with JSON

Handlers usually return structured data, not loose text. Build a map, then convert it with `json()` so the host adapter can send JSON text
as the response body.

```zepa
fn users_response():
    let body = {"area": "users", "status": "ok"}
    return json(body)

say(users_response())
```

Expected output: one line of JSON text carrying the `area` and `status` fields. As in Lesson 14, exact key order and spacing are not
promised; the data is the contract, not the layout.

A list works the same way when a handler returns several items:

```zepa
fn names_response():
    let names = ["Ana", "Bo", "Cy"]
    return json(names)

say(names_response())
say(len(["Ana", "Bo", "Cy"]))
```

Expected output: one line of JSON text holding the three names, followed by:

```text
3
```

## Step 4: Walking a List of Paths

Because routing is plain code, you can test many paths in a loop before any host adapter exists. This is the workflow the router contract is
designed for.

```zepa
fn route(path):
    if starts_with(path, "/users"):
        return "users handler"
    else:
        return "not found"

let paths = ["/users", "/admin", "/users/list"]
for path in paths:
    say(route(path))
```

Expected output:

```text
users handler
not found
users handler
```

## Step 5: SQLite, Parameterized Only

SQLite stores tables in one file, which makes it popular for small apps. The safe way to query it is with **parameterized queries**: the SQL
text contains placeholders, and the values travel separately, so a value can never rewrite the query.

```sql
SELECT name FROM users WHERE role = ?
```

The `?` is a placeholder. The value, for example `"admin"`, is supplied separately by the database layer. Contrast that with gluing values
into SQL text by hand, which is how SQL injection attacks happen: a crafted value breaks out of its quotes and changes the meaning of the
query. In Zepa's approach, queries are **parameterized only** — building SQL by string gluing is not an accepted pattern.

Now the honest limit: **Zepa-side SQL execution is not proven.** This lesson teaches the parameterized shape you should demand, not a
finished Zepa database API. Do not write production code that assumes Zepa can already run that query end to end, and do not invent function
names for it. When execution is proven and documented, it will be taught with traced examples like these.

## Step 6: Putting the Contract Together

A complete request flow, at contract level, looks like this:

1. The host adapter receives a real request on the network.
2. It hands the request path to your Zepa router.
3. Your router returns a response, often JSON text.
4. The host adapter sends that response back over the network.
5. Any database work follows the parameterized-only rule, with Zepa-side execution still to be proven.

Your responsibility is steps 2 and 3, and they are testable today with nothing but the syntax in this lesson.

## Common Mistakes

- **Expecting a socket.** There is no real socket in Zepa yet; HTTP is a router contract plus a host adapter.
- **Checking general prefixes first.** A broad check placed early hides every specific route below it.
- **Gluing SQL together.** Values belong in parameters, never pasted into SQL text. Parameterized only means only.
- **Assuming SQL already runs from Zepa.** Zepa-side SQL execution is not proven; plan around that fact.
- **Trusting JSON layout.** Depend on fields and values, not on key order or spacing in the printed text.

## Exercises

1. Extend the router with a `"/lessons"` branch placed before the `else`, and trace three paths by hand.
2. Write a handler that returns a map with `area` and `count` fields as JSON, where the count comes from `len()` of a list.
3. Rewrite this unsafe idea as a parameterized query shape: "find users whose name is whatever the visitor typed."
4. In your own words, explain what the host adapter does that Zepa itself does not do yet.

## Summary

Zepa's HTTP story is a router contract plus a host adapter, with no real socket in Zepa yet. Routing is plain `starts_with()` logic, responses
are maps or lists turned into JSON text with `json()`, and SQLite work must be parameterized only — while Zepa-side SQL execution is not
proven. All of this sits inside v2.11.19's scope-limited B4 certification and Rust reference CLI (`self_hosted=false`).

Next lesson: [16. Security](16-security.md)
