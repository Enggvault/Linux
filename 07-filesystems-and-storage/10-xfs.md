# 10 - XFS Filesystem

## Overview

XFS is a high-performance 64-bit journaling filesystem originally developed by SGI for IRIX and later ported to Linux. XFS excels at handling large files, parallel I/O, and large-scale storage systems. It is the default filesystem for RHEL/CentOS 7+ and is widely used in enterprise environments, media production, and high-performance computing.

---

## Why This Matters

XFS provides superior performance for large files, parallel I/O operations, and large-scale storage. Understanding XFS is essential for enterprise Linux administration, especially in environments with large databases, media files, or high-throughput workloads.

---

## Core Concepts

### XFS Features

```
┌─────────────────────────────────────────────────────────────┐
│                    XFS KEY FEATURES                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Allocation Groups (AGs):                                   │
│  ├── Disk divided into equal-sized regions                  │
│  ├── Each AG has independent allocation structures          │
│  ├── Enables parallel allocation across AGs                 │
│  └── Default: 1 AG per 1GB (or 1 per CPU on large disks)   │
│                                                             │
│  B+ Tree Indexing:                                          │
│  ├── Inodes indexed by B+ tree (fast lookup)                │
│  ├── Free space tracked by B+ trees per AG                  │
│  ├── Directory entries indexed by B+ tree                   │
│  └── Extents tracked in B+ trees (no indirect blocks)      │
│                                                             │
│  Dynamic Inode Allocation:                                  │
│  ├── Inodes allocated on demand (no pre-allocation)         │
│  ├── No inode limit (only space limit)                      │
│  └── Better for workloads with many small files             │
│                                                             │
│  Journal (Log):                                             │
│  ├── Fixed-size journal (default: 32MB for large disks)     │
│  ├── Logs metadata changes for crash recovery               │
│  ├── Circular log buffer                                    │
│  └── Can be external (on separate device)                   │
│                                                             │
│  Delayed Allocation (delalloc):                             │
│  ├── Buffers writes in memory before allocating blocks      │
│  ├── Enables larger contiguous allocations                  │
│  └── Improves write performance                             │
│                                                             │
│  Reflink Copies (XFS v5, Linux 4.9+):                      │
│  ├── Copy-on-write file copies                              │
│  ├── Instant, space-efficient copies                        │
│  └── cp --reflink=auto                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### XFS Allocation Groups

```
┌─────────────────────────────────────────────────────────────┐
│              XFS ALLOCATION GROUPS                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Disk Layout:                                               │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐│
│  │  AG 0       │  AG 1       │  AG 2       │  AG 3       ││
│  │             │             │             │             ││
│  │ ┌─────────┐│ ┌─────────┐│ ┌─────────┐│ ┌─────────┐││
│  │ │Superblk ││ │Superblk ││ │Superblk ││ │Superblk │││
│  │ │AG Fmt   ││ │AG Fmt   ││ │AG Fmt   ││ │AG Fmt   │││
│  │ │B+ Trees ││ │B+ Trees ││ │B+ Trees ││ │B+ Trees │││
│  │ │Inode Bmp││ │Inode Bmp││ │Inode Bmp││ │Inode Bmp│││
│  │ │Alloc Bmp││ │Alloc Bmp││ │Alloc Bmp││ │Alloc Bmp│││
│  │ └─────────┘│ └─────────┘│ └─────────┘│ └─────────┘││
│  │             │             │             │             ││
│  │ [Data Blks] │ [Data Blks] │ [Data Blks] │ [Data Blks] ││
│  └─────────────┴─────────────┴─────────────┴─────────────┘│
│                                                             │
│  Benefits:                                                  │
│  ├── Parallel allocation (multiple AGs at once)            │
│  ├── Reduced lock contention                                │
│  ├── Better performance on multi-core systems              │
│  └── Scalability to very large filesystems                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### XFS Inode Structure

```
┌─────────────────────────────────────────────────────────────┐
│                  XFS INODE STRUCTURE                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Core Inode (176 bytes):                              │   │
│  │ ├── di_magic          (2 bytes)  Magic number       │   │
│  │ ├── di_mode           (2 bytes)  File type + perms  │   │
│  │ ├── di_version        (1 byte)   Inode version      │   │
│  │ ├── di_format         (1 byte)   Data format        │   │
│  │ ├── di_uid            (4 bytes)  Owner UID          │   │
│  │ ├── di_gid            (4 bytes)  Group GID          │   │
│  │ ├── di_nlink          (4 bytes)  Hard link count    │   │
│  │ ├── di_projid         (4 bytes)  Project ID (quota) │   │
│  │ ├── di_atime          (8 bytes)  Access timestamp   │   │
│  │ ├── di_mtime          (8 bytes)  Modify timestamp   │   │
│  │ ├── di_ctime          (8 bytes)  Change timestamp   │   │
│  │ ├── di_size           (8 bytes)  File size          │   │
│  │ ├── di_nblocks        (8 bytes)  Allocated blocks   │   │
│  │ ├── di_extsize        (4 bytes)  Extent hint        │   │
│  │ ├── di_anextents      (4 bytes)  # extents (attr)   │   │
│  │ ├── di_forkoff        (1 byte)   Data fork offset   │   │
│  │ └── di_aformat        (1 byte)   Attr format        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Data Fork (varies by format):                              │
│  ├── Local:   Inline data (small files)                     │
│  ├── Extents: Array of extent records (up to 2MB inline)   │
│  ├── Btree:   B+ tree of extents (large files)             │
│  └── Local:   Directory entries (local dirs)                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### XFS I/O Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  XFS I/O FLOW                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Write Path:                                                │
│  ┌─────────┐    ┌──────────┐    ┌──────────────┐          │
│  │ User    │───▶│ VFS      │───▶│ XFS Vnode    │          │
│  │ write() │    │          │    │ Operations   │          │
│  └─────────┘    └──────────┘    └──────┬───────┘          │
│                                        │                    │
│                                        ▼                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              XFS Write/Map Routine                    │   │
│  │  1. Check page cache                                 │   │
│  │  2. Delayed allocation (delalloc)                    │   │
│  │  3. Reserve log space                                │   │
│  │  4. Allocate real blocks (when flushed)              │   │
│  │  5. Write data to page cache                         │   │
│  │  6. Log metadata to journal                          │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                │
│                            ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              XFS Log (Journal)                       │   │
│  │  • Circular buffer on disk                           │   │
│  │  • Records metadata changes                          │   │
│  │  • Checksum protected                                │   │
│  │  • Commits synchronously or asynchronously           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Read Path:                                                 │
│  ┌─────────┐    ┌──────────┐    ┌──────────────┐          │
│  │ User    │───▶│ VFS      │───▶│ XFS Read     │          │
│  │ read()  │    │          │    │ Routine      │          │
│  └─────────┘    └──────────┘    └──────┬───────┘          │
│                                        │                    │
│                                        ▼                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  1. Check page cache (hit → return cached)          │   │
│  │  2. Look up extent map                               │   │
│  │  3. Map logical → physical blocks                   │   │
│  │  4. Issue block I/O                                  │   │
│  │  5. Fill page cache                                  │   │
│  │  6. Return data to user                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Important Commands/Tools

### Creating XFS Filesystems

```bash
# Basic creation
sudo mkfs.xfs /dev/sda1

# With label
sudo mkfs.xfs -L "DataDisk" /dev/sda1

# Force overwrite (if device has existing filesystem)
sudo mkfs.xfs -f /dev/sda1

# Specify block size
sudo mkfs.xfs -b size=4096 /dev/sda1

# Specify allocation group size
sudo mkfs.xfs -d agcount=32 /dev/sda1

# External log device
sudo mkfs.xfs -l logdev=/dev/sdb1 /dev/sda1
```

### XFS Information

```bash
# Display XFS filesystem information
sudo xfs_info /dev/sda1

# Output example:
# meta-data=/dev/sda1       isize=512    agcount=32, agsize=262144 blks
# data     =                 bsize=4096   blocks=8388608, imaxpct=25
#          =                 sunit=0      swidth=0, blks=0
# log      =internal log    bsize=4096   blocks=32768, version=2
#          =                 sectsz=512   sunit=0, lazy-count=1
# realtime =none            extsz=4096   blocks=0, rtextents=0

# Show XFS statistics
cat /proc/fs/xfs/stats

# Show per-filesystem XFS info
ls /sys/fs/xfs/
```

### XFS Repair

```bash
# Repair unmounted XFS filesystem
sudo xfs_repair /dev/sda1

# Repair with log zeroing (data loss risk)
sudo xfs_repair -L /dev/sda1

# Dry run (no changes)
sudo xfs_repair -n /dev/sda1

# Force repair (clear error flags)
sudo xfs_repair -f /dev/sda1

# Rebuild root directory (extreme corruption)
sudo xfs_repair -r /dev/sda1
```

### XFS Maintenance

```bash
# Online defragmentation
sudo xfs_fsr /dev/sda1

# Defragment specific file
sudo xfs_fsr /path/to/file

# Grow XFS filesystem (no unmount needed)
sudo xfs_growfs /mount/point

# Backup XFS filesystem (xfsdump)
sudo xfsdump -l 0 -f /backup/dump.img /mount/point

# Restore XFS filesystem
sudo xfsrestore -f /backup/dump.img /mount/point

# Quota management
sudo xfs_quota -x -c "limit bsoft=5g bhard=6g user1" /data
sudo xfs_quota -x -c "report -h" /data
```

---

## Practical Examples

### Example 1: Create and Use XFS Filesystem

```bash
# Create partition
$ sudo parted /dev/sdb mklabel gpt
$ sudo parted /dev/sdb mkpart primary xfs 1MiB 100%

# Create XFS filesystem
$ sudo mkfs.xfs -L "MediaFiles" /dev/sdb1
meta-data=/dev/sdb1       isize=512    agcount=32, agsize=262144 blks
data     =                 bsize=4096   blocks=8388608, imaxpct=25
log      =internal log    bsize=4096   blocks=32768, version=2
realtime =none            extsz=4096   blocks=0, rtextents=0

# Mount
$ sudo mkdir -p /media
$ sudo mount /dev/sdb1 /media

# Verify
$ xfs_info /dev/sdb1
$ df -hT /media
Filesystem      Type  Size  Used Avail Use% Mounted on
/dev/sdb1       xfs   32G  128K   32G   1% /media
```

### Example 2: Grow XFS Filesystem Online

```bash
# Extend partition (use parted or fdisk)
$ sudo parted /dev/sdb resizepart 1 100%

# Grow XFS filesystem (online, no unmount needed)
$ sudo xfs_growfs /media
meta-data=/dev/sdb1       isize=512    agcount=32, agsize=262144 blks
data     =                 bsize=4096   blocks=8388608, imaxpct=25
log      =internal log    bsize=4096   blocks=32768, version=2
realtime =none            extsz=4096   blocks=0, rtextents=0
data blocks changed from 8388608 to 16777216

# Verify new size
$ df -h /media
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb1       64G  128K   64G   1% /media
```

### Example 3: XFS Repair After Crash

```bash
# After unclean shutdown, check filesystem
$ sudo xfs_repair -n /dev/sda1
Phase 1 - find and verify log inode
Phase 2 - using internal log
Phase 3 - checking directory connectivity
Phase 4 - checking reference counts
Phase 5 - checking group summary information
...warning: filesystem dirty, run xfs_repair

# If needed, zero log and repair
$ sudo xfs_repair -L /dev/sda1
Phase 1 - find and verify log inode
Phase 2 - using internal log
        - zero log - CLEARING LOG
Phase 3 - checking directory connectivity
Phase 4 - checking reference counts
Phase 5 - checking group summary information
...done

# Mount and verify
$ sudo mount /dev/sda1 /data
```

---

## Troubleshooting

### Problem: XFS Filesystem Full

```bash
# Check space
$ df -h /data

# Find large files
$ du -ah /data | sort -rh | head -20

# Check XFS free space with xfs_db
$ sudo xfs_db -c "freesp -s" /dev/sda1

# Note: XFS doesn't support shrinking!
# You cannot reduce XFS filesystem size.
```

### Problem: XFS Log Recovery Failed

```bash
# Clear log and repair
$ sudo xfs_repair -L /dev/sda1

# If that fails, try force repair
$ sudo xfs_repair -f /dev/sda1

# Check with xfs_db
$ sudo xfs_db -c "sb 0" -c "print" /dev/sda1
```

### Problem: XFS Performance Issues

```bash
# Check allocation group count
$ xfs_info /dev/sda1 | grep agcount
# Increase agcount for better parallelism

# Check I/O scheduler
$ cat /sys/block/sda/queue/scheduler
# For SSDs: [none] or [mq-deadline]

# Defragment if needed
$ sudo xfs_fsr /dev/sda1

# Check mount options
$ mount | grep xfs
# Consider: noatime,nodiratime
```

---

## Common Mistakes

1. **Trying to shrink XFS** — XFS does not support shrinking. Only ext4 can be reduced in size.

2. **Not using xfs_growfs for online resize** — XFS can grow online without unmounting, unlike ext4.

3. **Using xfs_repair on mounted filesystem** — Always unmount first, or use `-n` for read-only check.

4. **Confusing xfsdump with other backup tools** — xfsdump is XFS-specific. For general backups, use `tar` or `rsync`.

5. **Not understanding AG layout** — Too few AGs limit parallelism. Default is usually fine for most workloads.

---

## Key Takeaways

- XFS is a high-performance 64-bit journaling filesystem optimized for large files and parallel I/O.
- Allocation Groups (AGs) enable parallel allocation and reduce lock contention.
- XFS can grow online with `xfs_growfs` but cannot be shrunk.
- Use `xfs_info` for filesystem information, `xfs_repair` for repair, `xfs_fsr` for defragmentation.
- XFS journal can be external (on separate device) for performance.
- Default for RHEL/CentOS 7+, ideal for enterprise and high-performance workloads.

---

## See Also

- [04 - Filesystem Concepts](04-filesystem-concept.md) — Filesystem types and features
- [09 - ext4](09-ext4.md) — ext4 filesystem comparison
- [11 - Btrfs](11-btrfs.md) — Btrfs filesystem comparison
- [08 - Mounting](08-mounting.md) — Mounting filesystems
- `man mkfs.xfs`, `man xfs_info`, `man xfs_repair`, `man xfs_growfs`
