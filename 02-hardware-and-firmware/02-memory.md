# Memory

Memory is the working storage for data and instructions. Linux manages both physical RAM and virtual memory, providing each process with its own isolated address space.

## RAM Types

### DRAM (Dynamic RAM)

| Type | Speed | Voltage | Description |
|------|-------|---------|-------------|
| DDR3 | 800–2133 MHz | 1.5V | Legacy, still in use |
| DDR4 | 2133–3200 MHz | 1.2V | Current mainstream |
| DDR5 | 3200–6400+ MHz | 1.1V | Latest generation |
| LPDDR5 | 3200–6400 MHz | 1.05V | Mobile/laptop low power |

- Stores each bit in a capacitor + transistor
- Must be refreshed thousands of times per second
- High density, lower cost per bit

### SRAM (Static RAM)

| Property | Details |
|----------|---------|
| Speed | ~1 ns access time |
| Density | Low (6 transistors per bit) |
| Cost | High |
| Usage | CPU caches (L1, L2, L3) |
| Refresh | Not required |

### Memory Hierarchy

```
        ┌─────────────────────────────────────────────────┐
        │                  CPU Registers                  │
        │              (sub-nanosecond access)            │
        └──────────────────────┬──────────────────────────┘
                               │
        ┌──────────────────────▼──────────────────────────┐
        │                    L1 Cache                     │
        │                (32-128 KB, ~1 ns)               │
        └──────────────────────┬──────────────────────────┘
                               │
        ┌──────────────────────▼──────────────────────────┐
        │                    L2 Cache                     │
        │              (256 KB-1 MB, ~4 ns)               │
        └──────────────────────┬──────────────────────────┘
                               │
        ┌──────────────────────▼──────────────────────────┐
        │                    L3 Cache                     │
        │             (2-64 MB, ~20 ns)                   │
        └──────────────────────┬──────────────────────────┘
                               │
        ┌──────────────────────▼──────────────────────────┐
        │                  Main RAM                       │
        │             (16-64+ GB, ~100 ns)                │
        └──────────────────────┬──────────────────────────┘
                               │
        ┌──────────────────────▼──────────────────────────┐
        │              Swap / Page File                   │
        │          (variable, milliseconds)               │
        └──────────────────────┬──────────────────────────┘
                               │
        ┌──────────────────────▼──────────────────────────┐
        │                Disk Storage                     │
        │          (HDD: ~5 ms, SSD: ~0.1 ms)            │
        └─────────────────────────────────────────────────┘
```

## Physical vs Virtual Memory

### Physical Memory

- Actual hardware RAM modules installed in the system
- Managed by the kernel's **buddy allocator** (page frames, typically 4 KB each)
- Divided into **zones**:

| Zone | Description |
|------|-------------|
| `ZONE_DMA` | First 16 MB, ISA DMA constraints |
| `ZONE_DMA32` | First 4 GB, 32-bit DMA addressing |
| `ZONE_NORMAL` | Directly mapped kernel memory |
| `ZONE_HIGHMEM` | 32-bit only: > 896 MB, not permanently mapped |
| `ZONE_MOVABLE` | Used for hotplug and memory defragmentation |

```bash
# View memory zones
cat /proc/zoneinfo
```

### Virtual Memory

Each process gets its own virtual address space, mapped to physical memory by the MMU (Memory Management Unit).

```
Process A Virtual Space        Physical RAM          Process B Virtual Space
┌────────────────────┐        ┌────────────┐        ┌────────────────────┐
│ 0x0000 - 0x7FFF   │──┐     │ Frame 0    │     ┌──│ 0x0000 - 0x7FFF   │
│    Code/Data       │  └────►│            │ ◄───┘  │    Code/Data       │
├────────────────────┤        ├────────────┤        ├────────────────────┤
│ 0x8000 - 0xBFFF   │────┐   │ Frame 1    │   ┌────│ 0x8000 - 0xBFFF   │
│      Heap          │    └──►│            │ ◄──┘   │      Heap          │
├────────────────────┤        ├────────────┤        ├────────────────────┤
│ 0xC000 - 0xDFFF   │   ┌──►│ Frame 2    │ ◄──┐   │ 0xC000 - 0xDFFF   │
│    mmap region     │   │   │            │   │   │    mmap region     │
├────────────────────┤   │   ├────────────┤   │   ├────────────────────┤
│ 0xE000 - 0xEFFF   │──┐│   │ Frame 3    │   │┌──│ 0xE000 - 0xEFFF   │
│      Stack         │  ││   │            │   ││  │      Stack         │
└────────────────────┘  ││   └────────────┘   ││  └────────────────────┘
                        │└────────────────────┘│
                        └──────────────────────┘
```

- **Page tables**: Hierarchical structures (4 levels in x86_64: PGD → PUD → PMD → PTE) mapping virtual → physical addresses
- **TLB**: Translation Lookaside Buffer caches recent page table entries
- **Swap**: Pages moved to disk when physical memory is full

## How Linux Manages Physical Memory

### Buddy Allocator

- Manages blocks of pages (4 KB each)
- Free lists organized by order (2^order pages)
- Splits larger blocks to satisfy smaller allocations
- Coalesces adjacent free blocks to combat fragmentation

```bash
# View buddy allocator info
cat /proc/buddyinfo
```

### Slab/SLUB Allocator

- Built on top of the buddy allocator
- Caches frequently used kernel objects (inode, dentry, task_struct)
- Avoids repeated allocation/deallocation overhead

```bash
# View slab allocations
slabtop
cat /proc/slabinfo
```

### Page Cache

- Caches file data in RAM
- Reduces disk I/O for repeated reads
- Can be reclaimed under memory pressure

```bash
# View page cache statistics
cat /proc/meminfo | grep -E "Cached|Buffers"
free -h
```

### Memory Reclamation

| Mechanism | Description |
|-----------|-------------|
| **kswapd** | Background daemon that reclaims pages when memory is low |
| **direct reclaim** | Synchronous reclaim when allocation can't wait |
| **OOM killer** | Kills processes when memory is exhausted |
| **cgroups memory controller** | Limits memory per control group |
| **Transparent Huge Pages** | Uses 2 MB pages to reduce TLB pressure |

```bash
# OOM killer adjustments
cat /proc/sys/vm/overcommit_memory
cat /proc/sys/vm/overcommit_ratio

# Disable OOM killer for a process
echo -17 > /proc/<pid>/oom_adj
```

## /proc/meminfo

```bash
$ cat /proc/meminfo
MemTotal:       16384000 kB
MemFree:         2048000 kB
MemAvailable:    8192000 kB
Buffers:          512000 kB
Cached:          6144000 kB
SwapCached:        12800 kB
Active:          8192000 kB
Inactive:        4096000 kB
SwapTotal:       2097152 kB
SwapFree:        2048000 kB
Dirty:              4096 kB
Writeback:             0 kB
Slab:              256000 kB
SReclaimable:      192000 kB
SUnreclaim:         64000 kB
CommitLimit:    10289152 kB
Committed_AS:    8192000 kB
HugePages_Total:       0
HugePages_Free:        0
Hugepagesize:       2048 kB
```

### Key Fields

| Field | Description |
|-------|-------------|
| `MemTotal` | Total usable physical RAM |
| `MemFree` | Completely unused RAM |
| `MemAvailable` | Estimated memory available for new applications |
| `Buffers` | Block device buffers (raw disk I/O) |
| `Cached` | Page cache for file data |
| `SwapTotal` | Total swap space |
| `SwapFree` | Unused swap space |
| `Dirty` | Pages waiting to be written to disk |
| `Slab` | Kernel slab allocator memory |
| `CommitLimit` | Total memory that can be allocated |
| `Committed_AS` | Memory currently committed by all processes |

```bash
# Quick memory overview
free -h

# Detailed view
vmstat 1 5

# Memory pressure events
grep -E "oom|lowmem" /var/log/kern.log
```

## NUMA vs SMP

### SMP (Symmetric Multiprocessing)

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│    CPU 0     │    │    CPU 1     │    │    CPU 2     │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                    ┌──────▼───────┐
                    │   Shared Bus │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  All Memory  │
                    └──────────────┘
```

- All CPUs access all memory through a shared interconnect
- Memory access latency is uniform (UMA — Uniform Memory Access)
- Typical in small systems (2–4 sockets)

### NUMA (Non-Uniform Memory Access)

```
┌───────────────────────┐      ┌───────────────────────┐
│       Node 0          │      │       Node 1          │
│  ┌──────┐ ┌──────┐   │      │  ┌──────┐ ┌──────┐   │
│  │CPU 0 │ │CPU 1 │   │      │  │CPU 2 │ │CPU 3 │   │
│  └──┬───┘ └──┬───┘   │      │  └──┬───┘ └──┬───┘   │
│     └────┬───┘       │      │     └────┬───┘       │
│     ┌────▼────┐      │      │     ┌────▼────┐      │
│     │Memory   │      │      │     │Memory   │      │
│     │Node 0   │◄─────┼──────┼────►│Node 1   │      │
│     └─────────┘ Fast │ Slow │     └─────────┘      │
└───────────────────────┘      └───────────────────────┘
```

- CPUs have local memory with lower access latency
- Remote memory access goes through inter-node link (QPI, UPI, Infinity Fabric)
- Latency: local ~80 ns vs remote ~130 ns (varies by system)

```bash
# View NUMA topology
numactl --hardware

# View NUMA statistics
numastat

# Bind process to NUMA node
numactl --cpunodebind=0 --membind=0 ./myapp

# View per-node memory
cat /sys/devices/system/node/node*/meminfo
```

### NUMA Policies

| Policy | Description |
|--------|-------------|
| `default` | Allocate from local node, fall back to others |
| `bind` | Restrict to specific node(s) |
| `interleave` | Round-robin across nodes (good for large shared datasets) |
| `prefer` | Prefer a specific node, allow fallback |
| `local` | Always allocate from the node where the process runs |

## Memory-Mapped I/O (MMIO)

MMIO maps hardware device registers into the CPU's address space, allowing the kernel to interact with devices using normal load/store instructions.

```
Physical Address Space
┌────────────────────────────────────────────┐
│ 0xFFFFFFFFFFFFFFFF                        │
│  ┌──────────────────────────┐             │
│  │    Device MMIO Region    │             │
│  │    (GPU, NIC, etc.)     │             │
│  └──────────────────────────┘             │
│  ┌──────────────────────────┐             │
│  │    Kernel Space          │             │
│  └──────────────────────────┘             │
│  ┌──────────────────────────┐             │
│  │    Device MMIO Region    │             │
│  │    (PCI BARs)            │             │
│  └──────────────────────────┘             │
│ 0x0000000000000000                        │
└────────────────────────────────────────────┘
```

### Types of Memory-Mapped Access

| Type | Description | Kernel API |
|------|-------------|------------|
| **MMIO** | Device registers mapped to memory | `ioremap()`, `readl()`, `writel()` |
| **DMA** | Device reads/writes RAM directly | `dma_alloc_coherent()` |
| **Port I/O** | x86-specific port-mapped I/O | `inb()`, `outb()`, `inl()`, `outl()` |

### PCI Base Address Registers (BARs)

Each PCI/PCIe device exposes memory regions (BARs) that the kernel maps during initialization:

```bash
# View PCI BAR assignments
lspci -v | grep -A5 "Memory"

# View MMIO mappings
cat /proc/iomem
```

## Memory Configuration Tools

```bash
# Check current memory usage
free -h
cat /proc/meminfo

# Memory statistics
vmstat 1 5
sar -r 1 5

# Process memory usage
ps aux --sort=-%mem | head
pmap <pid>

# Kernel memory info
slabtop
cat /proc/slabinfo

# HugePages configuration
echo 1024 > /proc/sys/vm/nr_hugepages
cat /proc/meminfo | grep Huge

# Swap management
swapon --show
sudo swapon /dev/sdXn
```

## Memory Tuning Parameters

| Parameter | File | Description |
|-----------|------|-------------|
| `vm.swappiness` | `/proc/sys/vm/` | Tendency to swap (0–100, default 60) |
| `vm.overcommit_memory` | `/proc/sys/vm/` | 0=heuristic, 1=always, 2=never |
| `vm.dirty_ratio` | `/proc/sys/vm/` | % of memory before dirty writeback |
| `vm.min_free_kbytes` | `/proc/sys/vm/` | Minimum free memory reserved |
| `vm.zone_reclaim_mode` | `/proc/sys/vm/` | NUMA reclaim behavior |

```bash
# View and set swappiness
cat /proc/sys/vm/swappiness
sudo sysctl vm.swappiness=10

# Set permanently
echo "vm.swappiness = 10" | sudo tee -a /etc/sysctl.conf
```

## Related Topics

- [CPU](01-cpu.md) — How the CPU accesses memory through cache hierarchy
- [Storage](03-storage.md) — Non-volatile storage vs RAM
- [BIOS](06-bios.md) — Memory detection during POST
- [UEFI](07-uefi.md) — Memory map provided by UEFI firmware
