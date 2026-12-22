# 16. Security — လုံခြုံစွာ Run ခြင်း

Zepa ကို AI agent တွေနဲ့ အလုပ်လုပ်ဖို့ ရည်ရွယ်ထားတဲ့အတွက် မသိတဲ့ code ကို
run ရတဲ့ အခြေအနေတွေ ရှိလာနိုင်ပါတယ်။ သူများရေးတဲ့ code၊ AI ထုတ်ပေးတဲ့ code
ဒါမှမဟုတ် internet က ရတဲ့ code ကို run တဲ့အခါ ကိုယ့် file တွေ၊ network နဲ့
system ကို ကာကွယ်ထားဖို့ လိုပါတယ်။ ဒီသင်ခန်းစာမှာ လက်ရှိ တကယ်ရှိတဲ့
ကာကွယ်မှုနဲ့ အဆိုပြုထားဆဲ အရာတွေကို ခွဲခြားရှင်းပြပါမယ်။

> **သတိ:** `ZEPA_UNTRUSTED=1` restricted mode က တကယ် ရှိပါတယ်။ ဒါပေမယ့်
> `[permissions]` manifest ကတော့ အဆိုပြုထားဆဲ (proposed) ဖြစ်ပြီး
> enforce မလုပ်ရသေးပါ — manifest ရေးထားရုံနဲ့ ကာကွယ်ပြီးသား မဟုတ်ပါဘူး။

## ရည်မှန်းချက်

ဒီသင်ခန်းစာ ပြီးရင် သင် အောက်ပါတို့ကို လုပ်နိုင်ရပါမယ်။

- trusted နဲ့ untrusted code ကွာခြားချက်ကို ရှင်းပြနိုင်မယ်။
- `ZEPA_UNTRUSTED=1` ကို ဘယ်အချိန် သုံးရမလဲ ဆုံးဖြတ်နိုင်မယ်။
- `[permissions]` manifest က proposed သာ ဖြစ်ပြီး enforce မလုပ်ရသေးတာ သိမယ်။
- input validation ကို ကိုယ့် code ထဲမှာ ရေးနိုင်မယ်။
- secret တွေကို code ထဲ မထည့်ရတဲ့ အကြောင်းရင်းကို နားလည်မယ်။

## အဓိက အသုံးအနှုန်းများ

| အသုံးအနှုန်း | အဓိပ္ပာယ် |
| --- | --- |
| trusted code | ကိုယ်တိုင် ရေးပြီး စစ်ဆေးပြီးသား code |
| untrusted code | သူများ/AI ရေးပြီး မစစ်ရသေးတဲ့ code |
| restricted mode | အခွင့်အရေး ကန့်သတ်ထားတဲ့ run ပုံစံ |
| environment variable | program ကို အပြင်ကနေ ပေးတဲ့ setting တန်ဖိုး |
| manifest | project ရဲ့ setting တွေ ရေးထားတဲ့ file |
| permission | file/network စတာတွေကို သုံးခွင့် |
| enforce | စည်းကမ်းကို တကယ် အတည်ပြု ကျင့်သုံးခြင်း |
| input validation | input ကို မသုံးခင် မှန်ကန်မှု စစ်ဆေးခြင်း |
| secret | password, API key လို လျှို့ဝှက်ထားရမယ့် တန်ဖိုး |

## အဆင့် ၁ — ဘယ် code ကို ယုံရမလဲ ဆုံးဖြတ်ခြင်း

ကိုယ်တိုင် ရေးပြီး ဖတ်စစ်ပြီးသား code က trusted ဖြစ်ပါတယ်။
ဒါပေမယ့် အောက်ပါ အခြေအနေတွေမှာတော့ untrusted လို့ သတ်မှတ်ရပါမယ်။

- AI က ထုတ်ပေးပြီး ကိုယ် မဖတ်ရသေးတဲ့ code
- internet ဒါမှမဟုတ် သူများဆီက ကူးယူလာတဲ့ code
- user က တင်သွင်းတဲ့ script ဒါမှမဟုတ် plugin
- အရင်းအမြစ် မသေချာတဲ့ sample code

စည်းကမ်းက ရိုးရှင်းပါတယ် — မသေချာရင် untrusted လို့ သတ်မှတ်ပါ။
ပိုကာကွယ်တာက ကာကွယ်မှု မလုံလောက်တာထက် အမြဲ ပိုကောင်းပါတယ်။

## အဆင့် ၂ — `ZEPA_UNTRUSTED=1` သုံးခြင်း

untrusted code ကို run ရမယ်ဆိုရင် environment variable သတ်မှတ်ပြီး run ပါ။

```bash
ZEPA_UNTRUSTED=1 zepa run unknown.zp
```

ဒီ mode မှာ filesystem, environment, process နဲ့ network အသုံးပြုမှုကို
ကန့်သတ်ထားပါတယ်။ code က ခွင့်မပြုတဲ့ အရာ လုပ်ဖို့ ကြိုးစားရင်
error နဲ့ ရပ်သွားပါလိမ့်မယ် — အဲဒါက ကာကွယ်မှု အလုပ်လုပ်နေတဲ့ လက္ခဏာပါ။

ကိုယ့် code ကိုယ်တိုင် စမ်းတဲ့အခါမှာတော့ ပုံမှန်အတိုင်း run နိုင်ပါတယ်။

```bash
zepa run my_program.zp
```

ဘယ် mode သုံးရမလဲ ဆိုတာ code ရဲ့ အရင်းအမြစ်ပေါ် မူတည်ပါတယ်။
ကိုယ့်လက်ရာ မဟုတ်ရင် restricted mode ကို အရင် သုံးပါ။

## အဆင့် ၃ — `[permissions]` manifest အကြောင်း

အနာဂတ်အတွက် project manifest ထဲမှာ permission တွေ ကြေညာတဲ့ ပုံစံကို
အဆိုပြုထားပါတယ်။ ပုံစံက ဒီလို ဖြစ်နိုင်ပါတယ်။

```toml
# proposed only — လက်ရှိ enforce မလုပ်ရသေးပါ
[permissions]
filesystem = "read"
network = false
```

ဒါပေမယ့် အရေးကြီးတဲ့ အချက်က ဒီ manifest ကို လက်ရှိ version က
enforce မလုပ်သေးပါဘူး။ ဆိုလိုတာက ဒီလို ရေးထားရုံနဲ့ code က
file ရေးခွင့် ပိတ်ပြီးသား ဖြစ်မသွားပါဘူး။ ကာကွယ်မှု လိုရင်
`ZEPA_UNTRUSTED=1` ကိုသာ အားကိုးရပါမယ်။

> **မှတ်ချက်:** proposed feature ကို ရပြီးသားလို့ ထင်ပြီး အားကိုးတာက
> security အမှားတွေထဲမှာ အန္တရာယ် အကြီးဆုံးထဲက တစ်ခုပါ။
> docs မှာ "proposed" လို့ ရေးထားရင် မရသေးဘူးလို့ မှတ်ယူပါ။

## အဆင့် ၄ — ကိုယ့် code ထဲက input validation

runtime ကာကွယ်မှုအပြင် ကိုယ့် code ထဲမှာလည်း input ကို စစ်ရပါမယ်။
ဥပမာ path တစ်ခုက ခွင့်ပြုထားတဲ့ folder ထဲကပဲ ဖြစ်ရမယ်ဆိုရင်
`starts_with()` နဲ့ စစ်နိုင်ပါတယ်။

```zepa
fn is_safe_path(path):
    if starts_with(path, "/docs/"):
        return true
    else:
        return false

say is_safe_path("/docs/lesson-16")
say is_safe_path("/etc/passwd")
```

မျှော်လင့်ရမည့် output:

```text
true
false
```

name တစ်ခု အလွတ် မဖြစ်ဖို့နဲ့ အလျား မရှည်လွန်းဖို့လည်း စစ်နိုင်ပါတယ်။

```zepa
fn check_name(name):
    if len(name) == 0:
        return "empty name"
    else:
        return "ok"

say check_name("")
say check_name("Aung")
```

မျှော်လင့်ရမည့် output:

```text
empty name
ok
```

validation ကို စောစော လုပ်တာက နောက်ပိုင်း error တွေကို ကာကွယ်ပေးပါတယ်။
မမှန်တဲ့ input ကို လက်ခံပြီး ဆက်လုပ်တာထက် စောစော ငြင်းပယ်တာ ပိုကောင်းပါတယ်။

## အဖြစ်များသော အမှားများ

- **AI code ကို မဖတ်ဘဲ run ခြင်း** — အရင် ဖတ်ပါ၊ မသေချာရင် `ZEPA_UNTRUSTED=1` သုံးပါ။
- **`[permissions]` ရေးထားရင် လုံခြုံပြီ ထင်ခြင်း** — proposed သာ ဖြစ်ပြီး
  enforce မလုပ်ရသေးပါ။
- **secret ကို code ထဲ တိုက်ရိုက် ရေးခြင်း** — code မျှဝေမိရင် secret ပါ ပါသွားပါမယ်။
- **input ကို မစစ်ဘဲ သုံးခြင်း** — path နဲ့ name လို input တိုင်းကို အရင် စစ်ပါ။
- **error ကို လျစ်လျူရှုခြင်း** — restricted mode error က ကာကွယ်မှု လက္ခဏာပါ။
- **trusted/untrusted ကို မခွဲခြင်း** — အရင်းအမြစ် မသိရင် untrusted လို့ သတ်မှတ်ပါ။

## လေ့ကျင့်ခန်း

1. path က `"/images/"` နဲ့ စမှသာ `true` ပြန်ပေးတဲ့ function ရေးပါ။
2. name အလျား 20 ထက် ရှည်ရင် `"too long"` ပြန်ပေးတဲ့ စစ်ဆေးမှု ထည့်ပါ။
3. ကိုယ့်စက်မှာ `ZEPA_UNTRUSTED=1` နဲ့ သေးငယ်တဲ့ program တစ်ခု run ကြည့်ပါ။
4. `[permissions]` manifest က ဘာလို့ အားမကိုးရသေးလဲ ကိုယ့်စကားနဲ့ ရေးပါ။
5. secret တွေကို code ထဲ မထည့်ဘဲ ဘယ်လို သိမ်းသင့်လဲ စဉ်းစားရေးပါ။

## အကျဉ်းချုပ်

- မသိတဲ့ code ကို untrusted လို့ သတ်မှတ်ပြီး `ZEPA_UNTRUSTED=1` နဲ့ run ပါ။
- `[permissions]` manifest က proposed သာ ဖြစ်ပြီး enforce မလုပ်ရသေးပါ။
- ကိုယ့် code ထဲမှာလည်း `starts_with()` နဲ့ `len()` သုံးပြီး input စစ်ပါ။
- secret ကို code ထဲ ဘယ်တော့မှ တိုက်ရိုက် မရေးပါနဲ့။

## နောက်သင်ခန်းစာ

နောက်သင်ခန်းစာမှာ မကြာခဏ မေးလေ့ရှိတဲ့ မေးခွန်းတွေကို စုစည်းဖြေကြားပါမယ်။

[နောက်: 17. FAQ](17-faq.md)
