# The /run Directory — Runtime Data

## Overview

`/run` is a **tmpfs** (RAM-backed) filesystem that stores volatile runtime data for processes. It replaces the older `/var/run` and `/var/lock` directories (which are now symlinks to `/run`). Data in `/run` is lost on reboot.

```
/run/
├── systemd/           Systemd runtime data
├── user/              Per-user runtime data
├── lock/              Lock files
├── mount/             Mount metadata
├── screen/            Screen session sockets
├── docker.sock        Docker daemon socket
├── sshd.pid           SSH daemon PID file
├── syslog.pid         Syslog daemon PID file
├── *.pid              Other daemon PID files
└── *.sock             Other daemon sockets
```

## Why This Matters

- **Ephemeral storage**: Runtime data that changes during operation belongs here, not in `/var`.
- **tmpfs**: All data is in RAM, making access fast and ensuring automatic cleanup on reboot.
- **Systemd integration**: Many systemd components store state in `/run`.
- **Security**: tmpfs can be mounted with restrictive options (noexec, nosuid).

## Key Subdirectories

### /run/systemd — Systemd State

Systemd stores its runtime state here.

```
/run/systemd/
├── ask-password/      Password prompt requests
├── journal/           Systemd journal runtime
├── notify-socket/     Notification socket
├── private/           Private systemd data
├── systemd-shutdownd/ Shutdown coordination
├── units/             Active unit state
│   ├── sql.service/   Per-service state
│   └── ...
└── users/             Per-user runtime data
    └── 1000/          UID 1000 runtime
        └── manager    User session manager
```

### /run/user — Per-User Runtime Data

Each logged-in user gets a subdirectory under `/run/user/[uid]/`.

```bash
# Current user's runtime directory
ls /run/user/$(id -u)/

# Contents typically include:
# bus       D-Bus session bus socket
# gnat/     GNOME runtime data
# pulse/    PulseAudio socket
# systemd/  User systemd instance
```

```bash
# Check the runtime directory path
echo $XDG_RUNTIME_DIR
# /run/user/1000

# These directories are created by systemd-logind
# Permissions: 0700 (owner only)
ls -la /run/user/
# drwxr-xr-x 12 1000 1000 480 ... 1000/
```

### /run/lock — Lock Files

Legacy location for lock files. Now a symlink or subdirectory within `/run`.

```bash
# Lock files prevent concurrent access to resources
ls /run/lock/
# apt/        APT package manager locks
# lvm/        LVM lock directory
```

## PID Files

Many daemons write their process ID to a `.pid` file. This allows other programs to send signals to the daemon.

```bash
# Example PID file contents
cat /run/sshd.pid
# 1234

# Stop a service using its PID file
sudo kill $(cat /run/sshd.pid)

# Check if a daemon is running by checking PID file
if [ -f /run/nginx.pid ]; then
    echo "Nginx is running with PID $(cat /run/nginx.pid)"
else
    echo "Nginx is not running"
fi
```

### Common PID File Locations

```
Daemon              PID File
──────────────      ────────────────────
sshd                /run/sshd.pid
nginx               /run/nginx.pid
crond               /run/crond.pid
rsyslogd            /run/rsyslogd.pid
docker              /run/docker.pid
multipathd          /run/multipathd.pid
atd                 /run/atd.pid
```

## Sockets

Many daemons communicate via Unix domain sockets stored in `/run`.

```bash
# Docker daemon socket
ls -la /run/docker.sock
# srw-rw---- 1 root docker 0 ... /run/docker.sock

# D-Bus system bus
ls -la /run/dbus/system_bus_socket

# systemd notification socket
ls -la /run/systemd/notify-socket

# Use the socket with docker
docker ps  # Connects via /run/docker.sock
```

## Practical Examples

### Inspecting Runtime State

```bash
# List all PID files
find /run -name "*.pid" -type f

# List all socket files
find /run -name "*.sock" -type s

# Check if a specific service has a PID file
systemctl show nginx -p MainPID

# View systemd runtime data
ls -la /run/systemd/units/

# View active systemd services
systemctl list-units --type=service --state=active
```

### Managing tmpfs Mounts

```bash
# Check current tmpfs mounts
findmnt -t tmpfs
mount | grep tmpfs

# Typical /run mount options
# tmpfs /run tmpfs nosuid,nodev,noexec,mode=0755 0 0

# Create a custom tmpfs mount
sudo mount -t tmpfs -o size=100M,nosuid,nodev tmpfs /mnt/tmpfs

# Unmount
sudo umount /mnt/tmpfs

# Make persistent in /etc/fstab
# tmpfs /run tmpfs defaults,size=512M,noexec,nosuid,nodev,mode=0755 0 0
```

### Cleaning Up Runtime Data

```bash
# /run is automatically cleaned on reboot (tmpfs)

# To manually clean runtime data (DANGER - breaks running services)
sudo rm -rf /run/myapp/*

# Safely remove stale PID files
# (only if the process is confirmed dead)
PIDFILE=/run/myapp.pid
if [ -f "$PIDFILE" ]; then
    PID=$(cat "$PIDFILE")
    if ! kill -0 "$PID" 2>/dev/null; then
        echo "Stale PID file, removing"
        rm "$PIDFILE"
    fi
fi
```

## /run vs /var/run

```
Comparison:
┌──────────────────┬──────────────────────┬──────────────────────┐
│  Aspect          │  /run                │  /var/run            │
├──────────────────┼──────────────────────┼──────────────────────┤
│  Location        │  Primary             │  Symlink to /run     │
│  Filesystem      │  tmpfs               │  tmpfs (via /run)    │
│  Persists        │  No (RAM only)       │  No                  │
│  Created by      │  init system         │  init system         │
│  Manages         │  PID files, sockets  │  Same (legacy)       │
│  Standard        │  Linux FHS 3.0+      │  Pre-FHS 3.0         │
└──────────────────┴──────────────────────┴──────────────────────┘
```

```bash
# Verify /var/run is a symlink
ls -la /var/run
# lrwxrwxrwx 1 root root 4 ... /var/run -> /run
```

## See Also

- `man systemd-logind` — Login manager
- `man tmpfs` — tmpfs filesystem
- `man systemd-run` — Run programs in transient scopes
- Chapter 09: [System Services](../09-system-services/)
- Chapter 12: [Systemd](../12-systemd/)
