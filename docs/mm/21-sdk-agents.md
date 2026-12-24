# 21. Agent SDK များ (JS/Python/Rust/Go)

Contract တူတူပဲ၊ နာမည်ပဲ language အလိုက် ကွာတယ်။ v0.2.0 အကုန် live။

- JS: `ToolRegistry`, `define`, `await call`
- Python: `ToolRegistry`, `define(Tool(...))`, `call(..., resource=...)`
- Rust: `ToolRegistry::new(grants)`, `define`, `call`
- Go: `NewToolRegistry(grants)`, `Define`, `Call`

SDK client က `zepa` binary ကို wrap လုပ်တယ် (`check --json`)။ Zepa v2.12.0 အရင် install လုပ်ပါ၊ SDK မှာ compiler မပါပါ။

## လေ့ကျင့်ရန်
ကိုယ့် language example run ပြီး tool တစ်ခု port လုပ်ပါ။
