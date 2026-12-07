# Third-party model providers: base URLs and model names

Last updated: 2026-12

Base URLs and model names for using Claude Code and Codex CLI with DeepSeek, Kimi, GLM, MiniMax, and OpenRouter. Checked against each vendor's documentation on 2026-12-07 (links at the bottom). For which credential variable to use and how to keep keys safe, read [guide 04](04-api-keys-and-gateways.md) first.

These endpoints are run by the vendors, not by Anthropic or OpenAI. Anthropic's docs say it does not support routing Claude Code to non-Claude models through any gateway, so test on a small task first.

## Two tools, two endpoints

Claude Code needs an Anthropic-compatible endpoint. Codex CLI needs one that supports the Responses API. The same vendor usually has a different URL for each, and mixing them up is a common cause of 404s.

| Provider | Claude Code `ANTHROPIC_BASE_URL` | Codex `base_url` |
| --- | --- | --- |
| DeepSeek | `https://api.deepseek.com/anthropic` | `https://api.deepseek.com/` |
| Kimi (international) | `https://api.moonshot.ai/anthropic` | `https://api.moonshot.ai/v1` |
| Kimi (China) | `https://api.moonshot.cn/anthropic` | `https://api.moonshot.cn/v1` |
| GLM (Z.ai, international) | `https://api.z.ai/api/anthropic` | `https://api.z.ai/api/v1` |
| GLM (BigModel, China) | `https://open.bigmodel.cn/api/anthropic` | `https://open.bigmodel.cn/api/v1` |
| MiniMax (international) | `https://api.minimax.io/anthropic` | `https://api.minimax.io/v1` |
| MiniMax (China) | `https://api.minimax.cn/anthropic` | `https://api.minimax.cn/v1` |
| OpenRouter | `https://openrouter.ai/api` | `https://openrouter.ai/api/v1` |

A key from a vendor's China site does not work on its international endpoint, and the reverse is also true.

## Model names

| Provider | Claude Code | Codex |
| --- | --- | --- |
| DeepSeek | `deepseek-flash[1m]` | `deepseek-flash` |
| Kimi | `kimi-k3[1m]` | `kimi-k3.1-pro` |
| GLM | `glm-5.4[1m]` | `glm-5.4` |
| MiniMax | `MiniMax-M4[1m]` | `MiniMax-M4` |
| OpenRouter | pick one in `/model` | `~openai/gpt-sol-latest` |

The `[1m]` suffix is a Claude Code convention for a 1M context window. Do not use it in Codex.

## Claude Code example (Kimi)

Merge into `~/.claude/settings.json`, then `chmod 600` it:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.moonshot.ai/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "YOUR_API_KEY",
    "ANTHROPIC_MODEL": "kimi-k3[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "kimi-k3[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "kimi-k3[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "kimi-k3[1m]",
    "CLAUDE_CODE_SUBAGENT_MODEL": "kimi-k3[1m]"
  }
}
```

Restart `claude` and check the `Anthropic base URL` row in `/status`.

## Codex CLI example (Kimi)

In `~/.codex/config.toml`, the first lines must stay above the first `[table]`:

```toml
model = "kimi-k3.1-pro"
model_provider = "kimi"
model_context_window = 1048576

[model_providers.kimi]
name = "kimi"
base_url = "https://api.moonshot.ai/v1"
wire_api = "responses"
env_key = "KIMI_API_KEY"
```

```bash
export KIMI_API_KEY="YOUR_API_KEY"
codex
```

Codex may warn that model metadata was not found. The model is not in its built-in list, which is why `model_context_window` is set by hand.

## Retired model names

If a config that used to work now reports an unknown model, look for these:

| Old name | Status on 2026-12-07 | Replacement (Claude Code / Codex) |
| --- | --- | --- |
| `deepseek-chat`, `deepseek-reasoner` | Announced end date 2026-07-24 | `deepseek-flash[1m]` / `deepseek-flash` |
| `deepseek-v4-flash` | Retired, temporarily routed to the new model | `deepseek-flash[1m]` / `deepseek-flash` |
| `kimi-k2.6`, `kimi-k2.7-code` | Closed to new users, retirement expected in late December 2026 | `kimi-k3[1m]` / `kimi-k3.1-pro` |
| `kimi-k2.5`, `kimi-latest`, `moonshot-v1-*` | Deprecated | `kimi-k3[1m]` / `kimi-k3.1-pro` |

## Related tools

Both are free and maintained by the same team as this repo:

- [Config generator](https://alwaysagent.app/claude-code-config-generator): builds the two files above in your browser. The key is not uploaded. There is also an [offline copy](../tools/) in this repo.
- [Model changelog](https://alwaysagent.app/claude-code-api-changelog): dated list of renamed and retired models, with vendor links.

## Official documentation

- DeepSeek: [Claude Code](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code), [Codex](https://api-docs.deepseek.com/quick_start/agent_integrations/codex), [change log](https://api-docs.deepseek.com/updates)
- Kimi: [Claude Code](https://platform.kimi.ai/docs/guide/claude-code-kimi), [Codex](https://platform.kimi.ai/docs/guide/codex-kimi), [model list](https://platform.kimi.ai/docs/models)
- GLM: [Claude Code](https://docs.z.ai/devpack/tool/claude), [Codex](https://docs.z.ai/devpack/tool/codex)
- MiniMax: [Claude Code](https://platform.minimax.io/docs/m-plan/claude-code), [Codex](https://platform.minimax.io/docs/m-plan/codex)
- OpenRouter: [Claude Code](https://openrouter.ai/docs/cookbook/coding-agents/claude-code-integration), [Codex](https://openrouter.ai/docs/cookbook/coding-agents/codex-cli)
