# معرض أثر الرصاص

الموقع يستخدم Firebase Authentication وFirestore وStorage.

## حالة الإعداد

إعدادات Web App لمشروع Firebase `lead-art-gallery` موجودة بالفعل في `index.html`.
القيم المرسلة من Firebase هي إعدادات عميل عامة؛ الحماية الفعلية للكتابة تعتمد على قواعد Firestore وStorage أدناه.

## إعداد Firebase Console

1. افتح مشروع `lead-art-gallery` في Firebase Console.
2. فعل Authentication واختر طريقة Email/Password.
3. أنشئ حساب المشرف بالبريد `tomasebead@gmail.com` وكلمة مرور آمنة.
4. أنشئ قاعدة Firestore في وضع الإنتاج.
5. فعل Firebase Storage.
6. انشر `firestore.rules` و`storage.rules` مع Firebase CLI.

## قواعد الأمان

ملفات القواعد داخل المشروع تسمح بالجميع بقراءة المعرض، ولا تسمح بالإضافة أو الحذف إلا لحساب البريد المحدد.

انشر الموقع والقواعد بالأوامر:

```bash
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy
```

لا تشارك كلمة مرور المشرف. لا تستخدم `file://` لتشغيل الموقع؛ شغله عبر خادم محلي أو انشره عبر Firebase Hosting.
