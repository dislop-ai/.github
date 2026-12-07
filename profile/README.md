<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dislop-ai/dislop/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/dislop-ai/dislop/main/assets/banner-light.svg" alt="dislop — Cutting AI slop is real productivity." width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/dislop-ai/dislop"><strong>Source & CLI</strong></a> ·
  <a href="https://dislop.com">Browser Workbench</a> ·
  <a href="https://dislop.com/rules/">Rule Catalog</a> ·
  <a href="https://dislop.com/guides/">Guides</a> ·
  <a href="https://www.npmjs.com/package/dislop">npm</a> ·
  <a href="https://pypi.org/project/dislop/">PyPI</a> ·
  <a href="https://x.com/dislop_ai">@dislop_ai</a> ·
  <a href="https://github.com/dislop-ai/dislop/blob/main/README.zh-CN.md">Chinese (zh-CN)</a>
</p>

`dislop` is an open-source, local-first linter for what AI tools leave behind in a file: a leftover chat opener, an unfilled `[TODO]`, a dead `href="#"` link, raw `**Markdown**` leaked into a `.docx` or `.pptx`, `68%` autofit-shrunk slide text, or stock filler phrasing.

The CLI and local stdio MCP (`dislop-mcp`) run offline on Node.js `>= 20` with zero runtime dependencies (and via `uvx dislop` on PyPI). Objective delivery `Defect`s exit `1` in CI, editorial `Suggestion`s stay non-blocking at exit `0`, and `dislop verify` confirms that edits keep every number, unit, link, and code span intact.

```bash
npx --yes dislop demo
```

<p align="center">
  <img src="https://raw.githubusercontent.com/dislop-ai/dislop/main/assets/demos/multimodal-tour-en-v3.gif" alt="dislop catching AI leftovers across Markdown docs, HTML web UI, and PowerPoint .pptx slides offline" width="960">
</p>

- **Source, Agent Plugins & CI Action**: [github.com/dislop-ai/dislop](https://github.com/dislop-ai/dislop)
- **Try in Your Browser (Zero Upload)**: [dislop.com](https://dislop.com) ([Chinese Workbench](https://dislop.com/zh/))
- **Report a False Positive or Submit a Sample**: [Issues](https://github.com/dislop-ai/dislop/issues/new/choose) · [Discussions](https://github.com/dislop-ai/dislop/discussions) · `hello@dislop.com`
