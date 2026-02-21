# Claude Code — Bash Scripting Guide

## Writing Bash Scripts with Claude

Claude can write, debug, and optimize bash scripts. Just describe what you need.

## Script Creation

### Simple Script
```
"write a bash script that backs up all .md files to a backup directory"
```

### With Arguments
```
"write a script that takes a directory path and lists all git repos in it"
```

### With Error Handling
```
"write a deployment script with proper error handling and rollback"
```

## Script Patterns Claude Generates

### File Processing
```bash
#!/bin/bash
for file in *.md; do
    echo "Processing: $file"
    wc -l "$file"
done
```

### Git Automation
```bash
#!/bin/bash
# Push all repos in a directory
for dir in */; do
    if [ -d "$dir/.git" ]; then
        echo "Pushing $dir..."
        (cd "$dir" && git push)
    fi
done
```

### Conditional Logic
```bash
#!/bin/bash
if command -v node &>/dev/null; then
    echo "Node.js version: $(node --version)"
else
    echo "Node.js not installed"
    exit 1
fi
```

### Functions
```bash
#!/bin/bash
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

die() {
    log "ERROR: $1"
    exit 1
}

log "Starting deployment..."
npm run build || die "Build failed"
log "Deployment complete"
```

### Arrays and Loops
```bash
#!/bin/bash
repos=("Electrician" "Todolite" "sovereign-circuit-academy")

for repo in "${repos[@]}"; do
    echo "Checking $repo..."
    (cd "$repo" && git status --short)
done
```

### String Manipulation
```bash
#!/bin/bash
filename="my-project-v2.0.tar.gz"
name="${filename%%.*}"        # my-project-v2
ext="${filename#*.}"          # 0.tar.gz
```

### Input Validation
```bash
#!/bin/bash
if [ $# -lt 1 ]; then
    echo "Usage: $0 <directory>"
    exit 1
fi

if [ ! -d "$1" ]; then
    echo "Error: $1 is not a directory"
    exit 1
fi
```

## Debugging Scripts

Ask Claude to:
```
"debug this script — it's not finding the files"
"add set -x to trace execution"
"add error handling to this script"
```

### Debug Flags
```bash
#!/bin/bash
set -euo pipefail    # Exit on error, undefined vars, pipe failures
set -x               # Print each command before execution
```

## Claude Code + Bash Automation

### Headless Script Generation
```bash
claude -p "write a bash script that monitors disk usage and alerts if over 90%" > monitor.sh
chmod +x monitor.sh
```

### Script Review
```bash
cat deploy.sh | claude -p "review this script for bugs and security issues"
```

### Script Conversion
```
"convert this bash script to Python"
"make this script POSIX-compatible"
"add logging to this script"
```

## Termux Bash Specifics

```bash
# Termux uses bash by default
echo $SHELL    # /data/data/com.termux/files/usr/bin/bash

# Some GNU tools differ
# Use pkg to install missing tools:
pkg install coreutils findutils grep sed gawk
```

## Advanced Patterns

### Trap for Cleanup
```bash
#!/bin/bash
tmpdir=$(mktemp -d)
trap "rm -rf $tmpdir" EXIT

# Work in temp directory...
```

### Parallel Execution
```bash
#!/bin/bash
for repo in */; do
    (cd "$repo" && git pull) &
done
wait
echo "All repos updated"
```

### Here Documents
```bash
cat <<'EOF' > config.json
{
    "key": "value",
    "debug": false
}
EOF
```

### Process Substitution
```bash
diff <(ls dir1/) <(ls dir2/)
```

---

*Let Claude write your scripts, you focus on the logic.*
