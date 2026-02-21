# Claude Code — Bash Integration Guide

## How Claude Uses Bash

Claude Code executes shell commands through its Bash tool. It can run any command available in your terminal environment — build tools, package managers, system commands, and more.

## Quick Shell Access

Prefix any command with `!` in the REPL for direct execution:
```
!git status
!npm test
!ls -la
```

The output is added to Claude's context so it can reason about results.

## What Claude Runs via Bash

### Package Management
```bash
npm install / npm update / npm audit
pip install / pip freeze
gem install / bundle install
flutter pub get
cargo build
```

### Build & Dev Servers
```bash
npx expo start
npm run build
python manage.py runserver
flutter run
make
```

### Testing
```bash
npm test
pytest
flutter test
cargo test
go test ./...
```

### Git Operations
```bash
git status / git diff / git log
git add / git commit / git push
gh pr create / gh issue list
```

### System Commands
```bash
ls / pwd / mkdir / cp / mv
chmod / chown
curl / wget
tar / zip / unzip
ps / kill / top
```

## Background Tasks

Run long commands in the background with `Ctrl+B`:
```
npm run build       # Then press Ctrl+B to background it
```

Or from the CLI:
```bash
claude -p "run the test suite" &
```

## Bash Scripting with Claude

Ask Claude to write and execute scripts:

### One-Liners
```
"find all files larger than 10MB"
"count lines of code by language"
"list all TODO comments in the project"
```

### Multi-Step Scripts
```
"write a script to backup all git repos to ~/backups"
"create a deployment script that builds, tests, and pushes"
```

### Pipes and Chains
Claude can build complex pipelines:
```bash
git log --oneline | head -20
find . -name "*.js" -exec wc -l {} + | sort -rn | head -10
curl -s api.example.com | jq '.data[]'
```

## Permission Handling

### Default Mode
Claude asks before running each command. You see the command and approve/deny.

### Auto-Accept
Configure trusted commands in `.claude/settings.json`:
```json
{
  "permissions": {
    "allow": [
      "Bash(npm test*)",
      "Bash(git status)",
      "Bash(git diff*)",
      "Bash(git log*)",
      "Bash(ls*)",
      "Bash(pwd)"
    ]
  }
}
```

### Dangerous Commands
Claude will always confirm before running:
- `rm -rf`
- `git push --force`
- `git reset --hard`
- Commands that modify system files
- Commands that send data externally

## Environment Variables

Claude can access environment variables in your shell:
```bash
echo $PATH
echo $HOME
echo $ANTHROPIC_API_KEY    # Claude won't expose this
```

Set variables for Claude's session:
```bash
export MY_VAR=value
claude    # Claude can now access $MY_VAR
```

## Tool Priority

Claude prefers dedicated tools over Bash when available:

| Task | Use | Not |
|------|-----|-----|
| Read files | `Read` tool | `cat`, `head`, `tail` |
| Edit files | `Edit` tool | `sed`, `awk` |
| Create files | `Write` tool | `echo >`, heredoc |
| Find files | `Glob` tool | `find`, `ls` |
| Search content | `Grep` tool | `grep`, `rg` |
| Shell commands | `Bash` tool | — |

Bash is reserved for commands that genuinely need shell execution.

## Termux-Specific Bash

In Termux/proot, some commands differ:

```bash
# Package management
pkg install <package>       # Termux native
apt install <package>       # Inside proot-distro

# Storage access
ls ~/storage/shared/        # Phone storage (Termux)
ls /sdcard/                 # Not available in proot

# Process management
termux-wake-lock            # Prevent sleep (Termux only)
```

## Scripting Best Practices with Claude

1. **Be specific** — "run npm test for the ohmsLaw module" not "test it"
2. **Check first** — Ask Claude to `ls` or `git status` before destructive operations
3. **Use flags** — Specify `--dry-run` when available for preview
4. **Chain carefully** — Use `&&` for dependent commands, `;` for independent
5. **Capture output** — Claude reads command output and acts on it

## Common Patterns

### Debug Loop
```
"run the tests, if they fail, fix the code and run again"
```

### Build and Verify
```
"build the project and show any warnings"
```

### Search and Replace
```
"find all files importing oldModule and update to newModule"
```

### Health Check
```
"check disk space, memory usage, and running processes"
```

---

*Your terminal, supercharged with AI understanding.*
