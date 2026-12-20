# HTTP, JSON and SQLite

One application path: JSON in, router contract, parameterized SQLite spec. No real socket in Zap yet — a host adapter translates HTTP into `route()` calls (sample: ZapLang-Dev/zap-samples json-api).

```zap
fn respond(status, body):
    return {"status": status, "content_type": "application/json", "body": json(body)}
fn route(method, path, body):
    if path == "/health":
        return respond(200, {"status": "ok"})
    return respond(404, {"error": "not_found"})
say route("GET", "/health", "")["status"]
```

SQLite: declare `[database]` in zap.toml, always parameterized queries — never string-format SQL. Zap-side SQL execution is a limitation, not yet proven.

> Zap v2.11.19 B4 certified (acceptance-contract scope). Parser/type/typed IR partial — see spec.
