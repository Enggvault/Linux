# 11 - Btrfs Filesystem

## Overview

Btrfs (B-tree filesystem, pronounced "butter-fs" or "better-fs") is a modern copy-on-write (CoW) filesystem with advanced features like snapshots, subvolumes, built-in RAID, compression, and data deduplication. It is designed for scalability, data integrity, and flexible storage management, making it ideal for systems that need snapshots, flexible volume management, or data protection.

---

## Why This Matters

Btrfs eliminates the need for LVM in many scenarios by providing built-in volume management, snapshots, and RAID. Its CoW design enables instant snapshots, efficient backups, and data integrity verification. Understanding Btrfs is essential for modern Linux storage management, especially for development environments, NAS systems, and disaster recovery.

---

## Core Concepts

### Btrfs Key Features

```
┌─────────────────────────────────────────────────────────────┐
│                 BTRFS KEY FEATURES                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Copy-on-Write (CoW):                                       │
│  ├── Data is never modified in place                        │
│  ├── New data written to new locations                      │
│  ├── Old data preserved until no longer referenced          │
│  └── Enables snapshots, clones, and rollback               │
│                                                             │
│  Subvolumes:                                                │
│  ├── Independent filesystem trees within partition          │
│  ├── Each has own root, inode space, quotas                │
│  ├── Can be mounted independently                           │
│  └── Lightweight alternative to LVM logical volumes         │
│                                                             │
│  Snapshots:                                                 │
│  ├── Instant point-in-time copies                           │
│  ├── Initially no additional space (CoW)                    │
│  ├── Space consumed as data diverges                        │
│  └── Can be read-only or read-write                         │
│                                                             │
│  Built-in RAID:                                             │
│  ├── RAID 0, 1, 5, 6, 10 (data and metadata)               │
│  ├── Mixed RAID levels for data vs metadata                 │
│  ├── No need for mdadm (software RAID)                     │
│  └── Resilvering and self-healing                          │
│                                                             │
│  Compression:                                               │
│  ├── Transparent on-the-fly compression                     │
│  ├── Algorithms: zlib (best ratio), lzo (fast), zstd       │
│  ├── Per-file, per-subvolume, or global                     │
│  └── Can be applied retroactively                           │
│                                                             │
│  Data Integrity:                                            │
│  ├── Checksums for data and metadata                        │
│  ├── CRC32c (default), xxhash, sha256, blake2b             │
│  ├── Self-healing with RAID 1/5/6                          │
│  └── Detects silent data corruption                         │
│                                                             │
│  Online Maintenance:                                        │
│  ├── Online defragmentation                                 │
│  ├── Online resize (grow and shrink)                        │
│  ├── Online balance (rebalance across devices)              │
│  └── Online device add/remove                               │
│                                                             │
│  Send/Receive:                                              │
│  ├── Incremental backup between Btrfs volumes              │
│  ├── Efficient replication                                   │
│  └── Used for backups and mirroring                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Btrfs Subvolume Structure

```
┌─────────────────────────────────────────────────────────────┐
│               BTRFS SUBVOLUME STRUCTURE                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Physical Partition: /dev/sda1                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Btrfs Filesystem (single device)                     │   │
│  │                                                      │   │
│  │ ┌──────────────────────────────────────────────┐    │   │
│  │ │              SUBVOL: @ (root)                 │    │   │
│  │ │  / (mounted at /)                             │    │   │
│  │ │  ├── bin/                                     │    │   │
│  │ │  ├── etc/                                     │    │   │
│  │ │  ├── lib/                                     │    │   │
│  │ │  ├── usr/                                     │    │   │
│  │ │  └── var/                                     │    │   │
│  │ └──────────────────────────────────────────────┘    │   │
│  │                                                      │   │
│  │ ┌──────────────────────────────────────────────┐    │   │
│  │ │              SUBVOL: @home                    │    │   │
│  │ │  /home (mounted at /home)                     │    │   │
│  │ │  ├── user1/                                   │    │   │
│  │ │  └── user2/                                   │    │   │
│  │ └──────────────────────────────────────────────┘    │   │
│  │                                                      │   │
│  │ ┌──────────────────────────────────────────────┐    │   │
│  │ │              SUBVOL: @snapshots               │    │   │
│  │ │  /.snapshots (mounted at /.snapshots)         │    │   │
│  │ │  ├── 20240310-1000/                          │    │   │
│  │ │  ├── 20240311-1200/                          │    │   │
│  │ │  └── 20240312-1400/                          │    │   │
│  │ └──────────────────────────────────────────────┘    │   │
│  │                                                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Each subvolume:                                            │
│  ├── Has its own inode numbering                            │
│  ├── Can be mounted independently                          │
│  ├── Has independent quota (if enabled)                    │
│  ├── Shares data blocks with other subvolumes (CoW)        │
│  └── Can be snapshot-                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Btrfs Snapshot Concept

```
┌─────────────────────────────────────────────────────────────┐
│                BTRFS SNAPSHOT CONCEPT                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BEFORE SNAPSHOT:                                           │
│  ┌──────────────────────────────────────────────┐          │
│  │  Subvolume @home                              │          │
│  │  ┌──────┬──────┬──────┬──────┐              │          │
│  │  │ B1   │ B2   │ B3   │ B4   │  Data blocks │          │
│  │  └──────┴──────┴──────┴──────┘              │          │
│  └──────────────────────────────────────────────┘          │
│                                                             │
│  AFTER SNAPSHOT (instant, no space used):                   │
│  ┌──────────────────────────────────────────────┐          │
│  │  Subvolume @home        Snapshot @home-0310  │          │
│  │  ┌──────┬──────┐      ┌──────┬──────┐      │          │
│  │  │ B1   │ B2   │◄────▶│ B1   │ B2   │      │          │
│  │  └──────┴──────┘  same│ └──────┴──────┘      │          │
│  │                        │                       │          │
│  └──────────────────────────────────────────────┘          │
│                                                             │
│  AFTER MODIFYING @home:                                     │
│  ┌──────────────────────────────────────────────┐          │
│  │  Subvolume @home        Snapshot @home-0310  │          │
│  │  ┌──────┬──────┬──────┐  ┌──────┬──────┐   │          │
│  │  │ B1   │ B5*  │ B6*  │  │ B1   │ B2   │   │          │
│  │  └──────┴──────┴──────┘  └──────┴──────┘   │          │
│  │        (new blocks)         (original)       │          │
│  └──────────────────────────────────────────────┘          │
│                                                             │
│  Only changed blocks are duplicated (CoW)                   │
│  Snapshot preserves original state                          │
│  Space consumed = sum of changed blocks                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### Btrfs B-tree Structure

```
┌─────────────────────────────────────────────────────────────┐
│                BTRFS B-TREE STRUCTURE                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Superblock (at offsets 64K, 64M, 256G):                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ├── Magic: "_BHRfS_M" (0x53465248425F)            │   │
│  │ ├── Bytenr: 0                                      │   │
│  │ ├── Flags                                           │   │
│  │ ├── Chunk tree UUID                                │   │
│  │ ├── Generation number                               │   │
│  │ └── Root tree logical address                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Root Tree (tree of trees):                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Root Tree                                           │   │
│  │  ├── Chunk Tree (device allocation)                 │   │
│  │  ├── Extent Tree (block allocation)                 │   │
│  │  ├── Device Tree (device info)                      │   │
│  │  ├── FS Tree (file/dir data)                        │   │
│  │  ├── CSum Tree (checksums)                          │   │
│  │  ├── Quota Tree (quotas)                            │   │
│  │  └── Log Tree (journal)                             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  FS Tree (filesystem data):                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  FS Root (subvolume root inode)                     │   │
│  │  ├── inode items (file metadata)                    │   │
│  │  ├── directory items (name → inode)                 │   │
│  │  ├── extent items (block mapping)                   │   │
│  │  ├── csum items (checksums)                         │   │
│  │  └── inline items (small data)                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Each tree node:                                            │
│  ├── Header: magic, generation, level, keys                │
│  ├── Keys: sorted key-value pairs                          │
│  └── Pointers: to child nodes or leaf data                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Important Commands/Tools

### Creating Btrfs Filesystems

```bash
# Basic creation
sudo mkfs.btrfs /dev/sda1

# With label
sudo mkfs.btrfs -L "SystemDisk" /dev/sda1

# Multi-device (RAID 1)
sudo mkfs.btrfs -d raid1 -m raid1 /dev/sda1 /dev/sdb1

# RAID 0 for data, RAID 1 for metadata
sudo mkfs.btrfs -d raid0 -m raid1 /dev/sda1 /dev/sdb1

# Specify leaf size
sudo mkfs.btrfs -l 16384 /dev/sda1

# Force overwrite
sudo mkfs.btrfs -f /dev/sda1
```

### Btrfs Subvolume Commands

```bash
# List subvolumes
sudo btrfs subvolume list /mount/point
sudo btrfs subvolume list -a /mount/point  # Include snapshots

# Create subvolume
sudo btrfs subvolume create /mount/point/@home

# Delete subvolume
sudo btrfs subvolume delete /mount/point/@home

# Set default subvolume
sudo btrfs subvolume set-default 256 /mount/point

# Mount specific subvolume
sudo mount -o subvol=@home /dev/sda1 /home
```

### Btrfs Snapshot Commands

```bash
# Create snapshot
sudo btrfs subvolume snapshot /mount/point/@home /mount/point/@snapshots/@home-0310

# Create read-only snapshot
sudo btrfs subvolume snapshot -r /mount/point/@home /mount/point/@snapshots/@home-readonly

# Delete snapshot
sudo btrfs subvolume delete /mount/point/@snapshots/@home-0310
```

### Btrfs Maintenance Commands

```bash
# Balance (rebalance data across devices)
sudo btrfs balance start /mount/point
sudo btrfs balance start -d -m /mount/point  # Data and metadata only
sudo btrfs balance pause /mount/point
sudo btrfs balance cancel /mount/point

# Check filesystem
sudo btrfs check /dev/sda1
sudo btrfs check --repair /dev/sda1  # Dangerous!

# Show filesystem usage
btrfs filesystem usage /mount/point
btrfs filesystem show /mount/point
btrfs filesystem df /mount/point

# Device management
sudo btrfs device add /dev/sdb1 /mount/point
sudo btrfs device remove /dev/sda1 /mount/point
```

### Btrfs Compression

```bash
# Enable compression on mount
sudo mount -o compress=zstd /dev/sda1 /mount/point

# Set compression per subvolume
sudo btrfs property set /mount/point/@home compression zstd

# Check compression ratio
sudo btrfs filesystem du -s /mount/point/@home

# Retroactive compression (via defragmentation)
sudo btrfs filesystem defragment -r -czstd /mount/point/@home
```

### Btrfs Quotas

```bash
# Enable quotas
sudo btrfs quota enable /mount/point

# Set quota for subvolume
sudo btrfs qgroup assign 0 1/100 /mount/point

# Show quota usage
sudo btrfs qgroup show /mount/point

# Remove quota
sudo btrfs qgroup remove 1/100 /mount/point
```

---

## Practical Examples

### Example 1: Create Btrfs with Subvolumes

```bash
# Create Btrfs filesystem
$ sudo mkfs.btrfs -L "SystemDisk" /dev/sda1
$ sudo mkfs.btrfs -f /dev/sda1

# Create subvolumes
$ sudo mount /dev/sda1 /mnt
$ sudo btrfs subvolume create /mnt/@
$ sudo btrfs subvolume create /mnt/@home
$ sudo btrfs subvolume create /mnt/@snapshots
$ sudo umount /mnt

# Mount with subvolumes
$ sudo mount -o subvol=@ /dev/sda1 /
$ sudo mount -o subvol=@home /dev/sda1 /home
$ sudo mount -o subvol=@snapshots /dev/sda1 /.snapshots

# Add to /etc/fstab
$ echo "UUID=xxx / btrfs defaults,subvol=@ 0 0" | sudo tee -a /etc/fstab
$ echo "UUID=xxx /home btrfs defaults,subvol=@home 0 0" | sudo tee -a /etc/fstab
$ echo "UUID=xxx /.snapshots btrfs defaults,subvol=@snapshots 0 0" | sudo tee -a /etc/fstab
```

### Example 2: Snapshot and Rollback Workflow

```bash
# Create snapshot before system update
$ sudo btrfs subvolume snapshot / /snapshots/@pre-update

# Perform system update
$ sudo apt upgrade  # or dnf update

# If update fails, rollback
$ sudo reboot into live media
$ sudo mount /dev/sda1 /mnt
$ sudo btrfs subvolume delete /mnt/@
$ sudo btrfs subvolume snapshot /mnt/@snapshots/@pre-update /mnt/@
$ sudo umount /mnt
$ sudo reboot
```

### Example 3: Multi-Device Btrfs RAID 1

```bash
# Create RAID 1 array
$ sudo mkfs.btrfs -d raid1 -m raid1 /dev/sda1 /dev/sdb1

# Mount
$ sudo mount /dev/sda1 /data

# Verify RAID status
$ sudo btrfs filesystem show /data
Label: 'SystemDisk'  uuid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
	Total devices 2 FS bytes used 128.00KiB
	devid    1 size 500.00GiB used 1.03GiB path /dev/sda1
	devid    2 size 500.00GiB used 1.03GiB path /dev/sdb1

# Add another device
$ sudo btrfs device add /dev/sdc1 /data
$ sudo btrfs balance start /data  # Rebalance across 3 devices
```

---

## Troubleshooting

### Problem: Btrfs Filesystem Corrupted

```bash
# Check filesystem (unmounted)
$ sudo btrfs check /dev/sda1

# Try repair (DANGEROUS)
$ sudo btrfs check --repair /dev/sda1

# If all else fails, restore from backup
# Use btrfs restore to recover data
$ sudo btrfs restore /dev/sda1 /recovery/path
```

### Problem: Btrfs Out of Space

```bash
# Check space usage
$ sudo btrfs filesystem usage /data

# Check for unneeded snapshots
$ sudo btrfs subvolume list /data
$ sudo btrfs subvolume delete /data/@old-snapshot

# Balance to reclaim space
$ sudo btrfs balance start /data

# Check for hidden space usage (old roots)
$ sudo btrfs subvolume list -a /data | grep deleted
$ sudo btrfs subvolume delete /data/$(sudo btrfs subvolume list -a /data | grep deleted | awk '{print $NF}')
```

### Problem: Btrfs Slow Performance

```bash
# Defragment
$ sudo btrfs filesystem defragment /data

# Check compression
$ sudo btrfs property get /data compression

# Check balance status
$ sudo btrfs balance status /data

# Disable CoW for specific directories (databases)
$ sudo chattr +C /data/database/
```

---

## Common Mistakes

1. **Not using subvolumes** — Subvolumes are Btrfs's killer feature. Use them instead of LVM for flexibility.

2. **Running out of space with snapshots** — Snapshots consume space as data diverges. Monitor and clean old snapshots.

3. **Not balancing after device changes** — After adding/removing devices, run `btrfs balance` to redistribute data.

4. **Using CoW for databases** — CoW causes fragmentation for random-write workloads. Disable CoW on database directories.

5. **Confusing Btrfs RAID with mdadm** — Btrfs RAID is filesystem-aware and provides better integrity than mdadm.

---

## Key Takeaways

- Btrfs is a CoW filesystem with built-in snapshots, subvolumes, RAID, compression, and deduplication.
- Subvolumes provide lightweight alternatives to LVM logical volumes with CoW benefits.
- Snapshots are instant and space-efficient, only consuming space as data changes.
- Built-in RAID (0, 1, 5, 6, 10) eliminates need for mdadm in many cases.
- Compression (zstd, lzo, zlib) reduces storage usage with minimal performance impact.
- Use `btrfs balance` after device changes to redistribute data.
- Monitor snapshot space usage to prevent running out of disk space.

---

## See Also

- [04 - Filesystem Concepts](04-filesystem-concept.md) — Filesystem types and features
- [09 - ext4](09-ext4.md) — ext4 filesystem comparison
- [10 - XFS](10-xfs.md) — XFS filesystem comparison
- [08 - Mounting](08-mounting.md) — Mounting filesystems
- `man mkfs.btrfs`, `man btrfs`, `man btrfs-subvolume`
