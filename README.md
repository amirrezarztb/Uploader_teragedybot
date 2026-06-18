name=README.md
# Telegram Uploader Bot (Production-ready)

این پروژه یک ربات تلگرام برای آپلود و مدیریت ویدئوها با رابط فارسی است و برای اجرا در محیط production ساخته شده است.

ویژگی‌ها:
- اجباری‌سازی عضویت کانال با cache و fallback
- احراز هویت ادمین امن (Set-based)
- اعتبارسنجی ورودی‌ها
- ذخیره‌سازی ایمن فایل‌محور (atomic write + write queue)
- ارسال با retry و fallback (دانلود و آپلود مجدد)
- حذف زمانبندی‌شده پایدار که پس از ری‌استارت بازیابی می‌شود
- جداسازی لایه‌ها: config, middleware, services, handlers, utils

فایل‌های مهم:
- src/index.js
- src/config.js
- src/middleware/*
- src/services/*
- src/handlers/*
- src/utils/*
- data/videos.json, data/users.json, data/delete-jobs.json

نصب و اجرا (عمومی):
1. از روی `.env.example` یک فایل `.env` بسازید و مقادیر واقعی را وارد کنید:
   ```bash
   cp .env.example .env
   # و سپس .env را با ویرایشگر خود باز و مقادیر را وارد کنید
