# Модель данных

Две части: **контент сценариев** (версионируемые JSON-документы, ADR-006) и **доменные сущности**
(реляционные таблицы PostgreSQL).

## 1. Контент сценария: «паспорт узла»

Каждый разговорный узел — структурированный объект (хранится как JSONB; опубликованная версия неизменяема):

```json
{
  "id": "EN-A1-CAFE-014",
  "context": "Кофейня, уточнение размера",
  "line": "What size would you like?",
  "audio": "cafe_014_en_us.wav",
  "expected_action": "Назвать размер напитка",
  "allowed_intents": ["уточнить", "ответить", "попросить_повторить"],
  "params": ["small", "medium", "large"],
  "reply_variants": [
    "What size would you like?",
    "What size can I get you?",
    "Small, medium or large?"
  ],
  "realization": { "mode": "constrained", "allow_paraphrase": true, "max_words": 12 },
  "fallback_line": "What size would you like?",
  "transitions": {
    "подтверждение": "EN-A1-CAFE-015",
    "уточнение": "EN-A1-CAFE-014b",
    "помощь": "EN-A1-CAFE-014h"
  },
  "success_criterion": "Передано понятное допустимое значение размера",
  "target_skills": ["размеры", "вежливые_ответы", "аудирование"]
}
```

> **Контракт рантайм-модели (ADR-018).** `reply_variants` — **разрешённый набор** авторских реплик узла: движок выбирает одну, модель может её перефразировать в рамках `realization`. `fallback_line` — дословная реплика при провале валидации. `allowed_intents` — множество, по которому классифицируется намерение ученика (плюс метка `out_of_scope`). Свободная генерация контентом не предусмотрена.

Четыре библиотеки контента (ADR-006):
- **Реплики** — записанные фразы носителей (аудиофайлы).
- **Варианты реплик** — разрешённые авторские формулировки узла (`reply_variants`), которые модель может реализовать; не выходят за этот набор.
- **Ситуации** — состояния и логика сценариев (узлы + переходы).
- **Параметры** — изменяемые условия (размер, товар, цена, время).

### Связи контента

```mermaid
erDiagram
    SCENARIO ||--o{ SCENARIO_VERSION : "версии"
    SCENARIO_VERSION ||--o{ NODE : "узлы"
    NODE ||--o{ TRANSITION : "переходы"
    NODE ||--o{ NODE_INTENT : "допустимые интенты"
    INTENT ||--o{ NODE_INTENT : "используется"
    NODE ||--o{ NODE_PARAM : "параметры"
    AUDIO ||--o{ NODE : "озвучивает"
    SKILL ||--o{ NODE : "целевые навыки"
    SESSION }o--|| SCENARIO_VERSION : "привязана к версии"
```

## 2. Доменные сущности (реляционные)

```mermaid
erDiagram
    USER ||--|| PROFILE : "имеет"
    USER ||--o{ SESSION : "проходит"
    USER ||--o{ PAYMENT : "платит"
    USER ||--o{ SUBSCRIPTION : "подписка"
    SUBSCRIPTION ||--o{ PAYMENT_PLAN : "план платежей"
    SESSION ||--o{ ATTEMPT : "попытки"
    ATTEMPT ||--|| ANALYSIS_RESULT : "результат анализа"
    USER ||--o{ PROGRESS_EVENT : "события"
    PROGRESS_EVENT }o--|| SKILL : "по навыку"
    USER ||--o{ SKILL_STATE : "состояния навыков"
    SKILL ||--o{ SKILL_STATE : "в разрезе"
    USER ||--o{ REPETITION_TASK : "отложенные повторения"
    USER ||--o{ CONSENT : "согласия"
    ATTEMPT ||--o{ MODEL_CALL : "вызовы модели (аудит)"
    SESSION ||--o{ MODEL_CALL : "в рамках сессии"
```

Ключевые таблицы:

| Таблица | Назначение |
|---|---|
| `user` | связь с Keycloak `sub`, страна, язык интерфейса |
| `profile` | минимум PII |
| `session` | прохождение, привязка к версии сценария |
| `attempt` | попытка ответа, ссылка на аудио (кратко), режим |
| `analysis_result` | слова, фонетика, вердикт (3 состояния) |
| `progress_event` | сырые события учебной активности |
| `skill_state` | автомат Изучено→Отработано→Подтверждено→Закреплено |
| `repetition_task` | расписание интервальных повторений |
| `subscription` / `payment` / `payment_plan` | подписки, история, рассрочка |
| `consent` | согласие на обработку и передачу производного текста стороннему LLM/TTS (ADR-013) |
| `model_call` | аудит вызовов LLM/TTS: вендор, тип (intent/realize/tts), latency, признак fallback; **без аудио и PII** |
