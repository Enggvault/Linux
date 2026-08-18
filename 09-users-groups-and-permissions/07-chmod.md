# 07 - chmod

## Overview

`chmod` (Change Mode) modifies file and directory permissions. It accepts
two syntaxes: symbolic mode (human-readable) and numeric mode (octal).

```
  chmod
    |
    +---> Symbolic Mode:  u+rwx, g+rw, o-r
    |
    +---> Numeric Mode:   755, 644, 700
```

## Why This Matters

- Permissions control who can read, write, and execute files.
- Incorrect permissions are a leading cause of "Permission denied" errors.
- Setting correct permissions is essential for security and functionality.

---

## Core Concepts

### Symbolic Mode

Format: `[class][operator][permission]`

| Class | Symbol | Description |
|---|---|---|
| User | `u` | File owner |
| Group | `g` | File's group |
| Other | `o` | Everyone else |
| All | `a` | u + g + o |

| Operator | Meaning |
|---|---|
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permission |

**Examples:**

```bash
chmod u+rwx file      # Add rwx for owner
chmod g+rw file       # Add rw for group
chmod o-rwx file      # Remove rwx for others
chmod a+x file        # Add execute for everyone
chmod u=rwx,g=rx,o=r file   # Set exact permissions
chmod u=rw,go=r file         # Same as 644
```

### Numeric Mode (Octal)

Each digit represents one class: `UGO`

```
  7     5     5
  |     |     |
  |     |     +-- Other: r-x (4+0+1 = 5)
  |     +-------- Group: r-x (4+0+1 = 5)
  +-------------- User:  rwx (4+2+1 = 7)
```

**Common octal values:**

| Octal | Symbolic | Use Case |
|---|---|---|
| `755` | `rwxr-xr-x` | Executables, scripts, directories |
| `644` | `rw-r--r--` | Regular files (web content, configs) |
| `700` | `rwx------` | Private directories, SSH keys |
| `600` | `rw-------` | Private files, keys, configs |
| `640` | `rw-r-----` | Log files (owner rw, group r) |
| `750` | `rwxr-x---` | Shared directories (group access) |
| `777` | `rwxrwxrwx` | **AVOID** — world-writable |
| `775` | `rwxrwxr-x` | Group projects (with SGID) |

### Special Permissions with Octal

```
  2     7     5     5
  |     |     |     |
  |     |     |     +-- Other: r-x
  |     |     +-------- Group: r-x
  |     +-------------- User:  rwx
  +-------------------- SGID bit (2000)

Special bit values:
  SUID = 4000  (first digit: 4)
  SGID = 2000  (first digit: 2)
  Sticky = 1000 (first digit: 1)

chmod 4755 file  = SUID + rwxr-xr-x
chmod 2755 dir   = SGID + rwxr-xr-x
chmod 1777 /tmp  = Sticky + rwxrwxrwx
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `chmod [mode] [file]` | Change file permissions |
| `chmod -R [mode] [dir]` | Recursive chmod on directory |
| `chmod --reference=[ref] [file]` | Copy permissions from reference file |
| `ls -l` | View current permissions |
| `stat -c '%a' [file]` | View permissions in octal |
| `namei -l [path]` | Show permissions along entire path |

---

## Practical Examples

### Example 1: Basic chmod Operations

```bash
# Make a script executable
$ chmod u+x deploy.sh

# Set exact permissions
$ chmod 644 index.html

# Make a private directory
$ chmod 700 ~/.ssh
$ chmod 600 ~/.ssh/id_rsa

# Make executable for owner, readable for group
$ chmod 740 script.sh
```

### Example 2: Recursive chmod

```bash
# Set all files to 644 and directories to 755
$ find /var/www/html -type f -exec chmod 644 {} \;
$ find /var/www/html -type d -exec chmod 755 {} \;

# Or in one command
$ chmod -R u=rwX,g=rX,o=rX /var/www/html
# Capital X applies execute only to directories and already-executable files
```

### Example 3: Setting Special Bits

```bash
# SUID: run binary as owner (root)
$ chmod u+s /usr/local/bin/myapp
$ chmod 4755 /usr/local/bin/myapp

# SGID: new files inherit group
$ chmod g+s /srv/shared/
$ chmod 2775 /srv/shared/

# Sticky bit: only owner can delete their files
$ chmod +t /tmp/shared/
$ chmod 1777 /tmp/shared/
```

### Example 4: Symbolic vs Numeric — Equivalent Operations

```bash
# These are all equivalent to chmod 644:
chmod u=rw,go=r file
chmod 644 file
chmod u+rw,g+r,o+r file
chmod a+r,u+w,u-x file    # (adds rw for user, r for others)

# These are equivalent to chmod 755:
chmod u=rwx,go=rx file
chmod 755 file
chmod a+rwx,u-x file      # WRONG — this adds x to everyone!
```

### Example 5: Conditional chmod

```bash
# Add execute to all .sh files
$ find . -name "*.sh" -exec chmod +x {} \;

# Remove write for group on all files
$ find . -type f -exec chmod g-w {} \;

# Set permissions based on current permissions
$ find . -type f -perm 0777 -exec chmod 644 {} \;
# Find files that are world-writable and fix them
```

### Example 6: Using Capital X

```bash
$ mkdir -p testdir/subdir
$ touch testdir/file1 testdir/subdir/file2

$ chmod -R u=rwX,g=rX,o=rX testdir/

# Capital X:
# - On directories: adds execute (needed to enter)
# - On files: only adds execute if already executable
# - On non-executable files: does NOT add execute

$ ls -laR testdir/
testdir/:
drwxr-xr-x 2 user user 4096 Aug 18 09:00 subdir/
-rw-r--r-- 1 user user    0 Aug 18 09:00 file1    # no x

testdir/subdir/:
-rw-r--r-- 1 user user    0 Aug 18 09:00 file2   # no x
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `chmod: operation not permitted` | Use `sudo` or check immutable bit (`lsattr`) |
| `chmod: invalid mode` | Check syntax; numeric must be 1-4 octal digits |
| `Permission denied` after chmod | Check parent directory permissions too |
| SUID not working on script | SUID is ignored on interpreted scripts; use `sudo` |
| Recursive chmod broke symlinks | Use `-H` or `-L` flag, or `find` to avoid symlinks |

### Debug: chmod Issues

```bash
# Check what chmod actually set
$ stat -c '%A %a %n' file
-rwxr-xr-x 755 file

# Check if immutable bit is set
$ lsattr file
----i------------- file
# Remove: sudo chattr -i file

# Check ACLs (may override standard perms)
$ getfacl file

# Check if mount is read-only
$ mount | grep "$(df --output=target file | tail -1)"
/dev/sda1 on / type ext4 (ro,errors=remount-ro)
# Remount rw: sudo mount -o remount,rw /
```

---

## Common Mistakes

1. **`chmod 777` as a quick fix** — always diagnose the actual problem;
   777 is a security hazard.
2. **Forgetting directory `x`** — you can't `cd` into a directory
   without the execute bit.
3. **Using `-R` on symlinks** — recursive chmod follows symlinks and
   can change permissions on unintended files.
4. **Confusing `=` and `+`** — `u+x` adds execute; `u=x` sets ONLY
   execute (removes read/write).
5. **Ignoring special bits** — SUID/SGID/sticky are powerful; set them
   intentionally, not accidentally.

---

## Key Takeaways

- `chmod` accepts symbolic (`u+rwx`) or numeric (`755`) mode.
- Numeric: r=4, w=2, x=1; sum per class (e.g., 755 = rwxr-xr-x).
- Use `find` + `exec` for targeted recursive changes.
- `X` (capital) adds execute only to directories, not regular files.
- Always verify with `ls -l` or `stat` after changing permissions.

---

## See Also

- [06-file-permissions.md](06-file-permissions.md) — Permission model
- [08-chown.md](08-chown.md) — Changing ownership
- [09-umask.md](09-umask.md) — Default permissions
- `man chmod`
