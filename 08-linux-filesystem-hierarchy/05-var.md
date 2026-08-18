# The /var Directory — Variable Data

## Overview

`/var` stores variable data — files that change frequently during normal system operation. This includes logs, caches, spool files, temporary runtime data, and application state. Separating `/var` from `/` prevents log spam or cache growth from filling the root filesystem.

```
/var/
├── log/        System and application log files
├── cache/      Package manager and app caches
├── lib/        Persistent application state
├── tmp/        Temporary files preserved across reboots
├── spool/      Mail and cron spools
├── run/        Runtime data (symlink to /run)
├── lock/       Lock files
├── backup/     System backup files
├── mail/       User mailbox files
└── www/        Web server document root
```

## Why This Matters

- **Prevents root fill-up**: Log files and caches can grow unbounded. A separate `/var` partition keeps `/` safe.
- **Separation of state**: Immutable OS files in `/usr` vs. mutable runtime data in `/var`.
- **Cleanup**: Understanding `/var` helps you know what can be safely deleted.
- **Security**: Some `/var` subdirectories (like `/var/log`) contain sensitive audit information.

## Key Subdirectories

### /var/log — Log Files

The most commonly examined subdirectory. Contains system and application logs.

```
/var/log/
├── syslog or messages    General system log
├── auth.log              Authentication events (Debian/Ubuntu)
├── secure                Authentication events (RHEL/CentOS)
├── kern.log              Kernel messages
├── dmesg                 Boot messages
├── dpkg.log              Package installation log
├── apt/                  APT package manager logs
├── nginx/                Nginx web server logs
├── apache2/ or httpd/    Apache web server logs
├── mysql/                MySQL/MariaDB logs
├── cron.log              Cron job execution log
├── mail.log              Mail server log
├── fail2ban.log          Fail2ban intrusion prevention
├── journal/              systemd journal (if persistent)
└── rotated/              Archived old logs (logrotate)
```

#### Viewing Logs

```bash
# Real-time log monitoring
tail -f /var/log/syslog

# View recent entries
tail -50 /var/log/auth.log

# Search logs for errors
grep -i "error\|fail" /var/log/syslog

# View kernel messages
dmesg | tail -20

# Using journalctl (systemd)
journalctl -f
journalctl -u nginx
journalctl --since "1 hour ago"
journalctl -p err
```

### /var/cache — Cached Data

Application and package manager caches. Safe to clear but may slow subsequent operations.

```bash
# Clear APT cache
sudo apt clean
sudo apt autoclean

# Clear YUM/DNF cache
sudo dnf clean all

# Check cache size
du -sh /var/cache/
du -sh /var/cache/apt/archives/
```

### /var/lib — Persistent Application State

Data that applications need to persist between restarts (databases, state files).

```
/var/lib/
├── mysql/          MySQL/MariaDB data files
├── postgresql/     PostgreSQL data files
├── docker/         Docker image and container data
├── containers/     Podman container storage
├── dpkg/           DPKG package database
├── apt/            APT state information
├── nginx/          Nginx runtime state
├── systemd/        systemd persistent state
├── fwupd/          Firmware update data
└──AccountsService/ User account metadata
```

### /var/tmp — Temporary Files (Persistent)

Unlike `/tmp`, files in `/var/tmp` survive reboots. Used for large temporary files.

```bash
# Clean old files (typically older than 10-30 days)
sudo find /var/tmp -type f -atime +10 -delete
```

### /var/spool — Spool Directories

Queued data waiting to be processed (mail, cron jobs, print jobs).

```
/var/spool/
├── cron/           Cron job spool (crontabs)
│   └── cron.<user> Individual user crontabs
├── mail/           Local mailboxes
├── postfix/        Postfix mail queue
├── cups/           Print job spool
├── at/             at job queue
└── anacron/        Anacron timestamps
```

```bash
# View cron spool
ls /var/spool/cron/
cat /var/spool/cron/crontabs/root

# Check mail queue
mailq
postqueue -p
```

### /var/run — Runtime Data (Legacy)

On modern systems, this is a symlink to `/run`. Contains PID files and sockets that exist only while services are running.

```bash
# Check if it is a symlink
ls -la /var/run
# lrwxrwxrwx 1 root root 4 ... /var/run -> /run
```

## Log Rotation

Log rotation prevents logs from growing indefinitely. Managed by `logrotate`.

### Logrotate Configuration

```bash
# /etc/logrotate.conf (global settings)
weekly
rotate 4
create
dateext
compress
delaycompress
missingok
notifempty
include /etc/logrotate.d
```

### Per-Service Logrotate Config

```bash
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 $(cat /var/run/nginx.pid)
    endscript
}

# /etc/logrotate.d/syslog
/var/log/syslog
/var/log/mail.info
/var/log/mail.warn
/var/log/mail.err
/var/log/mail.log
/var/log/daemon.log
/var/log/kern.log
/var/log/auth.log
/var/log/user.log
/var/log/lpr.log
/var/log/cron.log
/var/log/debug
/var/log/messages
{
    rotate 4
    weekly
    missingok
    notifempty
    compress
    delaycompress
    sharedscripts
    postrotate
        /usr/lib/rsyslog/rsyslog-rotate
    endscript
}
```

### Managing Logrotate

```bash
# Test logrotate (dry run)
sudo logrotate -d /etc/logrotate.conf

# Force rotation now
sudo logrotate -f /etc/logrotate.conf

# Check logrotate status
cat /var/lib/logrotate/status
```

## Practical Examples

### Finding What Is Using Disk Space

```bash
# Largest directories under /var
sudo du -h --max-depth=1 /var/ | sort -rh

# Largest log files
sudo find /var/log -type f -exec du -h {} + | sort -rh | head -20

# Check total /var usage
df -h /var
```

### Cleaning Up /var

```bash
# Remove old logs (older than 30 days)
sudo find /var/log -name "*.gz" -mtime +30 -delete
sudo find /var/log -name "*.old" -mtime +30 -delete

# Truncate a large log file (keeps file handle valid)
sudo truncate -s 0 /var/log/large-logfile.log

# Remove old kernel packages (Ubuntu/Debian)
sudo apt autoremove --purge

# Clean journal logs
sudo journalctl --vacuum-time=7d
sudo journalctl --vacuum-size=500M
```

### Monitoring Log Files

```bash
# Follow multiple logs simultaneously
tail -f /var/log/syslog /var/log/auth.log

# Watch for specific patterns
tail -f /var/log/auth.log | grep --line-buffered "Failed password"

# Using multitail if installed
multitail /var/log/syslog /var/log/auth.log /var/log/kern.log
```

## See Also

- `man logrotate` — Log rotation configuration
- `man journalctl` — Systemd journal viewer
- `man rsyslogd` — System logging daemon
- Chapter 09: [System Services](../09-system-services/)
- Chapter 10: [Monitoring and Troubleshooting](../10-monitoring/)
