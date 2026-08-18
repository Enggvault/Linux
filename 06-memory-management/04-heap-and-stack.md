# 04 - Heap and Stack

## Stack

The stack is a region of memory used for **automatic storage** - local variables,
function parameters, return addresses, and control flow information.

```
Stack Growth Direction (x86_64 - grows downward):

High Address
+------------------+
|                  |  <-- Previous stack frame
+------------------+
| Return Address   |
+------------------+
| Saved RBP        |  <-- Frame pointer
+------------------+
| Local Var 1      |
+------------------+
| Local Var 2      |
+------------------+
| Function Params  |
+------------------+
|                  |  <-- Current Stack Pointer (RSP)
+------------------+
|                  |  <-- Available stack space
|                  |
+------------------+
|                  |  <-- Stack limit (ulimit -s)
+------------------+
Low Address

Stack Pointer: RSP (x86_64)
Frame Pointer: RBP (x86_64)
```

### Stack Characteristics

| Property | Description |
|----------|-------------|
| Allocation | Automatic - compiler generates push/pop instructions |
| Lifetime | Scope-bound - lives until block/function exits |
| Speed | Very fast - just decrement/increment stack pointer |
| Size limit | Default 8 MB (configurable via `ulimit -s`) |
| Sharing | Thread-local - each thread has its own stack |
| Growth | Downward on x86/x86_64, architecture-dependent |

### Stack Frame Layout

```
+------------------------------------------+
|            Stack Frame                    |
|                                          |
|  Higher addresses:                        |
|  +----------------------------------+    |
|  | Function arguments (7+ on stack) |    |
|  +----------------------------------+    |
|  | Return address                   |    |
|  +----------------------------------+    |
|  | Saved RBP (caller's frame ptr)   |    |
|  +----------------------------------+    |
|  | Local variable 1                 |    |
|  +----------------------------------+    |
|  | Local variable 2                 |    |
|  +----------------------------------+    |
|  | Aligned/.padding                 |    |
|  +----------------------------------+    |
|  Lower addresses:                         |
|  <-- RSP (stack pointer)                 |
+------------------------------------------+
```

### Stack Overflow

When a function calls too many nested functions, allocates large local arrays,
or has unbounded recursion, the stack exhausts its available space.

```
Stack overflow scenario:

Stack allocated (8 MB):
+------------------+
| Frame N-2        |
+------------------+
| Frame N-1        |
+------------------+
| Frame N (current)|  <-- RSP near stack limit
+------------------+
| STACK OVERFLOW!  |  <-- Writing here causes SIGSEGV
+------------------+

Common causes:
1. Unbounded recursion
2. Large local arrays (int arr[1000000])
3. Deep function call chains
4. Thread stacks too small
```

```c
// Example: stack overflow via recursion
void recursive(void) {
    int large_local[10000];  // ~40 KB per call
    recursive();              // Eventually overflows
}

// Example: large stack allocation
void bad_function(void) {
    char buffer[10 * 1024 * 1024];  // 10 MB - exceeds default 8 MB
}
```

```bash
# Check stack size limit
ulimit -s

# Set stack size to unlimited
ulimit -s unlimited

# Set specific stack size (in KB)
ulimit -s 16384  # 16 MB

# View stack size for a process
grep -i stack /proc/<pid>/limits
```

## Heap

The heap is the region of memory used for **dynamic storage** - memory allocated
at runtime via `malloc()`, `calloc()`, `realloc()`, and freed via `free()`.

```
Heap Growth Direction (grows upward):

Low Address
+------------------+
|                  |  <-- Program break (brk)
|   Growing...     |
+------------------+
|                  |  <-- Current heap top
|                  |
+------------------+
|   In use         |
+------------------+
|   Free           |
+------------------+
|   In use         |
+------------------+

Heap starts after BSS segment and grows upward (toward higher addresses).
```

### Heap Characteristics

| Property | Description |
|----------|-------------|
| Allocation | Manual - programmer calls malloc/free |
| Lifetime | Until explicitly freed or program exits |
| Speed | Slower than stack - requires allocator logic |
| Size | Limited by available virtual memory |
| Sharing | Shared across threads (requires synchronization) |
| Fragmentation | Can become fragmented over time |

### Heap Fragmentation

```
External Fragmentation:
+-------------------------------------------+
| [Used][Free][Used][Free][Used][Free][Free] |
+-------------------------------------------+

Total free = 3 blocks
Largest free block = 2 blocks
Cannot allocate 3 contiguous blocks!

Internal Fragmentation:
malloc(5) -> gets 8 bytes (rounded to alignment)
Wasted: 3 bytes per allocation
```

## brk() and sbrk()

These are the low-level system calls that manage the heap by adjusting the
**program break** - the end of the process's data segment.

```c
#include <unistd.h>

// brk() sets the program break to addr
int brk(void *addr);

// sbrk() increments/decrements the program break
void *sbrk(intptr_t increment);
// Returns: previous program break

// Example: manual heap management
void *base = sbrk(0);          // Get current break
sbrk(4096);                     // Allocate 4096 bytes
// Now base..base+4096 is usable memory
sbrk(-4096);                    // Deallocate 4096 bytes
```

```
brk/sbrk memory layout:

Before:
+--------+--------+--------+
|  Data  |  BSS   | Heap   | (brk points here)
+--------+--------+--------+

After sbrk(4096):
+--------+--------+--------+--------+
|  Data  |  BSS   | Heap   | +4096  | (brk moved up)
+--------+--------+--------+--------+

After sbrk(-4096):
+--------+--------+--------+
|  Data  |  BSS   | Heap   | (brk moved back)
+--------+--------+--------+
```

### Modern malloc Implementation

Modern allocators (glibc `malloc`, `ptmalloc2`) use `mmap()` for large
allocations and `brk()`/`sbrk()` for small ones, combined with sophisticated
free-list management.

```
malloc() implementation (simplified):

                    malloc(size)
                        |
              +---------+---------+
              |                   |
         size <= 128 KB    size > 128 KB
              |                   |
              v                   v
        Thread Arena          mmap()
        (brk region)          (direct mapping)
              |
              v
        Find free block in bins:
        +---------+  +---------+  +---------+
        | small   |  | medium  |  | large   |
        | bins    |  | bins    |  | bins    |
        | < 512B  |  | 512B-   |  | > 128KB |
        |         |  | 128KB   |  |         |
        +---------+  +---------+  +---------+
              |
              v
        Split/merge blocks
        Return pointer
```

```c
#include <stdlib.h>

// Standard allocation functions
void *malloc(size_t size);       // Allocate uninitialized memory
void *calloc(size_t n, size_t sz); // Allocate zero-initialized memory
void *realloc(void *ptr, size_t sz); // Resize allocation
void  free(void *ptr);           // Deallocate memory

// POSIX aligned allocation
void *aligned_alloc(size_t alignment, size_t size);
int posix_memalign(void **memptr, size_t alignment, size_t size);
```

## Memory Layout of a Process

The complete virtual address space of a Linux process:

```
High Address (0xFFFFFFFFFFFFFFFF for x86_64)
+=====================================================================+
|                                                                     |
|                        Kernel Space                                  |
|  (Kernel code, kernel data, kernel heap, vmalloc, per-process       |
|   kernel structures like task_struct, mm_struct, page tables)       |
|                                                                     |
+=====================================================================+ (kernel/user boundary)
|                                                                     |
|                        Stack                                        |
|  - Grows downward                                                   |
|  - Function local variables, return addresses                       |
|  - Default limit: 8 MB (ulimit -s)                                  |
|  - Thread stacks: typically 2-8 MB                                  |
|                                                                     |
+-------------------+                                                 |
|        ...        |                                                 |
|                   v                                                 |
|                  mmap region                                        |
|  - Shared libraries (libc.so, libpthread.so)                       |
|  - Memory-mapped files                                             |
|  - Anonymous mappings (mmap with MAP_ANONYMOUS)                    |
|  - Shared memory (shmget, mmap with MAP_SHARED)                    |
|  - Grows upward and downward                                       |
|                                                                     |
+-------------------+                                                 |
|        ...        |                                                 |
|                   ^                                                 |
|                  Heap                                               |
|  - Dynamic memory (malloc/free)                                    |
|  - Grows upward via brk()/sbrk()                                   |
|  - Contains heap metadata                                          |
|                                                                     |
+-------------------+
|  BSS (Block Started by Symbol)                                     |
|  - Uninitialized global and static variables                       |
|  - Zero-filled by kernel on process start                          |
|  - No space in executable file                                     |
|                                                                     |
+-------------------+
|  Data Segment                                                     |
|  - Initialized global and static variables                        |
|  - Values stored in executable file                                |
|                                                                     |
+-------------------+
|  Text Segment (Code)                                               |
|  - Executable instructions                                         |
|  - Read-only, executable                                           |
|  - Shared across processes (shared pages via page cache)           |
|                                                                     |
Low Address (0x400000 on x86_64 Linux)
+=====================================================================+
```

### Process Memory Map Example

```bash
# View memory map of a process
cat /proc/self/maps

# Output (simplified):
00400000-00452000 r-xp 00000000 08:01 123456  /usr/bin/bash
00651000-00656000 rw-p 00051000 08:01 123456  /usr/bin/bash
00656000-00680000 rw-p 00000000 00:00 0       [heap]
7f8000000-7f8020000 r-xp 00000000 08:01 123456 /usr/lib/libc.so.6
7f8020000-7f8040000 r--p 00020000 08:01 123456 /usr/lib/libc.so.6
7f8040000-7f8044000 rw-p 00040000 08:01 123456 /usr/lib/libc.so.6
7ffc12340-7ffc12560 rw-p 00000000 00:00 0       [stack]
7ffc127ff-7ffc12800 r-xp 00000000 00:00 0       [vdso]
```

### Memory Segment Details

| Segment | Permissions | Contents | Backed By |
|---------|------------|----------|-----------|
| Text | r-x | Executable code | Executable file (page cache) |
| Data | rw- | Initialized globals/statics | Executable file |
| BSS | rw- | Uninitialized globals/statics | Zero pages |
| Heap | rw- | Dynamic allocations | Anonymous pages (brk/mmap) |
| mmap | rwx/rw-/r-x | Libraries, files, shared mem | File or anonymous |
| Stack | rw- | Local vars, call frames | Anonymous pages |
| VDSO | r-x | Kernel-provided fast syscall | Kernel mapping |

### Key Observations

- **Text segment** is shared across processes via page cache (see [06-page-cache.md](06-page-cache.md))
- **Data/BSS** are private to each process (COW on fork)
- **Heap and stack** are anonymous pages managed by the virtual memory system
- **mmap region** is where shared libraries live, mapped via `mmap()` (see [05-mmap.md](05-mmap.md))
- **VDSO** (Virtual Dynamic Shared Object) provides fast userspace access to certain kernel functions (gettimeofday, etc.)

## See Also

- [02-virtual-memory.md](02-virtual-memory.md) - Virtual memory system
- [03-pages-and-page-tables.md](03-pages-and-page-tables.md) - Page table internals
- [05-mmap.md](05-mmap.md) - Memory mapping
- [08-oom-killer.md](08-oom-killer.md) - Out of memory handling
