# 03 - UID and GID

## Overview

Linux uses numeric IDs internally — User IDs (UIDs) and Group IDs (GIDs).
The human-readable names in `/etc/passwd` and `/etc/group` are just
mappings for our convenience. The kernel works exclusively with numbers.

```
+-------------------------------+     +-------------------------------+
|         /etc/passwd           |     |         /etc/group            |
+-------------------------------+     +-------------------------------+
| alice:x:1000:1000:...:/home/  |     | alice:x:1000:                 |
|   alice:/bin/bash             |     | devs:x:1002:alice,bob         |
|                               |     | sudo:x:27:alice               |
|   user    pass uid gid        |     |   name  pass gid members      |
+-------------------------------+     +-------------------------------+
        |         |    |                       |          |     |
        v         v    v                       v          v     v
+-------------------------------+     +-------------------------------+
|       KERNEL                  |     |       KERNEL                  |
|   Process: UID=1000           |     |   File: GID=1002              |
|   "I am alice"                |     |   "group is devs"             |
+-------------------------------+     +-------------------------------+
```

## Why This Matters

- UIDs and GIDs are what the kernel actually checks — names are resolved
  at the application level.
- Mismatched UID/GID mapping (e.g., NFS mounts, container images) causes
  permission chaos.
- Understanding ranges prevents conflicts when creating system accounts.

---

## Core Concepts

### UID Ranges

| Range | Purpose | Examples |
|---|---|---|
| **0** | Root (superuser) | `root` |
| **1–99** | Static system accounts | `bin`(1), `daemon`(2), `mail`(8) |
| **100–999** | Dynamic system accounts | `www-data`(33), `nobody`(65534) |
| **1000–60000** | Regular user accounts | `alice`(1000), `bob`(1001) |
| **65534** | `nobody` / anonymous | `nobody`(65534) |

**Note:** Ranges can vary by distribution. Check `/etc/login.defs`:

```bash
$ grep -E '^UID_MIN|^UID_MAX' /etc/login.defs
UID_MIN                  1000
UID_MAX                  60000
```

### GID Ranges

| Range | Purpose |
|---|---|
| **0** | `root` group |
| **1–99** | Static system groups |
| **100–999** | Dynamic system groups |
| **1000+** | Regular user groups |

### The `/etc/passwd` UID/GID Fields

```
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash
       |    |    |
       |    |    +-- GID (4th field): primary group ID
       |    +------ UID (3rd field): user ID
       +----------- Password placeholder
```

### The `/etc/group` GID Field

```
devs:x:1002:alice,bob
     |    |
     |    +-- GID (3rd field): group ID
     +------- Password placeholder
```

### How the Kernel Resolves Names to IDs

```
  User-space                    Kernel-space
  ===========                   ============

  "alice"  ---- getpwnam() ---> UID 1000
  "devs"   ---- getgrnam() ---> GID 1002

  open("/etc/passwd") --+---> UID 1000 checked against file owner
                        +---> GID 1000 checked against file group
                        +---> Other perms checked

  The kernel NEVER sees "alice" — only UIDs/GIDs.
```

### `getent` — Query Name Service Switch

`getent` respects NSS configuration (LDAP, NIS, etc.):

```bash
# By name
$ getent passwd alice
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash

# By UID
$ getent passwd 1000
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash

# Group lookup
$ getent group 1002
devs:x:1002:alice,bob
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `id -u [user]` | Print UID only |
| `id -g [user]` | Print primary GID only |
| `id -G [user]` | Print all GIDs |
| `id -nu [uid]` | Resolve UID to username |
| `id -ng [gid]` | Resolve GID to group name |
| `getent passwd` | List all user entries |
| `getent group` | List all group entries |
| `stat -c '%u %g' file` | Show numeric UID/GID of a file |

### UID/GID Lookups

```bash
$ id -u alice
1000

$ id -g alice
1000

$ id -G alice
1000 27 1002

$ id -nu 1000
alice

$ id -ng 1002
devs
```

---

## Practical Examples

### Example 1: Find Duplicate UIDs (Dangerous!)

```bash
# Find files owned by a specific UID
$ sudo find / -user 1000 -ls 2>/dev/null

# Cross-reference: who is UID 1000?
$ getent passwd 1000
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash
```

### Example 2: Files with No Matching User

When a user is deleted but their files remain, you see UIDs instead of names:

```bash
$ ls -l /srv/data/
-rw-r--r-- 1003 1003 4096 Aug 18 09:00 orphan.txt
                    ^^^
         Numeric IDs = user/group no longer exists
```

Fix: reassign or delete:

```bash
$ sudo chown alice:alice /srv/data/orphan.txt
```

### Example 3: NFS UID Mapping

```bash
# Client sees numeric UIDs if names don't match
$ showmount -e nfs-server
$ mount -t nfs nfs-server:/srv/share /mnt/share

# If UID 1000 on server = "alice" but client has no "alice",
# files appear owned by UID 1000

# Fix: use NFSv4 with name mapping or ensure matching UIDs
```

### Example 4: Docker Container UID Issues

```bash
# Host UID 1000 = alice, but container has UID 1000 = appuser
# Files created by container appear owned by "alice" on host

$ docker run -u 1000:1000 myapp
# Files in volume: owned by UID 1000 (mapped to alice on host)

# Best practice: use consistent UIDs across host and container
```

### Example 5: List All System Accounts

```bash
$ awk -F: '($3 >= 1 && $3 <= 999) {printf "%-20s UID=%-5s GID=%-5s %s\n", $1, $3, $4, $7}'
/bin/bash
bin                  UID=1     GID=1     /usr/bin/nologin
daemon               UID=2     GID=2     /usr/sbin/nologin
...
www-data             UID=33    GID=33    /usr/sbin/nologin
nobody               UID=65534 GID=65534 /usr/sbin/nologin
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Numeric UIDs showing instead of names | User/group doesn't exist; create or `chown` |
| NFS files show wrong owner | UIDs differ between client/server; align UIDs |
| `useradd` fails with "UID already in use" | Check `getent passwd [uid]` for conflicts |
| Container files owned by wrong user | Use `-u` flag in `docker run` or map UIDs |
| `id` shows different UID than expected | Check `/etc/passwd`, `/etc/nsswitch.conf` |

### Debug: UID/GID Resolution Issues

```bash
# Check NSS configuration
$ cat /etc/nsswitch.conf | grep -E 'passwd|group'
passwd:         files systemd
group:          files systemd

# Check if entries resolve correctly
$ getent -s files passwd alice    # Only check local files
$ getent -s ldap passwd alice     # Only check LDAP (if configured)

# Check for stale NFS idmapd cache
$ sudo nfsidmap -c
```

---

## Common Mistakes

1. **Assuming UIDs are consistent across systems** — they are not. Never
   hardcode UIDs in scripts; use names and `id` lookups.
2. **Running `chown` with numeric IDs blindly** — always verify what UID
   you're assigning ownership to.
3. **Creating users with conflicting UIDs** — always let `useradd` auto-assign
   or verify the target UID first.
4. **Ignoring `nobody` (65534)** — this is a special anonymous user;
   never use it for service accounts.

---

## Key Takeaways

- The kernel works with numeric UIDs/GIDs; names are user-space conveniences.
- UID 0 = root, 1-999 = system, 1000+ = regular users.
- `id` is the primary tool for UID/GID inspection.
- Mismatched UIDs between systems (NFS, containers) cause permission issues.
- Always verify UID/GID with `getent` before making assumptions.

---

## See Also

- [01-users.md](01-users.md) — User account concepts
- [02-groups.md](02-groups.md) — Group concepts
- [04-root-user.md](04-root-user.md) — Root account (UID 0)
- `man getent`, `man id`, `man passwd`
