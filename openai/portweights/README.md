# Portweights plugin

Lets Claude serve a Qwen3-8B LoRA adapter as a private, OpenAI-compatible API with
[Portweights](https://portweights.com/?ref=claude-directory), billed per token. Claude runs the `portweights`
command-line tool with [uv](https://docs.astral.sh/uv/) (`uvx portweights ...`).

## Data it sends

| Step | What leaves your machine | Where |
|---|---|---|
| `login` | A sign-in request; you approve it in your browser | portweights.com |
| `deploy` | The adapter files you choose (`adapter_config.json`, `adapter_model.safetensors`), or the name of a Hugging Face repo to import | portweights.com |
| `list`, `status`, `key`, `balance` | The deployment you ask about | portweights.com |

Calls to your deployed model go from your own code to Portweights. Portweights does not store the text of prompts or
replies.

## How long data is kept

Adapter files are kept until you delete the deployment. API keys are stored only in hashed form and shown once. See the
[privacy policy](https://portweights.com/privacy) and [terms](https://portweights.com/terms).

Support: https://portweights.com/contact
