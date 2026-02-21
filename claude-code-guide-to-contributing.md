# Claude Code — Guide to Contributing

## Overview

Claude Code is open source. The repository is at [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code). Contributions are welcome for bug fixes, features, documentation, and plugins.

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- A Claude API key or Claude for Teams/Enterprise account
- Git

### Clone & Setup
```bash
git clone https://github.com/anthropics/claude-code.git
cd claude-code
npm install
```

### Build
```bash
npm run build
```

### Run Locally
```bash
npm start
# or link globally
npm link
claude
```

### Run Tests
```bash
npm test
npm test -- --watch           # Watch mode
npm test -- --coverage        # Coverage report
```

## Contribution Areas

### Bug Fixes
1. Check existing issues on GitHub
2. Reproduce the bug locally
3. Write a failing test
4. Fix and verify
5. Submit PR with test

### Features
1. Open an issue first to discuss the approach
2. Reference the issue in your PR
3. Include tests and documentation
4. Follow existing code patterns

### Documentation
- Fix typos and clarify existing docs
- Add examples and tutorials
- Improve CLAUDE.md templates
- Write plugin/skill documentation

### Plugins & Skills
- Create reusable skills in `.claude/skills/`
- Build MCP server integrations
- Share hooks and automation scripts
- Publish to plugin marketplaces

## Code Standards

### Commit Messages
Use conventional commits:
```
feat: add voltage drop calculator
fix: correct NEC table lookup for 14 AWG
docs: update README with build instructions
test: add edge cases for ohmsLaw utility
refactor: extract shared validation logic
```

### Code Style
- Follow existing patterns in the codebase
- Use TypeScript where applicable
- Write meaningful variable and function names
- Keep functions small and focused

### Testing
- Write unit tests for all new utilities
- Test edge cases and error paths
- Use descriptive test names
- Mock external dependencies

## Pull Request Process

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Make changes with tests
4. Run the full test suite
5. Push and open a PR against `main`
6. Fill out the PR template
7. Respond to review feedback

### PR Checklist
- [ ] Tests pass locally
- [ ] New code has test coverage
- [ ] Documentation updated if needed
- [ ] Commit messages follow conventions
- [ ] No secrets or credentials committed
- [ ] Changes are focused (one concern per PR)

## Reporting Issues

### Bug Reports
Include:
- Claude Code version (`/version`)
- OS and terminal
- Steps to reproduce
- Expected vs actual behavior
- Debug log (`/debug`)

### Feature Requests
Include:
- Use case description
- Proposed behavior
- Alternative approaches considered

### Security Issues
Report security vulnerabilities to: https://github.com/anthropics/claude-code/security

## Community

- GitHub Issues: Bug reports and feature requests
- GitHub Discussions: Questions and ideas
- Follow [@AnthropicAI](https://twitter.com/AnthropicAI) for updates

---

*Every contribution makes Claude Code better for everyone.*
