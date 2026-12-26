# 9. Errors

File ပျောက်တတ်တယ်၊ input က အဓိပ္ပာယ်မရှိတတ်တယ်။ ကောင်းတဲ့ program က
အဲ့အခါ ဘာဖြစ်မလဲ ကြိုဆုံးဖြတ်ထားတယ်။ ဒီသင်ခန်းစာမှာ `raise`၊
`try` / `except`၊ `assert` နဲ့ JSON data ကို လုံခြုံစွာ ဖတ်/ရေးတာ ပါမယ်။

## 9.1 Syntax အကျဉ်း

```zepa
try:
    risky_work()
except err:
    say err
```

- `try:` block ထဲက code က သာမန် run တယ်။
- အထဲမှာ error raise လုပ်ရင် execution က `except err:` ကို ခုန်သွားပြီး
  `err` မှာ error ရှိတယ်၊ ဒီမှာ `say err` နဲ့ print နိုင်တဲ့ message ပါ။
- ဘာမှ မမှားရင် `except` block ကို လုံးဝ ကျော်သွားတယ်။

Message နဲ့ error ကို ကိုယ်တိုင် raise လုပ်နိုင်တယ် —

```zepa
raise "age must not be negative"
```

မဖမ်းထားတဲ့ `raise` က program ကို ရပ်တယ်၊ `try` က ခေါ်သူကို တုံ့ပြန်ခွင့်
ပေးတယ်။

## 9.2 အဆင့်ဆင့်: စစ်၊ raise လုပ်၊ ဖမ်း

အဓိပ္ပာယ်မရှိတဲ့ input ကို ငြင်းတဲ့ function —

```zepa
fn check_age(age):
    if age < 0:
        raise "age must not be negative"
    return age
```

`try` ထဲမှာ ခေါ်ပါ၊ ကောင်းတဲ့တန်ဖိုး အရင်၊ ပြီးတော့ ဆိုးတဲ့တန်ဖိုး —

```zepa
try:
    say check_age(20)
    say check_age(-1)
    say "never reached"
except err:
    say "caught an error"
    say err

say "program continues"
```

Output:

```text
20
caught an error
age must not be negative
program continues
```

`check_age(20)` က 20 print တယ်။ `check_age(-1)` က raise လုပ်လို့ `try`
block ကျန်တာ ကျော်သွားပြီး control က `except` ကို ခုန်တယ်၊ `err` မှာ
message ရှိတယ်။ ပြီးရင် program က ဆက်သွားတယ်: ဖမ်းတာက ပြန်ကောင်းလာတာ၊
အစီရင်ခံရုံ မဟုတ်ဘူး။ (Build က print တဲ့ error ပတ်လည်မှာ စကားလုံး
ထပ်ထည့်ရင် version မှာ ပုံစံအတိအကျကို တစ်ခါ စစ်ပါ။)

## 9.3 assert: ကိုယ့်ယူဆချက်တွေ စစ်ခြင်း

`assert(condition, "message")` က အမြဲ မှန်ရမယ့် အချက်တွေ စစ်တယ်။
False ဆို program က message နဲ့ ရပ်တယ် —

```zepa
let scores = [10, 20, 30]
assert(len(scores) == 3, "expected three scores")
assert(scores[0] == 10, "first score is 10")
say "checks passed"
```

Output:

```text
checks passed
```

`assert` ကို programmer အမှားအတွက်၊ `raise` / `try` ကို input ဆိုးတာ၊
file ပျောက်တာလို မျှော်လင့်ထားတဲ့ ပြဿနာအတွက် သုံးပါ။ Assert ပစ်တာက
*code ပြင်ပါ*၊ ဖမ်းမိတဲ့ error က *အခြေအနေကို ကိုင်တွယ်ပါ* လို့ ဆိုလိုတယ်။

## 9.4 လက်တွေ့ဥပမာ: file ထဲက JSON

`json(value)` က JSON text လုပ်တယ်၊ `from_json(text)` က ပြန် parse လုပ်တယ်၊
`write_text(path, text)` က file ရေးတယ်၊ `read_text(path)` က ဖတ်တယ် —

```zepa
let task = {"id": 7, "title": "write docs"}
write_text("task.json", json(task))

let loaded = from_json(read_text("task.json"))
say loaded["id"]
say loaded["title"]
```

Output:

```text
7
write docs
```

Map က `task.json` ထဲမှာ JSON text ဖြစ်သွားတယ်၊ ဖတ်ပြီး parse လုပ်ရင်
map ပြန်ရပြီး key နဲ့ index လုပ်တယ်။ အခု error သိတဲ့ ပုံစံ —

```zepa
try:
    let text = read_text("missing.json")
    let data = from_json(text)
    say data["id"]
except err:
    say "could not load task"
    say err
```

File မရှိရင် `read_text` က raise လုပ်ပြီး parse က ဘယ်တော့မှ မrun ဘူး၊
JSON ပျက်နေရင် `from_json` က တူညီတဲ့ `except` ထဲ raise လုပ်တယ်။ Load
တစ်ခုလုံးပတ်လည်မှာ `try` တစ်ခု၊ fail ရင် ဘာဆိုလိုလဲ ဆုံးဖြတ်တဲ့ နေရာ
တစ်ခု။

အပြင် data က key တွေ မယုံခင် load ပြီးနောက် ပုံစံ စစ်ပါ —

```zepa
let task = {"id": 7, "title": "write docs"}
assert(task["id"] == 7, "task id round-trips")
say upper(task["title"])
```

Output:

```text
WRITE DOCS
```

## 9.5 အဖြစ်များတဲ့ အမှားများ

- **မဖမ်းဘဲ raise လုပ်ခြင်း:** မဖမ်းထားတဲ့ `raise` က program ရပ်တယ်။
  တွေ့တဲ့နေရာမှာ raise လုပ်ပြီး တုံ့ပြန်နိုင်တဲ့နေရာမှာ ဖမ်းပါ။
- **Error တွေ တိတ်တိတ် မျိုချခြင်း:** အလွတ် `except` က bug တွေ
  ဖုံးထားတယ်။ အနည်းဆုံး `say err` လုပ်ပါ။
- **User input အတွက် `assert` သုံးခြင်း:** assert က ကိုယ့်ယူဆချက်အတွက်။
  Input ဆိုးရင် ရှင်းပြပြီး ပြန်ကောင်းစေတဲ့ handler နဲ့ `raise` လုပ်ပါ။
- **မျက်စိမှိတ် index လုပ်ခြင်း:** `loaded["id"]` က key ရှိတယ်လို့
  ယူဆတယ်။ အပြင် data ရဲ့ ပုံစံ စစ်ပါ၊ ဒါမှမဟုတ် access ကို `try` နဲ့
  ပတ်ပါ။
- **Error type တီထွင်ခြင်း:** အတည်ပြုထားတဲ့ surface က
  `raise "message"` နဲ့ `except err:` ပါ။ Spec အတည်မပြုခင် နာမည်ပါ
  exception class၊ `except` clause အများကြီး မယူဆပါနဲ့။

## 9.6 လေ့ကျင့်ခန်း

`load_title(path)` ရေးပါ — file ဖတ်၊ `from_json` နဲ့ parse လုပ်၊
`"title"` field ပြန်ပေးပါ။ `"task.json"` (9.4 မှာ ဆောက်ထား) အတွက်
`try` ထဲမှာ ခေါ်ပြီး title print ပါ၊ ပြီးတော့ `"nope.json"` အတွက် ခေါ်ပြီး
crash မဖြစ်ဘဲ `except` block က `"no title"` print ပါ။ `task.json` မှာ
9.4 က task ရှိရင် မျှော်လင့်တဲ့ output —

```text
write docs
no title
```

Print မလုပ်ခင် title က `"write docs"` နဲ့ တူတာ assert လုပ်ပါ။

## 9.7 အနှစ်ချုပ်

- `raise "message"` က ပြဿနာ အချက်ပြတယ်၊ မဖမ်းရင် program ရပ်တယ်။
- `try:` / `except err:` က error ဖမ်း၊ `err` နဲ့ ချည်၊ program ကို
  ပြန်ကောင်းပြီး ဆက်သွားစေတယ်။
- `assert(condition, "message")` က ကိုယ့်ယူဆချက် ကာကွယ်တယ်၊ ပစ်ရင်
  code ပြင်ပါ။
- `json` / `from_json`၊ `read_text` / `write_text` က file ကနေ data
  အသွားအပြန် လုပ်တယ်၊ load ကို `try` နဲ့ ပတ်ပြီး index မလုပ်ခင် ပုံစံ
  စစ်ပါ။

[← Previous: 8. Classes](08-classes.md) · [Next: 10. Testing →](10-testing.md)


> **Master/v2.13.0:** `try` က runtime/builtin error (ဥပမာ `from_json` input မှား၊ division by zero) ကိုပါ ဖမ်းပြီး message ကို `err` မှာ bind လုပ်တယ်၊ resource-limit error ကတော့ ဆက် propagate ဖြစ်တယ်။ v2.12.0 မှာ `raise` ပဲ ဖမ်းနိုင်တယ်။

> **Honesty note:** Zepa v2.12.0 က acceptance-contract scope အတွင်း B4
> certified ပါ၊ parser၊ type inference၊ typed IR၊ diagnostics က partial
> ဖြစ်နေဆဲ၊ shipped CLI က Rust reference (`self_hosted=false`) ပါ။ Error
> message ပုံစံက build အလိုက် ကွဲနိုင်လို့ စကားလုံးအတိအကျ မမှီခိုခင်
> version မှာ တစ်ခါ အတည်ပြုပါ။
