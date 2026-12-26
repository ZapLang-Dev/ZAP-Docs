# 1. Zepa သွင်းနည်း (Installing Zepa)

> **Zepa v2.12.0 — B4 certified (acceptance-contract scope).** Shipped CLI က
> Rust reference ဖြစ်နေဆဲ (`self_hosted=false`)၊ parser/type/typed IR က
> partial ဖြစ်တယ်။ ဒီစာအုပ်က proven surface ကိုပဲ သင်ပြီး limitation ရှိရင်
> ပွင့်ပွင့်လင်းလင်း ပြောမယ်။

ဒီအခန်းမှာ —

1. Installation route ရွေးမယ် (release binary သို့မဟုတ် source build)။
2. `zepa --version` နဲ့ စစ်မယ်။
3. ပထမ project folder ဖန်တီးပြီး one-line program run မယ်။
4. အဖြစ်အများဆုံး ပြဿနာ ၃ ခု ဖြေရှင်းနည်း သင်မယ်။

## 1.1 ဘာကို သွင်းနေတာလဲ

Zepa program တွေက `.zp` extension နဲ့ plain-text file တွေပါ။ `zepa` command
က executable တစ်ခုတည်းဖြစ်ပြီး run/check/format/lint/test အကုန် လုပ်တယ် —

```text
zepa --version     version ပြတယ်
zepa run main.zp   program run တယ်
zepa check         run မလုပ်ဘဲ project စစ်တယ်
zepa test          project test တွေ run တယ်
zepa fmt file.zp   source file format ချတယ်
zepa lint file.zp  style ပြဿနာ ပြောတယ်
```

Binary ရပြီးရင် Zepa *သုံးဖို့* Rust မလိုဘူး။ Rust လိုတာက Zepa ကိုယ်တိုင်
source ကနေ build တဲ့အခါပဲ (route B)။

## 1.2 Route A — release binary download (အကြံပြုထား)

1. Releases page ဖွင့်ပါ — <https://github.com/hidecard/zepa/releases>
2. Latest release **v2.12.0** ဖွင့်ပါ။
3. Platform အလိုက် archive download ပါ —
   - Linux x86_64
   - Windows x86_64
   - macOS ARM64 (Apple silicon)
4. Archive ဖြည်ပါ။ `zepa` executable ပါမယ် (Windows မှာ `zepa.exe`)။
5. Executable ကို `PATH` ထဲက folder တစ်ခုမှာ ထားပါ —
   - Linux/macOS: `~/.local/bin/zepa` (အဲ့ folder `PATH` ထဲ ရှိရမယ်)
   - Windows: `C:\zepa\` လို folder၊ user `Path` ထဲ ထည့်ပါ။
6. Terminal **အသစ်** ဖွင့်ပြီး စစ်ပါ (1.4)။

> **Honest status:** ရေးနေချိန်မှာ v2.12.0 release page ရှိပြီး Latest
> ဖြစ်ပြီး native binary asset ၁၈ ခု publish ပြီး checksum/signature verify ပြီးပါ။
> ကိုယ့် platform asset မရှိသေးရင် တခြားနေရာက binary မယူပါနဲ့ — route B
> သုံးပါ သို့မဟုတ် နောက်မှ ပြန်စစ်ပါ။ SHA-256 checksum ပေးထားရင်
> download ထားတာနဲ့ တိုက်စစ်ပါ။

## 1.3 Route B — source ကနေ build

Rust toolchain (`rustc`/`cargo`) နဲ့ Git လိုတယ်။

```bash
git clone https://github.com/hidecard/zepa.git
cd zepa
cargo build --release --manifest-path native/Cargo.toml
```

Built executable က `native/target/release/` အောက်မှာ ရမယ်။ Route A
အဆင့် ၅ လို `PATH` ထဲ copy ပါ။

Compiler ကိုယ်တိုင် ဖတ်ချင်/ပြင်ချင်ရင်လည်း ဒီ route ပဲ။ Repo layout —

```text
native/       Rust reference CLI နဲ့ compiler
bootstrap/    Zepa-owned frontend, lowering, VM အလုပ်
scripts/      verification gate တွေ (claim တိုင်းရဲ့ proof)
docs/         reference documentation (EN + MM)
examples/     sample program အသေးတွေ
```

## 1.4 Installation စစ်ဆေးခြင်း

```bash
zepa --version
```

မျှော်လင့်ရတဲ့ output (build အလိုက် အနည်းငယ် ကွဲနိုင်တယ်) —

```text
zepa 2.12.0
```

Version မြင်ရရင် command တွေ့ပြီး run တယ်။ Program execute လုပ်နိုင်ကြောင်း
ပြဖို့ folder အလွတ်ထဲမှာ `main.zp` ဖန်တီးပါ —

```zepa
say "Zepa is installed"
```

Run ပါ —

```bash
zepa run main.zp
```

Output —

```text
Zepa is installed
```

`say` က value ကို newline နဲ့ print တယ်။ ဒီ one line က lexer, parser,
checker, runtime အကုန် ထိတယ် — print ထွက်ရင် installation အကုန် အလုပ်လုပ်တယ်။

## 1.5 Project ပုံစံ

သင်ဖို့ single file လုံလောက်တယ်။ *Project* ဆိုရင် entry file ဘေးမှာ
manifest `zepa.toml` ထပ်ပါမယ် —

```toml
[package]
name = "hello-zepa"
version = "0.1.0"
main = "main.zp"

[dependencies]
```

`zepa check`/`zepa test` လို project command တွေက ဒီ manifest ဖတ်တယ်။
Packages အခန်းမှာ ပြန်တွေ့မယ်၊ အခန်းအစတွေမှာ `main.zp` တစ်ခုတည်း ရတယ်။

## 1.6 ပြဿနာ ဖြေရှင်းနည်း

**`zepa: command not found`**
Executable က `PATH` ထဲ မရှိတာ၊ သို့မဟုတ် `PATH` မပြင်ခင် ဖွင့်ထားတဲ့
terminal ဖြစ်နေတာ။ Terminal အသစ် ဖွင့်ပါ၊ folder ထဲ binary တကယ်
ရှိမရှိ စစ်ပါ၊ Linux/macOS မှာ executable ဖြစ်ရမယ် (`chmod +x zepa`)။

**macOS မှာ binary မစဘူး။**
Unsigned/quarantine binary ကို ပိတ်နိုင်တယ်။ Checksum ပါတဲ့ release asset
ကို ဦးစားပေးပါ၊ ကိုယ်တိုင် build ထားတာကို Gatekeeper ပိတ်ရင် System
Settings → Privacy & Security မှာ ခွင့်ပြုပါ သို့မဟုတ် local ပြန် build ပါ။

**`zepa run` က file မတွေ့ဘူးတဲ့။**
`zepa run` က folder မဟုတ်ဘဲ *source file* ယူတယ် — `zepa run main.zp`၊
`zepa run .` မဟုတ်ဘူး။ `main.zp` ရှိတဲ့ folder ထဲ ရောက်နေလား စစ်ပါ
(`ls`/`dir`)၊ extension `.zp` မှန်လား စစ်ပါ။

**Version က စာအုပ်ထက် ဟောင်းနေတယ်။**
ဒီစာအုပ်က v2.12.0 အတွက်ပါ။ အဟောင်းမှာ diagnostic/builtin အသစ်
မပါနိုင်ဘူး။ ပြန် download/build ပြီး `zepa --version` ပြန်စစ်ပါ။

## 1.7 လေ့ကျင့်ခန်း

1. Route တစ်ခုခုနဲ့ သွင်းပြီး `zepa --version` output အတိအကျ မှတ်ပါ။
2. `main.zp` မှာ ကိုယ့်နာမည် print ပြီး run ပါ၊ text ပြောင်းပြီး ပြန် run ပါ။
   `zepa run` မှာ သီးခြား compile step မရှိတာ သတိထားပါ။
3. `zepa run missing.zp` တမင် run ပြီး error ဖတ်ပါ။ ဘာပြောပြီး ဘာမပြောလဲ။

## 1.8 အကျဉ်းချုပ်

- Zepa source က `.zp`၊ `zepa` executable တစ်ခုတည်းက run/check လုပ်တယ်။
- Verified release binary ကို ဦးစားပေး၊ မရရင် Cargo နဲ့ source build။
- `zepa --version` + one-line `say` က installation proof။
- `zepa run` က directory မဟုတ် file ယူတယ်။

နောက် — [2. Hello, Zepa](02-hello.md) ပထမ program အစစ်ကို line by line။
