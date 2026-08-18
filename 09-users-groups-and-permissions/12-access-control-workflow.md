# 12 - Access Control Workflow

## Overview

When a process tries to access a file, the kernel performs a series of
checks in a specific order. This document walks through the complete
access control workflow from user login through file access, connecting
all the concepts from this chapter.

## Why This Matters

- Understanding the full workflow helps diagnose "Permission denied"
  errors systematically.
- Every access control mechanism (permissions, ACLs, capabilities)
  fits into this workflow.
- Knowing the order of checks prevents incorrect troubleshooting.

---

## Core Concepts

### Complete Access Control Flow Diagram

```
+=======================================================================+
|                     FILE ACCESS CHECK FLOW                             |
+=======================================================================+
|                                                                        |
|  Process (running as UID 1000, GID 1002)                              |
|       |                                                                |
|       v                                                                |
|  +--------------------------+                                          |
|  | 1. CAPABILITY CHECK      |                                          |
|  |    Does process have     |                                          |
|  |    CAP_DAC_OVERRIDE?     |-- YES --> ACCESS GRANTED                 |
|  |    or CAP_DAC_READ_?     |                                          |
|  +--------------------------+                                          |
|       | NO                                                             |
|       v                                                                |
|  +--------------------------+                                          |
|  | 2. ROOT CHECK            |                                          |
|  |    Is UID == 0?          |-- YES --> ACCESS GRANTED                 |
|  +--------------------------+                                          |
|       | NO                                                             |
|       v                                                                |
|  +--------------------------+                                          |
|  | 3. OWNER CHECK           |                                          |
|  |    Is UID == file owner? |                                          |
|  +--------------------------+                                          |
|       | YES                        | NO                                |
|       v                            v                                   |
|  +-----------------+     +--------------------------+                 |
|  | Check user::    |     | 4. GROUP CHECK           |                 |
|  | ACL entry       |     | Is GID in file's group?  |                 |
|  | OR user perms   |     | Or in ACL named groups?  |                 |
|  +-----------------+     +--------------------------+                 |
|       | YES                     | YES            | NO                  |
|       v                         v                v                     |
|  +-----------------+     +-------------+  +-------------+             |
|  | Check mask      |     | Check group |  | 5. OTHER    |             |
|  | effective perms |     | ACL entry   |  | Check other |             |
|  +-----------------+     | OR group    |  | ACL entry   |             |
|       |                  | perms       |  | OR other    |             |
|       v                  +-------------+  | perms       |             |
|  +-----------------+       |              +-------------+             |
|  | ACCESS GRANTED  |       v                    |                      |
|  | (subject to     |  +-------------+           v                      |
|  |  ACL mask)      |  | Check mask  |    +------------------+        |
|  +-----------------+  +-------------+    | ACCESS DENIED     |        |
|                        |                 | (EACCES returned) |        |
|                        v                 +------------------+        |
|                   +-------------+                                    |
|                   | ACCESS      |                                    |
|                   | GRANTED     |                                    |
|                   +-------------+                                    |
+=======================================================================+
```

### Simplified Permission Check Flow

```
  open("/path/to/file", O_RDONLY)
       |
       v
  +-----------+     +-----------+     +-----------+     +-----------+
  | UID match | --> | GID match | --> | ACL match | --> | OTHER     |
  | (owner?)  |     | (group?)  |     | (named?)  |     | (public)  |
  +-----------+     +-----------+     +-----------+     +-----------+
       |                 |                 |                 |
       v                 v                 v                 v
  user::perms      group::perms      ACL entry        other::perms
       |                 |                 |                 |
       +-----------------+-----------------+-----------------+
       |
       v
  AND with mask (if ACL present)
       |
       v
  ALLOWED / DENIED
```

### Permission Check Decision Matrix

```
+----------+----------+----------+---------+-----------+
|  Owner   |  Group   |  Other   |  ACL    |  Result   |
+----------+----------+----------+---------+-----------+
|  MATCH   |  -       |  -       |  NONE   | owner::   |
|  NO      |  MATCH   |  -       |  NONE   | group::   |
|  NO      |  NO      |  -       |  NONE   | other::   |
|  MATCH   |  -       |  -       |  YES    | user::    |
|  NO      |  MATCH   |  -       |  YES    | group::   |
|  NO      |  MATCH   |  -       |  YES    | group:x:  |
|  NO      |  NO      |  -       |  YES    | other::   |
|  NO      |  NO      |  NO      |  YES    | DENIED    |
+----------+----------+----------+---------+-----------+

ACL presence changes the resolution path!
```

---

## Practical Examples

### Example 1: Trace a Permission Denial

```bash
# Scenario: bob tries to read /home/alice/secret.txt

$ id bob
uid=1001(bob) gid=1001(bob) groups=1001(bob)

$ ls -la /home/alice/secret.txt
-rw------- 1 alice alice 4096 Aug 18 09:00 /home/alice/secret.txt

$ sudo -u bob cat /home/alice/secret.txt
cat: /home/alice/secret.txt: Permission denied

# Workflow trace:
# 1. Process UID=1001(bob), file UID=1000(alice) -> NOT owner
# 2. Process GID=1001(bob), file GID=1000(alice) -> NOT group
# 3. Check other:: --- -> --- (no read)
# 4. ACCESS DENIED

# Fix: add ACL for bob
$ sudo setfacl -m u:bob:r-- /home/alice/secret.txt
$ sudo -u bob cat /home/alice/secret.txt
contents of secret file...
```

### Example 2: Trace Group Permission

```bash
# Scenario: charlie tries to write to /srv/project/notes.txt

$ id charlie
uid=1003(charlie) gid=1003(charlie) groups=1003(charlie),1002(devs)

$ ls -la /srv/project/notes.txt
-rw-rw-r-- 1 alice devs 1024 Aug 18 09:00 /srv/project/notes.txt

$ sudo -u charlie tee /srv/project/notes.txt <<< "new content"
new content

# Workflow trace:
# 1. Process UID=1003(charlie), file UID=1000(alice) -> NOT owner
# 2. Process GID=1003(charlie), file GID=1002(devs)
#    -> charlie is in devs group (supplementary) -> MATCH
# 3. Check group:: rw- -> WRITE ALLOWED
# 4. ACCESS GRANTED
```

### Example 3: ACL Override Scenario

```bash
# Scenario: dave (not in devs group) needs write access to a file

$ id dave
uid=1004(dave) gid=1004(dave) groups=1004(dave)

$ ls -la /srv/project/shared.txt
-rw-r--r-- 1 alice devs 2048 Aug 18 09:00 /srv/project/shared.txt

# dave has no access via owner/group/other

# Add ACL entry for dave
$ sudo setfacl -m u:dave:rw- /srv/project/shared.txt

# Check ACL
$ getfacl /srv/project/shared.txt
user::rw-
user:dave:rw-       <- dave gets rw
group::r--
mask::rw-           <- mask limits dave to rw (ok)
other::---

# dave can now write
$ sudo -u dave tee /srv/project/shared.txt <<< "dave was here"
dave was here

# Note: dave's effective permissions are rw- (limited by mask)
```

### Example 4: Capabilities Bypass

```bash
# Scenario: process needs to bind to port 80 but isn't root

# Without capabilities:
$ python3 server.py
Permission denied: bind to 0.0.0.0:80

# With capabilities:
$ sudo setcap cap_net_bind_service=+ep /usr/bin/python3
$ sudo -u alice python3 server.py
Serving on port 80!

# Workflow:
# 1. Process UID=1000(alice), not root
# 2. Check capabilities: CAP_NET_BIND_SERVICE present
# 3. ACCESS GRANTED (capability bypasses standard checks)
```

### Example 5: Complete Login-to-File Workflow

```
+================================================================+
|  ALICE LOGS IN AND ACCESSES /etc/shadow                        |
+================================================================+
|                                                                 |
|  1. SSH LOGIN                                                   |
|     $ ssh alice@server                                         |
|     |                                                          |
|     v                                                          |
|     PAM authenticates alice (password, key, etc.)              |
|     Shell starts: bash (UID=1000, GID=1000)                   |
|                                                                 |
|  2. SUPPLEMENTARY GROUPS LOADED                                |
|     $ id                                                       |
|     uid=1000(alice) gid=1000(alice)                           |
|     groups=1000(alice),27(sudo),1002(devs)                    |
|     |                                                          |
|     v                                                          |
|     Kernel loads: permitted={1000,27,1002}, effective={1000}  |
|                                                                 |
|  3. ALICE RUNS: $ cat /etc/shadow                             |
|     |                                                          |
|     v                                                          |
|     Kernel checks:                                             |
|     |                                                          |
|     +-> File owner: UID 0 (root)                               |
|     |   alice UID 1000 != 0 -> NOT owner                      |
|     |                                                          |
|     +-> File group: GID 0 (root)                               |
|     |   alice groups: {1000,27,1002}                           |
|     |   0 not in alice's groups -> NOT group match             |
|     |                                                          |
|     +-> File other: --- (no permissions)                       |
|     |                                                          |
|     +-> Result: ACCESS DENIED                                  |
|                                                                 |
|  4. ALICE RUNS: $ sudo cat /etc/shadow                        |
|     |                                                          |
|     v                                                          |
|     sudo checks: alice in sudo group? YES (GID 27)            |
|     sudo authenticates: alice's password                       |
|     Process becomes: UID=0(root), GID=0(root)                 |
|     |                                                          |
|     v                                                          |
|     Kernel checks:                                             |
|     +-> File owner: UID 0 (root)                               |
|     |   process UID 0 == 0 -> OWNER MATCH                      |
|     |   Check user:: r-- -> READ ALLOWED                       |
|     |                                                          |
|     +-> Result: ACCESS GRANTED                                 |
+================================================================+
```

---

## Important Commands for Diagnosis

| Command | Purpose |
|---|---|
| `id` | Show current UID/GID/groups |
| `ls -l` | Show file permissions and ownership |
| `stat -c '%A %a %U %G'` | Octal permissions with owner/group |
| `getfacl [file]` | Show ACL entries |
| `namei -l [path]` | Show permissions along entire path |
| `capsh --print` | Show process capabilities |
| `getpcaps [pid]` | Show process capabilities by PID |
| `auditctl -a` | Set audit rules for access monitoring |

### `namei` — Trace Path Permissions

```bash
$ namei -l /home/alice/docs/secret.txt
f: /home/alice/docs/secret.txt
drwxr-xr-x  root     root     /
drwxr-xr-x  root     root     home/
drwx------  alice    alice    alice/         <- others denied
drwxr-xr-x  alice    alice    docs/
-rw-------  alice    alice    secret.txt     <- only alice

# Each directory must have 'x' to traverse
# If any directory denies access, the file is unreachable
```

### Audit File Access

```bash
# Monitor access to a specific file
$ sudo auditctl -w /etc/shadow -p r -k shadow-read
$ sudo ausearch -k shadow-read

# Monitor all permission denied events
$ sudo auditctl -a always,exit -F arch=b64 -S openat -F success=0 -k access_denied
$ sudo ausearch -k access_denied
```

---

## Troubleshooting

### Systematic Permission Diagnosis

```
  "Permission denied" on /path/to/file
       |
       v
  1. Check file permissions:
     $ ls -la /path/to/file
     - Who owns it? (user/group)
     - What permissions are set?
       |
       v
  2. Check your identity:
     $ id
     - Are you the owner?
     - Are you in the group?
       |
       v
  3. Check ACLs:
     $ getfacl /path/to/file
     - Are there ACL entries for you?
     - What's the mask?
       |
       v
  4. Check parent directories:
     $ namei -l /path/to/file
     - Can you traverse all directories?
     - Does each have +x?
       |
       v
  5. Check capabilities:
     $ capsh --print
     - Do you have CAP_DAC_OVERRIDE?
       |
       v
  6. Check other factors:
     - Immutable bit? (lsattr)
     - SELinux/AppArmor? (getenforce / aa-status)
     - Mount options? (ro vs rw)
```

### Common Diagnostic Commands

```bash
# Quick check: who can access this file?
$ ls -la /path/to/file
$ id                      # your UID/GID/groups
$ getfacl /path/to/file   # ACLs
$ namei -l /path/to/file  # path traversal

# Find files accessible by specific user
$ sudo -u bob find /srv -readable -type f 2>/dev/null

# Find files NOT accessible
$ sudo -u bob cat /srv/secret.txt 2>&1 | grep "Permission denied"

# Check if file is on read-only mount
$ mount | grep "$(df --output=source /path/to/file | tail -1)"
```

---

## Common Mistakes

1. **Forgetting parent directory permissions** — you can't access a file
   if you can't traverse its parent directories.
2. **Ignoring ACLs** — `ls -l` doesn't show ACL details; always use
   `getfacl` when permissions seem correct but access is denied.
3. **Confusing process and effective UID** — `setuid()` changes effective
   UID; check `/proc/[pid]/status` for actual values.
4. **Overlooking capabilities** — a process with `CAP_DAC_OVERRIDE`
   bypasses all file permission checks.
5. **Not checking SELinux/AppArmor** — MAC systems can deny access
   even when DAC permissions allow it.

---

## Key Takeaways

- The kernel checks: capabilities → owner → group → ACL → other → deny.
- Capabilities can bypass standard permission checks entirely.
- ACLs override standard group/other permissions when present.
- Always trace the full path with `namei -l` for directory traversal issues.
- Systematic diagnosis: file perms → identity → ACLs → path → capabilities → MAC.

---

## See Also

- [01-users.md](01-users.md) — User concepts
- [02-groups.md](02-groups.md) — Group concepts
- [06-file-permissions.md](06-file-permissions.md) — Permission model
- [07-chmod.md](07-chmod.md) — Changing permissions
- [08-chown.md](08-chown.md) — Changing ownership
- [09-umask.md](09-umask.md) — Default permissions
- [10-acl.md](10-acl.md) — Access Control Lists
- [11-capabilities.md](11-capabilities.md) — Linux capabilities
