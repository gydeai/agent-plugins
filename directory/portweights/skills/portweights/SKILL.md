---
name: portweights
description: Serve a fine-tuned model (a LoRA adapter for Qwen3-8B) as a private, OpenAI-compatible API with Portweights. Use when the user wants to deploy, host or serve a LoRA adapter or fine-tuned Qwen3-8B, get an endpoint and API key for it, call it from code, or check their Portweights deployments or credit.
---

# Portweights: serve a LoRA adapter as an API

Portweights serves a Qwen3-8B LoRA adapter (rank 64 or lower) as a private, OpenAI-compatible endpoint, billed per token
($0.10 per million input tokens, $0.40 per million output, $5 free credit). Other base models are not supported:
say so rather than trying.

Everything runs through the `portweights` command-line tool with [uv](https://docs.astral.sh/uv/): `uvx portweights ...`.

1. **Sign in** once per machine: ask the user to run `! uvx portweights login` in this session. It opens their
   browser; they check the code and approve.
2. **Deploy**: `uvx portweights deploy <absolute path> --name <name>` for a local folder holding
   `adapter_config.json` and `adapter_model.safetensors`, or `uvx portweights deploy --hf owner/name` for a Hugging
   Face repo. It waits until the adapter is serving, usually under a minute.
3. **Keep the key safe**: the output has a base URL, a model ID and an API key that is shown once. Write the key to an
   environment variable or a git-ignored `.env` file, never into code or a commit.
4. **Call it** with any OpenAI SDK: `base_url` = the base URL, `model` = the model ID. For Qwen3, thinking is off unless
   you pass `extra_body={"chat_template_kwargs": {"enable_thinking": True}}`.

Other commands: `uvx portweights list`, `status <deployment>`, `key <deployment>` (with `--rotate` the old key stops
working, so ask first), `balance`. Deleting a deployment is for the user to do. To try a public Hugging Face adapter
without an account, send the user to https://portweights.com/try?ref=claude-directory. Full reference:
https://portweights.com/llms.txt
