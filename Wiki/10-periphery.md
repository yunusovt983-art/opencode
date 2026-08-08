# Периферия: MCP, PTY, Share/Sync, LSP, codemode

TL;DR: это «ещё-не-мигрировавший» и «наполовину-мигрировавший» пояс. MCP/LSP/codemode —
целиком V1. PTY — V2-нативный, но эфемерный, с двумя параллельными HTTP-поверхностями.
Share/Sync — гибрид с двумя облачными бэкендами. Здесь больше всего сюрпризов на строку кода.

## MCP (целиком V1)

`MCP.Service` — голый `LayerNode.make` в V1-графе (index.ts:998-1002), даже не в решётке
скоупов. Разлом скоупов: соединения/тулы партиционированы per instance directory, а
**OAuth-креды глобальны** — один `mcp-auth.json` по имени сервера (auth.ts:37). Два
проекта с одноимённым сервером и разными эндпоинтами делят (и перетирают) кредушку.

- MCP-тулы **обходят ToolRegistry**: вливаются напрямую в tool record V1-резолвера
  (session/tools.ts:390-490); при experimentalCodeMode уходят в codemode-каталог.
- Permission на MCP-тул: `patterns:['*'], always:['*']` (tools.ts:408) — одобрение
  мемоизируется по имени тула; иначе бесконечные циклы одобрений для server-side тулов.
- `instructions` MCP-сервера инжектятся в системный промпт verbatim в
  `<mcp_instructions>` (system.ts:119-127) — untrusted-контент, гейт — лишь «выжил ли
  хоть один тул сервера после ruleset».
- `pendingOAuthTransports` — модульная Map по имени сервера на весь процесс; порт
  коллбека занят вторым процессом → `ensureRunning` молча «успешен», флоу завершится
  только 5-минутным таймаутом (oauth-callback.ts:116-119).
- Docs vs code: конфиг обещает timeout 5000ms, код — 30_000 (index.ts:38).
- Кредо-хранилищ в системе ТРИ: mcp-auth.json, V1 auth.json, V2 SQLite
  Credential+Integration. Консолидация впереди.

## PTY (V2-нативный, эфемерный)

Агрегат `PtySession` живёт в Map (core/src/pty.ts:100); события — только в broadcast-
манифесте, **не durable** — рестарт сервера молча теряет терминалы.

- **Тикет** — одноразовый capability-token: mint глобальным `PtyTicket`, Location зашита
  в scope тикета и точно сверяется при consume (ticket.ts:27-31). Auth-bypass для WS —
  потому что браузер не ставит заголовки на upgrade.
- Тикет опционален: без него действует обычный credential middleware
  (handlers/pty.ts:151-157).
- Две поверхности: V2 `/api/pty/:id/connect` и легаси `/pty/:id/connect` — с **разной**
  семантикой закрытия (легаси шлёт 4404 «session not found» даже для exited; V2
  различает). Легаси при этом впереди по graceful shutdown (WebSocketTracker), у V2 — TODO.
- Резюм со «слишком старого» курсора за 2MB-окном молча начинается с начала retained-окна
  (core/src/pty.ts:280-285) — потерю данных видно только сравнением курсоров.
- `Exit.signal` дропается на границе агрегата — сигнал завершения теряется (pty/pty.ts:5-8).

## Share / Sync (гибрид)

Локально: `session_share` — state-first таблица (не event-sourced), write-behind
очередь с коалессингом и debounce (share-next.ts). Крест-девайс: `sessionWarp` реплеит
**весь** лог сессии чанками по 10 событий (workspace.ts:664-693) — полнологовая
репликация, безопасная идемпотентным replay ([01-event-log.md](01-event-log.md)).

- Два облачных бэкенда параллельно: легаси Cloudflare Durable Object протокол
  (share_create/share_sync, function/src/api.ts) и console `Data[]` диалект
  (/api/share в enterprise).
- **Секрет шаринга — plaintext в SQLite** и это единственная авторизация upstream;
  id шэра — последние 8 символов sessionID (угадываемо).
- Flush lossy-by-design: очередь удаляется ДО HTTP-вызова, не-2xx только логируется
  (share-next.ts:253,265-271) — упавший flush теряет апдейты до следующего события.
- `Session.diff()` — заглушка `[]` (session.ts:825-828): session_diff в full() всегда
  пуст, диффы в шэре наполняют только live-события.
- `sync/README.md` описывает SyncEvent-абстракцию, которой **не существует** — в
  `src/sync` лежит 11-строчная схема EventID. Дизайн-документ, не описание кода.

## LSP / codemode (V1)

Оба живут в `packages/opencode/src` и питают V1-раннер: LSP — code intelligence для
инструментов, codemode — альтернативный tool-calling через песочницу-интерпретатор
(`packages/codemode`). В V2-раннере эквивалентов пока нет — при cutover промптинга это
станет заметно.

## Правило периферии

Не выводи архитектурные привычки системы из этого пояса — он написан ДО текущих
конвенций. Верно обратное: [00-mental-model.md](00-mental-model.md) описывает, куда
этот пояс постепенно втягивают.
