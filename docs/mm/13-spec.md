# 13. Specification နှင့် အခြေအနေ

ဤနောက်ဆုံးသင်ခန်းစာသည် Zepa အကြောင်း *ဆိုထားချက်များကို အကဲဖြတ်နည်း* ကို
သင်ပေးသည် — ကျွန်ုပ်တို့၏ ဆိုထားချက်များ အပါအဝင်။ Specification သည်
ကတိပြုချက်ကို ပြောပြီး evidence သည် ထိုကတိ မည်မျှ သက်သေပြပြီးသည်ကို
ပြသည်။ Planned၊ partial သို့မဟုတ် prepared သာ ဖြစ်သော feature ပေါ်တွင်
မတည်ဆောက်မိရန် ထိုကွာခြားချက်ကို သိထားပါ။

## 13.1 အဓိက ဝေါဟာရများ

| ဝေါဟာရ | အဓိပ္ပာယ် |
|---|---|
| Acceptance contract | Release တစ်ခုက ပြသရမည့် အပြုအမူများ |
| B4 certified | v2.12.0 သည် ထို contract ကို အောင်မြင်ခဲ့သည် — scope အတွင်းသာ |
| Parser | Source text ကို structured program အဖြစ် ပြောင်းသည် |
| Type checking | မ run မီ kind မကိုက်ညီမှုများကို ပယ်ချသည် |
| Typed IR | Execution မတိုင်မီ typed intermediate representation |
| VM | Lowered program များကို run သော virtual machine |
| Builtins | Language ကိုယ်တိုင်က ပေးသော functions/statements |
| Lowering | Checked program ကို VM ပုံစံသို့ ပြောင်းခြင်း |
| Seed evidence | သက်သေအဖြစ် သုံးသော Zepa ကိုယ်တိုင်ထုတ် seed ရလဒ်များ |
| `self_hosted=false` | Zepa ကိုယ်တိုင် မတည်ဆောက်သေး၊ shipped CLI မှာ Rust reference |

## 13.2 v2.12.0 တွင် သက်သေပြပြီးသည်များ

- **B4 certified၊ acceptance-contract scope။** တိုင်းတာခံရသော contract ကို
  ပြည့်မီခဲ့သည် — program အားလုံး သို့မဟုတ် အနာဂတ် feature အားလုံးကို
  မဆိုလိုပါ။
- **VM 66/66။** တိုင်းတာသော VM case 66 ခုလုံး အောင်မြင်သည်။
- **Builtins 31/31။** တိုင်းတာသော builtin 31 ခုလုံး spec အတိုင်း အလုပ်လုပ်သည်။
- **Lowering 1,263။** Lowering gate သည် fixture/case 1,263 ခု ပါဝင်သည်။
- **Linux၊ Windows၊ macOS ပေါ်တွင် genuine seed evidence** — Zepa ကိုယ်တိုင်
  ထုတ်လုပ်ထားပြီး reference output ကို အမည်ပြောင်းထားခြင်း မဟုတ်ပါ။

သင်ခန်းစာ 1–12 တွင် သင်ပေးထားသော surface သည် တိုင်းတာထားသော surface
ဖြစ်သည်။

## 13.3 Partial သို့မဟုတ် စောင့်နေဆဲအရာများ

- **Parser၊ type checking နှင့် typed IR တို့ partial ဖြစ်သည်။** မှန်ပုံရသော
  program အချို့ ပယ်ချခံရနိုင်သည်။ Boundary များတွင် annotate လုပ်ပြီး
  ကန့်သတ်ချက်ထိသော ပုံစံများကို ရိုးရှင်းအောင် လုပ်ပါ (သင်ခန်းစာ 5)။
- **Shipped CLI သည် Rust reference ဖြစ်သည်** (`self_hosted=false`)။ Zepa
  ကိုယ်တိုင် အကုန်တည်ဆောက်ခြင်းသည် ရည်မှန်းချက်ဖြစ်ပြီး လက်ရှိအမှန်တရား
  မဟုတ်သေးပါ။
- **Native binary release assets များ publish ပြီး verify ပြီး။** Asset မရလျှင်
  source မှ build ပါ။
- **`zepa check --json` schema v1 ကို ပြင်ဆင်ထားပြီး (prepared)** ဖြစ်သော်လည်း
  shipped stable interface ဟု မဆိုပါ။ ၎င်း၏ ပုံစံအတိအကျကို မှီခိုသော tooling
  မရေးပါနှင့်။
- **Package/CLI gaps ကျန်နေဆဲ** (သင်ခန်းစာ 11–12): backtracking မရှိသော greedy
  resolver၊ `ZEPA_OFFLINE=0` bug၊ artifact မထုတ်သော validation-only
  `zepa build`၊ `zepa remove`/`zepa clean` မရှိ၊ `zepa init` က `hello-zepa` ဟု
  အမည်ပေးခြင်း။

## 13.4 အဆင့်ဆင့် — ဆိုထားချက်ကို ကိုယ်တိုင် စစ်ခြင်း

**အဆင့် 1 — version အရင်။**

```bash
zepa version
```

**အဆင့် 2 — environment။**

```bash
zepa doctor
```

**အဆင့် 3 — end-to-end သက်သေသေးသေး။** `main.zp` ဖန်တီးပါ:

```zepa
fn add(a, b):
    return a + b

assert(add(2, 3) == 5, "add(2, 3) must be 5")
say "spec smoke test passed"
```

**အဆင့် 4 — check၊ test၊ run။**

```bash
zepa check
zepa test
zepa run main.zp
```

မျှော်လင့်သော နောက်ဆုံး output:

```text
spec smoke test passed
```

သင်၏ စက်ပေါ်တွင် ဆိုထားချက်၏ တစ်စိတ်တစ်ပိုင်းကို ကိုယ်တိုင် အတည်ပြုပြီးဖြစ်သည်
— badge ထက် တန်ဖိုးရှိသည်။

## 13.5 အဖြစ်များသော အမှားများ

- **"B4 certified" ကို "ပြီးပြီ" ဟု ဖတ်ခြင်း:** acceptance-contract scope ကိုသာ
  သက်သေပြသည်။
- **Zepa ကို self-hosted ဟု ခေါ်ခြင်း:** `self_hosted=false` ဖြစ်သည်။
- **Platform အတွက် native asset ရှိသည်ဟု ယူဆခြင်း:** verification
  စောင့်နေဆဲဖြစ်သောကြောင့် လိုအပ်လျှင် source မှ build ပါ။
- **`check --json` ပေါ်တွင် tooling တည်ဆောက်ခြင်း:** schema v1 သည် prepared
  သာ ဖြစ်သည်။
- **Scope မပါဘဲ ကိန်းဂဏန်းများ ကိုးကားခြင်း:** "66/66" သည် တိုင်းတာသော VM
  set ကို ဆိုလိုသည်၊ program အားလုံးကို မဟုတ်ပါ။

## 13.6 လေ့ကျင့်ခန်း / checklist

1. `zepa version` နှင့် `zepa doctor` run ပြီး နှစ်ခုလုံး မှတ်ထားပါ။
2. အထက်ပါ smoke test run ပါ၊ ပြီးလျှင် assertion ကို တမင်ဖျက်ပြီး
   ကျရှုံးသည်ကို ကြည့်ပါ။
3. မိတ်ဆွေတစ်ဦးအတွက် Zepa အကြောင်း စာကြောင်းသုံးကြောင်း ရေးပါ: scope ပါသော
   အားသာချက်တစ်ခု၊ partial နယ်ပယ်တစ်ခု၊ စောင့်နေဆဲအရာတစ်ခု။
4. Checklist: Feature သည် သင်ပေးထားသော surface တွင် ပါသလား? Measured၊
   partial၊ prepared သို့မဟုတ် planned လား? Fallback က ဘာလဲ?

## 13.7 အကျဉ်းချုပ်

- v2.12.0 သည် acceptance-contract scope အတွင်း B4 certified ဖြစ်သည်:
  VM 66/66၊ builtins 31/31၊ lowering 1,263၊ Linux/Windows/macOS ပေါ်တွင်
  genuine seed evidence။
- Parser၊ type checking၊ typed IR partial၊ shipped CLI သည် Rust reference
  (`self_hosted=false`)၊ native assets publish ပြီး checksum/signature verify ပြီး၊
  `check --json` schema v1 prepared သာ။
- ယုံကြည်မှုဆိုသည်မှာ scope + evidence ဖြစ်သည်။ ဆိုထားချက်တိုင်းတွင်
  နှစ်ခုလုံး တွဲထားပါ။

← ယခင်: [12. CLI](12-cli.md) · နောက်: [1. Install](01-install.md) သို့ ပြန် →

---

> **ရိုးသားမှု footer — Zepa v2.12.0.** B4 certified သည် acceptance-contract
> scope အတွင်းသာ ဖြစ်သည်။ Parser၊ type checking နှင့် typed IR တို့ partial
> ဖြစ်နေဆဲ။ Shipped CLI သည် Rust reference implementation
> (`self_hosted=false`) ဖြစ်ပြီး native binary release assets များ verification
> publish ပြီး verify ပြီးဖြစ်သောကြောင့် asset မရလျှင် source မှ build ပါ။
> `zepa check --json` schema v1 ကို ပြင်ဆင်ထားပြီး (prepared) ဖြစ်သော်လည်း
> shipped/stable interface ဟု မသတ်မှတ်ပါနှင့်။
