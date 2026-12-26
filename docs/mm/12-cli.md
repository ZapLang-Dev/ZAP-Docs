# 12. CLI (Command-Line Interface)

Run၊ check၊ test၊ package လုပ်ခြင်းအားလုံးသည် program တစ်ခုတည်းဖြစ်သော
`zepa` မှတဆင့် သွားသည်။ ဤသင်ခန်းစာသည် command တိုင်း၏ အသုံးဝင်ပုံ၊
နေ့စဉ် workflow နှင့် မရှိသေးသော commands များကို ပြထားသည်။

## 12.1 Command table

| Command | ရည်ရွယ်ချက် |
|---|---|
| `zepa version` | Zepa version ပြပါ |
| `zepa init` | Project အသစ် စပါ (template အမည်: `hello-zepa`) |
| `zepa run main.zp` | Source file run ပါ |
| `zepa check` | မ run ဘဲ project စစ်ပါ |
| `zepa build` | Project validate လုပ်ပါ — **artifact မထုတ်ပါ** |
| `zepa test` | Project tests run ပါ |
| `zepa add <package>` | Dependency ထည့်ပါ |
| `zepa lock` | Deterministic `zepa.lock` ထုတ်ပါ |
| `zepa fmt` | Source code format လုပ်ပါ |
| `zepa lint` | Style/quality သတိပေးချက်များ ပြပါ |
| `zepa doctor` | Installation/environment စစ်ဆေးပါ |

မရနိုင်သေးသည်များ: `zepa remove` နှင့် `zepa clean` ဤ release တွင် မရှိပါ
(သင်ခန်းစာ 11 ကြည့်ပါ)။

## 12.2 အဆင့်ဆင့် — နေ့စဉ် workflow

**အဆင့် 1 — version အတည်ပြုပါ။**

```bash
zepa version
```

"Latest" သည် version မဟုတ်ပါ၊ `v2.12.0` ကမှ version ဖြစ်သည်။ Bug report
များတွင် ထည့်ပါ။

**အဆင့် 2 — project စပါ သို့မဟုတ် ဝင်ပါ။** အသစ်ဖြစ်လျှင် `zepa init` run ပြီး
`zepa.toml` ၏ `[package]` အောက်တွင် `hello-zepa` ကို ပြင်ပါ။

**အဆင့် 3 — code ရေးပြီး format နှင့် lint လုပ်ပါ။**

```bash
zepa fmt
zepa lint
```

**အဆင့် 4 — မ run မီ check လုပ်ပါ။**

```bash
zepa check
```

`zepa check` သည် မ run ဘဲ ပျက်နေသော သို့မဟုတ် type မှားနေသော code ကို
ဖမ်းသည်။ Machine-readable diagnostics အတွက် `zepa check --json` schema v1 ကို
ပြင်ဆင်ထားပြီး (prepared) ဖြစ်သော်လည်း shipped stable interface မဟုတ်သေး
သောကြောင့် ၎င်း၏ ပုံစံအတိအကျကို မှီခို၍ tooling မရေးပါနှင့်။

**အဆင့် 5 — test ပြီးမှ run ပါ။**

```bash
zepa test
zepa run main.zp
```

`main.zp` တွင် အောက်ပါရှိလျှင်:

```zepa
say "hello from zepa"
```

`zepa run main.zp` က ပြမည်:

```text
hello from zepa
```

**အဆင့် 6 — setup ကိုယ်တိုင် မှားနေလျှင်:**

```bash
zepa doctor
```

Environment ပြဿနာများအတွက် ခန့်မှန်းမနေဘဲ `doctor` သုံးပါ။ Output ကို bug
report တွင် ထည့်ပါ။

## 12.3 `zepa build` အကြောင်း ရိုးသားစွာ

Zepa v2.12.0 တွင် `zepa build` သည် **validation-only** ဖြစ်သည်: project ကို
စစ်သော်လည်း artifact မထုတ်ပါ။ Gate အဖြစ် အသုံးဝင်သော်လည်း release script
က နောက်တွင် ဖိုင်တစ်ခုကို မမျှော်လင့်ရပါ။ Zepa ကိုယ်တိုင်၏ native binary
assets များ publish ပြီး verify ပြီးဖြစ်သောကြောင့် asset မရလျှင် source
မှ build ပါ။

## 12.4 အဖြစ်များသော အမှားများ

- **`zepa run .` သုံးခြင်း:** `run` သည် folder မဟုတ်၊ source file ယူသည် —
  `zepa run main.zp`။
- **Build artifact မျှော်လင့်ခြင်း:** `zepa build` သည် validate သာ လုပ်သည်။
- **`zepa remove` / `zepa clean` ခေါ်ခြင်း:** နှစ်ခုစလုံး မရှိသေးပါ။
- **Init အမည် `hello-zepa` အတိုင်း ထားခြင်း:** ချက်ချင်း ပြင်ပါ။
- **`zepa check` ကျော်ပြီး run time တွင် debug လုပ်ခြင်း။**
- **`zepa version` / `zepa doctor` output မပါဘဲ bug report လုပ်ခြင်း။**
- **`check --json` ပုံစံကို မှီခိုခြင်း:** schema v1 သည် prepared သာ၊
  shipped-stable မဟုတ်သေးပါ။

## 12.5 လေ့ကျင့်ခန်း / checklist

1. `zepa version` နှင့် `zepa doctor` run ပြီး output နှစ်ခုကို မှတ်ထားပါ။
2. Scratch project တွင်: `zepa init`၊ အမည်ပြင်၊ `say` program ရေး၊ ပြီးလျှင်
   `fmt`၊ `lint`၊ `check`၊ `test`၊ `run main.zp` ကို ထိုအစဉ်အတိုင်း run ပါ။
3. `zepa build` run ပြီး artifact အသစ် မပေါ်ကြောင်း အတည်ပြုပါ။
4. Checklist: version သိ၊ အမည်ပြင်ပြီး၊ run မီ check/test အောင်၊
   `remove`/`clean`/build artifact ကို မျှော်လင့်သော script မရှိ။

## 12.6 အကျဉ်းချုပ်

- Binary တစ်ခု၊ command အစုံသေး: `version`၊ `init`၊ `run`၊ `check`၊
  `build`၊ `test`၊ `add`၊ `lock`၊ `fmt`၊ `lint`၊ `doctor`။
- နေ့စဉ်အစဉ်: format → lint → check → test → run၊ setup ပြဿနာအတွက် `doctor`။
- ကန့်သတ်ချက်များ: `build` validation-only၊ `remove`/`clean` မရှိ၊
  `check --json` schema v1 prepared သာ။

← ယခင်: [11. Packages](11-packages.md) · နောက်: [13. Specification](13-spec.md) →

---

> **ရိုးသားမှု footer — Zepa v2.12.0.** B4 certified သည် acceptance-contract
> scope အတွင်းသာ ဖြစ်သည်။ Parser၊ type checking နှင့် typed IR တို့ partial
> ဖြစ်နေဆဲ။ Shipped CLI သည် Rust reference implementation
> (`self_hosted=false`) ဖြစ်ပြီး native binary release assets များ verification
> publish ပြီး verify ပြီးဖြစ်သောကြောင့် asset မရလျှင် source မှ build ပါ။
> `zepa check --json` schema v1 ကို ပြင်ဆင်ထားပြီး (prepared) ဖြစ်သော်လည်း
> shipped/stable interface ဟု မသတ်မှတ်ပါနှင့်။
