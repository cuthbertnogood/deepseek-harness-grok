# Agent Note: 将 Hermes 的 grok-build-0.1 用作 harness LLM 默认

Status: implemented

[English](2026-08-21-hermes-grok-build-llm-overlay.md) | 中文

## Problem

在 Hermes 中以 `model.default: grok-build-0.1` 与 `provider: xai-oauth` 运行的运维，希望在 DeepSeek Harness 中得到相同的父模型选择。该 Hermes 配置访问的是 `https://api.x.ai/v1`，并不是本机 localhost 上的 Grok Build HTTP 服务器。另外，Hermes 也可以通过 shell 调用主机上的 `grok` CLI。把这两者与「本机 localhost 上的本地 Grok Build」混为一谈，会把人引向 OpenAI 兼容代理或指向 `127.0.0.1` 的 `baseURL`，结果要么嵌套两套 agent 循环，要么把 harness 循环换成仅推理流量。

## Decision

提供 headless 的 `dsh --patch` 叠加层 [`examples/headless-agent/product-llm-grok-build.cordis.yml`](../../../../examples/headless-agent/product-llm-grok-build.cordis.yml)：（1）将 `agent-default-model` 设为 `provider: xai`／`model: grok-build-0.1`；（2）以空的 `providers.xai` profile 激活休眠的 `@deepseek-ai/dsh-llm-pi-ai` 目录路由——不设 `apiKeyEnv`，因此 pi-ai 保留原生 SuperGrok OAuth 与 ambient `XAI_API_KEY` 发现，与 Hermes 的 `xai-oauth` 优先姿态一致。父循环仍是 harness 的 agent 循环；xAI 只提供推理。

对等编码 agent 路径继续走 ACP：[`product-subagent-grok.cordis.yml`](../../../../examples/headless-agent/product-subagent-grok.cordis.yml) 与[通过 ACP subagent 接入 Grok Build](2026-08-21-grok-build-via-acp-subagent.zh.md)。不把导入 `~/.hermes/auth.json` 做成产品功能；运维通过 Web Models 的 SuperGrok 流程（或等价的 `llm-pi-ai/xai` grant）登录，仍可导出按量计费的 `XAI_API_KEY`。

## Alternatives considered

**把 Hermes 的配置当成 localhost Grok Build 服务器（`grok agent serve` 或自定义 OpenAI 代理）。** 否决：Hermes 的大脑是带 OAuth 的云端 `api.x.ai`；本地 `grok` 二进制是另一套 CLI skill。围绕 CLI 的本机代理会嵌套两套 agent 循环（见 [ACP 笔记](2026-08-21-grok-build-via-acp-subagent.zh.md)）。

**用替换 headless DeepSeek 适配器条目代替激活 pi-ai 的 `xai` 路由。** 否决：`dsh-llm-deepseek` 与 `dsh-llm-pi-ai` 已在 base 组合包中以不同路由并存；只改默认选择与 pi-ai profile 是更小的组合变更。

**与 Hermes／`~/.grok/auth.json` 共享令牌存储。** 否决：harness 凭据留在 `$DSH_HOME` 与进程环境中；导入其他产品的认证文件超出本叠加层范围。

## Consequences

- 在 xAI OAuth grant 或 ambient `XAI_API_KEY` 可解析时，`pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml "…"` 会在 `grok-build-0.1` 上运行 harness 循环。
- 运维可同时挂载 LLM 叠加层与 ACP subagent 叠加层，以同时得到 Hermes 式大脑与 CLI 委派。
- Headless README 将两个叠加层记为不同 seam，避免把「本地 Grok」读成本机 `baseURL`。
