# Claude Code — GitHub Features Guide

## Overview

Claude Code has deep GitHub integration through the `gh` CLI, GitHub Actions, and native git tooling. This guide covers every GitHub feature you can use from Claude Code.

---

## GitHub Pages

### What It Is
Free static website hosting directly from a GitHub repo. Your HTML/CSS/JS becomes a live site.

### URL Format
```
https://<username>.github.io/<repo-name>/
https://turbo-the-tech-dev.github.io/Electrician/
```

### Enable via CLI
```bash
# Enable Pages from main branch
gh api repos/Turbo-the-tech-dev/<repo>/pages -X POST -f source='{"branch":"main","path":"/"}'

# Enable from /docs folder
gh api repos/Turbo-the-tech-dev/<repo>/pages -X POST -f source='{"branch":"main","path":"/docs"}'

# Check Pages status
gh api repos/Turbo-the-tech-dev/<repo>/pages
```

### Deploy with GitHub Actions
```yaml
# .github/workflows/pages.yml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
permissions:
  pages: write
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with:
          path: '.'
      - uses: actions/deploy-pages@v4
        id: deployment
```

### Best Repos for Pages
- Portfolio website
- ELECTRICIAN-INDEX (calculator dashboard)
- Educational content (math, AI courses)
- Todolite (vanilla JS app)
- Any HTML repo

---

## GitHub Actions

### What It Is
Automated workflows that run on events (push, PR, schedule, manual trigger). CI/CD in your repo.

### Claude Code Review Workflow
```yaml
# .github/workflows/claude-review.yml
name: Claude Code Review
on:
  pull_request:
    types: [opened, synchronize]
permissions:
  contents: read
  pull-requests: read
  id-token: write
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

### CI Template — Node.js
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage
```

### CI Template — Python
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - run: pip install -r requirements.txt
      - run: python -m pytest --cov
```

### CI Template — Flutter
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test
```

### Manage from Claude Code
```bash
gh run list                          # List recent runs
gh run view <id>                     # View run details
gh run watch <id>                    # Watch live
gh run rerun <id>                    # Re-run failed
gh workflow list                     # List workflows
gh workflow run ci.yml               # Trigger manually
gh workflow disable ci.yml           # Disable workflow
```

---

## GitHub Issues

### Create Issues
```bash
# Simple issue
gh issue create --title "Bug: voltage drop NaN" --body "Steps to reproduce..."

# With labels and assignee
gh issue create --title "Add box fill calc" --label "enhancement" --assignee "@me"

# From a template
gh issue create --template bug_report.md
```

### Manage Issues
```bash
gh issue list                        # Open issues
gh issue list --state closed         # Closed issues
gh issue list --label bug            # By label
gh issue view 42                     # View details
gh issue close 42 --comment "Fixed in PR #45"
gh issue reopen 42
gh issue edit 42 --add-label "priority"
```

### Issue Templates
Create `.github/ISSUE_TEMPLATE/bug_report.md`:
```markdown
---
name: Bug Report
about: Report a bug
labels: bug
---

## Description
<!-- What happened? -->

## Steps to Reproduce
1.
2.
3.

## Expected Behavior
<!-- What should have happened? -->

## Environment
- OS:
- Node version:
- App version:
```

### Bulk Issue Operations
```bash
# Create issues across multiple repos
for repo in Electrician sovereign-circuit-academy Todolite; do
  gh issue create -R "Turbo-the-tech-dev/$repo" \
    --title "Add CLAUDE.md" \
    --body "Initialize Claude Code guidance file"
done

# Close all issues with a label
gh issue list --label "wontfix" --json number -q '.[].number' | while read n; do
  gh issue close "$n"
done
```

---

## Pull Requests

### Create PRs from Claude Code
```bash
# Claude Code slash command
/commit-push-pr

# Or manually
gh pr create --title "feat: add conduit fill calc" --body "## Summary
- Added conduit fill calculator
- NEC Chapter 9 Table 1 compliance
## Test plan
- [ ] Unit tests pass
- [ ] Manual calculation verified"
```

### PR Review
```bash
gh pr list                           # List open PRs
gh pr view 42                        # View PR details
gh pr diff 42                        # View changes
gh pr checks 42                      # CI status
gh pr review 42 --approve            # Approve
gh pr review 42 --request-changes --body "Fix tests"
gh pr merge 42 --squash              # Squash merge
```

### PR Templates
Create `.github/pull_request_template.md`:
```markdown
## Summary
<!-- What does this PR do? -->

## Changes
-

## Test Plan
- [ ] Tests pass
- [ ] Manual testing done

## Screenshots
<!-- If UI changes -->
```

### Claude Code Auto-Review
The Electrician repo already has this set up:
- `.github/workflows/claude.yml` — Responds to @claude mentions
- `.github/workflows/claude-code-review.yml` — Auto-reviews on PR open

---

## GitHub Releases

### Create a Release
```bash
# Tag and release
git tag v1.0.0
git push origin v1.0.0
gh release create v1.0.0 --title "v1.0.0 — First Release" --notes "## What's New
- 8 electrical calculators
- Dark mode support
- Offline capable"

# With auto-generated notes
gh release create v1.0.0 --generate-notes

# Draft release
gh release create v1.0.0 --draft --title "v1.0.0"
```

### Manage Releases
```bash
gh release list                      # List releases
gh release view v1.0.0               # View details
gh release edit v1.0.0 --draft=false # Publish draft
gh release delete v1.0.0             # Delete release
```

### Automated Release Workflow
```yaml
name: Release
on:
  push:
    tags: ['v*']
jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
      - uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
```

---

## GitHub Topics & SEO

### Add Topics to Repos
```bash
# Add topics for discoverability
gh repo edit Turbo-the-tech-dev/Electrician --add-topic "react-native,expo,electrical,nec,calculator"
gh repo edit Turbo-the-tech-dev/sovereign-circuit-academy --add-topic "flutter,dart,electrical,nec-2026,apprentice"
gh repo edit Turbo-the-tech-dev/DEATHSTAR --add-topic "cli,bash,terminal,tools"

# Bulk add topics
for repo in Electrician ELECTRICIAN-INDEX ELECTRICIAN-backup; do
  gh repo edit "Turbo-the-tech-dev/$repo" --add-topic "electrical,nec"
done
```

### Repo Descriptions
```bash
gh repo edit Turbo-the-tech-dev/Electrician --description "React Native electrical calculator app — Ohm's Law, Voltage Drop, NEC compliance"
```

---

## GitHub Stars & Social

### Star Management
```bash
# Check stars on your repos
gh api users/Turbo-the-tech-dev/repos --paginate -q '.[] | select(.stargazers_count > 0) | [.name, .stargazers_count] | @tsv'

# Star a repo
gh api user/starred/owner/repo -X PUT
```

### Profile README
The `Turbo-the-tech-dev` repo serves as your profile README. Whatever's in its `README.md` shows on your GitHub profile page.

```bash
# Edit profile
gh repo clone Turbo-the-tech-dev/Turbo-the-tech-dev
# Edit README.md
# Push changes → profile updates instantly
```

---

## GitHub API

### Direct API Access
```bash
# Get repo info
gh api repos/Turbo-the-tech-dev/Electrician

# Get all repos with details
gh api users/Turbo-the-tech-dev/repos --paginate -q '.[] | [.name, .language, .stargazers_count] | @tsv'

# Get traffic (requires push access)
gh api repos/Turbo-the-tech-dev/Electrician/traffic/views

# Get commit activity
gh api repos/Turbo-the-tech-dev/Electrician/stats/commit_activity

# Search code across repos
gh api search/code -f q="calculateVoltageDrop user:Turbo-the-tech-dev"
```

### GraphQL
```bash
# Get pinned repos
gh api graphql -f query='
{
  user(login: "Turbo-the-tech-dev") {
    pinnedItems(first: 6, types: REPOSITORY) {
      nodes {
        ... on Repository { name description stargazerCount }
      }
    }
  }
}'
```

---

## GitHub Gists

### Create Gists
```bash
# Public gist from file
gh gist create script.sh --public --desc "Useful bash script"

# Private gist
gh gist create notes.md

# Multiple files in one gist
gh gist create file1.md file2.md
```

### Manage Gists
```bash
gh gist list                         # Your gists
gh gist view <id>                    # View gist
gh gist edit <id>                    # Edit gist
gh gist delete <id>                  # Delete gist
```

---

## GitHub Codespaces

### What It Is
Cloud development environments attached to repos. Full VS Code in the browser with a Linux VM.

```bash
gh codespace create -r Turbo-the-tech-dev/Electrician
gh codespace list
gh codespace ssh -c <name>
gh codespace delete -c <name>
```

---

## GitHub Discussions

### Enable and Use
```bash
# Enable discussions on a repo (via settings)
gh repo edit Turbo-the-tech-dev/Electrician --enable-discussions

# Not yet fully supported in gh CLI — use web UI
```

---

## GitHub Projects (Kanban)

### Create Project Board
```bash
# Create a project
gh project create --owner Turbo-the-tech-dev --title "Electrician v2.0"

# List projects
gh project list --owner Turbo-the-tech-dev
```

---

## Repo Management

### Create Repos
```bash
gh repo create Turbo-the-tech-dev/new-repo --public --source=. --push
gh repo create Turbo-the-tech-dev/new-repo --private
gh repo create Turbo-the-tech-dev/new-repo --public --clone --add-readme
```

### Edit Repos
```bash
gh repo edit Turbo-the-tech-dev/repo --description "New description"
gh repo edit Turbo-the-tech-dev/repo --visibility public
gh repo edit Turbo-the-tech-dev/repo --add-topic "topic1,topic2"
gh repo edit Turbo-the-tech-dev/repo --homepage "https://example.com"
```

### Archive Repos
```bash
gh repo archive Turbo-the-tech-dev/old-repo
gh repo unarchive Turbo-the-tech-dev/old-repo
```

### Delete Repos
```bash
# Requires delete_repo scope
gh auth refresh -h github.com -s delete_repo
gh repo delete Turbo-the-tech-dev/junk-repo --yes
```

### Fork Repos
```bash
gh repo fork owner/interesting-project --clone
```

### Transfer Repos
```bash
gh api repos/Turbo-the-tech-dev/repo/transfer -X POST -f new_owner="new-org"
```

---

## Security Features

### Secret Scanning
GitHub automatically scans for leaked secrets in public repos. Alerts appear in Settings → Security.

### Dependabot
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
```

### Security Advisories
```bash
# Check for vulnerability alerts
gh api repos/Turbo-the-tech-dev/Electrician/vulnerability-alerts
```

### Code Scanning
```yaml
# .github/workflows/codeql.yml
name: CodeQL
on: [push, pull_request]
jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript
      - uses: github/codeql-action/analyze@v3
```

---

## Webhooks & Integrations

### List Webhooks
```bash
gh api repos/Turbo-the-tech-dev/Electrician/hooks
```

### Create Webhook
```bash
gh api repos/Turbo-the-tech-dev/Electrician/hooks -X POST \
  -f name="web" \
  -f config='{"url":"https://example.com/webhook","content_type":"json"}' \
  -f events='["push","pull_request"]'
```

---

## Fleet Commands — All Repos at Once

### Status of everything
```bash
gh repo list Turbo-the-tech-dev --limit 200 --json name,pushedAt,diskUsage,stargazerCount -q '.[] | [.name, .pushedAt, .diskUsage, .stargazerCount] | @tsv' | sort -k2 -r | head -20
```

### Add topics to all repos
```bash
gh repo list Turbo-the-tech-dev --limit 200 --json name -q '.[].name' | while read repo; do
  gh repo edit "Turbo-the-tech-dev/$repo" --add-topic "turbo-the-tech-dev"
done
```

### Enable Pages on all HTML repos
```bash
for repo in $(gh repo list Turbo-the-tech-dev --limit 200 --json name,primaryLanguage -q '.[] | select(.primaryLanguage.name == "HTML") | .name'); do
  gh api "repos/Turbo-the-tech-dev/$repo/pages" -X POST -f source='{"branch":"main","path":"/"}' 2>/dev/null && echo "$repo: Pages enabled" || echo "$repo: skipped"
done
```

---

*GitHub is the deployment platform. Claude Code is the engine. `gh` is the bridge.*
