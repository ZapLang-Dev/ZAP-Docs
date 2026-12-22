# 2. Hello, Zepa

> **Zepa v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI က
> Rust reference (`self_hosted=false`)၊ parser/type/typed IR partial။

ဒီအခန်းမှာ ပထမ program တွေ ရေးမယ်၊ run မယ်၊ ဖျက်မယ်၊ ပြင်မယ်။
Zepa file တိုင်းကို အုပ်ချုပ်တဲ့ စည်းမျဉ်းအသေးတွေ — statement, indentation,
comment, printing — သင်မယ်။

## 2.1 အသေးဆုံး program

`main.zp` ဖန်တီးပါ —

```zepa
say "Hello, Zepa!"
```

Run ပါ —

```bash
zepa run main.zp
```

Output —

```text
Hello, Zepa!
```

Line by line —

- `say` က value ကို newline နဲ့ print တဲ့ built-in statement။
- `"Hello, Zepa!"` က *text* (string) literal — double quote ကြားက စာလုံးတွေ။
- Semicolon မရှိ၊ `main` function wrapper မရှိ။ Top-level statement တွေက
  အပေါ်ကနေ အောက် အစဉ်လိုက် run တယ်။

## 2.2 Text ထက် ပို print ခြင်း

`say` က text တင် မဟုတ်ဘဲ value အကုန် လက်ခံတယ် —

```zepa
say 42
say 2 + 3 * 4
say true
say [1, 2, 3]
say {"name": "Zepa", "version": "2.11.19"}
```

Output —

```text
42
14
true
[1, 2, 3]
{"name": "Zepa", "version": "2.11.19"}
```

သတိထားစရာ —

- Arithmetic precedence ပုံမှန်အတိုင်း — `2 + 3 * 4` က `14`၊ `20` မဟုတ်။
  အစဉ်ပြောင်းချင်ရင် parentheses သုံး — `(2 + 3) * 4` က `20`။
- *List* က square bracket၊ *map* (key/value) က brace + quoted key။
  Variables အခန်းမှာ အသေးစိတ် သင်မယ်။
- Map key တွေ sorted order နဲ့ print တယ်၊ output deterministic ဖြစ်တယ် —
  program တူရင် run တိုင်း၊ platform တိုင်း byte တူတူပဲ ထွက်တယ်။
  Test/diff ယုံကြည်ရဖို့ ဒါက design goal တစ်ခုပါ။

## 2.3 Statement အများကြီးနဲ့ comment

```zepa
# A greeting program.
# Lines starting with # are comments and are ignored.

say "Hello,"
say "Zepa!"
say 1 + 1
```

Output —

```text
Hello,
Zepa!
2
```

- တစ်ကြောင်းကို statement တစ်ခု ပုံမှန် style။
- Blank line ရတယ်၊ ignore လုပ်တယ်၊ idea အုပ်စုခွဲဖို့ သုံး။
- Comment က *what* မဟုတ် *why* ကို ရှင်းရမယ်။ `say` အပေါ် `# print hello`
  က အကျိုးမရှိ၊ `# greeting must match the banner text` က တန်ဖိုးရှိတယ်။

## 2.4 Indentation က structure

Zepa က indentation (Python လို) နဲ့ statement အုပ်စုခွဲတယ်။ `:` နဲ့ ဆုံးတဲ့
ကြောင်းက block ဖွင့်တယ်၊ နောက်ကြောင်းတွေ consistent indent နဲ့ အဲ့ထဲ ပါတယ် —

```zepa
let hour = 9
if hour < 12:
    say "Good morning"
else:
    say "Good day"
```

Output —

```text
Good morning
```

ဒုက္ခသက်သာစေမယ့် စည်းမျဉ်းတွေ —

1. တစ်ဆင့်ကို **space ၄ ခု** indent ပါ။ File တစ်ခုထဲ tab/space မရောပါနဲ့။
2. Block တစ်ခုထဲက ကြောင်းတိုင်း indentation တူရမယ်။
3. Block ထဲမှာ statement အနည်းဆုံး တစ်ခု ရှိရမယ်။
4. Dedent (အရင်အဆင့် ပြန်ဆင်း) ရင် block ပိတ်တယ် — `end` keyword မရှိ၊
   closing brace မရှိ။

## 2.5 Run မလုပ်ဘဲ စစ်ခြင်း

`zepa check` က project (manifest + source) ကို validate လုပ်ပြီး program
execute မလုပ်ဘဲ ပြဿနာ ပြောတယ် —

```bash
zepa check
```

Tool/script အတွက် machine-readable ပုံစံ ရှိတယ်။ Project folder ထဲမှာ —

```bash
zepa check --json
```

Success သို့မဟုတ် diagnostic (code, kind, severity, file, line, column,
message) ကို JSON object တစ်ခုနဲ့ print တယ်။ Versioned schema
(`schema_version: 1` + `diagnostics` array) က သွားနေတဲ့ direction ပါ၊
CLI အခန်းက မပြောမချင်း exact shape က evolving လို့ သတ်မှတ်ပါ။
Exit code `0` က OK၊ non-zero က diagnostic/usage error — script တွေက
human text parse မလုပ်ဘဲ exit code စစ်ရမယ်။

## 2.6 တမင် ဖျက်ကြည့်ခြင်း

Language သင်တာက error တွေကို program သေးတုန်း စောစော တွေ့တာပါ။

**Quote ပျောက်နေတာ —**

```zepa
say "Hello
```

Lexer က text literal အဆုံးကို မတွေ့လို့ line/column နဲ့ syntax error
ပြောမယ်။ ပြင်နည်း — quote ပိတ်ပါ။

**Unknown name —**

```zepa
say greeting
```

`greeting` ကို `let` နဲ့ မချည်ထားလို့ error ပါ၊ empty print မဟုတ်ဘူး။
Zepa က မသတ်မှတ်ထားတဲ့ နာမည်အတွက် value မထွင်ဘူး။ ပြင်နည်း —

```zepa
let greeting = "Hello"
say greeting
```

**Indentation မှားတာ —**

```zepa
if true:
say "inside?"
```

နောက်ကြောင်း indent မလုပ်ထားလို့ `:` နောက် block က empty ဖြစ်နေတယ်။
Body ကို space ၄ ခု indent ပြီး ပြင်ပါ။

Error ပေါ်ရင် ဒီအစဉ်နဲ့ ဖတ်ပါ — *where* (file, line, column)၊
*what kind* (syntax, type, runtime)၊ ပြီးမှ message။ Beginner error
အများစုက အပေါ်က ၃ ခုထဲက တစ်ခုခုပဲ။

## 2.7 နည်းနည်း ပိုကြီးတဲ့ hello

```zepa
let name = "Smith"
let lessons_done = 3
let lessons_total = 5

say "Hello, " + name
say lessons_done
say lessons_total - lessons_done
```

Output —

```text
Hello, Smith
3
2
```

`+` က text နှစ်ခု ဆက်တယ်၊ number နှစ်ခု ပေါင်းတယ်။ ရောရင်
(`"done: " + 3`) type error ပါ — explicit convert လုပ်ပါ သို့မဟုတ်
သီးခြား print ပါ။ နောက်အခန်းက `let`, name, value အကြောင်း အကုန်ပါ။

## 2.8 Pitfall တွေ

- **Folder print ခြင်း —** `zepa run .` fail တယ်၊ file ပေးပါ `zepa run main.zp`။
- **Smart quote —** word processor က `"` ကို curly quote ပြောင်းတယ်၊ Zepa က
  reject လုပ်တယ်။ Plain-text editor မှာ code ရေးပါ။
- **Tab —** tab/space ရောထားတဲ့ file က မြင်ရတာနဲ့ parse ကွဲနိုင်တယ်။
  Editor ကို space ၄ ခု ထည့်အောင် သတ်မှတ်ပါ။
- **`print` မျှော်ခြင်း —** statement က `say` ပါ။ `print` builtin မရှိဘူး။

## 2.9 လေ့ကျင့်ခန်း

1. ကိုယ့်နာမည်၊ မြို့၊ `2026 - 2000` ကို သုံးကြောင်း print ပါ။
2. အစားအစာ သုံးခု list နဲ့ `"title"`/`"year"` key map print ပါ။
   နှစ်ခါ run ပြီး output byte-identical ဖြစ်တာ အတည်ပြုပါ။
3. `hour = 20` နဲ့ `if/else` greeting ရေးပါ။ Run မလုပ်ခင် output ခန့်မှန်းပါ။
4. Program ကို သုံးနည်း ဖျက်ပါ (quote, unknown name, indentation)၊
   diagnostic တစ်ခုချင်း ဖတ်ပြီး ပြင်ပါ။

## 2.10 အကျဉ်းချုပ်

- Top-level statement အစဉ်လိုက် run တယ်၊ `say` က value + newline print တယ်။
- `#` comment, blank line, space-၄ indentation က file ကို structure ပေးတယ်။
- List `[]`၊ map `{}` quoted key၊ map output sorted။
- `zepa check` က run မလုပ်ဘဲ validate လုပ်တယ်၊ `--json` က tool အတွက်။

နောက် — [3. Variables and values](03-variables.md)။
