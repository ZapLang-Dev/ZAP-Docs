# 12. The CLI

Running, checking, testing, and packaging all go through one program:
`zepa`. This lesson maps each command, a daily workflow, and the commands
that do **not** exist yet.

## 12.1 Command table

| Command | Purpose |
|---|---|
| `zepa version` | Print the Zepa version |
| `zepa init` | Create a new project (template name: `hello-zepa`) |
| `zepa run main.zp` | Run a source file |
| `zepa check` | Check the project without running it |
| `zepa build` | Validate the project — **no artifact is produced** |
| `zepa test` | Run the project tests |
| `zepa add <package>` | Add a dependency |
| `zepa lock` | Resolve dependencies into deterministic `zepa.lock` |
| `zepa fmt` | Format source code |
| `zepa lint` | Report style and quality warnings |
| `zepa doctor` | Diagnose the installation/environment |

Not available: `zepa remove` and `zepa clean` do not exist in this release.
Removing a dependency or cleaning generated state is manual for now
(see lesson 11).

## 12.2 Step by step: a daily workflow

**Step 1 — confirm what you are running.**

```bash
zepa version
```

"Latest" is not a version; `v2.13.0` is. Include this in bug reports.

**Step 2 — start or enter the project.** New project: `zepa init`, then rename
`hello-zepa` in `zepa.toml` under `[package]`. Existing project: change into
its folder, where `zepa.toml` lives.

**Step 3 — write code, then format and lint.**

```bash
zepa fmt
zepa lint
```


**Step 4 — check before you run.**

```bash
zepa check
```

`zepa check` catches malformed or ill-typed code without executing it. A
prepared `zepa check --json` schema v1 exists for machine-readable
diagnostics; it is prepared, not yet a shipped stable interface, so do not
build tooling that depends on its exact shape today.

**Step 5 — test, then run.**

```bash
zepa test
zepa run main.zp
```

For `main.zp` containing:

```zepa
say "hello from zepa"
```

`zepa run main.zp` prints:

```text
hello from zepa
```

**Step 6 — when something is wrong with the setup itself**, run:

```bash
zepa doctor
```

Use `doctor` for environment problems instead of guessing; include its
output in bug reports.

## 12.3 `zepa build`, honestly

In Zepa v2.13.0, `zepa build` is **validation-only**: it checks the project
and produces no artifact. Useful as a gate, but a release script must not
expect a file afterwards. Native binary assets for Zepa itself are likewise
published and checksum/signature-verified; build from source when an asset is unavailable.

## 12.4 Common mistakes

- **`zepa run .` instead of `zepa run main.zp`:** `run` takes a source file,
  not a folder.
- **Expecting a build artifact:** `zepa build` validates only. Nothing is
  written for you to ship.
- **Calling `zepa remove` or `zepa clean`:** neither exists yet; scripts
  using them will fail.
- **Leaving the init name `hello-zepa`:** rename it in `zepa.toml` right away.
- **Skipping `zepa check` and debugging at run time:** checking first tells
  you whether the code is malformed before you chase wrong output.
- **Reporting bugs without `zepa version` / `zepa doctor` output:** nobody can
  reproduce an unversioned report.
- **Depending on `check --json` shape:** schema v1 is prepared, not a
  shipped stable contract yet.

## 12.5 Exercise / checklist

1. Run `zepa version` and `zepa doctor`; save both outputs in a note.
2. In a scratch project: `zepa init`, rename the package, write a `say`
   program, then run `fmt`, `lint`, `check`, `test`, and `run main.zp` in
   that order. Note what each step reported.
3. Run `zepa build` and confirm no new artifact appears; write down what it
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

> **Honesty footer — Zepa v2.13.0.** B4 certified within its
> acceptance-contract scope only; parser, type checking, and typed IR are
> still partial. The shipped CLI is the Rust reference implementation
> (`self_hosted=false`), and native binary release assets are published and
> checksum/signature-verified (18 assets). A
> `zepa check --json` schema v1 is prepared; do not treat it as a shipped,
> stable interface yet.
