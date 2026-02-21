# Dev Workflow — Turbo-the-tech-dev

**Environment:** Termux → proot-distro Ubuntu → /root/
**Tools:** Claude Code, Git, gh CLI, turbo CLI, Node.js, Python, Flutter

---

## Daily Startup

```bash
# 1. Enter proot
proot-distro login ubuntu

# 2. Wake lock (prevents Android killing session)
# Run in Termux BEFORE proot: termux-wake-lock

# 3. Check fleet status
turbo status

# 4. Read shift instructions
turbo shift

# 5. Start Claude Code
claude
```

## Development Cycle

```
┌─────────────┐
│  Pick Task  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Branch Off  │  git checkout -b feat/task-name
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Develop   │  Claude Code: "implement X"
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    Test     │  npm test / pytest / flutter test
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Commit    │  /commit (conventional commits)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Push + PR  │  /commit-push-pr
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Merge     │  gh pr merge --squash
└──────┬──────┘
       │
       ▼
       ● Done → Pick next task
```

## Quick Reference

| Action | Command |
|--------|---------|
| Start coding | `claude` |
| Check all repos | `turbo status` |
| Push everything | `turbo push` |
| Pull everything | `turbo pull` |
| Run tests | `turbo test Electrician` |
| Disk usage | `turbo size` |
| Clean caches | `turbo cleanup` |
| List guides | `turbo guides` |
| View index | `turbo index` |

## Git Flow

```
main ──────────────────────────────── production
  └── feat/new-calc ──── develop ──── merge back
  └── fix/voltage-bug ── hotfix ───── merge back
  └── docs/readme ────── docs ─────── merge back
```

### Branch Naming
```
feat/   — new features
fix/    — bug fixes
docs/   — documentation
test/   — test additions
refactor/ — code cleanup
chore/  — maintenance
```

### Commit Format
```
feat: add conduit fill calculator
fix: correct voltage drop for 3-phase
docs: update MASTER-INDEX with new repos
test: add edge cases for ohmsLaw
refactor: extract shared validation
chore: update dependencies
```

## Project-Specific Workflows

### Electrician App (React Native)
```bash
cd /root/apps/Turbo-Repos/Electrician
npm install                          # First time only
npm test                             # Run tests
npm test -- tests/ohmsLaw.test.js    # Single test
npm test -- --coverage               # Coverage report
npx expo start                       # Dev server (scan QR with Expo Go)
```

**Adding a calculator:**
1. `src/utils/yourCalc.js` — Pure calculation function
2. `tests/yourCalc.test.js` — Jest tests (CommonJS require)
3. `src/screens/YourCalcScreen.js` — React Native UI
4. Add route in `App.js`
5. Add card in `HomeScreen.js` CALCULATORS array

### Sovereign Circuit Academy (Python)
```bash
cd /root/apps/sovereign-circuit-academy
python3 imperial_load_audit_v3.py    # Run load auditor
python3 box_fill_calculator.py       # Box fill calc
python3 manual_j_thermal.py          # Manual J calc
```

### Vader Academy (Flutter)
```bash
cd /root/apps/sovereign-circuit-academy/vader-academy-app
flutter pub get
flutter test
flutter run
```

### Todolite (Vanilla JS)
```bash
cd /root/apps/Todolite
# No build step — open index.html in browser
npx serve .                          # Local server
```

## Claude Code Workflow

### Explore → Plan → Execute
```
1. "explain the architecture of this project"    # Understand
2. Shift+Tab → Plan Mode                          # Plan
3. Review plan → Approve                           # Approve
4. Claude implements                               # Execute
5. npm test                                        # Verify
6. /commit                                         # Ship
```

### Useful Patterns
```
"fix the failing test in tests/voltageDrop.test.js"
"add a new calculator for [NEC article]"
"review this file for security issues"
"refactor this to use the shared component pattern"
"create tests for src/utils/newCalc.js"
```

### Model Selection
| Task | Model | Why |
|------|-------|-----|
| Complex architecture | Opus | Deep reasoning |
| Everyday coding | Sonnet | Fast + capable |
| Quick lookups | Haiku | Cheap + fast |

Switch: `/model` or `Option+P`

### Context Management
```
/compact              # When context gets large
/context              # Visualize usage
/continue             # Resume last session
Esc + Esc             # Rewind mistakes
```

## Multi-Repo Operations

### Push all active repos
```bash
turbo push
```

### Status check across fleet
```bash
turbo status
```

### Mass operations (Ewok deployment)
```bash
# Clone all repos locally
gh repo list Turbo-the-tech-dev --limit 200 --json name,sshUrl -q '.[].sshUrl' | xargs -P 4 -I {} git clone {}

# Add file to all repos
for dir in /root/apps/*/; do
  [ -d "$dir/.git" ] && (cd "$dir" && cp /root/MASTER-INDEX.md . && git add MASTER-INDEX.md && git commit -m "docs: add MASTER-INDEX" && git push)
done
```

## End of Session

```bash
# 1. Commit any uncommitted work
turbo status                    # Check for changes
cd /root/apps/<project>
git add -A && git commit -m "wip: end of session"

# 2. Push everything
turbo push

# 3. Write shift notes
cat > /root/docs/NEXT_SHIFT_$(date +%Y-%m-%d).md << 'EOF'
# Next Shift Instructions
## Done
- ...
## TODO
- ...
EOF

# 4. Exit
exit                            # Exit proot
termux-wake-unlock              # Release wake lock
```

## Weekly Rhythm

| Day | Focus |
|-----|-------|
| Mon | Feature development (Green Team) |
| Tue | Testing + bug fixes (Dev Team) |
| Wed | Documentation (Yellow Team) |
| Thu | Security audit (Red + Blue Teams) |
| Fri | Code review + cleanup (White + Grey Teams) |
| Sat | Fleet operations (Kylo + Ewoks) |
| Sun | Planning + Grok prompts |

## Directory Map

```
/root/
├── apps/           ← YOU CODE HERE
│   ├── Turbo-Repos/Electrician/    # Main app
│   ├── sovereign-circuit-academy/  # Python + Flutter
│   ├── Todolite/                   # Vanilla JS
│   └── Todolite-Ruby/              # Ruby
├── teams/          ← TASK TRACKING
├── guides/         ← REFERENCE DOCS
├── scripts/        ← AUTOMATION (turbo CLI)
├── docs/           ← NOTES + SHIFT LOGS
├── grok-tasks/     ← GROK ASSIGNMENTS
├── repos/          ← CLONED REFERENCES
├── academy/        ← EDUCATIONAL CONTENT
└── archive/        ← OLD STUFF (Galaxy, templates)
```

---

*Open terminal. Start Claude. Ship code. Repeat.*
