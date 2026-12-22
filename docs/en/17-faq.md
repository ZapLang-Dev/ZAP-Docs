# 17. Frequently Asked Questions

Every honest project collects the same questions again and again. This lesson answers the most
common Zepa questions in one place, plainly, including the uncomfortable ones. If an answer here
disappoints you, it is still better than discovering the truth after you have built on a
misunderstanding.

> **Honesty note.** Zepa v2.11.19 is B4 acceptance-contract certified, scope-limited to the
> tested contract. The shipped CLI is the Rust reference implementation (`self_hosted=false`),
> and the parser, type inference, and typed IR are partial. Most answers below are consequences
> of those three facts.

## Goals

By the end of this lesson you will be able to:

- Judge whether Zepa is production-ready, and for what.
- Know whether you need Rust to use or build Zepa.
- Understand the current state of web framework support.
- Find samples and know which platforms have native binaries.
- Explain the stdlib count and security status in one breath.

## Key Terms

| Term | Meaning |
| --- | --- |
| Production-ready | Safe to depend on for real users and data |
| Reference implementation | The implementation that defines behaviour |
| Self-hosted | A language whose tools are written in itself |
| Native binary | A ready-to-run build for one platform |
| Host adapter | Host-side code connecting Zepa to the outside |
| Scope-limited | Certified only for the tested contract |

## Is Zepa Production-Ready?

Short answer: **not as a general production platform, not yet.** Zepa v2.11.19 is B4 acceptance-
contract certified, and that certification is scope-limited: the tested acceptance contract
passed, which is a real achievement and a narrow one. It does not mean every feature is
finished or battle-tested.

The parser, type inference, and typed IR are partial. HTTP is a router contract plus a host
adapter, with no real socket in Zepa yet. Zepa-side SQL execution is not proven. A fair summary
is: excellent for learning, experimenting, and evaluating the language; risky as the sole
foundation for a business-critical system today. Decide with eyes open, and re-check each
release.

## Do I Need Rust?

To **use** Zepa, no. Native binary assets are now published for v2.11.19 — 18 assets in total,
covering Linux x86_64, macOS ARM64, and Windows x86_64, with checksums, signatures, and
provenance — so most users can download and run Zepa directly.

To **build or hack on** Zepa itself, Rust matters, because the shipped CLI is still the Rust
reference implementation and `self_hosted=false`: Zepa does not yet build itself. That is a
stated direction for the future, not a current fact. If you only write Zepa programs, Rust stays
behind the curtain.

## Is There a Web Framework?

Not in the usual sense, and this lesson will not invent one. There is no real socket in Zepa
yet, so there is no Zepa-native server framework to install. What exists is the router contract
plus a host adapter, taught in Lesson 15: your Zepa code maps paths to responses, and host-side
code owns the network. Routing logic is testable today; a full framework is future work,
deliberately behind language maturity.

## Where Are the Samples?

Start with the documentation you are reading: every lesson's examples use only known syntax —
`fn`, `let`, `say`, `return`, `if` / `else`, `for` over a list, lists, maps, `json()`,
`upper()`, `len()`, and `starts_with()` — and each output is hand-traced, so you can trust what
you see. Work through the exercises; they are samples you write yourself.

Beyond the lessons, check the repository documentation and the v2.11.19 release notes for the
current sample and evidence material. Prefer material tied to a named version over random
snippets found online, which may describe syntax Zepa never had. If a sample uses a feature
these lessons never taught, treat it as unverified until the docs confirm it.

Here is the flavour of a lesson sample, small and traceable:

```zepa
fn greet(name):
    return upper(name)

let names = ["ana", "bo"]
for name in names:
    say(greet(name))
say(len(names))
```

Expected output:

```text
ANA
BO
2
```

## I Have an Intel Mac. Can I Use Zepa?

Carefully. The published native binaries cover Linux x86_64, macOS ARM64 (Apple Silicon), and
Windows x86_64. There is **no macOS x64 archive** — no Intel Mac build — among the 18 published
assets. If you are on an Intel Mac, do not download the ARM64 archive and hope; it is built for
a different processor family. Your options are to use another machine, a Linux or Windows
environment, or wait and watch future releases. This gap is stated plainly so you do not waste
an evening discovering it.

## Why Do Two Stdlib Counts Exist?

Because two lists exist. The stdlib catalog records 68 entries, while the docs index lists 71.
The three-entry gap involves `upper`, `get`, and `exists`, whose catalog entries are pending an
owner decision. Until that decision lands, cite the list you counted. Lesson 14 explains this
in full.

## Is It Safe to Run Other People's Zepa Code?

Safer with restrictions than without. A restricted mode exists today: run untrusted code with
`ZEPA_UNTRUSTED=1`. The `[permissions]` manifest, by contrast, is proposed and prepared, not yet
enforced, so it protects nothing yet. And whatever you run, never embed secrets in source code.
Lesson 16 gives the full checklist.

## Can Zepa Talk to a Database?

The rule is clear and the proof is pending. SQLite queries in Zepa's approach are parameterized
only — placeholders with values sent separately, never SQL glued together from input. But Zepa-
side SQL execution is not proven, so do not design a production system that assumes it works
end to end today.

## What Should I Learn Next?

Finish the book with the changelog, then go back and do the exercises you skipped. Re-read the
honesty notes: scope-limited B4 certification, Rust reference CLI with `self_hosted=false`,
partial parser, type inference, and typed IR. Knowing exactly what Zepa is today makes you a
better judge of every future release announcement.

## Common Mistakes

- **Reading "certified" as "finished".** B4 certification is scope-limited to the acceptance
  contract that was tested.
- **Downloading the wrong binary.** macOS ARM64 is not an Intel build; there is no macOS x64
  archive in v2.11.19.
- **Assuming a web framework or socket exists.** HTTP is a router contract plus a host adapter;
  no real socket yet.
- **Trusting random snippets.** Prefer version-tied docs and hand-traced lesson examples over
  unverified code online.
- **Quoting one stdlib total.** Catalog 68, docs index 71, with `upper`, `get`, and `exists`
  pending a decision.

## Exercises

1. Write a three-sentence answer to "Is Zepa production-ready?" that mentions scope, the Rust
   reference CLI, and one unfinished area.
2. A friend on an Intel Mac asks which file to download. Write the honest reply, naming the
   platforms that do exist.
3. Explain the 68-versus-71 stdlib counts without looking at Lesson 14, then check yourself
   against it.
4. List what you would verify before trusting a Zepa sample found on a random website.

## Summary

Zepa v2.11.19 is B4 acceptance-contract certified within a limited scope, shipped as a Rust
reference CLI (`self_hosted=false`) with partial parser, type inference, and typed IR. You do
not need Rust to use the published native binaries for Linux x86_64, macOS ARM64, and Windows
x86_64 — but there is no macOS x64 archive. There is no web framework or real socket yet, SQL
execution from Zepa is not proven, and the stdlib counts differ for a stated reason. Honest
limits, clearly labelled, are a feature.

Next lesson: [18. Changelog](18-changelog.md)
