# theme.json မှတ်စု (အကျဉ်းချုပ်)

app ရဲ့ အပြင်အဆင်၊ ပွဲတော်၊ အသိပေးချက်၊ onboard တွေကို theme.json (GitHub) တစ်ခုတည်းနဲ့ ထိန်းတာပါ။

> **ပြင်ပြီးရင်** app ကို **လုံးဝပိတ်ပြီး နှစ်ခါဖွင့်ပါ** (ပထမအကြိမ် ဒေါင်း၊ ဒုတိယမှ သက်ရောက်)။
> GitHub raw က ပြင်ပြီး ၅ မိနစ်လောက် ဟောင်းကို ပြတတ်ပါတယ်။

---

## ၁။ အပေါ်ဆုံးအလွှာ

```json
{
  "version": 1,
  "config":  { ... },
  "screens": { "onboard": {...}, "home": {...} },
  "icons":   { ... },
  "colors":  { "blue": "#2F6BFF", "accent": "#FFC933", "buttonGradient": false },
  "events":  [ ... ],
  "notices": [ ... ],
  "devices": { "<ဖုန်း id>": { ... } }
}
```

## ၂။ screens (နောက်ခံ)

```json
"onboard": { "bg": "enc:...", "type": "video", "scrim": 60 }
```
- `type`: `video` / `gif` / ...
- `scrim` (၀–၁၀၀): video ပေါ်က အမှောင်ကာ။ မထည့်ရင် မူလ (onboard ၇၂%၊ တခြား ၅၀%)။

## ၃။ icons

- `onb_card0..3` : onboard card ပုံ (၁:၁၊ နောက်ခံဖောက်ထွင်း)၊ Lottie `.json` / GIF / PNG / WebP
- `onb_icon0..3` : badge icon (အခု `SHOW_BADGE = false` နဲ့ ဖျောက်ထား)
- `<name>_dark` : dark mode အတွက်
- card ထဲက စာက `strings` (S.java default + online json) ရဲ့ `onb_k0..3` ကနေ။
- `"enc:..."` နမူနာစာ (`...` ပါတာ) မထည့်ပါနဲ့ — theme ဖတ်မရဖြစ်နိုင်

## ၄။ colors

```json
"colors": { "blue": "#C62828", "accent": "#2E7D32", "buttonGradient": true }
```
- `blue` → `K.BLUE` ခလုတ်တွေရဲ့ အရောင် (`Ui.button`)
- `buttonGradient: true` → `blue → accent` gradient
- ဦးစားပေး: **device → active ပွဲတော် → ပုံမှန်**

## ၅။ config

| key | ဘာလုပ်လဲ |
|---|---|
| `onboardSnoozeHours` | "မပြပါနဲ့" ရွေးစရာ နာရီ (၁–၇၂၀)။ ၂၄ ရဲ့ ဆတိုးဆို "၃ ရက်"။ `[]` ဆို ▾ ဖျောက် |
| `onboardSnoozeNotice` | ရွေး dialog ခေါင်းစဉ်စာ `{"mm","en"}` |
| `onboardEpoch` | ဂဏန်းပြောင်းရင် လူတိုင်းရဲ့ "မပြပါနဲ့" တစ်ကြိမ် ပယ် |
| `onboardAnimate` | `false` ဆို card GIF/Lottie မလှုပ် (battery) |
| `perfOverlay` | `true` ဆို CPU/RAM/FPS bar pill ပေါ် (device မှာ ထည့်တာ အကောင်းဆုံး) |

`devices.<id>.config` ထဲမှာ ထည့်ရင် ဒီဖုန်းအတွက်ပဲ override။ ဒါအပြင် **`forceOnboard: true`** ဆို ဒီဖုန်းရဲ့ "မပြပါနဲ့" ကို ပယ်ပြီး onboard အမြဲပြ။

## ၆။ events (ပွဲတော်)

```json
{
  "name": "christmas",
  "from": "12-23", "until": "12-30", "repeat": "yearly",
  "graceDays": 0,
  "enabled": true,
  "forceOnboard": false,
  "screens": { "onboard": {...}, "home": {...} },
  "icons":   { "onb_card0": "https://..." },
  "colors":  { "blue": "#C62828", "accent": "#2E7D32", "buttonGradient": true },
  "greeting": { "mm": "..", "en": ".." }
}
```
- `repeat: "yearly"` ဆို နှစ်မပါဘဲ `"12-25"` လို ရေး (နှစ်ကူးတာ ကိုင်ပေးတယ်)။ တစ်ကြိမ်ပဲဆို `"2026-12-25"`။
- **`graceDays` မထည့်ရင် ၃ ရက်** — `until` ပြီးလည်း ၃ ရက် ဆက်ပြ။ ပွဲပြီးတာနဲ့ ပုံမှန်ပြန်စေချင်ရင် `"graceDays": 0`။
- မစခင် ၃ ရက်ကတည်းက video ကို ကြိုဒေါင်း၊ ပြီးရင် ဖိုင်ဟောင်းဖျက်။
- `enabled: false` = ခဏပိတ်။
- `forceOnboard: true` = ပွဲကာလ "မပြပါနဲ့" ရွေးထားလည်း onboard ပြ။ မပါရင် ပွဲတစ်ခုစတိုင်း **တစ်ကြိမ်တော့** ပြပြီးမှ snooze ကို လေးစား။
- ရက်ထပ်ရင် စာရင်းထဲ **အရင်ရေးထားတာ** ကို ဦးစားပေး။

## ၇။ notices (အသိပေးချက် dialog)

```json
{
  "id": "daily-read",
  "from": "2026-12-26", "until": "2027-01-31",
  "repeat": "once",
  "epoch": 1,
  "enabled": true,
  "help": "helpId",
  "title": { "mm": "ဒီနေ့စာဖတ်ပါ", "en": "Read today" },
  "pages": [ { "text": { "mm": "..", "en": ".." }, "image": "https://.." }, "စာတို" ]
}
```
- `help` ပါရင် ရှိပြီးသား help group ကိုပြ၊ မဟုတ်ရင် `title` + `pages` (သို့ `body`) ကို ပြ။
- `repeat`: `once` (default) / `daily` (တစ်ရက်တစ်ကြိမ်၊ မြန်မာစံတော်ချိန်) / `always`။
- `epoch` တိုးရင် အားလုံး တစ်ကြိမ် ပြန်မြင်။
- Home ရောက်ပြီး **၂.၅ စက္ကန့်** နေမှ၊ တစ်ခါဖွင့်ရင် **တစ်ခုပဲ**။
- **`notices` က အပေါ်ဆုံးအလွှာ** မှာ ရေး (config ထဲ မဟုတ်)။ ဒီဖုန်းအတွက်ဆို `devices.<id>.notices`။

## ၈။ devices (ဖုန်းတစ်လုံးချင်း)

```json
"devices": {
  "enc:<ဖုန်း id>": {
    "fakeNow": "2026-12-26",
    "config":  { "forceOnboard": true, "perfOverlay": true },
    "colors":  { },
    "screens": { },
    "notices": [ ]
  }
}
```
- `fakeNow` : ဒီဖုန်းမှာပဲ "ဒီနေ့" ကို အတု သတ်မှတ်ပြီး ပွဲတော်/notice ကြိုစမ်း။ **စမ်းပြီးရင် ဖျက်ပါ။**
- ⚠️ `devices.<id>.screens.onboard` ရှိနေရင် event နဲ့ ပုံမှန်ကို နှစ်ခုလုံး **အနိုင်ယူ**။ ပွဲတော် စမ်းမယ်ဆို ဖယ်ပါ။

## ၉။ ဦးစားပေး

| အရာ | အစီအစဉ် |
|---|---|
| screens/နောက်ခံ | device → active ပွဲတော် → ပုံမှန် |
| icons | active ပွဲတော် → ပုံမှန် |
| colors | device → active ပွဲတော် → ပုံမှန် |
| config | device → ပုံမှန် |
| notices | device ရဲ့ → ပုံမှန် |

## ၁၀။ ရက်စွဲ/အချိန်

- `"2026-12-25"` = မြန်မာစံတော်ချိန် ၀၀:၀၀။ `until` က **အဲဒီနေ့ ညသန်းခေါင်အထိ**။
- အချိန်ပါရင် `"2026-12-25T18:30+08:00"` ဒါမှမဟုတ် `...Z`။
- လက်ရှိအချိန်က ဖုန်းနာရီမဟုတ်ဘဲ server `Date` နဲ့ ချိန်ညှိ (နာရီ နောက်ပြန်ရွှေ့ပြီး ကျော်တာ ကာကွယ်)။

## ၁၁။ onboard "ကျော်မယ် | ▾"

- **ကျော်မယ်** → Home တန်းသွား။ **▾** → နာရီ (ဥပမာ ၂၄) ရွေး၊ ပြီးရင် Home။
- "မပြပါနဲ့" အချိန်မကုန်မချင်း app ဖွင့်တိုင်း onboard ကျော်၊ ကုန်ရင် ပြန်ပြ။
- ရွေးထားပြီးသားမှာ ▾ ကိုနှိပ်ရင် **ကျန်ချိန် countdown** (ပယ်ဖျက်ခလုတ်မပါ)။
- Home ရဲ့ replay ကနေ onboard ကိုပြန်ကြည့်ပြီး Back နှိပ်ရင် Home ပြန်။
- ကြာကြာဖိ (ရှေ့ဆက်) → video ကြည်လာ၊ လွှတ်ရင် Home၊ ခလုတ်အပြင်ဆွဲထွက်ရင် ပယ်။
- ကျော်မယ် | ▾ ၊ ဘာသာစကား pill တွေက random အရောင် (app ပွင့်တိုင်း တစ်ခါပဲ ရွေး)။

## ၁၂။ code ထဲက switch များ (hardcode)

| နေရာ | switch | ဘာလုပ်လဲ |
|---|---|---|
| `Theme.java` | `DEBUG = false` | `true` ဆို logcat tag `ThemeEvent` ထွက် (event ပေါ်မပေါ် စစ်ဖို့) |
| `PerfOverlay.java` | `ALLOWED = true` | `false` ဆို perf overlay လုံးဝမပါ (JSON က ဖွင့်လည်း မပေါ်) |
| `OnboardScreen.java` | `SHOW_BADGE = false` | ထောင့်က badge icon ၄ ခု ဖျောက်ထား |

## ၁၃။ strings (S.java) မှာ ထည့်ရန်

- `onb_k0`၊ `onb_k2`၊ `onb_k3` : onboard card ထဲက စာ (board ၂ က `free_edition`)
- `onb_snooze`၊ `onb_hold` : မထည့်လည်း default ရှိ

## ၁၄။ ပြဿနာရှင်းနည်း

1. ပွဲတော် မပြောင်း/မပြန်ပြောင်း → **ရက်တွက်ကြည့်**။ `until` + `graceDays` (default ၃) ထိ ပြနေမယ်။
2. device ထဲ `fakeNow` ကျန်နေလား၊ `screens.onboard` ရှိနေလား။
3. app ကို နှစ်ခါ ဖွင့်ပြီးပြီလား၊ GitHub raw ၅ မိနစ် စောင့်ပြီးလား။
4. `Theme.DEBUG = true` → logcat `ThemeEvent`:
   - `bg(onboard) <- event christmas` = ပွဲတော် active
   - `bg(onboard) <- base screens` = ပုံမှန်ကိုရွေးပြီး (video/cache ကိစ္စ)
   - `bg(onboard) <- device screens` = device ကိုယ်ပိုင်က အနိုင်ယူနေ
5. JSON ကော်မာ၊ နောက်ဆုံးစာကြောင်းမှာ ကော်မာမထား၊ `"enc:..."` နမူနာစာ မထည့်။

## ၁၅။ ပြင်ခဲ့တဲ့ ဖိုင်များ

`Theme`၊ `Hub`၊ `Ui` (ခလုတ်အရောင်)၊ `ScreenBg` (video ဖိုင်ဒေါင်းမှဖွင့်၊ error ပြန်စ)၊ `OnboardScreen`၊ `HelpDialog` (`has`/`showPages` ထပ်ထည့်)၊ ဖိုင်အသစ် `Notice`၊ `PerfOverlay`။

**ဖိုင်ပြင်ခိုင်းရင်** ကိုယ့်ဖုန်းထဲက လက်ရှိဗားရှင်းကို အရင်ပို့ — မဟုတ်ရင် မင်းပြင်ထားတာတွေ ပျက်နိုင်။
