---
name: tuneweights
description: Fine-tune an open-weight model (Qwen3, Llama, Gemma) on the user's own data with LoRA using Tuneweights. Use when the user wants to fine-tune or train a model on their data, check or fix a fine-tuning dataset (JSONL or CSV), compare a fine-tuned model with its base model, or download or deploy a trained adapter.
---

# Tuneweights: fine-tune a model on your data

Tuneweights trains a LoRA adapter on managed GPUs, compares it with the base model on held-out examples, and gives back
a standard PEFT adapter. Models: qwen3-8b (default, and the only one that deploys on Portweights), qwen3-1.7b,
llama-3.1-8b, llama-3.2-3b, gemma-3-1b.

Everything runs through the `tuneweights` command-line tool with [uv](https://docs.astral.sh/uv/): `uvx tuneweights ...`.

1. **Dataset**: JSONL with one example per line, `{"messages": [{"role": "user", ...}, {"role": "assistant", ...}]}`
   (a system message is optional), or a CSV with `input` and `output` columns. The model learns the last assistant
   message. Do not invent answers: if the user's records lack the correct output, ask. `uvx tuneweights sample`
   writes a 20-example file that shows the format.
2. **Check it**: `uvx tuneweights check <file> --json`. It runs on this machine and uploads nothing. Fix broken records
   and examples that are too long, then check again until it reports `"ok": true`.
3. **Sign in** once per machine: ask the user to run `! uvx tuneweights login` in this session. It opens their browser;
   they check the code and approve.
4. **Train, only with the user's yes**: training is paid (the first job is free). Tell the user the model and the
   spending limit, and wait for their agreement. Then `uvx tuneweights train <file> --max-usd <limit>` (add
   `--model <id>` for a model other than qwen3-8b). It prints the job id and returns.
5. **Follow it**: `uvx tuneweights status <job>` every few minutes. A Qwen3-8B job on about 1,200 short examples took
   19 minutes. When it completes, the status shows how the fine-tuned model compares with the base model.
6. **Use the result**: `uvx tuneweights download <job> -o <folder>` saves the adapter and evaluation, or
   `uvx --from 'tuneweights[portweights]' tuneweights deploy <job>` serves a qwen3-8b adapter as a private API (it
   prints an API key once: keep it in an environment variable or `.env`, never in code or git).

Need a dataset from raw records or LLM logs first? https://datafortuning.com?ref=claude-directory prepares one. Full
reference: https://tuneweights.com/llms.txt
