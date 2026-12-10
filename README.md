# زِناد — محاكي الصيد الحلال

تطبيق ويب تقدمي (PWA) بلا مكتبات خارجية: `index.html` صفحة الهبوط، و`game.html` اللعبة.

## التشغيل محليًا
```bash
cd zinad && python3 -m http.server 8080
```
ثم افتح http://localhost:8080

## النشر للجوال (الجيروسكوب والكاميرا والميكروفون تحتاج HTTPS)
ارفع المجلد كما هو إلى GitHub Pages أو Netlify أو أي استضافة HTTPS، وافتح الرابط من الجوال، ثم «أضف إلى الشاشة الرئيسية».

## ويندوز
افتح الرابط في Edge أو Chrome ثم «تثبيت التطبيق». لملف ‎.exe‎ أو متجر Microsoft استخدم PWABuilder.

## المتاجر
- أندرويد وآيفون: Capacitor (`npx cap init` ثم نسخ الملفات إلى `www`).

## ملف الرامي المشترك مع قوسر
```json
{"format":"archer-profile/1","app":"zinad","name":"","sensitivity":1,"zero":{"bolt":100},"stats":{"kills":0,"meat_kg":0,"best_range_m":0}}
```
