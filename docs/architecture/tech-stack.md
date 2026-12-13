# Технологический стек платформы CI–Speak

Сводный стек по компонентам. Вытекает из ADR-001…019 и фиксирует развилки, выбранные
после разбора дерева решений (ADR-020…026).

## Сводная таблица

| Компонент | Язык / платформа | Ключевые библиотеки |
|---|---|---|
| **Монолит (Backend API)** | TypeScript / NestJS (модульный монолит, ADR-005) | Nest, Prisma/Kysely, pg-boss, `passport-jwt` + JWKS (Keycloak), grpc-js |
| **Воркер интервальных повторений** | TS/NestJS, отдельный процесс (`apps/worker`), тот же кодбейз | pg-boss (`sendAfter` / cron) |
| **Сервис анализа речи** | Python | FastAPI (HTTP-хелсчек) + `grpcio`; Sherpa-ONNX / whisper.cpp / Vosk; Montreal Forced Aligner |
| **Клиент ученика** | Angular SPA (Nx app) | standalone + Signals, `angular-auth-oidc-client` (PKCE), `MediaRecorder` |
| **Панель контента** | Angular SPA (Nx app) | та же `libs/ui`, сгенерированный клиент из OpenAPI |
| **Контракты** | OpenAPI 3.1 (REST) + protobuf (gRPC) | `libs/contracts` (zod → JSON Schema), openapi-generator/orval |
| **БД** | PostgreSQL (managed) | реляционка + JSONB; pg-boss в той же БД |
| **Идентичность** | Keycloak (OIDC) | контейнер-провайдер, соцвходы VK/Yandex/Google |
| **Медиа** | Kinescope (видео) + S3+CDN (аудио) | 3 бакета: `content` / `user-recordings` / `consented-dataset` |
| **LLM-рантайм** | YandexGPT (1st), GigaChat (2nd) | адаптер `LlmProvider` + `Fake` |
| **TTS-рантайм** | Yandex SpeechKit (1st), SberSaluteSpeech (2nd) | адаптер `TtsProvider` + `Fake` + предзапись частых реплик |
| **Авторство контента** | GPT-ассистент офлайн | тот же `LlmProvider`, отдельный профиль/промпт |
| **Монорепо** | Nx (web + api + worker + contracts + protobuf) | `affected` сборки |
| **Инфра** | Managed-контейнеры/VM + Docker Compose, облако СНГ | K8s — задел, не эксплуатируем на пилоте |
| **CI/CD** | GitHub Actions / GitLab CI | гейт валидации контента, Nx affected |
| **Наблюдаемость** | OTel + Prometheus + Grafana + Loki | аудио/PII в трейсы не пишем (ADR-014) |

## Контракты
- **Клиент ↔ монолит:** REST + OpenAPI 3.1, JWT Bearer (ADR-021). Angular-клиент генерируется из схемы.
- **Монолит ↔ speech:** gRPC/protobuf (ADR-021). Аудио по сети не ходит: клиент кладёт его в
  `user-recordings` через presigned PUT, бэкенд передаёт `audio_ref` + `node_context`, speech читает из S3.
- **Шаринг типов:** `libs/contracts` с zod-схемами «паспорта узла» (ADR-006) — единый источник валидации
  для Admin API, движка и генерации JSON Schema.

## Монорепо (Nx)
`apps/learner`, `apps/admin`, `apps/api`, `apps/worker`; `libs/ui`, `libs/contracts`, `libs/api-client`,
`proto/`. Одна монорепа для web + api + worker + контрактов (ADR-023).

## Адаптеры и вендоры (ADR-024)
- LLM: `LlmProvider` → YandexGPT, GigaChat, `Fake`. Выбор победителя — бенчмарк-гейт (ADR-018).
- TTS: `TtsProvider` → Yandex SpeechKit, SberSaluteSpeech, `Fake` + предзапись (ADR-019).
- ASR: `AsrEngine` → Sherpa-ONNX, whisper.cpp, Vosk; реестр моделей по `target_language` (ADR-012/015).
- Авторство: GPT за тем же `LlmProvider`, офлайн (ADR-011).
- Выбор вендора — конфигом (`region-config`), без ветвлений в доменной логике. Вендоров зовём напрямую
  из адаптеров (без отдельного LLM-гейтвея на MVP).

## Инфраструктура (ADR-025)
- Одно облако СНГ; managed PostgreSQL (бэкапы/failover/PITR), managed S3-совместимое хранилище, 3 бакета (ADR-017).
- Деплой MVP: managed-контейнеры или одна VM + Docker Compose. K8s — задел, не эксплуатируется на пилоте.
- Speech — отдельный пул ресурсов (CPU; при росте — GPU).
- CI/CD с обязательным гейтом валидации контента; наблюдаемость OTel → Prometheus/Grafana/Loki.

## Источник истины контента: UI-first (ADR-026)
- Черновики сценариев — в PostgreSQL, редактируются через Admin UI.
- Общие валидаторы (`libs/contracts`) вызываются на **submit/publish**: нет висячих переходов, достижим
  выход, все аудио существуют, заполнены `allowed_intents`/`params`/`reply_variants`/`fallback_line`.
- Публикация материализует **неизменяемую `scenario_version`** (JSONB) + залив аудио в `content`.
- Сессия пинится к версии (ADR-006, требование 25).
- Митигация потери PR-ревью: авто-экспорт опубликованной версии в git как артефакт/аудит + роль ревьюера в Admin UI.

## Что остаётся решить
- Победители бенчмарк-гейта (LLM: YandexGPT vs GigaChat; ASR: Sherpa-ONNX vs whisper.cpp/Vosk) и пороги метрик.
- Провайдер платежей РФ (YooKassa vs CloudPayments), тариф Kinescope, потолок переменной стоимости сессии.

## Соответствие ADR
| Тема | ADR |
|---|---|
| Монолит + воркер | ADR-020, ADR-022 |
| Контракты | ADR-021 |
| Фронтенд / монорепо | ADR-023 |
| Вендоры LLM/TTS/ASR | ADR-024 (ADR-002/015/018/019) |
| Инфра / деплой / CI | ADR-025 (ADR-014) |
| Источник истины контента | ADR-026 (ADR-006/011) |
