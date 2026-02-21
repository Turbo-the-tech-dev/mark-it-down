# Claude Code — Git Integration Guide

## Built-in Git Awareness

Claude Code understands your git context automatically:
- Current branch and status
- Staged and unstaged changes
- Commit history
- Remote tracking

## Common Git Workflows

### Committing
```
/commit                    # Claude analyzes changes, drafts message, commits
/commit-push-pr            # Commit + push + open PR in one step
```

Or ask naturally:
```
"commit these changes"
"commit with message: fix voltage drop calculation"
```

### Branching
```
"create a new branch called feat/conduit-fill"
"switch to the main branch"
"merge feat/conduit-fill into main"
```

### Reviewing Changes
```
"show me what changed since last commit"
"diff this branch against main"
"summarize all commits on this branch"
```

### Pull Requests
```
"create a PR for this branch"
"review PR #42"
"list open PRs"
```

## Git Worktrees

Isolated working directories for parallel work:

```bash
claude --worktree          # Start in a new worktree
claude -w                  # Short flag
```

Each worktree gets:
- Its own branch
- Separate working directory
- Independent file changes
- Auto-cleanup on session exit

### Use Cases
- Experiment without affecting main branch
- Work on multiple features simultaneously
- Safe refactoring with easy rollback

## Git Commands Claude Uses

Claude executes standard git commands through Bash:

```bash
git status                 # Check working tree
git diff                   # View changes
git log --oneline          # Recent history
git add <files>            # Stage specific files
git commit -m "message"    # Create commit
git push                   # Push to remote
git pull                   # Fetch and merge
git branch                 # List branches
git checkout -b <name>     # Create branch
git merge <branch>         # Merge branches
git stash                  # Stash changes
git tag <name>             # Create tags
```

## Safety Rules

Claude follows strict git safety:

### Will NOT do without explicit request:
- `git push --force` — Can overwrite remote history
- `git reset --hard` — Discards uncommitted work
- `git checkout .` / `git restore .` — Reverts all changes
- `git clean -f` — Deletes untracked files
- `git branch -D` — Force-deletes branches
- `--no-verify` — Skip pre-commit hooks
- Amend commits (creates new commits instead)

### Will always:
- Stage specific files (not `git add -A`)
- Create NEW commits after hook failures
- Use HEREDOC for multi-line commit messages
- Include `Co-Authored-By` when committing

## Commit Message Style

Claude uses conventional commits:
```
feat: add conduit fill calculator
fix: correct NEC table lookup for 14 AWG
docs: update MASTER-INDEX with new repos
test: add edge cases for voltage drop
refactor: extract shared validation logic
chore: update dependencies
```

## PR Workflow

### Creating PRs
```
"create a PR with a summary of changes"
```

Claude will:
1. Check all commits on the branch
2. Analyze the full diff against base
3. Draft title and description
4. Push if needed
5. Create PR via `gh pr create`

### PR Format
```markdown
## Summary
- Bullet points of changes

## Test plan
- [ ] Testing checklist

Generated with Claude Code
```

### Reviewing PRs
```
"review PR #42 for security issues"
"summarize the changes in PR #42"
"check PR #42 for NEC compliance"
```

## Git + Session Management

```bash
claude --from-pr 42        # Resume session linked to PR #42
claude -r "auth-refactor"  # Resume by session name
```

Sessions can be filtered by branch in the session picker (press `B`).

## .gitignore Best Practices

Claude will warn about committing:
- `.env` files
- `credentials.json`
- API keys or tokens
- Large binary files

## Multi-Repo Workflows

For workspaces with multiple repos:
```bash
# Always cd into the repo first
cd Turbo-Repos/Electrician && git status
cd sovereign-circuit-academy && git push
```

Use `MASTER-INDEX.md` to track all repos.

---

*Git workflows made conversational.*
