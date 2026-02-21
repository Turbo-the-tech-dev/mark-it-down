# Claude Code — Headless Mode

## What is Headless Mode?

Headless mode runs Claude Code non-interactively via the `-p` (print) flag. No REPL, no prompts — just input, processing, and output. Perfect for scripts, CI/CD, and automation.

## Basic Usage

```bash
# Simple query
claude -p "explain this project"

# Pipe input
cat error.log | claude -p "diagnose this error"
cat src/utils/ohmsLaw.js | claude -p "find bugs in this code"

# File processing
claude -p "generate unit tests for src/utils/voltageDrop.js"
```

## Output Formats

### Plain Text (default)
```bash
claude -p "summarize this project"
```

### JSON
```bash
claude -p "list all TODO comments" --output-format json
```

### Stream JSON
```bash
claude -p "refactor this function" --output-format stream-json
```

### Schema-Validated JSON
```bash
claude -p "extract API endpoints" --json-schema '{"type":"array","items":{"type":"object","properties":{"method":{"type":"string"},"path":{"type":"string"}}}}'
```

## CI/CD Integration

### GitHub Actions
```yaml
- name: Code Review
  run: |
    claude -p "review the changes in this PR for security issues" \
      --max-turns 5 \
      --max-budget-usd 0.50
```

### GitLab CI
```yaml
review:
  script:
    - git diff main | claude -p "review these changes"
```

### Pre-Commit Hook
```bash
#!/bin/bash
staged=$(git diff --cached)
echo "$staged" | claude -p "check for security issues, respond PASS or FAIL with reason"
```

## Automation Scripts

### Batch File Processing
```bash
for file in src/utils/*.js; do
  claude -p "add JSDoc comments to $file"
done
```

### Changelog Generation
```bash
git log --oneline v1.0..HEAD | claude -p "generate a changelog grouped by type"
```

### Code Migration
```bash
find . -name "*.jsx" | while read f; do
  claude -p "convert $f from class components to functional components with hooks"
done
```

### Dependency Audit
```bash
cat package.json | claude -p "identify outdated or vulnerable dependencies"
```

## Flags for Headless Mode

```
-p, --print                     # Enable headless mode
--output-format text|json|stream-json
--json-schema <schema>          # Validate output against schema
--max-turns <n>                 # Limit processing turns
--max-budget-usd <n>            # Cost cap
--model <name>                  # Choose model
--system-prompt "text"          # Custom system prompt
--allowedTools <tools>          # Pre-approve tools
--verbose                       # Detailed output
--dangerously-skip-permissions  # Skip all prompts
```

## Continuing Conversations

```bash
# Start a task
claude -p "analyze the test coverage gaps"

# Continue with follow-up
claude -c -p "now generate tests for the gaps you found"
```

## Piping Patterns

```bash
# Chain with other tools
claude -p "generate SQL schema" | psql mydb

# Process structured data
curl -s api.example.com/data | claude -p "summarize this JSON"

# Multi-step pipeline
cat requirements.txt | claude -p "check for security advisories" --output-format json | jq '.vulnerabilities'
```

## Error Handling in Scripts

```bash
result=$(claude -p "fix the linting errors in src/" 2>&1)
if [ $? -eq 0 ]; then
  echo "Fixed successfully"
else
  echo "Error: $result"
fi
```

## Best Practices

1. **Set cost limits** — Always use `--max-budget-usd` in automation
2. **Limit turns** — Use `--max-turns` to prevent runaway loops
3. **Use JSON output** — For programmatic consumption
4. **Pin the model** — Use `--model` for consistent behavior
5. **Log output** — Capture results for debugging
6. **Test locally first** — Before deploying to CI/CD

---

*Headless mode turns Claude Code into a scriptable AI engine.*
