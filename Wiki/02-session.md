# Агрегат Session: inbox → drain → provider turns

TL;DR: промпт сначала **durable-принимается** в inbox (`session_input`), потом
advisory-`wake` будит **единственный сериализованный drain** этой сессии, который
продвигает ввод в видимые сообщения только на безопасных границах и делает **ровно один
`llm.stream()` на ход**. Рестарт процесса ничего не «доигрывает» — и это осознанно.

## Границы агрегата

Корень — строка `session` + лог событий (aggregateID = sessionID). Внутри границы:
`session_message` (проекция, seq = seq события), `session_input` (inbox),
`session_context_epoch` (1:1), `todo`. Таблицы: [core/src/session/sql.ts](../packages/core/src/session/sql.ts).

## Admission (вход)

`SessionV2.prompt()` ([session.ts:360-386](../packages/core/src/session.ts)):
публикует `PromptAdmitted` → проектор кладёт строку inbox — и только потом `wake`
(если не `resume:false`). Свойства:

- идемпотентность по messageID: повтор с тем же содержимым возвращает существующий
  receipt; конфликтное переиспользование — `PromptConflictError` (input.ts:41-81,191-202);
- после promotion переиспользовать ID нельзя — `LifecycleConflict` (input.ts:94-116);
- конкурентная гонка admission разрешается через unique-index + перечитывание
  (input.ts:62-80) — коллизия индекса как concurrency control, не как ошибка.

`delivery: "steer" | "queue"` — см. Promotion ниже.

## Drain (исполнение)

`SessionRunCoordinator` ([run-coordinator.ts](../packages/core/src/session/run-coordinator.ts)):
на ключ-сессию либо нет entry, либо один работающий fiber. `resume` — join к активному;
`wake` — `pendingWake=true`, по завершении стартует один successor (N wake'ов = 1 successor);
`interrupt` — гасит fiber и сбрасывает pendingWake. Разные сессии — параллельно.

Drain **намеренно не durable**: нет таблицы «run», `sessions.active()` после рестарта пуст.
Восстановление: при следующем запуске зависшие pending/running инструменты durable-фейлятся
(`failInterruptedTools`, [runner/llm.ts:119-139](../packages/core/src/session/runner/llm.ts)).
Незакрытый TODO в llm.ts:52 — durable busy/idle статус ещё впереди.

Маршрутизация: глобальный `SessionExecution` читает `session.location` → входит в граф
этой Location ([execution/local.ts:17-28](../packages/core/src/session/execution/local.ts)).
Каждый ход перепроверяет fence: сессию переместили — `Effect.interrupt` (llm.ts:180-181).

## Promotion (ввод становится видимым)

Только внутри drain'а, только на границе хода (llm.ts:187-195):

- **steer** — все накопленные до cutoff-seq, на каждой границе; вливаются в активный ход;
- **queue** — ровно один, и только когда сессия иначе стала бы idle; после него снова
  проверяются steer'ы.

Проектор события `Prompted` атомарно (одна tx): помечает inbox-строку `promoted_seq` И
вставляет видимое user-сообщение с seq = seq события (projector.ts:350-363). Любое
promotion сбрасывает step-allowance в 1 (llm.ts:195) — новый ввод дарит агенту свежие шаги.

## Один ход (turn)

Порядок внутри `runTurnAttempt` (llm.ts:173-348): fence-check → выбор агента →
epoch init/prepare ([03-context-epochs.md](03-context-epochs.md)) → promotion →
resolve model → история от `baselineSeq` → materialize tools (на последнем шаге — без
инструментов + `toolChoice:"none"` + MAX_STEPS_PROMPT) → `compactIfNeeded` →
**один `llm.stream(request)`** → стрим-события публикуются инкрементально; tool-call'ы
сеттлятся **eagerly в FiberSet**, продолжение хода ждёт все сеттлменты → `Step.Ended`
со снапшотом файлов.

Фокус с control flow: компакция рестартует ход через **defect-канал** —
`Effect.die(TurnTransitionError)` + `catchDefect` (llm.ts:216,355-381), с защитой:
после overflow-компакции второй overflow — уже настоящий defect.

## Revert = машина времени

Revert-commit **усекает агрегат**: проектор удаляет `session_message` и `session_input`
за границей seq, чистит revert-состояние, сбрасывает Context Epoch (projector.ts:415-453).
Снапшоты файлов — теневой git ([06-locations.md](06-locations.md)).

## Что кусается

- `cost` в V2 `Step.Ended` захардкожен 0 (llm.ts:331) — стоимость копится только через
  V1-проекцию `PartUpdated`. Нативные V2-раны денег «не тратят».
- `shell/skill/compact/wait` в публичном интерфейсе объявлены, но всегда
  `OperationUnavailableError` (session.ts:387-424) — интерфейс на вырост.
- `SessionEvent.Retried` определён durable, но его проектор закомментирован
  (projector.ts:394) — ретраи запишутся в лог и не спроецируются никуда.
- Inbox не ограничен: pending-строк может быть сколько угодно (unique-индекс разрешает
  NULL'ы, sql.ts:164). Backlog-лимиты отложены.
- promptCacheKey для OpenAI = sessionID без префикса `ses_` (llm.ts:204) — идентичность
  сессии сознательно течёт в кэш провайдера.
