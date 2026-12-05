# Настройка xAI / Grok

Русский | [English](setup-grok.en.md) | [中文](setup-grok.zh.md)

> Обновлено 2026-12-06 — пакет интеграции Grok для этого дерева: parent-модель на `api.x.ai`, опционально ACP-субагент через CLI `grok`.

Эта инструкция подключает DeepSeek Harness к xAI для родительской модели (`grok-build-0.1`) и, опционально, к CLI `grok` на хосте как ACP-субагенту. Контракты оверлеев: [examples/headless-agent/README.md](../examples/headless-agent/README.md).

## Клонирование репозитория

Дерево опубликовано как [cuthbertnogood/deepseek-harness-grok](https://github.com/cuthbertnogood/deepseek-harness-grok) (`main`). В нём есть Grok-оверлеи и шаблоны ниже. Секреты храните локально: не коммитьте `.env` и `$DSH_HOME/.credentials.yaml`.

```sh
git clone https://github.com/cuthbertnogood/deepseek-harness-grok.git
cd deepseek-harness-grok
cp .env.example .env
# Отредактируйте .env: DEEPSEEK_API_KEY и/или XAI_API_KEY
pnpm install
pnpm run build
```

Опциональная модель по умолчанию (после появления `$DSH_HOME`, обычно `~/.dsh`):

```sh
cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
```

Smoke родительской модели на `api.x.ai` (не localhost Grok):

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

Дальше — варианты аутентификации и ACP-субагент.

## Требования

- Node.js по полю `engines` репозитория и `pnpm`
- Клон репозитория с `pnpm install` и `pnpm run build`
- Для pay-as-you-go: ключ xAI API; для SuperGrok / X Premium+: аккаунт с OAuth
- Для ACP-субагента: бинарь `grok` в `PATH`

## Аутентификация

| Способ | Когда использовать |
| --- | --- |
| SuperGrok OAuth | Предпочтительно для `product-llm-grok-build`: Web UI → Models → Sign in; grant в `$DSH_HOME/.credentials.yaml` под `llm-pi-ai/xai` |
| `XAI_API_KEY` | Pay-as-you-go ключ в gitignored корневом `.env` (или в окружении); также нужен для `product-subagent-grok` |
| `grok login` | Только CLI-auth для ACP-потомка; не заменяет credentials harness |

Не коммитьте `.env`, `$DSH_HOME/.credentials.yaml` и реальные ключи. Шаблоны: [`.env.example`](../.env.example) и [`config/dsh-settings.grok.example.yaml`](../config/dsh-settings.grok.example.yaml).

## Шаги

1. Скопируйте шаблон окружения и заполните нужные ключи:

```sh
cp .env.example .env
```

2. Опционально: сделайте `grok-build-0.1` моделью по умолчанию в локальных настройках (после появления `$DSH_HOME`):

```sh
cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
```

3. Опциональный OAuth: Web UI → Models → вход через SuperGrok:

```sh
pnpm dsh web
```

4. Smoke LLM-оверлея (родительский цикл на `api.x.ai`, не localhost):

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

5. Опционально: Grok Build как ACP-субагент (`grok` в `PATH`, `XAI_API_KEY`, ключ родителя вроде `DEEPSEEK_API_KEY`):

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-subagent-grok.cordis.yml \
  "Use subagent_grok to summarize this repo's README in one sentence."
```

Оба `--patch` можно передать в одной команде, если нужны и xAI-родитель, и CLI-потомок `grok`.

## Что входит в репозиторий

- Оверлеи: [`product-llm-grok-build.cordis.yml`](../examples/headless-agent/product-llm-grok-build.cordis.yml), [`product-subagent-grok.cordis.yml`](../examples/headless-agent/product-subagent-grok.cordis.yml)
- Шаблоны: [`.env.example`](../.env.example), [`config/dsh-settings.grok.example.yaml`](../config/dsh-settings.grok.example.yaml)
- В локальном checkout remotes могут указывать на `origin` (upstream) и `fork`; опубликованный GitHub-репозиторий этого Grok-дерева — `cuthbertnogood/deepseek-harness-grok`
