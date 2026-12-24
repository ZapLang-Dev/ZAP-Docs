# 20. Tool Registry & Permissions

Deny-by-default: a tool runs only if a grant covers its permission and resource. `grantCovers(["fs.read:./data"], "fs.read", "./data/n.txt")` is true; `./database` is not covered (path boundary matters).

## Step 1: Define tools (Python)
```python
from zepa_sdk import Tool, ToolRegistry
tools = ToolRegistry(grants=["fs.read:./data", "pure:"])
tools.define(Tool("read_note", lambda i: {"path": i["path"]}, input_schema={"path": "string"}, permission="fs.read"))
tools.define(Tool("write_note", lambda i: {"written": True}, input_schema={"path": "string", "content": "string"}, permission="fs.write"))
print(tools.call("read_note", {"path": "./data/n.txt"}, resource="./data/n.txt"))   # allowed
print(tools.call("write_note", {"path": "./data/n.txt", "content": "x"}, resource="./data/n.txt"))  # permission_denied
print(tools.audit)
```

## Step 2: Schema errors
Missing fields return `schema_error` before permission is checked; the audit marks it `not_checked`. Fix the input, do not widen grants.

## Step 3: Budgets
Registries cap steps (`max_steps`, default 50 in Python/Go). Budget errors return `max_steps`.

## Exercises
1. Grant only `pure:` and try read_note. 2. Explain allowed vs denied vs not_checked.
