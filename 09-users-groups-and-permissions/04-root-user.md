# 04 - Root User

## Overview

The root user (UID 0) is the superuser with unrestricted access to the
entire system. Root can read, write, and execute any file, run any
command, and bypass all permission checks.

```
+--------------------------------------------------+
|                  ACCESS HIERARCHY                  |
|                                                   |
|   root (UID 0)                                    |
|       |                                           |
|       |  unrestricted                             |
|       v                                           |
|   +---------------------------------------+       |
|   | Can do ANYTHING:                      |       |
|   | - Read/write any file                 |       |
|   | - Kill any process                    |       |
|   | - Load kernel modules                 |       |
|   | - Mount filesystems                   |       |
|   | - Bind to ports < 1024                |       |
|   | - Modify network config               |       |
|   | - Change system time                  |       |
|   +---------------------------------------+       |
|                                                   |
|   Regular Users (UID 1000+)                       |
|       |                                           |
|       |  restricted                               |
|       v                                           |
|   +---------------------------------------+       |
|   | Can only:                             |       |
|   | - Read/write own files                |       |
|   | - Run own processes                   |       |
|   | - Modify own settings                 |       |
|   | - Use sudo for admin tasks            |       |
|   +---------------------------------------+       |
+--------------------------------------------------+
```

## Why This Matters

- Root access is both essential and dangerous — a typo as root can destroy
  a system.
- Best practice: use root only when necessary, use `sudo` for specific
  admin tasks.
- Root account security is critical — it's the #1 target for attackers.

---

## Core Concepts

### Root Privileges

Root bypasses all standard permission checks:

| Check | Regular User | Root |
|---|---|---|
| File read (mode `---`) | Denied | Allowed |
| File write (mode `---`) | Denied | Allowed |
| Process kill (other user's) | Denied | Allowed |
| Port bind < 1024 | Denied | Allowed |
| Kernel module load | Denied | Allowed |
| Mount filesystem | Denied | Allowed |
| Modify `/etc/shadow` | Denied | Allowed |
| Firewall modification | Denied | Allowed |

### `su` vs `sudo`

| Feature | `su` | `sudo` |
|---|---|---|
| **Becomes root** | Yes | Runs single command as root |
| **Authentication** | Root password | User's own password |
| **Audit trail** | None | Logged (`/var/log/auth.log`) |
| **Scope** | Full shell | Specific command |
| **Security** | Less secure | More granular |
| **Usage** | `su -` or `su - root` | `sudo [command]` |

### The `su` Command

```bash
# Switch to root (requires root password)
$ su -
Password: ********
# whoami
root

# Switch to another user
$ su - alice
Password: ********
$ id
uid=1000(alice) gid=1000(alice)
```

### Login Shells and Environment

```bash
# "login shell" — loads full environment
$ su -
$ env | grep -E 'HOME|USER|SHELL|PATH'
HOME=/root
USER=root
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:...

# "non-login shell" — minimal environment
$ su
$ env | grep -E 'HOME|USER'
HOME=/home/alice
USER=alice
```

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `su -` | Switch to root (login shell) |
| `su - [user]` | Switch to another user |
| `sudo [cmd]` | Run command as root |
| `sudo -i` | Interactive root shell (login) |
| `sudo -s` | Interactive root shell (non-login) |
| `whoami` | Verify current user |
| `id` | Check UID/GID |
| `last root` | Show root login history |

### Switching to Root

```bash
# Method 1: su (requires root password)
$ su -
Password: ********
# echo $USER
root

# Method 2: sudo (requires your password)
$ sudo -i
[sudo] password for alice: ********
# whoami
root

# Method 3: sudo for single command
$ sudo ls /root
```

### Verifying Root Access

```bash
# Check effective UID
$ id -u
0                    # 0 = root

# Check username
$ whoami
root

# Check shell
$ echo $SHELL
/bin/bash
```

---

## Practical Examples

### Example 1: Safe Root Operations with sudo

```bash
# Instead of becoming root:
$ su -
# vim /etc/ssh/sshd_config

# Use sudo for specific commands:
$ sudo vim /etc/ssh/sshd_config
$ sudo systemctl restart sshd
$ sudo tail -f /var/log/auth.log
```

### Example 2: Emergency Root Access (Recovery Mode)

```bash
# At GRUB menu, edit kernel line and add:
init=/bin/bash

# System boots to root shell with read-only filesystem
# Remount root as read-write:
# mount -o remount,rw /

# Reset root password:
# passwd root

# Reboot:
# exec /sbin/init
```

### Example 3: Root Account Security Hardening

```bash
# 1. Lock root password (disable direct login)
$ sudo passwd -l root

# 2. Ensure root has no interactive shells
$ grep root /etc/passwd
root:x:0:0:root:/root:/usr/sbin/nologin
    # or /bin/false

# 3. Restrict su to wheel group
$ grep pam_wheel /etc/pam.d/su
auth       required   pam_wheel.so use_uid

# 4. Only allow root in specific TTYs
# In /etc/securetty:
tty1
tty2

# 5. Enable audit logging for root actions
$ sudo auditctl -a always,exit -F arch=b64 -F euid=0 -k root-commands
```

### Example 4: Detect Root Account Compromise

```bash
# Check for unauthorized root keys
$ sudo cat /root/.ssh/authorized_keys
# Should be empty or contain only known keys

# Check root login history
$ last root
root     pts/0    192.168.1.100  Mon Aug 18 09:00   still logged in

# Check for root crontabs
$ sudo crontab -l

# Check root's login shell
$ sudo grep ^root /etc/passwd
root:x:0:0:root:/root:/bin/bash  # <-- should be nologin
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `su: Authentication failure` | Root password may be locked; use `sudo` instead |
| `sudo: user not in sudoers` | Add user to sudo group: `usermod -aG sudo user` |
| `su -` doesn't change PATH | Use `su -l` or `su --login` explicitly |
| Root can't SSH | Check `/etc/ssh/sshd_config` for `PermitRootLogin` |
| Lost root password | Boot to single-user/recovery mode |

### Debug: Why Can't I Become Root?

```bash
# Check if root is locked
$ sudo passwd -S root
root L 2026-08-15 0 99999 7 -1
# L = locked

# Check if su is restricted to wheel
$ grep pam_wheel /etc/pam.d/su
# auth required pam_wheel.so use_uid

# Check if user is in wheel/sudo group
$ id alice
groups=1000(alice),27(sudo)    # 27=sudo

# Check sudoers
$ sudo visudo -l | grep alice
alice ALL=(ALL:ALL) ALL
```

---

## Common Mistakes

1. **Running daily tasks as root** — use `sudo` for specific commands
   instead of an interactive root shell.
2. **Disabling root SSH without testing** — ensure you have console
   access or another user with sudo before locking root out.
3. **Sharing root password** — never share; use `sudo` with individual
   user authentication.
4. **Forgetting to re-enable root** after maintenance — document changes
   to root account configuration.
5. **Editing root's `.bashrc`** — root's environment should be minimal;
   avoid customizations that could be hijacked.

---

## Key Takeaways

- UID 0 = root; the kernel grants root unrestricted access.
- Use `sudo` over `su` for admin tasks — better audit trail and granularity.
- Lock root's interactive login; use `sudo` instead.
- Always verify root access with `id -u` (should return 0).
- Root mistakes are system-wide — double-check before executing.

---

## See Also

- [05-sudo.md](05-sudo.md) — sudo configuration and usage
- [01-users.md](01-users.md) — User account concepts
- [03-uid-and-gid.md](03-uid-and-gid.md) — UID/GID system
- `man su`, `man sudo`, `man passwd`
