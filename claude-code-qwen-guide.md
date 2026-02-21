# Claude Code — Qwen Integration Guide

## Overview

Qwen (by Alibaba Cloud) models can be used with Claude Code through a proxy layer. This guide covers connecting Qwen models to the Claude Code interface.

## Setup via LiteLLM Proxy

### Install LiteLLM
```bash
pip install litellm[proxy]
```

### Configure LiteLLM
Create `litellm_config.yaml`:
```yaml
model_list:
  - model_name: claude-sonnet-4-20250514
    litellm_params:
      model: openai/qwen-plus
      api_base: https://dashscope-intl.aliyuncs.com/compatible-mode/v1
      api_key: YOUR_DASHSCOPE_API_KEY
  - model_name: claude-opus-4-20250514
    litellm_params:
      model: openai/qwen-max
      api_base: https://dashscope-intl.aliyuncs.com/compatible-mode/v1
      api_key: YOUR_DASHSCOPE_API_KEY
```

### Start the Proxy
```bash
litellm --config litellm_config.yaml --port 4000
```

### Connect Claude Code
```bash
export ANTHROPIC_BASE_URL=http://localhost:4000
export ANTHROPIC_API_KEY=dummy-key
claude
```

## Model Mapping

| Claude Code Model | Qwen Equivalent |
|-------------------|-----------------|
| Opus | Qwen-Max |
| Sonnet | Qwen-Plus |
| Haiku | Qwen-Turbo |

## Local Qwen via Ollama

### Install and Run
```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull Qwen model
ollama pull qwen2.5-coder:14b

# Run with OpenAI-compatible API
ollama serve
```

### LiteLLM Config for Ollama
```yaml
model_list:
  - model_name: claude-sonnet-4-20250514
    litellm_params:
      model: ollama/qwen2.5-coder:14b
      api_base: http://localhost:11434
```

## Qwen-Coder Strengths

- Strong code generation and completion
- Good understanding of Chinese documentation
- Competitive on coding benchmarks
- Available in various sizes (0.5B to 72B)

## Limitations

- **Tool use** — Qwen's function calling may not map perfectly to Claude's tool schema
- **Extended thinking** — Not supported through proxy
- **Context window** — Varies by model size (8K-128K)
- **Multimodal** — Image support varies by model variant
- **Local models** — Smaller models trade quality for speed

## Troubleshooting

- **Slow responses** — Local models depend on hardware; use smaller variants
- **Tool errors** — Some Claude-specific tools may fail; check proxy logs
- **API format** — Ensure Qwen's OpenAI-compatible mode is used
- **Rate limits** — DashScope has different rate limits than Anthropic

```bash
claude --verbose      # Debug Claude Code side
litellm --debug       # Debug proxy translation
```

---

*Run Qwen through Claude Code's familiar interface with a proxy layer.*
