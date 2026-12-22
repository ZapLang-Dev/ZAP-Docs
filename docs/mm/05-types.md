# 5. Types

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI က
> Rust reference (`self_hosted=false`)၊ type inference က **partial** ပါ —
> ဒီအခန်းက ဒီနေ့ စစ်နေတဲ့ annotated surface ကို သင်ပြီး inference ကန့်သတ်
> ရှိတဲ့နေရာ မှတ်သားမယ်။

Value တိုင်းမှာ *kind* ရှိတယ် — number, text, bool, list, map စသဖြင့်။
Type checker က အဲ့ kind တွေသုံးပြီး run time မှာ fail မယ့် program တွေကို
program မrun ခင် reject လုပ်တယ်။ ဒီအခန်းမှာ annotate နည်း၊ checker က
ဘာ infer လုပ်လဲ၊ type diagnostic ဖတ်နည်း၊ လက်ရှိ limit တွေ ပါတယ်။

## 5.1 Type ဘာလို့ လိုလဲ

Failure နှစ်ခု နှိုင်းယှဉ်ပါ —

```zepa
let total = 10 + "5"
```

Check မရှိရင် ဒီကြောင်း execute လုပ်တဲ့အခါ — run အရှည်ကြီးထဲ နက်နက်မှာ
ဖြစ်နိုင်တယ် — fail မယ်။ Check ရှိရင် `zepa check` က ဘာမှ မrun ခင်
location နဲ့ ချက်ချင်း ပြောမယ်။ Type က error ကို အစောဆုံး၊ အစျေးအပေါဆုံး
နေရာကို ရွေ့ပေးတယ်။

## 5.2 Variable annotate ခြင်း

နာမည်နောက်မှာ `:` ခြားပြီး kind ရေးပါ —

```zepa
let value: number = 1 + 2
let title: text = "Zepa"
let ready: bool = true
say value
say title
say ready
```

Checker က right-hand side က annotation နဲ့ ကိုက်မကိုက် စစ်တယ်။
ဒါကို reject လုပ်မယ် —

```zepa
let value: number = "two"   # type error: text is not a number
```

Annotation က drift မဖြစ်နိုင်တဲ့ documentation ပါ — code ပြောင်းလို့
annotation မှားသွားရင် comment လိမ်မနေဘဲ check fail မယ်။

## 5.3 Function annotate ခြင်း

Parameter နဲ့ return kind နှစ်ခုလုံး annotate နိုင်တယ်၊ `->` က return kind
စတယ် —

```zepa
fn double(value: number) -> number:
    return value * 2

fn quad(value: number) -> number:
    return double(double(value))

let result: number = quad(3) + 2
say result
```

Output —

```text
14
```

Annotation ရှိရင် call site က အမှားတွေ ဖမ်းမိတယ် —

```zepa
fn need_number(value: number) -> number:
    return value + 1

let answer: number = need_number("bad")   # type error at the call
```

Result သုံးပုံ အမှားလည်း ဖမ်းမိတယ် —

```zepa
fn double(value: number) -> number:
    return value * 2

let label: text = double(3)   # type error: number is not text
```

Function boundary ကို အရင် annotate ပါ — parameter/return က caller/callee
နားလည်မှု လွဲတဲ့နေရာပါ။ Function အတိုထဲက local တွေက annotation
မလိုတာ များတယ်။

## 5.4 Collection type တွေ

`list<T>` က element အကုန် `T` ဖြစ်တဲ့ list၊ `map<K, V>` က key kind `K`၊
value kind `V` —

```zepa
let values: list<number> = [10, 20, 30]
let second: number = values[1]

let grid: list<list<number>> = [[1, 2], [7, 8]]
let cell: number = grid[1][0]

let scores: map<text, number> = {"zepa": 42}
let score: number = scores["zepa"]

say second
say cell
say score
```

Output —

```text
20
7
42
```

Element kind က indexing ကနေတဆင့် ပျံ့တယ်၊ ဒါတွေကို reject လုပ်မယ် —

```zepa
let values: list<number> = [1, 2]
let first: text = values[0]          # type error

let scores: map<text, number> = {"zepa": 42}
let label: text = scores["zepa"]      # type error
```

Uniform kind annotate ထားတဲ့နေရာမှာ mixed-kind list literal လည်း error ပါ။
Heterogeneous data တကယ်လိုရင် mixed list မဟုတ် map (record) အဖြစ်
model လုပ်ပါ — ပုံစံက reader/checker နှစ်ခုလုံးအတွက် ပိုရှင်းမယ်။

## 5.5 Option နဲ့ result

Kind နှစ်ခုက "maybe" နဲ့ "either" ကို explicit ကိုယ်စားပြုတယ် —

```zepa
let maybe: option<number> = some(7)
let outcome: result<number> = ok(1)
```

- `option<T>` က `some(value)` သို့မဟုတ် empty option။ Helper —
  `option_is_some(...)`, `option_is_none(...)`။
- `result<T>` က `ok(value)` သို့မဟုတ် `err(...)` နဲ့ ဆောက်တဲ့ error value၊
  `is_error(...)` က ဘယ်ဟာ ကိုင်ထားလဲ စစ်တယ်။

Annotation ကို constructor argument နဲ့ စစ်တယ် —

```zepa
let maybe: option<number> = some("zepa")   # type error: text in option<number>
```

`none`-or-value နဲ့ sentinel number ထက် `option`/`result` ကို ဦးစားပေးပါ —
kind ကိုယ်တိုင်က caller ကို "ဒါ ပျောက်နိုင်တယ် / fail နိုင်တယ်" ပြောပြီး
checker က payload kind ကို ရိုးသားအောင် ထိန်းတယ်။

## 5.6 Conditional expression

`if ... then ... else ...` expression က value ထုတ်ပြီး branch နှစ်ခုလုံး
kind တူရမယ် —

```zepa
let value: number = if true then 1 else 2
say value
```

Output —

```text
1
```

Branch တစ်ခု text၊ တစ်ခု number ဆို annotation check က reject မယ်။
(Branch တစ်ခုစီမှာ statement အများကြီး လိုရင် အခန်း ၂ statement-form
`if:` block က ကိရိယာပါ။)

## 5.7 Generics အတိုချုပ်

Function တချို့က kind တိုင်းအတွက် အလုပ်လုပ်တယ်။ Identity function က
classic example — ဝင်တာ ထွက်တာ kind တူတူပဲ —

```zepa
let numeric: number = identity(1)
let textual: text = identity("zepa")
```

Checker က call ကနေတဆင့် kind ကို track လုပ်တယ် — `identity(1)` number၊
`identity("zepa")` text၊ တစ်ခုခုကို annotation မှားထဲ assign ရင် error။
Generic *constraint* (ဥပမာ "နှိုင်းယှဉ်လို့ရတဲ့ kind တိုင်း") က ကန့်သတ်
ရှိနေဆဲ — 5.9 ကြည့်ပါ။

## 5.8 Type diagnostic ဖတ်နည်း

Project ပေါ် checker run ပါ —

```bash
zepa check
```

Type failure က human ပုံစံမှာ location/message ပြောတယ်၊ machine ပုံစံ
(`zepa check --json`) မှာ stable code (`ZEPA-TYPE-001`)၊ kind `TypeError`၊
severity, file, line, column နဲ့ JSON အဖြစ် တူညီတဲ့ အချက်အလက်ပဲ။
Diagnostic ကို ဒီအစဉ်နဲ့ ဖတ်ပါ —

1. **Location** — ဘယ် line/column လဲ။ Error က အဲ့မှာ သို့မဟုတ် အဲ့မှာ
   သုံးတဲ့ value ထုတ်တဲ့ကြောင်းမှာ များတယ်။
2. **Expected vs actual** — annotation/boundary kind vs value kind။
3. **Source မှာ ပြင်** — value သို့မဟုတ် annotation၊ မှားတဲ့ဟာ ပြင်ပါ။
   Annotation အကုန် ဖျက်ပြီး checker ကို တိတ်အောင် မလုပ်ပါနဲ့၊ အစော
   located error ကို နောက် unlocated error နဲ့ လဲတာပါ။

Exit code — check pass ရင် `0`၊ diagnostic ရှိရင် non-zero။ Script/CI က
exit code ပေါ် gate လုပ်ရမယ်။

## 5.9 လက်ရှိ limit တွေ (honest boundary)

v2.11.19 မှာ type inference က partial၊ corpus-bounded ပါ —

- Annotated boundary (variable, parameter, return, collection,
  option/result) တွေကို အပေါ်ကလို စစ်တယ်။
- Unannotated code ကို inference ရောက်တဲ့နေရာ စစ်ပေမယ့် ပုံစံတချို့ —
  အထူးသဖြင့် closure, class, imported-module case တချို့နဲ့ generic
  constraint — က အပြည့် infer မလုပ်နိုင်သေးဘူး၊ လူက မှန်တာ မြင်ပေမယ့်
  reject ဖြစ်နိုင်တယ်။
- မှန်တယ်ထင်တာကို checker reject ရင် boundary မှာ annotation အရင်
  ထည့်ပါ၊ ဒါလည်း reject ဆို known limit ထိတာ ဖြစ်နိုင်တယ်။ တိုက်မနေဘဲ
  ပုံစံ ရိုးရှင်းအောင် လုပ်ပါ (named function ထုတ်၊ collection annotate)၊
  လက်ရှိ status အတွက် spec အခန်း စစ်ပါ။

ဒါက compiler-maturity အလုပ်ပါ — parser, inference, typed IR, diagnostics
parity ကို conformance gate တစ်ခုစီနောက်မှာ အဆင့်လိုက် generalize
လုပ်နေတယ်။ ဒီနေ့ ရေးတဲ့ annotation တွေက inference ကောင်းလာတာနဲ့အမျှ
valid ဆက်ဖြစ်နေမယ်။

## 5.10 Pitfall တွေ

- **အကုန် annotate ခြင်း —** noise က signal ဖုံးတယ်။ Boundary annotate ပါ၊
  သက်တမ်းတို local တွေကို သူ့ဘာသာ ပြောပါစေ။
- **Error "ပြင်"ဖို့ annotation ဖျက်ခြင်း —** error က run time ရွေ့သွားတယ်။
  Value ပြင်ပါ သို့မဟုတ် annotation မှားတာ — သိသိနဲ့ — လက်ခံပါ။
- **Mixed list —** `list<number>` မျှော်တဲ့နေရာ `[1, "two"]` fail တယ်။
  Heterogeneous data အတွက် map/record သုံးပါ။
- **`none` ကို ယုံခြင်း —** `none`-or-value return က caller တိုင်းကို စစ်ဖို့
  မှတ်မိစေတယ်။ `option<T>` က အဲ့တာဝန်ကို kind ထဲ ထည့်တယ်။
- **Full inference မှန်းခြင်း —** unannotated program reject ဖြစ်ရင် program
  မှားတယ်လို့ မဆုံးဖြတ်ခင် annotate ပါ (5.9)။

## 5.11 လေ့ကျင့်ခန်း

1. `fn area(width: number, height: number) -> number` annotate ပြီး text
   argument နဲ့ call ပါ။ Diagnostic ဖတ်ပြီး call ပြင်ပါ။
2. `let prices: list<number> = [5, 15, 25]` နဲ့ annotated parameter/return
   ပါတဲ့ `total` function ကြေညာပါ။ `zepa check` နဲ့ စစ်ပါ။
3. User ကို `map<text, text>` model လုပ်ပြီး age number သိမ်းကြည့်ပါ။
   Checker ဘာပြောလဲ၊ age ကို ရိုးသားအောင် ဘယ်လို model လုပ်မလဲ။
4. တွေ့တဲ့ score အတွက် `some(...)`၊ မဟုတ်ရင် empty option ပြန်ပေးတဲ့
   `option<number>` return function ရေးပါ။ `option_is_some`/`option_is_none`
   နဲ့ path နှစ်ခုလုံး test ပါ။
5. အခန်း ၄ program တစ်ခုယူပြီး `zepa check` diagnostic မရှိဘဲ pass တဲ့အထိ
   boundary annotation ထည့်ပါ။

## 5.12 အကျဉ်းချုပ်

- Annotation (`let x: number`, `fn f(a: number) -> number`) က စစ်ထားတဲ့
  documentation ပါ၊ ချိုးဖောက်ရင် location ပါတဲ့ `TypeError` diagnostic။
- `list<T>`, `map<K, V>`, `option<T>`, `result<T>` က element/payload kind ကို
  indexing/constructor ကနေတဆင့် သယ်တယ်။
- Conditional expression branch တွေ kind တူရမယ်။
- v2.11.19 မှာ inference partial — boundary annotate ပါ၊ limit ထိတဲ့ ပုံစံ
  ရိုးရှင်းအောင် လုပ်ပါ၊ script ကို `zepa check` exit code ပေါ် gate ပါ။

နောက် — control flow အသေးစိတ် (အခန်း ၆)၊ ပြီးရင် modules, classes, errors။
