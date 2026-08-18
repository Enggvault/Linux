# 02 - Groups

## Overview

Groups organize users for permission management. Instead of assigning
permissions to each user individually, you assign permissions to a group
and add users to that group.

```
+---------------------------+
|         GROUP: devs       |
|                           |
|   alice (member)          |
|   bob   (member)          |
|   carol (member)          |
+---------------------------+
        |
        |  grants access to
        v
+---------------------------+
|   /var/www (perms: rwxrwxr-x) |
|   Group: devs                    |
|   User:  root                     |
+---------------------------+

alice -> in devs group -> can rwx /var/www
dave  -> NOT in devs   -> only gets "other" perms (r-x)
```

## Why This Matters

- Groups let you assign shared permissions without per-user configuration.
- A user belongs to exactly one primary group and zero or more supplementary
  groups.
- Files inherit the user's primary group at creation time.
- Services (like `www-data`) use group membership for shared resource access.

---

## Core Concepts

### Primary vs Supplementary Groups

| Attribute | Primary Group | Supplementary Groups |
|---|---|---|
| **Count** | Exactly 1 | 0 or more |
| **File ownership** | New files get this group | Not used for file ownership |
| **Shown in** | `/etc/passwd` field 4 | `/etc/group` entries |
| **Command** | `usermod -g` | `usermod -aG` |

### The `/etc/group` File

Each line has 4 colon-separated fields:

```
groupname:x:GID:user1,user2,user3
```

| Field | Description |
|---|---|
| `groupname` | Group name |
| `x` | Password placeholder (rarely used) |
| `GID` | Numeric group ID |
| `members` | Comma-separated list of supplementary members |

**Example:**

```
alice:x:1000:
bob:x:1001:
devs:x:1002:alice,bob,charlie
www-data:x:33:
sudo:x:27:alice,dave
```

### How Groups Are Resolved

```
User alice logs in
       |
       v
+-----------------+     +------------------+
| /etc/passwd     |     | /etc/group       |
| GID: 1000       |     | alice:x:1000:    |
| (primary group) |     | sudo:x:27:alice  |
+-----------------+     | devs:x:1002:alice|
       |                +------------------+
       v                        |
  Effective groups:             |
  - 1000 (alice, primary)       |
  - 27   (sudo, supplementary)  |
  - 1002 (devs, supplementary)  |
```

### The `groups` Command

```bash
$ groups alice
alice : alice sudo devs

$ groups
alice sudo devs
```

### The `id` Command (Group Detail)

```bash
$ id alice
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),1002(devs)
       |              |               |
       |              |               +-- supplementary groups
       |              +-- primary group
       +-- user id
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `groups [user]` | List group memberships |
| `id [user]` | Detailed UID/GID/group info |
| `getent group [name]` | Query group database |
| `newgrp [group]` | Change primary group for shell session |
| `sg [group] [cmd]` | Run command with different group |
| `gpasswd [group]` | Administer group (add/remove members) |

### Adding a User to a Group

```bash
# Add to supplementary group (keep existing groups)
$ sudo usermod -aG devs alice

# Set primary group
$ sudo usermod -g devs alice

# Verify
$ id alice
uid=1000(alice) gid=1002(devs) groups=1002(devs),27(sudo)
```

### Removing a User from a Group

```bash
# Remove from supplementary group
$ sudo gpasswd -d alice devs

# Or use usermod with a full group list
$ sudo usermod -G sudo alice
# WARNING: this replaces ALL supplementary groups
```

### Creating a Group

```bash
$ sudo groupadd --gid 1100 devs
$ getent group devs
devs:x:1100:
```

### Deleting a Group

```bash
$ sudo groupdel devs
```

---

## Practical Examples

### Example 1: Share a Directory via Group

```bash
# Create group and add users
$ sudo groupadd project
$ sudo usermod -aG project alice
$ sudo usermod -aG project bob

# Create shared directory
$ sudo mkdir /srv/project

# Set group ownership
$ sudo chown :project /srv/project

# Set permissions: rwxrwsx- (SGID for inherited group)
$ sudo chmod 2775 /srv/project

# Verify
$ ls -ld /srv/project
drwxrwsr-x 2 root project 4096 Aug 18 09:00 /srv/project

# Now new files inherit the project group
$ sudo su - alice -c "touch /srv/project/alice_file.txt"
$ ls -l /srv/project/alice_file.txt
-rw-r--r-- 1 alice project 0 Aug 18 09:01 alice_file.txt
```

### Example 2: Web Server Group Access

```bash
# Add web admin to www-data group
$ sudo usermod -aG www-data alice

# Set web root permissions
$ sudo chown -R root:www-data /var/www/html
$ sudo chmod -R 2775 /var/www/html

# alice (in www-data) can now write to web root
$ sudo su - alice -c "echo 'Hello' > /var/www/html/test.html"
```

### Example 3: Inspect All Groups

```bash
# List all groups on the system
$ getent group | awk -F: '{print $1, $3}'

# Find all members of a group
$ getent group sudo
sudo:x:27:alice,dave,root

# Count users per group
$ awk -F: '{print $1, NF-3}' /etc/group | sort -t: -k2 -rn | head
sudo:3
devs:3
users:0
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| User not in expected group after `usermod -aG` | Run `newgrp [group]` or log out/in |
| `Permission denied` on shared directory | Check group membership with `id`, check directory GID with `stat` |
| New files don't inherit shared group | Ensure SGID bit is set on parent directory (`chmod g+s`) |
| `groupadd: GID already in use` | Pick a different GID or remove old entry |
| Cannot delete group | Ensure no user has it as primary group |

### Debug: Group Permission Issues

```bash
# Check effective groups for current session
$ id
groups=1000(alice),27(sudo),1002(devs)

# Check file/directory group ownership
$ stat -c '%U %G %a %n' /var/www/html
root www-data 2775 /var/www/html

# Test access as another user
$ sudo -u alice test -w /var/www/html && echo "writable" || echo "not writable"
writable

# Check supplementary groups are loaded
$ groups alice
alice : alice sudo devs
```

---

## Common Mistakes

1. **Forgetting `-a` in `usermod -G`** — without `-a`, you replace all
   supplementary groups instead of adding one.
2. **Not setting SGID on shared directories** — new files will use the
   user's primary group instead of the shared group.
3. **Ignoring group cache** — `id` and `groups` may show stale data;
   run `newgrp` or re-login after changes.
4. **Creating groups with conflicting names** — check existing groups
   before creating new ones.

---

## Key Takeaways

- Every user has one primary group and zero or more supplementary groups.
- `/etc/group` defines group membership; `/etc/passwd` defines primary group.
- `usermod -aG` adds to supplementary groups; `usermod -g` changes primary.
- SGID on directories ensures new files inherit the directory's group.
- Use `id` and `groups` to verify membership.

---

## See Also

- [01-users.md](01-users.md) — User account concepts
- [03-uid-and-gid.md](03-uid-and-gid.md) — UID/GID system details
- [06-file-permissions.md](06-file-permissions.md) — File permission model
- `man groupadd`, `man usermod`, `man group`
