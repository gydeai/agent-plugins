---
name: tuneweights
description: Fine-tune an open-weight model (Qwen3, Llama, Gemma) on the user's own data with LoRA using Tuneweights. Use when the user wants to fine-tune or train a model on their data, check or fix a fine-tuning dataset (JSONL or CSV), compare a fine-tuned model with its base model, or download or deploy a trained adapter.
---

# Tuneweights: fine-tune a model on your data

Tuneweights trains a LoRA adapter on managed GPUs, compares it with the base model on held-out examples, and gives back
a standard PEFT adapter. Models: qwen3-8b (default, and the only one that deploys on Portweights), qwen3-1.7b,
llama-3.1-8b, llama-3.2-3b, gemma-3-1b.

Use the `tuneweights` MCP tools. If they are not available, run the same steps with `uvx tuneweights ...` in a terminal.

1. **Dataset**: JSONL with one example per line, `{"messages": [{"role": "user", ...}, {"role": "assistant", ...}]}`
   (a system message is optional), or a CSV with `input` and `output` columns. The model learns the last assistant
   message. Do not invent answers: if the user's records lack the correct output, ask. `write_sample_dataset` shows
   the format.
2. **Check it**: call `check_dataset` (it runs locally and uploads nothing). Fix broken records and examples that are
   too long, then check again until it reports `"ok": true`.
3. **Sign in** once per machine: call `login`, show the user the code it returns, then call `login` again after they
   approve.
4. **Train, only with the user's yes**: training is paid (the first job is free). Tell the user the model and the
   spending limit, and wait for their agreement before calling `start_training` with `max_usd`. It returns a job id.
5. **Follow it**: call `job_status` every few minutes. A Qwen3-8B job on about 1,200 short examples took 19 minutes.
   When it completes, the status shows how the fine-tuned model compares with the base model.
6. **Use the result**: `download_adapter` saves the adapter and evaluation into a folder, or `deploy_to_portweights`
   serves a qwen3-8b adapter as a private API (it returns a key shown once: keep it out of code and git).

Need a dataset from raw records or LLM logs first? https://datafortuning.com?ref=plugin prepares one. Full reference:
https://tuneweights.com/llms.txt
