README — Building and testing the Windows EXE

هذا الملف يشرح خطوات بناء وتشغيل تطبيق Electron على ويندوز، وحل مشاكل شائعة (بالعربية).

الخطوات الأساسية لبناء الـ installer و EXE

1) إعداد بيئة العمل
- افتح PowerShell بصلاحيات المدير (Run as Administrator).
- تأكد من أنك داخل مجلد المشروع:

```powershell
cd "C:\Users\moaye\Desktop\stylo mangment"
```

2) تثبيت الحزم (إذا لم تفعل ذلك بعد):

```powershell
npm install
```

3) تنظيف كاش electron-builder (مستحسن إذا فشلت محاولات سابقة بسبب تنزيل أدوات خارجية):

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\electron-builder\Cache\winCodeSign" -ErrorAction SilentlyContinue
```

4) تشغيل البناء (يبني `dist/` ثم يولّد `release/win-unpacked` و/أو installer):

```powershell
npm run electron:build
```

5) تشغيل التطبيق المجمّع (نسخة غير مثبّتة):

```powershell
& "C:\Users\moaye\Desktop\stylo mangment\release\win-unpacked\Stylo Management.exe"
```

ماذا تفعل إذا ظهر خطأ "Cannot create symbolic link" أثناء البناء
- السبب: عملية فكّ أرشيف أدوات `electron-builder` تحاول إنشاء symlinks، ونظامك يرفضها دون صلاحيات. حلول:
  1) شغّل PowerShell كمسؤول (الأسرع).
  2) أو فعّل Developer Mode من إعدادات ويندوز (Settings → For developers → Developer mode) بحيث يمكن إنشاء symlinks دون امتيازات مرتفعة.
  3) نظف الكاش كما في الخطوة 3 ثم أعد البناء.

ملاحظات تقنية
- قمت بتعديل `electron/main.cjs` ليستخدم `app.whenReady()` ويعالج مسارات `dist/index.html` في الحزم.
- Dev server ما زال يعمل على `http://localhost:5173` أثناء التطوير.
- إذا أردت توقيع التطبيق رقميًا للنشر الرسمي، ستحتاج شهادة وتكوين `electron-builder` لإعداد `win` codeSign.

ملفات مهمة
- `electron/main.cjs` — الشيفرة الرئيسية لتشغيل نافذة Electron.
- `release/win-unpacked/Stylo Management.exe` — الملف التنفيذي بعد البناء (إن تم بنجاح).
- `release/` — يحتوي المخرجات المؤقتة والـ installer إن تم إنشاؤه.
- `logs/` — سجلات التشغيل المحلية (convex، frontend، الخ).

التنظيف والأرشفة
- قمت بأرشفة ملفات GitHub والـ build artifacts إلى `archive/` داخل المشروع لتقليل الفوضى بينما تبقى النسخ الاحتياطية متاحة:
  - `archive/release_contents_list.txt` — ملخّص محتويات مجلد `release` مؤرشفة.
  - `archive/github_workflows_backup.txt` — نسخة وصفية لملفات `.github/workflows`.
  - `archive/GITHUB_PAGES_INSTRUCTIONS.md`, `archive/PUSH_INSTRUCTIONS.md`, `archive/GIT_PUBLISH.md` — نسخ محفوظة من ملفات التعليمات.

للاستعادة: انقل الملفات من `archive/` إلى مساراتها الأصلية.

أوامر مفيدة بعد التنظيف
```powershell
# نظف كاش electron-builder وVite
npm run local:clean

# أعد بناء التطبيق (إن أردت إنشاء installer مرة أخرى)
npm run electron:build
```

إضافة شعار/أيقونة للتطبيق
- ضع ملفات الأيقونة في المجلد `buildResources/` في جذر المشروع.
  - Windows: `buildResources/icon.ico`
  - macOS: `buildResources/icon.icns`
  - Linux: `buildResources/icon.png`

بعد وضع الأيقونة، أعد بناء التطبيق باستخدام:
```powershell
npm run electron:build
```

إن احتجت أن أفعل البناء هنا مجددًا أو أفحص مخرجات خطأ أخرى، ألصقها وسأحلّلها فورًا.