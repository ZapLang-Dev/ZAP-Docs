# 10. Testing (စမ်းသပ်ခြင်း)

Testing ဆိုသည်မှာ ဘာဖြစ်သင့်သည်ကို code ဖြင့် ရေးထားပြီး၊ ပြင်ဆင်မှုတိုင်းနောက်
ကွန်ပျူတာက ပြန်စစ်နိုင်အောင် လုပ်ခြင်းဖြစ်သည်။ Zepa တွင် အခြေခံမှာ `assert`
ဖြစ်ပြီး project အဆင့် command မှာ `zepa test` ဖြစ်သည်။

## 10.1 Syntax နှင့် commands

| ပုံစံ | အဓိပ္ပာယ် |
|---|---|
| `assert(condition, "message")` | `condition` မှန်လျှင် ဆက်လုပ်၊ မှားလျှင် `message` ဖြင့် ရပ် |
| `zepa test` | project ၏ tests များ run ပါ |
| `zepa check` | မ run ဘဲ project ကို စစ်ပါ |
| `zepa run main.zp` | `main.zp` ကို တိုက်ရိုက် run ပါ |

Condition သည် boolean expression ဖြစ်ရမည်။ Message သည် test ကျရှုံးချိန်တွင်
ဖတ်ရမည့် စာကြောင်းဖြစ်သောကြောင့် မျှော်လင့်ထားသည့်အဖြေကို ရေးပါ။

## 10.2 အဆင့်ဆင့် — ပထမ test

**အဆင့် 1 — function သေးသေးနှင့် assertion တစ်ခု ရေးပါ။**

```zepa
fn add(a, b):
    return a + b

assert(add(2, 3) == 5, "add(2, 3) must be 5")
say "add tests passed"
```

**အဆင့် 2 — run ပါ။**

```bash
zepa run main.zp
```

Output:

```text
add tests passed
```

**အဆင့် 3 — edge cases ထည့်ပါ။** သုည၊ အနှုတ်ကိန်းနှင့် boundary များကို စမ်းပါ။

```zepa
fn add(a, b):
    return a + b

assert(add(2, 3) == 5, "add(2, 3) must be 5")
assert(add(0, 0) == 0, "add(0, 0) must be 0")
assert(add(-4, 4) == 0, "add(-4, 4) must cancel to 0")
assert(add(100, 23) == 123, "add(100, 23) must be 123")
say "add tests passed"
```

**အဆင့် 4 — project tests run ပါ။** `zepa check` အရင်အောင်ပြီးမှ `zepa test`
run ပါ။ ထိုသို့လုပ်လျှင် code ပျက်နေခြင်းနှင့် အဖြေမှားခြင်းကို ခွဲခြားနိုင်သည်။

**အဆင့် 5 — တမင် ဖျက်ကြည့်ပါ။** `return a + b` ကို `return a - b` ပြောင်းပြီး
ပြန် run ပါ။ Assertion ကျရှုံးပြီး သင်၏ message ဖြင့် ရပ်သွားမည်။ တစ်ခါမျှ
ကျရှုံးသည်ကို မမြင်ဖူးသော test သည် ဘာမျှ မစမ်းနေခြင်း ဖြစ်နိုင်သည်။
ပြီးလျှင် မူလ code ပြန်ထားပါ။

## 10.3 ဂဏန်းထက် ပိုစမ်းခြင်း

Assertion သည် မည်သည့် boolean claim အတွက်မဆို အသုံးပြုနိုင်သည်။

```zepa
fn grade(score):
    if score >= 80:
        return "distinction"
    if score >= 50:
        return "pass"
    return "retry"

assert(grade(80) == "distinction", "80 is the distinction boundary")
assert(grade(79) == "pass", "79 is just below distinction")
assert(grade(50) == "pass", "50 is the pass boundary")
assert(grade(49) == "retry", "49 is just below pass")
say "grade tests passed"
```

Boundary တိုင်းအတွက် ထိုတန်ဖိုးကိုယ်တိုင်နှင့် ၎င်းအောက် တစ်ဆင့်ကို စမ်းပါ။
Off-by-one အမှားများသည် ထိုနေရာတွင် ရှိတတ်သည်။

## 10.4 အဖြစ်များသော အမှားများ

- **Message မရှင်းခြင်း:** `assert(x == 5, "failed")` သည် ဘာမျှ မပြောပါ။
  Call နှင့် မျှော်လင့်တန်ဖိုးကို ရေးပါ။
- **Happy path သာ စမ်းခြင်း:** သုည၊ empty၊ အနှုတ်တို့ကို မစမ်းလျှင် ထိုနေရာများ
  အရင် ပျက်မည်။
- **Test ကြီးတစ်ခု:** ကျရှုံးလျှင် မည်သည့် claim ပျက်သည်ကို မသိနိုင်ပါ။
  Assertion သေးသေးများ ခွဲရေးပါ။
- **Code လုပ်နေသည်ကို assert လုပ်ခြင်း:** မှားနေသော output ကို ကူးထည့်လျှင်
  test အမြဲအောင်ပြီး ဘာမျှ မသက်သေပြပါ။ အဖြေကို လက်ဖြင့် အရင်ဆုံးဖြတ်ပါ။
- **ကျရှုံးသော test ကို ဖျက်ခြင်း:** ကျရှုံးမှုသည် သတင်းအချက်အလက်ဖြစ်သည်။
  Code သို့မဟုတ် expectation တစ်ခုခုကို ပြင်ပါ။

## 10.5 လေ့ကျင့်ခန်း / checklist

1. `fn area(width, height)` ရေးပြီး `area(6, 7) == 42`၊ `area(0, 9) == 0`
   နှင့် လက်ဖြင့်တွက်ထားသော case တစ်ခု assert လုပ်ပါ။
2. Boundary နှစ်ခုပါသော `grade` ပုံစံ function ရေးပြီး boundary ပေါ်နှင့်
   အောက်တစ်ဆင့်ကို စမ်းပါ။
3. Function တစ်ခုကို တမင်ဖျက်၊ failure message ကြည့်ပြီး ပြန်ပြင်ကာ
   `zepa test` ပြန်အောင်ကြောင်း အတည်ပြုပါ။
4. Checklist: `zepa check` သန့်ရှင်း၊ `zepa test` အောင်၊ message တိုင်းတွင်
   မျှော်လင့်ချက် ပါဝင်ရမည်။

## 10.6 အကျဉ်းချုပ်

- `assert(condition, "message")` သည် claim မှားလျှင် program ကို ရပ်သည်။
- `zepa test` သည် project tests run သည်၊ `zepa check` ကို အရင် run ပါ။
- Boundary နှစ်ဖက်စလုံး စမ်းပြီး test ကျရှုံးသည်ကို တစ်ခါ မြင်ဖူးအောင် လုပ်ပါ။
- အောင်သော test သည် သင်ရေးထားသော case များကိုသာ သက်သေပြသည်။

← ယခင်: [9. Errors](09-errors.md) · နောက်: [11. Packages](11-packages.md) →

---

> **ရိုးသားမှု footer — Zepa v2.13.0.** B4 certified သည် acceptance-contract
> scope အတွင်းသာ ဖြစ်သည်။ Parser၊ type checking နှင့် typed IR တို့ partial
> ဖြစ်နေဆဲ။ Shipped CLI သည် Rust reference implementation
> (`self_hosted=false`) ဖြစ်ပြီး native binary release assets များ verification
> publish ပြီး verify ပြီးဖြစ်သောကြောင့် asset မရလျှင် source မှ build ပါ။
> `zepa check --json` schema v1 ကို ပြင်ဆင်ထားပြီး (prepared) ဖြစ်သော်လည်း
> shipped/stable interface ဟု မသတ်မှတ်ပါနှင့်။
