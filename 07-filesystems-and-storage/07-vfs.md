# 07 - Virtual Filesystem (VFS)

## Overview

The Virtual Filesystem (VFS) is an abstraction layer in the Linux kernel that allows multiple filesystem types (ext4, XFS, Btrfs, NFS, FAT32, etc.) to coexist and be accessed through a uniform interface. VFS translates generic file operations into filesystem-specific implementations, enabling applications to work with any filesystem without modification.

---

## Why This Matters

VFS is the glue that connects user-space applications to diverse filesystem implementations. Without VFS, every application would need to know the details of every filesystem type. VFS enables transparency — a `read()` call works identically whether the file is on ext4, XFS, NFS, or a tmpfs mount.

---

## Core Concepts

### VFS Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    VFS ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  USER SPACE                                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Application: open(), read(), write(), close()       │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │ System calls                    │
│  ══════════════════════════╪══════════════════════════════  │
│                            ▼                                │
│  KERNEL SPACE                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   VFS LAYER                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │   │
│  │  │Superblock│  │  Inode   │  │   Dentry Cache   │  │   │
│  │  │  Cache   │  │  Cache   │  │   (dcache)       │  │   │
│  │  └──────────┘  └──────────┘  └──────────────────┘  │   │
│  │                                                      │   │
│  │  ┌──────────────────────────────────────────────┐  │   │
│  │  │            VFS Operation Tables               │  │   │
│  │  │  (super_ops, inode_ops, file_ops, dentry_ops)│  │   │
│  │  └──────────────────────┬───────────────────────┘  │   │
│  └─────────────────────────┼───────────────────────────┘   │
│                            │                                │
│          ┌─────────────────┼─────────────────┐             │
│          ▼                 ▼                 ▼             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │    ext4      │  │     XFS      │  │     NFS      │    │
│  │  Filesystem  │  │  Filesystem  │  │  Filesystem  │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### VFS Object Types

```
┌─────────────────────────────────────────────────────────────┐
│                  VFS OBJECT TYPES                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. SUPERBLOCK                                              │
│     Represents an entire filesystem instance                │
│     ┌─────────────────────────────────────────────┐        │
│     │ struct super_block                           │        │
│     │ ├── s_dev          (device identifier)      │        │
│     │ ├── s_magic        (filesystem type ID)     │        │
│     │ ├── s_blocksize    (block size)             │        │
│     │ ├── s_maxbytes     (max file size)          │        │
│     │ ├── s_op           (superblock operations)  │        │
│     │ ├── s_root         (root dentry)            │        │
│     │ ├── s_fs_info      (fs-specific data)       │        │
│     │ └── s_id           (device name)            │        │
│     └─────────────────────────────────────────────┘        │
│                                                             │
│  2. INODE                                                   │
│     Represents a file (metadata only, not content)          │
│     ┌─────────────────────────────────────────────┐        │
│     │ struct inode                                │        │
│     │ ├── i_ino          (inode number)           │        │
│     │ ├── i_mode         (file type + permissions)│        │
│     │ ├── i_uid/i_gid    (owner/group)            │        │
│     │ ├── i_size         (file size)              │        │
│     │ ├── i_atime/i_mtime/i_ctime (timestamps)   │        │
│     │ ├── i_op           (inode operations)       │        │
│     │ ├── i_fop          (file operations)        │        │
│     │ ├── i_sb           (superblock pointer)     │        │
│     │ └── i_mapping       (address space)         │        │
│     └─────────────────────────────────────────────┘        │
│                                                             │
│  3. DENTRY                                                  │
│     Represents a directory entry (name → inode mapping)     │
│     ┌─────────────────────────────────────────────┐        │
│     │ struct dentry                               │        │
│     │ ├── d_name         (entry name)             │        │
│     │ ├── d_inode        (associated inode)       │        │
│     │ ├── d_parent       (parent dentry)          │        │
│     │ ├── d_children     (child dentries)         │        │
│     │ ├── d_op           (dentry operations)      │        │
│     │ └── d_sb           (superblock)             │        │
│     └─────────────────────────────────────────────┘        │
│                                                             │
│  4. FILE OBJECT                                             │
│     Represents an open file (process-specific)              │
│     ┌─────────────────────────────────────────────┐        │
│     │ struct file                                 │        │
│     │ ├── f_mode         (access mode)            │        │
│     │ ├── f_pos          (current position)       │        │
│     │ ├── f_op           (file operations)        │        │
│     │ ├── f_path         (dentry + vfsmount)      │        │
│     │ ├── f_count        (reference count)        │        │
│     │ └── f_private_data (fs-specific data)       │        │
│     └─────────────────────────────────────────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### VFS Operation Tables

```
┌─────────────────────────────────────────────────────────────┐
│                VFS OPERATION TABLES                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  super_operations (per-filesystem):                         │
│  ├── alloc_inode()     Allocate new inode                   │
│  ├── destroy_inode()   Free inode                           │
│  ├── write_inode()     Write inode to disk                  │
│  ├── dirty_inode()     Mark inode dirty                     │
│  ├── drop_inode()      Remove inode from memory             │
│  ├── put_super()       Unmount filesystem                   │
│  ├── statfs()          Get filesystem statistics            │
│  ├── remount_fs()      Remount filesystem                   │
│  └── sync_fs()         Sync filesystem to disk              │
│                                                             │
│  inode_operations (per-directory):                          │
│  ├── lookup()          Look up name in directory            │
│  ├── create()          Create new file                      │
│  ├── mkdir()           Create new directory                 │
│  ├── unlink()          Remove file                          │
│  ├── rmdir()           Remove directory                     │
│  ├── rename()          Rename file/directory                │
│  ├── permission()      Check file permissions               │
│  ├── getattr()         Get file attributes                  │
│  └── setattr()         Set file attributes                  │
│                                                             │
│  file_operations (per-open-file):                           │
│  ├── read()            Read from file                       │
│  ├── write()           Write to file                        │
│  ├── open()            Open file                            │
│  ├── release()         Close file                           │
│  ├── llseek()          Reposition file offset               │
│  ├── readdir()         Read directory entries                │
│  ├── poll()            Wait for I/O readiness               │
│  ├── ioctl()           Device-specific control              │
│  ├── mmap()            Memory map file                      │
│  └── fsync()           Sync file to disk                    │
│                                                             │
│  dentry_operations (per-dentry):                            │
│  ├── d_revalidate()    Verify dentry is still valid         │
│  ├── d_hash()          Hash dentry name                     │
│  ├── d_compare()       Compare dentry names                 │
│  ├── d_delete()        Delete dentry from cache             │
│  └── d_release()       Free dentry                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### VFS Path Resolution

```
┌─────────────────────────────────────────────────────────────┐
│                VFS PATH RESOLUTION                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Path: /home/user/documents/report.pdf                      │
│                                                             │
│  Step 1: Start at root dentry                               │
│  ┌─────────────────────────────────────────────┐           │
│  │  dentry: "/" → inode #2                      │           │
│  │  super_block: rootfs or mounted filesystem   │           │
│  └─────────────────────┬───────────────────────┘           │
│                        │                                    │
│  Step 2: Look up "home"                                     │
│  ┌─────────────────────┴───────────────────────┐           │
│  │  Call inode->i_op->lookup()                  │           │
│  │  Returns dentry for "home" → inode #5        │           │
│  │  Cache result in dentry cache (dcache)       │           │
│  └─────────────────────┬───────────────────────┘           │
│                        │                                    │
│  Step 3: Look up "user"                                     │
│  ┌─────────────────────┴───────────────────────┐           │
│  │  Check dcache first (fast path)              │           │
│  │  If miss: call lookup() on parent            │           │
│  │  Returns dentry for "user" → inode #12       │           │
│  └─────────────────────┬───────────────────────┘           │
│                        │                                    │
│  Step 4: Look up "documents"                                │
│  ┌─────────────────────┴───────────────────────┐           │
│  │  Returns dentry for "documents" → inode #87  │           │
│  └─────────────────────┬───────────────────────┘           │
│                        │                                    │
│  Step 5: Look up "report.pdf"                               │
│  ┌─────────────────────┴───────────────────────┐           │
│  │  Returns dentry for "report.pdf" → inode #234│           │
│  └─────────────────────┬───────────────────────┘           │
│                        │                                    │
│  Step 6: Return file object                                 │
│  ┌─────────────────────┴───────────────────────┐           │
│  │  Create file struct with:                    │           │
│  │  ├── f_pos = 0                              │           │
│  │  ├── f_op = inode->i_fop                    │           │
│  │  └── f_mode = requested access mode         │           │
│  └─────────────────────────────────────────────┘           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Dentry Cache (dcache)

```
┌─────────────────────────────────────────────────────────────┐
│                   DENTRY CACHE                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Purpose: Speed up path resolution by caching name→inode    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  DCACHE HASH TABLE                   │   │
│  │  ┌───────┬───────┬───────┬───────┬───────┐         │   │
│  │  │ hash  │ hash  │ hash  │ hash  │ hash  │         │   │
│  │  │   0   │   1   │   2   │   3   │   4   │         │   │
│  │  └───┬───┴───┬───┴───┬───┴───┬───┴───┬───┘         │   │
│  │      │       │       │       │       │              │   │
│  │      ▼       ▼       ▼       ▼       ▼              │   │
│  │  ┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐         │   │
│  │  │dentry││dentry││dentry││dentry││dentry│         │   │
│  │  │ "/"  ││"home"││"etc" ││"var" ││"tmp" │         │   │
│  │  │ inode││ inode││ inode││ inode││ inode│         │   │
│  │  │ #2   ││ #5   ││ #101 ││ #202 ││ #303 │         │   │
│  │  └──────┘└──────┘└──────┘└──────┘└──────┘         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Benefits:                                                  │
│  • Path resolution: O(1) hash lookup vs O(depth) tree walk │
│  • Dentries are negative (non-existent) cached too          │
│  • Prevents redundant disk I/O for recently accessed paths  │
│                                                             │
│  Negative dentries:                                         │
│  • Cache lookup failures (file doesn't exist)              │
│  • Prevents repeated failed disk lookups                   │
│  • Invalidated when parent directory changes               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## How It Works

### VFS Operation Dispatch

```
    Application: write(fd, data, len)
        │
        ▼
    ┌──────────────────────────────────────────┐
    │ 1. System call entry                      │
    │    └── sys_write(fd, data, len)           │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 2. Look up file descriptor                │
    │    └── fd → struct file                   │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 3. Call VFS file operation                │
    │    └── file->f_op->write(file, data, len) │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 4. Dispatch to filesystem                 │
    │    ├── ext4: ext4_file_write_iter()      │
    │    ├── XFS:   xfs_file_write_iter()      │
    │    └── NFS:   nfs_file_write()            │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 5. Filesystem-specific implementation    │
    │    ├── Allocate blocks if needed          │
    │    ├── Update inode metadata              │
    │    ├── Write to page cache                │
    │    └── Schedule writeback to disk         │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 6. Return to user space                   │
    │    └── Return bytes written               │
    └──────────────────────────────────────────┘
```

### Mount Point Integration

```
┌─────────────────────────────────────────────────────────────┐
│              VFS MOUNT POINT STRUCTURE                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Multiple filesystems unified under one VFS tree:           │
│                                                             │
│  VFS Namespace:                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  / (rootfs - ext4)                                  │   │
│  │  ├── /home (ext4)                                   │   │
│  │  ├── /data (XFS - mounted from /dev/sda2)           │   │
│  │  ├── /mnt/usb (FAT32 - USB drive)                   │   │
│  │  ├── /srv/share (NFS - network share)               │   │
│  │  ├── /tmp (tmpfs - RAM-based)                       │   │
│  │  └── /proc (procfs - pseudo-filesystem)             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Each mount point links:                                   │
│  ├── vfsmount (mount info: mount point, mount options)     │
│  ├── superblock (filesystem instance info)                 │
│  └── root dentry (filesystem root)                         │
│                                                             │
│  VFS resolves cross-filesystem references:                  │
│  ├── stat("/data/file") → VFS detects XFS mount            │
│  └── stat("/home/file") → VFS detects ext4 root            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Important Commands/Tools

### VFS Information

```bash
# List mounted filesystems with VFS info
cat /proc/mounts
cat /proc/self/mountinfo

# Show filesystem types
cat /proc/filesystems

# Show VFS statistics
cat /proc/fs/file-nr          # File descriptor usage
cat /proc/fs/file-max         # Maximum file descriptors
cat /proc/fs/inode-nr         # Inode usage
cat /proc/fs/inode-max        # Maximum inodes
```

### Filesystem Operations

```bash
# Show filesystem-specific operations
cat /sys/fs/ext4/sda1/options    # ext4 mount options
cat /sys/fs/xfs/sda2/stats      # XFS statistics

# Show all registered filesystems
cat /proc/filesystems | grep -v nodev

# Show VFS cache statistics
cat /proc/sys/fs/dentry-state
cat /proc/sys/fs/inode-state
cat /proc/sys/fs/file-nr
```

### Debug VFS

```bash
# Trace VFS operations (requires CONFIG_FTRACE)
echo 1 > /sys/kernel/debug/tracing/events/vfs/enable
cat /sys/kernel/debug/tracing/trace_pipe

# Show filesystem type for a mount point
df -T /path/to/mount
stat -f /path/to/mount
```

---

## Practical Examples

### Example 1: Trace File Access Through VFS

```bash
# Using strace to see system calls
$ strace -e open,read,write,close cat /etc/hostname
openat(AT_FDCWD, "/etc/hostname", O_RDONLY) = 3
read(3, "myserver\n", 1024) = 9
write(1, "myserver\n", 9) = 9
close(3) = 0
```

### Example 2: Check VFS Dentry Cache

```bash
# Dentry cache statistics
$ cat /proc/sys/fs/dentry-state
# total_dentries  nr_dentry  nr_unused  age_limit  want_pages  negative_cnt

# Number of allocated dentries
$ cat /proc/sys/fs/dentry-state | awk '{print $1}'
1234567

# Unused dentries (reclaimable)
$ cat /proc/sys/fs/dentry-state | awk '{print $2}'
234567
```

### Example 3: Compare VFS Operations Across Filesystems

```bash
# ext4 operations
$ cat /sys/fs/ext4/sda1/options
rw,relatime,errors=remount-ro,data=ordered

# XFS operations
$ cat /sys/fs/xfs/sda2/stats

# Show all mounted filesystems with types
$ mount | awk '{print $1, $5}'
/dev/sda1 ext4
/dev/sda2 xfs
tmpfs tmpfs
nfs nfs4
```

---

## Troubleshooting

### Problem: Filesystem Not Responding

```bash
# Check if filesystem is hung
$ cat /proc/mounts | grep problematic_fs
$ dmesg | grep -i "hung\|timeout\|blocked"

# Force unmount (dangerous)
$ umount -f /mount/point
$ umount -l /mount/point  # Lazy unmount
```

### Problem: VFS Errors in Kernel Log

```bash
# Check kernel messages for VFS errors
$ dmesg | grep -i "vfs\|ext4\|xfs\|error"
$ journalctl -k | grep -i "filesystem\|mount\|error"

# Common VFS errors:
# "VFS: Cannot open root device" - root filesystem issue
# "VFS: Mounted root (readonly)" - read-only mount
# "ext4_error: ..." - filesystem corruption
```

---

## Common Mistakes

1. **Assuming VFS adds overhead** — VFS is highly optimized. The dcache makes path resolution extremely fast.

2. **Ignoring filesystem-specific behavior** — VFS provides uniform interface, but filesystems differ in features (journaling, snapshots, etc.).

3. **Confusing VFS mount with physical mount** — VFS mount creates namespace entry; physical mount attaches filesystem to block device.

4. **Not understanding dcache** — High dentry counts can consume memory. Tune `/proc/sys/fs/vfs_cache_pressure`.

---

## Key Takeaways

- VFS provides a uniform interface for all filesystem types through four object types: superblock, inode, dentry, file.
- VFS operation tables (`super_ops`, `inode_ops`, `file_ops`, `dentry_ops`) dispatch to filesystem-specific implementations.
- Dentry cache (dcache) dramatically speeds up path resolution with hash-based lookups.
- Mount points integrate multiple filesystems into a single namespace.
- VFS enables transparency — applications work with any filesystem without modification.
- Monitor VFS performance through `/proc` entries and filesystem-specific sysfs files.

---

## See Also

- [04 - Filesystem Concepts](04-filesystem-concept.md) — Filesystem types and features
- [05 - Inodes](05-inodes.md) — Inode structure details
- [06 - Files and Directories](06-files-and-directories.md) — File types and operations
- [08 - Mounting](08-mounting.md) — Mounting filesystems
- `man mount`, `man proc`, `man sysctl`
