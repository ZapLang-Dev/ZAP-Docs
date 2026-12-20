# HTTP, JSON နှင့် SQLite

Application လမ်းကြောင်း တစ်ခု: JSON ဝင်, router contract, parameterized SQLite spec။ Zap မှာ real socket မရှိသေး — host adapter က HTTP ကို `route()` call အဖြစ် ပြောင်းပေးတယ် (sample: ZapLang-Dev/zap-samples json-api)။

```zap
fn respond(status, body):
    return {"status": status, "content_type": "application/json", "body": json(body)}
fn route(method, path, body):
    if path == "/health":
        return respond(200, {"status": "ok"})
    return respond(404, {"error": "not_found"})
say route("GET", "/health", "")["status"]
```

SQLite: zap.toml မှာ `[database]` ကြေညာ, parameterized query ပဲ သုံး — SQL ကို string-format မလုပ်ရ။ Zap-side SQL execution က limitation ဖြစ်ပြီး မသက်သေပြရသေး။

> Zap v2.11.19 B4 certified (acceptance-contract scope). Parser/type/typed IR partial — see spec.
