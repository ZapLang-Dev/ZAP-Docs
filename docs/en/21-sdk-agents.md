# 21. Agent SDKs in Four Languages

Same contract, four SDKs v0.2.0. Names differ by language convention only.

| | JavaScript | Python | Rust | Go |
|---|---|---|---|---|
| Registry | `ToolRegistry` | `ToolRegistry` | `ToolRegistry::new(grants)` | `NewToolRegistry(grants)` |
| Define | `define({...})` | `define(Tool(...))` | `define(tool)` | `Define(Tool{...})` |
| Call | `await call(name, input, {resource})` | `call(name, input, resource=...)` | `call(name, &input, resource)` | `Call(name, input, resource)` |
| Grant check | `grantCovers` | `grant_covers` | `grant_covers` | `GrantCovers` |

## Step 1: Go sketch
```go
tools := zepa.NewToolRegistry([]string{"fs.read:./data", "pure:"})
result := tools.Call("read_note", map[string]any{"path": "./data/n.txt"}, "./data/n.txt")
```
Define the tool first with `Define`; see the SDK examples for the exact Tool fields.

## Step 2: Rust sketch
```rust
let mut tools = ToolRegistry::new(vec!["pure:".to_string()]);
// tools.define(tool); let r = tools.call("summarize", &input, "");
```

## Step 3: Check Zepa code from any SDK
SDK clients wrap the `zepa` binary (`check --json`, schema `zepa.check`). Install Zepa v2.13.0 first; SDKs do not bundle the compiler.

## Exercises
Pick your language, run its agent example, then port one tool to another SDK.
