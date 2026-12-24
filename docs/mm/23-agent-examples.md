# 23. Zepa Agent ဥပမာများ

```zepa
let notes = ["read", "summarize", "report"]
for note in notes:
    say(upper(note))
say(len(notes))
```
Output: READ / SUMMARIZE / REPORT / 3။ Run မလုပ်ခင် SDK က `zepa check --json` နဲ့ စစ်ပါ။

## Agent loop
Tool call အဆို → schema စစ် → permission စစ် → handler run → audit မှတ် → result/denial ဖတ်။

`permission_denied` ရရင် user ကို မေးပါ၊ ကိုယ့်ဘာသာ grant မချဲ့ပါနဲ့။
