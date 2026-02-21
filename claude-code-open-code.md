# Claude Code — Open Source & Open Code

## Claude Code is Open Source

Claude Code's source is available at [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code). You can inspect, fork, and contribute to it.

## What's Open

- **CLI source code** — The full terminal application
- **Tool implementations** — Read, Write, Edit, Bash, Glob, Grep
- **Permission system** — How permissions are managed
- **Hook system** — Event-driven automation
- **Skill framework** — Custom slash command system
- **Subagent architecture** — How agents are spawned and managed
- **MCP integration** — Model Context Protocol client
- **Plugin system** — Extension bundles

## Building from Source

```bash
git clone https://github.com/anthropics/claude-code.git
cd claude-code
npm install
npm run build
npm link    # Makes 'claude' available globally
```

## Architecture Overview

Claude Code is a Node.js/TypeScript application:

```
claude-code/
├── src/
│   ├── cli/          # CLI entry point and argument parsing
│   ├── core/         # Core agent loop and message handling
│   ├── tools/        # Built-in tool implementations
│   ├── permissions/  # Permission system
│   ├── hooks/        # Hook event system
│   ├── skills/       # Skill loading and execution
│   ├── agents/       # Subagent management
│   ├── mcp/          # MCP client
│   └── ui/           # Terminal UI rendering
├── tests/
├── docs/
└── package.json
```

## Using Open Source Models

Claude Code can work with open source models through proxies:

### Via LiteLLM
```bash
pip install litellm[proxy]
# Configure to route to any OpenAI-compatible API
litellm --config config.yaml --port 4000
export ANTHROPIC_BASE_URL=http://localhost:4000
claude
```

### Supported Open Source Models (via proxy)
- **Qwen 2.5 Coder** — Strong coding model from Alibaba
- **DeepSeek Coder** — Specialized for code
- **CodeLlama** — Meta's code model
- **Mistral/Mixtral** — Versatile open models
- **StarCoder** — BigCode project

### Via Ollama (Local)
```bash
ollama pull qwen2.5-coder:14b
ollama serve
# Point LiteLLM at localhost:11434
```

## Extending Claude Code

### Custom Tools
Build MCP servers to add new tools Claude can use.

### Custom Skills
Create `.claude/skills/*.md` files for reusable workflows.

### Custom Agents
Define `.claude/agents/*.md` files for specialized subagents.

### Hooks
Automate with shell scripts triggered on events.

### Plugins
Bundle everything into distributable packages.

## Open Ecosystem

| Component | Status |
|-----------|--------|
| Claude Code CLI | Open source |
| VS Code Extension | Available on marketplace |
| JetBrains Plugin | Available on marketplace |
| MCP Protocol | Open specification |
| MCP Servers | Community-maintained |
| Plugins | Open marketplace |

## Community Contributions

- Report bugs and request features on GitHub
- Build and share MCP servers
- Create and publish skills and plugins
- Write documentation and tutorials
- Help with translations

---

*Open source tools for open collaboration.*
