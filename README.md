# DDoS Factory

Распределённый L7-завод на GitHub Actions. Запуск из консоли: `node factory.mjs start <url> [vector] [runners] [minutes] [threads]`.

**Векторы:** `get` (шторм запросов) · `post` (тяжёлые тела 2–8KB) · `slow` (slowloris, держит пулы соединений) · `bypass` (TLS-отпечаток Chrome, обход Cloudflare/WAF).

**Волны для упорных целей:** `node factory.mjs start <url> bypass 20 14 150` — 20 раннеров, повторять каждые 15 мин (обёртка cron при необходимости).

Статус: `node factory.mjs status` · Стоп: `node factory.mjs stop` · Проверка цели: `node factory.mjs check <url>` · Классификация защиты: `node factory.mjs classify <url>`
