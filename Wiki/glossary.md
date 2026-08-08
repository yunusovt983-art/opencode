# Словарь: термин CONTEXT.md → код

Проектный глоссарий ([CONTEXT.md](../CONTEXT.md)) — не бумага: аудит показал 10/12
терминов реализованы 1:1. Здесь шпаргалка «услышал термин → открой файл». Статус:
✅ совпадает, ⚠️ расходится.

| Термин | Означает | Код | |
|---|---|---|---|
| System Context | структурированный «системный промпт» из источников | core/src/system-context/index.ts | ✅ |
| Context Source | один типизированный источник (key, codec, load, рендереры) | system-context/index.ts:32-39 | ✅ |
| Context Epoch | span, пока один baseline неизменен (= кэш-префикс провайдера) | session/context-epoch.ts | ✅ |
| Baseline System Context | полный контекст, отрендеренный на старте эпохи, хранится дословно | session_context_epoch.baseline | ✅ |
| Context Snapshot | скрытое JSON-состояние «что модель уже видела» | session_context_epoch.snapshot; advance атомарен с событием (commit-hook) | ✅ |
| Mid-Conversation System Message | одно комбинированное system-сообщение при изменении источников | reconcile → ContextUpdated → проекция system-сообщения | ✅ |
| Admitted Prompt | durable-принятый, ещё не видимый модели ввод | session_input, promoted_seq IS NULL; input.ts:41-81 | ✅ |
| Prompt Promotion | атомарно: inbox-строка → видимое user-сообщение | событие Prompted, projector.ts:350-363 | ✅ |
| Session Drain | процесс-локальный span исполнения, без durable-идентичности | run-coordinator.ts; runner/llm.ts:383-406 | ✅ |
| Safe Provider-Turn Boundary | точка перед provider-вызовом, где допускаются изменения | начало runTurnAttempt, llm.ts:173-214 | ✅ |
| Provider Turn | один запрос к провайдеру + его проекция | ровно один llm.stream() в runTurnAttempt | ✅ |
| Model Tool Output | ограниченная проекция результата тула в истории | ToolOutputStore.bound; registry.ts:74-81 | ✅ |
| Managed Tool Output File | временный файл с полным текстом обрезанного вывода | tool-output-store.ts:149-172; retention 7 дней | ⚠️ lossy-fallback из CONTEXT.md:194 не реализован |
| Page | `{items, previous, next}` для клиентов | НЕ существует — везде `{data, cursor}` | ⚠️ аспирационный (CONTEXT.md:171 сам признаёт) |
| Session History | спроецированная хронология для provider turn | session/history.ts (от baselineSeq, фильтр старых system) | ✅ |
| Unavailable Context | stale-while-revalidate для источника | sentinel-символ, index.ts:28; reconcile:228-280 | ✅ |
| Model Request Options | провайдер-семантичные настройки из каталога | catalog request.headers/body → http.body overlay | ✅ (маршрут чуть иной, чем в доке) |
| Generation Controls | нейтральные сэмплинг-настройки | llm GenerationOptions | ✅ |
| Native Continuation Metadata | opaque-протокольные данные для продолжения (reasoning sigs...) | to-llm-message.ts:70-95, реплей только при точном матче | ✅ |
| OpenCode Client | сгенерённые Promise+Effect клиенты из HttpApi | packages/client (+ httpapi-codegen IR) | ✅ |
| SDK Contract IR | нейтральное отражение HttpApi для эмиттеров | httpapi-codegen: Contract→Group→Endpoint→Operation | ✅ |
| Embedded OpenCode | in-process хост того же контракта | sdk-next/src/opencode.ts:10-43 | ✅ |
| PTY Environment | host-оверлей env при создании PTY (серверная забота) | server/pty-environment.ts; core форсит TERM/OPENCODE_TERMINAL | ✅ |

## Термины кода, которых нет в CONTEXT.md (но ты их встретишь)

| Термин | Что это | Где |
|---|---|---|
| LayerNode / hoisting | граф сервисов как данные; global-подграф компилируется однажды | effect/layer-node.ts, [06-locations.md](06-locations.md) |
| LocationServiceMap | LayerMap-фабрика per-Location графов, TTL 60 мин | location-services.ts:84-112 |
| State.create (draft/finalize) | rebuild-from-transforms паттерн всех реестров | core/src/state.ts:61-128 |
| owner fencing | event_sequence.owner_id — кто вправе реплеить | event.ts:291-293, [01-event-log.md](01-event-log.md) |
| sessionWarp | полнологовая репликация сессии на другой инстанс | control-plane/workspace.ts:664-693 |
| steer / queue | режимы доставки промпта (влиться в ход / ждать idle) | schema/session-delivery, [02-session.md](02-session.md) |
| materialization | слепок каталога тулов на один provider turn | tool/registry.ts:106-122 |
| Instance (V1) | предшественник Location в легаси-рантайме | packages/opencode, [07-strangler-v1-v2.md](07-strangler-v1-v2.md) |
