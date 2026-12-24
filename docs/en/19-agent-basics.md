# 19. AI Agent Basics

An agent is a program that chooses tools, calls them, and checks results. Zepa's agent SDKs give that loop a contract: named tools, input schemas, deny-by-default permissions, and an audit log.

## Step 1: The pieces
- **Tool**: name, description, input schema, permission, handler.
- **Grant**: what you allow, e.g. `fs.read:./data` or `pure:`.
- **Registry**: holds tools, checks every call.
- **Audit**: every call recorded (allowed / denied / not_checked).

## Step 2: Install an SDK
```bash
npm install @zepalang/sdk@0.2.0
pip install zepa-sdk==0.2.0
cargo add zepa-sdk@0.2.0
go get github.com/ZepaLang-Dev/zepa-sdk-go@v0.2.0
```

## Step 3: First call (JavaScript)
```js
import { ToolRegistry } from "@zepalang/sdk/agent";
const tools = new ToolRegistry({ grants: ["pure:"] });
tools.define({ name: "summarize", inputSchema: { text: "string" }, permission: "pure", handler: ({text}) => text.slice(0, 20) });
console.log(await tools.call("summarize", { text: "hello agent" }));
```
Check the import path in the SDK README for your version before copying.

## Honest limits
The registry is not an OS sandbox. Native `[permissions]` enforcement in zepa.toml is a separate increment. Keep handlers small and grants narrow.

## Exercises
1. Add a second pure tool. 2. Call an unknown tool and read the audit entry.
