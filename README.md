# مهندس ترمز — نسخه آماده انتشار

این بسته برای جایگزینی محتوای ریشه ریپوی `poyanshz/MOHANDESTORMOZ` آماده شده است.

## انتشار در GitHub Pages
1. محتوای همین پوشه را مستقیماً در ریشه شاخه `main` ریپو قرار دهید؛ خود پوشه یا فایل ZIP را آپلود نکنید.
2. در صورت درخواست GitHub، فایل‌های هم‌نام قبلی را Replace کنید.
3. در `Settings → Pages` مطمئن شوید Source روی `Deploy from a branch`، Branch روی `main` و Folder روی `/ (root)` است.
4. پس از اتمام Deploy، سایت را با آدرس زیر باز کنید:
   https://poyanshz.github.io/MOHANDESTORMOZ/

## PWA
- `manifest.webmanifest` و آیکون‌های 192 و 512 پیکسل اضافه شده‌اند.
- `sw.js` با نام کش جدید `mohandes-tormoz-v2` کش قدیمی را پاک می‌کند.
- مسیرهای manifest و service worker نسبی هستند تا روی GitHub Pages در زیرمسیر ریپو درست کار کنند.
- برای اعمال نسخه تازه روی دستگاه‌هایی که نسخه قبلی را نصب کرده‌اند، یک بار سایت را با اینترنت باز و صفحه را Refresh کنید.

## نکته
فایل‌های قالب و پوشه `assets` باید در کنار `index.html` و در ریشه ریپو قرار بگیرند.
