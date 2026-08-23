# 配置 xAI / Grok

[Русский](setup-grok.md) | [English](setup-grok.en.md) | 中文

本教程将 DeepSeek Harness 接到 xAI，用于父模型推理（`grok-build-0.1`），并可选用主机上的 `grok` CLI 作为 ACP 子 agent。覆盖层约定见 [examples/headless-agent/README.zh.md](../examples/headless-agent/README.zh.md)。

## 克隆本仓库

本树发布为 [cuthbertnogood/deepseek-harness-grok](https://github.com/cuthbertnogood/deepseek-harness-grok)（`main`），包含下方的 Grok 覆盖层与配置模板。密钥留在本机：不要提交 `.env` 或 `$DSH_HOME/.credentials.yaml`。

```sh
git clone https://github.com/cuthbertnogood/deepseek-harness-grok.git
cd deepseek-harness-grok
cp .env.example .env
# Edit .env: set DEEPSEEK_API_KEY and/or XAI_API_KEY
pnpm install
pnpm run build
```

可选默认模型（需已存在 `$DSH_HOME`，通常为 `~/.dsh`）：

```sh
cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
```

对 `api.x.ai` 上的父模型做冒烟测试（不是本机 localhost 上的 Grok 服务）：

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

完整认证选项与 ACP 子 agent 路径见下文。

## 前置条件

- 满足仓库 `engines` 要求的 Node.js，以及 `pnpm`
- 已克隆本仓库，并完成 `pnpm install` 与 `pnpm run build`
- 按量计费 API：需要 xAI API key；SuperGrok / X Premium+：需要可完成 OAuth 的账号
- ACP 子 agent 路径：`PATH` 上需有 `grok` 可执行文件

## 认证

| 方式 | 适用场景 |
| --- | --- |
| SuperGrok OAuth | `product-llm-grok-build` 的首选：Web UI → Models → 登录；grant 存于 `$DSH_HOME/.credentials.yaml` 的 `llm-pi-ai/xai` |
| `XAI_API_KEY` | 将按量计费密钥放在 git 忽略的根目录 `.env`（或进程环境）；`product-subagent-grok` 也需要 |
| `grok login` | 仅用于 ACP 子进程的主机 CLI 认证；不能替代 harness 凭据 |

不要提交 `.env`、`$DSH_HOME/.credentials.yaml` 或真实 API key。仅把 [`.env.example`](../.env.example) 与 [`config/dsh-settings.grok.example.yaml`](../config/dsh-settings.grok.example.yaml) 当作模板。

## 步骤

1. 复制环境变量模板并填写要用的密钥：

```sh
cp .env.example .env
```

2. 可选：在机器本地设置中把默认模型设为 `grok-build-0.1`（需已存在 `$DSH_HOME`）：

```sh
cp config/dsh-settings.grok.example.yaml ~/.dsh/settings.yaml
```

3. 可选 OAuth：启动 Web UI，在 Models 页用 SuperGrok 登录：

```sh
pnpm dsh web
```

4. 冒烟测试 LLM 覆盖层（父循环走 `api.x.ai`，不是本机 localhost 上的 Grok 服务）：

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

5. 可选：将 Grok Build 作为 ACP 子 agent 运行（需要 `PATH` 上的 `grok`、`XAI_API_KEY`，以及父模型密钥如 `DEEPSEEK_API_KEY`）：

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-subagent-grok.cordis.yml \
  "Use subagent_grok to summarize this repo's README in one sentence."
```

若同时需要 xAI 父模型与 `grok` CLI 子进程，可在同一条命令中传入两个 `--patch` 覆盖层。

## 本仓库包含的内容

- 覆盖层：[`product-llm-grok-build.cordis.yml`](../examples/headless-agent/product-llm-grok-build.cordis.yml)、[`product-subagent-grok.cordis.yml`](../examples/headless-agent/product-subagent-grok.cordis.yml)
- 模板：[`.env.example`](../.env.example)、[`config/dsh-settings.grok.example.yaml`](../config/dsh-settings.grok.example.yaml)
- 开发者检出中的 remote 仍可能指向 `origin`（上游）与 `fork`；本 Grok 树的已发布 GitHub 仓库为 `cuthbertnogood/deepseek-harness-grok`
