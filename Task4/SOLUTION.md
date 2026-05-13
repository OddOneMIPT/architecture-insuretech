# Task 4 — Продажа ОСАГО (osago-aggregator): пояснение к схеме

Файл: `InsureTech_C4_containers_to-be_task4.drawio` — расширение C4 из Task 3.

## Контекст 

- Новый продукт: онлайн ОСАГО. Пользователь заполняет заявку с данными авто → опрос всех страховых, постепенный показ предложений по мере поступления.
- Каждая страховая: REST с 2 эндпоинтами (создать заявку, получить предложение).
- Максимальное время ожидания ответа от страховой — **60 секунд**.
- Пиковая нагрузка — **2,5 тыс. одновременных пользователей**, создающих заявки.
- Подход к получению продуктов/тарифов остаётся прежним (см. Task 3, события Kafka).
- Выделяется отдельный сервис `osago-aggregator`.
- Прочая функциональность ОСАГО — в `core-app`.

## Ключевые решения

### 1. Нужно ли osago-aggregator хранилище данных — да, PostgreSQL + Redis-кэш

Причины:
- **Долгое поведение «запрос-ответ»**: создание заявки занимает до 60 секунд, страховые отвечают разновременно. Если хранить состояние опроса в памяти пода, при рестарте/масштабировании пода всё теряется.
- **Несколько экземпляров osago-aggregator**: состояние сессии должно быть общим для всех подов (sticky-session по поду не будет работать, под можем убить в любой момент через HPA).
- **Идемпотентность и дедупликация**: чтобы retry не задвоил заявку в страховой, нужно хранить идемпотентные ключи запросов.
- **Аудит и аналитика**: бизнес захочет анализировать конверсию по страховым.

`osago-aggregator-db` (PostgreSQL): таблицы `quote_sessions`, `insurer_requests` (по одной на каждую страховую × сессию), `offers` (полученные предложения).

`Redis` (опционально): горячий кэш свежих предложений, чтобы быстро отдавать их клиенту, не делая SELECT на каждое обновление SSE.

### 2. API osago-aggregator → core-app

`core-app` создаёт сессию опроса и должен **постепенно получать** предложения по мере прихода от страховых. Поэтому:

- **POST `/quotes`** (REST/gRPC unary) — синхронное создание сессии (возвращает `sessionId`).
- **Streaming результатов**: используем **gRPC server-streaming** `Stream getOffers(sessionId) returns (stream Offer)`.
  Альтернатива — Kafka topic `quote.offers` с фильтрацией по sessionId на стороне core-app; пригодилось бы при > 2 потребителях, но здесь поток идёт ровно в core-app — gRPC стрим экономит инфраструктуру.
- **Транспорт между core-app и osago-aggregator** — gRPC over HTTP/2. На схеме отрисовано отдельной стрелкой «gRPC (unary + server-streaming)».

### 3. API web → core-app

Веб-приложению нужно показывать предложения «как только пришли». Опции: long-poll, WebSocket, **SSE (Server-Sent Events)**. Выбираем **SSE**:

- проще WebSocket, работает по обычному HTTP/2 (CDN-friendly, дружелюбен к корпоративным прокси клиентов);
- однонаправленный поток server→client как раз подходит (клиент инициирует через POST + GET stream);
- встроенный авто-reconnect в EventSource API.

На схеме отрисовано **новой стрелкой** «Web ↔ core-app: SSE» (отдельно от существующего REST).

### 4. Распределение нагрузки и состояние при нескольких экземплярах

`osago-aggregator` крутится в N подах. Решения:

- **Состояние сессии — в БД**, не в памяти; любой под может продолжить.
- **Опрос страховых — через job-queue в Kafka topic `osago.poll_tasks`**. После создания сессии в БД osago-aggregator публикует N тасков (по числу страховых). Один из подов забирает таск, делает запрос в страховую, пишет результат в БД и публикует `osago.offer.received`.
- **Доставка предложений в core-app**: тот под osago-aggregator, к которому core-app подключился gRPC-стримом, подписан на `osago.offer.received` (через Kafka) и пересылает релевантные офферы по sessionId в стрим.
- **Sticky-session для SSE** между web и core-app — нужен на уровне Ingress (`affinity=cookie`), чтобы клиент держал EventSource на одном поде core-app.

### 5. Паттерны отказоустойчивости

На схеме:

| Где | Паттерн | Зачем |
| --- | --- | --- |
| osago-aggregator → каждая страховая | **Timeout** | Hard cap 60s  на ответ страховой |
| osago-aggregator → каждая страховая | **Retry** (exponential backoff, max 3 retry, idempotency key) | Прозрачно ретраим транзиентные 5xx/network errors, не задваивая заявку |
| osago-aggregator → каждая страховая | **Circuit Breaker** | Если страховая «лежит» (например >50% ошибок за 30s), на 1 минуту перестаём её опрашивать; в офферах помечаем «недоступно» |
| Web/Партнёры → core-app (через API Gateway) | **Rate Limiter** | Защита от перегрузки на 2,5k одновременных пользователей и проблемного B2B (см. Task 6) |
| core-app → osago-aggregator (gRPC) | **Timeout** | Чтобы зависший osago-aggregator не блокировал core-app |
| core-app → osago-aggregator (gRPC) | **Retry** | Только на unary `POST /quotes`; streaming не ретраят, переподключаются |
| osago-aggregator → osago-aggregator-db | **Retry + Timeout** | Стандартные настройки connection pool |

### 6. Что НЕ меняется

- Структура event-driven из Task 3 — `product.updated`, `tariff.updated`, `policy.issued` через Kafka, Outbox в core-app и ins-product-aggregator.
- Уже существующие сервисы (client-info, ins-comp-settlement) — в этом задании не затрагиваются.

## Что появилось на новой схеме

| Сущность | Тип | Комментарий |
| --- | --- | --- |
| `osago-aggregator` | Container | Новый сервис, N подов |
| `osago-aggregator-db` | Container (PostgreSQL) | Сессии опроса, идемпотентные ключи |
| `Redis (osago cache)` | Container | Горячий кэш предложений |
| `Kafka` topics | — | `osago.poll_tasks`, `osago.offer.received` |
| Стрелка `core-app → osago-aggregator` | gRPC unary + server-streaming | Новая |
| Стрелка `web → core-app` | SSE | Новая, явно отрисована |
| Стрелка `osago-aggregator → страховые` | REST | С паттернами Timeout/Retry/CB |
