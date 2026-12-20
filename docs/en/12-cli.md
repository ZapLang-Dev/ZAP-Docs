# 12. The CLI

Running, checking, testing, and packaging all go through one program:
`zap`. This lesson maps each command, a daily workflow, and the commands
that do **not** exist yet.

## 12.1 Command table

| Command | Purpose |
|---|---|
| `zap version` | Print the Zap version |
| `zap init` | Create a new project (template name: `hello-zap`) |
| `zap run main.zp` | Run a source file |
| `zap check` | Check the project without running it |
| `zap build` | Validate the project — **no artifact is produced** |
| `zap test` | Run the project tests |
| `zap add <package>` | Add a dependency |
| `zap lock` | Resolve dependencies into deterministic `zap.lock` |
| `zap fmt` | Format source code |
| `zap lint` | Report style and quality warnings |
| `zap doctor` | Diagnose the installation/environment |

Not available: `zap remove` and `zap clean` do not exist in this release.
Removing a dependency or cleaning generated state is manual for now
(see lesson 11).

## 12.2 Step by step: a daily workflow

**Step 1 — confirm what you are running.**

```bash
zap version
```

"Latest" is not a version; `v2.11.19` is. Include this in bug reports.

**Step 2 — start or enter the project.** New project: `zap init`, then rename
`hello-zap` in `zap.toml` under `[package]`. Existing project: change into
its folder, where `zap.toml` lives.

**Step 3 — write code, then format and lint.**

```bash
zap fmt
zap lint
```


**Step 4 — check before you run.**

```bash
zap check
```

`zap check` catches malformed or ill-typed code without executing it. A
prepared `zap check --json` schema v1 exists for machine-readable
diagnostics; it is prepared, not yet a shipped stable interface, so do not
build tooling that depends on its exact shape today.

**Step 5 — test, then run.**

```bash
zap test
zap run main.zp
```

For `main.zp` containing:

```zap
say "hello from zap"
```

`zap run main.zp` prints:

```text
hello from zap
```

**Step 6 — when something is wrong with the setup itself**, run:

```bash
zap doctor
```

Use `doctor` for environment problems instead of guessing; include its
output in bug reports.

## 12.3 `zap build`, honestly

In Zap v2.11.19, `zap build` is **validation-only**: it checks the project
and produces no artifact. Useful as a gate, but a release script must not
expect a file afterwards. Native binary assets for Zap itself are likewise
pending verification; build from source when an asset is unavailable.

## 12.4 Common mistakes

- **`zap run .` instead of `zap run main.zp`:** `run` takes a source file,
  not a folder.
- **Expecting a build artifact:** `zap build` validates only. Nothing is
  written for you to ship.
- **Calling `zap remove` or `zap clean`:** neither exists yet; scripts
  using them will fail.
- **Leaving the init name `hello-zap`:** rename it in `zap.toml` right away.
- **Skipping `zap check` and debugging at run time:** checking first tells
  you whether the code is malformed before you chase wrong output.
- **Reporting bugs without `zap version` / `zap doctor` output:** nobody can
  reproduce an unversioned report.
- **Depending on `check --json` shape:** schema v1 is prepared, not a
  shipped stable contract yet.

## 12.5 Exercise / checklist

1. Run `zap version` and `zap doctor`; save both outputs in a note.
2. In a scratch project: `zap init`, rename the package, write a `say`
   program, then run `fmt`, `lint`, `check`, `test`, and `run main.zp` in
   that order. Note what each step reported.
3. Run `zap build` and confirm no new artifact appears; write down what it
   did validate.
4. Checklist: version known, package renamed, check/test green before run,
   no script assuming `remove`, `clean`, or a build artifact.

## 12.6 Summary

- One binary, small command set: `version`, `init`, `run`, `check`, `build`,
  `test`, `add`, `lock`, `fmt`, `lint`, `doctor`.
- Daily order: format → lint → check → test → run; `doctor` for setup
  problems.
- Honest limits: `build` validates only, `remove`/`clean` are missing, and
  `check --json` schema v1 is prepared rather than shipped-stable.

← Previous: [11. Packages](11-packages.md) · Next: [13. Specification](13-spec.md) →

---

> **Honesty footer — Zap v2.11.19.** B4 certified within its
> acceptance-contract scope only; parser, type checking, and typed IR are
> still partial. The shipped CLI is the Rust reference implementation
> (`self_hosted=false`), and native binary release assets are pending
> verification — build from source if an asset is unavailable. A
> `zap check --json` schema v1 is prepared; do not treat it as a shipped,
> stable interface yet.
