# 09 - umask

## Overview

`umask` (user mask) defines the default permissions for newly created
files and directories. It works by masking (removing) permission bits from
the system default.

```
  System default:  666 (files)  /  777 (directories)
  umask:           022
  -------------------------
  Result:          644 (files)  /  755 (directories)

  666 - 022 = 644  (rw-r--r--)
  777 - 022 = 755  (rwxr-xr-x)
```

## Why This Matters

- Default permissions control what new files look like without explicit
  `chmod` after creation.
- A restrictive umask protects against accidental world-writable files.
- Understanding umask prevents confusion when permissions don't match
  expectations.

---

## Core Concepts

### How umask Works

The umask is a **bitmask** that removes permissions from the default:

```
  For FILES:
  Default maximum:  rw-rw-rw-  (666)
  umask 022:       -00-00-010  (022)
  Result:          rw-r--r--   (644)

  For DIRECTORIES:
  Default maximum:  rwxrwxrwx  (777)
  umask 022:       -000-000-010  (022)
  Result:          rwxr-xr-x   (755)
```

### umask Values

| umask | Files | Directories | Description |
|---|---|---|---|
| `000` | 666 (rw-rw-rw-) | 777 (rwxrwxrwx) | No protection — AVOID |
| `002` | 664 (rw-rw-r--) | 775 (rwxrwxr-x) | Group-writable (team) |
| `022` | 644 (rw-r--r--) | 755 (rwxr-xr-x) | Standard (most systems) |
| `027` | 640 (rw-r-----) | 750 (rwxr-x---) | Restrictive (tight security) |
| `077` | 600 (rw-------) | 700 (rwx------) | Private (SSH keys, sensitive) |

### umask is Subtractive, Not Additive

```
  WRONG mental model:
  umask 022 means "add rwxr-xr-x"  <- NO!

  CORRECT mental model:
  umask 022 means "REMOVE write for group and write+execute for others"
```

### Where umask is Set

```bash
# View current umask
$ umask
0022

# View in octal
$ umask -S
u=rwx,g=rx,o=rx

# Set temporarily (current shell only)
$ umask 027

# Set permanently in /etc/profile or ~/.bashrc
$ echo 'umask 027' >> ~/.bashrc
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `umask` | Display current umask |
| `umask [value]` | Set umask (octal) |
| `umask -S` | Display umask symbolically |
| `ls -l` | Verify resulting permissions |
| `stat -c '%a'` | Check permissions in octal |

---

## Practical Examples

### Example 1: umask Effect on New Files

```bash
# Default umask
$ umask 022
$ touch file1.txt
$ ls -l file1.txt
-rw-r--r-- 1 alice alice 0 Aug 18 09:00 file1.txt
# 666 - 022 = 644

# Changed umask
$ umask 077
$ touch file2.txt
$ ls -l file2.txt
-rw------- 1 alice alice 0 Aug 18 09:00 file2.txt
# 666 - 077 = 600
```

### Example 2: umask Effect on Directories

```bash
$ umask 022
$ mkdir dir1
$ ls -ld dir1
drwxr-xr-x 2 alice alice 4096 Aug 18 09:00 dir1/
# 777 - 022 = 755

$ umask 077
$ mkdir dir2
$ ls -ld dir2
drwx------ 2 alice alice 4096 Aug 18 09:00 dir2/
# 777 - 077 = 700
```

### Example 3: Setting umask Per-Environment

```bash
# Production server (restrictive)
# /etc/profile
umask 027

# Development workstation (permissive for team)
# /etc/profile
umask 002

# SSH key directory (very restrictive)
$ umask 077
$ mkdir ~/.ssh
$ ssh-keygen -f ~/.ssh/id_rsa
# Keys created with 600 permissions automatically
```

### Example 4: umask in Scripts

```bash
#!/bin/bash
# Set restrictive umask for script
umask 077

# All files created in this script are private
TEMP_FILE=$(mktemp)
LOG_FILE="/var/log/myscript.log"
```

### Example 5: Checking umask Across Sessions

```bash
# Check umask for current user
$ umask
0022

# Check umask for another user (as root)
$ sudo -u bob bash -c 'umask'
0022

# Check system-wide default
$ grep umask /etc/profile
    umask 022

# Check if user overrides it
$ grep umask ~/.bashrc ~/.bash_profile 2>/dev/null
/home/alice/.bashrc:umask 027
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Files created with unexpected permissions | Check `umask`, shell config, and parent dir |
| umask not persisting | Set in `~/.bashrc` or `/etc/profile`, not just shell |
| umask 000 creating world-writable files | Set a restrictive umask immediately |
| Script files not executable after creation | umask doesn't affect `chmod`; use `chmod +x` |
| Different umask in different sessions | Check `.bashrc`, `.profile`, PAM, systemd |

### Debug: umask Issues

```bash
# Check all umask sources
$ grep -r umask /etc/profile /etc/profile.d/ ~/.bashrc ~/.bash_profile

# Check PAM umask settings
$ grep -r umask /etc/pam.d/

# Check systemd user service umask
$ systemctl --user show-environment | grep UMASK

# Verify actual permissions vs umask
$ python3 -c "
umask = 0o022
file_default = 0o666
dir_default = 0o777
print(f'Files:      {oct(file_default & ~umask)}')
print(f'Directories: {oct(dir_default & ~umask)}')
"
```

---

## Common Mistakes

1. **Thinking umask is additive** — umask removes bits, it doesn't add
   them. `umask 755` means REMOVE rwxr-xr-x, not set it.
2. **Setting umask in wrong file** — `/etc/profile` for system-wide,
   `~/.bashrc` for per-user; login vs non-login shells matter.
3. **Forgetting scripts need `chmod +x`** — umask doesn't make files
   executable; you must use `chmod` explicitly.
4. **Using umask 000** — this makes everything world-writable; a
   serious security risk.
5. **Not accounting for applications** — some applications (like `tar`)
   preserve original permissions regardless of umask.

---

## Key Takeaways

- umask is subtractive: it removes bits from the default (666/777).
- `umask 022` → files 644, dirs 755 (standard Linux default).
- `umask 077` → files 600, dirs 700 (private/secure).
- Set in `/etc/profile` (system) or `~/.bashrc` (user).
- Always verify new file permissions with `ls -l`.

---

## See Also

- [06-file-permissions.md](06-file-permissions.md) — Permission model
- [07-chmod.md](07-chmod.md) — Changing permissions
- `man umask`
