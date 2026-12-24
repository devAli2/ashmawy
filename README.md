# صفحات GitHub Pages — تطبيق مسلسل عشماوي

هذا المجلد يحتوي صفحات الموقع الثابت (HTML/CSS) الخاصة بالتطبيق:

- `index.html` — الصفحة الرئيسية
- `privacy.html` — سياسة الخصوصية
- `contact.html` — تواصل معنا
- `style.css` — التنسيق المشترك
- `assets/icon.png` — أيقونة التطبيق المستخدمة في الصفحات

## خطوات النشر على GitHub Pages

1. أنشئ مستودعاً عاماً (Public) جديداً باسم **`ashmawy`** على حساب GitHub الخاص بك (`devali2`).
2. ارفع **محتويات هذا المجلد** (وليس المجلد نفسه) إلى الجذر الرئيسي للمستودع: `index.html` و`privacy.html` و`contact.html` و`style.css` ومجلد `assets`.
3. من صفحة المستودع: **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** (أو master) — Folder: **/ (root)**
   - اضغط **Save**.
4. انتظر دقيقة أو دقيقتين، ثم ستكون الروابط:

   - https://devali2.github.io/sultaneldeep/
   - https://devali2.github.io/sultaneldeep/privacy.html
   - https://devali2.github.io/sultaneldeep/contact.html

## ملاحظة مهمة

روابط التطبيق في `lib/utils/app_links.dart` مضبوطة مسبقاً على هذه الروابط الثلاثة.
إذا اخترت اسم مستودع مختلفاً فعدّل `privacyUrl` و`contactUrl`
في `lib/utils/app_links.dart` ثم أعد بناء التطبيق.
