# DeepSeek Harness

[Русский](README.md) | English | [中文](README.zh.md)

DeepSeek Harness (`dsh`) is an open-source agent harness developed by [DeepSeek AI](https://deepseek.com).

It uses an architecture where **everything is a plugin**, and is powered by [Cordis](https://github.com/cordiverse/cordis), whose design is described in [_A Programming Paradigm for Spatiotemporal Composability_](https://github.com/cordiverse/paper).

## Developer preview

DeepSeek Harness is currently in _developer preview_ and is iterating rapidly. **THERE WILL BE COMPATIBILITY-BREAKING CHANGES.**

## This repository: xAI / Grok integration pack

This public tree ([cuthbertnogood/deepseek-harness-grok](https://github.com/cuthbertnogood/deepseek-harness-grok)) is **DeepSeek Harness plus an xAI / Grok overlay layer** — not a rebrand of upstream. For stock DeepSeek Harness without Grok packaging, use [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness). See [GROK_OVERLAY.md](GROK_OVERLAY.md) for what is upstream (~99% of files) vs the small Grok pack.

### What this tree adds for Grok

| Piece | Purpose |
| --- | --- |
| [`docs/setup-grok.en.md`](docs/setup-grok.en.md) | Auth walkthrough (`XAI_API_KEY`, SuperGrok OAuth, `grok` CLI ACP) |
| [`examples/headless-agent/product-llm-grok-build.cordis.yml`](examples/headless-agent/product-llm-grok-build.cordis.yml) | Parent LLM overlay on `api.x.ai` / Grok Build |
| [`examples/headless-agent/product-subagent-grok.cordis.yml`](examples/headless-agent/product-subagent-grok.cordis.yml) | Host `grok` CLI as ACP subagent |
| [`config/dsh-settings.grok.example.yaml`](config/dsh-settings.grok.example.yaml) | Example default model settings |
| [`.env.example`](.env.example) | Template for `XAI_API_KEY` / `DEEPSEEK_API_KEY` |

```sh
git clone https://github.com/cuthbertnogood/deepseek-harness-grok.git
cd deepseek-harness-grok
cp .env.example .env
# Set DEEPSEEK_API_KEY and/or XAI_API_KEY in .env — do not commit real keys
pnpm install
pnpm run build
# Optional: cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

`.env` and `$DSH_HOME/.credentials.yaml` stay local and are not published.

## Run

### Run from `npm`

Install `Node.js`, then run:

```sh
npx @deepseek-ai/dsh web
```

The command starts the Web UI at `http://127.0.0.1:3080` by default and opens it in the default browser for a local launch. An SSH launch only prints the host URL because the SSH client or editor owns the local forwarded address. Pass `--no-open` to run the server without opening a browser. See [Web UI guide](docs/user/guide/index.md).

### Run from source

To run from a repository checkout:

```sh
git clone https://github.com/cuthbertnogood/deepseek-harness-grok.git
cd deepseek-harness-grok
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` prepares the repository artifacts. `pnpm dsh web` uses those built artifacts without rebuilding. For upstream DeepSeek Harness without the Grok publish layout, clone [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) instead.

## Community and support

- Feel free to submit feedback or bug reports through [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Add the [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic to your plugin repository for discoverability.
- Join <a href="https://discord.gg/Ycq5dCaS4">DeepSeek Harness Discord community</a>.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Development

Start with the [development guide](docs/development.md) and [architecture documentation](docs/architecture.md).

For agents, follow [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)

Third-party dependencies and their licenses are disclosed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
