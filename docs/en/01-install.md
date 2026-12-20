# 1. Installing Zap

> **Zap v2.11.19 — B4 certified (acceptance-contract scope).** The shipped CLI is
> still the Rust reference implementation (`self_hosted=false`); parser, type
> inference, and typed IR are partial. This book teaches the proven surface and
> says plainly where a limitation exists.

In this chapter you will:

1. Choose an installation route (release binary or build from source).
2. Verify the installation with `zap --version`.
3. Create your first project folder and run a one-line program.
4. Learn how to diagnose the three most common installation problems.

## 1.1 What you are installing

Zap programs are plain-text files with the `.zp` extension. The `zap` command
is a single executable that can run, check, format, lint, and test those
programs:

```text
zap --version     print the version
zap run main.zp   run a program
zap check         check a project without running it
zap test          run project tests
zap fmt file.zp   format a source file
zap lint file.zp  report style problems
```

You do **not** need Rust installed to *use* Zap once you have the binary.
You only need Rust if you build Zap itself from source (route B below).

## 1.2 Route A — download a release binary (preferred)

1. Open the releases page: <https://github.com/hidecard/zap/releases>
2. Open the latest release, **v2.11.19**.
3. Download the archive for your platform:
   - Linux x86_64
   - Windows x86_64
   - macOS ARM64 (Apple silicon)
4. Extract the archive. It contains the `zap` executable
   (`zap.exe` on Windows).
5. Put the executable somewhere on your `PATH`, for example:
   - Linux/macOS: `~/.local/bin/zap` (make sure that folder is on `PATH`)
   - Windows: a folder such as `C:\zap\`, added to the user `Path`
     environment variable.
6. Open a **new** terminal and verify (section 1.4).

> **Honest status:** at the time of writing, the v2.11.19 release page exists
> and is marked Latest, but its native binary assets were still being
> populated and verified. If the asset for your platform is missing, do not
> download a binary from anywhere else — use route B, or check back later.
> Always verify a downloaded archive against the published SHA-256 checksum
> when one is provided.

## 1.3 Route B — build from source

You need a Rust toolchain (`rustc`/`cargo`) and Git.

```bash
git clone https://github.com/hidecard/zap.git
cd zap
cargo build --release --manifest-path native/Cargo.toml
```

The built executable is produced under `native/target/release/`
(`zap` or `zap.exe`). Copy it onto your `PATH` as in route A, step 5.

Building from source is also the route to use if you want to read or modify
the compiler itself. The repository layout you will meet most often:

```text
native/       the Rust reference CLI and compiler
bootstrap/    Zap-owned frontend, lowering, and VM work
scripts/      verification gates (the proof behind every claim)
docs/         reference documentation (English and Myanmar)
examples/     small sample programs
```

## 1.4 Verify the installation

```bash
zap --version
```

Expected output (exact wording may vary slightly by build):

```text
zap 2.11.19
```

If you see a version number, the command is found and runs. Now prove it can
execute a program. Create an empty folder, then a file `main.zp` inside it:

```zap
say "Zap is installed"
```

Run it:

```bash
zap run main.zp
```

Expected output:

```text
Zap is installed
```

`say` prints a value followed by a newline. That one line already exercises
the lexer, parser, checker, and runtime — if it prints, your installation
works end to end.

## 1.5 Project shape

A single file is enough to learn with. A *project* adds a manifest,
`zap.toml`, next to the entry file:

```toml
[package]
name = "hello-zap"
version = "0.1.0"
main = "main.zp"

[dependencies]
```

Project commands such as `zap check` and `zap test` read this manifest.
You will meet the manifest again in the packages chapter; for the first
chapters, a lone `main.zp` is fine.

## 1.6 Troubleshooting

**`zap: command not found` (or `'zap' is not recognized`).**
The executable is not on your `PATH`, or the terminal was opened before you
changed `PATH`. Open a new terminal; check the folder really contains the
binary; on Linux/macOS check it is executable (`chmod +x zap`).

**The binary will not start on macOS.**
Unsigned or quarantined binaries can be blocked. Prefer a release asset with
a published checksum; if Gatekeeper blocks a binary you built yourself,
allow it in System Settings → Privacy & Security, or rebuild locally.

**`zap run` says the file was not found.**
`zap run` takes a *source file*, not a folder: `zap run main.zp`, not
`zap run .`. Check you are in the folder that contains `main.zp`
(`ls` / `dir`), and check the spelling — the extension is `.zp`.

**Version is older than this book.**
This book targets v2.11.19. Older builds may lack newer diagnostics or
builtins. Re-download or rebuild, then re-run `zap --version`.

## 1.7 Exercises

1. Install Zap by either route and record the exact `zap --version` output.
2. Create `main.zp` printing your name, run it, then change the text and run
   it again. Notice: there is no separate compile step for `zap run`.
3. Deliberately run `zap run missing.zp` and read the error. What does it
   tell you, and what does it not tell you?

## 1.8 Summary

- Zap source files end in `.zp`; one `zap` executable runs and checks them.
- Prefer a verified release binary; build from source with Cargo otherwise.
- `zap --version` plus a one-line `say` program proves the install.
- `zap run` takes a file, not a directory.

Next: [2. Hello, Zap](02-hello.md) — your first real program, line by line.
