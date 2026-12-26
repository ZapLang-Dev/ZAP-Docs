# 6. Control Flow

Control flow ဆိုတာ program က *ဆုံးဖြတ်* ပြီး *ထပ်လုပ်* တဲ့နည်းပါ — condition
မှန်မှ block ကို run မယ်၊ item တိုင်းအတွက် တစ်ခါ run မယ်၊ ဒါမှမဟုတ်
တစ်ခုခု ပြောင်းတဲ့အထိ ဆက်လုပ်မယ်။ ဒီသင်ခန်းစာမှာ `if` / `else`၊ `and`၊
`or`၊ `not`၊ `for`၊ `while`၊ `break`၊ `continue` ပါမယ်။

## 6.1 Syntax အကျဉ်း

Block header တိုင်း `:` နဲ့ ဆုံးပြီး body ကို အောက်မှာ indent လုပ်ရတယ်။

```zepa
if condition:
    say "yes"
else:
    say "no"

for item in list_or_range:
    say item

while condition:
    say "again"
```

Condition ဆိုတာ `true` ဒါမှမဟုတ် `false` ဖြစ်တဲ့ expression ပါ၊ များသောအားဖြင့်
`score >= 50`၊ `name == "zepa"` လို နှိုင်းယှဉ်ချက်ပါ။ `and` (နှစ်ခုလုံး မှန်)၊
`or` (အနည်းဆုံး တစ်ခု မှန်)၊ `not` (ပြောင်းပြန်) နဲ့ ပေါင်းနိုင်တယ်။

## 6.2 if / else နဲ့ ရွေးချယ်ခြင်း

Score သိမ်းပါ၊ စစ်ပါ၊ message နှစ်ခုထဲက တစ်ခု print ပါ။ `score` ပြောင်းပြီး
ပြန် run ရင် နောက် branch ကို မြင်ရမယ်။

```zepa
let score = 72

if score >= 50:
    say "pass"
else:
    say "try again"
```

Output:

```text
pass
```

ရလဒ် သုံးခုနဲ့အထက်ဆို `else` block ထဲမှာ `if` ထပ်ထည့်ပါ။ အတွင်း block ကို
တစ်ဆင့် ထပ် indent လုပ်ပါ —

```zepa
let score = 72

if score >= 80:
    say "great"
else:
    if score >= 50:
        say "pass"
    else:
        say "try again"
```

Output:

```text
pass
```

ပထမဆုံး မှန်တဲ့ condition က အနိုင်ရပြီး ကျန်တာ ကျော်သွားတယ်။ `elif` chain က master (v2.13.0, မထွက်သေး) မှာ အလုပ်လုပ်တယ်၊ v2.12.0 မှာ nested ပုံစံ သုံးပါ။

Logic စကားလုံးတွေနဲ့ `if` တစ်ခုက နှစ်ခု တစ်ပြိုင်နက် စစ်နိုင်တယ် —

```zepa
let age = 20
let has_ticket = true

if age >= 18 and has_ticket:
    say "enter"
else:
    say "wait"

if not has_ticket:
    say "buy a ticket first"
```

Output:

```text
enter
```

ဒုတိယ `if` က ဘာမှ print မလုပ်ဘူး၊ `not has_ticket` က `false` မို့ပါ။

## 6.3 for နဲ့ ထပ်လုပ်ခြင်း

`for x in range(n):` က `x` ကို `0, 1, 2, ...` လို့ `n` မပါဘဲ ရေတွက်ပြီး
ထပ်လုပ်တယ်။ ဒီဥပမာက 0 ကနေ 4 အထိ ပေါင်းတယ် —

```zepa
let total = 0

for i in range(5):
    total = total + i

say total
```

Output:

```text
10
```

`total` က 0၊ 1၊ 3၊ 6၊ ပြီးတော့ 10 ဖြစ်လာတယ်။ Update ကို
`total = total + i` လို့ အပြည့်ရေးပါ၊ `+=` အတိုကောက် ရှိတယ်လို့ မယူဆပါနဲ့။

`for` က list ကိုလည်း တိုက်ရိုက် လျှောက်ပြီး item တိုင်းကို အစဉ်လိုက် ပေးတယ် —

```zepa
let names = ["aye", "bo", "chit"]

for name in names:
    say upper(name)
```

Output:

```text
AYE
BO
CHIT
```

## 6.4 while၊ break၊ continue နဲ့ ထပ်လုပ်ခြင်း

ထပ်လုပ်ရမယ့် အကြိမ်ရေ ကြိုမသိရင် `while` သုံးပါ။ Condition ကို ထပ်လုပ်တိုင်း
အရင် စစ်လို့ အတွင်းက တစ်ခုခုက နောက်ဆုံးမှာ false ဖြစ်အောင် လုပ်ရမယ် —

```zepa
let count = 3

while count > 0:
    say count
    count = count - 1

say "go"
```

Output:

```text
3
2
1
go
```

Loop ထဲမှာ `continue` က နောက်တစ်ကြိမ်ကို ကျော်ပြီး `break` က loop ကနေ
ချက်ချင်း ထွက်တယ်။ ဒါက list ရှာပြီး ပထမဆုံး ကိုက်တာမှာ ရပ်တယ် —

```zepa
let scores = [40, 55, 90, 61]

for score in scores:
    if score < 50:
        continue
    say score
    if score >= 90:
        break
```

Output:

```text
55
90
```

40 ကို ကျော်တယ်၊ 55 နဲ့ 90 print တယ်၊ ပြီးတော့ `break` က 61 မရောက်ခင်
loop ကို ရပ်တယ်။

## 6.5 အဖြစ်များတဲ့ အမှားများ

- **Colon မေ့ခြင်း:** `:` မပါတဲ့ `if score >= 50` က syntax error ပါ။
  `if`၊ `else`၊ `for`၊ `while` header တိုင်း `:` နဲ့ ဆုံးရမယ်။
- **Indentation မှားခြင်း:** `if` နဲ့ တန်းတူ မျဉ်းက block အပြင်ဘက်မှာ
  ရှိပြီး အမြဲ run တယ်။
- **`==` အစား `=`:** `=` က တန်ဖိုး သိမ်းတယ်၊ `==` က နှိုင်းယှဉ်တယ်။
  `if name == "zepa":` လို့ ရေးပါ။
- **အဆုံးမရှိ `while`:** အတွင်းက ဘာမှ condition ကို မပြောင်းရင် loop
  ဘယ်တော့မှ မဆုံးဘူး။
- **တီထွင်ထားတဲ့ keyword:** `match`၊ string interpolation မရှိဘူး။
  `elif` က master/v2.13.0 ပဲ၊ v2.12.0 မှာ `if` nest လုပ်ပါ။

## 6.6 လေ့ကျင့်ခန်း

1 ကနေ 10 အထိ print လုပ်တဲ့ program ရေးပါ၊ ဒါပေမယ့် 3 အောက်ဆို `"skip"`
print ပြီး 7 print ပြီးရင် ရပ်ပါ။ `for`၊ `continue`၊ `break` သုံးပါ။
မျှော်လင့်တဲ့ output —

```text
skip
skip
3
4
5
6
7
```

Hint: `range(10)` ကို loop လုပ်ပြီး 1 ပေါင်းပါ။

## 6.7 အနှစ်ချုပ်

- `if condition:` / `else:` က block ရွေးတယ်၊ ရလဒ်လှေကားအတွက် `else`
  ထဲမှာ `if` nest လုပ်ပါ။
- `and`၊ `or`၊ `not` က condition ပေါင်းတယ်၊ `==` က နှိုင်းယှဉ်ပြီး
  `=` က သိမ်းတယ်။
- `for x in range(n):` က 0 ကနေ ရေတွက်တယ်၊ `for item in list:` က
  item တွေ လျှောက်တယ်။
- `while condition:` က condition false ဖြစ်တဲ့အထိ ထပ်လုပ်တယ် — အတွင်းက
  တစ်ခုခု ပြောင်းဖို့ သေချာပါစေ။
- `continue` က တစ်ကြိမ် ကျော်တယ်၊ `break` က loop ကနေ ချက်ချင်း ထွက်တယ်။

[← Previous: 5. Types](05-types.md) · [Next: 7. Modules →](07-modules.md)

> **Honesty note:** Zepa v2.12.0 က acceptance-contract scope အတွင်း B4
> certified ပါ၊ parser၊ type inference၊ typed IR က partial ဖြစ်နေဆဲ၊
> shipped CLI က Rust reference (`self_hosted=false`) ပါ။ ဒီမှာ မပြထားတဲ့
> `elif` က master/v2.13.0 (မထွက်သေး) မှာ ပါပြီ၊ ကျန် syntax စစ်ပါ။
