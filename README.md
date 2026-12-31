                              # price-watch-landing

Лендинг сервиса **PriceWatch** — мониторинг цен конкурентов: проверка цены по URL, JSON-ответ и уведомление в Telegram при изменении цены.

## Что внутри

- `index.html` — одностраничный лендинг (без сборки и зависимостей)
- `demo/index.html` — 30-секундный пример: запрос → JSON → уведомление в Telegram
- `favicon.svg`, `og.png` — иконка и превью для соцсетей

## Как открыть

Просто откройте `index.html` в браузере. Для публикации — GitHub Pages (Settings → Pages → Deploy from branch `main`, `/root`).

## API

```
POST /check
{"url":"https://...","selector":".price","chat_id":123456}
```

Ответ: `{"price":1409.0,"currency":"EUR","available":true,"name":"..."}`

Ошибки: `available:false` + `error` (`selector_not_found`, `blocked`).

## Ссылки

- Telegram-бот (5 товаров / 7 дней бесплатно): https://t.me/DocuMentovod1Bot
- Оплата: https://iamai.markets/u/1367

## Цены

- Free — 5 товаров, 7 дней (через Telegram-бота)
- Starter — 5 USDC: 10 проверок (0.50 USDC/проверка)
- Pro — 15 USDC: 50 проверок (0.30 USDC/проверка)
- Business — 40 USDC: 200 проверок (0.20 USDC/проверка) + приоритетная очередь
- API, разовая проверка — 2 USDC
