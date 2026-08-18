# 05 - sudo

## Overview

`sudo` (Super User DO) lets authorized users run commands as root (or
another user) without sharing the root password. It provides fine-grained
control, audit logging, and is the standard way to perform admin tasks.

```
+-----------+     +----------+     +-----------+     +----------+
|  alice    |     |  sudo    |     |  command   |     |  RESULT  |
|  (user)   +---->+  check   +---->+  runs as   +---->+  logged  |
|           |     |          |     |  root      |     |  to log  |
+-----------+     +----------+     +-----------+     +----------+
                       |                                  |
                  +----+----+                        +----+----+
                  |/etc/    |                        |/var/log/|
                  |sudoers  |                        |auth.log |
                  +---------+                        +---------+
```

## Why This Matters

- `sudo` eliminates the need to share root passwords.
- Every `sudo` invocation is logged — providing an audit trail.
- Granular control: limit which commands a user can run as root.
- Password caching (typically 15 minutes) avoids repeated password prompts.

---

## Core Concepts

### The `/etc/sudoers` File

This file defines who can run what. **Never edit directly** — always use
`visudo` which validates syntax before saving.

```
# Format:
# user  host=(runas)  commands

# Full example:
alice   ALL=(ALL:ALL)  ALL
bob     ALL=(root)     /usr/bin/systemctl restart nginx
%devs   ALL=(ALL)      NOPASSWD: /usr/bin/apt, /usr/bin/dpkg
```

| Field | Meaning |
|---|---|
| `alice` | Username (or `%group` for group) |
| `ALL` | Allowed from any host |
| `(ALL:ALL)` | Can run as any user:group |
| `ALL` | Any command |

### The `visudo` Command

```bash
# Edit sudoers safely (validates before saving)
$ sudo visudo

# Edit a specific file
$ sudo visudo -f /etc/sudoers.d/custom
```

### The `/etc/sudoers.d/` Directory

Drop-in files for sudo rules — better than editing the main file:

```bash
# Create a custom sudoers file
$ sudo visudo -f /etc/sudoers.d/deploy
# Add: deploy ALL=(ALL) NOPASSWD: /usr/bin/rsync
```

### `NOPASSWD` — Passwordless sudo

```bash
# User doesn't need to enter password
alice ALL=(ALL) NOPASSWD: ALL

# Specific command only
bob ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx

# Group with NOPASSWD
%devs ALL=(ALL) NOPASSWD: /usr/bin/apt-get install *
```

### Password Caching

By default, sudo caches credentials for 15 minutes:

```bash
$ sudo ls /root
[sudo] password for alice: ********
# Password cached for 15 minutes

$ sudo cat /etc/shadow    # No password prompt (within 15 min)
```

Control with `timestamp_timeout` in sudoers:

```
Defaults    timestamp_timeout=5    # 5 minutes
Defaults    timestamp_timeout=0    # Always ask
Defaults    timestamp_timeout=-1   # Never ask again (DANGEROUS)
```

### Runas Specification

```bash
# Run as specific user
alice ALL=(postgres) /usr/bin/psql
$ sudo -u postgres psql

# Run as specific group
bob ALL=(www-data) /usr/bin/php
$ sudo -g www-data php script.php

# Run as root (default)
alice ALL=(ALL) ALL
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `sudo [cmd]` | Run command as root |
| `sudo -u [user] [cmd]` | Run as specific user |
| `sudo -i` | Interactive root login shell |
| `sudo -s` | Interactive root shell (non-login) |
| `sudo -l` | List user's sudo privileges |
| `sudo -v` | Validate/refresh sudo cache |
| `sudo -k` | Invalidate sudo cache |
| `visudo` | Safely edit sudoers |
| `sudoedit` | Edit file as root |

### Inspecting Sudo Privileges

```bash
$ sudo -l
Matching Defaults entries for alice on this host:
    env_reset, mail_badpass, secure_path=/usr/local/sbin:...

User alice may run the following commands on this host:
    (ALL : ALL) ALL
    (root) NOPASSWD: /usr/bin/systemctl restart nginx
```

---

## Practical Examples

### Example 1: Basic sudo Configuration

```bash
# Allow user to run all commands
$ sudo visudo
# Add: alice ALL=(ALL) ALL

# Allow group to run specific commands
$ sudo visudo
# Add: %developers ALL=(ALL) /usr/bin/systemctl, /usr/bin/journalctl
```

### Example 2: Deploy User for CI/CD

```bash
$ sudo visudo -f /etc/sudoers.d/deploy
# Add:
deploy  ALL=(ALL) NOPASSWD: /usr/bin/rsync
deploy  ALL=(ALL) NOPASSWD: /usr/bin/docker
deploy  ALL=(root) NOPASSWD: /usr/bin/systemctl restart app
deploy  ALL=(root) NOPASSWD: /usr/bin/systemctl stop app
```

### Example 3: Restrict sudo to Specific Commands

```bash
# Only allow package management
$ sudo visudo
# Add:
alice ALL=(root) NOPASSWD: /usr/bin/apt-get install *
alice ALL=(root) NOPASSWD: /usr/bin/apt-get update
alice ALL=(root) NOPASSWD: /usr/bin/apt-get upgrade
alice ALL=(root) NOPASSWD: /usr/bin/dpkg

# Deny specific dangerous commands
alice ALL=(ALL) ALL, !/usr/bin/passwd root, !/bin/rm -rf /
```

### Example 4: Audit sudo Usage

```bash
# Check sudo log (Debian/Ubuntu)
$ grep sudo /var/log/auth.log | tail -20
Aug 18 09:00:00 server sudo: alice : TTY=pts/0 ; PWD=/home/alice ; USER=root ; COMMAND=/bin/cat /etc/shadow
Aug 18 09:01:00 server sudo: bob : TTY=pts/1 ; PWD=/home/bob ; USER=root ; COMMAND=/usr/bin/systemctl restart nginx

# Check sudo log (RHEL/CentOS)
$ sudo grep sudo /var/log/secure
```

### Example 5: Sudo with Environment Variables

```bash
# Preserve environment variables
$ sudo -E env | grep MY_VAR
MY_VAR=production

# Or set specific env_keep in sudoers:
Defaults    env_keep += "LANG LC_*"
Defaults    env_keep += "PATH"
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `user is not in the sudoers file` | Add user to sudo group or `/etc/sudoers` |
| `sudo: command not found` | Install sudo: `apt install sudo` or `yum install sudo` |
| `sudo` keeps asking for password | Check `timestamp_timeout`, user may need password |
| `sudo` logs show "not allowed" | Check command path matches sudoers exactly |
| Syntax error in sudoers | Boot to recovery mode; sudoers syntax prevents sudo |

### Debug: sudo Issues

```bash
# Check if user has any sudo rules
$ sudo -l -U alice

# Check sudoers syntax
$ sudo visudo -c
/etc/sudoers parsed OK

# Check sudo log for errors
$ sudo tail -f /var/log/auth.log &
$ sudo ls /root    # Watch the log

# Check if sudo is installed
$ which sudo
/usr/bin/sudo

# Verify sudo package
$ dpkg -l sudo    # Debian/Ubuntu
$ rpm -q sudo     # RHEL/CentOS
```

---

## Common Mistakes

1. **Editing `/etc/sudoers` directly** — always use `visudo` to validate
   syntax. A typo can lock out all sudo access.
2. **Using `NOPASSWD: ALL`** — this is equivalent to root access without
   password; use only for specific trusted commands.
3. **Forgetting `!` (negation)** — order matters; put denials AFTER grants:
   `alice ALL=(ALL) ALL, !/bin/rm -rf /`
4. **Not using `/etc/sudoers.d/`** — drop-in files are easier to manage
   and remove than editing the main file.
5. **Ignoring audit logs** — always review `/var/log/auth.log` for
   unexpected sudo usage.

---

## Key Takeaways

- Always use `visudo` to edit sudoers — it validates syntax before saving.
- `sudo` provides better security than `su` — per-command, audited, cached.
- `NOPASSWD` should be used sparingly — only for trusted automation.
- `/etc/sudoers.d/` is the preferred way to add custom rules.
- Check `/var/log/auth.log` for sudo usage audit trails.

---

## See Also

- [04-root-user.md](04-root-user.md) — Root account management
- [01-users.md](01-users.md) — User account concepts
- `man sudo`, `man sudoers`, `man visudo`
