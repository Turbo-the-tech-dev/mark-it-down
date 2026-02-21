# Effective Claude Code Usage

## Prompt Engineering for Code

### Be Specific
```
Bad:  "fix the bug"
Good: "fix the TypeError in src/utils/ohmsLaw.js where voltage is undefined when resistance is 0"
```

### Provide Context
```
Bad:  "add a test"
Good: "add a Jest test for the calculateVoltageDrop function covering 120V single-phase with 12 AWG copper at 100 feet"
```

### One Task at a Time
Break complex work into steps rather than asking for everything at once.

## Context Management

### Use CLAUDE.md Effectively
- Keep under ~500 lines
- Focus on what Claude can't discover by reading code
- Include build/test commands, architecture overview, conventions
- Use nested CLAUDE.md files for subdirectories

### Manage the Context Window
- `/compact` when context gets large
- `/context` to visualize usage
- Delegate research to subagents
- Move reference material to skills

### Use Plan Mode for Exploration
- `Shift+Tab` twice to enter plan mode
- Analyze before modifying
- Review the plan, then approve execution

## Workflow Patterns

### Explore, Plan, Execute
1. Ask Claude to explain unfamiliar code
2. Enter plan mode for changes
3. Review and approve the plan
4. Let Claude implement

### Test-Driven Development
1. Write or describe the test first
2. Ask Claude to implement to pass the test
3. Verify with `npm test`
4. Iterate

### Incremental Changes
1. Make small, focused changes
2. Test after each change
3. Commit working states with `/commit`
4. Build on verified foundations

## Permission Modes

| Mode | When to Use |
|------|-------------|
| Default | Normal development with review |
| Auto-accept Edits | Trusted refactoring tasks |
| Plan Mode | Exploring unfamiliar code, risky changes |

## Model Selection

| Model | Best For |
|-------|----------|
| Opus 4.6 | Complex architecture, debugging, multi-file changes |
| Sonnet 4.6 | Everyday coding, quick edits, tests |
| Haiku 4.5 | Simple lookups, formatting, quick questions |

Switch with `/model` or `Option+P`.

## Keyboard Efficiency

### Essential Shortcuts
- `Ctrl+C` — Stop and redirect Claude
- `\ + Enter` — Multiline prompts
- `Esc Esc` — Rewind mistakes
- `Ctrl+O` — See Claude's reasoning
- `Shift+Tab` — Switch permission mode

### Quick Shell Access
- Prefix with `!` for direct commands: `!git status`

## Git Workflow

### Commit Often
```
/commit          # Focused commit with message
/commit-push-pr  # Full workflow in one command
```

### Use Worktrees for Experiments
```bash
claude --worktree   # Isolated branch for risky changes
```

## Cost Optimization

- Use Haiku for simple tasks
- `/compact` to reduce token usage
- Keep prompts concise
- Use `--max-budget-usd` for limits
- Install code intelligence plugins to reduce search overhead

## Common Pitfalls

### Avoid
- Vague prompts ("make it better")
- Asking for too many changes at once
- Ignoring Claude's questions
- Skipping plan mode for complex refactors
- Never reading what Claude changed

### Do
- Review diffs before accepting
- Test after changes
- Provide error messages when debugging
- Use plan mode for unfamiliar codebases
- Commit working states frequently

## Advanced Patterns

### Headless Automation
```bash
cat error.log | claude -p "diagnose this error"
claude -p "generate CHANGELOG from git log" --output-format json
```

### MCP for External Data
Connect databases, APIs, and services for richer context.

### Hooks for Consistency
Auto-format on save, lint on edit, notify on completion.

### Agent Teams for Scale
Coordinate multiple Claude sessions for large features.

---

*Work with Claude, not against it. Clear input produces clear output.*
