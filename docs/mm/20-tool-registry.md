# 20. Tool Registry နှင့် Permission

Deny-by-default — grant က permission+resource ကို cover မှ tool run တယ်။ `fs.read:./data` က `./data/n.txt` ကိုရပြီး `./database` ကိုမရပါ။

## အဆင့် ၁ (Python)
```python
from zepa_sdk import Tool, ToolRegistry
tools = ToolRegistry(grants=["fs.read:./data", "pure:"])
tools.define(Tool("read_note", lambda i: {"path": i["path"]}, input_schema={"path": "string"}, permission="fs.read"))
print(tools.call("read_note", {"path": "./data/n.txt"}, resource="./data/n.txt"))
print(tools.audit)
```

## အဆင့် ၂
Field လိုရင် `schema_error`၊ permission မစစ်ရသေးလို့ audit `not_checked`။ Grant မချဲ့ဘဲ input ပြင်ပါ။

## လေ့ကျင့်ရန်
`pure:` ပဲ grant ပေးပြီး read_note စမ်းပါ။
