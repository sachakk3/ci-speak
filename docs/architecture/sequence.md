# Диаграммы последовательности

## 1. Прохождение разговорного узла (основной поток)

```mermaid
sequenceDiagram
    autonumber
    participant L as Ученик (Angular)
    participant B as Backend API
    participant D as Диалоговый движок
    participant S as Сервис анализа речи
    participant R as LLM-рантайм (реализатор)
    participant T as TTS-рантайм
    participant M as S3 (user-recordings)
    participant P as Прогресс

    L->>B: GET /session/{id}/node
    B->>D: получить текущий узел
    D->>D: выбрать ветку по состоянию
    D-->>B: узел (авторская реплика, аудио-ссылка)
    B-->>L: узел + presigned URL аудио
    L->>L: воспроизвести эталонную реплику
    L->>L: записать ответ (микрофон)
    L->>M: PUT аудио (presigned)
    L->>B: POST /session/{id}/answer {audio_ref}
    B->>S: analyze(audio_ref, target_language, mode, node_context)
    S-->>B: words, alignment, phonetics, verdict (3 состояния)
    B->>D: распознанный текст + фонетика
    D->>R: интент из allowed_intents + out_of_scope + confidence
    R-->>D: structured output (intent, confidence)
    D->>D: пед. решение (подходит / неясно / ошибка)
    D->>D: выбрать авторскую реплику следующей ветки
    D->>R: реализовать реплику (choice_id ∈ allowed, paraphrase)
    R-->>D: paraphrase | fallback к дословной реплике
    D->>T: синтез речи (текст реплики)
    T-->>D: аудио ответа
    D->>P: записать событие прохождения
    D-->>B: следующая ветка + аудио + обратная связь
    B-->>L: следующая реплика (аудио) + фидбэк
```

> Реплику **выбирает** сценарный движок; LLM-рантайм **реализует** её (constrained realization) и классифицирует интент.
> При провале валидации — **fallback** к дословной авторской реплике (без отрицательной оценки для ученика). Свободной генерации нет (ADR-018); голос — TTS за адаптером (ADR-019).

## 2. Анализ речи (внутренний конвейер)

```mermaid
sequenceDiagram
    autonumber
    participant B as Backend API
    participant A as API анализа
    participant Pre as Препроцессинг
    participant ASR as ASR-адаптер
    participant MFA as Выравнивание (MFA)
    participant Ph as Фонетика
    participant In as Оценка понятности

    B->>A: analyze(audio_ref, node_context, mode)
    A->>Pre: нормализовать аудио
    Pre->>ASR: аудио + модель(target_language)
    ASR-->>A: слова + тайминги
    A->>MFA: аудио + эталонный текст
    MFA-->>A: выравнивание слов/фонем
    A->>Ph: фонемные сегменты
    Ph-->>A: звуки, ударение, ритм
    A->>In: текст + фонетика + правила режима
    In-->>A: verdict (error | uncertain | success)
    A-->>B: результат анализа
```

## 3. Аутентификация (OIDC PKCE)

```mermaid
sequenceDiagram
    autonumber
    participant L as Ученик (Angular)
    participant K as Keycloak
    participant B as Backend API

    L->>K: авторизация (PKCE), соцвход VK/Yandex/Google
    K-->>L: authorization code
    L->>K: обмен кода на токены
    K-->>L: access + refresh
    L->>B: запрос с Bearer access token
    B->>K: валидация токена (JWKS)
    K-->>B: claims (sub)
    B-->>L: данные (профиль, урок)
```

## 4. Оформление подписки / оплата

```mermaid
sequenceDiagram
    autonumber
    participant L as Ученик (Angular)
    participant B as Backend API (платежи)
    participant Pr as Платёжный провайдер / BNPL
    participant P as Доступ / Прогресс

    L->>B: выбрать тариф (подписка / рассрочка)
    B->>Pr: создать платёж / план рассрочки
    Pr-->>B: ссылка на оплату / статус
    B-->>L: redirect / подтверждение
    Pr-->>B: вебхук (оплачено / план создан)
    B->>B: идемпотентная обработка
    B->>P: выдать/продлить доступ, записать историю
    B-->>L: доступ активен
```
