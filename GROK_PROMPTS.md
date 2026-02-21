# 10 Grok / Super Grok Prompts — The Battering Ram

> Feed these to Grok to align with our goals and produce assets for each repo.

---

## Prompt 1: GitHub Ecosystem Audit
```
I have 171 GitHub repos under @Turbo-the-tech-dev. 150 public, 21 private. Created in 19 days. The ecosystem covers: electrical engineering (NEC compliance calculators, 50+ ELECTRICIAN-* repos), educational content (math, AI/ML, computer science), security tools (honeypot monitor, password analyzers), and coding projects (React Native, Flutter, Python, Ruby, Shell).

Analyze this portfolio and give me:
1. A consolidation strategy — which repos should merge?
2. A prioritization matrix — which repos have the most impact potential?
3. A monetization analysis — what could generate revenue?
4. A growth strategy — how to get from 6 followers to 1,000
5. Top 10 repos to focus on for maximum portfolio impact
```

## Prompt 2: Electrician App Feature Roadmap
```
I'm building an electrical calculator app (React Native + Expo SDK 54) with 8 calculators: Ohm's Law, Voltage Drop, Ampere's Law, Voltage Divider, Residential Wiring, Transformers, Ladder Logic, Conduit Fill. It runs on Termux (Android, no native build tools).

Create a detailed v2.0 and v3.0 feature roadmap including:
- 10 new calculators to add (with NEC article references)
- Offline mode architecture
- Study/quiz feature for apprentices
- Push notification for NEC code updates
- Monetization strategy (free vs pro tier)
- Expo EAS Build deployment pipeline
```

## Prompt 3: NEC 2026 Content Generator
```
Generate comprehensive NEC 2026 reference content for these articles:
- Article 210: Branch Circuits
- Article 220: Branch-Circuit, Feeder, and Service Load Calculations
- Article 240: Overcurrent Protection
- Article 250: Grounding and Bonding
- Article 310: Conductors for General Wiring
- Article 314: Outlet, Device, Pull, and Junction Boxes

For each article: summary, key tables, common calculations, exam-style practice questions, and real-world application examples. Format as markdown files I can add to my repos.
```

## Prompt 4: Security Hardening Playbook
```
I have repos containing: Python security scanners, a honeypot monitor, password strength analyzers, a prompt injection research repo, and a blackhat python study repo. All on public GitHub under an educational context.

Create a complete security hardening playbook:
1. Which repos need disclaimers/legal notices?
2. What should be public vs private?
3. How to add responsible disclosure policies
4. Security headers and best practices for any web-facing tools
5. A threat model for the entire GitHub account
6. Automated security scanning workflow (GitHub Actions)
```

## Prompt 5: Portfolio Website Generator
```
Generate a complete portfolio website (HTML/CSS/JS, no framework) for a developer with:
- 171 GitHub repos across electrical engineering, AI/ML, math, security, and coding
- Key projects: Electrician (React Native calculator app), Sovereign Circuit Academy (NEC training), DEATHSTAR (CLI tools)
- Skills: JavaScript, Python, React Native, Flutter, Ruby, Shell, Git
- Theme: Professional with subtle Star Wars references
- Sections: Hero, Featured Projects, Skills, GitHub Stats, Contact
- Must work on GitHub Pages
- Include a repo browser that pulls from GitHub API

Generate all files: index.html, style.css, script.js
```

## Prompt 6: CI/CD Pipeline Templates
```
Create GitHub Actions workflow templates for these project types in my ecosystem:
1. React Native + Expo (lint, test, EAS build)
2. Python scripts (lint with ruff, test with pytest)
3. Flutter/Dart (analyze, test, build)
4. Shell scripts (shellcheck, test)
5. Markdown documentation (markdownlint, link check)
6. HTML/CSS/JS static sites (validate, deploy to GitHub Pages)

Each workflow should: run on push/PR, cache dependencies, report coverage, and auto-deploy where applicable. Include reusable workflow patterns.
```

## Prompt 7: Educational Curriculum Builder
```
I have educational repos covering: AI fundamentals, ML fundamentals, LLM fundamentals, prompt engineering (basic + advanced), generative AI, human-AI collaboration, computer science AI, math fundamentals, college bridge, concrete mathematics.

Create a structured 12-week self-paced curriculum that:
- Orders these repos into a logical learning path
- Adds weekly objectives and assessments
- Creates checkpoint quizzes (5 questions per module)
- Includes project-based assignments
- Maps to industry certifications where applicable
- Generates a completion certificate template
```

## Prompt 8: CLI Tool Enhancement
```
I have a CLI tool called 'turbo' (bash script) that manages my workspace with commands: status, push, pull, list, guides, test, size, cleanup, backup, index, shift.

Enhance it with:
1. A fleet health dashboard (ASCII art with color)
2. Per-repo commands (turbo repo <name> <action>)
3. Team management (turbo team <name> status)
4. Automated report generation (turbo report --weekly)
5. Integration with gh CLI for issue/PR management
6. Parallel execution for faster fleet operations
7. Colorized output with progress bars
8. Configuration file support (~/.turborc)
9. Plugin system for custom commands
10. Auto-update mechanism
```

## Prompt 9: Repo Consolidation Plan
```
I have these duplicate/overlapping repos that need consolidation:
- ELECTRICIAN, Electrician, ELECTRICIAN-backup, electrician, ELECTRICIAN-1 through ELECTRICIAN-10
- TODOLITE, Todolite, Todolite-Ruby
- __TEMPLATES__, __templates__, templates
- DEV, DEV_TYPESCRIPT
- dotfiles, Dot_files, dot-turbo-the-tech-dev
- ELECTRICIAN-md, ELECTRICIAN-TXT, ELECTRICIAN-DOTFILES

Create a detailed consolidation plan:
1. Which repos to merge into which
2. Migration scripts for each merge
3. Redirect strategy (GitHub repo descriptions pointing to canonical)
4. Archive strategy for deprecated repos
5. Final target state (how many repos should remain)
6. Naming convention going forward
```

## Prompt 10: Asset Generation Sprint
```
For each of these 10 key repos, generate specific assets:

1. **Electrician** — App Store description, feature screenshots descriptions, marketing copy
2. **sovereign-circuit-academy** — Course syllabus, module descriptions, prerequisite list
3. **DEATHSTAR** — CLI tool documentation, installation guide, demo GIF script
4. **Todolite** — Landing page copy, feature comparison table
5. **yoda-master-scripts** — Script documentation, usage examples
6. **WIRESHARK-ACADEMY** — Lab exercise descriptions, packet analysis tutorials
7. **awesome list repos** — Contribution guidelines, curation criteria
8. **SANDBOX** — Architecture documentation, deployment guide
9. **Project-Chimera** — Project brief, technical specification
10. **Turbo-the-tech-dev (profile)** — Professional bio, pinned repo descriptions, profile README

For each asset, generate the content in markdown format ready to commit.
```

---

*"Give Grok the battering ram. Let him produce."*
