# Claude Code — Feature Explained

> A comprehensive overview of Claude Code, Anthropic's official CLI for AI-assisted software engineering.

## What is Claude Code?

Claude Code is an agentic coding tool that lives in your terminal. It can read, write, and edit files, run shell commands, search codebases, access the web, and manage git workflows — all through natural language conversation.

## Core Capabilities

### File Operations
- **Read** — View any file in your project
- **Write** — Create new files with full content
- **Edit** — Precise string replacements in existing files
- **Glob** — Find files by pattern (e.g., `**/*.js`)
- **Grep** — Search file contents with regex

### Command Execution
- **Bash** — Run any shell command (build, test, deploy)
- **Background tasks** — Long-running processes with `Ctrl+B`

### Web Access
- **WebFetch** — Retrieve and analyze web content
- **WebSearch** — Search the internet for information

### Code Intelligence
- Type checking and error display
- Go to definition and find references (with plugins)

## Interactive Mode

### Key Shortcuts
| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current generation |
| `Ctrl+L` | Clear screen |
| `Ctrl+O` | Toggle verbose output |
| `Shift+Tab` | Cycle permission modes |
| `Option+P` / `Alt+P` | Switch model |
| `Option+T` / `Alt+T` | Toggle extended thinking |
| `Esc + Esc` | Rewind conversation |
| `\ + Enter` | Multiline input |

## Slash Commands

| Command | Purpose |
|---------|---------|
| `/init` | Initialize project with CLAUDE.md |
| `/clear` | Clear conversation history |
| `/compact` | Compress context window |
| `/context` | Visualize context usage |
| `/cost` | Show token usage |
| `/model` | Switch AI model |
| `/plan` | Enter plan mode |
| `/memory` | Edit CLAUDE.md files |
| `/mcp` | Manage MCP servers |
| `/commit` | Create git commit |
| `/theme` | Change color theme |
| `/vim` | Enable vim editing mode |
| `/help` | Get usage help |

## Permission Modes

1. **Default** — Asks before file edits and shell commands
2. **Auto-accept Edits** — Edits files freely; asks for commands
3. **Plan Mode** — Read-only analysis; creates plan for approval

Toggle with `Shift+Tab` during a session.

## CLAUDE.md — Persistent Memory

A markdown file that gives Claude project context every session:
- Build and test commands
- Architecture overview
- Coding conventions
- Deployment procedures

Claude auto-discovers `CLAUDE.md` files from the working directory up to the repo root.

## Extension Systems

### Skills — Custom slash commands
Create `.claude/skills/` markdown files invokable as `/skill-name`.

### MCP — External tool connections
Connect to databases, APIs, browsers, and services via Model Context Protocol.

### Hooks — Deterministic automation
Shell scripts triggered on events (pre/post tool use, session start/end, etc.).

### Subagents — Parallel specialists
Isolated AI agents for research, code review, debugging, and more.

### Plugins — Shareable bundles
Package skills, hooks, agents, and MCP servers for distribution.

## Models

| Model | Strength |
|-------|----------|
| **Opus 4.6** | Most capable, complex reasoning |
| **Sonnet 4.6** | Fast, balanced performance |
| **Haiku 4.5** | Lightweight, quick responses |

Switch with `/model` or `Option+P`.

## Session Management

- Sessions persist locally by default
- `/continue` — Resume most recent session
- `/resume` — Pick from session list
- `/rename` — Give session a memorable name
- `--worktree` — Isolated git worktree per session

## Context Window

- Auto-compacts when full
- `/compact` — Manual compression
- `/context` — Visual usage grid
- Keep CLAUDE.md under ~500 lines
- Delegate to subagents for isolation

## IDE Integrations

- **VS Code** — Extension with prompt box, file references
- **JetBrains** — IntelliJ, PyCharm, WebStorm plugin
- **Desktop App** — macOS/Windows with visual diffs
- **Web** — Use on claude.ai with cloud environment

## Deployment Options

- Amazon Bedrock, Google Vertex AI, Azure Foundry
- GitHub Actions, GitLab CI/CD
- Headless mode for automation
- Development containers

---

*Claude Code — your AI pair programmer in the terminal.*
