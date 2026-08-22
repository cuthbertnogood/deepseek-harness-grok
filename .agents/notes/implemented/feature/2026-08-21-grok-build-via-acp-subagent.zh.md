# Agent Note: 通过 ACP subagent 接入 Grok Build

Status: implemented

[English](2026-08-21-grok-build-via-acp-subagent.md) | 中文

## Problem

运维希望 harness 调用本机上的 Grok Build 编码 agent。Grok Build 已通过 Agent Client Protocol 提供 stdio 接口（`grok agent stdio`），也可选择 WebSocket 监听（`grok agent serve`）。Harness 已有 `@deepseek-ai/dsh-subagent-acp` 中的 ACP 客户端，但该客户端跳过了 `authenticate`，因此任何声明 `authMethods` 的子 agent（包括 Grok Build）都会拒绝 `session/new`。

还有两种容易误用的接法：把 Grok 当成 OpenAI 兼容的 LLM `baseURL`，或用 chat-completions 代理包装 `grok -p`。二者要么嵌套两套 agent 循环，要么把 harness 的 agent 循环换成仅推理流量，并丢掉 Grok 的工具、权限与会话语义。

## Decision

只通过 `@deepseek-ai/dsh-subagent-acp` spawn `grok --no-auto-update agent --always-approve stdio` 接入 Grok Build。不新增 `dsh-subagent-grok` 包：Grok 说的是 ACP，而 Codex 与 Claude Code 需要各自的产品协议。

在 `initialize` 之后，若 `authMethods` 非空，则在 `session/new` 之前调用带 `_meta.headless: true` 的 `authenticate`。空列表或省略仍跳过认证，以兼容 harness 的 ACP 自动化服务器与无密钥 mock。方法选择顺序：已配置的 `authMethod`；否则在该方法已声明且显式子进程 `env` 含有 `XAI_API_KEY` 时使用 `xai.api_key`；否则使用唯一声明的方法；否则在启动时明确失败。凭据只通过 subprocess 凭据清理之后的显式 `env` 叠加层进入子进程。

在包 README 中记录该组合，并提供 `dsh --patch` 叠加层 [`examples/headless-agent/product-subagent-grok.cordis.yml`](../../../../examples/headless-agent/product-subagent-grok.cordis.yml)。不在工作区固定 `xai-org/grok-build`；主机须在 `PATH` 上提供 `grok`。本次不实现面向 `grok agent serve` 的 WebSocket 客户端——stdio 与本提供方「每次运行新进程」的模型一致。

## Alternatives considered

**自定义 LLM 提供方 / 指向包装 Grok 的本机代理的 `baseURL`。** 否决：那是模型 seam，不是对等编码 agent。`dsh-llm-pi-ai` 中的目录路由 `xai` 仍是在 harness 循环内使用 Grok *模型* 的路径；已发布的 headless 叠加层是 [`product-llm-grok-build.cordis.yml`](../../../../examples/headless-agent/product-llm-grok-build.cordis.yml)（[Hermes grok-build-0.1 LLM 叠加层](2026-08-21-hermes-grok-build-llm-overlay.zh.md)）。

**用 OpenAI 兼容反向代理包装 `grok -p`。** 否决：会加倍 agent 循环，且无法表达父级 subagent 所期望的 ACP 会话、权限与工具语义。

**专用 `dsh-subagent-grok` 包（Codex/Claude 模式）。** 否决：那些包存在是因为 Codex 与 Claude 使用非 ACP 的产品协议。Grok 已经说 ACP。

**面向 `grok agent serve` 的 WebSocket 客户端。** 延后：适合长驻多客户端监听，对 harness 的一次性委派并非必需。

## Consequences

- 在挂载叠加层（或等价配置）且本机具备 `grok` 与凭据时，Grok Build 可作为命名 subagent 使用。
- 声明认证方法的 ACP 子 agent 现在必须经过可解析的 authenticate 步骤；配置错误的多方法子 agent 会在启动时失败，而不是卡在 `session/new`。
- 无密钥包测试通过脚本化 mock 覆盖必需与跳过的 authenticate；真实 `grok` e2e 仍由操作者按需运行，不作为 CI 门槛。
