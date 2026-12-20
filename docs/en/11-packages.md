# 11. Packages

A manifest names the project and records what it depends on. In Zap that
is `zap.toml`; the exact resolved dependency set goes in `zap.lock`. This
lesson also states the package gaps in v2.11.19 honestly.

## 11.1 Commands

| Command | What it does |
|---|---|
| `zap init` | Create a new project skeleton, including `zap.toml` |
| `zap add <package>` | Add a dependency to the project |
| `zap lock` | Resolve dependencies and write/update `zap.lock` |
| `zap check` | Check the project, using the manifest |
| `zap test` | Run the project tests |
| `zap run main.zp` | Run the entry file |

## 11.2 Step by step

**Step 1 — initialise.** In an empty folder:

```bash
zap init
```

Known quirk: the generated project name is `hello-zap`. That is a template
default, not your project's real name — edit it in the next step.

**Step 2 — name your project.** Open `zap.toml` and set the package name:

```toml
[package]
name = "my-project"
```

Keep `name` short, lowercase, and stable — renaming later breaks records
that referred to the old name.

**Step 3 — add a dependency** when you need one:

```bash
zap add <package>
```

Adding records your *intent*: "this project wants that package."

**Step 4 — lock.** Resolution turns intent into an exact, reproducible set:

```bash
zap lock
```

This writes `zap.lock`. It is deterministic: the same manifest and
available versions produce the same lockfile, byte for byte, so nobody
silently drifts to newer versions. Commit it alongside `zap.toml`.

**Step 5 — verify.** Run `zap check`, then `zap test`, then
`zap run main.zp`. If all three pass, the manifest, lockfile, and code agree.

## 11.3 Manifest versus lockfile

`zap.toml` is what you asked for; `zap.lock` is exactly what was resolved.
Edit the manifest by hand; regenerate the lockfile with `zap lock` and
review the difference before committing.

## 11.4 Known gaps — read before depending on packages


- **Greedy resolver, no backtracking.** If the first version choice leads to
  a conflict later, the resolver does not backtrack and try another
  combination. A dependency set that a smarter resolver could satisfy may
  fail here; the workaround is to adjust the versions you request.
- **`ZAP_OFFLINE=0` bug.** Setting the offline flag to `0` does not behave
  as "online" the way you would expect. Do not rely on `ZAP_OFFLINE=0` to
  re-enable network access; unset the variable instead.
- **No `zap remove` or `zap clean`.** Those commands do not exist yet.
  Removing a dependency means editing the manifest yourself and re-running
  `zap lock`; cleaning generated state is a manual job.
- **`zap build` is validation-only.** It checks the project but produces no
  artifact — no binary, no bundle. Do not script a release around a build
  output that is not created.
- **`zap init` names the project `hello-zap`.** Rename it in `zap.toml`
  immediately, before anything records the template name.

## 11.5 Common mistakes

- **Committing `zap.toml` but not `zap.lock`:** teammates then resolve
  possibly different versions. Commit both.
- **Hand-editing `zap.lock`:** the next `zap lock` overwrites your edit, and
  determinism is lost. Change the manifest; regenerate the lock.
- **Assuming `zap build` produced something:** it validated only. Check for
  the artifact before announcing a release.
- **Leaving the name as `hello-zap`:** every later record inherits the
  template name.
- **Scripting `zap remove` / `zap clean`:** they are missing; a script that
  calls them will fail.

## 11.6 Exercise / checklist

1. Run `zap init` in a scratch folder, rename `hello-zap` in `zap.toml`,
   and run `zap check`.
2. Run `zap lock` twice without changing anything; confirm `zap.lock` is
   identical both times.
3. Checklist for a shareable project: real `[package]` name, `zap.toml` and
   `zap.lock` committed together, `zap check` and `zap test` passing, no
   script depending on `remove`, `clean`, or a `build` artifact.

## 11.7 Summary

- `zap.toml` names the project (`[package]` / `name`) and records intent;
  `zap.lock` records the exact resolved set, deterministically.
- Workflow: `zap init` → rename → `zap add` → `zap lock` → check/test/run.
- Current gaps: greedy resolver without backtracking, the `ZAP_OFFLINE=0`
  bug, validation-only `zap build`, and missing `remove`/`clean`.

← Previous: [10. Testing](10-testing.md) · Next: [12. CLI](12-cli.md) →

---

> **Honesty footer — Zap v2.11.19.** B4 certified within its
> acceptance-contract scope only; parser, type checking, and typed IR are
> still partial. The shipped CLI is the Rust reference implementation
> (`self_hosted=false`), and native binary release assets are pending
> verification — build from source if an asset is unavailable. A
> `zap check --json` schema v1 is prepared; do not treat it as a shipped,
> stable interface yet.
