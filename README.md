#  Kittygram

Kittygram — соцсеть для любителей котиков. Можно зарегистрироваться, добавить своих котов с фото, цветом, годом рождения и достижениями и посмотреть чужих.

В этом репозитории проект упакован в контейнеры Docker, а тесты и сборка образов автоматизированы через GitHub Actions.

## Технологии

- Python 3.12, Django 5.1, Django REST Framework, Djoser
- PostgreSQL 13
- React (фронтенд)
- Nginx (gateway)
- Gunicorn
- Docker, Docker Compose
- GitHub Actions, Docker Hub

## Как устроено

| Контейнер | Образ | Что делает |
|---|---|---|
| db | postgres:13 | база данных |
| backend | kittygram_backend | Django + Gunicorn, API и админка |
| frontend | kittygram_frontend | собирает React и кладёт сборку в volume static |
| gateway | kittygram_gateway | Nginx: отдаёт фронтенд, статику и медиа, проксирует /api/ и /admin/ |

Volumes: `pg_data` — данные PostgreSQL, `static` — статика фронтенда и админки, `media` — картинки, загруженные пользователями.

## Запуск локально

1. Клонировать репозиторий и перейти в папку проекта.
2. Создать `.env` по образцу `.env.example` и вписать свои значения (обязательно поменять `SECRET_KEY` и пароль БД).
3. Запустить:

```bash
docker compose up --build -d
```

Миграции и сбор статики выполняются сами при старте контейнера backend. Проект будет доступен на http://localhost:9000.

Создать суперпользователя для админки:

```bash
docker compose exec backend python manage.py createsuperuser
```

## Запуск из готовых образов

```bash
docker compose -f docker-compose.production.yml up -d
```

В `.env` должна быть переменная `DOCKERHUB_USERNAME` — логин на Docker Hub, откуда берутся образы.

## CI/CD

Workflow `.github/workflows/main.yml` (его копия — `kittygram_workflow.yml` в корне) запускается при пуше в `main`:

1. проверяет код бэкенда через ruff и запускает тесты бэкенда на PostgreSQL;
2. запускает тесты фронтенда;
3. собирает образы `kittygram_backend`, `kittygram_frontend`, `kittygram_gateway` и пушит их на Docker Hub;
4. отправляет сообщение в Telegram об успешном завершении.

Нужные секреты репозитория (Settings → Secrets and variables → Actions):

| Секрет | Что это |
|---|---|
| DOCKER_USERNAME | логин Docker Hub |
| DOCKER_PASSWORD | токен доступа Docker Hub |
| TELEGRAM_TO | id своего чата в Telegram |
| TELEGRAM_TOKEN | токен бота, который пришлёт сообщение |

## Примеры запросов к API

Регистрация:

```bash
curl -X POST http://localhost:9000/api/users/ -d "username=cat_lover&password=StrongPass123"
```

Получить токен:

```bash
curl -X POST http://localhost:9000/api/token/login/ -d "username=cat_lover&password=StrongPass123"
```

Список котов:

```bash
curl http://localhost:9000/api/cats/ -H "Authorization: Token <токен>"
```
