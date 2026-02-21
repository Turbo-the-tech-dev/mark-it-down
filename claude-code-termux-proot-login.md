# Claude Code — Termux proot-distro Login Guide

## What is proot-distro?

proot-distro lets you run full Linux distributions (Ubuntu, Debian, Fedora, etc.) inside Termux without root access. Claude Code runs more reliably in a proot environment because it provides a standard Linux filesystem layout.

## Quick Start

### Install proot-distro
```bash
pkg update && pkg upgrade -y
pkg install proot-distro
```

### Install a Distribution
```bash
# Ubuntu (recommended)
proot-distro install ubuntu

# Other options
proot-distro install debian
proot-distro install fedora
proot-distro install alpine
proot-distro install archlinux
```

### Login
```bash
proot-distro login ubuntu
```

You're now in a full Ubuntu environment at `/root`.

## Setting Up Claude Code in proot

### Install Node.js
```bash
# Inside proot Ubuntu
apt update && apt upgrade -y
apt install -y curl git
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
apt install -y nodejs
```

### Install Claude Code
```bash
npm install -g @anthropic-ai/claude-code
```

### Verify
```bash
claude --version
claude
```

## Login Options

### Basic Login
```bash
proot-distro login ubuntu
```

### Login with Shared Storage
```bash
proot-distro login ubuntu --shared-tmp
```

### Login with Termux Home Mounted
```bash
proot-distro login ubuntu --bind /data/data/com.termux/files/home:/termux-home
```

### Login as Specific User
```bash
# First create user inside proot
useradd -m -s /bin/bash dev
# Then login as that user
proot-distro login ubuntu --user dev
```

### Login with Environment Variables
```bash
ANTHROPIC_API_KEY=sk-ant-xxx proot-distro login ubuntu
```

## Persistent Environment

### Auto-Setup on Login
Add to `/root/.bashrc` inside proot:
```bash
# Claude Code environment
export PATH="$PATH:/usr/local/bin"
export NODE_OPTIONS="--max-old-space-size=2048"

# Aliases
alias cc='claude'
alias ccc='claude -c'
```

### Shell Profile
Create `/root/.profile`:
```bash
# Load on login
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
fi
```

## Filesystem Layout

```
/root/                    # proot home (this is where you work)
├── .claude/              # Claude Code config
├── projects/             # Your repos
├── CLAUDE.md             # Workspace guide
└── MASTER-INDEX.md       # Repo catalog

/termux-home/             # Termux home (if mounted with --bind)
├── storage/              # Phone storage access
└── .termux/              # Termux config
```

## Accessing Files Between Environments

### From proot to Termux
```bash
# Mount Termux home
proot-distro login ubuntu --bind /data/data/com.termux/files/home:/termux-home

# Inside proot
ls /termux-home/
cp /termux-home/myfile.txt /root/
```

### From Termux to proot
```bash
# proot filesystem lives at:
ls /data/data/com.termux/files/usr/var/lib/proot-distro/installed-rootfs/ubuntu/root/
```

## Managing Distributions

```bash
# List installed distros
proot-distro list

# Remove a distro
proot-distro remove ubuntu

# Reset (reinstall) a distro
proot-distro reset ubuntu

# Backup a distro
proot-distro backup ubuntu --output ubuntu-backup.tar.gz

# Restore from backup
proot-distro restore ubuntu-backup.tar.gz
```

## Running Claude Code on Login

### One-Liner
```bash
proot-distro login ubuntu -- claude
```

### Continue Last Session
```bash
proot-distro login ubuntu -- claude -c
```

### Run Headless Command
```bash
proot-distro login ubuntu -- claude -p "list all TODO items in /root/projects/"
```

## Troubleshooting

### "node: not found"
```bash
# Reinstall Node.js
apt install -y nodejs
# Or check PATH
which node
echo $PATH
```

### Permission Errors
```bash
# proot handles most permission issues automatically
# If npm fails:
npm config set unsafe-perm true
```

### Slow Performance
```bash
# Reduce Node.js memory usage
export NODE_OPTIONS="--max-old-space-size=1024"

# Use lighter model
claude --model haiku
```

### Session Killed by Android
```bash
# In Termux (before proot login):
termux-wake-lock

# Use tmux for persistence:
pkg install tmux  # In Termux, not proot
tmux new -s dev
proot-distro login ubuntu
# Detach: Ctrl+B, D
# Reattach: tmux attach -t dev
```

### DNS Issues
```bash
# Inside proot
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

## Best Practices

1. **Always use tmux** — Wrap proot sessions in tmux to survive app switches
2. **Wake lock** — Run `termux-wake-lock` before long sessions
3. **Backup your proot** — Use `proot-distro backup` before major changes
4. **Mount shared storage** — Use `--bind` to access Termux files
5. **Set up .bashrc** — Configure environment once, use forever
6. **Git inside proot** — All git operations should happen inside proot for consistent paths

---

*A full Linux development environment in your pocket, powered by AI.*
