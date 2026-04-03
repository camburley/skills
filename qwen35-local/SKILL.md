---
name: qwen35-local
description: Set up and run Alibaba's Qwen 3.5 model locally. Near-Opus reasoning on consumer hardware. No API key, no cloud, no cost.
author: camburley
version: 1.0.0
---

# Run Qwen 3.5 Locally

Alibaba's open source model. Near-Opus level reasoning. Runs on a Mac Mini. Free.

## Which Model Size?

Pick based on your RAM:

| Model | Type | RAM Needed | Best For |
|-------|------|-----------|----------|
| qwen3.5:4b | Dense | 4 GB | Lightweight, quick tasks |
| qwen3.5:9b | Dense | 7 GB | Solid everyday model |
| qwen3.5:27b | Dense | 17 GB | Near-Opus reasoning |
| qwen3.5:35b | MoE | 21 GB | Fast + smart (coding) |

**27b** is dense (slower but smarter). **35b** is MoE (faster inference, slightly less capable). For coding, 35b is recommended for speed. For deep reasoning, 27b is the one.

Minimum: M-series Mac with 32 GB RAM for the 27b model. 64 GB is comfortable.

## Setup with Ollama (Recommended)

### Step 1: Install Ollama

**Mac or Windows:**
Download from https://ollama.com/download

**Linux:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Verify:
```bash
ollama --version
```

### Step 2: Pull Qwen 3.5

```bash
ollama pull qwen3.5:27b
```

For other sizes:
```bash
ollama pull qwen3.5:9b
ollama pull qwen3.5:35b
```

### Step 3: Run It

Chat in your terminal:
```bash
ollama run qwen3.5:27b
```

Or via REST API (localhost:11434):
```bash
curl http://localhost:11434/api/chat -d '{
  "model": "qwen3.5:27b",
  "messages": [{"role": "user", "content": "Explain the trade-offs between dense and MoE architectures."}],
  "stream": false
}'
```

### Step 4: Connect Your Agent

Point any OpenAI-compatible agent at:
```
Base URL: http://localhost:11434/v1
Model: qwen3.5:27b
```

No API key needed.

## Alternative: LM Studio (GUI)

1. Download LM Studio from https://lmstudio.ai (free)
2. Search "Qwen 3.5" in the model browser
3. Download your preferred size
4. Click Start
5. API available at `http://localhost:1234/v1`

LM Studio supports MLX backend on Mac, which can be faster than Ollama for some models.

## Vision Support

Qwen 3.5 is a vision language model. It can process images alongside text:

```bash
ollama run qwen3.5:27b "What's in this screenshot? /path/to/image.png"
```

## Performance Tips

- **MoE (35b) for coding tasks.** Faster inference, great for interactive coding sessions.
- **Dense (27b) for reasoning.** Slower but more capable on complex, multi-step problems.
- **Quantization matters.** Default 4-bit quantization balances size and quality. Higher bit counts improve quality but need more RAM.
- **GPU acceleration.** On Mac, Metal acceleration is automatic. On Linux, CUDA for NVIDIA GPUs.

## What You Get

- Near-Opus reasoning quality on your own hardware
- Zero ongoing cost after hardware purchase
- Full data privacy. Nothing leaves your machine.
- Vision support (text + image input)
- Tool calling support for agentic workflows

## Links

- Models: https://huggingface.co/Qwen
- Ollama: https://ollama.com/library/qwen3.5
- LM Studio: https://lmstudio.ai
- Guide: https://kaiwern.com/posts/2026/03/01/run-qwen3.5-locally-on-your-mac/
