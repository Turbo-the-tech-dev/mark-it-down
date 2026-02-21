# Claude Code — JSON Guide

## Working with JSON in Claude Code

Claude can create, parse, transform, validate, and query JSON files natively.

## Creating JSON

```
"create a package.json for a React Native Expo project"
"generate a tsconfig.json with strict mode"
"write a JSON schema for a user profile"
```

## Reading & Analyzing JSON

Claude reads JSON with the Read tool and understands structure:
```
"read package.json and list all dependencies"
"what scripts are defined in package.json?"
"find all JSON files with a 'version' field"
```

## Transforming JSON

```
"convert this JSON array to a markdown table"
"merge these two JSON configs"
"flatten this nested JSON structure"
"add a new field to all objects in this array"
```

## JSON in Claude Code Configuration

### .claude/settings.json
```json
{
  "permissions": {
    "allow": [
      "Bash(npm test*)",
      "Bash(git status)"
    ],
    "deny": []
  }
}
```

### .mcp.json (MCP Server Config)
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

### app.json (Expo)
```json
{
  "expo": {
    "name": "Electrician",
    "slug": "electrician",
    "version": "1.0.0",
    "sdkVersion": "54.0.0"
  }
}
```

### keybindings.json
```json
[
  {
    "key": "ctrl+s",
    "action": "submit"
  }
]
```

## JSON Output from Claude Code

### Headless JSON Output
```bash
claude -p "list all functions in src/utils/" --output-format json
```

### Schema-Validated Output
```bash
claude -p "extract API endpoints" --json-schema '{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "method": {"type": "string"},
      "path": {"type": "string"}
    },
    "required": ["method", "path"]
  }
}'
```

## JSON Processing with jq

Claude can use jq through Bash:
```bash
cat data.json | jq '.users[] | .name'
cat package.json | jq '.dependencies | keys'
gh api repos/owner/repo | jq '.stargazers_count'
```

## Common JSON Tasks

### Validate JSON
```
"check if config.json is valid JSON"
```

### Pretty Print
```
"format this minified JSON"
```

### Compare JSON Files
```
"diff config.json and config.backup.json"
```

### Extract Data
```
"extract all email addresses from users.json"
"get the version from package.json"
```

### Convert Formats
```
"convert this JSON to YAML"
"convert this CSV to JSON"
"convert this JSON to a markdown table"
```

## JSON Best Practices

1. **Use schema validation** for structured output
2. **Pretty print** for readability in version control
3. **Don't commit** sensitive values (API keys, tokens)
4. **Use environment variables** in config files where supported
5. **Validate** JSON before using in production

---

*JSON is Claude Code's native data language.*
