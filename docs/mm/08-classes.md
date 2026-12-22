# 8. Classes

Class က data ကို သူနဲ့ဆိုင်တဲ့ function တွေနဲ့ တွဲထားတယ်။ Class ကနေ
ဆောက်တဲ့ object တိုင်းမှာ ကိုယ်ပိုင် data ရှိပြီး method ခေါ်ရင် အဲ့ object ရဲ့
data နဲ့ မှန်တဲ့ function ကို run တယ်။ ဒီသင်ခန်းစာက counter နဲ့ account
အသေးလေး ဆောက်ပြမယ်။

## 8.1 Syntax အကျဉ်း

```zepa
class Counter:
    fn init(self):
        self.count = 0

    fn inc(self):
        self.count = self.count + 1
```

- `class Counter:` က class စတယ်၊ body ကို block တိုင်းလိုပဲ indent လုပ်ရတယ်။
- Method တွေက class ထဲက `fn` definition တွေပါ။ ပထမ parameter က `self`
  — method ခေါ်ခံရတဲ့ object ပါ။
- `init` က object ဆောက်တဲ့အခါ run ပြီး data ပြင်ဆင်တယ်၊ ဒီမှာ
  `self.count = 0` ပါ။
- `self.count` ဆိုတာ "ဒီ object ပိုင် `count`" ပါ။

Class နာမည်ကို ခေါ်ပြီး object ဆောက်ပါ၊ method ကို dot နဲ့ ခေါ်ပါ —

```zepa
let counter = Counter()
counter.inc()
say counter.count
```

## 8.2 အဆင့်ဆင့်: counter

Program အပြည့်အစုံပါ။ Object တိုင်း ကိုယ်ပိုင် count ထားတာ သက်သေပြဖို့
counter နှစ်ခု ဆောက်တယ် —

```zepa
class Counter:
    fn init(self):
        self.count = 0

    fn inc(self):
        self.count = self.count + 1

    fn value(self):
        return self.count

let first = Counter()
let second = Counter()

first.inc()
first.inc()
first.inc()
second.inc()

say first.value()
say second.value()
```

Output:

```text
3
1
```

`first` ဆောက်ရင် `init` run လို့ count က 0 က စပြီး `inc()` သုံးခါက 3
ရောက်စေတယ်၊ `second` မှာ ကိုယ်ပိုင် count ရှိပြီး တစ်ခါ တိုးတယ်။
`first.value()` ခေါ်ရင် `self` ကို `first` နဲ့ ချည်ပြီး `value` ကို
dispatch လုပ်တယ် — object က method မြင်ရမယ့် data ကို ဆုံးဖြတ်တယ်။
`self` ကို ကိုယ်တိုင် ဘယ်တော့မှ မပေးပါနဲ့၊ dot call က ပေးတယ်။

Method က `self` နောက်မှာ သာမန် argument လည်း ယူနိုင်တယ် —

```zepa
class Counter:
    fn init(self):
        self.count = 0

    fn add(self, amount):
        self.count = self.count + amount

let counter = Counter()
counter.add(5)
counter.add(2)
say counter.count
```

Output:

```text
7
```

## 8.3 Method နဲ့ data ကာကွယ်ခြင်း

အပြင် code က object ကို ပြောင်းဖို့ တောင်းပြီး method က အဓိပ္ပာယ်မရှိတာကို
ငြင်းနိုင်တယ်။ ဒီ account က negative deposit ကို ငြင်းတယ် —

```zepa
class Account:
    fn init(self, owner):
        self.owner = owner
        self.balance = 0

    fn deposit(self, amount):
        if amount > 0:
            self.balance = self.balance + amount

let account = Account("aye")
account.deposit(100)
account.deposit(-5)
say account.owner
say account.balance
```

Output:

```text
aye
100
```

Negative deposit က ဘာမှ မပြောင်းဘူး — `deposit` က ကာကွယ်ထားလို့ပါ၊
code တိုင်း negative balance ရေးနိုင်တဲ့ bare map နဲ့ မတူဘူး။ `init` က
argument ယူတာ သတိထားပါ: `Account("aye")` က `"aye"` ကို
`init(self, owner)` ကို ပေးတယ်။ Text နဲ့ number ကို သီးသန့် print ပါ၊
`+` က text ကို text နဲ့ ဆက်ပြီး string interpolation မရှိဘူး။

Object တွေက list နဲ့ loop ထဲမှာ တခြား value လိုပဲ အလုပ်လုပ်တယ် —

```zepa
let counters = [Counter(), Counter(), Counter()]

for counter in counters:
    counter.inc()
    counter.inc()

for counter in counters:
    say counter.value()
```

Output (8.2 က `Counter` class ကို အပေါ်မှာ define လုပ်ထားရင်) —

```text
2
2
2
```

## 8.4 အဖြစ်များတဲ့ အမှားများ

- **`self` မေ့ခြင်း:** `fn inc():` လို့ ရေးတဲ့ method မှာ လုပ်ဆောင်စရာ
  object မရှိဘူး။ Method တိုင်း `self` ကို ပထမ ယူရတယ်။
- **`self.` မေ့ခြင်း:** method ထဲမှာ `count = count + 1` က object ရဲ့
  data ကို မထိဘူး။ `self.count = self.count + 1` လို့ ရေးပါ။
- **`self` ကို လက်နဲ့ ပေးခြင်း:** `counter.inc(counter)` မဟုတ်ဘဲ
  `counter.inc()` ခေါ်ပါ။ Dot က object ကို ပေးတယ်။
- **Parenthesis မေ့ခြင်း:** `let c = Counter` က class ကို သိမ်းတာ၊
  object မဟုတ်ဘူး။ ဆောက်တာက call ပါ: `Counter()`။ `counter.value`
  က `()` မပါရင် ရလဒ် မဟုတ်ဘဲ method ကိုယ်တိုင်ပါ။
- **`+` မှာ kind ရောခြင်း:** `"balance: " + self.balance` က text နဲ့
  number ဆက်တယ်။ သီးသန့် print ပါ၊ ဒါမှမဟုတ် conversion မတီထွင်ခင်
  spec မှာ အတည်ပြုထားတာ စစ်ပါ — string interpolation မရှိဘူး။

## 8.5 လေ့ကျင့်ခန်း

`Counter` ကို တိုးချဲ့ပါ — count ကို 0 ပြန်ထားတဲ့ `reset(self)` method နဲ့
1 နုတ်ပေမယ့် count ကို 0 အောက် ဘယ်တော့မှ မရောက်စေတဲ့ `dec(self)`
method (`if` နဲ့ ကာကွယ်ပါ)။ ပြီးရင် run ပါ —

```zepa
let counter = Counter()
counter.inc()
counter.inc()
counter.dec()
say counter.value()
counter.reset()
counter.dec()
say counter.value()
```

မျှော်လင့်တဲ့ output —

```text
1
0
```

`assert(counter.value() == 0, "count stays at zero")` နဲ့ အဆုံးသတ်ပြီး
program က တိတ်တိတ်ဆိတ်ဆိတ် ပြီးတာ အတည်ပြုပါ။

## 8.6 အနှစ်ချုပ်

- `class Name:` က data နဲ့ method တွေ တွဲထားတယ်၊ `init(self, ...)` က
  object အသစ်တိုင်း ပြင်ဆင်တယ်။
- Method တွေက `self` ကို ပထမ ယူတယ်၊ `self.field` က object ရဲ့
  ကိုယ်ပိုင် data ကို ဖတ်/ရေးတယ်။
- `Name(args)` က object ဆောက်တယ်၊ `object.method(args)` က အဲ့ object
  ကို `self` အဖြစ် method ကို dispatch လုပ်တယ်။
- Object တိုင်း data သီးသန့် ထားတယ်၊ method တွေက bare map က
  ခွင့်ပြုမယ့် အပြောင်းအလဲကို ကာကွယ်နိုင်တယ်။
- String interpolation မရှိဘူး: text နဲ့ number ကို သီးသန့် value အဖြစ်
  print ပါ။

[← Previous: 7. Modules](07-modules.md) · [Next: 9. Errors →](09-errors.md)

> **Honesty note:** Zepa v2.11.19 က acceptance-contract scope အတွင်း B4
> certified ပါ၊ parser၊ type inference (class case တချို့အပါ)၊ typed IR က
> partial ဖြစ်နေဆဲ၊ shipped CLI က Rust reference (`self_hosted=false`) ပါ။
> မှန်တယ်ထင်တဲ့ class ပုံစံကို checker က reject လုပ်ရင် boundary တွေမှာ
> annotate လုပ်ပါ။
