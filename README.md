# Kittygram

[![Kittygram workflow](https://github.com/bukreevmaxim/kittygram_final/actions/workflows/main.yml/badge.svg?branch=main)]
(https://github.com/bukreevmaxim/kittygram_final/actions/workflows/main.yml)

**Kittygram** — веб-приложение для ведения «дневника» домашних котов: можно добавлять питомцев, указывать окрас, год рождения, загружать фото и отмечать достижения.

## Функциональность

- Регистрация и авторизация пользователей (токен-аутентификация).
- Просмотр списка котов с пагинацией (10 записей на страницу).
- Добавление кота: имя, окрас (HEX-цвет преобразуется в название), год рождения, фото, достижения.
- Редактирование и удаление своих котов.
- Автоматический расчёт возраста кота по году рождения.
- Карточка кота: фото, окрас, возраст, список достижений.
- Админ-панель Django.
- REST API (DRF) для котов, достижений и пользователей (Djoser).

## Стек технологий

**Backend**
- Python 3.12
- Django 5.1.1
- Django REST Framework 3.15.2
- Djoser 2.3.1 (регистрация и авторизация по токену)
- PostgreSQL 13, psycopg2-binary
- Pillow (работа с изображениями), webcolors (HEX → имя цвета)
- Gunicorn (WSGI-сервер)
- pytest / pytest-django, flake8

**Frontend**
- React 17, React Router DOM 5
- Create React App (react-scripts 5)
- Testing Library, Jest

**Инфраструктура**
- Docker, Docker Compose
- Nginx (reverse-proxy, раздача статики и медиа)
- GitHub Actions (CI/CD: тесты, сборка и пуш образов в Docker Hub, деплой по SSH)

## Структура проекта

```
.
├── backend/                      # Django-бэкенд и REST API
│   ├── cats/                     # приложение: модели Cat, Achievement
│   ├── kittygram_backend/        # настройки и маршруты проекта
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/                     # React-приложение
│   ├── src/
│   └── Dockerfile
├── nginx/                        # конфигурация и Dockerfile gateway
├── .github/workflows/main.yml    # CI/CD workflow
├── docker-compose.yml            # локальный запуск
├── docker-compose.production.yml # запуск на сервере (образы из Docker Hub)
└── kittygram_workflow.yml        # копия workflow для проверяющей системы
```

## Переменные окружения

Скопируйте `.env.example` в `.env` и заполните значения:

```bash
cp .env.example .env
```

| Переменная | Назначение |
|---|---|
| `POSTGRES_USER` | Имя пользователя PostgreSQL |
| `POSTGRES_PASSWORD` | Пароль пользователя PostgreSQL |
| `POSTGRES_DB` | Имя базы данных |
| `DB_HOST` | Хост БД (`db` внутри Docker-сети) |
| `DB_PORT` | Порт БД (по умолчанию 5432) |
| `DJANGO_SECRET_KEY` | Секретный ключ Django |
| `DJANGO_DEBUG` | Режим отладки (`True` / `False`) |
| `DJANGO_ALLOWED_HOSTS` | Разрешённые хосты через запятую |
| `DOCKERHUB_USERNAME` | Логин Docker Hub для имён образов |

Файл `.env` добавлен в `.gitignore` и в репозиторий не попадает.

## Как развернуть проект

### Локально через Docker Compose

1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/bukreevmaxim/kittygram_final.git
   cd kittygram_final
   ```

2. Создайте `.env` в корне проекта (см. раздел «Переменные окружения»). Для локального запуска укажите `DB_HOST=db`.

3. Соберите и запустите контейнеры:
   ```bash
   docker compose up -d --build
   ```

4. Откройте приложение: http://localhost:9000

   При старте контейнер `backend` автоматически выполняет `collectstatic` и `migrate`.

### Локально без Docker

**Backend** (подробнее — `backend/README.md`):
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

**Frontend** (подробнее — `frontend/README.md`):
```bash
cd frontend
npm ci
npm start
```

### Production-развёртывание (CI/CD)

Workflow `.github/workflows/main.yml` запускается при пуше:
- **Любая ветка** — джоб `tests`: flake8, backend-тесты (с сервисом PostgreSQL), frontend-тесты.
- **Только `main`** — джоб `build_and_push`: сборка образов `kittygram_backend`, `kittygram_frontend`, `kittygram_gateway` и пуш в Docker Hub; затем `deploy`: копирование `docker-compose.production.yml` на сервер и запуск:
  ```bash
  sudo docker compose -f docker-compose.production.yml pull
  sudo docker compose -f docker-compose.production.yml up -d
  ```

Для работы CI/CD в настройках репозитория должны быть заданы секреты:
`DOCKER_USERNAME`, `DOCKER_PASSWORD`, `SSH_HOST`, `SSH_USER`, `SSH_KEY`.

На сервере также должен быть файл `.env` с переменными из раздела выше.

### Локальный запуск тестов

```bash
python -m venv venv
source venv/bin/activate
pip install -r backend/requirements.txt
pytest
```

## API

| Метод | Endpoint | Описание |
|---|---|---|
| `POST` | `/api/users/` | Регистрация пользователя |
| `POST` | `/api/token/login/` | Получение токена |
| `POST` | `/api/token/logout/` | Выход (удаление токена) |
| `GET/POST` | `/api/cats/` | Список / создание котов |
| `GET/PUT/PATCH/DELETE` | `/api/cats/{id}/` | Детали / изменение / удаление кота |
| `GET/POST` | `/api/achievements/` | Список / создание достижений |

## Автор

**Максим Букреев** — GitHub: [@maximbukreev03](https://github.com/maximbukreev03)