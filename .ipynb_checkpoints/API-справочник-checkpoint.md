# API — справочник

Базовый URL: `/api` (nginx проксирует на backend; интерактивная документация Swagger — `GET /api/docs`).

## Соглашения

- **Аутентификация** — JWT Bearer: заголовок `Authorization: Bearer <access_token>`. access живёт 30 мин, refresh — 7 дней.
- **Доступ**: «все» — без токена; «студент» — любой активный пользователь; «админ» — роль `admin` (иначе 403).
- **Ошибки** — стандартные для FastAPI: `{"detail": "..."}`; валидация тела — 422.
- **Асинхронные операции с LLM** возвращают `job_id` (или `job_ids`) — статус поллится через `/api/llm/jobs`.

## health

| Метод | Путь | Доступ | Описание |
|---|---|---|---|
| GET | `/api/health` | все | `{"status":"ok"}` — используется установщиком и healthcheck'ами |

## auth — авторизация (`/api/auth`)

| Метод | Путь | Тело | Ответ |
|---|---|---|---|
| POST | `/register` | `{email, username (2–64), password (6–128)}` | 201 `TokenPair` |
| POST | `/login` | `{login — email или username, password}` | `TokenPair` |
| POST | `/refresh` | `{refresh_token}` | `TokenPair` |
| GET | `/me` | — | `UserOut {id, email, username, role, is_active}` |

`TokenPair = {access_token, refresh_token, token_type:"bearer"}`. Ошибки: 401 неверные данные, 409 занятый email/username, 403 заблокированный пользователь; регистрация может быть отключена горячей настройкой `allow_self_registration`.

## tasks — банк задач (`/api/tasks`)

| Метод | Путь | Параметры/тело | Описание |
|---|---|---|---|
| GET | `` | `?pattern=`, `?level=` | список активных задач + флаг `solved` текущего пользователя |
| GET | `/{slug}` | — | карточка задачи: легенда (с учётом личной TaskVariant-легенды), hints, **только sample-тесты** |
| POST | `/{slug}/retitle` | `{save?, theme?}` | job `retitle`; `save=true` — закрепить вариант за студентом → `{job_id}` |
| POST | `/generate-set` | `{slugs?, theme?}` | персональный комплект: по job'у на каждую задачу (все активные, если `slugs` не задан) → `{job_ids}`; 422 — неизвестный slug |

## runs — запуск и отправка (`/api`)

| Метод | Путь | Тело | Описание |
|---|---|---|---|
| POST | `/tasks/{slug}/run` | `{language: python\|java\|cpp\|javascript, code (≤60k)}` | прогон **sample-тестов** в песочнице, в статистику не идёт → `RunResponse {status, passed_count, total_count, time_ms, results[]}` |
| POST | `/tasks/{slug}/submit` | + `{want_feedback: true}` | все скрытые тесты → `SubmissionOut`; при провале создаётся job разбора — поле `feedback_job_id` |
| GET | `/submissions` | `?task_slug=`, `?limit≤200` | свои отправки (по умолчанию 50) |
| GET | `/submissions/{id}` | — | своя отправка с полными `results[]` и `ai_feedback` |
| POST | `/submissions/{id}/feedback` | — | повторный запрос разбора ИИ → job |

`TestResult = {name, passed, expected_stdout (пусто для скрытых), got_stdout, stderr, status, time_ms}`; статусы: `ok / wrong_answer / runtime_error / timeout / compile_error / internal_error`.

## assistant — чат-помощник (`/api/assistant`)

| Метод | Путь | Тело/параметры | Описание |
|---|---|---|---|
| POST | `/chat` | `{task_slug, messages[] (≤40), code?, language?, mode: "hint"\|"explain"}` | сохраняет реплику в историю, ставит job `assistant_chat` → `{job_id}`; контекст: код + последний запуск со stderr |
| GET | `/history` | `?task_slug=&limit≤100` | история диалога по задаче (хронологически) |

## resume — резюме (`/api/resume`)

| Метод | Путь | Описание |
|---|---|---|
| GET | `/tech-stack` | каталог навыков `{языки, фреймворки/БД, инструменты}` (~40 позиций) |
| GET | `` | `ResumeOut {data, completion: {ready, missing[]}, updated_at}`; ПДн-заглушки подставляются принудительно |
| PUT | `` | сохранить `ResumeData`; **изменение данных сбрасывает историю рекрутёра** |
| GET | `/export.docx` | файл .docx (заглушки ПДн выделены красным) |

## recruiter — рекрутёр

Префикс `/api/recruiter`.

| Метод | Путь | Тело | Описание |
|---|---|---|---|
| POST | `/chat` | `{messages[] ≥1}` | job `recruiter_chat` → `{job_id}`; 409 — резюме не готово |
| GET | `/history` | — | история диалога (включая role `recommendation`) |
| GET | `/recommendation` | — | последние рекомендации + флаг `fresh` |
| POST | `/recommendations` | — | job `recommendation` по резюме + транскрипту (последние 20 сообщений); 409 — резюме не готово или рекомендации ещё актуальны |
| POST | `/reset` | — | сброс истории и рекомендаций |

## vibe — вайб-кодинг (`/api/vibe`)

| Метод | Путь | Тело | Описание |
|---|---|---|---|
| GET | `/tasks` | — | список задач + статус/балл сессии студента |
| POST | `/tasks/{id}/session` | — | создать/получить сессию (уникальна на user+task) → `VibeSessionOut` |
| GET | `/sessions/{id}` | — | сессия: описание, код, история, last_run, score |
| PUT | `/sessions/{id}/code` | `{code ≤60k}` | автосохранение кода |
| POST | `/sessions/{id}/chat` | `{content (1–8000)}` | job `vibe_chat` → `{job_id, prompts_count}`; 409 — задача уже решена |
| POST | `/sessions/{id}/run` | — | прогон тестов/мутантов в песочнице → `VibeRunResponse {status, results[], mutation?, passed, score, breakdown}` |

## llm-jobs — очередь LLM (`/api/llm/jobs`)

| Метод | Путь | Тело/параметры | Описание |
|---|---|---|---|
| POST | `` | `{kind, messages[], temperature=0.4, max_tokens≤8192, meta{}}` | прямой сабмит job'а → **202** `LLMJobOut`; kind: `assistant_chat \| recruiter_chat \| recommendation \| vibe_chat \| retitle \| generate_set \| submission_feedback`. Обычно используются специализированные эндпоинты выше |
| GET | `/{job_id}` | — | статус своего job'а: `{id, kind, status, position, result?, error?}`; `position` — место в очереди у pending; 404 — чужой/нет |
| GET | `` | `?ids=1,2,3` (1–200) | пакетный статус (для «нового комплекта») |
| DELETE | `/{job_id}` | — | отмена **pending** job'а; 409 — уже выполняется/завершён |

## admin — администрирование (`/api/admin`, роль admin)

### Пользователи

| Метод | Путь | Тело | Описание |
|---|---|---|---|
| GET | `/users` | `?q=` | поиск по имени/email; строки: id, username, email, role, is_active, кол-во отправок/решений |
| PATCH | `/users/{id}` | `{is_active?, role?: student\|admin}` | блок/разблок, смена роли; 400 — нельзя заблокировать себя |
| POST | `/users/{id}/reset_password` | `?new_password=` (query, ≥6 симв.) | установить новый пароль |

### Задачи

| Метод | Путь | Тело | Описание |
|---|---|---|---|
| GET | `/tasks` | — | все задачи (включая скрытые), с тестами и эталоном |
| POST | `/tasks` | `TaskUpsert` | создать (201) |
| PUT | `/tasks/{id}` | `TaskUpsert` | обновить |
| DELETE | `/tasks/{id}` | — | **soft-delete**: `is_active=false` (скрывается у студентов) |
| POST | `/tasks/{id}/retitle` | — | job `retitle` с target=`task` (меняет легенду для всех) → `{job_id}` |
| POST | `/tasks/{id}/export-community` | `{author}` | экспорт `bank_community_<author>_<slug>.py`; валидация: известный паттерн, ≥2 теста с одним `sample:true`, эталон прогоняется в песочнице; 422 — `{issues[]}` |

`TaskUpsert = {slug (^[a-z0-9-]{3,128}$), title, legend (≥10), pattern, level: junior|middle|senior, hints[], tests[] ≥1, reference_solution?, is_active}`.

### Результаты и статистика

| Метод | Путь | Параметры | Описание |
|---|---|---|---|
| GET | `/results` | `?user_id=&task_id=&status=&limit=100` | все отправки с username/slug/level/pattern |
| GET | `/results/{submission_id}` | — | код + результаты + ai_feedback |
| GET | `/stats` | — | сводка: всего пользователей/задач/сабмитов, решённые пары по паттернам и уровням, топ-10 решателей, динамика за 14 дней |
| GET | `/export/submissions.csv` | — | CSV (разделитель `;`, attachment) |

### Вайб-задачи

| Метод | Путь | Тело | Описание |
|---|---|---|---|
| GET | `/vibe-tasks` | — | список всех, включая выключенные |
| POST | `/vibe-tasks` | `VibeTaskAdminIn` | создать (201); эталон проверяется песочницей |
| PATCH | `/vibe-tasks/{id}` | `VibeTaskAdminIn` | обновить |
| DELETE | `/vibe-tasks/{id}` | — | удалить |

`VibeTaskAdminIn = {slug, task_type: bugfix|tests|refactor|contract, title, description_md, initial_code, hidden_tests[], reference_solution?, mutants[], min_mutants_caught 0–20, enabled}`.

### Настройки

| Метод | Путь | Тело | Описание |
|---|---|---|---|
| GET | `/settings` | — | текущие значения с дефолтами из env |
| PUT | `/settings` | `{values: {ключ: строка}}` | горячее обновление; 400 — неизвестный ключ или выход за диапазон (`sandbox_timeout_sec` 1–60, `sandbox_memory_mb` 64–2048, `llm_max_concurrent`/`sandbox_max_concurrent` 1–32, `allow_self_registration` true/false) |

---

Смежные темы: [Архитектура](Архитектура), [ИИ-помощник и LLM-очередь](ИИ-помощник-и-LLM-очередь), [Конфигурация](Конфигурация-и-troubleshooting).
