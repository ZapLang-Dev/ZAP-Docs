# 18. Changelog

A changelog is a project's memory. It records what shipped, what was proven, what changed under
the reader's feet, and what was deliberately deferred. This lesson teaches you to read
Zepa's changelog critically, the current release is v2.12.0, and v2.11.19 is used below as the worked example, so release announcements
never mislead you.

> **Honesty note.** Zepa v2.11.19 is B4 acceptance-contract certified, scope-limited to the
> tested contract. The shipped CLI is the Rust reference implementation (`self_hosted=false`),
> and the parser, type inference, and typed IR are partial. A good changelog says these things
> out loud. This one does.

## Goals

By the end of this lesson you will be able to:

- Summarise what v2.11.19 shipped and when.
- Read the headline test numbers without inflating them.
- Explain the tag retarget disclosure in plain words.
- List what was deferred, and why deferral is honest.
- Verify a downloaded binary before running it.

## Key Terms

| Term | Meaning |
| --- | --- |
| Changelog | The record of changes between versions |
| Acceptance contract | The agreed tests a release must pass |
| Seed evidence | Proof produced by the genuine seed process |
| Tag | A named marker pointing at one commit |
| Retarget | Moving a tag to point at a different commit |
| Provenance | Records showing where an artifact came from |
| Deferred | Postponed deliberately, and said so |

## Step 1: The Release at a Glance

**Zepa v2.11.19**, released across **2026-12-19 and 2026-12-20**, is the B4 acceptance-contract
certified release. Certified here means the acceptance contract was tested and passed; the
certification is scope-limited to that contract, not a blanket promise about every imaginable
use.

Native binary assets are now published: **18 assets** covering Linux x86_64, macOS ARM64, and
Windows x86_64, together with checksums, signatures, and provenance. There is **no macOS x64
archive**, so Intel Mac users have no native build in this release — a gap the notes state
rather than hide.

## Step 2: Reading the Numbers

Headline figures for v2.11.19:

| Area | Result |
| --- | --- |
| VM | 66 / 66 |
| Builtins | 31 / 31 |
| Lowering fixtures | 1,263 |

Read them precisely. "VM 66/66" means all 66 tested VM cases passed — strong evidence about
those cases, not proof that no bug exists anywhere. "Builtins 31/31" is the same shape: full
pass on the tested set. "Lowering 1,263" counts the lowering fixtures exercised. Numbers like
these earn trust when you repeat them exactly, with their denominators, instead of rounding
them into "everything works".

The release also carries **genuine seed evidence on three platforms** — Linux, Windows, and
macOS. "Genuine" is the key word: the evidence was produced by the real seed process on each
platform, not copied, mocked, or assumed from one machine's results. Cross-platform claims need
cross-platform evidence, and this release went and got it.

## Step 3: The Tag Retarget, Disclosed

Tags are supposed to be stable markers, so when one moves, readers deserve an explanation. The
v2.11.19 release notes disclose exactly that: the tag was retargeted through the commits
`04da918`, then `0b07cce`, then `5420fce`.

Crucially, the changes across that retarget were **docs and test-scripts only** — not language
behaviour, not the shipped binary's logic. That distinction is the whole point of the
disclosure: you can verify what moved, see that it was documentation and test scripting, and
decide for yourself that the certified artifact's meaning did not change. A project that hides
a moved tag asks for blind trust; a project that discloses it, with commit identifiers, earns
checkable trust.

## Step 4: What Was Deferred

An honest changelog lists its deferrals next to its victories. For v2.11.19, the deferred list
includes:

- **Self-hosting.** The shipped CLI remains the Rust reference implementation,
  `self_hosted=false`. Zepa building itself entirely is a future stage, not this release.
- **Compiler maturity.** Parser, type inference, and typed IR remain partial; deepening them
  comes before feature sprawl.
- **Real sockets and a web framework.** HTTP remains a router contract plus a host adapter,
  with no real socket in Zepa yet.
- **Proven Zepa-side SQL execution.** SQLite work is parameterized only, and execution from Zepa
  is not proven.
- **Stdlib catalog finalisation.** The catalog records 68 entries against the docs index's 71,
  with `upper`, `get`, and `exists` pending an owner decision.
- **Permissions enforcement.** The `[permissions]` manifest is proposed and prepared, not yet
  enforced; restricted mode via `ZEPA_UNTRUSTED=1` is the existing protection.
- **An Intel Mac build.** No macOS x64 archive was published.

Deferred does not mean abandoned. It means: not in this release, not claimed by this release,
and visible here so you can plan around it.

## Step 5: Verifying What You Downloaded

Checksums, signatures, and provenance exist so you do not have to trust a download blindly. The
habit is simple: download the archive for your platform — Linux x86_64, macOS ARM64, or Windows
x86_64 — then check it against the published checksum before running anything. If the checksum
does not match, stop: re-download from the official release, and never run a binary that fails
verification "just to see".

Then confirm the program itself with a tiny traced example. This uses only known syntax, and
you can predict every line:

```zepa
let areas = ["vm", "builtins", "lowering"]
for area in areas:
    say(upper(area))
say(len(areas))
```

Expected output:

```text
VM
BUILTINS
LOWERING
3
```

If your installed Zepa prints exactly that, your download, your platform choice, and your
understanding all agree — a small end-to-end check in the spirit of the release's own evidence.

## Step 6: How to Read the Next Release

Carry four questions to every future announcement. What was certified, and what is the scope?
What evidence backs the numbers, and on which platforms? Did anything move — a tag, a count, a
claim — and was the move disclosed? What is deferred, in writing? A release that answers all
four, as v2.11.19 does, deserves your attention even when its answers include "not yet".

## Common Mistakes

- **Inflating the numbers.** VM 66/66 and builtins 31/31 are full passes on tested sets, not
  proofs of perfection.
- **Ignoring the retarget note.** The tag moved `04da918` to `0b07cce` to `5420fce`, docs and
  test-scripts only — read it, do not skim past it.
- **Assuming self-hosting.** The CLI is the Rust reference, `self_hosted=false`, however the
  roadmap reads.
- **Downloading for the wrong platform.** There is no macOS x64 archive; macOS ARM64 will not
  serve an Intel Mac.
- **Skipping verification.** Checksums, signatures, and provenance are published to be used,
  not admired.

## Exercises

1. Rewrite the v2.11.19 headline numbers as one honest sentence, keeping every denominator.
2. Explain the tag retarget to a friend, including the three commit identifiers and what kind
   of files changed.
3. Pick two deferred items and describe what evidence would convince you each is finished in a
   future release.
4. Download nothing; instead, write the checklist you would follow to verify a binary on your
   own platform.

## Summary

Zepa v2.11.19 (2026-12-19/20) is B4 acceptance-contract certified within a limited scope, with
VM 66/66, builtins 31/31, 1,263 lowering fixtures, genuine seed evidence on Linux, Windows, and
macOS, and 18 published native assets for Linux x86_64, macOS ARM64, and Windows x86_64 — no
macOS x64 archive. Its tag retarget (`04da918` to `0b07cce` to `5420fce`, docs and test-scripts
only) is disclosed in the release notes, and its deferrals — self-hosting, compiler maturity,
sockets, proven SQL execution, catalog finalisation, permissions enforcement — are listed in
the open.

You have reached the end of the book. There is no next lesson; return to Lesson 1 or revisit any lesson whose exercises you skipped, and keep reading releases the way
this lesson taught you: numbers exact, scope explicit, deferrals in writing.
