# API ساخت خودکار کانفیگ

این API برای اتصال یک بات یا بک‌اند پنل دیگر به Worker آماده شده است؛ پنل اتوماسیون جداگانه‌ای ساخته نمی‌شود.

## مسیر و احراز هویت

- متد و مسیر: `POST /api/automation/configs`
- هدر: `Authorization: Bearer <CONFIG_API_TOKEN>`
- binding لازم در Cloudflare Worker: یک **Secret** با نام `CONFIG_API_TOKEN`. تا وقتی این Secret تنظیم نشود، endpoint پاسخ `503` می‌دهد.
- بدنه باید JSON و حداکثر ۱۶ کیلوبایت باشد؛ فیلدهای ناشناخته رد می‌شوند.

## محدودهٔ دسترسی

این توکن فقط می‌تواند یک کاربر/کانفیگ تازه بسازد. دسترسی به فهرست کاربران، ویرایش، حذف، فعال/غیرفعال‌کردن، تغییر تنظیمات پنل، یا Cloudflare API نمی‌دهد. ساخت از همان منطق ایجاد فعلی `/api/users` استفاده می‌کند. نام کاربری اجباری و حداکثر ۳۲ نویسه است؛ UUID را Worker خودش می‌سازد؛ نام تکراری با پاسخ `409` رد می‌شود.

فیلدهای اختیاری مجاز: `limit_gb`, `expiry_days`, `limit_req`, `ips`, `tls`, `port`, `fingerprint`, `ip_limit`, `block_porn`, `block_ads`, `frag_len`, `frag_int`, `advanced_frag`, `cipher_suites`, `tls_mask`, `ech`, `user_proxy_iata`, `user_socks5`, `user_proxy_ip`, `auto_reset_vol_days`, `auto_reset_req_days`, `auto_rotate_ip`, `rotate_time`, `ip_operator`, `ip_count`, `auto_rotate_user_proxy`, `start_on_first_connect`, `enable_direct`, `connection_type`, `protocols`.

## نمونه

```http
POST /api/automation/configs HTTP/1.1
Authorization: Bearer <CONFIG_API_TOKEN>
Content-Type: application/json

{
  "username": "bot-user-01",
  "limit_gb": 50,
  "expiry_days": 30,
  "limit_req": 100000,
  "port": "443",
  "connection_type": "vless",
  "enable_direct": true
}
```

پاسخ موفق `201 Created` شامل `username`، UUID ساخته‌شده، و لینک‌های `subscription_url` و `yaml_url` است. خود Worker محتوای این لینک‌ها را با generatorهای فعلی `/sub/{uuid}` و `/yaml/{uuid}` می‌سازد.

```json
{
  "success": true,
  "username": "bot-user-01",
  "uuid": "<generated-uuid>",
  "subscription_url": "https://worker.example/sub/<generated-uuid>",
  "yaml_url": "https://worker.example/yaml/<generated-uuid>"
}
```

**مهم:** مسیرهای subscription فعلی عمومی‌اند؛ UUID و URLهای برگشتی را مثل اطلاعات محرمانه نگه دارید. این مسیر برای بات یا پنلِ دارای backend طراحی شده و CORS عمومی فعال نیست؛ توکن را داخل کد مرورگر قرار ندهید.

## وضعیت آماده‌سازی

کد و wrapper محلی Worker به‌روز می‌شوند، اما هیچ تغییری روی Cloudflare اعمال نشده و هیچ توکن فعالی ساخته نشده است. برای فعال‌سازی تولیدی باید جداگانه دربارهٔ deploy و تنظیم Secret با نام `CONFIG_API_TOKEN` تأیید شود. این پیاده‌سازی محدودیت اندازهٔ درخواست و کنترل دسترسی دارد، اما rate limit اختصاصی ندارد؛ اگر endpoint در معرض ترافیک عمومی قرار بگیرد، باید Cloudflare rate-limiting نیز تنظیم شود.
