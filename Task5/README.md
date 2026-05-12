# Task 5 — GraphQL для client-info

## Что лежит в этой директории

- `client-info.graphql` — целевая схема GraphQL, заменяющая REST API сервиса client-info.

## Почему переходим на GraphQL

Текущий REST API client-info вынужденно «нарезан» на множество мелких ресурсов
(`/clients/{id}`, `/clients/{id}/documents`, `/clients/{id}/relatives`, и так далее
для всех ~500 атрибутов карточки клиента), чтобы потребители не тянули лишние данные.

Эта нарезка порождает две проблемы:

1. **Overfetching при одиночных вызовах** — даже простой эндпоинт `/clients/{id}`
   возвращает всё ядро карточки, хотя web-app нужны, скажем, только ФИО и возраст.
2. **N+1 у потребителя** — один сценарий (например, оформление страховки в core-app)
   требует сразу `Client + Documents + Relatives + ...`, и каждый объект тянется
   отдельным REST-запросом. На фоне роста RPS это умножает нагрузку на сервис.

## Что меняет GraphQL

- **Один эндпоинт** `POST /graphql` вместо набора `/clients/{id}/...`.
- **Потребитель сам выбирает поля и связи**: фронт может попросить
  `{ client(id: "1") { name } }`, а core-app — `{ client(id: "1") { name documents { type number } relatives { name } } }`.
- **Batch-запрос `clients(ids: [ID!]!)`** — один сетевой round-trip вместо N.
- **Резолверы для `Client.documents` и `Client.relatives`** заменяют отдельные REST-ресурсы;
  внутри client-info ставится DataLoader для борьбы с внутренним N+1.

## Покрытие REST → GraphQL

| REST                                | GraphQL                                                   |
| ----------------------------------- | --------------------------------------------------------- |
| GET `/clients/{id}`                 | `query { client(id: "...") { id name age } }`             |
| GET `/clients/{id}/documents`       | `query { client(id: "...") { documents { ... } } }`       |
| GET `/clients/{id}/relatives`       | `query { client(id: "...") { relatives { ... } } }`       |
| (нет) batch по нескольким клиентам  | `query { clients(ids: ["a","b"]) { name documents {...} } }` |

Все REST-операции покрыты; добавлен один батч-запрос для оптимизации core-app.
