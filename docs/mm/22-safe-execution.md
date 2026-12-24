# 22. လုံခြုံစွာ Run ခြင်း

1. Grant ကျဉ်းကျဉ်း: `fs.read:./data`။ Read/write tool ခွဲပါ။
2. Schema စစ်ပြီး handler ထဲမှာလည်း path/size စစ်ပါ။
3. Run ပြီးရင် audit ဖတ်ပါ — denied က signal ပါ။
4. Timeout/retry/budget သုံးပါ၊ retry က idempotent tool ပဲ။

## သတိ
OS sandbox မဟုတ်ပါ။ Handler က host process လုပ်နိုင်တာ အကုန်လုပ်နိုင်တယ်။ Isolation အစစ်လိုရင် container/VM သုံးပါ။

## လေ့ကျင့်ရန်
Read-only notes agent အတွက် grant ရေးပါ။
