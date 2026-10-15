# Конфигурация и troubleshooting

## Переменные окружения (`.env`)

Файл `.env` создаёт `install.sh` (случайные `POSTGRES_PASSWORD` и `SECRET_KEY`, права 600). Шаблон — `.env.example`.

### Приложение

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `APP_PORT` | `7777` | порт веб-интерфейса (nginx) |
| `SECRET_KEY` | — | ключ подписи JWT (HS256); access 30 мин, refresh 7 дней |
| `CORS_ORIGINS` | пусто | список origin через запятую (нужен для dev-фронтенда на :5173) |

### База данных

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | `itrainterview` / `itraint` / — | параметры PostgreSQL (backend получает собранный `DATABASE_URL`) |
| `DATABASE_URL` | `sqlite:///./itrainterview.sqlite3` | только для запуска вне compose (dev на SQLite) |

### ИИ-помощник (LLM)

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `LLM_BASE_URL` | `http://192.168.2.83:8080/v1` | OpenAI-совместимый интерфейс (llama.cpp, vLLM…) |
| `LLM_MODEL` | пусто | пусто = автоопределение из `GET /models` |
| `LLM_API_KEY` | пусто | ключ, если сервер требует |
| `LLM_TIMEOUT_SEC` | `120` | таймаут запроса к модели |

### Песочница

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `SANDBOX_HOST_DIR` | — | **абсолютный путь на хосте** для рабочих директорий (монтируется в backend как `/sandbox-work`) |
| `SANDBOX_TIMEOUT_SEC` | `5` | таймаут одного теста (горячая настройка: 1–60) |
| `SANDBOX_MEMORY_MB` | `256` | память контейнера (горячая настройка: 64–2048) |
| `SANDBOX_CPUS` | `1.0` | CPU-квота контейнера |

### Первый администратор и сид

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` / `ADMIN_USERNAME` | `admin@example.com` / — / `admin` | создаётся при старте, если ещё не существует |
| `SEED_ON_START` | `true` | прогон сидера задач при старте backend (идемпотентен) |

## Горячие настройки (админка → Настройки)

Хранятся в таблице `system_settings`, применяются **без перезапуска** и имеют приоритет над `.env`:

| Ключ | Диапазон / значения |
|---|---|
| `llm_base_url`, `llm_model`, `llm_api_key` | переопределение LLM-подключения |
| `sandbox_timeout_sec` | 1–60 |
| `sandbox_memory_mb` | 64–2048 |
| `allow_self_registration` | `true` / `false` |
| `llm_max_concurrent` | 1–32 (по умолчанию 1) |
| `sandbox_max_concurrent` | 1–32 (по умолчанию min(CPU, 8)) |

## Типовые проблемы

### Установка: «LLM недоступен»

Установщик проверяет `GET <llm_base_url>/models`. Проверьте вручную:

```bash
curl -s http://<llm-host>:8080/v1/models | head
```

Если модель ещё не поднята — поставьте `--skip-llm-check` и настройте URL позже в админке (горячая настройка применяется сразу).

### Установщик просит перезайти в систему (код выхода 2)

Пользователь добавлен в группу `docker`, но группа применится только после перелогина. Выйдите и зайдите заново (или `newgrp docker`), повторите `./install.sh`.

### Backend не поднимается: БД

`backend` ждёт healthy PostgreSQL (`pg_isready`). Диагностика:

```bash
docker compose ps; docker compose logs db backend --tail=50
```

Частая причина — изменённый `POSTGRES_PASSWORD` при существующем volume `pgdata`: пароль в контейнере берётся из инициализации volume. Сброс: `docker compose down -v` (**удалит данные**) либо правка пароля в самой БД.

### Долгие ответы ИИ, «вы №N в очереди»

Это штатное поведение FIFO-очереди на компактной модели. Варианты:
- увеличить `llm_max_concurrent` (админка → Настройки) — если сервер с моделью тянет параллель;
- поднять более быструю/мощную модель или несколько инстансов за балансировщиком;
- проверить `LLM_TIMEOUT_SEC` и задержки самой модели (`docker compose logs backend`).

### Запуски кода «ждут слот» / падают по timeout

- одновременные контейнеры ограничены `sandbox_max_concurrent` (по умолчанию min(CPU, 8)) — при наплыве запуски ждут слот;
- `SANDBOX_TIMEOUT_SEC=5` мал для тяжёлых задач Java/C++ — поднимите горячую настройку (до 60);
- OOM (`exit 137`) — увеличьте `sandbox_memory_mb`;
- ошибка запуска контейнера: проверьте, что backend видит `/var/run/docker.sock` и что собраны runner-образы (`make build`).

### Студенты не могут зарегистрироваться

Администратор отключил саморегистрацию — включите `allow_self_registration = true` в [Настройках](Администрирование#настройки).

### `SANDBOX_HOST_DIR` — «не абсолютный путь»

Требуется абсолютный путь **на хосте** (видимый docker-демону), например `/opt/itrainterview/sandbox-work`, а не относительный `./sandbox-work`.

### Забыли пароль администратора

Сбросьте через другого админа в UI ([Пользователи](Администрирование#пользователи)) или напрямую в контейнере:

```bash
docker compose exec backend python -c "from app.db import SessionLocal; from app.models import User; \
from app.core.security import hash_password; db=SessionLocal(); u=db.query(User).filter_by(username='admin').first(); \
u.hashed_password=hash_password('newpass'); u.is_active=True; db.commit()"
```

### Режим разработки: CORS-ошибка с :5173

Задайте `CORS_ORIGINS=http://localhost:5173` в окружении backend (в dev он на :8000, Vite проксирует `/api` сам — ошибка возникает только при прямых запросах).

## Полезные команды

```bash
make logs                      # логи всех сервисов
docker compose exec backend alembic current     # версия миграций
make seed                      # пересидить банк (идемпотентно)
curl -s http://localhost:7777/api/health        # жив ли бэкенд
```
