# 1. Zap သွင်းနည်း (Installing Zap)

> **Zap v2.11.19 — B4 certified (acceptance-contract scope).** Shipped CLI က
> Rust reference ဖြစ်နေဆဲ (`self_hosted=false`)၊ parser/type/typed IR က
> partial ဖြစ်တယ်။ ဒီစာအုပ်က proven surface ကိုပဲ သင်ပြီး limitation ရှိရင်
> ပွင့်ပွင့်လင်းလင်း ပြောမယ်။

ဒီအခန်းမှာ —

1. Installation route ရွေးမယ် (release binary သို့မဟုတ် source build)။
2. `zap --version` နဲ့ စစ်မယ်။
3. ပထမ project folder ဖန်တီးပြီး one-line program run မယ်။
4. အဖြစ်အများဆုံး ပြဿနာ ၃ ခု ဖြေရှင်းနည်း သင်မယ်။

## 1.1 ဘာကို သွင်းနေတာလဲ

Zap program တွေက `.zp` extension နဲ့ plain-text file တွေပါ။ `zap` command
က executable တစ်ခုတည်းဖြစ်ပြီး run/check/format/lint/test အကုန် လုပ်တယ် —

```text
zap --version     version ပြတယ်
zap run main.zp   program run တယ်
zap check         run မလုပ်ဘဲ project စစ်တယ်
zap test          project test တွေ run တယ်
zap fmt file.zp   source file format ချတယ်
zap lint file.zp  style ပြဿနာ ပြောတယ်
```

Binary ရပြီးရင် Zap *သုံးဖို့* Rust မလိုဘူး။ Rust လိုတာက Zap ကိုယ်တိုင်
source ကနေ build တဲ့အခါပဲ (route B)။

## 1.2 Route A — release binary download (အကြံပြုထား)

1. Releases page ဖွင့်ပါ — <https://github.com/hidecard/zap/releases>
2. Latest release **v2.11.19** ဖွင့်ပါ။
3. Platform အလိုက် archive download ပါ —
   - Linux x86_64
   - Windows x86_64
   - macOS ARM64 (Apple silicon)
4. Archive ဖြည်ပါ။ `zap` executable ပါမယ် (Windows မှာ `zap.exe`)။
5. Executable ကို `PATH` ထဲက folder တစ်ခုမှာ ထားပါ —
   - Linux/macOS: `~/.local/bin/zap` (အဲ့ folder `PATH` ထဲ ရှိရမယ်)
   - Windows: `C:\zap\` လို folder၊ user `Path` ထဲ ထည့်ပါ။
6. Terminal **အသစ်** ဖွင့်ပြီး စစ်ပါ (1.4)။

> **Honest status:** ရေးနေချိန်မှာ v2.11.19 release page ရှိပြီး Latest
> ဖြစ်ပေမယ့် native binary asset တွေက populate/verify လုပ်နေဆဲပါ။
> ကိုယ့် platform asset မရှိသေးရင် တခြားနေရာက binary မယူပါနဲ့ — route B
> သုံးပါ သို့မဟုတ် နောက်မှ ပြန်စစ်ပါ။ SHA-256 checksum ပေးထားရင်
> download ထားတာနဲ့ တိုက်စစ်ပါ။

## 1.3 Route B — source ကနေ build

Rust toolchain (`rustc`/`cargo`) နဲ့ Git လိုတယ်။

```bash
git clone https://github.com/hidecard/zap.git
cd zap
cargo build --release --manifest-path native/Cargo.toml
```

Built executable က `native/target/release/` အောက်မှာ ရမယ်။ Route A
အဆင့် ၅ လို `PATH` ထဲ copy ပါ။

Compiler ကိုယ်တိုင် ဖတ်ချင်/ပြင်ချင်ရင်လည်း ဒီ route ပဲ။ Repo layout —

```text
native/       Rust reference CLI နဲ့ compiler
bootstrap/    Zap-owned frontend, lowering, VM အလုပ်
scripts/      verification gate တွေ (claim တိုင်းရဲ့ proof)
docs/         reference documentation (EN + MM)
examples/     sample program အသေးတွေ
```

## 1.4 Installation စစ်ဆေးခြင်း

```bash
zap --version
```

မျှော်လင့်ရတဲ့ output (build အလိုက် အနည်းငယ် ကွဲနိုင်တယ်) —

```text
zap 2.11.19
```

Version မြင်ရရင် command တွေ့ပြီး run တယ်။ Program execute လုပ်နိုင်ကြောင်း
ပြဖို့ folder အလွတ်ထဲမှာ `main.zp` ဖန်တီးပါ —

```zap
say "Zap is installed"
```

Run ပါ —

```bash
zap run main.zp
```

Output —

```text
Zap is installed
```

`say` က value ကို newline နဲ့ print တယ်။ ဒီ one line က lexer, parser,
checker, runtime အကုန် ထိတယ် — print ထွက်ရင် installation အကုန် အလုပ်လုပ်တယ်။

## 1.5 Project ပုံစံ

သင်ဖို့ single file လုံလောက်တယ်။ *Project* ဆိုရင် entry file ဘေးမှာ
manifest `zap.toml` ထပ်ပါမယ် —

```toml
[package]
name = "hello-zap"
version = "0.1.0"
main = "main.zp"

[dependencies]
```

`zap check`/`zap test` လို project command တွေက ဒီ manifest ဖတ်တယ်။
Packages အခန်းမှာ ပြန်တွေ့မယ်၊ အခန်းအစတွေမှာ `main.zp` တစ်ခုတည်း ရတယ်။

## 1.6 ပြဿနာ ဖြေရှင်းနည်း

**`zap: command not found`**
Executable က `PATH` ထဲ မရှိတာ၊ သို့မဟုတ် `PATH` မပြင်ခင် ဖွင့်ထားတဲ့
terminal ဖြစ်နေတာ။ Terminal အသစ် ဖွင့်ပါ၊ folder ထဲ binary တကယ်
ရှိမရှိ စစ်ပါ၊ Linux/macOS မှာ executable ဖြစ်ရမယ် (`chmod +x zap`)။

**macOS မှာ binary မစဘူး။**
Unsigned/quarantine binary ကို ပိတ်နိုင်တယ်။ Checksum ပါတဲ့ release asset
ကို ဦးစားပေးပါ၊ ကိုယ်တိုင် build ထားတာကို Gatekeeper ပိတ်ရင် System
Settings → Privacy & Security မှာ ခွင့်ပြုပါ သို့မဟုတ် local ပြန် build ပါ။

**`zap run` က file မတွေ့ဘူးတဲ့။**
`zap run` က folder မဟုတ်ဘဲ *source file* ယူတယ် — `zap run main.zp`၊
`zap run .` မဟုတ်ဘူး။ `main.zp` ရှိတဲ့ folder ထဲ ရောက်နေလား စစ်ပါ
(`ls`/`dir`)၊ extension `.zp` မှန်လား စစ်ပါ။

**Version က စာအုပ်ထက် ဟောင်းနေတယ်။**
ဒီစာအုပ်က v2.11.19 အတွက်ပါ။ အဟောင်းမှာ diagnostic/builtin အသစ်
မပါနိုင်ဘူး။ ပြန် download/build ပြီး `zap --version` ပြန်စစ်ပါ။

## 1.7 လေ့ကျင့်ခန်း

1. Route တစ်ခုခုနဲ့ သွင်းပြီး `zap --version` output အတိအကျ မှတ်ပါ။
2. `main.zp` မှာ ကိုယ့်နာမည် print ပြီး run ပါ၊ text ပြောင်းပြီး ပြန် run ပါ။
   `zap run` မှာ သီးခြား compile step မရှိတာ သတိထားပါ။
3. `zap run missing.zp` တမင် run ပြီး error ဖတ်ပါ။ ဘာပြောပြီး ဘာမပြောလဲ။

## 1.8 အကျဉ်းချုပ်

- Zap source က `.zp`၊ `zap` executable တစ်ခုတည်းက run/check လုပ်တယ်။
- Verified release binary ကို ဦးစားပေး၊ မရရင် Cargo နဲ့ source build။
- `zap --version` + one-line `say` က installation proof။
- `zap run` က directory မဟုတ် file ယူတယ်။

နောက် — [2. Hello, Zap](02-hello.md) ပထမ program အစစ်ကို line by line။
