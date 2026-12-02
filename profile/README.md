<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dislop-ai/dislop/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/dislop-ai/dislop/main/assets/banner-light.svg" alt="dislop — Cutting AI slop is real productivity." width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://dislop.com">dislop.com</a> ·
  <a href="https://dislop.com/guides/">Guides</a> ·
  <a href="https://dislop.com/rules/">Rule Catalog</a> ·
  <a href="https://dislop.com/awesome/">Awesome Anti-Slop</a> ·
  <a href="https://www.npmjs.com/package/dislop">npm</a> ·
  <a href="https://x.com/dislop_ai">X (@dislop_ai)</a> ·
  <a href="https://github.com/dislop-ai/dislop/blob/main/README.zh-CN.md">简体中文</a>
</p>

**Cutting AI slop is real productivity.** `dislop` catches stray AI chat wrappers, unfilled placeholders, dead links, raw Markdown leaked into `.docx`/`.pptx`, Chrome PDF glyph/font issues, and canned phrasing before you publish. It runs locally on Node.js (`>= 20`, zero runtime dependencies) with zero uploads by default.

- **17 Modular Packs (`npx --yes dislop check . --no-llm`)**: Organized across `core`, `modality`, and opt-in `genre` packs (`common`, `en`, `zh` covering `artifact-qa`, `prose`, `web-ui`, `slide-deck`, `tech-doc`, `essay`, `social-post`, and `wechat-im`). Objective delivery `Defect`s exit `1`; editorial `Suggestion`s exit `0` so prose rules never break CI.
- **Agent Plugins, Skills & Candidate Verifier SDK**: One-command plugin installs for Google Antigravity, Claude Code, OpenAI Codex, Tencent WorkBuddy/CodeBuddy, and Gemini CLI, portable Skills (`npx --yes skills add dislop-ai/dislop`), local stdio & OAuth 2.1 Remote MCP, opt-in end-of-turn hooks (`dislop init --hooks claude|codex|cursor`), and `dislop/sdk` Best-of-N reranking (`evaluateCandidate` / `selectBestCandidate`).
- **Local-First Checking & Fact Gate (`dislop verify`)**: Verifies revised drafts against originals or `git HEAD` so numbers, units, URLs, code spans, proper nouns, and direction/polarity stay intact. Optional semantic review via local Ollama (`--engine local`) or BYOK (`--engine byok`) with explicit first-run host consent.
- **Offline Benchmark Suite (`dislop-bench v3`)**: Scored with `dislop`'s own rules across `119` multimodal samples (including `0/19` Defect clean and `0/32` Suggestion clean false positives), `18` prompt-injection/trust cases, and `30` revision/Fact Gate checks ([`benchmarks/REPORT.md`](https://github.com/dislop-ai/dislop/blob/main/benchmarks/REPORT.md)).

Collaborate: [Architecture](https://github.com/dislop-ai/dislop/blob/main/docs/architecture.md) · [Issues](https://github.com/dislop-ai/dislop/issues) · [Discussions](https://github.com/dislop-ai/dislop/discussions) · Contact: `hello@dislop.com`
