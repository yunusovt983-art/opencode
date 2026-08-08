# Странглер V1→V2: точная карта шва

TL;DR: шов = общий SQLite + общий event log + `EventV2Bridge` + один `SessionProjector`
на оба поколения событий. **Читают через V2 все; промптят через V1 все.** Прежде чем
менять «старый» код — проверь по этой карте, не единственный ли это живой путь.

## Что уже пересекло шов ✅

- **Персистентность**: JSON Storage мёртв — единственная оставшаяся запись
  `session_diff` (session/revert.ts:77). V1 session/message/part CRUD полностью
  event-sourced через мост в SQLite.
- **Чтение**: TUI-транскрипты через `/api` V2 (tui/src/context/data.tsx:422-449),
  app/desktop — тоже.
- **Событийная система**: EventV2 владеет seq/replay/owner-claims; легаси GlobalBus —
  подписчик моста (event-v2-bridge.ts:35-62).
- **Конфиг**: авто-миграция V1-форм (config.ts:156-157).
- **V2-раннер целиком**: durable inbox steer/queue, 1 llm.stream/ход, epochs, компакция,
  eager settlement — рабочий и смонтированный (`/api/*`, ungated).

## Что НЕ пересекло ❌

Все first-party клиенты промптинга зовут V1 `SessionPrompt.loop`
(prompt.ts:1081-1347):

| Клиент | Call site |
|---|---|
| TUI prompt | packages/tui/src/.../component/prompt/index.tsx:1095 |
| ACP (Zed) | packages/opencode/src/acp/service.ts:510 |
| `opencode run` | packages/opencode/src/cli/cmd/run.ts:859 |
| GitHub handler, сабагенты, workspace warp | там же, через V1 |

V2 prompt-endpoint вызывает **только тестовый экзерсайзер**
(test/server/httpapi-exercise/index.ts:1130). Плюс целиком V1: MCP-клиент, LSP,
codemode, ai-sdk-путь ([10-periphery.md](10-periphery.md)).

## Странности шва (важно понимать)

- **Инверсия схем**: V2 `Session.create` публикует `SessionV1.Event.Created` с
  V1-payload'ом (session.ts:220-243) — корневая строка V2 проецируется из V1-схемы.
  Нативного `session.next.created` не существует; V2-нативны только message-level и
  control-события.
- «Легаси» V1 сам уже event-sourced на V2-инфраструктуре: V1-события durable
  (version 1), едут через мост, V1 SessionPrompt читает свои сообщения из SQLite.
  Strangler душит не хранилище, а **цикл исполнения**.
- Два read model'а сообщений: V1 message/part и V2 session_message — **без fallback'а
  между ними**. V1-транскрипты невидимы V2-раннеру. Спека утверждает обратное
  (session.md:35 про shadow-bridge для Prompted) — такого паблишера в коде нет.
- Шов виден в публичном SDK: три соседних класса `Session` / `Session2` / `Session3`
  в одном клиенте (sdk/js/src/v2/gen/sdk.gen.ts:805,3362,5426).
- Два сервера в одном дереве роутов: легаси typed HttpApis (`/session`, `/event`,
  `/config`, `/experimental/*`) + V2 `/api/*`, смержены в composition root
  (httpapi/server.ts:174-313). Basic-auth реализован дважды, почти построчно одинаково.

## Данные и миграции

- Импортёра старых JSON-транскриптов **нет**: ledger-таблица `data_migration`
  существует, писателей ноль.
- Миграция `20260622170816_reset_v2_session_state` удалила ВСЁ V2-состояние —
  экспериментальные БД объявлены disposable (session.md:173) и это было исполнено.
  Durable-версионирование уже живёт (Step.Ended v2), но обратная совместимость
  исторических payload'ов — ещё нет ([01-event-log.md](01-event-log.md)).

## Правило работы у шва

1. Меняешь поведение промптинга → это V1 (`packages/opencode/src/session`), пока
   клиенты не переключены. V2-раннер трогай для V2-пути.
2. Меняешь схему события → помни про версионирование типов и один проектор на оба
   поколения (projector.ts:215-455).
3. Добавляешь endpoint → только V2 (`packages/protocol` + `packages/server`);
   легаси-поверхность заморожена ради стабильности старого SDK
   ([08-contract-stack.md](08-contract-stack.md)).
