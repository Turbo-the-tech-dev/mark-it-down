# Claude Code — Gemini Integration Guide

## Overview

While Claude Code is built for Anthropic's Claude models, it can work with Google's Gemini models through proxy/gateway configurations. This guide covers setup and usage patterns.

## Setup via LiteLLM Proxy

LiteLLM acts as a translation layer between Claude Code and Gemini's API.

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
      model: gemini/gemini-2.0-flash
      api_key: YOUR_GEMINI_API_KEY
  - model_name: claude-opus-4-20250514
    litellm_params:
      model: gemini/gemini-2.0-pro
      api_key: YOUR_GEMINI_API_KEY
```

### Start the Proxy
```bash
litellm --config litellm_config.yaml --port 4000
```

### Point Claude Code to the Proxy
```bash
export ANTHROPIC_BASE_URL=http://localhost:4000
export ANTHROPIC_API_KEY=dummy-key
claude
```

## Model Mapping

| Claude Code Model | Gemini Equivalent |
|-------------------|-------------------|
| Opus | Gemini 2.0 Pro |
| Sonnet | Gemini 2.0 Flash |
| Haiku | Gemini 2.0 Flash Lite |

## Limitations

- **Tool use differences** — Gemini's function calling differs from Claude's; some tools may behave differently
- **Extended thinking** — Not directly supported through proxy
- **Context window** — Gemini has different context limits
- **Streaming** — May have latency differences
- **Image handling** — Multimodal capabilities vary

## When to Use Gemini via Claude Code

- When you need Gemini-specific capabilities (e.g., Google Search grounding)
- Cost optimization for high-volume tasks
- Comparing model outputs side by side
- When Claude API is rate-limited

## Troubleshooting

### Common Issues
- **Authentication errors** — Verify `GEMINI_API_KEY` in LiteLLM config
- **Tool failures** — Some Claude-specific tools may not map cleanly
- **Response format** — JSON output may differ; test with `--output-format json`
- **Proxy connection** — Ensure LiteLLM is running and port is correct

### Debug
```bash
claude --verbose  # See API calls and responses
litellm --debug   # See proxy translation details
```

---

*Use Claude Code as a universal interface with the right proxy configuration.*
