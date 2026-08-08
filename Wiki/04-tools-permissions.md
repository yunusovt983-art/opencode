# Инструменты и разрешения

TL;DR: tool-call превращается в **управляемый bounded settlement**: durable-запись до
side effects → permission-политика в листе (не в реестре!) → исполнение → обрезка вывода.
Разрешения — два непохожих механизма (фильтрация каталога vs assert в инструменте),
и путать их — классическая ошибка.

## Tool как значение

`Tool.make` — единственная фабрика; сам Tool — замороженное opaque-значение
([tool/tool.ts:76](../packages/core/src/tool/tool.ts)), executor и кодеки лежат в
приватном модульном WeakMap (tool.ts:69). `settle` держит границу кодеков: невалидный
вход не вызывает executor, невалидный выход не становится успехом (tool.ts:92-110).

## Registry: каталог и сеттлмент

Location-scoped `ToolRegistry` ([registry.ts](../packages/core/src/tool/registry.ts)):
scoped-регистрации Location'а поверх процесс-глобальных `ApplicationTools`;
`materialize(permissions)` снимает **слепок на ход** с identity-объектом каждой
регистрации. Замена/удаление регистрации между advertise и call → `"Stale tool call"`
(registry.ts:50-61,116-120). Identity — instance-равенство, не value: перерегистрация
идентичного инструмента всё равно стейлит in-flight ходы (registry.ts:93).

**Реестр сознательно не авторизует исполнение** (tool/AGENTS.md:45): `whollyDisabled`
только прячет из каталога инструменты с тотальным deny; permission-политику ассертит
сам лист-инструмент со своим Source (например bash.ts:142-149).

## PermissionV2: правила и pending

Ruleset: упорядоченные wildcard-правила action/resource, **last-match-wins**, fallback
`ask` ([permission.ts:76-86](../packages/core/src/permission.ts)). Порядок вычисления:
deny агента проверяется ДО подмешивания сохранённых allow — saved-решение может
расширить ask→allow, но никогда не пробить deny (permission.ts:155-161).

`ask` → pending Request + Deferred. Ответы:
- `once` — succeed;
- `always` — persist в глобальную SQLite-таблицу **по project_id** (не Location!) +
  ретроактивно auto-approve совместимых pending (permission.ts:250-286);
- `reject` — DeclinedError **каскадом на все pending этой сессии** (permission.ts:237-247).

Decline едет defect-каналом (`Effect.die(DeclinedError)`, permission.ts:209); раннер
ловит его по cause и **останавливает цикл**, а не скармливает модели (llm.ts:145-150,297-300).

`QuestionV2` — структурный близнец (pending+Deferred), но семантика другая: элиситация
ответа, не авторизация. Question tool ассертит permission `question` перед вопросом, и
у него нет `save` — «always» для вопросов невозможен (tool/question.ts:63-70).

`Policy.Service` ([policy.ts](../packages/core/src/policy.ts)) — **третий** движок правил
(allow/deny без ask) для governance каталога провайдеров. Не путать с PermissionV2.

## Пути и файлы

`LocationMutation.resolve` классифицирует цель: внутренняя (Location-relative resource)
или внешняя (canonical path + отдельный assert `external_directory`, resource =
`<dir>/*` — **одно одобрение открывает всё поддерево**,
[location-mutation.ts:120-150](../packages/core/src/location-mutation.ts)).
Edit/write/apply_patch делят action `edit` через `Tool.withPermission`; окно
approve→write защищено CAS `writeIfUnchanged` под per-path мьютексом
(file-mutation.ts:144-157). Bash: workdir энфорсится, а сканирование аргументов команды
на внешние пути — **только advisory-предупреждения** (bash.ts:79-95).

## Вывод: bounding

Единая граница — `ToolOutputStore.bound`: 2000 строк / 50KB на model-facing текст,
полный текст спиллится в managed-файл с retention 7 дней, превью head+tail с маркером
пути ([tool-output-store.ts:74-174](../packages/core/src/tool-output-store.ts)).
Managed-директория и Global tmp по умолчанию в allow-списке external_directory
(plugin/agent.ts:105-111) — модель может перечитать спиллнутый вывод.

## Что кусается

- CONTEXT.md:194 требует: сбой сохранения managed-файла НЕ должен превращать успешный
  вызов в проваленный (lossy-без-пути fallback). **Кода нет**: StorageError пробрасывается,
  раннер пишет `Tool execution failed` (tool-output-store.ts:129-136 → llm.ts:311-315).
  Документированное поведение не реализовано.
- Дефолтные агенты стартуют с `{action:'*', resource:'*', effect:'allow'}` и полагаются
  на более специфичные поздние правила (plugin/agent.ts:112-122). Читай ruleset целиком,
  прежде чем рассуждать «это же спросит».
- «always» project-scoped: одобрил в одном worktree — действует в соседних Location'ах
  того же проекта (permission.ts:131-135, saved.ts:79). Сохраняется только allow.
- Wildcard: паттерн `git *` матчит и голый `git` (rewrite `( .*)?`); case-insensitive
  только на win32 (util/wildcard.ts:11-13).
- `read` инспектирует файл ДО assert'а permission `read` (read.ts:71-79) — probing типа
  файла случается до одобрения (external_directory при этом ассертится раньше).
- На последнем разрешённом шаге агента materialization пропускается целиком: инструментов
  в запросе нет, поздний tool-call фейлится «Tools are disabled after the maximum agent
  steps» (llm.ts:202-203,244-246).
