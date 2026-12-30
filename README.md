# Spotify Downloader Bot

ربات تلگرام دانلود آهنگ از **اسپاتیفای (Spotify)** با کیفیت MP3 (همراه با کاور آلبوم، عنوان و نام خواننده) و پنل مدیریت مینی‌اپ اختصاصی برای مالک.

## قابلیت‌ها
- دانلود مستقیم آهنگ از لینک‌های `open.spotify.com/track/...` و `spotify.link/...` (کیفیت 128k / 320k)
- ارسال فوری با `URLInputFile` + کش هوشمند `file_id` در SQLite (WAL)
- اتصال دائمی `aiohttp` با Keep-Alive و پشتیبانی از هم‌زمانی بالا (`MAX_CONCURRENT`)
- پنل مینی‌اپ فقط برای مالک: جوین اجباری (با عنوان دلخواه دکمه)، آمار لحظه‌ای، مصرف RAM/CPU/دیسک و تبلیغات زمان‌بندی‌شده شمسی

## نصب
1. پایتون ۳.۱۰+ و **ffmpeg** نصب باشد (`ffmpeg -version` را تست کنید).
2. `pip install -r requirements.txt`
3. فایل `.env.example` را به `.env` تغییر نام دهید و `BOT_TOKEN`، `OWNER_ID`، `WEBAPP_URL`، `GFW_API_BASE` و `GFW_SP_KEY` را پر کنید.
4. `python bot.py`
5. در تلگرام به ربات `/start` بزنید؛ دکمه‌ی «⚙️ پنل» کنار کادر پیام برای مالک ظاهر می‌شود.

## آدرس HTTPS برای مینی‌اپ (الزامی)
تلگرام فقط آدرس HTTPS را برای مینی‌اپ قبول می‌کند. پورت ۸۰۸۰ را پشت یکی از این‌ها قرار دهید:
- **تست سریع:** `cloudflared tunnel --url http://localhost:8080` ← آدرس `https://….trycloudflare.com` را در `WEBAPP_URL` بگذارید.
- **دائمی با دامنه (Caddy):**
  ```
  bot.example.com {
      reverse_proxy localhost:8080
  }
  ```
