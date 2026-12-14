# قالب صفحة هبوط عربية (RTL)

قالب صفحة هبوط عربية كاملة، مبني بـ **HTML وCSS وJavaScript بس**، بدون أي مكتبات ولا أدوات بناء. القالب من تطوير [وكالة صُنع](https://sonoa.online) وبيتستخدم كنقطة بداية لأي لاندنج بيدج عربي: **قالب وديمو من شغلنا الداخلي، مش مشروع عميل**.

![معاينة القالب](assets/screenshot.png)

**معاينة مباشرة:** https://sonoa-agency.github.io/rtl-landing-template/

## إيه اللي بيوضحه؟

- **عربي أولاً**: اتجاه RTL كامل، خط Tajawal، وتعليقات الكود بالعربي.
- **خفيف وسريع**: صفر اعتماديات، الصفحة تفتح في أقل من ثانية.
- **موبايل أولاً**: يتجاوب مع كل المقاسات.
- **هوية بمتغيرات CSS**: غيّر الألوان والخط والمسافات من `:root` في أول `css/style.css`.
- **تفاعلات جاهزة**: قائمة موبايل، عدّادات متحركة، ظهور عند التمرير، وتحقق من النموذج برسائل عربية.
- **إتاحة وصول**: `aria` للقائمة والنموذج، واحترام `prefers-reduced-motion`.

## التقنيات

HTML5 + CSS3 (متغيرات CSS، Grid، Flexbox) + JavaScript عادي (DOM API). لا React، لا Sass، لا bundler.

## التشغيل

لا يحتاج أي تثبيت، افتح `index.html` في المتصفح مباشرة، أو شغّل خادماً محلياً:

```bash
# أي من الأمرين
npx serve .
python3 -m http.server 8000
```

## التخصيص

| ماذا تريد أن تغيّر؟ | أين؟ |
| --- | --- |
| الألوان والخط والمسافات | متغيرات `:root` في `css/style.css` |
| النصوص والأقسام | `index.html` (كل قسم معلّق) |
| ربط نموذج التواصل بخدمة إرسال | التعليق داخل `js/main.js` (الجزء 5) |

## هيكل المشروع

```
├── index.html      # الصفحة الوحيدة (كل الأقسام)
├── css/style.css   # الهوية + التخطيط + التجاوب
├── js/main.js      # القائمة، العدّادات، الظهور، النموذج
└── assets/         # الصور ولقطات الشاشة
```

## الرخصة

MIT: استخدمه بحرية في مشاريعك التجارية والشخصية.

## عن صُنع

صُنع وكالة تسويق إلكتروني وبرمجة، بتشتغل مع شركات صغيرة ومتوسطة في مصر وخارجها. بنبني مواقع ومتاجر وأنظمة، وبنعمل التسويق اللي بيحرّكها. الكود هنا جزء من شغلنا الداخلي اللي بنشاركه، وتقدر تشوف باقي شغلنا على [sonoa.online](https://sonoa.online).

---

# Arabic RTL Landing Template

A complete Arabic landing page built with **plain HTML, CSS and JavaScript**, zero libraries, zero build step. Built by [Sonoa Agency](https://sonoa.online) as a starting point for Arabic landing pages. This is an **in-house template and demo, not client work**.

![Template preview](assets/screenshot.png)

## What it demonstrates

- **Arabic first**: full RTL layout, the Tajawal font, and Arabic comments in the code.
- **Light and fast**: no dependencies, the page opens in under a second.
- **Mobile first**: responsive at every width.
- **Brand by CSS variables**: colors, font and spacing all live in `:root` at the top of `css/style.css`, so a rebrand happens in one place.
- **Interactions included**: mobile menu, animated counters, scroll reveal, and form validation with Arabic messages.
- **Accessibility**: `aria` on the menu and the form, and `prefers-reduced-motion` respected.

## Stack

HTML5 + CSS3 (custom properties, Grid, Flexbox) + plain JavaScript (DOM API). No React, no Sass, no bundler.

## Running it

Nothing to install: open `index.html` in a browser, or serve the folder locally:

```bash
# either one
npx serve .
python3 -m http.server 8000
```

## Customizing

| What you want to change | Where |
| --- | --- |
| Colors, font, spacing | the `:root` variables in `css/style.css` |
| Copy and sections | `index.html` (every section is commented) |
| Wiring the contact form to a service | the comment inside `js/main.js` (part 5) |

## Project structure

```
├── index.html      # the single page (all sections)
├── css/style.css   # brand + layout + responsiveness
├── js/main.js      # menu, counters, reveal, form
└── assets/         # images and screenshots
```

## License

MIT licence: use it freely in commercial and personal projects.

## About Sonoa

Sonoa is a digital marketing and software agency working with small and medium businesses in Egypt and abroad. We build websites, stores and systems, and we run the marketing that moves them. The code here is part of our in-house work that we share openly, see the rest at [sonoa.online](https://sonoa.online).
