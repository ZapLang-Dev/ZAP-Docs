# 17. FAQ — မကြာခဏ မေးလေ့ရှိသော မေးခွန်းများ

Zepa ကို စသင်တဲ့သူတွေ မေးလေ့ရှိတဲ့ မေးခွန်းတွေကို ဒီသင်ခန်းစာမှာ စုစည်းဖြေကြားထားပါတယ်။
အဖြေတိုင်းမှာ လက်ရှိ အခြေအနေကို ရိုးသားစွာ ဖော်ပြထားပါတယ် — ရပြီးသားကို ရပြီလို့၊
မရသေးတာကို မရသေးဘူးလို့ ရှင်းရှင်းလင်းလင်း ပြောထားပါတယ်။

## ရည်မှန်းချက်

ဒီသင်ခန်းစာ ပြီးရင် သင် အောက်ပါတို့ကို လုပ်နိုင်ရပါမယ်။

- Zepa ရဲ့ လက်ရှိ version နဲ့ certification scope ကို ရှင်းပြနိုင်မယ်။
- binary asset တွေ ဘယ် platform အတွက် ရလဲ သိမယ်။
- self-hosted ဆိုတာ ဘာလဲ၊ လက်ရှိ အခြေအနေ ဘယ်လိုလဲ နားလည်မယ်။
- stdlib catalog ကွာဟချက်နဲ့ pending function တွေကို သိမယ်။
- အခက်အခဲ တွေ့ရင် ဘယ်ကနေ အရင် စစ်ရမလဲ သိမယ်။

## အဓိက အသုံးအနှုန်းများ

| အသုံးအနှုန်း | အဓိပ္ပာယ် |
| --- | --- |
| B4 certification | acceptance contract scope အတွင်း အတည်ပြုချက် |
| scope-limited | သတ်မှတ်ထားတဲ့ နယ်ပယ်အတွင်းသာ အကျုံးဝင်ခြင်း |
| self-hosted | language က ကိုယ့်ကိုယ်ကို ကိုယ်တိုင် build လုပ်နိုင်ခြင်း |
| Rust reference | Rust နဲ့ ရေးထားတဲ့ လက်ရှိ shipped CLI |
| parser | code စာသားကို structure အဖြစ် ပြောင်းပေးသူ |
| type inference | type ကို အလိုအလျောက် ခန့်မှန်းပေးခြင်း |
| typed IR | type ပါတဲ့ intermediate representation |
| binary asset | download လုပ်နိုင်တဲ့ အသင့်သုံး program file |

## မေးခွန်း ၁ — လက်ရှိ version က ဘာလဲ၊ ဘယ်လောက် ရင့်ကျက်ပြီလဲ

လက်ရှိ version က **v2.11.19** ဖြစ်ပါတယ်။ B4 acceptance contract အတွက်
certified ဖြစ်ထားပေမယ့် ဒါက scope-limited ဖြစ်ပါတယ် — ဆိုလိုတာက
သတ်မှတ်ထားတဲ့ acceptance contract နယ်ပယ်အတွင်းသာ အတည်ပြုထားတာ ဖြစ်ပြီး
language တစ်ခုလုံး ပြီးပြည့်စုံပြီလို့ မဆိုလိုပါဘူး။

parser, type inference နဲ့ typed IR တို့ကလည်း partial အဆင့်မှာ ရှိသေးပါတယ်။
အခြေခံ အလုပ်တွေ လုပ်နိုင်ပေမယ့် edge case တချို့မှာ ကန့်သတ်ချက် ရှိနိုင်ပါတယ်။

## မေးခွန်း ၂ — Zepa က self-hosted ဖြစ်ပြီလား

မဖြစ်သေးပါဘူး။ shipped CLI က Rust reference ဖြစ်ဆဲဖြစ်ပြီး
`self_hosted=false` လို့ သတ်မှတ်ထားပါတယ်။ ဆိုလိုတာက သင် download လုပ်ပြီး
သုံးနေတဲ့ `zepa` program ကို Rust နဲ့ ရေးထားတာ ဖြစ်ပြီး Zepa ကိုယ်တိုင်နဲ့
ပြန်ဆောက်ထားတာ မဟုတ်သေးပါဘူး။ self-hosting က နောက်အဆင့် ရည်မှန်းချက် ဖြစ်ပါတယ်။

## မေးခွန်း ၃ — ဘယ် platform တွေအတွက် binary ရလဲ

v2.11.19 အတွက် binary asset **18 ခု** publish လုပ်ထားပါတယ်။
အောက်ပါ platform သုံးခုအတွက် ရပါတယ်။

| Platform | Architecture | ရနိုင်မှု |
| --- | --- | --- |
| Linux | x86_64 | ရပါတယ် |
| macOS | ARM64 (Apple Silicon) | ရပါတယ် |
| Windows | x86_64 | ရပါတယ် |
| macOS | x64 (Intel) | မပါပါ |

macOS Intel (x64) အတွက် binary မပါတာကို သတိထားပါ။
Intel Mac သုံးနေရင် လက်ရှိ release ကနေ တိုက်ရိုက် သုံးလို့ မရသေးပါ။

## မေးခွန်း ၄ — stdlib function တွေ အကုန် ရပြီလား

အကုန် မရသေးပါဘူး။ stdlib catalog မှာ 68 ခု ရှိပြီး docs မှာ 71 ခု
ဖော်ပြထားပါတယ်။ `upper`, `get`, `exists` သုံးခုက pending ဖြစ်နေဆဲပါ။
function အသစ် သုံးတိုင်း သေးသေးလေး အရင် စမ်းရေးပြီး run ကြည့်ပါ။

```zepa
let items = ["a", "b", "c"]
say len(items)
say starts_with("lesson-17", "lesson-")
```

မျှော်လင့်ရမည့် output:

```text
3
true
```

## မေးခွန်း ၅ — HTTP server ဖွင့်လို့ ရပြီလား

မရသေးပါဘူး။ HTTP router contract နဲ့ host adapter ရှိပေမယ့်
real socket မရှိသေးလို့ port ဖွင့်ပြီး browser ကနေ ခေါ်လို့ မရသေးပါ။
handler logic ကိုတော့ function အဖြစ် ရေးပြီး စမ်းသပ်ထားနိုင်ပါတယ်။
အသေးစိတ်ကို [သင်ခန်းစာ 15](15-http-json-sqlite.md) မှာ ကြည့်ပါ။

## မေးခွန်း ၆ — SQLite database သုံးလို့ ရပြီလား

parameterized query သုံးဖို့ သတ်မှတ်ထားပေမယ့် SQL execution ကို
အပြည့်အဝ သက်သေမပြရသေးပါ။ database အလုပ် အပြည့်အစုံ လုပ်နိုင်ပြီလို့
မဆိုနိုင်သေးလို့ production data ကို Zepa SQLite ပေါ် မတင်ထားပါနဲ့ဦး။

## မေးခွန်း ၇ — သူများ code ကို လုံခြုံစွာ run လို့ ရလား

`ZEPA_UNTRUSTED=1` restricted mode ရှိပြီး filesystem, environment, process,
network အသုံးပြုမှုကို ကန့်သတ်ပေးပါတယ်။ ဒါပေမယ့် `[permissions]` manifest ကတော့
proposed သာ ဖြစ်ပြီး enforce မလုပ်ရသေးပါ။ အသေးစိတ်ကို
[သင်ခန်းစာ 16](16-security.md) မှာ ကြည့်ပါ။

```bash
ZEPA_UNTRUSTED=1 zepa run unknown.zp
```

## မေးခွန်း ၈ — error တက်ရင် ဘယ်ကနေ စစ်ရမလဲ

အဆင့်လိုက် စစ်ပါ။

1. error message ကို သေချာ ဖတ်ပါ — ဘယ် line မှာ ဖြစ်လဲ ကြည့်ပါ။
2. function နာမည် မှန်လား၊ pending function သုံးမိနေလား စစ်ပါ။
3. argument အစဉ်နဲ့ အရေအတွက် မှန်လား စစ်ပါ။
4. code ကို သေးသေးလေး ခွဲပြီး တစ်ခုချင်း run ကြည့်ပါ။
5. indent မှန်လား စစ်ပါ — Zepa မှာ indent က block ကို သတ်မှတ်ပါတယ်။

```zepa
fn greet(name):
    return "Hello, " + name

say greet("Smith")
```

မျှော်လင့်ရမည့် output:

```text
Hello, Smith
```

## အဖြစ်များသော အမှားများ

- **B4 certified ဆိုတာ အကုန် ပြီးပြီ ထင်ခြင်း** — scope-limited ဖြစ်ပါတယ်။
- **self-hosted ဖြစ်ပြီ ထင်ခြင်း** — shipped CLI က Rust reference ဖြစ်ဆဲပါ။
- **Intel Mac အတွက် binary ရှိတယ် ထင်ခြင်း** — macOS x64 မပါပါ။
- **docs ထဲက function တိုင်း ရတယ် ထင်ခြင်း** — 3 ခု pending ဖြစ်နေပါတယ်။
- **server/database အပြည့်အစုံ ရပြီ ထင်ခြင်း** — contract အဆင့်မှာ ရှိသေးပါတယ်။

## လေ့ကျင့်ခန်း

1. ကိုယ့်စက် platform က binary ရတဲ့ စာရင်းထဲ ပါလား စစ်ပါ။
2. `len()` နဲ့ `starts_with()` သုံးတဲ့ program သေးသေးလေး ရေးပြီး run ပါ။
3. B4 scope-limited ဆိုတာ ဘာလဲ ကိုယ့်စကားနဲ့ တစ်ကြောင်း ရေးပါ။
4. pending function သုံးခုရဲ့ နာမည်ကို မှတ်ထားပြီး ကိုယ့် code မှာ ရှောင်ပါ။
5. error တစ်ခု တမင် ဖန်တီးပြီး message ကို ဖတ်လေ့ကျင့်ပါ။

## အကျဉ်းချုပ်

- v2.11.19 က B4 acceptance contract scope အတွင်း certified ဖြစ်ပါတယ်။
- shipped CLI က Rust reference ဖြစ်ပြီး `self_hosted=false` ပါ။
- binary asset 18 ခု ရှိပြီး Linux x86_64, macOS ARM64, Windows x86_64 အတွက် ရပါတယ်။
  macOS x64 မပါပါ။
- stdlib catalog 68 နဲ့ docs 71 ကွာဟနေပြီး function 3 ခု pending ပါ။
- HTTP socket နဲ့ SQL execution က အပြည့်အစုံ မရသေးပါ။

## နောက်သင်ခန်းစာ

နောက်ဆုံးသင်ခန်းစာမှာ version history နဲ့ changelog ကို လေ့လာပါမယ်။

[နောက်: 18. Changelog](18-changelog.md)
