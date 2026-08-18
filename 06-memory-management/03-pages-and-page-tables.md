# 03 - Pages and Page Tables

## Page Size

The standard page size on most Linux architectures is **4 KB (4096 bytes)**. This
is the smallest unit of memory that the MMU can map and the kernel can manage.

```
4 KB Page:
+---------------------------------------------+
| 4096 bytes = 2^12 bytes                     |
|                                              |
| Used for:                                    |
| - Most user-space memory mappings            |
| - Page cache granularity                     |
| - Page table granularity (PTE maps 1 page)   |
+---------------------------------------------+

Why 4 KB:
- Balances internal fragmentation vs. page table overhead
- Larger page  = less page table entries but more wasted space (internal fragmentation)
- Smaller page = more page table entries but less wasted space
- 4 KB is the historical sweet spot for general-purpose computing
```

### Page Size Options on x86_64

| Page Size | Usage | TLB Entries | Address Bits Used |
|-----------|-------|-------------|-------------------|
| 4 KB | Standard pages | dTLB: 64-1536 | 12 offset bits |
| 2 MB | Huge pages (PMD level) | dTLB: 32-256 | 21 offset bits |
| 1 GB | Huge pages (PUD level) | dTLB: 4-16 | 30 offset bits |

```bash
# Check supported page sizes
cat /proc/cpuinfo | grep -i "page size"

# Check huge page size
grep Hugepagesize /proc/meminfo
```

## Page Frame

A **page frame** (or **physical page**) is a fixed-size contiguous block of
physical memory. The kernel tracks every page frame with a `struct page`.

```
Physical RAM divided into page frames:

Frame 0:  [0x0000 - 0x0FFF]   Frame 1:  [0x1000 - 0x1FFF]
Frame 2:  [0x2000 - 0x2FFF]   Frame 3:  [0x3000 - 0x3FFF]
  ...                             ...
Frame N:  [0xN000 - 0xNFFF]

Each frame is tracked by struct page:
+---------------------------+
| struct page               |
| - flags (mapped, dirty...)|
| - _refcount               |
| - _mapcount               |
| - mapping (page cache)    |
| - index (offset in file)  |
| - lru (reclaim list)      |
+---------------------------+

64 bytes per page frame overhead
For 16 GB RAM: 16GB / 4KB = 4M frames * 64 bytes = 256 MB metadata
```

### Page Frame States

```
+----------+     +----------+     +----------+
|   Free   | --> | Allocated| --> | Mapped   |
| (unused) |     | (kernel) |     | (user)   |
+----------+     +----------+     +----------+
     ^                |                |
     |                v                v
     +---------- <reclaimed> <--- +----------+
                                  | Dirty    |
                                  | (dirty)  |
                                  +----------+
```

## Page Table Levels

Linux uses a multi-level page table structure. On x86_64, the standard is
4-level paging (with optional 5-level via LA57).

### Level Hierarchy

```
+-----------------------------------------------------------------------+
|                     4-Level Page Table (x86_64)                        |
+-----------------------------------------------------------------------+
|                                                                       |
|  PGD (Page Global Directory)                                          |
|  +-----------------------------------------------------------+       |
|  | Entry 0: -> PUD page 0                                   |       |
|  | Entry 1: -> NULL (not used)                              |       |
|  | Entry 2: -> PUD page 1                                   |       |
|  | ...                                                       |       |
|  | Entry 511: -> PUD page 511                               |       |
|  +-----------------------------------------------------------+       |
|       |         |                     |                              |
|       v         v                     v                              |
|  +----------+ +----------+      +----------+                         |
|  |  PUD 0   | |  PUD 1   | ...  | PUD 511  |  (Page Upper Dir)      |
|  +----------+ +----------+      +----------+                         |
|     |   |        |   |              |   |                            |
|     v   v        v   v              v   v                            |
|  +------+ +------+ +------+   +------+ +------+                      |
|  | PMD  | | PMD  | | PMD  |   | PMD  | | PMD  |  (Page Middle Dir)  |
|  +------+ +------+ +------+   +------+ +------+                      |
|     |        |        |          |        |                          |
|     v        v        v          v        v                          |
|  +------+ +------+ +------+ +------+ +------+                        |
|  | PTE  | | PTE  | | PTE  | | PTE  | | PTE  |  (Page Table Entry)   |
|  +------+ +------+ +------+ +------+ +------+                        |
|     |        |        |        |        |                            |
|     v        v        v        v        v                            |
|  PFN 0x1A3  PFN 0x7F2 ... PFN 0x4B2  PFN 0x9E1                     |
|                                                                       |
|  Each PTE -> 4 KB physical page frame                                  |
+-----------------------------------------------------------------------+
```

### Page Table Walk Cost

Each level requires a memory access. A full 4-level walk costs 4 memory
accesses (~400 ns total on modern hardware). This is why the TLB is critical.

```
TLB Hit:    ~1 ns (direct translation)
TLB Miss:   ~100 ns (4-level page walk = 4 memory accesses)

If TLB hit rate is 99%:
  Average access = 0.99 * 1ns + 0.01 * 100ns = ~2 ns

If TLB hit rate is 90%:
  Average access = 0.90 * 1ns + 0.10 * 100ns = ~11 ns
```

### Page Table Entry Format (x86_64)

```
63    12 11  9 8 7 6 5 4 3 2 1 0
+--------+--+--+-----+-+-+-+-+-+-+
| PFN    |  |G|PAT|D|A|CD|WT|U|R|P
+--------+--+--+-----+-+-+-+-+-+-+

Bits:
[63]     NX (No Execute)
[62:52]  Available for OS use
[51:12]  Physical Frame Number (PFN)
[11:9]   Available for OS use
[8]      G (Global - not flushed on TLB flush)
[7]      PAT (Page Attribute Table)
[6]      D (Dirty - page written to)
[5]      A (Accessed - page read/written)
[4]      PCD (Page Cache Disable)
[3]      PWT (Page Write-Through)
[2]      U/S (User/Supervisor - 0=kernel, 1=user)
[1]      R/W (Read/Write - 0=read-only, 1=writable)
[0]      P (Present - page in physical memory)
```

## Huge Pages

Huge pages reduce TLB pressure by mapping larger regions with fewer page table
entries.

```
Standard 4 KB pages (for 2 MB region):
+------+ +------+ +------+ ... +------+  (512 pages)
| Page | | Page | | Page |     | Page |  (512 PTE entries)
| 0    | | 1    | | 2    |     | 511  |
+------+ +------+ +------+ ... +------+  (512 TLB entries)

2 MB Huge Page (for same 2 MB region):
+--------------------------------------+
|          Huge Page (2 MB)            |  (1 PTE entry at PMD level)
|                                      |  (1 TLB entry)
+--------------------------------------+
```

### Benefits of Huge Pages

| Aspect | 4 KB Pages | 2 MB Huge Pages | 1 GB Huge Pages |
|--------|-----------|-----------------|-----------------|
| TLB entries needed (1 GB) | 262,144 | 512 | 1 |
| Page table levels | 4 | 3 (PMD leaf) | 2 (PUD leaf) |
| Page table memory (1 GB) | 2 MB | 8 KB | 16 bytes |
| TLB miss frequency | High | Low | Very low |
| Internal fragmentation | Low | Up to 2 MB | Up to 1 GB |
| Use case | General | Databases, VMs | Large contiguous I/O |

### Huge Pages Configurations

```bash
# Check huge page support
grep -i huge /proc/meminfo

# Allocate huge pages at boot (kernel parameter)
# In /etc/default/grub:
# GRUB_CMDLINE_LINUX="hugepagesz=2M hugepages=1024"
# This reserves 2 GB of RAM for huge pages

# Allocate huge pages at runtime (requires root)
echo 1024 > /proc/sys/vm/nr_hugepages

# Check allocated huge pages
cat /proc/meminfo | grep Huge
HugePages_Total:    1024
HugePages_Free:     1000
HugePages_Rsvd:      20
HugePages_Surp:       0
Hugepagesize:     2048 kB

# Disable transparent huge pages (if needed)
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```

## Transparent Huge Pages (THP)

THP automatically promotes standard pages to huge pages without explicit
application or admin intervention. The kernel manages huge page allocation
transparently.

### THP Modes

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never

# always   - kernel attempts THP for all eligible mappings
# madvise  - only for regions explicitly marked with MADV_HUGEPAGE
# never    - THP disabled entirely
```

### THP Compaction

```
THP requires contiguous physical memory for 2 MB pages.

Fragmented memory:
[F][F][U][U][F][U][U][F][F][F][U][U]  (F=Free, U=Used)
^ No contiguous 2MB block available

Compaction:
1. Move used pages to consolidate free pages
2. Create contiguous 2 MB block

[F][F][U][U][U][U][U][U][F][F][F][F]  <- Now 2 MB contiguous!
```

```bash
# Check THP stats
grep -i thp /proc/vmstat

# THP defrag settings
cat /sys/kernel/mm/transparent_hugepage/defrag
# always defer defer+madvise madvise never

# madvise: only defrag when MADV_HUGEPAGE is set
# defer: background compaction
# always: aggressive compaction
```

### THP Backing Store

```
Anonymous THP:
- Stack, heap, anonymous mmap regions
- Can be swapped as huge page (if supported by swap backend)
- THP split under memory pressure

File-backed THP:
- Read from disk as huge page
- Supported on ext4, xfs, btrfs
- Disabled by default (enable via ext4: mballoc, bigalloc)
```

### Disabling THP

```bash
# Runtime disable
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag

# Boot-time disable (kernel parameter)
# Add to /etc/default/grub:
# GRUB_CMDLINE_LINUX="transparent_hugepage=never"
```

### When to Disable THP

- Latency-sensitive applications (databases, real-time systems)
- Applications with large sparse memory patterns
- Systems with limited memory (compaction overhead)
- JVM with G1GC or ZGC (they manage huge pages internally)

### When THP Helps

- Large memory-mapped workloads
- Scientific computing with large arrays
- Applications with good memory locality
- Systems with plenty of RAM

## Summary: Page Table Operations

```
Operation                    Cost                    Mechanism
----------------------------------------------------------------
TLB Hit                      ~1 ns                   Hardware
Page Table Walk (cached)     ~10 ns                  MMU
Page Table Walk (uncached)   ~100 ns                 MMU + memory
Page Fault (minor)           ~1-10 us                Kernel allocates page
Page Fault (major)           ~5-10 ms                Disk I/O needed
THP Collapse                 ~1-10 ms                Kernel compaction
THP Split                    ~1-10 us                Kernel split
mmap + page fault            ~1-10 us                First access triggers fault
```

## See Also

- [02-virtual-memory.md](02-virtual-memory.md) - Virtual memory concepts
- [04-heap-and-stack.md](04-heap-and-stack.md) - Process memory layout
- [05-mmap.md](05-mmap.md) - Memory mapping
- [06-page-cache.md](06-page-cache.md) - Page cache usage
