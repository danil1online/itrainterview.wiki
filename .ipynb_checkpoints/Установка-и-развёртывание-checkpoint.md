# Установка и развёртывание

Система разворачивается на Ubuntu 20.04+ через `install.sh` (Docker + docker compose). Итог — веб-интерфейс по адресу `http://<сервер>:7777`.

Репозиторий: <https://github.com/danil1online/itrainterview>

## Требования

- Ubuntu 20.04+ (или Debian-подобная ОС);
- Docker и compose-plugin (установщик поставит сам, если отсутствуют);
- доступный OpenAI-совместимый LLM-сервер (например, llama.cpp server).

## Интерактивная установка

```bash
git clone <репозиторий> itrainterview && cd itrainterview
./install.sh
```

Установщик спросит:

1. **URL ИИ-помощника** (по умолчанию `http://192.168.2.83:8080/v1`) — проверит доступность через `GET /models` и сам подставит имя модели (например, `qwen2.5-14b-instruct-q4_k_m.gguf`);
2. **порт веб-интерфейса** (по умолчанию `7777`);
3. **email/пароль первого администратора**.

Далее автоматически: установка Docker → сборка образов (`backend`, `frontend`, раннеры `python/node/java/cpp`) → `docker compose up -d` → миграции Alembic → seed банка задач → создание админа → smoke-тест (логин админа) → вывод URL и учётных данных.

> Если пользователя нужно добавить в группу `docker`, установщик попросит перезайти в систему (код выхода 2) — повторите запуск после перелогина.

## Неинтерактивная установка (CI)

```bash
./install.sh --non-interactive \
  --llm-url http://192.168.2.83:8080/v1 \
  --port 7777 --admin-email admin@example.com --admin-password 'secret'
```

Дополнительные флаги: `--llm-model` (задать модель вручную), `--skip-llm-check` (не проверять доступность LLM), `--yes`.

## Что где работает (docker compose)

| Сервис | Образ | Порт | Назначение |
|---|---|---|---|
| `db` | postgres:16-alpine | внутренний | основная БД, volume `pgdata`, healthcheck |
| `backend` | ./backend | внутренний :8000 | FastAPI; смонтированы `/var/run/docker.sock` и `SANDBOX_HOST_DIR → /sandbox-work` |
| `frontend` | ./frontend (nginx) | `${APP_PORT:-7777}:80` | SPA + reverse-proxy `/api/ → backend:8000` (timeout 300s) |
| `runner-python/node/java/cpp` | runner-images/*.Dockerfile | — | profile `runner`, собираются ради образов `itrainterview/runner-*:latest` |

## Управление после установки

```bash
make up        # docker compose up -d
make down      # docker compose down
make build     # пересборка runner-образов + приложения
make logs      # логи (tail -f, последние 100 строк)
make migrate   # alembic upgrade head внутри backend
make seed      # повторный сид банка задач (идемпотентен по slug)
make test      # pytest бэкенда
```

## Удаление

```bash
./uninstall.sh            # compose down -v --remove-orphans
./uninstall.sh --purge    # + удалить образы itrainterview/* и каталог sandbox-work
```

Исходники и `.env` сохраняются всегда.

## Режим разработки (без Docker)

```bash
# backend: SQLite + hot reload, порт 8000
cd backend && python -m venv .venv && .venv/bin/pip install -r requirements.txt
DATABASE_URL=sqlite:///./dev.sqlite3 SEED_ON_START=true ADMIN_EMAIL=a@a.ru ADMIN_PASSWORD=secret123 \
  .venv/bin/uvicorn app.main:app --reload

# frontend: Vite dev-server с proxy /api → :8000
cd frontend && npm install && npm run dev        # http://localhost:5173

# тесты бэкенда (песочница и LLM — фейки)
cd backend && python -m pytest tests -q

# прогон эталонных решений всего банка в реальной песочнице
SANDBOX_LOCAL_DIR=/tmp/sandbox-work SANDBOX_HOST_DIR=/tmp/sandbox-work \
  python scripts/validate_seed.py
```

Все переменные окружения — см. [Конфигурация и troubleshooting](Конфигурация-и-troubleshooting).

## Следующие шаги

- Настроить LLM и лимиты «на горячую» можно в [Администрирование → Настройки](Администрирование#настройки) без перезапуска.
- Если LLM недоступен или запуски кода ждут слотов — см. [troubleshooting](Конфигурация-и-troubleshooting#типовые-проблемы).
