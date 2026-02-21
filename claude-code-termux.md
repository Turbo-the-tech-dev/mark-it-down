# Claude Code — Termux Setup Guide

## What is Termux?

Termux is a terminal emulator and Linux environment for Android. It runs a full Linux userland without root, making it possible to run Claude Code on your phone or tablet.

## Installation

### Step 1: Install Termux
Download from [F-Droid](https://f-droid.org/packages/com.termux/) (recommended) or GitHub releases. Do NOT use the Play Store version — it's outdated.

### Step 2: Update Packages
```bash
pkg update && pkg upgrade -y
```

### Step 3: Install Node.js
```bash
pkg install nodejs-lts
```

### Step 4: Install Claude Code
```bash
npm install -g @anthropic-ai/claude-code
```

### Step 5: Authenticate
```bash
claude
# Follow the login prompts
```

## Recommended Packages

```bash
pkg install git              # Version control
pkg install python           # Python support
pkg install ruby             # Ruby support
pkg install openssh          # SSH access
pkg install proot-distro     # Full Linux distros
pkg install termux-api       # Device integration
```

## Storage Access

```bash
termux-setup-storage
# Grants access to /sdcard via ~/storage/
```

## Keyboard Tips

### External Keyboard
Works best with a Bluetooth keyboard for shortcuts like `Ctrl+C`, `Shift+Tab`.

### On-Screen Keyboard
- Install Hacker's Keyboard for full key support
- Use Termux extra keys bar: Volume Up + Q for extra row
- Configure in `~/.termux/termux.properties`:
```properties
extra-keys = [['ESC','/','-','HOME','UP','END','PGUP'],['TAB','CTRL','ALT','LEFT','DOWN','RIGHT','PGDN']]
```

### Multiline Input
Use `\ + Enter` for multiline prompts (most reliable in Termux).

## Termux-Specific Configuration

### Fix Node.js Permissions
```bash
# If you get EACCES errors
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Increase Memory (if needed)
Add to `~/.termux/termux.properties`:
```properties
# Allow more memory for Node.js
```

### Wake Lock
Prevent Android from killing Termux during long operations:
```bash
termux-wake-lock
# Run your Claude Code session
termux-wake-unlock
```

## Using proot-distro

For a full Linux environment (Ubuntu, Debian, etc.):

```bash
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu

# Inside Ubuntu
apt update && apt install -y nodejs npm
npm install -g @anthropic-ai/claude-code
claude
```

## Limitations on Termux

- **No Xcode/Android Studio** — Can't build native mobile apps locally
- **No Docker** — Containers require root kernel features
- **Limited RAM** — Phone memory constrains large operations
- **No GUI** — Terminal only (no VS Code extension)
- **File permissions** — Some operations may need proot
- **Background limits** — Android may kill background processes

## Workarounds

### For Native Builds
Use Expo Go for React Native development — no native build needed:
```bash
npx expo start
# Scan QR code with Expo Go app on same device
```

### For Long Sessions
```bash
# Install tmux for session persistence
pkg install tmux
tmux new -s claude
# Detach with Ctrl+B, D
# Reattach with: tmux attach -t claude
```

### For File Access
```bash
# Access phone storage
ls ~/storage/shared/
ls ~/storage/downloads/

# Access proot-distro files
ls /data/data/com.termux/files/home/
```

## Project Structure on Termux

Recommended layout:
```
~/
├── projects/           # Your code projects
│   ├── my-app/
│   └── my-tool/
├── .claude/            # Claude Code config
│   ├── settings.json
│   └── skills/
├── storage/            # Phone storage symlinks
└── .termux/            # Termux config
    └── termux.properties
```

## Performance Tips

1. **Use Haiku** for simple tasks — faster on limited hardware
2. **Compact often** — `/compact` to reduce memory usage
3. **Close other apps** — Free RAM for Node.js
4. **Use tmux** — Prevents session loss on app switch
5. **Wake lock** — Prevents Android from killing the process
6. **Wi-Fi** — More stable than mobile data for API calls

---

*Full AI-powered development from your pocket.*
