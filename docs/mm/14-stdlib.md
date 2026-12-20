# Standard Library

Builtin တွေကို catalog မှာ စာရင်းပြုထားတယ် (catalog 68, docs index 71 — parity gate ပြင်ပြီး)။ Domain: text, collections, filesystem, JSON, process, network, encoding, regex။

```zap
say upper("zap")
say len([1, 2, 3])
say json({"ok": true})
say starts_with("zap-lang", "zap")
```

Pure builtin က side effect မရှိ; external-io (file, network, process) က permission လိုတယ် — Security lesson ကြည့်ပါ။ `upper`/`get`/`exists` catalog entry က owner ဆုံးဖြတ်ရန် ကျန်သေးတယ်။

> Zap v2.11.19 B4 certified (acceptance-contract scope). Parser/type/typed IR partial — see spec.
