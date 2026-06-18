# 🐱 مدونة القطط — مشروع مستقل

مدونة واحدة فقط (Single Page) عن عالم القطط، مستقلة بالكامل عن أي مشروع آخر.

## 📁 الملفات
```
cats-blog/
└── index.html   ← الصفحة الوحيدة (HTML + CSS + JS مضمّنة بالكامل)
```
لا توجد ملفات CSS أو JS خارجية محلية — كل شيء داخل ملف واحد، يعمل فوراً بمجرد فتحه في المتصفح.

## ✨ المحتوى
6 مقالات عن القطط مقسّمة على 5 تصنيفات:
- 🐾 السلالات (Breeds)
- 💉 الصحة (Health)
- 😼 السلوك (Behavior)
- 🐟 التغذية (Food)
- ✨ معلومات طريفة (Fun facts)

## 🎯 التفاعلات (JavaScript)
- تصفية المقالات حسب التصنيف
- زر "قراءة المزيد" يفتح/يغلق تفاصيل كل مقال
- تبديل الوضع الداكن/الفاتح (محفوظ في localStorage)
- إشعار Toast صغير عند التصفية

## 🚀 الرفع على GitHub Pages
```bash
git init
git add .
git commit -m "مدونة القطط"
git remote add origin https://github.com/USERNAME/cats-blog.git
git push -u origin main
```
ثم من **Settings > Pages** فعّل النشر من `main` — الرابط:
```
https://USERNAME.github.io/cats-blog/
```

## ✏️ التعديل
- لإضافة مقال جديد: كرر بنية `<div class="col-md-6 col-lg-4 blog-post-item" data-cat="...">` 
- لتغيير الألوان: عدّل متغيرات `--primary` و`--secondary` في `:root`
