# Claude Code — GitHub CLI (gh) Integration Guide

## Overview

Claude Code uses the `gh` CLI for all GitHub operations — PRs, issues, releases, and API calls. This is the preferred method over raw API calls or web URLs.

## Prerequisites

```bash
# Install gh
pkg install gh          # Termux
apt install gh          # Ubuntu/Debian
brew install gh         # macOS

# Authenticate
gh auth login
```

## Pull Requests

### Create PR
```bash
gh pr create --title "feat: add calculator" --body "## Summary\n- Added new calculator"
```

### View PR
```bash
gh pr view 42                    # View PR details
gh pr view 42 --web             # Open in browser
gh pr diff 42                   # View PR diff
gh pr checks 42                 # View CI status
```

### List PRs
```bash
gh pr list                      # Open PRs
gh pr list --state merged       # Merged PRs
gh pr list --author @me         # Your PRs
```

### Review PR
```bash
gh pr review 42 --approve
gh pr review 42 --request-changes --body "Fix the tests"
gh pr review 42 --comment --body "Looks good overall"
```

### Merge PR
```bash
gh pr merge 42 --merge          # Merge commit
gh pr merge 42 --squash         # Squash and merge
gh pr merge 42 --rebase         # Rebase and merge
```

### PR Comments
```bash
gh api repos/OWNER/REPO/pulls/42/comments    # View comments
gh pr comment 42 --body "Updated the tests"  # Add comment
```

## Issues

### Create Issue
```bash
gh issue create --title "Bug: NEC table lookup" --body "Description here"
gh issue create --label bug --assignee @me
```

### View & List
```bash
gh issue view 10                # View issue
gh issue list                   # Open issues
gh issue list --label bug       # Filter by label
gh issue list --assignee @me    # Your issues
```

### Close/Reopen
```bash
gh issue close 10
gh issue reopen 10
gh issue close 10 --comment "Fixed in PR #42"
```

## Repositories

### Create Repo
```bash
gh repo create my-project --public --source=. --push
gh repo create my-project --private
gh repo create org/repo --clone
```

### Clone
```bash
gh repo clone owner/repo
gh repo clone owner/repo -- --depth 1    # Shallow clone
```

### View & List
```bash
gh repo view                    # Current repo
gh repo view owner/repo         # Specific repo
gh repo list                    # Your repos
gh repo list owner              # Org's repos
```

### Fork
```bash
gh repo fork owner/repo
gh repo fork owner/repo --clone
```

## Releases

```bash
gh release create v1.0.0 --title "v1.0.0" --notes "Release notes"
gh release list
gh release view v1.0.0
gh release download v1.0.0
```

## GitHub Actions

```bash
gh run list                     # List workflow runs
gh run view 12345               # View run details
gh run watch 12345              # Watch live
gh run rerun 12345              # Re-run workflow
gh workflow list                # List workflows
gh workflow run ci.yml          # Trigger workflow
```

## GitHub API

For anything not covered by built-in commands:

```bash
# GET request
gh api repos/owner/repo

# POST request
gh api repos/owner/repo/issues -f title="Bug" -f body="Details"

# GraphQL
gh api graphql -f query='{ viewer { login } }'

# Paginated results
gh api repos/owner/repo/commits --paginate

# JSON output with jq
gh api repos/owner/repo/pulls | jq '.[].title'
```

## Authentication

```bash
gh auth status                  # Check auth status
gh auth login                   # Interactive login
gh auth login --with-token      # Token-based login
gh auth refresh                 # Refresh credentials
gh auth logout                  # Sign out
```

## Configuration

```bash
gh config set editor vim
gh config set prompt disabled
gh config set git_protocol ssh
```

## How Claude Code Uses gh

When you ask Claude to:
- **"Create a PR"** — Runs `gh pr create` with generated title/body
- **"Check CI status"** — Runs `gh pr checks` or `gh run list`
- **"Review PR #42"** — Runs `gh pr view` and `gh pr diff`
- **"Create a repo"** — Runs `gh repo create`
- **"Close issue #10"** — Runs `gh issue close`
- **"View comments"** — Runs `gh api` for PR/issue comments

## Useful Aliases

Add to `.bashrc`:
```bash
alias prc='gh pr create'
alias prl='gh pr list'
alias prv='gh pr view'
alias prd='gh pr diff'
alias il='gh issue list'
alias ic='gh issue create'
```

---

*GitHub operations without leaving the terminal.*
