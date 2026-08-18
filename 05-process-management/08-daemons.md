# Daemons

A daemon is a background process that runs without a controlling terminal, typically starting at boot and serving system-wide functions. Daemons are the backbone of Linux system services.

---

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    DAEMON ARCHITECTURE                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    INIT (PID 1)                      │   │
│  │                  systemd / SysVinit                  │   │
│  └────┬────────┬────────┬────────┬────────┬────────────┘   │
│       │        │        │        │        │                  │
│       ▼        ▼        ▼        ▼        ▼                  │
│  ┌────────┐┌────────┐┌────────┐┌────────┐┌────────┐        │
│  │ sshd   ││ nginx  ││ cron   ││ dbus   ││ syslogd│        │
│  │ :22    ││ :80    ││        ││        ││ :514   │        │
│  │        ││ :443   ││        ││        ││        │        │
│  └────────┘└────────┘└────────┘└────────┘└────────┘        │
│                                                             │
│  All daemons:                                               │
│    • Parent = PID 1 (init/systemd)                          │
│    • No controlling terminal                                │
│    • Run in background                                       │
│    • Typically start at boot                                │
│    • Provide system services                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Why This Matters

- **System services**: Web servers, databases, SSH, email all run as daemons
- **Background operation**: Processes must survive user logouts
- **Automatic restart**: Daemons restart on failure or reboot
- **Resource management**: Init systems control daemon lifecycle
- **Security**: Daemons run under specific users with limited privileges

---

## Core Concepts

### What Makes a Process a Daemon?

A process becomes a daemon through a specific sequence of operations:

```
┌─────────────────────────────────────────────────────────────┐
│                HOW A PROCESS BECOMES A DAEMON                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Normal Process              Daemon                        │
│  ┌──────────────────┐       ┌──────────────────┐          │
│  │  Has controlling  │       │  No controlling  │          │
│  │  terminal (tty)   │       │  terminal        │          │
│  │                   │       │                  │          │
│  │  Attached to      │       │  Detached from   │          │
│  │  session          │       │  session         │          │
│  │                   │       │                  │          │
│  │  Parent = shell   │       │  Parent = PID 1  │          │
│  │                   │       │                  │          │
│  │  Dies with shell  │       │  Survives logout │          │
│  └──────────────────┘       └──────────────────┘          │
│                                                             │
│  Steps to daemonize:                                        │
│    1. fork() + exit() — detach from parent                  │
│    2. setsid() — create new session, lose terminal          │
│    3. fork() again — prevent reacquiring terminal           │
│    4. chdir("/") — don't hold mount point busy              │
│    5. Close/reopen stdin/stdout/stderr — detach I/O        │
│    6. umask(0) — clear file creation mask                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Daemon Characteristics

| Characteristic         | Description                                      |
|------------------------|--------------------------------------------------|
| No controlling terminal | Cannot read from/write to a terminal              |
| Parent is PID 1        | Re parented to init/systemd after fork            |
| Runs in background     | No foreground interaction                         |
| Session leader          | Owns a session (from setsid())                   |
| Detached from TTY      | stdin/stdout/stderr point to /dev/null or logs   |
| System-wide service    | Serves all users, not just the starting user     |
| Survives logout        | Continues running after user logs out            |
| Starts at boot         | Typically started by init system                  |

---

## Daemon Creation: The Double-Fork Pattern

The double-fork pattern is the traditional method for daemonizing a process:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>

void daemonize(void) {
    pid_t pid;

    // Step 1: First fork — exit parent, child continues
    pid = fork();
    if (pid < 0) {
        perror("fork");
        exit(1);
    }
    if (pid > 0) {
        // Parent exits — child continues in background
        exit(0);
    }

    // Step 2: Create new session — become session leader
    if (setsid() < 0) {
        perror("setsid");
        exit(1);
    }

    // Step 3: Second fork — prevent reacquiring terminal
    pid = fork();
    if (pid < 0) {
        perror("fork");
        exit(1);
    }
    if (pid > 0) {
        exit(0);
    }

    // Step 4: Set file permissions
    umask(0022);

    // Step 5: Change to root directory
    if (chdir("/") < 0) {
        perror("chdir");
        exit(1);
    }

    // Step 6: Close standard file descriptors
    close(STDIN_FILENO);
    close(STDOUT_FILENO);
    close(STDERR_FILENO);

    // Step 7: Redirect to /dev/null
    open("/dev/null", O_RDONLY);  // stdin  → /dev/null
    open("/dev/null", O_WRONLY);  // stdout → /dev/null
    open("/dev/null", O_WRONLY);  // stderr → /dev/null
}
```

### Double-Fork Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                   DOUBLE-FORK DAEMONIZATION                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Original Process (PID 1000)                               │
│  ┌──────────────────────────┐                              │
│  │ Shell / script           │                              │
│  └────────────┬─────────────┘                              │
│               │ fork()                                      │
│               ▼                                              │
│  First Child (PID 1001)                                     │
│  ┌──────────────────────────┐                              │
│  │ setsid()                 │ ← becomes session leader      │
│  │ fork()                   │                              │
│  └────────────┬─────────────┘                              │
│               │                                              │
│    ┌──────────┴──────────┐                                  │
│    │                     │                                  │
│    ▼                     ▼                                  │
│  First Child          Second Child (PID 1002)               │
│  (PID 1001)           ┌──────────────────────────┐         │
│  ┌────────────────┐   │ Daemon Process            │         │
│  │ exit(0)        │   │                           │         │
│  │ (exits, leaving │   │ • chdir("/")             │         │
│  │  PID 1002      │   │ • close(0,1,2)           │         │
│  │  orphaned)     │   │ • redirect to /dev/null  │         │
│  └────────────────┘   │ • Parent = PID 1 (init)  │         │
│                       │ • No controlling terminal │         │
│                       └──────────────────────────┘         │
│                                                             │
│  Why double fork?                                           │
│    • First fork: parent exits, child becomes orphan         │
│    • setsid: new session, no terminal                       │
│    • Second fork: child can't reacquire terminal            │
│      (only session leader can, and this child isn't one)    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Daemon Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                    DAEMON LIFECYCLE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Boot / Manual Start                                        │
│  ┌──────────────────────────┐                              │
│  │ systemd / init starts    │                              │
│  │ daemon process           │                              │
│  └────────────┬─────────────┘                              │
│               │                                              │
│               ▼                                              │
│  ┌──────────────────────────┐      ┌────────────────┐      │
│  │      RUNNING             │◄────▶│  RESTART       │      │
│  │  (serving requests)      │      │  (on failure)  │      │
│  └────────────┬─────────────┘      └────────────────┘      │
│               │                                              │
│    ┌──────────┼──────────┐                                  │
│    │          │          │                                  │
│    ▼          ▼          ▼                                  │
│  ┌─────┐  ┌──────┐  ┌──────┐                              │
│  │STOP │  │RELOAD│  │CRASH │                              │
│  │     │  │      │  │      │                              │
│  └─────┘  └──────┘  └──────┘                              │
│  (SIGTERM) (SIGHUP) (signal/exit)                          │
│                                                             │
│  State transitions:                                         │
│    STARTING → RUNNING → STOPPING → STOPPED                  │
│    RUNNING → RELOADING → RUNNING                            │
│    RUNNING → FAILED → (auto) RESTARTING → RUNNING           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Daemon Lifecycle States

| State       | Description                              | Trigger                    |
|-------------|------------------------------------------|----------------------------|
| Starting    | Process initializing                     | init system start          |
| Running     | Actively serving requests                | Initialization complete    |
| Stopping    | Gracefully shutting down                 | SIGTERM / systemctl stop   |
| Stopped     | Not running                              | Stop complete              |
| Reloading   | Re-reading configuration                 | SIGHUP / systemctl reload  |
| Failed      | Crashed or failed to start               | Unrecoverable error        |
| Restarting  | Being restarted after failure            | systemd auto-restart       |

---

## Init Systems: systemd

systemd is the modern init system used by most Linux distributions.

### systemctl Commands

```bash
# Start a daemon
systemctl start nginx
systemctl start sshd

# Stop a daemon
systemctl stop nginx

# Restart a daemon
systemctl restart nginx

# Reload configuration (if supported)
systemctl reload nginx

# Check daemon status
systemctl status nginx
# ● nginx.service - A high performance web server
#    Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
#    Active: active (running) since Mon 2026-08-18 10:00:00 UTC
#    Main PID: 1234 (nginx)
#    Memory: 5.2M
#    CGroup: /system.slice/nginx.service
#            ├─1234 nginx: master process /usr/sbin/nginx
#            ├─1235 nginx: worker process
#            └─1236 nginx: worker process

# Enable daemon at boot
systemctl enable nginx

# Disable daemon at boot
systemctl disable nginx

# Enable and start
systemctl enable --now nginx

# List all running daemons
systemctl list-units --type=service --state=running

# List all available daemons
systemctl list-unit-files --type=service

# Check if daemon is enabled
systemctl is-enabled nginx

# Check if daemon is active
systemctl is-active nginx

# Show daemon details
systemctl show nginx

# View daemon logs
journalctl -u nginx
journalctl -u nginx -f         # Follow (tail)
journalctl -u nginx --since today
```

### Creating a systemd Service

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application Service
Documentation=https://myapp.example.com/docs
After=network.target
Wants=network-online.target
Requires=postgresql.service

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/myapp --config /etc/myapp/config.yml
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/bin/kill -TERM $MAINPID
Restart=on-failure
RestartSec=5
StartLimitBurst=3
StartLimitIntervalSec=60
StandardOutput=journal
StandardError=journal
SyslogIdentifier=myapp
KillMode=control-group
KillSignal=SIGTERM
TimeoutStartSec=30
TimeoutStopSec=30
Environment=HOME=/opt/myapp
Environment=LANG=en_US.UTF-8

[Install]
WantedBy=multi-user.target
```

### systemd Service Types

| Type        | Description                                        |
|-------------|----------------------------------------------------|
| `simple`    | Main process is the service (default)              |
| `forking`   | Service forks and parent exits (traditional daemon)|
| `oneshot`   | Runs once and exits (like a script)                |
| `notify`    | Like simple, but sends readiness notification      |
| `dbus`      | Acquires a D-Bus name when ready                   |
| `idle`      | Waits for all jobs to finish before starting        |

---

## Older Init: SysVinit

SysVinit uses init scripts in `/etc/init.d/`:

```bash
# Start a service (SysVinit)
/etc/init.d/nginx start
# or
service nginx start

# Stop a service
/etc/init.d/nginx stop

# Restart a service
/etc/init.d/nginx restart

# Check status
/etc/init.d/nginx status

# Enable at boot
update-rc.d nginx defaults
# or
chkconfig nginx on
```

### SysVinit vs systemd

```
┌──────────────────┬────────────────────┬────────────────────┐
│  Feature         │  SysVinit          │  systemd           │
├──────────────────┼────────────────────┼────────────────────┤
│  Boot speed      │  Sequential        │  Parallel          │
│  Dependencies    │  Manual scripts    │  Automatic (unit)  │
│  Logging         │  /var/log/syslog   │  journald          │  │
│  Service files   │  /etc/init.d/      │  /etc/systemd/     │
│  Parallel start  │  No                │  Yes               │
│  Socket activate │  No                │  Yes               │
│  Cgroup control  │  No                │  Yes               │
│  Auto restart    │  No                │  Yes               │
│  Modern distros  │  Legacy            │  Default           │
└──────────────────┴────────────────────┴────────────────────┘
```

---

## Logging for Daemons

### syslog (Traditional)

syslog is the traditional logging system for daemons.

```bash
# Daemon logging functions
logger "My daemon started"           # Write to syslog
logger -t mydaemon "Error occurred"  # With tag

# Configuration: /etc/rsyslog.conf or /etc/syslog.conf
# Daemon logs typically go to:
#   /var/log/syslog    — general system log
#   /var/log/daemon.log — daemon-specific log
#   /var/log/messages   — general messages

# View daemon logs
tail -f /var/log/syslog | grep mydaemon
grep mydaemon /var/log/syslog
```

### journald (systemd)

journald is the modern logging system integrated with systemd.

```bash
# View logs for a daemon
journalctl -u sshd
journalctl -u sshd --since "2026-08-18"
journalctl -u sshd --since today
journalctl -u sshd -f              # Follow in real-time
journalctl -u sshd -n 50           # Last 50 lines
journalctl -u sshd -p err          # Errors only

# Daemon-specific logging
journalctl -t mydaemon
journalctl -t mydaemon --since -1h

# Filter by priority
journalctl -u nginx -p warning
journalctl -u nginx -p err..alert

# Output formats
journalctl -u nginx -o json        # JSON format
journalctl -u nginx -o short       # Short format (default)
journalctl -u nginx -o verbose     # Full metadata
```

### Log Rotation

```bash
# /etc/logrotate.d/mydaemon
/var/log/mydaemon/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 myapp myapp
    postrotate
        systemctl reload mydaemon > /dev/null 2>&1 || true
    endscript
}
```

---

## Important Commands

### nohup and disown

```bash
# nohup — ignore SIGHUP, run after logout
nohup ./myprogram &
# Output goes to nohup.out by default
nohup ./myprogram > /var/log/myprogram.log 2>&1 &

# disown — remove job from shell's job table
./myprogram &
disown
# Shell won't send SIGHUP when it exits

# Combined: start process that survives logout
nohup ./myprogram &
disown
```

### daemon (SysVinit helper)

```bash
# daemonize a command (traditional)
daemon /usr/sbin/mydaemon

# Check if daemon is running
daemon --status /usr/sbin/mydaemon

# Stop a daemon
daemon --stop /usr/sbin/mydaemon
```

### pidof and pgrep

```bash
# Find PID of a running daemon
pidof nginx
# 1234 1235 1236

pgrep nginx
# 1234
# 1235
# 1236

# Check if daemon is running
pidof sshd && echo "SSH daemon is running"
```

### pgrep and pkill

```bash
# Find daemon PIDs
pgrep -f "mydaemon"

# Kill daemon by name
pkill -TERM mydaemon

# Kill daemon by PID file
kill $(cat /var/run/mydaemon.pid)
```

---

## Common Daemons

```
┌─────────────────────────────────────────────────────────────────┐
│                      COMMON LINUX DAEMONS                        │
├──────────────┬──────────────────────────────────────────────────┤
│  Daemon      │  Purpose                                         │
├──────────────┼──────────────────────────────────────────────────┤
│  sshd        │  SSH server — remote access                      │
│  nginx       │  Web server / reverse proxy                      │
│  apache2     │  Apache HTTP server                              │
│  cron        │  Job scheduler (time-based tasks)                │
│  crond       │  Same as cron (RHEL/CentOS name)                │
│  systemd     │  Init system, service manager (PID 1)            │
│  dbus-daemon │  D-Bus message bus daemon                        │
│  syslogd     │  System logging daemon                           │
│  rsyslogd    │  Reliable syslog daemon                          │
│  journald    │  systemd journal daemon (logging)                │
│  NetworkManager │ Network configuration daemon                  │
│  ssh-agent   │  SSH key agent                                   │
│  atd         │  One-time job scheduler                          │
│  crond       │  Periodic job scheduler                          │
│  cupsd       │  Print spooler daemon                            │
│  mysqld      │  MySQL database server                           │
│  postgres    │  PostgreSQL database server                      │
│  dockerd     │  Docker daemon                                   │
│  named       │  BIND DNS server                                 │
│  vsftpd      │  FTP server daemon                               │
│  postfix     │  Mail transfer agent                             │
│  named       │  DNS server (BIND)                               │
└──────────────┴──────────────────────────────────────────────────┘
```

### Identifying Running Daemons

```bash
# List all daemons (processes with no controlling terminal)
ps aux | awk '{print $1,$2,$6,$11}' | sort -k3 -rn | head -20

# List processes with highest memory (often daemons)
ps aux --sort=-%mem | head -10

# List all listening network services (daemons)
ss -tlnp
# State    Recv-Q    Send-Q    Local Address:Port    Peer Address:Port    Process
# LISTEN   0         128       0.0.0.0:22            0.0.0.0:*            users:(("sshd",pid=1234,fd=3))
# LISTEN   0         511       0.0.0.0:80            0.0.0.0:*            users:(("nginx",pid=5678,fd=6))
# LISTEN   0         128       0.0.0.0:443           0.0.0.0:*            users:(("nginx",pid=5678,fd=7))

# systemd services
systemctl list-units --type=service --state=running
```

---

## Practical Examples

### Example 1: Simple Daemon in Bash

```bash
#!/bin/bash
# A simple daemon example

DAEMON_NAME="mydaemon"
PIDFILE="/var/run/${DAEMON_NAME}.pid"
LOGFILE="/var/log/${DAEMON_NAME}.log"

# Function: start daemon
start() {
    if [ -f "$PIDFILE" ] && kill -0 $(cat "$PIDFILE") 2>/dev/null; then
        echo "$DAEMON_NAME is already running (PID $(cat $PIDFILE))"
        return 1
    fi

    echo "Starting $DAEMON_NAME..."

    # Daemonize
    nohup bash -c '
        exec > '"$LOGFILE"' 2>&1
        echo "Daemon started at $(date)"
        while true; do
            echo "$(date): heartbeat" >> '"$LOGFILE"'
            sleep 60
        done
    ' &
    local PID=$!
    echo $PID > "$PIDFILE"

    echo "$DAEMON_NAME started (PID $PID)"
}

# Function: stop daemon
stop() {
    if [ ! -f "$PIDFILE" ]; then
        echo "$DAEMON_NAME is not running (no PID file)"
        return 1
    fi

    local PID=$(cat "$PIDFILE")
    if kill -0 "$PID" 2>/dev/null; then
        echo "Stopping $DAEMON_NAME (PID $PID)..."
        kill -TERM "$PID"
        sleep 2
        kill -0 "$PID" 2>/dev/null && kill -9 "$PID"
        rm -f "$PIDFILE"
        echo "$DAEMON_NAME stopped"
    else
        echo "$DAEMON_NAME is not running (stale PID file)"
        rm -f "$PIDFILE"
    fi
}

# Function: check status
status() {
    if [ -f "$PIDFILE" ] && kill -0 $(cat "$PIDFILE") 2>/dev/null; then
        echo "$DAEMON_NAME is running (PID $(cat $PIDFILE))"
    else
        echo "$DAEMON_NAME is not running"
    fi
}

case "$1" in
    start)   start   ;;
    stop)    stop    ;;
    restart) stop; sleep 1; start ;;
    status)  status  ;;
    *)       echo "Usage: $0 {start|stop|restart|status}" ;;
esac
```

### Example 2: C Daemon with Signal Handling

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <signal.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <syslog.h>

static volatile int running = 1;
static volatile int reload_requested = 0;

void handle_sigterm(int sig) {
    running = 0;
}

void handle_sighup(int sig) {
    reload_requested = 1;
}

void daemonize(void) {
    pid_t pid;

    pid = fork();
    if (pid > 0) exit(0);
    if (pid < 0) exit(1);

    setsid();

    pid = fork();
    if (pid > 0) exit(0);
    if (pid < 0) exit(1);

    umask(0022);
    chdir("/");

    close(STDIN_FILENO);
    close(STDOUT_FILENO);
    close(STDERR_FILENO);

    open("/dev/null", O_RDONLY);
    open("/dev/null", O_WRONLY);
    open("/dev/null", O_WRONLY);
}

void reload_config(void) {
    syslog(LOG_INFO, "Reloading configuration...");
    // Reload config here
    reload_requested = 0;
}

int main(void) {
    // Open syslog
    openlog("mydaemon", LOG_PID, LOG_DAEMON);

    // Daemonize
    daemonize();

    // Set up signal handlers
    struct sigaction sa;
    sa.sa_handler = handle_sigterm;
    sigemptyset(&sa.sa_mask);
    sigaction(SIGTERM, &sa, NULL);

    sa.sa_handler = handle_sighup;
    sigaction(SIGHUP, &sa, NULL);

    syslog(LOG_NOTICE, "Daemon started (PID %d)", getpid());

    // Main loop
    while (running) {
        if (reload_requested) {
            reload_config();
        }

        // Do daemon work here
        sleep(1);
    }

    syslog(LOG_NOTICE, "Daemon shutting down");
    closelog();

    return 0;
}
```

### Example 3: Socket-Activated Daemon (systemd)

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Socket-Activated Application
After=network.target

[Service]
Type=simple
ExecStart=/opt/myapp/bin/myapp
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```ini
# /etc/systemd/system/myapp.socket
[Unit]
Description=My Application Socket

[Socket]
ListenStream=8080
Accept=no

[Install]
WantedBy=sockets.target
```

```bash
# Enable and start socket
systemctl enable --now myapp.socket

# Service starts automatically when connection arrives
curl http://localhost:8080
```

---

## Daemon Signals

Daemons respond to specific signals:

```
┌──────────────┬─────────────────────────────────────────────────┐
│  Signal      │  Action                                         │
├──────────────┼─────────────────────────────────────────────────┤
│  SIGHUP      │  Reload configuration (most daemons)            │
│  SIGTERM     │  Graceful shutdown (stop accepting work,        │
│              │  finish current work, exit)                      │
│  SIGKILL     │  Force kill (last resort, no cleanup)           │
│  SIGUSR1     │  Custom action (reopen logs, rotate)            │
│  SIGUSR2     │  Custom action (graceful restart in some)       │
│  SIGINT      │  Interrupt (usually same as SIGTERM)            │
│  SIGPIPE     │  Ignore (don't crash on broken pipe)            │
│  SIGCHLD     │  Ignore (reap children automatically)          │
└──────────────┴─────────────────────────────────────────────────┘
```

```bash
# Reload nginx configuration
kill -HUP $(cat /var/run/nginx.pid)

# Reload sshd configuration
kill -HUP $(cat /var/run/sshd.pid)

# Rotate logs (custom action)
kill -USR1 $(cat /var/run/mydaemon.pid)

# Graceful shutdown
kill -TERM $(cat /var/run/mydaemon.pid)
```

---

## Troubleshooting

### Daemon Won't Start

```bash
# Check systemd status
systemctl status mydaemon
# Look for error messages in Active line

# Check logs
journalctl -u mydaemon -n 50 --no-pager

# Check configuration
nginx -t              # Test nginx config
apachectl configtest  # Test apache config
named-checkconf       # Test named config

# Check permissions
ls -la /var/run/mydaemon.pid
ls -la /var/log/mydaemon/

# Check if port is in use
ss -tlnp | grep :80
```

### Daemon Crashes Immediately

```bash
# Check for missing dependencies
ldd /usr/sbin/mydaemon

# Check shared libraries
ldconfig -p | grep mydaemon

# Run in foreground to see errors
/usr/sbin/mydaemon --foreground --debug

# Check SELinux/AppArmor
ausearch -m avc --today
aa-status
```

### Daemon Uses Too Much Memory

```bash
# Find memory-hungry daemons
ps aux --sort=-%mem | head -10

# Check memory limits
systemctl show mydaemon | grep Memory

# Set memory limit in systemd
# [Service]
# MemoryMax=512M

# Check for memory leaks
valgrind --leak-check=full /usr/sbin/mydaemon
```

### Zombie Processes from Daemon

```bash
# Find zombies
ps aux | awk '$8 == "Z"'

# Check daemon's child handling
# Daemon must call wait()/waitpid() or use SA_NOCLDWAIT

# Fix: add signal handler
# sigaction(SIGCHLD, &(struct sigaction){.sa_flags = SA_NOCLDWAIT}, NULL);
```

---

## Common Mistakes

1. **Not daemonizing properly** — process stays attached to terminal, dies on logout
2. **Not handling signals** — daemon can't be stopped gracefully
3. **Running as root unnecessarily** — use dedicated user for each daemon
4. **Not logging errors** — daemon failures are silent and hard to debug
5. **Not using PID files** — can't manage daemon (stop, restart) reliably
6. **Ignoring SIGHUP** — can't reload configuration without restart
7. **Not closing file descriptors** — file descriptor leaks from parent
8. **No restart policy** — daemon stays down after crash

---

## Key Takeaways

```
Daemon Summary:

  What is a daemon:
    • Background process without controlling terminal
    • Parent = PID 1 (init/systemd)
    • Provides system-wide service

  How to daemonize:
    1. fork() + exit() → detach from parent
    2. setsid() → new session, lose terminal
    3. fork() again → prevent reacquiring terminal
    4. chdir("/") → don't hold mount busy
    5. Close stdin/stdout/stderr → redirect to /dev/null

  Management:
    systemctl start|stop|restart|reload|status <daemon>
    journalctl -u <daemon>    — view logs
    systemctl enable --now <daemon>  — enable + start at boot

  Signals:
    SIGHUP  → reload config
    SIGTERM → graceful shutdown
    SIGKILL → force kill (last resort)
    SIGUSR1 → custom action (reopen logs)

  Key files:
    /etc/systemd/system/       — custom systemd units
    /usr/lib/systemd/system/   — package-provided units
    /etc/init.d/               — SysVinit scripts
    /var/log/                  — log files
    /var/run/                  — PID files
```

---

## See Also

- [Signals](07-signals.md) — daemon signal handling
- [Process States](05-process-states.md) — daemon process states
- [Process Creation](03-process-creation.md) — fork/exec in daemonization
- [fork() and exec()](04-fork-and-exec.md) — double-fork pattern
- [PIDs and PPIDs](02-pids-and-ppids.md) — PID 1, orphan processes
- [Process Workflow](09-process-workflow.md) — daemon lifecycle in context
- [Process Scheduling](06-process-scheduling.md) — daemon priority management
