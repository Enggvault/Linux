# 08 - Mounting Filesystems

## Overview

Mounting attaches a filesystem to the directory tree, making its contents accessible. Linux provides a unified namespace where multiple filesystems — local disks, network shares, temporary RAM disks, and pseudo-filesystems — appear as a single coherent directory tree. Understanding mount concepts, `/etc/fstab`, mount options, and network mounts is essential for system administration.

---

## Why This Matters

Without mounting, filesystems on storage devices are inaccessible. Proper mounting ensures data availability, correct permissions, appropriate performance options, and automatic mounting at boot. Misconfigured mounts lead to boot failures, data loss, or security vulnerabilities.

---

## Core Concepts

### Mount Concept

```
┌─────────────────────────────────────────────────────────────┐
│                    MOUNT CONCEPT                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BEFORE MOUNT:                                              │
│  ┌──────────────────────┐  ┌──────────────────────┐       │
│  │  Directory Tree       │  │  Unmounted Device     │       │
│  │  /                    │  │  /dev/sda2            │       │
│  │  ├── home/            │  │  ┌──────────────┐    │       │
│  │  ├── etc/             │  │  │ ext4         │    │       │
│  │  ├── var/             │  │  │ "User Data"  │    │       │
│  │  └── data/ (empty)    │  │  │              │    │       │
│  └──────────────────────┘  │  └──────────────┘    │       │
│                             └──────────────────────┘       │
│                                                             │
│  AFTER MOUNT: mount /dev/sda2 /data                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Unified Directory Tree                               │  │
│  │  /                                                    │  │
│  │  ├── home/                                            │  │
│  │  ├── etc/                                             │  │
│  │  ├── var/                                             │  │
│  │  └── data/  ←── mount point                           │  │
│  │       ├── documents/  (from /dev/sda2)                │  │
│  │       ├── photos/     (from /dev/sda2)                │  │
│  │       └── projects/   (from /dev/sda2)                │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  The mount point (/data) is a directory in the parent       │
│  filesystem that serves as the attachment point.            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Mount Table Structure

```
┌─────────────────────────────────────────────────────────────┐
│              /etc/fstab ENTRY FORMAT                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  <device>        <mountpoint>  <type>  <options>  <dump> <pass>│
│  ──────────────  ────────────  ──────  ─────────  ───── ─────│
│  /dev/sda1       /             ext4    defaults    0     1   │
│  /dev/sda2       /home         xfs     defaults    0     2   │
│  /dev/sda3       none          swap    sw          0     0   │
│  UUID=xxx-yyy    /boot/efi     vfat    umask=0077  0     1   │
│  /dev/sdb1       /data         ext4    nofail      0     2   │
│  /dev/sdc1       /backup       ext4    ro,noauto   0     0   │
│  //server/share  /mnt/smb      cifs    credentials=/etc/smb,uid=1000  0  0   │
│  nfs:/export     /mnt/nfs      nfs4    defaults    0     0   │
│  tmpfs           /tmp          tmpfs   defaults    0     0   │
│  /home/user/loop /mnt/loop     ext4    loop        0     0   │
│                                                             │
│  Field Descriptions:                                        │
│  ├── device: Block device, UUID, label, or special mount   │
│  ├── mountpoint: Directory where filesystem appears        │
│  ├── type: Filesystem type (ext4, xfs, nfs, cifs, etc.)   │
│  ├── options: Comma-separated mount options                │
│  ├── dump: Whether to backup with dump (0=no, 1=yes)      │
│  └── pass: fsck order (0=skip, 1=root, 2=others)          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Common Mount Options

```
┌─────────────────────────────────────────────────────────────┐
│                MOUNT OPTIONS REFERENCE                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Basic Options:                                             │
│  ├── defaults     = rw,suid,dev,exec,auto,nouser,async    │
│  ├── ro           = Read-only mount                        │
│  ├── rw           = Read-write mount                       │
│  ├── noauto       = Don't mount at boot                    │
│  ├── auto         = Mount at boot (default)                │
│  ├── user         = Allow non-root users to mount          │
│  ├── nouser       = Only root can mount (default)          │
│                                                             │
│  Performance Options:                                       │
│  ├── noatime      = Don't update access times              │
│  ├── relatime     = Update access time (less frequent)     │
│  ├── async        = Asynchronous I/O (default)             │
│  ├── sync         = Synchronous I/O (safe, slow)           │
│  ├── discard      = Enable TRIM for SSDs                   │
│  ├── nodelalloc   = Disable delayed allocation (ext4)      │
│                                                             │
│  Security Options:                                          │
│  ├── nosuid       = Ignore SUID/SGID bits                  │
│  ├── noexec       = Don't allow execution                  │
│  ├── nodev        = Don't interpret device files            │
│  ├── nofail       = Don't wait for device at boot          │
│  ├── x-systemd.automount = Systemd automount               │
│                                                             │
│  Filesystem-Specific:                                       │
│  ├── data=ordered  (ext4: data journaling mode)            │
│  ├── data=journal  (ext4: full journaling)                 │
│  ├── data=writeback(ext4: metadata only journaling)        │
│  ├── barrier=0     (Disable write barriers - DANGEROUS)    │
│  ├── commit=60     (ext4: journal commit interval in sec)  │
│  ├── allocsize=64m (XFS: allocation unit size)             │
│  ├── logbufs=8     (XFS: number of log buffers)            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Mount Types

```
┌─────────────────────────────────────────────────────────────┐
│                    MOUNT TYPES                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Standard Mount:                                            │
│  mount /dev/sda2 /data                                      │
│  └── Attach filesystem at device to mount point            │
│                                                             │
│  Bind Mount:                                                │
│  mount --bind /source /dest                                 │
│  └── Make /source also accessible at /dest                 │
│      (Same filesystem, different paths)                    │
│                                                             │
│  Loop Mount:                                                │
│  mount -o loop /path/to/image.iso /mnt/iso                 │
│  └── Mount a file (ISO, disk image) as block device         │
│                                                             │
│  Remount:                                                   │
│  mount -o remount,rw /                                      │
│  └── Change mount options without unmounting               │
│                                                             │
│  tmpfs Mount:                                               │
│  mount -t tmpfs tmpfs /tmp -o size=2G                      │
│  └── RAM-based filesystem (volatile)                       │
│                                                             │
│  Network Mount:                                             │
│  mount -t nfs server:/export /mnt/nfs                      │
│  mount -t cifs //server/share /mnt/smb                     │
│  └── Mount remote filesystem over network                  │
│                                                             │
│  Overlay Mount:                                             │
│  mount -t overlay overlay /merged                           │
│  └── Union filesystem (lower + upper + work)               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### Mount Process Flow

```
┌─────────────────────────────────────────────────────────────┐
│                 MOUNT PROCESS FLOW                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. User calls: mount /dev/sda2 /data -t ext4              │
│     │                                                       │
│     ▼                                                       │
│  2. System call: sys_mount()                                │
│     │                                                       │
│     ▼                                                       │
│  3. VFS validates parameters:                               │
│     ├── Check permissions (CAP_SYS_ADMIN)                  │
│     ├── Verify mount point exists and is directory          │
│     └── Check filesystem type is registered                 │
│     │                                                       │
│     ▼                                                       │
│  4. Filesystem-specific mount:                              │
│     ├── ext4: ext4_fill_super()                             │
│     │   ├── Read superblock from disk                       │
│     │   ├── Validate filesystem integrity                   │
│     │   ├── Initialize in-memory structures                 │
│     │   └── Return super_block pointer                      │
│     └── Other FS: similar process                           │
│     │                                                       │
│     ▼                                                       │
│  5. VFS creates mount structure:                            │
│     ├── Allocate vfsmount                                    │
│     ├── Link to superblock                                  │
│     ├── Set mount point dentry                              │
│     └── Add to namespace hash table                         │
│     │                                                       │
│     ▼                                                       │
│  6. Make mount visible in namespace:                        │
│     └── /data now shows filesystem contents                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Unmount Process Flow

```
┌─────────────────────────────────────────────────────────────┐
│                UNMOUNT PROCESS FLOW                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. User calls: umount /data                                │
│     │                                                       │
│     ▼                                                       │
│  2. Check for busy mount:                                   │
│     ├── Any process using files in mount?                   │
│     ├── Current working directory in mount?                 │
│     └── Any file descriptors open?                          │
│     │                                                       │
│     ▼ (if not busy)                                         │
│  3. Filesystem-specific unmount:                            │
│     ├── Sync pending writes                                 │
│     ├── Write superblock                                    │
│     ├── Release filesystem resources                        │
│     └── Return success                                      │
│     │                                                       │
│     ▼                                                       │
│  4. VFS cleanup:                                            │
│     ├── Remove mount structure                              │
│     ├── Release mount point dentry                          │
│     └── Update namespace                                    │
│     │                                                       │
│     ▼                                                       │
│  5. Mount point directory becomes empty                     │
│     └── Returns to parent filesystem view                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## How It Works

### /etc/fstab Boot Mounting

```
┌─────────────────────────────────────────────────────────────┐
│              /etc/fstab BOOT MOUNTING                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  During boot, systemd reads /etc/fstab:                     │
│                                                             │
│  /etc/fstab:                                               │
│  UUID=xxx-yyy  /         ext4  defaults   0  1            │
│  UUID=abc-def  /home     xfs   defaults   0  2            │
│  UUID=123-456  /boot/efi vfat  umask=0077 0  1            │
│  /dev/sda3     none      swap  sw         0  0            │
│                                                             │
│  systemd processing:                                        │
│  ├── Generates .mount unit files from fstab                │
│  ├── Creates mount dependencies                            │
│  ├── Mounts filesystems in order                           │
│  │   ├── 1. Root filesystem (pass=1)                      │
│  │   ├── 2. /boot/efi (pass=1)                            │
│  │   ├── 3. Other filesystems (pass=2)                    │
│  │   └── 4. Swap devices                                  │
│  └── Enables automount if configured                       │
│                                                             │
│  Systemd automount (optional):                              │
│  └── Mounts on first access, not at boot                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Important Commands/Tools

### mount Command

```bash
# Mount a filesystem
sudo mount /dev/sda1 /mnt/usb

# Mount with specific options
sudo mount -o rw,noatime /dev/sda1 /mnt/usb

# Mount with specific filesystem type
sudo mount -t ext4 /dev/sda1 /mnt/usb

# Mount all filesystems in /etc/fstab
sudo mount -a

# Mount all filesystems except nofail
sudo mount -a -o nofail

# Show all mounted filesystems
mount
cat /proc/mounts

# Show specific mount info
mount | grep sda1
```

### umount Command

```bash
# Unmount a filesystem
sudo umount /mnt/usb

# Unmount by device
sudo umount /dev/sda1

# Force unmount (dangerous)
sudo umount -f /mnt/usb

# Lazy unmount (when device is busy)
sudo umount -l /mnt/usb

# Detach loop device
sudo umount -d /mnt/iso
```

### findmnt Command

```bash
# Show all mounted filesystems as tree
findmnt

# Show specific mount point
findmnt /home

# Show by device
findmnt /dev/sda1

# Show fstab entries
findmnt --fstab

# Show with mount options
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS

# Verify fstab without mounting
findmnt --verify
```

### /etc/fstab Management

```bash
# Add entry to fstab
echo "UUID=xxx-yyy /data ext4 defaults 0 2" | sudo tee -a /etc/fstab

# Use blkid to get UUID
blkid /dev/sda1
# /dev/sda1: UUID="xxx-yyy" TYPE="ext4"

# Test fstab without rebooting
sudo mount -a

# Check fstab syntax
sudo findmnt --verify
```

---

## Practical Examples

### Example 1: Mount USB Drive

```bash
# Identify USB device
$ lsblk -f
NAME   FSTYPE LABEL UUID                                 MOUNTPOINT
sdb
└─sdb1 vfat   USB   ABCD-1234

# Create mount point
$ sudo mkdir -p /mnt/usb

# Mount with user permissions
$ sudo mount -o uid=$USER,gid=$USER /dev/sdb1 /mnt/usb

# Or add to /etc/fstab for automatic mounting
$ echo "UUID=ABCD-1234 /mnt/usb vfat uid=$(id -u),gid=$(id -g),umask=022 0 0" | sudo tee -a /etc/fstab

# Verify
$ df -h /mnt/usb
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb1        32G   12G   20G  38% /mnt/usb
```

### Example 2: NFS Mount

```bash
# Install NFS client
$ sudo apt install nfs-common  # Debian/Ubuntu
$ sudo yum install nfs-utils   # RHEL/CentOS

# Temporary mount
$ sudo mount -t nfs4 server:/export /mnt/nfs

# Persistent mount in /etc/fstab
$ echo "server:/export /mnt/nfs nfs4 defaults,_netdev 0 0" | sudo tee -a /etc/fstab

# Mount with options
$ sudo mount -t nfs4 -o rw,hard,intr,tcp server:/export /mnt/nfs

# Verify
$ showmount -e server  # Show available exports
$ df -h /mnt/nfs
```

### Example 3: CIFS/SMB Mount

```bash
# Install CIFS utilities
$ sudo apt install cifs-utils

# Create credentials file
$ cat > /root/.smbcredentials << EOF
username=myuser
password=mypassword
domain=MYDOMAIN
EOF
$ sudo chmod 600 /root/.smbcredentials

# Temporary mount
$ sudo mount -t cifs //server/share /mnt/smb \
    -o credentials=/root/.smbcredentials,uid=$(id -u),gid=$(id -g)

# Persistent mount in /etc/fstab
$ echo "//server/share /mnt/smb cifs credentials=/root/.smbcredentials,uid=1000,gid=1000,_netdev 0 0" | sudo tee -a /etc/fstab
```

### Example 4: Bind Mount

```bash
# Make /home/user/projects also available at /srv/projects
$ sudo mkdir -p /srv/projects
$ sudo mount --bind /home/user/projects /srv/projects

# Persistent bind mount in /etc/fstab
$ echo "/home/user/projects /srv/projects none bind 0 0" | sudo tee -a /etc/fstab

# Verify both paths show same content
$ ls /home/user/projects
$ ls /srv/projects  # Same files
```

### Example 5: tmpfs Mount

```bash
# Mount tmpfs for /tmp
$ sudo mount -t tmpfs -o size=2G tmpfs /tmp

# Persistent tmpfs in /etc/fstab
$ echo "tmpfs /tmp tmpfs defaults,noatime,nosuid,nodev,size=2G 0 0" | sudo tee -a /etc/fstab

# Check tmpfs usage
$ df -h /tmp
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           2.0G  128M  1.9G   7% /tmp
```

---

## Troubleshooting

### Problem: "mount: ... can't find in /etc/fstab"

```bash
# Check if device exists
ls -la /dev/sda1
blkid /dev/sda1

# Check if mount point exists
ls -la /mnt/usb

# Verify fstab entry
grep sda1 /etc/fstab

# Test mount without fstab
sudo mount /dev/sda1 /mnt/usb
```

### Problem: "Device is Busy"

```bash
# Find processes using the mount
sudo lsof /mnt/usb
sudo fuser -mv /mnt/usb

# Kill processes or change directory
cd /  # Don't stay in the mounted directory

# Force unmount (last resort)
sudo umount -f /mnt/usb
```

### Problem: Mount Fails at Boot

```bash
# Check boot logs
journalctl -b | grep -i mount
dmesg | grep -i "error\|fail"

# Add nofail option for non-critical mounts
# In /etc/fstab:
UUID=xxx /data ext4 defaults,nofail 0 2

# Use systemd automount for on-demand mounting
# In /etc/fstab:
UUID=xxx /data ext4 x-systemd.automount,x-systemd.idle-timeout=300 0 2
```

---

## Common Mistakes

1. **Not using UUIDs in fstab** — Device names (`/dev/sda1`) can change between reboots. Always use UUIDs.

2. **Forgetting `nofail` for removable devices** — Non-critical devices should have `nofail` to prevent boot hang.

3. **Mounting with `defaults` on SSDs** — Use `noatime,discard` for better SSD performance.

4. **Not creating mount points** — Always `mkdir -p /mount/point` before mounting.

5. **Leaving stale NFS mounts** — NFS mounts can hang. Use `_netdev` and `timeo` options.

---

## Key Takeaways

- Mounting attaches a filesystem to the directory tree at a mount point.
- `/etc/fstab` defines persistent mounts with device, mount point, type, options, and fsck order.
- Use UUIDs in fstab for persistent device identification across reboots.
- Bind mounts make the same filesystem accessible at multiple paths.
- tmpfs provides RAM-based volatile storage for temporary data.
- `_netdev` delays network mounts until network is available.
- Test fstab changes with `mount -a` before rebooting.

---

## See Also

- [04 - Filesystem Concepts](04-filesystem-concept.md) — Filesystem types and features
- [07 - VFS](07-vfs.md) — Virtual Filesystem layer
- [12 - Other Filesystems](12-other-filesystems.md) — Network filesystems (NFS, CIFS)
- `man mount`, `man fstab`, `man findmnt`
