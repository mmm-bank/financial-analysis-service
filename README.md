# financial-analysis-service

Сервис чтения истории операций и финансовой аналитики (read-модель CQRS), а также воркеры-консьюмеры событий из RabbitMQ.

## Компоненты репозитория

В репозитории собраны три исполняемых сервиса:

1. **HTTP API (`main.go`, `:8080`)** — отдаёт историю и преагрегированную аналитику пользователю (требует `Authorization: Bearer <jwt>`):
   - `GET /finance/history` — список транзакций пользователя из PostgreSQL (`history_db`).
   - `GET /finance/analysis/expenses/{month_year}` — сводка расходов за месяц из MongoDB.
   - `GET /finance/analysis/income/{month_year}` — сводка доходов за месяц из MongoDB.
2. **`postgres-transaction-consumer` (`transaction_consumer/postgres/`)** — пул воркеров (`WORKER_POOL_SIZE`), читает очередь `postgres` в RabbitMQ и записывает переводы в `history_db` (`CALL add_transfer(...)`).
3. **`mongo-transaction-consumer` (`transaction_consumer/mongo/`)** — пул воркеров (`WORKER_POOL_SIZE`), читает очередь `mongo` в RabbitMQ и инкрементально обновляет помесячные документы `expenses` и `income` в MongoDB.

## Стек

Go, `chi/v5`, PostgreSQL (`pgx/v5`), MongoDB (`mongo-driver`), RabbitMQ (`streadway/amqp`), `zap`, `mmm-bank/infra`.

## Переменные окружения

| Переменная | Где используется | Описание |
|---|---|---|
| `POSTGRES_URL` | API, Postgres-консьюмер | Строка подключения к `history_db` |
| `MONGO_URL` | API, Mongo-консьюмер | Строка подключения к MongoDB (`financial_analysis`) |
| `RABBITMQ_URL` | Оба консьюмера | URL брокера RabbitMQ |
| `WORKER_POOL_SIZE` | Оба консьюмера | Количество горутин-воркеров для чтения очереди |
