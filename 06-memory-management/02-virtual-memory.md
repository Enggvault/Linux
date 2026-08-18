# 02 - Virtual Memory

## Why Virtual Memory

Virtual memory decouples the addresses used by processes from the actual physical
RAM addresses. Without virtual memory, every process would need to know the exact
physical location of its data, making multitasking, security, and memory
management impractical.

### Problems Virtual Memory Solves

```
Without Virtual Memory:
+---------------------+     +---------------------+
| Process A (physical)|     | Process B (physical)|
| Must know RAM addr  |     | Must know RAM addr  |
| No isolation        |     | No isolation        |
| Direct HW access    |     | Direct HW access    |
+---------------------+     +---------------------+
        |                           |
        +---------------------------+
                  |
          Crash in A corrupts B
          Security: no memory isolation

With Virtual Memory:
+---------------------+     +---------------------+
| Process A (virtual) |     | Process B (virtual) |
| Sees own address    |     | Sees own address    |
| Isolated from B     |     | Isolated from A     |
| Translated by MMU   |     | Translated by MMU   |
+---------------------+     +---------------------+
        |                           |
        +---------------------------+
                  |
          Each process has its own
          private virtual address space
```

Key benefits:

- **Isolation** - each process has its own address space, cannot corrupt others
- **Security** - user processes cannot access kernel memory directly
- **Flexibility** - processes can use non-contiguous physical memory seamlessly
- **Overcommit** - allocate more virtual memory than physical RAM exists
- **Memory mapping** - files can be mapped directly into address space
- **Sharing** - multiple processes can share physical pages (libraries)

## Address Translation

The CPU's Memory Management Unit (MMU) translates virtual addresses to physical
addresses on every memory access. This translation is managed by the kernel via
page tables.

```
Virtual Address                     Physical Address
+----------+----------+            +------------------+
| VPN  | Offset    |     MMU      | PFN  | Offset    |
| (page  | (within  |  --------->  | (frame| (within  |
| number)|  page)   |  translation| number)|  frame)  |
+----------+----------+            +------------------+

Translation process:
1. CPU issues virtual address
2. MMU extracts Virtual Page Number (VPN)
3. MMU looks up VPN in page table -> gets Physical Frame Number (PFN)
4. MMU combines PFN + page offset -> physical address
5. Physical memory is accessed
```

### Example (x86_64, 4-level paging)

```
Virtual Address (48 bits used):
+---+---------+---------+---------+-----------+
| 47| 46..39  | 38..30  | 29..21  | 20..12    | 11..0
+---+---------+---------+---------+-----------+
  |    PGD       PUD       PMD       PTE       Offset
  |    Index     Index     Index     Index
  |     |         |         |         |
  |     v         v         v         v
  |   Page Table Walk
  +---> PGD[CR3] -> PUD -> PMD -> PTE -> PFN + Offset -> Physical Address
```

### TLB (Translation Lookaside Buffer)

Since page table walks are expensive (multiple memory accesses), the CPU caches
recent translations in the TLB.

```
CPU Access:
+---------+
|  CPU    |---> TLB Hit?  --yes--> Physical Address (fast, ~1 ns)
+---------+         |
                    no
                    |
                    v
              Page Table Walk (slow, ~100 ns)
                    |
                    v
              TLB Fill + Physical Address

TLB characteristics:
- Fully associative or set-associative cache
- Typically 64-1536 entries per core (x86_64)
- Supports multiple page sizes (4 KB, 2 MB, 1 GB)
- TLB flush required on context switch (PCID mitigates this)
```

### TLB Management

```bash
# View TLB statistics on x86_64
perf stat -e dTLB-load-misses,dTLB-loads,iTLB-load-misses,iTLB-loads ./my_program

# View TLB misses in /proc
grep -i tlb /proc/cpuinfo
```

## Page Tables

Page tables are the kernel data structures that store virtual-to-physical
mappings. Linux uses a hierarchical (multi-level) page table structure.

### Why Multi-Level

A flat page table for a 64-bit address space would require enormous amounts of
memory just for the table itself. Multi-level page tables allow sparse
allocation - only the parts of the address space in use require page table pages.

```
Flat Page Table (wasteful):
+-----------------------------------+
| Entry 0: PFN = 0x1A3            |  Used
| Entry 1: PFN = 0x000 (invalid)  |  Wasted - entire entry
| Entry 2: PFN = 0x4B2            |  Used
| Entry 3: PFN = 0x000 (invalid)  |  Wasted
| ...                              |
| Entry 1M: PFN = 0x7C1           |  Used
+-----------------------------------+
Memory: 4 bytes * 2^47 entries = 512 GB just for the table!

Multi-Level Page Table (efficient):
+--------+
|  PGD   |  512 entries (8 bytes each = 4 KB)
+--------+
  |  v
  +-> PUD   512 entries (sparse - only valid entries point down)
       |  v
       +-> PMD   512 entries (sparse)
            |  v
            +-> PTE   512 entries (sparse - maps actual pages)
```

### x86_64 4-Level Page Table

| Level | Name | Bits | Entries | Index Bits |
|-------|------|------|---------|------------|
| 1 (top) | PGD (Page Global Directory) | 47-39 | 512 | 9 bits |
| 2 | PUD (Page Upper Directory) | 38-30 | 512 | 9 bits |
| 3 | PMD (Page Middle Directory) | 29-21 | 512 | 9 bits |
| 4 (bottom) | PTE (Page Table Entry) | 20-12 | 512 | 9 bits |
| Offset | Page Offset | 11-0 | N/A | 12 bits |

### x86_64 5-Level Page Table (LA57)

With 5-level paging, the virtual address space extends from 48 bits to 57 bits,
supporting up to 128 PiB of virtual address space.

| Level | Name | Address Bits |
|-------|------|-------------|
| PGD | P4D (Page 4th Directory) | 56-48 |
| PUD | PGD | 47-39 |
| PMD | PUD | 38-30 |
| PTE | PMD | 29-21 |
| Entry | PTE | 20-12 |
| Offset | | 11-0 |

### Page Table Entry Flags

Each PTE contains flags that control access and caching behavior:

| Flag | Bit | Description |
|------|-----|-------------|
| `_PAGE_PRESENT` | 0 | Page is present in physical memory |
| `_PAGE_RW` | 1 | Page is writable (0 = read-only) |
| `_PAGE_USER` | 2 | Page accessible from user mode |
| `_PAGE_PWT` | 3 | Page-level write-through |
| `_PAGE_PCD` | 4 | Page-level cache disable |
| `_PAGE_ACCESSED` | 5 | Page has been accessed (set by HW) |
| `_PAGE_DIRTY` | 6 | Page has been written to (set by HW) |
| `_PAGE_PAT` | 7 | Page Attribute Table index |
| `_PAGE_GLOBAL` | 8 | Global page (not flushed on TLB flush) |
| `_PAGE_NX` | 63 | No-execute bit |

## Virtual Address Space Per Process

Each process gets its own virtual address space. On x86_64 Linux:

```
Process Virtual Address Space (x86_64):

0xFFFFFFFFFFFFFFFF +-------------------+
                   |    Kernel Space    |  <-- Kernel maps here on every process
                   |   (shared)         |
0xFFFF800000000000 +-------------------+  <-- canonical lower/upper boundary
                   |                    |
                   |   User Space       |  <-- Each process has unique mappings
                   |                    |
                   |   Stack     v      |  <-- Grows downward
                   |         ...        |
                   |                    |
                   |   mmap region      |  <-- Libraries, shared memory
                   |         ...        |
                   |   Heap      ^      |  <-- Grows upward (brk/sbrk)
                   |         ...        |
                   |   BSS (uninit)     |  <-- Uninitialized globals
                   |   Data (init)      |  <-- Initialized globals
                   |   Text (code)      |  <-- Program instructions
0x0000000000400000 +-------------------+
```

### Address Space Sizes

| Architecture | User Space | Kernel Space | Total Virtual |
|-------------|-----------|-------------|---------------|
| x86_64 | 128 TiB (lower canonical) | 128 TiB (upper canonical) | 256 TiB |
| x86 (32-bit) | 3 GiB | 1 GiB | 4 GiB |
| aarch64 | 256 TiB | 256 TiB | 512 TiB |
| riscv64 | 256 TiB | 256 TiB | 512 TiB |

### Per-Process Memory Limits

```bash
# Check virtual memory limits for a process
cat /proc/<pid>/limits | grep "Virtual memory"

# ulimit settings
ulimit -v    # virtual memory (KB)
ulimit -m    # max memory size (KB) - not enforced on Linux
```

## mmap Concept

`mmap()` maps files or devices into memory, enabling file I/O via memory
operations rather than read/write system calls.

```
Traditional I/O:
  User Buffer <--read/write--> Kernel Buffer <--DMA--> Disk

mmap I/O:
  User Virtual Address <--page fault/page cache--> Physical Page <--DMA--> Disk

+-----------------------------------------+
| Process Virtual Space                    |
|                                          |
|  addr = mmap(file_fd, ...)              |
|  +--------+                             |
|  | Page 0 | <---- mapped to file block 0|
|  +--------+                             |
|  | Page 1 | <---- mapped to file block 1|
|  +--------+                             |
|  |  ...   |                             |
|  +--------+                             |
+-----------------------------------------+
            |
            | page fault / page cache
            v
+-----------------------------------------+
| Physical Pages (Page Cache)              |
|  Frame A: file block 0                   |
|  Frame B: file block 1                   |
+-----------------------------------------+
```

See [05-mmap.md](05-mmap.md) for detailed mmap usage and examples.

## Benefits Summary

### Process Isolation

```
Process A Page Table           Process B Page Table
+------------------+          +------------------+
| VA 0x400000 -> 0x1A3|       | VA 0x400000 -> 0x7F2|
| VA 0x401000 -> 0x5C1|       | VA 0x401000 -> 0x3E8|
+------------------+          +------------------+

Same virtual address in different processes maps to DIFFERENT
physical frames. Process A cannot access Process B memory.
```

### Memory Overcommit

```bash
# Check overcommit settings
cat /proc/sys/vm/overcommit_memory
# 0 = heuristic overcommit (default)
# 1 = always overcommit
# 2 = no overcommit, use swap ratio

cat /proc/sys/vm/overcommit_ratio
# Default: 50 (percentage of RAM for overcommit when mode=2)
```

### Memory-Mapped Files

```c
// mmap maps a file directly into address space
void *addr = mmap(NULL, file_size, PROT_READ, MAP_PRIVATE, fd, 0);
// Now you can read the file by accessing memory at addr
// Changes are reflected in the page cache, written back to disk
```

### Shared Memory via Mapping

```
Process A                    Process B
+-----------+                +-----------+
| VA 0x7000 |---+           | VA 0x7000 |---+
+-----------+   |           +-----------+   |
                v                           v
         +-------------------+
         | Physical Frame    |
         | (shared page)     |
         +-------------------+
```

## See Also

- [03-pages-and-page-tables.md](03-pages-and-page-tables.md) - Page table internals
- [05-mmap.md](05-mmap.md) - mmap system call details
- [04-heap-and-stack.md](04-heap-and-stack.md) - Process memory layout
- [01-memory-overview.md](01-memory-overview.md) - Physical memory basics
