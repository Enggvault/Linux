# 06 - Page Cache

## What Is Page Cache

The **page cache** is the kernel's mechanism for caching file data in RAM. When
a process reads or writes a file, the data passes through the page cache rather
than going directly to/from disk.

```
Without Page Cache:
  Process --> read()/write() --> Disk (slow: ~100us SSD, ~5ms HDD)
  Every I/O hits disk!

With Page Cache:
  Process --> read()/write() --> Page Cache (RAM: ~100ns) --> Disk
  First access: data loaded from disk into cache
  Subsequent accesses: served from cache (fast!)
```

### How Page Cache Works

```
File on Disk:
+----------+----------+----------+----------+
| Block 0  | Block 1  | Block 2  | Block 3  |
+----------+----------+----------+----------+
    |           |           |           |
    v           v           v           v
+-------------------------------------------+
|           Page Cache (RAM)                |
|  +--------+--------+--------+--------+   |
|  | Page 0 | Page 1 | Page 2 | Page 3 |   |
|  | (cache)| (cache)| (cache)| (cache)|   |
|  +--------+--------+--------+--------+   |
+-------------------------------------------+

Read("file", offset=0, len=4096):
  1. Check page cache -> miss (first access)
  2. Read block 0 from disk -> store in page cache
  3. Copy to user buffer
  Next read("file", offset=0, len=4096):
  1. Check page cache -> hit!
  2. Copy from cache to user buffer (no disk I/O)
```

## Cache Reads from Disk

The page cache serves as a read-ahead buffer for file data.

```
Read Path:
                                    Page Cache
Process                              +---------+
  |                                    | Page A  | <-- cached
  +--read(file, 0, 4096)-->          | Page B  | <-- cached
  |    |                              | Page C  | <-- not cached
  |    +--cache hit?--yes------------>|         |
  |    |                              +---------+
  |    no
  |    |
  |    +--submit I/O to disk
  |    |
  v    v
+-------------------+
| Block Device (SSD) |
+-------------------+

Read-ahead:
- When sequential access detected, kernel reads ahead
- Prefetches upcoming blocks into page cache
- Reduces future disk I/O
- Configurable via /sys/block/<dev>/queue/read_ahead_kb
```

### Readahead Configuration

```bash
# Check current readahead setting (in KB)
cat /sys/block/sda/queue/read_ahead_kb
# Default: 128 KB

# Set readahead (e.g., for sequential workloads)
echo 2048 > /sys/block/sda/queue/read_ahead_kb  # 2 MB

# Disable readahead (random I/O workloads)
echo 0 > /sys/block/sda/queue/read_ahead_kb
```

## Write-Back Caching

Write-back caching delays writing modified data to disk, batching writes for
efficiency. Modified pages in the page cache are called **dirty pages**.

```
Write Path:
Process
  |
  +--write(file, data, len)
  |    |
  |    v
  |   Page Cache
  |    |   +---------+
  |    +-->| Page A  | <-- marked dirty (modified in cache)
  |        +---------+     NOT written to disk yet
  |        | Page B  |
  |        +---------+
  |
  |   Later, kernel flusher writes dirty pages to disk
  |
  v
+-------------------+
| Block Device       |
+-------------------+

Benefits:
- Multiple writes to same page coalesced
- Sequential writes batched
- Write latency reduced (just write to RAM)
- Disk I/O scheduled optimally
```

### Dirty Page Lifecycle

```
Clean Page                    Dirty Page                    Flushed
+---------+    write()        +---------+    flush/sync    +---------+
| Data A  |  ----------->   | Data A' |  ----------->   | Data A' |
| (clean) |                  | (dirty) |                  | (clean) |
+---------+                  +---------+                  +---------+
  Readable                     Modified in RAM              Written to disk
  In sync with disk            Marked dirty                 No longer dirty
```

## Buffer Cache

The **buffer cache** caches block device metadata (superblocks, inode tables,
journal blocks). It overlaps with page cache in modern Linux but is distinct
historically.

```
Buffer Cache vs Page Cache:

Page Cache:
  - Caches file data (pages)
  - Managed as struct page
  - Used for file-backed I/O

Buffer Cache:
  - Caches block device metadata
  - Managed as struct buffer_head
  - Used for raw block device I/O
  - Historically separate, now unified with page cache

In modern Linux (2.4+):
  Buffer cache IS the page cache for block device metadata
  Both report in /proc/meminfo:
  - Cached = page cache (file-backed)
  - Buffers = block device metadata cache
```

```bash
# View buffer cache usage
grep -E "^Buffers|^Cached" /proc/meminfo

# View buffer cache per device
cat /proc/diskstats
```

## Dirty Pages

Dirty pages are modified pages in the page cache that have not yet been
written to disk.

```bash
# View dirty page statistics
grep -E "^Dirty|^Writeback" /proc/meminfo

# Example output:
Dirty:             12348 kB     # Pages waiting to be flushed
Writeback:          2048 kB     # Pages currently being written to disk
WritebackTmp:          0 kB     # Memory used by FUSE for temporary writeback
```

### Dirty Page Statistics

```bash
# Real-time dirty page counters
cat /proc/vmstat | grep -E "nr_dirty|nr_writeback|nr_written"

# Per-device dirty page stats
cat /proc/diskstats | awk '{print $3, $10}'  # device, writes completed

# Detailed dirty page breakdown
cat /proc/vmstat | grep dirty
```

### Dirty Page Behavior

```
Process writes data:
  |
  v
Page Cache (dirty page created)
  |
  v
Kernel flusher (pdflush/flush threads) periodically writes to disk

Flush triggers:
1. Dirty page count exceeds vm.dirty_ratio (default: 20% of RAM)
2. Dirty page age exceeds vm.dirty_expire_centisecs (default: 3000 = 30 sec)
3. Explicit sync/fsync/msync call
4. Memory pressure (reclaim needs clean pages)
5. Filesystem freeze/unmount
```

## vm.dirty_ratio and Related Tunables

```bash
# View all dirty page tunables
sysctl -a | grep dirty

# Or:
cat /proc/sys/vm/dirty_ratio
cat /proc/sys/vm/dirty_background_ratio
cat /proc/sys/vm/dirty_expire_centisecs
cat /proc/sys/vm/dirty_writeback_centisecs
```

### Key Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `vm.dirty_ratio` | 20 (%) | Percentage of total RAM that can be dirty before processes block on writes |
| `vm.dirty_background_ratio` | 10 (%) | Percentage of total RAM that triggers background writeback |
| `vm.dirty_expire_centisecs` | 3000 (30s) | Time after which dirty pages are eligible for writeback |
| `vm.dirty_writeback_centisecs` | 500 (5s) | Interval for flusher threads to wake up and write dirty pages |
| `vm.dirty_bytes` | 0 (disabled) | Absolute limit of dirty pages (alternative to dirty_ratio) |
| `vm.dirty_background_bytes` | 0 (disabled) | Absolute background threshold (alternative to dirty_background_ratio) |

### Tuning Scenarios

```bash
# Database workload: minimize dirty page buildup
sysctl -w vm.dirty_ratio=5
sysctl -w vm.dirty_background_ratio=2
sysctl -w vm.dirty_expire_centisecs=500

# Streaming write workload: allow more batching
sysctl -w vm.dirty_ratio=40
sysctl -w vm.dirty_background_ratio=20
sysctl -w vm.dirty_expire_centisecs=6000

# Real-time / low-latency: strict limits
sysctl -w vm.dirty_ratio=1
sysctl -w vm.dirty_background_ratio=1
sysctl -w vm.dirty_expire_centisecs=100

# Persistent changes: add to /etc/sysctl.conf
# vm.dirty_ratio = 5
# vm.dirty_background_ratio = 2
```

### dirty_ratio vs dirty_bytes

```
dirty_ratio (percentage):
  - Relative to total RAM
  - Scales with system size
  - Default: 20%

dirty_bytes (absolute):
  - Fixed byte limit
  - For systems with known RAM size
  - Example: 512 MB limit
  - Set via: sysctl -w vm.dirty_bytes=536870912

Only one should be set at a time.
If both set, the one with lower threshold takes precedence.
```

## sync, fsync, msync

These system calls control when dirty data reaches persistent storage.

### sync()

```c
#include <unistd.h>

void sync(void);
// Schedules (but may not complete) all dirty I/O for ALL filesystems
// Returns immediately - actual write may happen later
// sync() is equivalent to: syncfs(fd) for all mounted filesystems

int syncfs(int fd);
// Syncs only the filesystem containing fd
// More targeted than sync()
```

### fsync()

```c
#include <unistd.h>

int fsync(int fd);
// Synchronizes ALL dirty data AND metadata for file fd to disk
// Blocks until write is complete
// Guarantees: data, metadata, and file integrity on disk

int fdatasync(int fd);
// Like fsync but only flushes DATA (not metadata like mtime)
// Faster when file size didn't change
```

### msync()

```c
#include <sys/mman.h>

int msync(void *addr, size_t length, int flags);
// Syncs memory-mapped file region to disk
// flags: MS_SYNC (blocking) or MS_ASYNC (non-blocking)
// Also: MS_INVALIDATE (invalidate cached copies)

// Example:
char *map = mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
map[0] = 'x';  // modifies page cache
msync(map, size, MS_SYNC);  // ensure write reaches disk
```

### Comparison

| Call | Scope | Metadata | Blocks | Use Case |
|------|-------|----------|--------|----------|
| `sync()` | All filesystems | Yes | No | Periodic full sync |
| `syncfs(fd)` | Single filesystem | Yes | No | Filesystem-specific sync |
| `fsync(fd)` | Single file | Yes | Yes | Database durability |
| `fdatasync(fd)` | Single file | No | Yes | Log files (fast) |
| `msync(addr,len,flags)` | mmap region | Yes | Optional | mmap durability |

## Page Cache in /proc/meminfo

```bash
cat /proc/meminfo
```

| Field | Description | Calculation |
|-------|-------------|-------------|
| `Cached` | Page cache for file-backed pages | sum of all file page cache |
| `Active(file)` | Recently used file pages | likely to be accessed again |
| `Inactive(file)` | Less recently used file pages | candidate for reclaim |
| `Buffers` | Block device buffer cache | metadata cache |
| `Dirty` | Modified pages not yet written | waiting for flush |
| `Writeback` | Pages currently being written | I/O in progress |
| `Mapped` | Pages mapped into user space | shared libraries, mmap'd files |
| `Shmem` | Shared memory pages | tmpfs, POSIX shm, SysV shm |
| `SReclaimable` | Reclaimable slab memory | dentry/inode caches |

### Example Analysis

```
$ cat /proc/meminfo
MemTotal:       16384000 kB
MemFree:         2048000 kB
MemAvailable:   10240000 kB
Buffers:          512000 kB    <-- Block device metadata cache
Cached:          8192000 kB    <-- File page cache
SwapCached:            0 kB
Dirty:             12288 kB    <-- Modified, not yet written
Writeback:              0 kB   <-- Nothing currently being written
Active(file):    4096000 kB    <-- Recently accessed file pages
Inactive(file):  4096000 kB    <-- Less recently accessed
Mapped:          1024000 kB    <-- Pages in use by processes
Shmem:            256000 kB    <-- tmpfs usage

Analysis:
- Cached (8 GB) = healthy page cache for file I/O
- Dirty (12 MB) = low dirty pages, good
- Inactive(file) = 4 GB eligible for reclaim under pressure
- Active(file) = 4 GB recently used, keep in cache
```

### Monitoring Page Cache Effectiveness

```bash
# Page cache hit rate (via perf)
perf stat -e cache-references,cache-misses ./my_program

# Per-file page cache usage (via fincore)
fincore /path/to/file    # requires util-linux

# Page cache pressure indicators
cat /proc/vmstat | grep -E "pgpgin|pgpgout|pswpin|pswpout"
# pgpgin:  pages read from disk (page cache misses)
# pgpgout: pages written to disk
# pswpin:  pages swapped in
# pswpout: pages swapped out
```

## See Also

- [01-memory-overview.md](01-memory-overview.md) - Memory statistics and /proc/meminfo
- [05-mmap.md](05-mmap.md) - Memory-mapped files
- [07-swap.md](07-swap.md) - Swap mechanism
- [09-memory-workflow.md](09-memory-workflow.md) - Complete memory lifecycle
