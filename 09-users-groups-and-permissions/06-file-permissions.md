# 06 - File Permissions

## Overview

Linux uses a traditional Unix permission model with three classes (user,
group, other) and three permissions (read, write, execute). Every file
and directory has a set of permission bits that the kernel checks on every
access.

```
+--------------------------------------------+
|         PERMISSION MODEL                    |
|                                             |
|   +-------+  +-------+  +-------+          |
|   |  USER |  | GROUP |  | OTHER |          |
|   +-------+  +-------+  +-------+          |
|   | r w x |  | r w x |  | r w x |          |
|   +-------+  +-------+  +-------+          |
|     ^           ^           ^               |
|     |           |           |               |
|  owner      group       everyone            |
|  alice      devs        rest of world       |
+--------------------------------------------+
```

## Why This Matters

- File permissions are the primary access control mechanism in Linux.
- Incorrect permissions can expose sensitive data or break services.
- Understanding the model is essential for security, troubleshooting, and
  system administration.

---

## Core Concepts

### Permission Classes

| Class | Applies To | Symbol | Description |
|---|---|---|---|
| **User (u)** | File owner | `u` | The user who owns the file |
| **Group (g)** | File's group | `g` | Members of the file's group |
| **Other (o)** | Everyone else | `o` | All other users on the system |

### Permission Bits

| Permission | Files | Directories | Octal Value |
|---|---|---|---|
| **Read (r)** | View file contents | List directory contents | 4 |
| **Write (w)** | Modify file contents | Create/delete files in dir | 2 |
| **Execute (x)** | Run file as program | Enter/access directory | 1 |

### Viewing Permissions

```bash
$ ls -l report.txt
-rw-r--r-- 1 alice devs 4096 Aug 18 09:00 report.txt
|^^^^^^^^   |  |    |
|           |  |    +-- group
|           |  +------- owner
|           +---------- link count
+---------------------- permission string
```

### Permission String Breakdown

```
- r w x r w x r w x
| | | | | | | | | |
| | | | | | | | | +-- other: execute
| | | | | | | | +---- other: write
| | | | | | | +------ other: read
| | | | | | +-------- group: execute
| | | | | +---------- group: write
| | | | +------------ group: read
| | | +-------------- user: execute
| | +---------------- user: write
| +------------------ user: read
+-------------------- file type (-, d, l, c, b, s, p)
```

### Special Permission Bits

| Bit | Symbol | Octal | Effect |
|---|---|---|---|
| **SUID** | `s` in user x | 4000 | Run as file owner |
| **SGID** | `s` in group x | 2000 | Run as file's group / inherit group |
| **Sticky** | `t` in other x | 1000 | Only owner can delete file in dir |

### Octal Representation

Each permission class is a 3-bit number:

```
r = 4  (binary: 100)
w = 2  (binary: 010)
x = 1  (binary: 001)

+------------------+--------+--------+
| Permission       | Binary | Octal  |
+------------------+--------+--------+
| rwx              |  111   |   7    |
| rw-              |  110   |   6    |
| r-x              |  101   |   5    |
| r--              |  100   |   4    |
| -wx              |  011   |   3    |
| -w-              |  010   |   2    |
| --x              |  001   |   1    |
| ---              |  000   |   0    |
+------------------+--------+--------+

chmod 755 = rwxr-xr-x  (owner: full, group/others: read+execute)
chmod 644 = rw-r--r--  (owner: read+write, group/others: read only)
chmod 700 = rwx------  (owner: full, no access for others)
chmod 600 = rw-------  (owner: read+write only)
chmod 777 = rwxrwxrwx  (everyone: full access — AVOID)
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `ls -l` | View permissions |
| `stat [file]` | Detailed file info including octal perms |
| `chmod` | Change permissions |
| `chown` | Change owner |
| `chgrp` | Change group |
| `umask` | Set default permissions |

### Checking File Permissions

```bash
$ ls -la /etc/passwd
-rw-r--r-- 1 root root 2458 Aug 18 09:00 /etc/passwd

$ stat -c '%A %a %U %G %n' /etc/passwd
-rw-r--r-- 644 root root /etc/passwd

$ ls -ld /tmp
drwxrwxrwt 10 root root 4096 Aug 18 09:00 /tmp
                                      ^
                               sticky bit (t)
```

---

## Practical Examples

### Example 1: Permission Scenarios

```bash
# Scenario 1: Private file (only owner can access)
$ chmod 600 private.txt
-rw------- 1 alice alice 0 Aug 18 09:00 private.txt

# Scenario 2: Read-only shared file
$ chmod 644 shared.txt
-rw-r--r-- 1 alice devs 0 Aug 18 09:00 shared.txt

# Scenario 3: Executable script
$ chmod 755 script.sh
-rwxr-xr-x 1 alice alice 128 Aug 18 09:00 script.sh

# Scenario 4: Shared directory with SGID
$ chmod 2775 shared_dir/
drwxrwsr-x 2 alice devs 4096 Aug 18 09:00 shared_dir/

# Scenario 5: World-writable (DANGEROUS)
$ chmod 777 public.txt
-rwxrwxrwx 1 alice alice 0 Aug 18 09:00 public.txt
```

### Example 2: Directory Permissions

```bash
# Directory permissions affect navigation and listing:
$ chmod 755 mydir/
drwxr-xr-x 2 alice alice 4096 Aug 18 09:00 mydir/
  |  |  |  |  |  |  |
  |  |  |  |  +--+--+-- others: can list and enter
  |  +--+--+-------- group: can list and enter
  +------------------- owner: full control

# vs. chmod 700 mydir/
drwx------ 2 alice alice 4096 Aug 18 09:00 mydir/
  Only owner can enter and list
```

### Example 3: Hidden Permissions

```bash
# SUID on binary (runs as root)
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Mar 14 12:00 /usr/bin/passwd
    ^
    s = SUID (runs as root to modify /etc/shadow)

# Sticky bit on /tmp
$ ls -ld /tmp
drwxrwxrwt 10 root root 4096 Aug 18 09:00 /tmp
                                ^
                                t = sticky (only owner can delete their files)

# SGID on directory (new files inherit group)
$ ls -ld /var/shared/
drwxrwsr-x 2 root devs 4096 Aug 18 09:00 /var/shared/
       ^
       s = SGID (new files get "devs" group)
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `Permission denied` on file | Check owner, group, and permissions with `ls -l` |
| `Permission denied` on directory | Directory needs `x` bit to enter |
| SUID not working | Check binary is owned by root, has SUID bit |
| Sticky bit not working | Check directory permissions, use `chmod +t` |
| Cannot change permissions | Use `sudo` or be file owner |

### Debug: Permission Issues

```bash
# Check effective permissions
$ namei -l /home/alice/secret.txt
f: /home/alice/secret.txt
drwxr-xr-x  root     root     /
drwxr-x---  alice    alice    home/
drwx------  alice    alice    alice/
-rw-------  alice    alice    secret.txt
          ^           ^
          home: others denied (o-x)
          alice: group denied (g-x)

# Check for ACLs overriding standard permissions
$ getfacl /home/alice/secret.txt

# Check for immutable bit
$ lsattr /home/alice/secret.txt
----i------------- /home/alice/secret.txt
# Remove with: chattr -i file
```

---

## Common Mistakes

1. **`chmod 777` as a quick fix** — this exposes files to all users;
   find and fix the root cause instead.
2. **Missing `x` on directories** — you need `x` to enter a directory,
   even to `cd` into it.
3. **Forgetting SUID/SGID** — SUID on scripts is ignored for security;
   use binaries or `sudo` instead.
4. **Not checking ACLs** — `ls -l` doesn't show ACLs; use `getfacl`.
5. **Ignoring sticky bit on shared directories** — without it, any user
   can delete other users' files.

---

## Key Takeaways

- Three classes (user/group/other) × three permissions (read/write/execute).
- Octal: r=4, w=2, x=1; sum per class (e.g., 755 = rwxr-xr-x).
- SUID (4000), SGID (2000), Sticky (1000) are special bits.
- Directory `x` is required to enter; `w` is required to create/delete files.
- Always use least-privilege; avoid `chmod 777`.

---

## See Also

- [07-chmod.md](07-chmod.md) — Changing permissions
- [08-chown.md](08-chown.md) — Changing ownership
- [09-umask.md](09-umask.md) — Default permissions
- [10-acl.md](10-acl.md) — Access Control Lists
- `man chmod`, `man ls`, `man stat`
