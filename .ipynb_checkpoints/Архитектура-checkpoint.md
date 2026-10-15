# Архитектура

## Обзор

```
itrainterview/
├── install.sh / uninstall.sh / Makefile     # установка на Ubuntu-сервер
├── docker-compose.yml                       # db + backend + frontend + runner-* (profiles)
├── infra/nginx.conf                         # :7777 → SPA + proxy /api → backend
├── runner-images/*.Dockerfile               # образы-песочницы: python, node, java, cpp
├── backend/                                 # FastAPI + SQLAlchemy 2 + Alembic
│   ├── app/api/       auth, tasks, runs, assistant, resume, recruiter, vibe, llm_jobs, admin
│   ├── app/services/  llm, llm_queue, llm_handlers, sandbox, grading, assistant,
│   │                  skills, resume_docx, vibe_runner, contribute
│   ├── app/seed/      банк из 45 задач по 13 паттернам + vibe_data.py (8 задач)
│   └── tests/         pytest (~76 тестов; песочница и LLM — фейки, очередь настоящая)
├── frontend/                                # React 18 + Vite + TS, Monaco (бандлится локально)
│   └── src/pages/     Theory, Dashboard, Solve, MyStats, Resume, Recruiter, VibeCoding, Admin
└── scripts/           validate_seed.py, export_task.py
```

**Стек:** бэкенд — Python 3.11, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL 16 (dev — SQLite); фронтенд — React 18 + TypeScript + Vite, react-router, Monaco editor; раздача — nginx.

## Модель данных (12 таблиц)

```mermaid
erDiagram
    User ||--o{ Submission : "отправляет"
    Task ||--o{ Submission : "по задаче"
    User ||--o| TaskVariant : "личная легенда"
    Task ||--o{ TaskVariant : ""
    User ||--o| RunLog : "последний прогон"
    User ||--o{ ChatMessage : "чат по задаче"
    Task ||--o{ ChatMessage : ""
    User ||--o| Resume : "резюме"
    User ||--o{ RecruiterMessage : "диалог с рекрутёром"
    User ||--o{ VibeSession : "сессия"
    VibeTask ||--o{ VibeSession : ""
    User ||--o{ LLMJob : "job'ы очереди"
```

| Таблица | Ключевые поля |
|---|---|
| `User` | email, username (уникальные), hashed_password, role `student/admin`, is_active |
| `Task` | slug (уник.), title, legend, pattern, level `junior/middle/senior`, hints JSON, tests JSON (`[{name, stdin, expected_stdout, sample}]`), reference_solution, is_active |
| `TaskVariant` | уникальная пара user+task: сгенерированная ИИ легенда/заголовок |
| `Submission` | user→task, language, code, status, passed/total_count, results JSON, time_ms, ai_feedback |
| `RunLog` | уникальный на (user, task): последний запуск/отправка — контекст для ИИ-помощника |
| `ChatMessage` | user+task, role `user/assistant`, content |
| `Resume` | уникально на пользователя; данные в JSON |
| `RecruiterMessage` | user, role `user/assistant/recommendation` |
| `VibeTask` | slug, task_type `bugfix/tests/refactor/contract`, initial_code, hidden_tests JSON, mutants JSON + min_mutants_caught, reference_solution, enabled |
| `VibeSession` | уникальная пара user+task: status `in_progress/passed`, messages, code, prompts_count, run_count, last_run, score |
| `LLMJob` | kind, status `pending/running/done/error/cancelled`, payload/result/error, attempts, timestamps |
| `SystemSetting` | key (PK) / value; редактируемый набор — `EDITABLE_SETTINGS` |

## Ключевые подсистемы бэкенда

### Песочница

`services/sandbox.py`: каждый запуск кода студента — **отдельный Docker-контейнер** (docker SDK, «brouter-of-sandbox» через смонтированный `docker.sock`):

- `--network none` — без сети;
- лимиты: `mem_limit` = `memswap_limit` (по умолчанию 256 МБ), `nano_cpus` (1 CPU), `pids_limit=128`;
- read-only rootfs + tmpfs `/tmp` 64 МБ, пользователь `nobody` (65534);
- рабочая директория — отдельный uuid-каталог (bind mount из `SANDBOX_HOST_DIR`);
- таймаут с принудительным kill; компиляция Java/C++ — тоже в контейнере (таймаут ×6, минимум 60 с);
- глобальный `threading.Semaphore` ограничивает одновременные контейнеры (`sandbox_max_concurrent`, по умолчанию min(CPU, 8), максимум 32) — при наплыве запуски ждут слот, а не убивают хост;
- маппинг кода возврата: `None` → timeout, `137` → OOM/timeout, `≠0` → runtime_error; вывод нормализуется и сравнивается (4 KB truncation) → ok / wrong_answer.

Образы раннеров: `python:3.11-slim`, `node:20-slim`, `eclipse-temurin:17-jdk` (+javac), `gcc:12`.

> ⚠️ Backend монтирует `/var/run/docker.sock`. В production сокет стоит ограничить (socket-proxy или rootless docker).

### Grading (`services/grading.py`)

Читает горячие лимиты, прогоняет тесты задачи через песочницу, собирает результат (ожидаемый вывод скрытых тестов студенту **не отдаётся**), сохраняет `Submission` и `RunLog`. При провале `submit` автоматически ставит в очередь job `submission_feedback` — разбор от ИИ.

### LLM-очередь (`services/llm_queue.py`, `llm_handlers.py`)

DB-FIFO очередь job'ов (`FOR UPDATE SKIP LOCKED`), ретраи с backoff 5/15/45 с (3 попытки), таймаут job'а 900 с, восстановление «зависших» job'ов при старте. 7 обработчиков: `assistant_chat`, `recruiter_chat`, `recommendation`, `vibe_chat`, `retitle`, `generate_set`, `submission_feedback`. Подробности и схема состояний — [ИИ-помощник и LLM-очередь](ИИ-помощник-и-LLM-очередь).

### Вайб-раннер (`services/vibe_runner.py`)

К коду студента дописывается python-драйвер, печатающий `T<i> PASS/FAIL <name>`. Режимы: assert-кейсы (bugfix/contract), прогон мутантов (tests: тесты студента должны проходить на эталоне, быть не короче 3 и ловить ≥ min_mutants), AST-гейт вложенности ≤ 2 (refactor). Детерминированный скоринг /100 — см. [Вайб-кодинг](Вайб-кодинг).

### Резюме (`services/skills.py`, `resume_docx.py`)

`skills.py` — детерминистический каталог технологий (~40), сбор навыков/паттернов/языков из принятых отправок, подбор должности (keyword-скоринг по 16 позициям), чек-лист заполненности. `resume_docx.py` — сборка DOCX (python-docx), заглушки ПДн красным.

### Сообщество (`services/contribute.py`)

Экспорт задачи в самодостаточный `bank_community_*.py` с предварительной проверкой эталона реальной песочницей — [Вклад задач (community)](Вклад-задач-community).

## Банк задач (seed)

`app/seed/tasks_data.py` автоматически собирает все модули `bank_*.py`, экспортирующие `TASKS: list[dict]`; коллизии slug'ов — ошибка. Seeder идемпотентен по slug (`--force` обновляет), сидит и вайб-задачи (`vibe_data.py`). Все эталоны проверены реальной песочницей: `scripts/validate_seed.py`.

## Frontend

SPA на React 18 (routes — `src/App.tsx`): `/login`, `/` (Dashboard), `/solve/:slug`, `/stats`, `/theory`, `/vibe`, `/resume`, `/recruiter`, `/admin/*`. Авторизация — JWT в localStorage с автоматическим refresh (`src/auth.tsx`); все кастомные диалоги — inline-переключение видов + нативные `alert/confirm/prompt`. Monaco бандлится локально (без CDN). Тёмная тема.

## Деплой и поток запроса

```mermaid
sequenceDiagram
    participant B as Браузер
    participant N as nginx (:7777)
    participant F as FastAPI
    participant Q as LLM-очередь
    participant S as Песочница (Docker)
    B->>N: GET /solve/... (SPA)
    B->>N: POST /api/tasks/{slug}/run
    N->>F: proxy (timeout 300s)
    F->>S: контейнер на тест, network none
    S-->>F: stdout/stderr/exit code
    F-->>B: результат тестов
    B->>N: POST /api/tasks/{slug}/submit (провал)
    F->>Q: job submission_feedback
    B->>N: GET /api/llm/jobs/{id} (поллинг)
    Q-->>B: позиция / готовый разбор ИИ
```

Безопасность JWT: HS256, access 30 мин, refresh 7 дней (`core/security.py`). CORS настраивается переменной `CORS_ORIGINS` (для dev-фронтенда).

## Тесты

~76 pytest-тестов в `backend/tests` (api, auth, admin, resume, vibe, llm_queue). Песочница подменяется autouse-фейком (поведение управляется префиксами кода `//ce`, `//timeout`, `//failall`, `//failfirst`), LLM-клиент монкейпатчится, очередь — настоящая (с укороченными backoff). Инфра: временная SQLite, TestClient, сид 2 задач + админ/студент.
