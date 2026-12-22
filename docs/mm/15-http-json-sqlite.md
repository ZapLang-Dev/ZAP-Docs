# 15. HTTP, JSON နှင့် SQLite

Backend application တစ်ခုမှာ အဓိက အလုပ် သုံးခု ရှိပါတယ် — request လက်ခံတာ၊
data ကို JSON အဖြစ် ပြန်ပေးတာနဲ့ database မှာ သိမ်းတာပါ။ ဒီသင်ခန်းစာမှာ Zepa ရဲ့
HTTP, JSON, SQLite လမ်းကြောင်းကို ရှင်းပြပါမယ်။ ဒါပေမယ့် အစမှာတင် ရိုးသားစွာ
ပြောထားရမှာက လက်ရှိ အခြေအနေက contract အဆင့်မှာ ရှိသေးတယ် ဆိုတာပါ။

> **သတိ:** HTTP router contract နဲ့ host adapter ရှိပေမယ့် real socket မရှိသေးပါ။
> ဆိုလိုတာက port ဖွင့်ပြီး browser ကနေ တကယ် ခေါ်လို့ ရသေးတာ မဟုတ်ပါဘူး။
> SQLite ဘက်မှာလည်း parameterized query သာ ခွင့်ပြုပြီး SQL execution ကို
> အပြည့်အဝ သက်သေမပြရသေးပါ။

## ရည်မှန်းချက်

ဒီသင်ခန်းစာ ပြီးရင် သင် အောက်ပါတို့ကို လုပ်နိုင်ရပါမယ်။

- HTTP request နဲ့ response ရဲ့ အခြေခံ ပုံစံကို ရှင်းပြနိုင်မယ်။
- router contract နဲ့ host adapter ကွာခြားချက်ကို နားလည်မယ်။
- map ကို `json()` နဲ့ response body အဖြစ် ပြောင်းနိုင်မယ်။
- parameterized query ဘာလို့ လိုအပ်လဲ ဆိုတာ ရှင်းပြနိုင်မယ်။
- လက်ရှိ Zepa မှာ ဘာရပြီ၊ ဘာမရသေးဘူး ဆိုတာ ခွဲခြားနိုင်မယ်။

## အဓိက အသုံးအနှုန်းများ

| အသုံးအနှုန်း | အဓိပ္ပာယ် |
| --- | --- |
| HTTP request | client က server ကို ပို့တဲ့ တောင်းဆိုမှု (method + path) |
| HTTP response | server က ပြန်ပေးတဲ့ အဖြေ (status + body) |
| router | path အလိုက် ဘယ် handler ခေါ်ရမလဲ ဆုံးဖြတ်ပေးသူ |
| contract | နှစ်ဖက် သဘောတူထားတဲ့ ပုံစံနဲ့ စည်းကမ်း သတ်မှတ်ချက် |
| host adapter | contract ကို တကယ့် runtime နဲ့ ဆက်ပေးတဲ့ အလွှာ |
| socket | network port ကနေ တကယ် ဆက်သွယ်တဲ့ လမ်းကြောင်း |
| parameterized query | တန်ဖိုးကို SQL စာသားထဲ မရောဘဲ သီးခြား ပေးတဲ့ query ပုံစံ |
| SQL injection | user input ကနေ SQL ကို ခိုးဝင်ပြောင်းတဲ့ တိုက်ခိုက်မှု |

## အဆင့် ၁ — request ကို data အဖြစ် မြင်ခြင်း

HTTP request တစ်ခုကို Zepa မှာ map တစ်ခုအဖြစ် စဉ်းစားလို့ ရပါတယ်။
method က ဘာလုပ်ချင်တာလဲ၊ path က ဘယ်နေရာကိုလဲ ဆိုတာ ပြောပြပါတယ်။

```zepa
let request = {"method": "GET", "path": "/lessons"}
say json(request)
```

မျှော်လင့်ရမည့် output (key အစဉ်က runtime အလိုက် ကွဲနိုင်ပါတယ်):

```text
{"method":"GET","path":"/lessons"}
```

ဒီ map ပုံစံက router contract ရဲ့ အခြေခံ ဖြစ်ပါတယ် — handler က request map ကို
လက်ခံပြီး response map ကို ပြန်ပေးရမယ် ဆိုတဲ့ သဘောတူညီချက်ပါ။

## အဆင့် ၂ — handler function ရေးခြင်း

handler ဆိုတာ request တစ်ခု လက်ခံပြီး response တစ်ခု ပြန်ပေးတဲ့ function ပါ။
အောက်က ဥပမာမှာ path ကို စစ်ပြီး သင့်တော်တဲ့ response ပြန်ပေးထားပါတယ်။

```zepa
fn handle(path):
    if path == "/lessons":
        return {"status": 200, "body": "lesson list"}
    else:
        return {"status": 404, "body": "not found"}

say json(handle("/lessons"))
say json(handle("/unknown"))
```

မျှော်လင့်ရမည့် output (key အစဉ်က runtime အလိုက် ကွဲနိုင်ပါတယ်):

```text
{"status":200,"body":"lesson list"}
{"status":404,"body":"not found"}
```

သတိထားပါ — ဒါက handler logic ကို စမ်းသပ်တဲ့ code ဖြစ်ပြီး server တကယ်
ဖွင့်ထားတာ မဟုတ်ပါဘူး။ real socket မရှိသေးလို့ browser ကနေ ခေါ်လို့ မရသေးပါ။
host adapter က ဒီ contract ကို တကယ့် network နဲ့ ဆက်ပေးမယ့် အလွှာ ဖြစ်ပါတယ်။

## အဆင့် ၃ — JSON response body ဆောက်ခြင်း

API response body က ပုံမှန်အားဖြင့် JSON ဖြစ်ပါတယ်။ data ကို map/list အဖြစ်
ဆောက်ပြီး `json()` နဲ့ ပြောင်းတာက အမှားအနည်းဆုံး နည်းလမ်းပါ။
string ကို လက်နဲ့ ဆက်ရေးရင် quote နဲ့ comma အမှားတွေ ဖြစ်လွယ်ပါတယ်။

```zepa
fn lesson_response():
    let lessons = [{"id": 1, "title": "Install"}, {"id": 2, "title": "Hello"}]
    return {"status": 200, "count": len(lessons), "lessons": lessons}

say json(lesson_response())
```

မျှော်လင့်ရမည့် output (key အစဉ်က runtime အလိုက် ကွဲနိုင်ပါတယ်):

```text
{"status":200,"count":2,"lessons":[{"id":1,"title":"Install"},{"id":2,"title":"Hello"}]}
```

`count` ကို လက်နဲ့ မရေးဘဲ `len()` နဲ့ တွက်ထားတာကို သတိထားပါ။
data ပြောင်းရင် count လည်း အလိုအလျောက် လိုက်ပြောင်းပါလိမ့်မယ်။

## အဆင့် ၄ — SQLite နှင့် parameterized query

database ကနေ data ရှာတဲ့အခါ user ပေးတဲ့ တန်ဖိုးကို SQL စာသားထဲ တိုက်ရိုက်
မရောရပါဘူး။ ရောလိုက်ရင် SQL injection တိုက်ခိုက်မှု ဖြစ်နိုင်ပါတယ်။
parameterized query မှာ SQL ပုံစံနဲ့ တန်ဖိုးကို သီးခြားစီ ပေးရပါတယ်။

| နည်းလမ်း | ပုံစံ | လုံခြုံမှု |
| --- | --- | --- |
| string ဆက်ခြင်း | SQL စာသားထဲ တန်ဖိုး တိုက်ရိုက် ထည့်ခြင်း | အန္တရာယ် ရှိတယ် |
| parameterized | placeholder ထားပြီး တန်ဖိုး သီးခြား ပေးခြင်း | လုံခြုံတယ် |

Zepa မှာ SQLite ကို parameterized query နဲ့သာ သုံးဖို့ သတ်မှတ်ထားပါတယ်။
ဒါပေမယ့် SQL execution ကို အပြည့်အဝ သက်သေမပြရသေးလို့ database အလုပ်
အပြည့်အစုံ လုပ်နိုင်ပြီလို့ မဆိုနိုင်သေးပါ။ ဒီသင်ခန်းစာမှာ database API ကို
တီထွင်ပြီး မပြထားပါဘူး — မရှိသေးတဲ့ API ကို ရှိသလို ပြတာက မှားပါတယ်။

အဲဒီအစား query အတွက် လိုတဲ့ တန်ဖိုးတွေကို map အဖြစ် စုစည်းတဲ့ အလေ့အကျင့်ကို
အရင် လေ့ကျင့်ထားနိုင်ပါတယ်။

```zepa
let params = {"lesson_id": 14, "language": "mm"}
say json(params)
say starts_with("/lessons/14", "/lessons/")
```

မျှော်လင့်ရမည့် output (key အစဉ်က runtime အလိုက် ကွဲနိုင်ပါတယ်):

```text
{"lesson_id":14,"language":"mm"}
true
```

## အဖြစ်များသော အမှားများ

- **server ရပြီလို့ ထင်ခြင်း** — router contract နဲ့ host adapter ပဲ ရှိသေးပြီး
  real socket မရှိသေးပါ။
- **JSON ကို string ဆက်ပြီး ဆောက်ခြင်း** — quote/comma အမှား ဖြစ်လွယ်လို့
  map ဆောက်ပြီး `json()` သုံးပါ။
- **SQL ထဲ user input တိုက်ရိုက် ထည့်ခြင်း** — SQL injection ဖြစ်နိုင်လို့
  parameterized query သာ သုံးရပါမယ်။
- **404 ကို မေ့ခြင်း** — မသိတဲ့ path အတွက်လည်း response ပြန်ပေးရပါမယ်။
- **count ကို လက်နဲ့ ရေးခြင်း** — `len()` နဲ့ တွက်တာက data နဲ့ အမြဲ ကိုက်ပါတယ်။
- **မရှိသေးတဲ့ database API ကို မှန်းရေးခြင်း** — docs မှာ အတည်ပြုထားမှသာ သုံးပါ။

## လေ့ကျင့်ခန်း

1. `"/"` path အတွက် status 200 နဲ့ `"home"` body ပြန်ပေးတဲ့ handler ရေးပါ။
2. သင်ခန်းစာ 3 ခု ပါတဲ့ list ကို JSON response အဖြစ် ပြောင်းပြီး count ပါ ထည့်ပါ။
3. `starts_with()` သုံးပြီး path က `"/api/"` နဲ့ စရင် `"api"`၊ မဟုတ်ရင်
   `"page"` ပြန်ပေးတဲ့ function ရေးပါ။
4. query parameter နှစ်ခု ပါတဲ့ map ဆောက်ပြီး `json()` နဲ့ ထုတ်ပြပါ။
5. string ဆက်တဲ့ SQL နဲ့ parameterized query ကွာခြားချက်ကို ကိုယ့်စကားနဲ့ ရေးပါ။

## အကျဉ်းချုပ်

- HTTP အလုပ်ကို request map → handler → response map ဆိုတဲ့ contract အဖြစ် မြင်နိုင်ပါတယ်။
- router contract နဲ့ host adapter ရှိပေမယ့် real socket မရှိသေးလို့
  browser ကနေ တကယ် ခေါ်လို့ မရသေးပါ။
- JSON response ကို map/list ဆောက်ပြီး `json()` နဲ့ ပြောင်းတာ အကောင်းဆုံးပါ။
- SQLite မှာ parameterized query သာ ခွင့်ပြုပြီး SQL execution ကို
  အပြည့်အဝ သက်သေမပြရသေးပါ။

## နောက်သင်ခန်းစာ

နောက်သင်ခန်းစာမှာ untrusted code ကို လုံခြုံစွာ run ဖို့ security အကြောင်း လေ့လာပါမယ်။

[နောက်: 16. Security](16-security.md)
