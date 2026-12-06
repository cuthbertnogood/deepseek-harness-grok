# DeepSeek Harness

Русский | [English](README.en.md) | [中文](README.zh.md)

DeepSeek Harness (`dsh`) — открытый agent harness от [DeepSeek AI](https://deepseek.com).

Архитектура: **всё является плагином**. Движок — [Cordis](https://github.com/cordiverse/cordis); идея описана в [_A Programming Paradigm for Spatiotemporal Composability_](https://github.com/cordiverse/paper).

## Developer preview

DeepSeek Harness сейчас в режиме _developer preview_ и быстро меняется. **БУДУТ НЕСОВМЕСТИМЫЕ ИЗМЕНЕНИЯ.**

## Этот репозиторий: пакет интеграции xAI / Grok

Публичное дерево ([cuthbertnogood/deepseek-harness-grok](https://github.com/cuthbertnogood/deepseek-harness-grok)) — **DeepSeek Harness плюс слой оверлеев xAI / Grok**, а не ребренд upstream. Без Grok-упаковки берите [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness). Что upstream, а что Grok-слой: [GROK_OVERLAY.md](GROK_OVERLAY.md).

### Что добавлено для Grok

| Часть | Зачем |
| --- | --- |
| [`docs/setup-grok.md`](docs/setup-grok.md) | Auth (`XAI_API_KEY`, SuperGrok OAuth, ACP через CLI `grok`) |
| [`examples/headless-agent/product-llm-grok-build.cordis.yml`](examples/headless-agent/product-llm-grok-build.cordis.yml) | Parent LLM на `api.x.ai` / Grok Build |
| [`examples/headless-agent/product-subagent-grok.cordis.yml`](examples/headless-agent/product-subagent-grok.cordis.yml) | Хост-CLI `grok` как ACP-субагент |
| [`config/dsh-settings.grok.example.yaml`](config/dsh-settings.grok.example.yaml) | Пример настроек модели по умолчанию |
| [`.env.example`](.env.example) | Шаблон `XAI_API_KEY` / `DEEPSEEK_API_KEY` |

```sh
git clone https://github.com/cuthbertnogood/deepseek-harness-grok.git
cd deepseek-harness-grok
cp .env.example .env
# Заполните DEEPSEEK_API_KEY и/или XAI_API_KEY в .env — не коммитьте реальные ключи
pnpm install
pnpm run build
# Опционально: cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

`.env` и `$DSH_HOME/.credentials.yaml` остаются локально и в репозиторий не публикуются.

## Запуск

### Через `npm`

Установите `Node.js`, затем:

```sh
npx @deepseek-ai/dsh web
```

По умолчанию поднимается Web UI на `http://127.0.0.1:3080`; при локальном запуске открывается браузер. При SSH печатается только URL хоста — локальный forwarded-адрес принадлежит SSH-клиенту или редактору. `--no-open` запускает сервер без браузера. См. [руководство Web UI](docs/user/guide/index.md).

### Из исходников

```sh
git clone https://github.com/cuthbertnogood/deepseek-harness-grok.git
cd deepseek-harness-grok
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` готовит артефакты. `pnpm dsh web` использует их без пересборки. Upstream без Grok-раскладки: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness).

## Сообщество и поддержка

- Обратная связь и баги: [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Для плагинов добавьте топик [`dsh-plugin`](https://github.com/topics/dsh-plugin).
- <a href="https://discord.gg/Ycq5dCaS4">Discord DeepSeek Harness</a>.

## Участие

См. [CONTRIBUTING.md](CONTRIBUTING.md).

## Разработка

Начните с [руководства по разработке](docs/development.md) и [архитектуры](docs/architecture.md).

Для агентов: [AGENTS.md](AGENTS.md).

## Лицензия

[MIT](LICENSE)

Сторонние зависимости и лицензии: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
