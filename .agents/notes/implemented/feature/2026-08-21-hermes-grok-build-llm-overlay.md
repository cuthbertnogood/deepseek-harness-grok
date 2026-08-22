# Agent Note: Hermes grok-build-0.1 as harness LLM default

Status: implemented

English | [中文](2026-08-21-hermes-grok-build-llm-overlay.zh.md)

## Problem

Operators who run Hermes with `model.default: grok-build-0.1` and `provider: xai-oauth` want the same parent-model choice in DeepSeek Harness. That Hermes setup talks to `https://api.x.ai/v1`; it is not a localhost Grok Build HTTP server. Separately, Hermes can also shell out to the host `grok` CLI. Conflating those two with "local Grok Build on localhost" leads people toward an OpenAI-compatible proxy or a `baseURL` pointed at `127.0.0.1`, which either nests agent loops or replaces the harness loop with inference-only traffic.

## Decision

Ship a headless `dsh --patch` overlay [`examples/headless-agent/product-llm-grok-build.cordis.yml`](../../../../examples/headless-agent/product-llm-grok-build.cordis.yml) that (1) sets `agent-default-model` to `provider: xai` / `model: grok-build-0.1` and (2) activates the dormant `@deepseek-ai/dsh-llm-pi-ai` catalog route with an empty `providers.xai` profile — no `apiKeyEnv`, so pi-ai keeps native SuperGrok OAuth plus ambient `XAI_API_KEY` discovery, matching Hermes' `xai-oauth`-first posture. The parent loop stays the harness agent loop; xAI supplies only inference.

Keep the peer coding-agent path on ACP: [`product-subagent-grok.cordis.yml`](../../../../examples/headless-agent/product-subagent-grok.cordis.yml) and [Grok Build via ACP subagent](2026-08-21-grok-build-via-acp-subagent.md). Do not import `~/.hermes/auth.json` into the harness credential store as a product feature; operators sign in through the Web Models SuperGrok flow (or an equivalent `llm-pi-ai/xai` grant) and may still export a pay-as-you-go `XAI_API_KEY`.

## Alternatives considered

**Treat Hermes' setup as a localhost Grok Build server (`grok agent serve` or a custom OpenAI proxy).** Rejected: Hermes' brain is cloud `api.x.ai` with OAuth; the local `grok` binary is a separate CLI skill. A localhost proxy around the CLI nests two agent loops ([ACP note](2026-08-21-grok-build-via-acp-subagent.md)).

**Replace the headless DeepSeek adapter entry instead of activating pi-ai's `xai` route.** Rejected: `dsh-llm-deepseek` and `dsh-llm-pi-ai` already coexist in the base bundle on different routes; changing only the default selection and the pi-ai profile is the smaller composition change.

**Shared token store with Hermes / `~/.grok/auth.json`.** Rejected: harness credentials stay in `$DSH_HOME` and the process environment; importing another product's auth files is out of scope for this overlay.

## Consequences

- `pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml "…"` runs the harness loop on `grok-build-0.1` when an xAI OAuth grant or ambient `XAI_API_KEY` resolves.
- Operators can mount the LLM overlay and the ACP subagent overlay together when they want Hermes-style brain plus CLI delegation.
- Headless README documents both overlays as distinct seams so "local Grok" is not read as a localhost `baseURL`.
