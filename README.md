# Zepa Docs — Lessons

Lesson-style docs like other languages: [English](docs/en/) · [မြန်မာ](docs/mm/)

Install → Hello → Variables → Functions → Types → Control → Modules → Classes → Errors → Testing → Packages → CLI → Spec

**Zepa v2.13.0** (latest) — [release](https://github.com/hidecard/zepa/releases/tag/v2.13.0) · v2.12.0 was the first Zepa-named release · [announcement](https://github.com/hidecard/zepa/discussions/36) · [Zepa Studio (Playground)](https://zepalang-dev.github.io/zepa-studio/) (browser Playground runs the real Zepa evaluator compiled to WebAssembly — WASM compiler, subset fallback if WASM fails to load) (18 examples, 9 registry packages) — embed mode `?embed=1`

Samples: https://github.com/ZepaLang-Dev/zepa-samples · Packages: https://github.com/ZepaLang-Dev/zepa-packages

## SDKs (v0.2.0, live)

SDKs wrap the `zepa` CLI (install Zepa v2.13.0 first; binary not bundled):

- JavaScript/TypeScript: `npm install @zepalang/sdk` — https://www.npmjs.com/package/@zepalang/sdk
- Python: `pip install zepa-sdk` — https://pypi.org/project/zepa-sdk/
- Rust: `cargo add zepa-sdk` — https://crates.io/crates/zepa-sdk
- Go: `go get github.com/ZepaLang-Dev/zepa-sdk-go@v0.2.0`

Honest status: shipped CLI is still the Rust reference (`self_hosted=false`). B4 was re-earned under the Zepa name (CI #1231 and #1257, 20/20 full evidence). v2.13.0 released 2026-12-26 (master `f18556d`) — registry CLI, sqlite/jwt packages, elif, try runtime catch. CI #1285: 15 passed / 0 failed / 1 macOS-runner-cancelled / 2 B4 skipped (not full green).
