# Tools

Last updated: 2026-12

## Config generator

A single HTML file that builds `~/.claude/settings.json` for Claude Code or `~/.codex/config.toml` for Codex CLI. It covers DeepSeek, Kimi, GLM, MiniMax, OpenRouter, and custom relays, on macOS, Linux, and Windows.

- English: [`config-generator.html`](config-generator.html)
- 中文版：[`config-generator.zh-CN.html`](config-generator.zh-CN.html)（下载后双击打开，断网也能用）

Download the file and open it in a browser. It has no dependencies and works offline. A Content-Security-Policy in the file blocks network requests, and the key you type is not stored.

```bash
curl -LO https://raw.githubusercontent.com/ken73666/claude-code-anywhere/main/tools/config-generator.html
```

All 48 combinations of tool, provider, region, and OS were compared with the [hosted version](https://alwaysagent.app/claude-code-config-generator) and give the same output. The provider data is a snapshot (see the date at the bottom of the page), so check [guide 07](../guides/07-third-party-model-providers.md) if a model name is rejected.

The generated file contains your key in plain text. Run `chmod 600` on it and keep it out of git.
