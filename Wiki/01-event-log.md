# EventV2: лог + транзакционные проекции

TL;DR: две таблицы (`event_sequence` — счётчик+владелец на агрегат, `event` — append-only
лог) и один жёсткий путь публикации: **seq-проверка, insert, ВСЕ проекторы, commit-hook —
в одной uninterruptible immediate-транзакции** ([core/src/event.ts:216-367](../packages/core/src/event.ts)).
Фан-аут подписчикам — только после коммита, fire-and-forget.

## Что держать в голове

- seq per-aggregate (aggregateID = sessionID для всех текущих durable-событий),
  старт с 0, `latest` по умолчанию -1 (event.ts:31,249). Требование `seq == latest+1`,
  иначе defect. Дыр в seq у privата не бывает; в **публичной** пагинации бывают —
  `sessions.history` фильтрует по публичному манифесту прямо в SQL (event.ts:83),
  приватные события легально оставляют пропуски.
- Идемпотентный replay: точное совпадение id+type+data на существующем seq — no-op;
  расхождение — die (event.ts:262-283). На этом стоит вся синхронизация.
- Owner-fencing: `event_sequence.owner_id`. Обычный replay при чужом владельце
  **молча дропается** (event.ts:291-293) — анти-энтропия для sync; `strictOwner: true`
  только на HTTP sync-endpoint ([server/src/handlers/sync.ts:51](../packages/server/src/handlers/sync.ts)) —
  там устаревший писатель падает громко.
- Версионирование: колонка type хранит `"type.N"` (`durable: {version, aggregate}`),
  манифест мапит обратно для декода. НО: проекторы ключуются **неверсионированным** типом —
  TODO в event.ts:180, несовместимые исторические payload'ы пока не поддержаны.
- Commit-hook: `publish(..., {commit})` даёт вкоммитить свои строки атомарно с событием.
  Единственный пользователь — `ContextEpoch.advance` (context-epoch.ts:72-77). Фраза
  CONTEXT.md «snapshot advances atomically» — это буквально этот hook.

## Durable vs live-only

Один и тот же publish API. Durable-события идут полным путём выше. Live-only
(все `*.Delta`, PTY, LSP, installation) — мимо лога: без seq, без replay, и проектор,
зарегистрированный на live-only тип, **молча никогда не сработает** (карта проекторов
читается только в durable-ветке, event.ts:236). Классическая ловушка.

## Подписки

- `durable()` / SSE `sessions.events({sessionID, after})` — lossless replay-then-tail:
  читаем строки после курсора, дальше edge-triggered sliding(1) wake-PubSub на агрегат
  (event.ts:539-604). Реконнекта нет by design — потерял стрим, переподпишись с курсором.
- `events.subscribe()` — instance-wide live, без реплея, с heartbeat.
- Легаси-мост: `EventV2Bridge` штампует Location и зеркалит каждое событие в
  процесс-глобальный Node EventEmitter GlobalBus в форме `{id,type,properties}`
  ([opencode/src/event-v2-bridge.ts:35-62](../packages/opencode/src/event-v2-bridge.ts)) —
  так старый SSE/TUI-воркер продолжают жить. Плюс второй «sync»-payload с сериализованным
  durable-событием — для кросс-workspace репликации.

## SQLite-дисциплина

bun:sqlite / node:sqlite за Semaphore(1) — единственное соединение, WAL, immediate-tx
([core/src/database/database.ts:22-57](../packages/core/src/database/database.ts)).
Файл БД — per release channel (`opencode-<channel>.db`), кроме latest/beta/prod
(database.ts:48-54). Миграции: TS-журнал; свежая БД бутстрапится из `schema.gen.ts`
целиком, минуя инкрементальные миграции (migration.ts:24 — детект по наличию таблицы
`session`; непустая БД без неё — hard die).

## Что кусается

- Миграции защищены только in-process семафором — два процесса на одном файле могут
  применить дважды. Известно, отложено (specs/v2/todo.md:123-125).
- `SessionTodo` и `session_share` — state-first (пишут таблицу напрямую), НЕ event-sourced.
  Не всё в системе — событие.
- Изоляция ошибок слушателей асимметрична: durable-publish оборачивает слушателей,
  non-durable зовёт сырыми (event.ts:389-410) — кидающийся легаси-слушатель бьёт по
  live-каналу.
- `opencode/src/server/projectors.ts` — пустая заглушка `export function initProjectors() {}`.
  Вся реальная регистрация — в core `SessionProjector` (session/projector.ts:215-455).

См. также: [02-session.md](02-session.md) (кто публикует), [07-strangler-v1-v2.md](07-strangler-v1-v2.md)
(V1-события в том же логе), [10-periphery.md](10-periphery.md) (share/sync поверх реплея).
