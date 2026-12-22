# 14. Standard Library (Stdlib)

Standard library ဆိုတာ language နဲ့အတူ ပါလာတဲ့ အသင့်သုံး function တွေ စုစည်းထားတာ ဖြစ်ပါတယ်။
ကိုယ်တိုင် အစကနေ ပြန်ရေးစရာ မလိုဘဲ string, list, map နဲ့ JSON လို အခြေခံ အလုပ်တွေကို
အသင့်သုံး function ခေါ်ပြီး လုပ်နိုင်ပါတယ်။ ဒီသင်ခန်းစာမှာ stdlib ကို ဘယ်လို ဖတ်ရမလဲ၊
ဘယ်ဟာက တကယ် ရပြီးသား၊ ဘယ်ဟာက pending ဖြစ်နေသေးလဲ ဆိုတာကို ရိုးသားစွာ ခွဲခြားပြပါမယ်။

> **သတိ:** v2.11.19 မှာ stdlib catalog က 68 ခု ရှိပြီး docs မှာ ဖော်ပြထားတာက 71 ခု ဖြစ်နေပါတယ်။
> ဒီကွာဟချက်ကို ဖုံးကွယ်မထားပါဘူး — `upper`, `get`, `exists` သုံးခုက pending ဖြစ်နေဆဲပါ။

## ရည်မှန်းချက်

ဒီသင်ခန်းစာ ပြီးရင် သင် အောက်ပါတို့ကို လုပ်နိုင်ရပါမယ်။

- stdlib function တစ်ခုကို နာမည်၊ argument နဲ့ return value အလိုက် ဖတ်နိုင်မယ်။
- `len()`, `starts_with()`, `json()` တို့ကို ကိုယ့် code မှာ မှန်မှန်ကန်ကန် သုံးနိုင်မယ်။
- list နဲ့ map ကို stdlib function တွေနဲ့ တွဲသုံးနိုင်မယ်။
- catalog 68 နဲ့ docs 71 ကွာဟချက်နဲ့ pending function တွေကို နားလည်မယ်။
- မသေချာတဲ့ function ကို production code မှာ မသုံးခင် ဘယ်လို စစ်ရမလဲ သိမယ်။

## အဓိက အသုံးအနှုန်းများ

| အသုံးအနှုန်း | အဓိပ္ပာယ် |
| --- | --- |
| standard library (stdlib) | language နဲ့အတူ ပါလာတဲ့ အသင့်သုံး function စုစည်းမှု |
| catalog | တကယ် စာရင်းသွင်းထားတဲ့ stdlib function အရေအတွက် (လက်ရှိ 68) |
| argument | function ကို ပေးလိုက်တဲ့ input တန်ဖိုး |
| return value | function က ပြန်ပေးတဲ့ output တန်ဖိုး |
| pending | docs မှာ ပါပေမယ့် catalog မှာ အတည်မပြုရသေးတဲ့ အခြေအနေ |
| JSON | data ကို text အဖြစ် ဖလှယ်ဖို့ သုံးတဲ့ ပုံစံ |
| map | key နဲ့ value တွဲထားတဲ့ data ပုံစံ |
| list | အစဉ်လိုက် စီထားတဲ့ တန်ဖိုးများ စုစည်းမှု |

## အဆင့် ၁ — `len()` နဲ့ အရေအတွက် ရေတွက်ခြင်း

`len()` က string ရဲ့ အလျား ဒါမှမဟုတ် list ထဲက item အရေအတွက်ကို ပြန်ပေးပါတယ်။
အရင်ဆုံး list တစ်ခု ဆောက်ပြီး item ဘယ်နှခု ရှိလဲ စစ်ကြည့်ပါ။

```zepa
let lessons = ["install", "hello", "functions", "stdlib"]
say len(lessons)
say len("zepa")
```

မျှော်လင့်ရမည့် output:

```text
4
3
```

`len()` ရဲ့ return value က number ဖြစ်လို့ condition ထဲမှာလည်း တိုက်ရိုက် သုံးနိုင်ပါတယ်။
list အလွတ် ဖြစ်နေလား စစ်ချင်ရင် `len(items) == 0` လို့ ရေးနိုင်ပါတယ်။

## အဆင့် ၂ — `starts_with()` နဲ့ string စစ်ခြင်း

`starts_with()` က string တစ်ခုက သတ်မှတ်ထားတဲ့ အစပိုင်း စာသားနဲ့ စတင်လား ဆိုတာ စစ်ပေးပါတယ်။
path, command, file name တွေ စစ်တဲ့နေရာမှာ အသုံးဝင်ပါတယ်။

```zepa
fn check_path(path):
    if starts_with(path, "/docs/"):
        return "docs page"
    else:
        return "other page"

say check_path("/docs/stdlib")
say check_path("/home")
```

မျှော်လင့်ရမည့် output:

```text
docs page
other page
```

သတိထားရမှာက argument အစဉ် ဖြစ်ပါတယ် — အရင်က စစ်ချင်တဲ့ string အပြည့်၊
နောက်ကမှ အစပိုင်း စာသား ဖြစ်ရပါမယ်။ ပြောင်းပြန် ရေးမိရင် အဖြေ မှားပါလိမ့်မယ်။

## အဆင့် ၃ — map နဲ့ `json()` တွဲသုံးခြင်း

backend နဲ့ AI agent အလုပ်တွေမှာ data ကို JSON text အဖြစ် ပြောင်းရတာ မကြာခဏ လိုပါတယ်။
map တစ်ခု ဆောက်ပြီး `json()` နဲ့ ပြောင်းကြည့်ပါ။

```zepa
let course = {"name": "Zepa", "lesson": 14, "done": true}
say json(course)
```

မျှော်လင့်ရမည့် output (key အစဉ်က runtime အလိုက် ကွဲနိုင်ပါတယ်):

```text
{"name":"Zepa","lesson":14,"done":true}
```

list ထဲမှာ map တွေ ထည့်ထားတဲ့ ပုံစံကလည်း အတူတူပဲ အလုပ်လုပ်ပါတယ်။

```zepa
let users = [{"name": "Aung"}, {"name": "May"}]
say len(users)
say json(users)
```

မျှော်လင့်ရမည့် output:

```text
2
[{"name":"Aung"},{"name":"May"}]
```

## အဆင့် ၄ — pending function တွေကို သတိထားခြင်း

docs မှာ `upper`, `get`, `exists` တို့ကို ဖော်ပြထားပေမယ့် catalog 68 ထဲမှာ
အတည်မပြုရသေးပါဘူး။ ဆိုလိုတာက ဒီ function တွေကို သုံးတဲ့ code က
လက်ရှိ version မှာ အလုပ်လုပ်မယ်လို့ အာမမခံနိုင်သေးပါဘူး။

ဥပမာ `upper()` ရဲ့ ရည်ရွယ်ထားတဲ့ သုံးပုံက ဒီလိုပါ — ဒါပေမယ့် pending ဖြစ်နေလို့
စမ်းသပ်ကြည့်ဖို့သာ သုံးပြီး အရေးကြီးတဲ့ code မှာ မှီခိုမထားပါနဲ့။

```zepa
# pending: catalog မှာ အတည်မပြုရသေး
say upper("zepa")
```

ရည်ရွယ်ထားတဲ့ output က `ZEPA` ဖြစ်ပေမယ့် လက်ရှိ build မှာ error တက်နိုင်ပါတယ်။
error တက်ရင် အဲဒါ သင့်အမှား မဟုတ်ပါဘူး — catalog နဲ့ docs ကွာဟနေတဲ့ ကိစ္စ ဖြစ်ပါတယ်။

> **မှတ်ချက်:** function အသစ် သုံးတိုင်း အရင် သေးသေးလေး စမ်းရေးပြီး run ကြည့်ပါ။
> အလုပ်လုပ်မှ ကိုယ့် project ထဲ ထည့်ပါ။ ဒါက pending ကိစ္စတွေကနေ ကာကွယ်ပေးပါတယ်။

## အဖြစ်များသော အမှားများ

- **docs 71 လုံး ရပြီလို့ ထင်ခြင်း** — တကယ် catalog က 68 သာ ဖြစ်ပြီး 3 ခု pending ပါ။
- **`starts_with()` argument ပြောင်းပြန် ရေးခြင်း** — string အပြည့်ကို အရင် ပေးရပါမယ်။
- **`len()` ကို string အတွက်ပဲ ထင်ခြင်း** — list item အရေအတွက်အတွက်လည်း သုံးနိုင်ပါတယ်။
- **JSON key အစဉ်ကို အတိအကျ မျှော်လင့်ခြင်း** — key အစဉ်က runtime အလိုက် ကွဲနိုင်ပါတယ်။
- **မစမ်းဘဲ function အသစ် သုံးခြင်း** — သေးသေးလေး အရင် စမ်းတာက အချိန် သက်သာစေပါတယ်။
- **ကိုယ့်ဘာသာ function အသစ် တီထွင်ရေးခြင်း** — docs မှာ မရှိတဲ့ API ကို မှန်းပြီး မရေးပါနဲ့။

## လေ့ကျင့်ခန်း

1. သင်ခန်းစာ နာမည် 5 ခု ပါတဲ့ list ဆောက်ပြီး `len()` နဲ့ အရေအတွက် ထုတ်ပြပါ။
2. `starts_with()` သုံးပြီး file name က `"lesson-"` နဲ့ စရင် `"lesson file"`၊
   မဟုတ်ရင် `"other file"` ပြန်ပေးတဲ့ function ရေးပါ။
3. ကိုယ့်နာမည်၊ အသက်နဲ့ မြို့ ပါတဲ့ map ဆောက်ပြီး `json()` နဲ့ ထုတ်ပြပါ။
4. list အလွတ် ဖြစ်ရင် `"empty"`၊ item ရှိရင် item အရေအတွက် ထုတ်ပြတဲ့ code ရေးပါ။
5. `upper()` ကို စမ်းရေးပြီး သင့် build မှာ အလုပ်လုပ်လား မှတ်ထားပါ။
   မလုပ်ရင် ဘယ် error ပြလဲ ဆိုတာ မှတ်တမ်းတင်ထားပါ။

## အကျဉ်းချုပ်

- stdlib က အသင့်သုံး function တွေ ဖြစ်ပြီး `len()`, `starts_with()`, `json()` တို့ကို
  ဒီသင်ခန်းစာမှာ လက်တွေ့ သုံးကြည့်ခဲ့ပါတယ်။
- v2.11.19 မှာ catalog 68 နဲ့ docs 71 ကွာဟနေပြီး `upper`, `get`, `exists` က pending ပါ။
- function အသစ် သုံးတိုင်း အရင် စမ်းသပ်ပါ၊ docs မှာ မရှိတဲ့ API ကို မတီထွင်ပါနဲ့။
- shipped CLI က Rust reference ဖြစ်ဆဲဖြစ်ပြီး `self_hosted=false` ဖြစ်တာကိုလည်း
  နောက်သင်ခန်းစာတွေမှာ ဆက်ရှင်းပြပါမယ်။

## နောက်သင်ခန်းစာ

နောက်သင်ခန်းစာမှာ HTTP, JSON နဲ့ SQLite ကို backend အမြင်နဲ့ ဆက်လေ့လာပါမယ်။

[နောက်: 15. HTTP, JSON နှင့် SQLite](15-http-json-sqlite.md)
