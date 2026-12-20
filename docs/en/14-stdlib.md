# Standard Library

Builtins are catalogued (68 in catalog, docs index 71 — parity gate prepared). Domains: text, collections, filesystem, JSON, process, network, encoding, regex.

```zap
say upper("zap")
say len([1, 2, 3])
say json({"ok": true})
say starts_with("zap-lang", "zap")
```

Pure builtins have no side effects; external-io builtins (file, network, process) need permission — see Security lesson. `upper`/`get`/`exists` catalog entries are pending owner decision; do not rely on catalog completeness yet.

> Zap v2.11.19 B4 certified (acceptance-contract scope). Parser/type/typed IR partial — see spec.
