---
name: gemma4-local
description: Set up and run Google's Gemma 4 model locally on your machine. No API key, no cloud, no cost. Works on Mac, Linux, and Windows.
author: camburley
version: 1.0.0
---

# Run Gemma 4 Locally

Google's most capable open model. Multimodal (text + image + audio on small models). 256K context window. Runs on your hardware for free.

## Which Model Size?

Pick based on your RAM:

| Model | RAM Needed | Best For |
|-------|-----------|----------|
| gemma4:e2b | 4 GB | Mobile, edge, Raspberry Pi |
| gemma4:e4b | 6 GB | Laptops, everyday use |
| gemma4:26b | 16 GB | Strong reasoning, MoE (fast) |
| gemma4:31b | 19 GB | Max capability, dense |

If you have 8 GB RAM, use `e4b`. If you have 16 GB+, use `26b` (best speed-to-intelligence ratio). If you have 32 GB+, try `31b` for full power.

## Setup with Ollama (Recommended)

Ollama is the simplest way. One install, one command.

### Step 1: Install Ollama

**Mac or Windows:**
Download from https://ollama.com/download

**Linux:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Verify it works:
```bash
ollama --version
```

### Step 2: Pull Gemma 4

```bash
ollama pull gemma4
```

This downloads the default variant (e4b). For other sizes:
```bash
ollama pull gemma4:26b
ollama pull gemma4:31b
```

### Step 3: Run It

Chat directly in your terminal:
```bash
ollama run gemma4
```

Or use the REST API (runs on localhost:11434):
```bash
curl http://localhost:11434/api/chat -d '{
  "model": "gemma4",
  "messages": [{"role": "user", "content": "Hello, what can you help me with?"}],
  "stream": false
}'
```

### Step 4: Connect Your Agent

If your agent supports OpenAI-compatible endpoints, point it at:
```
Base URL: http://localhost:11434/v1
Model: gemma4
```

No API key needed. Leave it blank or use any placeholder.

## Alternative: LM Studio (GUI)

If you prefer a visual app instead of the terminal:

1. Download LM Studio from https://lmstudio.ai (free)
2. Search for "Gemma 4" in the model browser
3. Click Download on your preferred size
4. Click Start to run it
5. LM Studio exposes an OpenAI-compatible API at `http://localhost:1234/v1`

## Image Input

Gemma 4 supports vision. Send images alongside text:

```bash
ollama run gemma4 "Describe this image /path/to/photo.jpg"
```

Or via API with base64-encoded images.

## What You Get

- Frontier-level reasoning on your own hardware
- Zero ongoing cost (no API fees, no subscriptions)
- Your data never leaves your machine
- 256K context window (medium models)
- Multimodal: text, image, audio (small models)
- Native function calling for agentic workflows

## Links

- Models: https://ai.google.dev/gemma
- Ollama: https://ollama.com
- LM Studio: https://lmstudio.ai
- Hugging Face: https://huggingface.co/google/gemma-4-27b-it
