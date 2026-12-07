# المسار الذكي — خريطة مصر

An Arabic route planner for Egypt: click two points on the map or search for places, and it draws driving routes with distance and time, using public OpenStreetMap services for geocoding and routing.

## عن المشروع

صفحة HTML واحدة (Leaflet) لتخطيط المسارات داخل مصر. تنقر على الخريطة لتحديد نقطة البداية والنهاية، أو تبحث بالاسم، فترسم الصفحة المسار وتحسب المسافة والزمن.

## المزايا

- **تحديد النقاط:** بالنقر على الخريطة أو بالبحث بالاسم.
- **أربعة أنواع مسار:** الأسرع، الأقصر، الأرخص، الأقل تكلفة.
- **خرائط أساس:** قمر صناعي (الافتراضي)، داكن، فاتح.
- **واجهة عربية RTL**، مع إعادة تعيين سريعة.

## التشغيل

افتح الرابط المباشر (GitHub Pages) أو نزّل `index.html` وافتحه في متصفح حديث. تحتاج الصفحة اتصالًا بالإنترنت: Leaflet وFont Awesome يُحمّلان من CDN، وبلاطات الخريطة من Esri وCARTO.

## اعتماد على خدمات عامة

البحث بالاسم يرسل النص المكتوب إلى خدمة **Nominatim** (`nominatim.openstreetmap.org`) لتحويله إلى إحداثيات، وحساب المسار يرسل نقطتي البداية والنهاية إلى **OSRM** (`router.project-osrm.org`). كلاهما خدمة عامة مجانية من مشروع OpenStreetMap، ولهما حدود استخدام، وقد يتأخر الرد أو يتوقف مؤقتًا لو زاد الضغط. الصفحة لا ترسل شيئًا إلى أي مكان آخر، ولا تخزّن شيئًا في المتصفح.

## ملاحظة

خريطة الشوارع (بلاطات openstreetmap.org) كانت الخيار الأول في القائمة وأُزيلت لأنها لم تكن تعمل، والآن الافتراضي هو القمر الصناعي.

## التقنيات

HTML وCSS وJavaScript في ملف واحد، مع Leaflet 1.9.4. لا خطوة بناء ولا اعتماديات محلية.

---

GIS / web-mapping work: [github.com/ammarmohmaeda](https://github.com/ammarmohmaeda) · [Morphological Changes map](https://ammarmohmaeda.github.io/Morphological-Changes4/)
