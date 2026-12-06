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
  <a href="https://pypi.org/project/dislop/">PyPI</a> ·
  <a href="https://x.com/dislop_ai">X (@dislop_ai)</a> ·
  <a href="https://github.com/dislop-ai/dislop/blob/main/README.zh-CN.md">Chinese (zh-CN)</a>
</p>

**Cutting AI slop is real productivity.** `dislop` catches stray AI chat wrappers, unfilled placeholders, dead links, raw Markdown leaked into `.docx`/`.pptx`, Chrome PDF glyph/font issues, and canned phrasing before you publish. It runs locally on Node.js (`>= 20`, zero runtime dependencies; also available via `uvx dislop` on PyPI) with zero uploads by default.

```bash
npx --yes dislop demo
```

- **17 Modular Packs (`npx --yes dislop check . --no-llm`)**: Organized across `core`, `modality`, and opt-in `genre` packs (`common`, `en`, `zh` covering `artifact-qa`, `prose`, `web-ui`, `slide-deck`, `tech-doc`, `essay`, `social-post`, and `wechat-im`). Objective delivery `Defect: error` items exit `1` (`--fail-on warning` includes `Defect: warning`); editorial `Suggestion`s always exit `0` so prose rules never break CI.
- **Agent Plugins, Skills & Candidate Verifier SDK**: One-command plugin installs for Google Antigravity, Claude Code, OpenAI Codex, Cursor, Tencent WorkBuddy/CodeBuddy, and Gemini CLI, portable Skills (`npx --yes skills add dislop-ai/dislop`), local stdio MCP (`io.github.dislop-ai/dislop`) & Remote MCP (`https://dislop.com/mcp`), opt-in end-of-turn hooks (`dislop init --hooks claude|codex|cursor`), and `dislop/sdk` Best-of-N reranking (`evaluateCandidate` / `selectBestCandidate`).
- **Safe Auto-Fix & Fact Gate (`dislop fix` + `dislop verify`)**: `dislop fix --auto` strips verified safe wrappers in one pass, and `dislop verify` compares revised drafts against originals or `git HEAD` so numbers, units, URLs, code spans, proper nouns, subject-metric bindings, and polarity stay intact. Optional semantic review runs via local Ollama (`--engine local`), BYOK (`--engine byok`), or Official Cloud (`dislop login`).
- **Offline Benchmark Suite (`dislop-bench v3`)**: Scored with `dislop`'s own rules across `123` multimodal samples (`0/19` Defect clean and `0/34` Suggestion clean false positives), `18` prompt-injection/trust cases, `18` Fact Gate revision tasks, `8` Fact Gate adversarial/control pairs, and `4` `fix --auto` round-trips ([`benchmarks/REPORT.md`](https://github.com/dislop-ai/dislop/blob/main/benchmarks/REPORT.md)).

Collaborate: [Architecture](https://github.com/dislop-ai/dislop/blob/main/docs/architecture.md) · [Issues](https://github.com/dislop-ai/dislop/issues) · [Discussions](https://github.com/dislop-ai/dislop/discussions) · Contact: `hello@dislop.com`
