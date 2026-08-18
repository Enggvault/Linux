# Other Important Directories

## Overview

Beyond the core directories covered in previous chapters, Linux has several other important directories. Each serves a specific purpose in the filesystem hierarchy.

```
Additional Directories:
├── /tmp          Temporary files (cleaned on reboot)
├── /opt          Optional/third-party software
├── /mnt          Manual mount points
├── /media        Auto-mounted removable media
├── /srv          Service data (web, FTP, etc.)
├── /sbin         System administration binaries
├── /bin          Essential user binaries
├── /lib          Essential shared libraries
├── /lib64        64-bit shared libraries
├── /lost+found   Recovered filesystem fragments
├── /snap         Snap package mounts
└── /root         Root user home directory
```

---

## /tmp — Temporary Files

A world-writable directory for temporary files. Cleaned on reboot (or by `tmpwatch`/`systemd-tmpfiles`).

```
/tmp/
├── .X11-unix/         X11 sockets
├── .ICE-unix/          ICE sockets
├── ssh-XXXXXXX/       SSH agent sockets
├── vim.*              Vim temporary files
└── <user>-<pid>/      Application temp files
```

### Why It Matters

- Programs use `/tmp` for scratch files, caches, and inter-process communication.
- Security risk: world-writable, so applications must use unique filenames.
- Often mounted as `tmpfs` (RAM-backed) for speed and automatic cleanup.

### Security Considerations

```bash
# Check /tmp mount options
mount | grep /tmp

# Recommended mount options in /etc/fstab
# tmpfs /tmp tmpfs defaults,noexec,nosuid,nodev,size=2G 0 0

# Find world-writable files in /tmp
find /tmp -type f -perm -o+w

# Find SUID/SGID files (should not exist in /tmp)
find /tmp -type f \( -perm -4000 -o -perm -2000 \)
```

### Managing /tmp

```bash
# Check size
du -sh /tmp

# Clean old files (older than 10 days)
sudo find /tmp -type f -atime +10 -delete

# Clean all user temp files
sudo tmpwatch 10d /tmp
# or
sudo systemd-tmpfiles --clean
```

---

## /opt — Optional Software

Reserved for third-party software packages that do not follow the FHS directory layout. Each application gets its own subdirectory.

```
/opt/
├── google/
│   └── chrome/
│       ├── chrome
│       ├── chrome-wrapper
│       └── ...
├── spotify/
│   └── client/
│       └── ...
├── docker/
│   └── docker/
│       └── ...
└── myapp/
    ├── bin/
    ├── lib/
    ├── etc/
    └── share/
```

### Installing Software to /opt

```bash
# Manually installed software typically goes here
# Example: Installing a custom application
sudo mkdir -p /opt/myapp
sudo tar xzf myapp-1.0.tar.gz -C /opt/myapp

# Add to PATH
export PATH="/opt/myapp/bin:$PATH"

# Or create a symlink
sudo ln -s /opt/myapp/bin/myapp /usr/local/bin/myapp

# Snap packages are mounted under /opt (via /snap)
```

### /opt vs /usr/local

```
Comparison:
┌────────────────┬───────────────────────────┬───────────────────────┐
│  Aspect        │  /opt                     │  /usr/local           │
├────────────────┼───────────────────────────┼───────────────────────┤
│  Purpose       │  Third-party packages     │  Locally compiled     │
│  Layout        │  Self-contained subtrees  │  FHS-compliant        │
│  Example       │  /opt/google/chrome/      │  /usr/local/bin/      │
│  Managed by    │  Package/manual install   │  make install         │
│  Distribution  │  Follows upstream layout  │  Follows FHS          │
└────────────────┴───────────────────────────┴───────────────────────┘
```

---

## /mnt — Manual Mount Points

A temporary mount point for filesystems mounted by the administrator. Unlike `/media`, nothing is auto-mounted here.

```bash
# Mount a network share
sudo mkdir -p /mnt/nas
sudo mount -t nfs 192.168.1.10:/share /mnt/nas

# Mount a Windows share
sudo mount -t cifs //server/share /mnt/windows -o username=user

# Mount a disk image
sudo mkdir -p /mnt/image
sudo mount -o loop disk.iso /mnt/image

# Unmount when done
sudo umount /mnt/nas
```

### Common Uses

```bash
# Temporary filesystem mounts
sudo mount /dev/sdb1 /mnt/data

# Mount LUKS encrypted volume
sudo cryptsetup open /dev/sdb2 encrypted_vol
sudo mount /dev/mapper/encrypted_vol /mnt/secure

# Mount from live USB for recovery
sudo mount /dev/sda2 /mnt
sudo mount /dev/sda1 /mnt/boot
```

---

## /media — Auto-Mounted Removable Media

Used by desktop environments to automatically mount removable media (USB drives, CDs, smartphones).

```
/media/
├── alice/           Auto-mounted for user alice
│   ├── USBDRIVE/
│   ├── CDROM/
│   └── ANDROID/
└── bob/
    └── USBDRIVE/
```

```bash
# Check auto-mounted devices
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT

# Manually mount removable media
sudo mkdir -p /media/usb
sudo mount /dev/sdb1 /media/usb

# Safely eject
sudo umount /media/usb
sudo eject /dev/sdb
```

---

## /srv — Service Data

Contains data served by services running on the system (web server content, FTP files, etc.).

```
/srv/
├── www/            Web server document root
│   ├── html/
│   └── cgi-bin/
├── ftp/            FTP server files
└── ssh/            SSH server host keys
```

```bash
# Apache example
DocumentRoot /srv/www/html

# Nginx example
root /srv/www/html;

# Create service directories
sudo mkdir -p /srv/www/html
sudo chown -R www-data:www-data /srv/www/html
```

---

## /sbin — System Administration Binaries

Contains essential binaries for system administration. Normally only used by root or with `sudo`.

```
Common /sbin commands:
┌──────────────────┬──────────────────────────────────────┐
│  Command         │  Purpose                             │
├──────────────────┼──────────────────────────────────────┤
│  fdisk           │  Disk partitioning                   │
│  fsck            │  Filesystem check                    │
│  mkfs            │  Create filesystem                   │
│  mount           │  Mount filesystems                   │
│  umount          │  Unmount filesystems                 │
│  iptables        │  Firewall rules                      │
│  systemctl       │  Systemd service control             │
│  useradd         │  Create user accounts                │
│  userdel         │  Delete user accounts                │
│  chroot          │  Change root directory               │
│  reboot          │  Reboot the system                   │
│  shutdown        │  Shut down the system                │
│  init            │  System V init                       │
│  modprobe        │  Load/unload kernel modules          │
│  sysctl          │  Kernel parameter management         │
└──────────────────┴──────────────────────────────────────┘
```

```bash
# List all sbin commands
ls /sbin/ | wc -l

# Check if a command is in sbin
which iptables
# /sbin/iptables

# Run sbin command without full path
sudo iptables -L
```

---

## /bin — Essential User Binaries

Contains essential command-line utilities available to all users. Many are now symlinked to `/usr/bin` (UsrMerge).

```
Common /bin commands:
┌──────────────────┬──────────────────────────────────────┐
│  Command         │  Purpose                             │
├──────────────────┼──────────────────────────────────────┤
│  ls              │  List files                          │
│  cp              │  Copy files                          │
│  mv              │  Move files                          │
│  rm              │  Remove files                        │
│  cat             │  Concatenate files                   │
│  grep            │  Search text                         │
│  find            │  Find files                          │
│  mkdir           │  Create directories                  │
│  rm              │  Remove files                        │
│  sh / bash       │  Shell                               │
│  ln              │  Create links                        │
│  df              │  Disk space                          │
│  du              │  Directory usage                     │
│  ps              │  Process status                      │
│  kill            │  Send signals                        │
│  tar             │  Archive tool                        │
│  gzip / gunzip   │  Compression                         │
└──────────────────┴──────────────────────────────────────┘
```

```bash
# Check if /bin is a symlink
ls -la /bin
# On UsrMerge systems: /bin -> usr/bin

# Find commands in /bin
ls /bin/ | grep "^t"
```

---

## /lib and /lib64 — Essential Libraries

Contains shared libraries essential for the binaries in `/bin` and `/sbin`.

```bash
# List libraries
ls /lib/

# 64-bit libraries
ls /lib64/

# Check library dependencies
ldd /bin/bash

# Library search path
echo $LD_LIBRARY_PATH

# Update library cache
sudo ldconfig
```

```
Library Directories:
┌──────────────────┬──────────────────────────────────────┐
│  Directory       │  Purpose                             │
├──────────────────┼──────────────────────────────────────┤
│  /lib            │  Essential 32-bit and 64-bit libs    │
│  /lib64          │  64-bit libs only (x86_64)           │
│  /usr/lib        │  Non-essential shared libs           │
│  /usr/lib64      │  64-bit non-essential libs           │
│  /usr/local/lib  │  Locally compiled libraries          │
└──────────────────┴──────────────────────────────────────┘
```

---

## /lost+found — Recovered Fragments

Created by `fsck` (filesystem check) when it recovers orphaned file fragments. Each filesystem has its own `/lost+found`.

```bash
# Check for lost files
ls -la /lost+found/

# After a filesystem check, recovered files appear here
# Files are named by inode number
# Example: #12345, #67890

# To recover a file, identify it by content
file /lost+found/#12345
strings /lost+found/#12345 | head
cp /lost+found/#12345 /tmp/recovered_file.txt

# This directory only exists on filesystems checked by fsck
ls -la /lost+found/  # May be empty
```

---

## /snap — Snap Package Mounts

Snap packages are mounted here by the snapd daemon. Each snap is a self-contained, isolated package.

```
/snap/
├── core22/
│   └── 1033/          ← Snap revision
│       └── snap/
│           └── core/
├── firefox/
│   └── 1234/
│       └── snap/
│           └── firefox/
├── code/
│   └── 5678/
│       └── snap/
│           └── code/
└── current -> /snap/code/5678  ← Symlink to active revision
```

```bash
# List installed snaps
snap list

# Find snap mount points
mount | grep snap

# Snap binary locations
ls /snap/bin/
# code  firefox  ...

# Snap data directories
ls /var/snap/
```

---

## /root — Root User Home

The home directory for the root user. Separate from `/` itself.

```bash
# Root's home directory
ls -la /root/
# .bashrc
# .profile
# .ssh/
# .vimrc

# Check root's home
echo $HOME
# /root

# Access as root
sudo ls /root/
sudo su -
cd ~
```

---

## Directory Quick Reference Table

```
Complete / Directory Summary:
┌──────────────┬──────────────────────┬──────────┬──────────────┐
│  Directory   │  Purpose             │ Writable │  Cleaned     │
├──────────────┼──────────────────────┼──────────┼──────────────┤
│  /bin        │  Essential binaries  │  No      │  No          │
│  /boot       │  Boot files          │  Yes     │  No          │
│  /dev        │  Device files        │  N/A     │  No          │
│  /etc        │  Configuration       │  Yes     │  No          │
│  /home       │  User home dirs      │  Yes     │  No          │
│  /lib        │  Essential libs      │  No      │  No          │
│  /media      │  Auto-mount points   │  Yes     │  No          │
│  /mnt        │  Manual mount points │  Yes     │  No          │
│  /opt        │  Third-party pkgs    │  Yes     │  No          │
│  /proc       │  Process/kernel info │  N/A     │  N/A         │
│  /root       │  Root home           │  Yes     │  No          │
│  /run        │  Runtime data        │  Yes     │  Yes (reboot)│
│  /sbin       │  System admin bins   │  No      │  No          │
│  /srv        │  Service data        │  Yes     │  No          │
│  /sys        │  Kernel/device info  │  N/A     │  N/A         │
│  /tmp        │  Temporary files     │  Yes     │  Yes (reboot)│
│  /usr        │  User programs       │  Mostly  │  No          │
│  /var        │  Variable data       │  Yes     │  Partially   │
│  /lost+found │  Recovered files     │  Yes     │  No          │
│  /snap       │  Snap packages       │  N/A     │  N/A         │
└──────────────┴──────────────────────┴──────────┴──────────────┘
```

## See Also

- `man hier` — Filesystem hierarchy description
- Chapter 01: [The / Directory](./01-root.md)
- Chapter 05: [Storage and Filesystems](../05-storage-and-filesystems/)
- Chapter 09: [System Services](../09-system-services/)
