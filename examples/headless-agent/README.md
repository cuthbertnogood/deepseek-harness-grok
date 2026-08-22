# headless-agent

English | [中文](README.zh.md)

This directory owns the replay and real-model test composition for a headless coding agent: DeepSeek V4 + local bash and filesystem tools + subagent delegation + workflows and fresh-agent Ralph iteration + `todo_write` + JSONL persistence. It explicitly mounts the shared agent spine, one root agent, persistence, and checkpoint policy; it is not a second product entry point.

## Run it

```sh
# repo root .env (gitignored) or exported env:
#   DEEPSEEK_API_KEY=sk-…
#   DEEPSEEK_BASE_URL=https://…   # optional; defaults to the public API
pnpm dsh --profile headless "fix the failing test in this workspace"
```

The product command is [`dsh --profile headless`](../../apps/cli/README.md): it accepts one nonblank task, creates and persists a fresh session, prints the final assistant text, and exits.

Snapshot suites run this directory's configuration through [`tests/fixtures/headless-driver.ts`](tests/fixtures/headless-driver.ts), an unexported test-only process that emits canonical session events as JSONL before its result record. That stream is test infrastructure, not a supported CLI output format. Child sessions surface only through parent tool events and results.

## E2B POC overlay

[`e2b.cordis.yml`](e2b.cordis.yml) replaces the local filesystem and subprocess providers with one shared E2B sandbox while retaining `dsh-bash-local` and the same model-facing tools. Put `E2B_API_KEY` beside `DEEPSEEK_API_KEY` in the gitignored root `.env`, then run the credential-gated live composition, which drives FS, Bash, PTY, and LSP in one sandbox and proves final deletion:

```sh
pnpm exec vitest run --config vitest.e2e.config.ts packages/e2b/e2b/tests/composition.e2e.ts
```

The overlay creates the same absolute cwd inside the sandbox, but it does not upload or mount the host workspace. File and Bash mutations exist only in E2B; Cordis, model calls, agent/session state, session logs, skills, and SDK buffers remain on the host. The composition kills its sandbox on timeout and disposal. It is a provider-composition POC, not a whole-harness migration or a workspace-sync feature.

## Grok overlays

Two different products share the Grok name; use the matching overlay.

### Parent model `grok-build-0.1` (LLM seam)

[`product-llm-grok-build.cordis.yml`](product-llm-grok-build.cordis.yml) points the headless default at the pi-ai catalog route `xai` / model `grok-build-0.1` (`https://api.x.ai/v1`). That matches Hermes' brain (`provider: xai-oauth`, same catalog model): SuperGrok OAuth first, optional `XAI_API_KEY` ambient fallback. It is not a localhost Grok Build server and not the `grok` CLI agent.

Auth: sign in once via the Web Models page (SuperGrok / X Premium+), or store a grant at `llm-pi-ai/xai` in `$DSH_HOME/.credentials.yaml`. A pay-as-you-go `XAI_API_KEY` in the environment also works. Example:

```sh
pnpm dsh --profile headless --patch examples/headless-agent/product-llm-grok-build.cordis.yml \
  "Reply with exactly: ok"
```

### Grok Build CLI as ACP subagent

[`product-subagent-grok.cordis.yml`](product-subagent-grok.cordis.yml) inserts an ACP subagent pointed at host `grok agent stdio` plus a one-shot `subagent_grok` tool. Requires `grok` on `PATH`, `XAI_API_KEY` for the child, and the usual parent-model key (`DEEPSEEK_API_KEY` for the shipped headless profile). Example:

```sh
export DEEPSEEK_API_KEY=sk-…
export XAI_API_KEY=xai-…
pnpm dsh --profile headless --patch examples/headless-agent/product-subagent-grok.cordis.yml \
  "Use subagent_grok to summarize this repo's README in one sentence."
```

Neither overlay is a keyless snapshot fixture — see [`@deepseek-ai/dsh-llm-pi-ai`](../../packages/llm/llm-pi-ai/README.md) and [`@deepseek-ai/dsh-subagent-acp`](../../packages/subagent/subagent-acp/README.md).

## Advanced configuration

[`advanced.cordis.yml`](advanced.cordis.yml) adds Code Mode and the Cordis tools to the test composition.
