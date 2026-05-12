# Task 3 — Event-Driven архитектура: пояснение к схеме

## Что появилось в обновлённой C4-диаграмме (`InsureTech_C4_containers_to-be_task3.drawio`)

1. **Apache Kafka** — добавлен как отдельный контейнер внутри границы InsureTech.
   Топики:
   - `product.updated` — изменения справочника продуктов от страховых.
   - `tariff.updated` — изменения тарифов.
   - `policy.issued` — факт оформления страховки в core-app.
2. **Outbox-таблица** в `core-app` (в `core-db`) и `ins-product-aggregator` (в его БД, она тоже добавлена) — обозначены как отдельные сущности внутри БД, плюс фоновый publisher (Kafka Connect / Debezium / собственный).
3. **Новые стрелки событий** (Kafka, async):
   - `ins-product-aggregator` → Kafka → `core-app` (подписка на `product.updated`, `tariff.updated`).
   - `ins-product-aggregator` → Kafka → `ins-comp-settlement` (та же подписка).
   - `core-app` → Kafka → `ins-comp-settlement` (подписка на `policy.issued`).
4. **Удалены** периодические REST-стрелки:
   - `core-app` → `ins-product-aggregator` polling каждые 15 минут.
   - `ins-comp-settlement` → `ins-product-aggregator` ночной запрос.
   - `ins-comp-settlement` → `core-app` ночной запрос за оформленными страховками.
5. **Оставлен** синхронный REST `core-app` → `ins-product-aggregator` для on-demand сценариев (например, ОСАГО — см. Task 4), но он будет защищён паттернами в Task 4.

## Почему именно Transactional Outbox

При публикации события прямо из бизнес-кода (commit БД, потом `producer.send`) при крэше между шагами либо теряется событие, либо публикуется дубль. Outbox делает изменение БД и постановку события в очередь одной транзакцией:

```
BEGIN;
  INSERT INTO policies ...;
  INSERT INTO outbox (aggregate, type, payload) VALUES (...);
COMMIT;
```

Отдельный publisher (или Debezium на WAL) читает `outbox`, публикует в Kafka, помечает строку отправленной. Гарантия — at-least-once. Потребители делают идемпотентную обработку по event id.

Применяем Outbox в **core-app** (источник `policy.issued`) и **ins-product-aggregator** (источник `product.updated`, `tariff.updated`).

В **ins-comp-settlement** outbox не нужен: сервис только потребитель + ежемесячный батч отправки в страховые. На стороне отправки в страховые отдельно появится retry/idempotency, но это уровень детализации Task 4.

## Что в `core-app` остаётся

- Локальная реплика продуктов/тарифов сохраняется (для быстрого отображения каталога).
- Обновление реплики — по событиям из Kafka, а не по polling.
- При оформлении — обычная транзакция в `core-db`, дополнительно запись в outbox для последующего `policy.issued`.

## Что в `ins-comp-settlement` остаётся

- Локальная реплика продуктов/тарифов — по событиям.
- Накопление реестра оформленных страховок — по событиям `policy.issued` (инкрементально, в реальном времени).
- Ночной batch превращается в финализацию (закрыть период, отправить в страховые) — без массового pull.

