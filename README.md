# AI Agents and Prompt Evaluation

Experiments in AI agents and prompt evaluation, built while moving from senior frontend engineering into AI engineering.

The thread running through this repo: do not trust a prompt because it sounded good once. Version it, run it against more than one model, and evaluate the output with code you control.

## What is inside

### Prompt evaluation playground (`prompt-eval/`)

A local Ollama prompt playground for testing and evaluating prompts across different models.

- **Versioned prompts** in `prompts/`, named `<name>_v<version>.md`, so prompt changes are reviewed like code changes
- **Model configuration** in `models.toml`: model id, temperature, context size, description
- **Custom evaluation** in `evaluation.py`, hot-reloadable from the UI so the scoring logic can evolve without restarting
- **Interactive notebook** (`eval-template.ipynb`) with a Gradio UI: pick a model, pick a prompt version, edit on the fly, stream responses, see live evaluation

Setup and structure are documented in [`prompt-eval/README.md`](prompt-eval/README.md).

## Principles

- **Evaluate before you escalate.** A fixed set of examples and one change at a time beats vibes.
- **Prompts are code.** Version them, diff them, and keep the old version when the new one regresses.
- **Local first.** Running models locally with Ollama keeps experiments cheap, private and repeatable.

## Related work

- [React to Leptos translator](https://github.com/danielphilipjohnson/react-to-leptos-training): QLoRA fine-tuning with a compiler-gated evaluation rig
- [Flight Booking Agent](https://github.com/danielphilipjohnson/Flight-booking-agent): tool-calling agent with transactional integrity against Postgres
- [Secure AI System Design: LLM Prompt Injection](https://danielphilipjohnson.com/blog/secure-ai-system-design-llm-prompt-injection)

## About the author

Daniel Philip Johnson, senior frontend engineer moving into AI engineering, based in Truro, Cornwall, UK.
[GitHub profile](https://github.com/danielphilipjohnson) · [Website](https://danielphilipjohnson.com)
