# Каталог, роуты, провайдеры (LLM ACL)

TL;DR: V2 говорит с провайдерами через **собственный** LLM-клиент (`@opencode-ai/llm`),
не через ai-sdk: канонический Request/Message/Event-словарь + роут =
Protocol × Endpoint × Auth × Framing. Каталог — location-scoped registry, пересобираемый
транзформами. Легаси ai-sdk-путь жив рядом (V1). Знай, в каком ты.

## Каталог (core)

`Catalog.Service` — location-scoped, паттерн «rebuild-from-transforms»: draft/finalize
через `State.create`, плагины (models.dev ingestion, config, per-provider, variant
generator) реплеят транзформы над свежим драфтом ([catalog.ts:301](../packages/core/src/catalog.ts)).
Finalize энфорсит policy `provider.use` и публикует `catalog.updated`.

Разделение метаданных (в точности по CONTEXT.md):
- **Generation Controls** (нейтральный сэмплинг) → `GenerationOptions` в llm-пакете;
- **Model Request Options** (протокол-семантика) → catalog `request.headers/body` +
  per-request providerOptions;
- **compatibility wire fields** → `http.body` overlay, транспортный denylist запрещает
  ему трогать protocol-owned поля генерации.

## llm-пакет (ACL)

Канонический `LLMRequest` / `Message` / `ContentPart`; стрим — 16 вариантов `LLMEvent`
с аддитивным Usage-контрактом. Протокол-адаптеры: anthropic-messages,
openai-chat/responses, gemini, bedrock-converse — каждый владеет сборкой body и своей
стриминговой state machine. Роут собирается композицией Protocol × Endpoint × Auth ×
Framing/Transport; дефолты мержатся route < model < request. Ошибки — теговая retryable
таксономия; HTTP — глобальный `RequestExecutor` с retry-after и редакцией секретов.

Мост из каталога: `SessionRunnerModel` (location) резолвит модель сессии, применяет
вариант (immer-оверлей headers/body; неизвестный вариант — `VariantUnavailableError`)
и транслирует **имя aisdk-пакета как дискриминатор протокола** — в V2-пути это не
npm-импорт, а селектор одного из трёх llm-роутов
([session/runner/model.ts](../packages/core/src/session/runner/model.ts)).

## Креды

- `Credential` — глобальный SQLite-репозиторий; **одна кредушка на integration** —
  транзакционный delete-then-insert (credential.ts:101-119).
- `Integration` — location-scoped state machine OAuth-попыток (device-code, PKCE),
  авто-refresh за 5 минут до истечения.
- models.dev — глобальный ingestion: flock-нутый файловый кэш TTL 5 минут, часовой
  refresh, `models-dev.refreshed` перезапускает reload каталога.

## Легаси-путь (V1)

`AISDK.Service` (location) — hook-registry, динамически импортирующий `@ai-sdk/*`,
плюс vendored-форк openai-compatible под GitHub Copilot. Патчит квирки на fetch-слое:
вырезает item ids для OpenAI-family при store!==true, оборачивает SSE в chunk-timeout
watchdog (aisdk.ts:26-119). **V1 SessionPrompt ходит здесь**; V2 — через llm-пакет.

## Что кусается

- CONTEXT.md:136 говорит «runner маппит Model Request Options в provider-option
  namespace» — код кладёт `model.request.body` в `http.body` overlay роута. Расхождение
  доки и кода (по духу верно, по букве нет).
- models.dev ingestion **сбрасывает `variants=[]` при каждом reload** (plugin/models-dev.ts:105);
  «experimental modes» становятся синтетическими моделями `${id}-${mode}`, а не вариантами.
- Кэш промптов включён по умолчанию (`cache: undefined` → auto), но политика применяется
  только к anthropic-messages / bedrock-converse (cache-policy.ts:28-42). Остальным — no-op.
- `Catalog.model.small`: хардкод-исключения — azure возвращает ничего, opencode
  шорткатит в gpt-5-nano (catalog.ts:239-247), с TODO.
- Literal apiKey в `provider.request.body` считается заменой connection (catalog.ts:73),
  а раннер потом выдирает его из body и превращает в bearer (runner/model.ts:83-94) —
  магия в две руки, легко сломать одну из.
- Native Continuation Metadata (reasoning-подписи и т.п.) реплеятся только при точном
  совпадении provider+model на безошибочном сообщении; при смене модели непустой
  reasoning понижается до обычного текста (to-llm-message.ts:70-95).
