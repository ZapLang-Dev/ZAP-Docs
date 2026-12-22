# 4. Functions

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI က
> Rust reference (`self_hosted=false`)၊ parser/type/typed IR partial။

Function တွေက computation ကို နာမည်အောက်မှာ ထုပ်ပိုးတယ်၊ ပြန်သုံးလို့၊
test လုပ်လို့၊ တစ်ချက်ကြည့် ဖတ်လို့ ရအောင်။ ဒီအခန်းမှာ define/call၊
parameter/return value၊ local scope၊ recursion၊ closure ပါတယ်။

## 4.1 Define နဲ့ call

```zepa
fn add(a, b):
    return a + b

say add(2, 3)
say add(10, 20)
```

Output —

```text
5
30
```

- `fn name(parameters):` က definition ဖွင့်တယ်၊ body indent လုပ်ထား။
- `return value` က call ကို အဆုံးသတ်ပြီး `value` ကို caller ဆီ ပြန်ပေးတယ်။
- Call `add(2, 3)` က `a = 2`, `b = 3` ချည်၊ body run၊ call expression
  တစ်ခုလုံး returned value *ဖြစ်သွား* တယ် — ပိုကြီးတဲ့ expression ထဲ
  နေနိုင်တယ် — `say add(2, 3) * 10` က `50` print တယ်။

Function တွေကို call လုပ်တဲ့ top-level code မတိုင်ခင် define ပါ၊ file ကို
အပေါ်ကနေ အောက် ဖတ်ရင် definition အရင်၊ သုံးတဲ့ program နောက် တွေ့ရမယ်။

## 4.2 Parameter တွေက local name

```zepa
fn greet(name):
    let message = "Hello, " + name
    return message

let name = "outside"
say greet("Zepa")
say name
```

Output —

```text
Hello, Zepa
outside
```

Function ထဲက parameter/`let` က local ပါ — spelling တူတဲ့ outer name ကို
shadow လုပ်ပြီး call ပြန်ရင် ပျောက်သွားတယ်။ Outer `name` မထိဘူး။ ဒီ
isolation က function ပြန်သုံးလို့ လုံခြုံစေတယ် — function က ရှိသမျှ global
ပေါ် မဟုတ် parameter ပေါ် မူတည်ရမယ်။

## 4.3 Value ပြန်ပေးခြင်းနဲ့ စောစော ပြန်ခြင်း

`return` က branch ထဲ ပေါ်ပြီး စောစော အဆုံးသတ်နိုင်တယ် —

```zepa
fn grade(score):
    if score >= 80:
        return "distinction"
    if score >= 50:
        return "pass"
    return "retry"

say grade(90)
say grade(60)
say grade(20)
```

Output —

```text
distinction
pass
retry
```

ဒီလို guard clause တွေက happy path ကို unindented ဖတ်ရလွယ်စေတယ်။
Value ပြန်ပေးတဲ့ function ရဲ့ path တိုင်း kind တူ value ပြန်ပေးရမယ်၊
`return` မပါဘဲ အဆုံးကျရင် `none` ရတယ်၊ "ဘာလို့ empty ဖြစ်နေတာလဲ"
bug ရဲ့ အဖြစ်များတဲ့ အကြောင်းပါ — အရင် စစ်ပါ။

## 4.4 Collection ပေါ် function တွေ

အခန်း ၃ accumulate pattern က ပြန်သုံးလို့ ရလာတယ် —

```zepa
fn total(scores):
    let sum = 0
    for score in scores:
        sum = sum + score
    return sum

fn summary(scores):
    return {"count": len(scores), "total": total(scores)}

say json(summary([10, 20, 30, 40]))
say json(summary([]))
```

Output —

```text
{"count": 4, "total": 100}
{"count": 0, "total": 0}
```

Empty-list case က special-case မလိုဘဲ အလုပ်လုပ်တာ သတိထားပါ — loop body
လုံးဝ မrun ဘူး။ Empty input ကို အမြဲ test ပါ — author တွေ မေ့တဲ့ case ပါ။

Function တွေက mutate မလုပ်ဘဲ collection အသစ်လည်း ဆောက်နိုင်တယ် —

```zepa
fn add_task(tasks, title):
    let next_id = len(tasks) + 1
    return tasks + [{"id": next_id, "title": title, "done": false}]

let tasks = []
tasks = add_task(tasks, "learn zepa")
tasks = add_task(tasks, "build a sample")
say json(tasks)
```

Output —

```text
[{"done": false, "id": 1, "title": "learn zepa"}, {"done": false, "id": 2, "title": "build a sample"}]
```

## 4.5 Recursion

Function က ကိုယ့်ကိုယ်ကို call နိုင်တယ်။ မဖြစ်မနေ နှစ်ခု — ရပ်တဲ့
*base case* နဲ့ call တိုင်း အဲ့ဆီ တိုးတက်မှု။

```zepa
fn fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

say fib(10)
say fib(15)
```

Output —

```text
55
610
```

Countdown ပုံစံ recursion —

```zepa
fn sum_to(n):
    if n == 0:
        return 0
    return n + sum_to(n - 1)

say sum_to(100)
```

Output —

```text
5050
```

Mutual recursion (function နှစ်ခု အပြန်အလှန် call) လည်း ရတယ် —

```zepa
fn is_even(n):
    if n == 0:
        return true
    return is_odd(n - 1)

fn is_odd(n):
    if n == 0:
        return false
    return is_even(n - 1)

say is_even(10)
say is_odd(10)
```

Output —

```text
true
false
```

Deep recursion က stack သုံးတယ်၊ input အရမ်းကြီးရင် accumulator နဲ့ loop
ကို ဦးစားပေးပါ။ Recursive function က base case ဘယ်တော့မှ မရောက်ရင်
တိတ်တိတ် အမြဲ run မနေဘဲ depth/stack error နဲ့ fail မယ် — အဲ့ခါ base case
နဲ့ step ကို အရင် စစ်ပါ။

## 4.6 Closure — မှတ်မိတဲ့ function တွေ

Function တစ်ခုထဲ define ထားတဲ့ function က outer local တွေကို capture
လုပ်တယ် —

```zepa
fn make_counter():
    let count = 0
    fn inc():
        count = count + 1
        return count
    return inc

let counter = make_counter()
say counter()
say counter()
say counter()
```

Output —

```text
1
2
3
```

`make_counter()` call တိုင်း `count` အသစ် ဖန်တီးပြီး ပြန်ပေးတဲ့ `inc` က
call ကြားမှာ အသက်ရှင်အောင် ထိန်းထားတယ်။ ဒါ closure pattern ပါ — state ကို
ထိခွင့်ရှိတဲ့ function တစ်ခုတည်းနဲ့ ထုပ်ထားတာ။ ဒုတိယ counter က သီးခြားပါ —

```zepa
let a = make_counter()
let b = make_counter()
say a()
say a()
say b()
```

Output —

```text
1
2
1
```

## 4.7 Assertion — ကိုယ့်အလုပ် ကိုယ်စစ်ခြင်း

`assert(condition, message)` က condition false ဆို message နဲ့ program
ရပ်တယ် — develop လုပ်တုန်း expected behavior pin ဖို့ စျေးပေါတဲ့နည်း —

```zepa
fn add(a, b):
    return a + b

assert(add(2, 3) == 5, "add must sum its arguments")
assert(add(0, 0) == 0, "add zero case")
say "all checks passed"
```

Assertion ကို invariant ("ဒီနေရာ list ဘယ်တော့မှ empty မဟုတ်") အတွက်
သုံးပါ၊ user-input validation အတွက် မဟုတ်ဘူး — bad input က crash မဟုတ်
တကယ့် error path ထိုက်တယ် (errors အခန်း)။

## 4.8 Pitfall တွေ

- **`return` မေ့ခြင်း —** call က `none` ပေးတယ်၊ print ရင် absence မြင်ရပြီး
  arithmetic error တက်မယ်။ ဘယ် path run လဲ trace ပါ။
- **Argument count မှားခြင်း —** `add(2)`/`add(1, 2, 3)` error ပါ။
  Diagnostic က function နာမည် ပြောတယ်၊ parameter vs argument ရေတွက်ပါ။
- **Shadowing ရှုပ်ခြင်း —** outer variable နဲ့ နာမည်တူ local က function
  ထဲမှာပဲ ဖုံးတယ်။ ရှုပ်ရင် တစ်ခုခု rename ပါ။
- **Progress မရှိ recursion —** `fn f(n): return f(n)` ဘယ်တော့မှ မဆုံးဘူး။
  Recursive call တိုင်း base case ဆီ ရွေ့ရမယ်။
- **Caller list ကို အံ့အားသင့်အောင် mutate ခြင်း —** list အသစ် ပြန်ပေးတာ
  (`tasks + [item]`) ကို ဦးစားပေးပါ၊ caller က သူ့ value ဘယ်တော့ အစားထိုး
  မလဲ ဆုံးဖြတ်ပါစေ။

## 4.9 လေ့ကျင့်ခန်း

1. `fn area(width, height)` နဲ့ `fn perimeter(width, height)` ရေးပြီး
   assertion နဲ့ နှစ်ခုလုံး test ပါ။
2. 4.4 လို task map list အတွက် `fn count_done(tasks)` ရေးပါ။
   Empty list နဲ့ test ပါ။
3. `fn factorial(n)` recursive ရေးပါ၊ `factorial(5)` က `120` ဖြစ်တာ စစ်ပါ။
4. `make_counter` ကို `n` ပေါင်းတဲ့ function ပြန်ပေးတဲ့ `make_adder(n)`
   အဖြစ် တိုးပါ။ Adder နှစ်ခု သီးခြား ဖြစ်တာ အတည်ပြုပါ။
5. Function က `return` ဖြုတ်ပြီး failure ကြည့်၊ ရှင်းပြပါ။

## 4.10 အကျဉ်းချုပ်

- `fn name(params):` + indented body၊ `return` က value ပြန်ပေးတယ်။
- Parameter/local က call အတွက် private၊ outer name ကို shadow လုပ်တယ်၊
  မပြင်ဘူး။
- Guard clause နဲ့ empty-input test က function ကို ခိုင်မာစေတယ်။
- Recursion က base case + progress လိုတယ်၊ closure က local capture လုပ်ပြီး
  call ကြား state ထိန်းတယ်။
- `assert` က develop တုန်း invariant pin တယ်။

နောက် — [5. Types](05-types.md) checker က အမှားကို စောစော ဖမ်းအောင်။
