# architecture-insuretech

Проектная работа 8 спринта Yandex Practicum (роль архитектора ПО для InsureTech).

## Структура репозитория

| Каталог | Что внутри |
| --- | --- |
| [`Task1`](./Task1) | Технологическая архитектура to-be (draw.io XML + `SOLUTION.md`) |
| [`Task2`](./Task2) | Динамическое масштабирование: манифесты, HPA по памяти, HPA по RPS через Prometheus, скрипт Locust, логи прогона |
| [`Task3`](./Task3) | Анализ проблем (`PROBLEMS.md`) + Event-Driven C4-диаграмма (Kafka + Outbox) |
| [`Task4`](./Task4) | C4-диаграмма для продажи ОСАГО (`osago-aggregator`, gRPC streaming, SSE, паттерны отказоустойчивости) |
| [`Task5`](./Task5) | GraphQL-схема для `client-info` |
| [`Task6`](./Task6) | Конфиг Nginx с rate limiting (10 req/min → 429) |
