# The /etc Directory — System Configuration

## Overview

`/etc` contains system-wide configuration files and scripts. Historically stood for "Editable Text Configuration" (not "et cetera"). Nearly every program that needs a system-wide setting stores its configuration here.

```
/etc/
├── passwd              ← User account information
├── shadow              ← Encrypted passwords
├── group               ← Group definitions
├── fstab               ← Filesystem mount table
├── hostname            ← System hostname
├── hosts               ← Static hostname-to-IP mappings
├── resolv.conf         ← DNS resolver configuration
├── network/            ← Network configuration
├── ssh/                ← SSH server configuration
├── systemd/            ← Systemd configuration tree
├── apt/ or yum.repos.d ← Package manager config
├── crontab             ← System-wide cron schedule
├── sudoers             ← Sudo privileges
├── profile             ← Shell login configuration
├── sysctl.conf         ← Kernel parameters
├── security/           ← PAM and login security
└── default/            ← Default values for various programs
```

## Why This Matters

- **Centralized config**: All system-wide configuration lives in one predictable place.
- **No registries**: Unlike Windows, Linux uses plain-text config files in `/etc` instead of a registry database.
- **Backup-friendly**: Configuration is simple to back up and diff for changes.
- **Distros differ**: While the structure is standardized, file names and paths can vary slightly between distributions.

## Important Files in Detail

### User and Authentication

#### `/etc/passwd`

Contains one line per user account. World-readable (passwords are in `/etc/shadow`).

```bash
# Format: username:password:UID:GID:GECOS:home:shell
$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash
bob:x:1001:1001:Bob Jones:/home/bob:/bin/zsh
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
```

| Field | Description |
|-------|-------------|
| 1 | Login name |
| 2 | Password placeholder (`x` = shadow) |
| 3 | User ID (UID) |
| 4 | Group ID (GID) |
| 5 | GECOS (full name, contact info) |
| 6 | Home directory |
| 7 | Login shell |

#### `/etc/shadow`

Contains hashed passwords. Only readable by root.

```bash
# Format: username:password_hash:lastchange:min:max:warn:inactive:reserve
$ sudo cat /root/etc/shadow
root:$6$xKz...:19000:0:99999:7:::
alice:$6$abc...:19000:0:90:7:::
```

#### `/etc/group`

Defines groups.

```bash
# Format: groupname:password:GID:members
$ cat /etc/group
root:x:0:
alice:x:1000:
developers:x:1002:alice,bob
```

### System Identification

#### `/etc/hostname`

```bash
$ cat /etc/hostname
webserver-01.example.com
```

#### `/etc/hosts`

Static hostname resolution (checked before DNS).

```bash
$ cat /etc/hosts
127.0.0.1       localhost
::1             localhost
192.168.1.10    dbserver.local
192.168.1.20    appserver.local
```

#### `/etc/os-release`

Distribution identification.

```bash
$ cat /etc/os-release
NAME="Ubuntu"
VERSION="22.04.3 LTS (Jammy Jellyfish)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 22.04.3 LTS"
VERSION_ID="22.04"
```

### Filesystem and Mounts

#### `/etc/fstab`

Defines filesystems to mount at boot.

```bash
# <device>              <mount>    <type>  <options>                  <dump> <fsck>
UUID=1234-5678          /          ext4    errors=remount-ro          0      1
UUID=abcd-ef01          /boot      ext4    defaults                   0      2
UUID=9876-5432          none       swap    sw                         0      0
tmpfs                   /tmp       tmpfs   defaults,noexec,nosuid     0      0
/dev/sdb1               /data      xfs     defaults                   0      0
//nas/share             /mnt/nas   cifs    credentials=/etc/samba,uid=1000 0 0
```

### Networking

#### `/etc/resolv.conf`

DNS configuration.

```bash
$ cat /etc/resolv.conf
nameserver 8.8.8.8
nameserver 1.1.1.1
search example.com
domain example.com
options timeout:2 attempts:3
```

#### `/etc/network/interfaces` (Debian/Ubuntu)

```bash
auto eth0
iface eth0 inet static
    address 192.168.1.100
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 1.1.1.1
```

### SSH Configuration

#### `/etc/ssh/sshd_config`

```bash
Port 22
PermitRootLogin no
PasswordAuthentication yes
PubkeyAuthentication yes
AllowUsers alice bob
MaxAuthTries 3
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```

### Sudo Configuration

#### `/etc/sudoers`

Managed with `visudo` (syntax-checked editor).

```bash
# User privilege specification
root    ALL=(ALL:ALL) ALL
alice   ALL=(ALL) NOPASSWD: ALL

# Group privilege specification
%admin  ALL=(ALL) ALL
%sudo   ALL=(ALL:ALL) ALL

# Specific command restrictions
bob     ALL=(root) /usr/bin/systemctl restart apache2
```

### Kernel Parameters

#### `/etc/sysctl.conf`

```bash
# Network tuning
net.ipv4.ip_forward = 1
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535

# Memory
vm.swappiness = 10
vm.overcommit_memory = 1

# Security
kernel.randomize_va_space = 2
net.ipv4.conf.all.rp_filter = 1
```

Apply changes immediately:

```bash
# Apply all settings
sudo sysctl -p

# Apply a specific setting
sudo sysctl -w net.ipv4.ip_forward=1
```

## Practical Examples

### Finding Configuration Files

```bash
# Find all .conf files under /etc
find /etc -name "*.conf" -type f

# Find files modified in the last 7 days
find /etc -type f -mtime -7

# Find files larger than 1MB
find /etc -type f -size +1M
```

### Backing Up Configuration

```bash
# Backup all of /etc (timestamped archive)
sudo tar czf /backup/etc-backup-$(date +%F).tar.gz /etc

# Compare current config against backup
diff <(tar xzf /backup/etc-backup-2024-01-01.tar.gz -O /etc/ssh/sshd_config) \
     /etc/ssh/sshd_config
```

### Checking Configuration Syntax

```bash
# Syntax check sudoers
sudo visudo -c

# Test SSH configuration
sudo sshd -t

# Check fstab for errors
sudo findmnt --verify

# Validate nginx config
nginx -t

# Validate Apache config
apache2ctl configtest
```

### Finding Which Package Owns a Config File

```bash
# Debian/Ubuntu
dpkg -S /etc/ssh/sshd_config
apt-file search /etc/sysctl.conf

# RHEL/CentOS
rpm -qf /etc/ssh/sshd_config
```

## /etc Subdirectories Overview

```
/etc/
├── apache2/ or httpd/     ← Web server configuration
├── apt/                    ← APT package manager
├── cron.d/                 ← System cron jobs
├── cron.daily/             ← Scripts run daily by cron
├── cron.hourly/            ← Scripts run hourly by cron
├── cron.weekly/            ← Scripts run weekly by cron
├── cron.monthly/           ← Scripts run monthly by cron
├── cups/                   ← Printer configuration
├── dbus/                   ← D-Bus configuration
├── default/                ← Default values for programs
├── docker/                 ← Docker daemon config
├── firewalld/ or ufw/      ← Firewall rules
├── ModemManager/           ← Modem configuration
├── network/                ← Network scripts
├── nginx/                  ← Nginx web server
├── pam.d/                  ← PAM authentication modules
├── profile.d/              ← Shell profile scripts
├── security/               ← Security limits, access.conf
├── skel/                   ← Template for new home dirs
├── ssh/                    ← SSH keys and config
├── ssl/                    ← SSL certificates
├── systemd/                ← Systemd unit files
│   ├── system/
│   └── user/
├── vim/                    ← Vim configuration
└── yum.repos.d/            ← YUM/DNF repositories (RHEL)
```

## See Also

- `man passwd`, `man shadow`, `man group` — User database files
- `man fstab` — Filesystem table
- `man sysctl.conf` — Kernel parameters
- `man sudoers` — Sudo privileges
- Chapter 03: [Users and Groups](../03-users-and-groups/)
- Chapter 09: [System Services](../09-system-services/)
