# FaTv
<p align="center">
  <img src="fatv.svg" alt="FaTv" width="100%">
</p>


کاتالوگ شبکه‌های تلویزیونی فارسی‌زبان
همراه با اسکرپر خودکار

## لینک‌ها

| چی | لینک |
| --- | --- |
| ریپو | https://github.com/DarkNamaTv/FaTv |
| کاتالوگ JSON | https://raw.githubusercontent.com/DarkNamaTv/FaTv/main/data/channels.json |
| سید CSV | https://raw.githubusercontent.com/DarkNamaTv/FaTv/main/data/seed-data.csv |
| آینهٔ فید | https://raw.githubusercontent.com/DarkNamaTv/FaTv/main/mirror/posts |
| لوگوها | https://github.com/DarkNamaTv/FaTv/tree/main/data/logos |
## دیتا

- `data/channels.json` — کاتالوگ اصلی (فعلاً ۳۲۹ شبکه / ۲۰ دسته)؛ هر شبکه اسم فارسی و
  انگلیسی، لوگو، استریم اصلی و سرورهای بکاپ دارد.
- `data/seed-data.csv` — همان دیتا در قالب CSV سید (BOM ،CRLF) برای ایمپورت در دیتابیس.
- `data/logos/` — حدود ۴۰۰ لوگوی استخراج‌شده از خودِ اپ (self-host).
- `mirror/` — کپی فید رمزنگاری‌شده داخل همین ریپو؛ روزی دو بار با اکشن تازه می‌شود تا
  هیچ مصرف‌کننده‌ای به هاست ثالث نیاز نداشته باشد.
- `reports/apk-analysis.json` — گزارش تحلیل APK؛ کلید و IV هم اینجاست
  (`decryption.keyHex` / `decryption.ivHex`) و هم باید در سکرت‌های ریپو ست شود.
