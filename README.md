# 🛒 দৈনন্দিন বাজারের হিসাব

একটি সম্পূর্ণ স্ট্যাটিক ওয়েব অ্যাপ (একটিই `index.html` — সব CSS/JS ভেতরেই)।
Vercel **এবং** Firebase — দুই জায়গাতেই হোস্ট করা যায়, কোনো বিল্ড-স্টেপ লাগে না।

## 📁 ফোল্ডারে যা আছে

| ফাইল | কাজ |
|---|---|
| `index.html` | পুরো অ্যাপ (সাইন আপ / লগ ইন / OTP / মাসিক-বার্ষিক হিসাব) |
| `vercel.json` | Vercel ডিপ্লয় কনফিগ |
| `firebase.json` | Firebase হোস্টিং কনফিগ |
| `.firebaserc` | Firebase প্রজেক্ট-আইডি (বসাতে হবে) |
| `.gitignore` | Git-এ অপ্রয়োজনীয় ফাইল বাদ দেওয়ার তালিকা |

---

## 🚀 Vercel-এ ডিপ্লয় (২ ভাবের যেকোনো একটি)

### ভাব ১: GitHub দিয়ে (সবচেয়ে সহজ, কমান্ড লাগে না)

1. [github.com](https://github.com) তে একটি নতুন রিপোজিটরি বানান (যেমন `bazar-hisab`)।
2. এই ফোল্ডারের **সব ফাইল** রিপোজিটরিতে আপলোড করুন (Upload file বা git push)।
3. [vercel.com](https://vercel.com) এ গিয়ে GitHub দিয়ে লগ ইন করুন → **Add New → Project**।
4. রিপোজিটরি বাছাই করুন → Framework Preset: **Other** → **Deploy** চাপুন।
5. কয়েক সেকেন্ডেই লিংক পেয়ে যাবেন: `https://bazar-hisab-xxxx.vercel.app`

### ভাব ২: Vercel CLI দিয়ে (কমান্ড লাইন)

নিজের কম্পিউটারে এই ফোল্ডারে গিয়ে:

```bash
npm i -g vercel        # একবারই লাগে
vercel login           # ব্রাউজারে লগ ইন
vercel --prod          # ডিপ্লয়!
```

প্রথমবার কিছু প্রশ্ন আসবে — এভাবে উত্তর দিন:

| প্রশ্ন | উত্তর |
|---|---|
| Set up and deploy? | `Y` |
| Which scope? | নিজের অ্যাকাউন্ট |
| Link to existing project? | `N` |
| Project name? | `bazar-hisab` (Enter) |
| In which directory? | `./` (Enter) |
| Override settings? | `N` |

ডিপ্লয় শেষে টার্মিনালেই লাইভ লিংক দেখাবে।

---

## 🔥 Firebase-এ হোস্টিং

### ধাপ ১: Firebase প্রজেক্ট তৈরি

1. [console.firebase.google.com](https://console.firebase.google.com) এ গিয়ে **Add project**।
2. নাম দিন (যেমন `bazar-hisab`) → Continue → (Google Analytics চাইলে অফ রাখতে পারেন) → **Create project**।

### ধাপ ২: Hosting চালু করুন

1. প্রজেক্টে ঢুকে বাম মেনুর **Build → Hosting → Get started**।
2. নির্দেশনা আসবে — নিচের ধাপগুলোই সেগুলোর সমাধান।

### ধাপ ৩: `.firebaserc` এ প্রজেক্ট-আইডি বসান

Firebase কনসোলের **Project Settings → Project ID** কপি করে (যেমন `bazar-hisab-3f2a1`) `.firebaserc` ফাইলের
`আপনার-প্রজেক্ট-আইডি-এখানে-বসান` জায়গাটা বদলে দিন:

```json
{
  "projects": {
    "default": "bazar-hisab-3f2a1"
  }
}
```

### ধাপ ৪: CLI দিয়ে ডিপ্লয়

নিজের কম্পিউটারে এই ফোল্ডারে গিয়ে:

```bash
npm i -g firebase-tools   # একবারই লাগে
firebase login            # ব্রাউজারে লগ ইন
firebase deploy --only hosting
```

কয়েক মিনিটেই লিংক: `https://<প্রজেক্ট-আইডি>.web.app` এবং `https://<প্রজেক্ট-আইডি>.firebaseapp.com`

> `firebase init hosting` চালালে নিজেই `firebase.json` বানিয়ে নেয় — কিন্তু সেটা করলে **আমার দেওয়া firebase.json থেকে এক্সট্রা কিছু (headers, cleanUrls) হারিয়ে যেতে পারে**। তাই এই কনফিগ রেখে সরাসরি `firebase deploy --only hosting` চালানোই ভালো।

---

## ✅ ডিপ্লয়ের পরে যাচাই

ওয়েবসাইট খুলে দেখুন:

1. **সাইন আপ** হচ্ছে কি না (নাম + ১১ সংখ্যার মোবাইল + ৬+ অক্ষরের পাসওয়ার্ড)
2. **লগ আপ হয়ে স্ট্যাটস/চার্ট** ঠিক দেখাচ্ছে কি না
3. **মাসিক ↔ বার্ষিক** টগল কাজ করছে কি না
4. **পাসওয়ার্ড ভুলে গেছেন? → OTP** (স্ক্রিনে দেখানো হয়) → নতুন পাসওয়ার্ড সেট

দুই প্ল্যাটফর্মের লিংক আলাদা হলেও অ্যাপ একই — কারণ ডেটা ব্রাউজারের localStorage-এ থাকে।
**তাই এক সাইটে অ্যাকাউন্ট বানালে আরেক সাইটে (বা অন্য ব্রাউজার/ডিভাইসে) সেটি থাকবে না** — এটা এই অফলাইন-ডিজাইনের সীমাবদ্ধতা, দুটোই স্বাভাবিক।

## ⚠️ জরুরি নোট (আগের মতোই)

- আসল SMS-OTP বা সার্ভারে ডেটা-সংরক্ষণের জন্য ব্যাকএন্ড লাগবে — এটি সম্পূর্ণ ফ্রন্ট-এন্ড অ্যাপ।
- localStorage মুছলে (ব্রাউজারের ডেটা ক্লিয়ার) অ্যাকাউন্ট ও হিসাব মুছে যাবে।
- ডিপ্লয়ের আগে `.firebaserc`-এ প্রজেক্ট-আইডি বসাতে ভুলবেন না — না বসালে `firebase deploy` কাজ করবে না।
