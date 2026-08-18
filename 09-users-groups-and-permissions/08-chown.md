# 08 - chown and chgrp

## Overview

`chown` (Change Owner) changes file/directory ownership. `chgrp` (Change
Group) changes group ownership. Ownership determines who can use `chmod`
on a file and which permission class applies.

```
  Before:
  -rw-r--r-- 1 alice devs report.txt
              |      |
              |      +-- group: devs
              +--------- owner: alice

  $ chown bob:marketing report.txt

  After:
  -rw-r--r-- 1 bob  marketing report.txt
              |      |
              |      +-- group: marketing
              +--------- owner: bob
```

## Why This Matters

- File ownership determines who can change permissions and ACLs.
- Group ownership determines which permission class (group) applies.
- Ownership changes are common during deployments, migrations, and user
  offboarding.

---

## Core Concepts

### `chown` Syntax

```bash
chown [options] user[:group] file...

# Change owner only
chown alice file.txt

# Change owner and group
chown alice:devs file.txt

# Change only group (same as chgrp)
chown :devs file.txt

# Recursive
chown -R alice:devs /srv/project/
```

### `chgrp` Syntax

```bash
chgrp [options] group file...

# Change group
chgrp devs file.txt

# Recursive
chgrp -R devs /srv/project/
```

### Ownership Rules

| Action | Who Can Do It |
|---|---|
| `chown` | Only root (or with `CAP_CHOWN`) |
| `chgrp` | Root, or file owner in the target group |

### `/etc/passwd` and `/etc/group` Mapping

```
  File on disk:
  -rw-r--r-- 1 1000 1002 report.txt
              |      |
              |      +-- GID 1002 -> /etc/group: devs:x:1002:alice,bob
              +--------- UID 1000 -> /etc/passwd: alice:x:1000:...

  Kernel resolution:
  UID 1000 = "alice"  (via getpwuid())
  GID 1002 = "devs"   (via getgrgid())
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `chown [user][:group] [file]` | Change owner and/or group |
| `chown -R` | Recursive (all contents) |
| `chown -h` | Do not dereference symlinks |
| `chgrp [group] [file]` | Change group only |
| `chgrp -R` | Recursive group change |
| `stat` | Verify ownership |
| `ls -l` | View current ownership |

### Preserving Timestamps

```bash
# -c = don't warn if ownership unchanged
# -f = force (suppress errors)
chown -c alice:devs file.txt
```

### Handling Symlinks

```bash
# Default: chown follows symlinks (changes target)
$ ls -l link.txt
lrwxrwxrwx 1 root root 8 Aug 18 09:00 link.txt -> real.txt

$ chown alice link.txt
# Changes ownership of real.txt (the target)

# -h: change the symlink itself (rarely needed)
$ chown -h alice link.txt
# Changes ownership of link.txt (the symlink)
```

---

## Practical Examples

### Example 1: Change Ownership for Web Server

```bash
# Web files should be owned by www-data
$ sudo chown -R www-data:www-data /var/www/html

# Or more granularly: root owns files, www-data group for group perms
$ sudo chown -R root:www-data /var/www/html
$ sudo find /var/www/html -type d -exec chmod 2775 {} \;
$ sudo find /var/www/html -type f -exec chmod 664 {} \;
```

### Example 2: Migrate Files Between Users

```bash
# User alice leaving, transfer files to bob
$ sudo chown -R bob:bob /home/alice/
# Or more appropriately:
$ sudo rsync -a /home/alice/ /home/bob/
$ sudo chown -R bob:bob /home/bob/
```

### Example 3: Fix Broken Ownership After Extraction

```bash
# After extracting tarball as root, files may be owned by root
$ sudo tar -xzf backup.tar.gz -C /home/alice/

# Fix ownership
$ sudo chown -R alice:alice /home/alice/
```

### Example 4: Group Ownership for Shared Projects

```bash
# Create shared directory
$ sudo mkdir /srv/project
$ sudo groupadd project
$ sudo usermod -aG project alice
$ sudo usermod -aG project bob

# Set group ownership
$ sudo chown root:project /srv/project

# Set SGID for group inheritance
$ sudo chmod 2775 /srv/project

# Verify
$ ls -ld /srv/project
drwxrwsr-x 2 root project 4096 Aug 18 09:00 /srv/project/
```

### Example 5: Batch chown with find

```bash
# Find and fix files owned by deleted user
$ sudo find / -nouser -exec chown alice {} \;

# Find files with wrong group
$ sudo find /srv -group unknown_group -exec chgrp project {} \;

# Fix all .log files
$ sudo find /var/log -name "*.log" -exec chown syslog:adm {} \;
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `chown: changing ownership: Operation not permitted` | Only root can chown; use `sudo` |
| `chgrp: changing group: Operation not permitted` | Must be owner or root; use `sudo` |
| Ownership shows numeric instead of names | User/group doesn't exist; create them |
| `chown -R` is slow on large filesystems | Use `find` with `-exec` for better control |
| Symlinks changed unexpectedly | Use `-h` to operate on the symlink itself |

### Debug: Ownership Issues

```bash
# Verify current ownership
$ stat -c '%U:%G %a %n' /var/www/html
root:www-data 2775 /var/www/html

# Check if user exists
$ getent passwd alice
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash

# Check if group exists
$ getent group project
project:x:1100:alice,bob

# Find files with numeric (missing) ownership
$ ls -l /srv/ | awk '$3 ~ /^[0-9]+$/ || $4 ~ /^[0-9]+$/'
```

---

## Common Mistakes

1. **Running `chown -R` without caution** — changing ownership of
   system files can break services.
2. **Forgetting the `:` separator** — `chown alice devs file` sets
   owner to "alice devs" (invalid); use `chown alice:devs file`.
3. **Not checking for broken ownership after extraction** — always
   verify ownership after `tar -xzf`.
4. **Ignoring symlinks** — default `chown` follows symlinks; use `-h`
   if you want to change the link itself.
5. **Using `chown` without `sudo`** — only root can change ownership
   of files they don't own.

---

## Key Takeaways

- `chown` changes owner (and optionally group); requires root.
- `chgrp` changes group only; owner or root can use it.
- `chown -R` is recursive; use `find` for selective changes.
- Always verify with `ls -l` or `stat` after ownership changes.
- Common use cases: web server files, shared directories, user migration.

---

## See Also

- [06-file-permissions.md](06-file-permissions.md) — Permission model
- [07-chmod.md](07-chmod.md) — Changing permissions
- [02-groups.md](02-groups.md) — Group concepts
- `man chown`, `man chgrp`
