# 04 - Filesystem Concepts

## Overview

A filesystem is a method and data structure that the operating system uses to organize, store, retrieve, and manage files on a storage device. Linux supports dozens of filesystem types, each with different tradeoffs for performance, features, reliability, and compatibility. Understanding filesystem fundamentals is essential for choosing the right type for your workload.

---

## Why This Matters

The filesystem you choose directly impacts data integrity, performance, recovery options, and feature availability. A database server benefits from different filesystem choices than a file server, desktop, or embedded system. Understanding filesystem internals helps you make informed decisions and troubleshoot issues.

---

## Core Concepts

### What Is a Filesystem?

A filesystem defines how data is organized on a storage device:

```
┌─────────────────────────────────────────────────────────────┐
│                  FILESYSTEM STRUCTURE                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  SUPERBLOCK                          │   │
│  │  (filesystem metadata, size, free blocks, etc.)     │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│  ┌─────────────────────┴───────────────────────────────┐   │
│  │                  INODE TABLE                         │   │
│  │  (file metadata: owner, permissions, timestamps,    │   │
│  │   block pointers)                                    │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│  ┌─────────────────────┴───────────────────────────────┐   │
│  │                  DATA BLOCKS                         │   │
│  │  (actual file content)                               │   │
│  │  ┌──────┬──────┬──────┬──────┬──────┬──────┐       │   │
│  │  │ B0   │ B1   │ B2   │ B3   │ B4   │ B5   │       │   │
│  │  └──────┴──────┴──────┴──────┴──────┴──────┘       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  JOURNAL (optional)                  │   │
│  │  (transaction log for crash recovery)               │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Filesystem Roles

| Role | Purpose | Example |
|------|---------|---------|
| **Boot** | Stores bootloader/kernel | /boot (ext4, FAT32) |
| **Root** | Main OS filesystem | / (ext4, XFS) |
| **Data** | User/application data | /data, /home |
| **Swap** | Virtual memory | Swap partition/file |
| **Temporary** | Ephemeral data | /tmp, /run (tmpfs) |
| **Shared** | Network file sharing | NFS, CIFS/SMB |
| **Snapshot** | Point-in-time copies | Btrfs, ZFS snapshots |

### Filesystem Metadata

Every filesystem stores metadata beyond file content:

```
┌─────────────────────────────────────────────────────────────┐
│                 FILESYSTEM METADATA                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Superblock Metadata:                                       │
│  ├── Filesystem size                                        │
│  ├── Block size (1K, 2K, 4K, 64K)                         │
│  ├── Free/inode/used block counts                          │
│  ├── Mount count and max mount count                       │
│  ├── Last mount time                                       │
│  ├── Last write time                                       │
│  ├── UUID and label                                        │
│  └── Feature flags (journaling, extents, etc.)             │
│                                                             │
│  Inode Metadata (per-file):                                │
│  ├── File type (regular, directory, symlink, etc.)         │
│  ├── Owner (UID) and group (GID)                           │
│  ├── Permissions (rwxrwxrwx)                               │
│  ├── Size in bytes                                         │
│  ├── Timestamps (atime, mtime, ctime, crtime)              │
│  ├── Hard link count                                       │
│  └── Block pointers (data location)                        │
│                                                             │
│  Directory Metadata:                                       │
│  ├── Filename → inode mapping                              │
│  └── Directory hierarchy structure                         │
│                                                             │
│  Journal Metadata:                                         │
│  ├── Transaction log entries                               │
│  ├── Checksums                                             │
│  └── Recovery information                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Journaling

Journaling provides crash consistency by recording changes before applying them:

```
┌─────────────────────────────────────────────────────────────┐
│                JOURNALING MODES                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  MODE: journal (full data + metadata journaling)           │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐            │
│  │ Journal  │───▶│ Metadata │───▶│   Data   │            │
│  │ (log)    │    │ Updated  │    │ Updated  │            │
│  └──────────┘    └──────────┘    └──────────┘            │
│  • Safest, slowest                                         │
│  • Data always recoverable                                 │
│                                                             │
│  MODE: ordered (metadata journaling, data before metadata) │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐            │
│  │  Data    │───▶│ Journal  │───▶│ Metadata │            │
│  │ Written  │    │ Commit   │    │ Updated  │            │
│  └──────────┘    └──────────┘    └──────────┘            │
│  • Default for ext3/ext4                                   │
│  • Data consistency guaranteed                             │
│                                                             │
│  MODE: writeback (metadata only, no ordering)              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐            │
│  │ Metadata │───▶│ Journal  │    │   Data   │            │
│  │ Logged   │    │ Commit   │    │ Written  │            │
│  └──────────┘    └──────────┘    └──────────┘            │
│  • Fastest, least safe                                     │
│  • Possible stale data after crash                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Filesystem Feature Comparison

```
┌─────────────────────────────────────────────────────────────┐
│           FILESYSTEM FEATURE COMPARISON                      │
├───────────┬────────┬────────┬────────┬────────┬────────────┤
│ Feature   │ ext4   │ XFS    │ Btrfs  │ ZFS    │ F2FS       │
├───────────┼────────┼────────┼────────┼────────┼────────────┤
│ Journaling│ ✓      │ ✓      │ COW    │ COW    │ COW        │
│ Max Size  │ 1 EB   │ 8 EB   │ 16 EB  │ 256 ZB │ 16 TB      │
│ Max Files │ 4.3B   │ 2^63   │ 2^64   │ 2^48   │ ~3.9T      │
│ Snapshots │ ✓(LVM) │ ✓(xfs) │ ✓      │ ✓      │ ✓          │
│ Subvolumes│ ✓(LVM) │ ✓      │ ✓      │ ✓      │ —          │
│ RAID      │ ✓(md)  │ ✓(md)  │ ✓(native)│ ✓(native)| —       │
│ Compression│ —     │ —      │ ✓      │ ✓      │ ✓          │
│ Dedup     │ —      │ —      │ ✓      │ ✓      │ —          │
│ CoW       │ —      │ —      │ ✓      │ ✓      │ ✓          │
│ Quotas    │ ✓      │ ✓      │ ✓      │ ✓      │ ✓          │
│ Encryption│ —      │ ✓(v5.4)│ ✓(v5.7)│ ✓     │ ✓          │
│ Online resize│ ✓   │ ✓      │ ✓      │ ✓      │ ✓          │
│ Inline data│ ✓     │ —      │ ✓      │ —      │ ✓          │
│ Extents   │ ✓      │ ✓      │ ✓      │ —      │ —          │
│ reflink   │ —      │ —      │ ✓      │ ✓      │ —          │
└───────────┴────────┴────────┴────────┴────────┴────────────┘
```

---

## Internal Architecture

### On-Disk Layout

```
┌─────────────────────────────────────────────────────────────┐
│              GENERIC FILESYSTEM ON-DISK LAYOUT               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Block 0          Block 1          Block 2-N                │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────────┐  │
│  │ Boot     │    │Superblock│    │                      │  │
│  │ Block    │    │          │    │  Inode Blocks         │  │
│  │ (MBR/    │    │ - Magic  │    │  ┌──────────────┐   │  │
│  │  VBR)    │    │ - Version│    │  │ Inode 0      │   │  │
│  │          │    │ - Blocks │    │  │ Inode 1      │   │  │
│  │          │    │ - Inodes │    │  │ Inode 2      │   │  │
│  │          │    │ - UUID   │    │  │ ...          │   │  │
│  │          │    │ - Mounts │    │  └──────────────┘   │  │
│  └──────────┘    └──────────┘    │                      │  │
│                                  │  Journal Blocks       │  │
│                                  │  ┌──────────────┐   │  │
│                                  │  │ Transaction  │   │  │
│                                  │  │  Log Entry 1 │   │  │
│                                  │  │  Log Entry 2 │   │  │
│                                  │  └──────────────┘   │  │
│                                  │                      │  │
│                                  │  Block Bitmap        │  │
│                                  │  (tracks free/used)  │  │
│                                  │                      │  │
│                                  │  Inode Bitmap        │  │
│                                  │  (tracks free inodes)│  │
│                                  │                      │  │
│                                  │  Data Blocks          │  │
│                                  │  ┌──────────────┐   │  │
│                                  │  │ File content │   │  │
│                                  │  └──────────────┘   │  │
│                                  └──────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Filesystem Creation Flow

```
    mkfs.ext4 /dev/sda1
        │
        ├── 1. Write superblock
        │   └── Magic number, UUID, block size, features
        │
        ├── 2. Create block group descriptors
        │   └── Divide disk into block groups
        │
        ├── 3. Initialize bitmaps
        │   ├── Block bitmap (free/used blocks)
        │   └── Inode bitmap (free/used inodes)
        │
        ├── 4. Create inode table
        │   └── Pre-allocate inode structures
        │
        ├── 5. Initialize journal (if enabled)
        │   └── Create journal inode and data blocks
        │
        ├── 6. Write root directory inode
        │   └── . and .. entries
        │
        └── 7. Write backup superblocks (if applicable)
            └── Redundant copies at block groups 1, 3, 5, 7...
```

---

## How It Works

### File Access via Filesystem

```
    ┌──────────────────────────────────────────────────┐
    │           FILE ACCESS SEQUENCE                    │
    ├──────────────────────────────────────────────────┤
    │                                                  │
    │  1. open("/home/user/file.txt", O_RDONLY)        │
    │     ├── VFS resolves path                         │
    │     ├── Traverses directory tree                  │
    │     │   ├── / inode → find "home" inode          │
    │     │   ├── home inode → find "user" inode       │
    │     │   ├── user inode → find "file.txt" inode   │
    │     │   └── file.txt inode loaded                 │
    │     └── Returns file descriptor                   │
    │                                                  │
    │  2. read(fd, buffer, 4096)                        │
    │     ├── VFS checks page cache                     │
    │     │   ├── HIT → return cached data              │
    │     │   └── MISS → continue                       │
    │     ├── Filesystem maps logical → physical block  │
    │     ├── Block layer issues I/O                    │
    │     └── Data returned to buffer                   │
    │                                                  │
    │  3. write(fd, data, 100)                          │
    │     ├── VFS checks page cache                     │
    │     ├── Filesystem allocates block if needed      │
    │     ├── Updates inode metadata                    │
    │     ├── Writes journal entry (if journaled)       │
    │     └── Returns success                           │
    │                                                  │
    │  4. close(fd)                                     │
    │     ├── Flush pending writes                      │
    │     ├── Update access time                        │
    │     └── Release file handle                       │
    │                                                  │
    └──────────────────────────────────────────────────┘
```

### Path Resolution

```
    Path: /home/user/documents/report.pdf
        │
        ▼
    ┌───────────────────────────────────────┐
    │ 1. Get root inode (/)                 │
    │    └── Superblock → root inode #2     │
    └───────────────┬───────────────────────┘
                    │
                    ▼
    ┌───────────────────────────────────────┐
    │ 2. Read root directory                │
    │    └── Inode #2 → data blocks         │
    │        Contains: home→inode#5         │
    └───────────────┬───────────────────────┘
                    │
                    ▼
    ┌───────────────────────────────────────┐
    │ 3. Read "home" directory              │
    │    └── Inode #5 → data blocks         │
    │        Contains: user→inode#12        │
    └───────────────┬───────────────────────┘
                    │
                    ▼
    ┌───────────────────────────────────────┐
    │ 4. Read "user" directory              │
    │    └── Inode #12 → data blocks        │
    │        Contains: documents→inode#87   │
    └───────────────┬───────────────────────┘
                    │
                    ▼
    ┌───────────────────────────────────────┐
    │ 5. Read "documents" directory         │
    │    └── Inode #87 → data blocks        │
    │        Contains: report.pdf→inode#234 │
    └───────────────┬───────────────────────┘
                    │
                    ▼
    ┌───────────────────────────────────────┐
    │ 6. Return inode #234                  │
    │    └── File content in data blocks    │
    └───────────────────────────────────────┘
```

---

## Important Commands/Tools

### Filesystem Identification

```bash
# Identify filesystem type of a partition
blkid /dev/sda1
# Output: /dev/sda1: UUID="..." TYPE="ext4"

# Show filesystem type for all mounted filesystems
mount | grep "^/dev"
df -Th   # -T shows type, -h human-readable

# Detailed filesystem info
tune2fs -l /dev/sda1     # ext2/3/4
xfs_info /dev/sda1       # XFS
btrfs filesystem show    # Btrfs
```

### Creating Filesystems

```bash
# ext4
mkfs.ext4 -L "RootFS" -U "$(uuidgen)" /dev/sda1

# XFS
mkfs.xfs -L "Data" /dev/sda2

# Btrfs
mkfs.btrfs -L "System" -d raid1 /dev/sda1 /dev/sdb1

# FAT32 (for EFI)
mkfs.fat -F32 -n "EFI" /dev/sda1

# NTFS
mkfs.ntfs -L "Windows" /dev/sda3

# Swap
mkswap -L "Swap" /dev/sda2
```

### Filesystem Checking

```bash
# ext4 check (must be unmounted)
sudo e2fsck -f /dev/sda1
sudo fsck.ext4 -y /dev/sda1

# XFS check
sudo xfs_repair /dev/sda1
sudo xfs_repair -L /dev/sda1  # Force log zeroing (data loss)

# General filesystem check
sudo fsck -f /dev/sda1
```

### Filesystem Information

```bash
# Block groups and superblock info
dumpe2fs /dev/sda1 | head -50

# XFS detailed info
xfs_info /dev/sda1

# Btrfs filesystem info
btrfs filesystem show /mountpoint
btrfs filesystem usage /mountpoint

# General disk usage
df -hT
du -sh /path/to/directory
```

---

## Practical Examples

### Example 1: Identify All Filesystem Types

```bash
$ df -Th
Filesystem     Type   Size  Used Avail Use% Mounted on
/dev/sda1      ext4   234G   45G  177G  21% /
/dev/sda2      xfs    500G  120G  380G  24% /data
/dev/sdb1      btrfs  1.0T  200G  800G  20% /shared
tmpfs          tmpfs  16G     0   16G   0% /tmp
/dev/nvme0n1p1 vfat   512M   10M  502M   2% /boot/efi
nfs:/export    nfs4   10T   3T    7T  30% /nfs-share
```

### Example 2: Compare Filesystem Features

```bash
# Check ext4 features
$ tune2fs -l /dev/sda1 | grep "Filesystem features"
Filesystem features: has_journal extents huge_file dir_nlink
    flex_bg sparse_super large_file huge_file uninit_bg

# Check XFS features
$ xfs_info /dev/sda2
meta-data=/dev/sda2       isize=512    agcount=32, agsize=...
data     =                 bsize=4096   blocks=..., imaxpct=25
log      =internal log     bsize=4096   blocks=..., version=2
```

### Example 3: Check Filesystem Health

```bash
# Check ext4 without unmounting (read-only)
$ sudo e2fsck -n /dev/sda1
e2fsck 1.46.5 (15-Dec-2021)
Warning! /dev/sda1 is mounted.
Warning: skipping journal recovery because doing read-only filesystem check.
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/sda1: 123456/15532032 files (0.1% non-contiguous), ...

# Check mounted ext4 (needs remount as read-only or unmount)
$ sudo touch /forcefsck  # Force check on next boot
```

---

## Troubleshooting

### Problem: Filesystem Full But df Shows Space

```bash
# Check inode usage
df -i
# If inodes are 100%, delete files (even small files use inodes)

# Check for deleted files still held open
lsof +L1
# Kill processes holding deleted files
```

### Problem: Filesystem Corrupted

```bash
# For ext4 - boot from rescue media
sudo e2fsck -f /dev/sda1

# For XFS - boot from rescue media
sudo xfs_repair /dev/sda1

# For Btrfs - check filesystem
sudo btrfs check /dev/sda1
```

### Problem: Cannot Mount Filesystem

```bash
# Check filesystem type
blkid /dev/sda1

# Verify filesystem integrity
sudo fsck /dev/sda1

# Check mount options
mount | grep sda1
dmesg | tail -20
```

---

## Common Mistakes

1. **Using wrong filesystem for workload** — ext4 for general use, XFS for large files, Btrfs for snapshots.

2. **Not checking filesystem before mounting** — Always run `fsck` after an unclean shutdown.

3. **Ignoring inode limits** — Large numbers of small files exhaust inodes before space. Check with `df -i`.

4. **Mixing filesystem tools** — Use `tune2fs` for ext4, `xfs_info` for XFS, not cross-tools.

5. **Forgetting to format partitions** — A raw partition has no filesystem. Always run `mkfs` before mounting.

---

## Key Takeaways

- A filesystem organizes data on storage devices using superblocks, inodes, data blocks, and optionally journals.
- Journaling modes (journal, ordered, writeback) trade safety for performance.
- Choose filesystems based on workload: ext4 (general), XFS (large files), Btrfs (snapshots), ZFS (data integrity).
- Always verify filesystem integrity after unclean shutdowns with `fsck` tools.
- Monitor both disk space (`df -h`) and inode usage (`df -i`).
- Use `blkid` to identify filesystem types and UUIDs for persistent mounting.

---

## See Also

- [03 - Partitions](03-partitions.md) — Partition concepts and tools
- [05 - Inodes](05-inodes.md) — Inode structure details
- [09 - ext4](09-ext4.md), [10 - XFS](10-xfs.md), [11 - Btrfs](11-btrfs.md) — Specific filesystem deep dives
- [07 - VFS](07-vfs.md) — Virtual Filesystem Switch
- `man mkfs`, `man fsck`, `man blkid`
