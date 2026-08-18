# 01 - Memory Overview

## Physical Memory (RAM)

Random Access Memory (RAM) is the primary volatile storage used by the CPU to hold
instructions and data during execution. Unlike disk storage, RAM provides
nanosecond-level access times but loses its contents when power is removed.

```
+------------------------------------------------------+
|                    Physical Memory                    |
|                                                      |
|  +----------+ +----------+ +----------+ +----------+ |
|  |   Bank 0 | |   Bank 1 | |   Bank 2 | |   Bank 3 | |
|  +----------+ +----------+ +----------+ +----------+ |
|                                                      |
|  Each bank contains DRAM chips organized in ranks     |
|  and rows/columns accessed via a memory controller    |
+------------------------------------------------------+
```

Key characteristics:

- **Volatile** - data lost on power loss
- **Byte-addressable** - CPU can address individual bytes
- **Random access** - any location takes the same time to access
- **Latency** - typically 50-100 nanoseconds (DDR4/DDR5)
- **Bandwidth** - measured in GB/s (dual/quad channel configurations)

## Memory Hierarchy

The memory hierarchy balances speed, capacity, and cost:

```
                    +--------+
                    |  CPU   |  <-- Registers (sub-ns)
                    +--------+
                        |
                    +--------+
                    |  L1    |  <-- 32-64 KB per core (~1 ns)
                    | Cache  |
                    +--------+
                        |
                    +--------+
                    |  L2    |  <-- 256 KB - 1 MB per core (~3-10 ns)
                    | Cache  |
                    +--------+
                        |
                    +--------+
                    |  L3    |  <-- 2-64 MB shared (~10-30 ns)
                    | Cache  |
                    +--------+
                        |
                    +--------+
                    |  RAM   |  <-- GB range (~50-100 ns)
                    +--------+
                        |
                    +--------+
                    |  SSD/  |  <-- TB range (~100 us - 1 ms)
                    |  HDD   |
                    +--------+
```

| Level | Typical Size | Latency | Cost/GB | Role |
|-------|-------------|---------|---------|------|
| Registers | < 1 KB | < 1 ns | N/A | CPU internal |
| L1 Cache | 32-64 KB | ~1 ns | Highest | Hot data/instructions |
| L2 Cache | 256 KB-1 MB | ~3-10 ns | High | Warm data |
| L3 Cache | 2-64 MB | ~10-30 ns | Moderate | Shared across cores |
| RAM | 4-512+ GB | ~50-100 ns | Moderate | Working set |
| Disk (SSD) | 1-8+ TB | ~100 us | Low | Persistent storage |
| Disk (HDD) | 4-20+ TB | ~5-10 ms | Lowest | Bulk storage |

## How Linux Views Memory

Linux abstracts physical hardware into a unified virtual address space. The kernel
maintains data structures to track every physical page frame, whether it is free,
used by kernel, or allocated to a process.

Key concepts:

- **Page frame** - a fixed-size block of physical memory (typically 4 KB)
- **Zone** - physical memory divided into zones (DMA, DMA32, Normal, HighMem)
- **Node** - in NUMA systems, each NUMA node has its own memory
- **Buddy allocator** - manages free pages in power-of-two blocks
- **Slab allocator** - handles small kernel object allocations

```
Physical Memory Layout (simplified):

+-------------------+ 0xFFFFFFFFFFFFFFFF (top of address space)
|                   |
|    Kernel Space   |  <-- Kernel code, modules, kernel heap
|                   |
+-------------------+ varies by arch
|                   |
|    User Space     |  <-- Process code, data, heap, stack
|                   |
+-------------------+ 0x0000000000000000
```

## /proc/meminfo Fields Explained

`/proc/meminfo` is the primary interface to view system memory statistics.

```bash
cat /proc/meminfo
```

| Field | Description |
|-------|-------------|
| `MemTotal` | Total usable physical RAM (excluding reserved kernel memory) |
| `MemFree` | Completely unused physical RAM |
| `MemAvailable` | Estimated memory available for starting new applications (without swapping) |
| `Buffers` | Raw block device buffer cache (metadata in transit) |
| `Cached` | Page cache for file-backed pages |
| `SwapCached` | Memory that was swapped out and swapped back in (still in swap) |
| `Active` | Recently used memory (not reclaimed) |
| `Inactive` | Memory not recently used (candidate for reclaim) |
| `Active(anon)` | Active anonymous memory (heap, stack, mmap private) |
| `Inactive(anon)` | Inactive anonymous memory |
| `Active(file)` | Active file-backed pages (page cache) |
| `Inactive(file)` | Inactive file-backed pages |
| `Unevictable` | Memory locked by mlock() or other mechanisms |
| `Mlocked` | Memory locked via mlock() system calls |
| `SwapTotal` | Total swap space available |
| `SwapFree` | Swap space not in use |
| `Dirty` | Pages waiting to be written to disk |
| `Writeback` | Pages actively being written to disk |
| `AnonPages` | Non-file-backed pages mapped into user-space (anonymous pages) |
| `Mapped` | Pages mapped into user-space (file-backed) |
| `Shmem` | Shared memory (tmpfs, SysV shared memory, POSIX shm) |
| `KReclaimable` | Kernel allocations that can be reclaimed (slab caches) |
| `Slab` | Kernel slab allocator metadata |
| `SReclaimable` | Reclaimable slab memory (dentry/inode caches) |
| `SUnreclaim` | Unreclaimable slab memory |
| `KernelStack` | Kernel stack for each task |
| `PageTables` | Memory used for page table entries |
| `VmallocTotal` | Total vmalloc address space |
| `VmallocUsed` | Amount of vmalloc used |
| `CmaTotal` | Contiguous Memory Allocator total |
| `CmaFree` | CMA pages free |
| `HugePages_Total` | Total huge pages reserved |
| `HugePages_Free` | Huge pages not yet allocated |
| `Hugepagesize` | Size of each huge page (default 2048 kB on x86_64) |

## Memory Statistics

### Key Formulas

```
Available Memory = MemFree + Buffers + Cached + SReclaimable - (sum of low watermark)

Used Memory      = MemTotal - MemFree - Buffers - Cached

Memory Usage %   = (Used Memory / MemTotal) * 100
```

### Memory Pressure Indicators

```
Low memory:                        High memory:
+-------------------+              +-------------------+
| MemAvailable low  |              | MemAvailable high |
| High swap usage   |              | Low swap usage    |
| Low/inactive cache|              | Healthy cache     |
| OOM kills active  |              | No OOM events     |
+-------------------+              +-------------------+
```

## The `free` Command

`free` is the most common tool for quick memory inspection.

```bash
free
```

Output example:

```
              total        used        free      shared  buff/cache   available
Mem:          15Gi       3.2Gi       8.1Gi       256Mi       4.1Gi        11Gi
Swap:         2.0Gi          0B       2.0Gi
```

### Column Meanings

| Column | Description |
|--------|-------------|
| `total` | Total physical RAM available |
| `used` | Memory currently in use (active allocations) |
| `free` | Completely unused memory |
| `shared` | Memory used by tmpfs (shmem) |
| `buff/cache` | Buffers + page cache (reclaimable) |
| `available` | Estimated memory available for new allocations |

### Common Options

```bash
# Human-readable (MB/GB)
free -h

# Wide output (shows more detail)
free -w -h
              total        used        free      shared     buffers       cache   available
Mem:           15Gi       3.2Gi       8.1Gi       256Mi       200Mi       3.9Gi        11Gi
Swap:         2.0Gi          0B       2.0Gi

# Repeat every 2 seconds, 5 times
free -h -s 2 -c 5

# Show in bytes (default)
free -b

# Show in kibibytes
free -k

# Show in mebibytes
free -m
```

### Interpreting `free` Output

```
Consider this scenario:

              total        used        free      shared  buff/cache   available
Mem:           16Gi       2.0Gi       1.0Gi       100Mi      13.0Gi       13.5Gi
Swap:         4.0Gi          0B       4.0Gi

Analysis:
- MemFree (1.0 GiB) looks low - BUT this is normal on Linux
- Buff/cache (13.0 GiB) is high - this is reclaimed page cache, not wasted
- Available (13.5 GiB) is the real indicator of available memory
- SwapFree equals SwapTotal - no memory pressure

Linux aggressively uses free memory for caching. High buff/cache with
high available means the system is healthy.
```

### Using `free` for Troubleshooting

```bash
# Check if system is under memory pressure
free -h | awk '/^Mem:/{print "Available:", $7, "/ Total:", $1}'

# Check swap usage percentage
free | awk '/^Swap:/{if($2>0) printf "Swap usage: %.1f%%\n", ($3/$2)*100; else print "No swap"}'

# Monitor memory over time
while true; do
    echo "$(date +%H:%M:%S) $(free -h | awk '/^Mem:/{print "Avail:", $7}')"
    sleep 5
done
```

## Additional Memory Tools

```bash
# /proc/meminfo quick check
grep -E "MemTotal|MemAvailable|SwapTotal|SwapFree" /proc/meminfo

# vmstat - virtual memory statistics
vmstat -s    # summary
vmstat 1     # real-time (1 second intervals)

# Top processes by memory
ps aux --sort=-%mem | head -10

# Detailed memory map of a process
pmap -x <pid>

# Slab allocator info
slabtop

# Per-zone memory info
cat /proc/zoneinfo
```

## See Also

- [02-virtual-memory.md](02-virtual-memory.md) - Virtual memory concepts
- [06-page-cache.md](06-page-cache.md) - Page cache internals
- [07-swap.md](07-swap.md) - Swap management
- [09-memory-workflow.md](09-memory-workflow.md) - Complete memory lifecycle
