# 01 - Users

## Overview

Every process, file, and directory in Linux is owned by a user. The user
concept is the foundation of Linux security — it determines who can access
what resources and what they can do with them.

```
+--------------------------------------------------+
|                  LINUX SYSTEM                     |
|                                                   |
|   Process A (runs as user: alice)                 |
|       |                                           |
|       v                                           |
|   File: report.txt  (owner: alice, perms: rw-r)  |
|                                                   |
|   Process B (runs as user: bob)                   |
|       |                                           |
|       v                                           |
|   File: report.txt  (owner: alice, perms: rw-r)  |
|       -> bob can READ but not MODIFY               |
+--------------------------------------------------+
```

## Why This Matters

- Every file must belong to a user — there is no "ownerless" file.
- Processes inherit the privileges of the user who launched them.
- User identity determines access to files, directories, devices, and
  system calls.
- Auditing tools (`journalctl`, `last`, `auditd`) log actions per user.

---

## Core Concepts

### User Accounts

Linux distinguishes between categories of accounts:

| Account Type | UID Range | Purpose |
|---|---|---|
| **Root** | 0 | Superuser — unrestricted access |
| **System** | 1–999 | Daemons, services (e.g., `www-data`, `nobody`) |
| **Regular** | 1000+ | Human users |

### The `/etc/passwd` File

Every user account has a line in `/etc/passwd`. Each line has 7
colon-separated fields:

```
username:x:UID:GID:GECOS:home:shell
```

| Field | Description |
|---|---|
| `username` | Login name (max 32 chars, lowercase) |
| `x` | Password placeholder (actual hash in `/etc/shadow`) |
| `UID` | Numeric user ID |
| `GID` | Primary group ID |
| `GECOS` | Comment field (full name, contact info) |
| `home` | Absolute path to home directory |
| `shell` | Default login shell |

**Example entry:**

```
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash
```

### Viewing User Information

**`whoami`** — prints the effective username of the current process:

```bash
$ whoami
alice
```

**`id`** — prints UID, GID, and all group memberships:

```bash
$ id alice
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)
```

**`who`** — lists all logged-in users:

```bash
$ who
alice    pts/0        2026-08-18 09:00 (192.168.1.10)
bob      pts/1        2026-08-18 09:15 (192.168.1.11)
```

**`w`** — like `who` but shows what each user is doing:

```bash
$ w
 09:20:00 up 14 days,  3:22,  2 users,  load average: 0.10, 0.05, 0.01
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
alice    pts/0    192.168.1.10     09:00    0.00s  0.04s  0.01s w
bob      pts/1    192.168.1.11     09:15    5:00   0.02s  0.02s vim notes.txt
```

### The `/etc/shadow` File

Password hashes are stored separately in `/etc/shadow` (readable only by
root):

```
alice:$6$rounds=656000$xyz...:19885:0:99999:7:::
```

| Field | Meaning |
|---|---|
| Username | Login name |
| Password hash | Salted hash (SHA-512, bcrypt, etc.) |
| Last change | Days since Jan 1, 1970 |
| Min days | Minimum days between password changes |
| Max days | Maximum days before forced change |
| Warn days | Warning period before expiry |
| Inactive | Days after expiry before account disabled |
| Expire | Absolute expiry date (days since 1970) |
| Reserved | Unused |

### The `/etc/login.defs` File

System-wide defaults for user creation:

```bash
$ grep -E '^UID_MIN|^UID_MAX|^PASS_MAX_DAYS' /etc/login.defs
UID_MIN                  1000
UID_MAX                  60000
PASS_MAX_DAYS           99999
PASS_MIN_DAYS           0
PASS_WARN_AGE           7
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `whoami` | Print effective username |
| `id [user]` | Print UID, GID, groups |
| `who` | List logged-in users |
| `w` | List users and their activity |
| `users` | Print usernames of logged-in users |
| `last [user]` | Show login history |
| `lastb` | Show failed login attempts |
| `getent passwd [user]` | Query user database |

### `getent` — Database Lookup

`getent` queries Name Service Switch (NSS) databases, useful for
systems using LDAP or NIS:

```bash
$ getent passwd alice
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash

$ getent passwd
root:x:0:0:root:/root:/bin/bash
...
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash
```

---

## Practical Examples

### Example 1: Find All System Users

```bash
$ awk -F: '$3 < 1000 {print $1}' /etc/passwd
bin
daemon
adm
lp
sync
shutdown
halt
mail
```

### Example 2: Find All Regular Human Users

```bash
$ awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd
alice
bob
charlie
```

### Example 3: Check When a User Last Changed Their Password

```bash
$ sudo chage -l alice
Last password change                : Aug 15, 2026
Password expires                    : never
Password inactive                   : never
Account expires                     : never
Minimum number of days between password change  : 0
Maximum number of days between password change  : 99999
Number of days of warning before password expires : 7
```

### Example 4: Find Users with Login Shells

```bash
$ grep -v '/nologin\|/false' /etc/passwd | awk -F: '{print $1, $7}'
root /bin/bash
alice /bin/bash
bob /bin/zsh
```

### Example 5: Show All Groups for Current User

```bash
$ id
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users),4(adm)
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `Permission denied` on login | Check `/etc/shadow`, password expiry, shell validity |
| User cannot SSH | Verify home dir exists, `.ssh` permissions, `AllowUsers` in sshd_config |
| `id` shows unexpected groups | Check `/etc/group` and `/etc/passwd` primary GID |
| Username too long | Max 32 characters; some tools expect 8 |
| `getent` returns nothing | Check `/etc/nsswitch.conf`, LDAP/NIS configuration |

### Debug: Why Can't a User Log In?

```bash
# 1. Check if account is locked
sudo passwd -S alice
# Output: alice P 2026-08-15 0 99999 7 -1  (P = locked, L = locked)

# 2. Check shell is valid
grep alice /etc/passwd | cut -d: -f7
# Verify the shell exists: ls -l /bin/bash

# 3. Check home directory
ls -la /home/alice
# Must be owned by alice with mode 700 or 750

# 4. Check PAM configuration
sudo grep -r alice /etc/pam.d/

# 5. Check syslog for errors
sudo journalctl -u sshd | grep alice
```

---

## Common Mistakes

1. **Editing `/etc/passwd` directly** — always use `useradd`/`usermod`.
2. **Using root for daily work** — use `sudo` instead; root mistakes are
   catastrophic.
3. **Ignoring UID conflicts** — duplicate UIDs cause serious permission
   problems; avoid manual UID assignment.
4. **Forgetting shell validation** — setting a user's shell to a binary
   that doesn't exist breaks login.
5. **Not setting home directory ownership** — the home directory must be
   owned by the user.

---

## Key Takeaways

- `/etc/passwd` stores user metadata; `/etc/shadow` stores password hashes.
- UIDs: root=0, system=1-999, regular users=1000+.
- `id`, `whoami`, `who`, `w`, and `getent` are essential diagnostic tools.
- Every process runs as a specific user, which determines its permissions.
- Always use `useradd`/`usermod`/`userdel` instead of editing files manually.

---

## See Also

- [02-groups.md](02-groups.md) — Group concepts and management
- [03-uid-and-gid.md](03-uid-and-gid.md) — UID/GID system details
- [04-root-user.md](04-root-user.md) — Root account management
- `man useradd`, `man usermod`, `man passwd`
