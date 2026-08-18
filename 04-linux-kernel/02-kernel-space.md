# Kernel Space

Kernel space is the protected memory region where the kernel and its components execute. Understanding the memory layout is essential for kernel development, debugging, and security analysis.

---

## Virtual Address Space Layout

The kernel and each user-space process have distinct virtual address spaces. On x86_64 (64-bit), the layout differs significantly from 32-bit systems.

### x86_64 Address Space Layout

```
Virtual Address
0xFFFFFFFFFFFFFFFF ┌─────────────────────┐
                   │     Kernel Space     │
                   │   (upper half)       │
                   │                      │
                   │  Direct Mapping of   │
                   │  Physical Memory     │
                   │                      │
                   │ vmalloc area         │
                   │ Kernel modules (.ko) │
                   │ Kernel stacks        │
                   │ Fixmap / Fixaddr     │
                   │                      │
0xFFFF800000000000 ├─────────────────────┤
                   │     Non-canonical    │
                   │       (unused)       │
0x00007FFFFFFFFFFF ├─────────────────────┤
                   │      User Space      │
                   │    (lower half)      │
                   │                      │
                   │  Text (code)         │
                   │  Data (.data, .bss)  │
                   │  Heap (brk/sbrk)     │
                   │       ↓              │
                   │       ↑              │
                   │  mmap regions        │
                   │  Shared libraries    │
                   │       ↓              │
                   │       ↑              │
                   │  Stack               │
                   │                      │
0x0000000000000000 └─────────────────────┘
```

### x86_32 Address Space Layout (32-bit)

```
Virtual Address
0xFFFFFFFF ┌─────────────────────┐
           │     Kernel Space     │
           │     (1 GB)           │
           │   0xC0000000 -       │
           │   0xFFFFFFFF         │
           │                      │
           │ Direct mapped        │
           │ physical memory      │
           ├─────────────────────┤
           │     User Space       │
           │     (3 GB)           │
           │   0x00000000 -       │
           │   0xBFFFFFFF         │
           │                      │
           │ Text, Data, Heap,    │
           │ mmap, Stack          │
           └─────────────────────┘
```

The 32-bit split is commonly called the **3G/1G split** (configurable to 2G/2G via `CONFIG_VMSPLIT_2G`).

---

## Kernel Memory Regions

### Region Summary

| Region | Purpose | Allocation | Notes |
|---|---|---|---|
| **Kernel Text** | Executable kernel code | Compiled, read-only | Contains `.text` section |
| **Kernel Data** | Global/static variables | Compiled | `.data` (initialized), `.bss` (zero-initialized) |
| **Kernel Heap** | Dynamic allocations | `kmalloc`, `kzalloc` | Implemented via SLAB/SLUB allocator |
| **vmalloc Area** | Large contiguous allocations | `vmalloc()` | Non-contiguous physical pages |
| **Kernel Modules** | Loadable module code/data | `insmod`/`modprobe` | Loaded into vmalloc area |
| **Kernel Stacks** | Per-thread kernel stacks | Automatic | Typically 8KB or 16KB |
| **Fixmap** | Early boot mappings | Compile-time | Fixed virtual addresses |
| **PCI I/O** | Device I/O memory | `ioremap()` | Memory-mapped I/O |

### Kernel Text

```bash
# View kernel text section addresses
$ cat /proc/kallsyms | grep " _text"
ffffffff81000000 T _text

# View kernel symbol table
$ cat /proc/kallsyms | head -20
ffffffff81000000 T _text
ffffffff81000000 T _stext
...
```

The kernel text section is mapped as **read-only + execute** (no writes). This prevents accidental or malicious modification of kernel code.

### Kernel Data

```bash
# Initialized data
$ cat /proc/kallsyms | grep " _data"
ffffffff82a00000 D _data

# BSS (zero-initialized data)
$ cat /proc/kallsyms | grep " _bss"
ffffffff82e00000 B _bss
```

---

## Direct Mapping of Physical Memory

On x86_64, the kernel maintains a **direct mapping** (also called the **linear mapping**) of physical RAM into the kernel's virtual address space. This is a 1:1 mapping (with a configurable offset) that allows the kernel to access any physical page using a simple arithmetic conversion.

### Conversion

```
Virtual Address = Physical Address + PAGE_OFFSET

Example (x86_64):
  PAGE_OFFSET = 0xffff888000000000
  Physical 0x1000 → Virtual 0xffff888000001000
```

```c
/* Kernel macro for physical → virtual conversion */
#include <asm/io.h>

/* In the kernel */
phys = virt_to_phys(virt_addr);    /* virtual → physical */
virt = phys_to_virt(phys_addr);    /* physical → virtual */
```

### Implications

- **Advantage:** Fast, constant-time address translation for physical memory
- **Limitation:** On 32-bit systems, only ~896 MB of physical RAM can be directly mapped (the remaining ~128 MB of the 1 GB kernel space is reserved for other purposes)
- **64-bit systems:** The direct mapping can cover all physical memory since the kernel virtual address space is enormous

---

## High Memory (32-bit Only)

On 32-bit x86 systems, the kernel cannot directly map all physical RAM because the 1 GB kernel space is insufficient. The solution is **high memory**.

### Physical Memory Zones (32-bit)

| Zone | Address Range | Description |
|---|---|---|
| **ZONE_DMA** | 0 – 16 MB | ISA DMA, legacy devices |
| **ZONE_DMA32** | 16 MB – 4 GB | DMA accessible by 32-bit devices |
| **ZONE_NORMAL** | 16 MB – 896 MB | Directly mapped into kernel space |
| **ZONE_HIGHMEM** | 896 MB+ | NOT directly mapped; requires special handling |

### High Memory Techniques

| Technique | Function | Use Case |
|---|---|---|
| `kmap()` | Temporarily map a high page into kernel space | Short-lived access |
| `kmap_atomic()` | Atomic version of kmap (no sleep) | Interrupt context |
| `vmap()` | Map multiple pages into a contiguous virtual range | Larger mappings |
| `page_address()` | Get virtual address if already mapped | Check before mapping |

### On 64-bit Systems

High memory is **not needed** on 64-bit architectures because:
- The kernel virtual address space is 128 TB (x86_64 with 4-level page tables)
- All physical RAM can be directly mapped
- `ZONE_HIGHMEM` does not exist

---

## Kernel Memory Allocation

### `kmalloc` Family

```c
#include <linux/slab.h>

/* Allocate memory (may sleep) */
void *kmalloc(size_t size, gfp_t flags);

/* Allocate zeroed memory */
void *kzalloc(size_t size, gfp_t flags);

/* Allocate aligned memory */
void *kmalloc_aligned(size_t size, gfp_t flags, size_t alignment);

/* Free memory */
void kfree(const void *ptr);
```

### GFP Flags

| Flag | Meaning |
|---|---|
| `GFP_KERNEL` | Can sleep;用于常规内核分配 |
| `GFP_ATOMIC` | Cannot sleep; used in interrupt context |
| `GFP_DMA` | Allocate from `ZONE_DMA` |
| `GFP_NOWAIT` | No waiting; fast allocation |
| `GFP_NOIO` | No I/O operations during allocation |

### SLUB Allocator

The kernel uses the **SLUB** (Unqueued Slab) allocator for small object allocations:

```
┌─────────────────────────────────────────┐
│              SLUB Allocator              │
├─────────────────────────────────────────┤
│                                         │
│  kmalloc-8192  ─┐                       │
│  kmalloc-4096   │  Slab caches for      │
│  kmalloc-2048   │  common sizes          │
│  kmalloc-1024   │                       │
│  kmalloc-512    │                       │
│  kmalloc-256    │                       │
│  kmalloc-128   ─┘                       │
│                                         │
│  Each cache has:                        │
│  • Per-CPU partial lists                │
│  • Freelist of free objects             │
│  • Page-based slabs                     │
│                                         │
└─────────────────────────────────────────┘
```

```bash
# View SLUB statistics
$ cat /proc/slabinfo
# name            <active_objs> <num_objs> <objsize> ...
kmalloc-8192           128       128     8192 ...
kernfs_node_cache      256       256      128 ...
dentry                4096      4096      192 ...
inode_cache           2048      2048      608 ...
```

---

## vmalloc Area

For allocations that need to be virtually contiguous but not physically contiguous:

```c
#include <linux/vmalloc.h>

void *vmalloc(unsigned long size);
void *vzalloc(unsigned long size);
void vfree(const void *addr);
```

### Use Cases

- Loading kernel modules (code/data may not be physically contiguous)
- Large buffers where physical contiguity is not required
- Buffer allocations that must be page-aligned

### kmalloc vs vmalloc

| Feature | `kmalloc` | `vmalloc` |
|---|---|---|
| Physical contiguity | Yes | No |
| Virtual contiguity | Yes | Yes |
| Speed | Faster | Slower (TLB pressure) |
| Max size | Typically 4–8 MB | Up to total RAM |
| Context | Can use with `GFP_ATOMIC` | Must sleep (`GFP_KERNEL`) |
| Use case | Small, frequent allocations | Large, infrequent allocations |

---

## Kernel Stacks

Each thread gets a kernel stack used when executing in kernel mode (e.g., during system calls or interrupt handling).

| Architecture | Stack Size | Notes |
|---|---|---|
| x86_64 | 16 KB (default) | Configurable via `THREAD_SIZE` |
| x86_32 | 8 KB (default) | 4 KB with `CONFIG_4KSTACKS` |
| arm64 | 16 KB | |
| riscv | 16 KB | |

```bash
# View kernel stack size (if configured)
$ cat /proc/config.gz | gunzip | grep THREAD_SIZE
CONFIG_THREAD_SIZE=16384
```

### Stack Overflow Protection

```bash
# Kernel stack overflows cause:
# - "kernel stack overflow" messages in dmesg
# - Kernel panic
# - Silent memory corruption

# Detection via:
# - Kernel address sanitizer (KASAN)
# - Stack canaries (CONFIG_STACKPROTECTOR)
# - Guard pages (CONFIG_DEBUG_STACKOVERFLOW)
```

---

## Memory Protection

| Protection | Mechanism | Config |
|---|---|---|
| **Kernel text** | Read-only, no-write | Hardware page tables |
| **Data/BSS** | Read-write, no-execute | NX bit (x86 XD) |
| **SMAP/SMEP** | Kernel cannot access user pages directly | `CONFIG_X86_SMAP`, `CONFIG_X86_SMEP` |
| **KASLR** | Randomize kernel load address | `CONFIG_RANDOMIZE_BASE` |
| **KPTI** | Separate page tables for user/kernel | `CONFIG_PAGE_TABLE_ISOLATION` (Meltdown fix) |

---

## `/proc` and `/sys` Kernel Memory Interfaces

```bash
# View kernel memory map
$ cat /proc/iomem
00000000-00000fff : reserved
00001000-0009fbff : System RAM
00100000-3fffffff : System RAM

# View memory statistics
$ cat /proc/meminfo
MemTotal:       16384000 kB
MemFree:         8192000 kB
MemAvailable:   12288000 kB
Buffers:          512000 kB
Cached:          2048000 kB
Slab:             256000 kB
KernelStack:       32000 kB

# View vmalloc usage
$ cat /proc/vmallocinfo | head -10
0xffffc90000000000-0xffffc90000002000   8192 acpi_os_map_generic_address+0x6c/0x90
0xffffc90000003000-0xffffc90000004000   4096 pcpu_mem_zalloc+0x3a/0x70
```

---

## Related Topics

| Topic | Chapter |
|---|---|
| Virtual memory and paging | [Memory Management](../06-memory-management/) |
| Physical memory zones | [Memory Management](../06-memory-management/) |
| Kernel module loading | [Kernel Modules](04-kernel-modules.md) |
| Device I/O mapping | [Device Management](../16-device-management/) |
| Kernel debugging | [Linux Troubleshooting](../27-linux-troubleshooting/) |
| Boot-time memory setup | [Boot Process](../03-boot-process/) |
