# Location: решётка скоупов и LayerNode

TL;DR: Location.Ref (`{directory, workspaceID?}`) — ключ партиционирования всей V2.
~47 сервисов пересобираются на каждую открытую директорию; глобальное ядро компилируется
один раз и шарится. Граф зависимостей — **данные** с тегами скоупа и статической
проверкой направления.

## LayerNode: граф как данные

Узел = {service key, Layer, deps, scope tag} ([core/src/effect/layer-node.ts](../packages/core/src/effect/layer-node.ts)).
Теговая решётка: `location → [global]` — location-узел может зависеть от глобального,
обратное запрещено статически ([app-node.ts:3-12](../packages/core/src/effect/app-node.ts)).

**Hoisting**: при сборке графа global-подграф вырезается и компилируется ровно один раз;
location-остаток — `Layer.fresh` на каждый Ref. **Unbound seam**: `Location.node` —
placeholder, заменяемый `Location.boundNode(ref)` в момент сборки карты
([location-services.ts:91-96](../packages/core/src/location-services.ts)) — инъекция
значения в середину графа без глобального состояния.

`LocationServiceMap` — Effect LayerMap по ключу Location.Ref, idle-TTL 60 минут
(location-services.ts:84-112): граф на Location строится лениво и умирает от бездействия.

## Кто где живёт (шпаргалка)

**GLOBAL** (один на процесс): Database, EventV2, SessionProjector, SessionV2-фасад,
SessionStore, SessionExecution+Coordinator, LLMClient, RequestExecutor, Credential,
ModelsDev, PermissionSaved, ProjectV2, ProjectDirectories, Git, MoveSession, PtyTicket,
SkillDiscovery, Npm, Global/FSUtil.

**LOCATION** (×N): Location, Config, Policy, PermissionV2, QuestionV2, AgentV2, PluginV2,
SkillV2+Guidance, CommandV2, Reference, Catalog, Integration, AISDK, SessionRunner,
SessionRunnerModel, ToolRegistry + 12 builtins, ToolOutputStore, FileSystem,
FileMutation, LocationMutation, Snapshot, ProjectCopy, Watcher, Pty,
SystemContextRegistry + источники.

Эвристика: identity-free инфраструктура и всё, что читает/пишет общий SQLite — global;
всё, что зависит от «какая директория открыта» — location.

## Identity: Project / Location / Workspace

`Project.resolve` — детерминированная фабрика ID: hash git-remote-URL ?? кэшированный
repo-local ID ?? root-commit hash ?? global ([project.ts:110-122](../packages/core/src/project.ts)).
Следствие: **смена origin remote ребрендит проект** (remote-hash побеждает кэш).
Workspace в core — только ID + SQL-таблица (workspace.ts — 6 строк); поведенческий
агрегат Workspace (sync, sessionWarp) живёт в `packages/opencode/src/control-plane/workspace.ts`.

## Файловая авторитетность

Двойная проверка на каждую операцию — лексическое containment, затем realpath
(`LocationMutation.resolve`). Внутренние пути → Location-relative resource; внешние →
canonical + отдельный `external_directory` assert. Асимметрия: mutation-путь возвращает
типизированные PathError, а **read-side FileSystem считает эскейпы дефектами**
(`Effect.die`, filesystem.ts:68-71) — чтение вне Location это баг вызывающего, не юзер-кейс.

## Snapshot / Move

- Snapshot: **теневой git-репозиторий** на (projectID, hash(worktree)) в глобальном
  data-каталоге, объекты шарятся с исходным репо через `git alternates`; индекс проекта
  не трогается вообще (snapshot.ts:98, git.ts:396-425). Content-addressed TreeID —
  memento для diff/preview/restore.
- `MoveSession` (global): verify same-project → capture patch → **apply в destination →
  publish Moved (сбрасывает epoch) → discard source** (move-session.ts:77-138).
  **Это не сага**: сбой между apply и discard оставляет изменения в ОБОИХ местах.
  Компенсаций нет.

## HTTP-вход

`LocationMiddleware` резолвит Location.Ref из `location[directory]`/`location[workspace]`
query или заголовков `x-opencode-*` и предоставляет весь per-location контейнер
([server/src/location.ts:29-60](../packages/server/src/location.ts)).
`SessionLocationMiddleware` — sessionID→Ref, читая SessionTable напрямую дриззлом
(middleware/session-location.ts:42-47 — репозиторный шорткат прямо в middleware).
Middleware — буквально дверь bounded context'а.

## Что кусается

- Комментарий у hoisting (location-services.ts) честно признаёт: replacement во время
  walk'а может протащить глобальную зависимость в «location-scoped» граф — так и задумано
  (Location.boundNode тянет глобальный Project), но выглядит как сюрприз.
- Config резолвится **один раз** на открытие Location (config.ts:175-177) — hot-reload'а
  нет; правка opencode.json требует переоткрытия.
- V1-двойник жив: Instance/InstanceStore в `packages/opencode` (голый LayerNode.make,
  без тегов) — см. [07-strangler-v1-v2.md](07-strangler-v1-v2.md).
