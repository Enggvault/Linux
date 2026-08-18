# 10 - Access Control Lists (ACLs)

## Overview

ACLs extend the standard Unix permission model by allowing per-user and
per-group permissions beyond the single user/group/other triad. ACLs are
stored on supported filesystems (ext4, XFS, Btrfs) and are checked after
standard permissions.

```
  Standard Permissions:
  -rw-r--r-- 1 alice devs report.txt
  |       |
  owner   group   other

  Extended with ACL:
  -rw-r--r--+ 1 alice devs report.txt
                 ^
                 + indicates ACL present

  ACL entries:
  user::rw-           (owner)
  user:bob:r--        (bob gets read)
  group::r--          (group)
  group:devs:rw-      (devs group gets read+write)
  mask::rw-           (effective mask)
  other::r--          (others)
```

## Why This Matters

- Standard Unix permissions are limited to one user and one group per file.
- ACLs allow fine-grained access control (e.g., give bob read access
  without changing owner or group).
- Common use: web servers, shared directories, complex permission
  requirements that can't be solved with standard permissions alone.

---

## Core Concepts

### ACL Entry Types

| Entry | Description |
|---|---|
| `user::` | Owner permissions |
| `user:name:` | Named user permissions |
| `group::` | Owning group permissions |
| `group:name:` | Named group permissions |
| `mask::` | Effective permission mask |
| `other::` | Everyone else permissions |
| `default:user::` | Default owner permissions (inherited) |
| `default:user:name:` | Default named user (inherited) |
| `default:group::` | Default group (inherited) |
| `default:group:name:` | Default named group (inherited) |
| `default:mask::` | Default mask (inherited) |
| `default:other::` | Default other (inherited) |

### ACL Mask

The mask is the maximum permission any named user, named group, or
owning group can have:

```
  ACL entry:  user:bob:rwx
  mask:       r-x
  effective:  r-x  (AND of entry and mask)

  The mask limits the effective permissions of:
  - Named users (user:name:)
  - Owning group (group::)
  - Named groups (group:name:)
```

### Access Check Order

```
  1. Is file owner?        -> use user:: permissions
  2. Is named user in ACL? -> use user:name: permissions (masked)
  3. Is in owning group?   -> use group:: permissions (masked)
  4. Is in named group?    -> use group:name: permissions (masked)
  5. None of above?        -> use other:: permissions
  6. Is default ACL?       -> inherit default permissions
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `getfacl [file]` | Display ACL entries |
| `setfacl -m [entry] [file]` | Modify ACL |
| `setfacl -x [entry] [file]` | Remove ACL entry |
| `setfacl -b [file]` | Remove all ACLs |
| `setfacl -d [entry] [file]` | Set default ACL |
| `ls -l` | `+` indicates ACL present |

### `getfacl` — View ACLs

```bash
$ getfacl report.txt
# file: report.txt
# owner: alice
# group: devs
user::rw-
user:bob:r--
group::r--
group:devs:rw-
mask::rw-
other::r--
```

### `setfacl` — Set ACLs

```bash
# Add read for user bob
$ setfacl -m u:bob:r-- report.txt

# Add read+write for group devs
$ setfacl -m g:devs:rw- report.txt

# Set ACL mask
$ setfacl -m m::rw- report.txt

# Remove specific entry
$ setfacl -x u:bob report.txt

# Remove all ACLs
$ setfacl -b report.txt

# Set default ACL (inherited by new files)
$ setfacl -d -m u:bob:r-- /srv/shared/
```

---

## Practical Examples

### Example 1: Grant Read Access to Specific User

```bash
# bob needs read access to alice's report
$ getfacl report.txt
user::rw-
group::r--
other::r--

# Add ACL for bob
$ setfacl -m u:bob:r-- report.txt

# Verify
$ getfacl report.txt
user::rw-
user:bob:r--
group::r--
mask::rw-
other::r--

# ls -l shows + for ACL
$ ls -l report.txt
-rw-r--r--+ 1 alice devs 4096 Aug 18 09:00 report.txt
```

### Example 2: Shared Directory with Default ACLs

```bash
# Create shared directory
$ mkdir /srv/project
$ chown root:project /srv/project
$ chmod 2775 /srv/project

# Set default ACLs for new files
$ setfacl -d -m g:project:rw- /srv/project/
$ setfacl -d -m o::--- /srv/project/

# Verify default ACLs
$ getfacl /srv/project/
# file: srv/project/
# owner: root
# group: project
# flags: -s-
user::rwx
group::rwx
other::---
default:user::rwx
default:group::rw-
default:group:project:rw-
default:mask::rwx
default:other::---

# New files inherit default ACLs
$ touch /srv/project/newfile.txt
$ getfacl /srv/project/newfile.txt
user::rw-
group::rw-
group:project:rw-
mask::rw-
other::---
```

### Example 3: Web Server ACL Scenario

```bash
# nginx needs read, php-fpm needs write
$ setfacl -m u:nginx:rX /var/www/html/
$ setfacl -m u:php-fpm:rwx /var/www/html/
$ setfacl -d -m u:nginx:rX /var/www/html/
$ setfacl -d -m u:php-fpm:rwx /var/www/html/

# Verify
$ getfacl /var/www/html/
user::rwx
user:nginx:r-x
user:php-fpm:rwx
group::r-x
mask::rwx
other::---
default:user::rwx
default:user:nginx:r-x
default:user:php-fpm:rwx
default:group::r-x
default:mask::rwx
default:other::---
```

### Example 4: Backup and Restore ACLs

```bash
# Backup ACLs
$ getfacl -R /srv/project > /backup/acl_backup.txt

# Restore ACLs
$ setfacl --restore=/backup/acl_backup.txt

# Or use tar with ACL support
$ tar --acls -czf backup.tar.gz /srv/project/
$ tar --acls -xzf backup.tar.gz -C /
```

### Example 5: Remove and Reset ACLs

```bash
# Remove all ACLs
$ setfacl -b /srv/project/

# Remove specific entry
$ setfacl -x u:bob /srv/project/

# Recalculate mask
$ setfacl -m m::rx /srv/project/

# Check mask effectiveness
$ getfacl /srv/project/ | grep -E "^user:bob|^mask"
user:bob:r-x
mask::r-x
# bob effective: r-x (limited by mask)
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `+` in `ls -l` but getfacl shows nothing | Check extended attributes, run `setfacl -b` |
| ACL not inherited by new files | Ensure default ACLs are set with `-d` |
| `setfacl: Operation not supported` | Filesystem may not support ACLs; check mount options |
| Effective permissions less than expected | Check ACL mask; mask limits named entries |
| Cannot set ACL | Need root or file ownership; use `sudo` |

### Debug: ACL Issues

```bash
# Check if filesystem supports ACLs
$ tune2fs -l /dev/sda1 | grep "Default mount options"
Default mount options: user_xattr acl

# Or check mount options
$ mount | grep " / "
/dev/sda1 on / type ext4 (rw,relatime,errors=remount-ro,xattr,acl)

# Recalculate ACL mask
$ setfacl -k /path/to/file    # Remove ACL mask
$ setfacl -m m::rwx /path/to/file  # Set explicit mask

# Compare standard vs ACL permissions
$ ls -l file.txt
-rw-r--r--+ 1 alice devs 0 ...
$ getfacl file.txt
user::rw-
user:bob:r--   # bob gets r-- from ACL
group::r--
mask::rw-      # mask limits effective to rw-
```

---

## Common Mistakes

1. **Forgetting default ACLs** — without `-d`, new files won't inherit
   ACLs from the parent directory.
2. **Ignoring the mask** — named user/group entries are limited by the
   mask; always check both.
3. **Not backing up ACLs** — ACLs are not always preserved by tools
   like `cp`; use `--acls` with tar or getfacl for backup.
4. **Using ACLs when standard permissions suffice** — ACLs add complexity;
   use them only when standard permissions can't achieve the goal.
5. **Forgetting `setfacl -b` to clean up** — stale ACLs can cause
   unexpected permission issues.

---

## Key Takeaways

- ACLs extend Unix permissions with per-user and per-group entries.
- `getfacl` shows ACLs; `setfacl` modifies them.
- Default ACLs (`-d`) are inherited by new files/directories.
- The ACL mask limits effective permissions of named entries.
- Always back up ACLs before major changes.

---

## See Also

- [06-file-permissions.md](06-file-permissions.md) — Standard permissions
- [07-chmod.md](07-chmod.md) — Changing permissions
- [12-access-control-workflow.md](12-access-control-workflow.md) — Complete workflow
- `man getfacl`, `man setfacl`
