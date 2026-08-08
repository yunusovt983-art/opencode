# Ментальная модель на одну страницу

TL;DR: opencode — это **event-sourced агент-раннер**, разрезанный по двум осям
(durable event log и Location) и живущий в состоянии **незавершённого странглера** V1→V2.
Пойми три оси — остальное детали.

## Ось 1: всё, что важно — событие в логе

Каждый durable-факт сессии — строка в append-only таблице `event` с монотонным
per-session `seq` ([packages/core/src/event.ts:294-302](../packages/core/src/event.ts)).
Читаемые таблицы (`session`, `session_message`, `session_input`, `session_context_epoch`) —
**проекции, выполняемые в той же SQLite-транзакции, что и запись события**
(event.ts:236-352). Значит:

- нет eventual consistency внутри процесса — прочитал после publish, увидел всё;
- seq события = seq сообщения = курсор пагинации = курсор SSE-реплея. Одна валюта;
- стриминговые дельты (Text/Reasoning/Tool.Input `*.Delta`) — live-only, в лог не пишутся.

Но это НЕ классический event sourcing: решения принимаются по проекциям, никто не
регидрирует агрегат из событий. Гибрид. Подробно: [01-event-log.md](01-event-log.md).

## Ось 2: сервисы живут в двух кольцах

`makeGlobalNode` — один экземпляр на процесс (Database, EventV2, SessionStore,
SessionExecution, LLMClient, Credential...). `makeLocationNode` — по экземпляру на
открытую директорию/worktree (SessionRunner, ToolRegistry, PermissionV2, Config,
Catalog, FileSystem — ~47 сервисов). Направление зависимостей проверяется статически:
location → global можно, наоборот — нет ([core/src/effect/app-node.ts:3-12](../packages/core/src/effect/app-node.ts)).
`LocationServiceMap` — LayerMap-фабрика с TTL 60 минут. Вопрос «где взять сервис X» —
это всегда вопрос «в каком кольце он живёт». Подробно: [06-locations.md](06-locations.md).

## Ось 3: два рантайма, один шов

В одном HTTP-сервере смонтированы **два поколения** маршрутов: легаси `/session/*` (V1,
`packages/opencode/src`) и `/api/*` (V2, `packages/core` + `packages/server`). Общий шов —
SQLite + event log + `EventV2Bridge` (зеркалит события в легаси GlobalBus). Текущее
состояние (важно! легко предположить неправильно):

- **читают** все через V2 (`/api/*`);
- **промптят** все first-party клиенты через V1 (TUI, ACP, `opencode run` — точные
  call sites в [07-strangler-v1-v2.md](07-strangler-v1-v2.md));
- V2-раннер полностью рабочий, но его prompt-endpoint дёргает только тестовый экзерсайзер.

## Цикл жизни промпта (V2) за 20 секунд

```
prompt() ──▶ durable admit в session_input ──▶ advisory wake
                                                  │
   RunCoordinator: один drain на сессию ◀─────────┘
      └─ loop: promote steer/queue → epoch init/reconcile →
               materialize tools → (компакция?) → llm.stream() — РОВНО ОДИН на ход →
               events → проекции → SSE; tool-calls settle-ятся eagerly в FiberSet
```

Инварианты, которые это защищают: admission до исполнения; Tool.Called durable до
side effects; promotion только внутри drain'а; шаги сбрасываются при новом вводе.
Подробно: [02-session.md](02-session.md).

## Чего тут НЕТ (и это осознанно)

- Durable-идентичности у drain'а — рестарт процесса забывает «кто работал»;
  восстановление = durable-фейл зависших инструментов при следующем запуске.
- Кластеризации — координация исполнения процесс-локальна (спека это фиксирует).
- Импортёра старых JSON-транскриптов — ledger `data_migration` существует, писателей ноль.

## Стек в одну строку

Bun + TypeScript + **Effect** (вся V2), Drizzle + SQLite (WAL), Hono, opentui/solid (TUI),
собственный LLM-клиент (не ai-sdk) в V2 — ai-sdk остался в V1-пути.
