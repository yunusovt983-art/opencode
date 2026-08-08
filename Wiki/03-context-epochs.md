# System Context, эпохи, компакция

TL;DR: то, что модель видит «системным», — это **иммутабельный baseline на эпоху** +
хронологические system-сообщения при изменениях источников. Компакция закрывает эпоху.
Вся математика — чистая алгебра значений, состояние — одна строка на сессию.

## Словарь (см. [glossary.md](glossary.md))

- **Context Source** — один типизированный наблюдаемый источник (env, дата, AGENTS.md,
  skill guidance...): key + codec + load + рендереры baseline/update/removal.
- **Baseline System Context** — полный отрендеренный контекст на старте эпохи. Хранится
  дословно (это же провайдер-кэш-префикс).
- **Context Snapshot** — скрытое от модели JSON-состояние «что модель уже видела».
- **Mid-Conversation System Message** — одно комбинированное system-сообщение при
  изменении источников внутри эпохи.

## Алгебра

`SystemContext` — чистые функции ([core/src/system-context/index.ts:198-291](../packages/core/src/system-context/index.ts)):

- `initialize` — все источники обязаны загрузиться, иначе `InitializationBlocked`
  (и промпт остаётся pending — незавершённый baseline не публикуется);
- `reconcile` → `Unchanged | Updated | ReplacementReady | ReplacementBlocked`;
  недоступный источник = stale-while-revalidate (держим прежнее, апдейта нет);
- `replace` — свежее поколение после компакции; блокируется, пока ранее показанный
  источник недоступен.

Состояние живёт только в `session_context_epoch` (baseline + snapshot + baseline_seq).
Продвижение снапшота коммитится **атомарно с событием** через commit-hook EventV2
([context-epoch.ts:72-77](../packages/core/src/session/context-epoch.ts) — единственный
пользователь механизма, см. [01-event-log.md](01-event-log.md)).

## Жизнь эпохи на границе хода

Каждый ход начинается с `SessionContextEpoch.initialize/prepare` (llm.ts:183):

1. эпохи нет (первый ход / после Move) → initialize → insert baseline @ seq;
2. эпоха есть, компакция с seq > baseline_seq → replace → новый baseline @ compaction seq
   (новая эпоха);
3. иначе → reconcile: изменившиеся источники → ОДНО комбинированное system-сообщение.

История для модели грузится **от baselineSeq** ([session/history.ts:13-53](../packages/core/src/session/history.ts));
system-сообщения с seq ≤ baseline_seq отфильтровываются (history.ts:44-46) — старые
апдейты, уже свёрнутые в baseline, для модели исчезают. Это фича, не баг.

## Компакция

[session/compaction.ts](../packages/core/src/session/compaction.ts). Два режима:

- **проактивная** `compactIfNeeded` — до вызова провайдера, по оценке токенов против
  context window − reserved output (compaction.ts:225-235);
- **восстановительная** `compactAfterOverflow` — провайдер ответил context-overflow и
  ассистент ещё не начал писать; **ровно одна** повторная попытка, второй overflow —
  defect (llm.ts:355-367).

Summary — **якорный обновляемый документ**: следующая компакция получает предыдущее
summary и инструкцию «сохрани верное, убери устаревшее, добавь новое» (compaction.ts:164).
Только завершённая компакция проецирует checkpoint (Started/Delta не проецируются,
message-updater.ts:375-389).

## Скиллы и агент-специфика

Available-skills guidance — обычный Context Source, фильтрованный по правам выбранного
агента ([skill/guidance.ts](../packages/core/src/skill/guidance.ts)); смена агента →
Mid-Conversation System Message, baseline не трогается. Тела скиллов — только через
permission-gated `skill` tool. Reference guidance — аналогично.

## Что кусается

- Правка локального скилла в середине сессии невидима до reload'а домена — кэш тел
  не инвалидируется, в коде висит открытый QUESTION (skill.ts:107-117).
- `ReferenceGuidance` игнорирует флаг `hidden` — скрытый reference с description всё
  равно попадает в guidance (reference/guidance.ts:41-48).
- Легаси `experimental.chat.system.transform` мог произвольно мутировать системный
  промпт; у V2-плагинов эквивалента нет — открытый вопрос в CONTEXT.md (Flagged ambiguities).
