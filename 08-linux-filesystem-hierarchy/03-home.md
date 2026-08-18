# The /home Directory — User Home Directories

## Overview

`/home` contains personal directories for each regular user on the system. Each user gets a subdirectory named after their username (`/home/alice`, `/home/bob`). This is where users store their documents, configurations, and personal files.

```
/home/
├── alice/
│   ├── Documents/
│   ├── Downloads/
│   ├── Music/
│   ├── Pictures/
│   ├── Videos/
│   ├── .bashrc
│   ├── .profile
│   ├── .ssh/
│   │   ├── authorized_keys
│   │   ├── id_ed25519
│   │   └── id_ed25519.pub
│   └── .config/
│       └── git/
│           └── config
└── bob/
    ├── Projects/
    ├── .bash_history
    ├── .vimrc
    └── .local/
        └── share/
            └── nvim/
```

## Why This Matters

- **User isolation**: Each user's files and configuration are separated.
- **Backup simplicity**: Backing up `/home` captures all user data.
- **Portable configuration**: Dotfiles can be copied between systems.
- **Separate partition**: `/home` is often on its own partition to preserve data across OS reinstalls.

## Home Directory Structure

### Standard Subdirectories

When a new user is created, skeleton directories and files are copied from `/etc/skel/`:

```
Typical Home Directory Layout:
┌──────────────────────────────────────────────────┐
│  ~/               ← Home directory root          │
│  ├── Desktop/     ← Desktop files (GUI)          │
│  ├── Documents/   ← Text documents, spreadsheets │
│  ├── Downloads/   ← Downloaded files             │
│  ├── Music/       ← Audio files                  │
│  ├── Pictures/    ← Images                       │
│  ├── Videos/      ← Video files                  │
│  ├── Public/      ← Shared files                 │
│  ├── Templates/   ← Document templates           │
│  └── .hidden/     ← Dotfiles (configuration)     │
└──────────────────────────────────────────────────┘
```

### The ~ (Tilde) Shortcut

```bash
# ~ represents the current user's home directory
cd ~
cd          # Same thing (cd alone goes home)
echo $HOME  # /home/alice
echo ~      # /home/alice
echo ~bob   # /home/bob (another user's home)
```

## Dotfiles — Hidden Configuration

Files and directories starting with `.` are hidden by default (`ls -a` to show them).

### Essential Dotfiles

#### `.bashrc` — Interactive Shell Configuration

```bash
# ~/.bashrc
# Aliases
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'
alias grep='grep --color=auto'
alias update='sudo apt update && sudo apt upgrade -y'

# Environment variables
export EDITOR=vim
export PATH="$HOME/.local/bin:$PATH"

# Custom prompt
PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '

# Enable color support
if [ -x /usr/bin/dircolors ]; then
    eval "$(dircolors -b)"
fi
```

#### `.profile` — Login Shell Configuration

```bash
# ~/.profile (read once at login, not for every terminal)
# Set PATH (append only if not already present)
if ! echo "$PATH" | grep -q "$HOME/.local/bin"; then
    export PATH="$HOME/.local/bin:$PATH"
fi

# Source .bashrc if it exists
if [ -f "$HOME/.bashrc" ]; then
    . "$HOME/.bashrc"
fi

# Launch desktop session on tty1
if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/tty1" ]; then
    exec startx
fi
```

#### `.ssh/` — SSH Keys and Configuration

```
~/.ssh/
├── authorized_keys     ← Public keys allowed to log in
├── id_ed25519          ← Private key (NEVER share)
├── id_ed25519.pub      ← Public key (share freely)
├── known_hosts         ← Hosts you've connected to
├── config              ← Per-host SSH settings
└── known_hosts.old     ← Backup
```

```bash
# Generate a new SSH key pair
ssh-keygen -t ed25519 -C "alice@example.com"

# Copy public key to remote server
ssh-copy-id user@remote-server

# ~/.ssh/config example
Host dev-server
    HostName 192.168.1.50
    User alice
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    ForwardAgent yes

Host *
    AddKeysToAgent yes
    UseKeychain yes
    ServerAliveInterval 60
```

#### `.gitconfig` — Git Configuration

```bash
# ~/.gitconfig
[user]
    name = Alice Smith
    email = alice@example.com

[core]
    editor = vim
    autocrlf = input

[pull]
    rebase = true

[alias]
    st = status
    co = checkout
    br = branch
    ci = commit
    lg = log --oneline --graph --decorate --all
```

#### `.vimrc` — Vim Configuration

```bash
" ~/.vimrc
set number
set relativenumber
set tabstop=4
set shiftwidth=4
set expandtab
set autoindent
set hlsearch
syntax on
set colorcolumn=80
```

## Practical Examples

### Listing and Managing Home Directories

```bash
# List all home directories
ls -la /home/

# Find the home directory for a user
getent passwd alice | cut -d: -f6
echo ~alice

# Check home directory permissions
ls -la /home/ | grep -E '^d'

# Find all dotfiles in a home directory
ls -la ~ | grep '^\.'
find ~ -maxdepth 1 -name ".*" -type f
```

### Managing Dotfiles with Git

```bash
# Initialize a bare repository for dotfiles
git init --bare $HOME/.dotfiles

# Create an alias for managing dotfiles
alias dotfiles='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'

# Add a dotfile
dotfiles add ~/.vimrc
dotfiles commit -m "Add vimrc"

# Push to remote
dotfiles remote add origin git@github.com:alice/dotfiles.git
dotfiles push -u origin main

# Clone on a new machine
git clone --bare git@github.com:alice/dotfiles.git $HOME/.dotfiles
alias dotfiles='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'
dotfiles checkout
```

### Finding Large Files in Home Directories

```bash
# Find largest files in all home directories
sudo find /home -type f -exec du -h {} + 2>/dev/null | sort -rh | head -20

# Find files by size
find ~ -size +100M -type f

# Find files by type
find ~ -name "*.log" -type f
find ~ -name "*.tmp" -type f -delete
```

### Migrating Home Directories

```bash
# Create new user
sudo useradd -m -s /bin/bash newuser

# Copy files preserving ownership and permissions
sudo rsync -aXH /home/olduser/ /home/newuser/

# Fix ownership
sudo chown -R newuser:newuser /home/newuser

# Remove old user
sudo userdel -r olduser
```

### Backup Strategies

```bash
# Simple tarball backup
tar czf /backup/home-$(date +%F).tar.gz /home/

# Incremental backup with rsync
rsync -aAXv --delete /home/ /backup/home-sync/

# Exclude certain files
rsync -aAXv --exclude='.cache' --exclude='node_modules' \
    /home/ /backup/home-sync/
```

## Permission Model

```
Home Directory Permissions:
┌─────────────────────────────────────────────────────────┐
│  Directory    Owner  Group   Permissions   Meaning      │
├─────────────────────────────────────────────────────────┤
│  /home/       root   root   755 (drwxr-xr-x)  Public  │
│  /home/alice/ alice  alice  700 (drwx------) Private  │
│  ~/.ssh/      alice  alice  700 (drwx------) Private  │
│  ~/.ssh/*     alice  alice  600 (-rw-------) Private  │
│  ~/.bashrc    alice  alice  644 (-rw-r--r--) Readable │
└─────────────────────────────────────────────────────────┘
```

```bash
# Lock down home directory
chmod 700 ~

# Ensure SSH key permissions are correct
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

## See Also

- `man bash` — Bash shell manual
- `man ssh` — SSH client manual
- `man useradd` — Creating user accounts
- Chapter 03: [Users and Groups](../03-users-and-groups/)
- Chapter 04: [File Permissions](../04-file-permissions/)
