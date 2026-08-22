# headless-agent

[English](README.md) | 中文

本目录负责 headless coding agent（智能体）的回放和真实模型测试组装：DeepSeek V4 + 本地 bash 与文件系统工具 + subagent 委托 + 工作流与全新 agent Ralph 迭代 + `todo_write` + JSONL 持久化。本目录显式挂载共享 agent 主干、一个根 agent、持久化和检查点策略；它不是第二个产品入口。

## 运行

```sh
# repo root .env (gitignored) or exported env:
#   DEEPSEEK_API_KEY=sk-…
#   DEEPSEEK_BASE_URL=https://…   # optional; defaults to the public API
pnpm dsh --profile headless "fix the failing test in this workspace"
```

产品命令是 [`dsh --profile headless`](../../apps/cli/README.zh.md)：它接受一项非空任务，创建并持久化新会话，打印最终 assistant 文本，然后退出。

快照套件通过 [`tests/fixtures/headless-driver.ts`](tests/fixtures/headless-driver.ts) 运行本目录的配置。这个未导出且仅供测试使用的进程会在结果记录之前，以 JSONL 发出规范会话事件。该事件流属于测试基础设施，不是受支持的 CLI（命令行界面）输出格式。子会话只通过父会话的工具事件和结果对外显示。

## E2B POC overlay

[`e2b.cordis.yml`](e2b.cordis.yml) 使用一个共享 E2B 沙箱替换本地文件系统与子进程提供方，同时保留 `dsh-bash-local` 和相同的面向模型工具。请在 git 忽略的根目录 `.env` 中，将 `E2B_API_KEY` 与 `DEEPSEEK_API_KEY` 放在一起，然后运行凭据门控的实机组合测试；它在同一个沙箱中驱动 FS、Bash、PTY 和 LSP，并证明沙箱最终被删除：

```sh
pnpm exec vitest run --config vitest.e2e.config.ts packages/e2b/e2b/tests/composition.e2e.ts
```

该 overlay 会在沙箱中创建相同的绝对 cwd，但不会上传或挂载宿主工作区。文件与 Bash 变更只存在于 E2B；Cordis、模型调用、agent／会话状态、会话日志、skill（技能）和 SDK 缓冲仍在宿主上。该组合会在超时和资源释放时终止其沙箱。它是提供方组合 POC，而不是完整 harness 迁移或工作区同步功能。

## Grok overlays

Grok 这个名字对应两种不同产品；请使用匹配的 overlay。

### 父模型 `grok-build-0.1`（LLM seam）

[`product-llm-grok-build.cordis.yml`](product-llm-grok-build.cordis.yml) 将 headless 默认指向 pi-ai 目录路由 `xai`／模型 `grok-build-0.1`（`https://api.x.ai/v1`）。这与 Hermes 的大脑一致（`provider: xai-oauth`，同一目录模型）：优先 SuperGrok OAuth，可选环境中的 `XAI_API_KEY` 作为 ambient 回退。它不是本机 localhost 上的 Grok Build 服务器，也不是 `grok` CLI agent。

认证：通过 Web Models 页完成一次 SuperGrok／X Premium+ 登录，或在 `$DSH_HOME/.credentials.yaml` 中写入 `llm-pi-ai/xai` grant。进程环境中的按量计费 `XAI_API_KEY` 也可以。示例：

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

### 将 Grok Build CLI 作为 ACP subagent

[`product-subagent-grok.cordis.yml`](product-subagent-grok.cordis.yml) 插入指向主机 `grok agent stdio` 的 ACP subagent，以及一次性的 `subagent_grok` 工具。需要 `PATH` 上的 `grok`、子进程的 `XAI_API_KEY`，以及父级模型密钥（随附 headless profile 使用 `DEEPSEEK_API_KEY`）。示例：

```sh
export DEEPSEEK_API_KEY=sk-…
export XAI_API_KEY=xai-…
pnpm dsh --profile headless --patch examples/headless-agent/product-subagent-grok.cordis.yml \
  "Use subagent_grok to summarize this repo's README in one sentence."
```

这两个 overlay 都不是无密钥快照夹具——见 [`@deepseek-ai/dsh-llm-pi-ai`](../../packages/llm/llm-pi-ai/README.zh.md) 与 [`@deepseek-ai/dsh-subagent-acp`](../../packages/subagent/subagent-acp/README.zh.md)。

## 高级配置

[`advanced.cordis.yml`](advanced.cordis.yml) 在测试组装中添加 Code Mode 和 Cordis 工具。
