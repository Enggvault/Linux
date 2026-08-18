# The / (Root) Directory

## Overview

The `/` directory is the top of the Linux filesystem hierarchy. Every file and directory on a Linux system is reachable from `/`. It is the starting point from which all other directories branch out, forming an inverted tree structure.

```
/
├── bin/       → Essential user binaries
├── boot/      → Boot loader files
├── dev/       → Device files
├── etc/       → System configuration
├── home/      → User home directories
├── lib/       → Shared libraries
├── media/     → Mount points for removable media
├── mnt/       → Temporary mount points
├── opt/       → Optional application packages
├── proc/      → Process and kernel information (virtual)
├── root/      → Root user's home directory
├── run/       → Runtime data
├── sbin/      → System binaries
├── srv/       → Data for services
├── sys/       → Kernel/device info (virtual)
├── tmp/       → Temporary files
├── usr/       → Secondary hierarchy (user programs)
└── var/       → Variable data (logs, caches, etc.)
```

## Why This Matters

- **Single root**: Every path in Linux is absolute from `/`. There are no drive letters like `C:\` in Windows.
- **Mount points**: Physical partitions, network shares, and virtual filesystems are all mounted into directories under `/`.
- **FHS compliance**: The Filesystem Hierarchy Standard (FHS) defines what belongs under `/`, ensuring consistency across distributions.
- **Root filesystem**: The filesystem that contains `/` must be mounted at boot. All other filesystems can be mounted later.

## The Root Filesystem

The **root filesystem** (`/`) is the first filesystem mounted at boot. It must contain everything needed to bring the system to a usable state before other filesystems are mounted.

```
Root Filesystem Requirements:
┌─────────────────────────────────────────────────┐
│  Must contain:                                  │
│    - Kernel (in /boot)                          │
│    - Essential binaries (/bin, /sbin)           │
│    - Essential libraries (/lib)                 │
│    - Device nodes (/dev)                        │
│    - Configuration (/etc)                       │
│    - Mount points (/mnt, /media)                │
│    - Temporary space (/tmp)                     │
│                                                 │
│  Should NOT depend on:                          │
│    - Network filesystems (NFS, CIFS)            │
│    - Removable media                            │
│    - User-mounted filesystems                   │
└─────────────────────────────────────────────────┘
```

### Separate Partition Strategy

Many systems place `/` on its own partition and assign other directories to separate partitions:

```
Partition Layout Example:
┌──────────────┬──────────┬────────┬──────────────────┐
│  Directory   │  Size    │  Type  │  Notes           │
├──────────────┼──────────┼────────┼──────────────────┤
│  /           │  20 GB   │  ext4  │  Root filesystem │
│  /home       │  100 GB  │  ext4  │  User data       │
│  /var        │  50 GB   │  ext4  │  Logs, caches    │
│  /tmp        │  10 GB   │  tmpfs │  RAM-backed      │
│  /boot       │  1 GB    │  ext4  │  Kernel images   │
│  swap        │  8 GB    │  swap  │  Swap space      │
└──────────────┴──────────┴────────┴──────────────────┘
```

Benefits of separate partitions:
- A full `/var` log won't fill the root filesystem
- `/tmp` can be mounted as `noexec,nosuid` for security
- `/home` can be preserved across OS reinstalls
- Different filesystems can be optimized per partition

## FHS Specification

The **Filesystem Hierarchy Standard (FHS)** defines the directory structure and directory contents in Linux distributions. It is maintained by the Linux Foundation.

### FHS Levels

```
FHS Directory Categories:
┌─────────────────┬──────────────────────────────────────┐
│  Category       │  Purpose                             │
├─────────────────┼──────────────────────────────────────┤
│  Required       │  /, /etc, /bin, /sbin, /dev, /lib    │
│  Conditionally  │  /home, /media, /mnt, /opt, /srv     │
│  Optional       │  /tmp, /var, /usr                    │
└─────────────────┴──────────────────────────────────────┘
```

### Required Directories Under `/`

| Directory | Purpose |
|-----------|---------|
| `/bin` | Essential user command binaries |
| `/dev` | Device files |
| `/etc` | System configuration |
| `/lib` | Essential shared libraries and kernel modules |
| `/sbin` | Essential system binaries |
| `/tmp` | Temporary files |

## Practical Examples

### Viewing the Directory Tree

```bash
# List top-level contents with type indicators
ls -F /

# Show directory tree (depth 2)
tree -L 2 /

# Alternative if tree is not installed
find / -maxdepth 2 -type d | sort
```

### Checking What's on the Root Filesystem

```bash
# Disk usage of root filesystem
df -h /

# List all mounted filesystems
mount | grep ' / '
findmnt /

# Show filesystem type
stat -f /
```

### Creating Mount Points

```bash
# Create a mount point for a USB drive
sudo mkdir -p /mnt/usb

# Mount the USB device
sudo mount /dev/sdb1 /mnt/usb

# Unmount when done
sudo umount /mnt/usb
```

### Finding Large Files on Root

```bash
# Find largest directories under /
sudo du -h --max-depth=1 / 2>/dev/null | sort -rh | head -20

# Find files larger than 100MB on root partition
sudo find / -xdev -type f -size +100M -exec ls -lh {} \;
```

## Root Directory Structure Quick Reference

```
Standard Linux Top-Level Directory Tree:

/                          ← Root of everything
├── bin/ → usr/bin         ← User commands (ls, cp, mv)
├── boot/                  ← Kernel, initramfs, GRUB
├── dev/                   ← Device nodes (sda, null, tty)
├── etc/                   ← Configuration files
│   ├── passwd             ← User accounts
│   ├── fstab              ← Filesystem mount table
│   ├── hostname           ← System hostname
│   └── systemd/           ← Systemd configuration
├── home/                  ← Regular user home directories
│   ├── alice/
│   └── bob/
├── lib/ → usr/lib         ← Shared libraries
├── lib64/ → usr/lib64     ← 64-bit libraries (x86_64)
├── media/                 ← Auto-mounted removable media
├── mnt/                   ← Manual mount points
├── opt/                   ← Third-party software
├── proc/                  ← Process info (virtual filesystem)
├── root/                  ← Root user home (/root)
├── run/                   ← Runtime data (PID files, sockets)
├── sbin/ → usr/sbin       ← System admin commands
├── srv/                   ← Service data (web, FTP)
├── sys/                   ← Kernel objects (virtual filesystem)
├── tmp/                   ← Temporary files (world-writable)
├── usr/                   ← User programs and data
│   ├── bin/
│   ├── lib/
│   ├── local/
│   ├── share/
│   └── src/
└── var/                   ← Variable data
    ├── log/
    ├── cache/
    ├── lib/
    └── spool/
```

## Important Notes

1. **Everything is a file**: In Linux, devices, processes, and kernel parameters are all represented as files accessible under `/`.
2. **No drive letters**: Unlike Windows (`C:\`, `D:\`), Linux uses a single unified namespace starting at `/`.
3. **The root user's home is `/root`**: Not to be confused with the `/` directory itself.
4. **Write protection**: The root filesystem is often mounted read-only initially, then remounted read-write after integrity checks.

## See Also

- [FHS Official Specification](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/)
- `man hier` — Describes the filesystem hierarchy
- `man fhs` — Filesystem Hierarchy Standard reference
- Chapter 02: [Files and Directories](../02-files-and-directories/)
- Chapter 05: [Storage and Filesystems](../05-storage-and-filesystems/)
