# KLOTZWELT Android APK

هذا مشروع Android مبني على ملفات لعبة KLOTZWELT الحالية باستخدام Capacitor.

## إنشاء APK عبر GitHub Actions
1. ارفع محتويات هذا المجلد إلى مستودع GitHub جديد أو مجلد مستقل في مستودعك.
2. تأكد أن `package.json` و`capacitor.config.json` ومجلد `www` في جذر المشروع.
3. افتح تبويب Actions في GitHub وفعّل Actions إذا طُلب منك.
4. شغّل workflow باسم **Build KLOTZWELT Android APK** من تبويب Actions عبر Run workflow.
5. بعد نجاح البناء، افتح نتيجة التشغيل ونزّل Artifact باسم `KLOTZWELT-debug-APK`.
6. فك ZIP وستجد `app-debug.apk` لتثبيته على جهاز Android.

## البناء محلياً
تحتاج Node.js وAndroid Studio وAndroid SDK:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

من Android Studio ابنِ APK عبر Build > Build Bundle(s) / APK(s) > Build APK(s).

ملاحظات:
- هذا APK تجريبي (debug) للتثبيت والاختبار، وليس إصدار متجر Google Play موقّعاً للنشر.
- اللعبة تحتاج الإنترنت لخدمات Supabase والميزات المتصلة.
- لا تضع مفاتيح سرية أو مفاتيح خدمة Supabase داخل ملفات الواجهة.
