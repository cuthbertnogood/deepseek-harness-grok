# Set up xAI / Grok

[Русский](setup-grok.md) | English | [中文](setup-grok.zh.md)

> Updated 2026-12-06 — still the Grok integration pack for this tree: parent model on `api.x.ai`, optional host `grok` ACP subagent.

This tutorial wires DeepSeek Harness to xAI for parent-model inference (`grok-build-0.1`) and, optionally, the host `grok` CLI as an ACP subagent. Overlay contracts live in [examples/headless-agent/README.md](../examples/headless-agent/README.md).

## Clone this repository

This tree is published as [cuthbertnogood/deepseek-harness-grok](https://github.com/cuthbertnogood/deepseek-harness-grok) (`main`). It includes the Grok overlays and setup templates below. Secrets stay on the machine: do not commit `.env` or `$DSH_HOME/.credentials.yaml`.

```sh
git clone https://github.com/cuthbertnogood/deepseek-harness-grok.git
cd deepseek-harness-grok
cp .env.example .env
# Edit .env: set DEEPSEEK_API_KEY and/or XAI_API_KEY
pnpm install
pnpm run build
```

Optional default model (after `$DSH_HOME` exists, usually `~/.dsh`):

```sh
cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
```

Smoke the parent model on `api.x.ai` (not a localhost Grok server):

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

Full auth options and the ACP subagent path follow below.

## Prerequisites

- Node.js as required by the repository engines field, and `pnpm`
- A clone of this repository with `pnpm install` and `pnpm run build`
- For pay-as-you-go API use: an xAI API key; for SuperGrok / X Premium+: an account that can complete OAuth
- For the ACP subagent path: the `grok` binary on `PATH`

## Authentication

| Method | When to use |
| --- | --- |
| SuperGrok OAuth | Preferred for `product-llm-grok-build`: Web UI → Models → Sign in; grant stored under `llm-pi-ai/xai` in `$DSH_HOME/.credentials.yaml` |
| `XAI_API_KEY` | Pay-as-you-go key in the gitignored root `.env` (or the process environment); also required for `product-subagent-grok` |
| `grok login` | Host CLI auth for the ACP child only; does not replace harness credentials |

Do not commit `.env`, `$DSH_HOME/.credentials.yaml`, or real API keys. Use [`.env.example`](../.env.example) and [`config/dsh-settings.grok.example.yaml`](../config/dsh-settings.grok.example.yaml) as templates only.

## Steps

1. Copy the env template and fill in keys you intend to use:

```sh
cp .env.example .env
```

2. Optional: make `grok-build-0.1` the default model in machine-local settings (after `$DSH_HOME` exists):

```sh
cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
```

3. Optional OAuth: start the Web UI and sign in with SuperGrok on the Models page:

```sh
pnpm dsh web
```

4. Smoke the LLM overlay (parent loop on `api.x.ai`, not a localhost Grok server):

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

5. Optional: run Grok Build as an ACP subagent (needs `grok` on `PATH`, `XAI_API_KEY`, and a parent-model key such as `DEEPSEEK_API_KEY`):

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-subagent-grok.cordis.yml \
  "Use subagent_grok to summarize this repo's README in one sentence."
```

You may pass both `--patch` overlays in one command when you want the xAI parent model and the `grok` CLI child together.

## What this repository ships

- Overlays: [`product-llm-grok-build.cordis.yml`](../examples/headless-agent/product-llm-grok-build.cordis.yml), [`product-subagent-grok.cordis.yml`](../examples/headless-agent/product-subagent-grok.cordis.yml)
- Templates: [`.env.example`](../.env.example), [`config/dsh-settings.grok.example.yaml`](../config/dsh-settings.grok.example.yaml)
- Local remotes in a developer checkout may still point at `origin` (upstream) and `fork`; the published GitHub repo for this Grok tree is `cuthbertnogood/deepseek-harness-grok`
