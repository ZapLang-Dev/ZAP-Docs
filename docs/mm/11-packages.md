# 11. Packages (ပက်ကေ့ဂျ်များ)

Manifest သည် project အမည်နှင့် မှီခိုမှုများကို မှတ်တမ်းတင်သည်။ Zepa တွင်
ထိုဖိုင်မှာ `zepa.toml` ဖြစ်ပြီး အတိအကျ resolve လုပ်ပြီးသော dependency set ကို
`zepa.lock` တွင် ထားသည်။ ဤသင်ခန်းစာတွင် v2.12.0 ၏ package gaps များကိုလည်း
ရိုးသားစွာ ဖော်ပြထားသည်။

## 11.1 Commands

| Command | လုပ်ဆောင်ချက် |
|---|---|
| `zepa init` | Project အသစ် စတင်ပါ (`zepa.toml` အပါအဝင်) |
| `zepa add <package>` | Dependency တစ်ခု ထည့်ပါ |
| `zepa lock` | Dependencies resolve လုပ်၍ `zepa.lock` ရေးပါ |
| `zepa check` | Manifest သုံး၍ project စစ်ပါ |
| `zepa test` | Project tests run ပါ |
| `zepa run main.zp` | Entry file run ပါ |

## 11.2 အဆင့်ဆင့်

**အဆင့် 1 — စတင်ပါ။** Folder အလွတ်တစ်ခုတွင်:

```bash
zepa init
```

သတိပြုရန်: ထုတ်ပေးသော project အမည်မှာ `hello-zepa` ဖြစ်သည်။ Template
default ဖြစ်သောကြောင့် နောက်အဆင့်တွင် ပြင်ပါ။

**အဆင့် 2 — project အမည်ပေးပါ။** `zepa.toml` ဖွင့်ပြီး ပြင်ပါ:

```toml
[package]
name = "my-project"
```

`name` ကို တို၊ lowercase၊ တည်ငြိမ်အောင် ထားပါ။ နောက်မှ အမည်ပြောင်းလျှင်
ဟောင်းအမည်ကို ရည်ညွှန်းထားသည်များ ပျက်မည်။

**အဆင့် 3 — dependency ထည့်ပါ။**

```bash
zepa add <package>
```

ထည့်ခြင်းသည် *ရည်ရွယ်ချက်* ကို မှတ်တမ်းတင်ခြင်းဖြစ်သည်။

**အဆင့် 4 — lock လုပ်ပါ။**

```bash
zepa lock
```

`zepa.lock` သည် deterministic ဖြစ်သည်: manifest နှင့် ရနိုင်သော versions
တူညီလျှင် lockfile အတိအကျ တူညီသည်။ ထို့ကြောင့် မည်သူမျှ version အသစ်သို့
တိတ်တဆိတ် မပြောင်းသွားပါ။ `zepa.toml` နှင့်အတူ commit လုပ်ပါ။

**အဆင့် 5 — အတည်ပြုပါ။** `zepa check`၊ ပြီးလျှင် `zepa test`၊ ပြီးလျှင်
`zepa run main.zp` run ပါ။

## 11.3 Manifest နှင့် lockfile

`zepa.toml` သည် သင်တောင်းဆိုထားသည့်အရာ၊ `zepa.lock` သည် အတိအကျ resolve
ဖြစ်သွားသည့်အရာ ဖြစ်သည်။ Manifest ကို လက်ဖြင့်ပြင်ပါ၊ lockfile ကို
`zepa lock` ဖြင့် ပြန်ထုတ်ပြီး ကွာခြားချက်ကို စစ်ပြီးမှ commit လုပ်ပါ။

## 11.4 သိထားရမည့် gaps

- **Greedy resolver၊ backtracking မရှိ။** ပထမရွေးချယ်မှုကြောင့် conflict
  ဖြစ်လျှင် resolver က နောက်ပြန်ဆုတ်၍ အခြားပေါင်းစပ်မှုကို မစမ်းပါ။
  တောင်းဆိုသော versions များကို ပြင်ခြင်းသာ workaround ဖြစ်သည်။
- **`ZEPA_OFFLINE=0` bug။** `0` ထားခြင်းသည် မျှော်လင့်သလို "online"
  မဖြစ်ပါ။ Network ပြန်ဖွင့်ရန် ထိုတန်ဖိုးကို မမှီခိုဘဲ variable ကို
  unset လုပ်ပါ။
- **`zepa remove` နှင့် `zepa clean` မရှိသေး။** Dependency ဖယ်ရှားရန် manifest
  ကိုယ်တိုင်ပြင်ပြီး `zepa lock` ပြန် run ရမည်။ Clean လုပ်ခြင်းလည်း လက်ဖြင့်
  လုပ်ရသည်။
- **`zepa build` သည် validation-only။** Project ကို စစ်သော်လည်း artifact
  (binary/bundle) မထုတ်ပါ။ Build output ကို မျှော်လင့်၍ release script
  မရေးပါနှင့်။
- **`zepa init` က `hello-zepa` ဟု အမည်ပေးသည်။** `zepa.toml` တွင် ချက်ချင်း
  ပြင်ပါ။

## 11.5 အဖြစ်များသော အမှားများ

- **`zepa.lock` commit မလုပ်ခြင်း:** အသင်းသားများသည် version မတူသည်များကို
  resolve လုပ်မိနိုင်သည်။ နှစ်ဖိုင်စလုံး commit လုပ်ပါ။
- **`zepa.lock` လက်ဖြင့်ပြင်ခြင်း:** နောက် `zepa lock` က ဖျက်ပစ်မည်။
  Manifest ပြင်ပြီး lock ပြန်ထုတ်ပါ။
- **`zepa build` က တစ်ခုခု ထုတ်သည်ဟု ထင်ခြင်း:** validation သာ ဖြစ်သည်။
- **အမည်ကို `hello-zepa` အတိုင်း ထားခြင်း။**
- **`zepa remove` / `zepa clean` ကို script တွင် သုံးခြင်း:** မရှိသေးသောကြောင့်
  ကျရှုံးမည်။

## 11.6 လေ့ကျင့်ခန်း / checklist

1. Scratch folder တွင် `zepa init` run ပြီး `hello-zepa` ကို ပြင်ကာ
   `zepa check` run ပါ။
2. ဘာမျှမပြောင်းဘဲ `zepa lock` နှစ်ခါ run ပြီး `zepa.lock` တူညီကြောင်း စစ်ပါ။
3. Checklist: `[package]` အမည်အစစ်၊ `zepa.toml` နှင့် `zepa.lock` အတူ commit၊
   `zepa check`/`zepa test` အောင်၊ `remove`/`clean`/build artifact ကို မှီခိုသော
   script မရှိ။

## 11.7 အကျဉ်းချုပ်

- `zepa.toml` သည် အမည် (`[package]` / `name`) နှင့် ရည်ရွယ်ချက်၊ `zepa.lock`
  သည် deterministic ဖြစ်သော အတိအကျ set ဖြစ်သည်။
- Workflow: `zepa init` → အမည်ပြင် → `zepa add` → `zepa lock` → check/test/run။
- Gaps: backtracking မရှိသော greedy resolver၊ `ZEPA_OFFLINE=0` bug၊
  validation-only `zepa build`၊ `remove`/`clean` မရှိသေး။

## 11.8 Package registry (2026-12-26 live)

Static registry live ဖြစ်ပြီ:
[https://zepalang-dev.github.io/zepa-packages/index.json](https://zepalang-dev.github.io/zepa-packages/index.json)
(repo: [ZepaLang-Dev/zepa-packages](https://github.com/ZepaLang-Dev/zepa-packages))။
Official package live ၅ ခု (အားလုံး 0.1.0 — `sqlite`/`jwt` v2.13 binary လိုသည်)၊ နောက် ၄ ခု (`env`/`datetime`/`csv`/`http`, `zepa >=2.13.0`) local ပြင်ပြီး live index မှာ မပါသေး၊
dependency မရှိ၊ SHA-256 checksum ပါသည်:

| Package | လုပ်ဆောင်ချက် |
|---|---|
| `test` | Zepa test များအတွက် assertion helper နှင့် case runner |
| `json` | JSON helper: safe decode, dotted path lookup, merge, pretty print |
| `log` | Text နှင့် JSON line structured logging |
| `sqlite` | Guest `db_*` SQLite helpers (v2.13 binary လိုသည်) |
| `jwt` | Guest `crypto` JWT helpers (v2.13 binary လိုသည်) |

Templates index:
https://zepalang-dev.github.io/zepa-packages/templates/index.json
(`hello`, `cli`, `api`, `library`)။

Honest limit: index သည် checksum-verified သာ ဖြစ်သည်။ Maintainer signing
(`index.json.asc`) ကျန်သေးသောကြောင့် signature verification ဟု မဆိုပါ။
`zepa search` / `info` / `add` (resolve + lock + install + permission prompt) /
`remove` / `clean` / `publish --dry-run` နှင့် `.pkg` extraction၊ import
resolution တို့ ပြင်ဆင်ထားသော်လည်း **released v2.12.0 binary တွင်
မပါသေးပါ**။ Resolver backtracking နှင့် `ZEPA_OFFLINE=0` parsing အမှန်သည်
master တွင် ရှိသော်လည်း v2.12.0 တွင် မပါသေးပါ။ CLI batch မထွက်မချင်း index
ကို ကြည့်ပြီး package source ကို repo တွင် ဖတ်ပါ။ v2.12.0 ဖြင့်
`zepa add json` ကို script မရေးပါနှင့်။

← ယခင်: [10. Testing](10-testing.md) · နောက်: [12. CLI](12-cli.md) →

---

> **ရိုးသားမှု footer — Zepa v2.12.0.** B4 certified သည် acceptance-contract
> scope အတွင်းသာ ဖြစ်သည်။ Parser၊ type checking နှင့် typed IR တို့ partial
> ဖြစ်နေဆဲ။ Shipped CLI သည် Rust reference implementation
> (`self_hosted=false`) ဖြစ်ပြီး native binary release assets များ verification
> publish ပြီး verify ပြီးဖြစ်သောကြောင့် asset မရလျှင် source မှ build ပါ။
> `zepa check --json` schema v1 ကို ပြင်ဆင်ထားပြီး (prepared) ဖြစ်သော်လည်း
> shipped/stable interface ဟု မသတ်မှတ်ပါနှင့်။
