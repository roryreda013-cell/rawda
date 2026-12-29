# موقع البورتفوليو — Rawda Mohamed

موقع HTML وCSS وJavaScript عادي. مفيش تثبيت ولا build.

## التشغيل على VS Code
1. فكي الضغط، ومن VS Code اختاري **File → Open Folder** وافتحي فولدر `site`.
2. نزلي إضافة **Live Server**، وبعدين كليك يمين على `index.html` واختاري **Open with Live Server**.
   (أو افتحي `index.html` بدبل كليك.)

## الملفات

    index.html        الصفحة الرئيسية
    projects.html     كل المشاريع (بحث وفلترة)
    project.html      صفحة المشروع: project.html?id=smart-closet
    contact.html  cv.html  404.html
    css/style.css     الشكل والألوان
    js/data.js        كل المحتوى  <-- ده اللي هتعدلي فيه
    js/app.js         كود العرض
    projects/<slug>/  صور وملفات كل مشروع
    assets/           الصورة الشخصية والـ CV والشهادات والخطوط

## إضافة صور وملفات لمشروع
1. حطي الملفات في فولدر المشروع، مثلاً `projects/smart-closet/`.
2. في `js/data.js` اكتبي أساميها في المشروع نفسه:

```js
"thumbnail": "cover.png",
"screenshots": ["app-home.png", "confusion-matrix.png", "dashboard-1.png"],
"files": ["report.pdf", "notebook.ipynb", "data.csv", "code.zip"],
"links": {
  "github": "https://github.com/USERNAME/REPO",
  "demo": "",
  "video": "https://youtu.be/XXXXXXXXXXX",
  "notebook": "",
  "dataset": ""
},
```

- اسم الملف لازم يكون مطابق بالحرف، حتى الحروف الكبيرة والصغيرة (GitHub بيفرق بينهم).
- أي صورة اسمها بيبدأ بـ `dashboard` بتظهر في قسم Dashboard previews.
- للفيديو: لينك YouTube، أو ملف mp4 من فولدر المشروع.

## إضافة مشروع جديد
انسخي بلوك مشروع كامل `{ ... },` جوه `PROJECTS`، غيري `slug` والبيانات، واعملي فولدر في `projects/` بنفس الـ slug.
`featured: true` بيظهره في الصفحة الرئيسية. ولو مش مشروع متاهة، ما تستخدميش `"motif": "maze"` (بيضيف الـ demo).

## بياناتك (في `SITE`)
- الصورة: حطيها في `assets/images/` واكتبي `"photo": "assets/images/me.jpg"`.
- الـ CV: حطيه في `assets/cv/` واكتبي `"cv": "assets/cv/Rawda-CV.pdf"`.
- اللينكات: `links` (email و linkedin و github و freelance).
- الفورم: خدي key مجاني من https://web3forms.com وحطيه في `web3formsKey`، وجربي ابعتي رسالة لنفسك.
- قبل ما تشاركي الموقع خلي `"showPlaceholders": false`.

الشهادات: ملفها في `assets/certificates/` واسمه في `"file"`. المهارات في `SKILLS`، والخط الزمني في `JOURNEY`.

## الرفع على GitHub Pages
1. اعملي repository جديد **Public** على github.com.
2. ارفعي **محتويات** فولدر `site` (مش الفولدر نفسه)، بحيث `index.html` يبقى في أول الـ repo.
   من **Add file → Upload files** أو من Source Control في VS Code.
3. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
4. بعد دقايق اللينك هيظهر في نفس الصفحة.

أي تعديل بعد كده: ارفعيه والموقع هيتحدث لوحده.

ملحوظة: أي ملف ترفعيه في repo عام الكل يقدر يشوفه، فما ترفعيش بيانات خاصة أو passwords. وGitHub بيرفض الملفات الأكبر من 100MB (ومن المتصفح الأكبر من 25MB).
