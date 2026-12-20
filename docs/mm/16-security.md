# Security နှင့် Permission များ

Safe-by-default: file, network, process access က manifest မှာ explicit permission ဖြစ်တယ်, ambient မဟုတ်။ AI-agent code က least privilege နဲ့ run တယ်။

```toml
[permissions]
filesystem = ["./data"]
network = []
process = false
```

စည်းမျဉ်း: secret ကို source ထဲ မထည့်ရ; JSON input shape ကို အရင် စစ် (field ပျောက်ရင် 400); parameterized SQL ပဲ; package အတွက် deterministic lockfile + checksum။

> Zap v2.11.19 B4 certified (acceptance-contract scope). Parser/type/typed IR partial — see spec.
