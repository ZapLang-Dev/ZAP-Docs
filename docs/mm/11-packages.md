# 11. Packages (ပက်ကေ့ဂျ်များ)

Manifest သည် project အမည်နှင့် မှီခိုမှုများကို မှတ်တမ်းတင်သည်။ Zap တွင်
ထိုဖိုင်မှာ `zap.toml` ဖြစ်ပြီး အတိအကျ resolve လုပ်ပြီးသော dependency set ကို
`zap.lock` တွင် ထားသည်။ ဤသင်ခန်းစာတွင် v2.11.19 ၏ package gaps များကိုလည်း
ရိုးသားစွာ ဖော်ပြထားသည်။

## 11.1 Commands

| Command | လုပ်ဆောင်ချက် |
|---|---|
| `zap init` | Project အသစ် စတင်ပါ (`zap.toml` အပါအဝင်) |
| `zap add <package>` | Dependency တစ်ခု ထည့်ပါ |
| `zap lock` | Dependencies resolve လုပ်၍ `zap.lock` ရေးပါ |
| `zap check` | Manifest သုံး၍ project စစ်ပါ |
| `zap test` | Project tests run ပါ |
| `zap run main.zp` | Entry file run ပါ |

## 11.2 အဆင့်ဆင့်

**အဆင့် 1 — စတင်ပါ။** Folder အလွတ်တစ်ခုတွင်:

```bash
zap init
```

သတိပြုရန်: ထုတ်ပေးသော project အမည်မှာ `hello-zap` ဖြစ်သည်။ Template
default ဖြစ်သောကြောင့် နောက်အဆင့်တွင် ပြင်ပါ။

**အဆင့် 2 — project အမည်ပေးပါ။** `zap.toml` ဖွင့်ပြီး ပြင်ပါ:

```toml
[package]
name = "my-project"
```

`name` ကို တို၊ lowercase၊ တည်ငြိမ်အောင် ထားပါ။ နောက်မှ အမည်ပြောင်းလျှင်
ဟောင်းအမည်ကို ရည်ညွှန်းထားသည်များ ပျက်မည်။

**အဆင့် 3 — dependency ထည့်ပါ။**

```bash
zap add <package>
```

ထည့်ခြင်းသည် *ရည်ရွယ်ချက်* ကို မှတ်တမ်းတင်ခြင်းဖြစ်သည်။

**အဆင့် 4 — lock လုပ်ပါ။**

```bash
zap lock
```

`zap.lock` သည် deterministic ဖြစ်သည်: manifest နှင့် ရနိုင်သော versions
တူညီလျှင် lockfile အတိအကျ တူညီသည်။ ထို့ကြောင့် မည်သူမျှ version အသစ်သို့
တိတ်တဆိတ် မပြောင်းသွားပါ။ `zap.toml` နှင့်အတူ commit လုပ်ပါ။

**အဆင့် 5 — အတည်ပြုပါ။** `zap check`၊ ပြီးလျှင် `zap test`၊ ပြီးလျှင်
`zap run main.zp` run ပါ။

## 11.3 Manifest နှင့် lockfile

`zap.toml` သည် သင်တောင်းဆိုထားသည့်အရာ၊ `zap.lock` သည် အတိအကျ resolve
ဖြစ်သွားသည့်အရာ ဖြစ်သည်။ Manifest ကို လက်ဖြင့်ပြင်ပါ၊ lockfile ကို
`zap lock` ဖြင့် ပြန်ထုတ်ပြီး ကွာခြားချက်ကို စစ်ပြီးမှ commit လုပ်ပါ။

## 11.4 သိထားရမည့် gaps

- **Greedy resolver၊ backtracking မရှိ။** ပထမရွေးချယ်မှုကြောင့် conflict
  ဖြစ်လျှင် resolver က နောက်ပြန်ဆုတ်၍ အခြားပေါင်းစပ်မှုကို မစမ်းပါ။
  တောင်းဆိုသော versions များကို ပြင်ခြင်းသာ workaround ဖြစ်သည်။
- **`ZAP_OFFLINE=0` bug။** `0` ထားခြင်းသည် မျှော်လင့်သလို "online"
  မဖြစ်ပါ။ Network ပြန်ဖွင့်ရန် ထိုတန်ဖိုးကို မမှီခိုဘဲ variable ကို
  unset လုပ်ပါ။
- **`zap remove` နှင့် `zap clean` မရှိသေး။** Dependency ဖယ်ရှားရန် manifest
  ကိုယ်တိုင်ပြင်ပြီး `zap lock` ပြန် run ရမည်။ Clean လုပ်ခြင်းလည်း လက်ဖြင့်
  လုပ်ရသည်။
- **`zap build` သည် validation-only။** Project ကို စစ်သော်လည်း artifact
  (binary/bundle) မထုတ်ပါ။ Build output ကို မျှော်လင့်၍ release script
  မရေးပါနှင့်။
- **`zap init` က `hello-zap` ဟု အမည်ပေးသည်။** `zap.toml` တွင် ချက်ချင်း
  ပြင်ပါ။

## 11.5 အဖြစ်များသော အမှားများ

- **`zap.lock` commit မလုပ်ခြင်း:** အသင်းသားများသည် version မတူသည်များကို
  resolve လုပ်မိနိုင်သည်။ နှစ်ဖိုင်စလုံး commit လုပ်ပါ။
- **`zap.lock` လက်ဖြင့်ပြင်ခြင်း:** နောက် `zap lock` က ဖျက်ပစ်မည်။
  Manifest ပြင်ပြီး lock ပြန်ထုတ်ပါ။
- **`zap build` က တစ်ခုခု ထုတ်သည်ဟု ထင်ခြင်း:** validation သာ ဖြစ်သည်။
- **အမည်ကို `hello-zap` အတိုင်း ထားခြင်း။**
- **`zap remove` / `zap clean` ကို script တွင် သုံးခြင်း:** မရှိသေးသောကြောင့်
  ကျရှုံးမည်။

## 11.6 လေ့ကျင့်ခန်း / checklist

1. Scratch folder တွင် `zap init` run ပြီး `hello-zap` ကို ပြင်ကာ
   `zap check` run ပါ။
2. ဘာမျှမပြောင်းဘဲ `zap lock` နှစ်ခါ run ပြီး `zap.lock` တူညီကြောင်း စစ်ပါ။
3. Checklist: `[package]` အမည်အစစ်၊ `zap.toml` နှင့် `zap.lock` အတူ commit၊
   `zap check`/`zap test` အောင်၊ `remove`/`clean`/build artifact ကို မှီခိုသော
   script မရှိ။

## 11.7 အကျဉ်းချုပ်

- `zap.toml` သည် အမည် (`[package]` / `name`) နှင့် ရည်ရွယ်ချက်၊ `zap.lock`
  သည် deterministic ဖြစ်သော အတိအကျ set ဖြစ်သည်။
- Workflow: `zap init` → အမည်ပြင် → `zap add` → `zap lock` → check/test/run။
- Gaps: backtracking မရှိသော greedy resolver၊ `ZAP_OFFLINE=0` bug၊
  validation-only `zap build`၊ `remove`/`clean` မရှိသေး။

← ယခင်: [10. Testing](10-testing.md) · နောက်: [12. CLI](12-cli.md) →

---

> **ရိုးသားမှု footer — Zap v2.11.19.** B4 certified သည် acceptance-contract
> scope အတွင်းသာ ဖြစ်သည်။ Parser၊ type checking နှင့် typed IR တို့ partial
> ဖြစ်နေဆဲ။ Shipped CLI သည် Rust reference implementation
> (`self_hosted=false`) ဖြစ်ပြီး native binary release assets များ verification
> စောင့်နေဆဲဖြစ်သောကြောင့် asset မရလျှင် source မှ build ပါ။
> `zap check --json` schema v1 ကို ပြင်ဆင်ထားပြီး (prepared) ဖြစ်သော်လည်း
> shipped/stable interface ဟု မသတ်မှတ်ပါနှင့်။
