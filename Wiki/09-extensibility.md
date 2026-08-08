# Плоскость расширения: агенты, плагины, скиллы, конфиг

TL;DR: **всё — плагин**. Встроенные персоны, ingestion models.dev, проекция opencode.json,
provider-auth и внешние юзер-плагины проходят через один lifecycle-хост. Каждый реестр —
location-scoped агрегат, пересобираемый реплеем упорядоченных scoped-транзформов над
свежим драфтом (`State.create`, [core/src/state.ts:61-128](../packages/core/src/state.ts)).

## Агент

Кластер value objects: branded ID, model ref + variant, system prompt,
mode (primary/subagent/all), hidden, лимит шагов (PositiveInt), упорядоченный permission
Ruleset (last-match-wins, дефолт ask) ([schema/src/agent.ts:20-38](../packages/schema/src/agent.ts)).
Лимит шагов энфорсит раннер (llm.ts:202,245); выбор дефолтного агента исключает
subagents и hidden (agent.ts:67-79).

**Все встроенные персоны (build/plan/general/explore/compaction/title/summary) с полными
системными промптами — внутренний плагин** (plugin/agent.ts:100-206), регистрируемый до
конфиг-плагинов: юзер-конфиг может переопределить любую встроенную персону штатным путём.

## Плагин-хост: два уровня доверия

`PluginHost.make` — ACL: ре-брендит ID, schema-декодит источники, оборачивает OAuth
коллбеки в Credential.OAuth. Публичный контракт `@opencode-ai/plugin/v2` типизирует
драфты против **сгенерённых SDK-типов** — авторы плагинов никогда не импортируют Core.

- **internal-плагины** получают сырые Core-сервисы в Effect-контекст
  (plugin/internal.ts:81-106);
- **external** — только ACL-обёрнутый PluginContext (config/plugin/external.ts:83-86).

Порядок загрузки фиксирован в PluginInternal (internal.ts:108-123).

## Скиллы

Источники из конфига: directory / url / embedded; глобальный remote-кэш с защитой от
path traversal ([skill/discovery.ts](../packages/core/src/skill/discovery.ts)). Модель
видит только permission-фильтрованный Context Source с именами+описаниями
(skill/guidance.ts); тела — через permission-gated `skill` tool (tool/skill.ts:76-83).
Мета-штука: гайд по настройке самого opencode поставляется скиллом
(customize-opencode, plugin/skill.ts:9-31).

## Конфиг

Слои: глобальный config-dir → файлы проекта вверх от открытой директории (ближний
побеждает, findLast) → `.opencode/`; резолв **один раз** на открытие Location
(config.ts:122-126,175-203). Managed/enterprise-слоя в V2 нет.

**Инверсия для policies**: обычные ключи — ближний-побеждает, но
`experimental.policies` грузятся в обратном порядке — глобальное юзер-правило бьёт
репозиторное (config.ts:204-211). Осознанно: репо не должен ослаблять юзерский запрет.

## Что кусается

- Два плагин-контракта: корневой `@opencode-ai/plugin` — всё ещё V1 Promise hooks
  (chat.params, tool.execute.before...), его потребляет `packages/opencode/src`;
  V2-контракт живёт в `/v2`. PLAN.md обещает `ctx.tool.hook('execute.before')` и
  `ctx.event.subscribe` — **в shipped V2-контракте их нет**.
- Сбои загрузки внешних плагинов **молча глотаются** (`Effect.ignoreCause`,
  config/plugin/external.ts:87), загрузка форкается неблокирующе — сломанный юзер-плагин
  не даёт никакой видимой ошибки этим путём.
- Env-переменные `OPENCODE_CONFIG` / `OPENCODE_CONFIG_CONTENT` уважает только V1-конфиг;
  V2 — лишь `OPENCODE_CONFIG_DIR` (через Global.Path). Поведение зависит от того, какой
  стек тебя читает.
- `~`/`$HOME` в permission-правилах агентов разворачивается только для path-actions;
  bash-ресурсы остаются сырыми (config/plugin/agent.ts:119-138).
- `PluginV2.wait` — API готовности без единого потребителя в репо (plugin.ts:100-126).
- VariantPlugin хардкодит один спец-кейс: варианты reasoning-effort high/max
  генерятся только для GLM-5.2 на openai-compatible (plugin/variant.ts:30-39).
