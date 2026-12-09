# Tuneweights plugin

Lets Claude fine-tune an open-weight model (Qwen3, Llama, Gemma) on your data with [Tuneweights](https://tuneweights.com/?ref=claude-directory):
check the dataset, train with LoRA, compare with the base model, and download or deploy the adapter. Claude runs the
`tuneweights` command-line tool with [uv](https://docs.astral.sh/uv/) (`uvx tuneweights ...`).

## Data it sends

| Step | What leaves your machine | Where |
|---|---|---|
| `check` | Nothing. The check runs locally. | |
| `login` | A sign-in request; you approve it in your browser | tuneweights.com |
| `train` | The dataset file you choose (it may contain personal data, such as customer messages) | tuneweights.com, then the GPU provider that runs the job |
| `deploy` | The trained adapter | portweights.com |

Training is paid (the first job is free). The skill tells Claude to get your agreement on the model and a spending
limit before it starts a job.

## How long data is kept

Datasets and trained models are kept until you delete them or close your account. See the
[privacy policy](https://tuneweights.com/privacy) and [terms](https://tuneweights.com/terms).

Support: https://tuneweights.com/contact
