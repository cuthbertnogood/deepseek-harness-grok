# Grok overlay on DeepSeek Harness (vendor tree)

This repository is a **convenience bundle**: the full [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) upstream tree plus a small **xAI / Grok integration layer**. It is **not** a GitHub fork and **not** a rebrand of upstream.

## What is upstream vs maintainer-authored

| Scope | Approx. size | License / attribution |
| --- | --- | --- |
| Upstream harness (`packages/`, `apps/`, `vendor/`, `website/`, …) | ~99% of files | DeepSeek Harness / Cordis (see upstream [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)) |
| Grok overlay (this pack) | ~5–7 files | Same MIT repo; documented below |

### Grok overlay files (maintainer)

- [`docs/setup-grok.md`](docs/setup-grok.md), [`docs/setup-grok.en.md`](docs/setup-grok.en.md), [`docs/setup-grok.zh.md`](docs/setup-grok.zh.md)
- [`examples/headless-agent/product-llm-grok-build.cordis.yml`](examples/headless-agent/product-llm-grok-build.cordis.yml)
- [`examples/headless-agent/product-subagent-grok.cordis.yml`](examples/headless-agent/product-subagent-grok.cordis.yml)
- [`config/dsh-settings.grok.example.yaml`](config/dsh-settings.grok.example.yaml)
- [`.env.example`](.env.example) (Grok / DeepSeek key placeholders)

Everything else matches upstream layout and release practices.

## Why the full tree is vendored here

- One-clone quick start for Grok for Builders reviewers (`git clone` → `pnpm install` → patch overlays).
- Upstream moves fast; this mirror is pinned for reproducible Grok demos.

For **minimal** Grok-only artifacts without vendoring upstream, see the extraction plan in the maintainer workspace (`ABACUS/plan-harness-grok-extract.md`) — target repo `dsh-grok-overlay` (optional future).

## Preferred upstream source

Official project: **https://github.com/deepseek-ai/deepseek-harness**

To work only on stock harness without Grok packaging, clone upstream directly.