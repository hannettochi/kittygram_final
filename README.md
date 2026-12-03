# Kittygram

Kittygram — приложение для публикации фотографий котов. Docker Compose запускает PostgreSQL, Django под Gunicorn, сборку React и Nginx. При запуске backend применяет миграции и собирает статику Django. Контейнер frontend копирует готовую сборку в общий том и завершается.

## Локальный запуск

```sh
test -f .env || cp .env.example .env
docker compose up --build -d --wait
```

Приложение доступно по [http://localhost:9000/kittygram/](http://localhost:9000/kittygram/), админка — по [http://localhost:9000/kittygram/admin/](http://localhost:9000/kittygram/admin/).

```sh
docker compose exec backend python manage.py createsuperuser
```

## GitHub Actions

Пуш в `main` запускает Ruff и тесты Django и React. Затем workflow поднимает контейнеры и проверяет главную страницу, статику, API и админку. После успешных проверок GitHub Actions публикует три образа с тегами `latest` и SHA коммита. После публикации и успешного деплоя, если он настроен, workflow отправляет сообщение в Telegram.

В настройках своего форка добавьте секреты Actions.

| Секрет | Значение |
| --- | --- |
| `DOCKERHUB_USERNAME` | Логин Docker Hub |
| `DOCKERHUB_TOKEN` | Токен Docker Hub с правом записи |
| `TELEGRAM_BOT_TOKEN` | Токен бота Telegram |
| `TELEGRAM_CHAT_ID` | Идентификатор чата, в котором бот может отправлять сообщения |

В Docker Hub должны быть доступны публичные репозитории `kittygram_backend`, `kittygram_frontend` и `kittygram_gateway`. Если меняете `.github/workflows/main.yml`, обновите его копию `kittygram_workflow.yml`.

## Запуск на сервере рядом с Taski

Создайте каталог `~/kittygram` для пользователя, который запускает Docker Compose. Поместите в него `docker-compose.production.yml` и `.env` на основе `.env.example`. Задайте собственные значения `POSTGRES_PASSWORD` и `DJANGO_SECRET_KEY`, добавьте внешний домен или IP сервера в список `DJANGO_ALLOWED_HOSTS` и укажите `DOCKERHUB_USERNAME` в `.env`. Если порт 9000 уже занят, задайте свободный порт через `KITTYGRAM_PORT`.

```sh
cd ~/kittygram
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d --wait
```

Для автоматического обновления контейнеров создайте переменные Actions `DEPLOY_HOST` и `DEPLOY_USER`. Добавьте секреты `SSH_PRIVATE_KEY` с ключом пользователя сервера и `SSH_KNOWN_HOSTS` с проверенной записью сервера для SSH. Пользователю нужен доступ к Docker. Workflow загрузит в `~/kittygram` production-конфигурацию, скачает образы по SHA коммита и обновит сервисы.

Добавьте два блока в существующий `server` Nginx на сервере. Замените 9000, если выбрали другой порт.

```nginx
location = /kittygram {
    return 308 /kittygram/;
}

location ^~ /kittygram/ {
    client_max_body_size 20m;
    proxy_pass http://127.0.0.1:9000;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Проверьте конфигурацию командой `sudo nginx -t` и примените её через `sudo systemctl reload nginx`. При наличии HTTPS используйте для проверки адрес `https://ваш-домен/kittygram`.

## Проверки

```sh
python -m pip install -r backend/requirements.txt ruff==0.15.0
ruff check backend
python -m pytest backend/cats/tests.py
(cd frontend && npm ci && CI=true npm test -- --watchAll=false --runInBand)
```

При локальном запуске Django без `DB_HOST` тесты используют SQLite. В GitHub Actions они выполняются с PostgreSQL.

Для проверок опубликованного проекта скопируйте `tests.yml.example` в `tests.yml`. Укажите фактические HTTPS-адреса Kittygram и Taski, логины GitHub и Docker Hub, а также ID ресурса, выданного Практикумом. Запустите `python -m pytest` из корня репозитория.
