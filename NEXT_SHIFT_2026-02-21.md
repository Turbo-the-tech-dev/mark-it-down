# Next Shift Instructions

**Timestamp:** 2026-02-21
**From:** Current shift
**Priority:** Medium

## Task: Clean Up The Galaxy

The `archive/__The_Galaxy__/` directory was moved from Termux home (`/data/data/com.termux/files/home/__The_Galaxy__/`). It contains a large mix of files and subdirectories that need triage.

### What's in there:
```
archive/__The_Galaxy__/
├── __CLONE_WARS__/          # Only __TEMPLATES__ remains (conflict with existing)
├── DEATHSTAR/               # Bash CLI tool suite
├── ELECTRICIAN-BLACKHAT-PYTHON/
├── IMPERIAL_INTELLIGENCE_FORGE/
├── QWEN_COPY_TO_SANDBOX/
├── QWEN_FORCE/
├── SANDBOX_V2/
├── Templated/
├── Templates/
├── __EWOKS__/
├── __GOOD_HUSTLE_BAD_HUSTLE__/
├── __QWEN_Init__01__v1__/
├── __REPORTS__/
├── __TEST__/
├── __Turbo-the-tech-dev__/
├── __YODA_MASTER__/
├── __files__/
├── __nano__/
├── _sh_2/
├── electrician-interview-simulator/
├── gz/, html/, json/, log/, md/, sh/, txt/, ~/
├── node_modules/            # DELETE — stale dependencies
├── Various .md files (GALAXY_INDEX, REPOS, GITHUB_REPOS, etc.)
├── package.json / package-lock.json
└── storage/
```

### Action Items:
1. **Delete `node_modules/`** — Stale, takes up space
2. **Review each subdirectory** — Decide: move to `apps/`, `repos/`, or delete
3. **Check for duplicates** — Some dirs may duplicate content already in `apps/` or `repos/`
4. **Handle `__CLONE_WARS__/__TEMPLATES__`** — Merge with `archive/__TEMPLATES__/` or discard
5. **Clean up loose files** — Sort `.md`, `.json`, `.sh` files into `docs/` or `scripts/`
6. **Delete empty/test dirs** — `__TEST__/`, `2/`, `~/`
7. **Update MASTER-INDEX.md** if any new repos are created

### Also check:
- `archive/Turbo-Repos-termux/` — May duplicate `apps/Turbo-Repos/`
- `archive/__TEMPLATES__/` vs `archive/__templates__/` vs `archive/templates/` — Three template dirs, likely duplicates
- `archive/__VADER_OPS__/` — Determine if active or archive

### Done this shift:
- Moved everything from Termux home to `/root/`
- Organized into `apps/`, `repos/`, `guides/`, `academy/`, `docs/`, `scripts/`, `archive/`
- Created 19 Claude Code guide markdown files
- Created root CLAUDE.md and pushed to GitHub
- Added MASTER-INDEX.md to Electrician, sovereign-circuit-academy, Todolite, Todolite-Ruby repos
- Created Todolite-Ruby GitHub repo

---

*"The Galaxy needs a cleanup. Start with node_modules — always start with node_modules."*
