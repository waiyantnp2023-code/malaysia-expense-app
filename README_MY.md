# အသုံးစရိတ် App (RM) — ဖုန်းထဲမှာ App အဖြစ် တင်သုံးနည်း

ဒီဖိုင်တွဲ (`malaysia-expense-pwa`) က **ပြင်ပ အင်တာနက် CDN လုံးဝမလိုတဲ့** Standalone Offline Web App (PWA) ဖြစ်ပါတယ်။

---

## ၁။ အလွယ်ဆုံးနဲ့ အခမဲ့ တင်နည်း (Netlify Drop)

1. ကွန်ပျူတာ (သို့) ဖုန်း Browser ကနေ **[https://app.netlify.com/drop](https://app.netlify.com/drop)** ကို ဖွင့်ပါ။
2. `malaysia-expense-pwa` ဖိုင်တွဲတစ်ခုလုံး (သို့ `malaysia-expense-pwa.zip`) ကို ဆွဲချ (Drag & Drop) တင်လိုက်ပါ။
3. စက္ကန့်ပိုင်းအတွင်း ကိုယ်ပိုင် App Link (`https://xxxxx.netlify.app`) တစ်ခု ရလာပါမယ်။

*(GitHub Pages / Cloudflare Pages / Vercel ပေါ်မှာလည်း အခမဲ့ တင်သုံးနိုင်ပါတယ်။)*

---

## ၂။ ဖုန်း Home Screen ပေါ် App အစစ်လို သွင်းနည်း

- **Android (Chrome)**:
  1. ရလာတဲ့ Link ကို Chrome နဲ့ ဖွင့်ပါ။
  2. အပေါ်ညာဘက် **`App သွင်းမည်`** ခလုတ် (သို့မဟုတ် `⋮` → **"Add to Home screen" / "Install app"**) ကို နှိပ်ပါ။
- **iPhone (Safari)**:
  1. ရလာတဲ့ Link ကို Safari နဲ့ ဖွင့်ပါ။
  2. အောက်က **Share** ခလုတ် → **"Add to Home Screen"** ကို နှိပ်ပါ။

သွင်းပြီးသွားရင် **အင်တာနက်မရှိချိန် (Offline)** မှာလည်း ဖုန်းထဲမှာ App အစစ်လို ဖွင့်သုံးနိုင်ပါတယ်။

---

## ၃။ ဒေတာ မပျောက်အောင် Backup သိမ်းနည်း

စာရင်းတွေကို **သင့်ဖုန်းထဲ (`localStorage`)** မှာပဲ သိမ်းထားလို့ သူများ မမြင်နိုင်ဘဲ လုံခြုံပါတယ်။ ဖုန်းပြောင်းတဲ့အခါ ဒါမှမဟုတ် Browser data ရှင်းမိတဲ့အခါ မပျောက်အောင်:

- **မှတ်တမ်း** tab → **`Backup သိမ်း`** ကို လကုန်တိုင်း တစ်ချက်နှိပ်ပြီး Google Drive / ဖုန်း Files ထဲ သိမ်းထားပါ။
- ဖုန်းပြောင်းရင် **`Backup ပြန်ထည့်`** ကို နှိပ်ပြီး သိမ်းထားတဲ့ `.json` ဖိုင်ကို ရွေးလိုက်ရုံနဲ့ စာရင်းအကုန် ပြန်ရောက်လာပါမယ်။
- Excel / Google Sheets နဲ့ ကြည့်ချင်ရင် **`CSV (Excel)`** ကို နှိပ်ထုတ်နိုင်ပါတယ်။

---

## ၄။ ပါဝင်သော ဖိုင်များ

- `index.html` — App ပင်မဖိုင် (CSS & JS အားလုံး တစ်ဖိုင်တည်းထည့်ထားသည်)
- `manifest.json` — App အမည်၊ အရောင်၊ Icon သတ်မှတ်ချက်
- `sw.js` — Offline အလုပ်လုပ်စေမည့် Service Worker
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `icon.svg` — App Icon များ
