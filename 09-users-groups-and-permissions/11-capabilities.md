# 11 - Linux Capabilities

## Overview

Linux capabilities break the binary root/non-root model into fine-grained
privileges. Instead of running a process as root (full privileges), you
can grant only the specific capabilities it needs.

```
  Traditional model:
  +-----------+     +---------------------------+
  |  Process  | --> | ALL root privileges       |
  |  (root)   |     | (read/write/kill/mount/...) |
  +-----------+     +---------------------------+

  Capabilities model:
  +-----------+     +---------------------------+
  |  Process  | --> | CAP_NET_BIND_SERVICE only |
  |  (user)   |     | CAP_SETUID only           |
  +-----------+     +---------------------------+
                      (least privilege)
```

## Why This Matters

- Running services as root is a security risk — exploits get full access.
- Capabilities let you grant only the specific privileges a service needs.
- Better audit trail and reduced attack surface.
- Replaces the need for SUID binaries in many cases.

---

## Core Concepts

### Process Capabilities

Every process has five capability sets:

| Set | Description |
|---|---|
| **Permitted** | Capabilities the process may use |
| **Effective** | Capabilities actually in use right now |
| **Bounding** | Upper limit on permitted capabilities |
| **Inheritable** | Preserved across `execve()` |
| **Ambient** | Available to non-privileged processes |

### Key Capabilities

| Capability | Allows |
|---|---|
| `CAP_NET_BIND_SERVICE` | Bind to ports < 1024 |
| `CAP_NET_RAW` | Use raw sockets |
| `CAP_SYS_ADMIN` | Mount, namespace, etc. (very broad) |
| `CAP_SYS_PTRACE` | Trace/debug processes |
| `CAP_KILL` | Send signals to any process |
| `CAP_SETUID` | Change UID |
| `CAP_SETGID` | Change GID |
| `CAP_CHOWN` | Change file ownership |
| `CAP_DAC_OVERRIDE` | Bypass file permission checks |
| `CAP_SYS_TIME` | Set system clock |
| `CAP_SYS_MODULE` | Load kernel modules |
| `CAP_SYS_RESOURCE` | Override resource limits |
| `CAP_AUDIT_WRITE` | Write to kernel audit log |
| `CAP_MKNOD` | Create device nodes |
| `CAP_NET_ADMIN` | Network configuration |

### Capabilities vs SUID

| Feature | SUID | Capabilities |
|---|---|---|
| **Privilege** | Full root | Specific privileges only |
| **Scope** | Binary only | Process and binary |
| **Inheritance** | Via execve | Configurable |
| **Security** | All or nothing | Fine-grained |
| **Audit** | Difficult | Granular |

---

## Important Commands/Tools

| Command | Purpose |
|---|---|
| `capsh` | Display and modify capabilities |
| `getpcaps [pid]` | Show capabilities of a process |
| `setcap [cap] [binary]` | Set capabilities on a binary |
| `getcap [binary]` | Show capabilities of a binary |
| `cat /proc/[pid]/status \| grep Cap` | Raw capability bits |
| `prctl` | Set capabilities on running process |

### Viewing Process Capabilities

```bash
# Current shell capabilities
$ capsh --print
Current: = cap_chown,cap_dac_override,cap_fowner+ep
...

# Or using /proc
$ grep Cap /proc/self/status
CapPrm: 00000000a80425fb
CapEff: 00000000a80425fb
CapBnd: 00000000a80425fb
CapAmb: 0000000000000000

# Decode capability bits
$ capsh --decode=00000000a80425fb
0x00000000a80425fb=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_raw,cap_sys_chroot,cap_sys_ptrace,cap_sys_admin,cap_audit_write,cap_audit_control
```

### Setting Capabilities on Binaries

```bash
# Grant CAP_NET_BIND_SERVICE to nginx
$ sudo setcap cap_net_bind_service=+ep /usr/sbin/nginx

# Verify
$ getcap /usr/sbin/nginx
/usr/sbin/nginx = cap_net_bind_service+ep

# Grant multiple capabilities
$ sudo setcap cap_net_bind_service,cap_net_raw=+ep /usr/bin/myapp

# Remove all capabilities
$ sudo setcap -r /usr/sbin/nginx
```

### Using `capsh`

```bash
# Run a process with specific capabilities
$ sudo capsh --caps="cap_net_bind_service+eip" -- -c "python3 server.py"

# Drop to a shell with specific caps
$ sudo capsh --inh=+cap_net_bind_service --secamb=+cap_net_bind_service -- -c bash
```

---

## Practical Examples

### Example 1: Bind to Port 80 Without Root

```python
#!/usr/bin/env python3
# server.py - bind to port 80 as non-root user

from http.server import HTTPServer, SimpleHTTPRequestHandler

# Set capabilities: cap_net_bind_service=+ep
# Run: sudo setcap cap_net_bind_service=+ep /usr/bin/python3

server = HTTPServer(('0.0.0.0', 80), SimpleHTTPRequestHandler)
print("Serving on port 80 (non-root!)")
server.serve_forever()
```

```bash
# Grant capability
$ sudo setcap cap_net_bind_service=+ep /usr/bin/python3

# Run as non-root user
$ python3 server.py
Serving on port 80 (non-root!)
```

### Example 2: Docker Container Capabilities

```bash
# Drop all capabilities, add only needed ones
$ docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE myapp

# See container capabilities
$ docker run --rm --cap-drop=ALL --cap-add=NET_BIND_SERVICE \
  alpine sh -c 'cat /proc/1/status | grep Cap'

# Run with specific capabilities
$ docker run --cap-add=NET_ADMIN --cap-drop=ALL myapp
```

### Example 3: systemd Service Capabilities

```ini
# /etc/systemd/system/myapp.service
[Service]
ExecStart=/usr/local/bin/myapp
User=myapp
Group=myapp
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
```

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl start myapp
$ sudo systemctl status myapp
# myapp runs as user "myapp" with only CAP_NET_BIND_SERVICE
```

### Example 4: Inspect All System Capabilities

```bash
# List all capabilities
$ capsh --print | grep "Current"
Current: = cap_chown,cap_dac_override,cap_fowner+ep

# Find all binaries with capabilities
$ sudo find / -exec getcap {} + 2>/dev/null
/usr/bin/ping = cap_net_raw+ep
/usr/bin/passwd = cap_setuid+ep
/usr/bin/sudo = cap_setuid+ep

# Find SUID binaries
$ find / -perm -4000 -type f 2>/dev/null
/usr/bin/passwd
/usr/bin/sudo
/usr/bin/su
```

### Example 5: Compare Root vs Capabilities

```bash
# Full root
$ sudo capsh --print
Current: = cap_chown,cap_dac_override,cap_fowner,cap_fsetid,
cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,
cap_net_raw,cap_sys_chroot,cap_sys_ptrace,cap_sys_admin,
cap_audit_write,cap_audit_control+ep

# Only net_bind_service
$ sudo capsh --caps="cap_net_bind_service+eip" --print
Current: = cap_net_bind_service+ep
# Much smaller attack surface!
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `capsh: command not found` | Install `libcap2-bin` (Debian) or `libcap` (RHEL) |
| `getpcaps: command not found` | Install `libcap2-bin` |
| Capabilities not taking effect | Check with `getcap`, verify binary has them |
| `Operation not permitted` despite capabilities | Check bounding set, ambient capabilities |
| Capabilities not inherited by child | Check inheritable set, `prctl()` settings |

### Debug: Capabilities Issues

```bash
# Check if capabilities are supported
$ grep -i cap /proc/filesystems
# Should show capability support

# Check kernel parameter
$ sudo sysctl -a | grep capability
kernel.cap_last_cap = 41

# Check process capabilities in detail
$ grep Cap /proc/$$/status
CapPrm: 00000000a80425fb    # Permitted
CapEff: 00000000a80425fb    # Effective
CapBnd: 00000000a80425fb    # Bounding
CapAmb: 0000000000000000    # Ambient

# Decode with capsh
$ capsh --decode=00000000a80425fb

# Check if setcap works on filesystem
$ sudo setcap cap_net_bind_service=+ep /usr/bin/test
# If error: filesystem doesn't support extended attributes
```

---

## Common Mistakes

1. **Granting `CAP_SYS_ADMIN`** — this is almost equivalent to root;
   avoid it unless absolutely necessary.
2. **Forgetting bounding set** — capabilities can't exceed the bounding
   set, even if granted.
3. **Not checking `/proc/[pid]/status`** — capabilities can be dropped
   after process starts; check actual running capabilities.
4. **Using SUID when capabilities suffice** — capabilities are more
   secure and granular.
5. **Ignoring `NoNewPrivileges`** — this prevents capability escalation;
   use it in systemd services.

---

## Key Takeaways

- Capabilities decompose root into fine-grained privileges.
- `setcap` sets capabilities on binaries; `getcap`/`getpcaps` inspect them.
- Use `cap_net_bind_service` instead of running as root for port binding.
- Docker and systemd support capability management.
- Always grant minimal capabilities needed — check bounding set.

---

## See Also

- [04-root-user.md](04-root-user.md) — Root account
- [05-sudo.md](05-sudo.md) — sudo for privilege escalation
- [12-access-control-workflow.md](12-access-control-workflow.md) — Complete workflow
- `man capabilities`, `man capsh`, `man setcap`, `man getpcaps`
