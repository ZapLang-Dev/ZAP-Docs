# Security and Permissions

Safe-by-default: file, network and process access are explicit permissions in the manifest, not ambient. AI-agent code runs with least privilege.

```toml
[permissions]
filesystem = ["./data"]
network = []
process = false
```

Rules: never embed secrets in source; validate JSON input shape before use (400 on missing fields); parameterized SQL only; deterministic lockfile + checksums for packages.

> Zap v2.11.19 B4 certified (acceptance-contract scope). Parser/type/typed IR partial — see spec.
