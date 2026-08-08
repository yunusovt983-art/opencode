# Контрактный стек: Protocol → Server → Client → sdk-next

TL;DR: published language живёт в `packages/protocol` (18 HttpApiGroups поверх Schema),
Server даёт конкретные middleware-ключи и хендлеры, codegen отражает HttpApi в IR и
эмитит два клиента, sdk-next исполняет тот же роутер in-process. Ключевой трюк —
**инверсия идентичности middleware**: Protocol решает ГДЕ, Server решает ЧЕМ.

## Protocol

Составляет Schema-типы в endpoint-группы и владеет **размещением** middleware (какие
endpoint'ы получают location- vs session-location-резолюцию), оставляя **ключи**
абстрактными: `makeApi/makeDefaultApi` принимают Context.Key параметрами — «Core service
identities stay downstream» ([protocol/src/api.ts:25-36](../packages/protocol/src/api.ts)).
Зависит только от Schema. Ошибки, курсоры (branded base64url `SessionsCursor` — курсор
несёт весь continuation-запрос), envelope `{data, cursor}`.

## Server

Поставляет ключи: `LocationMiddleware` (Ref из query/headers → весь per-location
контейнер, [server/src/location.ts:29-60](../packages/server/src/location.ts)),
`SessionLocationMiddleware` (sessionID→Ref прямым drizzle-чтением SessionTable).
Auth — basic из `OPENCODE_SERVER_PASSWORD` + ticket-bypass для PTY WebSocket
(браузер не умеет ставить заголовки на upgrade).

## Codegen (httpapi-codegen)

Отражает HttpApi **один раз** в SDK Contract IR (Contract→Group→Endpoint→Operation) с
инвариантами генерации (уникальные имена входов, одна success-схема, переносимость схем).
Из IR независимые эмиттеры: zero-dependency Promise fetch-клиент и Effect-клиент.
opencode использует `emitEffectImported` против transport-only ClientApi-проекции —
потому что контракты содержат авторитетные кастомные трансформации (тот самый branded
курсор), которые нельзя «перегенерить» без потери семантики.

Promise-эмиттер — это один шаблонный литерал с hand-rolled SSE-парсером (буфер 1MiB)
и пост-обработкой `.replace()` (httpapi-codegen/src/index.ts:537). Работает; выглядит
как выглядит.

## sdk-next (Embedded OpenCode)

Хостит `createEmbeddedRoutes()` роутер in-process за синтетическим fetch на
`http://opencode.local` ([sdk-next/src/opencode.ts:10-43](../packages/sdk-next/src/opencode.ts)):
полный encode/route/middleware/decode-путь, ноль сети. Осознанное исключение из
собственного гайда: `HttpRouter.provideRequest` инжектит тот же инстанс PermissionSaved,
что собран снаружи роутера — чтобы embedded-инструменты и HTTP-хендлеры делили состояние.

## Двойники и ACL легаси

Серверов ДВА (+ третья сборка): легаси typed HttpApis в
`packages/opencode/src/server/routes/instance/httpapi` (`/session`, `/event`,
`/experimental/*`, WorkspaceRouting/InstanceContext middleware, проксирование remote
workspace) и V2 `@opencode-ai/server` (`/api/*`) — смержены в один route tree
(httpapi/server.ts:174-313). 500-строчный `matchLegacyOpenApi` (httpapi/public.ts) —
второй ACL: **намеренно врёт** в OpenAPI для не-/api путей (срезает security и 401,
unrequire'ит body, чистит descriptions) ради стабильности старого SDK, а /api-пути
документирует честно.

## Что кусается

- `/doc` документирует **другой** event-union, чем реально отдаёт `/api/event`
  (PublicApi встраивает opencode-манифест, хендлер энкодит протокольным дефолтом).
- Permission-группа эксплуатирует quirk порядка Effect: group-level `.middleware()`
  применяется только к уже добавленным endpoint'ам — location-scoped добавлены до,
  session-scoped после. Порядок строк в файле — семантика.
- Валидация workspace-id различается по поколениям API: `/api/*` схемно декодит и
  отвечает 400, легаси принимает любую строку (workspace-routing.ts:74-84,167-170).
- mDNS — модуль-синглтон с мутабельным состоянием вне Effect (mdns.ts:3-4), finalizer
  пришит вручную (server.ts:160-162).
- Правило слоёв держится с одной оговоркой: core импортирует **типы** из
  недекларированного legacy `@opencode-ai/sdk` в 3 файлах (plugin/variant.ts:3,
  plugin/models-dev.ts:2, plugin/provider/opencode.ts:5). Type-only, но против правила.

См. также: [07-strangler-v1-v2.md](07-strangler-v1-v2.md) — почему поверхностей две.
