# Agent Note: Grok Build via ACP subagent

Status: implemented

English | [中文](2026-08-21-grok-build-via-acp-subagent.zh.md)

## Problem

Operators want the harness to call a local Grok Build coding agent. Grok Build already exposes Agent Client Protocol over stdio (`grok agent stdio`) and optionally over a WebSocket listener (`grok agent serve`). The harness already has an ACP client in `@deepseek-ai/dsh-subagent-acp`, but that client skipped `authenticate`, so any child that advertises `authMethods` (including Grok Build) refused `session/new`.

Two tempting mis-integrations remain: treat Grok as an OpenAI-compatible LLM `baseURL`, or wrap `grok -p` in a chat-completions proxy. Both either nest two agent loops or replace the harness agent loop with inference-only traffic and lose Grok's tools, permissions, and session semantics.

## Decision

Connect to Grok Build only through `@deepseek-ai/dsh-subagent-acp` spawning `grok --no-auto-update agent --always-approve stdio`. Do not add a `dsh-subagent-grok` package: Grok speaks ACP, unlike Codex and Claude Code which need product-specific wires.

After `initialize`, when `authMethods` is non-empty, call `authenticate` with `_meta.headless: true` before `session/new`. Empty or omitted `authMethods` still skips authentication so the harness ACP automation server and keyless mocks stay compatible. Method selection: configured `authMethod`; else `xai.api_key` when advertised and `XAI_API_KEY` is present in the explicit child `env`; else the sole advertised method; otherwise fail the start loudly. Credentials reach the child only through that explicit `env` overlay after the subprocess credential scrub.

Document the composition in the package README and ship [`examples/headless-agent/product-subagent-grok.cordis.yml`](../../../../examples/headless-agent/product-subagent-grok.cordis.yml) as a `dsh --patch` overlay. Do not pin `xai-org/grok-build` in the workspace; the host must supply `grok` on `PATH`. Do not implement a WebSocket client for `grok agent serve` in this change — stdio matches the provider's fresh-process-per-run model.

## Alternatives considered

**Custom LLM provider / `baseURL` pointing at a localhost proxy around Grok.** Rejected: that is the model seam, not a peer coding agent. Catalog route `xai` in `dsh-llm-pi-ai` remains the path for Grok *models* inside the harness loop; the shipped headless overlay is [`product-llm-grok-build.cordis.yml`](../../../../examples/headless-agent/product-llm-grok-build.cordis.yml) ([Hermes grok-build-0.1 LLM overlay](2026-08-21-hermes-grok-build-llm-overlay.md)).

**OpenAI-compatible reverse proxy over `grok -p`.** Rejected: doubles agent loops and cannot express ACP session, permission, or tool semantics the parent expects from a subagent.

**Dedicated `dsh-subagent-grok` package (Codex/Claude pattern).** Rejected: those packages exist because Codex and Claude speak non-ACP product protocols. Grok already speaks ACP.

**WebSocket client to `grok agent serve`.** Deferred: useful for a long-lived multi-client listener, not required for harness one-shot delegation.

## Consequences

- Grok Build is available as a named subagent when the overlay (or equivalent) is mounted and `grok` plus credentials are present.
- ACP children that advertise auth methods now require a resolvable authenticate step; misconfigured multi-method children fail at start instead of hanging on `session/new`.
- Keyless package tests cover required vs skipped authenticate through the scripted mock; live `grok` e2e remains operator-optional and is not a CI gate.
