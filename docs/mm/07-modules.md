# 7. Modules

Module ဆိုတာ main file က သုံးနိုင်တဲ့ function တွေပါတဲ့ နောက် Zepa file
တစ်ခုပါ။ ဒီသင်ခန်းစာက program ကို helper file `util.zp` နဲ့
`import "util.zp"` နဲ့ import လုပ်တဲ့ main file ခွဲပြမယ်။

## 7.1 Syntax အကျဉ်း

Module ဆိုတာ function definition တွေပါတဲ့ သာမန် Zepa file ပါ —

```zepa
fn shout(name):
    return upper(name)
```

နောက် file က အပေါ်ဆုံးမှာ တစ်ကြောင်းနဲ့ အဲ့ definition တွေ ယူလာတယ် —

```zepa
import "util.zp"
```

Import ပြီးရင် imported function တွေကို local function လိုပဲ နာမည်နဲ့
ခေါ်ပါ။ သင်ယူနေတုန်း module ကို main file ဘေးမှာ ထားပါ၊ နာမည်တစ်ခုတည်းနဲ့
ရှာတွေ့အောင်ပါ။

သတိ: shared function တွေမှာ `export` prefix ကို Zepa က လက်ခံလား
**အတည်မပြုရသေး** လို့ ဒီသင်ခန်းစာမှာ မသုံးဘူး။ Import ပြီးနောက် unknown
name လို့ build က ပြောရင် keyword မခန့်မှန်းခင် spec ကို စစ်ပါ။

## 7.2 အဆင့်ဆင့်: file နှစ်ခုပါ program

အရင် `util.zp` ဆောက်ပါ။ `upper(text)` က စာလုံးကြီးနဲ့ ပြန်ပေးပြီး
`starts_with(text, prefix)` က text က prefix နဲ့ စလား ဖြေတယ် —

```zepa
fn shout(name):
    return upper(name)

fn is_zepa(name):
    return starts_with(name, "zepa")
```

ပြီးရင် main file ဆောက်ပါ။ Module ကို import လုပ်ပြီး နာမည် list ကို
loop လုပ်ရင်း helper နှစ်ခုလုံး သုံးတယ် —

```zepa
import "util.zp"

let names = ["zepa", "aye", "zepa-two"]

for name in names:
    if is_zepa(name):
        say shout(name)
    else:
        say name
```

Output:

```text
ZEPA
aye
ZEPA-TWO
```

`"zepa"` နဲ့ `"zepa-two"` က `"zepa"` နဲ့ စလို့ အော်ပြီး print တယ်၊ `"aye"` က
မပြောင်းဘဲ print တယ်။ Main file က `upper` နဲ့ `starts_with` ကို လုံးဝ
မဖော်ပြဘူး — အဲ့အသေးစိတ်က module ထဲမှာ ရှိတယ်။

## 7.3 Module ထဲ ဘာထည့်ရမလဲ

ကောင်းတဲ့ module က ဆက်စပ်တဲ့ helper တွေ စုပြီး အသေးစိတ် ဖုံးထားတယ် —

- Text helper တွေ အတူတူ: စာလုံးကြီးလုပ်တာ၊ prefix စစ်တာ၊ နာမည်ညှိတာ။
- Number helper တွေ အတူတူ: စုစုပေါင်း၊ ပျမ်းမျှ၊ score grade။
- File တစ်ခုမှာ အကြောင်းအရာ တစ်ခု၊ အကြောင်းအရာနဲ့ နာမည်ပေးပါ:
  `util.zp`၊ `scores.zp`။

Main file ကို ဇာတ်လမ်းအဖြစ် ထားပါ — import၊ data စု၊ loop၊ print —
ထပ်လုပ်ရတဲ့ helper ကို module တစ်ခုမှာ တစ်ခါပဲ define လုပ်ပါ၊ ပြင်ဆင်ချက်က
နေရာတိုင်း ရောက်အောင်ပါ။

Module က data ပုံစံ helper လည်း ထားနိုင်တယ်။ ဒီမှာ `util.zp` က task map
ဆောက်တဲ့ function ရပြီး main file က key နဲ့ field ပြန်ဖတ်တယ် —

```zepa
fn make_task(id, title):
    return {"id": id, "title": title}
```

```zepa
import "util.zp"

let task = make_task(7, "write docs")
say task["id"]
say task["title"]
say len(task["title"])
```

Output:

```text
7
write docs
10
```

Map ပုံစံကို တစ်နေရာတည်းမှာ define လုပ်ထားတယ်၊ ပြောင်းရင် `make_task` နဲ့
ဖတ်သူတွေပဲ ဂရုစိုက်ရမယ်။

## 7.4 Module ကို သီးသန့် စမ်းခြင်း

Program ကြီးထဲမှာ မယုံခင် `assert(condition, "message")` နဲ့ စမ်းပါ —
condition false ဆို message နဲ့ ရပ်တယ် —

```zepa
import "util.zp"

assert(shout("zepa") == "ZEPA", "shout makes capitals")
assert(is_zepa("zepa-two"), "prefix check finds zepa")
assert(not is_zepa("aye"), "prefix check rejects aye")
say "all checks passed"
```

Output:

```text
all checks passed
```

Fail တဲ့ check က ပျက်တဲ့ helper ကို နာမည်တပ်ပြောတယ်။ သင်ခန်းစာ 10 က
ဒါကို ဆက်တည်ဆောက်မယ်။

## 7.5 အဖြစ်များတဲ့ အမှားများ

- **Quote မေ့ခြင်း:** `import util` မဟုတ်ဘဲ `import "util.zp"` လို့ ရေးပါ။
  Module ကို text path နဲ့ နာမည်ပေးတယ်။
- **File နာမည် ဒါမှမဟုတ် နေရာ မှားခြင်း:** `import "utils.zp"` က
  `util.zp` ကို မတွေ့ဘူး။ စာလုံးပေါင်း အတိအကျ ကိုက်ပြီး file တွေ
  အတူထားပါ။
- **သုံးပြီးမှ import လုပ်ခြင်း:** import ကို အပေါ်ဆုံးမှာ၊ ခေါ်တဲ့ code
  မတိုင်ခင် ထားပါ။
- **`export` prefix ခန့်မှန်းခြင်း:** အတည်မပြုရသေးတဲ့ syntax က syntax
  error ဖြစ်လာဖို့ စောင့်နေတာပါ။ ပြထားတဲ့အတိုင်း သာမန် `fn` သုံးပါ။
- **Module ကြီးတစ်ခု:** text၊ number၊ file အကုန်လုပ်တဲ့ file က ဘယ်သူ့ကိုမှ
  မကူညီဘူး။ အကြောင်းအရာအလိုက် ခွဲပါ။

## 7.6 လေ့ကျင့်ခန်း

`scores.zp` ဆောက်ပြီး `grade(score)` function ရေးပါ — 80 နဲ့အထက်ဆို
`"great"`၊ 50 နဲ့အထက်ဆို `"pass"`၊ မဟုတ်ရင် `"try again"` ပြန်ပေးပါ
(သင်ခန်းစာ 6 လို `else` ထဲမှာ `if` nest လုပ်ပါ)။ Main file မှာ import
လုပ်ပြီး `[90, 55, 30]` ထဲက score တိုင်းရဲ့ grade print ပါ။
မျှော်လင့်တဲ့ output —

```text
great
pass
try again
```

Boundary တိုင်းအတွက် `assert` တစ်ခု ထည့်ပါ: 80၊ 50၊ 49။

## 7.7 အနှစ်ချုပ်

- Module ဆိုတာ `fn` definition တွေပါတဲ့ Zepa file ပါ၊
  `import "util.zp"` က နောက် file ထဲ ယူလာတယ်။
- Imported function ကို နာမည်နဲ့ ခေါ်ပါ၊ import ကို အပေါ်ဆုံးမှာထားပြီး
  file နာမည် အတိအကျ ရေးပါ။
- Helper တွေကို အကြောင်းအရာအလိုက် စုပါ၊ file တစ်ခုမှာ တစ်ခု၊
  main file က ဇာတ်လမ်း ပြောတယ်။
- မယုံခင် `assert(condition, "message")` နဲ့ helper တွေ စမ်းပါ။
- `export` prefix က အတည်မပြုရသေး — မတီထွင်ပါနဲ့။

[← Previous: 6. Control Flow](06-control.md) · [Next: 8. Classes →](08-classes.md)

> **Honesty note:** Zepa v2.11.19 က acceptance-contract scope အတွင်း B4
> certified ပါ၊ parser၊ type inference (imported-module case တချို့အပါ)၊
> typed IR က partial ဖြစ်နေဆဲ၊ shipped CLI က Rust reference
> (`self_hosted=false`) ပါ။ Import ပုံစံ reject ခံရရင် boundary တွေမှာ
> annotate လုပ်ပြီး version အတွက် spec စစ်ပါ။
