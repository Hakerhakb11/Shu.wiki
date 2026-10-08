# Project structure:

```
Shu/
├── .github/
│   └── workflows/             # Настройка CI
│       ├── api-gateway-ci.yml
│       ├── auth-service-ci.yml
│       ├── catalog-service-ci.yml
│       ├── cart-service-ci.yml
│       └── integration-ci.yml
│
│
│
├── services/
│   │── api-gateway/
│   │   ├── src/
│   │   ├── pom.xml
│   │   ├── Dockerfile
│   │   ├── README.md
│   │   └── .dockerignore
│   │
│   ├── auth-service/
│   │   ├── src/
│   │   ├── pom.xml
│   │   ├── Dockerfile
│   │   ├── README.md
│   │   └── .dockerignore
│   │
│   ├── catalog-service/
│   │   ├── app/
│   │   ├── migrations/
│   │   ├── tests/
│   │   ├── pyproject.toml
│   │   ├── poetry.lock
│   │   ├── Dockerfile
│   │   ├── README.md
│   │   └── .dockerignore
│   │
│   └── cart-service/
│       ├── app/
│       ├── migrations/
│       ├── tests/
│       ├── pyproject.toml
│       ├── poetry.lock
│       ├── Dockerfile
│       ├── README.md
│       └── .dockerignore
│
├── contracts/
│   ├── auth/
│   │   └── openapi.yaml
│   ├── catalog/
│   │   └── openapi.yaml
│   ├── cart/
│   │   └── openapi.yaml
│   └── events/
│       ├── order-created.json
│       └── ...
│
├── infrastructure/
│   ├── kafka/                 # БРОКЕР СООБЩЕНИЙ
│   │   ├── README.md
│   │   └── topics/
│   ├── docker/
│   │   ├── prometheus/
│   │   ├── grafana/
│   │   ├── loki/
│   │   └── jaeger/
│   └── postgres/
│       └── init/
│
├── tests/
│   └── integration/
│
├── docker-compose.yml
├── docker-compose.override.yml
├── .env.example
├── Makefile
├── README.md
├── CONTRIBUTING.md
├── .gitignore
└── .dockerignore
```

# Компоненты проекта добавление которых под сомнением. Требуется обсуждение:

- Единая спецификация контрактов (contracts/)
REST API (OpenAPI/Swagger): Файлы openapi.yaml для каждого сервиса — фиксация контрактов до написания кода (Schema-First подход).

Событийная модель (events/): Схемы JSON для асинхронных сообщений (например, order-created.json), используемые при межсервисном общении через брокер сообщений.


- - Стек мониторинга и прозрачности — Observability (infrastructure/docker/)
- Prometheus: Сбор числовых метрик со всех сервисов (RPS, время отклика, количество ошибок 5xx, нагрузка на CPU/RAM).
- Grafana: Визуализация метрик на графиках и готовность к настройке алертов.
- Loki: Централизованная система сбора и поиска по логам из всех контейнеров в одном окне.
- Jaeger: Распределенный трейсинг (Distributed Tracing). Позволяет увидеть полный путь одного запроса клиента

- infrastructure/postgres/
postgres/init/: SQL-скрипты, которые автоматически исполняются при первом запуске контейнера Postgres — создают изолированные базы данных и пользователей для каждого сервиса (auth_db, catalog_db).

- Сквозное и интеграционное тестирование (tests/integration/)Набор тестов, проверяющих цепочки взаимодействия между сервисами (например, регистрация -> получение токена -> добавление товара в корзину через Gateway).
