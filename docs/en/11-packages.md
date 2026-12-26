# 11. Packages

A manifest names the project and records what it depends on. In Zepa that
is `zepa.toml`; the exact resolved dependency set goes in `zepa.lock`. This
lesson also states the package gaps honestly (released v2.12.0 vs master).

## 11.1 Commands

| Command | What it does |
|---|---|
| `zepa init` | Create a new project skeleton, including `zepa.toml` |
| `zepa add <package>` | Add a dependency to the project |
| `zepa lock` | Resolve dependencies and write/update `zepa.lock` |
| `zepa check` | Check the project, using the manifest |
| `zepa test` | Run the project tests |
| `zepa run main.zp` | Run the entry file |

## 11.2 Step by step

**Step 1 — initialise.** In an empty folder:

```bash
zepa init
```

Known quirk: the generated project name is `hello-zepa`. That is a template
default, not your project's real name — edit it in the next step.

**Step 2 — name your project.** Open `zepa.toml` and set the package name:

```toml
[package]
name = "my-project"
```

Keep `name` short, lowercase, and stable — renaming later breaks records
that referred to the old name.

**Step 3 — add a dependency** when you need one:

```bash
zepa add <package>
```

Adding records your *intent*: "this project wants that package."

**Step 4 — lock.** Resolution turns intent into an exact, reproducible set:

```bash
zepa lock
```

This writes `zepa.lock`. It is deterministic: the same manifest and
available versions produce the same lockfile, byte for byte, so nobody
silently drifts to newer versions. Commit it alongside `zepa.toml`.

**Step 5 — verify.** Run `zepa check`, then `zepa test`, then
`zepa run main.zp`. If all three pass, the manifest, lockfile, and code agree.

## 11.3 Manifest versus lockfile

`zepa.toml` is what you asked for; `zepa.lock` is exactly what was resolved.
Edit the manifest by hand; regenerate the lockfile with `zepa lock` and
review the difference before committing.

## 11.4 Known gaps — read before depending on packages


- **Greedy resolver, no backtracking.** If the first version choice leads to
  a conflict later, the resolver does not backtrack and try another
  combination. A dependency set that a smarter resolver could satisfy may
  fail here; the workaround is to adjust the versions you request.
- **`ZEPA_OFFLINE=0` bug.** Setting the offline flag to `0` does not behave
  as "online" the way you would expect. Do not rely on `ZEPA_OFFLINE=0` to
  re-enable network access; unset the variable instead.
- **No `zepa remove` or `zepa clean`.** Those commands do not exist yet.
  Removing a dependency means editing the manifest yourself and re-running
  `zepa lock`; cleaning generated state is a manual job.
- **`zepa build` is validation-only.** It checks the project but produces no
  artifact — no binary, no bundle. Do not script a release around a build
  output that is not created.
- **`zepa init` names the project `hello-zepa`.** Rename it in `zepa.toml`
  immediately, before anything records the template name.

## 11.5 Common mistakes

- **Committing `zepa.toml` but not `zepa.lock`:** teammates then resolve
  possibly different versions. Commit both.
- **Hand-editing `zepa.lock`:** the next `zepa lock` overwrites your edit, and
  determinism is lost. Change the manifest; regenerate the lock.
- **Assuming `zepa build` produced something:** it validated only. Check for
  the artifact before announcing a release.
- **Leaving the name as `hello-zepa`:** every later record inherits the
  template name.
- **Scripting `zepa remove` / `zepa clean`:** they are missing; a script that
  calls them will fail.

## 11.6 Exercise / checklist

1. Run `zepa init` in a scratch folder, rename `hello-zepa` in `zepa.toml`,
   and run `zepa check`.
2. Run `zepa lock` twice without changing anything; confirm `zepa.lock` is
   identical both times.
3. Checklist for a shareable project: real `[package]` name, `zepa.toml` and
   `zepa.lock` committed together, `zepa check` and `zepa test` passing, no
   script depending on `remove`, `clean`, or a `build` artifact.

## 11.7 Summary

- `zepa.toml` names the project (`[package]` / `name`) and records intent;
  `zepa.lock` records the exact resolved set, deterministically.
- Workflow: `zepa init` → rename → `zepa add` → `zepa lock` → check/test/run.
- Current gaps: greedy resolver without backtracking, the `ZEPA_OFFLINE=0`
  bug, validation-only `zepa build`, and missing `remove`/`clean`.

## 11.8 The package registry (live 2026-12-26)

The static registry is live at
[https://zepalang-dev.github.io/zepa-packages/index.json](https://zepalang-dev.github.io/zepa-packages/index.json)
(repo: [ZepaLang-Dev/zepa-packages](https://github.com/ZepaLang-Dev/zepa-packages)).
Official packages: 5 live (all 0.1.0, zero dependencies — `sqlite`/`jwt` need the v2.13 binary, guest `db_*`/`crypto`); 4 more prepared locally (`env`, `datetime`, `csv`, `http`, all `zepa >=2.13.0`) — not in the live index yet,
SHA-256-checksummed:

| Package | What it does |
|---|---|
| `test` | Assertion helpers and a small case runner for Zepa tests |
| `json` | JSON helpers: safe decode, dotted path lookup, merge, pretty print |
| `log` | Leveled structured logging in text and JSON lines |
| `sqlite` | Guest `db_*` SQLite helpers (needs v2.13 binary) |
| `jwt` | Guest `crypto` JWT helpers (needs v2.13 binary) |

Templates index:
https://zepalang-dev.github.io/zepa-packages/templates/index.json
(`hello`, `cli`, `api`, `library`).

Honest limits today: the index is checksum-verified; maintainer signing
(`index.json.asc`) is pending, so signature verification is not claimed.
`zepa search` / `info` / `add` (resolve + lock + install with a permission
prompt) / `remove` / `clean` / `publish --dry-run`, plus `.pkg` extraction and
import resolution, are on master for v2.13.0 but **not in the released v2.12.0 binary yet**.
Resolver backtracking and correct `ZEPA_OFFLINE=0` parsing are on master but
also not in v2.12.0. Until the CLI batch ships, browse the index and read the
package sources in the repo; do not script `zepa add json` against v2.12.0.

← Previous: [10. Testing](10-testing.md) · Next: [12. CLI](12-cli.md) →

---

> **Honesty footer — Zepa v2.12.0.** B4 certified within its
> acceptance-contract scope only; parser, type checking, and typed IR are
> still partial. The shipped CLI is the Rust reference implementation
> (`self_hosted=false`), and native binary release assets are published and
> checksum/signature-verified (18 assets). A
> `zepa check --json` schema v1 is prepared; do not treat it as a shipped,
> stable interface yet.
