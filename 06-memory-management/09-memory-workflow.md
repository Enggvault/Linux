# 09 - Memory Workflow

## Complete Memory Lifecycle

This document traces the complete lifecycle of memory in Linux, from allocation
through deallocation, covering every stage a memory page passes through.

```
===========================================================================
                    COMPLETE MEMORY WORKFLOW
===========================================================================

+-------------+     +--------------+     +--------------+
| 1. ALLOCATION| --> | 2. VIRTUAL   | --> | 3. PAGE     |
|             |     |    MAPPING    |     |    FAULT    |
+-------------+     +--------------+     +--------------+
                                               |
                                               v
+-------------+     +--------------+     +--------------+
| 6. SWAP     | <-- | 5. PAGE      | <-- | 4. PHYSICAL |
|    OUT      |     |    CACHE     |     |    ALLOC    |
+-------------+     +--------------+     +--------------+
       |                                       ^
       v                                       |
+-------------+     +--------------+     +--------------+
| 7. SWAP IN  | --> | 8. ACCESS    | --> | 9. RECLAIM  |
+-------------+     +--------------+     +--------------+
                                               |
                                               v
                                        +--------------+
                                        | 10. OOM     |
                                        |    KILLER   |
                                        +--------------+
```

## Stage 1: Allocation

When a process requests memory, it goes through the C library allocator.

```
Application calls malloc(size):
    |
    v
+-------------------+
| glibc malloc()    |
| (ptmalloc2)       |
+-------------------+
    |
    +--> size <= 128 KB:  Use thread arena (brk region)
    |       |
    |       v
    |    Allocate from free lists (bins)
    |    |
    |    +--> Free block found?  --> Return pointer
    |    |
    |    +--> No free block?     --> Expand heap via brk()/sbrk()
    |
    +--> size > 128 KB:   Use mmap()
            |
            v
         mmap(MAP_ANONYMOUS | MAP_PRIVATE)
         Directly maps into process address space
```

### Allocation Sources

| Source | Size Range | Mechanism | Speed |
|--------|-----------|-----------|-------|
| Thread arena (brk) | < 128 KB | sbrk() + free lists | Fast |
| mmap large | > 128 KB | mmap() | Moderate |
| Stack | < 8 MB | Stack pointer decrement | Very fast |
| Thread stack | 2-8 MB | mmap() with guard pages | Moderate |

## Stage 2: Virtual Mapping

The allocated memory exists only in virtual address space. No physical page
is assigned yet.

```
mmap() returns virtual address 0x7f8000000:
    |
    v
Process Page Table:
+------------------------------------------+
| Virtual Address: 0x7f8000000             |
| PTE: Present = 0 (not yet in physical)   |
| PTE: Points to "demand zero"             |
+------------------------------------------+

Virtual address is reserved but not backed by physical memory.
This is lazy allocation - physical page assigned on first access.
```

### Virtual Address Allocation

```c
// Virtual mapping created:
void *p = mmap(NULL, 4096, PROT_READ|PROT_WRITE,
               MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);
// Returns 0x7f8000000
// Virtual address space increased
// Physical RAM: NOT YET ALLOCATED
// Page table entry: PRESENT=0
```

## Stage 3: Page Fault

When the process first accesses the virtual address, a page fault occurs.

```
Process reads/writes address 0x7f8000000:
    |
    v
CPU MMU checks PTE:
    |
    v
PTE Present bit = 0  --> PAGE FAULT!
    |
    v
CPU traps to kernel (page fault handler)
    |
    v
Kernel identifies fault type:
    |
    +-- Demand Zero Fault: anonymous page, zero-fill
    |   (e.g., new malloc'd memory)
    |
    +-- Demand File Fault: file-backed page, read from disk
    |   (e.g., mmap'd file, shared library)
    |
    +-- Minor Fault: page available in page cache, just map it
    |
    +-- Major Fault: page not in cache, must read from disk
```

### Page Fault Types

| Type | Description | Latency | Example |
|------|-------------|---------|---------|
| Minor (demand zero) | Allocate zero page, no I/O | ~1-10 us | First malloc access |
| Minor (demand file) | Map existing page cache page | ~1-10 us | mmap'd file in cache |
| Major (demand file) | Read from disk into page cache | ~5-10 ms | mmap'd file not in cache |
| Minor (COW) | Copy-on-write page | ~1-10 us | After fork() |
| Protection fault | Change page permissions | ~1-10 us | JIT, mprotect |

## Stage 4: Physical Page Allocation

The kernel allocates a physical page frame for the virtual address.

```
Page Fault Handler:
    |
    v
Kernel calls __alloc_pages()
    |
    v
Buddy Allocator:
    |
    +-- Check zone (DMA, DMA32, Normal, HighMem)
    |
    +-- Find free page frame of order 0 (4 KB)
    |   |
    |   +--> Free page available? --> Allocate and return
    |   |
    |   +--> No free page? --> Try higher order (2^n pages)
    |   |                        |
    |   |                        +--> Split larger block
    |   |
    |   +--> Still no? --> Direct reclaim (shrink caches)
    |   |                     |
    |   |                     +--> Evict page cache
    |   |                     +--> Swap out pages
    |   |
    |   +--> Still no? --> kswapd (background reclaim)
    |   |                     |
    |   |                     +--> Asynchronous reclaim
    |   |
    |   +--> Still no? --> OOM Killer
    |
    v
Physical page frame allocated
PTE updated: Present=1, PFN set
```

### Physical Page Allocation Flow

```
Buddy Allocator Request (4 KB page):

Memory Zones:
+----------+----------+----------+----------+
| Zone DMA| Zone DMA32| Zone Normal| Zone HighMem|
| (0-16 MB)| (0-4 GB)| (4 GB+) | (if needed)|
+----------+----------+----------+----------+
                   |
                   v
            Free Area Array:
            Order 0: [F][F][U][F][U][F][F][F][U]  (4 KB pages)
            Order 1: [F][U][U][F][U][F]            (8 KB blocks)
            Order 2: [U][F]                        (16 KB blocks)
            Order 3: [F]                           (32 KB blocks)
                   |
                   v
            Find free order-0 page
                   |
                   v
            Page frame allocated (PFN 0x1A3)
```

## Stage 5: Page Cache

File-backed pages are stored in the page cache, enabling fast repeated access.

```
File Read (e.g., reading libc.so):
    |
    v
First access (page fault):
    |
    v
Read from disk --> Store in page cache
    |
    v
+------------------------------------------+
| Page Cache                               |
| +--------+ +--------+ +--------+         |
| | Page 0 | | Page 1 | | Page 2 |         |
| | (cached)| (cached)| (cached)|         |
| +--------+ +--------+ +--------+         |
+------------------------------------------+

Subsequent reads: served from page cache (no disk I/O)

Page Cache Eviction (under memory pressure):
    |
    v
LRU (Least Recently Used) algorithm selects pages:
    |
    +-- Active list: recently used pages (not evicted first)
    +-- Inactive list: less recently used (eviction candidates)
    |
    v
Inactive pages evicted:
    |
    +-- Clean pages: just free the frame
    +-- Dirty pages: write to disk first, then free
```

## Stage 6: Swap Out

When physical memory is full and more pages need to be freed.

```
Swap Out Decision:
    |
    v
Memory pressure threshold reached
    |
    v
Kernel pageout daemon (kswapd) or direct reclaim:
    |
    v
Select anonymous pages (not file-backed) to swap:
    |
    v
Write page to swap device:
    |
    +-- Compress page (if zswap enabled)
    +-- Write to swap partition/file
    +-- Update PTE: Present=0, swap entry set
    +-- Free physical page frame
    |
    v
Physical frame freed for reuse

Swap Out Flow:
  RAM Page (anonymous) --> Compress --> zswap pool
                                   |
                                   +--> If pool full --> Write to disk swap
```

## Stage 7: Swap In

When a swapped-out page is accessed again.

```
Process accesses swapped-out address:
    |
    v
Page fault (PTE Present=0, swap entry present)
    |
    v
Kernel identifies: page is in swap
    |
    v
Read page from swap device:
    |
    +-- zswap hit? --> Decompress from zswap pool (fast)
    +-- zram hit?  --> Decompress from zram (fast)
    +-- Disk swap? --> Read from disk (slow)
    |
    v
Page restored to physical memory
PTE updated: Present=1, swap entry cleared
TLB updated
```

## Stage 8: Access

Normal memory access after page is in physical memory.

```
CPU Accesses Virtual Address:
    |
    v
TLB lookup:
    |
    +-- TLB Hit:  Physical address obtained (~1 ns)
    |   |
    |   v
    |   Memory access completes
    |
    +-- TLB Miss: Page table walk
        |
        v
    4-level page walk (PGD -> PUD -> PMD -> PTE)
        |
        v
    PTE found: Present=1
        |
        v
    Physical address obtained
        |
        v
    TLB filled with translation
        |
        v
    Memory access completes
```

### Access Patterns and Performance

```
Access Type          TLB Miss Rate    Page Fault Rate    Performance
-----------          -------------    ---------------    -----------
Sequential           Very low         None (after warm)  Excellent
Random (in cache)    Low              None               Good
Random (sparse)      High             Some (cold)        Moderate
Cold start           100%             High               Poor

Optimization:
- Sequential access: good locality, TLB-friendly
- Prefetch: reduce TLB misses
- Huge pages: fewer TLB entries needed
- NUMA-aware allocation: reduce remote memory access
```

## Stage 9: Reclaim

The kernel reclaims memory when under pressure.

```
Memory Reclaim Hierarchy:

Level 1: Page Cache Reclaim
    |
    v
Shrink inactive file pages:
    +-- Clean pages: free immediately
    +-- Dirty pages: write back, then free
    +-- Mapped pages: unmap, then free
    |
    v
Level 2: Anonymous Page Reclaim (Swap)
    |
    v
Swap out anonymous pages:
    +-- Select LRU anonymous pages
    +-- Write to swap
    +-- Free physical frames
    |
    v
Level 3: Slab Reclaim
    |
    v
Reclaim kernel caches:
    +-- Dentry cache (path lookups)
    +-- Inode cache (metadata)
    +-- Other reclaimable slab objects
    |
    v
Level 4: Compaction
    |
    v
Defragment memory:
    +-- Move pages to create contiguous free blocks
    +-- Enable huge page allocation
    |
    v
Level 5: OOM Killer (see Stage 10)
```

### Reclaim Triggers

```bash
# View reclaim statistics
cat /proc/vmstat | grep -E "pgscan|pgsteal|pgfault|pgmajfault"

# pgscan: pages scanned for reclaim
# pgsteal: pages reclaimed
# pgfault: total page faults (minor + major)
# pgmajfault: major page faults (disk I/O required)
```

## Stage 10: OOM Killer

When all reclaim efforts fail, the OOM killer activates.

```
OOM Killer Activation:
    |
    v
All reclaim exhausted:
    +-- Page cache: minimal (can't evict essential pages)
    +-- Swap: full
    +-- Slab: irreclaimable
    +-- Compaction: failed
    |
    v
OOM killer selects victim:
    +-- Calculate oom_score for all processes
    +-- Highest score = victim
    +-- Consider oom_score_adj
    |
    v
Send SIGKILL to victim:
    +-- Process terminated
    +-- Memory freed
    +-- System continues
```

## Comprehensive ASCII Workflow Diagram

```
+========================================================================+
|                    COMPLETE MEMORY LIFECYCLE                            |
+========================================================================+

 Application Layer:
 +--------------------------------------------------------------------+
 |  malloc() / mmap() / stack push                                    |
 +--------------------------------------------------------------------+
          |
          v
 glibc / C Library:
 +--------------------------------------------------------------------+
 |  Arena management, free lists, mmap for large allocations          |
 +--------------------------------------------------------------------+
          |
          v
 Virtual Memory (mm_struct, VMA):
 +--------------------------------------------------------------------+
 |  mmap regions, brk region, stack, shared libraries                |
 |  Page tables created (lazy - not yet physical)                    |
 +--------------------------------------------------------------------+
          |
          v
 CPU / MMU:
 +--------------------------------------------------------------------+
 |  Virtual Address --> TLB --> Page Table Walk --> Physical Address   |
 +--------------------------------------------------------------------+
          |
     Page Fault?
          |
     yes/ +----- no: access completes (~1 ns with TLB hit)
          |
          v
 Kernel Page Fault Handler:
 +--------------------------------------------------------------------+
 |  __handle_mm_fault()                                               |
 |    -> __alloc_pages() for physical frame                           |
 |    -> Update page table entry (Present=1, PFN set)                |
 |    -> Update TLB                                                    |
 +--------------------------------------------------------------------+
          |
          v
 Physical Memory (Page Allocator):
 +--------------------------------------------------------------------+
 |  Buddy Allocator: free pages in power-of-2 blocks                 |
 |  Slab Allocator: kernel objects (task_struct, inode, etc.)        |
 |  Zones: DMA, DMA32, Normal                                        |
 +--------------------------------------------------------------------+
          |
          v
 Page Cache (for file-backed pages):
 +--------------------------------------------------------------------+
 |  LRU lists: Active (recent) | Inactive (eviction candidates)      |
 |  Dirty tracking, writeback, buffer cache                          |
 +--------------------------------------------------------------------+
          |
     Memory Pressure?
          |
     yes/ +----- no: memory access continues
          |
          v
 Reclaim:
 +--------------------------------------------------------------------+
 |  Level 1: Evict clean page cache pages                             |
 |  Level 2: Evict dirty pages (write back to disk)                   |
 |  Level 3: Swap out anonymous pages                                 |
 |  Level 4: Reclaim slab (dentry/inode cache)                       |
 |  Level 5: Compact memory                                           |
 +--------------------------------------------------------------------+
          |
     Still cannot allocate?
          |
     yes/ +----- no: allocation succeeds
          |
          v
 OOM Killer:
 +--------------------------------------------------------------------+
 |  Select victim (highest oom_score)                                 |
 |  SIGKILL victim                                                    |
 |  OOM Reaper reclaims memory immediately                            |
 |  System recovers                                                   |
 +--------------------------------------------------------------------+

 Swap Path:
 +--------------------------------------------------------------------+
 |  Page --> Compress (zswap/zram) --> Write to swap device          |
 |  On access: Read from swap --> Decompress --> Restore to RAM       |
 +--------------------------------------------------------------------+
```

## Memory Troubleshooting Tools Comparison

| Tool | Purpose | Scope | Real-time | Detail Level |
|------|---------|-------|-----------|--------------|
| `free` | Quick memory summary | System | No | Low |
| `top` / `htop` | Process memory + CPU | System | Yes | Medium |
| `vmstat` | Virtual memory statistics | System | Yes | Medium |
| `/proc/meminfo` | Detailed memory breakdown | System | No | High |
| `slabtop` | Kernel slab allocator | System | Yes | High |
| `pmap` | Process memory map | Per-process | No | High |
| `/proc/<pid>/smaps` | Detailed per-mapping stats | Per-process | No | Very High |
| `perf` | Hardware counters (TLB, cache) | Per-program | Yes | Very High |
| `valgrind` | Memory leak detection | Per-program | No | Very High |
| `mtrace` | malloc/free tracing | Per-program | No | High |
| `strace` | System call tracing | Per-program | Yes | Medium |
| `/proc/<pid>/status` | Process status (RSS, Vm*) | Per-process | No | Medium |
| `smem` | RSS/PSS/USS memory stats | System | No | Medium |
| `fincore` | Per-file page cache usage | Per-file | No | High |
| `cgroup` stats | Per-cgroup memory | Per-cgroup | No | High |
| `dmesg` | Kernel messages (OOM, etc.) | System | No | Medium |

### Tool Selection Guide

```
"Which tool should I use?"

Quick system overview:
  free -h
  vmstat 1

Find memory-hungry process:
  ps aux --sort=-%mem | head -10
  top (press M to sort by memory)

Detailed process memory:
  pmap -x <pid>
  cat /proc/<pid>/smaps

Memory leak detection:
  valgrind --tool=memcheck ./program
  mtrace ./program

TLB/cache performance:
  perf stat -e dTLB-load-misses,iTLB-load-misses ./program

Kernel memory (slab):
  slabtop -o

OOM investigation:
  dmesg | grep -i oom
  journalctl -k | grep -i oom

Cgroup memory:
  cat /sys/fs/cgroup/<group>/memory.current
  cat /sys/fs/cgroup/<group>/memory.stat

File page cache:
  fincore /path/to/file
  cat /proc/meminfo | grep -E "Cached|Buffers"
```

### Performance Analysis Workflow

```
1. Identify problem:
   free -h                    # Check available memory
   vmstat 1                   # Check si/so (swap I/O)
   dmesg | grep -i oom        # Check for OOM kills

2. Find culprit:
   ps aux --sort=-%mem        # Top memory consumers
   cat /proc/<pid>/status     # Detailed process memory

3. Analyze behavior:
   cat /proc/<pid>/smaps      # Memory mapping details
   perf stat -e page-faults ./program  # Page fault rate
   strace -e mmap,mprotect ./program   # Memory syscalls

4. Optimize:
   - Reduce memory usage
   - Tune swappiness
   - Adjust oom_score_adj
   - Configure cgroup limits
   - Use huge pages if appropriate
   - Fix memory leaks
```

## See Also

- [01-memory-overview.md](01-memory-overview.md) - Physical memory and statistics
- [02-virtual-memory.md](02-virtual-memory.md) - Virtual memory system
- [03-pages-and-page-tables.md](03-pages-and-page-tables.md) - Page table internals
- [04-heap-and-stack.md](04-heap-and-stack.md) - Process memory layout
- [05-mmap.md](05-mmap.md) - Memory mapping
- [06-page-cache.md](06-page-cache.md) - Page cache
- [07-swap.md](07-swap.md) - Swap mechanism
- [08-oom-killer.md](08-oom-killer.md) - OOM killer
