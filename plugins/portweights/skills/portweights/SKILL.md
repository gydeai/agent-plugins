---
name: portweights
description: Serve a fine-tuned model (a LoRA adapter for Qwen3-8B) as a private, OpenAI-compatible API with Portweights. Use when the user wants to deploy, host or serve a LoRA adapter or fine-tuned Qwen3-8B, get an endpoint and API key for it, call it from code, or check their Portweights deployments or credit.
---

# Portweights: serve a LoRA adapter as an API

Portweights serves a Qwen3-8B LoRA adapter (rank 64 or lower) as a private, OpenAI-compatible endpoint, billed per token
($0.10 per million input tokens, $0.40 per million output, $5 free credit). Other base models are not supported:
say so rather than trying.

Use the `portweights` MCP tools. If they are not available, run the same steps with `uvx portweights ...` in a terminal.

1. **Sign in** once per machine: call `login`. It opens the user's browser and returns a code. Show the code to the user,
   ask them to approve it, then call `login` again.
2. **Deploy**: call `deploy_adapter` with `path` (an absolute path to a folder holding `adapter_config.json` and
   `adapter_model.safetensors`) or `hf_repo` (`owner/name` on Hugging Face). It waits until the adapter is serving,
   usually under a minute.
3. **Keep the key safe**: the result has a base URL, a model ID and an API key that is shown once. Write the key to an
   environment variable or a git-ignored `.env` file, never into code or a commit.
4. **Call it** with any OpenAI SDK: `base_url` = the base URL, `model` = the model ID. For Qwen3, thinking is off unless
   you pass `extra_body={"chat_template_kwargs": {"enable_thinking": True}}`.

Other tools: `list_deployments`, `deployment_status`, `create_api_key` (with `rotate`: the old key stops working, so ask
first), `balance`. To try a public Hugging Face adapter without an account, send the user to
https://portweights.com/try?ref=plugin. Full reference: https://portweights.com/llms.txt
