# Nihongo 4-Skills (ဖုန်းဖြင့် GitHub Actions သုံးပြီး APK ထုတ်နည်း)

ဤ Zip ဖိုင်ထဲတွင် ဂျပန်စာ 4 Skills (အဖတ်၊ အရေး၊ အနားထောင်၊ အပြော) အက်ပ်ကုဒ်နှင့် GitHub Actions `.apk` Build ဖိုင်များ အပြည့်အစုံ ပါဝင်ပါသည်။

## အဆင့် (၁) GitHub Repository အသစ်တည်ဆောက်ပါ
1. ဖုန်း Browser ဖြင့် `github.com` သို့ ဝင်ပြီး အကောင့်ဖွင့်/ဝင်ပါ။
2. **New repository** ကို နှိပ်ပြီး အမည်တစ်ခု (ဥပမာ- `nihongo-4skills`) ပေး၍ **Public** ရွေးပြီး Create လုပ်ပါ။

## အဆင့် (၂) ဖိုင်များတင်ပါ (Upload)
Zip ဖြည်ထားသော အောက်ပါဖိုင်များကို GitHub Repository ထဲသို့ တင်ပါ။
- `package.json`
- `capacitor.config.json`
- `www/index.html`
- `www/manifest.json`
- `.github/workflows/build-apk.yml` (မှတ်ချက်: GitHub ဝဘ်ပေါ်မှ **Add file → Create new file** ဖြင့် `.github/workflows/build-apk.yml` ဟု အမည်ပေးပြီး ကုဒ်ထည့်တင်ပါက ပိုမိုသေချာပါသည်။)

## အဆင့် (၃) APK ထုတ်ယူပါ
1. GitHub Repository ၏ **Actions** tab သို့ သွားပါ။
2. **Build Android APK** workflow အလိုအလျောက် စတင် run နေသည်ကို တွေ့ရပါမည် (မတွေ့ပါက **Run workflow** ကို နှိပ်ပါ)။
3. အစိမ်းရောင် အမှန်ခြစ် (✓) ပြသွားလျှင် ၎င်း Run ကို နှိပ်ပြီး အောက်ဆုံးရှိ **Artifacts** မှ `nihongo-4skills-debug-apk` ကို နှိပ်ဒေါင်းပါ။
4. ဒေါင်းလုဒ်ရသော zip ကို ဖြည်ပြီး `app-debug.apk` ကို ဖုန်းပေါ်တွင် တိုက်ရိုက် Install လုပ်နိုင်ပါပြီ။
