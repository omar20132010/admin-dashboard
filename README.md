# لوحة تحكم إدارية متكاملة · Admin Dashboard

واجهة **لوحة تحكم (Admin Dashboard)** مبنية بـ **HTML** و **CSS** فقط، بدون أي JavaScript.
مشروع تدريبي على تصميم واجهات متجاوبة، مُخصص باسم **عبدالرحمن شاهين**.

A fully responsive admin dashboard UI built with **HTML** and **CSS** only — no JavaScript, no frameworks, no build step.

**Live demo:** https://omar20132010.github.io/admin-dashboard/

---

## الصفحات · Pages

| # | الصفحة | Page | الملف |
|---|---------|------|-------|
| 1 | الرئيسية | Dashboard | `index.html` |
| 2 | الإعدادات | Settings | `settings.html` |
| 3 | الملف الشخصي | Profile | `profile.html` |
| 4 | المشاريع | Projects | `projects.html` |
| 5 | الكورسات | Courses | `courses.html` |
| 6 | الأصدقاء | Friends | `friends.html` |
| 7 | الملفات | Files | `files.html` |
| 8 | الباقات | Plans | `plans.html` |

## المميزات · Features

- تصميم متجاوب بالكامل (CSS Grid + Flexbox) يشتغل على الموبايل والتابلت والديسكتوب.
- سايدبار تنقّل موحّد بين الصفحات الثمانية.
- أيقونات **Font Awesome** مضمّنة محليًا (بدون CDN).
- خط **Open Sans**.
- كروت إحصائيات، شريط تقدّم، جداول بيانات، نماذج إدخال، مفاتيح تشغيل، وبطاقات أسعار — كلها بـ CSS.
- كود CSS مقسّم إلى `framework.css` (أدوات مساعدة) و `master.css` (تنسيق الصفحات).

## هيكل المشروع · Project structure

```
admin-dashboard/
├── index.html          # Dashboard
├── settings.html
├── profile.html
├── projects.html
├── courses.html
├── friends.html
├── files.html
├── plans.html
├── css/
│   ├── all.min.css     # Font Awesome
│   ├── framework.css   # Helper classes
│   └── master.css      # Page styling
├── imgs/               # Images and illustrations
└── webfonts/           # Font Awesome webfonts
```

## التشغيل · Run locally

حمّل المشروع وافتح `index.html` في أي متصفح. مفيش أي أدوات بناء أو تثبيت مطلوب.

## المؤلف · Author

**عبدالرحمن شاهين — Abdulrahman Shaheen**
