# Gyde agent plugins

Fine-tune open models on your data and serve them as private APIs, from Claude Code, Codex, Cursor or any MCP client.

| Plugin | What your agent can do |
|---|---|
| [Tuneweights](https://tuneweights.com/?ref=gh-plugins) | Check a fine-tuning dataset, fine-tune Qwen3, Llama or Gemma with LoRA (after asking you: training is paid, first job free), compare with the base model, download the PEFT adapter |
| [Portweights](https://portweights.com/?ref=gh-plugins) | Serve a Qwen3-8B LoRA adapter as a private, OpenAI-compatible API, billed per token, and create keys |

Each plugin adds a skill (when and how to use the tool) and an MCP server (the tools). The MCP servers ship inside the
`tuneweights` and `portweights` packages on PyPI and run with [uv](https://docs.astral.sh/uv/).

## Claude Code

```
/plugin marketplace add gydeai/agent-plugins
/plugin install tuneweights@gyde
/plugin install portweights@gyde
```

## Codex

```bash
codex plugin marketplace add gydeai/agent-plugins
codex plugin add tuneweights@gyde
codex plugin add portweights@gyde
```

## Gemini CLI

```bash
gemini extensions install https://github.com/gydeai/tuneweights-gemini-extension
gemini extensions install https://github.com/gydeai/portweights-gemini-extension
```

## Cursor and other MCP clients

For other clients, add a stdio server with command `uvx` and arguments `portweights mcp` (or
`--from tuneweights[portweights] tuneweights mcp`). Both are also in the
[MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.gydeai/tuneweights` and `io.github.gydeai/portweights`.

## Signing in

The first time, ask your agent to sign in. It opens your browser and shows you a code; check it matches, sign in with
Google and approve. The token is saved on your machine, the same as `uvx portweights login` / `uvx tuneweights login`.

## Safety

- Training is paid. The `start_training` tool needs a spending limit, and the skill tells the agent to get your yes first.
- API keys are shown once. The skill tells the agent to keep them in an environment variable or `.env`, never in code.
- There is no delete tool for deployments. Delete from the website or the CLI.

MIT licence. Made by [Gyde](https://gyde.ai).
