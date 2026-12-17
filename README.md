# Bombo

**A self-hosted, multi-agent coding assistant that runs in your terminal and talks to an open-weight model on a decentralized GPU.**

> Status: early development (Version 0 in progress). Built for the [Decentralize AI Hackathon](https://decentralizeai.tech) on the [Nosana](https://nosana.com) GPU network.

---

## Why Bombo?

Most AI coding assistants depend on closed, paid APIs. Many developers, for example in Turkey, can't pay for them (no credit card, no PayPal), and Turkish support in coding tools is still weak.

Bombo takes a different approach:

- **Open-weight model.** It runs a ~30B-class open model that you choose and control.
- **Decentralized GPU.** The model is served on Nosana with vLLM, so you don't need a high-end local GPU.
- **OpenAI-compatible API.** The Bombo CLI talks to a standard `/v1/chat/completions` endpoint, so you can swap the backend easily.
- **Terminal first.** You work from your own laptop's terminal.

---

## How it works

```
Bombo CLI (your laptop, Python)
        |  HTTPS, OpenAI-compatible API
        v
Nosana GPU node (vLLM + open model, e.g. RTX A6000 48 GB)
        |  streamed tokens
        v
Bombo CLI shows the answer
```

1. You type a task in the Bombo CLI.
2. The CLI sends it to the model on Nosana.
3. The answer streams back. With your approval, Bombo can read and write files in your project.

---

## Roadmap

Bombo is built version by version, and each step is measured before the next one starts.

| Version | What it adds | Status |
|---|---|---|
| **v0** | A single coder agent: CLI → Nosana-hosted model, streaming, file read/write with approval | 🚧 In progress |
| **v1** | **Red**, a reviewer that sends work back with a concrete reason until it passes | Planned |
| **v2** | **Purple**, a checker that runs and tests the code and flags its own shortcuts | Planned |
| **v3** | **Blue**, an operator that understands the request, briefs the team and talks to the user | Planned |

### The agent "orchestra" (v1–v3)

| Agent | Role |
|---|---|
| 🔵 **Blue** | Understands your prompt, briefs the others, and is the only agent that talks to you |
| 🟢 **Green** | Lead coder |
| 🟣 **Purple** | Checker: tests the code and is obsessed with correctness |
| 🔴 **Red** | Reviewer and boss: approves or sends work back with a reason. If the same error happens 3 times, the approach changes |

The agents speak in order with no filler chat. Their full conversation is visible in a separate terminal window through the `/konuşmalar` command, so nothing is hidden.

---

## Model and hardware (planned)

| Item | Choice |
|---|---|
| Model | ~35B MoE coding model with ~3B active parameters (Ornith-1.5-35B-A3B class), 4-bit AWQ/GPTQ |
| Alternative | Qwen 27B-class model |
| Serving | `vllm/vllm-openai` Docker image, port `8000` |
| GPU | 1× NVIDIA RTX A6000 48 GB (fallback: RTX 5090 32 GB with a shorter context) |
| Usage | Sessions of ~5 h/day, using Nosana's *Simple* strategy with a container timeout so it never runs idle |

---

## Quick start (coming with v0)

```bash
# 1. Deploy vLLM on Nosana (job definition will be in /nosana)
# 2. Point Bombo at your endpoint
export BOMBO_BASE_URL="https://YOUR-NOSANA-ENDPOINT/v1"
export BOMBO_MODEL="MODEL-NAME"

# 3. Run
python bombo.py
```

---

## Hackathon goals

- [ ] Deploy vLLM + model on Nosana and verify the OpenAI-compatible API
- [ ] Build the Bombo CLI (v0) and connect it to the endpoint
- [ ] Measure speed (tokens/s) and quality on small coding tasks in English and Turkish
- [ ] Write a step-by-step Nosana deployment guide in this repo
- [ ] Publish a hackathon write-up

---

## License

MIT (planned)
