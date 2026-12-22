# 3. Variables and Values

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI က
> Rust reference (`self_hosted=false`)၊ parser/type/typed IR partial။

Program တွေက *value* တွေနဲ့ တွက်ပြီး *name* တွေအောက်မှာ မှတ်တယ်။
ဒီအခန်းမှာ `let` နဲ့ ချည်တာ၊ reassignment၊ core value kind တွေ၊
list/map၊ name ဘယ်မှာ မြင်ရလဲ ဆုံးဖြတ်တဲ့ scope စည်းမျဉ်းတွေ ပါတယ်။

## 3.1 `let` နဲ့ နာမည် ချည်ခြင်း

```zepa
let name = "Zepa"
let count = 1
say name
say count
```

Output —

```text
Zepa
1
```

`let name = value` က right-hand side ကို evaluate လုပ်ပြီး `name` နဲ့
ချည်တယ်။ အဲ့နောက် `name` ပေါ်တဲ့နေရာတိုင်း အဲ့ value ကို ကိုယ်စားပြုတယ်။

နာမည်ပေးနည်း —

- Lowercase + underscore သုံး — `lessons_done`, `total_price`။
- Case-sensitive — `count` နဲ့ `Count` မတူဘူး။
- Kind မဟုတ် value *အဓိပ္ပာယ်* ကို ပြောတဲ့ နာမည်ရွေး — `price` က
  `number1` ထက် ကောင်းတယ်။

## 3.2 Reassignment

ချည်ပြီးသား နာမည်ကို plain `=` နဲ့ value အသစ် ပေးနိုင်တယ် —

```zepa
let count = 1
count = count + 1
count = count + 1
say count
```

Output —

```text
3
```

`count = count + 1` ကို ဒီလို ဖတ်ပါ — *old* value နဲ့ `count + 1` တွက်၊
ရလဒ်ကို `count` အောက် ပြန်သိမ်း။ Equation မဟုတ် update ပါ။

မချည်ထားတဲ့ နာမည်ကို reassign လုပ်လို့ မရဘူး၊ `let` မတိုင်ခင် နာမည်
သုံးလို့ မရဘူး။ နှစ်ခုလုံး location ပါတဲ့ error ပါ — Zepa က variable ကို
တိတ်တိတ် မဖန်တီးဘူး။

## 3.3 Core value kind တွေ

```zepa
let whole = 42              # number (integer-valued)
let price = 9.5             # number (fractional)
let title = "Zepa"           # text
let ready = true            # bool: true or false
let nothing = none          # none: the absence of a value
let scores = [10, 20, 30]   # list
let user = {"name": "Aye", "age": 30}   # map
```

- **number** — `+ - * / %` arithmetic၊ `< <= > >= == !=` comparison။
  Division/remainder က runtime numeric semantics အတိုင်းပါ၊ fractional
  formatting အတိအကျ အရေးကြီးရင် test လုပ်ပါ — တခြား language printing
  စည်းမျဉ်း မမှန်းပါနဲ့။
- **text** — double quote၊ `+` နဲ့ ဆက်။ Builtin — `len(text)`,
  `starts_with(text, prefix)`, `ends_with(text, suffix)`,
  `substring(text, start, length)`, `upper(text)`။
- **bool** — `true`/`false`၊ `and`, `or`, `not` နဲ့ ပေါင်း။
- **none** — "ဒီမှာ ဘာမှမရှိ" ဆိုတဲ့ တကယ့် value၊ `== none` နဲ့ နှိုင်းယှဉ်။
- **list** — ordered၊ index `0` က စ — `scores[0]` က `10`၊ `len(scores)` က `3`။
- **map** — key/value၊ key နဲ့ ဖတ် — `user["name"]` က `"Aye"`။

```zepa
let title = "Zepa"
say len(title)
say starts_with(title, "Z")
say upper(title)

let scores = [10, 20, 30]
say scores[0] + scores[2]
say len(scores)
```

Output —

```text
3
true
ZEPA
40
3
```

## 3.4 List တွေနဲ့ အလုပ်လုပ်ခြင်း

List က concatenation နဲ့ ကြီးတယ် — old list ထိန်းချင်ရင် in-place mutate
မလုပ်ဘဲ list အသစ် ဆောက်ပါ —

```zepa
let tasks = []
tasks = tasks + ["learn zepa"]
tasks = tasks + ["build a sample"]
say len(tasks)
say tasks[1]
```

Output —

```text
2
build a sample
```

အဆုံးကျော် index က `none` မဟုတ် error ပါ —

```zepa
let xs = [1, 2]
say xs[5]    # error: index out of range
```

Size ကြိုမသိရင် `len` နဲ့ guard လုပ်ပါ —

```zepa
let xs = [1, 2]
let i = 5
if i < len(xs):
    say xs[i]
else:
    say "no such item"
```

Nested list ပုံမှန်အတိုင်း — `grid[1][0]` က list-of-list ရဲ့ row 1 column 0။

## 3.5 Map တွေနဲ့ အလုပ်လုပ်ခြင်း

```zepa
let user = {"name": "Aye", "age": 30}
say user["name"]
say user["age"] + 1
say json(user)
```

Output —

```text
Aye
31
{"age": 30, "name": "Aye"}
```

- `json(value)` က **sorted key** နဲ့ compact JSON text ထုတ်တယ် —
  diff/store/send လုပ်လို့ရတဲ့ deterministic output။
- မရှိတဲ့ key ဖတ်တာ error ပါ။ Key ပျောက်နိုင်ရင် probe မလုပ်ဘဲ key အမြဲ
  ရှိအောင် data design လုပ်ပါ (empty ဆို `none` နဲ့)။
- Map က record/JSON object ကိုယ်စားပြုတယ်၊ map list က tabular data ပုံစံပါ —

```zepa
let tasks = [
    {"id": 1, "title": "learn zepa", "done": true},
    {"id": 2, "title": "build a sample", "done": false}
]
say tasks[0]["title"]
say tasks[1]["done"]
```

## 3.6 Scope — နာမည် ဘယ်မှာ နေလဲ

Block/function ထဲ ချည်ထားတဲ့ နာမည်က အဲ့ထဲမှာပဲ local ဖြစ်တယ် —

```zepa
let total = 10
if total > 5:
    let label = "big"
    say label
say total
# say label    # error: label is not visible out here
```

Top-level နာမည်တွေကို နောက် top-level code က မြင်ရတယ်။ Function
parameter/local က နောက်အခန်းမှာ၊ စည်းမျဉ်း တူတူပဲ — inner က outer ကို
ဖတ်နိုင်တယ်၊ outer က inner ကို မမြင်ရဘူး။ သံသယရှိရင် လိုအပ်တဲ့ အသေးဆုံး
scope ထဲမှာ ချည်ပါ။

## 3.7 Worked example — score summary

```zepa
let scores = [10, 20, 30, 40]
let total = 0
for score in scores:
    total = total + score
let summary = {"count": len(scores), "total": total}
say json(summary)
```

Output —

```text
{"count": 4, "total": 100}
```

အဆင့်လိုက် — `total` ကို `0` က စ၊ `for` loop က element တိုင်း လည်ပြီး
ပေါင်း၊ နောက်ဆုံး map ဆောက်ပြီး JSON print။ ဒီ accumulate-in-a-loop
pattern က real program တိုင်းနီးပါး ပါတယ်။

## 3.8 Pitfall တွေ

- **မချည်ခင် သုံးခြင်း —** `let x = ...` မတိုင်ခင် `say x` error။
- **`=` နဲ့ `==` ရောခြင်း —** `=` assign၊ `==` compare။ `if count = 3:` က
  comparison မဟုတ်ဘူး။
- **Index 1 က စခြင်း —** ပထမ element က `xs[0]`၊ နောက်ဆုံးက
  `xs[len(xs) - 1]`။
- **Missing map key —** key မရှိဘဲ `user["email"]` ဖတ်ရင် error၊
  `none` ပြန်မလာဘူး။
- **Text + number —** `"total: " + 100` type error။ သီးခြား print ပါ
  သို့မဟုတ် map ဆောက်ပြီး `json` သုံးပါ။

## 3.9 လေ့ကျင့်ခန်း

1. `width = 6`, `height = 7` ချည်ပြီး area နဲ့ perimeter print ပါ။
2. Price သုံးခု list လုပ်ပြီး first, last, `len` print ပါ။
3. Book map (`title`, `author`, `year`) လုပ်ပြီး `json` နဲ့ print ပါ။
   Run မလုပ်ခင် key order ခန့်မှန်းပါ။
4. 3.7 လို `for` loop + accumulator နဲ့ `[5, 15, 25]` ပေါင်းပါ။
5. 3.8 pitfall တိုင်း တစ်ခါစီ ဖြစ်အောင်လုပ်ပြီး diagnostic ဖတ်၊ ပြင်ပါ။

## 3.10 အကျဉ်းချုပ်

- `let` ချည်၊ `=` က ရှိပြီးသား နာမည် reassign၊ နာမည်က သုံးမတိုင်ခင် ရှိရမယ်။
- Core kind — number, text, bool, none, list, map။
- List index 0 က စ၊ out-of-range/missing-key read က error။
- `json(value)` က deterministic sorted-key output ပေးတယ်။
- Inner scope က outer ကို မြင်တယ်၊ ပြောင်းပြန် မဟုတ်ဘူး။

နောက် — [4. Functions](04-functions.md)။
