# Pankie Chat — Vercel Deployment Guide

## Vercel ပေါ်တင်နည်း (အလွယ်ဆုံး)
1. `pankie-chat-email-auth.zip` ကို Extract ဖြည်ပါ။
2. `firebase-config.js` ထဲတွင် သင့် Firebase Web App config များ ထည့်ပြီး Save လုပ်ပါ။
3. **Vercel CLI** သုံးလိုပါက folder ထဲဝင်ပြီး `npx vercel --prod` ရိုက်ထည့်ပါ — သို့မဟုတ် **GitHub** repo ထဲ ဖိုင်များတင်ပြီး Vercel Dashboard မှ **Import Project** နှိပ်ကာ Deploy လုပ်ပါ။
4. ရလာသော `https://your-project.vercel.app` link ကို **Firebase Console -> Authentication -> Settings -> Authorized domains** ထဲတွင် ထည့်ထားပါ။
