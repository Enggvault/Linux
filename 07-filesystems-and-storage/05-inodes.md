# 05 - Inodes

## Overview

An inode (index node) is a data structure in Unix/Linux filesystems that stores metadata about a file — everything except the filename and actual content. Inodes are the backbone of filesystem organization, mapping file attributes to data blocks on disk. Understanding inodes is essential for diagnosing disk space issues, understanding hard/lowinks, and grasping how Linux filesystems work internally.

---

## Why This Matters

Inodes explain why you can run out of disk space even when `df` shows free space (inode exhaustion), why hard links work, why deleted files can persist, and how filesystems efficiently manage millions of files. Every file, directory, symlink, and device node has an inode, making inode management fundamental to Linux storage.

---

## Core Concepts

### What Is an Inode?

An inode contains all file metadata except the filename:

```
┌─────────────────────────────────────────────────────────────┐
│                    INODE STRUCTURE                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   INODE #234                         │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │                                                     │   │
│  │  Inode Number: 234                                  │   │
│  │  File Type:    regular file (0100644)              │   │
│  │                                                     │   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │ PERMISSIONS & OWNERSHIP                     │   │   │
│  │  │  Mode:    -rw-r--r-- (0644)                 │   │   │
│  │  │  UID:     1000 (tushar)                     │   │   │
│  │  │  GID:     1000 (tushar)                     │   │   │
│  │  │  Links:   1                                 │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  │                                                     │   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │ SIZE & TIMESTAMPS                           │   │   │
│  │  │  Size:    45,230 bytes                      │   │   │
│  │  │  Blocks:  88 (allocated)                    │   │   │
│  │  │  atime:   2024-03-10 15:30:00 (access)      │   │   │
│  │  │  mtime:   2024-03-10 14:20:00 (modified)    │   │   │
│  │  │  ctime:   2024-03-10 14:20:00 (changed)     │   │   │
│  │  │  crtime:  2024-03-01 10:00:00 (created)     │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  │                                                     │   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │ BLOCK POINTERS                              │   │   │
│  │  │                                             │   │   │
│  │  │  Direct:   [B0] [B1] [B2] [B3]            │   │   │
│  │  │            [B4] [B5] [B6] [B7]            │   │   │
│  │  │            [B8] [B9] [B10] [B11]          │   │   │
│  │  │            (12 direct pointers)            │   │   │
│  │  │                                             │   │   │
│  │  │  Single:   [Ptr]───▶[B0][B1]...[B255]     │   │   │
│  │  │  Indirect                         (1 block │   │   │
│  │  │                                     of ptrs)│   │   │
│  │  │                                             │   │   │
│  │  │  Double:   [Ptr]───▶[Ptr]───▶[Block]      │   │   │
│  │  │  Indirect          [Ptr]───▶[Block]        │   │   │
│  │  │                                             │   │   │
│  │  │  Triple:   [Ptr]───▶[Ptr]───▶[Ptr]──▶...  │   │   │
│  │  │  Indirect                                │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  │                                                     │   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │ EXTENT TREE (ext4) / EXTENT MAP (XFS)      │   │   │
│  │  │  For large files: efficient block mapping   │   │   │
│  │  │  (logical block → physical block ranges)    │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Inode vs Filename

```
┌─────────────────────────────────────────────────────────────┐
│              INODE vs FILENAME SEPARATION                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  DIRECTORY ENTRY:              INODE:                       │
│  ┌──────────────────┐         ┌──────────────────────┐    │
│  │ filename → inode │         │ inode #234           │    │
│  ├──────────────────┤         ├──────────────────────┤    │
│  │ "report.txt" → 234│──────▶│ Mode: 0644           │    │
│  │ "data.csv"   → 234│──────▶│ UID: 1000            │    │
│  │                   │         │ Size: 45230          │    │
│  │ (Both names point │         │ Blocks: [B0]...[B11] │    │
│  │  to same inode!)  │         │ Links: 2             │    │
│  └──────────────────┘         └──────────────────────┘    │
│                                                             │
│  This is how HARD LINKS work!                               │
│  Two filenames → one inode → same data                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Hard Links vs Soft Links (Symbolic Links)

```
┌─────────────────────────────────────────────────────────────┐
│           HARD LINKS vs SYMBOLIC LINKS                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  HARD LINK:                                                │
│  ┌──────────────┐    ┌──────────────┐                      │
│  │ filename_a   │    │ filename_b   │                      │
│  └──────┬───────┘    └──────┬───────┘                      │
│         │                   │                               │
│         └───────┬───────────┘                               │
│                 ▼                                           │
│         ┌──────────────┐                                    │
│         │   INODE #234 │                                    │
│         └──────┬───────┘                                    │
│                ▼                                            │
│         ┌──────────────┐                                    │
│         │  DATA BLOCKS │                                    │
│         └──────────────┘                                    │
│                                                             │
│  • Same inode, same data                                    │
│  • Deleting one name doesn't affect the other               │
│  • Cannot cross filesystem boundaries                       │
│  • Cannot link to directories                               │
│  • Link count incremented in inode                          │
│                                                             │
│  SYMBOLIC (SOFT) LINK:                                      │
│  ┌──────────────┐    ┌──────────────┐                      │
│  │ "link"       │    │ "original"   │                      │
│  └──────┬───────┘    └──────┬───────┘                      │
│         │                   │                               │
│         ▼                   ▼                               │
│  ┌──────────────┐    ┌──────────────┐                      │
│  │ INODE #567   │    │ INODE #234   │                      │
│  │ type: symlink│    │ type: regular│                      │
│  └──────┬───────┘    └──────┬───────┘                      │
│         │                   │                               │
│         ▼                   ▼                               │
│  ┌──────────────┐    ┌──────────────┐                      │
│  │ path:        │    │  DATA BLOCKS │                      │
│  │ "./original" │    └──────────────┘                      │
│  └──────────────┘                                           │
│                                                             │
│  • Separate inode with path to target                       │
│  • Broken if target is deleted (dangling link)              │
│  • Can cross filesystem boundaries                          │
│  • Can point to directories                                 │
│  • Stored as file content (the path string)                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Inode Limits

```
┌─────────────────────────────────────────────────────────────┐
│                  INODE LIMITS                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Inode count is FIXED at filesystem creation time.          │
│                                                             │
│  ext4 default: 1 inode per 16 KB of disk space             │
│  ┌──────────────────────────────────────────────────┐      │
│  │ 1 TB filesystem → ~65 million inodes             │      │
│  │ 100 GB filesystem → ~6.5 million inodes          │      │
│  └──────────────────────────────────────────────────┘      │
│                                                             │
│  Check inode usage:                                         │
│  $ df -i                                                    │
│  Filesystem     Inodes  IUsed   IFree IUse% Mounted on     │
│  /dev/sda1      6553600 123456 6430144    2% /              │
│  /dev/sdb1      1310720 1310720       0  100% /data         │
│                      ▲                  ▲                    │
│                      │                  │                    │
│                      │         INODES EXHAUSTED!            │
│                      │         (df shows free space)        │
│                                                             │
│  When inodes run out:                                       │
│  - No new files can be created                              │
│  - "No space left on device" error                          │
│  - Even though disk space may be available                  │
│                                                             │
│  Increase inodes (ext4 only, at mkfs time):                 │
│  $ mkfs.ext4 -i 4096 /dev/sdb1  # 1 inode per 4KB          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Internal Architecture

### Inode Block Pointer System

```
┌─────────────────────────────────────────────────────────────┐
│            INODE BLOCK POINTER STRUCTURE                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Direct Pointers (0-11):                                    │
│  ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐       │
│  │ D0  │ D1  │ D2  │ D3  │ D4  │ D5  │ D6  │ D7  │       │
│  └──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┘       │
│     │     │     │     │     │     │     │     │             │
│     ▼     ▼     ▼     ▼     ▼     ▼     ▼     ▼             │
│    [B0]  [B1]  [B2]  [B3]  [B4]  [B5]  [B6]  [B7]        │
│                                                             │
│  Max direct: 12 × 4KB = 48KB                                │
│                                                             │
│  Single Indirect (pointer #12):                             │
│  ┌─────┐                                                   │
│  │ SI  │──▶ ┌────┬────┬────┬────┬────┬────┬────┬────┐     │
│  └─────┘    │ P0 │ P1 │ P2 │ P3 │...│P253│P254│P255│     │
│             └─┬──┴─┬──┴─┬──┴─┬──┴───┴─┬──┴─┬──┴─┬──┘     │
│               ▼    ▼    ▼    ▼        ▼    ▼    ▼          │
│              [B]  [B]  [B]  [B] ...  [B]  [B]  [B]       │
│                                                             │
│  Max single indirect: 256 × 4KB = 1MB                      │
│                                                             │
│  Double Indirect (pointer #13):                             │
│  ┌─────┐                                                   │
│  │ DI  │──▶ [Ptr]──▶ [Ptr]──▶ [Data Blocks]               │
│  └─────┘        └──▶ [Ptr]──▶ [Data Blocks]               │
│                        ...                                  │
│                                                             │
│  Max double indirect: 256 × 256 × 4KB = 256MB             │
│                                                             │
│  Triple Indirect (pointer #14):                             │
│  ┌─────┐                                                   │
│  │ TI  │──▶ [Ptr]──▶ [Ptr]──▶ [Ptr]──▶ [Data Blocks]     │
│  └─────┘                                                   │
│                                                             │
│  Max triple indirect: 256³ × 4KB = 4GB                     │
│                                                             │
│  Total max file: 48KB + 1MB + 256MB + 4GB ≈ 4.27GB        │
│  (ext4 with extents removes this limitation)                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Inode Numbering

```
┌─────────────────────────────────────────────────────────────┐
│                INODE NUMBERING SCHEME                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Inode #0:  Reserved (does not exist)                      │
│  Inode #1:  Bad blocks bitmap (ext2/3/4)                   │
│  Inode #2:  Root directory inode                            │
│  Inode #3:  User quota (if enabled)                        │
│  Inode #4:  Group descriptor table (if enabled)            │
│  Inode #5:  Boot loader (if enabled)                       │
│  Inode #6-8: Reserved                                      │
│  Inode #10:  Journal inode (ext3/4)                        │
│  Inode #11:  First "real" user inode                        │
│                                                             │
│  $ ls -i /                                                  │
│  2 .                                                        │
│  2 ..                                                       │
│  11 lost+found                                              │
│  1234 home                                                  │
│  5678 etc                                                   │
│  9012 var                                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## How It Works

### Inode Creation Flow

```
    Filesystem receives: create file "newfile.txt"
        │
        ▼
    ┌──────────────────────────────────────────┐
    │ 1. Allocate new inode                     │
    │    └── Scan inode bitmap for free inode   │
    │        Mark inode as used                 │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 2. Initialize inode fields                │
    │    ├── Set file type (regular file)       │
    │    ├── Set permissions (umask)            │
    │    ├── Set UID/GID (caller)              │
    │    ├── Set timestamps (current time)      │
    │    ├── Set link count (1)                 │
    │    └── Zero block pointers               │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 3. Add directory entry                    │
    │    └── Parent dir: "newfile.txt" → inode# │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 4. Write journal entry (if journaled)     │
    │    └── Log metadata changes               │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 5. Sync to disk                           │
    │    └── Metadata flushed to storage        │
    └──────────────────────────────────────────┘
```

### Inode Deallocation Flow

```
    Filesystem receives: delete file "oldfile.txt"
        │
        ▼
    ┌──────────────────────────────────────────┐
    │ 1. Decrement link count in inode          │
    │    └── Links: 2 → 1                      │
    │        (If links > 0, stop here)         │
    └───────────────┬──────────────────────────┘
                    │
                    ▼ (links == 0, truly delete)
    ┌──────────────────────────────────────────┐
    │ 2. Remove directory entry                 │
    │    └── Parent dir: remove "oldfile.txt"  │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 3. Release data blocks                    │
    │    ├── Mark blocks as free in bitmap      │
    │    ├── Release extent tree (if ext4)      │
    │    └── Update free block count            │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 4. Release inode                          │
    │    ├── Mark inode as free in bitmap       │
    │    └── Update free inode count            │
    └───────────────┬──────────────────────────┘
                    │
                    ▼
    ┌──────────────────────────────────────────┐
    │ 5. Write journal entry                    │
    │    └── Log deallocation                   │
    └──────────────────────────────────────────┘
```

---

## Important Commands/Tools

### stat Command

```bash
# Show inode details for a file
$ stat /etc/passwd
  File: /etc/passwd
  Size: 2841        Blocks: 8          IO Block: 4096   regular file
Device: 259,2   Inode: 131073      Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2024-03-10 15:30:00.000000000 -0500
Modify: 2024-03-08 10:15:00.000000000 -0500
Change: 2024-03-08 10:15:00.000000000 -0500
 Birth: 2024-01-01 00:00:00.000000000 -0500
```

### Finding Inodes

```bash
# Find inode number of a file
$ ls -i /etc/passwd
131073 /etc/passwd

# Find all hard links to an inode
$ find / -inum 131073 2>/dev/null
/etc/passwd
/etc/.pwd.lock

# Find files by inode number
$ find / -inum 234 -ls 2>/dev/null
```

### Creating Links

```bash
# Create hard link
$ ln /path/to/original /path/to/hardlink

# Create symbolic link
$ ln -s /path/to/original /path/to/symlink

# Verify link types
$ ls -la
-rw-r--r-- 2 user group 45230 Mar 10 14:20 original
-rw-r--r-- 2 user group 45230 Mar 10 14:20 hardlink
    (note: same inode number, same size, link count = 2)
lrwxrwxrwx 1 user group    18 Mar 10 15:00 symlink -> /path/to/original
    (note: different inode, small size = path length)
```

### Inode Information Tools

```bash
# Show filesystem inode statistics
$ df -i
Filesystem      Inodes  IUsed   IFree IUse% Mounted on
/dev/sda1       6553600 123456 6430144    2% /

# Show inode details for filesystem
$ dumpe2fs /dev/sda1 | grep -i inode
Inodes:            6553600
Inode size:        256
Inode free blocks: ...

# Show inode size
$ tune2fs -l /dev/sda1 | grep "Inode size"
Inode size:        256

# Find large number of small files (inode-heavy)
$ find /var -type f | wc -l
```

---

## Practical Examples

### Example 1: Understand Hard Links

```bash
# Create a file
$ echo "Hello World" > /tmp/test.txt
$ ls -i /tmp/test.txt
12345 /tmp/test.txt

# Create hard link
$ ln /tmp/test.txt /tmp/hardlink.txt
$ ls -i /tmp/test.txt /tmp/hardlink.txt
12345 /tmp/hardlink.txt
12345 /tmp/test.txt            # Same inode!

# Both show same inode number
$ stat /tmp/test.txt | grep Inode
Inode: 12345

# Link count is 2
$ stat /tmp/test.txt | grep Links
Links: 2

# Delete original - hard link still works
$ rm /tmp/test.txt
$ cat /tmp/hardlink.txt
Hello World                     # Data preserved!

# Now link count is 1
$ stat /tmp/hardlink.txt | grep Links
Links: 1
```

### Example 2: Understand Symbolic Links

```bash
# Create a file
$ echo "Data" > /tmp/original.txt

# Create symbolic link
$ ln -s /tmp/original.txt /tmp/symlink.txt

# Different inodes
$ ls -i /tmp/original.txt /tmp/symlink.txt
12346 /tmp/original.txt
12347 /tmp/symlink.txt          # Different inode!

# Symlink is small (stores path)
$ ls -l /tmp/symlink.txt
lrwxrwxrwx 1 user group 18 Mar 10 15:00 symlink.txt -> /tmp/original.txt
#                                       18 bytes = len("/tmp/original.txt")

# Delete original - symlink breaks
$ rm /tmp/original.txt
$ cat /tmp/symlink.txt
cat: /tmp/symlink.txt: No such file or directory

# Symlink shows as broken
$ ls -l /tmp/symlink.txt
lrwxrwxrwx 1 user group 18 Mar 10 15:00 symlink.txt -> /tmp/original.txt
```

### Example 3: Detect Inode Exhaustion

```bash
# Check inode usage
$ df -i /
Filesystem      Inodes  IUsed   IFree IUse% Mounted on
/dev/sda1       6553600 6553600       0  100% /

# Find directory with most files
$ find / -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head -5
  1234567 /var/spool/mail
   987654 /tmp/session-cache
   654321 /var/log/journal

# Clean up
$ sudo find /tmp -type f -mtime +7 -delete
$ sudo journalctl --vacuum-time=2d
```

---

## Troubleshooting

### Problem: "No space left on device" Despite Free Space

```bash
# Check inode usage
$ df -i
Filesystem      Inodes  IUsed   IFree IUse% Mounted on
/dev/sdb1       1310720 1310720       0  100% /data

# Inodes exhausted! Find and remove files
$ find /data -type f | wc -l
$ find /data -type f -delete

# Or increase inodes (requires reformatting)
$ mkfs.ext4 -i 4096 /dev/sdb1  # More inodes per KB
```

### Problem: Cannot Create Hard Link Across Filesystems

```bash
$ ln /dev/sda1/file /dev/sdb1/link
ln: failed to create hard link: Invalid cross-device link

# Hard links cannot cross filesystem boundaries
# Use symbolic link instead:
$ ln -s /dev/sda1/file /dev/sdb1/link
```

### Problem: Broken Symbolic Links

```bash
# Find broken symlinks
$ find / -type l ! -exec test -e {} \; -print
$ find / -xdev -type l -exec sh -c 'test ! -e "$1"' _ {} \; -print

# Remove broken symlinks
$ find /path -type l -xargs -I {} sh -c 'test ! -e "$1" && rm "$1"' _ {}
```

---

## Common Mistakes

1. **Confusing inode number with file content** — Inodes store metadata, not data. Data is in data blocks referenced by inode pointers.

2. **Thinking deleting a file always frees disk space** — If hard links exist, data persists until link count reaches 0.

3. **Ignoring inode limits** — Many small files can exhaust inodes before disk space. Monitor with `df -i`.

4. **Using symbolic links when hard links are better** — Hard links are faster and don't break if the original is deleted.

5. **Not understanding link count** — `ls -l` shows link count. A count of 2+ means multiple directory entries point to the same inode.

---

## Key Takeaways

- Inodes store all file metadata except filename and content (permissions, ownership, timestamps, block pointers).
- Hard links share the same inode; symbolic links have their own inode containing a path string.
- Inode count is fixed at filesystem creation. Exhaustion prevents new file creation even with free space.
- `stat` shows inode details; `ls -i` shows inode numbers.
- `df -i` monitors inode usage; inode exhaustion shows as "No space left on device."
- Files are truly deleted only when link count reaches 0 AND no processes hold the file open.

---

## See Also

- [04 - Filesystem Concepts](04-filesystem-concept.md) — Filesystem types and features
- [06 - Files and Directories](06-files-and-directories.md) — File types and operations
- [07 - VFS](07-vfs.md) — Virtual Filesystem layer
- [09 - ext4](09-ext4.md) — ext4 inode implementation details
- `man stat`, `man find`, `man ln`
