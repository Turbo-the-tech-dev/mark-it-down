# Claude Code — Master Commands Reference

## CLI Commands

```bash
claude                          # Start interactive REPL
claude "query"                  # Start with initial prompt
claude -p "query"               # Print mode (non-interactive)
claude -c                       # Continue most recent conversation
claude -r "session" "query"     # Resume specific session
claude update                   # Update to latest version
claude mcp                      # Configure MCP servers
claude agents                   # List configured subagents
```

## CLI Flags

### Model & Context
```
--model <name>                  # Set model (sonnet, opus, haiku)
--fallback-model <name>         # Fallback when primary overloaded
--system-prompt "text"          # Replace system prompt
--append-system-prompt "text"   # Append to system prompt
```

### Session & Continuity
```
--continue, -c                  # Resume most recent session
--resume, -r                    # Resume by name/ID or open picker
--fork-session                  # Fork into new session
--from-pr <number>              # Resume PR-linked session
--no-session-persistence        # Don't save to disk
```

### Permissions & Execution
```
--permission-mode plan          # Start in plan mode
--dangerously-skip-permissions  # Skip all prompts (use carefully)
--allowedTools <tools>          # Tools that run without prompting
--disallowedTools <tools>       # Blocked tools
```

### Output & Format
```
--print, -p                     # Non-interactive output
--output-format text|json|stream-json
--json-schema <schema>          # Validated JSON output
--verbose                       # Detailed logging
```

### Performance
```
--max-turns <n>                 # Limit agentic turns
--max-budget-usd <n>            # Spending limit
```

### Advanced
```
--worktree, -w                  # Isolated git worktree
--chrome                        # Enable browser automation
--add-dir <path>                # Add working directories
--mcp-config <path>             # Load MCP config
--agents <json>                 # Define subagents dynamically
--init                          # Run init hooks + start REPL
```

## Interactive Slash Commands

### Session
| Command | Action |
|---------|--------|
| `/clear` | Clear conversation |
| `/continue` | Resume most recent |
| `/resume` | Session picker |
| `/rename <name>` | Name current session |
| `/compact [focus]` | Compress context |
| `/export [file]` | Export conversation |
| `/copy` | Copy last response |
| `/exit` | Exit REPL |

### Information
| Command | Action |
|---------|--------|
| `/context` | Context usage grid |
| `/cost` | Token usage stats |
| `/stats` | Daily usage & streaks |
| `/tasks` | Background tasks |
| `/todos` | Current TODO items |
| `/usage` | Plan limits & rates |
| `/help` | Usage help |
| `/version` | Version number |

### Configuration
| Command | Action |
|---------|--------|
| `/config` | Open settings |
| `/status` | Version, model, account |
| `/model` | Switch model |
| `/theme` | Color theme |
| `/vim` | Vim editing mode |
| `/permissions` | Permission rules |
| `/statusline` | Configure status bar |
| `/fast` | Toggle fast mode |

### Project
| Command | Action |
|---------|--------|
| `/init` | Initialize CLAUDE.md |
| `/memory` | Edit CLAUDE.md |
| `/plan` | Enter plan mode |
| `/mcp` | Manage MCP servers |
| `/debug` | Read debug log |
| `/doctor` | Health check |

### Workflow
| Command | Action |
|---------|--------|
| `/commit` | Create git commit |
| `/commit-push-pr` | Commit, push, open PR |
| `/review` | Code review checklist |
| `/rewind` | Rewind conversation |

## Keyboard Shortcuts

### Navigation & Control
| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel generation |
| `Ctrl+D` | Exit session |
| `Ctrl+L` | Clear screen |
| `Ctrl+O` | Toggle verbose |
| `Ctrl+R` | Reverse search history |
| `Ctrl+B` | Background task |
| `Ctrl+G` | Open in text editor |
| `Ctrl+T` | Toggle task list |
| `Ctrl+F` | Kill background agents (2x) |
| `Shift+Tab` | Cycle permission modes |
| `Esc + Esc` | Rewind/summarize |

### Model & Thinking
| Shortcut | Action |
|----------|--------|
| `Option+P` / `Alt+P` | Switch model |
| `Option+T` / `Alt+T` | Toggle thinking |

### Text Editing
| Shortcut | Action |
|----------|--------|
| `Ctrl+K` | Delete to end of line |
| `Ctrl+U` | Delete entire line |
| `Ctrl+Y` | Paste deleted text |
| `Alt+B` | Back one word |
| `Alt+F` | Forward one word |

### Multiline Input
| Shortcut | Terminal |
|----------|---------|
| `\ + Enter` | All terminals |
| `Option+Enter` | macOS |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty |
| `Ctrl+J` | All terminals |

### Clipboard & Media
| Shortcut | Action |
|----------|--------|
| `Ctrl+V` / `Cmd+V` | Paste image |

## Bash Quick Commands

```bash
# Prefix with ! for direct shell execution
!git status                     # Runs without Claude interpretation
!npm test                       # Direct command execution
```

---

*Complete Claude Code command reference.*
