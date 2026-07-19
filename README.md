# 🕌 بوت تذكير الصلاة - موقع ويب (مُصلح)

بوت تذكير الصلاة يعمل بالكامل على **GitHub Pages** بدون Python أو خادم خارجي!

## 🔧 الإصلاحات في هذا الإصدار

- ✅ استخدام `GET` بدلاً من `POST` لـ CallMeBot API
- ✅ استخدام `mode: 'no-cors'` لتجاوز مشاكل CORS
- ✅ طريقة بديلة باستخدام `Image` tag (تتجاوز CORS تماماً)
- ✅ إصلاح GitHub Actions لاستخدام GET

## 🚀 خطوات التشغيل

### 1. احصل على CallMeBot API Key

1. افتح واتساب على جوالك
2. أرسل رسالة: `I allow callmebot to send me messages` إلى **+34 644 52 47 01**
3. ستتلقى API Key (مثال: `123456`)

### 2. أنشئ Repository على GitHub

1. أنشئ repo جديد
2. ارفع ملفات هذا المشروع

### 3. أضف Secrets

- اذهب إلى **Settings** → **Secrets and variables** → **Actions**
- أضف:
  - `PHONE`: رقمك مع كود الدولة (مثال: `2010xxxxxxx`)
  - `APIKEY`: API Key من CallMeBot

### 4. فعّل GitHub Pages

- **Settings** → **Pages** → **Source: Deploy from a branch** → **Branch: main**

### 5. اختبر من الموقع

1. افتح الموقع
2. أدخل رقمك و API Key
3. اضغط **📱 اختبار رسالة**
4. تحقق من واتساب!

## ⚠️ ملاحظات مهمة

### لماذا "Failed to fetch"؟

**CallMeBot** لا يسمح بطلبات `POST` من المتصفح بسبب **CORS**. الحلول:

1. **الموقع**: يستخدم `mode: 'no-cors'` أو `Image` tag
2. **GitHub Actions**: يستخدم `curl` مباشرة (لا يوجد CORS هناك)

### التحقق من الإرسال:

- إذا ظهرت رسالة "✅ تم الإرسال" في الموقع → تحقق من واتساب (قد تتأخر 1-2 دقيقة)
- إذا لم تصل → تأكد من:
  - صحة رقم الهاتف (مع كود الدولة)
  - صحة API Key
  - أنك أرسلت `I allow callmebot` أولاً

## 📁 الملفات

```
prayer-bot-website/
├── index.html              # الموقع (مُصلح)
├── .github/workflows/
│   └── prayer.yml          # GitHub Actions (مُصلح)
└── README.md               # هذا الملف
```

## 🆘 استكشاف الأخطاء

| المشكلة | الحل |
|---------|------|
| Failed to fetch | طبيعي مع CORS - استخدم زر الاختبار |
| لم تصل الرسالة | تحقق من رقم الهاتف و API Key |
| API Key غير صالح | أرسل `I allow callmebot` مرة أخرى |
| GitHub Actions لا يعمل | تحقق من Secrets |
